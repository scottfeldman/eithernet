# 43 - Socket Command Engine (SCE)

| Module | SCE | Version | 0.3 | Status | Draft | Owner | Host Software Interface Engineer | Depends on | ARCH, IFC, HIF, MEM, L3, TCP, TLS, SEC, REG, MGT |

File spec/43-socket-engine.md. Requirement IDs `EN-SCE-NNN`, open issues `OI-SCE-NN`. Reports to Project Lead. Aligned
with ARCH (00) v0.9 and IFC (01) v0.9. Consumed by API (41), REG (40), HIF (12), VER (50) and the firmware/RTL
implementers of SCE. Capacity parameters `N_SOCKETS` (default 8) and `N_TLS_SESSIONS` (default 4) are build-time values
read from REG `CAP2`; this file never assumes a count. Last updated 2026-12-04.

Change log: v0.2 (2026-12-04) adopts the binding document conventions, the 8 / 4 capacity defaults, canonical `FEAT_*`
tags and IFC v0.8; adds Section 9.5 (socket-table snapshot, buffer accounting, drop counting) for VER OI-VER-05/-10.
v0.3 (2026-12-04): ARCH/IFC v0.9 (IF-07 v0.2 `owner_ctx`, REUSEADDR flag, `early_data`; IF-17 budget of 4 timers,
Section 9.6); TLS 1.3 only and no 0-RTT (TLS_INFO version and early-data byte, EN-SCE-028 deleted); TLS 30 v0.2.1 IF-08
proposal used (`resume_ref`, `tcp_opts`, `REQUIRE_PQ`, `export_keying_material`, `peer_cert`, `sess_event.tls_code`).

This document is **specification only**; it contains no source code. MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are
used as in RFC 2119 / RFC 8174. Every MUST carries an ID `EN-SCE-NNN`. Byte = 8 bits; host-visible structures are
little-endian except fields marked **BE** (network order); LSB = bit 0. IDL follows IFC 01 Section 3.4.

---

## 1. Scope and role

SCE is the device-side socket layer (ARCH 3.2, OI-ARCH-01 resolved: module 43). It sits between HIF (host queues) and
the protocol engines:

```mermaid
flowchart LR
  HOST[Host library API 41] -- "SQE/CQE (REG 40) over X-02" --> HIF
  HIF -- "IF-13 hif_sce: cmd, cpl, tx_data, rx_data, credit" --> SCE
  SCE -- "IF-07 xpt_svc (plain TCP/UDP)" --> XPT
  SCE -- "IF-08 tls_svc (TLS sockets)" --> TLS
  TLS -- "IF-07 (owner = TLS)" --> XPT
  SCE -- "IF-05 net_dns" --> NET
  SCE -- "IF-16 buf" --> PBM
  SCE -- "IF-17 tmr" --> PLT
  SCE -- "IF-19 evt / IF-20 trace" --> MGT
  SCE -- "IF-23 hif_irq (via HIF cpl)" --> HIF
```

SCE responsibilities:

1. Execute every REG opcode in the socket-control and data-path ranges (0x40-0xBF, Table 9.3 of REG 40) whose
   semantics column names SCE 43.
2. Own the **socket table**: `N_SOCKETS` host-visible socket handles, their state, options, posted operations and
   bindings to XPT connections (`ConnId`) and TLS sessions (`SessId`).
3. Steer socket data between HIF and XPT/TLS with per-socket credit flow control and no head-of-line blocking.
4. Generate command completions and socket events (REG 40 Sections 8.2, 12) and map internal IFC `Status` values to
   REG status codes (IFC EN-IFC-015).
5. Report errors and telemetry to MGT (IF-19, IF-18 counters) and transaction taps to IF-20.

Out of scope: TCP/UDP protocol behaviour (TCP 21), TLS protocol behaviour (TLS 30), name resolution (L3 20), queue
mechanics and DMA (HIF 12), command encodings (REG 40), host library behaviour (API 41), management opcodes (MGT 42).

---

## 2. Interfaces

### 2.1 Interfaces consumed

| IF | Name | Owner | SCE use |
|---|---|---|---|
| IF-13 | hif_sce | HIF | `cmd` (SQEs in opcode range 0x40-0xBF), `cpl` (CQEs and socket events), `tx_data` (host send data in PBM), `rx_data` (data and command output toward host buffers), `credit`, `q_state`. |
| IF-07 | xpt_svc | XPT | Plain TCP (TSI) and UDP (UDI) sockets: open/accept/send/recv/recv_done/shutdown/close/abort/status/setopt, `tsi_event`, `udp_*`. |
| IF-08 | tls_svc | TLS | TLS sockets: `sess_create`, `connect`, `listen`, `accept`, `handshake`, `shutdown`, `sess_free`, `key_update`, `get_info`, `data_tx`, `tx_space`, `data_rx`, `rx_credit`, `sess_event`. |
| IF-05 | net_dns | NET | DNS_RESOLVE: `resolve`, `cancel`. |
| IF-16 | buf | PBM | Hold and free `BufChain`s carrying socket data; `pressure` signal for SOCK pool. |
| IF-17 | tmr | PLT | SQE `TIMEOUT_MS` deadlines, linger timers, event coalescing timers; `now()` for timestamps. |
| IF-18 | cfg | PLT | SCE CSR window: counters and debug state (Section 9). |
| IF-21 | crp | PLT | Reset and quiesce handshake for R2/R3 (MGT 42 Section 8). |
| IF-23 | hif_irq | HIF | Only indirectly: CQ interrupts are raised by HIF when SCE posts on `cpl`. |
| IF-26 | cpu_irq | PLT | Notification of SCE firmware by HIF/RTL steering logic. |

### 2.2 Interfaces produced into (owned by MGT, SCE is a producer)

| IF | Name | SCE use |
|---|---|---|
| IF-19 | evt | Error and event records (block id SCE, MGT 42 Table 6.2), e.g. protocol violations from the host, resource exhaustion, poisoned data. |
| IF-20 | trace | Per-command and per-socket transaction taps (no payload bytes, EN-IFC-026). |

SCE owns no IFC interface. It does not use IF-10 `key_svc`: credential sets, trust stores and PSKs are referenced in
TLS configuration by id, and their storage is MGT's (REG 40 Section 10.5, MGT 42 Section 4.9).

### 2.3 IF-13 usage profile and assumed fields (A-SCE-01)

IFC IF-13 lists channel types but not all fields SCE needs to tie data to commands. SCE assumes the following
transaction content; HIF (12) is asked to adopt or counter-propose (OI-SCE-01):

```
// Assumed extensions to IFC IF-13 types, as SCE consumes them
type CmdRef struct { u16 qid; u16 cmd_id; }                    // SQ id + CMD_ID of the SQE

type HostCmd struct { CmdRef ref; opaque<64> sqe; opaque<MAX_INLINE> inline_data; }
type HostCpl struct { u16 cq_id; opaque<32> cqe; }              // SCE fills every CQE field except PHASE and SQ_HEAD
type HostTxData struct { SockId s; BufChain data; bits<8> flags; Endpoint dst_opt;
                         CmdRef ref; u32 cmd_offset; }          // flags bit0 LAST (last chunk of this SQE's buffer)
type HostRxData struct { SockId s; BufChain data; bits<8> flags; Endpoint src_opt;
                         CmdRef ref; u32 cmd_offset; }          // write data at cmd_offset into the SQE's output buffer
type HostCredit struct { SockId s; u8 kind; u32 bytes; CmdRef ref; }
                         // kind: TX_GRANT_ACK, RX_WRITTEN (data visible in host buffer), BUF_FREED
```

Usage rules (SCE side):

- SEND/SENDTO: HIF forwards the SQE on `cmd`, then fetches the host buffer into PBM only within the per-socket TX
  credit SCE has granted, delivering `tx_data` chunks with `ref` and `cmd_offset`.
- RECV/RECVFROM and every SCE opcode with an output buffer (SOCK_ACCEPT peer address, SOCK_GETNAME, SOCK_GETOPT long
  values, SOCK_STATUS batch, DNS_RESOLVE, TLS_INFO, TLS_PEER_CERT, TLS_EXPORTER): SCE writes through `rx_data` with
  the command's `ref`; HIF returns `credit(RX_WRITTEN)` when the bytes are visible to the host.
- Input buffers other than SEND data (SOCK_SETOPT long values, DNS name, SOCK_STATUS batch input, TLS_EXPORTER
  label/context) arrive on `tx_data` with `ref` and are not counted against socket TX credit.

- **EN-SCE-001** [MUST] SCE MUST post the CQE for a command that wrote host-visible output only after receiving `credit(RX_WRITTEN)` for every `rx_data` chunk of that command (REG 40 data-before-CQE rule).
- **EN-SCE-002** [MUST] SCE MUST NOT read, write or free a `BufChain` after passing it on any channel, except through an additional reference taken via IF-16 `ref` (EN-IFC-008, EN-IFC-009).
- **EN-SCE-003** [MUST] SCE MUST perform an IFC `hello` with each FW_MSG/RING peer (IF-05, IF-07, IF-08, IF-13 ring part) and refuse to operate on a major version mismatch, reporting `ST_VERSION` on IF-19 (EN-IFC-022, EN-IFC-024).

---

## 3. Socket table

### 3.1 Entry layout (logical)

The socket table has exactly `N_SOCKETS` entries indexed 0..`N_SOCKETS`-1. The physical packing is an SCE
implementation choice; the logical fields below are normative because they are observable through commands,
SOCK_STATUS, STATS_GET (per-socket group) and the IF-20 trace.

| Field | Type | Description |
|---|---|---|
| state | u8 enum | Section 3.2. |
| gen | u8 | Generation of the host handle (1..255, REG 40 Section 8.6). |
| family | u8 | 4 or 6. |
| type | u8 | 1 STREAM, 2 DGRAM. |
| flags | bits<16> | bit 0 TLS, bit 1 ZC_RX (`FEAT_ZCOPY` only), bit 2 NONBLOCK_HINT (unused by device), bit 3 LISTENER, bit 4 ACCEPTED (created by ACCEPT), bit 5 RD_SHUT, bit 6 WR_SHUT, bit 7 PEER_FIN, bit 8 EOF_DELIVERED, bit 9 ERROR_PENDING, bit 10 CONNECT_DONTWAIT, bits 15:11 rsvd. |
| local | Endpoint | Bound local endpoint (wildcard until bound). |
| remote | Endpoint | Connected peer (UDP default destination after connect). |
| lif | u8 | LIF restriction (`SO_BINDTODEVICE`), 0xFF = any. |
| conn | ConnId | XPT connection or UDP endpoint (invalid until opened). Not used for TLS sockets except for diagnostics. |
| sess | SessId | TLS session (TLS sockets only). |
| listener | u16 | Index of the listening socket this entry was accepted from (ACCEPTED only). |
| evt_cq | u16 | Event CQ id (REG 40 Section 12.1). |
| armed | u32 | Armed readiness mask (one-shot, REG 40 Section 12.1). |
| last_ready | u32 | Readiness mask at the last evaluation (edge detection). |
| so_error | u16 | Pending socket error (REG status code), 0 = none. |
| soft_error | u16 | Last soft error (ICMP) for reporting if connect fails. |
| opts | struct | Socket option values (Section 6) not yet pushed to XPT/TLS or kept SCE-local. |
| tx_credit | u32 | Bytes SCE has granted HIF for this socket's pending SENDs. |
| tx_q | seq<CmdRef, MAX_SEND_POSTED> | Outstanding SEND/SENDTO in SQE order. |
| rx_q | seq<CmdRef, CAP7.MAX_RECV_POSTED> | Outstanding RECV/RECVFROM in SQE order. |
| acc_q | seq<CmdRef, 4> | Outstanding ACCEPTs (listener only). |
| ctl_pending | CmdRef | Outstanding CONNECT, CLOSE (linger) or TLS_HANDSHAKE, if any. |
| pool | u16 | ZC pool index (`FEAT_ZCOPY` only). |
| stats | struct | Per-socket counters (MGT 42 Table 5.2 group SOCKET). |

`MAX_SEND_POSTED` = 8 outstanding SEND/SENDTO per socket (assumption A-SCE-02); further SENDs complete with `NO_RESOURCES`. OI-SCE-05 proposes a REG capability field for it.

- **EN-SCE-004** [MUST] SCE MUST support exactly the `N_SOCKETS` value reported in `CAP2.MAX_SOCKETS`; SOCK_OPEN and SOCK_ACCEPT MUST fail with `SOCKET_LIMIT` when all entries are in use, and with no other effect.
- **EN-SCE-005** [MUST] SCE MUST allocate the free entry with the lowest index, increment its generation (skipping 0), and return handle `CLASS = 1 | gen | index` (REG 40 Section 8.6).
- **EN-SCE-006** [MUST] The number of sockets with `flags.TLS` = 1 and a live TLS session MUST NOT exceed `N_TLS_SESSIONS` (`CAP2.MAX_TLS_SESSIONS`); the request that would exceed it (SOCK_CONNECT, SOCK_LISTEN, accept of a TLS connection, TLS_HANDSHAKE) MUST fail with `TLS_RESOURCE` and leave the socket usable for a retry.

### 3.2 States

| Code | State | Meaning |
|---|---|---|
| 0 | FREE | Entry unused; handle invalid. |
| 1 | OPEN | Allocated by SOCK_OPEN; unbound. |
| 2 | BOUND | Local endpoint reserved (stream) or UDP endpoint open. |
| 3 | LISTENING | Passive open done. |
| 4 | CONNECTING | Active open in progress (TCP handshake). |
| 5 | TLS_HANDSHAKE | TCP established, TLS handshake running. |
| 6 | ESTABLISHED | Stream connected (and TLS ready, if TLS). UDP: connected default peer. |
| 7 | PEER_CLOSED | Peer FIN / close_notify received; data may remain readable; sending still allowed. |
| 8 | WR_SHUT | Local SHUT_WR done; receiving still allowed. |
| 9 | ERROR | Connection failed or reset; `so_error` holds the cause. |
| 10 | CLOSING | SOCK_CLOSE accepted with linger; waiting for FIN acknowledgement or linger timeout. |

### 3.3 Lifecycle

```mermaid
stateDiagram-v2
  [*] --> FREE
  FREE --> OPEN: SOCK_OPEN / SOCK_ACCEPT allocates
  OPEN --> BOUND: SOCK_BIND (or implicit bind)
  OPEN --> CONNECTING: SOCK_CONNECT (implicit bind)
  BOUND --> CONNECTING: SOCK_CONNECT
  BOUND --> LISTENING: SOCK_LISTEN
  OPEN --> ESTABLISHED: SOCK_CONNECT on DGRAM
  BOUND --> ESTABLISHED: SOCK_CONNECT on DGRAM
  CONNECTING --> TLS_HANDSHAKE: CONNECTED and flags.TLS and TLS_AUTO_HS
  CONNECTING --> ESTABLISHED: CONNECTED (plain, or TLS with TLS_AUTO_HS = 0)
  ESTABLISHED --> TLS_HANDSHAKE: TLS_HANDSHAKE command
  TLS_HANDSHAKE --> ESTABLISHED: handshake_done
  CONNECTING --> ERROR: refused / timeout / unreachable
  TLS_HANDSHAKE --> ERROR: TLS failure
  ESTABLISHED --> PEER_CLOSED: PEER_FIN or close_notify
  ESTABLISHED --> WR_SHUT: SOCK_SHUTDOWN WR/RDWR
  PEER_CLOSED --> ERROR: RESET
  ESTABLISHED --> ERROR: RESET / user timeout / fatal alert / poisoned data
  WR_SHUT --> ERROR: RESET
  OPEN --> FREE: SOCK_CLOSE
  BOUND --> FREE: SOCK_CLOSE
  LISTENING --> FREE: SOCK_CLOSE
  ESTABLISHED --> CLOSING: SOCK_CLOSE with SO_LINGER > 0
  PEER_CLOSED --> FREE: SOCK_CLOSE
  WR_SHUT --> FREE: SOCK_CLOSE
  ERROR --> FREE: SOCK_CLOSE
  ESTABLISHED --> FREE: SOCK_CLOSE (no linger)
  CLOSING --> FREE: FIN acknowledged or linger timeout
```

PEER_CLOSED and WR_SHUT together lead to the XPT connection closing; the entry stays in the later of the two states
until SOCK_CLOSE (the host still owns the handle).

- **EN-SCE-007** [MUST] A handle MUST stay valid (same index and generation) from its SOCK_OPEN/SOCK_ACCEPT completion until its SOCK_CLOSE completes, regardless of connection state changes, resets by the peer or TLS failures; only SOCK_CLOSE, R2 and R3 free an entry.
- **EN-SCE-008** [MUST] Every command not valid in the socket's current state per Section 4 MUST complete with the status named there, or `INVALID_STATE` if none is named, without changing the socket.
- **EN-SCE-009** [MUST] When SOCK_CLOSE completes, SCE MUST have completed every other outstanding command on that socket (status `ABORTED`), released all `BufChain`s held for it, and released or handed to XPT/TLS for background completion its ConnId and SessId; the entry MUST be FREE and its handle stale.
- **EN-SCE-010** [MUST] Background protocol work after SOCK_CLOSE (FIN retransmission, TIME_WAIT, close_notify delivery) MUST NOT consume a socket table entry (it may consume XPT/TLS resources per TCP 21 and TLS 30).

---

## 4. Command dispatch

### 4.1 General rules

- **EN-SCE-011** [MUST] SCE MUST validate each HostCmd in this order and complete with the first failing status: opcode in SCE range and implemented (`INVALID_OPCODE`); reserved fields zero (`INVALID_FIELD`); HANDLE class, index and generation (`INVALID_HANDLE`); socket state (Section 4.2); parameters (`INVALID_FIELD` or the opcode-specific status).
- **EN-SCE-012** [MUST] SCE MUST start commands for one socket in the order HIF delivers them on `cmd` for the same SQ, and MUST NOT let a pending class L command on one socket delay commands on any other socket (EN-IFC-020, REG 40 Section 7.7).
- **EN-SCE-013** [MUST] Every IF-05/07/08 `op` SCE issues MUST carry a timeout via IF-17 or rely on the peer's stated bound (EN-IFC-017); when an SQE has non-zero `TIMEOUT_MS`, SCE MUST cancel the underlying operation (IF-07 `abort` for connect, IF-08 `sess_free`, IF-05 `cancel`, or dequeue of a posted RECV/SEND/ACCEPT) and complete with `TIMEOUT` when the deadline passes.
- **EN-SCE-014** [MUST] ABORT targeting an SCE command MUST be handled as a timeout with status `ABORTED`; for SOCK_CONNECT, SCE MUST abort the IF-07/IF-08 connection attempt and return the socket to the state it had before the connect (OPEN or BOUND, with any implicitly bound local endpoint retained), so it can be used for another SOCK_CONNECT.

### 4.2 Per-opcode behaviour

"Plain" = socket without `flags.TLS`. All IF-07/IF-08 ops are issued with SCE as the event consumer: plain TCP
`open(..., owner = SCE, owner_ctx = socket handle)` and `udp_open(local, flags, owner = SCE, owner_ctx = socket handle)`;
TLS sockets have `owner = TLS` on IF-07 with `owner_ctx` = TLS session index (TLS EN-TLS-172), and SCE receives their
events on IF-08. IF-07 open flags come from socket options: bit0 NODELAY, bit1 KEEPALIVE, bit2 REUSEADDR (SO_REUSEADDR),
bit3 ECN, bit4 LINGER0 (SO_LINGER {on, 0}); bits 5-8 are not set by SCE in v1 (bit8 TFO needs `FEAT_TFO`, off).

| Opcode | Valid states | Device action | Completes when | State-specific errors |
|---|---|---|---|---|
| SOCK_OPEN | - | Allocate entry (Section 3.1); store family/type/protocol/flags/evt_cq; ZC_RX requires `FEAT_ZCOPY`. No XPT/TLS resource is allocated yet. | Immediately. | `AF_NOT_SUPPORTED` (family 6 with CAP0.IPV6 = 0), `PROTO_NOT_SUPPORTED` (STREAM+UDP, DGRAM+TCP, DGRAM+TLS), `SOCKET_LIMIT`, `NOT_SUPPORTED` (ZC_RX) |
| SOCK_BIND | OPEN | Validate address is one of the device's addresses or wildcard (`ADDR_NOT_AVAIL`); check SCE bind table plus XPT/NET reserved ports for conflicts honoring SO_REUSEADDR (`ADDR_IN_USE`; pre-check only, EN-SCE-050); port 0 = SCE picks an ephemeral port from `TCP.EPHEMERAL_*`/`UDP` range. DGRAM: IF-07 `udp_open(local)`. | Immediately. | `INVALID_STATE` if not OPEN |
| SOCK_LISTEN | BOUND (OPEN: implicit bind to wildcard, ephemeral port) | Plain: IF-07 `open(PASSIVE, local, backlog)`. TLS: IF-08 `sess_create(template cfg)` then `listen(tmpl, local, backlog)`. | Op response. | `PROTO_NOT_SUPPORTED` (DGRAM), `TLS_RESOURCE`, `TLS_CONFIG` |
| SOCK_ACCEPT | LISTENING | Queue in `acc_q`. When IF-07 `INCOMING` / IF-08 accept is ready: allocate a new entry (state ESTABLISHED, flags.ACCEPTED, inherits options and evt_cq unless P0 given), call IF-07 `accept` or IF-08 `accept`, write peer EN_ADDR if BUF given. DONTWAIT and nothing pending: `WOULD_BLOCK`. | New socket ready (TLS: after handshake unless `TLS_ACCEPT_EARLY` = 1, then state TLS_HANDSHAKE). | `NOT_LISTENING`, `SOCKET_LIMIT` (connection stays queued in XPT), `WOULD_BLOCK` |
| SOCK_CONNECT | OPEN, BOUND (STREAM); OPEN, BOUND, ESTABLISHED (DGRAM) | STREAM plain: IF-07 `open(ACTIVE, local, remote, opts)`. STREAM TLS: IF-08 `sess_create(cfg)` then `connect(sess, remote, local)` (TLS opens XPT). DGRAM: `udp_open` if needed, then `udp_connect` (FAMILY 0 = disconnect). DONTWAIT: complete `IN_PROGRESS` at once, post `SOCK_CONNECTED` or `SOCK_ERROR` later. | STREAM: CONNECTED (plain), TLS handshake done (TLS with `TLS_AUTO_HS` = 1), or CONNECTED (TLS with `TLS_AUTO_HS` = 0). DGRAM: immediately. | `IS_CONNECTED`, `ALREADY` (connect pending), `CONN_REFUSED`, `CONN_TIMEOUT`, `HOST_UNREACH`, `NET_UNREACH`, `NET_DOWN`, `TLS_*` |
| SOCK_SHUTDOWN | ESTABLISHED, PEER_CLOSED, WR_SHUT | RD: set RD_SHUT, complete queued RECVs with EOF, discard further data (window kept open). WR: plain IF-07 `shutdown(WR)`; TLS IF-08 `shutdown` (close_notify, TLS 30 Section 13). RDWR: both. | Op response. | `NOT_CONNECTED` |
| SOCK_CLOSE | any non-FREE | Abort queued commands (`ABORTED`). P0.ABORT or SO_LINGER = {on, 0}: IF-07 `abort` / IF-08 `sess_free` after abort (RST). Otherwise TLS: IF-08 `shutdown` then `sess_free`; plain: IF-07 `close`. SO_LINGER = {on, t > 0}: state CLOSING until IF-07 `CLOSED` or t expires (then abort). Free entry. | Entry freed (immediately unless lingering). | - |
| SOCK_SETOPT | any non-FREE (per option, Section 6) | Section 6. | Immediately or after the IF-07 `setopt` response. | `OPT_NOT_SUPPORTED`, `INVALID_FIELD`, `TLS_STATE` (EN-TLS-120) |
| SOCK_GETOPT | any non-FREE | Section 6; SO_ERROR returns and clears `so_error`. | Immediately (IF-07 `status` / IF-08 `get_info` where needed). | `OPT_NOT_SUPPORTED`, `BUFFER_TOO_SMALL` |
| SOCK_GETNAME | local: BOUND or later; peer: ESTABLISHED, PEER_CLOSED, WR_SHUT, TLS_HANDSHAKE | Write EN_ADDR. | Immediately. | `NOT_CONNECTED` (peer) |
| SOCK_STATUS | any; batch entries may be stale | Compute RMASK (Section 5.1), rx/tx counts, so_error (not cleared), state. | Immediately. | - |
| SOCK_ARM | any non-FREE | Set `armed` |= mask; evaluate at once (Section 5.2). | Immediately. | - |
| DNS_RESOLVE | (no socket) | IF-05 `resolve(name, qtype, flags, timeout_ms)`; write addresses and canonical name. | Resolver answer, timeout or ABORT (IF-05 `cancel`). | `DNS_*`, `BUSY` |
| TLS_HANDSHAKE | ESTABLISHED, flags.TLS, `TLS_AUTO_HS` = 0, handshake not yet run | IF-08 `handshake(sess)` with role P0. | handshake_done or failure. | `INVALID_STATE`, `TLS_*` |
| TLS_INFO | flags.TLS, after handshake start | IF-08 `get_info`; write TLS_INFO record (Section 7.3). | Op response. | `TLS_STATE` |
| TLS_SESSION_SAVE | ESTABLISHED TLS client | Bind the session's latest ticket into a SESSION object (Section 7.4). | Immediately. | `NOT_FOUND`, `TLS_RESOURCE` |
| TLS_SESSION_DELETE | (session handle) | Free SESSION object. | Immediately. | - |
| TLS_KEY_UPDATE | ESTABLISHED TLS 1.3 | IF-08 `key_update(sess, request_peer)`. | Op response. | `TLS_STATE` |
| TLS_PEER_CERT | TLS, after peer certificate received | IF-08 `peer_cert(sess, P0)`; write DER. | Op response. | `NOT_FOUND`, `BUFFER_TOO_SMALL` |
| TLS_EXPORTER | ESTABLISHED TLS | RFC 8446 Section 7.5 exporter via IF-08 `export_keying_material(sess, label, context, len <= 64)`. | Op response. | `NOT_SUPPORTED`, `TLS_STATE` |
| SEND / SENDTO | STREAM: ESTABLISHED, PEER_CLOSED (send allowed). DGRAM: BOUND/ESTABLISHED (implicit bind if OPEN) | Section 5.3. | REG 40 Section 10.4.1. | `NOT_CONNECTED`, `PIPE` (WR_SHUT), socket error (Section 8), `MSG_SIZE`, `NO_RESOURCES` |
| RECV / RECVFROM | STREAM: ESTABLISHED, PEER_CLOSED, WR_SHUT, TLS_HANDSHAKE (queued until ready). DGRAM: BOUND/ESTABLISHED | Section 5.4. | REG 40 Section 10.4.2. | `NOT_CONNECTED`, socket error (Section 8), `NO_RESOURCES`, `INVALID_STATE` (ZC_RX) |
| ZC_RELEASE | (pool handle; `FEAT_ZCOPY` only) | Return loaned buffers to the pool; resume blocked delivery. | Immediately. | `INVALID_FIELD`, `NOT_SUPPORTED` |

- **EN-SCE-015** [MUST] SOCK_BIND MUST detect address conflicts at bind time (BSD semantics): a second bind of the same local address/port and protocol MUST fail with `ADDR_IN_USE` unless both sockets set SO_REUSEADDR and neither is listening on it, and it MUST never collide with ports used by the device's internal connections (`N_INT_CONN`, L3 EN-L3-503).
- **EN-SCE-016** [MUST] An implicit bind (CONNECT, LISTEN, SENDTO on an unbound socket) MUST choose an ephemeral port as XPT would (TCP 21) and MUST be visible through SOCK_GETNAME after the command completes.
- **EN-SCE-017** [MUST] For a TLS listening socket, a connection whose handshake fails MUST NOT be presented to SOCK_ACCEPT; SCE MUST count it (`sce.tls_accept_fail`) and report it on IF-19 at severity INFO with the TLS error code.
- **EN-SCE-018** [MUST] A DONTWAIT SOCK_CONNECT MUST complete with `IN_PROGRESS` and later produce exactly one of `SOCK_CONNECTED` or `SOCK_ERROR` (always delivered, REG 40 Section 12.1), and SOCK_STATUS MUST report CONNECT_PENDING until then.
- **EN-SCE-049** [MUST] SCE MUST set `owner_ctx` to the full socket handle (CLASS/GEN/INDEX) in every IF-07 `open` and `udp_open` it issues and MUST demultiplex `tsi_event` / `udp_event` by `owner_ctx`; an event whose handle generation no longer matches the socket table entry MUST be discarded and counted (`sce.stale_event`), never applied to a reused entry. *Ref:* IFC IF-07 v0.2.
- **EN-SCE-050** [MUST] SCE MUST map SO_REUSEADDR to IF-07 open / `udp_open` flag bit2 REUSEADDR and leave enforcement to XPT; its bind-time pre-check (EN-SCE-015) MAY reject early but MUST NOT accept any bind that XPT would refuse, and an XPT refusal at `open`/`udp_open` (`ST_ADDR_IN_USE` or owner-range `ST_XPT_ADDR_NOT_AVAIL` 128) MUST complete the host command with `ADDR_IN_USE` or `ADDR_NOT_AVAIL`. *Ref:* ARCH v0.9 item 3.
- **EN-SCE-051** [MUST] SCE MUST pass an empty `early_data` in every IF-07 `open` in v1 (0-RTT is not in v1, TLS EN-TLS-070, and `FEAT_TFO` is off); XPT returns `ST_UNSUPP` for non-empty early data without `FEAT_TFO`.

---

## 5. Readiness, events and data steering

### 5.1 Readiness conditions (RMASK, REG 40 Section 10.3)

| Bit | Name | True when |
|---|---|---|
| 0 | READABLE | STREAM: plaintext bytes available > 0 (`SO_RCVLOWAT`, default 1), or EOF reached and not yet delivered, or `so_error` != 0. DGRAM: at least one datagram queued. Never for a listener. |
| 1 | WRITABLE | STREAM in ESTABLISHED or PEER_CLOSED with send space >= `SO_SNDLOWAT` (default min(2048, SO_SNDBUF / 4)) and fewer than `MAX_SEND_POSTED` SENDs outstanding, or `so_error` != 0. DGRAM bound/open: space for one maximum datagram. |
| 2 | ACCEPTABLE | Listener with at least one connection ready for SOCK_ACCEPT (TLS: handshake done unless `TLS_ACCEPT_EARLY`). |
| 3 | CONNECTED | State ESTABLISHED, PEER_CLOSED or WR_SHUT (stream), or UDP connected. |
| 4 | PEER_FIN | Peer FIN (plain) or close_notify (TLS) received. |
| 5 | ERROR | `so_error` != 0. |
| 6 | HUP | Both directions closed (PEER_FIN and WR_SHUT), or state ERROR caused by reset/timeout. |
| 7 | TLS_READY | TLS handshake completed. |
| 8 | CONNECT_PENDING | Stream connect or TLS handshake in progress. |
| 31 | INVALID | Handle not live (SOCK_STATUS batch only). |

### 5.2 Event generation

- **EN-SCE-019** [MUST] SCE MUST re-evaluate a socket's RMASK whenever an input that affects it changes (IF-07 `tsi_event`/`udp_event`, IF-08 `sess_event`/`tx_space`/`data_rx`, command completion on the socket, SOCK_ARM), and if `RMASK AND armed` != 0 MUST post one readiness event for the lowest set bit among READABLE, WRITABLE, ACCEPTABLE, PEER_FIN, HUP, TLS_READY in that order, then clear `armed` (REG 40 Section 12.1).
- **EN-SCE-020** [MUST] SCE MUST post completion events (SOCK_CONNECTED, SOCK_ERROR, SOCK_TLS_TICKET, SOCK_ZC_RX) regardless of `armed`, at most one unconsumed per code per socket except SOCK_ZC_RX (one per loan).
- **EN-SCE-021** [MUST] Event RESULT fields MUST carry the values defined in REG 40 Table 12.3, read at the time the event is posted.

Mapping of protocol-engine events:

| Source event | SCE action | Host-visible effect |
|---|---|---|
| IF-07 `CONNECTED` | State -> ESTABLISHED (plain) and complete SOCK_CONNECT. | CQE or SOCK_CONNECTED event. |
| IF-07 `INCOMING` | Serve `acc_q`. | ACCEPT completion / ACCEPTABLE. |
| IF-07 `DATA_AVAILABLE(n)` | Serve `rx_q` (Section 5.4). | RECV completions / READABLE. |
| IF-07 `SEND_SPACE(n)` | Grant TX credit to queued SENDs (Section 5.3). | SEND completions / WRITABLE. |
| IF-07 `PEER_FIN` | flags.PEER_FIN; state PEER_CLOSED; once buffered data is consumed, complete RECVs with EOF. | RECV RESULT0 = 0, EOF / PEER_FIN. |
| IF-07 `RESET` | `so_error` = CONN_RESET (CONN_REFUSED in CONNECTING); state ERROR; fail outstanding SEND/RECV. | SOCK_ERROR, failed commands. |
| IF-07 `ERROR(code)` | `so_error` = mapped code (Section 8); state ERROR. | As above. |
| IF-07 `SOFT_ERROR(icmp)` | Store in `soft_error`; use it as the status if a pending connect then times out. | None directly. |
| IF-07 `CLOSED` | Release ConnId; finish CLOSING. | SOCK_CLOSE completion (linger). |
| IF-07 `MSS_CHANGED` | Trace only. | None. |
| IF-07 `udp_event DATA_AVAILABLE` | Serve `rx_q`. | RECVFROM completions / READABLE. |
| IF-07 `udp_event ICMP_ERROR` | `so_error` = mapped code on connected UDP sockets only. | Next SEND/RECV fails once (BSD). |
| IF-08 `sess_event handshake_done` | State ESTABLISHED; complete SOCK_CONNECT / TLS_HANDSHAKE / pending ACCEPT. | CQE, SOCK_CONNECTED (qualifier 1), TLS_READY. |
| IF-08 `sess_event alert_rx` / `alert_tx` (fatal) | `so_error` = TLS code; state ERROR; RESULT1 alert. | SOCK_ERROR, failed commands (RESULT1 per REG 40 Section 11.1). |
| IF-08 `sess_event closed` (close_notify) | As IF-07 PEER_FIN. | EOF. |
| IF-08 TCP FIN without close_notify | `so_error` = TLS_TRUNCATED (TLS EN-TLS-121). | RECV fails with TLS_TRUNCATED, not EOF. |
| IF-08 `sess_event ticket` | Record ticket availability. | SOCK_TLS_TICKET. |
| IF-08 `tx_space` | As SEND_SPACE. | As above. |
| IF-08 `data_rx` | Serve `rx_q` (IF-08 `flags.EARLY` is reserved in v1 and never set). | RECV completions. |

### 5.3 TX path (SEND/SENDTO)

```
on SEND (ref, sock, len, flags):
  if sock not in a send-capable state -> complete(ref, status per Section 4.2)
  append ref to tx_q (NO_RESOURCES if full)
  loop while tx_q not empty:
    head = tx_q.first
    space = send space from IF-07 status / last SEND_SPACE / IF-08 tx_space
    if space == 0:
      if head.DONTWAIT and nothing accepted -> complete(head, WOULD_BLOCK); continue
      if head.DONTWAIT -> complete(head, SUCCESS, accepted, PARTIAL); continue
      wait for SEND_SPACE / tx_space
    grant = min(space, head.remaining)            // per-socket credit to HIF (IF-13 tx_data)
    on tx_data chunk (BufChain, ref = head): pass to IF-07 send (plain) or IF-08 data_tx (TLS)
                                             with flags MORE/PUSH from SQE P0, last chunk without MORE unless P0.MORE
    when head.accepted == len -> complete(head, SUCCESS, len)
```

- **EN-SCE-022** [MUST] SCE MUST forward a socket's SEND data to XPT/TLS strictly in SQE order and MUST NOT start passing data of a later SEND before the earlier SEND's data is fully accepted, so that each SEND's bytes are contiguous in the stream.
- **EN-SCE-023** [MUST] SCE MUST NOT grant HIF more TX credit for a socket than the send space XPT/TLS has reported for it (ARCH EN-ARCH-010); no host data for one socket may wait in PBM because of another socket's lack of space.
- **EN-SCE-024** [MUST] DGRAM SEND/SENDTO MUST be passed to IF-07 `udp_sendto` as one BufChain per datagram, with TOS/TTL from the socket options and DF per `IP_MTU_DISCOVER`, and complete after the op response.

### 5.4 RX path (RECV/RECVFROM)

```
on data available for sock (plain: DATA_AVAILABLE; TLS: data_rx; DGRAM: udp DATA_AVAILABLE):
  while rx_q not empty and data available:
    head = rx_q.first
    STREAM: take = min(available, head.len - head.filled)
            plain: IF-07 recv(conn, take) -> BufChain; TLS: next data_rx chain(s)
            send to HIF rx_data(ref = head, offset = head.filled); on credit(RX_WRITTEN): head.filled += take
            unless PEEK: plain IF-07 recv_done(conn, take); TLS rx_credit(sess, take)
            complete head when filled > 0 and not WAITALL, or filled == len, or EOF/error
    DGRAM:  one datagram per head; truncate to head.len (TRUNC, RESULT2 = original length); write src EN_ADDR
on RECV with DONTWAIT and nothing available -> WOULD_BLOCK
on EOF reached with rx_q non-empty and no data -> complete heads with RESULT0 = 0, EOF
```

- **EN-SCE-025** [MUST] SCE MUST return receive credit to XPT (`recv_done`) or TLS (`rx_credit`) only for bytes whose host write has been confirmed by `credit(RX_WRITTEN)` and not for PEEK reads, so that the TCP window reflects host consumption (TCP EN-TCP-007, TLS EN-TLS-140, ARCH EN-ARCH-010).
- **EN-SCE-026** [MUST] Without a posted RECV, SCE MUST leave stream data in XPT/TLS buffers (not pull it into SCE), so a slow host reader closes only that connection's window.
- **EN-SCE-027** [MUST] UDP datagrams arriving when the socket's receive queue (SO_RCVBUF) is full MUST be dropped and counted by XPT (UDP drop point, ARCH 7.4) and by SCE per socket (`rx_dgram_drop`).
- **EN-SCE-028** [DELETED] 0-RTT is not in v1 (TLS 30 EN-TLS-070); RECV RESULT1 bit 2 is reserved (REG 40 v0.4).

---

## 6. Socket option handling

Numeric levels, option ids, types and defaults are defined once in API 41 Section 6 (the host contract). This section
defines where SCE applies each class of option and when it may change.

| Option class (API 41 Section 6) | Applied by | When settable | SCE behaviour |
|---|---|---|---|
| SOL_SOCKET: SO_REUSEADDR, SO_LINGER, SO_RCVLOWAT, SO_SNDLOWAT, SO_BINDTODEVICE, SO_BROADCAST | SCE (local) | REUSEADDR/BINDTODEVICE before bind; others any time | Stored in `opts`; used by bind, close, readiness and udp_open flags. |
| SOL_SOCKET: SO_SNDBUF, SO_RCVBUF | XPT open parameters | Before connect/listen (stream), any time (DGRAM) | Clamped to TCP 21 / UDP limits; GETOPT returns the effective value. After open: IF-07 `setopt` if XPT supports it, else `INVALID_STATE`. |
| SOL_SOCKET: SO_KEEPALIVE; IPPROTO_TCP: TCP_NODELAY, TCP_KEEPIDLE, TCP_KEEPINTVL, TCP_KEEPCNT, TCP_USER_TIMEOUT, TCP_CORK, TCP_OPT_* | XPT | Any time (TCP_OPT_*, TCP_MAXSEG: before connect/listen) | Before open: stored and passed in `open`; after: IF-07 `setopt`. TLS sockets: forwarded to the XPT connection via IF-08 config (OI-SCE-03). |
| SOL_SOCKET: SO_ERROR, SO_TYPE, SO_DOMAIN, SO_ACCEPTCONN; IPPROTO_TCP: TCP_INFO | SCE (get only) | - | SO_ERROR returns and clears `so_error`; TCP_INFO from IF-07 `status`. |
| IPPROTO_IP / IPPROTO_IPV6: TTL, hop limit, TOS/TCLASS, MTU discovery, V6ONLY, multicast membership | XPT/NET | TTL/TOS any time; V6ONLY before bind | Passed in `open`/`udp_open`/`udp_sendto`; membership via IF-07 UDP options (OI-SCE-03). |
| SOL_TLS (all set options of TLS 30 Section 13) | TLS via `TlsConfig` at `sess_create` | Before the handshake starts | Stored in the socket's TLS configuration; rejected with `TLS_STATE` once the handshake has started, except gets (EN-TLS-120). |
| SOL_TLS gets (TLS_GET_ALPN, TLS_GET_VERIFY_RESULT, TLS_ERROR; TLS_EARLY_STATUS reserved: `OPT_NOT_SUPPORTED`) | TLS `get_info` / SCE | After handshake start | Read from IF-08 `get_info` or SCE `so_error` detail. |
| Library-local options (SO_RCVTIMEO, SO_SNDTIMEO, SO_NONBLOCK) | Host library only | - | Never sent; SCE completes them with `OPT_NOT_SUPPORTED` if received. |

- **EN-SCE-029** [MUST] SCE MUST complete SOCK_SETOPT/SOCK_GETOPT for an unknown level/option, a get-only option on set, or a set-only option on get, with `OPT_NOT_SUPPORTED`, and a value of the wrong length or out of range with `INVALID_FIELD`, without changing any option.
- **EN-SCE-030** [MUST] An accepted socket MUST inherit all options of its listening socket that are in effect when the connection is accepted.
- **EN-SCE-031** [MUST] SOCK_GETOPT MUST return the effective value in use (after clamping), not the value requested.

---

## 7. TLS integration

### 7.1 TLS configuration assembly

For a TLS socket SCE builds IF-08 `TlsConfig` from the socket's SOL_TLS options and device defaults (MGT 42 Section 4,
group `tls.*`):

| TlsConfig field (IFC IF-08) | Source |
|---|---|
| role | Client for SOCK_CONNECT, server template for SOCK_LISTEN, P0 of TLS_HANDSHAKE. |
| versions, suites, groups, sigalgs | min/max_version always 0x0304 (TLS 1.3 only); TLS_CIPHERSUITES, TLS_GROUPS (default `tls.groups`, X25519MLKEM768 first), TLS_SIGALGS, else `tls.*` defaults. |
| SNI, verify name | TLS_SNI, TLS_VERIFY_NAME (default = SNI). |
| ALPN | TLS_ALPN. |
| trust_set id | TLS_TRUST_ID (0 = device default trust store). |
| cert chain ref, KeyHandle | TLS_CRED_ID list (credential sets hold key handle + chain, TLS 30 Section 12). |
| verify mode, depth, pins, OCSP, time policy | TLS_VERIFY_MODE, TLS_VERIFY_DEPTH, TLS_PIN_SPKI, TLS_OCSP_STAPLE, TLS_TIME_POLICY. |
| resumption | `resume_ref` = TLS_SESSION handle (Section 7.4); TLS_SESSION_TICKETS, TLS_PSK_MODES; `psk_id` = TLS_PSK_ID. |
| record limit, padding, timeouts | TLS_RECORD_LIMIT, TLS_PAD_POLICY, TLS_HS_TIMEOUT_MS (TLS_EARLY_DATA is reserved: `OPT_NOT_SUPPORTED`). |
| flags.REQUIRE_PQ (bit5) | TLS_REQUIRE_PQ, else `tls.require_pq`. |
| tcp_opts | The socket's TCP-level options (TCP_NODELAY, keepalive, user timeout, MSS, ...) encoded in the XPT option block that TLS passes to IF-07 `open` (layout TCP 21). |

- **EN-SCE-032** [MUST] SCE MUST refuse to start a client handshake with TLS_VERIFY_MODE = NONE unless MGT policy `tls.allow_insecure` = 1, completing the command with `TLS_POLICY` (TLS EN-TLS-095).
- **EN-SCE-033** [MUST] SCE MUST pass credential, trust-store and PSK ids to TLS unchanged and MUST NOT access key material (ARCH EN-ARCH-013); an id that does not exist when the handshake starts MUST fail the command with `TLS_NO_CRED` (credential set) or `TLS_CONFIG` (trust store, PSK).

### 7.2 Handshake modes

| Option state | SOCK_CONNECT completes | ACCEPT presents socket |
|---|---|---|
| `TLS_AUTO_HS` = 1 (default) | After handshake_done (or failure). | After handshake_done (`TLS_ACCEPT_EARLY` = 0, default) or at TCP establishment (`TLS_ACCEPT_EARLY` = 1; then state TLS_HANDSHAKE and TLS_READY event when done). |
| `TLS_AUTO_HS` = 0 | At TCP establishment; host then issues TLS_HANDSHAKE (STARTTLS-style upgrade). | At TCP establishment; host issues TLS_HANDSHAKE (role server). |

Before the handshake on a `TLS_AUTO_HS` = 0 socket, SEND/RECV carry plaintext TCP data (for STARTTLS protocols).
TLS 30 OI-TLS-11 (host-side TLS bypass) is supported simply by opening a plain TCP socket; no device change.

- **EN-SCE-034** [MUST] On a socket with `flags.TLS` = 1 and `TLS_AUTO_HS` = 0, SCE MUST reject TLS_HANDSHAKE with `INVALID_STATE` while any SEND or RECV is outstanding on the socket, so the switch to TLS happens at a defined stream position.

### 7.3 TLS_INFO record (128 bytes, written by TLS_INFO)

| Offset | Size | Field |
|---|---|---|
| 0 | 2 | Negotiated version (always 0x0304) |
| 2 | 2 | Cipher suite (IANA) |
| 4 | 2 | Key-exchange group (IANA) |
| 6 | 2 | Signature algorithm (IANA) |
| 8 | 4 | Verify-result bitmask (TLS 30 Section 13.2) |
| 12 | 1 | Flags: bit 0 resumed, bit 1 server role, bit 2 peer presented certificate, bit 3 OCSP staple valid, bit 4 hybrid post-quantum group negotiated (IF-08 `PeerInfo.flags` bit2) |
| 13 | 1 | Reserved, 0 (was early-data status; 0-RTT not in v1) |
| 14 | 1 | ALPN length (0..32 reported here; full value via TLS_GET_ALPN) |
| 15 | 1 | Validated chain depth |
| 16 | 32 | SHA-256 fingerprint of peer leaf certificate (zeros if none) |
| 48 | 32 | Negotiated ALPN protocol, zero-padded |
| 80 | 4 | Ticket lifetime (s) of the latest ticket, 0 if none |
| 84 | 2 | Record size limit in effect |
| 86 | 42 | Reserved, 0 |

### 7.4 Session resumption objects

A SESSION object (handle CLASS 6) references a resumption ticket held in the TLS client ticket cache (TLS 30 Section
16). TLS_SESSION_SAVE creates one from an established client socket; option TLS_SESSION on a new socket requests
resumption with it; TLS_SESSION_DELETE frees it. Tickets never leave the device.

- **EN-SCE-035** [MUST] Using an expired or evicted SESSION for resumption MUST NOT fail the connection: TLS falls back to a full handshake and TLS_INFO flag `resumed` = 0; SCE MUST then mark the SESSION object stale so a later TLS_SESSION_SAVE is needed.
- **EN-SCE-036** [MUST] SESSION objects MUST be freed on R2 and R3 and MUST NOT be persisted.

---

## 8. Error mapping and socket errors

### 8.1 Internal status to host status

SCE is one of the two places (with REG/MGT) where IFC `Status` becomes a host-visible REG status (EN-IFC-015). The
context column disambiguates codes that IFC merges.

| IFC Status | Context | REG status (REG 40 Table 11.1) |
|---|---|---|
| ST_OK | any | SUCCESS |
| ST_AGAIN | DONTWAIT data/accept op; connect | WOULD_BLOCK; IN_PROGRESS |
| ST_NO_BUF | any | NO_MEMORY (RESULT1 = pool) |
| ST_INVAL | parameter; state | INVALID_FIELD; INVALID_STATE |
| ST_NOT_FOUND | stale ConnId/SessId (internal race) ; IF-05 | INVALID_HANDLE ; DNS_NXDOMAIN or DNS_NO_DATA per L3 detail (OI-SCE-11) |
| ST_BUSY | IF-05 over `N_DNS_OUTSTANDING`; other | BUSY |
| ST_UNSUPP | IF-08 negotiation; other | TLS_NEGOTIATION; NOT_SUPPORTED |
| ST_PERM | IF-08 policy; other | TLS_POLICY; PERMISSION |
| ST_NOT_CONN | any | NOT_CONNECTED |
| ST_CONN_RESET | any | CONN_RESET |
| ST_CONN_REFUSED | any | CONN_REFUSED |
| ST_TIMEOUT | IF-07; IF-05; IF-08 | CONN_TIMEOUT; DNS_TIMEOUT; TLS_TIMEOUT |
| ST_CLOSED | send after shutdown/peer close | PIPE |
| ST_ADDR_IN_USE | any | ADDR_IN_USE |
| ST_UNREACH | IF-07 (ICMP net vs host); IF-05 | NET_UNREACH or HOST_UNREACH (RESULT1 = ICMP type/code); DNS_NO_SERVER |
| ST_PROTO | IF-08 (alert); IF-05 | TLS_PROTOCOL or TLS_PEER_ALERT (RESULT1 = alert); DNS_SERVFAIL |
| ST_AUTH_FAIL | IF-08 | TLS_CERT_VERIFY or TLS_NAME_MISMATCH (RESULT2 = verify bitmask) |
| ST_INTEGRITY | IF-08 | TLS_BAD_MAC |
| ST_HW_ERR, ST_VERSION | any | INTERNAL_ERROR (RESULT1 = log sequence) |
| ST_ABORTED | ABORT/timeout of own op; engine-side abort | ABORTED; CONN_ABORTED |
| ST_LIMIT | XPT/TLS tables | NO_RESOURCES; TLS_RESOURCE (TLS) |
| ST_POISON | any | DATA_POISONED |

- **EN-SCE-037** [MUST] When IF-08 reports a TLS 30 Section 13.1 code, SCE MUST return status 0x0400 + code rather than the generic mapping above, with RESULT1 = alert and RESULT2 = verify bitmask where applicable using the owner-range `Status` 128 + code and `sess_event.tls_code` / `alert` of IF-08 (TLS EN-TLS-188).
- **EN-SCE-038** [MUST] SCE MUST NOT expose any IFC `Status` value directly in a CQE (EN-IFC-015). The host error (errno-style) mapping of every REG status is defined once, in API 41 Section 8.

### 8.2 Pending socket error (`so_error`)

- **EN-SCE-039** [MUST] An asynchronous connection failure (reset, user timeout, fatal TLS alert, poisoned data, truncation) MUST set `so_error`, move the socket to ERROR, complete all outstanding SEND/RECV/ACCEPT on it with that status, and post one `SOCK_ERROR` event.
- **EN-SCE-040** [MUST] `so_error` MUST be cleared by SOCK_GETOPT(SO_ERROR) or by the first data-path command that returns it after the outstanding commands were failed; subsequent data-path commands MUST complete with `NOT_CONNECTED` (stream) or proceed normally (unconnected UDP).
- **EN-SCE-041** [MUST] Data already received before a reset MUST NOT be delivered after the reset is reported (RFC 9293 semantics on RST); data received before an orderly close MUST be delivered before EOF.

---

## 9. Resets, limits and observability

### 9.1 Reset behaviour

| Event | SCE behaviour |
|---|---|
| R1 link reset / link down | Sockets kept; XPT retransmits per TCP 21; no socket error unless TCP user timeout expires. |
| NET_DOWN (MGT 42) on a LIF | Sockets bound to that LIF (or using its addresses) aborted: `so_error` = NET_DOWN, SOCK_ERROR posted. |
| DELETE_SQ / queue error (`q_state(error)`) | Commands from that SQ aborted (no CQE if the queue is in error); sockets kept. |
| R2 function reset (DEV_CTRL.ENABLE 1->0, host watchdog action 1, RESET level 2) | All sockets aborted (IF-07 `abort`, IF-08 `sess_free`), DNS queries cancelled, SESSION objects freed, all entries FREE, generations kept (not reset) so old handles stay stale. No CQEs are posted. |
| R3 / POR | As R2; generations restart from 1. |

- **EN-SCE-042** [MUST] On R2, SCE MUST reach its idle state (no outstanding IF-05/07/08 ops, all `BufChain`s released, all entries FREE) and acknowledge IF-21 `quiesce_req` within `CAP4.RESET_TIMEOUT` x 100 ms (EN-IFC-021, ARCH EN-ARCH-012).
- **EN-SCE-043** [MUST] Across R2, SCE MUST keep each entry's generation so that no handle issued before R2 is valid after it.

### 9.2 Resource limits

| Resource | Limit | Exhaustion behaviour |
|---|---|---|
| Socket entries | `N_SOCKETS` | `SOCKET_LIMIT` |
| TLS sessions | `N_TLS_SESSIONS` | `TLS_RESOURCE` (EN-TLS-150) |
| Concurrent handshakes | `CAP_BUILD.MAX_HANDSHAKES` | Queued by TLS, then `TLS_RESOURCE` |
| Posted RECV per socket | `CAP7.MAX_RECV_POSTED` | `NO_RESOURCES` |
| Posted SEND per socket | `MAX_SEND_POSTED` (8) | `NO_RESOURCES` |
| Pending ACCEPT per listener | 4 | `NO_RESOURCES` |
| Listen backlog | `CAP7.MAX_LISTEN_BACKLOG` | Clamped |
| DNS queries | `N_DNS_OUTSTANDING` (IFC IF-05) | `BUSY` |
| SESSION objects | TLS client ticket cache size (TLS 30 Section 16) | `TLS_RESOURCE` |

### 9.3 Counters (IF-18, reported by MGT 42 group SCE)

| Counter | Width | Meaning |
|---|---|---|
| sce.cmds | 64 | Commands received on IF-13 `cmd`. |
| sce.cmd_errors | 64 | Commands completed with non-SUCCESS status. |
| sce.sock_opens / sce.sock_closes | 64 | Successful SOCK_OPEN + ACCEPT / SOCK_CLOSE. |
| sce.sock_limit | 64 | SOCKET_LIMIT failures. |
| sce.tls_resource | 64 | TLS_RESOURCE failures. |
| sce.tls_accept_fail | 64 | Incoming TLS connections dropped after failed handshake. |
| sce.tx_bytes / sce.rx_bytes | 64 | Payload bytes accepted from / delivered to the host. |
| sce.events / sce.events_dropped | 64 | Events posted / dropped (overflow). |
| sce.timeouts / sce.aborts | 64 | TIMEOUT_MS expiries / ABORTED completions. |
| sce.credit_stalls | 64 | Times a SEND waited for send space. |
| sce.sockets_in_use | 32 (gauge) | Live entries. |
| sce.tls_in_use | 32 (gauge) | Live TLS sessions. |

Per-socket counters (MGT group SOCKET): tx_bytes, rx_bytes, sends, recvs, rx_dgram_drop, errors.

### 9.4 Events reported on IF-19 (block SCE)

| Code | Severity | Meaning | ctx |
|---|---|---|---|
| 0x4301 | WARN | Host protocol violation on a command (malformed SQE beyond simple INVALID_FIELD, inline overrun) | SockId |
| 0x4302 | INFO | TLS incoming handshake failed (TLS code in log arg) | listener SockId |
| 0x4303 | WARN | Socket table full | - |
| 0x4304 | ERROR | Poisoned data on a socket; connection aborted | SockId |
| 0x4305 | ERROR | Interface protocol violation by an engine (bad ConnId/SessId, credit overrun), with `if_id` | SockId |
| 0x4306 | WARN | IF-05/07/08 op exceeded its stated latency bound | SockId |

- **EN-SCE-044** [MUST] SCE MUST report every interface protocol violation it detects on IF-19 with the interface id (EN-IFC-014) and count it.
- **EN-SCE-045** [MUST] SCE trace records on IF-20 MUST contain only handles, opcodes, lengths, status and timestamps, never payload bytes (EN-IFC-026).

### 9.5 Snapshots, buffer accounting and drop counting

These support VER end-of-test leak checks (DFT-07, OI-VER-10) and drop oracles (DFT-08, OI-VER-05). They are
non-security diagnostics (ARCH EN-ARCH-021): available in every lifecycle state, never gated by test mode.

SCE snapshot `SCE_SOCKETS` (MGT 42 Table 5.4, read with REG SNAPSHOT_GET) returns one 64-byte record per non-FREE entry:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | Socket handle (REG 40 Section 8.6) |
| 4 | 1 | State (Section 3.2 encoding) |
| 5 | 1 | Type (1 STREAM, 2 DGRAM) |
| 6 | 2 | Entry flags (Section 3.1) |
| 8 | 24 | Local endpoint, EN_ADDR (REG 40 Section 8.3) |
| 32 | 2 | XPT `ConnId` index (0xFFFF none) |
| 34 | 2 | TLS `SessId` index (0xFFFF none) |
| 36 | 1 | Outstanding SEND commands |
| 37 | 1 | Outstanding RECV commands |
| 38 | 1 | Pending ACCEPT commands |
| 39 | 1 | Armed readiness mask bits 7:0 |
| 40 | 4 | `BufChain` cells currently held by SCE for this socket |
| 44 | 4 | Bytes of host TX data accepted but not yet passed to XPT/TLS |
| 48 | 4 | `so_error` (REG status, 0 = none) |
| 52 | 4 | Remote port and family: bits 15:0 remote port (host order), bits 23:16 family (4/6), 0 if unconnected |
| 56 | 8 | Reserved (0) |

- **EN-SCE-046** [MUST] SCE MUST provide the `SCE_SOCKETS` snapshot with the layout above, each record taken atomically for its entry, containing no key material, TLS plaintext or payload bytes. *Ref:* REG EN-REG-127. *Verify:* VER EN-VER-072 secret scan; compare with API-level socket list.
- **EN-SCE-047** [MUST] SCE MUST account every PBM cell it holds per socket (offset 40 above) and per pool through IF-16 owner counters, and MUST hold zero cells for an entry in state FREE and zero cells in total when no socket is open and no command is outstanding. *Ref:* ARCH EN-ARCH-012. *Verify:* end-of-test leak check (VER EN-VER-007 c).
- **EN-SCE-048** [MUST] Every event SCE drops because of event-CQ overflow MUST be counted under drop reason 50 `SCE_EVENT` (REG 40 Table 4.7) in addition to `sce.events_dropped`. *Ref:* ARCH EN-ARCH-018.

### 9.6 IF-17 timer budget (ARCH EN-ARCH-023: 4 timers)

SCE has no per-socket timer. All deadlines live on sorted lists; one IF-17 timer is armed for the earliest entry of
each list and re-armed when the head changes.

| Timer | Use | Load |
|---|---|---|
| T0 | Deadline list: SQE `TIMEOUT_MS` of class L commands, SO_RCVTIMEO/SO_SNDTIMEO-derived waits, SO_LINGER {on, t > 0} close deadlines, guard deadlines on outstanding IF-05/IF-07/IF-08 ops | At most `N_SOCKETS` x (1 + `MAX_SEND_POSTED` + pending ACCEPTs) entries; O(log n) insert |
| T1 | Event coalescing and SOCK_ARM re-evaluation (REG 40 Section 12) | One periodic tick while any event is held, else stopped |
| T2 | Housekeeping, 1 s period: SESSION object expiry (Section 7.4), counter roll-up, stale ACCEPT queue sweep | Constant |
| T3 | Spare, held for `TLS_ACCEPT_EARLY` sockets in TLS_HANDSHAKE (handshake guard beyond the TLS 30 timeout) and future use | - |

The budget is sufficient: every per-socket deadline is on T0, so the count is independent of `N_SOCKETS`.

- **EN-SCE-052** [MUST] SCE MUST use at most 4 IF-17 timers in every build and MUST NOT allocate a timer per socket or per command; deadline accuracy MUST be within 1 ms plus one IF-17 tick of the requested time. *Ref:* ARCH EN-ARCH-023, IFC EN-IFC-030.

---

## 10. Open issues

| ID | Issue | Assumption in this draft | Needs |
|---|---|---|---|
| OI-SCE-01 | IF-13 types lack command references: `HostTxData`/`HostRxData` need `CmdRef` + offset, `credit` needs an RX_WRITTEN acknowledgement, and SCE needs generic read/write of command input/output buffers (A-SCE-01, Section 2.3). | Fields as in Section 2.3. | Hardware Engineer, Systems Architect |
| OI-SCE-02 | IF-07 bind/port reservation. | Resolved by IF-07 v0.2: REUSEADDR open flag (bit2), XPT enforces; SCE pre-check per EN-SCE-050. | none |
| OI-SCE-03 | TCP options for TLS-owned connections; UDP multicast membership. | Resolved for TCP options by the TLS 30 v0.2.1 IF-08 proposal (`tcp_opts`, OI-TLS-13), pending IFC adoption; UDP multicast membership still lacks an IF-07 op. | Systems Architect (IFC adoption, multicast op) |
| OI-SCE-04 | Exporter and peer chain by index on IF-08. | Resolved by TLS 30 v0.2.1 IF-08 proposal: `export_keying_material`, `peer_cert(index)` (pending IFC adoption). | none |
| OI-SCE-05 | `MAX_SEND_POSTED` (8) and pending-ACCEPT limit (4) are not reported in a capability register. | Fixed values; add CAP fields in REG minor version. | Host SW Interface Engineer (self) |
| OI-SCE-06 | TLS code and alert on IF-08. | Resolved by TLS 30 v0.2.1 EN-TLS-188: owner-range Status 128 + code, `sess_event.tls_code` / `alert`. | none |
| OI-SCE-07 | Resumption from a host SESSION handle. | Resolved by TLS 30 v0.2.1 `TlsConfig.resume_ref`. | none |
| OI-SCE-08 | IPv6 sockets and IPv4-mapped addresses: default `IPV6_V6ONLY`. | Default 1 (v6 only); an AF 6 socket never carries IPv4 traffic. | Protocol Stack Engineer, Project Lead |
| OI-SCE-09 | TIME_WAIT and background closes occupy XPT connection entries; they must not reduce the `N_SOCKETS` host handles available. | XPT sizes its table for `N_SOCKETS` + `N_INT_CONN` + TIME_WAIT reserve. | Protocol Stack Engineer |
| OI-SCE-10 | ARCH 4 places SCE command parsing in firmware and data steering in RTL; the split of Sections 5.3/5.4 between them and the IF-26 notifications needed are not yet defined. | Credit/steering RTL, everything else firmware. | Hardware Engineer |
| OI-SCE-11 | IF-05 maps NXDOMAIN and NODATA both to `ST_NOT_FOUND`; host needs the L3 detail (same as OI-REG-11). | IF-05 returns L3 `dns_answer.s`. | Protocol Stack Engineer, Systems Architect |
