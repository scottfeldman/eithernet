# 21 - Transport (TCP/UDP engine, connection table, timers, congestion control)

| Field | Value |
|---|---|
| Module ID | `TCP` (requirement IDs `EN-TCP-NNN`, covering TCP **and UDP**; open issues `OI-TCP-NN`) |
| File | spec/21-transport.md |
| Owner | Protocol Stack Engineer |
| Status | DRAFT v0.1 (2026-12-04), not yet reviewed by Project Lead |
| Depends on | L3 (spec/20-network-layer.md), ARCH/IFC (spec/00, 01), MEM (spec/13-platform.md), SEC (spec/31-security.md, RNG/PRF), TLS (spec/30-tls.md), API (spec/41-socket-api.md), MGT (spec/42-management.md). Only L3 existed when this draft was written; all other interfaces are **provisional** (see Open issues). |
| Consumed by | TLS, API, MGT, VER |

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
5. The byte-stream and datagram service interfaces consumed by the socket API (API) and by the TLS engine (TLS).

Not supported in baseline (each is an open issue): TCP Fast Open (RFC 7413), TCP-AO (RFC 5925), MPTCP (RFC 8684),
AccECN/L4S, UDP-Lite (RFC 3828), UDP zero checksum over IPv6 (RFC 6935/6936), TCP User Timeout Option (RFC 5482).

- **EN-TCP-001** (MUST) The TCP implementation MUST conform to RFC 9293 except where this document explicitly
  states a deviation, each of which is listed in an open issue. [trace: RFC 9293 §1, §3; RFC 1122 §4.2]
- **EN-TCP-002** (MUST) TCP and UDP MUST operate identically over IPv4 and IPv6 except where a requirement names a
  family (MSS defaults, checksum rules). [trace: RFC 9293 §3.1 (pseudo-header per IP version); RFC 8200 §8.1]

## 2. Block context

```mermaid
flowchart TB
  HOST["Host socket library / driver (41, 12)"] --- API
  API["API command/queue layer (41)"] -- "tsi_* (raw TCP sockets), udp_*" --- T
  TLS["TLS 1.3 engine (30)"] -- "tsi_* (TLS sockets)" --- T
  API --- TLS
  subgraph T["Transport block (this document)"]
    DMX["Demux + connection table"]; TCB["TCB store"]; SC["SYN cache / cookies"]; TW["TIME-WAIT table"]
    RX["Segment RX processing"]; TX["Segmentation / TX scheduler"]; LD["RTO + RACK-TLP"]; CC["CC modules: NewReno, CUBIC"]
    TMR["Timer wheel"]; UDP["UDP engine"]
  end
  T -- "l3_send, l3_route_query, l3_nbr_confirm" --> L3["L3 (20)"]
  L3 -- "l3_deliver, l3_ctl_notify, l3_addr_event" --> T
  T --- MEM["Buffer manager (13)"]; T --- SEC["RNG / keyed PRF (31)"]; T --- MGT["Management (42)"]
```

## 3. Interfaces (provisional, pending IFC)

### 3.1 Transport to L3

Consumed as defined in spec/20-network-layer.md §3.3 (`l3_send`, `l3_route_query`, `l3_deliver`, `l3_ctl_notify`,
`l3_addr_event`, `l3_nbr_confirm`).

- **EN-TCP-003** (MUST) Every TCB and connected UDP endpoint MUST hold a `route_hint` from `l3_route_query` and MUST
  re-query when `l3_send` reports the hint invalid. [trace: RFC 1122 §3.3.1.2, §4.2.2.18 (source address chosen at OPEN); RFC 4861 §5.2]
- **EN-TCP-004** (MUST) TCP MUST call `l3_nbr_confirm` when it receives an ACK that advances SND.UNA (forward
  progress), at most once per `L3.NBR_BASE_REACHABLE_MS/2` per TCB. [trace: RFC 4861 §7.3.1]

### 3.2 Transport Stream Interface (TSI), owner TCP

TSI is the single byte-stream interface offered to both API (plain TCP sockets) and TLS (TLS sockets). Its
semantics map RFC 9293 §3.9.1 user commands. Exact handle types and error code names align with API/IFC (OI-TCP-02).

```
typedef u16 conn_id;   // index into TCB store; generation-tagged to detect stale handles
struct tsi_open_req {
  u8  mode;            // ACTIVE | PASSIVE
  ip_addr local; u16 lport;      // lport 0 => ephemeral (§4.6); local ANY => L3 source selection
  ip_addr remote; u16 rport;     // ignored for PASSIVE (remote ANY allowed)
  u16 backlog;                   // PASSIVE only, <= TCP.BACKLOG_MAX
  u32 sndbuf, rcvbuf;            // 0 => defaults
  u8  cc_algo;                   // DEFAULT | NEWRENO | CUBIC
  u32 flags;                     // NODELAY, KEEPALIVE, REUSEADDR, ECN, LINGER0 ...
  u32 user_timeout_ms;           // R2 for data (0 => TCP.R2_MS)
  u8  owner;                     // API | TLS  (who receives events)
}
status tsi_open(in tsi_open_req r, out conn_id c);   // OK | ADDRINUSE | ADDRNOTAVAIL | NOBUFS | NOROUTE | INVAL
status tsi_accept(in conn_id listener, out conn_id c);  // from accept queue; WOULDBLOCK if empty
status tsi_send(in conn_id c, in buf_chain data, in u8 flags /*PUSH, MORE*/, out u32 accepted);
status tsi_recv(in conn_id c, in u32 max, out buf_chain data, out u8 flags /*FIN_REACHED*/);
void   tsi_recv_done(in conn_id c, in u32 bytes);    // consumer freed bytes -> window update credit
status tsi_shutdown(in conn_id c, in u8 how);        // WR => CLOSE (FIN after queued data); RD => local only
status tsi_close(in conn_id c);                      // CLOSE + release handle when complete; linger policy
status tsi_abort(in conn_id c);                      // ABORT: send RST, free immediately
status tsi_status(in conn_id c, out tsi_info info);  // state, SND/RCV vars, srtt, rttvar, cwnd, mss, pmtu, retrans
status tsi_setopt(in conn_id c, in opt id, in value v); // NODELAY, KEEPALIVE(idle,intvl,cnt), CORK(MORE), sizes...

event tsi_event(out conn_id c, out ev e);
  // CONNECTED | INCOMING (listener has accept-queue entry) | DATA_AVAILABLE(bytes) | SEND_SPACE(bytes)
  // PEER_FIN | CLOSED (graceful done) | RESET (peer RST) | ERROR(code) | MSS_CHANGED(mss) | SOFT_ERROR(icmp)
```

- **EN-TCP-005** (MUST) TSI MUST provide the functional equivalents of RFC 9293 OPEN (active/passive), SEND,
  RECEIVE, CLOSE, ABORT and STATUS, and asynchronous error reporting. [trace: RFC 9293 §3.9.1; RFC 1122 §4.2.4.1]
- **EN-TCP-006** (MUST) Data delivered by `tsi_recv` MUST be the in-order byte stream with no loss, duplication or
  reordering; FIN_REACHED is reported only after all preceding bytes are consumed. [trace: RFC 9293 §2.2, §3.10.7.4 (eighth: FIN)]
- **EN-TCP-007** (MUST) Receive flow control MUST be credit based: the advertised window reflects bytes the consumer
  has released with `tsi_recv_done`; TCP MUST NOT advertise buffer space it does not hold. [trace: RFC 9293 §3.8.6; design]
- **EN-TCP-008** (MUST) `tsi_send` MUST accept at most the free send-buffer space and return `accepted`; it never
  blocks inside the device. `SEND_SPACE` is raised when free space crosses `TCP.SNDLOWAT` (default 25% of sndbuf). [trace: RFC 9293 §3.10.2 (SEND when no space: queue or error); design]
- **EN-TCP-009** (MUST) Error reporting MUST distinguish at least: CONNREFUSED (RST in SYN-SENT), CONNRESET (RST in
  synchronized state), TIMEDOUT (R2 / SYN R2 / keepalive failure / user timeout), HOSTUNREACH/NETUNREACH (hard ICMP
  per §12.5 or L3 neighbor failure in SYN-SENT), ADDRNOTAVAIL (source address removed), NOBUFS. [trace: RFC 9293 §3.9.1 (error responses), §3.8.3; RFC 1122 §4.2.3.9; RFC 5461 §4]
- **EN-TCP-010** (MUST) `PUSH` semantics: TCP MUST set PSH on the last segment carrying data from a `tsi_send` without
  `MORE`, and MUST treat `MORE` as a cork hint (suppress sub-MSS transmission until uncorked or `TCP.CORK_MS`, default
  200 ms). On receive, PSH MAY be used to raise DATA_AVAILABLE early. [trace: RFC 9293 §3.9.1 (PUSH optional to user), §3.7.4; RFC 1122 §4.2.2.2]

### 3.3 TCP-to-TLS boundary (owner TCP; consumer TLS; Security Engineer to confirm)

TLS 1.3 runs on-device above TCP (working assumption). The boundary is TSI with `owner = TLS`:

1. TLS is the only consumer of a TLS socket's TSI events; API never touches that conn_id directly.
2. The TCP send buffer holds **ciphertext records** produced by TLS; TCP is record-agnostic, so retransmission
   never re-invokes crypto.
3. TCP exposes `mss`, `cwnd`, bytes in flight and `MSS_CHANGED` via `tsi_status`/events so TLS can size records
   (e.g., first records of a flight fit one segment).
4. Orderly close: TLS sends close_notify via `tsi_send`, then `tsi_shutdown(WR)`. A `PEER_FIN` before TLS received
   close_notify is reported by TLS as truncation; TCP reports only the transport event.
5. Urgent data is never generated on TLS sockets; received urgent pointers are ignored (data stays inline).

- **EN-TCP-011** (MUST) TCP MUST NOT inspect or modify payload bytes of TLS sockets and MUST provide identical
  ordering and reliability guarantees to TLS and API consumers. [trace: RFC 9293 §2.2; RFC 8446 §1 (TLS requires reliable in-order transport); design]
- **EN-TCP-012** (MUST) On RST, TIMEDOUT or ABORT of a TLS socket, TCP MUST signal TLS before freeing the TCB so TLS
  can zeroise keys and report the error to the host. [trace: RFC 8446 §6 (alerts/closure); design]
- **EN-TCP-013** (SHOULD) TCP SHOULD allow TLS to request immediate transmission of a record flight (no Nagle/cork
  delay) via the `PUSH` flag regardless of NODELAY. [trace: RFC 9293 §3.7.4 (Nagle exceptions via PUSH are implementation choice); design (handshake latency)]

### 3.4 UDP Datagram Interface (UDI), owner TCP

```
status udp_open(in ip_addr local, in u16 lport /*0=ephemeral*/, in u32 flags, out u16 ep);
status udp_connect(in u16 ep, in ip_addr remote, in u16 rport);   // filters RX, fixes TX dst
status udp_sendto(in u16 ep, in ip_addr dst, in u16 dport, in buf_chain d, in u8 tos, in u8 ttl, in u8 df);
status udp_recvfrom(in u16 ep, out ip_addr src, out u16 sport, out ip_addr dst_local, out u8 tos_ecn,
                    out u8 lif, out buf_chain d, out u8 truncated);
status udp_join(in u16 ep, in ip_addr group, in u8 lif, in src_filter f); status udp_leave(...);
status udp_close(in u16 ep);
event  udp_event(out u16 ep, out ev e);  // DATA_AVAILABLE | ICMP_ERROR(type, code, mtu) | PMTU_CHANGED(mtu)
```

### 3.5 Management

All `TCP.*`/`UDP.*` parameters, counters (§17) and per-connection `tsi_info` snapshots are exposed to MGT;
encodings owned by REG/MGT (OI-TCP-03).

## 4. Connection table

### 4.1 Objects

| Object | Count parameter | Proposed default | Contents |
|---|---|---|---|
| Socket handle (host-visible) | `TCP.SOCK_MAX` | 64 | any TCP listener, TCP connection or UDP endpoint |
| Full TCB | `TCP.TCB_MAX` | 64 (+ `TCP.TCB_RESERVED_INTERNAL` = 1 for L3 DNS-over-TCP) | full RFC 9293 TCB, §4.2 |
| Listener | (counts as socket) | <= `TCP.SOCK_MAX` | local addr/port, backlog, accept queue of conn_ids |
| SYN cache entry | `TCP.SYNCACHE_MAX` | 128 | compact embryonic state, §4.4 |
| TIME-WAIT entry | `TCP.TW_MAX` | 256 | compact, §12.3 |
| UDP endpoint | (counts as socket) + internal pool (L3 EN-L3-503) | - | §14 |

- **EN-TCP-050** (MUST) The connection table MUST be bounded by the parameters above; values are build-time maxima
  that MGT may lower at runtime. The 64-socket baseline MUST scale by build parameter without changing any
  interface. [trace: working assumption (64 sockets, scalable); design]

### 4.2 TCB contents (logical)

| Group | Fields |
|---|---|
| Identity | state, lif/zone, local addr/port, remote addr/port, owner (API/TLS), generation, route_hint |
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
  h = keyed_hash(key, demux_secret) & (BUCKETS-1)          // secret from SEC, BUCKETS >= 2*(TCB_MAX+SYNCACHE_MAX+TW_MAX), power of 2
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
  differ; binding a listener to an address/port already bound by another listener MUST fail with ADDRINUSE unless a
  REUSE flag semantics defined by API apply (OI-TCP-02). [trace: RFC 9293 §3.4 (connection = socket pair), §3.9.1 OPEN]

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
  listener's backlog, <= `TCP.BACKLOG_MAX`, default 8) and counts against `TCP.TCB_MAX`. If the accept queue or TCB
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
  return ADDRNOTAVAIL
```

- **EN-TCP-080** (MUST) Ephemeral ports for TCP active opens MUST be selected by RFC 6056 Algorithm 4 with secrets
  from SEC; UDP ephemeral ports (unconnected) MUST use RFC 6056 Algorithm 1 or 2 (random), since no remote is known. [trace: RFC 6056 §3.3.1, §3.3.2, §3.3.4]
- **EN-TCP-081** (MUST) The ephemeral range MUST be configurable; default 49152-65535. (RFC 6056 recommends
  1024-65535 for more entropy; the narrower IANA dynamic range is chosen to avoid colliding with host-registered
  service ports bound later. Listed as OI-TCP-12.) [trace: RFC 6056 §3.2; RFC 6335 §6]
- **EN-TCP-082** (MUST) Exhaustion MUST return ADDRNOTAVAIL to the opener and increment a counter; it MUST NOT reuse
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
| 10 | SYN_SENT | RST with ok-ack | CONNREFUSED to user, free | CLOSED | 9293 §3.10.7.3; 5961 §3.2 (SYN-SENT exception) |
| 11 | SYN_SENT | RST without ok-ack | drop | SYN_SENT | 9293 §3.10.7.3 |
| 12 | SYN_SENT | SYN,ACK ok-ack | IRS=SEG.SEQ, RCV.NXT=IRS+1, SND.UNA=SEG.ACK, process options, RTT sample, snd ACK | ESTABLISHED | 9293 §3.10.7.3 |
| 13 | SYN_SENT | SYN (no ACK) | IRS, snd SYN,ACK (same ISS) | SYN_RCVD | 9293 §3.10.7.3 |
| 14 | SYN_SENT | RTO | retransmit SYN with backoff; after SYN R2 (`TCP.SYN_R2_MS`, default 180 s, min 180 s) TIMEDOUT | SYN_SENT / CLOSED | 9293 §3.8.3; 6298 §5.5 |
| 15 | SYN_SENT | ICMP hard error | if `TCP.ICMP_HARD_IN_SYNSENT` (default ABORT) report and close | CLOSED | 1122 §4.2.3.9; 5461 §4.1 |
| 16 | SYN_SENT | user CLOSE / ABORT | free (no RST) | CLOSED | 9293 §3.10.4, §3.10.5 |
| 17 | SYN_RCVD | ACK ok-ack (incl. ACK of SYN) | allocate TCB (if cached), SND.WND=SEG.WND, enqueue to accept queue or signal CONNECTED | ESTABLISHED | 9293 §3.10.7.4 (fifth) |
| 18 | SYN_RCVD | ACK not ok-ack | snd RST `<SEQ=SEG.ACK>` | SYN_RCVD | 9293 §3.10.7.4 |
| 19 | SYN_RCVD | RST in window | passive: free entry, return to LISTEN; active: CONNREFUSED | LISTEN / CLOSED | 9293 §3.10.7.4 (second) |
| 20 | SYN_RCVD | SYN (retransmitted, same IRS) | resend SYN,ACK | SYN_RCVD | 9293 §3.10.7.4; 5961 §4.2 |
| 21 | SYN_RCVD | user CLOSE | snd FIN after promotion | FIN_WAIT_1 | 9293 §3.10.4 |
| 22 | ESTABLISHED | data / ACK | §5.3 processing | ESTABLISHED | 9293 §3.10.7.4 |
| 23 | ESTABLISHED | FIN in order | RCV.NXT += 1, snd ACK, PEER_FIN to owner | CLOSE_WAIT | 9293 §3.10.7.4 (eighth) |
| 24 | ESTABLISHED | user CLOSE | queue FIN after send data | FIN_WAIT_1 | 9293 §3.10.4 |
| 25 | any synchronized | RST exact (SEG.SEQ == RCV.NXT) | CONNRESET to owner, free (no TIME-WAIT) | CLOSED | 5961 §3.2; 9293 §3.10.7.4 |
| 26 | any synchronized | RST in window not exact | snd challenge ACK (rate-limited) | unchanged | 5961 §3.2 |
| 27 | any synchronized | SYN (any seq) | snd challenge ACK (rate-limited), drop | unchanged | 5961 §4.2; 9293 §3.10.7.4 (fourth) |
| 28 | any synchronized | ACK with SEG.ACK outside [SND.UNA - MAX.SND.WND, SND.NXT] | snd ACK, drop | unchanged | 5961 §5.2; 9293 §3.10.7.4 |
| 29 | any synchronized | user ABORT | snd RST `<SEQ=SND.NXT>`, flush queues, RESET to owner | CLOSED | 9293 §3.10.5 |
| 30 | any synchronized | R2 / user timeout | snd RST, TIMEDOUT | CLOSED | 9293 §3.8.3 |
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
     if seg.seq == RCV.NXT: abort(CONNRESET)  else: challenge_ack(); drop
  // 4. SYN (RFC 5961 §4.2)
  if seg.SYN: challenge_ack(); drop
  // 5. ACK
  if not seg.ACK: drop
  if seg.ack < SND.UNA - MAX.SND.WND or seg.ack > SND.NXT: send ACK; drop      // RFC 5961 §5.2
  if state == SYN_RCVD: -> ESTABLISHED (row 17)
  if SND.UNA < seg.ack: 
       rtt_sample(seg); free acked; SND.UNA = seg.ack; process SACK/DSACK (§10); rack_update(); cc_on_ack()
       restart/stop RTO (RFC 6298 §5.2-5.3); l3_nbr_confirm (rate-limited)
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

Proposed per-connection buffer defaults (byte budget TBD, OI-TCP-01):

| Parameter | 1GbE baseline | 10GbE option | Rationale |
|---|---|---|---|
| `TCP.SNDBUF_DEFAULT` / `TCP.RCVBUF_DEFAULT` | 64 KiB / 64 KiB | 128 KiB / 128 KiB | 64 sockets x 128 KiB = 8 MiB aggregate at baseline |
| `TCP.SNDBUF_MAX` / `TCP.RCVBUF_MAX` | 1 MiB | 4 MiB | 1 MiB ~ BDP of 1 Gb/s x 8 ms; 4 MiB ~ 10 Gb/s x 3 ms |
| `TCP.MEM_POOL_BYTES` (shared pool, all TCBs) | TBD | TBD | MEM to provide; overcommit with pressure states (§15.2) |
| Resulting `rcv_wscale` | 5 | 7 | EN-TCP-182 |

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
  been in persist condition longer than `TCP.PERSIST_ABORT_MS` (default 0 = never), reporting TIMEDOUT. [trace: RFC 6429 §2]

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
  buffers at 1/10 GbE. [trace: design; RFC 9438 §4.10 / RFC 9406 §4 (pacing recommended alongside slow start, informative)]
- **EN-TCP-242** (MAY) Large-send segmentation (one TSI write split into many segments by hardware) MAY be
  implemented inside the device; it MUST produce exactly the segments the scheduler would have produced in
  software. Hardware/firmware split is OI-TCP-06. [trace: design]

### 8.6 Urgent data

- **EN-TCP-245** (MUST) TCP MUST accept urgent pointers of any length and MUST interpret SEG.UP as pointing to the
  octet following the urgent data. Urgent data is delivered inline (never out of band); TSI reports the urgent mark
  as an offset in `tsi_status`. TCP MUST NOT send urgent data on TLS sockets; on plain sockets sending URG is
  supported only if API exposes it (OI-TCP-02). [trace: RFC 9293 §3.8.5; RFC 6093 §4, §5; RFC 1122 §4.2.2.4]

## 9. MSS, PMTU and PLPMTUD

```
adv_mss  = lif_mtu - (IPv4 ? 40 : 60)                                  // MSS option we send
snd_mss  = peer_mss_option or (IPv4 ? 536 : 1220)                     // if absent
Eff.snd.MSS = min(snd_mss + 20, pmtu - ip_hdr_len) - tcp_hdr_len_with_options - ip_options_len
```

- **EN-TCP-260** (MUST) The MSS sent MUST be the LIF MTU minus fixed IP and TCP headers (40 IPv4, 60 IPv6) and MUST
  NOT include options; if the peer sends no MSS option, 536 (IPv4) or 1220 (IPv6) MUST be assumed. [trace: RFC 9293 §3.7.1; RFC 6691 §2; RFC 8200 §5, §8.3]
- **EN-TCP-261** (MUST) The effective send MSS MUST be recomputed on every PMTU change (`l3_ctl_notify(PKT_TOO_BIG)`
  after validation per §12.5), and `MSS_CHANGED` raised to the owner. Segments already queued are re-segmented on
  retransmission. [trace: RFC 9293 §3.7.2, §3.7.3; RFC 1191 §6.4; RFC 8201 §5.4]
- **EN-TCP-262** (MUST) All TCP segments MUST be sent with DF (IPv4); TCP MUST NOT request L3 fragmentation. [trace: RFC 9293 §3.7.2; RFC 1191 §3]
- **EN-TCP-263** (SHOULD) TCP SHOULD implement Packetization Layer PMTUD (RFC 4821) as a complement to ICMP-based
  PMTUD: (a) black-hole detection: after `TCP.PLPMTU_BH_RTOS` (default 2) consecutive RTOs of full-size segments with
  no PTB, reduce Eff.snd.MSS to `TCP.PLPMTU_BASE_MSS` (default 1024 v4 / 1220 v6 minus headers as computed); (b) probing:
  in congestion avoidance, send one probe segment of a larger size (binary search up to the LIF MTU) at most once per
  `TCP.PLPMTU_PROBE_INTERVAL_S` (default 600 s); a probe loss MUST NOT be treated as congestion. [trace: RFC 4821 §7, §7.5, §7.6.2; RFC 9293 §3.7.2; RFC 8899 (§5 state machine as design reference; DPLPMTUD for UDP is an application function, §14)]
- **EN-TCP-264** (MUST) The `tsi_status` and `udp` interfaces MUST expose the current PMTU and Eff.snd.MSS. [trace: RFC 8085 §3.2; RFC 1191 §6.4 (inform upper layers)]

