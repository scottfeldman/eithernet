# 20 - Network Layer (L3): IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS resolver

| Module | L3 | Version | 0.7.3 | Status | Draft | Owner | Protocol Stack Engineer | Depends on | ARCH, IFC, MAC, MEM, SEC, MGT, SCE, TCP |
|---|---|---|---|---|---|---|---|---|---|

| Item | Value |
|---|---|
| File | spec/20-network-layer.md |
| ARCH block | NET |
| Requirement / open-issue IDs | `EN-L3-NNN` / `OI-L3-NN` |
| Interfaces | Provides IF-04 `net_xpt`, IF-05 `net_dns`, IF-06 `net_cfg`; consumes IF-30 `pkt_net`, IF-31 `steer` (writer), IF-07, IF-12, IF-16, IF-17, IF-18, IF-19, IF-20, IF-21; link events and capabilities arrive on IF-30 forwarded from IF-29 `lai` (§3) |
| Aligned with | PROJECT.md (document conventions incl. `[FEAT_X]` token after the keyword); ARCH 00 v0.12.2 (`FEAT_SHARED_MAC` registered, CAP_FEAT bit 25; `FEAT_SNTP` bit 12); IFC 01 v0.12.2 (IF-30 `to_host` original fragments, DropCode 0x1017-0x1019); SEC 31 v0.3.3 (EN-SEC-233, 234, 236, 237; EN-SEC-238..244; EN-SEC-155 for `FEAT_SNTP`); REG 40 v0.4; MGT 42 v0.2; MAC/PSW 11 §12 (next-rev HW answers); TLS 30 v0.3.3 |
| Last updated | 2026-12-04 (v0.7.3: Project Lead scope rulings OI-L3-09/10/11/14/15/19 and OI-TCP-22 applied: IPsec out of v1; `FEAT_MDNS` (requested) minimal mDNS/DNS-SD; IPv4 link-local RFC 3927 SHOULD; optimistic DAD MAY; DHCPv6 Reconfigure out of v1; `FEAT_SNTP` client rules; shared-IP port-set publication and enable gate; architect CR-29/31/48 fixes. v0.7.2: HW ARP/ND target and DHCPv4 identity match; DHCPv6 slow-path only; SHARED miss = DROP; IF-30 `to_host` original fragments into PKT_RX; IFC 0x1017-0x1019 mappings; OI-L3-05/23 closed) |

## 0. Conventions used in this document

- Normative keywords per RFC 2119/RFC 8174. Every requirement is one list item in the charter format
  `- **EN-L3-NNN** [MUST|SHOULD|MAY] text. *Ref:* source. *Verify:* method`. *Ref* names the RFC clause, IF ID, ARCH
  requirement or "design" (an Eithernet design choice whose rationale is given inline). Where no *Verify* hint is
  given, the method is T (test against the VER conformance suites at the observable interface, IF-30 wire side or
  IF-04/05/06). Other methods: I (inspection of design), A (analysis), BLK (block-level monitor on an IF).
- IDs are never reused or renumbered; a withdrawn requirement remains as `[DELETED]` with its reason.
- ID blocks: 001-049 general and interfaces; 050-099 IPv4; 100-129 fragmentation/reassembly; 130-179 IPv6;
  180-219 ARP + neighbor table; 220-269 IPv6 ND, MLD; 270-299 address configuration (SLAAC, IPv4 ACD); 300-339 ICMPv4/v6 + PMTUD;
  340-379 routing table, destination cache, source address selection; 380-419 DHCPv4; 420-449 DHCPv6;
  450-499 DNS resolver; 500-529 resource limits; 530-559 security; 560-579 counters and management; 600-649 L2 host-path coexistence (§17); 650-679 v0.7/v0.7.1 alignments (IFC v0.12, SEC 238-244, snapshots, V6ONLY, fail-closed swap) and v0.7.3 shared-IP port-set (664-669). v0.7.3 slots inside older blocks: 030 (IPsec out of scope), 278-279 (optimistic DAD), 290-299 (IPv4 link-local, §8.4), 427 (DHCPv6 Reconfigure Accept), 463-479 (mDNS/DNS-SD, §13.3), 480-489 (SNTP client, §13.4).
- Units, endianness, bit numbering per charter: network fields big-endian, sizes in bytes unless stated.
- "L3" (charter module ID) and "NET" (ARCH block name) denote the same thing in this document.
- Configuration parameters are written `L3.NAME`; build-time capacity parameters use the ARCH names `N_SOCKETS`
  (default 8, range 4-1024), `N_TLS_SESSIONS` (default 4) and the derived `N_INT_CONN` = 2 x `L3.LIF_MAX` +
  `L3.DNS_INFLIGHT_MAX` + 2 (8 in v1; EN-ARCH-022). The retired name `TCP.INTERNAL_MAX` is not used. Pool sizes follow
  ARCH 00 v0.9 §7.6: REASM 32 KiB, CTRL 64 KiB at the default build, `PKT_MEM_SIZE` 2 MiB.
- Feature tags: only ARCH-defined tags are used, written `FEAT_<NAME>` per the charter: `FEAT_JUMBO`, `FEAT_10G`,
  `FEAT_DHCP6` (SHOULD at product level, on in v1; EN-ARCH-026), `FEAT_SHARED_MAC` (registered, CAP_FEAT bit 25) and `FEAT_SNTP` (MAY, off by default, CAP_FEAT bit 12). **`FEAT_MDNS` is a new tag requested of the Systems Architect (OI-L3-31)**: it is used in §13.3 on that basis and does not exist in ARCH 00 until registered. A requirement that applies only under a tag carries it as a bracketed token right after the keyword, `- **EN-L3-NNN** [MUST] [FEAT_X] text` (PROJECT.md Document conventions); a mandatory behavior that merely mentions a tag in a condition (for example the tag-off behavior of EN-L3-426) is not tag-gated and carries none.
- Diagrams are Mermaid. Pseudocode is language-neutral and non-executable (charter: no code).

## 1. Scope

L3 is the device block that sits between the Ethernet MAC (spec/11-mac.md) and the transport engine
(spec/21-transport.md). It contains:

1. IPv4 and IPv6 datagram engines (RX validation, demux, TX header build, fragmentation, reassembly).
2. Neighbor resolution: ARP (IPv4) and Neighbor Discovery (IPv6), sharing one neighbor table model.
3. ICMPv4 and ICMPv6 (errors, echo, PMTUD inputs, ND/MLD messages carried in ICMPv6).
4. MLDv2 (required for IPv6 ND solicited-node multicast) and IGMPv3 (optional, for host multicast sockets).
5. Address configuration: static, DHCPv4 client, IPv4 Address Conflict Detection, IPv4 link-local (RFC 3927, used only when
   DHCPv4 fails, §8.4), IPv6 SLAAC with optional optimistic DAD, DHCPv6 client (stateless and stateful).
6. Routing table (host model), destination cache, source address selection.
7. DNS stub resolver with a small cache; under `FEAT_MDNS` a minimal mDNS/DNS-SD responder and one-shot `.local` resolver (§13.3);
   under `FEAT_SNTP` a minimal SNTP client (§13.4).

Out of scope in v1: forwarding/routing between interfaces (Eithernet is a host, not a router), **IPsec (AH, ESP, IKE; EN-L3-030,
OI-L3-09 closed)**, DHCPv6 Reconfigure (EN-L3-425, OI-L3-15 closed), Mobile IP, mDNS reverse mapping and DNS-SD browsing
(§13.3 offers address resolution and static service advertisement only). Optional, off by default: `FEAT_MDNS`, `FEAT_SNTP`,
optimistic DAD (`L3.OPT_DAD`).

- **EN-L3-030** [MUST] IPsec is out of scope for v1 (Project Lead ruling OI-L3-09, 2026-12-04). L3 MUST NOT implement the IPsec
  protocols (AH, ESP) or IKE: it keeps no security-association or policy database, applies no IPsec processing to received or
  transmitted datagrams, and has no IKE endpoint (UDP 500 and 4500 are ordinary closed ports unless a host or device socket
  binds them). IPv4 protocol numbers 50 and 51 and IPv6 Next Header values 50 and 51 are unsupported protocols: they are
  dropped and counted `PROTO_UNKNOWN` (0x1005) and answered per EN-L3-052 (IPv4, ICMPv4 Destination Unreachable code 2) and
  EN-L3-134 (IPv6, ICMPv6 Parameter Problem code 1). Where shared-IP ownership rules apply (§17), a datagram that is not
  device-owned is delivered to the host path unmodified under EN-L3-620 instead of being answered. IPsec is reserved for a
  future version; no ID in this file is reserved for it. *Ref:* RFC 4301 §1 (not implemented); RFC 8200 §4; RFC 1122
  §3.2.2.1; design (Project Lead ruling, OI-L3-09). *Verify:* T (CONF, TOPO-1/4, CS-IPV4, CS-IPV6): ESP and AH datagrams
  to a device address elicit ICMPv4 code 2 / ICMPv6 Parameter Problem code 1 and increment `PROTO_UNKNOWN`; no response to IKE
  on UDP/500 other than the ICMP Port Unreachable of EN-TCP-453; VT-CONF-L3-0030.

- **EN-L3-001** [MUST] L3 MUST behave as a host per RFC 1122 and RFC 8504 and MUST NOT forward datagrams that are
  not addressed to one of its own addresses. Delivery of frames that belong to the host path (EN-L3-620) is L2 delivery and not forwarding. *Ref:* RFC 1122 §3.3.1.6, §3.3.4; RFC 8504 §5; RFC 8200 §1. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0001.
- **EN-L3-002** [MUST] L3 MUST support IPv4 and IPv6 simultaneously (dual stack) on every logical interface, with
  each family independently enable-able by configuration. *Ref:* RFC 8504 §1; design. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0002.
- **EN-L3-003** [MUST] NET MUST keep addresses, neighbor entries, routes, destination-cache entries and DHCPv4/DHCPv6/SLAAC
  state separately per logical interface (LIF = one (port, VLAN) pair delivered by MAC; baseline 1, maximum
  `L3.LIF_MAX`), and no event or packet on one LIF may change the state of another LIF. *Ref:* RFC 4007 §6 (zones); RFC 1122 §3.3.4. *Verify:* T with `L3.LIF_MAX` >= 2: drive DAD conflict, DHCP NAK and neighbor failure on LIF A, check LIF B state via IF-06 dumps is unchanged.

## 2. Block context

In ARCH terms this module specifies block **NET** (ARCH 00 §3.2). Requirement IDs remain `EN-L3-NNN` (charter module
ID); IFC 01 §3.1 cites requirements by owning module plus IF ID, e.g. `EN-L3-004 (IF-30)`.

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
  NET -- "IF-30 mac_net (tx, filter_set/clr)" --> MAC["MAC (11)"]
  MAC -- "IF-30 mac_net (rx, tx_done, link_event)" --> NET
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
**consumes** IF-30 `mac_net`, IF-07 `xpt_svc`, IF-12 `rng`, IF-16 `buf`, IF-17 `tmr`, IF-18 `cfg`, IF-19 `evt`,
IF-20 `trace`, IF-21 `crp`. Contract skeletons, common types (`Status`, `BufChain`, `IpAddr`, `Endpoint`, `ConnId`)
and conventions (credits, handles with generation, buffer ownership, error model) are those of IFC 01 v0.5 and are
not repeated. Earlier provisional names map as in IFC 01 §4.3.

### 3.1 IF-30 `pkt_net` (consumed; owner PSW)

IF-03 `mac_net` is retired (IFC 01 v0.11). NET sits on IF-30, which keeps the retired IF-03 descriptor shape and adds `link_id` and `to_host`. Link events and `link_info` capabilities are forwarded from IF-29 (LAI) onto IF-30. The v0.12 external-PHY change (PDL-10, EN-ARCH-044) does not affect NET: the LAI remains IF-29 and the device-stack frame service remains IF-30. NET programs device identity and flow ownership through IF-31 `steer`. SHARED-mode IF-31 flow entries, SHARED ARP/ND ownership rules (EN-ARCH-033) and SHARED-mode use of IF-30 `to_host` are accepted only when `FEAT_SHARED_MAC` is built and enabled (CAP_FEAT bit 25, EN-IFC-033); otherwise those operations are not used (`ST_UNSUPP`). Shared-IP under separate MACs (EN-SEC-239) still uses IF-31 ownership entries and `to_host` for host-owned fragment copies, independently of the tag. IF-30 `to_host` carries physical copies of the original fragments into `PKT_RX` cells, never a reassembled datagram (EN-SEC-236, ARCH 00 §5.6 v0.12.2, EN-L3-624, EN-L3-645).

NET's obligations as consumer:

- **EN-L3-010** [MUST] NET MUST keep IF-30 `rx` ready asserted at line rate in steady state; frames NET cannot
  process for lack of resources are dropped and counted at the NET RX drop point (ARCH 00 §7.4), never by
  back-pressuring MAC. *Ref:* IFC 01 IF-30 flow control; ARCH 00 §7.4; RFC 1122 §1.2.2 (robustness). *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0010.
- **EN-L3-011** [MUST] NET MUST demultiplex `RxFrameDesc` by `ethertype`: 0x0800 IPv4 (§4), 0x86DD IPv6 (§6),
  0x0806 ARP (§7.3); others are dropped and counted. NET MUST honour `l3_offset` (OI-IFC-09) and the
  `l3_csum_status`/`l4_csum_status` bits: a "bad" hardware verdict is final; "not checked" requires NET (IPv4 header)
  or XPT (L4) to verify in its own pipeline. Frames that PSW (IF-31) sends to the host path never reach NET; a frame violating the steering contract is dropped as `L2_MISROUTE` (EN-L3-606). NET MUST honour `RxFrameDesc.link_id` (0 while `N_LINKS` = 1) on every demux, table lookup and `to_host` delivery. *Ref:* RFC 894 (IPv4 over Ethernet); RFC 2464 §3 (IPv6 over Ethernet); RFC 826; RFC 1122 §3.2.1.2. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0011.
- **EN-L3-012** [MUST] NET MUST send ARP, ND, MLD/IGMP, ICMP and DHCP frames on the IF-30 `ctrl` TX queue and
  transport-originated frames on the `data` queue, so control traffic is never starved (EN-ARCH-009). Control
  frames MUST be allocated from the PBM CTRL pool (IF-16). *Ref:* IFC 01 IF-30; ARCH 00 EN-ARCH-009; design. *Verify:* T + BLK (IF-16 monitor, IF-18 occupancy).
- **EN-L3-004** [MUST] NET MUST maintain a reference count per multicast MAC address per LIF and call IF-30
  `filter_set`/`filter_clr` only on 0->1 and 1->0 transitions. Required groups: IPv4 all-hosts 224.0.0.1
  (01:00:5e:00:00:01) when IGMP is enabled; IPv6 all-nodes ff02::1 and the solicited-node group ff02::1:ffXX:XXXX of
  every assigned unicast and anycast address (33:33:xx:xx:xx:xx mapping); groups joined by sockets via IF-07
  `udp_join`. In the coexistence modes the memberships are device-path memberships (EN-L3-608). Groups joined through IF-07 v0.3 `mcast` (or the `udp_join`/`udp_leave` aliases) are signalled to NET on IF-04 `lif_mcast`; NET refcounts them as device-path memberships. *Ref:* RFC 1112 §6.4; RFC 2464 §7; RFC 4291 §2.7.1, §2.8; RFC 4861 §7.2.1. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0004.
- **EN-L3-005** [MUST] On IF-30 `link_event(DOWN)`, NET MUST stop transmitting on that LIF and mark all its neighbor
  entries STALE; on the next `UP` it MUST restart DAD for all IPv6 addresses, send Router Solicitations, and move the
  DHCPv4 client to INIT-REBOOT (or INIT if it has no lease), and DHCPv6 to CONFIRM. The event is IF-30 `link_event(link_id, e)`, forwarded from IF-29; NET applies it to the LIFs of that `link_id`. *Ref:* RFC 4862 §5.4; RFC 4861 §6.3.7; RFC 2131 §3.2; RFC 8415 §18.2.12; RFC 4436 / RFC 6059 (MAY optimize). *Verify:* T (counter/IF-19 record check).
- **EN-L3-013** [MUST] NET MUST set `TxFrameDesc.flags` checksum-offload only for checksums NET or XPT delegates and
  MUST set `want_done` only for frames whose completion it tracks (none in baseline). *Ref:* IFC 01 IF-30; design. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0013.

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
  timestamp filled in, after reassembly if needed. *Ref:* RFC 1122 §3.2.1.6, §3.2.1.8, §4.1.4; RFC 3168 §5; RFC 8085 §3.1.5. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0020.
- **EN-L3-006** [MUST] An IF-04 `tx` descriptor for an IPv6 destination, or an IPv4 destination with `df` set,
  whose datagram exceeds the destination-cache PMTU and does not have `frag_allow`, MUST complete with
  `ST_NET_MSG_TOO_BIG` and the PMTU instead of being fragmented. *Ref:* RFC 8200 §5; RFC 1191 §3; RFC 8201 §4. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0006.
- **EN-L3-007** [MUST] If neighbor resolution is pending, NET MUST hold the datagram in the neighbor entry's
  bounded hold queue (EN-L3-187) and report `ST_NET_NEIGH_PENDING` (informational) on `tx_status` only if
  `ctrl_class`=0 and the queue was empty; on resolution failure it MUST free held datagrams and report `ST_UNREACH`
  on `tx_status` (per `ctx`), and on hold-queue overflow `ST_LIMIT`. *Ref:* RFC 1122 §2.3.2.2; RFC 4861 §7.2.2; IFC 01 IF-04 flow control. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0007.
- **EN-L3-008** [MUST] NET MUST honour the traffic class, ECN, hop limit and flow label supplied by XPT in
  `L4TxDesc` (0 = NET default for hop limit and flow label). *Ref:* RFC 1122 §3.2.1.6, §4.1.4; RFC 3168 §5; RFC 6437 §3. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0008.
- **EN-L3-009** [MUST] NET MUST deliver ICMP errors that quote a TCP or UDP datagram sent by this host as IF-04
  `icmp_ind`, including quoted ports and (TCP) quoted sequence number, so XPT can validate them (spec/21 §12.5).
  ICMP errors quoting no known flow are counted and dropped by NET. With a shared IP, ICMP errors not attributed to a device flow are handed to the host path instead of being dropped (EN-L3-618). *Ref:* RFC 1122 §3.2.2, §4.2.3.9; RFC 4443 §2.4(e); RFC 5927 §4. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0009.
- **EN-L3-021** [MUST] IF-04 `route_query` MUST return within a bounded latency (`ctx any`, RTL lookup <= 1 us
  target, TBD with HW) the route_hint, selected source (§9.3), PMTU, LIF and an advertised-MSS hint
  (LIF MTU minus fixed headers). *Ref:* RFC 1122 §3.3.1, §3.3.4.3; RFC 6724 §5; IFC 01 EN-IFC-017. *Verify:* BLK (IF-04 monitor, P-SIM timing) + A (RTL lookup timing against the 1 us target, TBD with HW, OI-L3-20); VT-BLK-L3-0021.
- **EN-L3-022** [MUST] NET MUST raise IF-04 `addr_event` for every address state change that affects XPT
  (ADDED when usable, DEPRECATED, REMOVED, DUPLICATE). *Ref:* RFC 4862 §5.5.4; RFC 5227 §2.4; design. *Verify:* T (counter/IF-19 record check).
- **EN-L3-023** [MUST] IF-04 `nbr_confirm` MUST be accepted at any rate and coalesced by NET (EN-TCP-004 rate-limits
  on the producer side). *Ref:* RFC 4861 §7.3.1. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0023.
- **EN-L3-024** [MUST] TX descriptors with `ctrl_class` (ACK, RST, SYN-ACK from XPT) MUST NOT be blocked by `data`
  class backlog. *Ref:* IFC 01 IF-04 flow control; ARCH EN-ARCH-009. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0024.

### 3.3 IF-05 net_dns (provided; owner NET) - IF-05 v0.3, adopted in IFC 01 v0.11

Contract per IFC 01 IF-05 v0.3 (`resolve` returns `DnsOutcome o` in addition to `Status`). The requester
supplies the `JobTag`; the response and the `cancel` completion carry the same tag. NET-owned detail:

- `resolve` accepts a domain name or an IPv4/IPv6 literal (returned as-is, no query). `qtype` A=1, AAAA=28,
  ANY_ADDR=0xFF00 (A and AAAA). `flags` bit0 NO_SEARCH (do not apply search list), bit1 NO_CACHE. `addrs` are
  returned **already ordered** by RFC 6724 §6 destination address selection (EN-L3-361).
- Errors: `ST_NOT_FOUND` with `DnsOutcome` `NXDOMAIN` = 1 or `NODATA` = 2 (name exists, no address of the requested type); `ST_TIMEOUT`; `ST_UNREACH` (no server configured/reachable);
  `ST_INVAL` (bad name), `ST_PROTO` (SERVFAIL/REFUSED from all servers), `ST_BUSY` (more than `N_DNS_OUTSTANDING`).
- `N_DNS_OUTSTANDING` = `L3.DNS_QUEUE_MAX` = 8 accepted requests, of which `L3.DNS_INFLIGHT_MAX` = 4 are on the network.
- **EN-L3-025** [MUST] IF-05 `resolve` MUST accept a requester-supplied `JobTag`, MUST complete with exactly one
  response per request that carries that same tag (including `cancel(tag)`, which completes the original with
  `ST_ABORTED`), MUST accept an IPv4 or IPv6 literal in `name` and return it as the sole address with no network
  query, and MUST return `addrs` already ordered by RFC 6724 §6 (EN-L3-361). *Ref:* IFC 01 IF-05 v0.3; RFC 6724 §6; IFC 01 EN-IFC-012. *Verify:* T: `resolve` of the literal "192.0.2.1" returns that address and produces no DNS query on the wire; two overlapping resolves with distinct tags complete independently, each echoing its tag; `cancel(tag)` completes only that job with `ST_ABORTED` and the same tag.

### 3.4 IF-06 net_cfg (provided; owner NET)

Contract per IFC 01 IF-06. NET-owned detail: `IfAddr` = {lif, IpAddr, prefix_len, origin STATIC|DHCP|SLAAC|DHCP6|LL,
state, valid_lft_s, pref_lft_s}; `DhcpCmd` = {lif, family, op ENABLE|DISABLE|RELEASE|RENEW, v6_mode
AUTO|STATEFUL|STATELESS|OFF}; `Route` = {lif, IpAddr prefix, prefix_len, IpAddr gateway, metric}. `L3.*`
parameters (§14) and counters (§16) are CSRs in the NET window of IF-18 (addresses assigned by REG 40).

- **EN-L3-026** [MUST] IF-06 `addr_change` MUST report tentative, preferred, deprecated, dad_failed and lease_lost
  transitions for every address. *Ref:* RFC 4862 §5.4.5, §5.5.4; RFC 2131 §4.4.5; RFC 5227 §2.4. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0026.

### 3.5 Platform interfaces consumed

| IF | Use by NET | Requirement |
|---|---|---|
| IF-07 `xpt_svc` | DHCPv4 (UDP 68), DHCPv6 (UDP 546), DNS (UDP, and TCP for TC=1), mDNS responder (UDP 5353 with `mcast` joins, `FEAT_MDNS`), SNTP (UDP, `FEAT_SNTP`), all with `owner = NET` from the internal pool | EN-L3-503, EN-L3-464, EN-L3-482 |
| IF-12 `rng` | DHCP xid, DUID-UUID, DNS ID/port seeds, RFC 7217 secret, IPv4/IPv6 fragment ID keys, flow-label key, ND/ACD jitter | EN-L3-530 |
| IF-16 `buf` | RX cells arrive from MAC (RX_INGRESS); reassembly holds them; control frames from CTRL pool; `pressure` not consumed by NET | EN-L3-012, EN-L3-106 |
| IF-17 `tmr` | Neighbor, DAD, RS, MLD/IGMP, reassembly, PMTU aging, ACD (including IPv4 link-local), DHCPv4/v6, DNS, `MDNS`, `SNTP` timers; NET multiplexes per-object deadlines onto at most `L3.TMR_MAX` = 16 + 4 x `L3.LIF_MAX` IF-17 timers | EN-L3-027 |
| IF-18 `cfg` | `L3.*` parameters, counters, static neighbor/route tables | EN-L3-560 |
| IF-19 `evt` | Exhaustion, DAD/ACD conflicts, protocol violations (EN-IFC-014) | EN-L3-501 |
| IF-20 `trace` | Transaction taps on IF-30/04/05/06 (no payload) | EN-L3-028 |
| IF-21 `crp` | Reset and quiesce handshake | EN-L3-029 |
| IF-31 `steer` | Device addresses, ownership entries, policy commit (bank swap); writer = NET | EN-L3-601, EN-L3-629, EN-L3-630 |
| IF-29 `lai` | Not consumed directly: PSW forwards `link_event` / `LinkCaps` on IF-30 | EN-L3-005, EN-L3-011 |

- **EN-L3-027** [MUST] NET MUST NOT require more than `L3.TMR_MAX` = 16 + 4 x `L3.LIF_MAX` concurrently armed IF-17
  timers (20 at the default `LIF_MAX` = 1; 32 at `LIF_MAX` = 4): 16 device-wide class timers (neighbor list,
  reassembly list, destination-cache/PMTU aging, DNS, MLD/IGMP, ACD, RS, `MDNS` (`FEAT_MDNS`), `SNTP` (`FEAT_SNTP`), plus 7 spares) and 4 per LIF (DHCPv4, DHCPv6,
  DAD, RA/prefix lifetimes). IPv4 link-local (EN-L3-297), optimistic DAD (the DAD timer) and DHCPv6 Reconfigure handling add no timer; `MDNS` and
  `SNTP` are taken from the spares (EN-L3-479, EN-L3-487), so `L3.TMR_MAX` and the device total are unchanged. `TMR_CAP` is 102 at the 8/4 default
  (ARCH 00 §7.5: XPT 52 + NET 20 + TLS 12 + SCE 4 + MGT 8 + LNK 2 + spare 4). Per-object deadlines (neighbor entries up to `L3.NBR_MAX` = max(`N_SOCKETS` + `N_INT_CONN`, 16), reassembly
  contexts, DNS queries, destination-cache entries up to 2 x `N_SOCKETS`) MUST be kept in NET-internal ordered lists
  driven by one IF-17 timer per class. `N_TLS_SESSIONS`, `N_INT_CONN` and `N_TW_ENTRIES` do not add NET timers
  (internal DHCP/DNS use the per-LIF and DNS class timers; TIME-WAIT is XPT). Timers longer than the IF-17
  `expiry_us` range (u32 us, ~71 min, e.g. DHCP leases, PMTU aging, RA lifetimes) MUST be implemented by re-arming.
  Device-wide capacity is `TMR_CAP` (EN-ARCH-023, EN-IFC-030); NET's term is `L3.TMR_MAX`. *Ref:* IFC 01 IF-17, EN-IFC-030; ARCH 00 EN-ARCH-023. *Verify:* T + BLK (IF-17 monitor): under ST-03, concurrent NET-armed timers <= `L3.TMR_MAX`; device total <= `TMR_CAP`.
- **EN-L3-028** [MUST] NET MUST emit IF-20 trace records for transactions on the interfaces it owns and MUST NOT
  include payload bytes. *Ref:* IFC 01 EN-IFC-023, EN-IFC-026. *Verify:* T + BLK (IF-30/04/05/06 monitors) at CONF on TOPO-1 (both host transports where the req is host-visible); VT-CONF-L3-0028.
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
  silently discard datagrams that fail, counting them. *Ref:* RFC 791 §3.1; RFC 1122 §3.2.1.1, §3.2.1.2. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0050.
- **EN-L3-051** [MUST] L3 MUST accept datagrams addressed to: any of its IPv4 unicast addresses on the receiving
  LIF (strong host model, EN-L3-342), 255.255.255.255, the directed broadcast of any configured subnet on that LIF,
  and any multicast group joined on that LIF. All others MUST be silently discarded. *Ref:* RFC 1122 §3.2.1.3, §3.3.4.2, §3.3.6. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0051.
- **EN-L3-052** [MUST] Datagrams whose protocol number is unsupported and whose destination is unicast MUST elicit
  ICMP Destination Unreachable code 2 (protocol unreachable), subject to rate limiting (EN-L3-305). *Ref:* RFC 1122 §3.2.2.1; RFC 792. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0052.
- **EN-L3-053** [MUST] L3 MUST NOT discard a datagram solely because its TTL is 0 or 1 when it is addressed to this
  host. *Ref:* RFC 1122 §3.2.1.7. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0053.
- **EN-L3-054** [MUST] L3 MUST ignore the TOS field on receive except to pass it (with ECN bits) to transport. *Ref:* RFC 1122 §3.2.1.6; RFC 2474 §3; RFC 3168 §5. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0054.
- **EN-L3-055** [MUST] L3 MUST silently discard datagrams whose source address is 0.0.0.0 (except DHCP/IGMP cases
  explicitly allowed below), a limited/directed broadcast, a multicast address, a 127/8 address received from the
  wire, or 240/4 (Class E). Source 0.0.0.0 is accepted only for UDP 67->68/68->67 and ACD ARP. *Ref:* RFC 1122 §3.2.1.3; RFC 6890; RFC 2131 §4.1; RFC 5227 §2.1. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0055.

### 4.2 Transmit processing

- **EN-L3-060** [MUST] L3 MUST set IPv4 Version=4, IHL, Total Length, Identification, flags, TTL, Protocol, header
  checksum, and source/destination per RFC 791. *Ref:* RFC 791 §3.1. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0060.
- **EN-L3-061** [MUST] Default TTL MUST be configurable (`L3.IPV4_TTL`, default 64) and MUST NOT be 0. *Ref:* RFC 1122 §3.2.1.7; RFC 1700/IANA guidance (64). *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0061.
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
  outgoing LIF (or 0.0.0.0 only for DHCPDISCOVER/REQUEST in INIT/REBOOTING and ACD probes). *Ref:* RFC 1122 §3.3.4.2, §3.2.1.3; RFC 2131 §4.1. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0064.
- **EN-L3-065** [MUST] L3 MUST NOT transmit datagrams with a source of 127/8 on the wire and MUST loop back
  locally-addressed traffic (own unicast addresses, 127/8) internally without involving MAC. *Ref:* RFC 1122 §3.2.1.3(g); RFC 1122 §3.3.6 (broadcast loopback, SHOULD). *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0065.
- **EN-L3-066** [SHOULD] Locally sent broadcast and multicast datagrams SHOULD be looped back to matching local
  sockets when the socket option requests multicast loopback (default on). *Ref:* RFC 1112 §6.1; RFC 1122 §3.3.6. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0066.

### 4.3 IPv4 options

- **EN-L3-070** [MUST] L3 MUST parse all IPv4 options on receive, skipping unknown options by their length field,
  and MUST discard (with ICMP Parameter Problem, pointer to the bad octet) any datagram whose option list is
  malformed (length < 2 or overrunning IHL). *Ref:* RFC 791 §3.1 "Options"; RFC 1122 §3.2.1.8; RFC 6274 §3.13. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0070.
- **EN-L3-071** [MUST] Unknown options MUST be ignored silently. *Ref:* RFC 1122 §3.2.1.8. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0071.
- **EN-L3-072** [MUST] Datagrams carrying Loose or Strict Source Route options addressed to this host MUST be
  discarded (`L3.IPV4_ACCEPT_SRCROUTE` = false and not runtime-enableable in v1). L3 MUST NOT forward them (EN-L3-001).
  This is an approved deviation from RFC 1122 §3.2.1.8(c), which requires hosts to support source-route reception;
  RFC 7126 and RFC 6274 recommend dropping for security. *Ref:* RFC 1122 §3.2.1.8(c), §4.2.3.8; RFC 7126 §4.3, §4.4; RFC 6274 §3.13.2.3. *Verify:* T: a datagram with LSRR/SSRR addressed to the device is dropped (reason `SRCROUTE`) and is not delivered to XPT; no ICMP is required.
- **EN-L3-073** [SHOULD] Record Route and Timestamp options SHOULD be accepted and ignored (no processing as a host
  endpoint). *Ref:* RFC 1122 §3.2.1.8(d),(e); RFC 7126 §4.5, §4.6. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0073.
- **EN-L3-074** [MUST] Router Alert (option 148) MUST be accepted; L3 sends it only on IGMP messages. *Ref:* RFC 2113; RFC 3376 §4. *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0074.
- **EN-L3-075** [MUST] Except Router Alert on IGMP, L3 MUST NOT originate IPv4 options. The socket API MAY expose
  setting options in a later revision (OI-L3-13). *Ref:* design; RFC 1122 §3.2.1.8 (options optional on send). *Verify:* T (CONF, TOPO-1, CS-IPV4); VT-CONF-L3-0075.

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
  9216 with `FEAT_JUMBO`). *Ref:* RFC 1122 §3.3.2 (EMTU_R >= 576); RFC 8200 §5 (>=1500). *Verify:* T (CONF/FI, TOPO-1 and TOPO-3 IMP-REORDER); VT-CONF-L3-0100.
- **EN-L3-101** [MUST] A reassembly context is keyed by (src, dst, protocol, ID) for IPv4 and (src, dst, ID) for
  IPv6, plus LIF. *Ref:* RFC 791 §3.2; RFC 8200 §4.5. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-102** [MUST] Any fragment that overlaps a previously received fragment of the same datagram (other than an
  exact duplicate) MUST cause the entire datagram to be discarded, and further fragments with that key MUST be
  discarded until the context times out. Exact duplicates MAY be dropped silently. *Ref:* RFC 8200 §4.5 (incorporates RFC 5722); IPv4: RFC 6274 §4.1 / RFC 1858 §3 (design choice to apply the same rule). *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-103** [MUST] IPv6: if the first fragment does not contain the full IPv6 header chain through the upper-layer
  header, the datagram MUST be discarded and ICMPv6 Parameter Problem code 3 MAY be sent. *Ref:* RFC 8200 §4.5; RFC 7112 §5. *Verify:* T (CONF/FI, TOPO-1 and TOPO-3 IMP-REORDER); VT-CONF-L3-0103.
- **EN-L3-104** [MUST] IPv6 "atomic fragments" (Fragment header with offset 0 and M=0) MUST be processed in
  isolation without touching any reassembly context. *Ref:* RFC 6946 §4; RFC 8200 §4.5. *Verify:* T (CONF/FI, TOPO-1 and TOPO-3 IMP-REORDER); VT-CONF-L3-0104.
- **EN-L3-105** [MUST] If reassembly is not completed within the timeout, the context MUST be freed; if the first
  fragment (offset 0) had been received, ICMP Time Exceeded code 1 MUST be sent (IPv6) / SHOULD be sent (IPv4),
  rate-limited. The IPv6 timeout MUST be 60 s (RFC 8200). The IPv4 timeout `L3.REASM_TIMEOUT4` MUST default to 30 s
  (range 5-120 s); the shorter-than-RFC-1122-recommendation default is an approved deviation. Memory-pressure eviction
  of incomplete reassemblies (both families) is EN-L3-111. *Ref:* RFC 8200 §4.5; RFC 1122 §3.3.2; RFC 792 (Time Exceeded code 1); RFC 4963 §4. *Verify:* T: a partial IPv4 datagram is freed at 30 s and a partial IPv6 datagram at 60 s; ICMP Time Exceeded is generated when the first fragment was present, within the rate limit.
- **EN-L3-106** [MUST] Reassembly resources MUST be bounded by `L3.REASM_CTX_MAX` concurrent contexts (default 8, range
  1-64) and `L3.REASM_BYTES_MAX` total buffered bytes in cells held (default 32 KiB = the ARCH REASM pool quota, range
  8-256 KiB), plus a per-source cap `L3.REASM_CTX_PER_SRC` (default 2). When a new first-seen fragment arrives and a
  bound is reached, NET MUST evict the oldest context (counted as a reassembly failure, drop reason `REASM_EVICT`)
  rather than refuse all new datagrams. With a shared IP the orphan quota of EN-L3-626 is added to the pool. *Ref:* RFC 1122 §3.3.2; RFC 4963 §5; ARCH 00 §7.2 (REASM pool). *Verify:* T: open 9 contexts (or exceed 32 KiB), observe eviction of the oldest and the counter; 3 contexts from one source, third rejected.
- **EN-L3-111** [MUST] Under REASM-pool pressure (occupancy at `L3.REASM_BYTES_MAX`, or a PBM REASM/IF-16 pressure
  indication) NET MUST evict incomplete reassembly contexts, oldest first, of both IPv4 and IPv6, counted as
  `REASM_EVICT`, until pressure clears or only the arriving datagram's context remains. A new first-seen fragment that
  finds a bound already reached is still handled by EN-L3-106. *Ref:* RFC 1122 §3.3.2; RFC 4963 §5; ARCH 00 §7.2, §7.4. *Verify:* T: fill the REASM pool with incomplete IPv4 and IPv6 datagrams, then introduce pressure (or one more fragment burst); oldest contexts of both families are evicted and counted, newer ones retained.
- **EN-L3-107** [MUST] Fragments with a non-final fragment payload that is not a multiple of 8, or whose offset+length
  exceeds 65535 (IPv4 total) / 65535 payload (IPv6), MUST be discarded; IPv6 additionally sends Parameter Problem
  code 0 per RFC 8200. *Ref:* RFC 791 §3.2; RFC 8200 §4.5. *Verify:* T (CONF/FI, TOPO-1 and TOPO-3 IMP-REORDER); VT-CONF-L3-0107.
- **EN-L3-108** [MUST] IPv6 and IPv4 tiny fragments: a fragmented IPv4 datagram whose first fragment does not
  contain the complete transport header (8 bytes UDP, 20 bytes TCP) MUST be discarded. *Ref:* RFC 1858 §3; RFC 3128. *Verify:* T (CONF/FI, TOPO-1 and TOPO-3 IMP-REORDER); VT-CONF-L3-0108.
- **EN-L3-109** [MUST] Source fragmentation (UDP only, when `frag_allow`) MUST produce fragments no larger than the
  destination-cache PMTU, with every non-final fragment payload a multiple of 8, and MUST NOT fragment datagrams
  larger than `L3.FRAG_TX_MAX` (default = `L3.REASM_MAX`); larger requests fail with `MSG_TOO_BIG`. IPv6 fragments
  carry a Fragment header whose 32-bit ID is unpredictable (keyed hash or per-destination randomized counter). *Ref:* RFC 791 §3.2; RFC 8200 §4.5, §5; RFC 7739 §5. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-110** [MUST] L3 MUST NOT generate IPv6 atomic fragments in response to a PTB with MTU < 1280; it MUST
  instead use 1280 as the PMTU. *Ref:* RFC 8021 §4; RFC 8200 §5. *Verify:* T (CONF/FI, TOPO-1 and TOPO-3 IMP-REORDER); VT-CONF-L3-0110.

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
  discarded. *Ref:* RFC 8200 §3; RFC 2675 (not implemented). *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0130.
- **EN-L3-131** [MUST] Extension headers MUST be processed strictly in the order they appear. A Hop-by-Hop Options
  header anywhere other than immediately after the IPv6 header MUST cause discard with ICMPv6 Parameter Problem
  code 1. *Ref:* RFC 8200 §4, §4.1. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0131.
- **EN-L3-132** [MUST] Options in HBH and Destination Options headers MUST be processed per the two high-order bits
  of the option type (skip / discard / discard+ICMP / discard+ICMP-if-not-multicast). Pad1 and PadN MUST be
  supported; PadN content need not be zero but option runs MUST NOT extend beyond the header. *Ref:* RFC 8200 §4.2. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0132.
- **EN-L3-133** [MUST] Routing header: if Segments Left = 0, ignore it and continue. If Segments Left != 0 and the
  type is 0 or unrecognized, discard and send Parameter Problem code 0 pointing at the Routing Type field. RH0 MUST
  never be processed. Because L3 is a host and never forwards (EN-L3-001), a Routing header with Segments Left != 0
  of any recognized type MUST also be discarded. *Ref:* RFC 8200 §4.4; RFC 5095 §3; RFC 8754 §4.3 (SRH, host endpoint not supported). *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0133.
- **EN-L3-134** [MUST] Unrecognized Next Header values (including ESP/AH, IPsec being out of v1, EN-L3-030) MUST elicit
  ICMPv6 Parameter Problem code 1 with the pointer at the offending Next Header field. *Ref:* RFC 8200 §4; RFC 4443 §3.4. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0134.
- **EN-L3-135** [MUST] To bound processing, the total extension-header chain length MUST be limited by
  `L3.IPV6_EH_CHAIN_MAX` (default 256 bytes) and count by `L3.IPV6_EH_COUNT_MAX` (default 8); packets exceeding
  either are discarded silently and counted. *Ref:* RFC 8504 §5.1 (hosts may limit); RFC 9098 §5; RFC 7045 §2. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0135.
- **EN-L3-136** [MUST] L3 MUST NOT originate extension headers other than Fragment (EN-L3-109) and the HBH Router
  Alert option on MLD reports. *Ref:* RFC 3810 §5; RFC 2711; design. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0136.

### 6.2 IPv6 transmit and addressing

- **EN-L3-140** [MUST] Default Hop Limit is `L3.IPV6_HLIM` (default 64), overridden by a non-zero Cur Hop Limit from
  RAs. ND and MLD messages use Hop Limit 255 and 1 respectively. *Ref:* RFC 8200 §3; RFC 4861 §6.3.4; RFC 3810 §5. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0140.
- **EN-L3-141** [SHOULD] The Flow Label SHOULD be set per transport flow from a keyed hash of (src, dst, proto,
  ports), non-zero, stable for the flow lifetime. *Ref:* RFC 6437 §3; RFC 6438 (ECMP). *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-142** [MUST] L3 MUST support the address types of RFC 4291: link-local (fe80::/10, one per LIF, always),
  global unicast, unique local (fc00::/7, treated as global scope for routing), multicast, loopback ::1, and the
  unspecified address. Site-local (fec0::/10) MUST be treated as global unicast with no special semantics. *Ref:* RFC 4291 §2; RFC 4193; RFC 3879. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0142.
- **EN-L3-143** [MUST] Interface identifiers for SLAAC global and link-local addresses MUST, by default, be generated
  per RFC 7217 (semantically opaque, stable per prefix), using a secret key from SEC; EUI-64-derived IIDs MAY be
  enabled by configuration (`L3.IPV6_IID_MODE` = STABLE_PRIVACY | EUI64). *Ref:* RFC 8064 §3; RFC 7217 §5; RFC 4291 App. A. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-144** [MAY] Temporary addresses MAY be supported (`L3.IPV6_TEMPADDR`, default off); when enabled,
  generation and lifetime rules of RFC 8981 apply. *Ref:* RFC 8981. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0144.
- **EN-L3-145** [MUST] Link-local destinations without a zone MUST be rejected by IF-04 `tx`/`route_query`
  unless only one LIF exists. *Ref:* RFC 4007 §6, §11. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0145.

### 6.3 MLDv2 (and IGMP)

- **EN-L3-150** [MUST] L3 MUST implement the MLDv2 host side for all groups it joins, including solicited-node
  groups , and MUST interoperate with MLDv1 queriers (compatibility mode). *Ref:* RFC 8504 §5.10; RFC 3810 §6, §8. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0150.
- **EN-L3-151** [MUST] MLD reports MUST be sent from the link-local address with Hop Limit 1 and a Router Alert option;
  if no link-local address is yet valid (DAD in progress), the unspecified source is used. ff02::1 is never
  reported. *Ref:* RFC 3810 §5, §5.2.13; RFC 4862 §5.4.2. *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0151.
- **EN-L3-152** [SHOULD] IGMPv3 host side (with IGMPv2/v1 compatibility) SHOULD be implemented for IPv4 multicast
  sockets (`L3.IGMP_ENABLE`, default true). *Ref:* RFC 3376 §5, §7; RFC 1112 Level 2; RFC 1122 §3.3.7 (Level 2 SHOULD). *Verify:* T (CONF, TOPO-1/4, CS-IPV6); VT-CONF-L3-0152.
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
| link_id | 1 | IF-29/IF-30 link (0 while `N_LINKS` = 1) |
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

- **EN-L3-180** [MUST] L3 MUST keep a neighbor table of at most `L3.NBR_MAX` entries (default and floor max(`N_SOCKETS` + `N_INT_CONN`, 16) = 16 at the v1 defaults, per EN-ARCH-038, shared by
  both families across LIFs; scales with socket count, OI-L3-01) with states and transitions per §7.2. *Ref:* RFC 4861 §5.1, §7.3.2; RFC 1122 §2.3.2.1 (ARP cache validation). *Verify:* A (design bound) + T (CONF, TOPO-1, CS-ARP) at the bound and bound+1 (VER EN-VER-075 sweep); VT-CONF-L3-0180.
- **EN-L3-181** [MUST] When the table is full and a new entry is needed, L3 MUST evict, in order: (1) a STALE
  non-router entry with no pending queue, least recently used; (2) an INCOMPLETE entry with the most probes sent;
  never a static entry or an entry referenced by a default router. If none is evictable, resolution fails with
  `ST_NO_BUF` and the event is counted. *Ref:* RFC 4861 §11.1 (DoS via cache exhaustion); RFC 6583 §6 (prioritize entries, rate-limit creation); design. *Verify:* T (counter/IF-19 record check).
- **EN-L3-182** [MUST] Static entries MUST be configurable via MGT and never age, never be overwritten by received
  ARP/ND, and count against `L3.NBR_MAX`. *Ref:* RFC 1122 §2.3.2.1 (manual entries allowed); design. *Verify:* T (CONF, TOPO-1, CS-ARP); VT-CONF-L3-0182.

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

- **EN-L3-183** [MUST] L3 MUST implement the transitions of the state table above for both ND and ARP. *Ref:* RFC 4861 §7.3.2, §7.3.3, App. C; RFC 1122 §2.3.2.1. *Verify:* T (CONF, TOPO-1, CS-ARP); VT-CONF-L3-0183.
- **EN-L3-184** [MUST] Transport MUST be able to signal forward-progress reachability confirmation for a next hop
  (IF-04 `nbr_confirm(route_hint)`), which L3 uses as an upper-layer reachability hint. *Ref:* RFC 4861 §7.3.1. *Verify:* T (CONF, TOPO-1, CS-ARP); VT-CONF-L3-0184.
- **EN-L3-185** [MUST] Solicitations for an entry MUST NOT be sent more often than once per `L3.NBR_RETRANS_MS` per
  destination. *Ref:* RFC 1122 §2.3.2.1 (ARP flood prevention, max 1/s); RFC 4861 §7.2.2. *Verify:* T (counter/IF-19 record check).
- **EN-L3-186** [MAY] RFC 7048 UNREACHABLE state with exponential-backoff retransmission MAY be implemented
  (`L3.NBR_RFC7048`, default off). *Ref:* RFC 7048 §3. *Verify:* T (CONF, TOPO-1, CS-ARP); VT-CONF-L3-0186.
- **EN-L3-187** [MUST] The per-entry pending queue MUST be bounded (`L3.NBR_PENDING_Q_MAX`); on overflow the oldest
  queued datagram is dropped. *Ref:* RFC 1122 §2.3.2.2; RFC 4861 §7.2.2. *Verify:* A (design bound) + T (CONF, TOPO-1, CS-ARP) at the bound and bound+1 (VER EN-VER-075 sweep); VT-CONF-L3-0187.

### 7.3 ARP specifics

- **EN-L3-190** [MUST] L3 MUST implement ARP for Ethernet (hardware type 1, protocol 0x0800, HLEN 6, PLEN 4) and
  MUST discard ARP packets with other values. *Ref:* RFC 826; RFC 5227 §1.1. *Verify:* T (CONF, TOPO-1, CS-ARP); VT-CONF-L3-0190.
- **EN-L3-191** [MUST] ARP receive MUST follow the RFC 826 merge algorithm: if the sender IP is already in the table,
  update its MAC (subject to EN-L3-182 and the state table); if the target IP is one of our addresses on this LIF,
  create/update the sender entry and, for a request, send a unicast reply. Entries MUST NOT be created for ARP
  packets whose target is not us. *Ref:* RFC 826 "Packet Reception"; RFC 5227 §2.6. *Verify:* T (CONF, TOPO-1, CS-ARP); VT-CONF-L3-0191.
- **EN-L3-192** [MUST] Requests and replies whose sender MAC equals our own MAC, or whose sender IP is broadcast,
  multicast, or 0.0.0.0 (except ACD probes, §8.3), MUST NOT update the table. *Ref:* RFC 5227 §2.1.1, §2.4; RFC 1122 §3.2.1.3. *Verify:* T (CONF, TOPO-1, CS-ARP); VT-CONF-L3-0192.
- **EN-L3-193** [MUST] Any received ARP (request or reply) whose sender IP equals one of our addresses and whose
  sender MAC is not ours is an address conflict and MUST be handled per §8.3. *Ref:* RFC 5227 §2.4. *Verify:* T (CONF, TOPO-1, CS-ARP); VT-CONF-L3-0193.
- **EN-L3-194** [MUST] On assigning an IPv4 address, L3 MUST announce it with ANNOUNCE_NUM (2) ARP announcements
  ANNOUNCE_INTERVAL (2 s) apart. *Ref:* RFC 5227 §2.3. *Verify:* T (CONF, TOPO-1, CS-ARP); VT-CONF-L3-0194.
- **EN-L3-195** [MUST] Multicast and broadcast IPv4 destinations MUST NOT be resolved via ARP; they map to
  01:00:5e + low 23 bits and ff:ff:ff:ff:ff:ff respectively. *Ref:* RFC 1112 §6.4; RFC 1122 §3.3.6. *Verify:* T (CONF, TOPO-1, CS-ARP); VT-CONF-L3-0195.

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
  Neighbor Solicitation/Advertisement, Redirect processing, address resolution and NUD. *Ref:* RFC 4861 §2.3, §6.3, §7, §8; RFC 8504 §5.4. *Verify:* T (CONF, TOPO-4, CS-ND/MLD); VT-CONF-L3-0220.
- **EN-L3-221** [MUST] Every received ND message MUST be validated per RFC 4861 (IP Hop Limit 255, ICMP code 0,
  ICMP checksum, length, option lengths > 0, message-specific checks: RA source link-local, NS target not
  multicast, NA target not multicast, NA with S=1 not to multicast destination, Redirect from link-local
  current first-hop router). Invalid messages MUST be silently discarded. *Ref:* RFC 4861 §6.1.2, §7.1.1, §7.1.2, §8.1. *Verify:* T (CONF, TOPO-4, CS-ND/MLD); VT-CONF-L3-0221.
- **EN-L3-222** [MUST] ND messages that arrive in IPv6 fragments MUST be discarded (except Certification Path
  messages, which are not supported). *Ref:* RFC 6980 §5. *Verify:* T (CONF, TOPO-4, CS-ND/MLD); VT-CONF-L3-0222.
- **EN-L3-223** [MUST] NS for address resolution MUST be sent to the solicited-node multicast address of the
  target with a Source Link-Layer Address option (unless source is ::); NUD probes are unicast. *Ref:* RFC 4861 §7.2.2, §7.3.3. *Verify:* T (CONF, TOPO-4, CS-ND/MLD); VT-CONF-L3-0223.
- **EN-L3-224** [MUST] L3 MUST answer NS for any of its assigned (non-tentative) unicast or anycast addresses with an
  NA (S=1 when the NS source is not ::; O=1 for unicast, O=0 for anycast; R=0; TLLAO included when the NS was
  multicast). NS with source :: (DAD) is answered with an NA to ff02::1. *Ref:* RFC 4861 §7.2.4. *Verify:* T (CONF, TOPO-4, CS-ND/MLD); VT-CONF-L3-0224.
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
  present and differs or the entry is new. `L3.ACCEPT_REDIRECTS6` (default true) allows disabling. *Ref:* RFC 4861 §8.1, §8.3. *Verify:* T (CONF, TOPO-4, CS-ND/MLD); VT-CONF-L3-0227.
- **EN-L3-228** [MUST] Unknown ND options MUST be skipped silently; options with length 0 MUST cause the whole message
  to be discarded. *Ref:* RFC 4861 §4.6, §6.1, §7.1. *Verify:* T (CONF, TOPO-4, CS-ND/MLD); VT-CONF-L3-0228.
- **EN-L3-229** [MUST] Per-LIF counts of default routers (`L3.DEFRTR_MAX`, default 4), prefixes (`L3.PREFIX_MAX`,
  default 8), RDNSS servers (`L3.RDNSS_MAX`, default 3) and RIO routes (`L3.RIO_MAX`, default 4) MUST be bounded; new
  entries beyond the bound are ignored and counted (existing entries are refreshed normally). *Ref:* RFC 6583 §6; RFC 8106 §5.3.1 (bounded list, MAX_RDNSS); RFC 4191 §3.1 (route limits). *Verify:* A (design bound) + T (CONF, TOPO-4, CS-ND/MLD) at the bound and bound+1 (VER EN-VER-075 sweep); VT-CONF-L3-0229.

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
  DAD on it before use. *Ref:* RFC 4862 §5.3, §5.4. *Verify:* T (CONF, TOPO-4); VT-CONF-L3-0270.
- **EN-L3-271** [MUST] DAD MUST send `L3.DAD_TRANSMITS` (default 1) NS from :: to the solicited-node group of the
  tentative address, after joining that group, with a random delay in [0, MAX_RTR_SOLICITATION_DELAY=1 s] before
  the first NS on interface start; the address is a duplicate if an NA for it arrives, or an NS (from ::) for it
  arrives that is not a loopback of our own NS. *Ref:* RFC 4862 §5.1, §5.4.2, §5.4.3, §5.4.4. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-272** [SHOULD] L3 SHOULD include a Nonce option in DAD NS and use it to detect looped-back NS. *Ref:* RFC 7527 §4. *Verify:* T (CONF, TOPO-4); VT-CONF-L3-0272.
- **EN-L3-273** [MUST] Tentative addresses MUST NOT be used as a source (except :: for DAD/MLD) and MUST NOT
  accept packets other than NS/NA for that address. This is the default behavior; Optimistic DAD is an optional exception
  that is off by default (`L3.OPT_DAD`, EN-L3-278, OI-L3-14 closed). *Ref:* RFC 4862 §5.4; RFC 4429 §3 (optional). *Verify:* T (CONF, TOPO-4); VT-CONF-L3-0273.
- **EN-L3-274** [MUST] On DAD failure of a link-local address derived from EUI-64, IPv6 on that LIF MUST be disabled
  and MGT notified; with RFC 7217 IIDs, L3 MUST retry with DAD_Counter+1 up to IDGEN_RETRIES (3), then disable. *Ref:* RFC 4862 §5.4.5; RFC 7217 §6. *Verify:* T (counter/IF-19 record check).
- **EN-L3-275** [MUST] For each PIO with A=1, prefix length 64 (other lengths ignored for SLAAC on Ethernet), and
  preferred <= valid lifetime, L3 MUST form one address, apply the RFC 4862 §5.5.3(e) "two-hour rule" when
  updating the valid lifetime of an existing address, and MUST ignore PIOs for link-local prefixes. *Ref:* RFC 4862 §5.5.3; RFC 2464 §4 (/64 IID length). *Verify:* T (CONF, TOPO-4); VT-CONF-L3-0275.
- **EN-L3-276** [MUST] Deprecated addresses MUST remain usable for existing transport connections and incoming
  traffic, but MUST NOT be chosen as source for new connections when a preferred address is available; on address
  removal NET MUST emit IF-04 `addr_event(REMOVED)` and XPT aborts connections bound to it (spec/21 §12.6). *Ref:* RFC 4862 §5.5.4; RFC 6724 §5 Rule 3. *Verify:* T (counter/IF-19 record check).
- **EN-L3-277** [MUST] Static IPv6 addresses configured via MGT MUST also undergo DAD. *Ref:* RFC 4862 §5.4. *Verify:* T (CONF, TOPO-4); VT-CONF-L3-0277.
- **EN-L3-278** [MAY] L3 MAY support Optimistic DAD (RFC 4429) to shorten boot-to-usable time by about one second
  (Project Lead ruling OI-L3-14, 2026-12-04). It is a runtime parameter, `L3.OPT_DAD`, **default off**, per LIF, effective for
  addresses formed after the change; it is not a build tag. With `L3.OPT_DAD` off every address follows EN-L3-273 exactly,
  and no Optimistic state, behavior or counter is reachable. *Ref:* RFC 4429 §3.3 (a host MAY configure an Optimistic
  Address); RFC 4862 §5.4; design (Project Lead ruling, OI-L3-14). *Verify:* T (CONF, TOPO-4): default configuration never uses a
  tentative address as source; VT-CONF-L3-0278.
- **EN-L3-279** [MUST] When `L3.OPT_DAD` is on (EN-L3-278), NET MUST apply all of the following. (a) Eligibility: only SLAAC
  global addresses with an RFC 7217 interface identifier (EN-L3-143), and only while the on-link router's link-layer address is
  known (a neighbor entry or an RA with a Source Link-Layer Address option); link-local, static, DHCPv6, EUI-64-derived and
  shared addresses (`L3.SHARED_IP` = ON, §17) always use standard DAD. (b) The address is flagged Optimistic, is usable as a
  source at once, and DAD still runs as in EN-L3-271 without the initial random delay. (c) The address MUST NOT be the source
  of a Neighbor Solicitation, MUST NOT appear with a Source Link-Layer Address option in an RS, NS or NA, and when a unicast
  packet from it needs address resolution NET MUST NOT resolve from it (send via the default router or hold until DAD
  ends). (d) NA replies for it to unicast NS MUST have the Override flag cleared; an NS from `::` for it MUST NOT be answered and
  marks the address a duplicate. (e) On DAD failure the address is removed, IF-04 `addr_event(REMOVED)` is issued so that XPT
  aborts connections bound to it (spec/21 §12.6), IF-19 0x2003 is raised and `OPTDAD_FAIL` counts. (f) Before the address is
  used NET has published it to PSW as for any tentative address (EN-L3-629 (b)). IF-06 `addr_change` and the address snapshot
  carry the Optimistic flag. *Ref:* RFC 4429 §3.2, §3.3; RFC 4862 §5.4.2, §5.4.3, §5.4.5; RFC 7217 §5; EN-L3-629. *Verify:* T (CONF,
  TOPO-4): per-rule wire checks; a forged duplicate removes the address and resets a connection that used it; ineligible address
  kinds show no Optimistic use; VT-CONF-L3-0279.

### 8.2 IPv4 static configuration

- **EN-L3-280** [MUST] Each LIF MUST support at least one statically configured IPv4 address/prefix and default
  gateway; `L3.IPV4_ADDR_MAX` (default 2) addresses per LIF. *Ref:* RFC 1122 §3.3.1.1, §3.3.1.6; design. *Verify:* T (CONF, TOPO-4); VT-CONF-L3-0280.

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
  default true. *Ref:* RFC 5227 §2.1; RFC 2131 §2.2, §4.4.1 (SHOULD probe). *Verify:* T (CONF, TOPO-4); VT-CONF-L3-0285.
- **EN-L3-286** [MUST] After MAX_CONFLICTS (10) conflicts, further probe attempts MUST be rate limited to one per
  RATE_LIMIT_INTERVAL (60 s). *Ref:* RFC 5227 §2.1.1. *Verify:* T (CONF, TOPO-4); VT-CONF-L3-0286.
- **EN-L3-287** [MUST] Conflict defense in BOUND state MUST follow the table (defend once per DEFEND_INTERVAL,
  `L3.ACD_POLICY` = DEFEND_ONCE (default) | ALWAYS_DEFEND (static addresses) | GIVE_UP). *Ref:* RFC 5227 §2.4. *Verify:* T (CONF, TOPO-4); VT-CONF-L3-0287.

### 8.4 IPv4 link-local addressing (RFC 3927; SHOULD, only when DHCPv4 fails)

Project Lead ruling OI-L3-11 (2026-12-04): IPv4 link-local addressing is SHOULD and is used only when DHCPv4 fails; the
169.254/16 address is dropped as soon as DHCPv4 succeeds. The claim and defend machinery is the ACD of §8.3 with the RFC 3927
timing constants, which equal the RFC 5227 constants of that table. One state machine runs per LIF:

| State | Event | Action | Next |
|---|---|---|---|
| LL_OFF | DHCPv4 client enabled, no static IPv4 address, link up, and no validated lease within `L3.IPV4LL_DHCP_WAIT_S` of the first DISCOVER / REBOOTING REQUEST (the DHCPv4 client keeps running, EN-L3-295) | pick candidate (EN-L3-291); wait rand(0, PROBE_WAIT = 1 s) | LL_PROBING |
| LL_PROBING | timer, probes < PROBE_NUM (3) | ARP Probe (spa = 0, tpa = candidate), next in rand(PROBE_MIN = 1, PROBE_MAX = 2 s) | LL_PROBING |
| LL_PROBING | ARP with spa == candidate, or foreign Probe with tpa == candidate, before ANNOUNCE_WAIT (2 s) after the last probe | conflicts++; pick a new candidate; after MAX_CONFLICTS (10) at most one new candidate per RATE_LIMIT_INTERVAL (60 s) | LL_PROBING |
| LL_PROBING | ANNOUNCE_WAIT (2 s) after the last probe, no conflict | bind: IF-04 `addr_event(ADDED)`, IF-06 `addr_change` origin `LL`, on-link route 169.254/16 (EN-L3-294), first ARP announcement | LL_ANNOUNCING |
| LL_ANNOUNCING | ANNOUNCE_NUM (2) announcements, ANNOUNCE_INTERVAL (2 s) apart | store candidate (EN-L3-296) | LL_BOUND |
| LL_BOUND / LL_ANNOUNCING | conflicting ARP (spa == ours, sha != ours), none within DEFEND_INTERVAL (10 s) | broadcast one announcement (defend), record time | same |
| LL_BOUND / LL_ANNOUNCING | second conflicting ARP within DEFEND_INTERVAL | reset connections on the address (IF-04 `addr_event(REMOVED)`), remove address and route, pick a new candidate | LL_PROBING |
| any LL state | DHCPv4 reaches BOUND (lease validated, ACD of §8.3 ok) | remove the LL address and route, IF-04 `addr_event(REMOVED)`, cancel LL timers (EN-L3-295) | LL_OFF |
| any LL state | link down, static IPv4 address configured, DHCPv4 DISABLE, or `L3.IPV4LL_ENABLE` off | remove address and route as above; keep the stored candidate | LL_OFF |

```
ll_candidate(lif, attempt):                       // EN-L3-291
  if attempt == 0 and stored_candidate(lif): return stored_candidate(lif)
  n = PRF(secret = rfc7217_secret, MAC_dev, lif, attempt) mod (254*256)    // 169.254.1.0 .. 169.254.254.255
  return 169.254.0.0 + 256 + n
```

- **EN-L3-290** [SHOULD] L3 SHOULD implement IPv4 link-local autoconfiguration per RFC 3927, controlled by
  `L3.IPV4LL_ENABLE` (runtime, per LIF, default true), and use it only when the DHCPv4 client of the LIF has failed to obtain a
  lease (EN-L3-295). If it is implemented, EN-L3-291 to EN-L3-297 are mandatory. It is never used while a static IPv4 address is
  configured on the LIF or while DHCPv4 is disabled, and NET never claims a link-local address on behalf of the host for a
  shared address (`L3.SHARED_ADDR_MASTER`, §17.2). *Ref:* RFC 3927 §1.9, §2; Project Lead ruling OI-L3-11; design. *Verify:* T
  (CONF, TOPO-4, CS-DHCPv4): no DHCP server: a 169.254/16 address is configured after about `L3.IPV4LL_DHCP_WAIT_S` plus the claim time; with a
  static address, or with the parameter off, none is; VT-CONF-L3-0290.
- **EN-L3-291** [MUST] Candidate selection MUST use the range 169.254.1.0 to 169.254.254.255 inclusive (the first and last 256
  addresses are never selected), derived from a keyed PRF over the RFC 7217 secret of SEC (IF-12), `MAC_dev` and the LIF so that
  different devices generate different sequences and the sequence does not expose the MAC; the first candidate after a boot is
  the stored one when NET has it (EN-L3-296). Candidates are never taken from the real-time clock or from any value identical in
  every device. *Ref:* RFC 3927 §2.1; RFC 7217 §5 (secret); EN-L3-530. *Verify:* I + T (statistical, TOPO-4): 1000 candidate sequences
  from devices with different secrets are in range and have no systematic collision; VT-CONF-L3-0291.
- **EN-L3-292** [MUST] Claiming MUST follow the table: ARP Probes with sender IP 0.0.0.0 and the device MAC, after rand(0, 1 s),
  PROBE_NUM = 3 probes spaced rand(1, 2 s), claim success ANNOUNCE_WAIT = 2 s after the last probe with no conflicting ARP
  packet (any ARP with spa == candidate, or a foreign Probe for the candidate) and then ANNOUNCE_NUM = 2 ARP announcements
  (spa = tpa = address) ANNOUNCE_INTERVAL = 2 s apart. Worst case from start to BOUND: 1 + 2 x 2 + 2 + 2 = 9 s; best case 3 s.
  The probing of §8.3 runs for LL addresses whatever `L3.ACD_ENABLE` says (RFC 3927 requires it), and the candidate is
  published to PSW before the first Probe (EN-L3-629 (b)). *Ref:* RFC 3927 §2.2, §2.2.1, §2.4; RFC 5227 §2.1.1; EN-L3-629.
  *Verify:* T (CONF, TOPO-4) + BLK (IF-30 timeline): probe and announcement counts and spacing within the stated bounds; a
  conflicting ARP before the end of ANNOUNCE_WAIT forces a new candidate; VT-CONF-L3-0292.
- **EN-L3-293** [MUST] After MAX_CONFLICTS (10) conflicts while acquiring, NET MUST probe no more than one new candidate per
  RATE_LIMIT_INTERVAL (60 s). In LL_BOUND and LL_ANNOUNCING NET MUST NOT ignore a conflicting ARP packet (request or reply with
  spa == our address and a different sha): the first within DEFEND_INTERVAL (10 s) is answered with one broadcast announcement
  (defend, the RFC 3927 §2.5 option (b), chosen to keep connections); a second within DEFEND_INTERVAL makes NET reset the
  connections on the address, cease using it and select a new candidate. `L3.ACD_POLICY` GIVE_UP (EN-L3-287) selects the §2.5
  option (a): configure a new candidate at the first conflict. *Ref:* RFC 3927 §2.2.1, §2.5; RFC 5227 §2.1.1, §2.4. *Verify:* T
  (CONF, TOPO-4): first conflict yields one announcement and no state change; second within 10 s removes the address; 11th
  conflict spaces candidates by 60 s; VT-CONF-L3-0293.
- **EN-L3-294** [MUST] Forwarding and address rules for 169.254/16: (a) all ARP packets (replies as well as requests) whose
  sender IP is a link-local address MUST be sent with a link-layer broadcast destination; (b) a destination in 169.254/16
  (except 169.254.255.255) MUST be resolved by ARP and sent directly on the LIF, whether the LIF holds a link-local or a
  routable address, and MUST NOT be sent to a router; the route entry is origin `LL`, on-link, never subnetted (a /16 only), and
  EN-L3-340/341 lookups for 169.254/16 never select a gateway; (c) a datagram with a link-local source and a routable
  destination is sent only when no routable source exists on the LIF and then also directly on-link, never to a router; (d) a
  datagram with a link-local source or destination is never forwarded (NET is not a router) and IF-04 `tx` to 169.254/16 without
  an explicit LIF fails with `ST_INVAL` when more than one LIF could carry it (as EN-L3-145 for IPv6); (e) a source in 169.254/16
  is not a martian under EN-L3-055 on a LIF that holds, or may claim, a link-local address; (f) when a routable address is
  also present it is preferred as source for new communications (EN-L3-360 with RFC 3927 §2.6.1). *Ref:* RFC 3927 §2.5, §2.6.1,
  §2.6.2, §2.7, §2.8; RFC 1122 §3.3.1; RFC 6890. *Verify:* T (CONF, TOPO-1/4): captured ARP replies for a link-local address
  are broadcast; a gateway is never the next hop for 169.254/16; VT-CONF-L3-0294.
- **EN-L3-295** [MUST] DHCPv4 interaction. The DHCPv4 client is not altered by link-local state (RFC 3927 §2.11): it keeps
  sending DISCOVER / REQUEST as in §11.1 with its normal retransmission and never unconfigures or delays a lease because an LL
  address exists. "DHCPv4 fails" means that no lease has been validated by `L3.IPV4LL_DHCP_WAIT_S` (default 60 s, range
  15-300) after the first DISCOVER (or, with a stored lease, after the INIT-REBOOT REQUEST), or that a bound lease expired
  without a replacement for that long. When the client reaches BOUND (lease validated, ACD ok), NET MUST remove the
  link-local address and its route at that moment, issue `addr_event(REMOVED)` so that XPT resets connections still bound to
  it (spec/21 §12.6, RFC 3927 §2.5 "SHOULD actively attempt to reset"), and stop the LL timers; an ACK that fails ACD stays in
  CHECKING and leaves the LL address in place. DHCP-assigned addresses in 169.254/16 are not accepted (EN-L3-390 treats them
  as an invalid lease). *Ref:* RFC 3927 §1.9, §2.6.1, §2.11; RFC 2131 §3.1; RFC 2131 §2.2; design (ruling OI-L3-11). *Verify:* T
  (CONF, TOPO-4, CS-DHCPv4): DHCP server appears after the LL address is bound: lease taken, LL address removed at BOUND, a
  connection on it reset, no DHCP retransmission timing changed; VT-CONF-L3-0295.
- **EN-L3-296** [SHOULD] When NET has persistent storage through MGT (IF-24, OI-L3-08) it SHOULD restore the last bound
  link-local candidate as the first candidate after a boot, and MUST NOT depend on it (volatile otherwise). *Ref:* RFC 3927
  §2.1. *Verify:* T (CONF, TOPO-4): after a restart the same candidate is probed first; VT-CONF-L3-0296.
- **EN-L3-297** [MUST] An address with origin `LL` MUST be reported through IF-06 `addr_change`, IF-04 `addr_event`, the
  address snapshot (origin LL) and IF-19 0x2002; conflicts raise IF-19 0x2004; counters `IPV4LL_CLAIMS`, `IPV4LL_CONFLICTS`,
  `IPV4LL_DROPPED_DHCP` are kept per LIF. **Timer budget:** IPv4 link-local uses no new IF-17 timer: probe, announce, defend
  and rate-limit deadlines are entries of the existing ACD class timer list, and the `L3.IPV4LL_DHCP_WAIT_S` deadline is an
  entry of the LIF's DHCPv4 timer (EN-L3-027). `L3.TMR_MAX` and `TMR_CAP` do not change. *Ref:* RFC 3927 §2.2, §2.5; ARCH 00
  EN-ARCH-023; EN-L3-026, EN-L3-027. *Verify:* T + BLK (IF-17 monitor): concurrent NET timers <= `L3.TMR_MAX` during an IPv4LL
  claim with DHCP retransmissions running; VT-CONF-L3-0297.

## 9. Routing table, destination cache, source address selection

### 9.1 Routing table (host)

Entry: { lif, family, prefix, prefix_len, gateway (or ON_LINK), metric, origin (STATIC | DHCP | RA_PIO | RA_DEFRTR |
RA_RIO | DHCP_OPT121), preference (IPv6 High/Med/Low), expiry }.

- **EN-L3-340** [MUST] L3 MUST maintain a routing table of at most `L3.ROUTE_MAX` entries (default 16) per device,
  populated from static config, DHCPv4 (Router option 3, Classless Static Route option 121), RA PIO with L=1
  (on-link prefixes), RA default routers, and optionally RA RIO. *Ref:* RFC 1122 §3.3.1; RFC 4861 §5.1, §6.3.4; RFC 3442; RFC 4191. *Verify:* A (design bound) + T (CONF/DEV, TOPO-1/2) at the bound and bound+1 (VER EN-VER-075 sweep); VT-CONF-L3-0340.
- **EN-L3-341** [MUST] Next-hop determination MUST use longest-prefix match, then lowest metric, then (IPv6) router
  preference and reachability; for IPv6 default routers L3 MUST prefer routers that are not known unreachable
  and round-robin over unreachable ones. *Ref:* RFC 1122 §3.3.1.1-§3.3.1.4; RFC 4861 §5.2, §6.3.6; RFC 4191 §3.2. *Verify:* T (CONF/DEV, TOPO-1/2); VT-CONF-L3-0341.
- **EN-L3-342** [MUST] L3 MUST implement the strong host model: a datagram is accepted only on the LIF that owns its
  destination address, and is sent only on the LIF that owns its source address. *Ref:* RFC 1122 §3.3.4.2 (strong ES model); RFC 8028 §3. *Verify:* T (CONF/DEV, TOPO-1/2); VT-CONF-L3-0342.
- **EN-L3-343** [MUST] When DHCPv4 option 121 is present, L3 MUST ignore option 3 (Router) and use the option 121
  routes (including its default route, if any). *Ref:* RFC 3442 p.5. *Verify:* T (CONF/DEV, TOPO-1/2); VT-CONF-L3-0343.
- **EN-L3-344** [MUST] IPv6 destinations matching no on-link prefix and with no default router MUST fail with
  `ST_UNREACH` (not be assumed on-link). *Ref:* RFC 4943; RFC 4861 §5.2. *Verify:* T (CONF/DEV, TOPO-1/2); VT-CONF-L3-0344.
- **EN-L3-345** [SHOULD] When multiple IPv6 default routers advertise different prefixes, L3 SHOULD select the next
  hop whose RA advertised the prefix of the chosen source address. *Ref:* RFC 8028 §3.2. *Verify:* T (CONF/DEV, TOPO-1/2); VT-CONF-L3-0345.

Next-hop pseudocode:

```
route_query(dst, src_hint):
  dc = destcache_lookup(dst, zone)
  if dc and dc.valid and (src_hint == ANY or dc.src == src_hint): return dc
  if dst is link-local or multicast: nh = dst; lif = zone_or_fail
  elif dst in 169.254/16 (not 169.254.255.255): nh = dst; lif = lif_or_fail   // EN-L3-294: on-link only, never a gateway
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
  flag}. Entries referenced by active connections (`refcount > 0`) MUST NOT be evicted; others are LRU-evicted. *Ref:* RFC 4861 §5.1, §5.2; RFC 1191 §5; RFC 8201 §5.2. *Verify:* T (CONF/DEV, TOPO-1/2); VT-CONF-L3-0350.
- **EN-L3-351** [MUST] Destination-cache entries MUST be invalidated on route change, redirect, neighbor deletion
  of a router, and address removal; transport handles via `route_hint` MUST then revalidate. *Ref:* RFC 4861 §5.2, §8.3; RFC 1122 §3.3.1.2. *Verify:* T (CONF/DEV, TOPO-1/2); VT-CONF-L3-0351.
- **EN-L3-352** [MUST] ICMPv4 Redirects (code 0, 1) MUST be accepted only from the current first-hop gateway for
  that destination and only if the new gateway is on-link; they update the destination cache. `L3.ACCEPT_REDIRECTS4`
  default true. L3 MUST NOT send Redirects. *Ref:* RFC 1122 §3.2.2.2, §3.3.1.2; RFC 1812 §5.2.7.2 (host never sends). *Verify:* T (CONF/DEV, TOPO-1/2); VT-CONF-L3-0352.

### 9.3 Source address selection

- **EN-L3-360** [MUST] For IPv6 (and IPv4 where applicable via the IPv4-mapped policy rows), source selection MUST
  apply RFC 6724 §5 rules 1-8 (same address, scope, avoid deprecated, home address n/a, outgoing interface, matching
  label, prefer temporary per `L3.IPV6_TEMPADDR`, longest matching prefix). *Ref:* RFC 6724 §5. *Verify:* T (CONF/DEV, TOPO-1/2); VT-CONF-L3-0360.
- **EN-L3-361** [MUST] Destination ordering (RFC 6724 §6) MUST be applied by NET to every IF-05 `resolve` result
  (including literal addresses), using the default policy table of RFC 6724 §2.1, configurable via MGT. *Ref:* RFC 6724 §2.1, §6; RFC 8305 §4. *Verify:* T (CONF/DEV, TOPO-1/2); VT-CONF-L3-0361.

## 10. ICMPv4, ICMPv6 and Path MTU Discovery

### 10.1 ICMPv4

- **EN-L3-300** [MUST] L3 MUST implement ICMPv4 Echo Reply in response to Echo Request addressed to its unicast
  address, returning the identical data and identifier/sequence. `L3.ICMP_ECHO_ENABLE` default true. *Ref:* RFC 792; RFC 1122 §3.2.2.6. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0300.
- **EN-L3-301** [SHOULD] Echo Requests sent to broadcast or multicast addresses SHOULD be silently discarded
  (`L3.ICMP_ECHO_BCAST` default false). *Ref:* RFC 1122 §3.2.2.6 (MAY ignore); RFC 2644 (smurf). *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0301.
- **EN-L3-302** [MUST] L3 MUST generate Destination Unreachable codes 2 (protocol) and 3 (port, on behalf of UDP via
  transport request), and Time Exceeded code 1 (reassembly). It MUST NOT generate Source Quench, Redirect, Router
  Advertisement or deprecated types (Information/Address Mask). *Ref:* RFC 1122 §3.2.2.1, §3.2.2.4; RFC 6633 §3 (Source Quench deprecated); RFC 6918. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0302.
- **EN-L3-303** [MUST] L3 MUST NOT send an ICMP error in response to: an ICMP error, a datagram to a broadcast or
  multicast address (except Parameter Problem/PTB rules for IPv6, §10.2), a link-layer broadcast, a non-initial
  fragment, or a datagram whose source does not identify a single host. *Ref:* RFC 1122 §3.2.2; RFC 1812 §4.3.2.7. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0303.
- **EN-L3-304** [MUST] ICMPv4 errors MUST include the IP header and at least the first 8 bytes of the offending
  datagram, and SHOULD include as much as fits in 576 bytes total. *Ref:* RFC 792; RFC 1812 §4.3.2.3; RFC 1122 §3.2.2. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0304.
- **EN-L3-305** [MUST] ICMP error generation (v4 and v6) MUST be rate-limited by a token bucket
  (`L3.ICMP_ERR_RATE`, default 100/s burst 10, per device; and per-destination `L3.ICMP_ERR_RATE_DST` default 10/s). *Ref:* RFC 1812 §4.3.2.8; RFC 4443 §2.4(f). *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0305.
- **EN-L3-306** [MUST] Received ICMPv4 errors (Dest Unreachable, Time Exceeded, Parameter Problem) MUST be matched to
  the transport flow using the quoted header and passed to transport via IF-04 `icmp_ind`; unknown types MUST be
  silently discarded. Received Source Quench MUST be ignored. *Ref:* RFC 1122 §3.2.2, §3.2.2.3, §4.2.3.9; RFC 6633 §3. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0306.
- **EN-L3-307** [MAY] RFC 4884 extended ICMP (multi-part) MAY be parsed (`L3.ICMP_RFC4884`, default off). *Ref:* RFC 4884 §5. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0307.
- **EN-L3-308** [MUST] Matching of a received ICMP error to a flow (EN-L3-306, EN-L3-009) MUST use only the quoted original datagram, never RFC 4884 extension objects. *Ref:* RFC 4884 §5. *Verify:* T: ICMP errors with and without extensions map to the same flow.

### 10.2 ICMPv6

- **EN-L3-310** [MUST] L3 MUST implement all ICMPv6 error and informational messages required of hosts: Destination
  Unreachable (receive codes 0-6; generate code 4 port unreachable on XPT request), Packet Too Big (receive),
  Time Exceeded code 1 (generate), Parameter Problem codes 0-3 (generate/receive), Echo Request/Reply. *Ref:* RFC 4443 §3, §4; RFC 8504 §5.2. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0310.
- **EN-L3-311** [MUST] L3 MUST NOT generate ICMPv6 errors in response to: ICMPv6 errors or redirects, packets to
  multicast destinations (except PTB, and Parameter Problem code 2 for unrecognized option with high bits 10), link-layer
  multicast/broadcast (same exceptions), or packets whose source is unspecified, multicast or anycast. *Ref:* RFC 4443 §2.4(e). *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0311.
- **EN-L3-312** [MUST] ICMPv6 errors MUST include as much of the invoking packet as fits without the error exceeding
  1280 bytes. *Ref:* RFC 4443 §2.4(c). *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0312.
- **EN-L3-313** [MUST] Unknown ICMPv6 error types MUST be passed to transport as a generic error; unknown
  informational types MUST be silently discarded. *Ref:* RFC 4443 §2.4(a),(b). *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0313.
- **EN-L3-314** [MUST] Echo Requests to a unicast address MUST be answered (`L3.ICMP6_ECHO_ENABLE` default true);
  to a multicast address, answered only if `L3.ICMP6_ECHO_MCAST` (default false). *Ref:* RFC 4443 §4.2; RFC 8504 §5.2. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0314.
- **EN-L3-315** [MUST] The ICMPv6 checksum including the pseudo-header MUST be verified on receive and computed on
  transmit. *Ref:* RFC 4443 §2.3; RFC 8200 §8.1. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0315.

### 10.3 Path MTU discovery (L3 part)

The PMTU estimate lives in the destination cache; transport consumes it (MSS clamp, PLPMTUD, spec/21 §9).

- **EN-L3-320** [MUST] L3 MUST implement classical PMTUD for IPv4 and IPv6: on a valid Packet Too Big / Frag Needed
  (code 4) message, the destination-cache PMTU MUST be reduced to the reported MTU (never increased by an ICMP),
  floored at `L3.PMTU_MIN4` = 576 (IPv4; approved deviation from RFC 1191's 68-byte minimum, EN-L3-322) and
  `L3.PMTU_MIN6` = 1280 (IPv6, RFC 8200). *Ref:* RFC 1191 §3, §6.1; RFC 8201 §4, §5; RFC 8200 §5. *Verify:* T: a PTB reporting 200 sets IPv4 PMTU to 576 and IPv6 PMTU to 1280; a PTB reporting 1400 reduces a 1500 PMTU to 1400.
- **EN-L3-321** [MUST] An ICMPv4 Frag Needed with Next-Hop MTU = 0 MUST be handled using the RFC 1191 plateau table
  (next lower plateau below the quoted Total Length). *Ref:* RFC 1191 §5, §7. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0321.
- **EN-L3-322** [MUST] PTB messages MUST be validated before use: quoted source is ours, quoted flow matches an
  existing transport flow (transport validates TCP sequence numbers, spec/21), and reported MTU < current PMTU.
  PMTU MUST NOT be reduced below `L3.PMTU_MIN4`; a smaller report sets PMTU to `L3.PMTU_MIN4` and clears DF for that
  destination only if transport permits (UDP), otherwise relies on PLPMTUD. *Ref:* RFC 5927 §7; RFC 8201 §5.2, §6; RFC 1191 §6.1 (68-byte min). *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0322.
- **EN-L3-323** [MUST] A reduced PMTU MUST be aged: L3 MUST attempt an increase (reset to link MTU) no sooner than
  `L3.PMTU_AGE_S` (default 600 s) after the last reduction. *Ref:* RFC 1191 §6.3; RFC 8201 §4. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0323.
- **EN-L3-324** [MUST] PMTU changes MUST be signaled to transport for all flows using the destination
  (IF-04 `icmp_ind(PKT_TOO_BIG)`). *Ref:* RFC 1191 §6.2; RFC 8201 §5.2. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0324.

### 10.4 Error delivery to transport

- **EN-L3-330** [MUST] L3 MUST map ICMP errors to `IcmpInd.kind` and set `IcmpInd.hard`: Dest Unreachable
  net/host/proto/port (v4 codes 0,1,2,3; v6 codes 0,3,4) and Time Exceeded are soft for established TCP (spec/21),
  Parameter Problem and admin-prohibited are reported with their codes for transport policy. *Ref:* RFC 1122 §3.2.2.1, §4.2.3.9; RFC 5461 §4; RFC 4443 §3.1. *Verify:* T (CONF, TOPO-1/3, CS-ICMP); VT-CONF-L3-0330.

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
| SELECTING | retrans timer | rebroadcast DISCOVER, backoff; if `L3.IPV4LL_DHCP_WAIT_S` has elapsed without a lease, start IPv4 link-local (§8.4, EN-L3-295); DHCP continues | SELECTING |
| REQUESTING | ACK | validate (§11.2), start ACD | CHECKING |
| REQUESTING | NAK | discard offer | INIT |
| REQUESTING | retrans exhausted (`L3.DHCP4_REQ_RETRIES` = 4) | - | INIT |
| CHECKING | ACD conflict | DECLINE, wait 10 s | INIT |
| CHECKING | ACD ok | configure address, routes, DNS, MTU; set T1/T2/lease timers; persist lease (if NVM, OI-L3-08); remove any IPv4 link-local address (EN-L3-295) | BOUND |
| BOUND | T1 | unicast REQUEST (ciaddr set) | RENEWING |
| RENEWING | ACK | update lease | BOUND |
| RENEWING | T2 | broadcast REQUEST | REBINDING |
| REBINDING | lease expiry | remove address (IF-04 addr_event REMOVED, IF-06 addr_change lease_lost) | INIT |
| RENEWING/REBINDING | NAK | remove address | INIT |
| any bound-like | link up after down | REQUEST w/o server-id (INIT-REBOOT) | REBOOTING |
| BOUND | admin release | unicast RELEASE | (idle) |

- **EN-L3-380** [MUST] The DHCPv4 client MUST implement the RFC 2131 client state machine as above, including
  INIT-REBOOT for a remembered lease. *Ref:* RFC 2131 §4.4, Fig. 5. *Verify:* T (CONF, TOPO-4, CS-DHCPv4); VT-CONF-L3-0380.
- **EN-L3-381** [MUST] Retransmission MUST use an initial timeout of 4 s doubling up to 64 s, each randomized by
  +/-1 s; in RENEWING/REBINDING, retransmit at half the remaining time to T2/lease expiry, minimum 60 s. *Ref:* RFC 2131 §4.1, §4.4.5. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-382** [MUST] `xid` MUST be generated from the SEC RNG per transaction; responses with mismatched xid or
  chaddr MUST be discarded. *Ref:* RFC 2131 §4.1, §4.4.1; RFC 5452-style spoof resistance (design). *Verify:* T (CONF, TOPO-4, CS-DHCPv4); VT-CONF-L3-0382.
- **EN-L3-383** [MUST] T1 defaults to 0.5 x lease and T2 to 0.875 x lease when options 58/59 are absent; if
  T1 >= T2 or T2 >= lease, the defaults MUST be used. *Ref:* RFC 2131 §4.4.5. *Verify:* T (CONF, TOPO-4, CS-DHCPv4); VT-CONF-L3-0383.
- **EN-L3-384** [MUST] The client MUST send a Client Identifier (option 61) of type 255 (IAID + DUID) using the same
  DUID as DHCPv6, and MUST accept replies echoing it. *Ref:* RFC 4361 §6.1; RFC 6842 §3. *Verify:* T (CONF, TOPO-4, CS-DHCPv4); VT-CONF-L3-0384.
- **EN-L3-385** [MUST] The Parameter Request List (option 55) MUST include 1, 3, 6, 15, 26, 28, 51, 54, 58, 59, 119,
  121; and 108 when IPv6 is enabled and `L3.DHCP4_V6ONLY` is true. *Ref:* RFC 2132 §3.3, §3.5, §3.8, §3.17, §5.1, §5.3, §9.3, §9.11, §9.12; RFC 3397 (opt 119); RFC 3442 (opt 121); RFC 8925 (opt 108). *Verify:* T (CONF, TOPO-4, CS-DHCPv4); VT-CONF-L3-0385.
- **EN-L3-386** [MUST] The broadcast flag MUST be 0 (the device can receive unicast IP before configuration); the
  device MUST accept unicast DHCPOFFER/ACK to its chaddr with yiaddr as destination before the address is bound. *Ref:* RFC 2131 §4.1, §3.1 item 3; RFC 1542 §3.1.1. *Verify:* T (CONF, TOPO-4, CS-DHCPv4); VT-CONF-L3-0386.
- **EN-L3-387** [MUST] MTU option 26 MUST be applied as the LIF IPv4 MTU only if 576 <= value <= MAC link MTU. *Ref:* RFC 2132 §5.1 (min 68); RFC 1122 §3.3.3 (576); design (floor). *Verify:* T (CONF, TOPO-4, CS-DHCPv4); VT-CONF-L3-0387.
- **EN-L3-388** [MAY] The anonymity profile MAY be enabled (`L3.DHCP_ANON`, default off). *Ref:* RFC 7844 §3. *Verify:* T (CONF, TOPO-4, CS-DHCPv4); VT-CONF-L3-0388.
- **EN-L3-389** [MUST] DHCPv4 MUST run over a reserved internal UDP endpoint on port 68 (EN-L3-503) and MUST
  validate that responses come from port 67. *Ref:* RFC 2131 §4.1. *Verify:* T (CONF, TOPO-4, CS-DHCPv4); VT-CONF-L3-0389.

### 11.2 Lease validation

- **EN-L3-390** [MUST] An ACK MUST be rejected (treated as NAK-less failure, DECLINE not sent) if yiaddr is 0.0.0.0,
  broadcast, multicast, loopback, in 169.254/16 (EN-L3-295), or the subnet mask is non-contiguous, or the lease time option is absent. *Ref:* RFC 2131 §4.3.1 (server MUST include lease time); RFC 1122 §3.3.1.1 / §3.2.1.3; design. *Verify:* T (CONF, TOPO-4, CS-DHCPv4); VT-CONF-L3-0390.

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
  (RT = 2*RTprev + RAND*RTprev, RAND in [-0.1, +0.1], bounded by MRT/MRC/MRD). *Ref:* RFC 8415 §15, §18.2, §7.6. *Verify:* T (CONF, TOPO-4, CS-DHCPv6); FEAT_DHCP6 builds; VT-CONF-L3-0420.
- **EN-L3-421** [MUST] [FEAT_DHCP6] Messages MUST be sent from the link-local address to ff02::1:2 UDP port 547, listening on 546;
  transaction IDs MUST be random per transaction (SEC RNG). *Ref:* RFC 8415 §7.1, §7.2, §8, §16.1. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-422** [MUST] [FEAT_DHCP6] The client MUST use a DUID stable across reboots: DUID-LL from the factory MAC by default
  (`L3.DUID_TYPE` = LL | UUID | EN), shared with DHCPv4 (EN-L3-384). In SHARED-MAC modes `L3.DUID_TYPE` defaults to UUID (EN-L3-611). *Ref:* RFC 8415 §11.4, §11.5; RFC 4361 §6.1. *Verify:* T (CONF, TOPO-4, CS-DHCPv6); FEAT_DHCP6 builds; VT-CONF-L3-0422.
- **EN-L3-423** [MUST] [FEAT_DHCP6] The client MUST request (Option Request Option) DNS Recursive Name Server (23), Domain Search
  List (24), SOL_MAX_RT (82), INF_MAX_RT (83) and Information Refresh Time (32, stateless only). *Ref:* RFC 8415 §21.7, §21.23, §21.24, §21.25; RFC 3646 §3, §4. *Verify:* T (CONF, TOPO-4, CS-DHCPv6); FEAT_DHCP6 builds; VT-CONF-L3-0423.
- **EN-L3-424** [MUST] [FEAT_DHCP6] Addresses from IA_NA MUST be subject to DAD and installed as /128 (on-link determination from
  RA PIO only). *Ref:* RFC 8415 §18.2.10.1; RFC 5942 §4. *Verify:* T (CONF, TOPO-4, CS-DHCPv6); FEAT_DHCP6 builds; VT-CONF-L3-0424.
- **EN-L3-425** [MUST] [FEAT_DHCP6] DHCPv6 Reconfigure is out of v1 (Project Lead ruling OI-L3-15, 2026-12-04). The client MUST
  ignore every Reconfigure message (message type 10) it receives on UDP/546, whether or not it carries an Authentication
  option: no Renew, Rebind or Information-request is triggered, no state changes, no reply is sent, and each message is
  counted (`DHCP6_RECONF_IGN` per LIF, attributed to drop code 0x1016 until IFC assigns a dedicated code, EN-L3-562). Reconfigure
  Key authentication (RKAP) is not implemented. Renew and Rebind keep their T1/T2 timing (EN-L3-420). *Ref:* RFC 8415 §18.2.11,
  §20.4 (RKAP, not implemented); design (Project Lead ruling, OI-L3-15). *Verify:* T (CONF, TOPO-4, CS-DHCPv6); FEAT_DHCP6 builds: a
  Reconfigure (valid or forged, from the server or from anyone) elicits no message and no change, and the counter increments by the
  number sent; VT-CONF-L3-0425.
- **EN-L3-427** [MUST] [FEAT_DHCP6] The client MUST NOT include the Reconfigure Accept option (OPTION_RECONF_ACCEPT, 20) in any message
  it sends, so that servers are told by default that it does not accept Reconfigure; an Information-request or Solicit carrying
  no such option is the only form used. *Ref:* RFC 8415 §21.20 (absence means "unwilling"), §18.2.11. *Verify:* T (CONF, TOPO-4,
  CS-DHCPv6); FEAT_DHCP6 builds: no option code 20 in any transmitted message; VT-CONF-L3-0427.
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
  and AAAA, and parse responses including name compression. *Ref:* RFC 1035 §4.1, §4.1.4; RFC 1034 §5.3.1; RFC 3596 §2. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0450.
- **EN-L3-451** [MUST] Each query MUST use a random 16-bit ID and a random UDP source port (allocated via the
  XPT ephemeral-port allocator over IF-07, spec/21 EN-TCP-080), both from the SEC RNG. *Ref:* RFC 5452 §9.2, §10; RFC 6056 §3. *Verify:* I + BLK (IF-12 monitor) + T (statistical).
- **EN-L3-452** [MUST] Responses MUST be accepted only if source address and port, destination port, ID and question
  section all match (case-insensitive name). *Ref:* RFC 5452 §4.1, §9.1. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0452.
- **EN-L3-453** [MUST] Truncated (TC=1) responses MUST be retried over TCP; TCP queries use a 2-byte length prefix. *Ref:* RFC 7766 §5, §6.2; RFC 1035 §4.2.2; RFC 1123 §6.1.3.2. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0453.
- **EN-L3-454** [SHOULD] Queries SHOULD carry an EDNS(0) OPT record advertising a UDP payload size of
  `L3.DNS_EDNS_UDP` (default 1232) with DO=0; on FORMERR/NOTIMP the query is retried once without OPT. *Ref:* RFC 6891 §6.2.5, §7; RFC 9715 §3. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0454.
- **EN-L3-455** [MUST] Name validation: total length <= 253 characters in text form (255 octets wire), each label
  1-63 octets; names failing validation return BADNAME without network traffic. *Ref:* RFC 1035 §2.3.4; RFC 1123 §2.1; RFC 2181 §11. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0455.
- **EN-L3-456** [MUST] The resolver MUST cache positive answers for min(TTL, `L3.DNS_TTL_MAX` default 86400 s) and
  negative answers (NXDOMAIN, NODATA) for min(SOA MINIMUM, SOA TTL, `L3.DNS_NEG_TTL_MAX` default 300 s) in a cache
  of `L3.DNS_CACHE_MAX` entries (default 32, LRU). TTL 0 answers MUST NOT be cached. *Ref:* RFC 1035 §7.4; RFC 2181 §8; RFC 2308 §3, §5. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0456.
- **EN-L3-457** [MUST] "localhost" and names under ".localhost." MUST resolve to 127.0.0.1 / ::1 without network
  queries; ".invalid." MUST return NXDOMAIN locally. *Ref:* RFC 6761 §6.3, §6.4. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0457.
- **EN-L3-458** [MUST] For ANY_ADDR requests, A and AAAA queries MUST be issued in parallel and answered together
  (or after `L3.DNS_RESOLUTION_DELAY_MS` default 50 ms if AAAA arrives first and A is pending), with addresses ordered
  per EN-L3-361. Connection racing itself is an SCE/API function. *Ref:* RFC 8305 §3, §4. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0458.
- **EN-L3-459** [SHOULD] Search list (from DHCPv4 option 119, DHCPv6 option 24, RA DNSSL, or MGT) SHOULD be applied to
  names with fewer than `L3.DNS_NDOTS` (default 1) dots, and never to names ending in '.'. *Ref:* RFC 1535 §4 (search-list hazards); RFC 3397; RFC 8106 §5.2; design. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0459.
- **EN-L3-460** [MUST] The AD bit in responses MUST NOT be reported to applications as validation (not validating). *Ref:* RFC 4035 §4.9.3; RFC 6840 §5.7. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0460.
- **EN-L3-461** [MUST] Concurrent outstanding resolver requests MUST be bounded by `L3.DNS_INFLIGHT_MAX` (default 4);
  excess requests are queued up to `L3.DNS_QUEUE_MAX` (default 8) and beyond that fail with `ST_BUSY` (IF-05). *Ref:* design; RFC 5452 §9.3 (limit duplicate outstanding queries). *Verify:* A (design bound) + T (CONF, TOPO-4, CS-DNS) at the bound and bound+1 (VER EN-VER-075 sweep); VT-CONF-L3-0461.
- **EN-L3-462** [SHOULD] Identical outstanding questions SHOULD be coalesced into one network query. *Ref:* RFC 5452 §9.3. *Verify:* T (CONF, TOPO-4, CS-DNS); VT-CONF-L3-0462.

### 13.3 mDNS and DNS-SD (`FEAT_MDNS`, MAY, off by default)

Project Lead ruling OI-L3-10 (2026-12-04): mDNS/DNS-SD (RFC 6762, RFC 6763) is MAY under the tag `FEAT_MDNS`, off by default. The
tag does not yet exist in ARCH 00: it is requested of the Systems Architect (OI-L3-31, with its CAP_FEAT bit and a REG `CAP0` mirror
bit). The design is deliberately minimal: a **responder** that probes, announces and defends one host name (and optionally a few
static DNS-SD service instances) and a **one-shot resolver** that answers IF-05 `resolve` of names under `.local`. There is no
caching of other hosts' records, no continuous querying, no reverse mapping and no DNS-SD browsing in v1. The scope is the local
link only.

State (one machine per LIF for the host name, shared service list):

| State | Event | Action | Next |
|---|---|---|---|
| OFF | `L3.MDNS_ENABLE` = 1 (LIF up, at least one usable address) | open the responder endpoint, join the groups (EN-L3-464) | PROBE_WAIT |
| PROBE_WAIT | after rand(0, 250 ms) | send probe 1 (QU, type ANY, proposed records in Authority) | PROBING |
| PROBING | 250 ms after the previous probe, probes < 3 | send the next probe | PROBING |
| PROBING | 250 ms after probe 3, no conflict | publish records | ANNOUNCING |
| PROBING | conflicting response (EN-L3-470), or a simultaneous probe whose proposed records are lexicographically later, i.e. we lose (EN-L3-468) | conflict: rename (EN-L3-470); tie-break lost: wait 1 s and re-probe | PROBE_WAIT |
| ANNOUNCING | 2 unsolicited responses, 1 s apart (cache-flush bit on unique records) | - | ACTIVE |
| ACTIVE | query for an owned record | respond (EN-L3-471, EN-L3-472) | ACTIVE |
| ACTIVE | conflicting response record | reset the conflicted records to probing (EN-L3-470) | PROBE_WAIT |
| ACTIVE | address added, removed or changed | re-announce, goodbye for removed rdata (EN-L3-469) | ACTIVE |
| ACTIVE / any | disable, LIF down, link down | goodbye if possible, leave groups, close endpoint (EN-L3-477) | OFF |

- **EN-L3-463** [MAY] [FEAT_MDNS] NET MAY provide a minimal mDNS responder and one-shot resolver as specified in this section, only in
  builds with `FEAT_MDNS`. The runtime parameter `L3.MDNS_ENABLE` (per device, default **off** even when the tag is built) enables it
  on every LIF that is up. While it is off, or the tag is not built, NET MUST NOT send any mDNS message, MUST NOT join the mDNS groups,
  MUST NOT bind UDP/5353, and names under `.local` are resolved exactly as any other name (unicast DNS, §13.2). *Ref:* RFC 6762
  §1, §13; RFC 6763; Project Lead ruling OI-L3-10; ARCH 00 (tag requested). *Verify:* T (CONF, TOPO-4, CS-DNS); FEAT_MDNS builds: no mDNS
  or group-join traffic on the wire by default; a non-FEAT_MDNS build lacks the parameter; VT-CONF-L3-0463.
- **EN-L3-464** [MUST] [FEAT_MDNS] The responder MUST use one NET-internal IF-07 UDP endpoint (`owner = NET`, bound to UDP 5353 on
  any address, IPv4 and IPv6, `REUSEADDR`) drawn from the `N_INT_CONN` internal set (EN-L3-503), and MUST join the groups 224.0.0.251 and
  ff02::fb on each enabled LIF **through the existing IF-07 v0.3 `mcast` mechanism** (`udp_join` alias, EN-TCP-460): XPT refcounts per
  (LIF, group) and drives NET through IF-04 `lif_mcast`, which causes the IGMP/MLD reports of §6.3 and the MAC multicast filter
  update; the joins count against `L3.MCAST_GROUPS_MAX`. With `L3.IGMP_ENABLE` false the IPv4 join fails with `ST_UNSUPP` (EN-L3-154)
  and mDNS runs on IPv6 only. The groups are left on disable, LIF down or link down (EN-L3-477). If no internal connection is free
  the enable fails with `ST_LIMIT`: the default `N_INT_CONN` = 8 has one spare connection, which `FEAT_SNTP` also wants
  (EN-ARCH-022), so a build with both tags needs `N_INT_CONN` + 1 (OI-L3-31). *Ref:* IFC 01 IF-07 v0.3 `mcast`; spec/21 EN-TCP-460,
  EN-TCP-062; RFC 1112 §6.1; RFC 3376 §5; RFC 3810 §6; RFC 6762 §5.2, §15; ARCH 00 EN-ARCH-022. *Verify:* T (CONF, TOPO-1/4, CS-UDP) + BLK
  (IF-07/IF-04 monitors): enabling emits IGMP and MLD reports for the two groups, and disabling sends the leaves; with the internal set
  exhausted the enable returns `ST_LIMIT`; VT-CONF-L3-0464.
- **EN-L3-465** [MUST] [FEAT_MDNS] Scope is the local link. Every mDNS message NET sends MUST carry IPv4 TTL 255 or IPv6 hop limit 255 and be
  sent only on the LIF it concerns, to 224.0.0.251:5353 or [ff02::fb]:5353, or by unicast only in the three cases of EN-L3-471. NET MUST
  accept a received mDNS message only if (a) it arrived on a LIF where mDNS is enabled, (b) its destination is one of the two groups, or its
  source is on-link for that LIF (RFC 6762 §11 subnet test; IPv4 link-local counts as on-link), (c) its TTL / hop limit is 255, and
  (d) a response has UDP source port 5353; any other message is dropped and counted (`MDNS_RX_INVALID`, drop code 0x1016, EN-L3-562).
  Address records published on a LIF contain only that LIF's addresses, and a query received on one LIF is never answered on or relayed to
  another. NET never forwards an mDNS message. *Ref:* RFC 6762 §6 (source port 5353), §11 (source address check; TTL 255 is SHOULD there
  and hardened here), §14 (multiple interfaces); RFC 3927 §2.7, §2.8; RFC 4861 §6.1 (hop limit 255 analogy). *Verify:* T (CONF, SEC,
  TOPO-4): messages with TTL 254, off-link unicast source, or a response from another source port are dropped and counted; no mDNS frame is
  seen on another LIF; transmitted TTL is 255; VT-CONF-L3-0465.
- **EN-L3-466** [MUST] [FEAT_MDNS] The responder MUST own one host name, `L3.MDNS_HOSTNAME` (an LDH label of at most 63 octets, default
  `eithernet-` followed by the last three octets of the factory MAC in lowercase hexadecimal), in the domain `local.`, and publish
  as *unique* records: an A record for each valid IPv4 address (including an IPv4 link-local address) and an AAAA record for each valid,
  non-tentative IPv6 address (including link-local) of the LIF, TTL 120 s. For types it has none of, NET MUST answer a query for the name
  with an NSEC negative response (it owns the name for all types). It publishes no reverse PTR records and never publishes a
  tentative or removed address. *Ref:* RFC 6762 §6, §6.1, §6.2, §10, §16; RFC 3927 §2.9 (link-local
  addresses never in unicast DNS; mDNS is link-local scope). *Verify:* T (CONF, TOPO-4, CS-DNS): queries for A, AAAA and ANY return the LIF
  addresses and an NSEC for the missing type; VT-CONF-L3-0466.
- **EN-L3-467** [MUST] [FEAT_MDNS] Probing: before using a unique name NET MUST wait a random delay uniform in 0-250 ms, then send three
  probe queries 250 ms apart, each a query for the name with type ANY, class IN and the unicast-response (QU) bit set, with the proposed
  records in the Authority section; probing ends successfully 250 ms after the third probe if no conflicting response arrived. Probes MUST NOT
  be answered from any cache, and an apparently conflicting response received before the first probe is sent MUST be ignored. A
  conflicting response during probing makes NET defer and choose a new name (EN-L3-470). If fifteen conflicts occur within ten seconds NET
  MUST wait at least five seconds before each further probe attempt. *Ref:* RFC 6762 §8.1, §5.4. *Verify:* T (CONF, TOPO-4) + BLK (IF-30
  timeline): probe count, spacing and content as stated; the 15-in-10 s rule against a conflict generator; VT-CONF-L3-0467.
- **EN-L3-468** [MUST] [FEAT_MDNS] Simultaneous probes: when NET is probing and receives a probe query for the same name, it MUST compare the
  proposed records of that query's Authority section with its own as RFC 6762 §8.2 (class without the cache-flush bit, then type, then the
  raw uncompressed rdata as unsigned bytes; the lexicographically later set wins). If its own set is later NET ignores the other probe; if
  earlier NET defers, waits one second and probes again. Identical rdata is not a conflict. *Ref:* RFC 6762 §8.2, §8.2.1. *Verify:* T (CONF,
  TOPO-4): two devices probing the same name end with one name kept and one retry after 1 s; unsigned comparison of bytes above 127; VT-CONF-L3-0468.
- **EN-L3-469** [MUST] [FEAT_MDNS] Announcing and updating: after probing NET MUST send at least two unsolicited multicast responses 1 s apart
  with all newly registered records (cache-flush bit set on unique records, answers only for records it is authoritative for); it MAY send up
  to eight, each interval at least double the previous. It MUST NOT send periodic announcements. When an address of the LIF changes it MUST
  re-announce the changed records (no re-probe), at most ten updates per minute, and SHOULD send a goodbye (TTL 0) for a removed address
  record, with the record's name, type, class and rdata. *Ref:* RFC 6762 §8.3, §8.4, §10.1, §10.2. *Verify:* T (CONF, TOPO-4): exactly two
  announcements 1 s apart; no traffic while idle; an address change causes one re-announcement; VT-CONF-L3-0469.
- **EN-L3-470** [MUST] [FEAT_MDNS] Conflict: a received response whose record has the same name, type and class as one of NET's unique
  records but different rdata, in any section, MUST immediately reset the conflicted record set to probing. A name lost during probing, or
  one that is lost again after a reset, is replaced: NET appends "-2" (then "-3", ...) to the label, probes again and keeps the new name
  for the current boot (persisting it through MGT is SHOULD, OI-L3-08), raises IF-19 0x200B (WARN, `evt.ctx` = rename count) and counts
  `MDNS_CONFLICTS`; after one minute without finding a free name it raises 0x200B with `evt.ctx` 0xFFFF and stops retrying until the next
  link or address change. Records with identical rdata, including from another responder, are not conflicting. *Ref:* RFC 6762 §9, §8.1.
  *Verify:* T (CONF, TOPO-4): a second host announcing the same name with different addresses makes NET re-probe and rename; the event and
  counter appear; VT-CONF-L3-0470.
- **EN-L3-471** [MUST] [FEAT_MDNS] Responding: NET MUST answer only for records it is authoritative for, only for a query whose question
  matches a record (name, type or ANY, class IN or ANY) or an owned name with an absent type (NSEC), and never place questions in a response.
  A response to a query from UDP port 5353 is multicast to the group on the receiving LIF, with the destination and source port 5353, unless
  the question had the QU bit set and the source is on-link, in which case it MAY be unicast to the sender. A query from any other source
  port is a legacy one-shot query: NET MUST answer it by unicast to that address and port, repeating the query ID and the question, with
  TTL at most 10 s and without the cache-flush bit. A response to a probe for an owned name MUST be sent at once; other answers for
  unique records are sent without delay; a query with the TC bit set is answered after a random delay of 400-500 ms. Known-answer
  suppression (RFC 6762 §7.1) SHOULD be honored for records whose remaining TTL is at least half the original. Responses use a single
  datagram of at most the LIF MTU minus headers and are never IP-fragmented. *Ref:* RFC 6762 §6, §6.1, §6.2, §6.7, §7.1, §8.1 (probe
  defense), §17, §18.12. *Verify:* T (CONF, TOPO-4, CS-DNS): multicast, QU and legacy queries get the stated destinations, IDs and TTLs; a
  probe for the owned name is defended within one frame time; VT-CONF-L3-0471.
- **EN-L3-472** [MUST] [FEAT_MDNS] Rate limiting is applied per frame. (a) NET MUST NOT multicast a given record on a LIF more often than once
  per second (once per 250 ms only for the defense of a probe). (b) Outbound: a token bucket per LIF `L3.MDNS_TX_RATE` (default 20 frames/s,
  burst 10) bounds all mDNS frames NET sends; a response or announcement over the budget is suppressed and counted `MDNS_TX_RATELIMIT`
  (probes are never suppressed but are subject to EN-L3-467). (c) Inbound: a token bucket per LIF `L3.MDNS_RX_RATE` (default 100 frames/s,
  burst 20) is checked before parsing; excess frames are dropped and counted (`MDNS_RX_RATELIMIT`, drop code 0x1016); in addition at most
  `L3.MDNS_SRC_QPS` (default 10) queries per second per source address are answered. (d) A received message with more than
  `L3.MDNS_RR_MAX` (default 32) questions plus records, a name that fails EN-L3-455 or compression-loop checks (EN-L3-533), or a size above
  the LIF MTU (an IP-fragmented mDNS datagram) is dropped and counted `MDNS_RX_INVALID`. *Ref:* RFC 6762 §6 (one multicast per record per
  second; 250 ms for probes), §17, §21; RFC 8085 §3.1; EN-L3-500. *Verify:* T (CONF, SEC, TOPO-4): a flood of queries yields at most the
  stated frames out; an over-rate inbound flood leaves the NET CPU budget and the DNS resolver unaffected; counters match; VT-CONF-L3-0472.
- **EN-L3-473** [MUST] [FEAT_MDNS] Resolver: with mDNS enabled, an IF-05 `resolve` whose name ends in `.local` (case-insensitive,
  `.local.` included) MUST be resolved only by a one-shot mDNS query, never by unicast DNS and never with the search list appended
  (EN-L3-459), and MUST be queried from an ephemeral UDP source port chosen as in EN-L3-451 (never UDP 5353) over one of the DNS internal
  UDP endpoints, counted against `L3.DNS_INFLIGHT_MAX`. The query (type A and/or AAAA, class IN, QU bit clear, a fresh random ID from IF-12) is sent to 224.0.0.251:5353 and [ff02::fb]:5353 on every LIF that is up and has the
  family, at time 0 and again 1 s later, up to `L3.MDNS_QUERY_TIMEOUT_MS` (default 3000). Literals, `localhost` names and the other
  special names of EN-L3-457 are handled before this rule. With mDNS off, `.local` follows §13.2. *Ref:* RFC 6762 §3, §5.1 (one-shot,
  not from port 5353), §6.7 (legacy unicast reply), §22.1 (".local" reserved); RFC 6761. *Verify:* T (CONF, TOPO-4, CS-DNS): a `.local` name
  produces mDNS queries from a port other than 5353, none to the unicast server, no search suffix; VT-CONF-L3-0473.
- **EN-L3-474** [MUST] [FEAT_MDNS] Resolver acceptance and results: a response is accepted only if its destination port is the query's source
  port, the source passes the on-link test of EN-L3-465, the ID, QR=1, RCODE 0 and the repeated question match (EN-L3-452 rules, case-insensitive),
  and the record names are inside the answer chain. The first response that carries an address of a requested type completes the request
  (`DnsOutcome` OK, addresses ordered by EN-L3-361); an NSEC response asserting that the requested type does not exist completes it with
  `ST_NOT_FOUND` and `DnsOutcome` NODATA; there is no NXDOMAIN in mDNS; no response by the deadline gives `ST_TIMEOUT`. IPv6 link-local
  (fe80::/10) answers are returned only when exactly one LIF has IPv6 enabled (EN-L3-145), otherwise they are discarded and counted
  `MDNS_RX_INVALID`. Answers are cached under EN-L3-456 with the TTL as received (at most 10 s on legacy replies, so entries are short-lived);
  negative answers are cached for at most 10 s. *Ref:* RFC 6762 §5.1, §6.1, §6.7, §11, §18.11; IFC 01 IF-05 v0.3; RFC 5452 §9.1 (analogy).
  *Verify:* T (CONF, TOPO-4, CS-DNS): responder replies with and without the queried type; a spoofed response from the wrong port, from off-link,
  or with the wrong ID is ignored; timeout gives `ST_TIMEOUT`; VT-CONF-L3-0474.
- **EN-L3-475** [MUST] [FEAT_MDNS] mDNS is not enabled together with shared-IP: `L3.MDNS_ENABLE` = 1 MUST be refused with `CFG_CONFLICT` while
  `L3.SHARED_IP` = ON (the responder would own UDP/5353 on an address the host also uses), and switching `L3.SHARED_IP` on (a class-N change,
  EN-L3-600) while mDNS is enabled MUST first disable mDNS (EN-L3-477) and raise IF-19 0x200D. In separate-MAC separate-IP mode the device
  has its own addresses and MAC, so the host path and the device stack are different nodes on the link: the mDNS names they use are kept
  distinct by the probing of EN-L3-467 across the wire, and the multicast delivery of the two groups follows the MAC filter set by the
  group joins (frame handling to be confirmed by the Hardware Engineer, OI-L3-32). *Ref:* SEC 31 EN-SEC-234, EN-SEC-239; EN-L3-612, EN-L3-627;
  design. *Verify:* T (DEV, TOPO-9): the enable is refused in shared-IP mode with the stated status, and a mode switch disables mDNS; VT-DEV-L3-0475.
- **EN-L3-476** [MAY] [FEAT_MDNS] NET MAY advertise up to `L3.MDNS_SVC_MAX` (default 2, 0 disables) DNS-SD service instances configured
  through MGT (service type `_name._tcp` or `_name._udp`, an instance label, port, TXT data of at most 255 octets), as the shared PTR
  record of the type and the unique SRV (priority 0, weight 0, target the host name) and TXT records of the instance. The unique records
  are probed together with the host name in one probe (RFC 6762 §8.1) and follow EN-L3-468 to EN-L3-470 (instance label renamed with
  " (2)" or "-2"). There is no DNS-SD browsing, no subtype and no service-type enumeration response in v1, and NET does not check that the
  port is a device-owned listener. *Ref:* RFC 6763 §4, §5, §6, §7; RFC 6762 §8.1, §9. *Verify:* T (CONF, TOPO-4, CS-DNS): a configured
  instance is probed, announced and answered for PTR, SRV and TXT queries; VT-CONF-L3-0476.
- **EN-L3-477** [MUST] [FEAT_MDNS] Teardown: on `L3.MDNS_ENABLE` = 0, LIF down, link down, address removal or quiesce (EN-L3-029) NET MUST
  send best-effort goodbye responses (TTL 0) for the records affected when the link still permits, leave the groups through `mcast`, close the
  endpoint and clear all mDNS state (names and renames held for the boot remain). After link up or an address change NET re-probes the
  affected unique names if the link or addresses changed while mDNS was active (an address added to an existing record set is a
  re-announcement, EN-L3-469). *Ref:* RFC 6762 §8.3, §8.4, §10.1, §10.3, §13. *Verify:* T (CONF, TOPO-4): goodbyes and group leaves on disable;
  after a link flap the names are probed again; quiesce completes with no endpoint left; VT-CONF-L3-0477.
- **EN-L3-478** [MUST] [FEAT_MDNS] Observability: NET MUST keep per-LIF counters `MDNS_RX`, `MDNS_RX_INVALID`, `MDNS_RX_RATELIMIT`, `MDNS_TX`,
  `MDNS_TX_RATELIMIT`, `MDNS_QUERIES`, `MDNS_CONFLICTS` and expose the responder state (OFF, PROBING, ANNOUNCING, ACTIVE), the current
  host name and the rename count through the NET snapshots (EN-L3-563). Drops are attributed to code 0x1016 (EN-L3-562, interim). *Ref:* IFC
  01 EN-IFC-023; EN-L3-560, EN-L3-562. *Verify:* T: each counter is driven by a scripted case and read back exactly; VT-CONF-L3-0478.
- **EN-L3-479** [MUST] [FEAT_MDNS] Bounds: the responder holds at most `L3.MDNS_SVC_MAX` + 1 record sets, no cache of other hosts' records
  (the resolver cache is the DNS cache of EN-L3-456), and one IF-17 timer: all probe, announcement, response-delay, rate-limit and
  query-retry deadlines are entries of an ordered list driven by one NET class timer (`MDNS`), taken from the unused spare class timers of
  EN-L3-027. `L3.TMR_MAX` and `TMR_CAP` do not change. Received mDNS traffic MUST NOT make NET allocate beyond these bounds (EN-L3-500).
  *Ref:* ARCH 00 EN-ARCH-023; EN-L3-027, EN-L3-500. *Verify:* A + T (ST-03 style flood): occupancy and concurrent NET timers stay within the
  bounds; VT-CONF-L3-0479.

### 13.4 SNTP client (`FEAT_SNTP`, MAY, off by default)

Project Lead ruling OI-L3-19 (2026-12-04): `FEAT_SNTP` is MAY; by default the **host sets the time through MGT** (`TIME_SET`, IF-17 `utc_set`
with source 0 or 1, MGT 42) and NET sends no NTP packet. The client below exists only in builds with `FEAT_SNTP` (CAP_FEAT bit 12) and only
when `time.sntp_enable` = 1 (MGT 42 key 0x0901, servers key 0x0902). SEC 31 EN-SEC-155 sets the trust rules (at least 3 servers, 2 must agree
within 1 s, floor, horizon, maximum step, source 2); NET implements the protocol and hands the result to IF-17.

- **EN-L3-480** [MAY] [FEAT_SNTP] NET MAY host an SNTPv4 client (RFC 4330, client mode, unicast only). Without `FEAT_SNTP`, or with
  `time.sntp_enable` = 0 (the default), NET MUST NOT send NTP/SNTP packets, MUST NOT use DHCP option 42 or any server learned from
  DHCP/RA, and time is set only by the host through MGT. The client never listens on UDP/123 and never answers NTP queries. *Ref:* RFC 4330
  §5, §10; SEC 31 EN-SEC-155; IFC 01 IF-17 `utc_set`; ARCH 00 OI-ARCH-15; Project Lead ruling OI-L3-19. *Verify:* T (CONF, TOPO-4): default
  and non-`FEAT_SNTP` builds send no UDP/123 packet over a 10-minute capture and ignore DHCP option 42; VT-CONF-L3-0480.
- **EN-L3-481** [MUST] [FEAT_SNTP] The client MUST use only servers configured through MGT (`time.sntp_servers`, IPv4/IPv6 addresses or names resolved
  by IF-05 as an internal requester, counted in `L3.DNS_INFLIGHT_MAX`), at most `L3.SNTP_SERVERS_MAX` (default 4), and MUST refuse
  to start (`CFG_INVALID_VALUE` to MGT) with fewer than 3 distinct servers, as EN-SEC-155 requires at least 3 independently configured
  servers. Names are re-resolved no more often than the DNS TTL. *Ref:* SEC 31 EN-SEC-155; RFC 4330 §10 (items 4, 6, 7). *Verify:* T (CONF,
  SEC, TOPO-4): enabling with two servers is refused; VT-CONF-L3-0481.
- **EN-L3-482** [MUST] [FEAT_SNTP] Each exchange MUST use a transient NET-internal IF-07 UDP endpoint (the spare internal connection, EN-ARCH-022),
  a random ephemeral source port allocated as in EN-L3-451, destination port 123, VN = 4, mode 3, and a Transmit Timestamp that is a fresh
  64-bit random nonce from IF-12 (never the local clock) used as the originate check of EN-L3-483. If no internal connection is free the exchange
  is skipped and retried at the next backoff step (`ST_LIMIT`, counted `SNTP_NOCONN`; see OI-L3-31 for the mDNS overlap). The endpoint is closed
  after the response or the timeout (`L3.SNTP_TIMEOUT_MS`, default 2000). *Ref:* RFC 4330 §5; RFC 5452 §9.2 (source port and ID randomness,
  analogy); SEC 31 EN-SEC-155; EN-L3-530. *Verify:* T (CONF, SEC, TOPO-4) + BLK (IF-12 monitor): source ports and nonces are random per exchange;
  no endpoint remains open between exchanges; VT-CONF-L3-0482.
- **EN-L3-483** [MUST] [FEAT_SNTP] A response MUST be accepted only if: its source address and port equal the server and 123 and its destination
  address and port equal those of the request; mode is 4; version is 3 or 4; leap indicator is not 3; stratum is 1 to 15; the Originate Timestamp
  equals the request's nonce; and the Transmit Timestamp is not zero. A response with stratum 0 is handled as a Kiss-o'-Death (EN-L3-485). Any other
  response is dropped and counted (`SNTP_RX_INVALID`, drop code 0x1016, EN-L3-562, interim). *Ref:* RFC 4330 §5 (sanity checks 1-4), §4. *Verify:*
  T (CONF, SEC, TOPO-4): each failing field is injected and the response is dropped; VT-CONF-L3-0483.
- **EN-L3-484** [MUST] [FEAT_SNTP] Polling: the client MUST NOT send a request to the same server less than 15 s after the previous one under
  any condition; the default poll interval is `L3.SNTP_POLL_S` = 1024 s (range 64-86400, randomized by +/-10%); on a timeout or invalid
  response the interval for that server doubles up to `L3.SNTP_POLL_MAX_S` (default 86400 s) and returns to the default after a valid
  response. The first requests after enabling are spread randomly over `L3.SNTP_START_JITTER_S` (default 5 s) to avoid synchronization. *Ref:*
  RFC 4330 §10 (items 1, 2). *Verify:* T (CONF, TOPO-4) with IF-17 time scaling: minimum spacing, doubling and jitter are
  observed on the wire; VT-CONF-L3-0484.
- **EN-L3-485** [MUST] [FEAT_SNTP] Kiss-o'-Death: a response with stratum 0 and the ASCII code RATE makes the client double that server's poll
  interval (not below the previous one); DENY or RSTR make it stop using that server until the next reconfiguration or reset and raise an event
  through MGT; other codes are ignored. A server that sends a KoD is never counted in the agreement of EN-L3-486. *Ref:* RFC 4330 §8, §10 (item 8).
  *Verify:* T (CONF, TOPO-4): scripted RATE, DENY and unknown KoD codes; VT-CONF-L3-0485.
- **EN-L3-486** [MUST] [FEAT_SNTP] Result and hand-off: for each valid response the client computes the offset and delay with the RFC 4330 §5
  formulas and passes a time to IF-17 `utc_set` with `source` = 2 only when at least 2 of at least 3 servers agree within 1 s (EN-SEC-155).
  The floor `T_floor`, the horizon, the maximum step `SNTP_MAX_STEP_S` and the TLS trust policy are enforced by SEC (and IF-17), not by NET; NET
  counts a rejected `utc_set` as `SNTP_SET_REJECTED` and does not retry sooner than the next poll. SNTP time never overrides what SEC treats as
  host-set trusted time (SEC time-source table), and NET never uses SNTP time for anything but `utc_set`. *Ref:* SEC 31 EN-SEC-155, EN-SEC-150..159; IFC
  01 IF-17; RFC 4330 §5. *Verify:* T (SEC, TOPO-4): two agreeing and one disagreeing server give one `utc_set` with source 2; a lone server or disagreement
  gives none; a `utc_set` refused by SEC is counted; VT-CONF-L3-0486.
- **EN-L3-487** [MUST] [FEAT_SNTP] Bounds and observability: at most one exchange is outstanding per device; the client keeps `L3.SNTP_SERVERS_MAX`
  server records and uses one IF-17 timer, a NET class timer (`SNTP`) taken from the unused spare class timers of EN-L3-027 (ARCH's `TMR_MGT` SNTP-poll
  entry is therefore not needed by NET; no change to `TMR_CAP`). Counters per device: `SNTP_TX`, `SNTP_RX_OK`, `SNTP_RX_INVALID`, `SNTP_KOD`,
  `SNTP_TIMEOUT`, `SNTP_SET_REJECTED`, `SNTP_NOCONN`. *Ref:* ARCH 00 EN-ARCH-023, EN-ARCH-022; EN-L3-027, EN-L3-500, EN-L3-560. *Verify:* A + T: counters
  match a scripted run; concurrent NET timers stay within `L3.TMR_MAX`; VT-CONF-L3-0487.

## 14. Resource limits and exhaustion behavior

Defaults derive from the ARCH build parameters (`N_SOCKETS` default 8, range 4-1024; `N_INT_CONN` derived, 8 in v1) and the ARCH 00 v0.9 §7.6
pool quotas (REASM 32 KiB, CTRL 64 KiB at the default build). Every parameter is readable via IF-18; "build" parameters size tables,
"runtime" ones may be lowered at runtime through IF-06/IF-18.

| Parameter | Default | Kind | Exhaustion behavior | Req |
|---|---|---|---|---|
| `L3.LIF_MAX` | 1 (option: 4 for VLANs) | build | config rejected | EN-L3-003 |
| `L3.NBR_MAX` | max(`N_SOCKETS` + `N_INT_CONN`, 16) (= 16 at v1 defaults) | build | evict per EN-L3-181, else ST_NO_BUF | EN-L3-180 |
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
| `L3.IPV4LL_ENABLE` / `L3.IPV4LL_DHCP_WAIT_S` | true / 60 s (15-300) | runtime, per LIF | - | EN-L3-290, EN-L3-295 |
| `L3.OPT_DAD` | off | runtime, per LIF | - | EN-L3-278 |
| `L3.MDNS_ENABLE` (`FEAT_MDNS`) | off | runtime | enable refused: `ST_LIMIT`, `CFG_CONFLICT` | EN-L3-463, 464, 475 |
| `L3.MDNS_HOSTNAME` / `L3.MDNS_SVC_MAX` | `eithernet-` + 6 hex / 2 | runtime / build | rename (-2, -3) / ignore new | EN-L3-466, 470, 476 |
| `L3.MDNS_TX_RATE` / `L3.MDNS_RX_RATE` / `L3.MDNS_SRC_QPS` / `L3.MDNS_RR_MAX` | 20 (burst 10) / 100 (burst 20) frames per second per LIF / 10 per source / 32 | runtime | suppress / drop and count | EN-L3-472 |
| `L3.MDNS_QUERY_TIMEOUT_MS` | 3000 | runtime | `ST_TIMEOUT` | EN-L3-473 |
| `time.sntp_enable` (MGT 0x0901), `L3.SNTP_SERVERS_MAX` / `L3.SNTP_POLL_S` / `L3.SNTP_POLL_MAX_S` / `L3.SNTP_TIMEOUT_MS` / `L3.SNTP_START_JITTER_S` (`FEAT_SNTP`) | off, 4 / 1024 s / 86400 s / 2000 ms / 5 s | runtime | `CFG_INVALID_VALUE`, skip exchange | EN-L3-481..484 |
| `L3.PORTSET_ACK_TIMEOUT_S` | 5 | runtime | WARN event 0x200D only | EN-L3-666 |

- **EN-L3-500** [MUST] Every NET table and queue MUST be bounded by a parameter in §14, and NET MUST NOT allocate memory
  beyond those bounds in response to received traffic. *Ref:* RFC 6583 §6; RFC 4861 §11.1; ARCH D-04. *Verify:* A (design analysis) + T (stress each table at its bound with ST-03-style floods; pool occupancy via IF-18 never exceeds the bound).
- **EN-L3-501** [MUST] Each exhaustion or drop event MUST increment its drop-reason counter (§16.1) and MUST raise an IF-19
  `evt` record (severity WARN, `if_id` of the affected interface, `code` from §16.2) within 100 ms of the event,
  coalesced to at most one record per code per second. *Ref:* ARCH 00 EN-ARCH-008, EN-ARCH-018; IFC 01 IF-19. *Verify:* T: trigger each exhaustion, check counter increment and IF-19 record (code, latency <= 100 ms, coalescing).
- **EN-L3-502** [MUST] Receive-path buffer shortage in NET MUST result in drop-and-count of the incoming datagram
  (drop reason `NOBUF`), never in de-asserting IF-30 `rx` ready for longer than one frame time. *Ref:* ARCH 00 §7.4; RFC 1122 §1.2.2. *Verify:* T: exhaust REASM/CTRL pools under line-rate load; MAC RX drop counter stays 0 for NET-attributable stalls, NET `NOBUF` counter increments.
- **EN-L3-503** [MUST] NET-internal clients (DHCPv4, DHCPv6 when `FEAT_DHCP6` is on, DNS, the mDNS responder when `FEAT_MDNS` is on, and SNTP when `FEAT_SNTP` is
  on) MUST use IF-07 connections from the internal set of `N_INT_CONN` = 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2
  (8 in v1: DHCPv4 and DHCPv6 per LIF, `L3.DNS_INFLIGHT_MAX` DNS-over-UDP, one DNS-over-TCP, one spare, which the mDNS responder
  (`FEAT_MDNS`, EN-L3-464) holds while enabled and the SNTP client (`FEAT_SNTP`, EN-L3-482) uses transiently; a build with both tags needs one more, OI-L3-31) whose buffers
  come from the PBM CTRL pool; they are not counted in `N_SOCKETS`, and host socket exhaustion MUST NOT prevent DHCP
  renewal or DNS resolution. The retired name `TCP.INTERNAL_MAX` MUST NOT be used. *Ref:* ARCH 00 EN-ARCH-022, §7.5, §7.2 (CTRL pool). *Verify:* T: open `N_SOCKETS` host sockets, then force a DHCP renew and a DNS query; both succeed.

## 15. Security considerations

- **EN-L3-530** [MUST] All random values used by NET (IPv4 ID start values, IPv6 fragment IDs, flow-label key, RFC 7217
  secret, DHCP xid/DUID-UUID, DNS ID and port seed, ND/ACD jitter) MUST be obtained from IF-12 `rng`. *Ref:* RFC 4086 §1; RFC 7739 §5; RFC 5452 §10; IFC 01 IF-12. *Verify:* I (design inspection) + BLK (IF-12 monitor: `rng get` call counts match NET usage) + T (statistical unpredictability tests of DNS IDs/ports, DHCP xids and IPv6 fragment IDs on the wire, incl. across reboots); not directly wire-observable.
- **EN-L3-531** [MUST] L3 MUST NOT create neighbor entries from unsolicited NA or gratuitous ARP for unknown
  addresses (limits cache poisoning/exhaustion). *Ref:* RFC 4861 §7.2.5; RFC 826; RFC 6583 §6. *Verify:* I (design) + BLK (IF-12 rng monitor) + T (statistical on the wire, TOPO-1, SEC); VT-BLK-L3-0531.
- **EN-L3-532** [MUST] ND messages MUST be accepted only with Hop Limit 255 (off-link spoofing defense). *Ref:* RFC 4861 §6.1, §7.1; RFC 3756 §4. *Verify:* I (design) + BLK (IF-12 rng monitor) + T (statistical on the wire, TOPO-1, SEC); VT-BLK-L3-0532.
- **EN-L3-533** [MUST] All received TLVs (IPv4 options, IPv6 extension headers/options, ND options, DHCP options,
  DNS records) MUST be bounds-checked against the containing length before use; a malformed element causes discard
  of the message (or, for DHCP, of the option if the option is self-contained). *Ref:* RFC 6274 §3; RFC 8200 §4; RFC 2131 §4.1; RFC 1035 §4.1. *Verify:* I (design) + BLK (IF-12 rng monitor) + T (statistical on the wire, TOPO-1, SEC); VT-BLK-L3-0533.
- **EN-L3-534** [MUST] Martian and spoofed-source filtering per EN-L3-055 and EN-L3-130 MUST apply before any state
  change. *Ref:* RFC 1122 §3.2.1.3; RFC 6890. *Verify:* I (design) + BLK (IF-12 rng monitor) + T (statistical on the wire, TOPO-1, SEC); VT-BLK-L3-0534.
- **EN-L3-535** [SHOULD] Neighbor-entry creation for INCOMPLETE state SHOULD be rate-limited
  (`L3.NBR_NEW_RATE`, default 50/s) to mitigate off-link scanning of large IPv6 subnets. *Ref:* RFC 6583 §6.2. *Verify:* I (design) + BLK (IF-12 rng monitor) + T (statistical on the wire, TOPO-1, SEC); VT-BLK-L3-0535.
- v1 limitation (Project Lead, OI-L3-26 closed): there is no device-to-host hairpin (EN-L3-621); a device socket cannot reach host services on a shared address, and traffic between the stacks in separate-MAC mode needs the wire.

Residual risks (no requirement; for SEC threat model): ARP/ND spoofing on-link (no SEND/RFC 3971 support),
  rogue DHCP/RA servers, DNS spoofing by on-path attackers (DNSSEC validation and DNS-over-TLS are out of v1 and reserved for future work, OI-L3-06), and ICMP
  attacks against transport (mitigated in spec/21 via RFC 5927 checks). These are reported to the Security Engineer
  via OI-L3-07.

## 16. Counters, drop reasons, events and test support

### 16.1 Counters and drop-reason codes

- **EN-L3-560** [MUST] NET MUST maintain per-LIF, per-family 64-bit, non-wrapping-in-practice (saturating), clear-on-write
  counters readable through IF-18, modelled on IP-MIB ipSystemStats: InReceives, InHdrErrors, InAddrErrors,
  InUnknownProtos, InTruncatedPkts, InDiscards, InDelivers, OutRequests, OutNoRoutes, OutDiscards, OutFragReqds,
  OutFragCreates, ReasmReqds, ReasmOKs, ReasmFails; ICMP in/out per type; neighbor-resolution failures; DAD/ACD
  conflicts; DHCP state transitions; DNS queries/timeouts/cache hits; the IPv4 link-local, optimistic-DAD, DHCPv6 Reconfigure, mDNS and SNTP counters
  named in §8.4, §8.1, §12, §13.3 and §13.4; and one counter per drop reason below. CSR
  encoding is owned by REG/MGT. *Ref:* RFC 4293 §5; ARCH 00 EN-ARCH-018; IFC 01 EN-IFC-023. *Verify:* T: each drop reason is provoked by a VER fuzz/negative case and its counter increments by exactly the number of dropped datagrams.
- **EN-L3-562** [MUST] Every datagram/frame dropped by NET MUST be attributed to exactly one drop-reason code from the
  table below (values are the device-wide `DropCode`s of IFC 01 §3.12, 0x1001-0x1019), counted, and emitted on IF-20 trace
  when tracing is enabled. *Ref:* ARCH 00 §7.4, EN-ARCH-018; VER DFT-08 (OI-VER-05). *Verify:* T (fuzz triage: every injected malformed packet maps to its expected code).

| Code | Name | Where |
|---|---|---|
| 0x1001 | `HDR_INVALID` | IPv4/IPv6 header validation (EN-L3-050, EN-L3-130) |
| 0x1002 | `CSUM_BAD` | IPv4 header checksum / ICMP checksum |
| 0x1003 | `ADDR_NOT_OURS` | destination not ours (EN-L3-051) |
| 0x1004 | `SRC_MARTIAN` | martian/spoofed source (EN-L3-055) |
| 0x1005 | `PROTO_UNKNOWN` | unsupported protocol / next header (EN-L3-052, EN-L3-134) |
| 0x1006 | `OPT_MALFORMED` | IPv4 option / IPv6 extension header error (EN-L3-070, EN-L3-131..135) |
| 0x1007 | `SRCROUTE` | source-routed datagram (EN-L3-072) |
| 0x1008 | `FRAG_OVERLAP` | overlapping fragment (EN-L3-102) |
| 0x1009 | `FRAG_INVALID` | tiny/misaligned/oversize fragment, incomplete header chain (EN-L3-103, 107, 108) |
| 0x100A | `REASM_TIMEOUT` | reassembly timeout (EN-L3-105) |
| 0x100B | `REASM_EVICT` | reassembly context evicted (EN-L3-106) |
| 0x100C | `REASM_TOO_BIG` | exceeds `L3.REASM_MAX` (EN-L3-100) |
| 0x100D | `ND_INVALID` | ND/ARP validation failure, fragmented ND (EN-L3-190..192, 221, 222) |
| 0x100E | `HOLDQ_OVERFLOW` | neighbor hold-queue overflow (EN-L3-187) |
| 0x100F | `NEIGH_FAILED` | resolution failed, held datagrams freed (EN-L3-007) |
| 0x1010 | `NO_ROUTE` | no route / no source address on TX |
| 0x1011 | `ICMP_RATELIMIT` | ICMP error suppressed by rate limit (EN-L3-305) |
| 0x1012 | `ICMP_NO_FLOW` | ICMP error quoting no known flow (EN-L3-009) |
| 0x1013 | `NOBUF` | buffer pool exhausted (EN-L3-502) |
| 0x1014 | `TABLE_FULL` | neighbor/route/destination/prefix table full (EN-L3-181, 229, 340, 350) |
| 0x1015 | `EH_LIMIT` | extension-header chain limits (EN-L3-135) |
| 0x1016 | `DHCP_DNS_INVALID` | DHCP/DNS response failing validation (EN-L3-382, 390, 452); interim code for rejected mDNS, SNTP and DHCPv6 Reconfigure messages (EN-L3-425, 465, 472, 483), told apart by local counters until IFC assigns codes (OI-L3-31) |
| 0x1017 | `FRAG_ORPHAN` | orphan fragment dropped at timeout or eviction, or whose flow could not be decided (EN-L3-625); REG `NET_REASM_LIMIT` (21) |
| 0x1018 | `HOSTFWD_FAIL` | host copy could not be queued on IF-30 `to_host` (host ring full, `PKT_RX` exhausted, or `to_host` credits exhausted) (EN-L3-620); REG `NET_NOBUF` (26) |
| 0x1019 | `L2_MISROUTE` | frame delivered to NET against the steering contract (EN-L3-606); REG `NET_POLICY` (25) |

### 16.2 IF-19 event codes (NET 0x20xx; IFC 01 §3.12)

| Code | Severity | Event |
|---|---|---|
| 0x2001 | WARN | Table/pool exhaustion (`evt.ctx` = drop-reason code) |
| 0x2002 | INFO | Address state change (tentative/preferred/deprecated/removed) |
| 0x2003 | WARN | DAD failure (IPv6) |
| 0x2004 | WARN | ACD conflict / address abandoned (IPv4) |
| 0x2005 | INFO | DHCPv4/DHCPv6 lease bound/renewed |
| 0x2006 | WARN | DHCP lease lost (NAK or expiry) |
| 0x2007 | INFO | Default router added/removed |
| 0x2008 | WARN | IF-30/IF-04/IF-05/IF-06 protocol violation (EN-IFC-014) |
| 0x2009 | WARN | Steering rule-set sync failure or steering table full (EN-L3-630, EN-L3-631) |
| 0x200A | INFO | Coexistence mode and rule set installed (EN-L3-601) |
| 0x200B | WARN | mDNS name conflict, rename or no free name (EN-L3-470); proposed in v0.7.3 |
| 0x200C | INFO | Device port set changed, `evt.ctx` = `gen` (EN-L3-666); proposed in v0.7.3 |
| 0x200D | WARN | Shared-IP enable refused, port set unacknowledged or host overlap reported, mDNS disabled by shared-IP (EN-L3-475, 665, 666); proposed in v0.7.3 |

### 16.3 State snapshots (DFT-07) and loopback (DFT-01)

- **EN-L3-563** [MUST] NET MUST provide read-only snapshots, through IF-06 `neigh_dump`/`addr_dump` and through IF-18
  CSR windows, of: the neighbor table (all fields of §7.1 except pending datagrams), address list with DAD/ACD state and
  lifetimes, routing table, destination cache (next hop, PMTU, age), reassembly contexts in use, DHCPv4/DHCPv6 client
  state and lease timers, DNS cache/in-flight queries, IPv4 link-local state, mDNS state and name (EN-L3-478) and the shared-IP port set (§17.13 id 14); snapshots MUST NOT perturb protocol behavior. *Ref:* VER DFT-07 (OI-VER-10); IFC 01 EN-IFC-023. *Verify:* T: compare snapshot contents with the scripted protocol history; BLK: no extra wire traffic during snapshot.
- **EN-L3-564** [MUST] NET MUST support an internal loopback: datagrams to any own address (and 127/8, ::1) MUST be
  delivered via IF-04 `rx` without reaching IF-30, so that an XPT/SCE socket-to-socket test (VER DFT-01 d) runs without
  a peer or link. With a shared IP, loopback never reaches the host path (EN-L3-621). *Ref:* RFC 1122 §3.2.1.3(g), §3.3.6 (local delivery); VER DFT-01 (OI-VER-04). *Verify:* T with link down: TCP and UDP sockets connect to a local address and exchange data; MAC TX counters unchanged.
- **EN-L3-565** [MUST] Pool occupancy attributable to NET (REASM cells held, CTRL cells held, hold-queue cells) MUST be
  readable through IF-18 as current value and high-water mark, for end-of-test leak checks. *Ref:* VER DFT-07 / OI-VER-10; ARCH 00 EN-ARCH-017. *Verify:* T: after each test, current occupancy returns to its idle value.

### 16.4 Mapping to the device-wide `DropCode` (IFC 01 §3.12 v0.12.2; OI-L3-05 closed)

NET-local codes `n` are the device-wide `DropCode` 0x1000 + `n` (EN-IFC-036). IFC 01 v0.12.2 assigns 0x1001-0x1019,
including 0x1017 `FRAG_ORPHAN`, 0x1018 `HOSTFWD_FAIL` and 0x1019 `L2_MISROUTE`. REG Table 4.7 summary counters follow
the IFC mapping:

| `DropCode` | Name | REG `r` (Table 4.7) |
|---|---|---|
| 0x1017 | `FRAG_ORPHAN` | 21 `NET_REASM_LIMIT` (with 0x1009, 0x100B, 0x100C) |
| 0x1018 | `HOSTFWD_FAIL` | 26 `NET_NOBUF` (with 0x1013, 0x1014; `r` = 26 is requested of REG) |
| 0x1019 | `L2_MISROUTE` | 25 `NET_POLICY` (with 0x1004, 0x1008, 0x100D, 0x1012, 0x1016) |

`FRAG_ORPHAN` and `L2_MISROUTE` fit those buckets. `HOSTFWD_FAIL` is mapped to `NET_NOBUF` as assigned, but the
failure is "the host copy could not be queued on IF-30 `to_host`": that includes `PKT_RX` exhaustion (a buffer
shortage) and also a full host ring or exhausted `to_host` credits (`MAC_TOHOST_MAX`), which are not a NET buffer
shortage. The fine-grained IF-18 counter remains `HOSTFWD_FAIL`. NET keeps per-`DropCode` counters on IF-18. IF-19
drop reports use the `DropCode` in `evt.code` (0x1001-0x1019); NET event codes are 0x2001-0x200A plus the proposed 0x200B-0x200D of v0.7.3.

## 17. L2 host-path coexistence (v0.7)

Scope change (Project Lead, attributed to Scott, 2026-12-04): v1 adds an L2 packet path to the host operating system that
runs concurrently with the on-device stack on the same port (`FEAT_L2PT`, on in every `FEAT_PCIE` build, ARCH 00 v0.11).
This section specifies what NET does so that the two stacks coexist. The transport side is spec/21 §18. NET programs
device identity and flow ownership on IF-31 `steer` (PSW, spec/11-mac.md §12) and sends and receives device-path frames
on IF-30 `pkt_net`. Link events come from IF-29 via IF-30. Entries and descriptors carry `link_id` (`N_LINKS` default 1,
range 1-4).

### 17.1 Model, terms and alignment

**Terms.** *Device path*: frames delivered to NET on IF-30 (and onward to XPT, TLS, SCE). *Host path*: frames delivered
to the host OS over the L2 rings, in the host packet pool (ARCH/IFC name `PKT_RX`; the former name `L2_HOST` is retired). *PSW*: the packet-switch classifier above IF-29 (spec/11-mac.md §12). *Steering actions*: TO_DEVICE, TO_HOST,
DUP_BOTH, DROP, each with a per-copy counter; first match by priority. *Physical copy*: a DUP_BOTH or host-bound delivery
writes a copy of the frame into host-path cells; the device path keeps the original cells (EN-MAC-290, EN-ARCH D-15,
EN-L3-645). *Protected set*: frames PSW always sends to the device stack; NET publishes it through IF-31. *Master /
follower*: for a shared IP, the path that runs address configuration and answers neighbor requests (EN-L3-613).

**Modes in v1.**

| Mode | How enabled | MAC | IP addresses | Default |
|---|---|---|---|---|
| Host path off | `L2_ADMIN` ENABLE = 0 or `FEAT_L2PT` not built | device only | device only | ENABLE default 0; `FEAT_L2PT` on in PCIe builds |
| Separate-MAC, separate-IP | ENABLE = 1, `L3.SHARED_IP` = OFF, `FEAT_SHARED_MAC` off or not enabled | `MAC_dev` != `MAC_host` | distinct | **Recommended default** when the host path is on |
| Shared-IP under separate MACs | ENABLE = 1, `L3.SHARED_IP` = ON, still `MAC_dev` != `MAC_host` | distinct | one or more addresses shared | Off; `L2_ADMIN`, LIF down, blockable by `L2_LOCK` |
| Shared-MAC (`FEAT_SHARED_MAC`) | ENABLE = 1 and the feature enabled | one MAC | distinct or shared (`L3.SHARED_IP`) | **Optional**, off by default, admin-enabled, lockable off by `L2_LOCK`. Rationale (Project Lead): a single MAC is unavoidable for the planned Wi-Fi link (an 802.11 station association carries one MAC) and for switch ports with port security |

Security's controls (EN-SEC-233, 234, 236, 237 and, when `FEAT_SHARED_MAC` is on, EN-SEC-238..244) are mandatory in
every mode that is on. EN-SEC-239 covers shared-IP under separate MACs. Unmatched unicast always DROPs (REG 40 v0.4,
MGT 42 v0.2, EN-SEC-211, EN-SEC-240). The withdrawn MGT keys `l2.enable`, `l2.mac_mode`,
`l2.mac`, `l2.default_policy` and EN-MGT-018 are not used; path configuration is `L2_ADMIN` (REG 40 Table 4.9), and
`tcp.ephemeral_low`/`high` remain MGT class-N keys.

**Alignment.**

| Source | Treatment here |
|---|---|
| ARCH 00 / IFC 01 v0.12.2 | As v0.12.1, plus: IF-30 `to_host` carries physical copies of the original fragments into `PKT_RX`, never a reassembled datagram (ARCH §5.6, EN-SEC-236); 0x1017-0x1019 assigned in IFC §3.12; in SHARED mode the miss action is forced to DROP and TO_HOST misses are refused (EN-SEC-240). |
| SEC 31 v0.3.3 EN-SEC-238..244, EN-SEC-239 | Adopted. OI-L3-24 and OI-L3-29 resolved. EN-SEC-235 is deleted. ARP/ND for a device-stack target is DEVICE only; ownership is (proto, dest IP, dest L4 port); unmatched unicast DROP; host copies only (`PKT_RX`); fragments of a shared address may go to NET with an *additional* orphan quota; the host never sees a device DHCP message; fail-closed bank swap (EN-SEC-242); sticky shared-MAC-off lock until an ownership-authenticated change (EN-SEC-243); IF-32 PTK/GTK isolation (EN-SEC-244, NET role only). Shared-IP under separate MACs is EN-SEC-239 |
| REG 40 v0.4, MGT 42 v0.2 | `L2_ADMIN` parameters, `MAC_HOST` != `MAC_dev`, `L2_LOCK`. New keys for `L3.SHARED_IP`, `FEAT_SHARED_MAC` enable, master/echo and host-port reservations are requested in OI-L3-25. REG `NUM_RULES` is still >= 8 (HW raising it to report `N_STEER`, floor 32) |
| MAC/PSW 11 §12 and HW corrections | Physical copies (EN-MAC-290); `N_STEER` min/default 32, 64 recommended for multi-LIF; LIF and `link_id` on entries; `IS_FRAG` / `FIRST_FRAG` / `L4_UNPARSED`; independent DUP_BOTH copies; bank swap within 5 ms, `ACTIVE_BANK`, IF-26; multicast in per-path tables not `N_STEER`. ARP/ND classified by target address |
| VER 50 EN-VER-086..088 | Unmatched unicast DROP now matches the VER proposed default more closely (OI-L3-27). ARP/ND split and no cross-path learning remain EN-L3-638/639 |

### 17.2 Modes and parameters

| Parameter | Default | Where | Meaning |
|---|---|---|---|
| `L2_ADMIN` ENABLE, MAC_HOST, ALLOW_DEV_IP, ALLOW_HOST_TO_DEV, L2_LOCK | 0, factory+1, 0, 0, 0 | REG 40 Table 4.9 | Host-path enable and policy; ENABLE and MAC_HOST take effect with rings down |
| `tcp.ephemeral_low` / `tcp.ephemeral_high` | 49152 / 65535 (separate-IP); **61000 / 65535** when `L3.SHARED_IP` = ON and the keys were not set explicitly (EN-TCP-596) | MGT 42 0x0605 / 0x0606 (class N; "unset" sentinel requested, OI-L3-30) | Device ephemeral range |
| `HOST_PORTS_REPORT` | none held | management path, proposed command (OI-L3-30) | Host driver's acknowledgement of a published port set, the gate for enabling shared-IP (EN-L3-665) |
| `L3.SHARED_IP` | OFF | `L2_ADMIN` key requested in OI-L3-25; class N, `L2_LOCK` | Shared-IP under separate MACs, or under `FEAT_SHARED_MAC` |
| `L3.SHARED_ADDR_MASTER` | HOST | as above | Who configures and defends a shared address |
| `L3.SHARED_ECHO` | HOST | as above | Who answers echo for a shared address |
| `FEAT_SHARED_MAC` enable | OFF | `L2_ADMIN`, only if the tag is built (CAP_FEAT bit 25); class N, `L2_LOCK` and sticky `SHARED_MAC_OFF` (EN-L3-662) | Optional one-MAC mode (EN-L3-644, EN-SEC-238) |
| `SHARED_MAC_OFF` (proposed `ADMIN_LOCK` bit) | 0 | REG, per EN-SEC-243 | Sticky lock-off; cleared only by an ownership-authenticated change (EN-L3-662) |
| `N_STEER` | 32 (min 32; 64 recommended when `L3.LIF_MAX` > 1 or `N_LINKS` > 1) | PSW (IF-31), reported as REG `NUM_RULES` | Steering rule entries |
| `L3.STEER_DEV_PORTS_MAX` / `L3.STEER_HOST_PORTS_MAX` | 8 / 4 | build | Device-port and host-port rule entries (per link, per LIF) |
| `L3.HOST_RES_MAX` | 64 | build | Host port reservations kept |
| `L3.STEER_SYNC_MAX_MS` | 5 | runtime | Bound for one IF-31 `commit` and claim acknowledgement |
| `L3.REASM_HOSTPASS_MAX` | 32 | build | Pass-through contexts for host-owned fragments |
| `L3.REASM_ORPHAN_MAX` / `L3.REASM_ORPHAN_BYTES_MAX` | 4 / 8 KiB | build | Additional orphan contexts and bytes (not taken from the device REASM budget) |
| `L3.FOREIGN_NEIGH_PPS` | 1000 | runtime | Foreign-target ARP/ND frames processed per second |
| `N_LINKS` | 1 (range 1-4) | ARCH | `link_id` on IF-30/IF-31 and in NET tables |

- **EN-L3-600** [MUST] NET MUST determine its L2 coexistence mode from `FEAT_L2PT`, the `L2_ADMIN` ENABLE and MAC_HOST
  parameters, `L3.SHARED_IP` and (when built) the `FEAT_SHARED_MAC` enable: (1) ENABLE = 0 or `FEAT_L2PT` not built:
  no host path and every accepted frame goes to the device path; (2) ENABLE = 1, `FEAT_SHARED_MAC` off, `L3.SHARED_IP`
  = OFF (the default when the host path is on): separate-MAC, separate-IP (§17.3); (3) ENABLE = 1, `FEAT_SHARED_MAC`
  off, `L3.SHARED_IP` = ON: shared-IP under separate MACs (§17.4); (4) ENABLE = 1 and `FEAT_SHARED_MAC` enabled:
  shared-MAC (§17.5), with or without `L3.SHARED_IP`. NET MUST refuse a configuration in which `MAC_host` equals
  `MAC_dev` unless `FEAT_SHARED_MAC` is on (`ST_INVAL` / `L2_MAC_INVALID`). ENABLE, MAC_HOST, `L3.SHARED_IP`,
  `L3.SHARED_ADDR_MASTER`, `L3.SHARED_ECHO`, the `FEAT_SHARED_MAC` enable and `tcp.ephemeral_low`/`high` take effect
  only with the LIF down (and are blockable by `L2_LOCK` where `L2_ADMIN` applies); NET MUST rebuild coexistence state
  on the next LIF up. The withdrawn keys `l2.enable`, `l2.mac_mode`, `l2.mac`, `l2.default_policy` and EN-MGT-018 MUST
  NOT be consulted. *Ref:* REG 40 v0.4 Table 4.9, EN-REG-137; MGT 42 v0.2; SEC 31 v0.3.3 EN-SEC-217, EN-SEC-238,
  EN-SEC-239; ARCH 00 v0.12 `FEAT_L2PT`, `FEAT_SHARED_MAC` (CAP_FEAT bit 25, EN-ARCH-032); design (OI-L3-25).
  *Verify:* T (DEV, TOPO-9, both host transports): each class-N parameter is
  rejected while the LIF is up and applied when down; `L2_LOCK` blocks the `L2_ADMIN` changes; the four modes read
  back as specified (EN-L3-642); VT-DEV-L3-0600.
- **EN-L3-601** [MUST] NET MUST derive the steering rule set of §17.8 for the active mode from its own tables and MUST
  install it in PSW through IF-31 (`entry_set` / `dev_addr_set` / `commit`) as one atomic bank swap before the LIF is
  declared up and before any frame can reach the device path (fail-closed: until the first `commit` is acknowledged
  the device path receives no frames). Unmatched unicast MUST DROP in every mode (EN-L3-660). While `FEAT_SHARED_MAC`
  is on, the miss action is forced to DROP and a request to program TO_HOST as the miss action MUST be refused
  (ARCH 00 v0.12.1, EN-SEC-240). In separate-MAC modes a programmed `MAC_host` match (S2) is a hit, not a miss, and is
  the only way unknown unicast reaches the host; NET MUST NOT program a miss action that delivers unknown unicast to
  the device or the host.
  SHARED-mode IF-31 flow entries and the SHARED ARP/ND and identity rules of EN-ARCH-033 MUST be programmed only when
  `FEAT_SHARED_MAC` is built and SHARED mode is enabled; otherwise NET MUST NOT issue those operations (PSW would
  return `ST_UNSUPP`, EN-IFC-033). Shared-IP under separate MACs still programs IF-31 ownership entries (EN-SEC-239,
  EN-L3-612). *Ref:* IFC 01 v0.12 IF-31, EN-IFC-033; ARCH 00 v0.12 EN-ARCH-032, EN-ARCH-033; REG 40 v0.4; SEC 31
  EN-SEC-211, EN-SEC-238, EN-SEC-240; spec/11-mac.md §12. *Verify:* BLK (IF-31 monitor) + T (DEV, TOPO-9): no frame
  reaches the device path before the first acknowledged commit; an unmatched unicast frame is dropped and counted in
  each mode; a build or mode without `FEAT_SHARED_MAC` issues no SHARED-mode entries; VT-DEV-L3-0601.

### 17.3 Separate-MAC, separate-IP mode (default when the host path is on)

`MAC_dev` (`link.mac`) and `MAC_host` (`L2_ADMIN` MAC_HOST) are distinct. Each stack has its own IP addresses. Unicast
is steered by destination MAC: `MAC_dev` to the device path, `MAC_host` to the host path, anything else DROP. Each
stack answers ARP/ND only for its own addresses and never proxies. This is the recommended v1 mode.



The device stack has its own MAC and its own IP addresses; the host OS has `l2.mac` and its own addresses. Frames are
steered by destination MAC. Each stack answers for its own addresses only and never proxies.

- **EN-L3-602** [MUST] In SEPARATE-MAC mode NET MUST use only the device MAC (`link.mac`) as the source of every frame
  it originates and as its own link-layer identity, MUST NOT originate a frame with the host MAC (`l2.mac`), and MUST
  NOT treat any address configured on the host path as its own. NET MUST refuse to bring a LIF up with `l2.mac` equal
  to `link.mac`. *Ref:* MGT 42 §4.2 (`l2.mac`, `link.mac`); SEC 31 EN-SEC-217; RFC 826; design. *Verify:* T (CONF,
  TOPO-9, both host transports): capture every NET-originated frame over a run with the host path active, source MAC
  is always `link.mac`; equal MACs refused; VT-CONF-L3-0602.
- **EN-L3-603** [MUST] In every mode NET MUST answer an ARP request only when the target protocol address is an IPv4
  address assigned to the LIF that NET owns under §17 (in SHARED-MAC with a shared IP: only as address master,
  EN-L3-613); NET MUST NOT send proxy ARP replies for any other address, including addresses used by the host path,
  MUST ignore (silently, counted `ARP_FOREIGN`) requests for other targets, and MUST answer with the device MAC as
  sender hardware address. *Ref:* RFC 826; RFC 1122 §2.3.2.1; RFC 1027 §2 (proxy ARP, not provided); MGT 42 §4.10.
  *Verify:* T (CONF, TOPO-9, CS-ARP): ARP requests for a device address, a host address and a third-party address with
  both paths active: only the owner replies, NET is silent for the other two, `ARP_FOREIGN` increments;
  VT-CONF-L3-0603.
- **EN-L3-604** [MUST] In every mode NET MUST send a Neighbor Advertisement only for a target address that NET owns
  under §17 and that is not tentative (RFC 4862 §5.4.3), MUST NOT proxy (RFC 4861 §7.2.8) for host-path addresses,
  MUST ignore (silently, counted `ND_FOREIGN`) Neighbor Solicitations for other targets, and MUST NOT send Router
  Advertisements. *Ref:* RFC 4861 §7.2.3, §7.2.4, §7.2.8; RFC 4862 §5.4.3; MGT 42 §4.10. *Verify:* T (CONF, TOPO-9,
  CS-ND/MLD): NS for a device address, a host address, a tentative device address: one NA, none, none; `ND_FOREIGN`
  increments for the host target; VT-CONF-L3-0604.
- **EN-L3-605** [MUST] NET MUST send DAD Neighbor Solicitations, ACD probes and announcements, gratuitous ARP and
  unsolicited Neighbor Advertisements only for addresses that NET owns under §17 (never in SHARED-MAC with a shared IP
  for a follower address, EN-L3-614), only with the device MAC as source, and MUST NOT probe, announce, defend or
  claim an address of the host path. The same IP address on both paths in SEPARATE-MAC mode is a misconfiguration that
  NET cannot detect unless the conflicting frame is received from the wire. *Ref:* RFC 5227 §2.1, §2.3, §2.4; RFC 4862
  §5.4; RFC 4861 §7.2.6. *Verify:* T (CONF, TOPO-9, CS-ARP + CS-ND/MLD): bring up device and host addresses; capture
  shows probes/announcements only for the device address with the device MAC; VT-CONF-L3-0605.
- **EN-L3-606** [MUST] In SEPARATE-MAC mode the rule set MUST send unicast frames with destination `link.mac` to the
  device path and with destination `l2.mac` to the host path (§17.8 S1, S2); NET MUST NOT receive a frame whose
  destination MAC is `l2.mac`, and if one is delivered NET MUST drop it with drop reason `L2_MISROUTE` and count it.
  *Ref:* Hardware Engineer (next 11 §12 revision; SEPARATE-MAC delivery is by destination MAC, S1/S2); REG 40 §4.6; SEC 31 EN-SEC-211, EN-SEC-240. *Verify:* T (DEV, TOPO-9):
  unicast frames to each MAC with both paths active are delivered to exactly one path (EN-VER-086); a forced
  mis-delivery increments `L2_MISROUTE`; VT-DEV-L3-0606.
- **EN-L3-607** [MUST] In every coexistence mode: (a) ARP or ND whose target (ARP target protocol address, ND target
  address, or a source link-layer option announcing that address) is a device-stack address, including a
  device-mastered shared address, MUST be steered TO_DEVICE only and MUST NEVER be delivered or copied to the host
  path (EN-SEC-233, EN-L3-646). Broadcast or multicast ARP/ND whose target is not a device-stack address MAY be
  replicated (DUP_BOTH, as a physical copy, EN-L3-645) so the host can answer for its own addresses; NET MUST NOT
  answer them and MUST NOT learn from them except as EN-L3-638 and EN-L3-639 require. Unconditional DUP_BOTH of all
  broadcast ARP is forbidden. (b) A DHCPv4 or DHCPv6 message of a device-stack client MUST NEVER be delivered or
  copied to the host path (EN-SEC-237, EN-L3-658). (c) Every other broadcast frame goes to the host path only, except
  as §17.8 programs otherwise; NET MUST NOT receive it (device UDP endpoints therefore receive no broadcast datagrams
  in v1 except DHCP replies, OI-L3-26 closed). NET's DHCPv4 client keeps the broadcast flag 0 (EN-L3-386) so replies
  are normally unicast to `MAC_dev`. *Ref:* RFC 826; RFC 4861; RFC 2131 §4.1; RFC 8415; SEC 31 EN-SEC-233, EN-SEC-237;
  IFC 01 IF-31 `dev_addr_set`. *Verify:* T (CONF, TOPO-9, CS-ARP + CS-ND/MLD + CS-DHCPv4): ARP/NS for a device address
  is absent from the host path; ARP/NS for a host address may appear on both and is answered only by the owner; a
  device DHCP exchange is absent from the host path; VT-CONF-L3-0607.
- **EN-L3-608** [MUST] Multicast MUST be replicated per path membership: NET's group memberships (EN-L3-004) are
  device-path memberships; NET MUST register them with the MAC filter as device-path entries, so that a multicast
  frame is delivered to the device path if and only if the group is in the device-path membership set and to the host
  path if and only if it is in the host path's set (both when in both). NET MUST call `filter_clr` only on its own
  1->0 reference-count transition, which MUST NOT remove delivery to the host path, and MUST NOT enable all-multicast
  or promiscuous delivery. Per-path multicast membership uses the PSW per-path tables (not `N_STEER` entries). A group present on both paths is delivered by physical copy (EN-L3-645). *Ref:* RFC 1112 §6.4; RFC 4291 §2.7.1; HW 11 draft (multicast per path membership); REG 40
  §4.6 (L2_MC_HASH, ALLMULTI). *Verify:* T (CONF, TOPO-9): group G joined by both paths, device leaves: host still
  receives, device does not; host leaves, device still receives; all-multicast stays off; VT-CONF-L3-0608.
- **EN-L3-609** [MUST] IGMP and MLD queries (IPv4 protocol 2; ICMPv6 type 130) are replicated to both paths and each
  path answers only for its own memberships. NET MUST send IGMP/MLD reports only for device-path memberships, MUST NOT
  report or suppress on behalf of host-path groups, and MUST NOT apply report suppression based on reports it has
  seen; the membership seen by the network is the union of the two paths' reports. *Ref:* RFC 2236 §3; RFC 3376 §5;
  RFC 2710 §4; RFC 3810 §5; HW 11 draft. *Verify:* T (CONF, TOPO-9, CS-ND/MLD): a general query yields one report per
  path for exactly that path's groups; withdrawing the device's membership while the host remains yields a
  leave/report change for the device group only; VT-CONF-L3-0609.

### 17.4 Shared-IP under separate MACs (`L3.SHARED_IP` = ON, `MAC_dev` != `MAC_host`)

One or more IP addresses are used by both stacks; the MACs stay distinct. `L3.SHARED_IP` is an `L2_ADMIN` option,
default OFF, changeable only with the LIF down and blockable by `L2_LOCK`. The default address master and echo owner
are HOST (Project Lead, OI-L3-26 closed). Ownership of TCP and UDP on a shared address is the match (IP protocol,
destination IP, destination L4 port), never port alone (EN-SEC-234, EN-L3-612). Because the default master is HOST,
peers ARP the shared address to `MAC_host`, so PSW steers a frame for a device-owned (proto, shared IP, port) to
the device path even when the destination MAC is `MAC_host`. Link-local and any non-shared device address continue to
follow destination MAC / destination IP. EN-SEC-233, 234, 236 and 237 apply, and for shared-MAC EN-SEC-238..244 (EN-SEC-235 is deleted). There is no device-to-host hairpin in v1 (EN-L3-621,
§15 and §17.12).

### 17.5 Shared-MAC mode (`FEAT_SHARED_MAC`)

This mode is optional in v1, tagged `[FEAT_SHARED_MAC]`, present only when the tag is built (ARCH 00 v0.12, CAP_FEAT
bit 25, default off). It is admin-enabled, changeable only with the LIF down, lockable by `L2_LOCK`, and lockable off
by the sticky `SHARED_MAC_OFF` bit until an ownership-authenticated change (EN-L3-644, EN-L3-662, EN-SEC-238, 243).
The rationale: a single MAC is unavoidable for the planned Wi-Fi link (an 802.11 station association carries one MAC)
and for switch ports with port security. Separate MACs remain the default and recommended mode. When the tag is not
built, or the mode is not enabled, NET refuses an enable request (`ST_UNSUPP` or `ST_PERM`) and does not program
SHARED-mode IF-31 flow entries, SHARED ARP/ND ownership rules, or SHARED-mode IF-30 `to_host` use (EN-L3-644,
EN-ARCH-033, EN-IFC-033).

When the mode is on, Security's mandatory controls EN-SEC-238..244 apply: PSW flow steering by (proto, destination IP,
destination L4 port) ownership (EN-SEC-240), unmatched unicast DROP, host copies only, egress IP+port / ARP-ND / DHCP
anti-spoofing (EN-SEC-241), an ownership map published before the first packet with a fail-closed bank swap
(EN-L3-629, EN-L3-661, EN-TCP-581, EN-SEC-242), and IF-32 PTK/GTK isolation (EN-L3-663, EN-SEC-244). EN-SEC-233, 234,
236 and 237 also apply. Distinct IPs or `L3.SHARED_IP` may be used under the one MAC.

One MAC; ownership by IP address. No port ownership is needed, because the two stacks never use the same IP address.

- **EN-L3-610** [MUST] [FEAT_SHARED_MAC] In SHARED-MAC mode with `L3.SHARED_IP` = OFF the device path owns the IP
  addresses assigned to the LIF and the host path owns all others: the rule set MUST match each device address exactly
  (destination IP) and send it to the device path (§17.8 A6), with no port-based ownership. ARP/ND classification
  follows EN-L3-607 and EN-L3-646 (a device-stack target is TO_DEVICE only and is never copied to the host; other
  requests MAY be replicated so each stack sees replies to its own requests), and NET MUST apply EN-L3-639 to
  replicas. Unmatched unicast DROPs (EN-L3-660, EN-SEC-240). *Ref:* SEC 31 v0.3.3 EN-SEC-238, EN-SEC-240, EN-SEC-233;
  ARCH 00 v0.12 EN-ARCH-033; RFC 826. *Verify:* T (CONF, TOPO-9, CS-IPV4 + CS-IPV6): with one MAC and two IPs, traffic
  to each IP reaches only its stack, ICMP echo to each IP is answered by its owner, fragments follow the destination
  IP, device-target ARP is absent from the host path; VT-CONF-L3-0610.
- **EN-L3-611** [MUST] [FEAT_SHARED_MAC] In both SHARED-MAC modes NET MUST NOT use the DUID-LL form or any identifier
  derived from the shared MAC alone as its DHCPv4 Client Identifier (EN-L3-384) or DHCPv6 DUID (EN-L3-422):
  `L3.DUID_TYPE` defaults to UUID, and NET MUST generate link-local and SLAAC interface identifiers with RFC 7217
  (stable, secret-keyed), never from the shared MAC. The DHCPv4 `chaddr` is the shared MAC (unavoidable) and the
  server distinguishes the two clients by Client Identifier. The prohibition on DUID-LL from the MAC applies when
  `FEAT_SHARED_MAC` is on (one MAC); under separate MACs a DUID-LL from `MAC_dev` is unique and remains the default.
  *Ref:* RFC 4361 §6.1; RFC 8415 §11; RFC 7217 §5; RFC 2131 §4.2; SEC 31 EN-SEC-238. *Verify:* T (CONF,
  TOPO-9, CS-DHCPv4/CS-DHCPv6): host and device with the same MAC obtain distinct leases from one server; DUIDs
  differ; device IIDs differ from the EUI-64 of the MAC; VT-CONF-L3-0611.

One MAC and one IP address are used by both stacks; ownership is by TCP/UDP port. The device owns its listening ports, its
ephemeral range and its connections; unmatched unicast DROPs; host-owned ports are TO_HOST. The split of ARP, ND, ICMP and fragments:

| Traffic to the shared address | Steered to | Who acts |
|---|---|---|
| TCP/UDP at a device-owned port or in the device ephemeral range | device | XPT (RFC behavior, RST/ICMP allowed) |
| TCP/UDP at a host-owned (reserved) port | host (TO_HOST) | host stack; device sends no RST, no ICMP error |
| unmatched unicast | DROP (EN-L3-660, EN-SEC-240) | neither path |
| ARP/ND whose target is a device-stack address | device | master answers; never copied to the host (EN-L3-646) |
| ARP/ND whose target is not a device-stack address | MAY DUP_BOTH | each path ignores foreign targets |
| IGMP/MLD queries | DUP_BOTH | both paths |
| DHCPv4/DHCPv6 of a device client (UDP/68, UDP/546) | device (EN-L3-658) | never seen by the host |
| ICMP/ICMPv6 echo | device or host per `L3.SHARED_ECHO` | exactly one path |
| other ICMP/ICMPv6 (errors, redirect) | device, then demux by the quoted 5-tuple | device flow -> XPT; otherwise hand-off to host |
| IP fragments | device | NET attributes and copies host-owned originals to the host on IF-30 `to_host` (§17.6), only while the mode (or `L3.SHARED_IP`) is on |

- **EN-L3-612** [MUST] When `L3.SHARED_IP` = ON, or in `FEAT_SHARED_MAC` when a shared or device address is
  demultiplexed by port, ownership of a frame is the match (IP protocol, destination IP, destination L4 port), never
  the port alone; TCP and UDP are independent namespaces (EN-SEC-234). The device-owned set, per (`link_id`, protocol,
  destination IP), is: (a) every port with a device listener, bound UDP endpoint or SCE/TLS listener; (b) the local
  port of every device connection, SYN-cache entry and TIME-WAIT entry; (c) the whole device ephemeral range
  `tcp.ephemeral_low`..`high`; (d) NET's internal client ports (DHCP, DNS, `N_INT_CONN`), which are ephemeral ports in
  (c). The set is published before the first packet (EN-L3-629) and held until the last (EN-L3-627, EN-TCP-582). A
  host reservation MUST NOT overlap it (EN-L3-628). In separate-IP mode the match is in addition to, not instead of,
  the destination-MAC / destination-IP rule. *Ref:* SEC 31 v0.3.3 EN-SEC-234, EN-SEC-211, EN-SEC-239, EN-SEC-240;
  MGT 42 `tcp.ephemeral_low/high`; IFC 01 IF-31; ARCH 00 v0.12 EN-ARCH-033. *Verify:* T (CONF, TOPO-9): a segment to a
  device-owned port on the shared IP and `MAC_host` reaches
  the device path; a segment to the same port on a non-shared host IP does not; a non-owned port on the shared IP goes
  to the host or is dropped as specified, never answered with RST/ICMP by the device; VT-CONF-L3-0612.
- **EN-L3-613** [MUST] With `L3.SHARED_IP` = ON each shared address has one address master, `L3.SHARED_ADDR_MASTER` =
  HOST (default) or DEVICE. The master runs address acquisition (DHCPv4, DHCPv6, SLAAC, RS), DAD/ACD, gratuitous
  announcements, and answers ARP, NS and (per `L3.SHARED_ECHO`) echo for the shared address; the other path is the
  follower. HOST: address, prefix, routers and DNS servers for the shared address are supplied to NET through the
  management path (IF-06 static configuration, OI-L3-25) and NET is the follower. DEVICE: NET runs acquisition and
  publishes the result to the host driver through the management event path (IF-06 address events, REG 0x0203); the
  host stack must be configured not to acquire or answer for the address (host-side requirement, OI-L3-25). *Ref:* MGT
  42 §4.10; RFC 4862 §5; RFC 2131; RFC 8415; design. *Verify:* T (CONF, TOPO-9): with master HOST the device sends no
  DHCP/RS/DAD/ARP-announce for the shared address and uses the pushed configuration; with master DEVICE it acquires,
  defends and publishes it; VT-CONF-L3-0613.
- **EN-L3-614** [MUST] As follower for a shared address NET MUST NOT send DHCPv4/DHCPv6 messages or RS, form SLAAC
  addresses, run DAD or ACD, send gratuitous ARP or unsolicited NA, or answer ARP/NS for it, MUST NOT act on RA
  PIO/RDNSS or DHCP options for it (the master's configuration is authoritative), and MUST use the shared address as
  the source of its own flows. When the master removes the address through the management path NET MUST handle it as
  an address removal (EN-L3-605 does not apply; §12.6 of spec/21 applies to open connections). *Ref:* RFC 4862 §5.4;
  RFC 5227; design. *Verify:* T (CONF, TOPO-9): follower NET is silent for ARP/NS probes and requests for the shared
  address, ignores RA PIO for it, and tears down flows on address removal; VT-CONF-L3-0614.
- **EN-L3-615** [MUST] With `L3.SHARED_IP` = ON, ARP whose target is a device-stack address (including a
  device-mastered shared address) is TO_DEVICE only and MUST NEVER be copied to the host (EN-L3-607, EN-L3-646,
  EN-SEC-233). A request whose target is not a device-stack address MAY be replicated (DUP_BOTH, a physical copy,
  EN-L3-645). The address master answers requests for the shared address, the follower does not (counted
  `ARP_FOREIGN`); NET's own requests use the shared IP and MAC as sender, and NET MUST accept replies only under
  EN-L3-639. *Ref:* RFC 826; SEC 31 v0.3.3 EN-SEC-233, EN-SEC-240, EN-SEC-239; EN-L3-607. *Verify:* T (CONF, TOPO-9,
  CS-ARP): request for the shared IP produces exactly one reply, from the master, and a device-target request is
  absent from the host path; request by NET is answered; VT-CONF-L3-0615.
- **EN-L3-616** [MUST] With `L3.SHARED_IP` = ON, ND whose target is a device-stack address is TO_DEVICE only and MUST
  NEVER be copied to the host (EN-L3-607, EN-L3-646, EN-SEC-233). Other ND messages (ICMPv6 types 133-137) MAY be
  replicated. The master answers NS for the shared address (including DAD defense), runs SLAAC and processes RA; the
  follower neither answers nor acts on RA for shared-address configuration. Both resolve neighbors independently with
  NS using the shared address as source. *Ref:* RFC 4861 §7; RFC 4862 §5.4; SEC 31 EN-SEC-233, EN-SEC-240, EN-SEC-239.
  *Verify:* T (CONF, TOPO-9, CS-ND/MLD): NS for the shared address yields one NA and is absent from the host path when
  the target is device-owned; DAD NS from a third node is defended once, by the master; RA reaches both, only the
  master configures an address; VT-CONF-L3-0616.
- **EN-L3-617** [MUST] With `L3.SHARED_IP` = ON ICMP/ICMPv6 echo requests to a shared address are steered to exactly
  one path, selected by `L3.SHARED_ECHO` = HOST (default) or DEVICE (§17.8 B9). When DEVICE, NET replies
  (rate-limited, EN-L3-305); when HOST, NET neither receives nor answers them. Echo to a non-shared device address
  (link-local) is always answered by NET. *Ref:* RFC 1122 §3.2.2.6; RFC 4443 §4.2. *Verify:* T (CONF, TOPO-9,
  CS-ICMP): ping to the shared address gets exactly one reply under each setting; VT-CONF-L3-0617.
- **EN-L3-618** [MUST] With `L3.SHARED_IP` = ON all other ICMP/ICMPv6 messages to a shared address (destination
  unreachable, time exceeded, parameter problem, packet too big, redirect) are steered to the device path because the
  steering filter cannot match the quoted header (§17.8 B10); NET MUST parse the quoted datagram and attribute the
  message: quoted source address a shared address, protocol TCP or UDP and quoted source port owned by the device
  (EN-L3-612) -> deliver as IF-04 `icmp_ind` (EN-L3-009) and apply PMTU or redirect to NET state; quoted port not
  device-owned -> hand off to the host path (EN-L3-620) and apply nothing to NET state; quote shorter than the
  transport ports, or another protocol that NET did not originate -> hand off to the host path and also offer to the
  device flow lookup (no state change if nothing matches). Message types NET does not process are handed off to the
  host path. *Ref:* RFC 792; RFC 1191 §3; RFC 4443 §3; RFC 8201 §4; RFC 5927 §4; design. *Verify:* T (CONF, TOPO-9,
  CS-ICMP): packet-too-big quoting a device ephemeral port updates only the device PMTU cache; quoting a host port
  reaches only the host path and leaves the device cache unchanged; truncated quote reaches the host path;
  VT-CONF-L3-0618.
- **EN-L3-619** [MUST] With `L3.SHARED_IP` = ON NET MUST NOT send an ICMP error (port unreachable, protocol
  unreachable, any other) and XPT MUST NOT send a TCP RST (EN-TCP-583) for a datagram or segment whose destination
  port is not device-owned or whose IP protocol is not TCP, UDP or ICMP/ICMPv6; such a datagram is handed off to the
  host path unmodified (EN-L3-620). For device-owned ports RFC behavior is unchanged. *Ref:* RFC 9293 §3.10.7.1; RFC
  1122 §4.1.3.1; RFC 4443 §3.1; design. *Verify:* T (CONF, TOPO-9, CS-TCP + CS-UDP): SYN and UDP to an unowned port on
  the shared IP: no RST and no ICMP from the device, frame delivered to the host path; same probes to a closed
  device-owned port: RST/ICMP as before; VT-CONF-L3-0619.
- **EN-L3-620** [MUST] Whenever NET holds a frame that belongs to the host path (ICMP errors, host-owned fragments,
  any datagram not device-owned), NET MUST deliver it to the host path with its bytes unmodified (no hop-limit or TTL
  change, no checksum rewrite): this is L2 delivery, not forwarding (EN-L3-001). The delivery MUST be a physical copy
  into host-path cells (`PKT_RX`) of at most the frame length, with no other device-pool bytes and
  no cell sharing with the device path (EN-SEC-210, EN-L3-645); it MUST NOT use the CTRL or TX pools. If the host path
  cannot accept the copy NET MUST drop it with `HOSTFWD_FAIL` (0x1018) rather than wait, and MUST NOT stall device RX.
  `HOSTFWD_FAIL` covers a full host ring, an exhausted `PKT_RX` pool, or exhausted IF-30 `to_host` credits
  (`MAC_TOHOST_MAX`); it is mapped to REG `NET_NOBUF` (26) as assigned in IFC 01 §3.12, though not every cause is a
  NET buffer shortage (§16.4). This path is only for frames attributed to the host as specified in this section, not
  a general device-stack-to-host channel. For host-owned fragments, IF-30 `to_host` carries physical copies of the
  original fragments into `PKT_RX` cells, never a reassembled datagram (EN-SEC-236, ARCH 00 §5.6 v0.12.2). SHARED-mode
  use of `to_host` is issued only when `FEAT_SHARED_MAC` is built and enabled (EN-IFC-033). Shared-IP under separate
  MACs (EN-SEC-239) also uses `to_host` for those original-fragment copies when `L3.SHARED_IP` is on, independently of
  the tag. *Ref:* RFC 1122 §3.3.4; SEC 31 EN-SEC-210, EN-SEC-236, EN-SEC-239, EN-SEC-240; IFC 01 v0.12.2 IF-30
  `to_host`, EN-IFC-033, §3.12; ARCH 00 §5.6 v0.12.2; EN-MAC-290; design.
  *Verify:* T (DEV, TOPO-9) + BLK (IF-16 monitor): handed-off frames are byte-identical copies in host-path cells
  only; the device cells are freed or retained as specified and never appear on a host ring; a full host ring
  increments `HOSTFWD_FAIL` and never stalls NET RX; VT-DEV-L3-0620.
- **EN-L3-621** [MUST] There is no internal path between the device path and the host path (EN-SEC-219). A datagram
  that the device stack originates to its own address is delivered inside the device stack only (EN-L3-564); with
  `L3.SHARED_IP` = ON, one to the shared address whose destination port is not device-owned MUST fail locally with the
  no-route class (counted `L2_NOHAIRPIN`, mapped by XPT to `ST_UNREACH`) and MUST NOT reach the host path or the wire. This is a v1 limitation (Project Lead, OI-L3-26 closed): there is no device-to-host hairpin, so a device socket cannot reach host services on a shared address (`ST_UNREACH`), and in separate-MAC mode traffic between the two stacks needs the wire. A future hairpin would be a new requirement and a Security review. `ALLOW_HOST_TO_DEV` (EN-SEC-219) is a host-to-device exception only, default off. *Ref:* SEC 31 EN-SEC-215, EN-SEC-219; RFC 1122 §3.3.6. *Verify:* T (DEV, TOPO-9): device `connect` to the shared IP
  at a host-owned port fails with `ST_UNREACH`, no frame at the host path or on the wire, `L2_NOHAIRPIN` increments;
  VT-DEV-L3-0621.
- **EN-L3-622** [MUST] With `L3.SHARED_IP` = ON NET MUST NOT fragment IPv4 datagrams it originates (it treats
  `frag_allow` as false and reports `ST_NET_MSG_TOO_BIG`), because the 16-bit IPv4 Identification values of the host
  stack and NET are not coordinated and a collision would corrupt the remote's reassembly; IPv6 fragmentation (32-bit
  identification, EN-L3-109) is unaffected. *Ref:* RFC 6864 §4.2; RFC 8200 §4.5. *Verify:* T (CONF, TOPO-9, CS-IPV4):
  a UDP send above the PMTU returns `ST_NET_MSG_TOO_BIG` and no fragment is sent; the same send in the other modes
  fragments; VT-CONF-L3-0622.

### 17.6 Fragments and reassembly in shared-IP mode

PSW (IF-31) cannot classify a non-first fragment (no ports), and reassembly before steering is not done (HW 11
draft). In shared-IP mode every fragment therefore goes to NET, which attributes the datagram by its first fragment. Host-owned
datagrams are returned on IF-30 `to_host` as physical copies of the original fragments in `PKT_RX` cells, never as a
reassembled datagram (EN-SEC-236, ARCH 00 §5.6 v0.12.2, EN-L3-624); the host stack applies its own reassembly policy.
The memory impact on REASM is bounded by the orphan quota (EN-L3-626): 40 KiB instead of 32 KiB in this mode.

- **EN-L3-623** [MUST] With `L3.SHARED_IP` = ON, every IPv4 fragment (MF = 1 or offset != 0) and every IPv6 packet
  with a Fragment header addressed to a shared address MAY (and in this specification MUST) be steered to the device
  path regardless of ports, using the PSW `IS_FRAG` match ranked above port rules (§17.8); there is no reassembly
  before steering. In separate-IP mode fragments follow the destination MAC or destination IP and MUST NOT all be
  forced through device REASM. *Ref:* SEC 31 EN-SEC-236; spec/11-mac.md §12 (IS_FRAG, FIRST_FRAG); RFC 791 §3.2; RFC
  8200 §4.5. *Verify:* T (CONF, TOPO-9, CS-IPV4/CS-IPV6): shared-IP fragments, first, middle and last, reach NET;
  separate-IP fragments to `MAC_host` / a host IP do not enter REASM; VT-CONF-L3-0623.
- **EN-L3-624** [MUST] NET MUST attribute a fragmented datagram by its first fragment (offset 0): (a) device-owned
  (EN-L3-612) -> normal reassembly (§5); (b) host-owned -> create a pass-through context keyed by (source,
  destination, identification, protocol) in a table of `L3.REASM_HOSTPASS_MAX` entries (default 32) with the
  reassembly timeout of the family, replay the already buffered fragments of that datagram to the host path in arrival
  order (EN-L3-620) and forward every later fragment immediately and unmodified, retaining no reassembly buffer; (c)
  fragments that arrive before the first are buffered as orphans (EN-L3-625). A first fragment too short to contain
  the transport ports is handled by EN-L3-103 and EN-L3-108 (incomplete or tiny first fragment: dropped, for both paths). Host-owned datagrams are not
  subject to `L3.REASM_MAX`, to overlap checks or to `REASM_TOO_BIG`: the host stack applies its own policy to the
  replayed original fragments. The replay to the host path is a physical copy of those original fragments into
  `PKT_RX` cells on IF-30 `to_host` (EN-L3-645, EN-SEC-236, ARCH 00 §5.6 v0.12.2), not a PBM ownership transfer and
  not a reassembled datagram. *Ref:* IFC 01 v0.12.2 IF-30 `to_host`; ARCH 00 §5.6 v0.12.2; SEC 31 EN-SEC-236;
  EN-MAC-290; RFC 8200 §4.5; RFC 5722; RFC 1858 §3; RFC 3128 §3. *Verify:* T (CONF, TOPO-9, CS-IPV4/CS-IPV6): a
  3-fragment datagram to a host port, delivered in all 6 orders, arrives at the host path as the 3 original fragments;
  to a device port it is reassembled; a 60 KB host-owned datagram passes while `REASM_TOO_BIG` stays 0;
  VT-CONF-L3-0624.
- **EN-L3-625** [MUST] Orphan fragments (owner unknown) are held in REASM within the orphan quota of EN-L3-626. When
  the first fragment does not arrive before the reassembly timeout, or an orphan is evicted, its fragments MUST be
  dropped and counted (`FRAG_ORPHAN`); NET MUST NOT send an ICMP Time Exceeded for an unattributed datagram (RFC 8200
  §4.5 requires the first fragment). When the pass-through table is full the oldest entry is evicted and its later
  fragments become orphans. *Ref:* RFC 8200 §4.5; RFC 792 (Time Exceeded, reassembly); RFC 4963 §5; design. *Verify:*
  T (CONF/FI, TOPO-9): send non-first fragments only: dropped at the timeout with `FRAG_ORPHAN`, no ICMP; overflow of
  the pass-through table evicts the oldest; VT-FI-L3-0625.
- **EN-L3-626** [MUST] With `L3.SHARED_IP` = ON (or `FEAT_SHARED_MAC` with a shared address) the device-stack REASM
  budget `L3.REASM_BYTES_MAX` (default 32 KiB) and `L3.REASM_CTX_MAX` (default 8) MUST remain fully available to
  device-owned datagrams, at the same values as when shared-IP is off (EN-L3-106). The orphan quota
  `L3.REASM_ORPHAN_BYTES_MAX` (default 8 KiB) and `L3.REASM_ORPHAN_MAX` (default 4 contexts) is in addition to that
  budget, not carved out of it: host-owned and orphan fragments MUST NOT reduce the device-owned budget. Orphans are
  accounted only in the orphan quota (`L3.REASM_CTX_PER_SRC` applies to them). A flood of fragments for host ports can
  never occupy device-owned contexts or the 32 KiB device share; an orphan whose first fragment proves device-owned
  moves to the device accounting (evicting per EN-L3-106 if full). Host-owned fragments that have been attributed are
  copied to host-path cells (EN-L3-645) and do not remain in REASM. Total REASM cells held are therefore at most
  40,960 B (32 KiB + 8 KiB) plus no extra copy buffers in REASM. *Ref:* SEC 31 EN-SEC-236; ARCH 00 §7.6 (REASM 32,768
  B); RFC 4963 §5; design. *Verify:* A + T (FI, TOPO-9): flood non-first fragments for host ports at line rate while
  device datagrams reassemble: device reassembly success rate and the 8 device contexts / 32 KiB are unchanged; orphan
  occupancy <= 8 KiB / 4 contexts; VT-FI-L3-0626.

### 17.7 Ownership table, host port reservations and steering synchronization

NET holds the authoritative ownership table and publishes it to PSW (IF-31) (and the egress filter) before any
traffic that depends on it can exist (EN-SEC-211, OI-SEC-32). The rule set is rebuilt in the inactive bank and swapped
atomically. When `N_STEER` runs out, new device claims fail and host reservations never do.

- **EN-L3-627** [MUST] NET MUST keep the authoritative ownership table: per protocol (TCP, UDP) the device-owned ports
  and the device ephemeral range (from XPT claims, EN-TCP-581) and the host-reserved ports and ranges (EN-L3-628), the
  shared and the device addresses, the MACs and the active DHCP client identities (`xid`, `chaddr`). A device-owned
  (protocol, port) entry MUST persist until no device listener, bound endpoint, connection, SYN-cache entry or
  TIME-WAIT entry uses it (EN-TCP-582). *Ref:* SEC 31 EN-SEC-211 (no window in which a frame of a device flow reaches
  the host path); design. *Verify:* T (DEV, TOPO-9): close a listener while an accepted connection is alive: the port
  stays steered to the device; it is removed after the last TIME-WAIT expires (rule-set readback); VT-DEV-L3-0627.
- **EN-L3-628** [MUST] NET MUST accept host port reservations (protocol, port or range; reserve and release) from the
  host driver through the management path only (EN-L3-633; command encoding OI-L3-25), keep up to `L3.HOST_RES_MAX`
  (default 64) of them volatile (cleared by LIF down and by reset R2, EN-REG-135), reject a reservation that overlaps
  a device-owned port or the device ephemeral range with the conflict status `CFG_CONFLICT`, and
  reject with `ST_LIMIT` when the table is full. A host bind that is not reserved is unprotected: a later device claim
  of that port takes it. *Ref:* MGT 42 §4.10, EN-MGT-018; REG 40 EN-REG-135; HW 11 draft (host-bound ports programmed
  as TO_HOST entries); design. *Verify:* T (DEV, TOPO-9): reserve/release/overlap/full cases return the specified
  statuses; reservations vanish on LIF down; VT-DEV-L3-0628.
- **EN-L3-629** [MUST] Publish before first packet: NET MUST publish the device-stack identity and ownership tables to
  PSW (IF-31) (§17.8) and, with the same update, to the egress filter (EN-L3-636), and receive the
  acknowledgement, BEFORE the corresponding traffic can exist: (a) at initialization, before the link is brought up,
  the MACs, addresses already known (static or restored), device ephemeral range and fixed rules (fail-closed,
  EN-L3-601); (b) before an address becomes tentative or is used (DAD/ACD probe, DHCP DISCOVER with its
  `xid`/`chaddr`); (c) before any `bind`, `listen`, `udp_open` or active `open` with an explicit local port takes
  effect (the claim is acknowledged first, EN-TCP-581); (d) for in-range ephemeral ports the published range already
  covers them. Removal happens only after the last packet of the flow (EN-L3-627); NET MUST NOT remove an entry while
  the identity can still receive. This applies to the N_INT_CONN internal connections as to host-visible sockets.
  A claim is not in force, and no frame of that identity is forwarded, until the swap is acknowledged (EN-L3-661,
  EN-SEC-242). *Ref:* SEC 31 v0.3.3 EN-SEC-211, EN-SEC-214, EN-SEC-242; design. *Verify:* T (DEV, TOPO-9) + BLK (IF-31
  monitor):
  timeline captures show for each of (a)-(c) that the filter update acknowledgement precedes the first packet of the
  identity in both directions; no frame of a device identity reaches the host path at any point; VT-DEV-L3-0629.
- **EN-L3-630** [MUST] Every change to the derived rule set (§17.8) MUST be applied by building the complete new set
  in the inactive bank, validating it (entry count <= `N_STEER`, no conflict with the protected set of REG 40 §4.6)
  and swapping banks atomically; at most one swap is in flight and changes arriving meanwhile are coalesced. A claim
  is acknowledged to its requester only after the swap is acknowledged, within `L3.STEER_SYNC_MAX_MS` (default 5 ms);
  on failure the ownership change MUST be rolled back (old bank stays active), the requester receives the failure
  status (EN-L3-631) and IF-19 code 0x2009 is raised. The swap is IF-31 `commit`; PSW performs it at the next frame boundary, guaranteed within `L3.STEER_SYNC_MAX_MS` (5 ms), acknowledged by a status bit plus an IF-26 interrupt, with `ACTIVE_BANK` readable. *Ref:* HW 11 draft (atomic bank-swap updates); REG 40 §4.6; SEC
  31 EN-SEC-211, EN-SEC-242; EN-L3-661. *Verify:* T (DEV + FI, TOPO-9) + BLK: bank-swap monitor shows one atomic swap
  per change, no intermediate rule set visible; injected swap failure leaves the old set and the ownership table
  unchanged; latency <= 5 ms; VT-DEV-L3-0630.
- **EN-L3-661** [MUST] A failed or unacknowledged IF-31 `commit` (bank swap) MUST fail closed (EN-SEC-242): the
  previous bank remains the active map; a new claim, address or identity is not in force; and NET MUST NOT steer,
  accept or originate traffic for that new owner until a subsequent `commit` is acknowledged. A timeout of
  `L3.STEER_SYNC_MAX_MS` without acknowledgement is a failure. The failed claim is rolled back as in EN-L3-630
  (requester receives the failure status; IF-19 code 0x2009). This applies in every coexistence mode, including
  `FEAT_SHARED_MAC` and shared-IP under separate MACs (EN-SEC-239). *Ref:* SEC 31 v0.3.3 EN-SEC-242; IFC 01 IF-31
  `commit`; EN-L3-629, EN-L3-630; EN-TCP-581. *Verify:* T (DEV + FI, TOPO-9) + BLK (IF-31): an injected `commit`
  failure or dropped acknowledgement leaves the previous map active and delivers no frame of the new identity to
  either path; a later successful `commit` then admits it; VT-DEV-L3-0661.
- **EN-L3-631** [MUST] NET MUST compute the number of rule entries required, R = F + P + D + H (§17.8), at every
  change. If R exceeds `N_STEER`, NET MUST shed in this order: (1) in separate-MAC modes only, omit the explicit
  TO_HOST entries of host reservations when a programmed `MAC_host` match (S2) still delivers that unicast to the
  host (counted `STEER_SHED_HOST`); this is not a miss-to-host action; (2) merge adjacent device ports into a range
  only if the range contains no host-reserved port; (3) otherwise reject the new device claim with `ST_LIMIT`
  (counted `STEER_FULL`, IF-19 0x2009). While `FEAT_SHARED_MAC` is on, the miss action is DROP (EN-SEC-240), so NET
  MUST NOT shed TO_HOST host-reservation entries (doing so would drop host-owned traffic). NET MUST NOT remove a
  device-owned entry or a fixed rule to make room and host reservations MUST NOT fail because of `N_STEER`. If the
  fixed rules F do not fit in `N_STEER` NET MUST refuse to bring the LIF up in that mode (`CFG_INVALID_VALUE` to MGT).
  *Ref:* HW 11 next §12 revision (`N_STEER` default 32); ARCH 00 v0.12.1; SEC 31 EN-SEC-240; design. *Verify:* T (FI,
  TOPO-9): fill the device-port budget: the next listener fails with `ST_LIMIT`, existing device ports keep working,
  host reservations still succeed; in `FEAT_SHARED_MAC` mode host-reservation TO_HOST entries are retained; a build
  with `N_STEER` < F refuses the mode; VT-FI-L3-0631.

- **EN-L3-664** [MUST] Device port-set publication (Project Lead ruling OI-TCP-22, 2026-12-04). NET MUST publish the device-owned port set as the
  read-only snapshot `NET_PORTS` (proposed MGT 42 Table 5.4 id 14, layout in §17.13) before shared-IP can be enabled and keep it current
  while it is on. The set is: the device ephemeral range that applies in shared-IP mode (EN-TCP-596) and the range of the current mode, and
  every device-owned (protocol, port) of EN-L3-627: listeners, bound UDP endpoints (including those of NET-internal clients that bind a fixed port, such
  as the mDNS responder, which EN-L3-475 keeps out of shared-IP mode), and ports held by connections, SYN-cache or TIME-WAIT entries
  (EN-TCP-582). UDP 67/68 and 546/547 are steered by identity, not by port (§17.8 row D1), and are not part of the set. The snapshot carries a
  generation number `gen` (u32) that increases on every change of the set, and the host driver's last report (EN-L3-665). The entry count is bounded
  by `L3.STEER_DEV_PORTS_MAX` plus the range. The snapshot is readable with the LIF down. *Ref:* SEC 31 EN-SEC-234, EN-SEC-242; EN-L3-627; EN-TCP-581,
  EN-TCP-585; MGT 42 §5 (snapshots); design (Project Lead ruling OI-TCP-22). *Verify:* T (DEV, TOPO-9): the snapshot lists the range and each
  claimed port with `gen` increasing per change and equals the ownership table read back through IF-31; VT-DEV-L3-0664.
- **EN-L3-665** [MUST] Shared-IP enable gate. NET MUST refuse to enable shared-IP (`L3.SHARED_IP` = ON, with or without `FEAT_SHARED_MAC`) unless it
  holds a `HOST_PORTS_REPORT` from the host driver, received on the management path only (EN-L3-633), that carries: the `gen` of the `NET_PORTS`
  snapshot the driver acted on, `reserved_ok` (every port and range of that set is reserved in the host OS), `overlap` and `overlap_count` (host sockets
  or reservations found inside the set), and the host OS ephemeral range `host_eph_low`/`host_eph_high`. NET accepts the enable only if the report's `gen`
  equals the current `gen`, `reserved_ok` = 1, `overlap` = 0, and the host OS range does not intersect the device ephemeral range that would apply. A
  refusal changes nothing (`L3.SHARED_IP` stays OFF, XPT keeps the non-shared behavior, EN-TCP-597), raises IF-19 0x200D and returns the status
  `CFG_CONFLICT` when `overlap` = 1 or a range intersects, or `CFG_PORTSET_STALE` (proposed, to be allocated by Host SW in REG 40 result
  codes) when no report is held, its `gen` is stale or `reserved_ok` = 0. The report is volatile: LIF down and reset R2 clear it (as host
  reservations, EN-L3-628), so the sequence is LIF down, read `NET_PORTS`, reserve, report, set `L3.SHARED_IP`, LIF up. *Ref:* SEC 31 EN-SEC-239, EN-SEC-242;
  EN-L3-600, EN-L3-628, EN-L3-633; MGT 42 §4.10; design (Project Lead ruling OI-TCP-22). *Verify:* T (DEV, TOPO-9): enable without a report, with a stale
  `gen`, with an overlapping OS range and with a conflicting reserved port is refused with the stated statuses and no side effect; a correct report lets
  the enable pass; reports on the data path are ignored and counted; VT-DEV-L3-0665.
- **EN-L3-666** [MUST] While shared-IP is on, every change of the device-owned set (an acknowledged claim or release, EN-L3-627, EN-L3-630)
  MUST increase `gen`, update `NET_PORTS` and raise IF-19 0x200C (INFO, `evt.ctx` = `gen`) within 100 ms of the acknowledgement. The claim itself is
  never delayed by the host driver (device ownership is authoritative through IF-31; a host socket that was not reserved is unprotected, EN-L3-628).
  If no `HOST_PORTS_REPORT` for the new `gen` arrives within `L3.PORTSET_ACK_TIMEOUT_S` (default 5 s) NET raises IF-19 0x200D (WARN) and counts
  `PORTSET_UNACKED`; a report with `overlap` = 1 raises 0x200D and counts `PORTSET_OVERLAP`. Neither switches shared-IP off. *Ref:* SEC 31
  EN-SEC-242; EN-L3-627, EN-L3-628, EN-L3-630; EN-TCP-581; design. *Verify:* T (DEV, TOPO-9): a new listener bumps `gen` and raises the event within
  100 ms; a missing or overlapping report raises 0x200D and the counters, traffic to the new port still reaches the device; VT-DEV-L3-0666.

**Duties placed on the host driver (coordinated with the Host Software Interface Engineer; normative text belongs in PKT 44 and MGT 42; open as
OI-L3-30).** The Project Lead ruling makes duties H2 and H3 mandatory for the driver. Message and command encodings, status codes and the snapshot id are
owned by Host SW.

| # | Duty | Object | Status |
|---|---|---|---|
| H1 | While the LIF is down and before enabling shared-IP, read `NET_PORTS` (snapshot id 14) | SNAPSHOT_GET | open, Host SW |
| H2 | Reserve every port and range of the set in the host OS (Linux: `net.ipv4.ip_local_reserved_ports`, or the OS equivalent) so that the OS never hands them to a local socket, and keep the OS ephemeral range disjoint from the device range (Linux default 32768-60999 is disjoint from 61000-65535) | host OS | open, Host SW |
| H3 | Send `HOST_PORTS_REPORT` (`gen`, `reserved_ok`, `overlap`, `overlap_count`, `host_eph_low`, `host_eph_high`) on the management path | new command (proposed REG/MGT) | open, Host SW |
| H4 | Only then set `L2_ADMIN` `SHARED_IP` = ON; on `CFG_CONFLICT` or `CFG_PORTSET_STALE` fix the host side or leave shared-IP off | L2_ADMIN | open, Host SW |
| H5 | After enable, on IF-19 0x200C re-read `NET_PORTS`, reserve new entries, release freed ones, re-report the new `gen` within `L3.PORTSET_ACK_TIMEOUT_S` | event + snapshot + command | open, Host SW |
| H6 | Repeat H1-H3 after every LIF down and reset (reservations and the report are volatile) | - | open, Host SW |
| H7 | MGT keys 0x0605 / 0x0606: accept "unset" (0) meaning the mode default (49152-65535, or 61000-65535 in shared-IP), read back the effective values | MGT 42 | open, Host SW |


### 17.8 Steering rule set and management authority

Rules in priority order (first match wins), each with `link_id` and LIF. "Entries" is the worst-case number after
type-mask merging, per (link, LIF). DUP_BOTH appears only in the classes of EN-L3-635 (physical copies, EN-L3-645).
Unmatched unicast DROPs (EN-L3-660). Modes: SEP = separate-MAC separate-IP; SIP = shared-IP under separate MACs;
SM = `FEAT_SHARED_MAC`.

| # | Mode | Match | Action | Entries |
|---|---|---|---|---|
| S1 | SEP, SIP | dst MAC = `MAC_dev` | TO_DEVICE | 1 |
| S2 | SEP, SIP | dst MAC = `MAC_host` | TO_HOST | 1 |
| T1 | all | ARP or ND (ICMPv6 135/136) whose target is a device-stack address (HW match, IF-31 `dev_addr_set`) | TO_DEVICE | 1 (EN-L3-646) |
| T2 | all | ARP/ND request whose target is not a device-stack address | DUP_BOTH (MAY) | 1-3 |
| S5 | all | IGMP (IPv4 protocol 2); ICMPv6 type 130 | DUP_BOTH | 2 |
| D1 | all | UDP/67-68 classified by `xid`/`chaddr` (HW); UDP/546-547 TO_DEVICE (firmware slow-path) | TO_DEVICE if device; host-owned DHCPv6 copied by firmware (EN-L3-658) | 0-2 programmed plus slow-path |
| S7 | all | dst MAC broadcast (other) | TO_HOST | 1 |
| U1 | all | `L4_UNPARSED` (including ND whose target is beyond the 128 B window or behind unparsed EH) | TO_DEVICE; never copied to the host (EN-L3-646) | 1 |
| A6 | SEP | dst IP = each device address | TO_DEVICE | <= `L3.IPV4_ADDR_MAX` + `L3.IPV6_ADDR_MAX` (10) |
| B1 | SIP, SM+shared IP | `IS_FRAG` (and `FIRST_FRAG` as needed) to a shared address, above port rules | TO_DEVICE | 2 |
| B8 | SIP, SM | dst IP = non-shared device address | TO_DEVICE | 1 |
| B9 | SIP, SM+shared IP | ICMP/ICMPv6 echo to the shared address | per `L3.SHARED_ECHO` | 2 |
| B10 | SIP, SM+shared IP | other ICMP/ICMPv6 to the shared address | TO_DEVICE | 2 |
| B11-13 | SIP, SM | (proto, dest IP, dest port) in the device ephemeral range, a device-owned port, or a host reservation | TO_DEVICE or TO_HOST | <= 2 + D + H (D <= 8, H <= 4) |

Entry budget per (link, LIF) R = F + P + D + H (EN-L3-631). Separate-MAC separate-IP: F ≈ 8-12 (S1, S2, T1, T2, S5, S7, U1, A6).
Shared-IP or shared-MAC with a shared address: F ≈ 16 (add B1, B8-B11), P = 1, D <= 8, H <= 4, total about 29. At
`N_STEER` = 32 that leaves a thin margin; 64 is recommended when `L3.LIF_MAX` > 1 or `N_LINKS` > 1 (counts multiply).

- **EN-L3-632** [MUST] The rule set programmed into PSW (IF-31) MUST equal the set derived by the table of
  §17.8 for the active mode and the current ownership table, in the stated priority order, with DUP_BOTH used only for
  the classes listed there (EN-L3-635). NET MUST read back the active bank after each swap and compare it with the
  derived set. *Ref:* HW 11 draft (maskable fields, first match by priority); design. *Verify:* I + T (DEV, TOPO-9):
  rule-set readback equals the §17.8 table for each mode and for a scripted sequence of binds; VT-DEV-L3-0632.
- **EN-L3-633** [MUST] Mode keys, host-port reservations, the device ephemeral range and any steering or ownership
  change MUST be accepted only through the management path (privileged admin queue, `L2_ADMIN` where applicable); NET
  MUST ignore and count such a request arriving on the host data path or the host rings. *Ref:* SEC 31 EN-SEC-217,
  EN-SEC-227; REG 40 EN-REG-137; MGT 42 EN-MGT-012. *Verify:* T (SEC, TOPO-9): the same requests sent through a host
  L2 ring or I/O queue have no effect and are counted; VT-SEC-L3-0633.

### 17.9 Isolation and security between the paths

The host path is untrusted data (SEC 31 §13.2). NET never exposes device-stack state to it, never mirrors device flows to
it, publishes the identity data that the egress filter needs, and keeps host-path load from consuming device-stack
resources.

- **EN-L3-634** [MUST] NET MUST NOT disclose device-stack state to the host path: neighbor, route, destination and
  connection tables, sequence numbers, timestamps, owned ports (other than the conflict status of a reservation), DHCP
  and DNS state and any TLS data stay out of every host-visible structure. The only data NET gives the host path are
  frames PSW (IF-31) sends there and frames handed off by EN-L3-620 (wire frames, unmodified), and
  host-visible counters are aggregate (no per-flow data). *Ref:* SEC 31 EN-SEC-213, EN-SEC-224; ARCH 00 §9. *Verify:*
  T (SEC, TOPO-9) + I: the secret-disclosure scan (VER §15.4) over every host-path capture finds no device-stack
  state; descriptor and counter structures reviewed for per-flow data; VT-SEC-L3-0634.
- **EN-L3-635** [MUST] NET MUST install DUP_BOTH rules only for the classes that this section permits to be
  replicated: broadcast or multicast ARP/ND whose target is not a device-stack address; IGMP and MLD queries. It MUST
  NOT install a DUP_BOTH rule for: ARP/ND whose target is a device-stack address; any device flow; or UDP destination
  ports 68 or 546 (DHCP is classified by client identity, EN-L3-658). Frames of device flows, device-target ARP/ND and
  device DHCP MUST NOT be copied to the host path. *Ref:* SEC 31 EN-SEC-211, EN-SEC-218, EN-SEC-233, EN-SEC-237;
  design. *Verify:* I + T (SEC, TOPO-9): rule-set readback contains DUP_BOTH only for the permitted classes; no
  device-flow, device-target ARP/ND or device DHCP frame appears at the host path; VT-SEC-L3-0635.
- **EN-L3-636** [MUST] NET MUST publish to the egress (anti-spoof) filter, in the same IF-31 `commit` as the steering
  rules, the identity data it needs: `MAC_dev`, the device and shared addresses with their role, the device-owned
  (protocol, destination IP, port) set and ephemeral range, and the active DHCP client identities. When `L3.SHARED_IP`
  = ON or `FEAT_SHARED_MAC` is on with a shared address, the egress check is IP plus source-port ownership: the host
  may send from a shared address only with a source port that is not device-owned, and MUST NEVER forge TCP or UDP on
  a device-owned port; `ALLOW_DEV_IP` does not waive this port check (EN-SEC-239). When `FEAT_SHARED_MAC` is enabled,
  the egress filter also treats the shared station address as a permitted source MAC and still drops a host frame that
  forges a device-owned port, a device-stack ARP/ND, or a device DHCP identity; `ALLOW_DEV_MAC` and `ALLOW_DEV_IP`
  do not waive those checks (EN-SEC-241). When shared-IP is off, the EN-SEC-214 drop on a device-stack source IP stands
  without a port exception. *Ref:* SEC 31 v0.3.3 EN-SEC-214, EN-SEC-215, EN-SEC-239, EN-SEC-241; IFC 01 IF-31.
  *Verify:* T (SEC, TOPO-9): host frames forging `MAC_dev`, a device-only IP, a device-owned
  source port on a shared IP, or an in-use device 5-tuple are dropped and counted; host frames from a shared IP at a
  non-owned source port pass; `ALLOW_DEV_IP` does not let a device-owned source port through; VT-SEC-L3-0636.
- **EN-L3-637** [MUST] Handing frames to the host path MUST NOT consume CTRL or TX pool cells or neighbor or
  hold-queue entries, and a host-path RX stall MUST NOT block NET ingress (EN-L3-620 drops instead). NET's own ARP,
  ND, ICMP and handshake replies MUST NOT be delayed or rate-limited by host-path load. *Ref:* SEC 31 EN-SEC-220,
  EN-SEC-221; ARCH 00 EN-ARCH-009; VER EN-VER-088. *Verify:* T (PERF/FI, TOPO-9, both host transports): with the host
  path flooded at line rate, device-stack goodput stays >= 50% of solo (VER proposed) and NET reply latency is
  unchanged; VT-PERF-L3-0637.

### 17.10 Cross-path ARP/ND correctness (VER OI-VER-30, EN-VER-086..088)

Packet steering policy and the ARP/ND split are owned here. These requirements give the testable form of "no double
ARP/ND replies" and "no cross-path neighbor-cache poisoning"; they trace to VER EN-VER-086 (steering), EN-VER-087 (ARP/ND
split) and EN-VER-088 (fairness).

- **EN-L3-638** [MUST] No double replies: for every ARP request, NS or DAD solicitation with target address T, in
  every coexistence mode, exactly one path answers, the owner of T per §17.3-§17.5. NET MUST answer if and only if it
  owns T in its current role, including while T is tentative (no answer), and including when the same frame was
  replicated to both paths. *Ref:* VER EN-VER-086, EN-VER-087(a) (OI-VER-30); RFC 826; RFC 4861 §7.2.4; RFC 4862 §5.4.
  *Verify:* T (CONF, TOPO-9, CS-ARP + CS-ND/MLD), matrix modes x {IPv4, IPv6} x {broadcast, multicast, unicast} x
  target owner {device, host, none}: exactly one reply on the wire for owned targets, none otherwise; VT-CONF-L3-0638.
- **EN-L3-639** [MUST] No cross-path neighbor-cache poisoning: (a) NET MUST NOT create or update a neighbor entry from
  a frame that IF-29 (LAI) marks as host-originated (hairpin, if `ALLOW_HOST_TO_DEV` is set) and MUST discard such ARP/ND
  frames; (b) for frames replicated to both paths, NET MUST NOT create or update an entry from an ARP request or NS
  whose target is not owned by NET, nor (stricter than RFC 826's merge rule) from an ARP reply or NA that does not
  match one of NET's own outstanding resolutions or probes; in SHARED-MAC with a shared IP a follower creates entries
  only from solicited replies; (c) NET MUST NOT transmit ARP or ND frames to the host path (NET-originated frames go
  to the wire only), so that NET cannot write the host's cache. *Ref:* VER EN-VER-087(c) (OI-VER-30); RFC 826 (merge);
  RFC 4861 §7.2.3, §7.2.5; SEC 31 EN-SEC-215, EN-SEC-219. *Verify:* T (SEC/CONF, TOPO-9): forged ARP reply/NA injected
  from the host ring (with and without hairpin), and a replicated reply for a host-owned request, leave the NET
  neighbor snapshot (EN-L3-642) unchanged; a NET resolution does not appear at the host path; VT-SEC-L3-0639.
- **EN-L3-640** [MUST] Frames replicated to NET whose target is not NET-owned MUST be discarded by a target check
  before any neighbor-cache, timer or table work and are limited to `L3.FOREIGN_NEIGH_PPS` (default 1000 per second,
  excess dropped and counted `ARP_FOREIGN`/`ND_FOREIGN`); replies for owned targets MUST NOT be delayed by
  foreign-target load (ARP/ND storm for host addresses at line rate). *Ref:* VER EN-VER-088 (fairness); SEC 31
  EN-SEC-220; RFC 6583 §3 (resolution storms, informative). *Verify:* T (PERF, TOPO-9): ARP/ND storm for host
  addresses at line rate: NET answers an owned-target request within its unloaded latency bound and socket-path
  goodput stays >= 50% of solo; VT-PERF-L3-0640.

### 17.11 Observability and device-wide codes

- **EN-L3-641** [MUST] NET MUST count and expose through IF-18, per mode: `ARP_FOREIGN`, `ND_FOREIGN`, `DHCP_FOREIGN`,
  `L2_NOHAIRPIN`, `HOST_HANDOFF_FRAMES`, `HOST_HANDOFF_FRAGS`, `ICMP_ERR_TO_HOST`, `STEER_SYNC_OK`, `STEER_SYNC_FAIL`,
  `STEER_FULL`, `STEER_SHED_HOST`, `HOSTRES_REJECT`, `NEIGH_LEARN_REJECTED` (with cause), plus the drop reasons
  0x17-0x19 of §16.1; and raise IF-19 0x2009 (steering sync failure or table full, WARN) and 0x200A (mode and rule set
  installed, INFO). *Ref:* ARCH 00 EN-ARCH-018; VER DFT-02, DFT-08; EN-L3-560. *Verify:* T (DEV + HDRV, TOPO-9): each
  counter is provoked by its scenario and increments by exactly the injected amount; events observed within 100 ms;
  VT-DEV-L3-0641.
- **EN-L3-642** [MUST] NET MUST provide read-only snapshots of the mode state, the ownership table (device ports,
  ephemeral range, host reservations), the derived and the programmed rule sets with the filter's per-rule hit
  counters, and the neighbor table, through IF-18; they contain no secret and reading them MUST NOT change behavior.
  *Ref:* VER DFT-07; EN-L3-563. *Verify:* T (DEV, TOPO-9): snapshot fields match the scripted history; reads leave
  counters and timers unchanged; VT-DEV-L3-0642.
- **EN-L3-643** [SHOULD] Each NET `DropCode` of §16.1 SHOULD map to exactly one REG 40 Table 4.7 summary counter as in
  §16.4 and IFC 01 v0.12.2 §3.12 (0x1017 `FRAG_ORPHAN` -> `NET_REASM_LIMIT` (21); 0x1018 `HOSTFWD_FAIL` -> `NET_NOBUF`
  (26); 0x1019 `L2_MISROUTE` -> `NET_POLICY` (25)), and NET SHOULD report to REG the per-code counters aggregated by
  that mapping while keeping the fine-grained local counters on IF-18. *Ref:* IFC 01 v0.12.2 §3.12; REG 40 Table 4.7
  (EN-REG-119); ARCH 00 EN-ARCH-018; VER DFT-08. *Verify:* T (DEV + HDRV): each local code provoked; `DROP_CNT[r]`
  equals the sum of the local counters mapped to r; VT-DEV-L3-0643.
- **EN-L3-644** [MUST] [FEAT_SHARED_MAC] When `FEAT_SHARED_MAC` is built (ARCH 00 v0.12, CAP_FEAT bit 25, default off),
  NET MUST implement the shared-MAC mode of §17.5: off by default, enableable only through `L2_ADMIN` with the LIF
  down, blockable by `L2_LOCK`, and lockable off by the sticky lock of EN-L3-662. In this mode both paths use the
  single station address, Security's controls of EN-SEC-238..244 are mandatory, and the ownership map MUST be
  published before the first packet (EN-L3-629, EN-L3-661). SHARED-mode IF-31 flow entries, SHARED ARP/ND ownership
  (which side answers for the shared station address, EN-ARCH-033) and SHARED-mode IF-30 `to_host` MUST be used only
  while the tag is built and the mode is enabled. When the tag is not built, or the mode is not enabled, an enable
  request MUST fail with `ST_UNSUPP` (tag absent) or `ST_PERM` (locked), NET MUST keep `MAC_dev` != `MAC_host`, and
  those SHARED-mode operations MUST NOT be issued. *Ref:* ARCH 00 v0.12 EN-ARCH-032, EN-ARCH-033, CAP_FEAT bit 25;
  IFC 01 v0.12 EN-IFC-033; SEC 31 v0.3.3 EN-SEC-238..244; Project Lead ruling 2026-12-04. *Verify:* T (DEV, TOPO-9,
  `FEAT_SHARED_MAC` builds and non-builds): enable/lock/refuse as specified; with the mode on, device-target ARP is
  absent from the host path and ownership matches include destination IP; with the mode off, no SHARED-mode IF-31
  entries are programmed; VT-DEV-L3-0644.
- **EN-L3-662** [MUST] [FEAT_SHARED_MAC] The shared-MAC-off lock (EN-SEC-243; proposed REG bit `SHARED_MAC_OFF`, an
  `ADMIN_LOCK` bit) MUST, once set, force `FEAT_SHARED_MAC` off, cause NET to refuse any enable with `ST_PERM`, and
  survive reset, R3, power cycle and a clear of `L2_LOCK` or of other `ADMIN_LOCK` bits. NET MUST NOT treat a clear of
  `L2_LOCK` as clearing this lock or as permitting a shared-MAC enable. The lock is cleared only by an
  ownership-authenticated change (`SEC_OWNER_UNLOCK` or `SEC_OWNER_CLAIM` with a valid `SecToken` of EN-SEC-231),
  signalled to NET through the management path; NET does not itself verify the token. Setting the lock is an
  `L2_ADMIN` (or Crypto-Officer) operation. The lock does not by itself wipe or transfer ownership. *Ref:* SEC 31
  v0.3.3 EN-SEC-238, EN-SEC-243; ARCH 00 v0.12 `FEAT_SHARED_MAC` (CAP_FEAT bit 25). *Verify:* T (SEC, TOPO-9): after
  the lock is set, enable is refused across reset and after `L2_LOCK` is cleared; only an ownership-authenticated
  clear allows a subsequent enable; VT-SEC-L3-0662.
- **EN-L3-663** [MUST] [FEAT_SHARED_MAC] When a Wi-Fi link (`FEAT_WIFI`) is in use, group-key (GTK) and pairwise (PTK)
  protected traffic, once presented to NET on IF-30 after LAI decryption, MUST be classified by the same ownership
  rules as other frames (EN-L3-612, EN-L3-607, EN-L3-660) and MUST NOT leak across paths: a device-owned group or
  pairwise frame is not copied to the host path; a host-owned or unmatched group frame is not delivered into a device
  socket or NET client; unmatched unicast remains DROP. NET's role is classification and confinement only. Keying,
  key storage and IF-32 `key_lnk` (PTK, GTK and related 802.11 keys) are the responsibility of SEC and the LAI
  (EN-SEC-244); NET MUST NOT receive, store, program or publish those keys, and they MUST NEVER appear in NET-handled
  host-path cells, descriptors, traces or NET-owned host-visible registers. *Ref:* SEC 31 v0.3.3 EN-SEC-244,
  EN-SEC-240; IFC 01 IF-32 (reserved, `FEAT_WIFI`); ARCH 00 v0.12 §5.6. *Verify:* T (SEC, TOPO-9, `FEAT_WIFI` builds)
  + I: a GTK group frame for a device-owned identity is absent from the host path; IF-32 key material is absent from
  NET snapshots and host-visible NET state; VT-SEC-L3-0663.
- **EN-L3-645** [MUST] Host-bound frames MUST be physical copies, not shared cells (EN-MAC-290, ARCH D-15). On
  DUP_BOTH the device path keeps the original cells (RX_INGRESS or the pool they already occupy) and the host path
  receives a copy in the host packet pool (`PKT_RX`); the two copies are independent, counters are
  per-copy, and a full host ring or pool MUST drop only the host copy, never the device copy. REASM-to-host replay of
  host-owned fragments (EN-L3-624) is also a copy into host-path cells, not a PBM ownership transfer; copy latency is
  bounded by a 1518-byte (or jumbo, `FEAT_JUMBO`) cell copy on the REASM path and MUST NOT stall device reassembly of
  other datagrams. IF-30 `to_host` delivers those fragment copies in `PKT_RX` cells, never a reassembled datagram
  (ARCH 00 §5.6 v0.12.2). *Ref:* EN-MAC-290; ARCH 00 D-15, §5.6 v0.12.2; SEC 31 EN-SEC-210, EN-SEC-236, EN-SEC-240;
  IFC 01 v0.12.2 IF-30 `to_host`, IF-25. *Verify:* BLK (IF-16 census, TOPO-9): after DUP_BOTH, two distinct cells exist; poisoning or
  freeing the host copy does not affect the device copy; fragment replay allocates host-path cells and leaves REASM
  cells to be freed; VT-BLK-L3-0645.
- **EN-L3-646** [MUST] PSW classification of ARP and ND is by target address in hardware as the primary path: PSW
  matches the ARP target protocol address and the ND target (ICMPv6 types 135 and 136), using the addresses published
  through IF-31 `dev_addr_set`. A frame whose target is a device-stack address is TO_DEVICE and is not copied to the
  host; a request whose target is not a device-stack address MAY be DUP_BOTH. The fail-closed path applies only when
  `L4_UNPARSED` is set (an ND target beyond the 128 B parse window, or behind unparsed extension headers): that frame
  is TO_DEVICE and MUST NEVER be copied to the host, even if the target might be host-owned. Target classification
  applies in every coexistence mode (EN-SEC-233). SHARED-mode ARP/ND ownership (which side answers for the shared
  station address, EN-ARCH-033) applies only when `FEAT_SHARED_MAC` is built and enabled. *Ref:* SEC 31 v0.3.3
  EN-SEC-233, EN-SEC-240; IFC 01 v0.12 IF-31 `dev_addr_set`, EN-IFC-033; ARCH 00 v0.12 EN-ARCH-033; Hardware Engineer
  (next 11 §12 revision). *Verify:* T (CONF, TOPO-9, CS-ARP + CS-ND/MLD) + I (PSW match fields): device-target ARP/NS
  is absent from the host path; an `L4_UNPARSED` ND is delivered only to the device path and is not copied to the
  host; VT-CONF-L3-0646.
- **EN-L3-658** [MUST] The host path MUST NEVER be delivered a DHCPv4 or DHCPv6 message of a device-stack client
  (matching the device's `xid`, `chaddr`, DUID or other client identity) (EN-SEC-237). Classification is fail-closed:
  a frame is not delivered to the host path until it is known not to be the device's. DHCPv4 `xid` and `chaddr` are
  matched in hardware on UDP/67-68: NET programs that identity match; a device-stack message is TO_DEVICE only; any
  other such message may go to the host once the hardware match has classified it as not the device's. DHCPv6 DUID is
  not matched in hardware, so UDP/546-547 is a firmware slow-path exception: PSW steers those ports TO_DEVICE, NET
  inspects the message, and firmware copies it to the host path (EN-L3-645) only if it is host-owned. The slow path
  covers UDP/546-547 only, not UDP/68. Unicast replies to `MAC_dev` remain TO_DEVICE only. NET still discards,
  counting `DHCP_FOREIGN`, any DHCP message delivered to it that is not its own (EN-L3-382). *Ref:* SEC 31 v0.3.3
  EN-SEC-237, EN-SEC-241; RFC 2131 §4.1, §4.4.1; RFC 8415 §11; RFC 4361; Hardware Engineer (next 11 §12 revision).
  *Verify:* T (CONF, TOPO-9, CS-DHCPv4 / CS-DHCPv6): a device DHCPv4 or DHCPv6 exchange never appears on the host
  path; a concurrent host DHCPv4 exchange is classified by hardware and completes; a host-owned DHCPv6 message is
  copied to the host by the UDP/546-547 slow path; VT-CONF-L3-0658.
- **EN-L3-660** [MUST] Unmatched unicast MUST be dropped and counted in every coexistence mode (REG 40 v0.4, MGT 42
  v0.2, EN-SEC-211, EN-SEC-240). While `FEAT_SHARED_MAC` is on, the miss action is forced to DROP and TO_HOST as the
  miss action is refused (ARCH 00 v0.12.1, EN-SEC-240); unmatched traffic in shared mode therefore never takes a
  miss-to-host path. In separate-MAC modes, delivery of unicast to the host is only by a programmed `MAC_host` match
  (S2), which is a hit, not a miss. Promiscuous mode of the host path MUST NOT deliver device-stack frames or frames
  with destination `MAC_dev` (EN-SEC-218). *Ref:* SEC 31 v0.3.3 EN-SEC-211, EN-SEC-218, EN-SEC-240; ARCH 00 v0.12.1
  §5.6; REG 40 v0.4. *Verify:* T (DEV,
  TOPO-9): unknown
  unicast is absent from both paths and is counted; promiscuous mode does not expose device-stack frames;
  VT-DEV-L3-0660.
- **EN-L3-647** [MUST] The IF-31 rule set MUST use: `N_STEER` with floor and default 32 (64 recommended when
  `L3.LIF_MAX` > 1 or `N_LINKS` > 1), reported as REG `NUM_RULES`; a LIF ID and `link_id` on each entry (match and
  action target); VLAN ID per entry, with tag strip/insert as configured per LIF/path; `IS_FRAG` and `FIRST_FRAG`
  priority-ranked above port rules; IPv6 L4 parsing of at most two extension headers in the first 128 B, with
  `L4_UNPARSED` matchable and defaulted TO_DEVICE (an `L4_UNPARSED` ND is never copied to the host, EN-L3-646).
  Multicast membership MUST use the separate per-path tables, not `N_STEER` entries. Bank swap is IF-31 `commit` as
  in EN-L3-630. The exhaustion policy of EN-L3-631 remains firmware behavior. SHARED-mode flow entries are programmed
  only when `FEAT_SHARED_MAC` is built and enabled (EN-IFC-033, EN-ARCH-033). While SHARED mode is on, the miss action
  is DROP (EN-L3-660). *Ref:* Hardware Engineer (next 11 §12 revision); IFC 01 v0.12.2 IF-31, EN-IFC-033; ARCH 00
  v0.12.2 EN-ARCH-033, §5.6. *Verify:* I + T (DEV, TOPO-9): programmed entries carry
  `link_id` and LIF; `IS_FRAG` is above
  port rules; an IPv6 packet with three extension headers is TO_DEVICE (`L4_UNPARSED`); multicast does not consume
  `N_STEER`; VT-DEV-L3-0647.
- **EN-L3-650** [MUST] IF-05 `resolve` MUST return `DnsOutcome o` per IFC 01 v0.11: `OK` = 0, `NXDOMAIN` = 1, `NODATA`
  = 2 (the name exists but no address of the requested type), `SERVFAIL` = 3. `Status` is `ST_NOT_FOUND` for both
  `NXDOMAIN` and `NODATA` (`o` tells which, so a host can report "no such name" versus "no address of that type");
  `ST_PROTO` remains the status for SERVFAIL/REFUSED from all servers. *Ref:* IFC 01 IF-05 v0.3, OI-IFC-30; RFC 1035
  §4.1.1; RFC 2308 §2. *Verify:* T (CONF, TOPO-4, CS-DNS): a name that does not exist returns `ST_NOT_FOUND` +
  `NXDOMAIN`; a name with only AAAA when A was requested returns `ST_NOT_FOUND` + `NODATA`; VT-CONF-L3-0650.
- **EN-L3-656** [MUST] When an AF_INET6 socket has `IPV6_V6ONLY` = 0 (EN-TCP-591), NET MUST deliver IPv4 unicast
  datagrams destined to a matching local IPv4 address to that endpoint, presenting the IPv4 addresses as IPv4-mapped
  IPv6 addresses (`::ffff:0:0/96`, RFC 4291 §2.5.5). When `IPV6_V6ONLY` = 1 (the default) NET MUST NOT deliver IPv4
  datagrams to an AF_INET6 endpoint. In shared-IP mode a V6ONLY = 1 listen claims only the IPv6 (protocol, destination
  IP, port) tuple; a V6ONLY = 0 listen claims both families on that port. *Ref:* RFC 3493 §5.3; RFC 4291 §2.5.5; RFC
  4038 §5.1; EN-TCP-591. *Verify:* T (CONF, TOPO-9 and TOPO-1): with V6ONLY = 1 an IPv4 SYN to the same port does not
  complete on the IPv6 socket; with V6ONLY = 0 it does and the mapped address is visible; VT-CONF-L3-0656.
- **EN-L3-651** [MUST] NET MUST provide the host-visible snapshot records of §17.13 through IF-18 and REG
  `SNAPSHOT_GET`, each record taken atomically for its entry, little-endian with the 8-byte common header (`rec_ver` =
  1, `rec_size` as in the tables), containing no secret, key material, payload or pending-queue datagrams. Reading a
  snapshot MUST NOT change protocol behavior. A host MUST use `rec_size` to skip a record whose `rec_ver` it does not
  implement. *Ref:* MGT 42 Table 5.4 ids 5-7; REG 40 SNAPSHOT_GET; IFC 01 EN-IFC-006, EN-IFC-023; VER DFT-07,
  TF-MGT-03; EN-L3-563, EN-L3-565; EN-MGT-022; EN-REG-127. *Verify:* T (DEV + HDRV): layouts match the tables;
  secret-disclosure scan clean; reads do not perturb timers or counters; VT-DEV-L3-0651, VT-HDRV-L3-0651.


### 17.13 Host-visible snapshot records (TF-MGT-03)

Encoding: EN-IFC-006, little-endian integers, `EN_ADDR` per REG 40 §8.3, 8-byte common header (`rec_ver`, `rec_size`,
`kind`, `link_id`, `lif`, flags). Pending Host SW confirmation (OI-L3-28). Snapshot ids 5-7 are MGT 42 Table 5.4;
ids 11-13 are proposed.

**Id 5 `NET_NEIGH` (64-byte records).** Kind 0 SUMMARY (one record): `nbr_used`, `nbr_max` at offset 8; REASM / CTRL /
hold-queue current and high-water cell counts at 16..39 (EN-L3-565); reserved to 64. Kind 1 NEIGH (one per neighbor
entry, 64 B): header; `family` (offset 8); `state` (9; 0 INCOMPLETE, 1 REACHABLE, 2 STALE, 3 DELAY, 4 PROBE, 5
UNREACHABLE, 6 STATIC); flags (10; bit 0 is_router, bit 1 static); `probes_sent` (11); remaining reachable/delay/probe
timer in milliseconds (12, u32); hold-queue depth and cells (16, u16 + u16); IPv6-sized address (20, 16 B, IPv4 in
bytes 20..23); MAC (36, 6 B); reserved to 64. Pending datagrams are not included.

**Id 6 `NET_DHCP` (64-byte records).** One record per (link, LIF, family). Kind 1 DHCPv4: header; `state` (8; INIT=0,
SELECTING=1, REQUESTING=2, BOUND=3, RENEWING=4, REBINDING=5, INIT-REBOOT=6, ANNOUNCING=7, IDLE=8); `xid` (12, u32);
yiaddr / server / mask / router (16..31, IPv4); T1, T2, lease remaining seconds (32..43, u32); flags (44); reserved.
Kind 2 DHCPv6: header; state (Solicit..Decline as u8); IAID (12); T1/T2/preferred/valid remaining (16..31); IA_NA
address (32, 16 B); DUID type only (48, u16; no DUID bytes beyond type); reserved. No RNG state.

**Id 7 `NET_DNS` (128-byte records).** Kind 1 CACHE: header; qtype (8, u16); rcode (10); `name_len` (11); remaining TTL
seconds (12, u32); up to two addresses (16, 32 B); name octets (48, 64 B, truncated if longer, flag bit 0 at offset 7);
reserved to 128. Kind 2 INFLIGHT: header; qtype, server index, retries, age_ms, name as above. No query payload.

**Proposed id 14 `NET_PORTS` (32-byte records; EN-L3-664).** Kind 1 SUMMARY (one record): `gen` (offset 8, u32); active-mode device
ephemeral range low/high (12, 14, u16); shared-IP-mode range low/high (16, 18, u16); `shared_ip_on` (20, u8); `entry_count` (22, u16); last host
report: `report_gen` (24, u32), flags (28, u8; bit 0 `reserved_ok`, bit 1 `overlap`), `overlap_count` (29, u8), `host_eph_low`/`host_eph_high`
(30, 32, u16); reserved to 32. Kind 2 PORT (one per device-owned entry): `proto` (8, u8; 6 TCP, 17 UDP), `family` (9, u8; 4, 6 or 0 for both),
`port_low`/`port_high` (10, 12, u16; equal for a single port), `owner_kind` (14, u8; 0 LISTENER, 1 UDP_BOUND, 2 HELD by connection/SYN-cache/
TIME-WAIT, 3 EPHEMERAL_RANGE), reserved to 32. Pending Host SW confirmation (OI-L3-30).

**Proposed id 11 `NET_ADDR` (48 B):** kind 1 address: family, state (tentative/preferred/deprecated/failed), origin
(STATIC/DHCP/SLAAC/DHCP6/LL; LL covers IPv4 and IPv6 link-local, EN-L3-297), flags (bit 0 Optimistic, EN-L3-279), prefix_len, valid and preferred remaining seconds, 16-byte address. **Proposed id 12
`NET_ROUTE` (48 B):** kind 1 route or 2 dest-cache: prefix/len, gateway, metric, PMTU, age, flags. **Proposed id 13
`NET_REASM` (32 B):** kind 1 context (device or orphan): src, dst, id, protocol, bytes_held, age, flags (orphan,
host-pass); no fragment payload.

## 18. RFC traceability matrix

Generated from the *Ref:* fields of every requirement in this file (243 requirements: 226 MUST, 13 SHOULD, 4 MAY,
0 DELETED). Requirement numbers are shown without the `EN-L3-` prefix. RFCs cited only informatively in
prose (not in a *Ref:*) are not listed.

| RFC | Requirements (EN-L3-) |
|---|---|
| RFC 791 | 050, 060, 070, 101, 107, 109, 623 |
| RFC 792 | 052, 105, 300, 304, 618, 625 |
| RFC 826 | 011, 190, 191, 531, 602, 603, 607, 610, 615, 638, 639 |
| RFC 894 | 011 |
| RFC 1027 | 603 |
| RFC 1034 | 450 |
| RFC 1035 | 450, 453, 455, 456, 533, 650 |
| RFC 1112 | 004, 066, 152, 154, 195, 608 |
| RFC 1122 | 001, 003, 010, 011, 020, 007, 008, 009, 021, 050, 051, 052, 053, 054, 055, 061, 064, 065, 066, 070, 071, 072, 073, 075, 100, 105, 106, 111, 152, 180, 182, 183, 185, 187, 192, 195, 280, 340, 341, 342, 351, 352, 300, 301, 302, 303, 304, 306, 330, 387, 390, 502, 534, 564, 603, 617, 620, 621 |
| RFC 1123 | 453, 455 |
| RFC 1191 | 006, 063, 350, 320, 321, 322, 323, 324, 618 |
| RFC 1535 | 459 |
| RFC 1542 | 386 |
| RFC 1700 | 061 |
| RFC 1812 | 352, 303, 304, 305 |
| RFC 1858 | 102, 108, 624 |
| RFC 2113 | 074 |
| RFC 2131 | 005, 026, 029, 055, 064, 285, 380, 381, 382, 383, 386, 389, 390, 533, 607, 611, 613, 658 |
| RFC 2132 | 385, 387 |
| RFC 2181 | 455, 456 |
| RFC 2236 | 609 |
| RFC 2308 | 456, 650 |
| RFC 2464 | 011, 004, 275 |
| RFC 2474 | 054 |
| RFC 2644 | 301 |
| RFC 2675 | 130 |
| RFC 2710 | 609 |
| RFC 2711 | 136 |
| RFC 3128 | 108, 624 |
| RFC 3168 | 020, 008, 054 |
| RFC 3376 | 074, 152, 153, 609 |
| RFC 3397 | 385, 459 |
| RFC 3442 | 340, 343, 385 |
| RFC 3493 | 656 |
| RFC 3596 | 450 |
| RFC 3646 | 423 |
| RFC 3756 | 532 |
| RFC 3810 | 136, 140, 150, 151, 153, 609 |
| RFC 3879 | 142 |
| RFC 4007 | 003, 145 |
| RFC 4035 | 460 |
| RFC 4086 | 530 |
| RFC 4191 | 226, 229, 340, 341 |
| RFC 4193 | 142 |
| RFC 4291 | 004, 142, 143, 608, 656 |
| RFC 4293 | 560 |
| RFC 4361 | 384, 422, 611, 658 |
| RFC 4429 | 273 |
| RFC 4436 | 005 |
| RFC 4443 | 009, 134, 305, 310, 311, 312, 313, 314, 315, 330, 617, 618, 619 |
| RFC 4861 | 004, 005, 007, 023, 140, 180, 181, 183, 184, 185, 187, 220, 221, 223, 224, 225, 226, 227, 228, 340, 341, 344, 350, 351, 500, 531, 532, 604, 605, 607, 616, 638, 639 |
| RFC 4862 | 005, 022, 026, 151, 226, 270, 271, 273, 274, 275, 276, 277, 426, 604, 605, 613, 614, 616, 638 |
| RFC 4884 | 307, 308 |
| RFC 4943 | 344 |
| RFC 4963 | 067, 105, 106, 111, 625, 626 |
| RFC 5095 | 133 |
| RFC 5227 | 022, 026, 055, 190, 191, 192, 193, 194, 285, 286, 287, 605, 614 |
| RFC 5452 | 382, 451, 452, 461, 462, 530 |
| RFC 5461 | 330 |
| RFC 5722 | 102, 624 |
| RFC 5927 | 009, 322, 618 |
| RFC 5942 | 424 |
| RFC 6056 | 451 |
| RFC 6059 | 005 |
| RFC 6274 | 070, 072, 102, 533 |
| RFC 6437 | 008, 141 |
| RFC 6438 | 141 |
| RFC 6583 | 181, 229, 500, 531, 535, 640 |
| RFC 6633 | 302, 306 |
| RFC 6724 | 021, 025, 276, 360, 361 |
| RFC 6761 | 457 |
| RFC 6840 | 460 |
| RFC 6842 | 384 |
| RFC 6864 | 062, 067, 063, 622 |
| RFC 6890 | 055, 534 |
| RFC 6891 | 454 |
| RFC 6918 | 302 |
| RFC 6946 | 104 |
| RFC 6980 | 222 |
| RFC 7045 | 135 |
| RFC 7048 | 186 |
| RFC 7112 | 103 |
| RFC 7126 | 072, 073 |
| RFC 7217 | 143, 274, 611 |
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
| RFC 8200 | 001, 006, 100, 101, 102, 103, 104, 105, 107, 109, 110, 130, 131, 132, 133, 134, 140, 315, 320, 533, 622, 624, 625 |
| RFC 8201 | 006, 350, 320, 322, 323, 324, 618 |
| RFC 8305 | 361, 458 |
| RFC 8415 | 005, 420, 421, 422, 423, 424, 425, 607, 611, 613, 658 |
| RFC 8504 | 001, 002, 135, 150, 220, 310, 314 |
| RFC 8754 | 133 |
| RFC 8925 | 385 |
| RFC 8981 | 144 |
| RFC 9098 | 135 |
| RFC 9293 | 619 |
| RFC 9715 | 454 |

| Interface | Requirements (EN-L3-) |
|---|---|
| IF-04 | 007, 024 |
| IF-05 | 025, 650 |
| IF-12 | 530 |
| IF-17 | 027 |
| IF-19 | 501 |
| IF-25 | 645 |
| IF-30 | 010, 012, 013, 620, 624, 645 |
| IF-31 | 601, 607, 612, 661, 636, 646, 647 |
| IF-32 | 663 |

## 19. Open issues

| ID | Issue | Current assumption in this draft | Needs |
|---|---|---|---|
| OI-L3-01 | CLOSED (Systems Architect, ARCH 00 v0.11 EN-ARCH-038). Neighbor-cache floor `L3.NBR_MAX` >= max(`N_SOCKETS` + `N_INT_CONN`, 16) (16 at the v1 defaults). Adopted in EN-L3-180 and the §14 table. Residual memory budget for route/destination/DNS caches can be tracked under sizing notes, not this OI. | Closed. | — |
| OI-L3-02 | CLOSED (Systems Architect, ARCH/IFC v0.9). IF-04 v0.2 adopted (`NetStatus` 128-131, `TxStatus`, `IcmpInd`, `ctrl_class`, `lif_mcast`). IF-05 v0.2 adopted: literals, RFC 6724 ordering, requester-supplied `JobTag` (EN-L3-025). IF-06 stays functional; `L3.*` parameters are IF-18 CSRs. ARCH §5.4 uses `udp_sendto`/`udp_recvfrom`. | Closed. | — |
| OI-L3-03 | CSR/mailbox encoding of `L3.*` parameters, counters, snapshots (EN-L3-560, 563, 565) and IF-06 payloads. | REG/MGT encode; NET defines semantics. | Host Software Interface Engineer (REG 40, MGT 42) |
| OI-L3-04 | Checksum offload split MAC vs NET. | Adopt IFC OI-IFC-09 default: RX buffer starts at L2 header (`l3_offset`); MAC reports IPv4/L4 checksum status; NET/XPT compute when status is "none"; MAC inserts checksums on TX when `csum_offload` set. | Hardware Engineer (MAC 11) confirm |
| OI-L3-05 | CLOSED (Systems Architect, IFC 01 v0.12.2 §3.12). Device-wide drop reasons are `DropCode` = (block << 8) \| local; NET is 0x1000 + n, now including 0x1017 `FRAG_ORPHAN` -> REG `NET_REASM_LIMIT` (21), 0x1018 `HOSTFWD_FAIL` -> `NET_NOBUF` (26), and 0x1019 `L2_MISROUTE` -> `NET_POLICY` (25). Adopted in §16.1/§16.4 and EN-L3-643. Residual closed. Note: `HOSTFWD_FAIL` is not always a NET buffer shortage (see §16.4). | Closed. | — |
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
| OI-L3-22 | CLOSED (Systems Architect, IFC 01 / ARCH 00 v0.12.2). IF-03 is retired and replaced by IF-30 `pkt_net` (plus `link_id`, `to_host`) and IF-29 `lai`; steering is IF-31; `FEAT_L2PT` is a v1 tag (on with `FEAT_PCIE`). The v0.12.2 residual is closed: IF-30 `to_host` carries physical copies of the original fragments into `PKT_RX`, never a reassembled datagram (ARCH §5.6, EN-SEC-236, EN-L3-624, 645). | Closed. | — |
| OI-L3-23 | CLOSED (Hardware Engineer, next 11 §12 revision, and ARCH/IFC v0.12.2). All HW items are settled and adopted: `N_STEER` floor/default 32 (64 recommended multi-LIF); LIF id, `link_id` and VLAN per entry; `IS_FRAG`/`FIRST_FRAG`/`L4_UNPARSED`; DUP_BOTH and REASM-to-host as physical copies into `PKT_RX`; multicast in per-path tables; 5 ms bank swap; PSW matches the ARP target protocol address and the ND target (ICMPv6 135/136) (EN-L3-646); DHCPv4 `xid`/`chaddr` matched in hardware on UDP/67-68, DHCPv6 DUID not matched so UDP/546-547 is a firmware slow-path (EN-L3-658); IF-30 `to_host` carries original fragments. REG `NUM_RULES` still reporting >= 8 (should report `N_STEER`) remains with Host SW under OI-L3-25, not this OI. | Closed. | — |
| OI-L3-24 | RESOLVED (Security Engineer, SEC 31 v0.3.2 EN-SEC-233..237, and Project Lead on shared-MAC). Policy vs mechanism, adopted: (a) EN-L3-607/635/646 — device-target ARP/ND is DEVICE only; non-device requests MAY be replicated; no unconditional broadcast-ARP DUP_BOTH. (b) EN-L3-612 — match is (proto, dest IP, dest L4 port); TCP/UDP namespaces; owned set as specified; published before first packet. (c) Shared-MAC is optional `FEAT_SHARED_MAC` (PL ruling, EN-L3-644), not the default; shared-IP under separate MACs is EN-L3-600/§17.4; egress is IP+source-port, `ALLOW_DEV_IP` does not waive (EN-L3-636). (d) Unmatched unicast DROP (EN-L3-660). (e) Fragments of a shared address may go to NET; orphan quota is in addition to 32 KiB/8 (EN-L3-623, 626); host-owned fragments are physical copies of the original fragments (EN-L3-645). (f) The host never sees a device DHCP message; UDP/67-68 classified by hardware `xid`/`chaddr`, UDP/546-547 by a firmware slow-path, fail-closed (EN-L3-658). | Resolved as specified. | — |
| OI-L3-25 | Host Software Interface Engineer (MGT 42 v0.2, REG 40 v0.4, PKT 44): L2 path keys `l2.*` 0x0B01-0x0B07 were withdrawn; configuration is `L2_ADMIN`. This file still needs host-visible knobs, listed for 42/40/44 in the v0.7 report (SHARED_IP, SHARED_MAC enable if `FEAT_SHARED_MAC`, SHARED_ADDR_MASTER, SHARED_ECHO, host-port reservation, ephemeral range already present as 0x0605/0x0606). Also: REG rule TYPE 4 is proto+port without dest IP — SEC requires dest IP in the match (EN-L3-612); `NUM_RULES` should report `N_STEER` (floor 32). Host-driver duties are in the same report list. | As §17.2 and EN-L3-600, 612, 628, 644. | Host Software Interface Engineer |
| OI-L3-26 | CLOSED (Project Lead, 2026-12-04). Defaults confirmed: `L3.SHARED_IP` off, address master HOST, echo owner HOST; no device-to-host hairpin in v1 (documented as a v1 limitation in §15, §17.12 and EN-L3-621, with consequences); device UDP gets no broadcast except DHCP replies; no IPv4 fragmentation by NET in shared-IP mode (EN-L3-622). | Closed. | — |
| OI-L3-27 | Verification Engineer (OI-VER-30): unmatched unicast is now DROP (EN-L3-660), closer to the EN-VER-086 proposed default. ARP/ND split and no cross-path learning remain EN-L3-638/639, restricted by EN-SEC-233. Fairness figures (40%/10 ms/50%) are still VER-proposed (EN-VER-088). Snapshot layouts (TF-MGT-03) and `IPV6_V6ONLY` default 1 (TF-API-08) are published. | As stated. | Verification Engineer |
| OI-L3-28 | Host-visible snapshot record layouts for MGT 42 Table 5.4 ids 5-7 (and proposed 11-13) are specified in §17.13 (EN-L3-651). Encoding (version/size, field offsets, `EN_ADDR` packing) is pending Host Software Interface Engineer confirmation, including assignment of proposed ids 11-13 and the XPT counterpart (OI-TCP-24). | Layouts as tabled, `rec_ver` = 1. | Host Software Interface Engineer |
| OI-L3-29 | CLOSED (Systems Architect, ARCH 00 / IFC 01 v0.12). `FEAT_SHARED_MAC` is CAP_FEAT bit 25, default off, admin-enabled (EN-ARCH-032, EN-ARCH-033, EN-IFC-033, OI-ARCH-43). SHARED-mode IF-31 entries, SHARED ARP/ND ownership and SHARED-mode IF-30 `to_host` apply only when the tag is built and enabled. Adopted in EN-L3-644, 661, 662 and 663. The v0.12 external-PHY change (PDL-10) does not change NET: LAI remains IF-29 and the device-stack frame service remains IF-30. | Closed. | — |
