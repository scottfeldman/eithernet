# 44 - Packet Driver Contract (PKT)

| Module | PKT | Version | 0.1 | Status | Draft | Owner | Host Software Interface Engineer | Depends on | ARCH, IFC, REG, API, MGT, SEC, HIF, MAC |
|---|---|---|---|---|---|---|---|---|---|

Change log: v0.1 (2026-12-04) first issue. Scope change by Scott (via Project Lead, 2026-12-04 19:29 PT): v1 adds an
L2 packet interface so that a host OS stack (for example a Linux netdev) can use the device as a NIC concurrently
with the socket API. Aligned with ARCH 00 v0.9, IFC 01 v0.9, REG 40 v0.4, API 41, MGT 42, SEC 31 v0.2.1 Section 13.2
and TLS 30 v0.2.1. ARCH and IFC still mark the path out of v1 (`FEAT_L2PT` reserved, IF-25 reserved): OI-PKT-01.

---

## 1. Scope

This document is the contract between the device and a **packet driver**: host software that moves Ethernet frames
between a host OS network stack and the device's L2 rings, alongside the socket library of API 41 on the same device.
It defines ring and descriptor semantics, completion and interrupt handling, offload negotiation, link and MTU
changes, reset interaction, and how the packet driver and the socket library share one device. It references, and does
not repeat:

| Topic | Owner document |
|---|---|
| L2 registers, `L2_ADMIN` opcodes, classifier and egress-filter encoding, privilege split | REG 40 Section 4.6, Sections 9.3 and 10.8 |
| Descriptor and completion bit layouts, DMA engine, SPI window layout | HIF 12 v0.4 Section 11 (Hardware Engineer); alignment items OI-PKT-02 |
| Security requirements of the host path (isolation, DMA, anti-spoofing, fair share) | SEC 31 Section 13.2 (EN-SEC-210 to 229) |
| Path configuration keys, counters, audit, reset levels, firmware update | MGT 42 Sections 4.10, 5, 6, 8, 10 |
| Socket library, transport abstraction (`EnTransport`), privileged path | API 41 Sections 3 and 9 |
| MAC <-> HIF frame stream | IF-25 (Systems Architect, to be defined, Section 12) |

Out of scope: the OS-side API of the packet driver (for example Linux `net_device_ops`), which is informative only.
No code: IDL, tables and pseudocode only (PROJECT.md).

---

## 2. Terms

| Term | Meaning |
|---|---|
| Device owner (DO) | The one host software instance that binds the device function (PCIe function or SPI/QSPI device), maps REGWIN, runs the bootstrap mailbox and admin SQ, and implements `EnTransport` (API 41 Section 3). The socket library and management run on it. |
| Packet driver (PD) | The host software that attaches to a DO and drives the L2 rings for a host OS stack. |
| Host path / device stack | As SEC 31 Section 13.2: the L2 rings, versus NET + XPT + TLS + SCE. |
| `MAC_dev`, `MAC_host` | Device-stack MAC (`link.mac`) and host-path MAC (`L2_ADMIN` parameter MAC_HOST). |
| Ring n | TX ring n or RX ring n, n = 0 .. `L2_RING_CAP.NUM_TX/NUM_RX` - 1 (at most 4 each). |
| Entry | One descriptor slot of a ring. A frame occupies one entry, or several with `SG`. |
| Producer / consumer | TX: host produces (tail via `L2_TX_DB`), device consumes (`L2_TXR_HEAD`). RX: host produces empty buffers (tail via `L2_RX_DB`), device consumes them by filling (`L2_RXR_HEAD`). |

---

## 3. Device ownership and coexistence

### 3.1 Ownership model

One device has exactly one DO and at most one PD. The DO owns every shared resource; the PD is a client that gets a
grant from the DO. Informative mapping: on Linux the DO is the PCI or SPI driver that binds the device and exposes an
auxiliary device for the netdev; on an embedded host without an OS stack there is no PD and the L2 path stays disabled.

Table 3.1 - Ownership of shared device resources

| Resource | Owner | PD access |
|---|---|---|
| Lifecycle: probe, `DEV_CTRL.ENABLE`, bootstrap, admin queues, `INT_MODE` | DO | None; PD waits for the DO's "L2 ready" notification |
| Resets R1/R2/R3, FLR, host watchdog, fatal recovery | DO | Requests only (Section 10) |
| Firmware update, activation, confirm (MGT 42 Section 10) | DO | None; receives quiesce/resume notifications |
| `L2_ADMIN` opcodes (path enable, `MAC_host`, MTU, PROMISC, rules, lists, ring setup, limits) | DO (privileged) | Requests through the DO; the DO applies its policy |
| Driver-class L2 registers (REG 40 Table 4.8) | PD | Direct register access |
| L2 doorbells 0x1200-0x123F | PD | Direct |
| MSI-X vectors | DO allocates, grants a subset | Programs `L2_ITR[n].VECTOR` with granted vectors only |
| Management, telemetry, log, audit, configuration | DO | Read-only queries through the DO (counter group L2, PATH, DROP_L2) |
| SPI/QSPI bus | DO (serialises every bus transaction) | Through DO transport accessors only |

- **EN-PKT-001** [MUST] A host MUST have exactly one DO per device; a PD MUST NOT write any register outside the driver-class set of REG 40 Table 4.8 and the L2 doorbells, MUST NOT submit commands on the mailbox or any SQ itself, and MUST obtain every `L2_ADMIN` operation through the DO. *Ref:* SEC EN-SEC-217; REG EN-REG-137.
- **EN-PKT-002** [MUST] The DO MUST be the only issuer of resets, `DEV_CTRL` writes, `INT_MODE` writes and firmware-update commands; a PD that needs a reset (for example after a ring error it cannot clear) MUST ask the DO, which decides the level (Section 10).
- **EN-PKT-003** [MUST] The DO MUST expose to the PD, as a minimum, these services (informative IDL in Section 3.3): read the L2 capability set; request `L2_ADMIN` operations; set up and tear down rings; allocate interrupt vectors; register for notifications (L2 ready, quiesce, resume, link change, configuration change, fatal); and, on SPI/QSPI, perform register, window and doorbell accesses on its behalf.
- **EN-PKT-004** [SHOULD] The DO SHOULD apply an explicit policy to PD requests that widen exposure (PROMISC, ALLOW_* flags, rules that steer additional addresses to the host path) and SHOULD log refused requests; the device enforces the security floor regardless (SEC EN-SEC-211, 214, 218).

### 3.2 Address and port partitioning

SEC EN-SEC-211 and EN-SEC-217 fix the partition: `MAC_host` differs from `MAC_dev`, every frame for a device-stack
identity or flow goes to the device stack only, and the host path never transmits as the device stack unless an ALLOW
flag is set. Consequences for the host OS:

| Item | Rule |
|---|---|
| MAC | The OS uses `MAC_host` (`L2_MAC_LO/HI`). A second unicast MAC (for example macvlan) needs an `L2_ADMIN` rule TYPE 1 and an entry in the TX source-MAC list. Shared-MAC operation is not supported in v1 (MGT 42 Section 4.10). |
| IP addresses | The OS MUST use IP addresses distinct from every device-stack address (static, DHCP and link-local). Frames to a device-stack address never reach the host path. |
| Ports | No port split is needed: the two stacks never share an IP address. |
| ARP / ND | The device answers ARP/ND for its own addresses only and does not replicate those frames to the host path; the OS stack answers for its own addresses through the host path. |
| DHCP | The OS runs its own DHCP client with `MAC_host` as client hardware address; the device's DHCP transactions are steered to the device stack only. |
| Host to device stack | By wire only (the frame leaves and comes back through the network) or through the socket API; no internal hairpin unless `ALLOW_HOST_TO_DEV` (SEC EN-SEC-219). |

- **EN-PKT-005** [MUST] The PD MUST transmit only with a source MAC in the TX source-MAC list (default `MAC_host`) and with source IP addresses that the OS owns; frames that violate the egress filter are dropped by the device and counted in DROP_L2 (REG 40 Section 4.6.2), and the PD MUST NOT rely on such frames being sent.
- **EN-PKT-006** [MUST] The PD MUST report `MAC_host` to the OS as the interface's permanent address, and an OS request to change the address MUST become an L2_ADMIN_SET MAC_HOST request through the DO (accepted only if the new value is unicast, non-zero and differs from `MAC_dev`).

### 3.3 DO services to the PD (informative IDL)

```
interface en_l2_host version 0.1 {
  op caps(out L2Caps c) -> EnErr;                          // CAP_FEAT, L2_OFFLOAD_CAP, L2_RING_CAP, L2_MTU, MAC_host
  op admin(in u16 opcode, in L2AdminArgs a, out L2AdminResult r) -> EnErr;   // 0x90-0x98 via the DO's admin SQ
  op ring_setup(in u8 ring, in u8 dir, in u8 entries_log2, in Location loc, in u16 buf_size,
                in seq<Region, 8> regions, out u32 dev_ring_off, out u32 dev_buf_off) -> EnErr;
  op ring_teardown(in u8 ring, in u8 dir) -> EnErr;
  op vectors(in u8 wanted, out seq<u8, 8> granted) -> EnErr;              // MSI-X vector numbers or empty
  op reg_read(in u32 off, out u32 v) -> EnErr;  op reg_write(in u32 off, in u32 v) -> EnErr;  // SPI/QSPI only
  op win_read(in u32 off, in MutBytes b) -> EnErr; op win_write(in u32 off, in Bytes b) -> EnErr;   // SPI/QSPI only
  event notify(L2Notice n);   // L2_READY, QUIESCE(level, reason), RESUME, LINK(up, speed), CFG_CHANGED, FATAL
}
```

---

## 4. Discovery and bring-up

Sequence (after the DO reached `STATE` = RUN, MGT 42 Section 3):

1. DO reads `CAP_FEAT.FEAT_L2PT`. If 0, no PD is offered.
2. DO applies the saved `L2_ADMIN` configuration (reloaded by the device after R2/R3 if L2_ADMIN_SAVE was used) or its
   own policy: MAC_HOST, MTU, limits, lists, rules; then L2_ADMIN_SET ENABLE = 1 (`L2_STATUS.AVAILABLE` = 1).
3. DO grants interrupt vectors (Section 11) and notifies the PD with L2_READY.
4. PD reads `L2_OFFLOAD_CAP`, `L2_RING_CAP`, `L2_MTU`, `L2_MAC_LO/HI` and allocates host ring memory and buffers.
5. PD asks the DO to set up each ring (L2_RING_SETUP with base, size, location, buffer size and buffer regions).
6. PD writes `L2_OFFLOAD_EN`, `L2_ITR[n]`, `L2_INT_MASK`, `L2_CTRL.MC_FILTER_EN/BCAST` and `L2_MC_HASH`.
7. PD posts RX buffers (fills RX entries, writes `L2_RX_DB[n]`), sets `L2_xXR_CTRL.ENABLE` = 1, then `L2_CTRL.RX_EN` and
   `TX_EN` = 1, and reports carrier per `L2_STATUS.LINK_UP`.

- **EN-PKT-007** [MUST] The PD MUST NOT access any L2 register before L2_READY, and MUST treat every value read before L2_READY as invalid.
- **EN-PKT-008** [MUST] Buffer regions registered with L2_RING_SETUP MUST cover every buffer address the PD will ever place in a descriptor of that ring; the PD MUST re-register (teardown and setup) before using memory outside them. *Ref:* SEC EN-SEC-222, REG EN-REG-141.
- **EN-PKT-009** [MUST] (A-SEC-IOMMU) On PCIe the specification assumes the host OS enables DMA remapping (IOMMU) for the device; when it is enabled the DO and PD MUST map for device access only the admin/IO queues, the L2 rings and the registered buffer regions, with RX buffers and TX rings mapped device-write and device-read as needed, and MUST unmap them only after the ring teardown completed. The device remains safe without an IOMMU (SEC EN-SEC-223): the IOMMU protects the host from a faulty device, the device's region check protects the device and the socket path from a faulty PD.

---

## 5. Rings and descriptors

### 5.1 Ring semantics

| Property | Rule |
|---|---|
| Size | 2^ENTRIES_LOG2 entries, 64 .. 2^`MAX_ENTRIES_LOG2` (at most 4096). |
| Indexes | Free-running 16-bit counters in the doorbell (`TAIL`) and in `HEAD`; the entry is index mod size. The ring is empty when tail = head and full when tail - head = size (mod 2^16). |
| Location | HOST (PCIe; ring and buffers in host memory, device DMA) or DEV (mandatory on SPI/QSPI; ring and buffer slots in device memory reached through the window; device never bus master). |
| Ownership | An entry between head and tail belongs to the device; all others belong to the host. The host never modifies a device-owned entry; the device never reads a host-owned entry. |
| Ordering | The host writes descriptors before the doorbell; the device processes entries in index order per ring and completes them in index order. |
| Completion indication | Descriptor write-back with a done (phase) indication per HIF 12, plus the `HEAD` register. Which of the two is authoritative is OI-PKT-03; the PD MUST be correct with either: an entry is complete when `HEAD` passed it or its done indication is set. |

- **EN-PKT-010** [MUST] The PD MUST write a doorbell only with a tail that is ahead of the last tail it wrote by at most the number of free entries; a doorbell that moves backwards or more than the ring size forward stops the ring (REG EN-REG-140) and is a PD bug.
- **EN-PKT-011** [MUST] On PCIe the PD MUST make descriptor writes visible to the device (memory barrier for device access) before the doorbell write; on SPI/QSPI the DO's window write of the descriptors MUST complete before the doorbell write.
- **EN-PKT-012** [MUST] The PD MUST NOT reuse or free a TX buffer, or read an RX buffer, before the device completed the entry; after a ring stop (Section 10) every device-owned entry is returned without completion and the PD reclaims it.

### 5.2 Descriptor content required from HIF 12

REG and PKT do not define bit layouts; HIF 12 v0.4 Section 11.2 defines them (16-byte TX descriptor, 16-byte TX
completion, 16-byte RX buffer descriptor, 32-byte RX completion, separate completion rings with phase bit). The table is
the content PKT relies on; HIF 11.2 covers it except as listed in OI-PKT-02. No field may carry a device-internal
address (SEC EN-SEC-224).

| Descriptor | Host writes | Device writes back |
|---|---|---|
| TX | buffer address (HOST) or slot index (DEV); length; start/end of frame (SG); checksum request (L3 IPv4, L4 TCP/UDP) with L3/L4 header offsets; TSO request with MSS and header length; VLAN insert request and tag; request-completion flag | done/phase; status (OK, malformed, DMA error, offload not enabled, frame too long, dropped by egress filter) |
| RX | buffer address (HOST) or slot index (DEV) | done/phase; length; end of frame (SG); L3/L4 checksum result (not checked, good, bad); stripped VLAN tag and presence; RSS hash and type (with `RSS`); coalesced segment count (with `RX_COALESCE`); status (OK, too long, buffer too small, DMA error) |

- **EN-PKT-013** [MUST] The PD MUST set every reserved descriptor bit to 0 and request only offloads enabled in `L2_OFFLOAD_EN`; a descriptor that violates this, or whose buffer is not wholly inside a registered region, completes with an error status and stops the ring (REG EN-REG-141).

---

## 6. Transmit and receive

Transmit: the PD places a frame (FCS excluded; the MAC appends it) into one entry, or several with `SG`, and writes
`L2_TX_DB[n]`. The device validates the descriptor, applies requested offloads, passes the frame through the egress
filter and the MAC scheduler (REG 40 Section 4.6.2; SEC EN-SEC-214, 216, 220) and completes the entry. A frame dropped
by the egress filter or the token bucket still completes (status "dropped by egress filter", counted).

Receive: the PD keeps RX rings stocked with empty buffers of `L2_RXR_BUF.BUF_SIZE`. The device writes each frame that
the classifier assigned to HOST_L2 and that survived the driver narrowing (`BCAST`, `MC_FILTER_EN`) into the next
buffer(s) of the selected ring (rule RING, RSS, or ring 0), FCS stripped, and completes the entries. If the ring has no
free entry the frame is dropped and counted (`rx_no_buffer`, DROP_L2), never queued at the expense of the device stack
(SEC EN-SEC-220 a).

- **EN-PKT-014** [MUST] The device MUST deliver to the host path only frames that the classifier of REG 40 Section 4.6.2 assigns to HOST_L2, and MUST NOT replicate frames for a device-stack identity or flow (including ARP and ND for device-stack addresses) to any RX ring. *Ref:* SEC EN-SEC-211.
- **EN-PKT-015** [MUST] Within one RX ring the device MUST complete frames in arrival order; within one TX ring it MUST transmit frames in ring order (TSO segments in sequence order).
- **EN-PKT-016** [MUST] Exhaustion of RX entries or of the `L2_HOST` pool MUST only drop host-path frames and MUST NOT delay or drop device-stack traffic. *Ref:* SEC EN-SEC-210, EN-SEC-220.

---

## 7. Completions, interrupts and polling

Each ring has an interrupt cause in `L2_INT_STATUS` (TX ring n = bit n, RX ring n = bit 4 + n) gated by `L2_INT_MASK`
and moderated by `L2_ITR[ring]` (USECS minimum interval, FRAMES count threshold). Delivery: on PCIe with MSI-X each
ring signals its own vector (`L2_ITR.VECTOR`); otherwise all L2 causes are summarised in `INT_STATUS.L2` (REG 40) and
delivered through the DO's interrupt (Section 11).

NAPI-style processing (normative pseudocode):

```
on ring interrupt(r):            // ISR context, PD or DO dispatch
    L2_INT_MASK |= bit(r)        // mask this ring's cause
    schedule poll(r)
poll(r, budget):                 // softirq / task context
    n = reap completed entries of r, at most budget   // HEAD or done indication
    refill RX entries / free TX buffers; write doorbell once per batch
    if n < budget:
        write 1 to L2_INT_STATUS bit(r)               // W1C
        L2_INT_MASK &= ~bit(r)                        // unmask; the device re-raises at once if work remains
        re-check for completed entries; if any, mask again and reschedule
    else: stay scheduled
```

- **EN-PKT-017** [MUST] The device MUST re-assert a ring cause when the PD clears it while completed but unreaped entries remain (level semantics after W1C), so that the clear-then-unmask sequence above cannot lose a completion. *Ref:* REG 40 `L2_INT_STATUS` side effects.
- **EN-PKT-018** [MUST] Moderation MUST never delay an interrupt by more than USECS after the first unsignalled completion when USECS != 0, and MUST signal immediately when both USECS and FRAMES are 0.
- **EN-PKT-019** [SHOULD] The PD SHOULD batch doorbell writes (one per poll pass) and SHOULD use adaptive moderation within the limits it reads; on SPI/QSPI it SHOULD poll with a budget that keeps the bus available to the socket path (Section 11.2).
- **EN-PKT-020** [MUST] `L2_INT_STATUS.RING_ERROR`, `LINK_CHANGE` and `CFG_CHANGED` MUST NOT be moderated; the PD MUST handle them as in Sections 8 and 10.

---

## 8. Offloads, filters, link and MTU

### 8.1 Offload negotiation

`L2_OFFLOAD_CAP` lists what the build implements; the PD enables a subset in `L2_OFFLOAD_EN` and advertises exactly
that subset to the OS. RX-side bits (RX checksum, RX_COALESCE, VLAN_STRIP, RSS) change only while `L2_CTRL.RX_EN` = 0;
TX-side bits apply to frames posted after the write.

| Capability bit | OS feature (informative, Linux) | Rule |
|---|---|---|
| RX_CSUM_IPV4, RX_CSUM_L4 | `NETIF_F_RXCSUM` | Result per frame in the RX completion; "bad" frames are still delivered |
| TX_CSUM_IPV4, TX_CSUM_L4 | `NETIF_F_IP_CSUM`, `NETIF_F_IPV6_CSUM` | Requested per descriptor with header offsets |
| TSO_IPV4, TSO_IPV6 | `NETIF_F_TSO`, `NETIF_F_TSO6` | Payload <= `TSO_MAX_KB`; every segment passes the egress filter |
| RX_COALESCE | `NETIF_F_LRO` (or HW GRO) | Only in-order TCP segments of one flow; segment count reported |
| VLAN_STRIP, VLAN_INSERT | `NETIF_F_HW_VLAN_CTAG_RX/TX` | One tag; VLAN must be in the VLAN allow list |
| RSS | multiple RX queues | Hash and key per HIF 12 (OI-PKT-04) |
| SG | `NETIF_F_SG` | Multi-entry frames |

- **EN-PKT-021** [MUST] The PD MUST advertise to the OS only offloads whose bit is set in both `L2_OFFLOAD_CAP` and `L2_OFFLOAD_EN`, and MUST fall back to software for everything else.
- **EN-PKT-022** [MUST] With TSO the device MUST produce segments whose headers are derived from the template header with correct IP length, IP id increments (IPv4), TCP sequence numbers, and FIN/PSH only on the last segment, and MUST apply the egress filter to each segment.

### 8.2 Receive filters from the OS

| OS request | PD action |
|---|---|
| Unicast address list (extra MACs) | `L2_ADMIN` request through the DO: rule TYPE 1 HOST_L2 plus TX source-MAC list entry |
| Multicast list | Driver class: compute `L2_MC_HASH`, set `MC_FILTER_EN` = 1 (or 0 for all-multicast) |
| Broadcast off | Driver class: `L2_CTRL.BCAST` = 0 |
| Promiscuous | `L2_ADMIN` request through the DO (PROMISC); granted per DO policy; never shows device-stack frames (SEC EN-SEC-218) |
| VLAN add/remove | `L2_ADMIN` request: VLAN allow list |

Hash for `L2_MC_HASH`: index = the 8 most significant bits of the Ethernet CRC-32 (as used for the FCS) of the
6-byte destination address; bit `index` of the 256-bit filter (word index / 32, bit index mod 32).

### 8.3 Link and MTU changes

- Link: `L2_STATUS.LINK_UP` mirrors the shared link; `L2_INT_STATUS.LINK_CHANGE` signals changes. The PD reports
  carrier to the OS; it never controls the link (R1, speed and auto-negotiation belong to the DO and MGT).
- MTU: the PD asks the DO for L2_ADMIN_SET MTU; the device accepts it only with every L2 ring disabled
  (`L2_RING_BUSY`), so the PD stops its rings, waits for the stop, has the DO change the MTU, re-sizes RX buffers if
  needed (ring teardown and setup), and restarts. The host-path MTU is independent of the device stack's `link.mtu`
  but cannot exceed the MAC maximum frame of the build (1518/1522 B, 9018/9022 B with `FEAT_JUMBO`).
- `CFG_CHANGED`: the PD re-reads `L2_MAC_LO/HI`, `L2_MTU`, `L2_STATUS` and updates the OS.

- **EN-PKT-023** [MUST] The PD MUST stop transmission and reception (`TX_EN` = `RX_EN` = 0 and every ring `ENABLE` = 0) before an MTU change and MUST NOT post RX buffers smaller than the new `L2_MTU.MAX_FRAME` unless `SG` is enabled.

---

## 9. Counters (MGT 42 counter group 20 L2)

Per ring, in this order (MGT 42 counter ids = index in this list + 16 x ring, TX rings 0-3 then RX rings 0-3):

| Index | TX ring counter | RX ring counter |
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
| 14-15 | reserved (0) | reserved (0) |

Path-level counters (traffic split, steering drops, slow-path drops) are MGT 42 group 17 PATH and the drop reasons
split per path are groups 18 DROP_STACK and 19 DROP_L2 (MGT EN-MGT-021).

- **EN-PKT-024** [MUST] Every host-path frame or descriptor that the device discards MUST be counted in exactly one counter of this table or in DROP_L2, and the counters MUST survive ring resets and R1/R2 (cleared only as MGT 42 Section 5 states).

---

## 10. Reset, errors and firmware update

Table 10.1 - Events and required behaviour

| Event | Device (REG EN-REG-139) | DO | PD |
|---|---|---|---|
| Ring error (`RING_ERROR`, `ERR_CODE`) | Stops that ring within 100 us, other rings and the socket path unaffected; audit + IF-19 event | Logs | Reaps completed entries, reclaims the rest, toggles `ENABLE` (0 then 1) after fixing the cause; asks the DO for teardown/setup if regions changed; after 3 errors in 60 s asks the DO for a full L2 restart |
| R1 (link) | Rings keep their setup; frames in flight may be lost | Notifies LINK | Carrier off/on; rings untouched |
| R2 / FLR / `DEV_CTRL.ENABLE` 1 -> 0 | Stops all rings, clears ring setup, classifier and filter to safe default unless saved config reloads | Sends QUIESCE(R2) before it triggers the reset when it can; re-applies L2 configuration after RESET_DONE; sends RESUME | On QUIESCE: stop OS queues, disable NAPI, stop rings, acknowledge; after RESUME: redo Section 4 steps 4-7 |
| R3 / FW activation / ownership transfer | As R2, plus device firmware restart | QUIESCE(R3, reason) first; after READY and RUN re-applies configuration; RESUME | As R2; capabilities may change, re-read all caps |
| FAULT / fatal | Rings stopped | Notifies FATAL; recovery per MGT 42 Section 8 | Detach from OS (carrier off), free nothing that the device may still own until the DO reports the reset done |
| Host bus loss (surprise removal) | Stops DMA (EN-REG-139) | Notifies FATAL | Unwinds without device access |

- **EN-PKT-025** [MUST] The DO MUST deliver QUIESCE to the PD and wait for its acknowledgement (bounded by 100 ms) before a host-initiated R2 or R3 or a firmware activation, except when the reset is triggered by the device or by a watchdog; the PD MUST stop all L2 register and doorbell access between QUIESCE and RESUME.
- **EN-PKT-026** [MUST] After any R2 or R3 the PD MUST assume that every ring setup, offload enable, moderation setting and multicast filter is lost and MUST NOT touch a host buffer it posted before the reset until the DO reports RESET_DONE (no device DMA after that point, MGT EN-MGT-029).
- **EN-PKT-027** [MUST] Firmware update is owned by the DO (MGT 42 Section 10); images are signed, not encrypted (SEC 31 Section 10), and the PD has no role in the update except quiesce and resume around activation and the TRIAL confirm window (the DO confirms only after its own and the PD's post-activation checks pass, MGT `fw.confirm_timeout` being the rollback deadline).

---

## 11. Interrupt vector partitioning

### 11.1 PCIe

| Mode (`INT_MODE`) | Socket path | L2 path |
|---|---|---|
| MSI-X, enough vectors | Vector 0: `INT_MODE.MISC_VECTOR` and admin CQ (`AQ_VECTOR`); vectors 1 .. k: I/O CQs | Vectors k+1 .. k+m: one per L2 ring or per TX/RX ring pair (`L2_ITR[n].VECTOR`) |
| MSI-X, too few vectors | As above | All L2 rings share one granted vector; the PD demultiplexes with `L2_INT_STATUS` |
| MSI or INTx | Single vector; DO's ISR reads `INT_STATUS` | `INT_STATUS.L2` = 1: DO's ISR calls the PD's handler, which reads `L2_INT_STATUS` |

- **EN-PKT-028** [MUST] The DO MUST allocate all vectors (`CAP1.MAX_VECTORS`), keep vector 0 for its own use, and grant the PD a disjoint subset; the PD MUST program `L2_ITR[n].VECTOR` only with granted vectors and MUST NOT share a vector with an I/O CQ.
- **EN-PKT-029** [MUST] In MSI and INTx modes and when the L2 rings share the DO's vector, the DO's interrupt handler MUST call the PD handler when `INT_STATUS.L2` = 1 and MUST NOT clear `L2_INT_STATUS` itself.

### 11.2 SPI / QSPI

One interrupt pin. The DO's ISR reads `INT_STATUS` and dispatches CQ causes to the socket library and the L2 cause to
the PD, which reads `L2_INT_STATUS` through the DO. Rings are LOCATION = DEV; descriptors and frames move through the
window, so every L2 access is a bus transaction the DO serialises with socket traffic.

- **EN-PKT-030** [MUST] On SPI/QSPI the DO MUST arbitrate the bus between the socket path and the PD so that neither waits more than one maximum-size window transfer (`CAP4`) behind the other; the PD MUST use DO accessors only (Section 3.3).
- **EN-PKT-031** [SHOULD] On SPI/QSPI the PD SHOULD use polling with interrupt mitigation (`L2_ITR` USECS >= 100) and SHOULD disable TSO and RX_COALESCE, which bring no benefit when every byte crosses the bus; expected L2 throughput is bounded by the bus (informative: about 40 Mb/s at QSPI 50 MHz after overheads).

---

## 12. Requirements on IF-25 (Systems Architect)

IF-25 `l2pt` is reserved in IFC v0.9. The L2 path needs IF-25 to define (OI-PKT-01):

| Item | Need |
|---|---|
| Direction and binding | MAC -> HIF (RX, HOST_L2 frames) and HIF -> MAC (TX), HW_STREAM binding with frame boundaries |
| Per-frame metadata | RX: ring id, checksum results, VLAN tag, RSS hash, coalesce count, classifier rule index; TX: offload requests, VLAN insert, ring id |
| Classifier and egress filter configuration | A configuration interface from MGT/SEC firmware to MAC carrying rules, lists, flags, `MAC_host`, token bucket (the `L2_ADMIN` state), plus NET/XPT identity publication (SEC OI-SEC-32) |
| Flow control | Back-pressure from HIF to MAC per ring (drop at ring-full, never stall the device-stack path) |
| Buffer pool | `L2_HOST` PBM pool on IF-16 with requester access list (SEC EN-SEC-210) |
| Errors and counters | IF-18 counters of Section 9 and IF-19 events for ring errors, filter drops, PROMISC changes |
| Latency class | HW_FAST for frame transfer; FW_MSG for configuration |

---

## 13. Verification notes (for VER 50)

| Area | Test idea |
|---|---|
| Coexistence | Socket TLS goodput and handshake rate while the host path floods RX and TX at line rate (SEC EN-SEC-220 PERF) |
| Ring protocol | Random doorbell sequences including backwards and over-size moves; descriptor fuzzing; out-of-region buffers (SEC EN-SEC-229) |
| Interrupts | Clear-then-unmask race (EN-PKT requirement of Section 7) with zero lost completions over 10^9 frames |
| Reset | R2/R3/FLR during traffic: no DMA after RESET_DONE, safe-default classifier, PD recovery |
| Filters | Device-stack ARP/ND never seen on the host path; PROMISC never shows device frames; egress spoofing dropped |
| Offloads | TSO/checksum results against a software reference for every MSS and header combination |

---

## 14. Open issues

| ID | Issue | Proposed resolution | Owner |
|---|---|---|---|
| OI-PKT-01 | ARCH v0.9 and IFC v0.9 still say the L2 path is out of v1 (`FEAT_L2PT` reserved, IF-25 reserved, OI-ARCH-09/OI-IFC-07 resolved "out"), contradicting Scott's later scope change. | Flip `FEAT_L2PT` to a v1 tag (no new `FEAT_L2` tag needed; its meaning matches) and define IF-25 per Section 12; add the `L2_HOST` pool to ARCH Section 7.6 sizing (also SEC OI-SEC-29). | Systems Architect |
| OI-PKT-02 | HIF 12 v0.4 Section 11 appeared during this revision; differences to reconcile: (a) HIF uses separate completion rings with completion-head doorbells at 0x1300 + 8q / 0x1304 + 8q, while REG 40 v0.4 has `L2_xXR_HEAD` and no completion-ring base in L2_RING_SETUP; (b) HIF allows up to 16 + 16 queues (default 4 + 4), REG 4 + 4; (c) HIF RX buffer >= 2048 B, REG >= 256 B; (d) HIF TX descriptor `ADDR` = DMEM address on SPI, which conflicts with SEC EN-SEC-224 (use window offset or slot index); (e) HIF requests tags `FEAT_PKT_SPI`, `FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO` while REG reports these as `L2_OFFLOAD_CAP` bits under `FEAT_L2PT`; (f) HIF TX completion reports anti-spoof drops as `PERMISSION` (matches OI-PKT-05). | REG 40 next revision adopts (a) (completion ring base and vector in L2_RING_SETUP, completion-head doorbells at 0x1300/0x1304), (b) with `L2_RING_CAP` 4-bit fields extended, (c) HIF value; HIF to change (d); ARCH to decide (e). | Hardware Engineer, Systems Architect |
| OI-PKT-03 | Completion indication: HIF 12 v0.4 uses completion rings with a phase bit; REG 40 v0.4 also exposes `L2_xXR_HEAD`. | Completion ring with phase is authoritative (HIF 11.2); `HEAD` is informative; see OI-PKT-02 (a). | Hardware Engineer |
| OI-PKT-04 | RSS: HIF 12 v0.4 proposes Toeplitz with a 128-entry indirection table in MAC (`FEAT_RSS` requested). | Adopt HIF; key and indirection table configured by new `L2_ADMIN` parameters in REG 40 next revision. | Hardware Engineer |
| OI-PKT-05 | Whether the TX completion should report "dropped by egress filter" (gives the host an oracle of the filter state) or plain success. | Report it (the host is trusted to configure; it already knows the filter). | Security Engineer |
| OI-PKT-06 | Linux mapping (auxiliary bus between DO and PD) and a reference PD are informative; the project has no host OS owner. | Keep informative here; Project Lead to decide whether a reference driver is a v1 deliverable. | Project Lead |
| OI-PKT-07 | SPI/QSPI L2 throughput expectation (Section 11.2) is a rough estimate. | Hardware Engineer to confirm with HIF 12 window timing. | Hardware Engineer |
