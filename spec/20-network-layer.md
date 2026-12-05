# 20 - Network Layer (L3): IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS resolver

| Module | L3 | Version | 0.5 | Status | Draft | Owner | Protocol Stack Engineer | Depends on | ARCH, IFC, MAC, MEM, SEC, MGT, SCE, TCP |
|---|---|---|---|---|---|---|---|---|---|

| Item | Value |
|---|---|
| File | spec/20-network-layer.md |
| ARCH block | NET |
| Requirement / open-issue IDs | `EN-L3-NNN` / `OI-L3-NN` |
| Interfaces | Provides IF-04 `net_xpt`, IF-05 `net_dns`, IF-06 `net_cfg`; consumes IF-03, IF-07, IF-12, IF-16, IF-17, IF-18, IF-19, IF-20, IF-21 (§3) |
| Aligned with | PROJECT.md document conventions; ARCH 00 v0.9; IFC 01 v0.9 (IF-04/IF-05 v0.2) |
| Last updated | 2026-12-04 (v0.5: reconciled to ARCH/IFC v0.9; FEAT_DHCP6; TMR_CAP; IF-04/IF-05 v0.2 adopted) |

## 0. Conventions used in this document

- Normative keywords per RFC 2119/RFC 8174. Every requirement is one list item in the charter format
  `- **EN-L3-NNN** [MUST|SHOULD|MAY] text. *Ref:* source. *Verify:* method`. *Ref* names the RFC clause, IF ID, ARCH
  requirement or "design" (an Eithernet design choice whose rationale is given inline). Where no *Verify* hint is
  given, the method is T (test against the VER conformance suites at the observable interface, IF-03 wire side or
  IF-04/05/06). Other methods: I (inspection of design), A (analysis), BLK (block-level monitor on an IF).
- IDs are never reused or renumbered; a withdrawn requirement remains as `[DELETED]` with its reason.
- ID blocks: 001-049 general and interfaces; 050-099 IPv4; 100-129 fragmentation/reassembly; 130-179 IPv6;
  180-219 ARP + neighbor table; 220-269 IPv6 ND, MLD; 270-299 address configuration (SLAAC, IPv4 ACD); 300-339 ICMPv4/v6 + PMTUD;
  340-379 routing table, destination cache, source address selection; 380-419 DHCPv4; 420-449 DHCPv6;
  450-499 DNS resolver; 500-529 resource limits; 530-559 security; 560-579 counters and management.
- Units, endianness, bit numbering per charter: network fields big-endian, sizes in bytes unless stated.
- "L3" (charter module ID) and "NET" (ARCH block name) denote the same thing in this document.
- Configuration parameters are written `L3.NAME`; build-time capacity parameters use the ARCH names `N_SOCKETS`
  (default 8, range 4-1024), `N_TLS_SESSIONS` (default 4) and the derived `N_INT_CONN` = 2 x `L3.LIF_MAX` +
  `L3.DNS_INFLIGHT_MAX` + 2 (8 in v1; EN-ARCH-022). The retired name `TCP.INTERNAL_MAX` is not used. Pool sizes follow
  ARCH 00 v0.9 §7.6: REASM 32 KiB, CTRL 64 KiB at the default build, `PKT_MEM_SIZE` 2 MiB.
- Feature tags: only ARCH-defined tags are used, written `FEAT_<NAME>` per the charter: `FEAT_JUMBO`, `FEAT_10G`,
  `FEAT_DHCP6` (SHOULD at product level, on in v1; EN-ARCH-026). Requirements that apply only under a tag carry it after the keyword.
- Diagrams are Mermaid. Pseudocode is language-neutral and non-executable (charter: no code).

## 1. Scope

L3 is the device block that sits between the Ethernet MAC (spec/11-mac.md) and the transport engine
(spec/21-transport.md). It contains:

1. IPv4 and IPv6 datagram engines (RX validation, demux, TX header build, fragmentation, reassembly).
2. Neighbor resolution: ARP (IPv4) and Neighbor Discovery (IPv6), sharing one neighbor table model.
3. ICMPv4 and ICMPv6 (errors, echo, PMTUD inputs, ND/MLD messages carried in ICMPv6).
4. MLDv2 (required for IPv6 ND solicited-node multicast) and IGMPv3 (optional, for host multicast sockets).
5. Address configuration: static, DHCPv4 client, IPv4 Address Conflict Detection, IPv6 SLAAC, DHCPv6 client
   (stateless and stateful).
6. Routing table (host model), destination cache, source address selection.
7. DNS stub resolver with a small cache.

Out of scope: forwarding/routing between interfaces (Eithernet is a host, not a router), IPsec (OI-L3-09),
mDNS/DNS-SD (OI-L3-10), Mobile IP, IPv4 link-local autoconfiguration RFC 3927 (MAY, OI-L3-11).

- **EN-L3-001** [MUST] L3 MUST behave as a host per RFC 1122 and RFC 8504 and MUST NOT forward datagrams that are
  not addressed to one of its own addresses. *Ref:* RFC 1122 §3.3.1.6, §3.3.4; RFC 8504 §5; RFC 8200 §1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-002** [MUST] L3 MUST support IPv4 and IPv6 simultaneously (dual stack) on every logical interface, with
  each family independently enable-able by configuration. *Ref:* RFC 8504 §1; design. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-003** [MUST] NET MUST keep addresses, neighbor entries, routes, destination-cache entries and DHCPv4/DHCPv6/SLAAC
  state separately per logical interface (LIF = one (port, VLAN) pair delivered by MAC; baseline 1, maximum
  `L3.LIF_MAX`), and no event or packet on one LIF may change the state of another LIF. *Ref:* RFC 4007 §6 (zones); RFC 1122 §3.3.4. *Verify:* T with `L3.LIF_MAX` >= 2: drive DAD conflict, DHCP NAK and neighbor failure on LIF A, check LIF B state via IF-06 dumps is unchanged.

## 2. Block context

In ARCH terms this module specifies block **NET** (ARCH 00 §3.2). Requirement IDs remain `EN-L3-NNN` (charter module
ID); IFC 01 §3.1 cites requirements by owning module plus IF ID, e.g. `EN-L3-004 (IF-03)`.

```mermaid
flowchart TB
  SCE["SCE (41)"] -- "IF-05 net_dns" --> NET
  MGT["MGT (42)"] -- "IF-06 net_cfg" --> NET
  XPT["XPT (21)"] -- "IF-04 net_xpt (tx, route_query, nbr_confirm)" --> NET
  NET -- "IF-04 net_xpt (rx, tx_status, icmp_ind, addr_event)" --> XPT
  NET -- "IF-07 xpt_svc (internal DHCP/DNS clients)" --> XPT
  subgraph NET["NET block (this document)"]
    IP4["IPv4 engine"]; IP6["IPv6 engine"]; FR["Frag/Reasm"]
    NBR["Neighbor table (ARP+ND)"]; RT["Routing table + dest cache"]
    ICMP["ICMPv4/v6 + MLD/IGMP"]; CFG["DHCPv4 / DHCPv6 / SLAAC / ACD"]; DNS["DNS stub resolver"]
  end
  NET -- "IF-03 mac_net (tx, filter_set/clr)" --> MAC["MAC (11)"]
  MAC -- "IF-03 mac_net (rx, tx_done, link_event)" --> NET
  NET --- PBM["PBM IF-16 buf"]; NET --- PLT["PLT IF-17 tmr, IF-18 cfg, IF-21 crp"]
  NET --- CRY["CRY IF-12 rng"]; NET --- MGTE["MGT IF-19 evt, IF-20 trace"]
```

Realization (ARCH 00 §4 baseline, adopted): IPv4/IPv6 parse/validate/header build, header checksum and bounded
reassembly are RTL fast path; neighbor resolution, ICMP generation, DHCP, SLAAC, DAD, MLD/IGMP and DNS are
firmware slow path. Exceptions reach the slow path through the same interfaces (EN-ARCH-005). Requirements below
are realization-independent (EN-ARCH-003).

DHCP and DNS run as internal clients of XPT's IF-07 `xpt_svc` (owner = NET), from a reserved internal pool so that
host sockets cannot starve them (EN-L3-503).

## 3. Interfaces

NET **provides** IF-04 `net_xpt`, IF-05 `net_dns`, IF-06 `net_cfg` (detailed here as owner, EN-IFC-003) and
**consumes** IF-03 `mac_net`, IF-07 `xpt_svc`, IF-12 `rng`, IF-16 `buf`, IF-17 `tmr`, IF-18 `cfg`, IF-19 `evt`,
IF-20 `trace`, IF-21 `crp`. Contract skeletons, common types (`Status`, `BufChain`, `IpAddr`, `Endpoint`, `ConnId`)
and conventions (credits, handles with generation, buffer ownership, error model) are those of IFC 01 v0.5 and are
not repeated. Earlier provisional names map as in IFC 01 §4.3.

### 3.1 IF-03 mac_net (consumed; owner MAC)

NET's obligations as consumer:

- **EN-L3-010** [MUST] NET MUST keep IF-03 `rx` ready asserted at line rate in steady state; frames NET cannot
  process for lack of resources are dropped and counted at the NET RX drop point (ARCH 00 §7.4), never by
  back-pressuring MAC. *Ref:* IFC 01 IF-03 flow control; ARCH 00 §7.4; RFC 1122 §1.2.2 (robustness). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-011** [MUST] NET MUST demultiplex `RxFrameDesc` by `ethertype`: 0x0800 IPv4 (§4), 0x86DD IPv6 (§6),
  0x0806 ARP (§7.3); others are dropped and counted. NET MUST honour `l3_offset` (OI-IFC-09) and the
  `l3_csum_status`/`l4_csum_status` bits: a "bad" hardware verdict is final; "not checked" requires NET (IPv4 header)
  or XPT (L4) to verify in its own pipeline. *Ref:* RFC 894 (IPv4 over Ethernet); RFC 2464 §3 (IPv6 over Ethernet); RFC 826; RFC 1122 §3.2.1.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-012** [MUST] NET MUST send ARP, ND, MLD/IGMP, ICMP and DHCP frames on the IF-03 `ctrl` TX queue and
  transport-originated frames on the `data` queue, so control traffic is never starved (EN-ARCH-009). Control
  frames MUST be allocated from the PBM CTRL pool (IF-16). *Ref:* IFC 01 IF-03; ARCH 00 EN-ARCH-009; design. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-L3-004** [MUST] NET MUST maintain a reference count per multicast MAC address per LIF and call IF-03
  `filter_set`/`filter_clr` only on 0->1 and 1->0 transitions. Required groups: IPv4 all-hosts 224.0.0.1
  (01:00:5e:00:00:01) when IGMP is enabled; IPv6 all-nodes ff02::1 and the solicited-node group ff02::1:ffXX:XXXX of
  every assigned unicast and anycast address (33:33:xx:xx:xx:xx mapping); groups joined by sockets via IF-07
  `udp_join`. *Ref:* RFC 1112 §6.4; RFC 2464 §7; RFC 4291 §2.7.1, §2.8; RFC 4861 §7.2.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-005** [MUST] On IF-03 `link_event(DOWN)`, NET MUST stop transmitting on that LIF and mark all its neighbor
  entries STALE; on the next `UP` it MUST restart DAD for all IPv6 addresses, send Router Solicitations, and move the
  DHCPv4 client to INIT-REBOOT (or INIT if it has no lease), and DHCPv6 to CONFIRM. *Ref:* RFC 4862 §5.4; RFC 4861 §6.3.7; RFC 2131 §3.2; RFC 8415 §18.2.12; RFC 4436 / RFC 6059 (MAY optimize). *Verify:* T (counter/IF-19 record check).
- **EN-L3-013** [MUST] NET MUST set `TxFrameDesc.flags` checksum-offload only for checksums NET or XPT delegates and
  MUST set `want_done` only for frames whose completion it tracks (none in baseline). *Ref:* IFC 01 IF-03; design. *Verify:* T (wire-level conformance scenario for the cited clause).

### 3.2 IF-04 net_xpt (provided; owner NET) - detailed definition (IF-04 v0.2, adopted in IFC 01 v0.9)

Contract skeleton and type names per IFC 01 IF-04 v0.1. NET-owned detail:

```
// Owner-range status codes for IF-04 (IFC 01 §3.5, range 128..255)
type NetStatus enum u8 {
  ST_NET_MSG_TOO_BIG     = 128,  // datagram > PMTU and DF / IPv6 / !frag_allow; TxStatus.pmtu carries PMTU
  ST_NET_NO_SRC_ADDR     = 129,  // no usable source address for dst
  ST_NET_NEIGH_PENDING   = 130,  // informational: queued on INCOMPLETE neighbor (EN-L3-007)
  ST_NET_ROUTE_STALE     = 131   // route_hint invalidated (EN-L3-351); XPT re-issues route_query
}
type TxStatus struct { u32 ctx; Status st; u16 pmtu; u16 rsvd; }           // keyed by L4TxDesc.ctx (ConnId)
type IcmpInd struct {
  u8 kind;            // DEST_UNREACH | PKT_TOO_BIG | TIME_EXCEEDED | PARAM_PROBLEM | SRC_ADDR_GONE
  u8 family; u8 icmp_type; u8 icmp_code;
  bool hard;          // EN-L3-330 classification hint
  u8 proto; u16 mtu;  // mtu valid for PKT_TOO_BIG
  Endpoint local; Endpoint remote;   // from the quoted header
  u32 quoted_seq;     // TCP sequence from quoted header, else 0
  u32 pointer;        // PARAM_PROBLEM pointer
}
// L4RxDesc.status bits: [1:0] l4_csum_status (0 not checked, 1 ok, 2 bad), [2] reassembled, [3] lif_mcast, [7:4] rsvd
// L4TxDesc.flags bits:  [0] df, [1] frag_allow, [3:2] csum_offload (0 none, 1 full L4), [4] ctrl_class, [7:5] rsvd
// Credits: rx = ready (XPT keeps ready at line rate, EN-TCP-014); tx = per class, data 64 / ctrl 16 descriptors (proposed).
```

- **EN-L3-020** [MUST] NET MUST deliver to XPT on IF-04 `rx` only TCP (6) and UDP (17) datagrams that passed L3
  validation, with `l4_offset`, source/destination, traffic class, ECN, hop limit, LIF, flow label and receive
  timestamp filled in, after reassembly if needed. *Ref:* RFC 1122 §3.2.1.6, §3.2.1.8, §4.1.4; RFC 3168 §5; RFC 8085 §3.1.5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-006** [MUST] An IF-04 `tx` descriptor for an IPv6 destination, or an IPv4 destination with `df` set,
  whose datagram exceeds the destination-cache PMTU and does not have `frag_allow`, MUST complete with
  `ST_NET_MSG_TOO_BIG` and the PMTU instead of being fragmented. *Ref:* RFC 8200 §5; RFC 1191 §3; RFC 8201 §4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-007** [MUST] If neighbor resolution is pending, NET MUST hold the datagram in the neighbor entry's
  bounded hold queue (EN-L3-187) and report `ST_NET_NEIGH_PENDING` (informational) on `tx_status` only if
  `ctrl_class`=0 and the queue was empty; on resolution failure it MUST free held datagrams and report `ST_UNREACH`
  on `tx_status` (per `ctx`), and on hold-queue overflow `ST_LIMIT`. *Ref:* RFC 1122 §2.3.2.2; RFC 4861 §7.2.2; IFC 01 IF-04 flow control. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-008** [MUST] NET MUST honour the traffic class, ECN, hop limit and flow label supplied by XPT in
  `L4TxDesc` (0 = NET default for hop limit and flow label). *Ref:* RFC 1122 §3.2.1.6, §4.1.4; RFC 3168 §5; RFC 6437 §3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-009** [MUST] NET MUST deliver ICMP errors that quote a TCP or UDP datagram sent by this host as IF-04
  `icmp_ind`, including quoted ports and (TCP) quoted sequence number, so XPT can validate them (spec/21 §12.5).
  ICMP errors quoting no known flow are counted and dropped by NET. *Ref:* RFC 1122 §3.2.2, §4.2.3.9; RFC 4443 §2.4(e); RFC 5927 §4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-021** [MUST] IF-04 `route_query` MUST return within a bounded latency (`ctx any`, RTL lookup <= 1 us
  target, TBD with HW) the route_hint, selected source (§9.3), PMTU, LIF and an advertised-MSS hint
  (LIF MTU minus fixed headers). *Ref:* RFC 1122 §3.3.1, §3.3.4.3; RFC 6724 §5; IFC 01 EN-IFC-017. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-022** [MUST] NET MUST raise IF-04 `addr_event` for every address state change that affects XPT
  (ADDED when usable, DEPRECATED, REMOVED, DUPLICATE). *Ref:* RFC 4862 §5.5.4; RFC 5227 §2.4; design. *Verify:* T (counter/IF-19 record check).
- **EN-L3-023** [MUST] IF-04 `nbr_confirm` MUST be accepted at any rate and coalesced by NET (EN-TCP-004 rate-limits
  on the producer side). *Ref:* RFC 4861 §7.3.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-024** [MUST] TX descriptors with `ctrl_class` (ACK, RST, SYN-ACK from XPT) MUST NOT be blocked by `data`
  class backlog. *Ref:* IFC 01 IF-04 flow control; ARCH EN-ARCH-009. *Verify:* T (wire-level conformance scenario for the cited clause).

### 3.3 IF-05 net_dns (provided; owner NET) - IF-05 v0.2, adopted in IFC 01 v0.9

Contract per IFC 01 IF-05 v0.2 (`resolve(tag, name, qtype, flags, timeout_ms)`, `cancel(tag)`). The requester
supplies the `JobTag`; the response and the `cancel` completion carry the same tag. NET-owned detail:

- `resolve` accepts a domain name or an IPv4/IPv6 literal (returned as-is, no query). `qtype` A=1, AAAA=28,
  ANY_ADDR=0xFF00 (A and AAAA). `flags` bit0 NO_SEARCH (do not apply search list), bit1 NO_CACHE. `addrs` are
  returned **already ordered** by RFC 6724 §6 destination address selection (EN-L3-361).
- Errors: `ST_NOT_FOUND` (NXDOMAIN or NODATA), `ST_TIMEOUT`, `ST_UNREACH` (no server configured/reachable),
  `ST_INVAL` (bad name), `ST_PROTO` (SERVFAIL/REFUSED from all servers), `ST_BUSY` (more than `N_DNS_OUTSTANDING`).
- `N_DNS_OUTSTANDING` = `L3.DNS_QUEUE_MAX` = 8 accepted requests, of which `L3.DNS_INFLIGHT_MAX` = 4 are on the network.
- **EN-L3-025** [MUST] IF-05 `resolve` MUST accept a requester-supplied `JobTag`, MUST complete with exactly one
  response per request that carries that same tag (including `cancel(tag)`, which completes the original with
  `ST_ABORTED`), MUST accept an IPv4 or IPv6 literal in `name` and return it as the sole address with no network
  query, and MUST return `addrs` already ordered by RFC 6724 §6 (EN-L3-361). *Ref:* IFC 01 IF-05 v0.2; RFC 6724 §6; IFC 01 EN-IFC-012. *Verify:* T: `resolve` of the literal "192.0.2.1" returns that address and produces no DNS query on the wire; two overlapping resolves with distinct tags complete independently, each echoing its tag; `cancel(tag)` completes only that job with `ST_ABORTED` and the same tag.

### 3.4 IF-06 net_cfg (provided; owner NET)

Contract per IFC 01 IF-06. NET-owned detail: `IfAddr` = {lif, IpAddr, prefix_len, origin STATIC|DHCP|SLAAC|DHCP6|LL,
state, valid_lft_s, pref_lft_s}; `DhcpCmd` = {lif, family, op ENABLE|DISABLE|RELEASE|RENEW, v6_mode
AUTO|STATEFUL|STATELESS|OFF}; `Route` = {lif, IpAddr prefix, prefix_len, IpAddr gateway, metric}. `L3.*`
parameters (§14) and counters (§16) are CSRs in the NET window of IF-18 (addresses assigned by REG 40).

- **EN-L3-026** [MUST] IF-06 `addr_change` MUST report tentative, preferred, deprecated, dad_failed and lease_lost
  transitions for every address. *Ref:* RFC 4862 §5.4.5, §5.5.4; RFC 2131 §4.4.5; RFC 5227 §2.4. *Verify:* T (wire-level conformance scenario for the cited clause).

### 3.5 Platform interfaces consumed

| IF | Use by NET | Requirement |
|---|---|---|
| IF-07 `xpt_svc` | DHCPv4 (UDP 68), DHCPv6 (UDP 546), DNS (UDP, and TCP for TC=1) with `owner = NET` from the internal pool | EN-L3-503 |
| IF-12 `rng` | DHCP xid, DUID-UUID, DNS ID/port seeds, RFC 7217 secret, IPv4/IPv6 fragment ID keys, flow-label key, ND/ACD jitter | EN-L3-530 |
| IF-16 `buf` | RX cells arrive from MAC (RX_INGRESS); reassembly holds them; control frames from CTRL pool; `pressure` not consumed by NET | EN-L3-012, EN-L3-106 |
| IF-17 `tmr` | Neighbor, DAD, RS, MLD/IGMP, reassembly, PMTU aging, ACD, DHCPv4/v6, DNS timers; NET multiplexes per-object deadlines onto at most `L3.TMR_MAX` = 16 + 4 x `L3.LIF_MAX` IF-17 timers | EN-L3-027 |
| IF-18 `cfg` | `L3.*` parameters, counters, static neighbor/route tables | EN-L3-560 |
| IF-19 `evt` | Exhaustion, DAD/ACD conflicts, protocol violations (EN-IFC-014) | EN-L3-501 |
| IF-20 `trace` | Transaction taps on IF-03/04/05/06 (no payload) | EN-L3-028 |
| IF-21 `crp` | Reset and quiesce handshake | EN-L3-029 |

- **EN-L3-027** [MUST] NET MUST NOT require more than `L3.TMR_MAX` = 16 + 4 x `L3.LIF_MAX` concurrently armed IF-17
  timers (20 at the default `LIF_MAX` = 1; 32 at `LIF_MAX` = 4): 16 device-wide class timers (neighbor list,
  reassembly list, destination-cache/PMTU aging, DNS, MLD/IGMP, ACD, RS, plus spares) and 4 per LIF (DHCPv4, DHCPv6,
  DAD, RA/prefix lifetimes). Per-object deadlines (neighbor entries up to `L3.NBR_MAX` = `N_SOCKETS`, reassembly
  contexts, DNS queries, destination-cache entries up to 2 x `N_SOCKETS`) MUST be kept in NET-internal ordered lists
  driven by one IF-17 timer per class. `N_TLS_SESSIONS`, `N_INT_CONN` and `N_TW_ENTRIES` do not add NET timers
  (internal DHCP/DNS use the per-LIF and DNS class timers; TIME-WAIT is XPT). Timers longer than the IF-17
  `expiry_us` range (u32 us, ~71 min, e.g. DHCP leases, PMTU aging, RA lifetimes) MUST be implemented by re-arming.
  Device-wide capacity is `TMR_CAP` (EN-ARCH-023, EN-IFC-030); NET's term is `L3.TMR_MAX`. *Ref:* IFC 01 IF-17, EN-IFC-030; ARCH 00 EN-ARCH-023. *Verify:* T + BLK (IF-17 monitor): under ST-03, concurrent NET-armed timers <= `L3.TMR_MAX`; device total <= `TMR_CAP`.
- **EN-L3-028** [MUST] NET MUST emit IF-20 trace records for transactions on the interfaces it owns and MUST NOT
  include payload bytes. *Ref:* IFC 01 EN-IFC-023, EN-IFC-026. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-029** [MUST] On IF-21 `quiesce_req`, NET MUST stop accepting IF-04 `tx` and IF-05/06 ops (completing
  outstanding ones with `ST_ABORTED`), free held buffers and reassembly contexts, then assert `quiesce_ack`. Address,
  lease and neighbor state is volatile across NET reset except leases persisted via MGT (OI-L3-08). *Ref:* IFC 01 EN-IFC-021; RFC 2131 §3.2 (INIT-REBOOT with remembered lease). *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).

## 4. IPv4

### 4.1 Receive processing

```
ipv4_rx(m):
  h = parse(m.payload)
  if len < 20 or h.version != 4 or h.ihl < 5 or h.ihl*4 > len  -> drop(IN_HDR_ERR)
  if not (m.l3_csum_status == IPV4_HDR_OK or checksum(h) ok)  -> drop(IN_HDR_ERR)
  if h.total_length < h.ihl*4 or h.total_length > len          -> drop(IN_HDR_ERR)
  trim payload to h.total_length                                // link padding
  if src is martian (EN-L3-055)                                  -> drop(IN_ADDR_ERR)
  if dst not in {own unicast on LIF, limited bcast, directed bcast of LIF subnet, joined mcast}
                                                                  -> drop(IN_ADDR_ERR)   // host, no forwarding
  if h.ihl > 5: process_options(h)                               // §4.3, may drop
  if h.MF or h.frag_offset != 0: m = reassemble(m) ; if pending -> return   // §5
  demux on h.protocol: 1 ICMP | 2 IGMP | 6 TCP | 17 UDP | else -> icmp_unreach(PROTO) unless dst is bcast/mcast
```

- **EN-L3-050** [MUST] L3 MUST validate version, IHL, header checksum and total length of every IPv4 datagram and
  silently discard datagrams that fail, counting them. *Ref:* RFC 791 §3.1; RFC 1122 §3.2.1.1, §3.2.1.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-051** [MUST] L3 MUST accept datagrams addressed to: any of its IPv4 unicast addresses on the receiving
  LIF (strong host model, EN-L3-342), 255.255.255.255, the directed broadcast of any configured subnet on that LIF,
  and any multicast group joined on that LIF. All others MUST be silently discarded. *Ref:* RFC 1122 §3.2.1.3, §3.3.4.2, §3.3.6. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-052** [MUST] Datagrams whose protocol number is unsupported and whose destination is unicast MUST elicit
  ICMP Destination Unreachable code 2 (protocol unreachable), subject to rate limiting (EN-L3-305). *Ref:* RFC 1122 §3.2.2.1; RFC 792. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-053** [MUST] L3 MUST NOT discard a datagram solely because its TTL is 0 or 1 when it is addressed to this
  host. *Ref:* RFC 1122 §3.2.1.7. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-054** [MUST] L3 MUST ignore the TOS field on receive except to pass it (with ECN bits) to transport. *Ref:* RFC 1122 §3.2.1.6; RFC 2474 §3; RFC 3168 §5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-055** [MUST] L3 MUST silently discard datagrams whose source address is 0.0.0.0 (except DHCP/IGMP cases
  explicitly allowed below), a limited/directed broadcast, a multicast address, a 127/8 address received from the
  wire, or 240/4 (Class E). Source 0.0.0.0 is accepted only for UDP 67->68/68->67 and ACD ARP. *Ref:* RFC 1122 §3.2.1.3; RFC 6890; RFC 2131 §4.1; RFC 5227 §2.1. *Verify:* T (wire-level conformance scenario for the cited clause).

### 4.2 Transmit processing

- **EN-L3-060** [MUST] L3 MUST set IPv4 Version=4, IHL, Total Length, Identification, flags, TTL, Protocol, header
  checksum, and source/destination per RFC 791. *Ref:* RFC 791 §3.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-061** [MUST] Default TTL MUST be configurable (`L3.IPV4_TTL`, default 64) and MUST NOT be 0. *Ref:* RFC 1122 §3.2.1.7; RFC 1700/IANA guidance (64). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-062** [MUST] For IPv4 datagrams sent with DF=0, NET MUST NOT repeat an Identification value for the same
  (src, dst, protocol) within 65,535 consecutive DF=0 datagrams to that triple or within `L3.IPV4_MDL_S` seconds
  (maximum datagram lifetime, default 120 s, range 15-255), whichever comes first. IDs MUST be produced by a per
  (src, dst, protocol) counter (destination-cache entry) incremented by 1 per DF=0 datagram and started at a value
  from IF-12, so IDs for different destinations are uncorrelated and do not reveal total traffic volume. DF=1
  (atomic) datagrams MAY use any ID. *Ref:* RFC 6864 §4.1, §4.2; RFC 7739 §5. *Verify:* T: send 70,000 DF=0 datagrams to one destination and check no ID repeats within any 65,535-datagram window; two destinations' ID sequences start at independent values (statistical test).
- **EN-L3-067** [SHOULD] When DF=0 datagrams to one (src, dst, protocol) exceed 65,535 per `L3.IPV4_MDL_S`, NET SHOULD
  count the event (`ID_WRAP_FAST`) so that the RFC 6864 uniqueness risk is observable. *Ref:* RFC 6864 §4.2; RFC 4963 §2. *Verify:* T: exceed the rate, read the counter via IF-18.
- **EN-L3-063** [MUST] NET MUST set DF=1 on all TCP segments and on UDP datagrams that fit the destination-cache PMTU
  (atomic datagrams, PMTUD "want" policy); DF=0 only on datagrams NET fragments at the source (`frag_allow`) or when
  the endpoint explicitly requests DF=0 (IF-04 `L4TxDesc.flags.df` = 0 with `frag_allow`). *Ref:* RFC 1191 §3; RFC 6864 §4.1 (atomic datagrams); RFC 8085 §3.2. *Verify:* T: capture TCP and small UDP traffic, all DF=1; oversized UDP with `frag_allow` produces DF=0 fragments.
- **EN-L3-064** [MUST] The source address of an outgoing datagram MUST be one of the host's addresses on the
  outgoing LIF (or 0.0.0.0 only for DHCPDISCOVER/REQUEST in INIT/REBOOTING and ACD probes). *Ref:* RFC 1122 §3.3.4.2, §3.2.1.3; RFC 2131 §4.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-065** [MUST] L3 MUST NOT transmit datagrams with a source of 127/8 on the wire and MUST loop back
  locally-addressed traffic (own unicast addresses, 127/8) internally without involving MAC. *Ref:* RFC 1122 §3.2.1.3(g); RFC 1122 §3.3.6 (broadcast loopback, SHOULD). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-066** [SHOULD] Locally sent broadcast and multicast datagrams SHOULD be looped back to matching local
  sockets when the socket option requests multicast loopback (default on). *Ref:* RFC 1112 §6.1; RFC 1122 §3.3.6. *Verify:* T (wire-level conformance scenario for the cited clause).

### 4.3 IPv4 options

- **EN-L3-070** [MUST] L3 MUST parse all IPv4 options on receive, skipping unknown options by their length field,
  and MUST discard (with ICMP Parameter Problem, pointer to the bad octet) any datagram whose option list is
  malformed (length < 2 or overrunning IHL). *Ref:* RFC 791 §3.1 "Options"; RFC 1122 §3.2.1.8; RFC 6274 §3.13. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-071** [MUST] Unknown options MUST be ignored silently. *Ref:* RFC 1122 §3.2.1.8. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-072** [MUST] Datagrams carrying Loose or Strict Source Route options addressed to this host MUST be
  discarded (`L3.IPV4_ACCEPT_SRCROUTE` = false and not runtime-enableable in v1). L3 MUST NOT forward them (EN-L3-001).
  This is an approved deviation from RFC 1122 §3.2.1.8(c), which requires hosts to support source-route reception;
  RFC 7126 and RFC 6274 recommend dropping for security. *Ref:* RFC 1122 §3.2.1.8(c), §4.2.3.8; RFC 7126 §4.3, §4.4; RFC 6274 §3.13.2.3. *Verify:* T: a datagram with LSRR/SSRR addressed to the device is dropped (reason `SRCROUTE`) and is not delivered to XPT; no ICMP is required.
- **EN-L3-073** [SHOULD] Record Route and Timestamp options SHOULD be accepted and ignored (no processing as a host
  endpoint). *Ref:* RFC 1122 §3.2.1.8(d),(e); RFC 7126 §4.5, §4.6. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-074** [MUST] Router Alert (option 148) MUST be accepted; L3 sends it only on IGMP messages. *Ref:* RFC 2113; RFC 3376 §4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-075** [MUST] Except Router Alert on IGMP, L3 MUST NOT originate IPv4 options. The socket API MAY expose
  setting options in a later revision (OI-L3-13). *Ref:* design; RFC 1122 §3.2.1.8 (options optional on send). *Verify:* T (wire-level conformance scenario for the cited clause).

## 5. Fragmentation and reassembly policy (IPv4 and IPv6)

### 5.1 Policy summary

| Aspect | IPv4 | IPv6 |
|---|---|---|
| TCP source fragmentation | Never (DF=1, MSS clamp) | Never (MSS clamp) |
| UDP source fragmentation | Allowed if socket permits and size <= `L3.FRAG_TX_MAX` | Allowed if socket permits and size <= `L3.FRAG_TX_MAX` |
| ICMP errors / ND / MLD | Never fragmented (truncated to fit) | Never fragmented; fragmented ND dropped |
| Reassembly | Yes, bounded pool | Yes, bounded pool |
| Overlapping fragments | Drop whole datagram | Drop whole datagram |
| Reassembly timeout | `L3.REASM_TIMEOUT4` (default 30 s) | 60 s (RFC 8200 fixed) |
| Max reassembled size (EMTU_R) | `L3.REASM_MAX` | `L3.REASM_MAX` (>= 1500) |

- **EN-L3-100** [MUST] L3 MUST support reassembly of datagrams up to at least 576 bytes (IPv4) and 1500 bytes
  (IPv6); the configured maximum reassembled size `L3.REASM_MAX` MUST be >= 1500 and defaults to 4096 (baseline;
  9216 with `FEAT_JUMBO`). *Ref:* RFC 1122 §3.3.2 (EMTU_R >= 576); RFC 8200 §5 (>=1500). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-101** [MUST] A reassembly context is keyed by (src, dst, protocol, ID) for IPv4 and (src, dst, ID) for
  IPv6, plus LIF. *Ref:* RFC 791 §3.2; RFC 8200 §4.5. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-102** [MUST] Any fragment that overlaps a previously received fragment of the same datagram (other than an
  exact duplicate) MUST cause the entire datagram to be discarded, and further fragments with that key MUST be
  discarded until the context times out. Exact duplicates MAY be dropped silently. *Ref:* RFC 8200 §4.5 (incorporates RFC 5722); IPv4: RFC 6274 §4.1 / RFC 1858 §3 (design choice to apply the same rule). *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-103** [MUST] IPv6: if the first fragment does not contain the full IPv6 header chain through the upper-layer
  header, the datagram MUST be discarded and ICMPv6 Parameter Problem code 3 MAY be sent. *Ref:* RFC 8200 §4.5; RFC 7112 §5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-104** [MUST] IPv6 "atomic fragments" (Fragment header with offset 0 and M=0) MUST be processed in
  isolation without touching any reassembly context. *Ref:* RFC 6946 §4; RFC 8200 §4.5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-105** [MUST] If reassembly is not completed within the timeout, the context MUST be freed; if the first
  fragment (offset 0) had been received, ICMP Time Exceeded code 1 MUST be sent (IPv6) / SHOULD be sent (IPv4),
  rate-limited. The IPv6 timeout MUST be 60 s (RFC 8200). The IPv4 timeout `L3.REASM_TIMEOUT4` MUST default to 30 s
  (range 5-120 s); the shorter-than-RFC-1122-recommendation default is an approved deviation. Memory-pressure eviction
  of incomplete reassemblies (both families) is EN-L3-111. *Ref:* RFC 8200 §4.5; RFC 1122 §3.3.2; RFC 792 (Time Exceeded code 1); RFC 4963 §4. *Verify:* T: a partial IPv4 datagram is freed at 30 s and a partial IPv6 datagram at 60 s; ICMP Time Exceeded is generated when the first fragment was present, within the rate limit.
- **EN-L3-106** [MUST] Reassembly resources MUST be bounded by `L3.REASM_CTX_MAX` concurrent contexts (default 8, range
  1-64) and `L3.REASM_BYTES_MAX` total buffered bytes in cells held (default 32 KiB = the ARCH REASM pool quota, range
  8-256 KiB), plus a per-source cap `L3.REASM_CTX_PER_SRC` (default 2). When a new first-seen fragment arrives and a
  bound is reached, NET MUST evict the oldest context (counted as a reassembly failure, drop reason `REASM_EVICT`)
  rather than refuse all new datagrams. *Ref:* RFC 1122 §3.3.2; RFC 4963 §5; ARCH 00 §7.2 (REASM pool). *Verify:* T: open 9 contexts (or exceed 32 KiB), observe eviction of the oldest and the counter; 3 contexts from one source, third rejected.
- **EN-L3-111** [MUST] Under REASM-pool pressure (occupancy at `L3.REASM_BYTES_MAX`, or a PBM REASM/IF-16 pressure
  indication) NET MUST evict incomplete reassembly contexts, oldest first, of both IPv4 and IPv6, counted as
  `REASM_EVICT`, until pressure clears or only the arriving datagram's context remains. A new first-seen fragment that
  finds a bound already reached is still handled by EN-L3-106. *Ref:* RFC 1122 §3.3.2; RFC 4963 §5; ARCH 00 §7.2, §7.4. *Verify:* T: fill the REASM pool with incomplete IPv4 and IPv6 datagrams, then introduce pressure (or one more fragment burst); oldest contexts of both families are evicted and counted, newer ones retained.
- **EN-L3-107** [MUST] Fragments with a non-final fragment payload that is not a multiple of 8, or whose offset+length
  exceeds 65535 (IPv4 total) / 65535 payload (IPv6), MUST be discarded; IPv6 additionally sends Parameter Problem
  code 0 per RFC 8200. *Ref:* RFC 791 §3.2; RFC 8200 §4.5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-108** [MUST] IPv6 and IPv4 tiny fragments: a fragmented IPv4 datagram whose first fragment does not
  contain the complete transport header (8 bytes UDP, 20 bytes TCP) MUST be discarded. *Ref:* RFC 1858 §3; RFC 3128. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-109** [MUST] Source fragmentation (UDP only, when `frag_allow`) MUST produce fragments no larger than the
  destination-cache PMTU, with every non-final fragment payload a multiple of 8, and MUST NOT fragment datagrams
  larger than `L3.FRAG_TX_MAX` (default = `L3.REASM_MAX`); larger requests fail with `MSG_TOO_BIG`. IPv6 fragments
  carry a Fragment header whose 32-bit ID is unpredictable (keyed hash or per-destination randomized counter). *Ref:* RFC 791 §3.2; RFC 8200 §4.5, §5; RFC 7739 §5. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-110** [MUST] L3 MUST NOT generate IPv6 atomic fragments in response to a PTB with MTU < 1280; it MUST
  instead use 1280 as the PMTU. *Ref:* RFC 8021 §4; RFC 8200 §5. *Verify:* T (wire-level conformance scenario for the cited clause).

Reassembly insert pseudocode:

```
reasm_insert(key, frag):
  ctx = lookup(key) or alloc_ctx(key)       // alloc may evict oldest (EN-L3-106)
  if ctx.poisoned: drop; return             // after overlap (EN-L3-102)
  if overlaps(ctx.holes, frag) and not exact_dup: ctx.poisoned = true; free_bufs(ctx); count(REASM_OVERLAP); return
  if frag.is_last: ctx.total = frag.offset + frag.len
  if ctx.total and ctx.total > L3.REASM_MAX: free(ctx); count(REASM_TOO_BIG); return
  insert_sorted(ctx, frag); ctx.bytes += frag.len; global_bytes += frag.len
  if ctx.total and no_holes(ctx): deliver(concat(ctx)); free(ctx)
```

## 6. IPv6

### 6.1 Receive processing and extension headers

```
ipv6_rx(m):
  if len < 40 or version != 6 or 40 + payload_length > len -> drop(IN_HDR_ERR)
  trim to 40 + payload_length                            // jumbograms (RFC 2675) unsupported -> payload_length 0 => drop
  if src is multicast or (src is ::/128 and not ND-DAD/MLD exception) -> drop
  if dst not in {own unicast/anycast on LIF (incl. tentative only for NS/NA), joined multicast on LIF} -> drop
  nh = next_header; off = 40; chain_len = 0
  loop:
    switch nh:
      0  (HBH): only allowed immediately after IPv6 header, else ParamProblem code 1; process_options(); 
      43 (Routing): process_routing()
      44 (Fragment): reassemble (§5); continue with reassembled datagram
      60 (DestOpts): process_options()
      59 (No Next Header): drop silently
      6, 17, 58: deliver upper layer; return
      50 ESP / 51 AH: unsupported -> ParamProblem code 1 (pointer to Next Header field); return
      else: ParamProblem code 1; return
    chain_len += ext_len; if chain_len > L3.IPV6_EH_CHAIN_MAX or ext count > L3.IPV6_EH_COUNT_MAX -> drop(count)
```

- **EN-L3-130** [MUST] L3 MUST validate version and payload length and MUST discard IPv6 packets whose Payload
  Length exceeds the received data. Jumbograms (Payload Length 0 with Jumbo option) are not supported and MUST be
  discarded. *Ref:* RFC 8200 §3; RFC 2675 (not implemented). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-131** [MUST] Extension headers MUST be processed strictly in the order they appear. A Hop-by-Hop Options
  header anywhere other than immediately after the IPv6 header MUST cause discard with ICMPv6 Parameter Problem
  code 1. *Ref:* RFC 8200 §4, §4.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-132** [MUST] Options in HBH and Destination Options headers MUST be processed per the two high-order bits
  of the option type (skip / discard / discard+ICMP / discard+ICMP-if-not-multicast). Pad1 and PadN MUST be
  supported; PadN content need not be zero but option runs MUST NOT extend beyond the header. *Ref:* RFC 8200 §4.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-133** [MUST] Routing header: if Segments Left = 0, ignore it and continue. If Segments Left != 0 and the
  type is 0 or unrecognized, discard and send Parameter Problem code 0 pointing at the Routing Type field. RH0 MUST
  never be processed. Because L3 is a host and never forwards (EN-L3-001), a Routing header with Segments Left != 0
  of any recognized type MUST also be discarded. *Ref:* RFC 8200 §4.4; RFC 5095 §3; RFC 8754 §4.3 (SRH, host endpoint not supported). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-134** [MUST] Unrecognized Next Header values (including ESP/AH while IPsec is unsupported) MUST elicit
  ICMPv6 Parameter Problem code 1 with the pointer at the offending Next Header field. *Ref:* RFC 8200 §4; RFC 4443 §3.4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-135** [MUST] To bound processing, the total extension-header chain length MUST be limited by
  `L3.IPV6_EH_CHAIN_MAX` (default 256 bytes) and count by `L3.IPV6_EH_COUNT_MAX` (default 8); packets exceeding
  either are discarded silently and counted. *Ref:* RFC 8504 §5.1 (hosts may limit); RFC 9098 §5; RFC 7045 §2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-136** [MUST] L3 MUST NOT originate extension headers other than Fragment (EN-L3-109) and the HBH Router
  Alert option on MLD reports. *Ref:* RFC 3810 §5; RFC 2711; design. *Verify:* T (wire-level conformance scenario for the cited clause).

### 6.2 IPv6 transmit and addressing

- **EN-L3-140** [MUST] Default Hop Limit is `L3.IPV6_HLIM` (default 64), overridden by a non-zero Cur Hop Limit from
  RAs. ND and MLD messages use Hop Limit 255 and 1 respectively. *Ref:* RFC 8200 §3; RFC 4861 §6.3.4; RFC 3810 §5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-141** [SHOULD] The Flow Label SHOULD be set per transport flow from a keyed hash of (src, dst, proto,
  ports), non-zero, stable for the flow lifetime. *Ref:* RFC 6437 §3; RFC 6438 (ECMP). *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-142** [MUST] L3 MUST support the address types of RFC 4291: link-local (fe80::/10, one per LIF, always),
  global unicast, unique local (fc00::/7, treated as global scope for routing), multicast, loopback ::1, and the
  unspecified address. Site-local (fec0::/10) MUST be treated as global unicast with no special semantics. *Ref:* RFC 4291 §2; RFC 4193; RFC 3879. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-143** [MUST] Interface identifiers for SLAAC global and link-local addresses MUST, by default, be generated
  per RFC 7217 (semantically opaque, stable per prefix), using a secret key from SEC; EUI-64-derived IIDs MAY be
  enabled by configuration (`L3.IPV6_IID_MODE` = STABLE_PRIVACY | EUI64). *Ref:* RFC 8064 §3; RFC 7217 §5; RFC 4291 App. A. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-144** [MAY] Temporary addresses MAY be supported (`L3.IPV6_TEMPADDR`, default off); when enabled,
  generation and lifetime rules of RFC 8981 apply. *Ref:* RFC 8981. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-145** [MUST] Link-local destinations without a zone MUST be rejected by IF-04 `tx`/`route_query`
  unless only one LIF exists. *Ref:* RFC 4007 §6, §11. *Verify:* T (wire-level conformance scenario for the cited clause).

### 6.3 MLDv2 (and IGMP)

- **EN-L3-150** [MUST] L3 MUST implement the MLDv2 host side for all groups it joins, including solicited-node
  groups , and MUST interoperate with MLDv1 queriers (compatibility mode). *Ref:* RFC 8504 §5.10; RFC 3810 §6, §8. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-151** [MUST] MLD reports MUST be sent from the link-local address with Hop Limit 1 and a Router Alert option;
  if no link-local address is yet valid (DAD in progress), the unspecified source is used. ff02::1 is never
  reported. *Ref:* RFC 3810 §5, §5.2.13; RFC 4862 §5.4.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-152** [SHOULD] IGMPv3 host side (with IGMPv2/v1 compatibility) SHOULD be implemented for IPv4 multicast
  sockets (`L3.IGMP_ENABLE`, default true). *Ref:* RFC 3376 §5, §7; RFC 1112 Level 2; RFC 1122 §3.3.7 (Level 2 SHOULD). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-153** [MUST] Unsolicited report retransmission: MLDv2/IGMPv3 state-change reports MUST be retransmitted
  [Robustness Variable] times (default 2) at random intervals within [0, Unsolicited Report Interval] (1 s). *Ref:* RFC 3810 §6.1, §9.11; RFC 3376 §5.1, §8.11. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-154** [MUST] When IGMP is disabled (`L3.IGMP_ENABLE` = false), an IF-07 `udp_join` of an IPv4 multicast group MUST fail with `ST_UNSUPP`. *Ref:* RFC 1112 §3 (Level 1 hosts cannot join); design. *Verify:* T.

## 7. Neighbor table, ARP and IPv6 Neighbor Discovery

### 7.1 Unified neighbor table

ARP (IPv4) and ND (IPv6) share one neighbor table model so that hardware/firmware has one lookup structure and
one state machine. The ARP cache adopts the ND reachability states; this satisfies RFC 1122's ARP cache-validation
requirements (§2.3.2.1) with the well-specified ND algorithm.

Entry layout (logical; physical packing owned by MEM/HW, OI-L3-01):

| Field | Size | Notes |
|---|---|---|
| lif | 1 | logical interface |
| family | 1 | AF4 / AF6 |
| ip | 16 | IPv4 uses first 4 bytes |
| ll_addr | 6 | MAC address, valid unless INCOMPLETE |
| state | 1 | INCOMPLETE, REACHABLE, STALE, DELAY, PROBE, (UNREACHABLE optional) |
| is_router | 1 | IPv6 IsRouter flag; IPv4: set if entry is a default gateway |
| probes_sent | 1 | |
| timer_deadline | 4 | ms, device clock |
| pending_q | handle | bounded queue of datagrams awaiting resolution |
| static | 1 | administratively configured, never ages |

- **EN-L3-180** [MUST] L3 MUST keep a neighbor table of at most `L3.NBR_MAX` entries (default `N_SOCKETS`, shared by
  both families across LIFs; scales with socket count, OI-L3-01) with states and transitions per §7.2. *Ref:* RFC 4861 §5.1, §7.3.2; RFC 1122 §2.3.2.1 (ARP cache validation). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-181** [MUST] When the table is full and a new entry is needed, L3 MUST evict, in order: (1) a STALE
  non-router entry with no pending queue, least recently used; (2) an INCOMPLETE entry with the most probes sent;
  never a static entry or an entry referenced by a default router. If none is evictable, resolution fails with
  `ST_NO_BUF` and the event is counted. *Ref:* RFC 4861 §11.1 (DoS via cache exhaustion); RFC 6583 §6 (prioritize entries, rate-limit creation); design. *Verify:* T (counter/IF-19 record check).
- **EN-L3-182** [MUST] Static entries MUST be configurable via MGT and never age, never be overwritten by received
  ARP/ND, and count against `L3.NBR_MAX`. *Ref:* RFC 1122 §2.3.2.1 (manual entries allowed); design. *Verify:* T (wire-level conformance scenario for the cited clause).

### 7.2 Neighbor reachability state machine (ARP and ND)

```mermaid
stateDiagram-v2
  [*] --> INCOMPLETE: send needs resolution / queue packet, send solicitation
  INCOMPLETE --> REACHABLE: solicited reply/NA(S=1)
  INCOMPLETE --> STALE: unsolicited reply/NA(S=0) or NS with SLLAO
  INCOMPLETE --> [*]: MAX_MULTICAST_SOLICIT retries exhausted / drop queue, notify DEST_UNREACH
  REACHABLE --> STALE: ReachableTime expires / or different LL addr in unsolicited NA(O=0)
  STALE --> DELAY: packet sent to neighbor
  DELAY --> REACHABLE: upper-layer reachability confirmation or solicited NA
  DELAY --> PROBE: DELAY_FIRST_PROBE_TIME expires / send unicast solicitation
  PROBE --> REACHABLE: solicited reply/NA(S=1)
  PROBE --> [*]: MAX_UNICAST_SOLICIT retries exhausted
  STALE --> [*]: GC (LRU eviction or L3.NBR_STALE_GC idle)
```

State table (complete; RFC 4861 Appendix C semantics, applied to ARP as described in the "ARP" column):

| Current | Event | Action | Next |
|---|---|---|---|
| (none) | Packet to send | Create entry, queue packet, send multicast NS (ND) / broadcast ARP request (ARP), start RetransTimer | INCOMPLETE |
| (none) | NS with SLLAO for our address / ARP request for our address | Create entry with LL addr | STALE |
| (none) | Unsolicited NA / gratuitous ARP for unknown IP | Ignore (do not create) | (none) |
| INCOMPLETE | Packet to send | Append to pending queue (drop oldest if full, EN-L3-187) | INCOMPLETE |
| INCOMPLETE | RetransTimer, probes < MAX_MULTICAST_SOLICIT | Resend solicitation | INCOMPLETE |
| INCOMPLETE | RetransTimer, probes == MAX | Delete; drop queue; ICMP/ctl DEST_UNREACH(addr unreachable) to sources | (none) |
| INCOMPLETE | NA S=1 / ARP reply | Record LL, send queue | REACHABLE |
| INCOMPLETE | NA S=0 / NS with SLLAO / ARP request from neighbor | Record LL, send queue | STALE |
| REACHABLE | ReachableTime expiry | - | STALE |
| REACHABLE | NA S=1 O=0 different LL | - (keep LL) | STALE |
| REACHABLE | NA O=1 different LL / ARP from neighbor with different LL | Update LL | STALE (ND); STALE (ARP) |
| REACHABLE | Upper-layer confirmation (TCP forward progress) | Restart ReachableTime | REACHABLE |
| STALE | Packet to send | Send using cached LL, start DELAY_FIRST_PROBE_TIME | DELAY |
| STALE | NA S=1 same LL / ARP reply same LL | Restart ReachableTime | REACHABLE |
| DELAY | Upper-layer confirmation or NA S=1 | Restart ReachableTime | REACHABLE |
| DELAY | Timer expiry | Send unicast NS / unicast ARP request, probes=1 | PROBE |
| PROBE | RetransTimer, probes < MAX_UNICAST_SOLICIT | Resend unicast probe | PROBE |
| PROBE | RetransTimer, probes == MAX | Delete (or UNREACHABLE per RFC 7048 if enabled); if router, mark router unreachable (§9) | (none) |
| PROBE | NA S=1 / ARP reply | Record LL | REACHABLE |
| any | NS/ARP request from neighbor with different LL | Update LL | STALE |
| any | Link down (EN-L3-005) | - | STALE |

Constants (RFC 4861 §10 values; ARP uses the same values):

| Parameter | Default | Source |
|---|---|---|
| `L3.NBR_MAX_MCAST_SOLICIT` | 3 | RFC 4861 §10 |
| `L3.NBR_MAX_UCAST_SOLICIT` | 3 | RFC 4861 §10 |
| `L3.NBR_RETRANS_MS` | 1000 (overridden by RA Retrans Timer) | RFC 4861 §6.3.4, §10 |
| `L3.NBR_BASE_REACHABLE_MS` | 30000 (overridden by RA Reachable Time) | RFC 4861 §6.3.4, §10 |
| ReachableTime | uniform random in [0.5, 1.5] x BaseReachableTime, re-randomized at least every few hours and on each RA change | RFC 4861 §6.3.2 |
| `L3.NBR_DELAY_FIRST_PROBE_MS` | 5000 | RFC 4861 §10 |
| `L3.NBR_PENDING_Q_MAX` | 3 datagrams per entry | RFC 4861 §7.2.2 (SHOULD queue, bounded) |
| `L3.NBR_STALE_GC_S` | 600 | design (RFC 4861 leaves GC to implementation) |

- **EN-L3-183** [MUST] L3 MUST implement the transitions of the state table above for both ND and ARP. *Ref:* RFC 4861 §7.3.2, §7.3.3, App. C; RFC 1122 §2.3.2.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-184** [MUST] Transport MUST be able to signal forward-progress reachability confirmation for a next hop
  (IF-04 `nbr_confirm(route_hint)`), which L3 uses as an upper-layer reachability hint. *Ref:* RFC 4861 §7.3.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-185** [MUST] Solicitations for an entry MUST NOT be sent more often than once per `L3.NBR_RETRANS_MS` per
  destination. *Ref:* RFC 1122 §2.3.2.1 (ARP flood prevention, max 1/s); RFC 4861 §7.2.2. *Verify:* T (counter/IF-19 record check).
- **EN-L3-186** [MAY] RFC 7048 UNREACHABLE state with exponential-backoff retransmission MAY be implemented
  (`L3.NBR_RFC7048`, default off). *Ref:* RFC 7048 §3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-187** [MUST] The per-entry pending queue MUST be bounded (`L3.NBR_PENDING_Q_MAX`); on overflow the oldest
  queued datagram is dropped. *Ref:* RFC 1122 §2.3.2.2; RFC 4861 §7.2.2. *Verify:* T (wire-level conformance scenario for the cited clause).

### 7.3 ARP specifics

- **EN-L3-190** [MUST] L3 MUST implement ARP for Ethernet (hardware type 1, protocol 0x0800, HLEN 6, PLEN 4) and
  MUST discard ARP packets with other values. *Ref:* RFC 826; RFC 5227 §1.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-191** [MUST] ARP receive MUST follow the RFC 826 merge algorithm: if the sender IP is already in the table,
  update its MAC (subject to EN-L3-182 and the state table); if the target IP is one of our addresses on this LIF,
  create/update the sender entry and, for a request, send a unicast reply. Entries MUST NOT be created for ARP
  packets whose target is not us. *Ref:* RFC 826 "Packet Reception"; RFC 5227 §2.6. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-192** [MUST] Requests and replies whose sender MAC equals our own MAC, or whose sender IP is broadcast,
  multicast, or 0.0.0.0 (except ACD probes, §8.3), MUST NOT update the table. *Ref:* RFC 5227 §2.1.1, §2.4; RFC 1122 §3.2.1.3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-193** [MUST] Any received ARP (request or reply) whose sender IP equals one of our addresses and whose
  sender MAC is not ours is an address conflict and MUST be handled per §8.3. *Ref:* RFC 5227 §2.4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-194** [MUST] On assigning an IPv4 address, L3 MUST announce it with ANNOUNCE_NUM (2) ARP announcements
  ANNOUNCE_INTERVAL (2 s) apart. *Ref:* RFC 5227 §2.3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-195** [MUST] Multicast and broadcast IPv4 destinations MUST NOT be resolved via ARP; they map to
  01:00:5e + low 23 bits and ff:ff:ff:ff:ff:ff respectively. *Ref:* RFC 1112 §6.4; RFC 1122 §3.3.6. *Verify:* T (wire-level conformance scenario for the cited clause).

ARP receive pseudocode:

```
arp_rx(lif, p):
  if p.htype!=1 or p.ptype!=0x0800 or p.hlen!=6 or p.plen!=4: drop
  if p.sha == own_mac(lif): drop
  acd_check(lif, p)                                 // §8.3; may consume packet
  if invalid_source(p.spa): drop                    // EN-L3-192
  merged = false
  e = nbr_lookup(lif, AF4, p.spa)
  if e and not e.static: nbr_event(e, p.op==REPLY ? ARP_REPLY : ARP_FROM_NEIGH, p.sha); merged = true
  if p.tpa in own_addrs(lif):
     if not merged: nbr_create(lif, AF4, p.spa, p.sha, STALE)
     if p.op == REQUEST: send unicast ARP reply (sha=own, spa=p.tpa, tha=p.sha, tpa=p.spa)
```

### 7.4 IPv6 Neighbor Discovery specifics

- **EN-L3-220** [MUST] L3 MUST implement the host side of ND: Router Solicitation, Router Advertisement processing,
  Neighbor Solicitation/Advertisement, Redirect processing, address resolution and NUD. *Ref:* RFC 4861 §2.3, §6.3, §7, §8; RFC 8504 §5.4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-221** [MUST] Every received ND message MUST be validated per RFC 4861 (IP Hop Limit 255, ICMP code 0,
  ICMP checksum, length, option lengths > 0, message-specific checks: RA source link-local, NS target not
  multicast, NA target not multicast, NA with S=1 not to multicast destination, Redirect from link-local
  current first-hop router). Invalid messages MUST be silently discarded. *Ref:* RFC 4861 §6.1.2, §7.1.1, §7.1.2, §8.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-222** [MUST] ND messages that arrive in IPv6 fragments MUST be discarded (except Certification Path
  messages, which are not supported). *Ref:* RFC 6980 §5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-223** [MUST] NS for address resolution MUST be sent to the solicited-node multicast address of the
  target with a Source Link-Layer Address option (unless source is ::); NUD probes are unicast. *Ref:* RFC 4861 §7.2.2, §7.3.3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-224** [MUST] L3 MUST answer NS for any of its assigned (non-tentative) unicast or anycast addresses with an
  NA (S=1 when the NS source is not ::; O=1 for unicast, O=0 for anycast; R=0; TLLAO included when the NS was
  multicast). NS with source :: (DAD) is answered with an NA to ff02::1. *Ref:* RFC 4861 §7.2.4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-225** [MUST] Router Solicitations: on LIF enable/link-up, after a random delay in [0, 1 s], send up to
  MAX_RTR_SOLICITATIONS (3) RSs at RTR_SOLICITATION_INTERVAL (4 s), then SHOULD continue with RFC 7559 exponential
  backoff (MAX_RT 3600 s) until an RA is received. Source is a valid link-local, or :: without SLLAO while
  link-local is tentative. *Ref:* RFC 4861 §6.3.7; RFC 7559 §2. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-226** [MUST] RA processing MUST update: default router list (Router Lifetime; 0 removes), Cur Hop Limit,
  Reachable Time, Retrans Timer, link MTU (MTU option, accepted only if 1280 <= MTU <= link MTU from MAC), prefix
  list (PIO with L=1), SLAAC (PIO with A=1, §8.1), RDNSS/DNSSL options, Route Information Options (if
  `L3.IPV6_RIO_ENABLE`), and the M/O flags that trigger DHCPv6 (§12). *Ref:* RFC 4861 §6.3.4; RFC 4191 §3 (RIO, MAY); RFC 8106 §5.3.1; RFC 4862 §5.5.3. *Verify:* T + BLK (IF-17 monitor).
- **EN-L3-227** [MUST] Redirect messages MUST be accepted only if all RFC 4861 §8.1 checks pass; accepted redirects
  update the destination cache (not the routing table) and set the target neighbor entry to STALE if a TLLAO is
  present and differs or the entry is new. `L3.ACCEPT_REDIRECTS6` (default true) allows disabling. *Ref:* RFC 4861 §8.1, §8.3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-228** [MUST] Unknown ND options MUST be skipped silently; options with length 0 MUST cause the whole message
  to be discarded. *Ref:* RFC 4861 §4.6, §6.1, §7.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-229** [MUST] Per-LIF counts of default routers (`L3.DEFRTR_MAX`, default 4), prefixes (`L3.PREFIX_MAX`,
  default 8), RDNSS servers (`L3.RDNSS_MAX`, default 3) and RIO routes (`L3.RIO_MAX`, default 4) MUST be bounded; new
  entries beyond the bound are ignored and counted (existing entries are refreshed normally). *Ref:* RFC 6583 §6; RFC 8106 §5.3.1 (bounded list, MAX_RDNSS); RFC 4191 §3.1 (route limits). *Verify:* T (wire-level conformance scenario for the cited clause).

## 8. Address configuration

### 8.1 IPv6 SLAAC and DAD

Address states:

```mermaid
stateDiagram-v2
  [*] --> TENTATIVE: form address (link-local at LIF up, global on PIO A=1)
  TENTATIVE --> PREFERRED: DAD succeeds (no NS/NA conflict after DupAddrDetectTransmits x RetransTimer)
  TENTATIVE --> DUPLICATE: NA for address, or NS (src ::) for address from another node
  PREFERRED --> DEPRECATED: preferred lifetime expires
  DEPRECATED --> PREFERRED: PIO refresh with non-zero preferred lifetime
  DEPRECATED --> [*]: valid lifetime expires (INVALID, removed)
  PREFERRED --> [*]: valid lifetime expires
  DUPLICATE --> TENTATIVE: (RFC 7217 only) regenerate with DAD_Counter+1, up to IDGEN_RETRIES
  DUPLICATE --> [*]: give up / report to MGT
```

- **EN-L3-270** [MUST] On LIF enable, L3 MUST form a link-local address (fe80::/64 + IID per EN-L3-143) and perform
  DAD on it before use. *Ref:* RFC 4862 §5.3, §5.4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-271** [MUST] DAD MUST send `L3.DAD_TRANSMITS` (default 1) NS from :: to the solicited-node group of the
  tentative address, after joining that group, with a random delay in [0, MAX_RTR_SOLICITATION_DELAY=1 s] before
  the first NS on interface start; the address is a duplicate if an NA for it arrives, or an NS (from ::) for it
  arrives that is not a loopback of our own NS. *Ref:* RFC 4862 §5.1, §5.4.2, §5.4.3, §5.4.4. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-272** [SHOULD] L3 SHOULD include a Nonce option in DAD NS and use it to detect looped-back NS. *Ref:* RFC 7527 §4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-273** [MUST] Tentative addresses MUST NOT be used as a source (except :: for DAD/MLD) and MUST NOT
  accept packets other than NS/NA for that address. Optimistic DAD is not used (OI-L3-14). *Ref:* RFC 4862 §5.4; RFC 4429 (not adopted). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-274** [MUST] On DAD failure of a link-local address derived from EUI-64, IPv6 on that LIF MUST be disabled
  and MGT notified; with RFC 7217 IIDs, L3 MUST retry with DAD_Counter+1 up to IDGEN_RETRIES (3), then disable. *Ref:* RFC 4862 §5.4.5; RFC 7217 §6. *Verify:* T (counter/IF-19 record check).
- **EN-L3-275** [MUST] For each PIO with A=1, prefix length 64 (other lengths ignored for SLAAC on Ethernet), and
  preferred <= valid lifetime, L3 MUST form one address, apply the RFC 4862 §5.5.3(e) "two-hour rule" when
  updating the valid lifetime of an existing address, and MUST ignore PIOs for link-local prefixes. *Ref:* RFC 4862 §5.5.3; RFC 2464 §4 (/64 IID length). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-276** [MUST] Deprecated addresses MUST remain usable for existing transport connections and incoming
  traffic, but MUST NOT be chosen as source for new connections when a preferred address is available; on address
  removal NET MUST emit IF-04 `addr_event(REMOVED)` and XPT aborts connections bound to it (spec/21 §12.6). *Ref:* RFC 4862 §5.5.4; RFC 6724 §5 Rule 3. *Verify:* T (counter/IF-19 record check).
- **EN-L3-277** [MUST] Static IPv6 addresses configured via MGT MUST also undergo DAD. *Ref:* RFC 4862 §5.4. *Verify:* T (wire-level conformance scenario for the cited clause).

### 8.2 IPv4 static configuration

- **EN-L3-280** [MUST] Each LIF MUST support at least one statically configured IPv4 address/prefix and default
  gateway; `L3.IPV4_ADDR_MAX` (default 2) addresses per LIF. *Ref:* RFC 1122 §3.3.1.1, §3.3.1.6; design. *Verify:* T (wire-level conformance scenario for the cited clause).

### 8.3 IPv4 Address Conflict Detection (ACD)

| State | Event | Action | Next |
|---|---|---|---|
| IDLE | Address candidate (static or DHCPACK) | wait rand(0, PROBE_WAIT=1 s) | PROBING |
| PROBING | timer, probes < PROBE_NUM (3) | ARP probe (spa=0, tpa=cand), next in rand(PROBE_MIN=1, PROBE_MAX=2 s) | PROBING |
| PROBING | ANNOUNCE_WAIT (2 s) after last probe, no conflict | bind address, announce | ANNOUNCING |
| PROBING | ARP with spa==cand (any op), or probe with tpa==cand from other MAC | abandon (DHCP: send DHCPDECLINE) ; conflicts++ | IDLE / FAILED |
| ANNOUNCING | 2 announcements, 2 s apart | - | BOUND |
| BOUND | conflicting ARP (spa==ours, sha!=ours), no conflict within DEFEND_INTERVAL (10 s) | send one announcement (defend) | BOUND |
| BOUND | second conflict within DEFEND_INTERVAL | stop using address, notify MGT/DHCP, transport aborts | IDLE |

- **EN-L3-285** [MUST] L3 MUST perform RFC 5227 probing before using any IPv4 address (static or DHCP); `L3.ACD_ENABLE`
  default true. *Ref:* RFC 5227 §2.1; RFC 2131 §2.2, §4.4.1 (SHOULD probe). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-286** [MUST] After MAX_CONFLICTS (10) conflicts, further probe attempts MUST be rate limited to one per
  RATE_LIMIT_INTERVAL (60 s). *Ref:* RFC 5227 §2.1.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-287** [MUST] Conflict defense in BOUND state MUST follow the table (defend once per DEFEND_INTERVAL,
  `L3.ACD_POLICY` = DEFEND_ONCE (default) | ALWAYS_DEFEND (static addresses) | GIVE_UP). *Ref:* RFC 5227 §2.4. *Verify:* T (wire-level conformance scenario for the cited clause).

## 9. Routing table, destination cache, source address selection

### 9.1 Routing table (host)

Entry: { lif, family, prefix, prefix_len, gateway (or ON_LINK), metric, origin (STATIC | DHCP | RA_PIO | RA_DEFRTR |
RA_RIO | DHCP_OPT121), preference (IPv6 High/Med/Low), expiry }.

- **EN-L3-340** [MUST] L3 MUST maintain a routing table of at most `L3.ROUTE_MAX` entries (default 16) per device,
  populated from static config, DHCPv4 (Router option 3, Classless Static Route option 121), RA PIO with L=1
  (on-link prefixes), RA default routers, and optionally RA RIO. *Ref:* RFC 1122 §3.3.1; RFC 4861 §5.1, §6.3.4; RFC 3442; RFC 4191. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-341** [MUST] Next-hop determination MUST use longest-prefix match, then lowest metric, then (IPv6) router
  preference and reachability; for IPv6 default routers L3 MUST prefer routers that are not known unreachable
  and round-robin over unreachable ones. *Ref:* RFC 1122 §3.3.1.1-§3.3.1.4; RFC 4861 §5.2, §6.3.6; RFC 4191 §3.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-342** [MUST] L3 MUST implement the strong host model: a datagram is accepted only on the LIF that owns its
  destination address, and is sent only on the LIF that owns its source address. *Ref:* RFC 1122 §3.3.4.2 (strong ES model); RFC 8028 §3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-343** [MUST] When DHCPv4 option 121 is present, L3 MUST ignore option 3 (Router) and use the option 121
  routes (including its default route, if any). *Ref:* RFC 3442 p.5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-344** [MUST] IPv6 destinations matching no on-link prefix and with no default router MUST fail with
  `ST_UNREACH` (not be assumed on-link). *Ref:* RFC 4943; RFC 4861 §5.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-345** [SHOULD] When multiple IPv6 default routers advertise different prefixes, L3 SHOULD select the next
  hop whose RA advertised the prefix of the chosen source address. *Ref:* RFC 8028 §3.2. *Verify:* T (wire-level conformance scenario for the cited clause).

Next-hop pseudocode:

```
route_query(dst, src_hint):
  dc = destcache_lookup(dst, zone)
  if dc and dc.valid and (src_hint == ANY or dc.src == src_hint): return dc
  if dst is link-local or multicast: nh = dst; lif = zone_or_fail
  else:
    r = lpm(dst, constraint: src_hint==ANY or r.lif owns src_hint)       // EN-L3-342
    if not r: return ST_UNREACH
    nh = (r.gateway == ON_LINK) ? dst : r.gateway; lif = r.lif
  src = (src_hint == ANY) ? select_source(dst, lif) : src_hint            // §9.3
  if not src: return ST_NET_NO_SRC_ADDR
  dc = destcache_insert(dst, zone, nh, lif, src, pmtu = link_mtu(lif))  // may evict, EN-L3-350
  return dc
```

### 9.2 Destination cache

- **EN-L3-350** [MUST] L3 MUST maintain a destination cache (`L3.DESTCACHE_MAX`, default 2 x `N_SOCKETS`) mapping destination -> {next hop, LIF, source, PMTU, PMTU timestamp, IPv4 ID state, redirect
  flag}. Entries referenced by active connections (`refcount > 0`) MUST NOT be evicted; others are LRU-evicted. *Ref:* RFC 4861 §5.1, §5.2; RFC 1191 §5; RFC 8201 §5.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-351** [MUST] Destination-cache entries MUST be invalidated on route change, redirect, neighbor deletion
  of a router, and address removal; transport handles via `route_hint` MUST then revalidate. *Ref:* RFC 4861 §5.2, §8.3; RFC 1122 §3.3.1.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-352** [MUST] ICMPv4 Redirects (code 0, 1) MUST be accepted only from the current first-hop gateway for
  that destination and only if the new gateway is on-link; they update the destination cache. `L3.ACCEPT_REDIRECTS4`
  default true. L3 MUST NOT send Redirects. *Ref:* RFC 1122 §3.2.2.2, §3.3.1.2; RFC 1812 §5.2.7.2 (host never sends). *Verify:* T (wire-level conformance scenario for the cited clause).

### 9.3 Source address selection

- **EN-L3-360** [MUST] For IPv6 (and IPv4 where applicable via the IPv4-mapped policy rows), source selection MUST
  apply RFC 6724 §5 rules 1-8 (same address, scope, avoid deprecated, home address n/a, outgoing interface, matching
  label, prefer temporary per `L3.IPV6_TEMPADDR`, longest matching prefix). *Ref:* RFC 6724 §5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-361** [MUST] Destination ordering (RFC 6724 §6) MUST be applied by NET to every IF-05 `resolve` result
  (including literal addresses), using the default policy table of RFC 6724 §2.1, configurable via MGT. *Ref:* RFC 6724 §2.1, §6; RFC 8305 §4. *Verify:* T (wire-level conformance scenario for the cited clause).

## 10. ICMPv4, ICMPv6 and Path MTU Discovery

### 10.1 ICMPv4

- **EN-L3-300** [MUST] L3 MUST implement ICMPv4 Echo Reply in response to Echo Request addressed to its unicast
  address, returning the identical data and identifier/sequence. `L3.ICMP_ECHO_ENABLE` default true. *Ref:* RFC 792; RFC 1122 §3.2.2.6. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-301** [SHOULD] Echo Requests sent to broadcast or multicast addresses SHOULD be silently discarded
  (`L3.ICMP_ECHO_BCAST` default false). *Ref:* RFC 1122 §3.2.2.6 (MAY ignore); RFC 2644 (smurf). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-302** [MUST] L3 MUST generate Destination Unreachable codes 2 (protocol) and 3 (port, on behalf of UDP via
  transport request), and Time Exceeded code 1 (reassembly). It MUST NOT generate Source Quench, Redirect, Router
  Advertisement or deprecated types (Information/Address Mask). *Ref:* RFC 1122 §3.2.2.1, §3.2.2.4; RFC 6633 §3 (Source Quench deprecated); RFC 6918. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-303** [MUST] L3 MUST NOT send an ICMP error in response to: an ICMP error, a datagram to a broadcast or
  multicast address (except Parameter Problem/PTB rules for IPv6, §10.2), a link-layer broadcast, a non-initial
  fragment, or a datagram whose source does not identify a single host. *Ref:* RFC 1122 §3.2.2; RFC 1812 §4.3.2.7. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-304** [MUST] ICMPv4 errors MUST include the IP header and at least the first 8 bytes of the offending
  datagram, and SHOULD include as much as fits in 576 bytes total. *Ref:* RFC 792; RFC 1812 §4.3.2.3; RFC 1122 §3.2.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-305** [MUST] ICMP error generation (v4 and v6) MUST be rate-limited by a token bucket
  (`L3.ICMP_ERR_RATE`, default 100/s burst 10, per device; and per-destination `L3.ICMP_ERR_RATE_DST` default 10/s). *Ref:* RFC 1812 §4.3.2.8; RFC 4443 §2.4(f). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-306** [MUST] Received ICMPv4 errors (Dest Unreachable, Time Exceeded, Parameter Problem) MUST be matched to
  the transport flow using the quoted header and passed to transport via IF-04 `icmp_ind`; unknown types MUST be
  silently discarded. Received Source Quench MUST be ignored. *Ref:* RFC 1122 §3.2.2, §3.2.2.3, §4.2.3.9; RFC 6633 §3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-307** [MAY] RFC 4884 extended ICMP (multi-part) MAY be parsed (`L3.ICMP_RFC4884`, default off). *Ref:* RFC 4884 §5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-308** [MUST] Matching of a received ICMP error to a flow (EN-L3-306, EN-L3-009) MUST use only the quoted original datagram, never RFC 4884 extension objects. *Ref:* RFC 4884 §5. *Verify:* T: ICMP errors with and without extensions map to the same flow.

### 10.2 ICMPv6

- **EN-L3-310** [MUST] L3 MUST implement all ICMPv6 error and informational messages required of hosts: Destination
  Unreachable (receive codes 0-6; generate code 4 port unreachable on XPT request), Packet Too Big (receive),
  Time Exceeded code 1 (generate), Parameter Problem codes 0-3 (generate/receive), Echo Request/Reply. *Ref:* RFC 4443 §3, §4; RFC 8504 §5.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-311** [MUST] L3 MUST NOT generate ICMPv6 errors in response to: ICMPv6 errors or redirects, packets to
  multicast destinations (except PTB, and Parameter Problem code 2 for unrecognized option with high bits 10), link-layer
  multicast/broadcast (same exceptions), or packets whose source is unspecified, multicast or anycast. *Ref:* RFC 4443 §2.4(e). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-312** [MUST] ICMPv6 errors MUST include as much of the invoking packet as fits without the error exceeding
  1280 bytes. *Ref:* RFC 4443 §2.4(c). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-313** [MUST] Unknown ICMPv6 error types MUST be passed to transport as a generic error; unknown
  informational types MUST be silently discarded. *Ref:* RFC 4443 §2.4(a),(b). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-314** [MUST] Echo Requests to a unicast address MUST be answered (`L3.ICMP6_ECHO_ENABLE` default true);
  to a multicast address, answered only if `L3.ICMP6_ECHO_MCAST` (default false). *Ref:* RFC 4443 §4.2; RFC 8504 §5.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-315** [MUST] The ICMPv6 checksum including the pseudo-header MUST be verified on receive and computed on
  transmit. *Ref:* RFC 4443 §2.3; RFC 8200 §8.1. *Verify:* T (wire-level conformance scenario for the cited clause).

### 10.3 Path MTU discovery (L3 part)

The PMTU estimate lives in the destination cache; transport consumes it (MSS clamp, PLPMTUD, spec/21 §9).

- **EN-L3-320** [MUST] L3 MUST implement classical PMTUD for IPv4 and IPv6: on a valid Packet Too Big / Frag Needed
  (code 4) message, the destination-cache PMTU MUST be reduced to the reported MTU (never increased by an ICMP),
  floored at `L3.PMTU_MIN4` = 576 (IPv4; approved deviation from RFC 1191's 68-byte minimum, EN-L3-322) and
  `L3.PMTU_MIN6` = 1280 (IPv6, RFC 8200). *Ref:* RFC 1191 §3, §6.1; RFC 8201 §4, §5; RFC 8200 §5. *Verify:* T: a PTB reporting 200 sets IPv4 PMTU to 576 and IPv6 PMTU to 1280; a PTB reporting 1400 reduces a 1500 PMTU to 1400.
- **EN-L3-321** [MUST] An ICMPv4 Frag Needed with Next-Hop MTU = 0 MUST be handled using the RFC 1191 plateau table
  (next lower plateau below the quoted Total Length). *Ref:* RFC 1191 §5, §7. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-322** [MUST] PTB messages MUST be validated before use: quoted source is ours, quoted flow matches an
  existing transport flow (transport validates TCP sequence numbers, spec/21), and reported MTU < current PMTU.
  PMTU MUST NOT be reduced below `L3.PMTU_MIN4`; a smaller report sets PMTU to `L3.PMTU_MIN4` and clears DF for that
  destination only if transport permits (UDP), otherwise relies on PLPMTUD. *Ref:* RFC 5927 §7; RFC 8201 §5.2, §6; RFC 1191 §6.1 (68-byte min). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-323** [MUST] A reduced PMTU MUST be aged: L3 MUST attempt an increase (reset to link MTU) no sooner than
  `L3.PMTU_AGE_S` (default 600 s) after the last reduction. *Ref:* RFC 1191 §6.3; RFC 8201 §4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-324** [MUST] PMTU changes MUST be signaled to transport for all flows using the destination
  (IF-04 `icmp_ind(PKT_TOO_BIG)`). *Ref:* RFC 1191 §6.2; RFC 8201 §5.2. *Verify:* T (wire-level conformance scenario for the cited clause).

### 10.4 Error delivery to transport

- **EN-L3-330** [MUST] L3 MUST map ICMP errors to `IcmpInd.kind` and set `IcmpInd.hard`: Dest Unreachable
  net/host/proto/port (v4 codes 0,1,2,3; v6 codes 0,3,4) and Time Exceeded are soft for established TCP (spec/21),
  Parameter Problem and admin-prohibited are reported with their codes for transport policy. *Ref:* RFC 1122 §3.2.2.1, §4.2.3.9; RFC 5461 §4; RFC 4443 §3.1. *Verify:* T (wire-level conformance scenario for the cited clause).

## 11. DHCPv4 client

### 11.1 State machine

```mermaid
stateDiagram-v2
  [*] --> INIT: no lease
  [*] --> INIT_REBOOT: stored lease (link up / reboot)
  INIT --> SELECTING: send DHCPDISCOVER after rand(1..10 s) (first only)
  SELECTING --> REQUESTING: collect DHCPOFFER(s), choose, send DHCPREQUEST (server-id, requested-ip)
  REQUESTING --> CHECKING: DHCPACK
  REQUESTING --> INIT: DHCPNAK / retries exhausted
  CHECKING --> BOUND: ACD (§8.3) no conflict
  CHECKING --> INIT: conflict / send DHCPDECLINE, wait 10 s
  INIT_REBOOT --> REBOOTING: send DHCPREQUEST (requested-ip, no server-id)
  REBOOTING --> CHECKING: DHCPACK
  REBOOTING --> INIT: DHCPNAK or no reply
  BOUND --> RENEWING: T1 expires / unicast DHCPREQUEST to server
  RENEWING --> BOUND: DHCPACK
  RENEWING --> REBINDING: T2 expires / broadcast DHCPREQUEST
  REBINDING --> BOUND: DHCPACK
  RENEWING --> INIT: DHCPNAK / stop using address
  REBINDING --> INIT: DHCPNAK or lease expires / stop using address
  BOUND --> [*]: admin release / send DHCPRELEASE
```

State table:

| State | Event | Action | Next |
|---|---|---|---|
| INIT | start | new xid (RNG); delay rand(1,10) s on first boot; broadcast DISCOVER | SELECTING |
| SELECTING | OFFER (xid, chaddr match) | record; after first offer + `L3.DHCP4_OFFER_WAIT_MS` (default 0: take first) choose | REQUESTING |
| SELECTING | retrans timer | rebroadcast DISCOVER, backoff | SELECTING |
| REQUESTING | ACK | validate (§11.2), start ACD | CHECKING |
| REQUESTING | NAK | discard offer | INIT |
| REQUESTING | retrans exhausted (`L3.DHCP4_REQ_RETRIES` = 4) | - | INIT |
| CHECKING | ACD conflict | DECLINE, wait 10 s | INIT |
| CHECKING | ACD ok | configure address, routes, DNS, MTU; set T1/T2/lease timers; persist lease (if NVM, OI-L3-08) | BOUND |
| BOUND | T1 | unicast REQUEST (ciaddr set) | RENEWING |
| RENEWING | ACK | update lease | BOUND |
| RENEWING | T2 | broadcast REQUEST | REBINDING |
| REBINDING | lease expiry | remove address (IF-04 addr_event REMOVED, IF-06 addr_change lease_lost) | INIT |
| RENEWING/REBINDING | NAK | remove address | INIT |
| any bound-like | link up after down | REQUEST w/o server-id (INIT-REBOOT) | REBOOTING |
| BOUND | admin release | unicast RELEASE | (idle) |

- **EN-L3-380** [MUST] The DHCPv4 client MUST implement the RFC 2131 client state machine as above, including
  INIT-REBOOT for a remembered lease. *Ref:* RFC 2131 §4.4, Fig. 5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-381** [MUST] Retransmission MUST use an initial timeout of 4 s doubling up to 64 s, each randomized by
  +/-1 s; in RENEWING/REBINDING, retransmit at half the remaining time to T2/lease expiry, minimum 60 s. *Ref:* RFC 2131 §4.1, §4.4.5. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-382** [MUST] `xid` MUST be generated from the SEC RNG per transaction; responses with mismatched xid or
  chaddr MUST be discarded. *Ref:* RFC 2131 §4.1, §4.4.1; RFC 5452-style spoof resistance (design). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-383** [MUST] T1 defaults to 0.5 x lease and T2 to 0.875 x lease when options 58/59 are absent; if
  T1 >= T2 or T2 >= lease, the defaults MUST be used. *Ref:* RFC 2131 §4.4.5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-384** [MUST] The client MUST send a Client Identifier (option 61) of type 255 (IAID + DUID) using the same
  DUID as DHCPv6, and MUST accept replies echoing it. *Ref:* RFC 4361 §6.1; RFC 6842 §3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-385** [MUST] The Parameter Request List (option 55) MUST include 1, 3, 6, 15, 26, 28, 51, 54, 58, 59, 119,
  121; and 108 when IPv6 is enabled and `L3.DHCP4_V6ONLY` is true. *Ref:* RFC 2132 §3.3, §3.5, §3.8, §3.17, §5.1, §5.3, §9.3, §9.11, §9.12; RFC 3397 (opt 119); RFC 3442 (opt 121); RFC 8925 (opt 108). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-386** [MUST] The broadcast flag MUST be 0 (the device can receive unicast IP before configuration); the
  device MUST accept unicast DHCPOFFER/ACK to its chaddr with yiaddr as destination before the address is bound. *Ref:* RFC 2131 §4.1, §3.1 item 3; RFC 1542 §3.1.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-387** [MUST] MTU option 26 MUST be applied as the LIF IPv4 MTU only if 576 <= value <= MAC link MTU. *Ref:* RFC 2132 §5.1 (min 68); RFC 1122 §3.3.3 (576); design (floor). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-388** [MAY] The anonymity profile MAY be enabled (`L3.DHCP_ANON`, default off). *Ref:* RFC 7844 §3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-389** [MUST] DHCPv4 MUST run over a reserved internal UDP endpoint on port 68 (EN-L3-503) and MUST
  validate that responses come from port 67. *Ref:* RFC 2131 §4.1. *Verify:* T (wire-level conformance scenario for the cited clause).

### 11.2 Lease validation

- **EN-L3-390** [MUST] An ACK MUST be rejected (treated as NAK-less failure, DECLINE not sent) if yiaddr is 0.0.0.0,
  broadcast, multicast, loopback, or the subnet mask is non-contiguous, or the lease time option is absent. *Ref:* RFC 2131 §4.3.1 (server MUST include lease time); RFC 1122 §3.3.1.1 / §3.2.1.3; design. *Verify:* T (wire-level conformance scenario for the cited clause).

## 12. DHCPv6 client (`FEAT_DHCP6`)

The DHCPv6 client is SHOULD at product level and is on in the default v1 build (`FEAT_DHCP6`, EN-ARCH-026). The
requirements of this section (EN-L3-420..425) apply in full when the tag is on; when it is off, EN-L3-426 applies
and SLAAC remains the IPv6 address method.

DHCPv6 runs when RA M flag = 1 (stateful: IA_NA + other config) or O flag = 1 (stateless: Information-request),
or by configuration `L3.DHCP6_MODE` = AUTO (follow RA flags, default) | STATEFUL | STATELESS | OFF. IA_PD (prefix
delegation) is not applicable to a host and is not supported.

| State | Event | Action | Next |
|---|---|---|---|
| IDLE | M=1 seen | delay rand(0, SOL_MAX_DELAY=1 s), Solicit (Rapid Commit if `L3.DHCP6_RAPID`) | SOLICIT |
| SOLICIT | Advertise(pref 255) or SOL_TIMEOUT window ends with Advertise | choose highest preference | REQUEST |
| SOLICIT | Reply with Rapid Commit | bind | BOUND |
| SOLICIT | retrans (IRT 1 s, MRT SOL_MAX_RT 3600 s, honour SOL_MAX_RT option) | resend | SOLICIT |
| REQUEST | Reply with IA_NA addresses | DAD each address (§8.1) | BOUND |
| REQUEST | Reply NoAddrsAvail / REQ_MAX_RC (10) exceeded | - | SOLICIT |
| BOUND | T1 | Renew (IRT 10 s, MRT 600 s) | RENEW |
| RENEW | Reply | update lifetimes | BOUND |
| RENEW | T2 | Rebind (IRT 10 s, MRT 600 s) | REBIND |
| REBIND | valid lifetimes all expire | remove addresses | SOLICIT |
| BOUND | link up after down | Confirm (IRT 1 s, MRT 4 s, MRD 10 s) | CONFIRM |
| CONFIRM | Reply Success / no Reply after MRD | - | BOUND |
| CONFIRM | Reply NotOnLink | remove addresses | SOLICIT |
| BOUND | DAD failure on assigned address | Decline (IRT 1 s, MRC 4) | SOLICIT |
| IDLE | O=1 (and M=0) seen | Information-request (IRT 1 s, MRT 3600 s) | INFO |
| INFO | Reply | apply DNS etc.; refresh after Information Refresh Time (default 86400 s, min 600 s) | INFO (wait) |
| BOUND | admin release | Release (IRT 1 s, MRC 4) | IDLE |

- **EN-L3-420** [MUST] [FEAT_DHCP6] The DHCPv6 client MUST implement Solicit/Advertise/Request/Reply, Renew, Rebind, Confirm,
  Release, Decline and Information-request exchanges as tabled, with the RFC 8415 retransmission algorithm
  (RT = 2*RTprev + RAND*RTprev, RAND in [-0.1, +0.1], bounded by MRT/MRC/MRD). *Ref:* RFC 8415 §15, §18.2, §7.6. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-421** [MUST] [FEAT_DHCP6] Messages MUST be sent from the link-local address to ff02::1:2 UDP port 547, listening on 546;
  transaction IDs MUST be random per transaction (SEC RNG). *Ref:* RFC 8415 §7.1, §7.2, §8, §16.1. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-422** [MUST] [FEAT_DHCP6] The client MUST use a DUID stable across reboots: DUID-LL from the factory MAC by default
  (`L3.DUID_TYPE` = LL | UUID | EN), shared with DHCPv4 (EN-L3-384). *Ref:* RFC 8415 §11.4, §11.5; RFC 4361 §6.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-423** [MUST] [FEAT_DHCP6] The client MUST request (Option Request Option) DNS Recursive Name Server (23), Domain Search
  List (24), SOL_MAX_RT (82), INF_MAX_RT (83) and Information Refresh Time (32, stateless only). *Ref:* RFC 8415 §21.7, §21.23, §21.24, §21.25; RFC 3646 §3, §4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-424** [MUST] [FEAT_DHCP6] Addresses from IA_NA MUST be subject to DAD and installed as /128 (on-link determination from
  RA PIO only). *Ref:* RFC 8415 §18.2.10.1; RFC 5942 §4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-425** [MUST] [FEAT_DHCP6] Reconfigure messages MUST be ignored unless Reconfigure Key authentication is supported;
  baseline does not support it (OI-L3-15). *Ref:* RFC 8415 §18.2.11, §20.4. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-426** [MUST] When `FEAT_DHCP6` is off, NET MUST NOT send or process DHCPv6 messages, IF-06 `dhcp_ctl` with a
  v6 mode other than OFF MUST fail with `ST_UNSUPP`, and IPv6 address configuration MUST be by SLAAC (or static
  configuration) only. *Ref:* ARCH 00 EN-ARCH-026; RFC 4862. *Verify:* T: a `FEAT_DHCP6`-off build, faced with an RA M or O flag, sends no DHCP message on UDP/546-547 and still configures a SLAAC address.

## 13. DNS stub resolver

### 13.1 Function

The resolver serves IF-05 `resolve` requests from SCE (getaddrinfo-style) and NET-internal clients. It is a
non-recursive stub (RD=1) using configured recursive servers. It does not validate DNSSEC.

Server list sources (merged, precedence high to low): static MGT config, DHCPv6 option 23, RA RDNSS, DHCPv4 option 6;
at most `L3.DNS_SERVERS_MAX` (default 4).

### 13.2 Query state per request

| State | Event | Action | Next |
|---|---|---|---|
| NEW | IF-05 resolve | validate name; special names (EN-L3-457); cache lookup | DONE (hit) / QUERYING |
| QUERYING | (start) | for each qtype (A and/or AAAA, in parallel), for each name candidate (search list), send UDP query to server[i] | QUERYING |
| QUERYING | valid UDP response, TC=0 | cache; follow CNAME (<= 8) | DONE / next candidate |
| QUERYING | valid UDP response, TC=1 | retry same question over TCP to same server | QUERYING_TCP |
| QUERYING | timeout (`L3.DNS_TIMEOUT_MS`=2000) | next server; after all servers, repeat up to `L3.DNS_ATTEMPTS`=2 | QUERYING / DONE(TIMEOUT) |
| QUERYING | SERVFAIL/REFUSED/FORMERR | next server (FORMERR with EDNS: retry once without EDNS) | QUERYING |
| QUERYING | NXDOMAIN | negative cache; next search-list candidate or DONE(NXDOMAIN) | QUERYING / DONE |
| QUERYING_TCP | response / error | as UDP | DONE / QUERYING |
| any | IF-05 cancel or overall `timeout_ms` | release sockets | DONE(cancelled/TIMEOUT) |

Response acceptance pseudocode:

```
dns_accept(q, pkt, from):
  if from.addr != q.server or from.port != 53 or to.port != q.src_port: drop     // RFC 5452 §9.1
  h = parse_header(pkt); if h.id != q.id or h.QR != 1 or h.opcode != 0: drop
  if question(pkt) != (q.name (case-insensitive), q.qtype, IN): drop
  parse answers with compression-pointer loop guard (pointer must point strictly backward, <= 32 hops)
  ignore records outside answer section's CNAME chain for q.name (bailiwick: stub accepts only answer chain)
  return rcode, answers, min(ttl over chain, L3.DNS_TTL_MAX)
```

- **EN-L3-450** [MUST] The resolver MUST construct standard queries (opcode 0, RD=1, one question, class IN) for A
  and AAAA, and parse responses including name compression. *Ref:* RFC 1035 §4.1, §4.1.4; RFC 1034 §5.3.1; RFC 3596 §2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-451** [MUST] Each query MUST use a random 16-bit ID and a random UDP source port (allocated via the
  XPT ephemeral-port allocator over IF-07, spec/21 EN-TCP-080), both from the SEC RNG. *Ref:* RFC 5452 §9.2, §10; RFC 6056 §3. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-452** [MUST] Responses MUST be accepted only if source address and port, destination port, ID and question
  section all match (case-insensitive name). *Ref:* RFC 5452 §4.1, §9.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-453** [MUST] Truncated (TC=1) responses MUST be retried over TCP; TCP queries use a 2-byte length prefix. *Ref:* RFC 7766 §5, §6.2; RFC 1035 §4.2.2; RFC 1123 §6.1.3.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-454** [SHOULD] Queries SHOULD carry an EDNS(0) OPT record advertising a UDP payload size of
  `L3.DNS_EDNS_UDP` (default 1232) with DO=0; on FORMERR/NOTIMP the query is retried once without OPT. *Ref:* RFC 6891 §6.2.5, §7; RFC 9715 §3. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-455** [MUST] Name validation: total length <= 253 characters in text form (255 octets wire), each label
  1-63 octets; names failing validation return BADNAME without network traffic. *Ref:* RFC 1035 §2.3.4; RFC 1123 §2.1; RFC 2181 §11. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-456** [MUST] The resolver MUST cache positive answers for min(TTL, `L3.DNS_TTL_MAX` default 86400 s) and
  negative answers (NXDOMAIN, NODATA) for min(SOA MINIMUM, SOA TTL, `L3.DNS_NEG_TTL_MAX` default 300 s) in a cache
  of `L3.DNS_CACHE_MAX` entries (default 32, LRU). TTL 0 answers MUST NOT be cached. *Ref:* RFC 1035 §7.4; RFC 2181 §8; RFC 2308 §3, §5. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-457** [MUST] "localhost" and names under ".localhost." MUST resolve to 127.0.0.1 / ::1 without network
  queries; ".invalid." MUST return NXDOMAIN locally. *Ref:* RFC 6761 §6.3, §6.4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-458** [MUST] For ANY_ADDR requests, A and AAAA queries MUST be issued in parallel and answered together
  (or after `L3.DNS_RESOLUTION_DELAY_MS` default 50 ms if AAAA arrives first and A is pending), with addresses ordered
  per EN-L3-361. Connection racing itself is an SCE/API function. *Ref:* RFC 8305 §3, §4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-459** [SHOULD] Search list (from DHCPv4 option 119, DHCPv6 option 24, RA DNSSL, or MGT) SHOULD be applied to
  names with fewer than `L3.DNS_NDOTS` (default 1) dots, and never to names ending in '.'. *Ref:* RFC 1535 §4 (search-list hazards); RFC 3397; RFC 8106 §5.2; design. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-460** [MUST] The AD bit in responses MUST NOT be reported to applications as validation (not validating). *Ref:* RFC 4035 §4.9.3; RFC 6840 §5.7. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-461** [MUST] Concurrent outstanding resolver requests MUST be bounded by `L3.DNS_INFLIGHT_MAX` (default 4);
  excess requests are queued up to `L3.DNS_QUEUE_MAX` (default 8) and beyond that fail with `ST_BUSY` (IF-05). *Ref:* design; RFC 5452 §9.3 (limit duplicate outstanding queries). *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-462** [SHOULD] Identical outstanding questions SHOULD be coalesced into one network query. *Ref:* RFC 5452 §9.3. *Verify:* T (wire-level conformance scenario for the cited clause).

## 14. Resource limits and exhaustion behavior

Defaults derive from the ARCH build parameters (`N_SOCKETS` default 8, range 4-1024; `N_INT_CONN` derived, 8 in v1) and the ARCH 00 v0.9 §7.6
pool quotas (REASM 32 KiB, CTRL 64 KiB at the default build). Every parameter is readable via IF-18; "build" parameters size tables,
"runtime" ones may be lowered at runtime through IF-06/IF-18.

| Parameter | Default | Kind | Exhaustion behavior | Req |
|---|---|---|---|---|
| `L3.LIF_MAX` | 1 (option: 4 for VLANs) | build | config rejected | EN-L3-003 |
| `L3.NBR_MAX` | `N_SOCKETS` | build | evict per EN-L3-181, else ST_NO_BUF | EN-L3-180 |
| `L3.NBR_PENDING_Q_MAX` | 3 per entry | runtime | drop oldest | EN-L3-187 |
| `L3.ROUTE_MAX` | 16 | build | new route ignored, counted, MGT event | EN-L3-340 |
| `L3.DESTCACHE_MAX` | 2 x `N_SOCKETS` | build | LRU evict unreferenced; else IF-04 route_query ST_NO_BUF | EN-L3-350 |
| `L3.DEFRTR_MAX` / `PREFIX_MAX` / `RDNSS_MAX` / `RIO_MAX` | 4 / 8 / 3 / 4 per LIF | build | ignore new | EN-L3-229 |
| `L3.IPV4_ADDR_MAX` / `L3.IPV6_ADDR_MAX` | 2 / 8 per LIF (LL + 7) | build | ignore new PIO/IA_NA addr, counted | EN-L3-280, EN-L3-275 |
| `L3.MCAST_GROUPS_MAX` | 16 per LIF (incl. solicited-node) | build | IF-07 udp_join fails ST_LIMIT | EN-L3-004 |
| `L3.REASM_CTX_MAX` | 8 | build | evict oldest | EN-L3-106 |
| `L3.REASM_BYTES_MAX` | 32 KiB (= ARCH REASM pool; range 8-256 KiB) | build | evict oldest | EN-L3-106 |
| `L3.REASM_MAX` | 4096 (`FEAT_JUMBO`: 9216) | runtime | drop datagram | EN-L3-100 |
| `L3.DNS_CACHE_MAX` | 32 | build | LRU | EN-L3-456 |
| `L3.DNS_INFLIGHT_MAX` / `DNS_QUEUE_MAX` | 4 / 8 | build | queue / ST_BUSY | EN-L3-461 |
| Internal connections | `N_INT_CONN` = 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2 (= 8 in v1; EN-ARCH-022) | build | reserved from CTRL; never exhausted by host; if DNS TCP busy, TC answer returned as `ST_PROTO` | EN-L3-503 |
| `L3.TMR_MAX` | 16 + 4 x `L3.LIF_MAX` (= 20 at default) | build | cannot exhaust by construction | EN-L3-027 |
| `L3.IPV4_MDL_S` | 120 s | runtime | - | EN-L3-062 |

- **EN-L3-500** [MUST] Every NET table and queue MUST be bounded by a parameter in §14, and NET MUST NOT allocate memory
  beyond those bounds in response to received traffic. *Ref:* RFC 6583 §6; RFC 4861 §11.1; ARCH D-04. *Verify:* A (design analysis) + T (stress each table at its bound with ST-03-style floods; pool occupancy via IF-18 never exceeds the bound).
- **EN-L3-501** [MUST] Each exhaustion or drop event MUST increment its drop-reason counter (§16.1) and MUST raise an IF-19
  `evt` record (severity WARN, `if_id` of the affected interface, `code` from §16.2) within 100 ms of the event,
  coalesced to at most one record per code per second. *Ref:* ARCH 00 EN-ARCH-008, EN-ARCH-018; IFC 01 IF-19. *Verify:* T: trigger each exhaustion, check counter increment and IF-19 record (code, latency <= 100 ms, coalescing).
- **EN-L3-502** [MUST] Receive-path buffer shortage in NET MUST result in drop-and-count of the incoming datagram
  (drop reason `NOBUF`), never in de-asserting IF-03 `rx` ready for longer than one frame time. *Ref:* ARCH 00 §7.4; RFC 1122 §1.2.2. *Verify:* T: exhaust REASM/CTRL pools under line-rate load; MAC RX drop counter stays 0 for NET-attributable stalls, NET `NOBUF` counter increments.
- **EN-L3-503** [MUST] NET-internal clients (DHCPv4, DHCPv6 when `FEAT_DHCP6` is on, DNS, and SNTP when `FEAT_SNTP` is
  on) MUST use IF-07 connections from the internal set of `N_INT_CONN` = 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2
  (8 in v1: DHCPv4 and DHCPv6 per LIF, `L3.DNS_INFLIGHT_MAX` DNS-over-UDP, one DNS-over-TCP, one spare) whose buffers
  come from the PBM CTRL pool; they are not counted in `N_SOCKETS`, and host socket exhaustion MUST NOT prevent DHCP
  renewal or DNS resolution. The retired name `TCP.INTERNAL_MAX` MUST NOT be used. *Ref:* ARCH 00 EN-ARCH-022, §7.5, §7.2 (CTRL pool). *Verify:* T: open `N_SOCKETS` host sockets, then force a DHCP renew and a DNS query; both succeed.

## 15. Security considerations

- **EN-L3-530** [MUST] All random values used by NET (IPv4 ID start values, IPv6 fragment IDs, flow-label key, RFC 7217
  secret, DHCP xid/DUID-UUID, DNS ID and port seed, ND/ACD jitter) MUST be obtained from IF-12 `rng`. *Ref:* RFC 4086 §1; RFC 7739 §5; RFC 5452 §10; IFC 01 IF-12. *Verify:* I (design inspection) + BLK (IF-12 monitor: `rng get` call counts match NET usage) + T (statistical unpredictability tests of DNS IDs/ports, DHCP xids and IPv6 fragment IDs on the wire, incl. across reboots); not directly wire-observable.
- **EN-L3-531** [MUST] L3 MUST NOT create neighbor entries from unsolicited NA or gratuitous ARP for unknown
  addresses (limits cache poisoning/exhaustion). *Ref:* RFC 4861 §7.2.5; RFC 826; RFC 6583 §6. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-532** [MUST] ND messages MUST be accepted only with Hop Limit 255 (off-link spoofing defense). *Ref:* RFC 4861 §6.1, §7.1; RFC 3756 §4. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-533** [MUST] All received TLVs (IPv4 options, IPv6 extension headers/options, ND options, DHCP options,
  DNS records) MUST be bounds-checked against the containing length before use; a malformed element causes discard
  of the message (or, for DHCP, of the option if the option is self-contained). *Ref:* RFC 6274 §3; RFC 8200 §4; RFC 2131 §4.1; RFC 1035 §4.1. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-534** [MUST] Martian and spoofed-source filtering per EN-L3-055 and EN-L3-130 MUST apply before any state
  change. *Ref:* RFC 1122 §3.2.1.3; RFC 6890. *Verify:* T (wire-level conformance scenario for the cited clause).
- **EN-L3-535** [SHOULD] Neighbor-entry creation for INCOMPLETE state SHOULD be rate-limited
  (`L3.NBR_NEW_RATE`, default 50/s) to mitigate off-link scanning of large IPv6 subnets. *Ref:* RFC 6583 §6.2. *Verify:* T (wire-level conformance scenario for the cited clause).
- Residual risks (no requirement; for SEC threat model): ARP/ND spoofing on-link (no SEND/RFC 3971 support),
  rogue DHCP/RA servers, DNS spoofing by on-path attackers (DNSSEC validation and DNS-over-TLS are out of v1 and reserved for future work, OI-L3-06), and ICMP
  attacks against transport (mitigated in spec/21 via RFC 5927 checks). These are reported to the Security Engineer
  via OI-L3-07.

## 16. Counters, drop reasons, events and test support

### 16.1 Counters and drop-reason codes

- **EN-L3-560** [MUST] NET MUST maintain per-LIF, per-family 64-bit, non-wrapping-in-practice (saturating), clear-on-write
  counters readable through IF-18, modelled on IP-MIB ipSystemStats: InReceives, InHdrErrors, InAddrErrors,
  InUnknownProtos, InTruncatedPkts, InDiscards, InDelivers, OutRequests, OutNoRoutes, OutDiscards, OutFragReqds,
  OutFragCreates, ReasmReqds, ReasmOKs, ReasmFails; ICMP in/out per type; neighbor-resolution failures; DAD/ACD
  conflicts; DHCP state transitions; DNS queries/timeouts/cache hits; and one counter per drop reason below. CSR
  encoding is owned by REG/MGT. *Ref:* RFC 4293 §5; ARCH 00 EN-ARCH-018; IFC 01 EN-IFC-023. *Verify:* T: each drop reason is provoked by a VER fuzz/negative case and its counter increments by exactly the number of dropped datagrams.
- **EN-L3-562** [MUST] Every datagram/frame dropped by NET MUST be attributed to exactly one drop-reason code from the
  table below (values are NET-local; the device-wide enumeration is OI-L3-05), counted, and emitted on IF-20 trace
  when tracing is enabled. *Ref:* ARCH 00 §7.4, EN-ARCH-018; VER DFT-08 (OI-VER-05). *Verify:* T (fuzz triage: every injected malformed packet maps to its expected code).

| Code | Name | Where |
|---|---|---|
| 0x01 | `HDR_INVALID` | IPv4/IPv6 header validation (EN-L3-050, EN-L3-130) |
| 0x02 | `CSUM_BAD` | IPv4 header checksum / ICMP checksum |
| 0x03 | `ADDR_NOT_OURS` | destination not ours (EN-L3-051) |
| 0x04 | `SRC_MARTIAN` | martian/spoofed source (EN-L3-055) |
| 0x05 | `PROTO_UNKNOWN` | unsupported protocol / next header (EN-L3-052, EN-L3-134) |
| 0x06 | `OPT_MALFORMED` | IPv4 option / IPv6 extension header error (EN-L3-070, EN-L3-131..135) |
| 0x07 | `SRCROUTE` | source-routed datagram (EN-L3-072) |
| 0x08 | `FRAG_OVERLAP` | overlapping fragment (EN-L3-102) |
| 0x09 | `FRAG_INVALID` | tiny/misaligned/oversize fragment, incomplete header chain (EN-L3-103, 107, 108) |
| 0x0A | `REASM_TIMEOUT` | reassembly timeout (EN-L3-105) |
| 0x0B | `REASM_EVICT` | reassembly context evicted (EN-L3-106) |
| 0x0C | `REASM_TOO_BIG` | exceeds `L3.REASM_MAX` (EN-L3-100) |
| 0x0D | `ND_INVALID` | ND/ARP validation failure, fragmented ND (EN-L3-190..192, 221, 222) |
| 0x0E | `HOLDQ_OVERFLOW` | neighbor hold-queue overflow (EN-L3-187) |
| 0x0F | `NEIGH_FAILED` | resolution failed, held datagrams freed (EN-L3-007) |
| 0x10 | `NO_ROUTE` | no route / no source address on TX |
| 0x11 | `ICMP_RATELIMIT` | ICMP error suppressed by rate limit (EN-L3-305) |
| 0x12 | `ICMP_NO_FLOW` | ICMP error quoting no known flow (EN-L3-009) |
| 0x13 | `NOBUF` | buffer pool exhausted (EN-L3-502) |
| 0x14 | `TABLE_FULL` | neighbor/route/destination/prefix table full (EN-L3-181, 229, 340, 350) |
| 0x15 | `EH_LIMIT` | extension-header chain limits (EN-L3-135) |
| 0x16 | `DHCP_DNS_INVALID` | DHCP/DNS response failing validation (EN-L3-382, 390, 452) |

### 16.2 IF-19 event codes (proposed; code space owned by MGT, OI-L3-05)

| Code | Severity | Event |
|---|---|---|
| 0x2001 | WARN | Table/pool exhaustion (`evt.ctx` = drop-reason code) |
| 0x2002 | INFO | Address state change (tentative/preferred/deprecated/removed) |
| 0x2003 | WARN | DAD failure (IPv6) |
| 0x2004 | WARN | ACD conflict / address abandoned (IPv4) |
| 0x2005 | INFO | DHCPv4/DHCPv6 lease bound/renewed |
| 0x2006 | WARN | DHCP lease lost (NAK or expiry) |
| 0x2007 | INFO | Default router added/removed |
| 0x2008 | WARN | IF-03/IF-04/IF-05/IF-06 protocol violation (EN-IFC-014) |

### 16.3 State snapshots (DFT-07) and loopback (DFT-01)

- **EN-L3-563** [MUST] NET MUST provide read-only snapshots, through IF-06 `neigh_dump`/`addr_dump` and through IF-18
  CSR windows, of: the neighbor table (all fields of §7.1 except pending datagrams), address list with DAD/ACD state and
  lifetimes, routing table, destination cache (next hop, PMTU, age), reassembly contexts in use, DHCPv4/DHCPv6 client
  state and lease timers, and DNS cache/in-flight queries; snapshots MUST NOT perturb protocol behavior. *Ref:* VER DFT-07 (OI-VER-10); IFC 01 EN-IFC-023. *Verify:* T: compare snapshot contents with the scripted protocol history; BLK: no extra wire traffic during snapshot.
- **EN-L3-564** [MUST] NET MUST support an internal loopback: datagrams to any own address (and 127/8, ::1) MUST be
  delivered via IF-04 `rx` without reaching IF-03, so that an XPT/SCE socket-to-socket test (VER DFT-01 d) runs without
  a peer or link. *Ref:* RFC 1122 §3.2.1.3(g), §3.3.6 (local delivery); VER DFT-01 (OI-VER-04). *Verify:* T with link down: TCP and UDP sockets connect to a local address and exchange data; MAC TX counters unchanged.
- **EN-L3-565** [MUST] Pool occupancy attributable to NET (REASM cells held, CTRL cells held, hold-queue cells) MUST be
  readable through IF-18 as current value and high-water mark, for end-of-test leak checks. *Ref:* VER DFT-07 / OI-VER-10; ARCH 00 EN-ARCH-017. *Verify:* T: after each test, current occupancy returns to its idle value.

## 17. RFC traceability matrix

Generated from the *Ref:* fields of every requirement in this file (187 requirements: 171 MUST, 12 SHOULD, 4 MAY,
0 DELETED). Requirement numbers are shown without the `EN-L3-` prefix. RFCs cited only informatively in
prose (not in a *Ref:*) are not listed.

| RFC | Requirements (EN-L3-) |
|---|---|
| RFC 791 | 050, 060, 070, 101, 107, 109 |
| RFC 792 | 052, 105, 300, 304 |
| RFC 826 | 011, 190, 191, 531 |
| RFC 894 | 011 |
| RFC 1034 | 450 |
| RFC 1035 | 450, 453, 455, 456, 533 |
| RFC 1112 | 004, 066, 152, 154, 195 |
| RFC 1122 | 001, 003, 010, 011, 020, 007, 008, 009, 021, 050, 051, 052, 053, 054, 055, 061, 064, 065, 066, 070, 071, 072, 073, 075, 100, 105, 106, 111, 152, 180, 182, 183, 185, 187, 192, 195, 280, 340, 341, 342, 351, 352, 300, 301, 302, 303, 304, 306, 330, 387, 390, 502, 534, 564 |
| RFC 1123 | 453, 455 |
| RFC 1191 | 006, 063, 350, 320, 321, 322, 323, 324 |
| RFC 1535 | 459 |
| RFC 1542 | 386 |
| RFC 1700 | 061 |
| RFC 1812 | 352, 303, 304, 305 |
| RFC 1858 | 102, 108 |
| RFC 2113 | 074 |
| RFC 2131 | 005, 026, 029, 055, 064, 285, 380, 381, 382, 383, 386, 389, 390, 533 |
| RFC 2132 | 385, 387 |
| RFC 2181 | 455, 456 |
| RFC 2308 | 456 |
| RFC 2464 | 011, 004, 275 |
| RFC 2474 | 054 |
| RFC 2644 | 301 |
| RFC 2675 | 130 |
| RFC 2711 | 136 |
| RFC 3128 | 108 |
| RFC 3168 | 020, 008, 054 |
| RFC 3376 | 074, 152, 153 |
| RFC 3397 | 385, 459 |
| RFC 3442 | 340, 343, 385 |
| RFC 3596 | 450 |
| RFC 3646 | 423 |
| RFC 3756 | 532 |
| RFC 3810 | 136, 140, 150, 151, 153 |
| RFC 3879 | 142 |
| RFC 4007 | 003, 145 |
| RFC 4035 | 460 |
| RFC 4086 | 530 |
| RFC 4191 | 226, 229, 340, 341 |
| RFC 4193 | 142 |
| RFC 4291 | 004, 142, 143 |
| RFC 4293 | 560 |
| RFC 4361 | 384, 422 |
| RFC 4429 | 273 |
| RFC 4436 | 005 |
| RFC 4443 | 009, 134, 305, 310, 311, 312, 313, 314, 315, 330 |
| RFC 4861 | 004, 005, 007, 023, 140, 180, 181, 183, 184, 185, 187, 220, 221, 223, 224, 225, 226, 227, 228, 340, 341, 344, 350, 351, 500, 531, 532 |
| RFC 4862 | 005, 022, 026, 151, 226, 270, 271, 273, 274, 275, 276, 277, 426 |
| RFC 4884 | 307, 308 |
| RFC 4943 | 344 |
| RFC 4963 | 067, 105, 106, 111 |
| RFC 5095 | 133 |
| RFC 5227 | 022, 026, 055, 190, 191, 192, 193, 194, 285, 286, 287 |
| RFC 5452 | 382, 451, 452, 461, 462, 530 |
| RFC 5461 | 330 |
| RFC 5722 | 102 |
| RFC 5927 | 009, 322 |
| RFC 5942 | 424 |
| RFC 6056 | 451 |
| RFC 6059 | 005 |
| RFC 6274 | 070, 072, 102, 533 |
| RFC 6437 | 008, 141 |
| RFC 6438 | 141 |
| RFC 6583 | 181, 229, 500, 531, 535 |
| RFC 6633 | 302, 306 |
| RFC 6724 | 021, 025, 276, 360, 361 |
| RFC 6761 | 457 |
| RFC 6840 | 460 |
| RFC 6842 | 384 |
| RFC 6864 | 062, 067, 063 |
| RFC 6890 | 055, 534 |
| RFC 6891 | 454 |
| RFC 6918 | 302 |
| RFC 6946 | 104 |
| RFC 6980 | 222 |
| RFC 7045 | 135 |
| RFC 7048 | 186 |
| RFC 7112 | 103 |
| RFC 7126 | 072, 073 |
| RFC 7217 | 143, 274 |
| RFC 7527 | 272 |
| RFC 7559 | 225 |
| RFC 7739 | 062, 109, 530 |
| RFC 7766 | 453 |
| RFC 7844 | 388 |
| RFC 8021 | 110 |
| RFC 8028 | 342, 345 |
| RFC 8064 | 143 |
| RFC 8085 | 020, 063 |
| RFC 8106 | 226, 229, 459 |
| RFC 8200 | 001, 006, 100, 101, 102, 103, 104, 105, 107, 109, 110, 130, 131, 132, 133, 134, 140, 315, 320, 533 |
| RFC 8201 | 006, 350, 320, 322, 323, 324 |
| RFC 8305 | 361, 458 |
| RFC 8415 | 005, 420, 421, 422, 423, 424, 425 |
| RFC 8504 | 001, 002, 135, 150, 220, 310, 314 |
| RFC 8754 | 133 |
| RFC 8925 | 385 |
| RFC 8981 | 144 |
| RFC 9098 | 135 |
| RFC 9715 | 454 |

| Interface | Requirements (EN-L3-) |
|---|---|
| IF-03 | 010, 012, 013 |
| IF-04 | 007, 024 |
| IF-05 | 025 |
| IF-12 | 530 |
| IF-17 | 027 |
| IF-19 | 501 |

## 18. Open issues

| ID | Issue | Current assumption in this draft | Needs |
|---|---|---|---|
| OI-L3-01 | Memory budget for NET tables (neighbor, route, destination cache, DNS cache) at `N_SOCKETS` = 8. | Packet memory aligned with ARCH 00 v0.9 §7.6: REASM 32 KiB, CTRL 64 KiB at the default build, `PKT_MEM_SIZE` 2 MiB. Neighbor table `L3.NBR_MAX` = `N_SOCKETS` = 8 and destination cache 2 x `N_SOCKETS` = 16 are tight (default gateway plus a handful of peers). Table SRAM still unbudgeted. | Hardware Engineer (MEM 13) to confirm table SRAM; Systems Architect on whether `NBR_MAX` should have a floor above `N_SOCKETS` |
| OI-L3-02 | CLOSED (Systems Architect, ARCH/IFC v0.9). IF-04 v0.2 adopted (`NetStatus` 128-131, `TxStatus`, `IcmpInd`, `ctrl_class`, `lif_mcast`). IF-05 v0.2 adopted: literals, RFC 6724 ordering, requester-supplied `JobTag` (EN-L3-025). IF-06 stays functional; `L3.*` parameters are IF-18 CSRs. ARCH §5.4 uses `udp_sendto`/`udp_recvfrom`. | Closed. | — |
| OI-L3-03 | CSR/mailbox encoding of `L3.*` parameters, counters, snapshots (EN-L3-560, 563, 565) and IF-06 payloads. | REG/MGT encode; NET defines semantics. | Host Software Interface Engineer (REG 40, MGT 42) |
| OI-L3-04 | Checksum offload split MAC vs NET. | Adopt IFC OI-IFC-09 default: RX buffer starts at L2 header (`l3_offset`); MAC reports IPv4/L4 checksum status; NET/XPT compute when status is "none"; MAC inserts checksums on TX when `csum_offload` set. | Hardware Engineer (MAC 11) confirm |
| OI-L3-05 | Device-wide drop-reason enumeration and IF-19 event-code space (§16.1, §16.2 are NET-local proposals 0x01-0x16 and 0x2001-0x2008). | NET codes as tabled, to be mapped into MGT's space. | Host Software Interface Engineer (MGT); Verification Engineer (DFT-08) |
| OI-L3-06 | CLOSED (Project Lead, 2026-12-04): DNS-over-TLS (RFC 7858) and DNSSEC validation are out of v1 and reserved for future work. v1 stays plain DNS with RFC 5452 hardening (EN-L3-460). | Closed; reserved for a future version. | — |
| OI-L3-07 | Residual network-layer threats (on-link ARP/ND spoofing, rogue RA/DHCP, DNS spoofing) need T-IDs in the SEC threat model (VER OI-VER-15). | Listed in §15. | Security Engineer |
| OI-L3-08 | Persistence of DHCP lease (INIT-REBOOT), DUID and RFC 7217 secret across reboot; NET has no NVM access (ARCH §9 item 4). | Volatile unless MGT persists via IF-24 and restores via IF-06. | Host Software Interface Engineer (MGT); Security Engineer (secret storage) |
| OI-L3-09 | IPsec (AH/ESP) not supported; ESP/AH answered with Parameter Problem. | Out of v1. | Project Lead |
| OI-L3-10 | mDNS/DNS-SD (RFC 6762/6763) for zero-config embedded discovery. | Out of v1. | Project Lead / Scott |
| OI-L3-11 | IPv4 link-local autoconfiguration (RFC 3927) when DHCPv4 fails. | Not supported. | Project Lead |
| OI-L3-12 | CLOSED (Project Lead, 2026-12-04): (a) source-routed datagrams dropped, not runtime-enableable in v1 (EN-L3-072); (b) IPv4 reassembly timeout 30 s, IPv6 60 s (RFC 8200), both with memory-pressure eviction (EN-L3-105, EN-L3-111); (c) PMTU floor 576 (IPv4) and 1280 (IPv6) (EN-L3-320). | Closed. | — |
| OI-L3-13 | Setting IPv4 options / IPv6 extension headers from sockets. | Not exposed (EN-L3-075, 136). | Host Software Interface Engineer (API/SCE) |
| OI-L3-14 | Optimistic DAD (RFC 4429) to cut boot-to-usable latency by ~1 s. | Not used (EN-L3-273). | Project Lead |
| OI-L3-15 | DHCPv6 Reconfigure with Reconfigure Key authentication. | Ignored (EN-L3-425). | Project Lead |
| OI-L3-16 | CLOSED (Systems Architect, ARCH/IFC v0.9). `L3.TMR_MAX` = 16 + 4 x `L3.LIF_MAX` adopted. `TMR_CAP` is the sum of the per-block budgets (EN-ARCH-023, EN-IFC-030), 100 at 8/4. `expiry_us` remains u32; long timers re-arm (EN-L3-027). | Closed. | — |
| OI-L3-17 | CLOSED (Systems Architect, ARCH/IFC v0.9). Feature-tag spelling `FEAT_<NAME>` confirmed. | Closed. | — |
| OI-L3-18 | Multiple LIFs (VLANs): `L3.LIF_MAX` > 1 needs MAC VLAN filtering per LIF and a LIF index on IF-03. `L3.TMR_MAX` and `N_INT_CONN` grow with LIF count. | Baseline 1 LIF. | Hardware Engineer (MAC 11); Systems Architect |
| OI-L3-19 | Trusted wall-clock time: on-device SNTP/NTS client in NET (IFC OI-IFC-10 resolved as MAY, default disabled; `FEAT_SNTP`). | Not specified here; NET can host an SNTP client over IF-07 (internal connection) if `FEAT_SNTP` is on. | Project Lead / Scott |
| OI-L3-20 | IF-04 `route_query` latency target (<= 1 us) and RTL neighbor/destination lookup structure (EN-L3-021). | Target as stated. | Hardware Engineer |
| OI-L3-21 | CLOSED (Systems Architect, ARCH/IFC v0.9). Defaults and ranges aligned with ARCH §7.5/§7.6: `N_SOCKETS` 8 (range 4-1024), `PKT_MEM_SIZE` 2 MiB, CTRL 64 KiB, REASM 32 KiB. | Closed. | — |
