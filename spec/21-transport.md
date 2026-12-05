# 21 - Transport (TCP/UDP engine, connection table, timers, congestion control)

| Module | TCP | Version | 0.7.3 | Status | Draft | Owner | Protocol Stack Engineer | Depends on | ARCH, IFC, L3, MEM, SEC, TLS, SCE, API, MGT |
|---|---|---|---|---|---|---|---|---|---|

| Item | Value |
|---|---|
| File | spec/21-transport.md |
| ARCH block | XPT |
| Requirement / open-issue IDs | `EN-TCP-NNN` (TCP **and** UDP) / `OI-TCP-NN` |
| Interfaces | Provides IF-07 `xpt_svc`; consumes IF-04, IF-12, IF-16, IF-17, IF-18, IF-19, IF-20, IF-21 (§3) |
| Aligned with | PROJECT.md (document conventions incl. `[FEAT_X]` token after the keyword); ARCH 00 v0.12.2 §7.6 (SOCK 1428 KiB, `FEAT_10G` 8/4 11.00 MiB), §7.5 (`TMR_CAP` 102); IFC 01 v0.12.2 (IF-31 port claims); SEC 31 / TLS 30 v0.3.3; REG 40 v0.4; MGT 42 v0.2; L3 20 v0.7.3 |
| Last updated | 2026-12-04 (v0.7.3: Project Lead rulings OI-TCP-14 (MPTCP and BBR out of v1; MP_CAPABLE not offered, received ignored) and OI-TCP-22 (device ephemeral range via MGT keys; 61000-65535 default in shared-IP mode; port-set publication, host reservation and overlap refusal); architect CR-28 (SOCK 1428 KiB, 10G 8/4 11.00 MiB), CR-29 (`TMR_CAP` 102), CR-30 (EN-TCP-581 cites EN-L3-627 / IF-31; OI-TCP-21 closed), CR-48/49. v0.7.2: SHARED miss is DROP, no miss-to-host; IF-30 `to_host` carries original fragments copied into PKT_RX) |

## 0. Conventions used in this document

- RFC 2119/8174 keywords. Every requirement is one list item in the charter format
  `- **EN-TCP-NNN** [MUST|SHOULD|MAY] text. *Ref:* source. *Verify:* method`. *Ref* gives the RFC clause, IF ID or ARCH
  requirement ("design" = Eithernet design choice with rationale inline). Without a *Verify* hint the method is T
  (test at IF-07 and on the wire against the VER CS-TCP/CS-UDP suites); other methods: I (inspection), A (analysis),
  BLK (block-level monitor on an IF).
- IDs are never reused or renumbered; a withdrawn requirement remains as `[DELETED]` with its reason.
- ID blocks: 001-049 general and interfaces; 050-099 connection table and ports; 100-149 state machine and
  segment processing; 150-179 sequence space, ISN, RFC 5961; 180-209 options; 210-259 data transfer (windows,
  Nagle, delayed ACK, persist, urgent); 260-279 MSS/PMTU/PLPMTUD; 280-329 loss detection and retransmission;
  330-379 congestion control; 380-419 connection management (close, TIME-WAIT, keepalive, ICMP); 420-449 timers;
  450-499 UDP; 500-529 resource limits; 530-559 security; 560-579 counters; 580-599 L2 host-path coexistence (§18); 591-599 v0.7 alignments (V6ONLY, snapshots, LOWAT, recharge) and v0.7.3 shared-IP ephemeral range and enable gate (596-599). v0.7.3 slots inside older blocks: 189-190 (MPTCP not offered, received ignored).
- Parameters are `TCP.NAME` / `UDP.NAME`. Capacity uses the ARCH build parameters `N_SOCKETS` (default 8, range 4-1024),
  `N_TLS_SESSIONS` (default 4) and the derived `N_INT_CONN` = 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2 (8 in v1;
  EN-ARCH-022), plus the XPT parameter `N_TW_ENTRIES` (default 4 x `N_SOCKETS` = 32). The retired name `TCP.INTERNAL_MAX`
  is not used. Memory follows ARCH 00 v0.12.2 §7.6 exactly (§8.1): 8 KiB guaranteed / 64 KiB default caps, required SOCK
  878.7 KiB with margin, default `PKT_MEM_SIZE` 2 MiB, default-build SOCK quota 1428 KiB (with the host packet path), `CELL_SIZE` 256 B.
- Feature tags: only ARCH-defined tags, written `FEAT_<NAME>` per the charter: `FEAT_TFO`, `FEAT_10G`, `FEAT_CUBIC`
  (default off; NewReno is the default CC), `FEAT_SHARED_MAC` (registered). A requirement that applies only under a tag carries it as a bracketed token right after the keyword, `- **EN-TCP-NNN** [MUST] [FEAT_X] text` (PROJECT.md Document conventions); a mandatory behavior that merely mentions a tag in a condition (for example the tag-off behavior of EN-TCP-026 and EN-TCP-348) is not tag-gated and carries none.
- Sequence arithmetic is modulo 2^32: `a < b` means `(int32)(a - b) < 0` (RFC 9293 §3.4).
- Pseudocode is non-executable and language-neutral (charter: no code).

## 1. Scope

The transport block ("TCP engine") provides:

1. A TCP implementation conforming to RFC 9293 with MSS, Window Scale, SACK/D-SACK and Timestamps options;
   RTO (RFC 6298) plus RACK-TLP (RFC 8985) loss detection; NewReno (RFC 5681/6582) congestion control (mandatory
   default) and CUBIC (RFC 9438) under `FEAT_CUBIC` (default off); PRR (RFC 6937); RFC 5961 and RFC 6528
   protections; keepalive, delayed ACK, Nagle, TIME-WAIT handling.
2. UDP (RFC 768) with RFC 8085-informed services.
3. The connection table (TCBs, listeners, SYN cache, TIME-WAIT table), ephemeral port allocation (RFC 6056), and
   demultiplexing.
4. The timer subsystem used by TCP, multiplexed onto IF-17 within `XPT.TMR_MAX` (EN-TCP-420); device capacity is `TMR_CAP` (EN-ARCH-023, EN-IFC-030).
5. IF-07 `xpt_svc`, the byte-stream and datagram service consumed by SCE (socket API), TLS and NET.

TCP Fast Open (RFC 7413) is available only under `FEAT_TFO` (§12.8). Not supported (each is an open
issue): TCP-AO (RFC 5925), AccECN/L4S, UDP-Lite (RFC 3828), UDP zero checksum over IPv6 (RFC 6935/6936), TCP User Timeout Option (RFC 5482). **Out of v1 by Project Lead ruling (OI-TCP-14, closed): MPTCP (RFC 8684; MP_CAPABLE is not offered and a received one is ignored, EN-TCP-189, EN-TCP-190) and BBR (EN-TCP-332).**

- **EN-TCP-001** [MUST] The TCP implementation MUST conform to RFC 9293 (and the RFCs it cites as required) except for the
  deviations listed in the table below, which is the complete list. Closed OIs remain in the last column for history. *Ref:* RFC 9293 §1, §3; RFC 1122 §4.2. *Verify:* I (deviation-table review) + T (full VER CS-TCP conformance suite; each deviation has a dedicated test of the stated Eithernet behavior).

| # | RFC clause | RFC behavior | Eithernet behavior | Req | OI |
|---|---|---|---|---|---|
| D1 | RFC 9293 §3.4.2, §3.6 | MSL = 2 min (TIME-WAIT 4 min) | `TCP.MSL_S` default 30 s (TIME-WAIT 60 s), range 15-120 s, relying on timestamps/PAWS; TW in a lightweight table (`N_TW_ENTRIES`) | EN-TCP-390, EN-TCP-394 | Closed (OI-TCP-11) |
| D2 | RFC 9293 §3.4.3 | Quiet time of MSL after a crash | Build option `TCP_BOOT_QUIET`; default OFF, conditional on RFC 6528 ISNs and timestamps (fallback EN-TCP-153/154) | EN-TCP-152, 153, 154 | Closed (OI-TCP-09) |
| D3 | RFC 1122 §4.2.3.8, RFC 9293 §3.9.2.1 | Reverse a received source route | Source-routed datagrams dropped by NET (EN-L3-072); TCP never sees them | EN-L3-072 | Closed (OI-L3-12) |
| D4 | RFC 5681 §3.1 | IW <= 4 SMSS (RFC 3390) | IW10 (experimental RFC 6928), approved; configurable down to RFC 5681 IW | EN-TCP-335 | Closed (OI-TCP-10) |
| D5 | RFC 9293 §3.6 (2MSL) | TIME-WAIT always held 2MSL | Under pressure, evict a TW-table entry following RFC 6191 timestamp rules (EN-TCP-393); no-TS entries kept to 2MSL if any TS entry can be evicted instead (EN-TCP-154) | EN-TCP-393, 154 | Closed (OI-TCP-11) |
| D6 | RFC 9293 §3.6 | FIN_WAIT_2 may persist indefinitely | Orphaned FIN_WAIT_2 freed after `TCP.FIN_WAIT2_MS` | EN-TCP-382 | - |
| D7 | RFC 9293 §3.8.5 / RFC 6093 | Urgent data may be read out of band | Urgent data always inline (RFC 6093 §5); XPT does not send URG in v1 | EN-TCP-245 | Closed (OI-TCP-02) |
| D8 | RFC 6056 §3.2 | Ephemeral range 1024-65535 recommended | 49152-65535 default with RFC 6056 Algorithm 4, configurable; 61000-65535 default when `L3.SHARED_IP` = ON | EN-TCP-080, EN-TCP-081, EN-TCP-596 | Closed (OI-TCP-12, OI-TCP-22) |
- **EN-TCP-002** [MUST] TCP and UDP MUST operate identically over IPv4 and IPv6 except where a requirement names a
  family (MSS defaults, checksum rules). *Ref:* RFC 9293 §3.1 (pseudo-header per IP version); RFC 8200 §8.1. *Verify:* T + BLK (IF-04/IF-07 monitors) at CONF on TOPO-1 (both host transports where host-visible); VT-CONF-TCP-0002.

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
    RX["Segment RX processing"]; TX["Segmentation / TX scheduler"]; LD["RTO + RACK-TLP"]; CC["CC: NewReno (CUBIC optional)"]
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

- **EN-TCP-003** [MUST] Every TCB and connected UDP endpoint MUST hold a `route_hint` from IF-04 `route_query` and MUST
  re-query when `tx_status` reports `ST_NET_ROUTE_STALE`. The source address chosen at open is kept for the life of
  the connection. *Ref:* RFC 1122 §3.3.1.2, §4.2.3.7 (source address fixed per connection); RFC 4861 §5.2. *Verify:* T + BLK (IF-04/IF-07 monitors) at CONF on TOPO-1 (both host transports where host-visible); VT-CONF-TCP-0003.
- **EN-TCP-004** [MUST] XPT MUST post IF-04 `nbr_confirm` when an ACK advances SND.UNA (forward progress), at most
  once per `L3.NBR_BASE_REACHABLE_MS/2` per TCB. *Ref:* RFC 4861 §7.3.1. *Verify:* T + BLK (IF-04/IF-07 monitors) at CONF on TOPO-1 (both host transports where host-visible); VT-CONF-TCP-0004.
- **EN-TCP-014** [MUST] XPT MUST keep IF-04 `rx` ready at line rate; segments XPT cannot accept are dropped and counted
  at the XPT RX drop point (ARCH 00 §7.4) according to RFC 9293 rules (out of window) or UDP rules (no socket / no
  credit). ACK, RST and SYN-ACK segments MUST be sent with `L4TxDesc.flags.ctrl_class` from the PBM CTRL pool. *Ref:* ARCH 00 §7.4, EN-ARCH-009; IFC 01 IF-04; RFC 9293 §3.10.7. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-015** [MUST] XPT MUST verify the L4 checksum (TCP, UDP) when `L4RxDesc.status.l4_csum_status` = not
  checked, and MUST discard and count segments with a bad checksum; on TX, XPT computes the checksum or sets
  `csum_offload` (OI-IFC-09 decides who computes). *Ref:* RFC 9293 §3.1; RFC 768; RFC 1122 §4.1.3.4; RFC 8200 §8.1. *Verify:* T + BLK (IF-04/IF-07 monitors) at CONF on TOPO-1 (both host transports where host-visible); VT-CONF-TCP-0015.

### 3.2 IF-07 xpt_svc (provided; owner XPT) - detailed definition (IF-07 v0.3, adopted in IFC 01 v0.9)

The op/post/event names, types, flag bits, owner-range codes and rulings below are those of IFC 01 IF-07 v0.3,
adopted from this module. Previously used provisional names map as:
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
  u32 sndbuf; u32 rcvbuf;   // per-socket caps; 0 => TCP.SNDBUF_DEFAULT / TCP.RCVBUF_DEFAULT (§8.1)
  bits<32> flags;           // bit0 NODELAY, bit1 KEEPALIVE, bit2 REUSEADDR, bit3 ECN, bit4 LINGER0,
                            // bit5 NO_SACK, bit6 NO_TS, bit7 NO_WS (conformance options, not test-mode),
                            // bit8 TFO (FEAT_TFO), others rsvd (MUST be zero)
  u32 user_timeout_ms;      // R2 for data; 0 => TCP.R2_MS
  u32 owner_ctx;            // opaque, echoed in every tsi_event (adopted, IF-07 v0.3)
  BufChain early_data;      // FEAT_TFO, ACTIVE, non-TLS owner only (EN-TCP-411): sent with the SYN; empty otherwise (EN-TCP-026)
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

Latency is a tightening of the IFC 01 §3.8 classes (EN-IFC-017) and is stated as EN-TCP-023..025.


- **EN-TCP-005** [MUST] IF-07 MUST provide the functional equivalents of RFC 9293 OPEN (active/passive), SEND,
  RECEIVE, CLOSE, ABORT and STATUS, and asynchronous error reporting, as the ops above. *Ref:* RFC 9293 §3.9.1; RFC 1122 §4.2.4.1. *Verify:* T + BLK (IF-04/IF-07 monitors) at CONF on TOPO-1 (both host transports where host-visible); VT-CONF-TCP-0005.
- **EN-TCP-006** [MUST] Data returned by `recv` MUST be the in-order byte stream with no loss, duplication or
  reordering; FIN_REACHED is returned only after all preceding bytes are returned. Boundaries of returned
  `BufChain`s carry no meaning (consumers, including TLS, MUST accept arbitrary fragmentation, EN-TLS-141). *Ref:* RFC 9293 §2.2, §3.10.7.4 (eighth); TLS 30 EN-TLS-141. *Verify:* T + BLK (IF-04/IF-07 monitors) at CONF on TOPO-1 (both host transports where host-visible); VT-CONF-TCP-0006.
- **EN-TCP-007** [MUST] Receive flow control MUST be credit based: bytes returned by `recv` remain charged to the
  connection's receive buffer until the consumer posts `recv_done`; the advertised window MUST NOT exceed the
  uncharged space. This makes the TCP window track the consumer (TLS EN-TLS-140, ARCH EN-ARCH-010). *Ref:* RFC 9293 §3.8.6; ARCH 00 §7.3; design. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-008** [MUST] `send` MUST accept at most the free send-buffer space and return `accepted`; it never blocks.
  `SEND_SPACE` is raised when free space crosses `TCP.SNDLOWAT` (default 1 byte, EN-TCP-594). Data accepted by `send` is
  owned by XPT (EN-IFC-008) and kept by reference until acknowledged (EN-IFC-009). *Ref:* RFC 9293 §3.10.2; IFC 01 §3.6; design. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-009** [MUST] Errors MUST be reported with the codes of the error-mapping table. Mapping to host errno is
  owned by SCE/API (EN-IFC-015). *Ref:* RFC 9293 §3.9.1 (error responses), §3.8.3; RFC 1122 §4.2.3.9; RFC 5461 §4. *Verify:* T + BLK (IF-04/IF-07 monitors) at CONF on TOPO-1 (both host transports where host-visible); VT-CONF-TCP-0009.
- **EN-TCP-010** [MUST] PUSH/MORE: XPT MUST set PSH on the last segment carrying data of a `send` without MORE, and
  treat MORE as a cork hint (hold sub-MSS data until uncorked or `TCP.CORK_MS`, default 200 ms). *Ref:* RFC 9293 §3.9.1 (PUSH), §3.7.4; RFC 1122 §4.2.2.2. *Verify:* T + BLK (IF-04/IF-07 monitors) at CONF on TOPO-1 (both host transports where host-visible); VT-CONF-TCP-0010.
- **EN-TCP-017** [MUST] `recv` MUST transfer exclusive ownership (reference count 1) of the returned cells so the
  consumer may transform them in place (e.g., TLS in-place AEAD open); XPT MUST NOT retain references to delivered
  bytes. *Ref:* IFC 01 EN-IFC-008, EN-IFC-010; TLS 30 §15.1 (in-place decrypt expectation); design. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-018** [MUST] Events MUST be delivered only to the connection's owner (`TsiOpenReq.owner`); connections
  accepted from a listener inherit the listener's owner and `owner_ctx`. `DATA_AVAILABLE`/`SEND_SPACE` MAY be
  coalesced per connection; `PEER_FIN`, `RESET`, `ERROR`, `CLOSED` MUST NOT be coalesced or reordered relative to
  data of the same connection. *Ref:* IFC 01 EN-IFC-019, IF-07; design. *Verify:* T (counter/IF-19 record check).
- **EN-TCP-019** [MUST] Per-connection credits MUST be independent: a consumer that does not `recv` or `recv_done` on
  one connection MUST NOT block IF-07 traffic of other connections. *Ref:* IFC 01 EN-IFC-020; ARCH 00 EN-ARCH-010. *Verify:* T + BLK (IF-04/IF-07 monitors) at CONF on TOPO-1 (both host transports where host-visible); VT-CONF-TCP-0019.
- **EN-TCP-023** [MUST] The IF-07 data operations `send`, `recv`, `recv_done`, `udp_sendto` and `udp_recvfrom` MUST
  complete (return to the caller) within `TCP.IF07_DATA_US` (default 2 us) of being issued, measured at the IF-07
  boundary, in the established/open state with buffers available (not including time blocked on `ST_AGAIN` or cell
  allocation). This tightens the IFC `FW_FAST` class (10 us). *Ref:* IFC 01 EN-IFC-017, §3.8, IF-07 v0.3 ruling (6). *Verify:* BLK: an IF-07 monitor timestamps issue and completion of 10,000 established-state data ops under line-rate load; the 99.9th percentile and the maximum are <= `TCP.IF07_DATA_US`.
- **EN-TCP-024** [MUST] The IF-07 control operations `open` (the call itself), `accept`, `close`, `setopt`, `status`,
  `shutdown`, `abort`, `udp_open`, `udp_connect`, `udp_join`, `udp_leave` and `udp_close` MUST complete within
  `TCP.IF07_CTRL_US` (default 100 us) of being issued, measured at the IF-07 boundary, when the operation is a local
  control action (not including the protocol exchange that an active `open` only starts). This tightens the IFC
  `FW_TASK` class (1 ms). With `L3.SHARED_IP` = ON the operations that need a port claim follow EN-TCP-587 instead. `setopt` of `SNDLOWAT`/`RCVLOWAT` is a local control action and remains under this bound. *Ref:* IFC 01 EN-IFC-017, §3.8, IF-07 v0.3 ruling (6). *Verify:* BLK: an IF-07 monitor timestamps issue and completion of each named control op in a scripted open/setopt/status/close cycle; maximum <= `TCP.IF07_CTRL_US`.
- **EN-TCP-025** [MUST] `open` ACTIVE MUST return once the SYN has been queued for transmission, or immediately on a
  local error; the connection result MUST be delivered later as a `CONNECTED` or `ERROR` event. Time from `open` to
  that event is class `BOUNDED_TO` (the user timeout or `TCP.SYN_R2_MS`). *Ref:* RFC 9293 §3.9.1 (OPEN returns before establishment); IFC 01 §3.8 `BOUNDED_TO`; IF-07 v0.3 ruling (6). *Verify:* T + BLK: `open` ACTIVE returns before the SYN-ACK; `CONNECTED` follows the handshake, or `ERROR` follows R2, within `TCP.SYN_R2_MS`.
- **EN-TCP-026** [MUST] `early_data` is accepted only on an ACTIVE `open` with `FEAT_TFO` on and flag bit8 (TFO) set;
  otherwise a non-empty chain MUST be rejected with `ST_UNSUPP`. On any failed `open` the chain MUST be returned to
  the requester (EN-IFC-011). `early_data` and flag bit8 are also rejected with `ST_UNSUPP` when the owner is TLS (EN-TCP-411); TLS 1.3 0-RTT is not in v1 (EN-TLS-070). *Ref:* IFC 01 IF-07 v0.3 ruling (1); RFC 7413 §4; EN-TCP-410..412. *Verify:* T: `early_data` without `FEAT_TFO` or without the TFO flag, and on a PASSIVE `open`, returns `ST_UNSUPP` and the caller still holds the chain.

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
| Deadlock freedom: TLS needs a whole record before it can free anything | TLS holds the partial record in its own TLS_REC buffer (ARCH 00 §7.2) and posts `recv_done` as it takes bytes; EN-TCP-022 |
| In-order exactly-once delivery | EN-TCP-006, EN-TCP-011 |
| In-place decrypt on PBM buffers | EN-TCP-017 (exclusive ownership on `recv`) |
| TLS association before establishment; per-connection `tls_ctx` | `owner = TLS` and `owner_ctx` at `open`; inherited on accept (EN-TCP-018) |
| 0-RTT client needs data with SYN | Not in v1: TLS 1.3 0-RTT is removed (EN-TLS-070, OI-TLS-18); TFO SYN data is never used for TLS-owned connections (EN-TCP-411) |
| Nagle/coalescing ownership (OI-TLS-01) | TLS owns record coalescing and its own flush timer (IF-17); XPT applies Nagle to ciphertext unless NODELAY; PUSH bypasses Nagle and cork (EN-TCP-013). TLS-owned connections default to NODELAY = on |
| Close: close_notify then FIN; truncation detection | TLS `send`s close_notify then `shutdown(WR)`; `PEER_FIN` before close_notify is a TLS-level truncation (TLS reports) |

- **EN-TCP-011** [MUST] XPT MUST NOT inspect or modify payload bytes of TLS-owned connections and MUST provide identical
  ordering and reliability guarantees to all owners. The send buffer of a TLS connection holds ciphertext, so
  retransmission never re-invokes crypto. *Ref:* RFC 9293 §2.2; RFC 8446 §1, §5 (TLS requires reliable in-order transport); ARCH D-06. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-012** [MUST] On RST, timeout or abort of a TLS-owned connection, XPT MUST deliver the `RESET`/`ERROR`
  event to TLS before freeing the TCB, and MUST complete any outstanding TLS ops on that connection with
  `ST_ABORTED`. *Ref:* RFC 8446 §6; IFC 01 IF-07 errors, EN-IFC-012. *Verify:* T (counter/IF-19 record check).
- **EN-TCP-013** [MUST] A `send` with PUSH on any connection MUST bypass Nagle and cork delays for the data of that
  `send`. *Ref:* RFC 9293 §3.7.4, §3.9.1 (PUSH); design (TLS handshake latency). *Verify:* T + BLK (IF-04/IF-07 monitors) at CONF on TOPO-1 (both host transports where host-visible); VT-CONF-TCP-0013.
- **EN-TCP-016** [DELETED] Superseded by ARCH 00 v0.6 §7.2/§7.6: TLS receives ciphertext into its own TLS_REC record buffer, so XPT needs no TLS-specific receive-buffer minimum; replaced by EN-TCP-022.
- **EN-TCP-022** [MUST] For `owner = TLS`, XPT MUST apply the same receive accounting as for any owner (EN-TCP-007) with the
  per-socket cap `TCP.RCVBUF_DEFAULT` unless TLS sets another via `setopt`, and MUST NOT require a receive buffer above
  `TCP.RCVBUF_MIN`; TLS posts `recv_done` when the bytes have been moved into its TLS_REC buffer. Consequently the
  advertised window MUST reach zero once the connection's XPT receive buffer is full while TLS is not calling `recv`
  (TLS record buffer full), and total buffering stays within the SOCK cap plus one TLS record (ARCH EN-ARCH-010). The move of ciphertext into TLS_REC is an IF-16 `recharge` (SOCK -> TLS_REC), not a copy (EN-TCP-595). *Ref:* ARCH 00 EN-ARCH-010, §7.2; TLS 30 EN-TLS-140; IFC 01 OI-IFC-05. *Verify:* T: TLS-owned connection with a stalled host reader; the peer observes rwnd = 0 after at most cap + 16,645 bytes beyond the last host-consumed byte, and transfer resumes without loss when the reader resumes.

### 3.4 IF-07 UDP part (UDI)

Ops `udp_open`, `udp_connect`, `udp_sendto`, `udp_recvfrom`, `udp_join`, `udp_leave`, `udp_close`, event
`udp_event`, all with `ConnId` endpoints, exactly as IFC 01 IF-07 v0.3. `udp_open` and `udp_event` carry `owner`
and `owner_ctx` like TCP (NET internal DNS/DHCP/SNTP endpoints are IF-07 consumers). Flag bit2 is `REUSEADDR` with
the same BSD rules as EN-TCP-062. Detail in §14.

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

- **EN-TCP-020** [MUST] XPT MUST emit IF-20 trace records for IF-07 transactions and segment-level events (state
  changes, retransmissions, RTO/TLP fires) without payload bytes. *Ref:* IFC 01 EN-IFC-023, EN-IFC-026. *Verify:* T (counter/IF-19 record check).
- **EN-TCP-021** [MUST] On IF-21 `quiesce_req`, XPT MUST stop accepting new IF-07 ops, complete outstanding ops with
  `ST_ABORTED`, SHOULD send RST on each synchronized TCP connection if the CTRL pool and link permit (so peers do not
  wait for R2), free all buffers it holds (EN-IFC-021) and then assert `quiesce_ack`. All connections are lost
  across XPT reset. *Ref:* IFC 01 EN-IFC-021; RFC 9293 §3.5.2 (reset generation); RFC 9293 §3.4.3 (quiet time after crash, see EN-TCP-152). *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).

## 4. Connection table

### 4.1 Objects

| Object | Count parameter | Proposed default | Contents |
|---|---|---|---|
| Connection-table entry (host-visible) | `N_SOCKETS` (ARCH 00 §7.5) | 8 (range 4-1024) | any TCP listener, TCP connection (full TCB) or UDP endpoint, any mix |
| Internal entries (owner = NET) | `N_INT_CONN` (derived, EN-ARCH-022) | 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2 (= 8 in v1) | reserved, buffers from CTRL, never usable by SCE/TLS (EN-L3-503) |
| Listener | (counts against `N_SOCKETS`) | - | local addr/port, backlog, accept queue of ConnIds |
| SYN cache entry | `TCP.SYNCACHE_MAX` | 2 x `N_SOCKETS` | compact embryonic state, §4.4 (not a socket) |
| TIME-WAIT entry | `N_TW_ENTRIES` (`TCP.TW_MAX` is the same parameter) | 4 x `N_SOCKETS` (= 32 at the default) | lightweight, §12.3 (never a socket slot) |

- **EN-TCP-050** [MUST] The connection table MUST be bounded by the parameters above; values are build-time maxima
  derived from `N_SOCKETS` that MGT may lower at runtime. Scaling `N_SOCKETS` within the ARCH range 4-1024 MUST NOT
  change any interface. Connections accepted but not yet `accept`ed count against `N_SOCKETS`. *Ref:* ARCH 00 §2, §7.5 (`N_SOCKETS`); design. *Verify:* T: `open` of `N_SOCKETS` + 1 host sockets returns `ST_LIMIT`; accepted-but-not-accepted connections count against the bound.

### 4.2 TCB contents (logical)

| Group | Fields |
|---|---|
| Identity | state, lif/zone, local addr/port, remote addr/port, owner (SCE/TLS/NET), owner_ctx, generation, route_hint |
| Send seq | ISS, SND.UNA, SND.NXT, SND.WND, SND.WL1, SND.WL2, SND.UP, SND.MAX (highest sent), MAX.SND.WND |
| Recv seq | IRS, RCV.NXT, RCV.WND, RCV.UP, RCV.ADV (right edge last advertised) |
| Options | snd_mss, rcv_mss, snd_wscale, rcv_wscale, sack_ok, ts_ok, TS.Recent, TS.Recent.Age, ts_offset, ecn_ok |
| RTT | SRTT, RTTVAR, RTO, rtt_min (windowed, for RACK), backoff count, Karn state |
| Loss detection | RACK.xmit_ts, RACK.end_seq, RACK.rtt, RACK.reo_wnd_mult, RACK.dsack_round, TLP.end_seq, TLP.is_retrans, sack scoreboard |
| CC | algo id, cwnd, ssthresh, recovery_point, prr_delivered, prr_out, recover_fs, HyStart++ state; CUBIC state (W_max, K, epoch_start, W_est, cwnd_prior) only in `FEAT_CUBIC` builds |
| Buffers | send buffer chain + per-segment metadata (seq, len, xmit_ts, flags LOST/SACKED/RETRANS), receive buffer, out-of-order queue |
| Timers | 3 timer slots (§13): RTX-class, DELACK, LONG-class |
| Misc | keepalive cfg, user timeout, linger, error, flags (NODELAY, CORK, FIN_PENDING), counters |

### 4.3 Lookup and demultiplexing

```
tcp_demux(seg, lif):
  key = (lif-zone, dst_addr, dst_port, src_addr, src_port)
  h = keyed_hash(key, demux_secret) & (BUCKETS-1)          // secret from SEC, BUCKETS >= 2*(N_SOCKETS+N_INT_CONN+SYNCACHE_MAX+N_TW_ENTRIES), power of 2
  if e = exact_match(bucket[h], key in TCB store):           return e   // never holds TIME-WAIT
  if e = exact_match(bucket[h], key in TIME-WAIT table):     return e   // §12.3
  if e = exact_match(bucket[h], key in SYN-cache):           return e
  if l = listener_match(lif, dst_addr, dst_port):          // specific address first, then wildcard
      return l
  return NONE                                              // -> RST generation per §5.4 (CLOSED state)
```

- **EN-TCP-060** [MUST] Demultiplexing MUST use the full 4-tuple plus zone; exact matches take precedence over
  listeners, and specific-address listeners over wildcard listeners. *Ref:* RFC 9293 §3.10.7.1-§3.10.7.3; RFC 1122 §4.2.2.18 (passive open, local address wildcard). *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0060.
- **EN-TCP-061** [MUST] The hash MUST be keyed with a per-boot secret from SEC so that remote hosts cannot force
  bucket collisions; worst-case chain length MUST be bounded (`TCP.BUCKET_DEPTH_MAX`, default 8; insertion beyond it
  fails as table-full). Algorithm choice (Toeplitz, SipHash or other) is delegated to HW/SEC (OI-TCP-05). *Ref:* RFC 4987 §2 (state-exhaustion attacks); design. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-TCP-062** [MUST] Two connection-table entries MUST NOT share the same (zone, local address, local port, remote
  address, remote port). A bind of an in-use (address, port) — listener or active — MUST fail with `ST_ADDR_IN_USE`
  unless BSD `REUSEADDR` rules, enforced by XPT, allow it: either every conflicting entry is in TIME-WAIT, or all
  conflicting entries and the new one are non-listening and were opened with flag bit2 (`REUSEADDR`) set. A second
  listener on an address/port already held by a listener MUST fail with `ST_ADDR_IN_USE` even if both set the flag.
  XPT is the authority; SCE MAY pre-check at bind but MUST NOT be more permissive. *Ref:* RFC 9293 §3.4, §3.9.1; IFC 01 IF-07 v0.3 ruling (3); SCE EN-SCE-015. *Verify:* T: duplicate listener bind fails; two non-listening `REUSEADDR` binds of the same local pair succeed; a bind against a TIME-WAIT 4-tuple succeeds; without the flag, a bind against TIME-WAIT or an in-use pair returns `ST_ADDR_IN_USE`.

### 4.4 SYN cache and SYN cookies

- **EN-TCP-070** [MUST] Passive opens MUST NOT allocate a full TCB on SYN. A SYN to a listener creates a SYN-cache
  entry {4-tuple, ISS, IRS, peer MSS, WS, SACK_OK, TS.Recent, ts_offset, retransmit count, timer}, and the
  SYN-ACK is sent from it. The full TCB is allocated when the third-segment ACK validates. *Ref:* RFC 4987 §3.3 (SYN cache); RFC 9293 §3.10.7.2. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-071** [MUST] When the SYN cache is full (or a per-listener share `TCP.SYNCACHE_PER_LISTENER` is exceeded)
  and `TCP.SYNCOOKIES` = AUTO (default), TCP MUST answer SYNs with SYN cookies instead of caching; ON forces
  cookies always, OFF drops the SYN (counted). *Ref:* RFC 4987 §3.6; design. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0071.
- **EN-TCP-072** [MUST] A SYN cookie ISS MUST be computed as: top 5 bits = time counter t (64 s period) mod 32;
  next 3 bits = MSS table index; low 24 bits = keyed PRF(secret, 4-tuple, t, IRS) truncated. If timestamps are
  negotiated, WS (4 bits), SACK_OK (1 bit) and ECN (1 bit) MUST be encoded in the low 6 bits of the TSval sent.
  Cookies older than 2 periods MUST be rejected. The MSS table is {536, 1220, 1340, 1400, 1440, 1460, 4312, 8960}. *Ref:* RFC 4987 §3.6 (encoding guidance); design. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-TCP-073** [MUST] SYN-ACK retransmission from the SYN cache MUST follow the RTO initial value and backoff
  (§10.1) up to `TCP.SYNACK_RETRIES` (default 5); entries are then freed silently. *Ref:* RFC 6298 §2.1, §5.5; RFC 9293 §3.8.3 (R2 for SYN >= 3 min, applies to active opens only). *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0073.

### 4.5 Accept queue

- **EN-TCP-075** [MUST] A completed passive connection MUST be placed in its listener's accept queue (bounded by the
  listener's backlog, <= `TCP.BACKLOG_MAX`, default 8) and counts against `N_SOCKETS`. If the accept queue or connection
  store is full when the handshake completes, TCP MUST discard the ACK and keep the SYN-cache entry (peer
  retransmits or the entry expires); `TCP.SYN_OVERFLOW` = DROP (default) | RST changes this to sending RST. *Ref:* RFC 9293 §3.10.7.2 (listen), §3.5.1; RFC 4987 §3.1; design. *Verify:* A (design bound) + T (CONF/DEV, TOPO-1, CS-TCP) at the bound and bound+1 (VER EN-VER-075 sweep); VT-CONF-TCP-0075.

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

- **EN-TCP-080** [MUST] Ephemeral ports for TCP active opens MUST be selected by RFC 6056 Algorithm 4 with secrets
  from SEC; UDP ephemeral ports (unconnected) MUST use RFC 6056 Algorithm 1 or 2 (random), since no remote is known. *Ref:* RFC 6056 §3.3.1, §3.3.2, §3.3.4. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-TCP-081** [MUST] The ephemeral range MUST be configurable through the MGT keys `tcp.ephemeral_low`/`tcp.ephemeral_high` (class N,
  EN-TCP-585). When the keys are not set the defaults are: 49152-65535 in separate-IP mode and whenever `L3.SHARED_IP` is OFF, with RFC 6056
  Algorithm 4 (RFC 6056 recommends 1024-65535 for more entropy; the narrower IANA dynamic range is the approved choice, to avoid colliding with
  host-registered service ports bound later); and 61000-65535 with `L3.SHARED_IP` = ON (EN-TCP-596). With `L3.SHARED_IP` = ON the range is the
  device ephemeral range of EN-TCP-585. *Ref:* RFC 6056 §3.2, §3.3.4; RFC 6335 §6; MGT 42 0x0605/0x0606; Project Lead ruling OI-TCP-22. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0081.
- **EN-TCP-082** [MUST] Exhaustion MUST return `ST_XPT_ADDR_NOT_AVAIL` to the opener and increment a counter; it MUST NOT reuse
  a 4-tuple held by a TIME-WAIT entry unless §12.3 allows it. *Ref:* RFC 6056 §3.1; RFC 6191 §2. *Verify:* T (counter/IF-19 record check).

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
| 3 | CLOSED | any segment, no RST | snd RST (`<SEQ=SEG.ACK><CTL=RST>` if ACK set, else `<SEQ=0><ACK=SEG.SEQ+SEG.LEN><CTL=RST,ACK>`) rate-limited; with `L3.SHARED_IP` = ON only for a device-owned port, otherwise NOT_OURS (EN-TCP-583) | CLOSED | 9293 §3.10.7.1 |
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

- **EN-TCP-100** [MUST] The TCP engine MUST implement every transition of the table in §5.2, and no others. *Ref:* RFC 9293 §3.3.2, §3.10. *Verify:* T (CONF, TOPO-1/3, CS-TCP, CG-TCP-01); VT-CONF-TCP-0100.
- **EN-TCP-101** [MUST] Simultaneous open (row 13) and simultaneous close (row 32 -> CLOSING) MUST be supported. *Ref:* RFC 9293 §3.5, §3.6 (case 3); RFC 1122 §4.2.2.10. *Verify:* T (CONF, TOPO-1/3, CS-TCP, CG-TCP-01); VT-CONF-TCP-0101.
- **EN-TCP-102** [MUST] RSTs generated by the engine MUST be rate-limited (`TCP.RST_RATE`, default 100/s, burst 20) and
  MUST NOT be sent in response to a RST. *Ref:* RFC 9293 §3.5.2; RFC 4987 §2 (backscatter); design. *Verify:* T (CONF, TOPO-1/3, CS-TCP, CG-TCP-01); VT-CONF-TCP-0102.
- **EN-TCP-103** [MUST] A user CLOSE in SYN_RCVD (row 21) MUST be deferred until the TCB reaches ESTABLISHED or
  the queued data is sent, then send FIN. *Ref:* RFC 9293 §3.10.4. *Verify:* T (CONF, TOPO-1/3, CS-TCP, CG-TCP-01); VT-CONF-TCP-0103.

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

- **EN-TCP-110** [MUST] Segment processing MUST follow the order of RFC 9293 §3.10.7.4 with RFC 5961 and RFC 7323
  checks inserted as in the pseudocode; the TCP checksum MUST be verified (or hardware status accepted) before any
  processing. *Ref:* RFC 9293 §3.1 (checksum), §3.10.7.4; RFC 5961 §3-§5; RFC 7323 §5.3. *Verify:* T (CONF, TOPO-1/3, CS-TCP, CG-TCP-01); VT-CONF-TCP-0110.
- **EN-TCP-111** [MUST] The segment acceptability test MUST implement the four cases of RFC 9293 (zero/non-zero
  length x zero/non-zero window), and when RCV.WND is zero MUST still process valid ACKs, URG and RST. *Ref:* RFC 9293 §3.4 (acceptability table), §3.10.7.4. *Verify:* T (CONF, TOPO-1/3, CS-TCP, CG-TCP-01); VT-CONF-TCP-0111.
- **EN-TCP-112** [MUST] Segments carrying data beyond the right window edge MUST be trimmed, not dropped wholesale,
  keeping the in-window part. *Ref:* RFC 9293 §3.10.7.4 (first); RFC 1122 §4.2.2.20(b). *Verify:* T (CONF, TOPO-1/3, CS-TCP, CG-TCP-01); VT-CONF-TCP-0112.
- **EN-TCP-113** [MUST] Out-of-order segments MUST be queued (bounded by `TCP.OOO_SEGS_MAX`, default 32 per
  connection, and by receive buffer space) and SHOULD be coalesced; when a hole is filled, the in-order run is
  delivered at once. *Ref:* RFC 9293 §3.10.7.4 (seventh), §3.4; RFC 1122 §4.2.2.20(g). *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-114** [MUST] Segments to a closed port, and with source/destination address broadcast or multicast, MUST
  be dropped without RST. With `L3.SHARED_IP` = ON a segment for a non-owned port is handed to the host path (EN-TCP-583). *Ref:* RFC 1122 §4.2.3.10; RFC 9293 §3.9.2.1 (broadcast/multicast). *Verify:* T (CONF, TOPO-1/3, CS-TCP, CG-TCP-01); VT-CONF-TCP-0114.

## 6. Sequence space, ISN, and RFC 5961

### 6.1 ISN generation

```
ISN = M + F(localip, localport, remoteip, remoteport, isn_secret)      // RFC 6528 §3
  M = 4-microsecond clock (32-bit, wraps), from device timebase
  F = keyed PRF (SEC block, >= 128-bit key from CSPRNG at boot); output 32 bits
```

- **EN-TCP-150** [MUST] ISNs MUST be generated by the RFC 6528 algorithm above. *Ref:* RFC 6528 §3; RFC 9293 §3.4.1. *Verify:* I + BLK (IF-12) + T (CONF/SEC, TOPO-1); VT-CONF-TCP-0150.
- **EN-TCP-151** [MUST] `isn_secret` MUST be generated from the SEC CSPRNG at boot and MUST NOT be exposed via
  any interface; it SHOULD be rotated only at boot to keep RFC 6528 monotonicity per 4-tuple. *Ref:* RFC 6528 §3, §4. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-TCP-152** [MUST] Each build MUST declare one of two protections against old duplicate segments after a reboot via the
  build-time parameter `TCP_BOOT_QUIET`, reported in a REG capability bit: ON = XPT sends no TCP segments for `TCP.MSL_S`
  after XPT initialization (RFC 9293 quiet time); OFF (default, approved) = protection relies on the RFC 6528 clock-driven
  ISN (EN-TCP-150) together with timestamps/PAWS (EN-TCP-185/186). OFF is permitted only under the conditions of EN-TCP-153. *Ref:* RFC 9293 §3.4.3; RFC 1122 §4.2.2.15; RFC 6528 §3, §4; RFC 7323 §5. *Verify:* I (capability bit) + T: ON build: no TCP segment within `TCP.MSL_S` of reset; OFF build: RFC 6528 ISNs and TSopt offered on SYN.
- **EN-TCP-153** [MUST] `TCP_BOOT_QUIET` MAY be OFF only in builds that implement RFC 6528 ISNs (EN-TCP-150) and that offer
  TCP timestamps by default (EN-TCP-185). If timestamps are disabled (`TCP.TS` = off) or not implemented, the build MUST
  set `TCP_BOOT_QUIET` ON (quiet time of `TCP.MSL_S` after initialization). *Ref:* RFC 9293 §3.4.3; RFC 6528 §4 (quiet time still recommended if PAWS is not used); RFC 7323 §5. *Verify:* I (capability bits consistent) + T: a TS-disabled build emits no TCP segment for `TCP.MSL_S` after reset.
- **EN-TCP-154** [MUST] For a TIME-WAIT entry with `ts_ok` false (timestamps were not negotiated on that connection), XPT
  MUST keep the entry for the full 2MSL: it MUST NOT be chosen for pressure eviction (EN-TCP-393) while any `ts_ok` entry
  remains, and RFC 6191 timestamp-based reuse (EN-TCP-392(a)) MUST NOT be applied to it; sequence-number-based reuse
  (EN-TCP-392(b)) remains permitted. *Ref:* RFC 6191 §2; RFC 9293 §3.4.3, §3.6. *Verify:* T: a no-TS connection enters TW; a SYN with TSopt does not reopen it under 392(a); when the TW table is full of a mix of ts_ok and no-TS entries, only ts_ok entries are evicted.

### 6.2 Timestamp offsets

- **EN-TCP-155** [MUST] TSval MUST be derived from a 1 ms clock (`TCP.TS_HZ` = 1000) plus a per-connection offset
  `ts_offset = F(localip, remoteip, ts_secret)` so that it does not reveal uptime and is monotonic per 4-tuple. *Ref:* RFC 7323 §5.4 (clock 1 ms-1 s), Security/Privacy considerations (random offset); RFC 6191 §2 (monotonic per host pair helps TIME-WAIT reuse). *Verify:* I + BLK (IF-12 monitor) + T (statistical).

### 6.3 RFC 5961 protections

- **EN-TCP-160** [MUST] RST acceptance: in synchronized states, a RST MUST reset the connection only if SEG.SEQ ==
  RCV.NXT; if in window but not exact, TCP MUST send a challenge ACK `<SEQ=SND.NXT><ACK=RCV.NXT><CTL=ACK>` and drop;
  otherwise drop silently. *Ref:* RFC 5961 §3.2. *Verify:* I + BLK (IF-12) + T (CONF/SEC, TOPO-1); VT-CONF-TCP-0160.
- **EN-TCP-161** [MUST] Any SYN received in a synchronized state MUST elicit a challenge ACK and be dropped,
  regardless of its sequence number. *Ref:* RFC 5961 §4.2; RFC 9293 §3.10.7.4 (fourth). *Verify:* I + BLK (IF-12) + T (CONF/SEC, TOPO-1); VT-CONF-TCP-0161.
- **EN-TCP-162** [MUST] ACK acceptance: segments with SEG.ACK outside [SND.UNA - MAX.SND.WND, SND.NXT] MUST be dropped
  after sending an ACK. *Ref:* RFC 5961 §5.2. *Verify:* I + BLK (IF-12) + T (CONF/SEC, TOPO-1); VT-CONF-TCP-0162.
- **EN-TCP-163** [MUST] Challenge ACKs MUST be rate-limited **per connection** (`TCP.CHALLENGE_ACK_PER_CONN`, default
  10 per 5 s) and MAY additionally be limited device-wide only with a randomized limit; a deterministic
  device-wide counter MUST NOT be used because it creates an off-path side channel (CVE-2016-5696). *Ref:* RFC 5961 §7 (rate limit), §10 (security considerations); design. *Verify:* I + BLK (IF-12 monitor) + T (statistical).

## 7. TCP options

- **EN-TCP-180** [MUST] TCP MUST correctly skip any option it does not recognize using its length byte, MUST handle
  options in any order and any segment, and MUST discard (or reset, per RFC 9293) segments whose option length
  is malformed (length < 2 or exceeding the header). *Ref:* RFC 9293 §3.1 (options), §3.2; RFC 1122 §4.2.2.5. *Verify:* T (CONF/IOP, TOPO-1/5, CG-TCP-02); VT-CONF-TCP-0180.
- **EN-TCP-181** [MUST] MSS: TCP MUST send the MSS option on every SYN and SYN-ACK and MUST NOT send it on other
  segments; value per §9. *Ref:* RFC 9293 §3.7.1; RFC 6691 §2. *Verify:* T (CONF/IOP, TOPO-1/5, CG-TCP-02); VT-CONF-TCP-0181.
- **EN-TCP-182** [MUST] Window Scale: TCP MUST offer WS on active SYN (shift `rcv_wscale` = smallest value such that
  65535 << shift >= rcv buffer max, <= 14) and on SYN-ACK only if the peer's SYN carried WS; scaling applies only
  if both SYN and SYN-ACK carried it. Received shift values > 14 MUST be treated as 14. The window field in SYN and
  SYN-ACK segments is never scaled. *Ref:* RFC 7323 §2.2, §2.3. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-183** [MUST] SACK: TCP MUST send SACK-Permitted in SYN (and in SYN-ACK only if received); when enabled, it
  MUST generate SACK blocks on every ACK while out-of-order data is held, first block containing the most recently
  received segment, repeating up to 3 (with TS) or 4 most recent blocks. *Ref:* RFC 2018 §3, §4. *Verify:* T (CONF/IOP, TOPO-1/5, CG-TCP-02); VT-CONF-TCP-0183.
- **EN-TCP-184** [SHOULD] D-SACK SHOULD be generated for received duplicates and used (on receipt) for
  RACK reordering window adaptation and spurious-retransmission undo. *Ref:* RFC 2883 §4; RFC 8985 §6.2 (reo_wnd adaptation via DSACK). *Verify:* T (CONF/IOP, TOPO-1/5, CG-TCP-02); VT-CONF-TCP-0184.
- **EN-TCP-185** [MUST] Unless timestamps are disabled (`TCP.TS` = off, default on), TCP MUST offer TSopt in SYN, and if
  both SYNs carry it MUST include TSopt in every non-RST segment; when negotiated, received non-RST segments without
  TSopt SHOULD be dropped silently; when not negotiated, received TSopts MUST be ignored. Setting `TCP.TS` off requires
  `TCP_BOOT_QUIET` ON (EN-TCP-153). *Ref:* RFC 7323 §3.2. *Verify:* T: default SYN carries TSopt; with `TCP.TS` off, SYN has no TSopt and (EN-TCP-153) no TCP segment is sent for `TCP.MSL_S` after reset.
- **EN-TCP-186** [MUST] TS.Recent and TSecr MUST be maintained per RFC 7323 §4.3, and PAWS MUST be applied per §5.3,
  including the 24-day TS.Recent invalidation. *Ref:* RFC 7323 §4.3, §5.3, §5.5. *Verify:* T (CONF/IOP, TOPO-1/5, CG-TCP-02); VT-CONF-TCP-0186.
- **EN-TCP-187** [MUST] Option sets MUST be configurable per socket (WS, SACK, TS can each be disabled) for
  interoperability testing; defaults all on. *Ref:* RFC 7323 §2.2, §3.2; RFC 2018 §2 (optional extensions); design. *Verify:* T (CONF/IOP, TOPO-1/5, CG-TCP-02); VT-CONF-TCP-0187.
- **EN-TCP-188** [MAY] ECN MAY be negotiated per RFC 3168 (`TCP.ECN` = OFF | PASSIVE (default: accept if peer
  requests) | ON). Behavior when negotiated: EN-TCP-355. *Ref:* RFC 3168 §6.1; RFC 8311 §4. *Verify:* T (CONF/IOP, TOPO-1/5, CG-TCP-02); VT-CONF-TCP-0188.
- **EN-TCP-189** [MUST] MPTCP is out of v1 (Project Lead ruling OI-TCP-14, 2026-12-04). XPT MUST NOT offer or send MPTCP: no segment, and in
  particular no SYN or SYN-ACK, carries the MPTCP option (kind 30) with MP_CAPABLE or any other subtype, and no IF-07 flag or option enables it. *Ref:* RFC 8684
  §3.1 (MP_CAPABLE is how a host offers MPTCP), §3.7; design (Project Lead ruling). *Verify:* T (CONF/IOP, TOPO-1/5, CG-TCP-02): captures of active and
  passive handshakes contain no option of kind 30; VT-CONF-TCP-0189.
- **EN-TCP-190** [MUST] A received MPTCP option (kind 30), whether MP_CAPABLE on a SYN or SYN-ACK, MP_JOIN on a SYN, or any subtype on a later segment, MUST
  be ignored as an unrecognized option (EN-TCP-180), which is the fallback of RFC 8684: the segment is processed as ordinary TCP, a SYN to a listener starts an
  ordinary connection (or SYN-cache or cookie entry) and the SYN-ACK contains no MPTCP option, the option takes part in no negotiation and allocates no state, and
  the segment is neither dropped nor reset because of it (a malformed option length is still discarded by EN-TCP-180). Each ignored occurrence is counted
  (`MPTCP_IGN`, not a drop). *Ref:* RFC 8684 §3.1, §3.2, §3.7 (fallback to regular TCP); RFC 9293 §3.2 (unknown options are skipped); RFC 7323 §2 (option
  space unaffected). *Verify:* T (CONF/IOP, TOPO-1/5, CG-TCP-02): a SYN carrying MP_CAPABLE, a SYN carrying MP_JOIN and a data segment with an MPTCP option
  each produce ordinary TCP behavior and no MPTCP option in the reply; the counter matches; VT-CONF-TCP-0190.

## 8. Data transfer

### 8.1 Buffers and windows

Packet memory is shared (ARCH 00 v0.12.2 §7.2, §7.6; OI-ARCH-22 adopted: 8 KiB guaranteed + 64 KiB default cap). The
numbers below follow ARCH 00 §7.6 exactly (including the host packet path, PKT_RX and PKT_TX), for the default build (`N_SOCKETS` = 8, `N_TLS_SESSIONS` = 4,
`N_INT_CONN` = 8, 1 GbE, `RTT_d` = 2 ms). Symbols as in that section: `R` = 125,000,000 B/s, `K` = 1.25,
`eta_t` = 0.95, `eta_r` = 0.90, `S_snd` = `S_rcv` = 8192, `CEIL_CELL(L_rec)` = 16,896 B, `m` = 10%. Components
are rounded to the nearest byte as in ARCH.

```
BDP        = R x RTT_d                                                    // 250,000 B
M_sock_min = N x (S_snd/eta_t + S_rcv/eta_r)                              // 8 x 17,725.38 -> 141,803 B
M_sock_el  = BDP x K / eta_t  +  BDP x K / eta_r                          // 676,170 B
M_sock     = M_sock_min + M_sock_el                                       // 817,973 B (798.8 KiB)
           x (1+m)                                                        // 878.7 KiB required SOCK with margin
M_tls      = T x 2 x CEIL_CELL(L_rec)                                     // 135,168 B
M_tx       = 64 KiB + 1 KiB x N                                           // 73,728 B
M_ctrl     = max(32 KiB, 16 KiB + 0.75 KiB x N) + 4 KiB x I               // 65,536 B
M_fixed    = M_rxi + M_tx + M_reasm + M_ctrl                              // 303,104 B
M_l2       = PKT_RX + PKT_TX = 98,304 + 98,304                            // 196,608 B (packet path, 4 + 4 queues)
PKT_MEM    >= (1+m) x (M_sock + M_tls + M_fixed + M_l2)                   // 1,598,138 B = 1.524 MiB (1,381,869 B without M_l2)
```

Default `PKT_MEM_SIZE` = **2 MiB**. With the ARCH §7.2 quotas, SOCK = 2048 - (128 + 32 + 72 + 132 + 64 + 96 + 96) = **1428 KiB**
(RX_INGRESS 128, REASM 32, TX 72, TLS_REC 132, CTRL 64, PKT_RX 96, PKT_TX 96; the slack of the 2 MiB macro is given to SOCK). The
required SOCK quota is 878.7 KiB with margin; `TCP.MEM_POOL_BYTES` is the SOCK pool size of the build (1428 KiB at the default; ARCH 00 §7.6).

| Parameter | Default build (1 GbE, N=8, T=4, `PKT_MEM_SIZE` 2 MiB) | `FEAT_10G` build | Meaning |
|---|---|---|---|
| `TCP.SNDBUF_MIN` / `TCP.RCVBUF_MIN` | 8 KiB / 8 KiB (ARCH `S_snd`, `S_rcv`) | 8 KiB / 8 KiB | guaranteed, reserved at socket creation (EN-TCP-206) |
| `TCP.SNDBUF_DEFAULT` / `TCP.RCVBUF_DEFAULT` | 64 KiB / 64 KiB | 256 KiB / 256 KiB | per-socket cap when `open` passes 0 |
| `TCP.SNDBUF_MAX` / `TCP.RCVBUF_MAX` | 256 KiB / 256 KiB | 2 MiB / 2 MiB | largest cap `open`/`setopt` may request |
| `TCP.MEM_POOL_BYTES` | 1428 KiB (SOCK quota); required minimum 878.7 KiB with margin | per MEM build table (ARCH §7.6: `PKT_MEM_SIZE` requirement 11.00 MiB at `FEAT_10G` 8/4, 16 MiB tier) | SOCK = residual of `PKT_MEM_SIZE` after the other pools |
| `TCP.MEM_PRESSURE_LO` / `_HI` | 75% / 95% of the elastic part | same | §15.2 |
| Resulting `rcv_wscale` (EN-TCP-182) | 3 | 6 | from `TCP.RCVBUF_MAX` |

- **EN-TCP-205** [MUST] Buffer accounting MUST charge each connection for the PBM cell bytes it holds (cell
  occupancy, `CELL_SIZE` granularity), not only payload bytes, so that small segments cannot exhaust the pool while
  appearing within the window. To bound the overhead XPT MAY coalesce small in-order segments into full cells; this
  is an EN-ARCH-006 copy point ("TCP coalescing of small writes/segments") and MUST be listed as such. *Ref:* ARCH 00 EN-ARCH-006, §7.2; design (truesize accounting). *Verify:* I + T.
- **EN-TCP-206** [MUST] XPT MUST reserve `TCP.SNDBUF_MIN` + `TCP.RCVBUF_MIN` (in cells) in the SOCK pool when a TCP
  connection or UDP endpoint is created (`open`, accepted connection, `udp_open`) and release it when the entry is
  freed; creation MUST fail with `ST_NO_BUF` (passive: SYN dropped and counted) if the reservation cannot be made. The
  reservation MUST NOT be lent to other sockets. *Ref:* ARCH 00 EN-ARCH-019. *Verify:* T: fill the elastic pool with bulk flows, then open `N_SOCKETS` sockets; each idle socket can still send and receive 8 KiB; a creation beyond the reservable amount returns `ST_NO_BUF`.
- **EN-TCP-207** [MUST] Each connection's send and receive occupancy (cells held, EN-TCP-205) MUST NOT exceed its cap
  (`sndbuf`/`rcvbuf` from `open` or `setopt`, default `TCP.*BUF_DEFAULT`, at most `TCP.*BUF_MAX`); `send` accepts no
  bytes beyond the send cap and the advertised window never exceeds the receive cap minus occupancy. *Ref:* ARCH 00 EN-ARCH-017, EN-ARCH-019; RFC 9293 §3.8.6. *Verify:* T + BLK (IF-18 per-connection occupancy, EN-TCP-563): occupancy <= cap at all times under bulk and small-segment floods.

- **EN-TCP-210** [MUST] The advertised receive window MUST equal free receive buffer space (rounded down to a
  multiple of 2^rcv_wscale), and TCP SHOULD NOT shrink the window (move the right edge left); when space is short it
  MUST instead stop advancing the right edge. *Ref:* RFC 9293 §3.8.6; RFC 7323 §2.4 (rounding). *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-211** [MUST] When a peer shrinks its window (moves the right edge left), XPT MUST retain all data already sent
  beyond the new right edge in the send buffer, MUST NOT count it as lost or retransmit it until the window again
  covers it (zero-window probes excepted), and MUST NOT abort the connection because of the shrink. *Ref:* RFC 9293 §3.8.6; RFC 1122 §4.2.2.16. *Verify:* T: peer advertises a shrunk window; capture shows no retransmission beyond the edge, data delivered intact after the window reopens, connection stays ESTABLISHED.
- **EN-TCP-212** [MUST] Receiver SWS avoidance: the right window edge MUST only be advanced when the increase is at
  least min(RCV.BUFF/2, Eff.snd.MSS). *Ref:* RFC 9293 §3.8.6.2.2; RFC 1122 §4.2.3.3. *Verify:* T (CONF/PERF, TOPO-1/6, CG-TCP-03); VT-CONF-TCP-0212.
- **EN-TCP-213** [MUST] Sender SWS avoidance: data is sent when a full SMSS can be sent, or when PUSHed (or
  NODELAY) and all queued data can be sent, or when at least Fs=1/2 of the max window seen can be sent, or on the
  override timer (`TCP.SWS_OVERRIDE_MS`, default 200 ms). *Ref:* RFC 9293 §3.8.6.2.1; RFC 1122 §4.2.3.4. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-214** [MAY] Receive buffer auto-tuning MAY grow `rcvbuf` up to `TCP.RCVBUF_MAX` based on measured
  delivery rate x RTT, subject to pool pressure; growth is possible because `rcv_wscale` derives from the maximum (EN-TCP-182). *Ref:* design; RFC 7323 §2.2 (shift fixed at SYN). *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).

### 8.2 Nagle

- **EN-TCP-220** [MUST] The Nagle algorithm MUST be implemented and enabled by default: while unacknowledged data is
  outstanding, a sub-SMSS segment is held until all outstanding data is acknowledged or a full SMSS accumulates. It
  MUST be disable-able per connection (NODELAY). *Ref:* RFC 9293 §3.7.4; RFC 896; RFC 1122 §4.2.3.4. *Verify:* T (CONF/PERF, TOPO-1/6, CG-TCP-03); VT-CONF-TCP-0220.

### 8.3 Zero window and persist

- **EN-TCP-225** [MUST] When the peer advertises a zero window and data is queued, TCP MUST arm the persist timer
  (initial RTO, exponential backoff capped at `TCP.PERSIST_MAX_MS`, default 60 s) and send 1-byte zero-window
  probes; probe failures MUST NOT by themselves close the connection as long as the peer ACKs them. *Ref:* RFC 9293 §3.8.6.1; RFC 1122 §4.2.2.17. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-226** [MAY] Under resource exhaustion (§15.2 pressure state CRITICAL), TCP MAY abort connections that have
  been in persist condition longer than `TCP.PERSIST_ABORT_MS` (default 0 = never), reporting `ST_TIMEOUT`. *Ref:* RFC 6429 §2. *Verify:* T (CONF/PERF, TOPO-1/6, CG-TCP-03); VT-CONF-TCP-0226.

### 8.4 Delayed ACK and ACK generation

- **EN-TCP-230** [MUST] TCP MUST ACK at least every second full-sized segment received and MUST NOT delay an ACK
  more than `TCP.DELACK_MS` (default 40 ms; MUST be < 500 ms). *Ref:* RFC 9293 §3.8.6.3; RFC 5681 §4.2; RFC 1122 §4.2.3.2. *Verify:* T (CONF/PERF, TOPO-1/6, CG-TCP-03); VT-CONF-TCP-0230.
- **EN-TCP-231** [MUST] TCP MUST send an immediate ACK when: an out-of-order segment arrives, a segment fills all or
  part of a hole, a FIN arrives, a window update after zero window is due, or a segment arrives with sequence < RCV.NXT
  (duplicate, with D-SACK). *Ref:* RFC 5681 §4.2; RFC 2883 §4; RFC 9293 §3.8.6.3. *Verify:* T (CONF/PERF, TOPO-1/6, CG-TCP-03); VT-CONF-TCP-0231.
- **EN-TCP-232** [SHOULD] TCP SHOULD send ACKs immediately (quick-ACK) for the first `TCP.QUICKACK_SEGS` (default 16)
  segments of a connection and after an idle period, to avoid stalling the peer's slow start. *Ref:* design; RFC 5681 §4.2 ("SHOULD ... not delay" guidance). *Verify:* T (CONF/PERF, TOPO-1/6, CG-TCP-03); VT-CONF-TCP-0232.
- **EN-TCP-233** [MUST] Window updates (no data) MUST be sent when the right edge advances by >= 2*RMSS or by
  RCV.BUFF/2 after the consumer frees buffer (EN-TCP-007). *Ref:* RFC 9293 §3.8.6.2.2. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).

### 8.5 Segmentation (transmit)

- **EN-TCP-240** [MUST] The TX scheduler MUST form segments of at most Eff.snd.MSS (§9) bytes of payload, limited by
  min(cwnd - pipe, SND.UNA + SND.WND - SND.NXT) and by the TX pacing/rate limit if configured. *Ref:* RFC 9293 §3.7, §3.8.6; RFC 5681 §3; RFC 6675 §5 (pipe). *Verify:* T (CONF/PERF, TOPO-1/6, CG-TCP-03); VT-CONF-TCP-0240.
- **EN-TCP-241** [SHOULD] TCP SHOULD pace transmissions at rate = k x cwnd / SRTT (k = 2 in slow start, 1.2 in
  congestion avoidance) when the hardware TX scheduler supports it, to avoid line-rate bursts into shallow switch
  buffers at 1/10 GbE. *Ref:* design (no RFC mandates pacing; hardware support is OI-TCP-06). *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-242** [MAY] Large-send segmentation (one TSI write split into many segments by hardware) MAY be
  implemented inside the device. Hardware/firmware split is OI-TCP-06. *Ref:* design. *Verify:* T (CONF/PERF, TOPO-1/6, CG-TCP-03); VT-CONF-TCP-0242.
- **EN-TCP-243** [MUST] If large-send segmentation is implemented (EN-TCP-242), the resulting segments (sizes, sequence numbers, flags, options, timestamps) MUST be identical to those the scheduler would produce without it (EN-TCP-240). *Ref:* RFC 9293 §3.7; design. *Verify:* T: identical captures with large-send enabled and disabled for the same `send` pattern.

### 8.6 Urgent data

- **EN-TCP-245** [MUST] TCP MUST accept urgent pointers of any length and MUST interpret SEG.UP as pointing to the
  octet following the urgent data. Urgent data MUST be delivered inline (never out of band); `recv` reports the mark
  with the `URG_MARK` flag and `TsiInfo.urg_offset`. XPT MUST NOT send urgent data in v1 (there is no `send` flag for
  it). *Ref:* RFC 9293 §3.8.5; RFC 6093 §4, §5; RFC 1122 §4.2.2.4; IFC 01 IF-07 v0.3 ruling (4). *Verify:* T: a peer segment with URG is delivered in order with `URG_MARK` set and `urg_offset` equal to the urgent pointer; no IF-07 `send` flag produces a URG segment.

## 9. MSS, PMTU and PLPMTUD

```
adv_mss  = lif_mtu - (IPv4 ? 40 : 60)                                  // MSS option we send
snd_mss  = peer_mss_option or (IPv4 ? 536 : 1220)                     // if absent
Eff.snd.MSS = min(snd_mss + 20, pmtu - ip_hdr_len) - tcp_hdr_len_with_options - ip_options_len
```

- **EN-TCP-260** [MUST] The MSS sent MUST be the LIF MTU minus fixed IP and TCP headers (40 IPv4, 60 IPv6) and MUST
  NOT include options; if the peer sends no MSS option, 536 (IPv4) or 1220 (IPv6) MUST be assumed. *Ref:* RFC 9293 §3.7.1; RFC 6691 §2; RFC 8200 §5, §8.3. *Verify:* T (CONF, TOPO-1/3); VT-CONF-TCP-0260.
- **EN-TCP-261** [MUST] The effective send MSS MUST be recomputed on every PMTU change (IF-04 `icmp_ind(PKT_TOO_BIG)`
  after validation per §12.5), and `MSS_CHANGED` raised to the owner. Segments already queued are re-segmented on
  retransmission. *Ref:* RFC 9293 §3.7.2, §3.7.3; RFC 1191 §6.4; RFC 8201 §5.4. *Verify:* T (CONF, TOPO-1/3); VT-CONF-TCP-0261.
- **EN-TCP-262** [MUST] All TCP segments MUST be sent with DF (IPv4); TCP MUST NOT request L3 fragmentation. *Ref:* RFC 9293 §3.7.2; RFC 1191 §3. *Verify:* T (CONF, TOPO-1/3); VT-CONF-TCP-0262.
- **EN-TCP-263** [SHOULD] TCP SHOULD implement Packetization Layer PMTUD (RFC 4821) as a complement to ICMP-based
  PMTUD: (a) black-hole detection: after `TCP.PLPMTU_BH_RTOS` (default 2) consecutive RTOs of full-size segments with
  no PTB, reduce Eff.snd.MSS to `TCP.PLPMTU_BASE_MSS` (default 1024 v4 / 1220 v6 minus headers as computed); (b) probing:
  in congestion avoidance, send one probe segment of a larger size (binary search up to the LIF MTU) at most once per
  `TCP.PLPMTU_PROBE_INTERVAL_S` (default 600 s). *Ref:* RFC 4821 §7, §7.5, §7.6.2; RFC 9293 §3.7.2; RFC 8899 (§5 state machine as design reference; DPLPMTUD for UDP is an application function, §14). *Verify:* T (CONF, TOPO-1/3); VT-CONF-TCP-0263.
- **EN-TCP-264** [MUST] IF-07 `status` (`TsiInfo.pmtu`, `snd_mss`) and `udp_event(PMTU_CHANGED)` MUST expose the current PMTU and Eff.snd.MSS. *Ref:* RFC 8085 §3.2; RFC 1191 §6.4 (inform upper layers). *Verify:* T (counter/IF-19 record check).
- **EN-TCP-265** [MUST] When PLPMTUD (EN-TCP-263) is implemented, loss of a PMTU probe segment MUST NOT trigger a congestion response (no cwnd or ssthresh change) and the probed data MUST be retransmitted in segments of the current Eff.snd.MSS. *Ref:* RFC 4821 §7.6.2, §7.7. *Verify:* T: drop the probe; cwnd unchanged in `TsiInfo`.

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

- **EN-TCP-280** [MUST] XPT MUST compute SRTT, RTTVAR and RTO per RFC 6298 §2 with initial RTO 1 s (`TCP.RTO_INIT_MS`). *Ref:* RFC 6298 §2; RFC 9293 §3.8.1. *Verify:* T (CONF/FI, TOPO-3 IMP-LOSS/REORDER); VT-CONF-TCP-0280.
- **EN-TCP-281** [MUST] `TCP.RTO_MIN_MS` MUST default to 1000 (RFC 6298 §2.4) and MUST be configurable by MGT through
  IF-18 down to 200 ms inclusive and no lower (values below 200 MUST be rejected or clamped to 200). A change applies
  to subsequent RTO calculations; a timer already backing off is not shortened mid-interval. (XPT parameters are on
  IF-18; IF-06 is NET-owned and does not carry `TCP.*`.) *Ref:* RFC 6298 §2.4; RFC 8961 §4; IFC 01 IF-18. *Verify:* T: default floor is 1 s on the wire; after IF-18 sets 200, a low-RTT connection's RTO may be 200 ms; a write of 100 is rejected or clamped.
- **EN-TCP-282** [MUST] `TCP.RTO_MAX_MS` MUST be >= 60 s (default 60 s). Backoff MUST double the RTO on each
  expiry. *Ref:* RFC 6298 §2.5, §5.5. *Verify:* T (CONF/FI, TOPO-3 IMP-LOSS/REORDER); VT-CONF-TCP-0282.
- **EN-TCP-283** [MUST] RTT samples MUST NOT be taken from retransmitted segments unless the timestamp option
  disambiguates them (Karn's algorithm); with timestamps, samples come from TSecr of ACKs that advance SND.UNA. At
  least one sample per RTT MUST be taken. *Ref:* RFC 6298 §3; RFC 7323 §4.1, §4.2. *Verify:* T (CONF/FI, TOPO-3 IMP-LOSS/REORDER); VT-CONF-TCP-0283.
- **EN-TCP-284** [MUST] Timer management MUST follow RFC 6298 §5: start when data is sent and the timer is not
  running; stop when all data is acknowledged; restart on ACK of new data. *Ref:* RFC 6298 §5.1-§5.3. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-285** [MUST] If the SYN or SYN-ACK was retransmitted and the RTT was not measured, the RTO MUST be reset to
  3 s when data transmission begins. *Ref:* RFC 6298 §5.7. *Verify:* T (CONF/FI, TOPO-3 IMP-LOSS/REORDER); VT-CONF-TCP-0285.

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

- **EN-TCP-290** [MUST] When SACK is negotiated, XPT MUST use RACK-TLP as its loss detection algorithm, including
  time-based loss marking with a reordering window, DSACK-driven reordering window adaptation, reordering timer, and
  Tail Loss Probe, as specified in RFC 8985 §6-§8. *Ref:* RFC 8985 §3, §6, §7, §8. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-291** [MUST] Per-segment transmit timestamps MUST have resolution <= 1 ms (baseline: IF-17 `now()` at 1 us
  granularity truncated to 10 us) and MUST be updated on every (re)transmission. *Ref:* RFC 8985 §4 (requirements: per-segment xmit time); design. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-292** [MUST] Lost segments detected by RACK MUST enter fast recovery (once per round) and be
  retransmitted according to the congestion controller's sending rate (PRR, §11.4). *Ref:* RFC 8985 §9.3 (interaction with CC); RFC 6937 §3. *Verify:* T (CONF/FI, TOPO-3 IMP-LOSS/REORDER); VT-CONF-TCP-0292.
- **EN-TCP-293** [MUST] TLP loss detection: if the ACK for the TLP indicates the probe repaired a single loss
  (TLP.is_retrans and DSACK for TLP.end_seq not received), XPT MUST invoke one congestion response (cc_on_loss). *Ref:* RFC 8985 §7.4. *Verify:* T (CONF/FI, TOPO-3 IMP-LOSS/REORDER); VT-CONF-TCP-0293.
- **EN-TCP-294** [MUST] Without SACK, XPT MUST use DupThresh = 3 duplicate ACKs to enter fast retransmit/fast recovery
  and RFC 6582 NewReno partial-ACK handling, with RFC 3042 Limited Transmit. TLP MAY still be used. *Ref:* RFC 5681 §3.2; RFC 6582 §3.2; RFC 3042 §2; RFC 8985 §7 (TLP without SACK not required). *Verify:* T (CONF/FI, TOPO-3 IMP-LOSS/REORDER); VT-CONF-TCP-0294.
- **EN-TCP-295** [MUST] XPT MUST NOT discard SACKed data from the send buffer before it is cumulatively
  acknowledged (receiver may renege). On RTO, the SACK scoreboard MUST be cleared. *Ref:* RFC 2018 §8; RFC 6675 §5.1. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-296** [MUST] XPT as receiver MUST NOT renege on SACKed data except under §15.2 CRITICAL pressure; when it
  does, it MUST discard whole out-of-order runs and stop reporting them. *Ref:* RFC 2018 §8; design. *Verify:* T (CONF/FI, TOPO-3 IMP-LOSS/REORDER); VT-CONF-TCP-0296.
- **EN-TCP-297** [SHOULD] Spurious retransmission detection SHOULD be implemented using DSACK and timestamps, and
  SHOULD undo the congestion response when a retransmission is shown spurious (CUBIC §11.3 undo; NewReno restore of
  cwnd/ssthresh). F-RTO MAY be used for RTO spuriousness. *Ref:* RFC 2883 §5; RFC 3522 (Eifel detection); RFC 4015 (Eifel response); RFC 5682 (F-RTO); RFC 9438 §4.9. *Verify:* T (CONF/FI, TOPO-3 IMP-LOSS/REORDER); VT-CONF-TCP-0297.

## 11. Congestion control

### 11.1 Framework and hardware/firmware split

Congestion control is per connection, selected at `open` (`cc_algo`). NewReno is mandatory and is the default
(`TCP.CC_DEFAULT` = NewReno; `CcAlgo` value `CC_NEWRENO`). CUBIC is present only in builds with `FEAT_CUBIC` (ARCH 00
§2, default off). Module interface (internal to XPT, not an IFC interface):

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
`cwnd_target` and a per-ACK increment (`incr_per_acked_byte`) the RTL applies between updates. The equivalence bound with per-ACK RFC behavior is EN-TCP-331.

- **EN-TCP-330** [MUST] XPT MUST implement NewReno (RFC 5681 + RFC 6582), selectable per connection; the default
  `TCP.CC_DEFAULT` MUST be NewReno. CUBIC is not required. *Ref:* RFC 5681 §3; RFC 6582 §3. *Verify:* T: default and explicitly selected NewReno connections follow RFC 5681/6582 window traces; `open` with default `cc_algo` reports NewReno in `TsiInfo`.
- **EN-TCP-331** [MUST] The hardware/firmware split above MUST NOT change observable sending behavior beyond one
  `TCP.CC_FW_PERIOD` of lag in cwnd growth; cwnd reductions (loss, RTO, ECN) MUST take effect before the next
  transmission. *Ref:* ARCH 00 §4, EN-ARCH-003, EN-ARCH-004; RFC 5681 §3.1 (reduction on loss). *Verify:* T (CONF/PERF, TOPO-3/6); VT-CONF-TCP-0331.
- **EN-TCP-332** [MUST] BBR (which has no RFC) and every congestion-control algorithm other than NewReno (EN-TCP-330) and, under `FEAT_CUBIC`, CUBIC are out of
  v1 (Project Lead ruling OI-TCP-14, 2026-12-04): an `open` or `setopt` that requests any other `cc_algo` value MUST fail with `ST_UNSUPP` and MUST NOT allocate a TCB,
  as EN-TCP-348. Later versions may add `cc_algo` values without changing IF-07 (minor version). *Ref:* IFC 01 §3.11; design (Project Lead ruling). *Verify:* T (CONF/PERF,
  TOPO-3/6): a request for an unknown algorithm (including a BBR code point) returns `ST_UNSUPP`; VT-CONF-TCP-0332.

### 11.2 Common rules

- **EN-TCP-335** [MUST] Initial window: `IW = min(10*SMSS, max(2*SMSS, 14600))` (`TCP.IW_SEGS` = 10, configurable
  down to the RFC 5681 value `IW` = 2..4 SMSS). IW10 follows experimental RFC 6928 and is an approved deviation (D4).
  Loss window after RTO = 1 SMSS. *Ref:* RFC 6928 §2; RFC 5681 §3.1. *Verify:* I + T: first flight after a handshake is at most 10 SMSS and at most 14,600 bytes; a configured RFC 5681 IW is honoured.
- **EN-TCP-336** [MUST] Slow start MUST increase cwnd by min(N, SMSS) per ACK, where N is bytes newly acknowledged
  (appropriate byte counting with L = 1 SMSS); slow start applies while cwnd < ssthresh. *Ref:* RFC 5681 §3.1; RFC 3465 §2.1. *Verify:* T (CONF/PERF, TOPO-3/6); VT-CONF-TCP-0336.
- **EN-TCP-337** [MUST] On RTO, ssthresh MUST be set by the algorithm's decrease rule (NewReno: max(FlightSize/2,
  2*SMSS)) unless the RTO is a repeat of the same loss, and cwnd MUST be set to 1 SMSS. *Ref:* RFC 5681 §3.1 eq. (4); RFC 9438 §4.8. *Verify:* T (CONF/PERF, TOPO-3/6); VT-CONF-TCP-0337.
- **EN-TCP-338** [MUST] After an idle period longer than RTO, cwnd MUST be reduced to min(cwnd, RW) where RW =
  min(IW, cwnd) (restart window). RFC 7661 New-CWV MAY replace this (`TCP.CWV` = RFC5681 | RFC7661). *Ref:* RFC 5681 §4.1; RFC 7661 §4. *Verify:* T (CONF/PERF, TOPO-3/6); VT-CONF-TCP-0338.
- **EN-TCP-339** [MUST] cwnd MUST NOT grow while the connection is application-limited or receive-window-limited
  (cwnd validation). *Ref:* RFC 9438 §5 (application-limited flows discussion); RFC 7661 §4.3; RFC 5681 §4.1. *Verify:* T (CONF/PERF, TOPO-3/6); VT-CONF-TCP-0339.
- **EN-TCP-340** [SHOULD] Hybrid Slow Start (HyStart++) SHOULD be used with both algorithms to exit slow start on RTT
  increase. *Ref:* RFC 9406 §4. *Verify:* T (CONF/PERF, TOPO-3/6); VT-CONF-TCP-0340.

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

- **EN-TCP-345** [MUST] NewReno MUST follow RFC 5681 §3 and RFC 6582 §3.2 (including the "recover" variable and
  partial-ACK retransmission when SACK is not in use). *Ref:* RFC 5681 §3; RFC 6582 §3.2. *Verify:* T (CONF/PERF, TOPO-3/6); VT-CONF-TCP-0345.
- **EN-TCP-346** [MUST] [FEAT_CUBIC] CUBIC MUST implement the window increase function, Reno-friendly region,
  concave/convex regions, multiplicative decrease with beta_cubic = 0.7, fast convergence, timeout behavior and
  spurious-event undo of RFC 9438. *Ref:* RFC 9438 §4.1-§4.9; ARCH 00 `FEAT_CUBIC`. *Verify:* T (`FEAT_CUBIC` builds): RFC 9438 window traces.
- **EN-TCP-347** [MUST] [FEAT_CUBIC] Fast convergence MUST be enabled by default (`TCP.CUBIC_FAST_CONV` = on). *Ref:* RFC 9438 §4.7; ARCH 00 `FEAT_CUBIC`. *Verify:* T (`FEAT_CUBIC` builds): W_max is reduced on a second, smaller loss epoch.
- **EN-TCP-348** [MUST] An `open` or `setopt` that requests CUBIC (`CcAlgo` = `CC_CUBIC`) MUST fail with `ST_UNSUPP`
  when the build excludes `FEAT_CUBIC`, and MUST NOT allocate a TCB in that case. *Ref:* IFC 01 IF-07 v0.3 ruling (2); ARCH 00 `FEAT_CUBIC`. *Verify:* T (default build, `FEAT_CUBIC` off): `open` with `cc_algo=CC_CUBIC` returns `ST_UNSUPP` and no TCB is allocated. T (`FEAT_CUBIC` on): the same `open` succeeds and `TsiInfo.cc_algo` is CUBIC.

### 11.4 Loss recovery sending: PRR

- **EN-TCP-350** [SHOULD] During fast recovery, the amount sent SHOULD be governed by Proportional Rate Reduction
  (PRR with the SSRB bound), so that cwnd converges to ssthresh at the end of recovery. *Ref:* RFC 6937 §3. *Verify:* T (CONF/PERF, TOPO-3/6); VT-CONF-TCP-0350.
- **EN-TCP-351** [MUST] `pipe` (bytes in flight) MUST be computed per RFC 6675 SetPipe using SACK and RACK LOST marks. *Ref:* RFC 6675 §4; RFC 8985 §9.3. *Verify:* T (CONF/PERF, TOPO-3/6); VT-CONF-TCP-0351.

### 11.5 ECN

- **EN-TCP-355** [MUST] When ECN has been negotiated (EN-TCP-188), XPT MUST set ECT(0) on data segments (not on SYN, pure
  ACKs, retransmissions or window probes), echo CE with ECE until CWR is received, and treat ECE as a congestion event
  once per RTT (`cc_on_ecn_ce`) with CWR set on the next data segment. *Ref:* RFC 3168 §6.1.1-§6.1.5; RFC 8311 §4.1. *Verify:* T (counter/IF-19 record check).
- **EN-TCP-357** [MAY] [FEAT_CUBIC] CUBIC MAY use beta = 0.85 for ECE-triggered reductions (ABE, `TCP.CUBIC_ABE`,
  default off). *Ref:* RFC 8511 §3; ARCH 00 `FEAT_CUBIC`. *Verify:* T (`FEAT_CUBIC` builds, ABE on): ECE reduces cwnd by 0.15 rather than 0.3.

## 12. Connection management

### 12.1 Close and orphaned connections

- **EN-TCP-380** [MUST] `shutdown(WR)` / `close` MUST send FIN only after all queued data, and the connection remains
  able to receive (half-close) until the peer's FIN or `close`. *Ref:* RFC 9293 §3.6, §3.6.1, §3.10.4. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0380.
- **EN-TCP-381** [SHOULD] `close` with unread received data, or receipt of data after `close` (owner no longer
  reading), SHOULD cause a RST to be sent and the connection aborted (`TCP.RST_ON_DATA_LOSS`, default on). *Ref:* RFC 1122 §4.2.2.13; RFC 9293 §3.6 (half-duplex close). *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0381.
- **EN-TCP-382** [MUST] After `close`, the connection is orphaned: XPT completes the FIN handshake autonomously.
  Orphaned connections in FIN_WAIT_2 MUST be freed after `TCP.FIN_WAIT2_MS` (default 60 s). Orphans count against
  `N_SOCKETS` until they enter TIME-WAIT (moved to the TIME-WAIT table) or CLOSED. *Ref:* RFC 9293 §3.6 (close is "I have no more to send"); design (resource bound, matches common practice). *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0382.
- **EN-TCP-383** [MUST] LINGER0 (`close` with linger 0) MUST behave as `abort` (RST, no TIME-WAIT). *Ref:* RFC 9293 §3.10.5; design. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0383.

### 12.2 R1/R2 and user timeout

- **EN-TCP-385** [MUST] XPT MUST maintain retransmission thresholds: R1 = 3 retransmissions of the same segment ->
  advise NET to re-validate the route (IF-04 `route_query`) and raise `SOFT_ERROR` to the owner; R2 =
  `user_timeout_ms` or `TCP.R2_MS` (default 100 s, MUST be >= 100 s) of failed retransmission -> abort with
  `ST_TIMEOUT`. For SYN, R2 = `TCP.SYN_R2_MS` (default 180 s, MUST be >= 180 s). *Ref:* RFC 9293 §3.8.3; RFC 1122 §4.2.3.5. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0385.

### 12.3 TIME-WAIT handling

TIME-WAIT is held in a **lightweight table** of `N_TW_ENTRIES` entries (parameter `TCP.TW_MAX` is the same value;
default 4 x `N_SOCKETS` = 32 at the v0.4 default). A TIME-WAIT entry is not a socket and MUST NOT occupy a
connection-table slot (EN-TCP-394). Fields are only: zone, 4-tuple, SND.NXT, RCV.NXT, `ts_ok`, TS.Recent (valid if
`ts_ok`), expiry. TS offset is not retained (it is not needed once the TCB is gone). Transition, lookup order, full-table
behavior and RFC 6191 SYN reuse are specified below.

```
tcb_to_tw(tcb):                                 // rows 33, 35, 37
  if tw_table.occupancy == N_TW_ENTRIES:
      evict per EN-TCP-393                      // always makes room
  e = {zone, 4-tuple, SND.NXT, RCV.NXT, ts_ok, TS.Recent, expiry = now + 2*MSL}
  insert e in expiry-ordered TW list            // FIN-restart re-inserts at the tail
  release tcb SOCK cells (guaranteed and elastic) and the N_SOCKETS / N_INT_CONN slot
  retire ConnId generation; owner already saw CLOSED (orphan) or close completed
```

- **EN-TCP-390** [MUST] TIME-WAIT MUST last 2 x MSL. `TCP.MSL_S` default 30 s (TIME-WAIT 60 s), range 15-120 s. RFC 9293
  specifies MSL = 2 min; the shorter default is an approved deviation (D1), justified by timestamps/PAWS (EN-TCP-185/186)
  and RFC 6191. *Ref:* RFC 9293 §3.4.2, §3.6; RFC 7323 §5.8; RFC 6191 §1. *Verify:* I + T: a closed connection's TW entry expires at 2 x `TCP.MSL_S`; a configured 15-120 s MSL is honoured.
- **EN-TCP-391** [MUST] In TIME-WAIT, a retransmitted FIN MUST be ACKed and restart the 2MSL timer; RSTs MUST be
  ignored (TIME-WAIT assassination protection). *Ref:* RFC 9293 §3.10.7.4; RFC 1337 §3. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-392** [MUST] A new SYN matching a TIME-WAIT entry MUST NOT reopen the connection unless (a) timestamps were
  in use and the SYN's TSval > TS.Recent, or (b) no timestamps and the SYN's sequence number > RCV.NXT of the old
  connection; if it reopens, the new ISN MUST exceed the old SND.NXT; in every other case the SYN is handled per row
  41/43. *Ref:* RFC 6191 §2; RFC 1122 §4.2.2.13; RFC 9293 §3.10.7.4. *Verify:* T (CONF, TOPO-1, CS-TCP): SYNs that
  fail (a) and (b) in TIME-WAIT are not accepted as a new connection (rows 41/43); a reopened connection has ISN > old
  SND.NXT; VT-CONF-TCP-0392.
- **EN-TCP-398** [MAY] When the conditions of EN-TCP-392 hold, XPT MAY reopen the connection from TIME-WAIT with the
  new SYN (`TCP.TW_REOPEN`, default ON); with `TCP.TW_REOPEN` OFF it handles the SYN per row 41/43. *Ref:* RFC 6191
  §2; RFC 1122 §4.2.2.13. *Verify:* T (CONF, TOPO-1, CS-TCP): with the option ON a qualifying SYN reopens, OFF it
  follows row 41/43; VT-CONF-TCP-0398.
- **EN-TCP-393** [MUST] When a connection must enter TIME-WAIT and the table already holds `N_TW_ENTRIES` entries, XPT
  MUST evict one existing entry, count the event, raise an IF-19 WARN (rate-limited, code 0x2104) and then insert the
  new entry. Eviction MUST follow the RFC 6191 timestamp rules: evict the closest-to-expiry entry among those with
  `ts_ok` true (a later SYN can be validated by TSval); only if no such entry exists, evict the closest-to-expiry
  entry with `ts_ok` false (EN-TCP-154). Active opens MUST avoid 4-tuples still present in the table (EN-TCP-082). *Ref:* RFC 6191 §2, §4; RFC 6056 §3.1; design. *Verify:* T: fill the TW table, close one more connection; occupancy stays at `N_TW_ENTRIES`; the evicted 4-tuple is the closest-to-expiry `ts_ok` entry; IF-19 0x2104 is raised.
- **EN-TCP-394** [MUST] TIME-WAIT state MUST live only in the lightweight table of `N_TW_ENTRIES` entries and MUST NOT
  occupy a connection-table (`N_SOCKETS` or `N_INT_CONN`) slot or retain send/receive buffers. On the TCB-to-TW
  transition (state-table rows 33, 35, 37) XPT MUST copy the fields listed above, set expiry = now + 2 x MSL, release
  the TCB's SOCK cells and slot, and insert the TW entry. Lookup of an incoming segment MUST try, in this order:
  (1) connection-table TCB, (2) TIME-WAIT table, (3) SYN cache, (4) listener (EN-TCP-060). RFC 6191 SYN reuse is
  EN-TCP-392. *Ref:* RFC 9293 §3.6; RFC 6191 §2; design (socket-slot conservation at small `N_SOCKETS`). *Verify:* T: close `N_SOCKETS` connections into TW, then `open` `N_SOCKETS` new connections (must succeed); IF-18 shows `N_TW_ENTRIES` occupancy and no TCB slot held for the closed connections; TW fields match the last SND.NXT, RCV.NXT and TS.Recent.

### 12.4 Keepalive

- **EN-TCP-395** [MUST] Keepalive MUST be off by default and MAY be enabled per connection (KEEPALIVE flag at `open` or `setopt`). *Ref:* RFC 9293 §3.8.4; RFC 1122 §4.2.3.6. *Verify:* T: idle connection > `TCP.KA_IDLE_S` without the flag sends no probe.
- **EN-TCP-396** [MUST] The idle interval MUST be configurable and default to no less than 2 hours
  (`TCP.KA_IDLE_S` = 7200); probes are sent every `TCP.KA_INTVL_S` (default 75 s) up to `TCP.KA_CNT` (default 9)
  unanswered probes before aborting with `ST_TIMEOUT`. The failure of a single probe MUST NOT abort the connection.
  A probe is a segment with SEG.SEQ = SND.NXT - 1 and 0 or 1 byte of garbage data. *Ref:* RFC 9293 §3.8.4; RFC 1122 §4.2.3.6. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0396.
- **EN-TCP-397** [MUST] Keepalive probes MUST NOT be counted as data for R2 and MUST NOT carry new data. *Ref:* RFC 9293 §3.8.4. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0397.

### 12.5 ICMP and soft/hard errors

- **EN-TCP-400** [MUST] An IF-04 `icmp_ind` for TCP MUST be accepted only if it matches an existing connection's
  4-tuple and its `quoted_seq` lies within [SND.UNA, SND.NXT); otherwise it is dropped and counted. *Ref:* RFC 5927 §4.1; RFC 9293 §3.9.2.2. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0400.
- **EN-TCP-401** [MUST] In synchronized states, Destination Unreachable codes 2, 3, 4 (v4) / 1, 4 (v6) and all other
  unreachables MUST be treated as soft errors (reported via `SOFT_ERROR`, used only if R2 later fires); XPT MUST NOT
  abort an established connection on ICMP unreachables. In SYN-SENT, hard errors (protocol/port unreachable,
  admin-prohibited) abort with `ST_UNREACH` per `TCP.ICMP_HARD_IN_SYNSENT` (default ABORT). *Ref:* RFC 5461 §4; RFC 1122 §4.2.3.9; RFC 9293 §3.9.2.2. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0401.
- **EN-TCP-402** [MUST] PTB / Frag Needed for TCP MUST be applied only if the reported MTU is less than the current
  PMTU and the quoted sequence is valid (EN-TCP-400); the MSS is reduced per §9 and the lost segment retransmitted
  immediately without a congestion response. *Ref:* RFC 5927 §7.2; RFC 1191 §6.4; RFC 8201 §5.4; RFC 4821 §7.7. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0402.
- **EN-TCP-403** [MUST] Source Quench MUST be ignored. *Ref:* RFC 6633 §3; RFC 9293 §3.9.2.2. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0403.
- **EN-TCP-404** [MUST] Time Exceeded and Parameter Problem MUST be passed to the owner as `SOFT_ERROR` only. *Ref:* RFC 1122 §4.2.3.9. *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); VT-CONF-TCP-0404.

### 12.6 Local address removal

- **EN-TCP-405** [MUST] On IF-04 `addr_event(REMOVED | DUPLICATE)`, connections and endpoints bound to that address
  MUST be aborted (RST not sent, since the address is gone) with `ST_XPT_ADDR_NOT_AVAIL`; on DEPRECATED, existing
  connections continue unchanged. *Ref:* RFC 4862 §5.5.4; RFC 5227 §2.4; design. *Verify:* T (counter/IF-19 record check).

### 12.7 Reset generation

- **EN-TCP-406** [MUST] RST segments MUST follow RFC 9293 §3.5.2 sequence-number rules (see §5.2 rows 3, 6, 9, 18),
  carry no data (except as permitted for diagnostics, not used), and be sent from the CTRL pool. *Ref:* RFC 9293 §3.5.2; RFC 1122 §4.2.2.12; ARCH EN-ARCH-009. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).

### 12.8 TCP Fast Open (`FEAT_TFO`)

Applies only when `FEAT_TFO` (ARCH tag `TFO`) is enabled. TFO is an XPT option for non-TLS owners only; it is decoupled from
TLS 1.3 early data, which is not in v1 (TLS 30 EN-TLS-070, OI-TLS-18), so OI-ARCH-17 (0-RTT with TFO) is moot in v1.

- **EN-TCP-410** [MAY] [FEAT_TFO] XPT MAY implement the RFC 7413 client and server; server-side TFO is off by default
  (`TCP.TFO_SERVER` = off). *Ref:* RFC 7413 §4; ARCH 00 §2 (`TFO`). *Verify:* T (CONF/DEV, TOPO-1, CS-TCP); FEAT_TFO builds; VT-CONF-TCP-0410.
- **EN-TCP-411** [MUST] [FEAT_TFO] In v1 a TLS-owned connection MUST NOT use TCP Fast Open data. XPT MUST reject with
  `ST_UNSUPP` (chain returned to the requester, EN-IFC-011) an ACTIVE `open` whose owner is TLS and that carries
  `early_data` or flag bit8 (TFO); for a PASSIVE `open` owned by TLS, and for connections accepted from it, XPT MUST
  NOT enable server-side TFO, MUST NOT acknowledge or deliver data carried in a SYN and MUST NOT issue TFO cookies.
  TFO remains an XPT option under `FEAT_TFO` for non-TLS owners (SCE plain sockets), server-side off by default
  (`TCP.TFO_SERVER` = off). The rule exists because TLS 1.3 0-RTT is not in v1 (TLS 30 EN-TLS-070, OI-TLS-18); if
  0-RTT returns, this requirement is revisited with the replay considerations of RFC 8446 §8. *Ref:* RFC 7413 §6.3;
  RFC 8446 §8; TLS 30 EN-TLS-070; OI-TLS-18. *Verify:* T (CONF, TOPO-1, CS-TCP; FEAT_TFO builds): a TLS-owned ACTIVE
  `open` with `early_data` or bit8 returns `ST_UNSUPP` and the chain; a SYN with data and a valid cookie to a
  TLS-owned listener is acknowledged only for the SYN, no cookie is issued and no data reaches TLS before the
  handshake completes; plain-owner TFO is unaffected; VT-CONF-TCP-0411.
- **EN-TCP-412** [MUST] [FEAT_TFO] When TFO is implemented: server cookies MUST be AES-128(key, client IP) truncated to
  8 bytes (or a SEC-approved PRF, OI-TCP-05) with a rotatable key from IF-12; SYN data MUST be delivered to the owner
  only after cookie validation; the client cookie cache MUST be bounded (`TCP.TFO_CACHE_MAX`, default 16); and the
  client MUST fall back to a regular handshake on cookie failure, timeout of a SYN-with-data, or an ICMP error for it. *Ref:* RFC 7413 §4.1, §4.2, §4.3, §6. *Verify:* T (FEAT_TFO builds): invalid cookie -> data not delivered before 3WHS; cache bound; fallback cases.

## 13. Timer subsystem

XPT builds its timers on PLT IF-17 (`arm`, `cancel`, `expire`, `now`; 10 us granularity baseline). Capacity is the
derived `TMR_CAP` (ARCH EN-ARCH-023, IFC EN-IFC-030), the sum of per-block budgets; XPT's term is `XPT.TMR_MAX` below.
`expiry_us` remains u32 (~71.6 min); longer deadlines re-arm (EN-TCP-423). XPT multiplexes all per-connection
deadlines onto **three slots per TCB** (and per internal connection) plus a few **class timers**:

| Slot / class | Multiplexed deadlines (earliest wins) | Typical range |
|---|---|---|
| Per TCB: RTX | RTO, TLP PTO, RACK reordering timer, persist (zero-window probe), SYN/SYN-ACK retransmit | 1 ms - 120 s |
| Per TCB: ACK | Delayed ACK, cork/SWS override | 1 - 500 ms |
| Per TCB: LONG | Keepalive, FIN_WAIT_2 orphan timeout, user timeout/R2 deadline, PLPMTU probe interval | 1 s - hours |
| Class: SYN cache | One IF-17 timer; entries in a deadline-ordered list (SYN-ACK retransmit, expiry) | |
| Class: TIME-WAIT | One IF-17 timer; FIFO list (constant 2MSL lifetime makes insertion order = expiry order) | |
| Class: UDP / misc | Cookie secret rotation, ephemeral table reseed, counters | |

- **EN-TCP-420** [MUST] XPT MUST NOT have more than `XPT.TMR_MAX` = 3 x (`N_SOCKETS` + `N_INT_CONN`) + 4 IF-17 timers
  armed at any time: three per-entry slots plus four class timers (SYN-cache list, TIME-WAIT list, UDP/misc, spare).
  `N_TW_ENTRIES` does not add per-entry timers: the TIME-WAIT class uses one IF-17 timer and an expiry-ordered list
  (a restarted 2MSL is a re-insert at the tail, EN-TCP-391). At the default build this is 3 x (8 + 8) + 4 = 52.
  Device-wide capacity is `TMR_CAP` = `TMR_XPT` + `TMR_NET` + `TMR_TLS` + `TMR_SCE` + `TMR_MGT` + `TMR_LNK` + `TMR_SPARE` with
  `TMR_TLS` = 2 x `N_TLS_SESSIONS` + 4, `TMR_SCE` = 4, `TMR_MGT` = 8, `TMR_LNK` = 2 x `N_LINKS`, `TMR_SPARE` = 4 and `TMR_NET` = `L3.TMR_MAX`
  (EN-L3-027), giving 102 at the 8/4 default (52 + 20 + 12 + 4 + 8 + 2 + 4) and 326 at 64/32 (ARCH 00 §7.5). *Ref:* ARCH 00 EN-ARCH-023; IFC 01 EN-IFC-030, IF-17; design. *Verify:* BLK: IF-17 monitor records the maximum concurrently armed XPT timers during the VER ST-03 stress run; must be <= `XPT.TMR_MAX`; device total <= `TMR_CAP`.
- **EN-TCP-421** [MUST] Timer expiry MUST never fire earlier than the deadline; it MAY fire late by at most one IF-17
  granularity plus processing latency (`TCP.TMR_SLACK_US`, TBD, target 100 us). *Ref:* RFC 6298 §4 (granularity); RFC 8985 §8 (timer accuracy for RACK/TLP); design. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-422** [MUST] Re-arming a slot MUST cancel the previous IF-17 timer; an `expire` racing a `cancel` MUST be
  recognized via the cookie (ConnId + generation + slot + arm sequence) and ignored. *Ref:* IFC 01 IF-17 (`cancel` returns ST_NOT_FOUND if fired), EN-IFC-007. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-423** [MUST] Deadlines beyond the IF-17 `expiry_us` range (u32 us, ~71.6 min; e.g. 2 h keepalive) MUST be
  implemented by arming the maximum and re-arming on expiry until the deadline is reached. *Ref:* IFC 01 IF-17; RFC 9293 §3.8.4 (>= 2 h keepalive); design. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-424** [MUST] The timestamp clock (`TCP.TS_HZ` = 1000) and RACK transmit timestamps MUST be derived from
  IF-17 `now()` (monotonic). *Ref:* RFC 7323 §5.4; RFC 8985 §4. *Verify:* T + BLK (IF-17 monitor).
- **EN-TCP-425** [MUST] Delayed-ACK and RTX expiries MUST be processed with higher priority than LONG and class
  expiries. *Ref:* RFC 9293 §3.8.6.3 (ACK delay bound); design. *Verify:* T + BLK (IF-17 monitor) on P-SIM, and CONF on TOPO-1; VT-CONF-TCP-0425.
- **EN-TCP-426** [MUST] All XPT timing (timers, RTT, RACK, TS clock, the ISN time component of RFC 6528 and the
  SYN-cookie time counter) MUST derive from IF-17 and from no other clock, so that the ARCH test-mode time scaling of
  IF-17 (`tm_scale`, `tm_warp`, `tm_freeze`, available only with test mode active, EN-ARCH-020, EN-IFC-029) scales
  every XPT timer consistently; XPT MUST NOT use free-running internal clocks. *Ref:* ARCH 00 §9 item 2, EN-ARCH-020;
  IFC 01 IF-17, EN-IFC-029. *Verify:* BLK (IF-17 monitor, P-SIM) + T (CONF, TOPO-1) in ARCH test mode with `tm_scale`
  factor k: RTO, delayed-ACK, keepalive, TIME-WAIT, SYN-cookie epoch and TSval scale by k; with `tm_freeze` no XPT
  timer fires and TSval is constant; VT-BLK-TCP-0426, VT-CONF-TCP-0426.

## 14. UDP

- **EN-TCP-450** [MUST] UDP MUST implement RFC 768: 8-byte header, length validation (UDP length <= IP payload length;
  shorter is trimmed, longer is dropped). *Ref:* RFC 768; RFC 1122 §4.1.3.4. *Verify:* T (CONF, TOPO-1/4, CS-UDP, CG-TCP-04); VT-CONF-TCP-0450.
- **EN-TCP-451** [MUST] IPv4: XPT MUST generate UDP checksums by default (`UDP.TX_CSUM4` = on) and MUST verify
  non-zero received checksums; zero received checksum is accepted on IPv4. IPv6: checksum MUST be generated and a
  zero checksum MUST cause discard (RFC 6935/6936 tunnel exception not supported). *Ref:* RFC 768; RFC 1122 §4.1.3.4; RFC 8200 §8.1. *Verify:* T (CONF, TOPO-1/4, CS-UDP, CG-TCP-04); VT-CONF-TCP-0451.
- **EN-TCP-452** [MUST] Demultiplexing MUST deliver unicast datagrams to the endpoint with the most specific match:
  connected (local addr, local port, remote addr, remote port) > bound (local addr, port) > wildcard (any, port).
  Broadcast and multicast datagrams MUST be delivered to every endpoint bound to the port that has joined the
  group (multicast) or is bound to the wildcard/broadcast-capable address (broadcast), each receiving its own
  reference (IF-16 `ref`, read-only per EN-IFC-010). *Ref:* RFC 1122 §4.1.3.5, §3.3.6; RFC 1112 §6.1; IFC 01 EN-IFC-010. *Verify:* T (CONF, TOPO-1/4, CS-UDP, CG-TCP-04); VT-CONF-TCP-0452.
- **EN-TCP-453** [SHOULD] A unicast datagram for a port with no endpoint SHOULD elicit ICMP Port Unreachable (via NET,
  rate-limited). With `L3.SHARED_IP` = ON this applies only to device-owned ports (EN-TCP-583). *Ref:* RFC 1122 §4.1.3.1, §3.2.2.1; RFC 4443 §3.1. *Verify:* T (CONF, TOPO-1/4, CS-UDP, CG-TCP-04); VT-CONF-TCP-0453.
- **EN-TCP-454** [MUST] Each endpoint's receive queue MUST be bounded by `UDP.RXQ_BYTES` (default 16 KiB, cell
  occupancy) and `UDP.RXQ_DGRAMS` (default 32); on overflow the arriving datagram is dropped and counted (UDP drop
  point, ARCH 00 §7.4). Datagram boundaries MUST be preserved; a datagram larger than the consumer's buffer is
  returned truncated with `truncated` = true. *Ref:* RFC 768; RFC 8085 §3.1.9 (no receiver flow control); ARCH 00 §7.4. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-455** [MUST] `udp_sendto` MUST reject datagrams larger than `UDP.MAX_DGRAM` (default = `L3.FRAG_TX_MAX`)
  and, when `df` is set, larger than the PMTU, with `ST_XPT_MSG_TOO_BIG`; otherwise NET may fragment (IF-04
  `frag_allow`). *Ref:* RFC 8085 §3.2; RFC 8200 §5; RFC 1191 §3. *Verify:* T (CONF, TOPO-1/4, CS-UDP, CG-TCP-04); VT-CONF-TCP-0455.
- **EN-TCP-456** [MUST] UDP endpoints MUST receive ICMP errors for their flows as `udp_event(ICMP_ERROR)` (connected
  endpoints) and PMTU changes as `udp_event(PMTU_CHANGED)`, so applications can implement DPLPMTUD (RFC 8899) and
  RFC 8085 congestion control; XPT does not implement datagram congestion control itself. *Ref:* RFC 8085 §3.1, §3.2, §5.2; RFC 8899 §4.6; RFC 1122 §4.1.3.3. *Verify:* T (counter/IF-19 record check).
- **EN-TCP-457** [MUST] `udp_sendto`/`udp_recvfrom` MUST let the consumer set and read TOS/traffic class and ECN, TTL
  / hop limit, and DF, and read the destination address and LIF of received datagrams. *Ref:* RFC 8085 §3.1.5, §5.1; RFC 1122 §4.1.4; RFC 3542 (advanced API semantics, informative). *Verify:* T (CONF, TOPO-1/4, CS-UDP, CG-TCP-04); VT-CONF-TCP-0457.
- **EN-TCP-458** [SHOULD] XPT SHOULD offer a per-endpoint TX rate limit (`setopt`-style flag on `udp_open`, token
  bucket) so that embedded applications without congestion control cannot exceed a configured rate. *Ref:* RFC 8085 §3.1.3 (applications without CC SHOULD limit rate); design. *Verify:* T (CONF, TOPO-1/4, CS-UDP, CG-TCP-04); VT-CONF-TCP-0458.
- **EN-TCP-459** [MUST] Ephemeral UDP ports per EN-TCP-080; well-known/bound ports reused only per REUSEADDR rules. *Ref:* RFC 6056 §3; RFC 8085 §5.1. *Verify:* T (CONF, TOPO-1/4, CS-UDP, CG-TCP-04); VT-CONF-TCP-0459.
- **EN-TCP-460** [MUST] UDP endpoints bound to a multicast group MUST request membership through NET (IF-07 `udp_join`
  causing NET IGMP/MLD and filter actions, EN-L3-004) and leave on `udp_close`. Membership is IF-07 v0.3 `mcast` (the `udp_join`/`udp_leave` names remain aliases); XPT refcounts per (lif, group) and drives NET through IF-04 `lif_mcast`. *Ref:* RFC 1112 §6.1; RFC 3376 §2; RFC 3810 §4. *Verify:* T (CONF, TOPO-1/4, CS-UDP, CG-TCP-04); VT-CONF-TCP-0460.
- **EN-TCP-461** [MUST] A broadcast or multicast UDP datagram with no matching endpoint MUST NOT elicit an ICMP error. *Ref:* RFC 1122 §4.1.3.1, §3.2.2; RFC 4443 §2.4(e). *Verify:* T.

## 15. Resource limits and exhaustion behavior

### 15.1 Limits

| Parameter | Baseline default | Kind | Exhaustion behavior | Req |
|---|---|---|---|---|
| `N_SOCKETS` (ARCH) | 8 (range 4-1024) | build | `open`/`udp_open` -> `ST_LIMIT`; passive: SYN dropped (or RST, `TCP.SYN_OVERFLOW`) | EN-TCP-050, EN-TCP-075 |
| `N_INT_CONN` (derived, EN-ARCH-022) | 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2 (= 8 in v1) | build | NET-internal only; NET reports `ST_LIMIT` to its client | EN-TCP-050 |
| `TCP.SYNCACHE_MAX` | 2 x `N_SOCKETS` | build | switch to SYN cookies (AUTO) or drop SYN | EN-TCP-071 |
| `TCP.SYNCACHE_PER_LISTENER` | `N_SOCKETS` | runtime | cookies for that listener | EN-TCP-071 |
| `TCP.BACKLOG_MAX` | 8 | runtime | ACK discarded, SYN-cache entry kept (or RST) | EN-TCP-075 |
| `N_TW_ENTRIES` (`TCP.TW_MAX`) | 4 x `N_SOCKETS` (= 32) | build | evict per EN-TCP-393 (RFC 6191 rules), IF-19 WARN | EN-TCP-393, EN-TCP-394 |
| Ephemeral ports | 49152-65535 (16384) | runtime | `ST_XPT_ADDR_NOT_AVAIL` | EN-TCP-082 |
| `TCP.OOO_SEGS_MAX` | 32 per connection | build | drop the out-of-order segment with highest sequence (keeps the gap-filling ones) | EN-TCP-113 |
| SOCK pool (IF-16) | `TCP.MEM_POOL_BYTES` = 1428 KiB (required minimum 878.7 KiB with margin, ARCH §7.6) | build | §15.2 pressure states; guaranteed minimum per socket (EN-TCP-206) | EN-TCP-502, EN-TCP-206 |
| CTRL pool (IF-16) | reserved by PBM | build | never exhausted by XPT data traffic (EN-ARCH-009) | EN-TCP-014 |
| UDP RX queue | 16 KiB / 32 datagrams per endpoint | runtime | drop arriving datagram, count | EN-TCP-454 |
| IF-17 timers (`XPT.TMR_MAX` / `TMR_CAP`) | 3 x (`N_SOCKETS` + `N_INT_CONN`) + 4 (= 52); `TMR_CAP` = 102 at 8/4 | build | cannot exhaust by construction (fixed slots) | EN-TCP-420 |
| `TCP.BUCKET_DEPTH_MAX` | 8 | build | insertion fails as `ST_LIMIT`; SYN dropped | EN-TCP-061 |

- **EN-TCP-500** [MUST] Every XPT table, queue and buffer use MUST be bounded by a parameter in §15.1, and XPT MUST NOT
  allocate beyond those bounds in response to received traffic. *Ref:* RFC 4987 §2; ARCH 00 D-04, EN-ARCH-017. *Verify:* A (design analysis) + T: SYN flood, out-of-order flood, small-segment flood, UDP flood; IF-18 occupancy and table counts never exceed their bounds.
- **EN-TCP-501** [MUST] Every exhaustion or drop event MUST increment its drop-reason counter (§17.1) and raise an IF-19
  `evt` record (severity WARN, `code` from §17.2, `ctx` = ConnId where applicable) within 100 ms, coalesced to at most
  one record per code per second. *Ref:* ARCH 00 EN-ARCH-008, EN-ARCH-018; IFC 01 IF-19. *Verify:* T: provoke each exhaustion; counter delta equals drops; IF-19 record present within 100 ms; coalescing at 1/s.
- **EN-TCP-502** [MUST] Allocation failure of SOCK-pool cells on RX MUST result in dropping the arriving segment (it
  will be retransmitted by the peer) without ACKing it; data already ACKed MUST never be dropped. *Ref:* RFC 9293 §3.10.7.4 (receiver may drop unacked data); ARCH 00 §7.4; design. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-503** [MUST] Allocation failure on TX MUST make `send` accept fewer bytes (possibly 0, `ST_AGAIN`) and
  raise `SEND_SPACE` later; it MUST NOT fail the connection. *Ref:* RFC 9293 §3.10.2; ARCH 00 EN-ARCH-010. *Verify:* A (design bound) + T (DEV/FI, ST-02/ST-03); VT-DEV-TCP-0503.

### 15.2 Memory pressure states

Driven by IF-16 `pressure[SOCK]` plus XPT's own occupancy accounting:

| State | Entry condition | Behavior |
|---|---|---|
| NORMAL | SOCK occupancy < `TCP.MEM_PRESSURE_LO` (default 75%) | Buffers may grow to their limits; autotuning allowed |
| PRESSURE | >= LO or IF-16 `pressure` asserted | No buffer growth; receive windows for connections above `RCVBUF_DEFAULT` stop advancing (never shrink, EN-TCP-210); out-of-order queues limited to 4 segments; new passive opens use SYN cookies |
| CRITICAL | >= `TCP.MEM_PRESSURE_HI` (default 95%) | Zero-window advertised for connections above minimum (guaranteed minimum EN-TCP-206 still usable); out-of-order data MAY be reneged (EN-TCP-296); new `open` returns `ST_NO_BUF`; persist-abort policy EN-TCP-226 enabled if configured |

- **EN-TCP-504** [MUST] XPT MUST implement the three pressure states with hysteresis (exit thresholds 5 percentage
  points below entry). *Ref:* design; ARCH 00 §7.2 (pool pressure signalling). *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-TCP-505** [MUST] Under any pressure state XPT MUST still be able to send ACK, RST, SYN-ACK (cookies) and
  window updates from the CTRL pool. *Ref:* ARCH 00 EN-ARCH-009. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).

## 16. Security considerations

- **EN-TCP-530** [MUST] All XPT secrets (ISN key, timestamp-offset key, demux hash key, port-selection secrets, SYN-cookie
  secret, TFO key) MUST be obtained from IF-12 `rng` at XPT initialization, MUST NOT be readable through IF-18, IF-20 or
  any host-visible path, and MUST be regenerated on XPT reset. No XPT secret or derived value is visible through the host L2 path (EN-TCP-589). *Ref:* RFC 6528 §3; RFC 6056 §3.3.4; RFC 4086 §1; ARCH 00 §9 item 1. *Verify:* I (design inspection, CSR map review) + BLK (IF-12 monitor: secrets fetched at init and after each reset) + T (statistical unpredictability of ISNs, ephemeral ports and TS offsets on the wire, across resets).
- **EN-TCP-531** [MUST] Blind in-window attacks are mitigated by RFC 5961 (§6.3), ISN randomization (§6.1), port
  randomization (§4.6), and ICMP validation (§12.5). *Ref:* RFC 5961 §1; RFC 6528; RFC 6056; RFC 5927. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-TCP-532** [MUST] SYN flooding is mitigated by the SYN cache and cookies (§4.4) and the per-listener share. *Ref:* RFC 4987 §3.3, §3.6. *Verify:* I + BLK (IF-12) + T (SEC, TOPO-1); VT-BLK-TCP-0532.
- **EN-TCP-533** [MUST] An ACK acknowledging data not yet sent (SEG.ACK > SND.NXT) MUST be dropped after sending an ACK
  (no optimistic ACK credit); cwnd growth uses byte counting capped at SMSS per ACK (ACK-division resistance). *Ref:* RFC 9293 §3.10.7.4 (fifth); RFC 3465 §2.3; RFC 5681 §3.1. *Verify:* I + BLK (IF-12) + T (SEC, TOPO-1); VT-BLK-TCP-0533.
- **EN-TCP-534** [MUST] Timestamps MUST use a per-connection offset (EN-TCP-155) to avoid uptime/host fingerprinting. *Ref:* RFC 7323 (Security Considerations); RFC 6528 §3. *Verify:* I + BLK (IF-12) + T (SEC, TOPO-1); VT-BLK-TCP-0534.
- **EN-TCP-535** [MUST] Challenge-ACK side channels are mitigated per EN-TCP-163. *Ref:* RFC 5961 §7, §10. *Verify:* I + BLK (IF-12) + T (SEC, TOPO-1); VT-BLK-TCP-0535.
- Not provided (for the SEC threat model, OI-TCP-07): TCP-AO (RFC 5925) segment authentication; protection against
  on-path attackers (TLS above provides confidentiality/integrity of payload only; RST injection by on-path
  attackers remains possible).

## 17. Counters, drop reasons, events and test support

### 17.1 Counters and drop-reason codes

- **EN-TCP-560** [MUST] XPT MUST maintain 64-bit saturating counters readable through IF-18, modelled on TCP-MIB/UDP-MIB
  and TCP extended statistics: ActiveOpens, PassiveOpens, AttemptFails, EstabResets, CurrEstab (gauge), InSegs, OutSegs,
  RetransSegs, InErrs, OutRsts, RTO fires, TLP fires, RACK-detected losses, fast recoveries, spurious retransmissions
  undone, SYN-cache overflows, SYN cookies sent/validated/failed, challenge ACKs sent, PAWS drops, TIME-WAIT evictions,
  ephemeral exhaustion, pressure-state transitions, ignored MPTCP options (`MPTCP_IGN`, EN-TCP-190), shared-IP enable refusals (`SHARED_ENABLE_REFUSED`, EN-TCP-598); UDP InDatagrams, NoPorts, InErrors, RcvbufErrors, OutDatagrams;
  one counter per drop reason below; and per-connection `TsiInfo` via IF-07 `status`. *Ref:* RFC 4022 §3; RFC 4113 §3; RFC 4898 (informative); IFC 01 EN-IFC-023. *Verify:* T: each counter is driven by a VER scenario and checked against the capture (exact counts).
- **EN-TCP-561** [MUST] Every segment or datagram dropped by XPT MUST be attributed to exactly one drop-reason code
  below (XPT-local values; device-wide enumeration OI-TCP-18), counted, and emitted on IF-20 when tracing is enabled. *Ref:* ARCH 00 §7.4, EN-ARCH-018; VER DFT-08 (OI-VER-05). *Verify:* T (fuzz triage: each injected invalid segment maps to its expected code).

| Code | Name | Cause (requirement) |
|---|---|---|
| 0x1101 | `CSUM_BAD` | L4 checksum (EN-TCP-015, EN-TCP-451) |
| 0x1102 | `NO_CONN` | no connection/listener; RST sent or rate-limited (§5.2 row 3) |
| 0x1103 | `OUT_OF_WINDOW` | sequence acceptability failure (EN-TCP-111) |
| 0x1104 | `PAWS` | PAWS rejection (EN-TCP-186) |
| 0x1105 | `NO_TS` | missing TSopt when negotiated (EN-TCP-185) |
| 0x1106 | `RST_CHALLENGED` | in-window non-exact RST (EN-TCP-160) |
| 0x1107 | `SYN_CHALLENGED` | SYN in synchronized state (EN-TCP-161) |
| 0x1108 | `ACK_INVALID` | ACK outside acceptable range (EN-TCP-162) |
| 0x1109 | `OPT_MALFORMED` | malformed options (EN-TCP-180) |
| 0x110A | `SYNCACHE_FULL` | SYN dropped, cookies off (EN-TCP-071) |
| 0x110B | `BACKLOG_FULL` | accept queue / table full (EN-TCP-075) |
| 0x110C | `COOKIE_INVALID` | bad or expired SYN cookie (EN-TCP-072) |
| 0x110D | `OOO_LIMIT` | out-of-order queue limit (EN-TCP-113) |
| 0x110E | `NOBUF` | SOCK pool cell allocation failed (EN-TCP-502) |
| 0x110F | `ICMP_INVALID` | ICMP failing validation (EN-TCP-400) |
| 0x1110 | `UDP_NO_PORT` | no UDP endpoint (EN-TCP-453) |
| 0x1111 | `UDP_RXQ_FULL` | UDP receive queue full (EN-TCP-454) |
| 0x1112 | `UDP_LEN_BAD` | UDP length invalid / zero IPv6 checksum (EN-TCP-450, 451) |
| 0x1113 | `BCAST_MCAST_TCP` | TCP to broadcast/multicast (EN-TCP-114) |
| 0x1114 | `TW_RST_IGNORED` | RST in TIME-WAIT (EN-TCP-391) |

### 17.2 IF-19 event codes (proposed; code space owned by MGT, OI-TCP-18)

| Code | Severity | Event |
|---|---|---|
| 0x2101 | WARN | Table/pool exhaustion (`ctx` = drop-reason code) |
| 0x2102 | WARN | Memory pressure state change (PRESSURE/CRITICAL entered) |
| 0x2103 | INFO | Memory pressure returned to NORMAL |
| 0x2104 | WARN | TIME-WAIT eviction (EN-TCP-393) |
| 0x2105 | WARN | SYN cookies activated for a listener |
| 0x2106 | WARN | IF-04/IF-07 protocol violation (EN-IFC-014) |
| 0x2107 | INFO | Ephemeral port exhaustion |
| 0x2108 | WARN | Port claim failed or steering table full (EN-TCP-581, EN-TCP-588) |

### 17.3 State snapshots, buffer accounting and loopback (DFT-07, DFT-01)

- **EN-TCP-562** [MUST] XPT MUST provide read-only snapshots through IF-18 (and IF-07 `status` per connection) of: each
  connection-table entry (state, owner, 4-tuple, all §4.2 sequence/window/option/RTT/CC fields, armed timers with
  remaining time), listener accept-queue depths, SYN-cache and TIME-WAIT occupancy, and UDP endpoint queue depths;
  taking a snapshot MUST NOT change protocol behavior. No secret (EN-TCP-530) is included. *Ref:* VER DFT-07 (OI-VER-10); IFC 01 EN-IFC-023. *Verify:* T: snapshot fields match the scripted connection history; BLK: no wire or timer change caused by reads.
- **EN-TCP-563** [MUST] XPT MUST expose through IF-18, per connection, cells held for send and receive (guaranteed and
  elastic parts separately) and, device-wide, SOCK-pool occupancy, high-water mark and pressure state, such that the
  sum of per-connection occupancies equals the XPT share of SOCK reported by PBM at quiescence. *Ref:* ARCH 00 EN-ARCH-017, EN-ARCH-019; VER DFT-07 (OI-VER-10). *Verify:* T: end-of-test leak check, all counts return to the idle reservation (`N_open` x 16 KiB guaranteed) after sockets close.
- **EN-TCP-564** [MUST] TCP connections and UDP datagrams between two local endpoints (any own address, 127/8, ::1) MUST
  be fully supported through NET's internal loopback (EN-L3-564), including with the link down, with identical
  IF-07 semantics, so that VER can run socket-to-socket tests without a peer (DFT-01 d). *Ref:* RFC 1122 §3.2.1.3(g); VER DFT-01 (OI-VER-04). *Verify:* T: link down; connect, transfer 1 MiB both ways over TCP and UDP, close; MAC counters unchanged.
- **EN-TCP-565** [MUST] Per-connection occupancy (EN-TCP-563) MUST be readable at any time with a consistency window of
  at most one segment (reads may race in-flight segments). *Ref:* VER DFT-07 (OI-VER-10). *Verify:* BLK: compare IF-18 reads with IF-16 monitor alloc/free trace.

### 17.4 Mapping to the device-wide `DropCode` (IFC 01 §3.12; OI-TCP-18 closed)

XPT-local codes `n` are the device-wide `DropCode` 0x1100 + `n` (0x1101-0x1114 assigned in IFC v0.11). REG Table 4.7
summary counters follow the IFC mapping (r = 32-39). XPT keeps per-`DropCode` counters on IF-18. IF-19 drop reports use
the `DropCode`; XPT event codes remain 0x2101-0x2108.

## 18. L2 host-path coexistence (v0.6, updated v0.7.1)

The L2 packet path to the host OS runs concurrently with the on-device stack (spec/20 §17). Transport is involved when
the host and the device share one IP address (`L3.SHARED_IP` = ON), including under `FEAT_SHARED_MAC`: then TCP and
UDP ownership is the match (protocol, destination IP, destination port) of EN-L3-612. The device owns its listening
ports, its connections and its ephemeral range; the host owns everything else, and XPT must not answer for ports it
does not own. Ports are claimed from NET before they take effect, so that PSW (IF-31) always knows them before the
first packet; a failed or unacknowledged IF-31 `commit` is fail-closed (EN-L3-661, EN-SEC-242). SHARED-mode IF-31
endpoint entries are programmed only when `FEAT_SHARED_MAC` is built and enabled (EN-ARCH-033, EN-IFC-033).

### 18.1 Port ownership and non-owned ports

- **EN-TCP-580** [MUST] XPT behavior in SEPARATE-MAC mode, in `FEAT_SHARED_MAC` mode with distinct IP addresses
  (EN-L3-610) and with the host path disabled (EN-L3-600) is unchanged from v0.5: RST and ICMP Port Unreachable are
  generated for closed ports on device addresses as before. The port-claim rules of this section apply when
  `L3.SHARED_IP` = ON (under separate MACs or under `FEAT_SHARED_MAC`). Ownership of a port is the (protocol,
  destination IP, destination port) tuple of EN-L3-612. *Ref:* EN-L3-600, EN-L3-612; SEC 31 EN-SEC-234, EN-SEC-239,
  EN-SEC-240; RFC 9293 §3.10.7.1; design. *Verify:* T (CONF, TOPO-9, CS-TCP + CS-UDP): closed-port probes in the
  non-shared configurations produce RST / Port Unreachable; VT-CONF-TCP-0580.
- **EN-TCP-581** [MUST] With `L3.SHARED_IP` = ON (including under `FEAT_SHARED_MAC`), before any `open` (PASSIVE, or
  ACTIVE with an explicit local port), `udp_open` with an explicit port, or other bind of a local port outside the
  device ephemeral range takes effect, XPT MUST claim (protocol, destination IP, port) from NET (EN-L3-627) and MUST
  NOT proceed until NET acknowledges after the IF-31 `commit` (EN-L3-629, EN-L3-661). A failed or unacknowledged
  commit is fail-closed: the claim is not in force and XPT MUST NOT accept or send on that owner until a subsequent
  acknowledgement (EN-SEC-242). A claim refused as in use is reported as `ST_ADDR_IN_USE`, one refused for lack of
  steering entries as `ST_LIMIT`, and the operation has no other effect. Ports inside the device ephemeral range are
  owned by the range and need no per-port claim. SHARED-mode IF-31 endpoint entries are issued only when
  `FEAT_SHARED_MAC` is built and enabled (EN-ARCH-033, EN-IFC-033); under shared-IP with separate MACs the claim still
  goes through NET and IF-31 (EN-SEC-239). *Ref:* SEC 31 v0.3.3 EN-SEC-211, EN-SEC-242, EN-SEC-239; EN-L3-627 (claim carried by NET's ownership table),
  EN-L3-629, EN-L3-630, EN-L3-661; IFC 01 v0.12.2 IF-31 `entry_set` / `commit`. *Verify:* T (DEV, TOPO-9) + BLK: for each bind kind the claim acknowledgement
  precedes the first accepted packet; a failed commit leaves the table unchanged and admits no traffic for the new
  owner; refusals return the stated statuses; VT-DEV-TCP-0581.
- **EN-TCP-582** [MUST] XPT MUST release a claim only when no listener, bound UDP endpoint, connection (any state),
  SYN-cache entry or TIME-WAIT entry uses (protocol, port); a TIME-WAIT entry keeps the port device-owned until it
  expires or is evicted. *Ref:* SEC 31 EN-SEC-211; RFC 9293 §3.6.1; EN-L3-627. *Verify:* T (DEV, TOPO-9): the claim
  persists through connection close and TIME-WAIT and is released after the last entry (snapshot, EN-L3-642);
  VT-DEV-TCP-0582.
- **EN-TCP-583** [MUST] With `L3.SHARED_IP` = ON, a TCP segment or UDP datagram delivered to XPT whose destination
  port is not device-owned MUST NOT cause an RST (row 3 of §5.2, EN-TCP-114) or an ICMP Port Unreachable (EN-TCP-453):
  XPT MUST return it to NET with the verdict NOT_OURS for hand-off to the host path (EN-L3-620) and count `NOT_OURS`,
  without creating or changing any XPT state. For device-owned ports (including a device-owned port with no matching
  connection or endpoint) the RFC 9293 behavior is unchanged. *Ref:* RFC 9293 §3.10.7.1; RFC 1122 §4.1.3.1; EN-L3-619;
  design. *Verify:* T (CONF, TOPO-9, CS-TCP + CS-UDP): SYN/ACK/data/UDP to unowned ports reach the host path, no
  RST/ICMP, `NOT_OURS` increments, snapshots unchanged; owned closed port still answered; VT-CONF-TCP-0583.
- **EN-TCP-584** [MUST] With `L3.SHARED_IP` = ON an explicit bind or listen on a host-reserved port (EN-L3-628) MUST
  fail with `ST_ADDR_IN_USE`; REUSEADDR (EN-TCP-062) does not override a host reservation, which counts as use by
  another stack. Simultaneous claims and reservations are serialized by NET and the first processed wins. *Ref:*
  EN-TCP-062; EN-L3-628; design. *Verify:* T (DEV, TOPO-9): device listen on a reserved port fails even with
  REUSEADDR; racing claim and reservation have exactly one winner; VT-DEV-TCP-0584.

### 18.2 Device ephemeral range and claim latency

- **EN-TCP-585** [MUST] The device ephemeral range is the MGT keys `tcp.ephemeral_low`/`tcp.ephemeral_high` (0 = unset: the mode default of EN-TCP-081 and
  EN-TCP-596) and applies to TCP and UDP. With `L3.SHARED_IP` = ON (and when the enable of shared-IP is evaluated, EN-L3-665) it MUST satisfy: low <= high; size >=
  2 x (`N_TW_ENTRIES` + `N_SOCKETS` + `N_INT_CONN`) (96 at the defaults) else `CFG_INVALID_VALUE`; no intersection with a host reservation, else
  `CFG_CONFLICT`; no intersection with the host OS ephemeral range reported in the host driver's `HOST_PORTS_REPORT` (EN-L3-665), else `CFG_CONFLICT`; changes only
  with the LIF down (class-N key). The device-owned port set, the range included, is published to the host driver (EN-L3-664) and the driver is required to reserve it
  and keep the OS range disjoint (host-driver duties H1-H7 of spec/20 §17.7, coordinated with Host SW, open as OI-TCP-27). *Ref:* MGT 42 §4.2 (0x0605/0x0606),
  §4.10; RFC 6056 §3.2; RFC 6335 §6; EN-L3-664, EN-L3-665; Project Lead ruling OI-TCP-22. *Verify:* T (DEV, TOPO-9): ranges violating each rule are rejected with
  the stated status; a valid change applies on LIF up; VT-DEV-TCP-0585.
- **EN-TCP-586** [MUST] Ephemeral selection (RFC 6056 Algorithm 4 for TCP, Algorithm 1 or 2 for unconnected UDP,
  EN-TCP-080) MUST draw only from the device ephemeral range (N = high - low + 1) and MUST skip any candidate that is
  in the connection table or TIME-WAIT (EN-TCP-082) or, in SHARED-IP mode, in the host-reserved set (counted
  `EPHEM_HOST_CONFLICT`; defense in depth, normally unreachable); exhaustion returns `ST_XPT_ADDR_NOT_AVAIL` as
  before. *Ref:* RFC 6056 §3.3.1-§3.3.4; EN-TCP-080, EN-TCP-082. *Verify:* T (CONF/DEV, TOPO-9) + BLK (IF-12): 100,000
  active opens use only the range, never a reserved port; forcing a reserved port inside the range is skipped and
  counted; VT-CONF-TCP-0586.
- **EN-TCP-587** [MUST] With `L3.SHARED_IP` = ON the IF-07 operations that need a claim (EN-TCP-581) complete when NET
  acknowledges the claim, within `L3.STEER_SYNC_MAX_MS` (default 5 ms); the `TCP.IF07_CTRL_US` bound of EN-TCP-024
  does not apply to them. All other operations, and every operation in the other modes, keep EN-TCP-024; an active
  `open` that uses an in-range ephemeral port needs no claim and keeps it. *Ref:* EN-TCP-024; EN-L3-630; design.
  *Verify:* BLK (IF-07 monitor, TOPO-9): claim-bound ops complete <= 5 ms, all others <= `TCP.IF07_CTRL_US`;
  VT-BLK-TCP-0587.

- **EN-TCP-596** [MUST] Mode default of the device ephemeral range (Project Lead ruling OI-TCP-22, 2026-12-04). With `L3.SHARED_IP` = OFF the default is
  49152-65535 with RFC 6056 Algorithm 4 (EN-TCP-080, EN-TCP-081). With `L3.SHARED_IP` = ON, and when the MGT keys were not set explicitly, the default is
  **61000-65535** (4536 ports), outside the Linux default 32768-60999 so that a stock host needs no ephemeral change; Algorithm 4 and the skipping rules of
  EN-TCP-586 still apply within it. Explicit values written to the keys always win and are validated by EN-TCP-585 and the enable gate (EN-L3-665); an explicit
  49152-65535 in shared-IP mode is therefore refused when the host reports an overlap. A build with 10 x `N_SOCKETS` + 16 > 4536 (that is `N_SOCKETS` above 452)
  cannot use the default (EN-TCP-585 size rule) and MUST be configured explicitly before shared-IP is enabled. Mode switches take effect with the LIF down (EN-L3-600).
  *Ref:* RFC 6056 §3.2, §3.3.4 (range and entropy); RFC 6335 §6; MGT 42 0x0605/0x0606; EN-TCP-081, EN-TCP-585; design (Project Lead ruling OI-TCP-22). *Verify:* T (DEV,
  TOPO-9): shared-IP with unset keys draws only from 61000-65535, separate-IP with unset keys from 49152-65535, explicit values are honored or refused; VT-DEV-TCP-0596.
- **EN-TCP-597** [MUST] Port-set contribution and gate. XPT MUST supply to NET the device-owned ports it claims (EN-TCP-581) and releases (EN-TCP-582), which NET
  publishes in the `NET_PORTS` snapshot with the device ephemeral range (EN-L3-664, EN-L3-666). XPT MUST apply the shared-IP rules of §18.1 only after NET reports that
  shared-IP is enabled (EN-L3-665: port set published, host report acknowledged, no overlap); until then, and after a refused enable, XPT behaves as in EN-TCP-580 with
  the non-shared range. *Ref:* EN-L3-627, EN-L3-664..666; IFC 01 IF-31; design (Project Lead ruling OI-TCP-22). *Verify:* T (DEV, TOPO-9): before the gate passes a closed
  device port is answered with RST / Port Unreachable as in EN-TCP-580; after it passes, EN-TCP-583 applies; VT-DEV-TCP-0597.
- **EN-TCP-598** [MUST] Overlap refusal. When the host reports an overlap (EN-L3-665: a host OS ephemeral range or a host socket or reservation intersecting the device
  ephemeral range or a device-owned port, `HOST_PORTS_REPORT` `overlap` = 1), the device MUST refuse to enable shared-IP and return the status `CFG_CONFLICT` (a stale or
  missing report returns `CFG_PORTSET_STALE`, proposed). XPT counts `SHARED_ENABLE_REFUSED` and keeps the non-shared behavior; no port claim, steering entry or
  ownership change results. *Ref:* EN-L3-665; MGT 42 §4.10; design (Project Lead ruling OI-TCP-22). *Verify:* T (DEV, TOPO-9): an overlapping host range or a reserved
  port inside the device range refuses the enable with `CFG_CONFLICT` and leaves the table unchanged; VT-DEV-TCP-0598.
- **EN-TCP-599** [MUST] The host-driver duties of the port-set handshake (read `NET_PORTS`, reserve the device range and ports in the host OS for example with
  `ip_local_reserved_ports`, report with `HOST_PORTS_REPORT`, re-reserve on each `gen` change, repeat after LIF down) are placed on the host driver and are owned by the Host
  Software Interface Engineer (PKT 44, MGT 42, REG 40); this document specifies only the device side (EN-TCP-596..598, EN-L3-664..666). XPT MUST NOT depend on any
  host-side action for the correctness of a claim: device ownership through IF-31 is authoritative (EN-TCP-581). *Ref:* spec/20 §17.7 (duties H1-H7); EN-L3-628; PKT 44; design.
  *Verify:* I (the duty table of spec/20 §17.7 is adopted in PKT 44 / MGT 42) + T (DEV, TOPO-9): a claim completes without any host report; VT-DEV-TCP-0599.

### 18.3 Observability, isolation and codes

- **EN-TCP-588** [MUST] XPT MUST count and expose through IF-18 `NOT_OURS`, `EPHEM_HOST_CONFLICT`, `CLAIM_CONFLICT`
  and `CLAIM_LIMIT`, and raise IF-19 code 0x2108 (WARN, rate-limited, claim failed or steering full). Handing a
  segment to the host path is not a drop and has no drop-reason code. *Ref:* ARCH 00 EN-ARCH-018; EN-TCP-560,
  EN-TCP-561. *Verify:* T (DEV + HDRV, TOPO-9): each counter increments by the injected amount; event within 100 ms;
  VT-DEV-TCP-0588.
- **EN-TCP-589** [MUST] XPT MUST NOT read or write host-path frames or structures, XPT secrets and values derived from
  them (ISN, timestamp offsets, SYN-cookie, port-selection secrets, EN-TCP-530) MUST NOT depend on or be visible
  through any host-visible value (host MAC, host IP, host port allocation), and the NOT_OURS verdict carries no XPT
  state. *Ref:* SEC 31 EN-SEC-213, EN-SEC-224; EN-TCP-530. *Verify:* I + T (SEC, TOPO-9): design inspection of the
  verdict and claim payloads; the secret-disclosure scan over host-path captures is clean; VT-SEC-TCP-0589.
- **EN-TCP-590** [SHOULD] Each XPT-local drop-reason code of §17.1 SHOULD map to exactly one device-wide code of REG
  40 Table 4.7 as in §17.4 (proposal pending OI-TCP-18), with fine-grained local counters kept on IF-18. *Ref:* REG 40
  Table 4.7 (EN-REG-119); ARCH 00 EN-ARCH-018; VER DFT-08. *Verify:* T (DEV + HDRV): each local code provoked;
  `DROP_CNT[r]` equals the sum of mapped local counters; VT-DEV-TCP-0590.
- **EN-TCP-591** [MUST] The default of `IPV6_V6ONLY` on an AF_INET6 TCP or UDP socket MUST be 1 (the socket carries no
  IPv4 traffic). The option MAY be set to 0 only before a bind or implicit bind (`setopt` after bind MUST fail with
  `ST_INVAL`); it is also accepted as a flag on `open` / `udp_open`. With V6ONLY = 0, IPv4-mapped addresses (RFC 4291
  §2.5.5) are used and NET delivers IPv4 as specified in EN-L3-656. In shared-IP mode a V6ONLY = 1 bind claims only
  the IPv6 (protocol, destination IP, port) in the ownership table; a V6ONLY = 0 bind claims both families on that
  port and MUST be rejected with `ST_ADDR_IN_USE` if either family's port is host-reserved or device-owned. *Ref:* RFC
  3493 §5.3; RFC 4291 §2.5.5; RFC 4038 §5.1; API 41 `IPV6_V6ONLY` (OI-API-04); SCE 43 OI-SCE-08; VER TF-API-08.
  *Verify:* T (CONF, TOPO-1 / TOPO-9): default is 1; set-to-0 after bind fails; V6ONLY = 0 claims both families and is
  visible in the ownership snapshot; VT-CONF-TCP-0591.
- **EN-TCP-594** [MUST] `SO_SNDLOWAT` and `SO_RCVLOWAT` MUST be IF-07 `setopt` options (aliases of the IFC names
  `SNDLOWAT` / `RCVLOWAT`) with default 1 byte. `SEND_SPACE` and the readable event MUST fire when free send space
  reaches the low-water mark. An IF-07 `send` MAY accept fewer bytes than offered and MUST return the accepted count;
  the consumer resubmits the remainder after `SEND_SPACE`. *Ref:* IFC 01 IF-07 v0.3, OI-IFC-23. *Verify:* BLK (IF-07
  monitor) + T: default 1; a `send` larger than available space returns a short count and later `SEND_SPACE`;
  VT-BLK-TCP-0594.
- **EN-TCP-595** [MUST] Cells that move between the SOCK pool and a TLS-owned TLS_REC buffer MUST be re-charged with
  IF-16 `recharge` and MUST NOT be copied: ciphertext taken by TLS with IF-07 `recv` is re-charged SOCK -> TLS_REC; a
  sealed record accepted by XPT `send` is re-charged TLS_REC -> SOCK (TLS_REC TX is staging only; retransmission data
  remains on SOCK). *Ref:* IFC 01 OI-IFC-24 (answers TLS OI-TLS-17); IF-16; EN-TCP-022. *Verify:* BLK (IF-16 monitor):
  no data copy between the pools, charge moves with `recharge`; VT-BLK-TCP-0595.
- **EN-TCP-592** [MUST] XPT MUST provide the host-visible `XPT_CONNS` snapshot (MGT 42 Table 5.4 id 4) through IF-18
  and REG `SNAPSHOT_GET`, with the layout of §18.4, each record taken atomically, little-endian, `rec_ver` = 1 and
  `rec_size` as tabled, containing no secret (EN-TCP-530). Reading it MUST NOT change protocol behavior. Encoding is
  pending Host SW confirmation (OI-TCP-24). *Ref:* MGT 42 Table 5.4 id 4; REG 40 SNAPSHOT_GET; IFC 01 EN-IFC-006; VER
  DFT-07, TF-MGT-03; EN-TCP-562, EN-TCP-563, EN-TCP-565; EN-MGT-022. *Verify:* T (DEV + HDRV): fields match a scripted
  connection history; occupancy sums match PBM at quiescence; secret-disclosure scan clean; VT-DEV-TCP-0592.


### 18.4 Host-visible `XPT_CONNS` records (TF-MGT-03)

MGT 42 Table 5.4 id 4. Common 8-byte header: `rec_ver` u16 = 1, `rec_size` u16, `kind` u8, `link_id` u8, flags u8,
reserved u8. Little-endian, EN-IFC-006, `EN_ADDR` per REG 40 §8.3. Pending OI-TCP-24.

| Kind | Size | Contents (offsets after the 8-byte header) |
|---|---|---|
| 0 SUMMARY | 64 | `conn_used`, `listen_used`, `syncache_used`, `tw_used`, `udp_used` (u16 each at 8..17); SOCK cells held, high-water, guaranteed (u32 at 20..31); pressure state (u8 at 32: 0 NORMAL, 1 PRESSURE, 2 CRITICAL); reserved. Covers EN-TCP-563/565 device-wide. |

**Kind 1 `TCP_CONN` (128 bytes).** No send-buffer payload, sack scoreboard or secrets. Occupancy is total cells held (guaranteed + elastic); the split is available via IF-07 `status`.

| Off | Size | Field |
|---|---|---|
| 0 | 8 | common header, kind = 1, rec_size = 128 |
| 8 | 24 | local `EN_ADDR` |
| 32 | 24 | remote `EN_ADDR` |
| 56 | 1 | TCP state (0 CLOSED .. 10 TIME-WAIT, §5) |
| 57 | 1 | owner (1 SCE, 2 TLS, 3 NET) |
| 58 | 1 | lif |
| 59 | 1 | flags: bit 0 NODELAY, 1 CORK, 2 FIN_PENDING, 3 ts_ok, 4 sack_ok, 5 ecn_ok, 6 V6ONLY |
| 60 | 4 | owner_ctx |
| 64 | 16 | ISS, SND.UNA, SND.NXT, SND.WND (u32) |
| 80 | 16 | IRS, RCV.NXT, RCV.WND, RCV.ADV (u32) |
| 96 | 2 | snd_mss |
| 98 | 2 | rcv_mss |
| 100 | 4 | rto_us |
| 104 | 4 | srtt_us |
| 108 | 4 | cwnd (bytes) |
| 112 | 4 | ssthresh (bytes) |
| 116 | 2 | RTX remaining ms (0 if not armed) |
| 118 | 2 | DELACK remaining ms |
| 120 | 2 | LONG remaining ms |
| 122 | 2 | snd_cells (total) |
| 124 | 2 | rcv_cells (total) |
| 126 | 2 | reserved, 0 |

**Kind 2 `TCP_LISTEN` (64 bytes).** Local `EN_ADDR` (8); backlog and accept-queue depth (32, two u16); flags including V6ONLY (36); ConnId (38, u16); reserved to 64.

**Kind 3 `SYN_CACHE` (64 bytes).** Family and lif (8, two u8); local and remote ports (10, two u16); ISS, IRS (16, two u32); age_ms and retries (24, u32 and u16); local address (28, 16 B); remote address (44, 16 B); reserved to 64.

**Kind 4 `TIME_WAIT` (64 bytes).** Family and lif (8); local and remote ports (10, two u16); local and remote addresses (16, 32 B); remaining 2MSL ms (48, u32); old SND.NXT, old RCV.NXT (52, two u32); ts_ok (60, u8); reserved to 64.

**Kind 5 `UDP_EP` (64 bytes).** Local `EN_ADDR` (8); remote `EN_ADDR` if connected, else zero (32); rx queue depth and cells (56, two u16); flags including V6ONLY (60); reserved to 64.

## 19. RFC traceability matrix

Generated from the *Ref:* fields of every requirement in this file (199 requirements: 179 MUST, 12 SHOULD, 7 MAY,
1 DELETED). Numbers are shown without the `EN-TCP-` prefix. RFC 9293 is additionally the umbrella reference of
EN-TCP-001 (with the deviation table).

| RFC | Requirements (EN-TCP-) |
|---|---|
| RFC 768 | 015, 450, 451, 454 |
| RFC 896 | 220 |
| RFC 1112 | 452, 460 |
| RFC 1122 | 001, 003, 015, 005, 009, 010, 060, 101, 112, 113, 114, 152, 180, 211, 212, 213, 220, 225, 230, 245, 381, 385, 392, 398, 395, 396, 401, 404, 406, 450, 451, 452, 453, 456, 457, 461, 564, 583 |
| RFC 1191 | 261, 262, 264, 402, 455 |
| RFC 1337 | 391 |
| RFC 2018 | 183, 187, 295, 296 |
| RFC 2883 | 184, 231, 297 |
| RFC 3042 | 294 |
| RFC 3168 | 188, 355 |
| RFC 3376 | 460 |
| RFC 3465 | 336, 533 |
| RFC 3522 | 297 |
| RFC 3542 | 457 |
| RFC 3810 | 460 |
| RFC 4015 | 297 |
| RFC 4022 | 560 |
| RFC 4038 | 591 |
| RFC 4086 | 530 |
| RFC 4113 | 560 |
| RFC 4291 | 591 |
| RFC 4443 | 453, 461 |
| RFC 4821 | 263, 265, 402 |
| RFC 4861 | 003, 004 |
| RFC 4862 | 405 |
| RFC 4898 | 560 |
| RFC 4987 | 061, 070, 071, 072, 075, 102, 500, 532 |
| RFC 5227 | 405 |
| RFC 5461 | 009, 401 |
| RFC 5681 | 230, 231, 232, 240, 294, 330, 331, 335, 336, 337, 338, 339, 345, 533 |
| RFC 5682 | 297 |
| RFC 5927 | 400, 402, 531 |
| RFC 5961 | 110, 160, 161, 162, 163, 531, 535 |
| RFC 6056 | 080, 081, 082, 393, 459, 530, 531, 585, 586 |
| RFC 6093 | 245 |
| RFC 6191 | 082, 154, 155, 390, 392, 398, 393, 394 |
| RFC 6298 | 073, 280, 281, 282, 283, 284, 285, 421 |
| RFC 6335 | 081, 585 |
| RFC 6429 | 226 |
| RFC 6528 | 150, 151, 152, 153, 530, 531, 534 |
| RFC 6582 | 294, 330, 345 |
| RFC 6633 | 403 |
| RFC 6675 | 240, 295, 351 |
| RFC 6691 | 181, 260 |
| RFC 6928 | 335 |
| RFC 6937 | 292, 350 |
| RFC 7323 | 110, 152, 153, 155, 182, 185, 186, 187, 210, 214, 283, 390, 424, 534 |
| RFC 7413 | 026, 410, 411, 412 |
| RFC 7661 | 338, 339 |
| RFC 8085 | 264, 454, 455, 456, 457, 458, 459 |
| RFC 8200 | 002, 015, 260, 451, 455 |
| RFC 8201 | 261, 402 |
| RFC 8311 | 188, 355 |
| RFC 8446 | 011, 012, 411 |
| RFC 8511 | 357 |
| RFC 8899 | 263, 456 |
| RFC 8961 | 281 |
| RFC 8985 | 184, 290, 291, 292, 293, 294, 351, 421, 424 |
| RFC 9293 | 001, 002, 014, 015, 005, 006, 007, 008, 009, 010, 025, 011, 013, 021, 060, 062, 070, 073, 075, 100, 101, 102, 103, 110, 111, 112, 113, 114, 150, 152, 153, 154, 161, 180, 181, 207, 210, 211, 212, 213, 220, 225, 230, 231, 233, 240, 243, 245, 260, 261, 262, 263, 280, 380, 381, 382, 383, 385, 390, 391, 392, 394, 395, 396, 397, 400, 401, 403, 406, 423, 425, 502, 503, 533, 580, 582, 583 |
| RFC 9406 | 340 |
| RFC 9438 | 297, 337, 339, 346, 347 |

| Interface | Requirements (EN-TCP-) |
|---|---|
| IF-04 | 014 |
| IF-07 | 018, 023, 024, 025, 026, 012, 062, 245, 348, 594 |
| IF-16 | 595 |
| IF-17 | 420, 422, 423, 426 |
| IF-18 | 281 |
| IF-19 | 501 |
| IF-31 | 581 |

## 20. Open issues

| ID | Issue | Current assumption in this draft | Needs |
|---|---|---|---|
| OI-TCP-01 | Memory budget for socket buffers at `N_SOCKETS` = 8, and `FEAT_10G` builds. | Aligned with ARCH 00 v0.9 §7.6: 8 KiB guaranteed / 64 KiB default caps; required SOCK 878.7 KiB with margin; default-build SOCK quota `TCP.MEM_POOL_BYTES` = 1620 KiB in `PKT_MEM_SIZE` 2 MiB. Elastic part (676,170 B) does not shrink with N. `FEAT_10G` needs ~9.56 MiB at 8/4 (16 MiB tier). | Hardware Engineer (MEM 13) publish per-build sizes; `FEAT_10G` memory |
| OI-TCP-02 | CLOSED (Systems Architect, ARCH/IFC v0.9). IF-07 v0.2 adopted: `owner_ctx`, `early_data` (`FEAT_TFO`), flag bits, status codes 128-130, REUSEADDR with BSD rules enforced in XPT (EN-TCP-062), URG inline and not sent (EN-TCP-245), `udp_open`/`udp_event` carry `owner`/`owner_ctx`. ARCH §5.4 uses `udp_sendto`/`udp_recvfrom`. §3.2 restated as adopted; latency targets are EN-TCP-023..025. | Closed. | — |
| OI-TCP-03 | CSR/mailbox encoding of `TCP.*`/`UDP.*` parameters (including `TCP.IF07_DATA_US` / `TCP.IF07_CTRL_US`), counters (§17.1), snapshots (EN-TCP-562/563), the `TCP_BOOT_QUIET` capability bit and `N_TW_ENTRIES`. | REG/MGT encode; XPT defines semantics. | Host Software Interface Engineer (REG 40, MGT 42) |
| OI-TCP-04 | CLOSED (Systems Architect, ARCH/IFC v0.9). `XPT.TMR_MAX` = 3 x (`N_SOCKETS` + `N_INT_CONN`) + 4 adopted. `TMR_CAP` is the sum of the per-block budgets (EN-ARCH-023, EN-IFC-030): TLS 2 x `N_TLS_SESSIONS` + 4, SCE 4, MGT 8, spare 4, giving 100 at 8/4 and 324 at 64/32. Our closed-form proposal is dropped. `expiry_us` remains u32; long deadlines re-arm (EN-TCP-423). | Closed. | — |
| OI-TCP-05 | Keyed hash / PRF algorithms for demux (EN-TCP-061), ISN F() (EN-TCP-150), port selection (EN-TCP-080), SYN cookies (EN-TCP-072) and TFO cookies (EN-TCP-412): SipHash-2-4 vs Toeplitz vs AES-based; RTL cost vs security. | Keyed PRF with >= 128-bit key from IF-12; algorithm TBD. | Security Engineer; Hardware Engineer |
| OI-TCP-06 | Hardware/firmware split vs EN-ARCH-004: per-ACK congestion-control work is split (RTL per-ACK accounting and RACK marking; firmware cwnd targets per RTT, §11.1). Also needed from hardware: per-segment transmit timestamps in the retransmit queue (RACK), TX pacing (EN-TCP-241), internal large-send segmentation (EN-TCP-242). | Split as §11.1. | Systems Architect; Hardware Engineer (confirm OI-ARCH-06 for XPT) |
| OI-TCP-07 | Not provided: TCP-AO (RFC 5925) and protection against on-path RST/data injection below TLS; TFO cookie key handling. Need threat-model entries. | Out of v1. | Security Engineer |
| OI-TCP-08 | CLOSED (Project Lead, 2026-12-04). `TCP.RTO_MIN_MS` default 1 s (RFC 6298), configurable down to 200 ms via MGT / IF-18 (EN-TCP-281). | Closed. | — |
| OI-TCP-09 | CLOSED (Project Lead, 2026-12-04). Boot quiet time off by default, conditional on RFC 6528 ISNs plus timestamps (EN-TCP-152/153); no-TS fallback EN-TCP-154. | Closed. | — |
| OI-TCP-10 | CLOSED (Project Lead, 2026-12-04). IW10 (RFC 6928) approved as default, configurable down (EN-TCP-335, D4). | Closed. | — |
| OI-TCP-11 | CLOSED (Project Lead, 2026-12-04). MSL 30 s (D1). TIME-WAIT lives in a lightweight table of `N_TW_ENTRIES` = 4 x `N_SOCKETS` (EN-TCP-394); under pressure evict following RFC 6191 timestamp rules (EN-TCP-393). | Closed. | — |
| OI-TCP-12 | CLOSED (Project Lead, 2026-12-04). Ephemeral range 49152-65535 with RFC 6056 Algorithm 4 (EN-TCP-080/081, D8). | Closed. | — |
| OI-TCP-13 | TCP-to-TLS boundary (IFC OI-IFC-05 resolved, TLS OI-TLS-01): pull mapping of §3.3; TLS posts `recv_done` when ciphertext moves into TLS_REC (EN-TCP-022); TLS owns record coalescing and its flush timer; TLS-owned connections default NODELAY. TFO is an XPT option (`FEAT_TFO`) for non-TLS owners only and is not coupled to TLS 0-RTT, which is out of v1: TLS-owned connections never use TFO SYN data or `early_data` (EN-TCP-411; TLS OI-TLS-18). | As §3.3 and EN-TCP-411. | Security Engineer accept |
| OI-TCP-14 | Not in v1: MPTCP (RFC 8684), AccECN/L4S, UDP-Lite (RFC 3828), IPv6 UDP zero checksum (RFC 6935/6936), TCP User Timeout Option (RFC 5482), BBR. | Out of v1. | Project Lead |
| OI-TCP-15 | CLOSED (Systems Architect, ARCH/IFC v0.9). Feature-tag spelling `FEAT_<NAME>` confirmed. | Closed. | — |
| OI-TCP-16 | CLOSED (Systems Architect, ARCH/IFC v0.9). `N_INT_CONN` = 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2 (8 in v1), derived per device (EN-ARCH-022). The retired name `TCP.INTERNAL_MAX` is not used. | Closed. | — |
| OI-TCP-17 | CLOSED (Project Lead, 2026-12-04) by reversal: NewReno is the mandatory default (EN-TCP-330); CUBIC is optional under `FEAT_CUBIC` (OI-TCP-19 closed by ARCH v0.9). | Closed. | — |
| OI-TCP-18 | CLOSED (Systems Architect, IFC 01 v0.11 §3.12). XPT-local codes `n` are `DropCode` 0x1100 + n (0x1101-0x1114 assigned). REG summary mapping follows IFC (r = 32-39). IF-19 drop reports carry the `DropCode`; event codes stay 0x21xx. | Closed. | — |
| OI-TCP-19 | CLOSED (Systems Architect, ARCH/IFC v0.9). `FEAT_CUBIC` is in ARCH 00 §2, default off. CUBIC requirements are tagged (EN-TCP-346, 347, 357); `open`/`setopt` requesting CUBIC returns `ST_UNSUPP` when the build excludes the tag (EN-TCP-348). | Closed. | — |
| OI-TCP-20 | CLOSED (Systems Architect, ARCH/IFC v0.9). `N_SOCKETS` default 8, range 4-1024; `N_TLS_SESSIONS` default 4; required SOCK 878.7 KiB with margin; `PKT_MEM_SIZE` 2 MiB; default SOCK quota 1620 KiB; 8 KiB guaranteed / 64 KiB cap kept. §8.1 follows ARCH §7.6 exactly. | Closed. | — |
| OI-TCP-21 | CLOSED (Systems Architect, IFC 01 v0.11). Port claim/release and identity publication use IF-31; the NOT_OURS verdict still returns a frame to NET for an IF-30 `to_host` copy of the original fragments into `PKT_RX`. No new interface was needed. | Closed. | — |
| OI-TCP-22 | Host Software Interface Engineer / Project Lead: (1) the default device ephemeral range 49152-65535 overlaps stock OS defaults (Linux 32768-60999, BSD/Windows 49152-65535); with a shared IP the host driver must set the OS range disjoint (EN-TCP-585). (2) Two TCP stacks behind one IP have unrelated timestamp clocks; peers that keep per-host timestamp state could reject SYNs. Accepted risk; mitigation if observed is to disable timestamps in shared-IP builds (loses PAWS/RTTM). | As stated. | Host Software Interface Engineer; Project Lead |
| OI-TCP-23 | CLOSED (Verification Engineer, v0.6). TF-TCP-09: EN-TCP-426 reworded onto ARCH test mode (IF-17 `tm_scale`/`tm_warp`/`tm_freeze`, EN-ARCH-020, EN-IFC-029). TF-TCP-11: EN-TCP-392 now states the MUST NOT-unless conditions and the optional reopening is the new MAY EN-TCP-398. VER Verify refinements adopted (see report). | Closed. | - |
| OI-TCP-24 | Host-visible `XPT_CONNS` layout (MGT 42 Table 5.4 id 4, §18.4, EN-TCP-592) is pending Host Software Interface Engineer confirmation (version, offsets, kind codes). Mirror of OI-L3-28. | Layouts as tabled, `rec_ver` = 1. | Host Software Interface Engineer |
| OI-TCP-25 | CLOSED (TF-API-08 / SCE OI-SCE-08 / API OI-API-04). `IPV6_V6ONLY` default is 1, changeable to 0 only before bind; shared-IP interaction is EN-TCP-591 and EN-L3-656. | Closed. | — |
