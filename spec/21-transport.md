# 21 - Transport (TCP/UDP engine, connection table, timers, congestion control)

| Field | Value |
|---|---|
| Module ID | `TCP` (requirement IDs `EN-TCP-NNN`, covering TCP **and UDP**; open issues `OI-TCP-NN`) |
| File | spec/21-transport.md |
| Owner | Protocol Stack Engineer |
| Block (ARCH) | XPT |
| Status | DRAFT v0.2 (2026-12-04), aligned to ARCH 00 / IFC 01 v0.5; not yet reviewed by Project Lead |
| Depends on | NET (spec/20-network-layer.md), ARCH/IFC (spec/00, 01 v0.5), MEM (spec/13-platform.md), SEC (spec/31-security.md), TLS (spec/30-tls.md), API/SCE (spec/41-socket-api.md), MGT (spec/42-management.md) |
| Interfaces | Provides IF-07 `xpt_svc`; consumes IF-04, IF-12, IF-16, IF-17, IF-18, IF-19, IF-20, IF-21 (§3) |
| Consumed by | SCE/API, TLS, NET (internal clients), MGT, VER |

## 0. Conventions used in this document

- RFC 2119/8174 keywords per the charter. Every MUST has an ID; SHOULD/MAY also carry IDs for traceability.
- Requirement format: `**EN-TCP-NNN** (KEYWORD) text. [trace: RFC xxxx §y]`. "design" marks an Eithernet design
  choice with rationale; the nearest RFC guidance is cited where one exists.
- ID blocks: 001-049 general and interfaces; 050-099 connection table and ports; 100-149 state machine and
  segment processing; 150-179 sequence space, ISN, RFC 5961; 180-209 options; 210-259 data transfer (windows,
  Nagle, delayed ACK, persist, urgent); 260-279 MSS/PMTU/PLPMTUD; 280-329 loss detection and retransmission;
  330-379 congestion control; 380-419 connection management (close, TIME-WAIT, keepalive, ICMP); 420-449 timers;
  450-499 UDP; 500-529 resource limits; 530-559 security; 560-579 counters.
- Parameters are `TCP.NAME` / `UDP.NAME`. Proposed defaults derive from the Project Lead working assumptions:
  1GbE baseline with 10GbE option, 64 concurrent sockets baseline (scalable), TLS 1.3 on-device above TCP. Byte
  budgets are TBD until MEM publishes one (OI-TCP-01).
- Sequence arithmetic is modulo 2^32: `a < b` means `(int32)(a - b) < 0` (RFC 9293 §3.4).
- Pseudocode is non-executable and language-neutral (charter: no code).

## 1. Scope

The transport block ("TCP engine") provides:

1. A TCP implementation conforming to RFC 9293 with MSS, Window Scale, SACK/D-SACK and Timestamps options;
   RTO (RFC 6298) plus RACK-TLP (RFC 8985) loss detection; NewReno (RFC 5681/6582) and CUBIC (RFC 9438) congestion
   control with PRR (RFC 6937); RFC 5961 and RFC 6528 protections; keepalive, delayed ACK, Nagle, TIME-WAIT handling.
2. UDP (RFC 768) with RFC 8085-informed services.
3. The connection table (TCBs, listeners, SYN cache, TIME-WAIT table), ephemeral port allocation (RFC 6056), and
   demultiplexing.
4. The timer subsystem used by TCP (and offered to L3/TLS if ARCH decides so, OI-TCP-04).
5. IF-07 `xpt_svc`, the byte-stream and datagram service consumed by SCE (socket API), TLS and NET.

TCP Fast Open (RFC 7413) is available only under ARCH feature tag `TFO` (§12.8). Not supported (each is an open
issue): TCP-AO (RFC 5925), MPTCP (RFC 8684),
AccECN/L4S, UDP-Lite (RFC 3828), UDP zero checksum over IPv6 (RFC 6935/6936), TCP User Timeout Option (RFC 5482).

- **EN-TCP-001** (MUST) The TCP implementation MUST conform to RFC 9293 except where this document explicitly
  states a deviation, each of which is listed in an open issue. [trace: RFC 9293 §1, §3; RFC 1122 §4.2]
- **EN-TCP-002** (MUST) TCP and UDP MUST operate identically over IPv4 and IPv6 except where a requirement names a
  family (MSS defaults, checksum rules). [trace: RFC 9293 §3.1 (pseudo-header per IP version); RFC 8200 §8.1]

## 2. Block context

In ARCH terms this module specifies block **XPT** (ARCH 00 §3.2). Requirement IDs remain `EN-TCP-NNN` (charter module
ID, covering UDP as well); IFC 01 §3.1 cites them with the IF ID, e.g. `EN-TCP-007 (IF-07)`.

```mermaid
flowchart TB
  SCE["SCE (41): plain TCP/UDP sockets, socket control"] -- "IF-07 xpt_svc" --> XPT
  TLS["TLS (30): connections opened with owner=TLS"] -- "IF-07 xpt_svc" --> XPT
  NETC["NET internal DHCP/DNS clients"] -- "IF-07 xpt_svc (owner=NET, reserved pool)" --> XPT
  subgraph XPT["XPT block (this document)"]
    DMX["Demux + connection table"]; TCB["TCB store"]; SC["SYN cache / cookies"]; TW["TIME-WAIT table"]
    RX["Segment RX processing"]; TX["Segmentation / TX scheduler"]; LD["RTO + RACK-TLP"]; CC["CC: NewReno, CUBIC"]
    TMR["Timer multiplexer"]; UDP["UDP engine"]
  end
  XPT -- "IF-04 net_xpt (tx, route_query, nbr_confirm)" --> NET["NET (20)"]
  NET -- "IF-04 net_xpt (rx, tx_status, icmp_ind, addr_event)" --> XPT
  XPT --- PBM["PBM IF-16 buf (+pressure)"]; XPT --- PLT["PLT IF-17 tmr, IF-18 cfg, IF-21 crp"]
  XPT --- CRY["CRY IF-12 rng"]; XPT --- MGT["MGT IF-19 evt, IF-20 trace"]
```

Realization (ARCH 00 §4 baseline): established-state RX/TX, ACK generation, retransmission from buffer, UDP and L4
checksums are RTL fast path; handshake, close, RST handling, timer policy and congestion-control computations are
firmware. Requirements are realization-independent (EN-ARCH-003). The tension between per-ACK congestion control
and EN-ARCH-004 (no CPU per packet in established state) is resolved by the split in §11.1 and raised as OI-TCP-06.

## 3. Interfaces

XPT **provides** IF-07 `xpt_svc` (detailed here as owner, EN-IFC-003) and **consumes** IF-04 `net_xpt`, IF-12 `rng`,
IF-16 `buf`, IF-17 `tmr`, IF-18 `cfg`, IF-19 `evt`, IF-20 `trace`, IF-21 `crp`. Common types (`Status`, `BufChain`,
`ConnId`, `Endpoint`, `IpAddr`) and conventions are those of IFC 01 v0.5.

### 3.1 IF-04 net_xpt (consumed; owner NET)

Detailed in spec/20-network-layer.md §3.2. XPT obligations:

- **EN-TCP-003** (MUST) Every TCB and connected UDP endpoint MUST hold a `route_hint` from IF-04 `route_query` and MUST
  re-query when `tx_status` reports `ST_NET_ROUTE_STALE`. The source address chosen at open is kept for the life of
  the connection. [trace: RFC 1122 §3.3.1.2, §4.2.3.7 (source address fixed per connection); RFC 4861 §5.2]
- **EN-TCP-004** (MUST) XPT MUST post IF-04 `nbr_confirm` when an ACK advances SND.UNA (forward progress), at most
  once per `L3.NBR_BASE_REACHABLE_MS/2` per TCB. [trace: RFC 4861 §7.3.1]
- **EN-TCP-014** (MUST) XPT MUST keep IF-04 `rx` ready at line rate; segments XPT cannot accept are dropped and counted
  at the XPT RX drop point (ARCH 00 §7.4) according to RFC 9293 rules (out of window) or UDP rules (no socket / no
  credit). ACK, RST and SYN-ACK segments MUST be sent with `L4TxDesc.flags.ctrl_class` from the PBM CTRL pool. [trace: ARCH 00 §7.4, EN-ARCH-009; IFC 01 IF-04; RFC 9293 §3.10.7]
- **EN-TCP-015** (MUST) XPT MUST verify the L4 checksum (TCP, UDP) when `L4RxDesc.status.l4_csum_status` = not
  checked, and MUST discard and count segments with a bad checksum; on TX, XPT computes the checksum or sets
  `csum_offload` (OI-IFC-09 decides who computes). [trace: RFC 9293 §3.1; RFC 768; RFC 1122 §4.1.3.4; RFC 8200 §8.1]

### 3.2 IF-07 xpt_svc (provided; owner XPT) - detailed definition

The op/post/event names are exactly those of IFC 01 IF-07 v0.1. Previously used provisional names map as:
`tsi_open`=`open`, `tsi_accept`=`accept`, `tsi_send`=`send`, `tsi_recv`=`recv`, `tsi_recv_done`=`recv_done`,
`tsi_shutdown`=`shutdown`, `tsi_close`=`close`, `tsi_abort`=`abort`, `tsi_status`=`status`, `tsi_setopt`=`setopt`;
"TSI" denotes the TCP part and "UDI" the UDP part of IF-07.

```
type TsiMode   enum u8 { ACTIVE = 0, PASSIVE = 1 }
type ConnOwner enum u8 { SCE = 0, TLS = 1, NET = 2 }
type CcAlgo    enum u8 { CC_DEFAULT = 0, CC_NEWRENO = 1, CC_CUBIC = 2 }
type TsiOpenReq struct {
  TsiMode mode; ConnOwner owner; CcAlgo cc_algo; u8 rsvd0;
  Endpoint local;           // port 0 => ephemeral (§4.6); ip family with zero addr => NET source selection
  Endpoint remote;          // ignored for PASSIVE
  u16 backlog;              // PASSIVE only, <= TCP.BACKLOG_MAX
  u16 rsvd1;
  u32 sndbuf; u32 rcvbuf;   // 0 => defaults (§8.1); owner TLS: rcvbuf >= TCP.TLS_MIN_RCVBUF (EN-TCP-016)
  bits<32> flags;           // bit0 NODELAY, bit1 KEEPALIVE, bit2 REUSEADDR, bit3 ECN, bit4 LINGER0,
                            // bit5 NO_SACK, bit6 NO_TS, bit7 NO_WS (test), bit8 TFO (tag TFO), others rsvd
  u32 user_timeout_ms;      // R2 for data; 0 => TCP.R2_MS
  u32 owner_ctx;            // opaque, echoed in every tsi_event (e.g. TLS session index) - proposed IF-07 v0.2 (OI-TCP-02)
  BufChain early_data;      // tag TFO only: data to send with SYN; len 0 otherwise - proposed v0.2
}
// send/recv flags: bit0 PUSH, bit1 MORE (cork); recv out flags: bit0 FIN_REACHED, bit1 URG_MARK
type TsiEv enum u8 { CONNECTED=0, INCOMING=1, DATA_AVAILABLE=2, SEND_SPACE=3, PEER_FIN=4, CLOSED=5, RESET=6,
                     ERROR=7, MSS_CHANGED=8, SOFT_ERROR=9 }
type TsiInfo struct { u8 state; u8 cc_algo; u16 snd_mss; u16 pmtu; u16 rsvd; u32 snd_una; u32 snd_nxt; u32 rcv_nxt;
                      u32 snd_wnd; u32 rcv_wnd; u32 cwnd; u32 ssthresh; u32 srtt_us; u32 rttvar_us; u32 rto_ms;
                      u32 bytes_in_flight; u32 retrans_total; u32 urg_offset; }
// Owner-range status codes for IF-07 (IFC 01 §3.5 range 128..255)
type XptStatus enum u8 { ST_XPT_ADDR_NOT_AVAIL = 128,   // ephemeral ports exhausted / local address not ours or removed
                         ST_XPT_MSG_TOO_BIG    = 129,   // UDP datagram > PMTU with DF, or > UDP.MAX_DGRAM
                         ST_XPT_CLOSING        = 130 }  // send after shutdown(WR)/close
// UDP part uses ConnId for endpoints (IFC 01 IF-07). UdpEv { DATA_AVAILABLE, ICMP_ERROR(type, code), PMTU_CHANGED(mtu) }
```

Error mapping (used in op responses and `tsi_event.reason`):

| Condition | Status |
|---|---|
| RST received in SYN-SENT | `ST_CONN_REFUSED` |
| RST received in a synchronized state (EN-TCP-160) | `ST_CONN_RESET` |
| R2 / SYN R2 / keepalive failure / user timeout | `ST_TIMEOUT` |
| Hard ICMP in SYN-SENT (§12.5), neighbor failure, no route | `ST_UNREACH` |
| Local address/port already bound | `ST_ADDR_IN_USE` |
| Ephemeral exhaustion, local address removed (§12.6) | `ST_XPT_ADDR_NOT_AVAIL` |
| Table/pool exhaustion | `ST_NO_BUF` (buffers) / `ST_LIMIT` (table entries) |
| Accept queue empty / no send space | `ST_AGAIN` |
| Bad handle generation | `ST_NOT_FOUND` (EN-IFC-007) |
| Op on wrong state (e.g. recv on listener) | `ST_INVAL` / `ST_NOT_CONN` |
| Device/XPT reset with op outstanding | `ST_ABORTED` (EN-IFC-012) |

Latency (EN-IFC-017): data ops `send`/`recv`/`recv_done` bounded by fast-path latency (TBD with HW, target < 2 us);
control ops `open`/`close`/`accept`/`setopt`/`status` bounded by firmware latency (target < 100 us); `open` ACTIVE
responds when the SYN is sent (connection result arrives as `CONNECTED`/`ERROR` event), not when established.

- **EN-TCP-005** (MUST) IF-07 MUST provide the functional equivalents of RFC 9293 OPEN (active/passive), SEND,
  RECEIVE, CLOSE, ABORT and STATUS, and asynchronous error reporting, as the ops above. [trace: RFC 9293 §3.9.1; RFC 1122 §4.2.4.1]
- **EN-TCP-006** (MUST) Data returned by `recv` MUST be the in-order byte stream with no loss, duplication or
  reordering; FIN_REACHED is returned only after all preceding bytes are returned. Boundaries of returned
  `BufChain`s carry no meaning (consumers, including TLS, MUST accept arbitrary fragmentation, EN-TLS-141). [trace: RFC 9293 §2.2, §3.10.7.4 (eighth); TLS 30 EN-TLS-141]
- **EN-TCP-007** (MUST) Receive flow control MUST be credit based: bytes returned by `recv` remain charged to the
  connection's receive buffer until the consumer posts `recv_done`; the advertised window MUST NOT exceed the
  uncharged space. This makes the TCP window track the consumer (TLS EN-TLS-140, ARCH EN-ARCH-010). [trace: RFC 9293 §3.8.6; ARCH 00 §7.3; design]
- **EN-TCP-008** (MUST) `send` MUST accept at most the free send-buffer space and return `accepted`; it never blocks.
  `SEND_SPACE` is raised when free space crosses `TCP.SNDLOWAT` (default 25% of sndbuf). Data accepted by `send` is
  owned by XPT (EN-IFC-008) and kept by reference until acknowledged (EN-IFC-009). [trace: RFC 9293 §3.10.2; IFC 01 §3.6; design]
- **EN-TCP-009** (MUST) Errors MUST be reported with the codes of the error-mapping table. Mapping to host errno is
  owned by SCE/API (EN-IFC-015). [trace: RFC 9293 §3.9.1 (error responses), §3.8.3; RFC 1122 §4.2.3.9; RFC 5461 §4]
- **EN-TCP-010** (MUST) PUSH/MORE: XPT MUST set PSH on the last segment carrying data of a `send` without MORE, and
  treat MORE as a cork hint (hold sub-MSS data until uncorked or `TCP.CORK_MS`, default 200 ms). [trace: RFC 9293 §3.9.1 (PUSH), §3.7.4; RFC 1122 §4.2.2.2]
- **EN-TCP-017** (MUST) `recv` MUST transfer exclusive ownership (reference count 1) of the returned cells so the
  consumer may transform them in place (e.g., TLS in-place AEAD open); XPT MUST NOT retain references to delivered
  bytes. [trace: IFC 01 EN-IFC-008, EN-IFC-010; TLS 30 §15.1 (in-place decrypt expectation); design]
- **EN-TCP-018** (MUST) Events MUST be delivered only to the connection's owner (`TsiOpenReq.owner`); connections
  accepted from a listener inherit the listener's owner and `owner_ctx`. `DATA_AVAILABLE`/`SEND_SPACE` MAY be
  coalesced per connection; `PEER_FIN`, `RESET`, `ERROR`, `CLOSED` MUST NOT be coalesced or reordered relative to
  data of the same connection. [trace: IFC 01 EN-IFC-019, IF-07; design]
- **EN-TCP-019** (MUST) Per-connection credits MUST be independent: a consumer that does not `recv` or `recv_done` on
  one connection MUST NOT block IF-07 traffic of other connections. [trace: IFC 01 EN-IFC-020; ARCH 00 EN-ARCH-010]

### 3.3 TCP-to-TLS boundary (IF-07 with owner = TLS; Security Engineer to confirm)

TLS 1.3 runs on-device above TCP (ARCH D-06). Per IFC 01 OI-IFC-05 (arbitrated): IF-07 uses this document's
**pull** model; TLS (30) §15.1 `IF-TLS-TCP` maps as: `tcp_tx_data`=`send`, `tcp_rx_data`=`DATA_AVAILABLE`+`recv`,
`tcp_rx_credit`=`recv_done`, `tcp_tx_space`=`SEND_SPACE`, `tcp_established`/`tcp_rx_fin`/`tcp_reset` =
`CONNECTED`/`PEER_FIN`/`RESET`, `tcp_shutdown_wr`=`shutdown(WR)`, `tcp_abort`=`abort`,
`tcp_set_nodelay`=`setopt(NODELAY)`. TLS flow-control requirements and how XPT satisfies them:

| TLS requirement / expectation (30 §15.1) | XPT provision |
|---|---|
| EN-TLS-140: window reflects TLS free record-buffer space | EN-TCP-007: bytes stay charged until `recv_done`; TLS posts `recv_done` only as its record buffer frees |
| EN-TLS-141: arbitrary ciphertext fragmentation | EN-TCP-006: chain boundaries carry no meaning |
| Deadlock freedom: TLS needs a whole record before it can free anything | EN-TCP-016: rcvbuf of TLS-owned connections >= one max ciphertext record |
| In-order exactly-once delivery | EN-TCP-006, EN-TCP-011 |
| In-place decrypt on PBM buffers | EN-TCP-017 (exclusive ownership on `recv`) |
| TLS association before establishment; per-connection `tls_ctx` | `owner = TLS` and `owner_ctx` at `open`; inherited on accept (EN-TCP-018) |
| 0-RTT client needs data with SYN | Only with feature tag `TFO` (§12.8; OI-ARCH-17); otherwise TLS sends early data right after `CONNECTED` |
| Nagle/coalescing ownership (OI-TLS-01) | TLS owns record coalescing and its own flush timer (IF-17); XPT applies Nagle to ciphertext unless NODELAY; PUSH bypasses Nagle and cork (EN-TCP-013). TLS-owned connections default to NODELAY = on |
| Close: close_notify then FIN; truncation detection | TLS `send`s close_notify then `shutdown(WR)`; `PEER_FIN` before close_notify is a TLS-level truncation (TLS reports) |

- **EN-TCP-011** (MUST) XPT MUST NOT inspect or modify payload bytes of TLS-owned connections and MUST provide identical
  ordering and reliability guarantees to all owners. The send buffer of a TLS connection holds ciphertext, so
  retransmission never re-invokes crypto. [trace: RFC 9293 §2.2; RFC 8446 §1, §5 (TLS requires reliable in-order transport); ARCH D-06]
- **EN-TCP-012** (MUST) On RST, timeout or abort of a TLS-owned connection, XPT MUST deliver the `RESET`/`ERROR`
  event to TLS before freeing the TCB, and MUST complete any outstanding TLS ops on that connection with
  `ST_ABORTED`. [trace: RFC 8446 §6; IFC 01 IF-07 errors, EN-IFC-012]
- **EN-TCP-013** (MUST) A `send` with PUSH on any connection MUST bypass Nagle and cork delays for the data of that
  `send`. [trace: RFC 9293 §3.7.4, §3.9.1 (PUSH); design (TLS handshake latency)]
- **EN-TCP-016** (MUST) For `owner = TLS`, the effective receive buffer MUST be at least `TCP.TLS_MIN_RCVBUF` =
  16384 + 256 + 5 = 16645 bytes (one maximum TLS 1.3 ciphertext record, RFC 8446 §5.2), or the negotiated
  record_size_limit + 256 + 5 when TLS informs XPT via `setopt(RCVBUF)`; `open` with a smaller rcvbuf MUST be rounded
  up. Buffer accounting for this minimum uses payload bytes, not cell occupancy. [trace: RFC 8446 §5.2; RFC 8449 §4; TLS 30 EN-TLS-140; design (deadlock freedom)]

### 3.4 IF-07 UDP part (UDI)

Ops `udp_open`, `udp_connect`, `udp_sendto`, `udp_recvfrom`, `udp_join`, `udp_leave`, `udp_close`, event
`udp_event`, all with `ConnId` endpoints, exactly as IFC 01 IF-07. Detail in §14.

### 3.5 Platform interfaces consumed

| IF | Use by XPT | Requirement |
|---|---|---|
| IF-12 `rng` | ISN secret, timestamp-offset secret, demux hash key, ephemeral-port secrets and table seed, SYN-cookie secret, TFO cookie key (via KEY/CRY if SEC requires) | EN-TCP-530 |
| IF-16 `buf` | SOCK pool for send/receive buffering, TX pool for segment headers, CTRL pool for ACK/RST/SYN-ACK; `ref` for retransmit queue; `pressure[SOCK]` drives §15.2 | EN-TCP-500..505 |
| IF-17 `tmr` | Per-TCB timer slots and class timers (§13) | EN-TCP-420..426 |
| IF-18 `cfg` | `TCP.*`/`UDP.*` parameters and counters (§17) as CSRs in the XPT window | EN-TCP-560 |
| IF-19 `evt` | Exhaustion events, protocol violations on IF-04/IF-07 (EN-IFC-014) | EN-TCP-501 |
| IF-20 `trace` | Transaction taps on IF-07 and IF-04 (no payload; never TLS plaintext, which XPT never sees) | EN-TCP-020 |
| IF-21 `crp` | Reset / quiesce | EN-TCP-021 |

- **EN-TCP-020** (MUST) XPT MUST emit IF-20 trace records for IF-07 transactions and segment-level events (state
  changes, retransmissions, RTO/TLP fires) without payload bytes. [trace: IFC 01 EN-IFC-023, EN-IFC-026]
- **EN-TCP-021** (MUST) On IF-21 `quiesce_req`, XPT MUST stop accepting new IF-07 ops, complete outstanding ops with
  `ST_ABORTED`, SHOULD send RST on each synchronized TCP connection if the CTRL pool and link permit (so peers do not
  wait for R2), free all buffers it holds (EN-IFC-021) and then assert `quiesce_ack`. All connections are lost
  across XPT reset. [trace: IFC 01 EN-IFC-021; RFC 9293 §3.5.2 (reset generation); RFC 9293 §3.4.3 (quiet time after crash, see EN-TCP-152)]

## 4. Connection table

### 4.1 Objects

| Object | Count parameter | Proposed default | Contents |
|---|---|---|---|
| Connection-table entry (host-visible) | `N_SOCK` (ARCH 00 §7.5) | 64 (range 16-1024) | any TCP listener, TCP connection (full TCB) or UDP endpoint, any mix |
| Internal entries (owner = NET) | `TCP.INTERNAL_MAX` | 2 UDP per LIF (DHCPv4, DHCPv6) + `L3.DNS_INFLIGHT_MAX` UDP + 1 TCB | reserved, never usable by SCE/TLS (EN-L3-503) |
| Listener | (counts against `N_SOCK`) | - | local addr/port, backlog, accept queue of ConnIds |
| SYN cache entry | `TCP.SYNCACHE_MAX` | 2 x `N_SOCK` = 128 | compact embryonic state, §4.4 (not a socket) |
| TIME-WAIT entry | `TCP.TW_MAX` | 4 x `N_SOCK` = 256 | compact, §12.3 (not a socket) |

- **EN-TCP-050** (MUST) The connection table MUST be bounded by the parameters above; values are build-time maxima
  derived from `N_SOCK` that MGT may lower at runtime. Scaling `N_SOCK` within ARCH's 16-1024 range MUST NOT change
  any interface. Connections accepted but not yet `accept`ed count against `N_SOCK`. [trace: ARCH 00 §2, §7.5 (`N_SOCK`); design]

### 4.2 TCB contents (logical)

| Group | Fields |
|---|---|
| Identity | state, lif/zone, local addr/port, remote addr/port, owner (SCE/TLS/NET), owner_ctx, generation, route_hint |
| Send seq | ISS, SND.UNA, SND.NXT, SND.WND, SND.WL1, SND.WL2, SND.UP, SND.MAX (highest sent), MAX.SND.WND |
| Recv seq | IRS, RCV.NXT, RCV.WND, RCV.UP, RCV.ADV (right edge last advertised) |
| Options | snd_mss, rcv_mss, snd_wscale, rcv_wscale, sack_ok, ts_ok, TS.Recent, TS.Recent.Age, ts_offset, ecn_ok |
| RTT | SRTT, RTTVAR, RTO, rtt_min (windowed, for RACK), backoff count, Karn state |
| Loss detection | RACK.xmit_ts, RACK.end_seq, RACK.rtt, RACK.reo_wnd_mult, RACK.dsack_round, TLP.end_seq, TLP.is_retrans, sack scoreboard |
| CC | algo id, cwnd, ssthresh, recovery_point, prr_delivered, prr_out, recover_fs, CUBIC state (W_max, K, epoch_start, W_est, cwnd_prior), HyStart++ state |
| Buffers | send buffer chain + per-segment metadata (seq, len, xmit_ts, flags LOST/SACKED/RETRANS), receive buffer, out-of-order queue |
| Timers | 3 timer slots (§13): RTX-class, DELACK, LONG-class |
| Misc | keepalive cfg, user timeout, linger, error, flags (NODELAY, CORK, FIN_PENDING), counters |

### 4.3 Lookup and demultiplexing

```
tcp_demux(seg, lif):
  key = (lif-zone, dst_addr, dst_port, src_addr, src_port)
  h = keyed_hash(key, demux_secret) & (BUCKETS-1)          // secret from SEC, BUCKETS >= 2*(N_SOCK+INTERNAL_MAX+SYNCACHE_MAX+TW_MAX), power of 2
  if e = exact_match(bucket[h], key among {TCB, TIME-WAIT, SYN-cache}): return e
  if l = listener_match(lif, dst_addr, dst_port):          // specific address first, then wildcard
      return l
  return NONE                                              // -> RST generation per §5.4 (CLOSED state)
```

- **EN-TCP-060** (MUST) Demultiplexing MUST use the full 4-tuple plus zone; exact matches take precedence over
  listeners, and specific-address listeners over wildcard listeners. [trace: RFC 9293 §3.10.7.1-§3.10.7.3; RFC 1122 §4.2.2.18 (passive open, local address wildcard)]
- **EN-TCP-061** (MUST) The hash MUST be keyed with a per-boot secret from SEC so that remote hosts cannot force
  bucket collisions; worst-case chain length MUST be bounded (`TCP.BUCKET_DEPTH_MAX`, default 8; insertion beyond it
  fails as table-full). Algorithm choice (Toeplitz, SipHash or other) is delegated to HW/SEC (OI-TCP-05). [trace: RFC 4987 §2 (state-exhaustion attacks); design]
- **EN-TCP-062** (MUST) A local (address, port) pair MAY be shared by multiple TCBs only when their 4-tuples
  differ; binding a listener to an address/port already bound by another listener MUST fail with `ST_ADDR_IN_USE` unless REUSEADDR
  semantics defined by SCE/API apply (OI-TCP-02). [trace: RFC 9293 §3.4 (connection = socket pair), §3.9.1 OPEN]

### 4.4 SYN cache and SYN cookies

- **EN-TCP-070** (MUST) Passive opens MUST NOT allocate a full TCB on SYN. A SYN to a listener creates a SYN-cache
  entry {4-tuple, ISS, IRS, peer MSS, WS, SACK_OK, TS.Recent, ts_offset, retransmit count, timer}, and the
  SYN-ACK is sent from it. The full TCB is allocated when the third-segment ACK validates. [trace: RFC 4987 §3.3 (SYN cache); RFC 9293 §3.10.7.2]
- **EN-TCP-071** (MUST) When the SYN cache is full (or a per-listener share `TCP.SYNCACHE_PER_LISTENER` is exceeded)
  and `TCP.SYNCOOKIES` = AUTO (default), TCP MUST answer SYNs with SYN cookies instead of caching; ON forces
  cookies always, OFF drops the SYN (counted). [trace: RFC 4987 §3.6; design]
- **EN-TCP-072** (MUST) A SYN cookie ISS MUST be computed as: top 5 bits = time counter t (64 s period) mod 32;
  next 3 bits = MSS table index; low 24 bits = keyed PRF(secret, 4-tuple, t, IRS) truncated. If timestamps are
  negotiated, WS (4 bits), SACK_OK (1 bit) and ECN (1 bit) MUST be encoded in the low 6 bits of the TSval sent.
  Cookies older than 2 periods MUST be rejected. The MSS table is {536, 1220, 1340, 1400, 1440, 1460, 4312, 8960}. [trace: RFC 4987 §3.6 (encoding guidance); design]
- **EN-TCP-073** (MUST) SYN-ACK retransmission from the SYN cache MUST follow the RTO initial value and backoff
  (§10.1) up to `TCP.SYNACK_RETRIES` (default 5); entries are then freed silently. [trace: RFC 6298 §2.1, §5.5; RFC 9293 §3.8.3 (R2 for SYN >= 3 min, applies to active opens only)]

### 4.5 Accept queue

- **EN-TCP-075** (MUST) A completed passive connection MUST be placed in its listener's accept queue (bounded by the
  listener's backlog, <= `TCP.BACKLOG_MAX`, default 8) and counts against `N_SOCK`. If the accept queue or connection
  store is full when the handshake completes, TCP MUST discard the ACK and keep the SYN-cache entry (peer
  retransmits or the entry expires); `TCP.SYN_OVERFLOW` = DROP (default) | RST changes this to sending RST. [trace: RFC 9293 §3.10.7.2 (listen), §3.5.1; RFC 4987 §3.1; design]

### 4.6 Ephemeral port selection

```
// RFC 6056 Algorithm 4 (double-hash). table[] has TCP.PORT_TABLE_SIZE (default 256) u16 counters, zero-init.
select_ephemeral(local, remote, rport, proto):
  N = max - min + 1                                  // TCP.EPHEM_MIN..TCP.EPHEM_MAX
  offset = F(local, remote, rport, secret1)          // keyed PRF from SEC
  idx = G(local, remote, rport, secret2) mod PORT_TABLE_SIZE
  for count in 0 .. N-1:
    port = min + (offset + table[idx]) mod N
    table[idx] += 1
    if port not reserved and 4-tuple(local, port, remote, rport) unused (incl. TIME-WAIT, §12.3) : return port
  return ST_XPT_ADDR_NOT_AVAIL
```

- **EN-TCP-080** (MUST) Ephemeral ports for TCP active opens MUST be selected by RFC 6056 Algorithm 4 with secrets
  from SEC; UDP ephemeral ports (unconnected) MUST use RFC 6056 Algorithm 1 or 2 (random), since no remote is known. [trace: RFC 6056 §3.3.1, §3.3.2, §3.3.4]
- **EN-TCP-081** (MUST) The ephemeral range MUST be configurable; default 49152-65535. (RFC 6056 recommends
  1024-65535 for more entropy; the narrower IANA dynamic range is chosen to avoid colliding with host-registered
  service ports bound later. Listed as OI-TCP-12.) [trace: RFC 6056 §3.2; RFC 6335 §6]
- **EN-TCP-082** (MUST) Exhaustion MUST return `ST_XPT_ADDR_NOT_AVAIL` to the opener and increment a counter; it MUST NOT reuse
  a 4-tuple held by a TIME-WAIT entry unless §12.3 allows it. [trace: RFC 6056 §3.1; RFC 6191 §2]

## 5. TCP state machine

### 5.1 Diagram

```mermaid
stateDiagram-v2
  [*] --> CLOSED
  CLOSED --> LISTEN: passive OPEN / create listener
  CLOSED --> SYN_SENT: active OPEN / snd SYN
  LISTEN --> SYN_RCVD: rcv SYN / snd SYN,ACK (SYN-cache entry)
  LISTEN --> CLOSED: CLOSE
  SYN_SENT --> ESTABLISHED: rcv SYN,ACK (acceptable) / snd ACK
  SYN_SENT --> SYN_RCVD: rcv SYN (simultaneous open) / snd SYN,ACK
  SYN_SENT --> CLOSED: CLOSE, or rcv acceptable RST, or SYN R2 timeout
  SYN_RCVD --> ESTABLISHED: rcv ACK of SYN
  SYN_RCVD --> FIN_WAIT_1: CLOSE / snd FIN
  SYN_RCVD --> LISTEN: rcv RST (from passive open)
  SYN_RCVD --> CLOSED: rcv RST (from active open) / SYN-ACK retries exhausted
  ESTABLISHED --> FIN_WAIT_1: CLOSE / snd FIN
  ESTABLISHED --> CLOSE_WAIT: rcv FIN / snd ACK
  FIN_WAIT_1 --> FIN_WAIT_2: rcv ACK of FIN
  FIN_WAIT_1 --> CLOSING: rcv FIN / snd ACK
  FIN_WAIT_1 --> TIME_WAIT: rcv FIN+ACK of FIN / snd ACK
  FIN_WAIT_2 --> TIME_WAIT: rcv FIN / snd ACK
  CLOSING --> TIME_WAIT: rcv ACK of FIN
  CLOSE_WAIT --> LAST_ACK: CLOSE / snd FIN
  LAST_ACK --> CLOSED: rcv ACK of FIN
  TIME_WAIT --> CLOSED: 2MSL timeout
```

Any synchronized state goes to CLOSED on ABORT (send RST), on an acceptable RST (RFC 5961, §6.3), or on R2/user
timeout. SYN_RCVD reached from LISTEN lives in the SYN cache (§4.4); it is promoted to a full TCB on ESTABLISHED.

### 5.2 State/event table

Notation: "ok-seq" = segment passes the RFC 9293 acceptability test (§5.3 step 1), "ok-ack" = SND.UNA < SEG.ACK <= SND.NXT.

| # | State | Event | Action | Next | Trace |
|---|---|---|---|---|---|
| 1 | CLOSED | user OPEN passive | create listener | LISTEN | 9293 §3.10.1 |
| 2 | CLOSED | user OPEN active | pick ISS (§6.1), port (§4.6), route; snd SYN(MSS,WS,SACKOK,TS); arm RTO | SYN_SENT | 9293 §3.10.1 |
| 3 | CLOSED | any segment, no RST | snd RST (`<SEQ=SEG.ACK><CTL=RST>` if ACK set, else `<SEQ=0><ACK=SEG.SEQ+SEG.LEN><CTL=RST,ACK>`) rate-limited | CLOSED | 9293 §3.10.7.1 |
| 4 | CLOSED | RST | drop | CLOSED | 9293 §3.10.7.1 |
| 5 | LISTEN | RST | drop | LISTEN | 9293 §3.10.7.2 |
| 6 | LISTEN | ACK (no SYN) | if valid SYN cookie (§4.4) build TCB -> ESTABLISHED; else snd RST `<SEQ=SEG.ACK>` | LISTEN / ESTABLISHED | 9293 §3.10.7.2; 4987 §3.6 |
| 7 | LISTEN | SYN | SYN-cache entry or cookie; snd SYN,ACK | SYN_RCVD (cache) | 9293 §3.10.7.2 |
| 8 | LISTEN | user CLOSE | free listener; RST every SYN-cache entry and queued, unaccepted connection | CLOSED | 9293 §3.10.4 |
| 9 | SYN_SENT | ACK with SEG.ACK <= ISS or > SND.NXT (no RST) | snd RST `<SEQ=SEG.ACK>`, drop | SYN_SENT | 9293 §3.10.7.3 |
| 10 | SYN_SENT | RST with ok-ack | `ST_CONN_REFUSED` to owner, free | CLOSED | 9293 §3.10.7.3; 5961 §3.2 (SYN-SENT exception) |
| 11 | SYN_SENT | RST without ok-ack | drop | SYN_SENT | 9293 §3.10.7.3 |
| 12 | SYN_SENT | SYN,ACK ok-ack | IRS=SEG.SEQ, RCV.NXT=IRS+1, SND.UNA=SEG.ACK, process options, RTT sample, snd ACK | ESTABLISHED | 9293 §3.10.7.3 |
| 13 | SYN_SENT | SYN (no ACK) | IRS, snd SYN,ACK (same ISS) | SYN_RCVD | 9293 §3.10.7.3 |
| 14 | SYN_SENT | RTO | retransmit SYN with backoff; after SYN R2 (`TCP.SYN_R2_MS`, default 180 s, min 180 s) `ST_TIMEOUT` | SYN_SENT / CLOSED | 9293 §3.8.3; 6298 §5.5 |
| 15 | SYN_SENT | ICMP hard error | if `TCP.ICMP_HARD_IN_SYNSENT` (default ABORT) report and close | CLOSED | 1122 §4.2.3.9; 5461 §4.1 |
| 16 | SYN_SENT | user CLOSE / ABORT | free (no RST) | CLOSED | 9293 §3.10.4, §3.10.5 |
| 17 | SYN_RCVD | ACK ok-ack (incl. ACK of SYN) | allocate TCB (if cached), SND.WND=SEG.WND, enqueue to accept queue or signal CONNECTED | ESTABLISHED | 9293 §3.10.7.4 (fifth) |
| 18 | SYN_RCVD | ACK not ok-ack | snd RST `<SEQ=SEG.ACK>` | SYN_RCVD | 9293 §3.10.7.4 |
| 19 | SYN_RCVD | RST in window | passive: free entry, return to LISTEN; active: `ST_CONN_REFUSED` | LISTEN / CLOSED | 9293 §3.10.7.4 (second) |
| 20 | SYN_RCVD | SYN (retransmitted, same IRS) | resend SYN,ACK | SYN_RCVD | 9293 §3.10.7.4; 5961 §4.2 |
| 21 | SYN_RCVD | user CLOSE | snd FIN after promotion | FIN_WAIT_1 | 9293 §3.10.4 |
| 22 | ESTABLISHED | data / ACK | §5.3 processing | ESTABLISHED | 9293 §3.10.7.4 |
| 23 | ESTABLISHED | FIN in order | RCV.NXT += 1, snd ACK, PEER_FIN to owner | CLOSE_WAIT | 9293 §3.10.7.4 (eighth) |
| 24 | ESTABLISHED | user CLOSE | queue FIN after send data | FIN_WAIT_1 | 9293 §3.10.4 |
| 25 | any synchronized | RST exact (SEG.SEQ == RCV.NXT) | `ST_CONN_RESET` to owner, free (no TIME-WAIT) | CLOSED | 5961 §3.2; 9293 §3.10.7.4 |
| 26 | any synchronized | RST in window not exact | snd challenge ACK (rate-limited) | unchanged | 5961 §3.2 |
| 27 | any synchronized | SYN (any seq) | snd challenge ACK (rate-limited), drop | unchanged | 5961 §4.2; 9293 §3.10.7.4 (fourth) |
| 28 | any synchronized | ACK with SEG.ACK outside [SND.UNA - MAX.SND.WND, SND.NXT] | snd ACK, drop | unchanged | 5961 §5.2; 9293 §3.10.7.4 |
| 29 | any synchronized | user ABORT | snd RST `<SEQ=SND.NXT>`, flush queues, RESET to owner | CLOSED | 9293 §3.10.5 |
| 30 | any synchronized | R2 / user timeout | snd RST, `ST_TIMEOUT` | CLOSED | 9293 §3.8.3 |
| 31 | FIN_WAIT_1 | ACK of FIN | arm FIN_WAIT_2 timer only if owner has closed (orphaned) | FIN_WAIT_2 | 9293 §3.10.7.4; design (§12.1) |
| 32 | FIN_WAIT_1 | FIN, our FIN not ACKed | snd ACK | CLOSING | 9293 §3.10.7.4 (eighth) |
| 33 | FIN_WAIT_1 | FIN + ACK of our FIN | snd ACK, move to TIME-WAIT table | TIME_WAIT | 9293 §3.10.7.4 (eighth) |
| 34 | FIN_WAIT_1/2 | data | accept, deliver (half-close: peer may still send) unless owner closed reading | unchanged | 9293 §3.6.1 |
| 35 | FIN_WAIT_2 | FIN | snd ACK, TIME-WAIT | TIME_WAIT | 9293 §3.10.7.4 |
| 36 | FIN_WAIT_2 | FIN_WAIT_2 timeout (`TCP.FIN_WAIT2_MS`, default 60 s, orphan only) | free silently | CLOSED | design (Linux tcp_fin_timeout); 9293 §3.6 note on resource |
| 37 | CLOSING | ACK of FIN | TIME-WAIT | TIME_WAIT | 9293 §3.10.7.4 |
| 38 | CLOSE_WAIT | user CLOSE | queue FIN | LAST_ACK | 9293 §3.10.4 |
| 39 | CLOSE_WAIT | FIN retransmitted | snd ACK | CLOSE_WAIT | 9293 §3.10.7.4 |
| 40 | LAST_ACK | ACK of FIN | free, CLOSED event | CLOSED | 9293 §3.10.7.4 |
| 41 | TIME_WAIT | FIN retransmit | snd ACK, restart 2MSL | TIME_WAIT | 9293 §3.10.7.4 |
| 42 | TIME_WAIT | RST | drop (no assassination) | TIME_WAIT | 1337 §3 (fix F1); design |
| 43 | TIME_WAIT | SYN with acceptable new ISN/TS | reopen per §12.3 | SYN_RCVD | 9293 §3.10.7.4 (fourth) & 1122 §4.2.2.13; 6191 §2 |
| 44 | TIME_WAIT | 2MSL expiry | free entry | CLOSED | 9293 §3.6 |
| 45 | any | user SEND in CLOSE_WAIT/ESTABLISHED | queue | unchanged | 9293 §3.10.2 |
| 46 | any after CLOSE | user SEND | error "connection closing" | unchanged | 9293 §3.10.2 |

- **EN-TCP-100** (MUST) The TCP engine MUST implement every transition of the table in §5.2, and no others. [trace: RFC 9293 §3.3.2, §3.10]
- **EN-TCP-101** (MUST) Simultaneous open (row 13) and simultaneous close (row 32 -> CLOSING) MUST be supported. [trace: RFC 9293 §3.5, §3.6 (case 3); RFC 1122 §4.2.2.10]
- **EN-TCP-102** (MUST) RSTs generated by the engine MUST be rate-limited (`TCP.RST_RATE`, default 100/s, burst 20) and
  MUST NOT be sent in response to a RST. [trace: RFC 9293 §3.5.2; RFC 4987 §2 (backscatter); design]
- **EN-TCP-103** (MUST) A user CLOSE in SYN_RCVD (row 21) MUST be deferred until the TCB reaches ESTABLISHED or
  the queued data is sent, then send FIN. [trace: RFC 9293 §3.10.4]

### 5.3 Segment arrival (synchronized states)

```
tcp_rx(tcb, seg):                                  // RFC 9293 §3.10.7.4 order, with RFC 5961 / 7323 inserted
  // 0. Timestamps / PAWS (RFC 7323 §5.3)
  if tcb.ts_ok:
     if not seg.has_ts and not seg.RST: drop                                     // RFC 7323 §3.2
     if seg.has_ts and not seg.RST and TSval < TS.Recent and TS.Recent.Age < 24 days:
         if not acceptable_seq(seg): ...; send ACK; drop                         // PAWS
  // 1. sequence check
  if not acceptable_seq(seg):                       // 4-case test, RCV.WND==0 cases included
     if not seg.RST: send ACK (rate-limited dup-ACK)                             // RFC 9293 §3.10.7.4 first
     drop
  // 2. RST (RFC 5961 §3.2)
  if seg.RST:
     if seg.seq == RCV.NXT: abort(ST_CONN_RESET)  else: challenge_ack(); drop
  // 4. SYN (RFC 5961 §4.2)
  if seg.SYN: challenge_ack(); drop
  // 5. ACK
  if not seg.ACK: drop
  if seg.ack < SND.UNA - MAX.SND.WND or seg.ack > SND.NXT: send ACK; drop      // RFC 5961 §5.2
  if state == SYN_RCVD: -> ESTABLISHED (row 17)
  if SND.UNA < seg.ack: 
       rtt_sample(seg); free acked; SND.UNA = seg.ack; process SACK/DSACK (§10); rack_update(); cc_on_ack()
       restart/stop RTO (RFC 6298 §5.2-5.3); IF-04 nbr_confirm (rate-limited)
  else if dup-ACK conditions (RFC 5681 §2): dupack_count++ (non-SACK recovery only)
  update send window if SND.WL1 < seg.seq or (SND.WL1 == seg.seq and SND.WL2 <= seg.ack)   // RFC 9293 §3.10.7.4
  if tcb.ts_ok and seg.seq <= Last.ACK.sent < seg.seq + seg.len (+FIN): TS.Recent = TSval   // RFC 7323 §4.3
  state transitions for ACK of FIN (rows 31, 37, 40)
  // 6. URG: record RCV.UP (§8.6)
  // 7. text: in-order -> receive buffer, RCV.NXT += len; out-of-order -> OOO queue (bounded), immediate ACK with SACK
  // 8. FIN (only once in order): RCV.NXT += 1, ACK, PEER_FIN; transitions rows 23, 32, 33, 35
  schedule ACK per §8.4
```

- **EN-TCP-110** (MUST) Segment processing MUST follow the order of RFC 9293 §3.10.7.4 with RFC 5961 and RFC 7323
  checks inserted as in the pseudocode; the TCP checksum MUST be verified (or hardware status accepted) before any
  processing. [trace: RFC 9293 §3.1 (checksum), §3.10.7.4; RFC 5961 §3-§5; RFC 7323 §5.3]
- **EN-TCP-111** (MUST) The segment acceptability test MUST implement the four cases of RFC 9293 (zero/non-zero
  length x zero/non-zero window), and when RCV.WND is zero MUST still process valid ACKs, URG and RST. [trace: RFC 9293 §3.4 (acceptability table), §3.10.7.4]
- **EN-TCP-112** (MUST) Segments carrying data beyond the right window edge MUST be trimmed, not dropped wholesale,
  keeping the in-window part. [trace: RFC 9293 §3.10.7.4 (first); RFC 1122 §4.2.2.20(b)]
- **EN-TCP-113** (MUST) Out-of-order segments MUST be queued (bounded by `TCP.OOO_SEGS_MAX`, default 32 per
  connection, and by receive buffer space) and SHOULD be coalesced; when a hole is filled, the in-order run is
  delivered at once. [trace: RFC 9293 §3.10.7.4 (seventh), §3.4; RFC 1122 §4.2.2.20(g)]
- **EN-TCP-114** (MUST) Segments to a closed port, and with source/destination address broadcast or multicast, MUST
  be dropped without RST. [trace: RFC 1122 §4.2.3.10; RFC 9293 §3.9.2.1 (broadcast/multicast)]

## 6. Sequence space, ISN, and RFC 5961

### 6.1 ISN generation

```
ISN = M + F(localip, localport, remoteip, remoteport, isn_secret)      // RFC 6528 §3
  M = 4-microsecond clock (32-bit, wraps), from device timebase
  F = keyed PRF (SEC block, >= 128-bit key from CSPRNG at boot); output 32 bits
```

- **EN-TCP-150** (MUST) ISNs MUST be generated by the RFC 6528 algorithm above. [trace: RFC 6528 §3; RFC 9293 §3.4.1]
- **EN-TCP-151** (MUST) `isn_secret` MUST be generated from the SEC CSPRNG at boot and MUST NOT be exposed via
  any interface; it SHOULD be rotated only at boot to keep RFC 6528 monotonicity per 4-tuple. [trace: RFC 6528 §3, §4]
- **EN-TCP-152** (MUST) After a reboot, TCP MUST protect against reuse of old sequence numbers either by observing
  the RFC 9293 quiet time (no segments for MSL after boot, `TCP.BOOT_QUIET` = ON) or, by default (OFF), by relying on
  the RFC 6528 clock-driven ISN plus timestamps/PAWS. The default is a documented deviation from the quiet-time
  recommendation (OI-TCP-09). [trace: RFC 9293 §3.4.3; RFC 1122 §4.2.2.15; RFC 6528 §3; RFC 7323 §5]

### 6.2 Timestamp offsets

- **EN-TCP-155** (MUST) TSval MUST be derived from a 1 ms clock (`TCP.TS_HZ` = 1000) plus a per-connection offset
  `ts_offset = F(localip, remoteip, ts_secret)` so that it does not reveal uptime and is monotonic per 4-tuple. [trace: RFC 7323 §5.4 (clock 1 ms-1 s), Security/Privacy considerations (random offset); RFC 6191 §2 (monotonic per host pair helps TIME-WAIT reuse)]

### 6.3 RFC 5961 protections

- **EN-TCP-160** (MUST) RST acceptance: in synchronized states, a RST MUST reset the connection only if SEG.SEQ ==
  RCV.NXT; if in window but not exact, TCP MUST send a challenge ACK `<SEQ=SND.NXT><ACK=RCV.NXT><CTL=ACK>` and drop;
  otherwise drop silently. [trace: RFC 5961 §3.2]
- **EN-TCP-161** (MUST) Any SYN received in a synchronized state MUST elicit a challenge ACK and be dropped,
  regardless of its sequence number. [trace: RFC 5961 §4.2; RFC 9293 §3.10.7.4 (fourth)]
- **EN-TCP-162** (MUST) ACK acceptance: segments with SEG.ACK outside [SND.UNA - MAX.SND.WND, SND.NXT] MUST be dropped
  after sending an ACK. [trace: RFC 5961 §5.2]
- **EN-TCP-163** (MUST) Challenge ACKs MUST be rate-limited **per connection** (`TCP.CHALLENGE_ACK_PER_CONN`, default
  10 per 5 s) and MAY additionally be limited device-wide only with a randomized limit; a deterministic
  device-wide counter MUST NOT be used because it creates an off-path side channel (CVE-2016-5696). [trace: RFC 5961 §7 (rate limit), §10 (security considerations); design]

## 7. TCP options

- **EN-TCP-180** (MUST) TCP MUST correctly skip any option it does not recognize using its length byte, MUST handle
  options in any order and any segment, and MUST discard (or reset, per RFC 9293) segments whose option length
  is malformed (length < 2 or exceeding the header). [trace: RFC 9293 §3.1 (options), §3.2; RFC 1122 §4.2.2.5]
- **EN-TCP-181** (MUST) MSS: TCP MUST send the MSS option on every SYN and SYN-ACK and MUST NOT send it on other
  segments; value per §9. [trace: RFC 9293 §3.7.1; RFC 6691 §2]
- **EN-TCP-182** (MUST) Window Scale: TCP MUST offer WS on active SYN (shift `rcv_wscale` = smallest value such that
  65535 << shift >= rcv buffer max, <= 14) and on SYN-ACK only if the peer's SYN carried WS; scaling applies only
  if both SYN and SYN-ACK carried it. Received shift values > 14 MUST be treated as 14. The window field in SYN and
  SYN-ACK segments is never scaled. [trace: RFC 7323 §2.2, §2.3]
- **EN-TCP-183** (MUST) SACK: TCP MUST send SACK-Permitted in SYN (and in SYN-ACK only if received); when enabled, it
  MUST generate SACK blocks on every ACK while out-of-order data is held, first block containing the most recently
  received segment, repeating up to 3 (with TS) or 4 most recent blocks. [trace: RFC 2018 §3, §4]
- **EN-TCP-184** (SHOULD) D-SACK SHOULD be generated for received duplicates and used (on receipt) for
  RACK reordering window adaptation and spurious-retransmission undo. [trace: RFC 2883 §4; RFC 8985 §6.2 (reo_wnd adaptation via DSACK)]
- **EN-TCP-185** (MUST) Timestamps: TCP MUST offer TSopt in SYN, and if both SYNs carry it MUST include TSopt in
  every non-RST segment; when negotiated, received non-RST segments without TSopt SHOULD be dropped silently; when
  not negotiated, received TSopts MUST be ignored. [trace: RFC 7323 §3.2]
- **EN-TCP-186** (MUST) TS.Recent and TSecr MUST be maintained per RFC 7323 §4.3, and PAWS MUST be applied per §5.3,
  including the 24-day TS.Recent invalidation. [trace: RFC 7323 §4.3, §5.3, §5.5]
- **EN-TCP-187** (MUST) Option sets MUST be configurable per socket (WS, SACK, TS can each be disabled) for
  interoperability testing; defaults all on. [trace: RFC 7323 §2.2, §3.2; RFC 2018 §2 (optional extensions); design]
- **EN-TCP-188** (MAY) ECN MAY be negotiated per RFC 3168 (`TCP.ECN` = OFF | PASSIVE (default: accept if peer
  requests) | ON). When negotiated, CE marks MUST trigger the CC response of §11 once per RTT. [trace: RFC 3168 §6.1; RFC 8311 §4]

## 8. Data transfer

### 8.1 Buffers and windows

Packet memory is shared: `PKT_MEM_SIZE` = 2 MiB on-chip at baseline (ARCH 00 §7.1) holds RX/TX frames, socket
buffers and TLS record buffers. Socket buffer sizes are therefore **limits, not reservations**: cells are taken
from the PBM SOCK pool on demand and returned when acknowledged/consumed. Proposed values (budget OI-TCP-01):

| Parameter | 1GbE baseline (2 MiB) | `10G` (external DRAM assumed) | Rationale |
|---|---|---|---|
| `TCP.SNDBUF_DEFAULT` / `TCP.RCVBUF_DEFAULT` | 32 KiB / 32 KiB | 128 KiB / 128 KiB | 32 KiB ~ BDP of 1 Gb/s x 250 us (LAN); TLS minimum EN-TCP-016 still holds |
| `TCP.SNDBUF_MAX` / `TCP.RCVBUF_MAX` | 256 KiB | 2 MiB | 256 KiB ~ 1 Gb/s x 2 ms; 2 MiB ~ 10 Gb/s x 1.6 ms |
| `TCP.SOCK_POOL_BYTES` (SOCK pool share) | TBD by MEM (proposal ~1 MiB of 2 MiB) | TBD | worst case 64 x 64 KiB = 4 MiB overcommits 2 MiB by design; §15.2 pressure states govern |
| Resulting `rcv_wscale` (EN-TCP-182) | 3 | 6 | 65535 << 3 >= 256 KiB; 65535 << 6 >= 2 MiB |

- **EN-TCP-205** (MUST) Buffer accounting MUST charge each connection for the PBM cell bytes it holds (cell
  occupancy, `CELL_SIZE` granularity), not only payload bytes, so that small segments cannot exhaust the pool while
  appearing within the window. To bound the overhead XPT MAY coalesce small in-order segments into full cells; this
  is an EN-ARCH-006 copy point ("TCP coalescing of small writes/segments") and MUST be listed as such. [trace: ARCH 00 EN-ARCH-006, §7.2; design (truesize accounting)]

- **EN-TCP-210** (MUST) The advertised receive window MUST equal free receive buffer space (rounded down to a
  multiple of 2^rcv_wscale), and TCP SHOULD NOT shrink the window (move the right edge left); when space is short it
  MUST instead stop advancing the right edge. [trace: RFC 9293 §3.8.6; RFC 7323 §2.4 (rounding)]
- **EN-TCP-211** (MUST) TCP MUST be robust to a peer that shrinks its window: data already sent beyond the new right
  edge stays in the retransmit queue and is not counted as lost. [trace: RFC 9293 §3.8.6; RFC 1122 §4.2.2.16]
- **EN-TCP-212** (MUST) Receiver SWS avoidance: the right window edge MUST only be advanced when the increase is at
  least min(RCV.BUFF/2, Eff.snd.MSS). [trace: RFC 9293 §3.8.6.2.2; RFC 1122 §4.2.3.3]
- **EN-TCP-213** (MUST) Sender SWS avoidance: data is sent when a full SMSS can be sent, or when PUSHed (or
  NODELAY) and all queued data can be sent, or when at least Fs=1/2 of the max window seen can be sent, or on the
  override timer (`TCP.SWS_OVERRIDE_MS`, default 200 ms). [trace: RFC 9293 §3.8.6.2.1; RFC 1122 §4.2.3.4]
- **EN-TCP-214** (MAY) Receive buffer auto-tuning MAY grow `rcvbuf` up to `TCP.RCVBUF_MAX` based on measured
  delivery rate x RTT, subject to pool pressure; the initial wscale MUST be computed from the maximum so growth is
  possible. [trace: design; RFC 7323 §2.2 (shift fixed at SYN)]

### 8.2 Nagle

- **EN-TCP-220** (MUST) The Nagle algorithm MUST be implemented and enabled by default: while unacknowledged data is
  outstanding, a sub-SMSS segment is held until all outstanding data is acknowledged or a full SMSS accumulates. It
  MUST be disable-able per connection (NODELAY). [trace: RFC 9293 §3.7.4; RFC 896; RFC 1122 §4.2.3.4]

### 8.3 Zero window and persist

- **EN-TCP-225** (MUST) When the peer advertises a zero window and data is queued, TCP MUST arm the persist timer
  (initial RTO, exponential backoff capped at `TCP.PERSIST_MAX_MS`, default 60 s) and send 1-byte zero-window
  probes; probe failures MUST NOT by themselves close the connection as long as the peer ACKs them. [trace: RFC 9293 §3.8.6.1; RFC 1122 §4.2.2.17]
- **EN-TCP-226** (MAY) Under resource exhaustion (§15.2 pressure state CRITICAL), TCP MAY abort connections that have
  been in persist condition longer than `TCP.PERSIST_ABORT_MS` (default 0 = never), reporting `ST_TIMEOUT`. [trace: RFC 6429 §2]

### 8.4 Delayed ACK and ACK generation

- **EN-TCP-230** (MUST) TCP MUST ACK at least every second full-sized segment received and MUST NOT delay an ACK
  more than `TCP.DELACK_MS` (default 40 ms; MUST be < 500 ms). [trace: RFC 9293 §3.8.6.3; RFC 5681 §4.2; RFC 1122 §4.2.3.2]
- **EN-TCP-231** (MUST) TCP MUST send an immediate ACK when: an out-of-order segment arrives, a segment fills all or
  part of a hole, a FIN arrives, a window update after zero window is due, or a segment arrives with sequence < RCV.NXT
  (duplicate, with D-SACK). [trace: RFC 5681 §4.2; RFC 2883 §4; RFC 9293 §3.8.6.3]
- **EN-TCP-232** (SHOULD) TCP SHOULD send ACKs immediately (quick-ACK) for the first `TCP.QUICKACK_SEGS` (default 16)
  segments of a connection and after an idle period, to avoid stalling the peer's slow start. [trace: design; RFC 5681 §4.2 ("SHOULD ... not delay" guidance)]
- **EN-TCP-233** (MUST) Window updates (no data) MUST be sent when the right edge advances by >= 2*RMSS or by
  RCV.BUFF/2 after the consumer frees buffer (EN-TCP-007). [trace: RFC 9293 §3.8.6.2.2]

### 8.5 Segmentation (transmit)

- **EN-TCP-240** (MUST) The TX scheduler MUST form segments of at most Eff.snd.MSS (§9) bytes of payload, limited by
  min(cwnd - pipe, SND.UNA + SND.WND - SND.NXT) and by the TX pacing/rate limit if configured. [trace: RFC 9293 §3.7, §3.8.6; RFC 5681 §3; RFC 6675 §5 (pipe)]
- **EN-TCP-241** (SHOULD) TCP SHOULD pace transmissions at rate = k x cwnd / SRTT (k = 2 in slow start, 1.2 in
  congestion avoidance) when the hardware TX scheduler supports it, to avoid line-rate bursts into shallow switch
  buffers at 1/10 GbE. [trace: design (no RFC mandates pacing; hardware support is OI-TCP-06)]
- **EN-TCP-242** (MAY) Large-send segmentation (one TSI write split into many segments by hardware) MAY be
  implemented inside the device; it MUST produce exactly the segments the scheduler would have produced in
  software. Hardware/firmware split is OI-TCP-06. [trace: design]

### 8.6 Urgent data

- **EN-TCP-245** (MUST) TCP MUST accept urgent pointers of any length and MUST interpret SEG.UP as pointing to the
  octet following the urgent data. Urgent data is delivered inline (never out of band); TSI reports the urgent mark
  as `TsiInfo.urg_offset` and the `URG_MARK` recv flag. TCP MUST NOT send urgent data on TLS sockets; on plain sockets sending URG is
  supported only if SCE/API exposes it (OI-TCP-02). [trace: RFC 9293 §3.8.5; RFC 6093 §4, §5; RFC 1122 §4.2.2.4]

## 9. MSS, PMTU and PLPMTUD

```
adv_mss  = lif_mtu - (IPv4 ? 40 : 60)                                  // MSS option we send
snd_mss  = peer_mss_option or (IPv4 ? 536 : 1220)                     // if absent
Eff.snd.MSS = min(snd_mss + 20, pmtu - ip_hdr_len) - tcp_hdr_len_with_options - ip_options_len
```

- **EN-TCP-260** (MUST) The MSS sent MUST be the LIF MTU minus fixed IP and TCP headers (40 IPv4, 60 IPv6) and MUST
  NOT include options; if the peer sends no MSS option, 536 (IPv4) or 1220 (IPv6) MUST be assumed. [trace: RFC 9293 §3.7.1; RFC 6691 §2; RFC 8200 §5, §8.3]
- **EN-TCP-261** (MUST) The effective send MSS MUST be recomputed on every PMTU change (IF-04 `icmp_ind(PKT_TOO_BIG)`
  after validation per §12.5), and `MSS_CHANGED` raised to the owner. Segments already queued are re-segmented on
  retransmission. [trace: RFC 9293 §3.7.2, §3.7.3; RFC 1191 §6.4; RFC 8201 §5.4]
- **EN-TCP-262** (MUST) All TCP segments MUST be sent with DF (IPv4); TCP MUST NOT request L3 fragmentation. [trace: RFC 9293 §3.7.2; RFC 1191 §3]
- **EN-TCP-263** (SHOULD) TCP SHOULD implement Packetization Layer PMTUD (RFC 4821) as a complement to ICMP-based
  PMTUD: (a) black-hole detection: after `TCP.PLPMTU_BH_RTOS` (default 2) consecutive RTOs of full-size segments with
  no PTB, reduce Eff.snd.MSS to `TCP.PLPMTU_BASE_MSS` (default 1024 v4 / 1220 v6 minus headers as computed); (b) probing:
  in congestion avoidance, send one probe segment of a larger size (binary search up to the LIF MTU) at most once per
  `TCP.PLPMTU_PROBE_INTERVAL_S` (default 600 s); a probe loss MUST NOT be treated as congestion. [trace: RFC 4821 §7, §7.5, §7.6.2; RFC 9293 §3.7.2; RFC 8899 (§5 state machine as design reference; DPLPMTUD for UDP is an application function, §14)]
- **EN-TCP-264** (MUST) IF-07 `status` (`TsiInfo.pmtu`, `snd_mss`) and `udp_event(PMTU_CHANGED)` MUST expose the current PMTU and Eff.snd.MSS. [trace: RFC 8085 §3.2; RFC 1191 §6.4 (inform upper layers)]

## 10. Loss detection and retransmission

Loss detection layers: (1) RACK-TLP (RFC 8985) is the primary detector when SACK is negotiated; (2) the
DupThresh/NewReno partial-ACK logic (RFC 5681, RFC 6582) is used when SACK is not negotiated; (3) the RTO (RFC 6298)
is the backstop in all cases. Retransmissions are sent from the send buffer by reference (EN-IFC-009); no copy.

### 10.1 Retransmission timeout (RFC 6298)

```
on first RTT sample R:      SRTT = R; RTTVAR = R/2; RTO = SRTT + max(G, 4*RTTVAR)
on subsequent sample R':    RTTVAR = (1 - 1/4)*RTTVAR + 1/4*|SRTT - R'|; SRTT = (1 - 1/8)*SRTT + 1/8*R'
                            RTO = SRTT + max(G, 4*RTTVAR); RTO = clamp(RTO, TCP.RTO_MIN_MS, TCP.RTO_MAX_MS)
G = timer granularity (IF-17: 10 us baseline); initial RTO = TCP.RTO_INIT_MS (1000)
on RTO expiry:              retransmit earliest unacked segment; RTO = min(2*RTO, RTO_MAX) (backoff); restart timer
                            cc_on_rto(); RACK: mark all outstanding not-SACKed segments sent before now-RTO as lost
on ACK of new data:         restart timer with current RTO (RFC 6298 §5.3); clear backoff after a valid sample
```

- **EN-TCP-280** (MUST) XPT MUST compute SRTT, RTTVAR and RTO per RFC 6298 §2 with initial RTO 1 s (`TCP.RTO_INIT_MS`).
  [trace: RFC 6298 §2; RFC 9293 §3.8.1]
- **EN-TCP-281** (SHOULD) `TCP.RTO_MIN_MS` defaults to 1000 ms per RFC 6298 §2.4. It MAY be configured down to 200 ms
  for LAN deployments; a lower default is a deviation tracked as OI-TCP-08. [trace: RFC 6298 §2.4; RFC 8961 §4 (RTO guidance allows other floors with justification)]
- **EN-TCP-282** (MUST) `TCP.RTO_MAX_MS` MUST be >= 60 s (default 60 s). Backoff MUST double the RTO on each
  expiry. [trace: RFC 6298 §2.5, §5.5]
- **EN-TCP-283** (MUST) RTT samples MUST NOT be taken from retransmitted segments unless the timestamp option
  disambiguates them (Karn's algorithm); with timestamps, samples come from TSecr of ACKs that advance SND.UNA. At
  least one sample per RTT MUST be taken. [trace: RFC 6298 §3; RFC 7323 §4.1, §4.2]
- **EN-TCP-284** (MUST) Timer management MUST follow RFC 6298 §5: start when data is sent and the timer is not
  running; stop when all data is acknowledged; restart on ACK of new data. [trace: RFC 6298 §5.1-§5.3]
- **EN-TCP-285** (MUST) If the SYN or SYN-ACK was retransmitted and the RTT was not measured, the RTO MUST be reset to
  3 s when data transmission begins. [trace: RFC 6298 §5.7]

### 10.2 RACK-TLP (RFC 8985)

Per-segment metadata in the retransmit queue: `xmit_ts` (most recent transmission time), `end_seq`, flags SACKED,
LOST, RETRANSMITTED. Connection state: `RACK.xmit_ts`, `RACK.end_seq`, `RACK.rtt`, `RACK.min_RTT`, `RACK.reo_wnd`,
`RACK.reo_wnd_mult`, `RACK.dsack_round`, `TLP.end_seq`, `TLP.is_retrans`, `TLP.max_ack_delay` (default 200 ms,
the worst-case delayed-ACK timer WCDelAckT of RFC 8985 §7.2).

```
rack_update(acked or newly SACKed segment s):              // RFC 8985 §6.2 step 2
  rtt = now - s.xmit_ts
  if s.RETRANSMITTED and (rtt < RACK.min_RTT or (ts_ok and TSecr predates s.xmit_ts)): return   // ambiguous
  if sent_after(s.xmit_ts, s.end_seq, RACK.xmit_ts, RACK.end_seq):
     RACK.rtt = rtt; RACK.xmit_ts = s.xmit_ts; RACK.end_seq = s.end_seq

rack_reo_wnd():                                            // RFC 8985 §6.2 step 4
  if not RACK.reordering_seen and (in_recovery or sacked_segment_count >= 3 /*DupThresh*/): return 0
  return min(RACK.reo_wnd_mult * RACK.min_RTT / 4, SRTT)

rack_detect_loss():                                        // RFC 8985 §6.2 step 5
  timeout = 0
  for s in retransmit_queue where not SACKED and not LOST, in xmit_ts order:
     if sent_after(RACK.xmit_ts, RACK.end_seq, s.xmit_ts, s.end_seq):
        remaining = s.xmit_ts + RACK.rtt + rack_reo_wnd() - now
        if remaining <= 0: s.LOST = true            // eligible for retransmission
        else: timeout = max(remaining, timeout)
  if timeout: arm RTX-class slot as REO_TIMER(timeout)

tlp_schedule():                                            // RFC 8985 §7.2
  if SRTT valid: PTO = 2*SRTT; if FlightSize == 1 segment: PTO += TLP.max_ack_delay
  else PTO = 1 s
  PTO = min(PTO, time remaining until RTO); arm RTX-class slot as PTO
on PTO expiry:                                             // RFC 8985 §7.3
  if new data allowed by rwnd: send one new MSS segment else retransmit highest-seq segment
  TLP.end_seq = SND.NXT; TLP.is_retrans = (retransmitted); re-arm RTO
```

- **EN-TCP-290** (MUST) When SACK is negotiated, XPT MUST use RACK-TLP as its loss detection algorithm, including
  time-based loss marking with a reordering window, DSACK-driven reordering window adaptation, reordering timer, and
  Tail Loss Probe, as specified in RFC 8985 §6-§8. [trace: RFC 8985 §3, §6, §7, §8]
- **EN-TCP-291** (MUST) Per-segment transmit timestamps MUST have resolution <= 1 ms (baseline: IF-17 `now()` at 1 us
  granularity truncated to 10 us) and MUST be updated on every (re)transmission. [trace: RFC 8985 §4 (requirements: per-segment xmit time); design]
- **EN-TCP-292** (MUST) Lost segments detected by RACK MUST enter fast recovery (once per round) and be
  retransmitted according to the congestion controller's sending rate (PRR, §11.4). [trace: RFC 8985 §9.3 (interaction with CC); RFC 6937 §3]
- **EN-TCP-293** (MUST) TLP loss detection: if the ACK for the TLP indicates the probe repaired a single loss
  (TLP.is_retrans and DSACK for TLP.end_seq not received), XPT MUST invoke one congestion response (cc_on_loss).
  [trace: RFC 8985 §7.4]
- **EN-TCP-294** (MUST) Without SACK, XPT MUST use DupThresh = 3 duplicate ACKs to enter fast retransmit/fast recovery
  and RFC 6582 NewReno partial-ACK handling, with RFC 3042 Limited Transmit. TLP MAY still be used. [trace: RFC 5681 §3.2; RFC 6582 §3.2; RFC 3042 §2; RFC 8985 §7 (TLP without SACK not required)]
- **EN-TCP-295** (MUST) XPT MUST NOT discard SACKed data from the send buffer before it is cumulatively
  acknowledged (receiver may renege). On RTO, the SACK scoreboard MUST be cleared. [trace: RFC 2018 §8; RFC 6675 §5.1]
- **EN-TCP-296** (MUST) XPT as receiver MUST NOT renege on SACKed data except under §15.2 CRITICAL pressure; when it
  does, it MUST discard whole out-of-order runs and stop reporting them. [trace: RFC 2018 §8; design]
- **EN-TCP-297** (SHOULD) Spurious retransmission detection SHOULD be implemented using DSACK and timestamps, and
  SHOULD undo the congestion response when a retransmission is shown spurious (CUBIC §11.3 undo; NewReno restore of
  cwnd/ssthresh). F-RTO MAY be used for RTO spuriousness. [trace: RFC 2883 §5; RFC 3522 (Eifel detection); RFC 4015 (Eifel response); RFC 5682 (F-RTO); RFC 9438 §4.9]

## 11. Congestion control

### 11.1 Framework and hardware/firmware split

Congestion control is per connection, selected at `open` (`cc_algo`) from {NewReno, CUBIC}; default
`TCP.CC_DEFAULT` = CUBIC. Module interface (internal to XPT, not an IFC interface):

```
cc_init(tcb)                         // cwnd = IW, ssthresh = TCP.SSTHRESH_INIT (infinite)
cc_on_ack(tcb, bytes_newly_acked, rtt_sample, in_recovery, app_limited)
cc_on_loss_event(tcb)                // first loss of a round (RACK, DupThresh or TLP repair): enter recovery
cc_on_recovery_exit(tcb)
cc_on_rto(tcb)                       // cwnd = loss window
cc_on_ecn_ce(tcb)                    // once per RTT, same as loss_event without retransmission
cc_on_idle_restart(tcb)
cc_undo(tcb)                         // spurious detection (EN-TCP-297)
```

Split (ARCH 00 §4: "congestion control computations firmware"; EN-ARCH-004: no CPU per packet in established
state): the **RTL fast path** performs per-ACK byte accounting (bytes acked, FlightSize/pipe, PRR counters),
RACK marking, and enforces `cwnd` as a register; the **firmware** recomputes `cwnd` targets on events (loss, RTO, ECN,
recovery exit) and at most once per `TCP.CC_FW_PERIOD` (default: once per SRTT, min 1 ms) per connection, writing
`cwnd_target` and a per-ACK increment (`incr_per_acked_byte`) the RTL applies between updates. Behavior MUST equal
per-ACK RFC behavior within one RTT of granularity.

- **EN-TCP-330** (MUST) XPT MUST implement NewReno (RFC 5681 + RFC 6582) and CUBIC (RFC 9438); both selectable per
  connection; default `TCP.CC_DEFAULT` = CUBIC. [trace: RFC 5681 §3; RFC 6582 §3; RFC 9438 §4; Project Lead requirement]
- **EN-TCP-331** (MUST) The hardware/firmware split above MUST NOT change observable sending behavior beyond one
  `TCP.CC_FW_PERIOD` of lag in cwnd growth; cwnd reductions (loss, RTO, ECN) MUST take effect before the next
  transmission. [trace: ARCH 00 §4, EN-ARCH-003, EN-ARCH-004; RFC 5681 §3.1 (reduction on loss)]
- **EN-TCP-332** (SHOULD) Alternatives (e.g. BBR, which has no RFC) MAY be added later as additional `cc_algo` values
  without changing IF-07 (minor version). [trace: design; IFC 01 §3.11]

### 11.2 Common rules

- **EN-TCP-335** (MUST) Initial window: `IW = min(10*SMSS, max(2*SMSS, 14600))` (`TCP.IW_SEGS` = 10, configurable
  down to the RFC 5681 value `IW = 2..4 SMSS`). IW10 follows experimental RFC 6928; this is a documented choice
  (OI-TCP-10). Loss window after RTO = 1 SMSS. [trace: RFC 6928 §2; RFC 5681 §3.1]
- **EN-TCP-336** (MUST) Slow start MUST increase cwnd by min(N, SMSS) per ACK, where N is bytes newly acknowledged
  (appropriate byte counting with L = 1 SMSS); slow start applies while cwnd < ssthresh. [trace: RFC 5681 §3.1; RFC 3465 §2.1]
- **EN-TCP-337** (MUST) On RTO, ssthresh MUST be set by the algorithm's decrease rule (NewReno: max(FlightSize/2,
  2*SMSS)) unless the RTO is a repeat of the same loss, and cwnd MUST be set to 1 SMSS. [trace: RFC 5681 §3.1 eq. (4); RFC 9438 §4.8]
- **EN-TCP-338** (MUST) After an idle period longer than RTO, cwnd MUST be reduced to min(cwnd, RW) where RW =
  min(IW, cwnd) (restart window). RFC 7661 New-CWV MAY replace this (`TCP.CWV` = RFC5681 | RFC7661). [trace: RFC 5681 §4.1; RFC 7661 §4]
- **EN-TCP-339** (MUST) cwnd MUST NOT grow while the connection is application-limited or receive-window-limited
  (cwnd validation). [trace: RFC 9438 §5 (application-limited flows discussion); RFC 7661 §4.3; RFC 5681 §4.1]
- **EN-TCP-340** (SHOULD) Hybrid Slow Start (HyStart++) SHOULD be used with both algorithms to exit slow start on RTT
  increase. [trace: RFC 9406 §4]

### 11.3 NewReno and CUBIC

NewReno (RFC 5681/6582) congestion avoidance: `cwnd += SMSS*SMSS/cwnd` per ACK (byte-counted: +SMSS per cwnd bytes
acked). Loss event: `ssthresh = max(FlightSize/2, 2*SMSS)`; recovery per §11.4; exit: `cwnd = ssthresh`.

CUBIC (RFC 9438), constants `C = 0.4`, `beta_cubic = 0.7`, `alpha_cubic = 3*(1-beta)/(1+beta)`:

```
on loss event:   W_max = cwnd (segments); if fast_convergence and W_max < W_last_max: W_last_max = W_max; W_max = W_max*(1+beta)/2
                 else W_last_max = W_max
                 ssthresh = max(cwnd*beta_cubic, 2*SMSS); cwnd_prior = cwnd; K = cbrt(W_max*(1-beta_cubic)/C); epoch_start = 0
in CA, per firmware update (EN-TCP-331):
  if epoch_start == 0: epoch_start = now; W_est = cwnd (after recovery); 
  t = now - epoch_start
  W_cubic(t) = C*(t - K)^3 + W_max
  target = clamp(W_cubic(t + RTT), cwnd, 1.5*cwnd)
  W_est  += alpha_cubic * (segments_acked / cwnd)            // Reno-friendly estimate
  if W_cubic(t) < W_est: target = W_est                       // Reno-friendly region
  program RTL: incr_per_acked_byte = (target - cwnd)/cwnd per SMSS acked
```

- **EN-TCP-345** (MUST) NewReno MUST follow RFC 5681 §3 and RFC 6582 §3.2 (including the "recover" variable and
  partial-ACK retransmission when SACK is not in use). [trace: RFC 5681 §3; RFC 6582 §3.2]
- **EN-TCP-346** (MUST) CUBIC MUST implement the window increase function, Reno-friendly region, concave/convex
  regions, multiplicative decrease with beta_cubic = 0.7, fast convergence, timeout behavior and spurious-event undo of
  RFC 9438. [trace: RFC 9438 §4.1-§4.9]
- **EN-TCP-347** (MUST) Fast convergence MUST be enabled by default (`TCP.CUBIC_FAST_CONV` = on). [trace: RFC 9438 §4.7]

### 11.4 Loss recovery sending: PRR

- **EN-TCP-350** (SHOULD) During fast recovery, the amount sent SHOULD be governed by Proportional Rate Reduction
  (PRR with the SSRB bound), so that cwnd converges to ssthresh at the end of recovery. [trace: RFC 6937 §3]
- **EN-TCP-351** (MUST) `pipe` (bytes in flight) MUST be computed per RFC 6675 SetPipe using SACK and RACK LOST marks.
  [trace: RFC 6675 §4; RFC 8985 §9.3]

### 11.5 ECN

- **EN-TCP-355** (MAY) If ECN is negotiated (EN-TCP-188), XPT MUST set ECT(0) on data segments (not on SYN, pure
  ACKs, retransmissions or window probes), echo CE with ECE until CWR is received, and treat ECE as a congestion
  event once per RTT (`cc_on_ecn_ce`) with CWR set on the next data segment. CUBIC MAY use beta = 0.85 for ECE per
  RFC 8511 (ABE, experimental), default off. [trace: RFC 3168 §6.1.1-§6.1.5; RFC 8311 §4.1; RFC 8511 §3]

## 12. Connection management

### 12.1 Close and orphaned connections

- **EN-TCP-380** (MUST) `shutdown(WR)` / `close` MUST send FIN only after all queued data, and the connection remains
  able to receive (half-close) until the peer's FIN or `close`. [trace: RFC 9293 §3.6, §3.6.1, §3.10.4]
- **EN-TCP-381** (SHOULD) `close` with unread received data, or receipt of data after `close` (owner no longer
  reading), SHOULD cause a RST to be sent and the connection aborted (`TCP.RST_ON_DATA_LOSS`, default on). [trace: RFC 1122 §4.2.2.13; RFC 9293 §3.6 (half-duplex close)]
- **EN-TCP-382** (MUST) After `close`, the connection is orphaned: XPT completes the FIN handshake autonomously.
  Orphaned connections in FIN_WAIT_2 MUST be freed after `TCP.FIN_WAIT2_MS` (default 60 s). Orphans count against
  `N_SOCK` until they enter TIME-WAIT (moved to the TIME-WAIT table) or CLOSED. [trace: RFC 9293 §3.6 (close is "I have no more to send"); design (resource bound, matches common practice)]
- **EN-TCP-383** (MUST) LINGER0 (`close` with linger 0) MUST behave as `abort` (RST, no TIME-WAIT). [trace: RFC 9293 §3.10.5; design]

### 12.2 R1/R2 and user timeout

- **EN-TCP-385** (MUST) XPT MUST maintain retransmission thresholds: R1 = 3 retransmissions of the same segment ->
  advise NET to re-validate the route (IF-04 `route_query`) and raise `SOFT_ERROR` to the owner; R2 =
  `user_timeout_ms` or `TCP.R2_MS` (default 100 s, MUST be >= 100 s) of failed retransmission -> abort with
  `ST_TIMEOUT`. For SYN, R2 = `TCP.SYN_R2_MS` (default 180 s, MUST be >= 180 s). [trace: RFC 9293 §3.8.3; RFC 1122 §4.2.3.5]

### 12.3 TIME-WAIT handling

TIME-WAIT connections move from the TCB store to a compact table (`TCP.TW_MAX` entries: 4-tuple, zone, SND.NXT,
RCV.NXT, TS.Recent, TS offset, expiry). This frees `N_SOCK` entries immediately on active close.

- **EN-TCP-390** (MUST) TIME-WAIT MUST last 2 x MSL. `TCP.MSL_S` default 30 s (TIME-WAIT 60 s), range 15-120 s. RFC 9293
  specifies MSL = 2 min; the shorter default is a documented deviation (OI-TCP-11) justified by timestamps/PAWS
  (EN-TCP-185/186) and RFC 6191. [trace: RFC 9293 §3.4.2, §3.6; RFC 7323 §5.8 (PAWS and MSL); RFC 6191 §1]
- **EN-TCP-391** (MUST) In TIME-WAIT, a retransmitted FIN MUST be ACKed and restart the 2MSL timer; RSTs MUST be
  ignored (TIME-WAIT assassination protection). [trace: RFC 9293 §3.10.7.4; RFC 1337 §3]
- **EN-TCP-392** (MUST) A new SYN matching a TIME-WAIT entry MAY reopen the connection only if (a) timestamps were in
  use and the SYN's TSval > TS.Recent, or (b) no timestamps and the SYN's sequence number > RCV.NXT of the old
  connection; the new ISN MUST then exceed the old SND.NXT. Otherwise the SYN is handled per row 41/43. [trace: RFC 6191 §2; RFC 1122 §4.2.2.13; RFC 9293 §3.10.7.4]
- **EN-TCP-393** (MUST) When the TIME-WAIT table is full, XPT MUST evict the entry closest to expiry, count the event
  and raise IF-19 WARN (rate-limited); active opens MUST avoid 4-tuples present in the table (EN-TCP-082). [trace: design; RFC 6191 §4 (security considerations); RFC 6056 §3.1]

### 12.4 Keepalive

- **EN-TCP-395** (MAY) Keepalive MAY be enabled per connection (KEEPALIVE flag or `setopt`); it MUST default to off.
  [trace: RFC 9293 §3.8.4; RFC 1122 §4.2.3.6]
- **EN-TCP-396** (MUST) The idle interval MUST be configurable and default to no less than 2 hours
  (`TCP.KA_IDLE_S` = 7200); probes are sent every `TCP.KA_INTVL_S` (default 75 s) up to `TCP.KA_CNT` (default 9)
  unanswered probes before aborting with `ST_TIMEOUT`. The failure of a single probe MUST NOT abort the connection.
  A probe is a segment with SEG.SEQ = SND.NXT - 1 and 0 or 1 byte of garbage data. [trace: RFC 9293 §3.8.4; RFC 1122 §4.2.3.6]
- **EN-TCP-397** (MUST) Keepalive probes MUST NOT be counted as data for R2 and MUST NOT carry new data. [trace: RFC 9293 §3.8.4]

### 12.5 ICMP and soft/hard errors

- **EN-TCP-400** (MUST) An IF-04 `icmp_ind` for TCP MUST be accepted only if it matches an existing connection's
  4-tuple and its `quoted_seq` lies within [SND.UNA, SND.NXT); otherwise it is dropped and counted. [trace: RFC 5927 §4.1; RFC 9293 §3.9.2.2]
- **EN-TCP-401** (MUST) In synchronized states, Destination Unreachable codes 2, 3, 4 (v4) / 1, 4 (v6) and all other
  unreachables MUST be treated as soft errors (reported via `SOFT_ERROR`, used only if R2 later fires); XPT MUST NOT
  abort an established connection on ICMP unreachables. In SYN-SENT, hard errors (protocol/port unreachable,
  admin-prohibited) abort with `ST_UNREACH` per `TCP.ICMP_HARD_IN_SYNSENT` (default ABORT). [trace: RFC 5461 §4; RFC 1122 §4.2.3.9; RFC 9293 §3.9.2.2]
- **EN-TCP-402** (MUST) PTB / Frag Needed for TCP MUST be applied only if the reported MTU is less than the current
  PMTU and the quoted sequence is valid (EN-TCP-400); the MSS is reduced per §9 and the lost segment retransmitted
  immediately without a congestion response. [trace: RFC 5927 §7.2; RFC 1191 §6.4; RFC 8201 §5.4; RFC 4821 §7.7]
- **EN-TCP-403** (MUST) Source Quench MUST be ignored. [trace: RFC 6633 §3; RFC 9293 §3.9.2.2]
- **EN-TCP-404** (MUST) Time Exceeded and Parameter Problem MUST be passed to the owner as `SOFT_ERROR` only. [trace: RFC 1122 §4.2.3.9]

### 12.6 Local address removal

- **EN-TCP-405** (MUST) On IF-04 `addr_event(REMOVED | DUPLICATE)`, connections and endpoints bound to that address
  MUST be aborted (RST not sent, since the address is gone) with `ST_XPT_ADDR_NOT_AVAIL`; on DEPRECATED, existing
  connections continue unchanged. [trace: RFC 4862 §5.5.4; RFC 5227 §2.4; design]

### 12.7 Reset generation

- **EN-TCP-406** (MUST) RST segments MUST follow RFC 9293 §3.5.2 sequence-number rules (see §5.2 rows 3, 6, 9, 18),
  carry no data (except as permitted for diagnostics, not used), and be sent from the CTRL pool. [trace: RFC 9293 §3.5.2; RFC 1122 §4.2.2.12; ARCH EN-ARCH-009]

### 12.8 TCP Fast Open (feature tag `TFO`)

Applies only when `TFO` is enabled (ARCH 00 §2). Answers OI-ARCH-17: TLS 1.3 0-RTT from a client is possible with
`TFO` (early data in the SYN) or, without `TFO`, immediately after `CONNECTED`.

- **EN-TCP-410** (MAY) [TFO] XPT MAY implement RFC 7413 client and server. When implemented: server cookies MUST be
  `AES-128(key, client IP)` (or a SEC-approved PRF) truncated to 8 bytes, with the key generated via IF-12 and
  rotatable; SYN data MUST be delivered to the owner only after cookie validation; the client cookie cache MUST be
  bounded (`TCP.TFO_CACHE_MAX`, default 16) and the client MUST fall back to a regular handshake on cookie failure,
  timeout of a SYN-with-data, or ICMP for it. [trace: RFC 7413 §4.1, §4.2, §4.3, §6]
- **EN-TCP-411** (MUST) [TFO] SYN data MUST NOT be passed to a TLS owner unless TLS requested TFO (`flags.TFO`), so
  that 0-RTT replay considerations stay with TLS. Server-side TFO MUST be off by default. [trace: RFC 7413 §6.3 (idempotency); RFC 8446 §8 (0-RTT replay); design]

## 13. Timer subsystem

XPT builds its timers on PLT IF-17 (`arm`, `cancel`, `expire`, `now`; 10 us granularity baseline; capacity
>= 4 x `N_SOCK` timers shared by all consumers). XPT multiplexes all per-connection deadlines onto **three slots
per TCB** plus a few **class timers**:

| Slot / class | Multiplexed deadlines (earliest wins) | Typical range |
|---|---|---|
| Per TCB: RTX | RTO, TLP PTO, RACK reordering timer, persist (zero-window probe), SYN/SYN-ACK retransmit | 1 ms - 120 s |
| Per TCB: ACK | Delayed ACK, cork/SWS override | 1 - 500 ms |
| Per TCB: LONG | Keepalive, FIN_WAIT_2 orphan timeout, user timeout/R2 deadline, PLPMTU probe interval | 1 s - hours |
| Class: SYN cache | One IF-17 timer; entries in a deadline-ordered list (SYN-ACK retransmit, expiry) | |
| Class: TIME-WAIT | One IF-17 timer; FIFO list (constant 2MSL lifetime makes insertion order = expiry order) | |
| Class: UDP / misc | Cookie secret rotation, ephemeral table reseed, counters | |

- **EN-TCP-420** (MUST) XPT MUST NOT need more than 3 x (`N_SOCK` + `TCP.INTERNAL_MAX`) + 4 concurrently armed IF-17
  timers (= 3 x 71 + 4 = 217 at baseline, within the IF-17 4 x `N_SOCK` = 256 capacity; with NET `L3.TMR_MAX` = 32 the
  total is 249, leaving little margin for TLS/SCE/MGT, see OI-TCP-04). [trace: IFC 01 IF-17 capacity; design]
- **EN-TCP-421** (MUST) Timer expiry MUST never fire earlier than the deadline; it MAY fire late by at most one IF-17
  granularity plus processing latency (`TCP.TMR_SLACK_US`, TBD, target 100 us). [trace: RFC 6298 §4 (granularity); RFC 8985 §8 (timer accuracy for RACK/TLP); design]
- **EN-TCP-422** (MUST) Re-arming a slot MUST cancel the previous IF-17 timer; an `expire` racing a `cancel` MUST be
  recognized via the cookie (ConnId + generation + slot + arm sequence) and ignored. [trace: IFC 01 IF-17 (`cancel` returns ST_NOT_FOUND if fired), EN-IFC-007]
- **EN-TCP-423** (MUST) Deadlines beyond the IF-17 `expiry_us` range (u32 us, ~71.6 min; e.g. 2 h keepalive) MUST be
  implemented by arming the maximum and re-arming on expiry until the deadline is reached. [trace: IFC 01 IF-17; RFC 9293 §3.8.4 (>= 2 h keepalive); design]
- **EN-TCP-424** (MUST) The timestamp clock (`TCP.TS_HZ` = 1000) and RACK transmit timestamps MUST be derived from
  IF-17 `now()` (monotonic). [trace: RFC 7323 §5.4; RFC 8985 §4]
- **EN-TCP-425** (MUST) Delayed-ACK and RTX expiries MUST be processed with higher priority than LONG and class
  expiries. [trace: RFC 9293 §3.8.6.3 (ACK delay bound); design]
- **EN-TCP-426** (MAY) In VER test mode, IF-17 time acceleration MAY be used; all XPT timers MUST scale consistently
  (no XPT-internal free-running clocks). [trace: ARCH 00 §9 item 2; IFC 01 IF-17]

## 14. UDP

- **EN-TCP-450** (MUST) UDP MUST implement RFC 768: 8-byte header, length validation (UDP length <= IP payload length;
  shorter is trimmed, longer is dropped). [trace: RFC 768; RFC 1122 §4.1.3.4]
- **EN-TCP-451** (MUST) IPv4: XPT MUST generate UDP checksums by default (`UDP.TX_CSUM4` = on) and MUST verify
  non-zero received checksums; zero received checksum is accepted on IPv4. IPv6: checksum MUST be generated and a
  zero checksum MUST cause discard (RFC 6935/6936 tunnel exception not supported). [trace: RFC 768; RFC 1122 §4.1.3.4; RFC 8200 §8.1]
- **EN-TCP-452** (MUST) Demultiplexing MUST deliver unicast datagrams to the endpoint with the most specific match:
  connected (local addr, local port, remote addr, remote port) > bound (local addr, port) > wildcard (any, port).
  Broadcast and multicast datagrams MUST be delivered to every endpoint bound to the port that has joined the
  group (multicast) or is bound to the wildcard/broadcast-capable address (broadcast), each receiving its own
  reference (IF-16 `ref`, read-only per EN-IFC-010). [trace: RFC 1122 §4.1.3.5, §3.3.6; RFC 1112 §6.1; IFC 01 EN-IFC-010]
- **EN-TCP-453** (SHOULD) A unicast datagram for a port with no endpoint SHOULD elicit ICMP Port Unreachable (via NET,
  rate-limited); for broadcast/multicast it MUST NOT. [trace: RFC 1122 §4.1.3.1, §3.2.2.1; RFC 4443 §3.1]
- **EN-TCP-454** (MUST) Each endpoint's receive queue MUST be bounded by `UDP.RXQ_BYTES` (default 16 KiB, cell
  occupancy) and `UDP.RXQ_DGRAMS` (default 32); on overflow the arriving datagram is dropped and counted (UDP drop
  point, ARCH 00 §7.4). Datagram boundaries MUST be preserved; a datagram larger than the consumer's buffer is
  returned truncated with `truncated` = true. [trace: RFC 768; RFC 8085 §3.1.9 (no receiver flow control); ARCH 00 §7.4]
- **EN-TCP-455** (MUST) `udp_sendto` MUST reject datagrams larger than `UDP.MAX_DGRAM` (default = `L3.FRAG_TX_MAX`)
  and, when `df` is set, larger than the PMTU, with `ST_XPT_MSG_TOO_BIG`; otherwise NET may fragment (IF-04
  `frag_allow`). [trace: RFC 8085 §3.2; RFC 8200 §5; RFC 1191 §3]
- **EN-TCP-456** (MUST) UDP endpoints MUST receive ICMP errors for their flows as `udp_event(ICMP_ERROR)` (connected
  endpoints) and PMTU changes as `udp_event(PMTU_CHANGED)`, so applications can implement DPLPMTUD (RFC 8899) and
  RFC 8085 congestion control; XPT does not implement datagram congestion control itself. [trace: RFC 8085 §3.1, §3.2, §5.2; RFC 8899 §4.6; RFC 1122 §4.1.3.3]
- **EN-TCP-457** (MUST) `udp_sendto`/`udp_recvfrom` MUST let the consumer set and read TOS/traffic class and ECN, TTL
  / hop limit, and DF, and read the destination address and LIF of received datagrams. [trace: RFC 8085 §3.1.5, §5.1; RFC 1122 §4.1.4; RFC 3542 (advanced API semantics, informative)]
- **EN-TCP-458** (SHOULD) XPT SHOULD offer a per-endpoint TX rate limit (`setopt`-style flag on `udp_open`, token
  bucket) so that embedded applications without congestion control cannot exceed a configured rate. [trace: RFC 8085 §3.1.3 (applications without CC SHOULD limit rate); design]
- **EN-TCP-459** (MUST) Ephemeral UDP ports per EN-TCP-080; well-known/bound ports reused only per REUSEADDR rules. [trace: RFC 6056 §3; RFC 8085 §5.1]
- **EN-TCP-460** (MUST) UDP endpoints bound to a multicast group MUST request membership through NET (IF-07 `udp_join`
  causing NET IGMP/MLD and filter actions, EN-L3-004) and leave on `udp_close`. [trace: RFC 1112 §6.1; RFC 3376 §2; RFC 3810 §4]

## 15. Resource limits and exhaustion behavior

### 15.1 Limits

| Parameter | Baseline default | Kind | Exhaustion behavior | Req |
|---|---|---|---|---|
| `N_SOCK` (ARCH) | 64 | build | `open`/`udp_open` -> `ST_LIMIT`; passive: SYN dropped (or RST, `TCP.SYN_OVERFLOW`) | EN-TCP-050, EN-TCP-075 |
| `TCP.INTERNAL_MAX` | 7 (2 x LIF DHCP + 4 DNS UDP + 1 DNS TCP) | build | NET-internal only; NET reports `ST_LIMIT` to its client | EN-TCP-050 |
| `TCP.SYNCACHE_MAX` | 128 | build | switch to SYN cookies (AUTO) or drop SYN | EN-TCP-071 |
| `TCP.SYNCACHE_PER_LISTENER` | 64 | runtime | cookies for that listener | EN-TCP-071 |
| `TCP.BACKLOG_MAX` | 8 | runtime | ACK discarded, SYN-cache entry kept (or RST) | EN-TCP-075 |
| `TCP.TW_MAX` | 256 | build | evict earliest-expiring, IF-19 WARN | EN-TCP-393 |
| Ephemeral ports | 49152-65535 (16384) | runtime | `ST_XPT_ADDR_NOT_AVAIL` | EN-TCP-082 |
| `TCP.OOO_SEGS_MAX` | 32 per connection | build | drop the out-of-order segment with highest sequence (keeps the gap-filling ones) | EN-TCP-113 |
| SOCK pool (IF-16) | TBD (MEM) | build | §15.2 pressure states | EN-TCP-502 |
| CTRL pool (IF-16) | reserved by PBM | build | never exhausted by XPT data traffic (EN-ARCH-009) | EN-TCP-014 |
| UDP RX queue | 16 KiB / 32 datagrams per endpoint | runtime | drop arriving datagram, count | EN-TCP-454 |
| IF-17 timers | 217 | build | cannot exhaust by construction (fixed slots) | EN-TCP-420 |
| `TCP.BUCKET_DEPTH_MAX` | 8 | build | insertion fails as `ST_LIMIT`; SYN dropped | EN-TCP-061 |

- **EN-TCP-500** (MUST) Every XPT table, queue and buffer use MUST be bounded by a parameter in §15.1; no XPT path may
  allocate unboundedly in response to received traffic. [trace: RFC 4987 §2; ARCH 00 D-04; design]
- **EN-TCP-501** (MUST) Every exhaustion event MUST increment a counter (§17) and raise an IF-19 `evt` (WARN,
  coalesced by code, at most 1/s per code). [trace: ARCH 00 EN-ARCH-008, §7.4; IFC 01 IF-19]
- **EN-TCP-502** (MUST) Allocation failure of SOCK-pool cells on RX MUST result in dropping the arriving segment (it
  will be retransmitted by the peer) without ACKing it; data already ACKed MUST never be dropped. [trace: RFC 9293 §3.10.7.4 (receiver may drop unacked data); ARCH 00 §7.4; design]
- **EN-TCP-503** (MUST) Allocation failure on TX MUST make `send` accept fewer bytes (possibly 0, `ST_AGAIN`) and
  raise `SEND_SPACE` later; it MUST NOT fail the connection. [trace: RFC 9293 §3.10.2; ARCH 00 EN-ARCH-010]

### 15.2 Memory pressure states

Driven by IF-16 `pressure[SOCK]` plus XPT's own occupancy accounting:

| State | Entry condition | Behavior |
|---|---|---|
| NORMAL | SOCK occupancy < `TCP.MEM_PRESSURE_LO` (default 75%) | Buffers may grow to their limits; autotuning allowed |
| PRESSURE | >= LO or IF-16 `pressure` asserted | No buffer growth; receive windows for connections above `RCVBUF_DEFAULT` stop advancing (never shrink, EN-TCP-210); out-of-order queues limited to 4 segments; new passive opens use SYN cookies |
| CRITICAL | >= `TCP.MEM_PRESSURE_HI` (default 95%) | Zero-window advertised for connections above minimum (TLS minimum EN-TCP-016 still honoured for in-progress records); out-of-order data MAY be reneged (EN-TCP-296); new `open` returns `ST_NO_BUF`; persist-abort policy EN-TCP-226 enabled if configured |

- **EN-TCP-504** (MUST) XPT MUST implement the three pressure states with hysteresis (exit thresholds 5 percentage
  points below entry). [trace: design; ARCH 00 §7.2 (pool pressure signalling)]
- **EN-TCP-505** (MUST) Under any pressure state XPT MUST still be able to send ACK, RST, SYN-ACK (cookies) and
  window updates from the CTRL pool. [trace: ARCH 00 EN-ARCH-009]

## 16. Security considerations

- **EN-TCP-530** (MUST) All XPT secrets (ISN key, timestamp-offset key, demux hash key, port-selection secrets,
  SYN-cookie secret, TFO key) MUST be obtained from IF-12 `rng` at XPT initialization, MUST NOT be readable through
  IF-18/IF-20 or any host-visible path, and MUST be regenerated on XPT reset. [trace: RFC 6528 §3; RFC 6056 §3.3.4; RFC 4086 §1; ARCH 00 §9 item 1]
- **EN-TCP-531** (MUST) Blind in-window attacks are mitigated by RFC 5961 (§6.3), ISN randomization (§6.1), port
  randomization (§4.6), and ICMP validation (§12.5). [trace: RFC 5961 §1; RFC 6528; RFC 6056; RFC 5927]
- **EN-TCP-532** (MUST) SYN flooding is mitigated by the SYN cache and cookies (§4.4) and the per-listener share.
  [trace: RFC 4987 §3.3, §3.6]
- **EN-TCP-533** (MUST) An ACK acknowledging data not yet sent (SEG.ACK > SND.NXT) MUST be dropped after sending an ACK
  (no optimistic ACK credit); cwnd growth uses byte counting capped at SMSS per ACK (ACK-division resistance). [trace: RFC 9293 §3.10.7.4 (fifth); RFC 3465 §2.3; RFC 5681 §3.1]
- **EN-TCP-534** (MUST) Timestamps MUST use a per-connection offset (EN-TCP-155) to avoid uptime/host fingerprinting.
  [trace: RFC 7323 (Security Considerations); RFC 6528 §3]
- **EN-TCP-535** (MUST) Challenge-ACK side channels are mitigated per EN-TCP-163. [trace: RFC 5961 §7, §10]
- Not provided (for the SEC threat model, OI-TCP-07): TCP-AO (RFC 5925) segment authentication; protection against
  on-path attackers (TLS above provides confidentiality/integrity of payload only; RST injection by on-path
  attackers remains possible).

## 17. Counters

- **EN-TCP-560** (MUST) XPT MUST maintain 64-bit counters, readable through IF-18, modelled on TCP-MIB/UDP-MIB and
  TCP extended statistics: ActiveOpens, PassiveOpens, AttemptFails, EstabResets, CurrEstab (gauge), InSegs, OutSegs,
  RetransSegs, InErrs (checksum), OutRsts, RTO fires, TLP fires, RACK-detected losses, fast recoveries, spurious
  retransmissions undone, SYN-cache overflows, SYN cookies sent/validated/failed, challenge ACKs sent, PAWS drops,
  out-of-window drops, TIME-WAIT evictions, ephemeral exhaustion, pressure-state transitions; UDP InDatagrams,
  NoPorts, InErrors (checksum/length), RcvbufErrors, OutDatagrams; plus per-connection `TsiInfo`. [trace: RFC 4022 §3; RFC 4113 §3; RFC 4898 (TCP ESTATS, informative); IFC 01 EN-IFC-023]

