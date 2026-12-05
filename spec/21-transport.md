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

