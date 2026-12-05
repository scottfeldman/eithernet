# 44 - Packet Driver Contract (PKT)

| Module | PKT | Version | 0.2 | Status | Draft | Owner | Host Software Interface Engineer | Depends on | ARCH, IFC, REG, API, MGT, SEC, HIF, MAC, L3 |
|---|---|---|---|---|---|---|---|---|---|

Change log: v0.1 (2026-12-04) first issue. Scope change by Scott (via Project Lead, 2026-12-04 19:29 PT): v1 adds an
L2 packet interface so that a host OS stack (for example a Linux netdev) can use the device as a NIC concurrently
with the socket API. v0.2 (2026-12-04): aligned with ARCH 00 v0.12 and IFC 01 v0.12 (L2 path is in v1, `FEAT_L2PT`, IF-25
v0.2, IF-31, block PSW, pools `PKT_RX`/`PKT_TX`), REG 40 v0.6, HIF 12 v0.4, MAC 11 v0.5, SEC 31 v0.3.3 Section 13.2, L3 20 v0.7 Section 17, VER 50 v0.8. Project Lead ruling 2026-12-04: there is
no reference driver, this document is the complete contract a netdev driver is written from (OI-PKT-06 closed); HIF 12 owns
descriptor and ring formats and PKT refers to them by field name only. New: SHARED steering mode (Section 3.2), queue and
driver state machines (Section 5), complete bring-up, teardown, error and recovery flows (Sections 4, 6 to 12), offload
behaviour under `FEAT_TSO`, `FEAT_RSS` and `FEAT_LRO` (Section 9, VER OI-VER-31), per-queue vectors and completion rings,
the buffer-handle requirement for SPI/QSPI (EN-PKT-053). Shared address coexistence (Protocol Stack handoff, OI-L3-25): the three combinations of Section 3.2, `SHARED_IP`, `SHARED_ADDR_MASTER`, `SHARED_ECHO`, host port reservations (`L2_PORT_RESERVE`) and the host-driver duties EN-PKT-032, 033, 034, 067 to 072; SHARED_MAC only with `FEAT_SHARED_MAC`. Closed: OI-PKT-01, OI-PKT-05 (EN-SEC-232), OI-PKT-06. EN-PKT-032 to EN-PKT-072 are new; every requirement has a `*Verify:*` line with a VER method and the VER test id (TF-PKT-01); EN-PKT-010 confirms that an illegal doorbell stops the queue by design (TF-PKT-07).

---

## 1. Scope

This document is the contract between the device and a **packet driver**: host software that moves Ethernet frames
between a host OS network stack and the device's L2 queues, alongside the socket library of API 41 on the same device. It is
complete for that purpose: a driver can be written from this document, REG 40 and HIF 12 Section 11 alone. It defines
bring-up and teardown, queue and driver states, transmit and receive procedures, completion and interrupt handling,
offload negotiation, filtering, link, MTU and mode changes, reset and error recovery, and how the packet driver and
the socket library share one device. It references, and does not repeat:

| Topic | Owner document |
|---|---|
| L2 registers, `L2_ADMIN` opcodes, classifier and egress-filter encoding, queue registers, doorbells, privilege split | REG 40 Section 4.6, Sections 9.3 and 10.8 |
| Descriptor and completion layouts (TX descriptor, TX completion, RX buffer descriptor, RX completion, phase bit), ring depth and DMA rules, SPI/QSPI window layout | HIF 12 v0.4 Section 11 (Hardware Engineer) |
| Classifier, arbiter, anti-spoof and offload datapath | MAC 11 Section 12 |
| Security requirements of the host path (isolation, DMA, anti-spoofing, fair share) | SEC 31 Section 13.2 (EN-SEC-210 to 229) |
| Steering modes, address and port ownership | ARCH 00 Section 5.6 (EN-ARCH-030 to 037); L3 20 Section 17 (shared address, host reservations, rule set) |
| Path configuration keys, counters, audit, reset levels, firmware update | MGT 42 Sections 4.10, 4.11, 5, 6, 8, 10 |
| Socket library, transport abstraction (`EnTransport`), privileged path | API 41 Sections 3 and 9 |
| Frame stream between the packet switch and HIF | IF-25 `l2pt` v0.2 (Systems Architect; owner block PSW) |

Descriptor and completion fields are named here exactly as in HIF 12 Section 11.2 (`ADDR`, `LEN`, `FLAGS` with `SOP`, `EOP`,
`VLAN_INS`, `WANT_TS`, `TSO`, `CSUM`; `L3_OFF`, `VLAN_TCI`, `MSS`; `DESC_IDX`, `STATUS`, `TIMESTAMP`, `NBUF`, `RSS_HASH`,
`STEER_RULE`, `LRO_SEGS`, `PHASE`); when HIF changes a layout, this document follows without edit.

Out of scope: the OS-side API of the packet driver (for example Linux `net_device_ops`), informative only.
No code: IDL, tables, state diagrams and pseudocode only (PROJECT.md).

---

## 2. Terms

| Term | Meaning |
|---|---|
| Device owner (DO) | The one host software instance that binds the device function (PCIe function or SPI/QSPI device), maps REGWIN, runs the bootstrap mailbox and admin SQ, and implements `EnTransport` (API 41 Section 3). The socket library and management client run inside or under it. |
| Packet driver (PD) | The host software that attaches to a DO and drives the L2 queues for a host OS stack. |
| Host path / device stack | As SEC 31 Section 13.2: the L2 queues, versus NET + XPT + TLS + SCE. |
| `MAC_dev`, `MAC_host` | Device-stack MAC (`link.mac`) and host-path MAC (`L2_ADMIN` parameter MAC_HOST). With `SHARED_MAC` the host path uses `MAC_dev`. |
| SEPARATE, SHARED_MAC | Steering modes (ARCH 5.6): own host MAC (default) versus one shared MAC with ownership-based steering (`FEAT_SHARED_MAC`, optional). Shared IP is independent of it. |
| Queue q | TX queue q or RX queue q, q = 0 .. `L2_RING_CAP.NUM_TXQ/NUM_RXQ` - 1 (at most 16 each). A queue is a descriptor ring plus a completion ring of the same depth. |
| Entry | One descriptor slot of a descriptor ring. A frame occupies one entry, or several with `SG` (TX: `SOP` ... `EOP`). |
| Descriptor ring / completion ring | The ring of TX descriptors (or RX buffer descriptors) written by the host, and the ring of completions written by the device (HIF 12 Section 11.3). |
| Tail / head | Descriptor ring tail: host producer index published through `L2_TX_DB`/`L2_RX_DB`; device head: `L2_TXQ_HEAD`/`L2_RXQ_HEAD`. Completion ring producer: `L2_xXQ_CPL`; completion head (host consumer index) published through `L2_TXC_DB`/`L2_RXC_DB`. All are free-running 16-bit counters; the slot is the counter modulo the ring size. |
| Phase | The `PHASE` bit of a completion; the PD detects a new completion by a phase change, as the CQ phase tag of REG 40 Section 7.2. |
| Shared address | An IP address that both the OS stack and the device stack use (`SHARED_IP` = 1 or `SHARED_MAC` = 1). |
| Host reservation | A (protocol, destination IP or any, port or range) entry that the PD obtains through `L2_PORT_RESERVE` so that traffic for a host-bound port on a shared address reaches the host. |
| Address master | The side (`SHARED_ADDR_MASTER`: HOST or DEVICE) that configures and defends a shared address. |
| Handle (DEV location) | An offset into the host-visible device-memory window that names a ring or buffer slot; never a raw device address (EN-PKT-053). |

---

## 3. Device ownership and coexistence

### 3.1 Ownership model

One device has exactly one DO and at most one PD. The DO owns every shared resource; the PD is a client that gets a
grant from the DO. Informative mapping: on Linux the DO is the PCI or SPI driver that binds the device and exposes an
auxiliary device for the netdev; on an embedded host without an OS stack there is no PD and the L2 path stays disabled.

Table 3.1 - Ownership of shared device resources

| Resource | Owner | PD access |
|---|---|---|
| Lifecycle: probe, `DEV_CTRL.ENABLE`, bootstrap, admin queues, `INT_MODE` | DO | None; PD waits for the DO's L2_READY notification |
| Resets R1/R2/R3, FLR, host watchdog, fatal recovery | DO | Requests only (Section 10) |
| Firmware update, activation, confirm (MGT 42 Section 10) | DO | None; receives quiesce/resume notifications |
| `L2_ADMIN` opcodes (path enable, `SHARED_MAC`, `SHARED_IP`, `SHARED_ADDR_MASTER`, `SHARED_ECHO`, `MAC_host`, MTU, PROMISC, rules, lists, port reservations, queue setup, limits) | DO (privileged) | Requests through the DO; the DO applies its policy |
| Link, PHY and MDIO (`LINK_GET`, `LINK_SET`, `PHY_MDIO`, `PHY_CTRL`) | DO | Read-only link state (registers and events) |
| Driver-class L2 registers (REG 40 Table 4.8) | PD | Direct register access |
| L2 doorbells 0x1200-0x137F | PD | Direct |
| MSI-X vectors | DO allocates, grants a subset | Uses only granted vectors (given to the DO at queue setup) |
| Management, telemetry, log, audit, configuration | DO | Read-only queries through the DO (counter groups L2, PATH, DROP_L2) |
| SPI/QSPI bus | DO (serialises every bus transaction) | Through DO transport accessors only |

- **EN-PKT-001** [MUST] A host MUST have exactly one DO per device; a PD MUST NOT write any register outside the driver-class set of REG 40 Table 4.8 and the L2 doorbells, MUST NOT submit commands on the mailbox or any SQ itself, and MUST obtain every `L2_ADMIN` operation through the DO. *Ref:* SEC EN-SEC-217; REG EN-REG-137. *Verify:* I of driver source (register write inventory) and T at HDRV (SEC): a PD that writes a privileged register or submits a command is detected by the harness bus monitor; VT-HDRV-PKT-0001.
- **EN-PKT-002** [MUST] The DO MUST be the only issuer of resets, `DEV_CTRL` writes, `INT_MODE` writes and firmware-update commands; a PD that needs a reset (for example after a queue error it cannot clear) MUST ask the DO, which decides the level (Section 12). *Verify:* I of driver source and T at HDRV: force a queue error that clearing cannot fix; only the DO issues the reset; VT-HDRV-PKT-0002.
- **EN-PKT-003** [MUST] The DO MUST expose to the PD, as a minimum, these services (informative IDL in Section 3.3): read the L2 capability set; request `L2_ADMIN` operations; set up and tear down queues; allocate interrupt vectors; register for notifications (L2 ready, quiesce, resume, link change, configuration change, fatal); and, on SPI/QSPI, perform register, window and doorbell accesses on its behalf. *Verify:* I of the DO interface against Section 3.3; T at HDRV: each service exercised by the conformance PD; VT-HDRV-PKT-0003.
- **EN-PKT-004** [SHOULD] The DO SHOULD apply an explicit policy to PD requests that widen exposure (PROMISC, ALLOW_* flags, rules that steer additional addresses or ports to the host path) and SHOULD log refused requests; the device enforces the security floor regardless (SEC EN-SEC-211, 214, 218). *Verify:* I of the DO policy hook and T at HDRV: a refused request leaves the device configuration unchanged and appears in the DO log; VT-HDRV-PKT-0004.

### 3.2 Address and port partitioning

SEC EN-SEC-211 and EN-SEC-217, ARCH 5.6 and L3 20 Section 17 fix the partition: every frame for a device-stack identity or flow goes to the device stack only, and the host path never transmits as the device stack unless an ALLOW flag is set. The partition depends on three `L2_ADMIN` settings, all changed with the interface down and blockable by `L2_LOCK` (REG 40 Table 4.9): `SHARED_MAC` (parameter 11; only with `FEAT_SHARED_MAC`, default 0), `SHARED_IP` (parameter 21, default 0), and, when an address is shared, `SHARED_ADDR_MASTER` (parameter 22; 0 HOST, the default, or 1 DEVICE) and `SHARED_ECHO` (parameter 23; 0 HOST or 1 DEVICE). The resulting combinations are reflected in `L2_STATUS.MODE` (1 SEPARATE, 2 SHARED_MAC); the host driver reads the four parameters with `L2_ADMIN_GET` through the DO.

Withdrawn: the l2.* configuration keys 0x0B01 to 0x0B07 do not exist (EN-REG-166); path policy is `L2_ADMIN` only.

| Item | Separate MACs, separate IPs (default) | Shared IP, separate MACs (`SHARED_IP` = 1) | Shared MAC (`FEAT_SHARED_MAC`, `SHARED_MAC` = 1) |
|---|---|---|---|
| MAC | The OS uses `MAC_host` (`L2_MAC_LO/HI`); a second unicast MAC needs an `L2_ADMIN` list entry and a rule | As separate | The OS uses `MAC_dev` (`L2_MAC_LO/HI` reads it); no second MAC |
| IP addresses | The OS uses addresses distinct from every device-stack address (EN-PKT-068) | The OS and the device stack use the same address(es) | As shared IP when `SHARED_IP` = 1; with `SHARED_IP` = 0 the addresses are distinct but the MAC is shared |
| Ports (shared address) | No split needed | The host owns the ports it has reserved; the device owns every other port it listens on, has bound or connected, the internal-connection ports and the device ephemeral range | As shared IP |
| Ephemeral range | Unrestricted | The OS range is disjoint from `tcp.ephemeral_low..high` (`L2_EPH_SHARED`, EN-PKT-032) | As shared IP |
| Binding a port | Nothing to do | Reserve it before the OS socket can receive (`L2_PORT_RESERVE`, Section 3.3); release at unbind | As shared IP |
| Address master | The OS configures its addresses (DHCP, SLAAC, static) with `MAC_host` | `SHARED_ADDR_MASTER`: HOST = the OS configures and defends the shared address and pushes the result to the device; DEVICE = the device does, the OS takes the result from the device | As shared IP |
| ARP / ND | The device answers for its addresses only; the OS answers for its own; neither answers for the other's | Only the master answers ARP/NS for the shared address and runs DAD/ACD (EN-PKT-033, EN-PKT-067) | As shared IP |
| ICMP echo to the shared address | n/a | Per `SHARED_ECHO` (HOST or DEVICE) | As shared IP |
| DHCP / SLAAC | The OS runs its own client with `MAC_host`; device replies go to the device stack only | Only the master runs DHCP and SLAAC for the shared address | As shared IP; the device's client port 68 is a TO_DEVICE entry |
| IP fragments | The OS reassembles those addressed to it | The device reassembles fragments of the shared address; datagrams for host ports return with `from_stack` = 1 and a rebuilt L2 header | As shared IP |
| Unmatched unicast | DROP | DROP | DROP (never delivered to the host without a match, SEC EN-SEC-240) |
| Host to device stack | By wire or through the socket API; no hairpin (unless `ALLOW_HOST_TO_DEV`, SEC EN-SEC-219) | Same | Same |
| Device to host stack | No hairpin in v1 | No hairpin in v1 | No hairpin in v1 |

`ALLOW_DEV_IP` does not waive the shared-IP source-port check. `ALLOW_HOST_TO_DEV` is not a device-to-host hairpin. `ALLOW_DEV_TO_HOST` is reserved in v1 (REG 40 OI-REG-30).

- **EN-PKT-005** [MUST] The PD MUST transmit only with a source MAC in the TX source-MAC list (default `MAC_host`, or `MAC_dev` with SHARED_MAC), with source IP addresses that the OS owns (a device-stack address only if `ALLOW_DEV_IP`), and, on a shared address, only from source ports the OS owns (reserved, EN-PKT-034); frames that violate the egress filter are dropped by the device, counted (`DROP_CNT` row 53 `PKT_TX_SPOOF`, REG 40 Table 4.7), completed with the single status class `PERMISSION` (EN-PKT-044), and the PD MUST NOT rely on such frames being sent. *Verify:* T at HDRV (SEC): transmit a frame with each forbidden source (MAC, IP, source port, VLAN, EtherType, ARP/ND content): none reaches the wire, the completion is `PERMISSION`, the counter increments; VT-SEC-PKT-0090.
- **EN-PKT-006** [MUST] The PD MUST report `L2_MAC_LO/HI` to the OS as the interface's permanent address, and an OS request to change the address MUST become an `L2_ADMIN_SET` MAC_HOST request through the DO (accepted only with SHARED_MAC = 0 and only if the new value is unicast, non-zero and differs from `MAC_dev`, `L2_MAC_INVALID` otherwise); with SHARED_MAC = 1 the PD MUST refuse the change. *Verify:* T at HDRV: change the address in each mode with valid and invalid values; the result matches the rule and `L2_MAC_LO/HI` follows; VT-HDRV-PKT-0006.
- **EN-PKT-032** [MUST] When `SHARED_IP` = 1 or `SHARED_MAC` = 1 the host OS ephemeral port range MUST be disjoint from the device range `tcp.ephemeral_low` .. `tcp.ephemeral_high` (read as `L2_EPH_SHARED`; a stock OS range such as 49152-65535 overlaps the device default and MUST be changed by the DO or the PD), the PD MUST NOT bring the OS interface up until it has read `L2_EPH_SHARED` and the OS range excludes it, and MUST re-read both after every `CFG_CHANGED` (a change of the range or of the mode implies a queue stop, Section 10.2). *Ref:* ARCH EN-ARCH-033; REG EN-REG-154; L3 20 EN-L3-600. *Verify:* T at HDRV/DEV (TOPO-9): shared address with the device range changed by MGT: the OS range excludes the new range before traffic starts; a host connect never uses a device-range source port; VT-HDRV-PKT-0032.
- **EN-PKT-033** [MUST] On a shared address with `SHARED_ADDR_MASTER` = DEVICE, the OS stack MUST NOT run DHCP or SLAAC for the shared address, MUST NOT answer ARP or ND requests for it, MUST NOT run DAD or ACD for it, and MUST take the address, prefix length, routers and DNS servers from the device: the DO reads the device state (management snapshots `NET_ADDR`, `NET_ROUTE` and `NET_DNS`, MGT 42 Table 5.4) when it receives the REG events `ADDR_CHANGE`, `DHCP_LEASE` and `DNS_SERVERS_CHANGED` and at attach, and configures the OS interface from it (static configuration only); the PD MUST re-evaluate on `CFG_CHANGED`. *Ref:* L3 20 EN-L3-613; REG EN-REG-153. *Verify:* T at CONF (TOPO-9): ARP/ND/DHCP/RA traces with DEVICE master: the OS sends no ARP/ND reply or DHCP message for the shared address, its configuration equals the device's, and follows a lease change; VT-CONF-PKT-0087.
- **EN-PKT-034** [MUST] For every local port that the OS binds or listens on, on a shared address (also an address-wildcard bind), the PD MUST ask the DO to reserve it (`L2_PORT_RESERVE` RESERVE: protocol, destination IP or any, port or range) before the OS can receive on it, and MUST release it when the last socket on the port closes; a reservation that is refused (`CFG_CONFLICT`: the device owns the port or the range; `NO_RESOURCES`: table full, at most `L2_LIMITS.HOST_RES_MAX`, default 64) MUST fail the OS bind with address-in-use or no-buffer-space and MUST NOT deliver unclaimed traffic. A host bind that is not reserved is unprotected: a later device claim of that port takes it. *Ref:* L3 20 EN-L3-628; REG EN-REG-165. *Verify:* T at DEV (TOPO-9): bind, listen, connect and close host sockets on shared and non-shared addresses; frames reach the host only for reserved ports; the (`HOST_RES_MAX` + 1)th reservation and an overlap with a device port fail the bind with the stated statuses; VT-DEV-PKT-0034.
- **EN-PKT-067** [MUST] On a shared address with `SHARED_ADDR_MASTER` = HOST (the default), the OS stack MUST run address configuration for it (DHCP, SLAAC or static, ARP/ND answering, DAD/ACD) and the DO MUST push the result (address, prefix length, routers, DNS servers, lease times) to the device through the management path, and MUST withdraw it when the OS loses it. *Ref:* L3 20 EN-L3-613. *Verify:* T at CONF (TOPO-9): the OS obtains a lease; the device's `NET_ADDR`, `NET_ROUTE` and `NET_DNS` snapshots equal the OS's configuration and follow a renew and a loss; VT-CONF-PKT-0067.
- **EN-PKT-068** [MUST] The PD and the OS stack MUST NOT answer ARP or ND for an address that the device stack owns (a non-shared device address, or a shared address whose master is DEVICE), MUST NOT send from a source port that the device owns on a shared IP address (including its ephemeral range), and MUST NOT use a device-stack MAC as the source of a frame unless `ALLOW_DEV_MAC` was granted. *Ref:* SEC EN-SEC-214, EN-SEC-241; L3 20 EN-L3-638. *Verify:* T at SEC/CONF (TOPO-9): a host ARP reply for a device address and a host segment from a device port are generated deliberately: both are dropped (`PERMISSION`, counted), and the conformance PD never produces them; VT-SEC-PKT-0068.
- **EN-PKT-069** [MUST] [FEAT_SHARED_MAC] With `FEAT_SHARED_MAC` built and `SHARED_MAC` = 1 the PD MUST use the single MAC (`MAC_dev`) as the interface address, MUST still honour address and port ownership exactly as for a shared IP address (EN-PKT-032, 034, 067, 068), MUST NOT rely on a miss action that delivers unknown unicast to the host (unmatched unicast is DROP), and MUST NOT request SHARED_MAC = 1 when `CAP_FEAT.FEAT_SHARED_MAC` = 0, when `ADMIN_LOCK.SHARED_MAC_OFF` = 1 or while the interface is up. *Ref:* ARCH EN-ARCH-033; SEC EN-SEC-238, EN-SEC-240, EN-SEC-243; REG EN-REG-146, EN-REG-155. *Verify:* T at HDRV/CONF/SEC (TOPO-9): the enable is refused with the tag off or the sticky lock set (`NOT_SUPPORTED`, `PERMISSION`); with the tag on, unmatched unicast is dropped and counted, ownership holds; VT-HDRV-PKT-0120, VT-CONF-PKT-0120.
- **EN-PKT-070** [SHOULD] The PD and the DO SHOULD use separate MACs and separate IP addresses (the default); shared IP and shared MAC are options for hosts that cannot have a second address, and v1 has no device-to-host hairpin: traffic between the two stacks of one host goes over the wire or through the socket API. *Verify:* I of the DO policy defaults and T at HDRV: a default install uses separate MACs and IPs and no shared setting is enabled without an explicit DO request; VT-HDRV-PKT-0070.
- **EN-PKT-071** [MUST] The DO MUST change `SHARED_MAC`, `SHARED_IP`, `SHARED_ADDR_MASTER` and `SHARED_ECHO` only with the interface down (`NET_DOWN` completed; `CFG_REQUIRES_NET_DOWN` otherwise) and `L2_LOCK` = 0, MUST stop the PD (QUIESCE) first, and the PD MUST redo Section 4.1 from step 4 after RESUME. *Ref:* REG EN-REG-166; L3 20 EN-L3-600. *Verify:* T at HDRV/DEV: change each parameter with the interface up (refused) and down (applied after RESUME); VT-HDRV-PKT-0071.
- **EN-PKT-072** [MUST] Host port reservations are volatile (cleared by `NET_DOWN`, R2 and R3, EN-REG-165): after every interface up or RESUME the PD MUST re-issue the reservation of every port that is still bound by the OS and MUST NOT let the OS receive on a shared address until all of them completed; a failed re-reservation MUST close that OS socket. *Ref:* L3 20 EN-L3-628. *Verify:* T at HDRV/DEV: bind sockets, cycle `NET_DOWN`/`NET_UP` and an R2: reservations are re-established before the first frame, and the readback equals the OS bind table; VT-HDRV-PKT-0072.

### 3.3 DO services to the PD (informative IDL)

```
interface en_l2_host version 0.3 {
  op caps(out L2Caps c) -> EnErr;            // CAP_FEAT, CAP_LINK, L2_OFFLOAD_CAP/EN, L2_RING_CAP, L2_LIMITS, L2_MTU, L2_STATUS (mode), L2_MAC, L2_EPH_SHARED
  op admin(in u16 opcode, in L2AdminArgs a, out L2AdminResult r) -> EnErr;            // 0x90-0x99 via the DO's admin SQ
  op reserve_port(in u8 link, in u8 proto, in u8 ip_ver, in optional<IpAddr> dst, in u16 port_lo, in u16 port_hi) -> EnErr;   // L2_PORT_RESERVE RESERVE (CFG_CONFLICT, NO_RESOURCES)
  op release_port(in u8 link, in u8 proto, in u8 ip_ver, in optional<IpAddr> dst, in u16 port_lo, in u16 port_hi) -> EnErr;   // RELEASE
  op net_state(out SharedAddrState s) -> EnErr;     // address, prefix, routers, DNS, lease from the NET_ADDR/NET_ROUTE/NET_DNS snapshots (DEVICE master)
  op set_host_addr(in HostAddrConfig c) -> EnErr;   // HOST master: push the OS address configuration to the device
  op queue_setup(in u8 q, in u8 dir, in u8 entries_log2, in Location loc, in u8 vector, in u16 rx_buf_size,
                 in u64 desc_ring, in u64 cpl_ring, in seq<Region, 8> regions,
                 out u32 dev_desc_off, out u32 dev_cpl_off, out u32 dev_buf_off) -> EnErr;   // L2_RING_SETUP
  op queue_teardown(in u8 q, in u8 dir) -> EnErr;                                       // L2_RING_TEARDOWN
  op vectors(in u8 wanted, out seq<u8, 33> granted) -> EnErr;                           // MSI-X vector numbers, or empty
  op reg_read(in u32 off, out u32 v) -> EnErr;  op reg_write(in u32 off, in u32 v) -> EnErr;  // SPI/QSPI only
  op win_read(in u32 off, in MutBytes b) -> EnErr; op win_write(in u32 off, in Bytes b) -> EnErr;   // SPI/QSPI only
  op request_reset(in u8 reason) -> EnErr;                                              // PD asks, DO decides (Section 10)
  event notify(L2Notice n);   // L2_READY, QUIESCE(level, reason), RESUME, LINK(link, up, speed), CFG_CHANGED, QUEUE_ERROR(q, dir, code), ADDR(link, lif, family, state) (from ADDR_CHANGE/DHCP_LEASE/DNS_SERVERS_CHANGED), FATAL, RESET_DONE
}
```

---

## 4. Discovery, bring-up and teardown

### 4.1 Bring-up sequence

Sequence (after the DO reached `STATE` = RUN, MGT 42 Section 3). Failure at any step returns the PD to DETACHED
(Section 5.3) and is reported to the OS as an interface that cannot be opened; the DO retries only on a new L2_READY.

1. DO reads `CAP_FEAT.FEAT_L2PT`. If 0, no PD is offered and the DO reports "no L2 path" to the OS.
2. DO applies the saved `L2_ADMIN` configuration (reloaded by the device after R2/R3 if L2_ADMIN_SAVE was used) or its
   own policy (interface down): SHARED_MAC, SHARED_IP, SHARED_ADDR_MASTER, SHARED_ECHO, MAC_HOST, MTU, BCAST_POLICY, TX weights, lists, rules;
   then L2_ADMIN_SET ENABLE = 1 (`L2_STATUS.AVAILABLE` = 1, `L2_STATUS.MODE` = 1 or 2).
3. DO grants interrupt vectors (Section 11) and notifies the PD with L2_READY.
4. PD reads `L2_STATUS` (mode, `SAFE_DEFAULT`), `L2_MAC_LO/HI`, `L2_MTU`, `L2_RING_CAP`, `L2_LIMITS`, `L2_OFFLOAD_CAP`,
   `L2_EPH_SHARED` (shared address; the OS ephemeral range is set to exclude it, EN-PKT-032) and `LINK_INFO[0]` / `LINK_CAPS[0]`; it chooses the number of queues (at most
   `NUM_TXQ`/`NUM_RXQ` and at most the number of granted vectors), ring depth (64 to `2^MAX_ENTRIES_LOG2`, default 512 on PCIe
   and 256 on SPI/QSPI), RX buffer size (>= `L2_LIMITS.MIN_RX_BUF_64` x 64, at least MTU + 18 unless `SG`) and allocates and
   zeroes descriptor rings, completion rings and RX buffers (completion rings zeroed: phase starts at 0 and the device writes 1).
5. PD asks the DO to set up each queue: L2_RING_SETUP with depth, location, vector, buffer size, ring bases and buffer regions
   covering every buffer it will use. On completion `L2_xXQ_INFO` reflects the setup and the queue is CONFIGURED.
6. PD negotiates offloads (Section 8.1): reads `L2_OFFLOAD_CAP`, writes `L2_OFFLOAD_EN`, reads it back, programs `L2_RSS_KEY` and
   `L2_RSS_IND` when RSS is used, and per-RX-queue `LRO_EN`.
7. PD programs `L2_xXQ_ITR[q]`, clears and unmasks `L2_INT_*` as in Section 7, and programs `L2_MC_HASH` and `L2_CTRL.ALLMULTI`
   (Section 8.2).
8. PD fills every RX descriptor ring with empty buffers (at least half the ring; EN-PKT-037), writes `L2_RX_DB[q]` with the
   new tail, sets `L2_RXQ_CTRL[q].ENABLE` = 1 for every RX queue and `L2_TXQ_CTRL[q].ENABLE` = 1 for every TX queue, then
   `L2_CTRL.RX_EN` = 1 and `TX_EN` = 1.
9. PD re-issues its port reservations for every port the OS still has bound (EN-PKT-072) before the OS can use a shared address, then reads `L2_STATUS.LINK_UP` and `LINK_INFO[n].LINK_UP`, reports carrier to the OS, and starts the OS transmit queues
   when the link is up.

- **EN-PKT-007** [MUST] The PD MUST NOT access any L2 register before L2_READY, and MUST treat every value read before L2_READY as invalid. *Verify:* T at HDRV: the harness injects reads of L2 registers before L2_READY and flags any access (bus monitor on the PD); VT-HDRV-PKT-0007.
- **EN-PKT-008** [MUST] Buffer regions registered with L2_RING_SETUP MUST cover every buffer address the PD will ever place in a descriptor of that queue; the PD MUST re-register (teardown and setup) before using memory outside them. *Ref:* SEC EN-SEC-222, REG EN-REG-141. *Verify:* T at HDRV (SEC): post a buffer outside the regions; the queue stops with `ERR_CODE` 9 and the conformance PD never does this in normal operation; VT-HDRV-PKT-0008.
- **EN-PKT-009** [MUST] (A-SEC-IOMMU) On PCIe the specification assumes the host OS enables DMA remapping (IOMMU) for the device; when it is enabled the DO and PD MUST map for device access only the admin/IO queues, the L2 descriptor rings, completion rings and the registered buffer regions (RX buffers device-write, TX buffers and descriptor rings device-read, completion rings device-write), and MUST unmap them only after the queue teardown completed. The device remains safe without an IOMMU (SEC EN-SEC-223): the IOMMU protects the host from a faulty device, the device's region check protects the device and the socket path from a faulty PD. *Verify:* T at HDRV (IOMMU on): IOMMU fault log is empty during traffic and every mapping is removed after teardown (mapping inventory); VT-HDRV-PKT-0009.
- **EN-PKT-035** [MUST] The PD MUST complete the bring-up sequence in the order of Section 4.1: queue setup before offload negotiation, offload negotiation before `L2_CTRL.RX_EN`/`TX_EN`, RX buffers posted before the first RX queue `ENABLE`, and the OS transmit queues started only after a TX queue is RUNNING and the link is up. *Verify:* I of driver source and T at HDRV: a trace of register writes and doorbells matches the order of Section 4.1; VT-HDRV-PKT-0035.
- **EN-PKT-036** [MUST] The PD MUST zero every completion ring before L2_RING_SETUP and MUST initialise its expected phase to 1 for the first pass; after each wrap of the completion ring the expected phase MUST invert. An RX or TX queue re-enabled after teardown or error MUST use freshly zeroed completion rings and expected phase 1. *Ref:* HIF 12 Section 11.2; REG EN-REG-147. *Verify:* T at HDRV: wrap a completion ring several times and re-enable it after an error; no missed or phantom completion; VT-HDRV-PKT-0036.

### 4.2 Teardown (interface down, driver unload, DO unbind)

Sequence, in order:

1. PD stops the OS transmit queues and refuses new frames.
2. PD clears `L2_CTRL.TX_EN`, waits until `L2_STATUS.TX_ACTIVE` = 0 or 100 ms, then sets `L2_TXQ_CTRL[q].ENABLE` = 0 for every TX queue.
3. PD clears `L2_CTRL.RX_EN` and sets `L2_RXQ_CTRL[q].ENABLE` = 0 for every RX queue (the device stops DMA within 100 us, EN-REG-139).
4. PD masks `L2_INT_*`, waits for in-flight handlers, then reads the completion rings once and reclaims every completed entry.
5. PD reclaims every device-owned entry without completion (frees TX buffers, unposts RX buffers): after a stop no further completions arrive.
6. PD asks the DO to tear down each queue (L2_RING_TEARDOWN) and unmaps the memory (EN-PKT-009); only then does it free rings and buffers.
7. PD releases its host port reservations (`L2_PORT_RESERVE` RELEASE, or lets `NET_DOWN` clear them), notifies the DO "L2 detached"; the DO can set ENABLE = 0 (L2_ADMIN parameter 2) and the device returns to the safe default when the DO issues ADMIN_SAVE erase or R2/R3.

- **EN-PKT-056** [MUST] The PD MUST follow Section 4.2 on interface down and on unload, MUST NOT free or reuse a ring or buffer before its L2_RING_TEARDOWN completed, and MUST be able to run the teardown at any point of Section 4.1 including after a partial bring-up. *Ref:* SEC EN-SEC-225. *Verify:* T at HDRV/FI: interrupt the bring-up at each step and unload; the teardown completes, the IOMMU log shows no fault, memory is released; VT-HDRV-PKT-0056.

## 5. Queues, rings and descriptors

### 5.1 Ring semantics

Each queue is a descriptor ring plus a completion ring of the same depth (HIF 12 Section 11.3). The tables here restate only the behaviour the driver depends on; formats are HIF 12 Section 11.2.

| Property | Rule |
|---|---|
| Size | 2^`ENTRIES_LOG2` entries (6 .. `L2_RING_CAP.MAX_ENTRIES_LOG2`, at most 4096), the same for the descriptor ring and the completion ring of one queue. |
| Indexes | Free-running 16-bit counters. Descriptor ring: host tail (doorbell `L2_TX_DB`/`L2_RX_DB`), device head (`L2_TXQ_HEAD`/`L2_RXQ_HEAD`). Completion ring: device producer (`L2_TXQ_CPL`/`L2_RXQ_CPL`), host consumer (doorbell `L2_TXC_DB`/`L2_RXC_DB`). The slot is the counter modulo the ring size. The descriptor ring is empty when tail = head and full when tail - head = size (modulo 2^16). |
| Location | HOST (PCIe: rings and buffers in host memory, the device is bus master) or DEV (mandatory on SPI/QSPI: rings and buffer slots in device memory, reached through the host-visible window, the device is never bus master; EN-REG-012). |
| Ownership | A descriptor between head and tail belongs to the device, all others to the host. The host never modifies a device-owned descriptor; the device never reads a host-owned one. A completion between the host consumer index and the device producer index belongs to the host. |
| Ordering | The host writes descriptors, makes them visible, then writes the doorbell; the device processes descriptors in index order and writes completions in index order per queue. There is no ordering between queues or between the packet path and the socket path. |
| Completion detection | The `PHASE` bit of each completion (HIF 12 Section 11.2: TX completion byte 0x0F bit 0, RX completion byte 0x1F bit 0). The host zeroes the whole completion ring before `L2_RING_SETUP`; the first pass of the device writes phase 1, and the expected phase inverts on every wrap of the completion ring. A completion is valid when its phase equals the expected phase. `L2_xXQ_CPL` and `L2_xXQ_HEAD` are informative (diagnostics and recovery, Section 10); they are not used to detect completions (resolves OI-PKT-03, Section 14). |
| Completion consumption | After consuming completions the host writes the new consumer index to `L2_TXC_DB` or `L2_RXC_DB`; a host index that moves backwards or beyond the completions produced stops the queue with `ERR_CODE` 10 (EN-REG-134). The device writes no completion into a slot the host has not released (proposed to HIF, OI-PKT-02(g)); EN-PKT-043 keeps the PD from ever depending on that. |

- **EN-PKT-010** [MUST] The PD MUST write a descriptor-ring doorbell only with a tail that is ahead of the last tail it wrote by at most the number of free entries, and a completion-head doorbell only with a head that is ahead of the last head by at most the number of completions it has consumed. An illegal doorbell (the tail moves backwards past the device head, or more than the ring size forward; a completion head backwards or beyond the completions produced) is intended to stop the queue and not to be ignored: the device stops that queue with `ERR_CODE` 3, 8 or 10 (Table 4.12), sets `L2_INT_MISC.QUEUE_ERROR`, performs no DMA beyond the ring, counts `doorbell_invalid`, and leaves every other queue and the socket path unaffected; a conformant PD never causes it, and the conformance test treats it as a fault-injection case (confirms the intent asked in VER TF-PKT-07). *Ref:* REG EN-REG-134, EN-REG-140; SEC EN-SEC-226; VER EN-VER-081. *Verify:* T at HDRV (SEC, FI): write tails and heads at ring size + 1 ahead and behind: the queue stops with the stated `ERR_CODE`, no bus access outside the ring, other queues unaffected; the conformance PD driven through normal traffic never trips it; VT-HDRV-PKT-0010.
- **EN-PKT-011** [MUST] On PCIe the PD MUST make descriptor writes visible to the device (the memory barrier that orders host memory writes before the device-visible doorbell write) before the doorbell write, and MUST read a completion's fields only after it has observed the expected phase and issued a read barrier; on SPI/QSPI the DO's window write of the descriptors MUST complete before the doorbell write. *Verify:* I of driver source (barrier before every doorbell, after every phase check) and T at HDRV on both transports: random-length bursts with a delayed-visibility bus model show no stale descriptor or completion use; VT-HDRV-PKT-0011.
- **EN-PKT-012** [MUST] The PD MUST NOT reuse or free a TX buffer, or read an RX buffer, before the device completed the corresponding entries (TX: the completion of the frame's EOP descriptor; RX: the completion naming it); after a queue stop every device-owned entry is returned without completion and the PD reclaims it only after the queue is disabled or torn down (Section 10). *Verify:* T at HDRV: poison every buffer on completion and on reclaim; no buffer is used or freed before its completion; after an injected queue error all buffers are reclaimed exactly once; VT-HDRV-PKT-0012.
- **EN-PKT-066** [MUST] The PD MUST detect completions by the phase bit as in Section 5.1, MUST zero each completion ring before `L2_RING_SETUP` and again after every queue disable, and MUST NOT use `L2_xXQ_CPL`, `L2_xXQ_HEAD` or any in-memory index other than the phase for normal completion processing. *Ref:* HIF 12 Section 11.3; REG EN-REG-147. *Verify:* T at HDRV: enable, disable and re-enable a queue with stale completion contents: no stale completion is consumed; the first completion after enable carries phase 1; VT-HDRV-PKT-0066.

### 5.2 Descriptor content, mapped onto HIF 12 v0.4 Section 11.2

REG and PKT do not define bit layouts. HIF 12 Section 11.2 does (Project Lead ruling: HIF owns the formats): a 16-byte TX descriptor, a 16-byte TX completion, a 16-byte RX buffer descriptor and a 32-byte RX completion. The table lists the fields by their HIF names and the rule this document adds; any field not listed is reserved, written 0 by the PD, and ignored by it on read.

| Item | HIF field | PKT rule |
|---|---|---|
| TX descriptor | `ADDR`, `LEN`, `FLAGS` (`SOP`, `EOP`, `VLAN_INS`, `WANT_TS`, `TSO`, `CSUM`), `L3_OFF`, `VLAN_TCI`, `MSS` | `ADDR` is a host IOVA (PCIe, location HOST) or, on SPI/QSPI, a handle that is an offset into a registered window, never a raw device address (EN-PKT-053; OI-PKT-02(c)). A frame is `SOP` ... `EOP` over 1 to `L2_LIMITS.MAX_TX_SG` descriptors; `L3_OFF`, `VLAN_TCI` and `MSS` are in the `SOP` descriptor only. `LEN` is 1 to 16384 and the frame length, FCS excluded, is at most `L2_MTU.MAX_FRAME`. |
| TX completion | `DESC_IDX` (the EOP descriptor), `STATUS`, `TIMESTAMP`, `PHASE` | One completion per frame, written after the MAC finished with it. `STATUS` 0 = sent; otherwise a REG status code (Section 6.1). `TIMESTAMP` is valid only with `WANT_TS`; it is a device clock value and is not a PTP time (PTP is not in v1). |
| RX buffer descriptor | `ADDR`, `LEN` | `LEN` = the queue's `BUF_SIZE` (multiple of 64, at least 2048). On SPI/QSPI `ADDR` is again a window handle. |
| RX completion | `DESC_IDX`, `NBUF`, `STATUS` (`fcs_ok`, `vlan_stripped`, `l3_csum`, `l4_csum`, `ip_frag`, `from_stack`), `LEN`, `VLAN_TCI`, `RSS_HASH`, `L3_OFF`, `STEER_RULE`, `LRO_SEGS`, `TIMESTAMP`, `PHASE` | One completion per frame. The frame occupies `NBUF` consecutive buffer descriptors from `DESC_IDX`; `LEN` is the total frame length (destination address to last payload byte, FCS removed). `RSS_HASH` is valid only with RSS enabled, `LRO_SEGS` only with LRO enabled (otherwise 1). `STEER_RULE` is an index into the classifier rules and is diagnostic only. |

- **EN-PKT-013** [MUST] The PD MUST set every reserved descriptor bit to 0 and request only offloads enabled in `L2_OFFLOAD_EN`; a descriptor that violates this, or whose buffer is not wholly inside a registered region, completes with an error status and stops the queue (REG EN-REG-141, `ERR_CODE` 1, 5 or 9). *Verify:* T at HDRV (SEC): descriptor fuzzing over reserved bits, disabled offload requests and out-of-region buffers: each case stops the queue with the stated code and performs no DMA; the conformance PD generates none in normal operation; VT-HDRV-PKT-0013.
- **EN-PKT-037** [MUST] The PD MUST keep each enabled RX queue posted with empty buffers: after enable at least half of the ring, afterwards refilled in batches so that the number of posted buffers never falls below a quarter of the ring while the interface is up, one doorbell write per batch. *Verify:* T at HDRV: under line-rate RX the posted-buffer count stays above the threshold; `rx_no_buffer` stays 0 at a load the PD can sustain; VT-HDRV-PKT-0037.

### 5.3 Queue and driver state machines

Table 5.1 - Queue states (REG 40 Section 4.6.4; one machine per TX queue and per RX queue)

| State | Entered by | Meaning | Allowed events |
|---|---|---|---|
| UNSET | Reset, `L2_RING_TEARDOWN`, R2, R3 | No ring memory registered; `L2_xXQ_INFO` reads 0; doorbells and `ENABLE` are ignored | `L2_RING_SETUP` -> CONFIGURED |
| CONFIGURED | `L2_RING_SETUP` completed | Rings and regions registered; `ENABLE` = 0; the host can still write `ITR` | `ENABLE` = 1 -> RUNNING; `L2_RING_TEARDOWN` -> UNSET |
| RUNNING | `ENABLE` 0 to 1 (head, completion index and phase reset) | The device processes the ring | `ENABLE` = 0 -> CONFIGURED; a queue error -> ERROR |
| ERROR | The device detected an error (`STATUS.ERROR` = 1, `ERR_CODE` set, `L2_INT_MISC.QUEUE_ERROR`) | DMA stopped, device-owned entries abandoned, doorbells ignored; other queues unaffected | `ENABLE` = 0 -> CONFIGURED (after reading `ERR_CODE`); `L2_RING_TEARDOWN` -> UNSET |

Table 5.2 - Packet-driver states

| State | Meaning | Next |
|---|---|---|
| DETACHED | No L2 service: `FEAT_L2PT` = 0, L2 not enabled, no L2_READY, or after teardown | ATTACHING on L2_READY |
| ATTACHING | Section 4.1 steps 4 to 8 running | OPEN on success, DETACHED on any failure (OS interface cannot be opened) |
| OPEN | Queues RUNNING, offloads set, link can be down | RUNNING when the link is up |
| RUNNING | The OS transmit queues are started and carrier is on | OPEN on link down; QUIESCED on QUIESCE; RECOVERING on a queue error; DETACHED on unload |
| QUIESCED | Between QUIESCE and RESUME: no register or doorbell access (EN-PKT-025) | ATTACHING after RESUME (Section 10), DETACHED on FATAL |
| RECOVERING | Section 10.2: stopped queues being reclaimed and restarted | RUNNING, or DETACHED after the retry limit |

- **EN-PKT-038** [MUST] The PD MUST track the queue states of Table 5.1 from `L2_xXQ_STATUS` and `L2_INT_MISC` and MUST NOT write a doorbell for a queue that is not RUNNING, MUST NOT set `ENABLE` = 1 on a queue that is not CONFIGURED, and MUST NOT call `L2_RING_SETUP` on a queue that is not UNSET (`L2_RING_BUSY`). *Ref:* REG EN-REG-147. *Verify:* I of driver source (state guard on every access) and T at HDRV: attempt each forbidden event; no access reaches the device (bus monitor); VT-HDRV-PKT-0038.
- **EN-PKT-039** [MUST] The PD MUST implement the driver states of Table 5.2 and MUST leave RUNNING (stop the OS transmit queues and turn carrier off) before it takes any other action on QUIESCE, a queue error, an L2 configuration change or an unload. *Verify:* T at HDRV: inject each event while traffic runs; the OS transmit queues are stopped before the first register write of the response; VT-HDRV-PKT-0039.

---

## 6. Transmit and receive

### 6.1 Transmit

Procedure for one OS frame (the OS gives the PD a frame without FCS; the MAC appends it):

1. Check the OS frame length against `L2_MTU.MAX_FRAME` (a TSO frame is checked per segment: header + MSS) and that enough descriptors are free (the ring can be filled completely: at most its size minus the entries in flight).
2. Map the buffers for device read and fill one descriptor per buffer: the first has `SOP`, the last `EOP`, a single-buffer frame has both; `LEN` per buffer; `L3_OFF` and `FLAGS.CSUM` or `FLAGS.TSO` with `MSS` when the OS asks for offloads that are enabled (Section 8.1); `VLAN_INS` with `VLAN_TCI` when the OS supplies a tag to insert; `WANT_TS` only when a timestamp is needed.
3. Make the descriptors visible, write the new tail to `L2_TX_DB[q]`.
4. On completion: check `STATUS`, unmap and free the buffers of the frame, report to the OS, wake the OS transmit queue if it was stopped for lack of entries.

Table 6.1 - TX completion `STATUS` handling

| `STATUS` | Meaning | PD action |
|---|---|---|
| 0 | Sent to the MAC | Count and free |
| `PERMISSION` | The egress filter, the source check or the rate cap dropped the frame (the single status class of SEC EN-SEC-232: no rule index, no list content) | Free, count `tx_dropped_filter`, do not retry; treat as a policy drop |
| `ABORTED` | Link down, queue or interface reset while the frame was queued | Free, count `tx_aborted`, no retry (the OS retransmits) |
| `BUFFER_ERROR`, `INVALID_FIELD` | DMA error or malformed descriptor chain; the queue is in ERROR | Section 10.2 |

- **EN-PKT-040** [MUST] The PD MUST build every TX frame as in Section 6.1 (`SOP` on the first and `EOP` on the last descriptor of the frame, header fields in the `SOP` descriptor only, at most `L2_LIMITS.MAX_TX_SG` descriptors, frame length at most `L2_MTU.MAX_FRAME`, the frame complete in the ring before the doorbell that covers it), MUST NOT interleave the descriptors of two frames in one queue, and MUST linearise a frame that needs more descriptors than `MAX_TX_SG` before posting it. *Ref:* HIF 12 Section 11.2; REG EN-REG-141. *Verify:* T at HDRV/DEV: frames with 1, `MAX_TX_SG` and `MAX_TX_SG` + 1 buffers and the maximum frame length; the over-limit frame is linearised, none stops the queue; VT-HDRV-PKT-0040.
- **EN-PKT-065** [MUST] The PD MUST treat the TX and RX `TIMESTAMP` fields as device-clock values for diagnostics only (not PTP time, which is not in v1), MUST set `WANT_TS` only when the OS asks for a hardware timestamp and the field is needed, and MUST NOT interpret `TIMESTAMP` when `WANT_TS` is 0. *Ref:* HIF 12 Section 11.2; ARCH `FEAT_PTP` (reserved). *Verify:* I of driver source and T at HDRV: no PTP feature is advertised to the OS; `TIMESTAMP` is read only for `WANT_TS` frames; VT-HDRV-PKT-0065.
- **EN-PKT-044** [MUST] The PD MUST handle each TX completion `STATUS` as in Table 6.1, MUST free the frame's buffers exactly once, and MUST NOT retry a frame completed with `PERMISSION` (the PD and the DO MUST NOT use the completion status as an oracle about the filter beyond the one status class, and MUST NOT log or expose rule contents they do not have). *Ref:* SEC EN-SEC-232 (closes OI-PKT-05); REG EN-REG-156. *Verify:* T at HDRV (SEC): transmit a frame with each forbidden source (EN-PKT-005): completion `PERMISSION`, `DROP_CNT[53]` increments, nothing on the wire, the completion carries no filter detail; VT-HDRV-PKT-0044.

### 6.2 Receive

Procedure per RX completion:

1. Observe the next completion by phase (Section 5.1); read `DESC_IDX`, `NBUF`, `LEN`, `STATUS`, `VLAN_TCI`, `RSS_HASH`, `LRO_SEGS` after the read barrier.
2. The frame occupies buffers `DESC_IDX` ... `DESC_IDX` + `NBUF` - 1 (modulo ring size); the first `BUF_SIZE` bytes of the frame are in the first buffer, and so on; the last buffer holds the remainder up to `LEN` in total. Unmap them, build the OS buffer (by reference or copy), report checksum state (`l3_csum`, `l4_csum`: 0 not checked, 1 good, 2 bad), the stripped VLAN tag when `vlan_stripped` = 1, the RSS hash (with RSS) and the coalesced segment count (with LRO).
3. Replace the consumed buffers with new empty ones, write `L2_RX_DB[q]` once per batch, and write the completion head to `L2_RXC_DB[q]` once per batch.

A frame with a bad L3 or L4 checksum is still delivered (the OS decides). The MAC discards frames with a bad FCS before steering (counted `MAC_FCS`, MGT 42 Section 5), so `fcs_ok` is 1 on the rings; the PD still checks it. `ip_frag` = 1 marks a fragment of an IP datagram; `from_stack` = 1 marks a datagram that the device reassembled and handed to the host path with a rebuilt L2 header (shared-IP, Section 3.2); the PD treats both as ordinary frames.

- **EN-PKT-041** [MUST] The PD MUST assemble a received frame from `NBUF` buffers starting at `DESC_IDX` and MUST use `LEN` (not the buffer length) as the frame length, MUST post an RX buffer of `BUF_SIZE` >= 2048 bytes (a multiple of 64 and at least `L2_LIMITS.MIN_RX_BUF_64` x 64, and at least `L2_MTU.MAX_FRAME` unless the OS accepts multi-buffer frames), MUST treat `NBUF` > 1 as valid, and MUST report checksum and tag state to the OS only from the completion fields. *Ref:* HIF 12 Section 11.2; REG `L2_LIMITS`. *Verify:* T at HDRV/DEV: frames of every length from 60 B to `MAX_FRAME`, jumbo frames when `FEAT_JUMBO` is built, and LRO frames: reassembly is byte-exact and `NBUF` and `LEN` agree; VT-HDRV-PKT-0041.
- **EN-PKT-045** [MUST] The PD MUST NOT deliver to the OS a frame whose completion shows `fcs_ok` = 0 (counted `rx_fcs_error`), MUST deliver a frame with a bad `l3_csum` or `l4_csum` with that state marked, and MUST NOT interpret `STEER_RULE`, `TIMESTAMP` or any reserved field. *Verify:* T at HDRV (stub MAC error injection): FCS error frames dropped and counted, checksum-bad frames delivered and marked; VT-HDRV-PKT-0045.
- **EN-PKT-014** [MUST] The device MUST deliver to the host path only frames that the classifier of REG 40 Section 4.6.2 assigns to the host path, and MUST NOT replicate frames for a device-stack identity or flow (including ARP and ND for device-stack addresses, and the TO_DEVICE entries that outrank host rules) to any RX queue. *Ref:* SEC EN-SEC-211; REG EN-REG-138. *Verify:* T at DEV/SEC (TOPO-9): frames for device-stack addresses, device-owned ports and internal connections in each mode never appear in an RX buffer (RX buffer scan); VT-DEV-PKT-0014.
- **EN-PKT-015** [MUST] Within one RX queue the device MUST complete frames in arrival order; within one TX queue it MUST transmit frames in ring order (TSO segments in sequence order). *Verify:* T at DEV: sequence-stamped frames per queue arrive and leave in order; VT-DEV-PKT-0015.
- **EN-PKT-016** [MUST] Exhaustion of RX descriptors or of the `PKT_RX`/`PKT_TX` pools MUST only drop host-path frames, counted, and MUST NOT delay or drop device-stack traffic. *Ref:* SEC EN-SEC-210, EN-SEC-220; HIF EN-HIF-303. *Verify:* T at FI/PERF (TOPO-9): withhold RX buffers and flood the host path while sockets run; only host-path counters rise and socket goodput holds (EN-VER-088, EN-VER-091); VT-DEV-PKT-0016.

---

## 7. Completions, interrupts and polling

Each completion ring has a cause bit in `L2_INT_TXQ` or `L2_INT_RXQ` (bit q), gated by `L2_INT_MASK_TXQ` / `L2_INT_MASK_RXQ` (1 = masked) and moderated by `L2_xXQ_ITR` (`USECS` minimum interval, `FRAMES` count threshold). Queue errors, link changes and configuration changes are `L2_INT_MISC` bits (`QUEUE_ERROR`, `LINK_CHANGE`, `CFG_CHANGED`) with `L2_INT_MASK_MISC`. On PCIe with MSI-X each completion ring signals its own vector (`L2_xXQ_VECTOR`, chosen at queue setup); otherwise all L2 causes are summarised in `INT_STATUS.L2` and the PD reads the `L2_INT_*` registers (Section 11).

Polling procedure (normative pseudocode):

```
on queue interrupt(q, dir):           // interrupt context
    set bit q in L2_INT_MASK_<dir>      // mask the cause
    schedule poll(q, dir)
poll(q, dir, budget):                 // softirq or task context
    n = consume completions by phase, at most budget
    write the completion head to L2_xXC_DB[q] once; refill RX buffers or free TX buffers; write the descriptor doorbell once
    if n < budget:
        write 1 to bit q of L2_INT_<dir>            // W1C: clear the cause
        clear bit q in L2_INT_MASK_<dir>            // unmask; the device re-asserts at once if completions are pending
        re-check the next completion's phase; if valid, mask again and reschedule
    else stay scheduled
```

- **EN-PKT-017** [MUST] The device MUST re-assert a queue cause when the PD clears it or unmasks it while completions that the PD has not consumed remain, so that the clear-then-unmask sequence above cannot lose a completion. *Ref:* REG `L2_INT_*` side effects (EN-REG-147). *Verify:* T at HDRV (FI): 10^9 frames with random interrupt, clear and unmask timing: no lost completion, no stall longer than the moderation time; VT-HDRV-PKT-0017.
- **EN-PKT-018** [MUST] Moderation MUST NOT delay an interrupt by more than `USECS` after the first unsignalled completion when `USECS` != 0, and MUST signal immediately when `USECS` and `FRAMES` are both 0. *Verify:* T at HDRV: timestamp the first completion and the interrupt for each (`USECS`, `FRAMES`) setting: latency within `USECS` plus the interrupt path bound; VT-HDRV-PKT-0018.
- **EN-PKT-019** [SHOULD] The PD SHOULD batch doorbell writes (one descriptor doorbell and one completion-head doorbell per poll pass) and SHOULD use adaptive moderation within the limits it reads; on SPI/QSPI it SHOULD poll with a budget that keeps the bus available to the socket path (Section 11.2). *Verify:* I of driver source and T at HDRV (PERF): doorbell writes per frame fall with load; the socket path meets EN-VER-088 while the PD polls; VT-HDRV-PKT-0019.
- **EN-PKT-020** [MUST] `L2_INT_MISC` causes (`QUEUE_ERROR`, `LINK_CHANGE`, `CFG_CHANGED`) MUST NOT be moderated; the PD MUST handle them as in Sections 8.3 and 10. *Verify:* T at HDRV: each cause raises the interrupt without moderation delay and is handled by the stated procedure; VT-HDRV-PKT-0020.
- **EN-PKT-042** [MUST] The PD MUST consume completions only up to its budget per pass, MUST publish the new completion head after consuming (EN-PKT-043), and MUST re-check for a valid phase after unmasking (the pseudocode above). *Verify:* T at HDRV: a stress run with budget 1 completes with no lost or duplicated frame; VT-HDRV-PKT-0042.
- **EN-PKT-043** [MUST] The PD MUST release consumed completions to the device by writing the completion head (`L2_TXC_DB`, `L2_RXC_DB`) no later than the end of each poll pass and before the completion ring could wrap onto an unconsumed entry; an RX or TX completion ring of 2^`ENTRIES_LOG2` entries MUST NOT hold more than that many unreleased completions. *Ref:* HIF 12 Section 11.3; REG EN-REG-134. *Verify:* I of driver source (head update at the end of every pass) and T at HDRV: a randomised-length run at full completion-ring occupancy: no completion is lost or overwritten and the unreleased count never exceeds the ring size; VT-HDRV-PKT-0043.

---

## 8. Offloads, filters, link and MTU

### 8.1 Offload negotiation and behaviour (VER OI-VER-31)

`L2_OFFLOAD_CAP` lists what the build implements (REG 40 Table 4.13); the PD enables a subset in `L2_OFFLOAD_EN` and advertises exactly that subset to the OS. RX-side bits (RX checksum, LRO, VLAN_STRIP, RSS) change only while `L2_CTRL.RX_EN` = 0; TX-side bits (TX checksum, TSO, VLAN_INSERT, USO) apply to frames posted after the write. SG is on by default.

| `L2_OFFLOAD_CAP` bit | Tag | OS feature (informative, Linux) | Behaviour the PD relies on |
|---|---|---|---|
| RX_CSUM_IPV4, RX_CSUM_L4 | always | `NETIF_F_RXCSUM` | Each RX completion reports `l3_csum` and `l4_csum`; a bad frame is still delivered |
| TX_CSUM_IPV4, TX_CSUM_L4 | always | `NETIF_F_IP_CSUM`, `NETIF_F_IPV6_CSUM`, `NETIF_F_HW_CSUM` | `CSUM` in the `SOP` descriptor with `L3_OFF`; the device finds the L4 header by parsing from `L3_OFF` (OI-PKT-02(a)) |
| TSO_IPV4, TSO_IPV6 | `FEAT_TSO` | `NETIF_F_TSO`, `NETIF_F_TSO6` | Section 8.1.1; payload at most `TSO_MAX_KB` KiB |
| USO | `FEAT_TSO` (optional) | `NETIF_F_GSO_UDP_L4` | As TSO for UDP; if `USO` reads 0 the PD segments UDP in software (OI-REG-31) |
| LRO | `FEAT_LRO` | `NETIF_F_LRO` (hardware GRO) | Section 8.1.3; per queue, off by default |
| VLAN_STRIP, VLAN_INSERT | always | `NETIF_F_HW_VLAN_CTAG_RX`, `_TX` | One 802.1Q tag; the VLAN id has to be in the VLAN allow list (EN-PKT-061) |
| RSS | `FEAT_RSS` | multiple RX queues, `NETIF_F_RXHASH` | Section 8.1.2 |
| SG | always | `NETIF_F_SG` | Multi-descriptor TX frames, multi-buffer RX frames |

- **EN-PKT-021** [MUST] The PD MUST advertise to the OS only offloads whose bit is set in both `L2_OFFLOAD_CAP` and `L2_OFFLOAD_EN` (after reading `L2_OFFLOAD_EN` back), and MUST fall back to software for everything else, including every offload whose tag (`FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO`) is not built. *Verify:* T at HDRV/DEV on builds with each tag off and on: the advertised feature set equals CAP AND EN; no descriptor requests a disabled offload (queue never stops with `ERR_CODE` 5); VT-HDRV-PKT-0082, VT-HDRV-PKT-0083.

#### 8.1.1 TSO (`FEAT_TSO`)

For a TCP frame larger than the MTU the PD posts one frame: descriptors `SOP` ... `EOP` with `TSO` set, `MSS` and `L3_OFF` in the `SOP` descriptor and `CSUM` set as for a normal frame of that family (HIF 12: mode 2 for IPv4, mode 3 for IPv6). The frame holds one set of headers (Ethernet with at most one VLAN tag when `VLAN_INS` is not used, IP, TCP) followed by payload up to `TSO_MAX_KB` KiB. The device cuts the payload into segments of `MSS` bytes (the last can be shorter).

- **EN-PKT-022** [MUST] [FEAT_TSO] With TSO the device MUST produce segments whose headers are derived from the template header: IPv4 total length and header checksum per segment with the identification incremented from the template value (IPv4); IPv6 payload length per segment; TCP sequence number advanced by the payload sent so far, TCP checksum per segment; `FIN` and `PSH` only on the last segment, `CWR` only on the first; all other header fields copied; and MUST apply the egress filter and the rate cap to every segment. A frame the device cannot segment (IPv6 with more than two extension headers, IP options it cannot parse, a TCP header longer than the template, `MSS` of 0) MUST stop the queue with `ERR_CODE` 1, and no segment of it is sent. *Ref:* MAC 11 Section 12.8; REG EN-REG-148; HIF EN-HIF-305. *Verify:* T at HDRV/DEV with a software segmentation reference: every MSS, header-option and VLAN combination yields byte-identical segments (checksums verified); each unsegmentable case stops the queue with `ERR_CODE` 1; VT-HDRV-PKT-0083.
- **EN-PKT-046** [MUST] [FEAT_TSO] The PD MUST request TSO only for a TCP frame whose headers fit the first `SOP` descriptor's buffer or are otherwise parseable by the device (MAC 11 Section 12.8), whose payload is at most `L2_OFFLOAD_CAP.TSO_MAX_KB` KiB, whose `MSS` is at least 1 and not greater than `L2_MTU.MTU` minus the IP and TCP header lengths, and MUST set `MAX_TX_SG` limits as in EN-PKT-040 (64 descriptors with `FEAT_TSO`); anything else MUST be segmented in software by the PD or the OS. *Verify:* I of driver source and T at HDRV: oversize payloads, `MSS` extremes and over-long descriptor chains are segmented in software and never reach the device as TSO; VT-HDRV-PKT-0046.

#### 8.1.2 RSS (`FEAT_RSS`)

With RSS enabled the device computes a Toeplitz hash over the IPv4 or IPv6 source and destination addresses and the TCP or UDP ports (other frames: addresses only, hash 0 for non-IP) with the 40-byte `L2_RSS_KEY` (MAC 11 Section 12.8), reports it in the RX completion `RSS_HASH`, and selects the RX queue as `L2_RSS_IND[hash mod 128]` taken modulo `NUM_RXQ` for frames whose rule action is 0xFF or that follow the default steering (EN-REG-149). A rule that names a queue explicitly overrides RSS.

- **EN-PKT-047** [MUST] [FEAT_RSS] With RSS the PD MUST write a key of 40 random bytes (not a fixed or all-zero key) to `L2_RSS_KEY` and an indirection table to `L2_RSS_IND` whose 128 entries each name an existing, RUNNING RX queue, MUST set both before it sets `L2_OFFLOAD_EN.RSS` and `L2_CTRL.RX_EN`, and MUST update the table (not the queues) when the OS changes the queue weights, quiescing no more than the table write needs. *Ref:* REG EN-REG-149; OI-PKT-04. *Verify:* T at HDRV/DEV: flows spread over the configured queues; `RSS_HASH` equals a software Toeplitz of the same flow; an entry naming a non-existing queue is never written by the conformance PD; VT-HDRV-PKT-0083.

#### 8.1.3 LRO (`FEAT_LRO`)

LRO is off at run time by default (EN-ARCH-031): `L2_RXQ_CTRL.LRO_EN` resets to 0 and works only when `L2_OFFLOAD_EN.LRO` = 1. With LRO the device can merge in-order TCP segments of one flow into one RX frame (several buffers, `NBUF` > 1) with `LRO_SEGS` = the number of merged segments (EN-REG-150).

- **EN-PKT-048** [MUST] [FEAT_LRO] The PD MUST enable LRO on a queue only when the OS has asked for receive coalescing (hardware GRO or LRO) and the interface is not used for forwarding or bridging (a coalesced frame cannot be forwarded), MUST disable it again (disable the queue first) when forwarding or bridging is enabled, and MUST treat a coalesced frame as `LRO_SEGS` TCP segments of `MSS` = (`LEN` minus headers) / `LRO_SEGS` for the OS's accounting. *Ref:* REG EN-REG-150; MAC EN-MAC-301. *Verify:* T at HDRV/DEV and IOP (TOPO-10): with LRO on, in-order flows coalesce and sequence gaps, checksum failures and flag changes do not; under bridging the driver has LRO off; VT-HDRV-PKT-0083, VT-IOP-PKT-0092.

### 8.2 Receive filters from the OS

| OS request | PD action |
|---|---|
| Unicast address list (extra MACs, for example macvlan) | `L2_ADMIN` request through the DO (TX source-MAC list entry and a classifier rule); granted per the DO's policy (EN-PKT-004). Not available in SHARED_MAC mode (one MAC) |
| Multicast list | Driver class: compute the 256-bit hash into `L2_MC_HASH`; all-multicast: `L2_CTRL.ALLMULTI` = 1 |
| Broadcast | `BCAST_POLICY` is an `L2_ADMIN` parameter (default BOTH); the PD cannot switch it off itself |
| Promiscuous | `L2_ADMIN` request through the DO (PROMISC); granted per the DO's policy; never shows device-stack frames (SEC EN-SEC-218); reflected in `L2_STATUS.PROMISC` |
| VLAN add or remove | `L2_ADMIN` request: VLAN allow list |

Multicast hash: the bin is the 8 most significant bits of the Ethernet CRC-32 of the 6-byte destination address (MAC 11 Section 12.4; confirmation OI-PKT-08); bit `bin` of the 256-bit filter is bit (`bin` mod 32) of word (`bin` / 32) of `L2_MC_HASH`.

- **EN-PKT-049** [MUST] The PD MUST maintain `L2_MC_HASH` as the union of the bins of the OS's multicast groups, MUST set `L2_CTRL.ALLMULTI` instead when the OS asks for all-multicast or has more groups than it can hash, and MUST accept that a hash filter passes unrequested groups (the OS filters them). *Ref:* REG `L2_MC_HASH`; MAC 11 Section 12.4. *Verify:* T at HDRV/DEV: join and leave groups: frames of joined groups arrive, frames of a group with a different bin do not; ALLMULTI delivers all; VT-HDRV-PKT-0086.
- **EN-PKT-061** [MUST] The PD MUST use VLAN offloads only for VLAN ids that the DO has placed in the VLAN allow list, MUST NOT insert a tag when `VLAN_INSERT` is not enabled (the OS supplies the tag in the frame), and MUST handle a stripped tag (`vlan_stripped` = 1, `VLAN_TCI`) only when `VLAN_STRIP` is enabled. *Verify:* T at HDRV/SEC: tagged frames with allowed and disallowed ids in each offload setting; disallowed ids are dropped by the device (`PERMISSION` completion on TX); VT-HDRV-PKT-0082.
- **EN-PKT-062** [MUST] The PD MUST obtain every change that widens the exposure of the host path (PROMISC, ALLOW_* flags, `SPOOF_ENABLE` bits, rules, list entries, `MAC_HOST`) through the DO and MUST treat a refusal (`PERMISSION`, `L2_RULE_CONFLICT`, `L2_MAC_INVALID`, `NOT_SUPPORTED`) as final for that request: the OS request fails and no retry loop is made. *Ref:* SEC EN-SEC-217, EN-SEC-218; REG EN-REG-137. *Verify:* T at HDRV (SEC): each refused request fails the OS operation once and leaves the device configuration unchanged; VT-SEC-PKT-0089.

### 8.3 Link, MTU and configuration changes

- **Link.** `L2_STATUS.LINK_UP` mirrors link 0; `LINK_INFO[n]` and `LINK_SPEED[n]` give each link's state and speed (REG 40 Section 3.1, link records). `L2_INT_MISC.LINK_CHANGE` signals a change on any link. The PD reports carrier to the OS and never controls the link; link enable, reset, speed, EEE/FEC and the external PHY (identifier, MDIO) belong to the DO and MGT through the link commands (REG 40 Section 10.9).
- **Links and queues.** The host-path queues are shared by every link (EN-REG-163); for `N_LINKS` > 1 the frame's link is identified by the `link_id` in the descriptors or completions of IF-25 (OI-PKT-02(i)); a netdev driver exposes one OS interface per link or one per LIF as its OS model requires.
- **MTU.** The PD asks the DO for `L2_ADMIN_SET` MTU, which the device accepts only with every queue disabled (`L2_RING_BUSY`). The PD stops its queues, waits for the stop, has the DO change the MTU, re-sizes RX buffers if needed (teardown and setup), and restarts. The host-path MTU is independent of the device stack's `link.mtu` and cannot exceed the MAC maximum frame of the build (1518/1522 B, 9018/9022 B with `FEAT_JUMBO`).
- **`CFG_CHANGED`.** The PD re-reads `L2_MAC_LO/HI`, `L2_MTU`, `L2_STATUS`, `L2_EPH_SHARED` and `L2_OFFLOAD_CAP/EN`, applies the differences to the OS and, when `L2_STATUS.MODE` or an interface-down/up changed the shared-address settings, restarts as in Section 10.2.

- **EN-PKT-050** [MUST] The PD MUST take carrier only from `L2_STATUS.LINK_UP` / `LINK_INFO[n].LINK_UP` and `L2_INT_MISC.LINK_CHANGE`, MUST start the OS transmit queues only while the link is up and a TX queue is RUNNING, and MUST neither write link registers nor call `LINK_SET`, `PHY_MDIO` or `PHY_CTRL` itself (the DO does, EN-PKT-064). *Verify:* T at HDRV: cable pull and restore: carrier follows within one interrupt, no register write by the PD outside the driver class (bus monitor); VT-HDRV-PKT-0084.
- **EN-PKT-023** [MUST] The PD MUST stop transmission and reception (`TX_EN` = `RX_EN` = 0 and every queue `ENABLE` = 0) before an MTU change and MUST NOT post RX buffers smaller than the new `L2_MTU.MAX_FRAME` unless the OS accepts multi-buffer frames. *Verify:* T at HDRV: change the MTU with traffic running: no frame is lost silently, no frame larger than the new maximum is sent, the new buffers are in use after restart; VT-HDRV-PKT-0023.
- **EN-PKT-051** [MUST] On `L2_STATUS.CFG_CHANGED` / `L2_INT_MISC.CFG_CHANGED` the PD MUST clear the cause only after re-reading the registers of Section 8.3 and MUST restart the interface (Section 10.2) when `MODE`, `L2_MAC_LO/HI`, `L2_MTU`, `L2_EPH_SHARED` or the offload capability changed while it is up. *Verify:* T at HDRV/DEV: each change from the DO re-applies to the OS before the next frame; VT-HDRV-PKT-0084.
- **EN-PKT-063** [MUST] A driver MUST work with `CAP_LINK.N_LINKS` from 1 to 4 and with link type 0 (Ethernet) and 1 (IEEE 802.11) through the link registers of REG 40 only, and MUST NOT read any register or structure that exists for one link type only. *Ref:* REG EN-REG-152. *Verify:* T at HDRV with a stub second link: the driver attaches and reports carrier per link without type-specific access; VT-HDRV-PKT-0084.
- **EN-PKT-064** [MUST] The DO MUST perform every PHY operation (reset, restart auto-negotiation, loopback, MDIO read or write) through `LINK_SET`, `PHY_MDIO` and `PHY_CTRL` and MUST NOT give them to the PD. *Ref:* REG EN-REG-160; MGT 42 link commands. *Verify:* I of the DO/PD interface (Section 3.3: no PHY operation) and T at HDRV: the PD cannot reach the commands; VT-HDRV-PKT-0084.

---

## 9. Counters (MGT 42 counter group 20, L2)

The device keeps these counters per queue (MGT 42 Section 5.2 group 20). The counter id is (index in this table) + 16 x (queue number), where the queue number is q for TX queue q and 16 + q for RX queue q (q = 0 .. 15), so ids run 0 .. 511.

| Index | TX queue counter | RX queue counter |
|---|---|---|
| 0 | `tx_frames` | `rx_frames` |
| 1 | `tx_bytes` | `rx_bytes` |
| 2 | `tx_tso_frames` (input frames) | `rx_coalesced_frames` |
| 3 | `tx_tso_segments` (output) | `rx_csum_good` |
| 4 | `tx_csum_offloaded` | `rx_csum_bad` |
| 5 | `tx_egress_filter_drop` | `rx_no_buffer` |
| 6 | `tx_rate_cap_drop` | `rx_too_long` |
| 7 | `tx_desc_error` | `rx_desc_error` |
| 8 | `tx_dma_error` | `rx_dma_error` |
| 9 | `doorbells` | `doorbells` |
| 10 | `doorbell_invalid` | `doorbell_invalid` |
| 11 | `interrupts` | `interrupts` |
| 12 | `ring_errors` | `ring_errors` |
| 13 | `ring_resets` | `ring_resets` |
| 14 | `completion_stalls` | `completion_stalls` |
| 15 | reserved (0) | reserved (0) |

Path-level counters (traffic split, steering drops, slow-path drops, reservation and steering-table events) are MGT 42 group 17 PATH; the drop reasons split per path are groups 18 DROP_STACK and 19 DROP_L2, whose host-path reasons are `DROP_CNT` rows 52 `PKT_RX_DROP`, 53 `PKT_TX_SPOOF`, 54 `PKT_TX_BAD` and 55 `PBM_PLT` (REG 40 Table 4.7; EN-MGT-021). The PD keeps its own OS-side statistics and does not write any device counter.

- **EN-PKT-024** [MUST] Every host-path frame or descriptor that the device discards MUST be counted in exactly one counter of this table or in exactly one `DROP_CNT` row of group DROP_L2, and the counters MUST survive queue resets and R1/R2 (cleared only as MGT 42 Section 5 states). *Verify:* T at DEV/HDRV: inject each discard cause (no buffer, filter drop, malformed descriptor, DMA error) and check that exactly one counter increments by one and that the sum of counters equals frames offered minus frames delivered; VT-HDRV-PKT-0024.
- **EN-PKT-060** [MUST] The PD MUST obtain counters only through the DO (MGT 42 counter reads) and MUST NOT depend on counters for correctness; `completion_stalls` (the device found no free completion slot) and `doorbell_invalid` MUST read 0 in a conformant run. *Verify:* T at HDRV: a full conformance run ends with both counters 0; VT-HDRV-PKT-0024.

---

## 10. Reset, errors and firmware update

### 10.1 Events and required behaviour

Table 10.1 - Events and required behaviour

| Event | Device (REG EN-REG-139) | DO | PD |
|---|---|---|---|
| Queue error (`QUEUE_ERROR`, `ERR_CODE`) | Stops that queue within 100 us, other queues and the socket path unaffected; audit entry and IF-19 event | Logs | Section 10.2 |
| R1 (link) | Queues keep their setup; frames in flight can be lost (TX completes `ABORTED`) | Notifies LINK | Carrier off and on; queues untouched |
| `NET_DOWN` (interface down) | Host port reservations cleared (EN-REG-165); the shared-address configuration of the device stack is dropped | Re-applies the L2 configuration and the port reservations at the next `NET_UP` | The PD re-reserves its bound ports (EN-PKT-072) before the OS can use them; queues untouched |
| R2 / FLR / `DEV_CTRL.ENABLE` 1 to 0 | Stops all queues, clears queue setup, reservations, classifier and filter to the safe default unless saved configuration reloads (`L2_ADMIN_SAVE`) | QUIESCE(R2) before it triggers the reset when it can; re-applies L2 configuration after RESET_DONE; RESUME | On QUIESCE: stop OS queues, disable polling, stop queues, acknowledge; after RESUME: Section 4.1 steps 4 to 9 |
| R3 / FW activation / ownership transfer | As R2, plus device firmware restart; capabilities can change; an ownership transfer also wipes (SEC) | QUIESCE(R3, reason) first; after READY and RUN re-applies configuration; RESUME | As R2 and re-read every capability register |
| FAULT / fatal | Queues stopped | FATAL; recovery per MGT 42 Section 8 | Detach from the OS (carrier off); free nothing the device can still own until the DO reports the reset done |
| Host bus loss (surprise removal) | Stops DMA (EN-REG-139) | FATAL | Unwind without device access |

### 10.2 Queue error recovery

1. Read `L2_INT_MISC` and each `L2_xXQ_STATUS`; record `ERR_CODE` (Table 4.12) and clear `L2_xXQ_STATUS.ERROR`.
2. Stop the OS transmit queues for a TX error; consume the completions that are valid by phase (the device wrote them before the stop).
3. Set `L2_xXQ_CTRL.ENABLE` = 0 on the queue (it returns to CONFIGURED), reclaim every device-owned descriptor without completion (TX buffers freed, RX buffers unposted), zero the completion ring.
4. Fix the cause: codes 1, 4, 5, 6 are driver faults (log and fix posting); code 9 needs `L2_RING_TEARDOWN` and `L2_RING_SETUP` with corrected regions through the DO; codes 3, 8, 10 are driver faults of the doorbell and head accounting (reset the shadow indexes); code 2 is a DMA error (check IOMMU log); code 7 is a state bug.
5. Re-post RX buffers, set `ENABLE` = 1, restart the OS queues.
6. After 3 errors on the same queue in 60 s, or any error of code 2 that repeats, ask the DO for a full L2 restart (EN-PKT-002, Section 4.2 then 4.1); if that fails the PD goes to DETACHED and the OS interface reports carrier off.

- **EN-PKT-052** [MUST] The PD MUST recover a stopped queue as in Section 10.2, MUST NOT write a doorbell for it before step 5, and MUST bound the retries as stated. *Verify:* T at HDRV (FI): inject each `ERR_CODE` in turn: the queue recovers or the PD detaches within the bound; other queues and the socket path keep running; VT-HDRV-PKT-0052.
- **EN-PKT-025** [MUST] The DO MUST deliver QUIESCE to the PD and wait for its acknowledgement (bounded by 100 ms) before a host-initiated R2 or R3 or a firmware activation, except when the reset is triggered by the device or by a watchdog; the PD MUST stop all L2 register and doorbell access between QUIESCE and RESUME. *Verify:* T at HDRV: reset with traffic; no L2 access from the PD between QUIESCE and RESUME (bus monitor); VT-HDRV-PKT-0025.
- **EN-PKT-026** [MUST] After any R2 or R3 the PD MUST assume that every queue setup, offload enable, moderation setting, multicast filter and host port reservation is lost and MUST NOT touch a host buffer it posted before the reset until the DO reports RESET_DONE (no device DMA after that point, MGT EN-MGT-029). *Verify:* T at HDRV (IOMMU on): R2 and R3 during traffic; the IOMMU log is empty and no stale buffer is read or freed early; VT-HDRV-PKT-0026.
- **EN-PKT-055** [MUST] After RESUME the PD MUST redo Section 4.1 from step 4 (capabilities can have changed) and MUST re-read `L2_STATUS.MODE`, `L2_EPH_SHARED` and the shared-address settings before re-enabling any queue. *Verify:* T at HDRV/DEV: an R3 with a changed capability (stub build) and a mode change while quiesced: the PD adapts without an unload; VT-HDRV-PKT-0026.
- **EN-PKT-057** [MUST] The PD MUST acknowledge QUIESCE only after the OS transmit queues are stopped and polling is disabled, and MUST NOT defer the acknowledgement beyond 50 ms. *Verify:* T at HDRV: delayed-OS stub: the acknowledgement arrives within 50 ms; VT-HDRV-PKT-0025.
- **EN-PKT-058** [MUST] On FATAL or host bus loss the PD MUST report carrier off, stop all register and doorbell access, and free the rings and buffers only after the DO reports the reset done or the device removed. *Verify:* T at HDRV (FI): surprise removal and FATAL during traffic: no hang, no IOMMU fault from a freed buffer; VT-HDRV-PKT-0058.
- **EN-PKT-027** [MUST] Firmware update is owned by the DO (MGT 42 Section 10); images are signed, not encrypted (SEC 31 Section 10), and the PD has no role in the update except quiesce and resume around activation and the TRIAL confirm window (the DO confirms only after its own and the PD's post-activation checks pass, MGT `fw.confirm_timeout` being the rollback deadline). *Verify:* I of the PD (no firmware command) and T at HDRV: an update with traffic running quiesces and resumes the PD; VT-HDRV-PKT-0027.

---

## 11. Interrupt vector partitioning

### 11.1 PCIe

`CAP1.MAX_VECTORS` = `N_HQ` + 2 + `NUM_RXQ` + `NUM_TXQ` (HIF 12; at most 64): one vector per host queue plus the DO's. Each queue's vector is chosen at `L2_RING_SETUP` (0xFF = none).

| Mode (`INT_MODE`) | Socket path | L2 path |
|---|---|---|
| MSI-X, enough vectors | Vector 0: `INT_MODE.MISC_VECTOR` and the admin CQ; vectors 1 .. k: I/O CQs | One vector per queue (or per TX/RX pair) from the granted set, `L2_xXQ_VECTOR` |
| MSI-X, too few vectors | As above | Queues share the granted vectors; the PD demultiplexes with `L2_INT_TXQ` / `L2_INT_RXQ` |
| MSI or INTx | Single vector; the DO's handler reads `INT_STATUS` | `INT_STATUS.L2` = 1: the DO's handler calls the PD's handler, which reads the `L2_INT_*` registers |

- **EN-PKT-028** [MUST] The DO MUST allocate all vectors (`CAP1.MAX_VECTORS`), keep vector 0 for its own use, and grant the PD a disjoint subset; the PD MUST pass only granted vectors in `L2_RING_SETUP` and MUST NOT share a vector with an I/O CQ. *Verify:* T at HDRV: the vector map under MSI-X with full, scarce and no vectors: no L2 vector overlaps an I/O CQ vector; VT-HDRV-PKT-0028.
- **EN-PKT-029** [MUST] In MSI and INTx modes and when the L2 queues share the DO's vector, the DO's interrupt handler MUST call the PD handler when `INT_STATUS.L2` = 1 and MUST NOT clear `L2_INT_*` itself. *Verify:* T at HDRV: forced INTx and MSI: every L2 cause reaches the PD handler, none is cleared by the DO; VT-HDRV-PKT-0029.
- **EN-PKT-059** [MUST] The PD MUST size the number of queues by the number of vectors it was granted (at most one queue per vector unless the DO granted fewer, in which case several queues share and the handler scans their causes), and MUST NOT create a queue it cannot signal when `L2_xXQ_VECTOR` = 0xFF and interrupts are not available. *Verify:* T at HDRV: grant 1, 2 and `NUM_RXQ` + `NUM_TXQ` vectors; every completion is observed; VT-HDRV-PKT-0028.

### 11.2 SPI / QSPI

One interrupt pin. The DO's handler reads `INT_STATUS` and dispatches CQ causes to the socket library and the L2 cause to the PD, which reads the `L2_INT_*` registers through the DO. Queues are LOCATION = DEV (1 TX + 1 RX with `FEAT_PKT_SPI`, EN-REG-012); descriptors, completions and frames move through the host-visible window, so every L2 access is a bus transaction that the DO serialises with socket traffic. The device is never bus master, and no address that the PD writes into a descriptor is a device address (EN-PKT-053).

- **EN-PKT-030** [MUST] On SPI/QSPI the DO MUST arbitrate the bus between the socket path and the PD so that neither waits more than one maximum-size window transfer (`CAP4`) behind the other; the PD MUST use DO accessors only (Section 3.3). *Verify:* T at HDRV/PERF on TOPO-9-SPI: concurrent socket and L2 loads: the wait bound holds (bus trace); VT-HDRV-PKT-0030.
- **EN-PKT-031** [SHOULD] On SPI/QSPI the PD SHOULD use polling with interrupt mitigation (`ITR` `USECS` >= 100) and SHOULD disable TSO, USO and LRO, which bring no benefit when every byte crosses the bus. *Verify:* I of driver defaults and T at PERF: the L2 path with the default configuration does not cut socket goodput below EN-VER-088(c); VT-HDRV-PKT-0031.
- **EN-PKT-053** [MUST] On SPI/QSPI the TX and RX buffer descriptors the PD writes MUST carry a buffer handle (a slot index) or an offset into a window registered by `L2_RING_SETUP` and MUST NOT carry or require a raw device memory address; the PD MUST obtain the offsets only from the `L2_RING_SETUP` results (RESULT0..RESULT2) and the DO's window accessors. This is the host-side requirement of SEC EN-SEC-224 and REG EN-REG-142; HIF 12 Section 11.2 still defines `ADDR` as a DMEM address on SPI, which stays an open issue for the Hardware Engineer until HIF 12 changes (OI-PKT-02(c), OI-REG-35). *Verify:* I of the HIF 12 descriptor semantics against this requirement and T at HDRV (SEC) on TOPO-9-SPI: a descriptor with an offset outside the registered window stops the queue (`ERR_CODE` 9); a scan of the window and descriptors finds no internal address; VT-HDRV-PKT-0053.
- **EN-PKT-054** [MUST] [FEAT_PKT_SPI] A PD for SPI/QSPI MUST work with one TX queue and one RX queue in location DEV, MUST NOT use location HOST (`QUEUE_ADDR_INVALID`), and MUST treat absence of `FEAT_PKT_SPI` as "no L2 path on this device" (DETACHED). *Verify:* T at HDRV on both transports: attach on SPI with and without `FEAT_PKT_SPI`; VT-HDRV-PKT-0099.

---

## 12. Dependencies on IF-25 and IF-31

IF-25 `l2pt` v0.2 (frame stream between the packet switch PSW and HIF, with per-frame metadata) and IF-31 (steering, identity and ownership programming from NET) are defined by IFC 01 v0.12 (OI-PKT-01 is closed: the L2 path is in v1, `FEAT_L2PT` is the tag, the pools are `PKT_RX` and `PKT_TX`). This document depends on the following behaviour of them and states nothing else about them.

| Item | PKT relies on |
|---|---|
| Per-frame metadata RX | queue selection (rule queue or RSS), checksum results, stripped VLAN tag, RSS hash, coalesced segment count, classifier entry index, `from_stack`, `link_id` (EN-PKT-041, OI-PKT-02(i)) |
| Per-frame metadata TX | offload requests, VLAN insert, `link_id`, queue identity |
| Back-pressure | HIF drops at queue-full or pool exhaustion and counts; it never stalls the device-stack path (EN-PKT-016) |
| Steering and ownership | NET publishes the ownership table and host reservations through IF-31 before the traffic that depends on them can exist (L3 20 EN-L3-629, EN-L3-630); the PD relies on `L2_PORT_RESERVE` completing only after the steering entry is active |
| Errors and counters | IF-18 counters of Section 9, IF-19 events for queue errors, filter drops, PROMISC changes |

---

## 13. Verification notes (for VER 50)

Method letters are those of VER 50 Section 13 (T test, I inspection); the test ids are the VT-HDRV-PKT, VT-DEV-PKT, VT-SEC-PKT, VT-CONF-PKT, VT-FI-PKT, VT-PERF-PKT and VT-IOP-PKT ids of VER Appendix A, which follow the requirement number (for example EN-PKT-010 = VT-HDRV-PKT-0010); the cross-cutting tests EN-VER-081 to EN-VER-092, EN-VER-099 and EN-VER-120 are mapped below.

| Area | Test idea | VER test |
|---|---|---|
| Coexistence | Socket TLS goodput and handshake rate while the host path floods RX and TX at line rate (SEC EN-SEC-220) | VT-PERF-PKT-0088, VT-FI-PKT-0091 |
| Queue protocol | Random doorbell sequences including backwards, over-size and completion-head moves; descriptor fuzzing; out-of-region buffers (EN-PKT-010, 013) | VT-BLK-PKT-0081, VT-HDRV-PKT-0010 |
| Interrupts | Clear-then-unmask race with zero lost completions over 10^9 frames (EN-PKT-017) | VT-HDRV-PKT-0081 |
| Offloads | Checksum and VLAN against a scoreboard; TSO segmentation against a software reference for every MSS and header combination; RSS hash and spread; LRO coalescing and its gating (EN-PKT-021, 022, 046 to 048) | VT-HDRV-PKT-0082, VT-HDRV-PKT-0083 |
| Steering | Unicast, multicast, broadcast and VLAN in SEPARATE, shared-IP and SHARED; device-stack frames never on the host path (EN-PKT-014) | VT-DEV-PKT-0086 |
| ARP/ND, DHCP | One responder per address in each address-master setting; no double reply; no cache poisoning (EN-PKT-033, 067, 068) | VT-CONF-PKT-0087, VT-CONF-PKT-0120 |
| Isolation, spoofing | No socket or TLS byte in an RX buffer; spoofed source MAC, IP and in-use 4-tuples dropped with `PERMISSION` (EN-PKT-005, 044) | VT-SEC-PKT-0089, VT-SEC-PKT-0090 |
| Shared address | Host and device binds on a shared address: port reservations, ephemeral-range disjointness, device-owned source ports never used by the host (EN-PKT-032, 034, 067 to 072) | VT-DEV-PKT-0086, VT-SEC-PKT-0090 |
| Reset and recovery | R2, R3, FLR, `NET_DOWN`, firmware activation, fatal and surprise removal during traffic: no DMA after RESET_DONE, safe-default classifier, reservations re-established (EN-PKT-025, 026, 052, 055, 072) | VT-HDRV-PKT-0025, VT-HDRV-PKT-0026 |
| Bridging and forwarding | Linux bridge or IP forwarding: no spoof of stack identities, LRO off | VT-IOP-PKT-0092 |
| Mode gating | SHARED refused with the tag off; with the tag on, unmatched unicast DROP, sticky lock (EN-PKT-069) | VT-HDRV-PKT-0120, VT-CONF-PKT-0120 |
| SPI/QSPI | `FEAT_PKT_SPI` gating, window handles, bus arbitration (EN-PKT-030, 053, 054) | VT-HDRV-PKT-0099 |
| Driver suite | Open/close, unicast, multicast, broadcast, MTU, VLAN, checksum, wrap, link, against DEMU and silicon | VT-HDRV-PKT-0084 |

---

## 14. Open issues

| ID | Issue | Proposed resolution | Owner |
|---|---|---|---|
| OI-PKT-01 | Closed (ARCH v0.11/v0.12 and IFC v0.12: L2 path in v1, `FEAT_L2PT`, IF-25 v0.2, block PSW, pools `PKT_RX`/`PKT_TX`). | - | - |
| OI-PKT-02 | HIF 12 v0.4 Section 11 rebased; remaining gaps, for the Hardware Engineer: (a) the TX descriptor has `L3_OFF` only: no L4 offset or TSO header length, so the device has to parse the headers (stated in Section 8.1; confirm the parse limits: IPv6 with at most two extension headers); (b) only the `EOP` descriptor of a frame is named by the TX completion (confirm); (c) TX/RX `ADDR` is a DMEM address on SPI/QSPI, conflicting with SEC EN-SEC-224 (EN-PKT-053; host-relative window offset or slot index required; OI-REG-35); (d) no per-frame RX error status for "buffer too small" or "too long" (REG `ERR_CODE` 6 stops the queue instead); (e) no ring-level way to deliver FCS-error frames (the MAC drops them); (f) the RX `TIMESTAMP` is a device clock, not PTP time (PTP is out of v1); (g) behaviour when the host has not released completions (the device stalls and counts `completion_stalls`: proposed); initial phase and wrap rule of Section 5.1 (confirm); (h) the doorbell and `HEAD` registers are 16-bit free-running counters with the ring size a power of two (confirm no ring size above 4096 on any build); (i) a `link_id` field is needed in the TX descriptor and the RX completion for `N_LINKS` > 1 (EN-REG-163, IF-25). | REG 40 v0.6 adopted HIF's completion rings, doorbells 0x1300/0x1304, 16 queues, RX buffer >= 2048 B and the window-offset results of `L2_RING_SETUP`; HW to answer (a)-(i) in 12. | Hardware Engineer |
| OI-PKT-03 | Completion rule. | Proposal for HW to take: the completion ring with phase bit is authoritative (Section 5.1, EN-PKT-066); `L2_xXQ_CPL` and `HEAD` are informative; the first device pass writes phase 1 into a zeroed ring and the phase inverts on each wrap; completion-head doorbells release slots. REG 40 already carries this; close when HIF 12 states it. | Hardware Engineer |
| OI-PKT-04 | RSS. | Proposal: Toeplitz over {src, dst, ports} for TCP/UDP over IPv4/IPv6, addresses only for other IP frames, 40-byte key and 128-entry indirection table in the `L2_RSS_*` registers (REG 40, EN-REG-149), hash returned in the completion, a rule with an explicit queue overrides RSS, the driver writes a random key (EN-PKT-047); symmetric hashing and per-protocol field selection are not offered in v1. HW to confirm the field list and fragment behaviour (fragments: addresses only). | Hardware Engineer |
| OI-PKT-05 | Closed (SEC EN-SEC-232): egress-filter drops complete with the single status class `PERMISSION`, counted, with no rule detail (EN-PKT-044). | - | - |
| OI-PKT-06 | Closed (Project Lead ruling 2026-12-04): no reference driver; this document is the complete contract a netdev driver is written from. The gap audit is recorded in the change log; Linux mappings are informative. | - | - |
| OI-PKT-07 | SPI/QSPI throughput expectation. | Proposal: no throughput number is normative in v1; the informative expectation is that with one 1 TX + 1 RX queue pair the L2 path reaches at least half of the usable bus rate after socket-path reservations (about 40 Mb/s of the bus at QSPI 50 MHz is the working figure); the normative requirement is fairness (EN-PKT-030, EN-VER-088). HW to confirm with HIF 12 window timing and to name the usable rate per transport. | Hardware Engineer |
| OI-PKT-08 | Multicast hash definition: PKT states the 8 most significant bits of CRC-32 of the destination address; MAC 11 Section 12.4 says CRC-32(DA) without naming the bits or the bit order. | MAC to state the bin and bit order; PKT 44 follows. | Hardware Engineer |
| OI-PKT-09 | The default of `SHARED_ADDR_MASTER` is HOST (L3 20 EN-L3-613) while ARCH 5.6 named the equivalent `ARP_OWNER` with default device stack (REG OI-REG-37). Device events that a DEVICE-master PD needs (address, prefix, routers, DNS) are the REG events `ADDR_CHANGE`, `DHCP_LEASE` and `DNS_SERVERS_CHANGED`; their payload fields are in REG 40 Section 12.3 and MGT 42, and the DO converts them to the notification of Section 3.3. | Architect to rename and confirm the default; no PKT change expected. | Systems Architect |
| OI-PKT-10 | Stock host OS ephemeral range (Linux 32768-60999, many stacks 49152-65535) overlaps the device default `tcp.ephemeral_low/high` = 49152/65535. The DO resolves it: it can move the device range (MGT keys 0x0605/0x0606, class N, link down) or set the OS range (EN-PKT-032). Informative default: host range 32768-49151, device range unchanged. | Project Lead to confirm that PKT requires the OS-side change by default. | Project Lead |
