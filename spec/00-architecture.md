# 00 - System Architecture (ARCH)

| Module | ARCH | Version | 0.8 | Status | Draft | Owner | Systems Architect | Depends on | IFC |

Companion: spec/01-interfaces.md (IFC). The Systems Architect also owns the living data sheet DS
(spec/60-datasheet.md), which summarizes features, the block diagram, interfaces, capacity, performance and
the register map; pinout, electrical, timing, power and package come from the Hardware Engineer. DS is not
normative over ARCH or IFC. Reports to Project Lead. Last updated 2026-12-04.

Sibling state at this revision: Present: PHY (10), L3 (20), TCP (21, complete enough to cite through later
sections), TLS (30), SEC (31), VER (50, OI-ARCH-14 closed on VER's side). Charter module map now includes SCE
(spec/43-socket-engine.md) and DS (spec/60-datasheet.md). Not yet present: MAC (11), HIF (12), MEM (13),
REG (40), API (41), MGT (42), SCE (43), DS (60).

This document is **specification only**; it contains no source code. Keywords MUST, MUST NOT, SHOULD,
SHOULD NOT and MAY are used as defined in RFC 2119 / RFC 8174. Every MUST carries an ID `EN-ARCH-NNN`.
Units and endianness follow the charter: byte = 8 bits, registers little-endian, network fields big-endian,
sizes in bytes unless stated, LSB = bit 0.

---

## 1. Scope

ARCH defines:
1. The product baseline and feature tags (Section 2).
2. The **block decomposition**: every block, its responsibilities, its owning module and owner role (Section 3).
3. The **block diagram** and the hardware/firmware partition baseline (Sections 3-4).
4. End-to-end **data paths** (TX and RX of a TLS socket write/read, plus plain TCP/UDP) and the **control
   paths** (socket/TLS setup, management, boot, error) (Sections 5-6).
5. Memory and buffering architecture, flow-control chain, scaling parameters (Section 7).
6. Clock, reset and power domains at high level (Section 8).
7. Cross-cutting design rules: test mode, security partitioning, error handling (Section 9).
8. Key design decisions with rationale (Section 10), glossary (Section 11), open issues (Section 12).

The living data sheet DS (60) is an ARCH companion output, not a source of requirements.

Status vocabulary used in Section 12: **RESOLVED** (ruled by Project Lead or closed with the named owner, with date), **PROVISIONAL, pending Scott** (Project Lead ruled provisionally on 2026-12-04; Scott to confirm), **Architect default** (decision delegated to the Systems Architect by the Project Lead on 2026-12-04; owners may object through their own Open issues), **OPEN** (needs another owner).

ARCH does **not** define block internals, register addresses, wire formats on the host bus, or protocol
behavior. Those belong to the module owners listed in Section 3. Interface contracts between blocks are in IFC (01).

---

## 2. Product baseline and feature tags

Working assumptions from Project Lead (2026-12-04). Any disagreement is recorded as an open issue.

| Item | Baseline | Option (feature tag) |
|---|---|---|
| Ethernet rate | 1000BASE-T / SGMII / RGMII, 1 Gb/s full duplex | 10 Gb/s (`FEAT_10G`): XGMII/USXGMII/10GBASE-R; Energy-Efficient Ethernet (`FEAT_EEE`) |
| Host attach | PCIe (`FEAT_PCIE`) **and** SPI/QSPI (`FEAT_QSPI`) on one die, strap-selected, one active per boot; identical queue/command model above the transport (EN-ARCH-015; OI-ARCH-03 resolved) | - |
| Network layer | IPv4 + IPv6 dual stack, ARP, NDP, ICMPv4/v6, DHCPv4, SLAAC (+ DHCPv6 SHOULD), DNS stub resolver | - |
| Transport | TCP and UDP | TCP Fast Open (`FEAT_TFO`) |
| Security | TLS 1.3 client and server (required) | TLS 1.2 (`FEAT_TLS12`) |
| Sockets | `N_SOCKETS` = 64 concurrent host-visible sockets (any mix of TCP/UDP/listen); build-time parameter | Scalable, 16 to 1024 (memory per Section 7.6) |
| TLS sessions | `N_TLS_SESSIONS` = 32 concurrent TLS sessions; build-time parameter (provisional, pending Scott: OI-ARCH-04) | 0 to `N_SOCKETS` |

The **canonical feature-tag list** is the table below. The Systems Architect owns it; new tags are requested here
(charter: Document conventions). Module files and VER MUST use these names and MUST NOT invent unprefixed aliases
(`TLS12`, `10G`, `EEE`, `JUMBO`, and so on) or other prefixes.

| Tag | Meaning | v1 default | Notes |
|---|---|---|---|
| `FEAT_10G` | 10 Gb/s Ethernet (XGMII/USXGMII/10GBASE-R) | off (1 Gb/s baseline) | Memory and AEAD-lane consequences in Sections 7.5-7.6 and OI-ARCH-07 |
| `FEAT_PCIE` | PCIe host-attach logic is present | on | Both `FEAT_PCIE` and `FEAT_QSPI` are on in the one-die design; a boot strap selects which is active (EN-ARCH-015) |
| `FEAT_QSPI` | SPI/QSPI host-attach logic is present | on | Covers SPI and QSPI modes of the same target |
| `FEAT_TLS12` | TLS 1.2 in addition to required TLS 1.3 | off | This is the only permitted name; do not write `TLS12` or any other alias |
| `FEAT_TFO` | TCP Fast Open | off | Needed for TLS 1.3 0-RTT data with SYN (OI-ARCH-17) |
| `FEAT_JUMBO` | Jumbo frames, MTU 9000 (frame 9018 B) | off | Section 7.6 sizing assumes this tag is off (OI-ARCH-12) |
| `FEAT_EEE` | Energy-Efficient Ethernet, IEEE 802.3az | off | Behavior is specified in PHY (10); IF-01 already carries `rx_lpi` / `tx_lpi` |
| `FEAT_L2PT` | Raw L2 pass-through to the host (IF-25) | reserved, not in v1 | OI-ARCH-09, provisional, pending Scott |
| `FEAT_ZCOPY` | Host zero-copy send/receive, PCIe only | reserved, not in v1 | OI-ARCH-08 |

Retired unprefixed names (`10G`, `PCIE`, `QSPI`, `TLS12`, `TFO`, `JUMBO`, `L2PT`, `ZCOPY`) and the capacity names
`N_SOCK` / `N_TLS` MUST NOT be used in new text. Capacity parameters are `N_SOCKETS` (default 64) and
`N_TLS_SESSIONS` (default 32).

- **EN-ARCH-001** [MUST] Every optional feature MUST be identified by a tag from the canonical list in this section,
  using the `FEAT_` prefix exactly. A build configuration is the set of enabled feature tags plus the numeric
  build-time parameters (`N_SOCKETS`, `N_TLS_SESSIONS`, `PKT_MEM_SIZE`, `CELL_SIZE`, `N_INT_CONN`, `N_HQ`; Section 7.5).
  Module files MUST mark requirements that apply only under a tag with that tag, and MUST NOT introduce unprefixed
  or alternate tag names. *Ref:* charter Document conventions.


---

## 3. Block decomposition

### 3.1 Block diagram

```mermaid
flowchart TB
  subgraph HOST["Host (PC or embedded MCU)"]
    APP[Application] --> LIB["Socket library (API)"]
    LIB --> DRV["Host driver (API/REG)"]
  end

  DRV <== "PCIe or SPI/QSPI (X-02)" ==> HIF

  subgraph DEV["Eithernet device"]
    direction TB
    HIF["HIF<br/>host interface, DMA, queues, IRQ"]
    REG["REG<br/>registers + mailbox"]
    SCE["SCE<br/>socket command engine"]
    MGT["MGT<br/>config, telemetry, errors"]
    TLS["TLS<br/>record + handshake"]
    XPT["XPT<br/>TCP/UDP engine"]
    NET["NET<br/>IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS"]
    MAC["MAC<br/>RX/TX, filters, VLAN, pause"]
    PHY["PHY<br/>PCS/SerDes, MDIO, AN"]
    PBM[("PBM<br/>packet buffer manager + memory")]
    CRY["CRY<br/>crypto engines + RNG"]
    KEY["KEY<br/>key store, trust anchors"]
    BOOT["BOOT<br/>secure boot, FW update"]
    PLT["PLT<br/>clocks/reset/power, timers,<br/>CSR bus, NVM, control CPU"]

    HIF -- IF-13 --- SCE
    HIF -- IF-14 --- REG
    REG -- IF-15 --- MGT
    SCE -- IF-08 --- TLS
    SCE -- IF-07 --- XPT
    SCE -- IF-05 --- NET
    NET -. "IF-07 (DHCP/DNS clients)" .- XPT
    TLS -- IF-07 --- XPT
    XPT -- IF-04 --- NET
    NET -- IF-03 --- MAC
    MAC -- IF-01 --- PHY
    MGT -- IF-02 --- PHY
    MGT -- IF-06 --- NET
    TLS -- IF-09 --- CRY
    TLS -- IF-10 --- KEY
    KEY -- IF-11 --- CRY
    BOOT -- IF-22 --- PLT
  end
  PHY <== "Ethernet medium (X-01)" ==> WIRE((Network))
```

Platform-service interfaces used by many blocks (not drawn as edges): IF-12 `rng`, IF-16 `buf`, IF-17 `tmr`,
IF-18 `cfg`, IF-19 `evt`, IF-20 `trace`, IF-21 `crp`, IF-23 `hif_irq` (host notifications only), IF-24 `nvm`,
IF-26 `cpu_irq` (internal interrupts to firmware), IF-27 `i2c` (SFP/board management). See IFC (01) Section 4.

### 3.2 Block list and responsibilities

- **EN-ARCH-002** [MUST] The device MUST be composed of exactly the blocks in the table below. A block MUST communicate with
another block only through an interface listed in the IFC (01) catalog. Adding, removing or splitting a block
requires a change to this table by the Systems Architect.

| Block | Name | Module (file) | Owner role | Responsibilities | Baseline realization |
|---|---|---|---|---|---|
| PHY | PHY / PCS / SerDes | PHY (10) | Hardware Engineer | Line coding (1000BASE-X/SGMII PCS, 10GBASE-R PCS for `FEAT_10G`), RGMII/SGMII/USXGMII adaptation to external copper PHY, MDIO master (C22/C45), auto-negotiation, link-state detection; EEE when `FEAT_EEE` is on | RTL |
| MAC | Ethernet MAC | MAC (11) | Hardware Engineer | Framing, preamble/SFD, FCS gen/check, padding, IFG, unicast/multicast/broadcast filtering, VLAN tag insert/strip, 802.3x pause and PFC (MAY), RX/TX statistics, frame timestamps, writing RX frames into PBM and reading TX frames from PBM | RTL |
| HIF | Host interface | HIF (12) | Hardware Engineer | PCIe endpoint (BARs, MSI-X, DMA engine) **or** SPI/QSPI target (framing, CRC, IRQ pin); host queue manager (submission/completion queues, socket data rings, doorbells); interrupt moderation; host-bus error handling | RTL |
| PBM | Packet buffer manager | MEM (13) | Hardware Engineer | Packet memory (on-chip SRAM, optional external DRAM), fixed-size buffer cells, free lists per pool, reference counts, chaining, ECC, pool pressure signalling | RTL |
| PLT | Platform | MEM (13) | Hardware Engineer | Clock generation and domains, reset sequencing, power states, internal CSR bus fabric, hardware timer wheel service and wall clock, NVM (QSPI flash) controller, generic I2C master (SFP, sensors), interrupt controller for firmware, strap latching, control CPU subsystem (CPU, ITCM/DTCM, IPC mailboxes) on which firmware blocks run | RTL (+ CPU HW) |
| NET | Network layer | L3 (20) | Protocol Stack Engineer | IPv4/IPv6 header build/parse/validate, header checksum, fragmentation/reassembly, source address and route selection, neighbor cache (ARP/NDP), ICMPv4/v6 (echo, errors, PMTU), DHCPv4 client, SLAAC/DHCPv6, DAD, DNS stub resolver, multicast membership (MLD/IGMP as needed for ND). DHCP and DNS run as internal clients of XPT's UDP/TCP service (IF-07) from a reserved pool | Fast path RTL; control/ARP/ND/ICMP-gen/DHCP/DNS firmware |
| XPT | Transport engine | TCP (21) | Protocol Stack Engineer | TCP state machine, connection table (`N_SOCKETS`), 5-tuple lookup, sequence/ACK processing, reassembly queue, send/receive buffers, segmentation (MSS), retransmission, RTO/delayed-ACK/keepalive/TIME_WAIT timers, congestion control, flow control (rwnd), UDP send/receive, L4 checksums, ephemeral port allocation, ISN generation | Established-state fast path RTL; setup/teardown, congestion control, timers firmware |
| TLS | TLS engine | TLS (30) | Security Engineer | TLS 1.3 (and `FEAT_TLS12`) handshake state machines (client/server), certificate chain validation, key schedule, record layer framing, sequence numbers, record protection via CRY, alerts, KeyUpdate, session tickets/PSK resumption, SNI/ALPN | Record layer RTL; handshake firmware |
| CRY | Crypto engines (SEC sub-blocks CE, PKA, TRNG, DRBG) | SEC (31) | Security Engineer | AES-GCM, ChaCha20-Poly1305, SHA-256/384, HMAC, HKDF, X25519, ECDH/ECDSA P-256 (P-384 SHOULD), RSA-2048/3072 verify (RSA sign MAY), DRBG (SP 800-90A) seeded from TRNG (SP 800-90B) | RTL |
| KEY | Key store (SEC sub-blocks KS, OTP) | SEC (31) | Security Engineer | OTP root-of-trust/lifecycle/anti-rollback fuses, key slots referenced by handle, key import/generate/derive, key usage policy, device identity key, trust-anchor store, sealed persistence via NVM; secret material never leaves KEY/CRY | RTL + firmware policy |
| BOOT | Secure boot, lifecycle, debug gate (SEC sub-blocks SROM, SCTL) | SEC (31) | Security Engineer | Boot ROM, firmware image authentication and anti-rollback, measured boot record, A/B firmware update, lifecycle FSM, debug lockdown, tamper/fault sensors, zeroization, test-mode gating | ROM + RTL + firmware |
| SCE | Socket command engine | SCE (43, spec/43-socket-engine.md; requirement prefix `EN-SCE-NNN` proposed; OI-ARCH-01 resolved) | Host Software Interface Engineer | Device-side socket layer: parse host socket commands, socket handle table (host `sock_id` -> `conn_id`/`sess_id`), dispatch to XPT/TLS/NET, per-socket TX/RX data steering between HIF rings and XPT/TLS, completion generation, socket-level options and errors, host credit accounting | Firmware command parsing; RTL data steering |
| REG | Register file + mailbox | REG (40) | Host Software Interface Engineer | Host-visible register map (identity, capability, control, status, queue configuration), mailbox protocol for management commands, register-level access control | RTL |
| MGT | Management agent | MGT (42) | Host Software Interface Engineer | Device configuration (persisted and runtime), management command handling, statistics/telemetry aggregation, error/event collection and escalation, link management policy, firmware update orchestration (with BOOT), debug trace | Firmware |

Notes:
- Owner roles follow the charter module map (which now includes SCE and DS). SCE is owned by the Host Software
  Interface Engineer in `spec/43-socket-engine.md` (OI-ARCH-01 resolved). The control CPU, firmware runtime, task
  model, IPC and FW_MSG transport are specified in `spec/13-platform.md` by the Hardware Engineer (OI-ARCH-02).
- The Verification Engineer owns no device block. VER consumes every interface through monitors (IFC 01
  Section 3.10) and the `trace` interface IF-20.

### 3.3 External interfaces (system boundary)

| ID | Interface | Device block | Specified in | Owner role |
|---|---|---|---|---|
| X-01 | Ethernet medium / external PHY pins (MDI, or RGMII/SGMII/USXGMII + MDIO) | PHY | PHY (10) | Hardware Engineer |
| X-02 | Host bus: PCIe endpoint, or SPI/QSPI target + IRQ pin | HIF, REG | HIF (12) transport; REG (40) registers and command formats | Hardware Engineer / Host SW Interface Engineer |
| X-03 | Socket API to host applications | (host) | API (41) | Host SW Interface Engineer |
| X-04 | Host driver <-> socket library (host internal) | (host) | API (41) | Host SW Interface Engineer |
| X-05 | NVM (QSPI flash) pins | PLT | MEM (13) | Hardware Engineer |
| X-06 | Clocks, reset, straps, power pins | PLT | MEM (13) | Hardware Engineer |
| X-07 | Debug: JTAG/SWD, trace pins (locked in production) | PLT, MGT | MEM (13), MGT (42), SEC (31) for locking | Hardware Engineer |

- **EN-ARCH-015** [MUST] PCIe and SPI/QSPI host attach MUST be implemented on one die, selected by a boot strap (OI-ARCH-18), with
exactly one active per boot. Above the host transport the two MUST present an identical queue and command model:
the same SQ/CQ and socket data-ring semantics, the same command and completion encodings, the same register map
and mailbox, the same status/error codes, and the same IF-13 / IF-14 / IF-23 behavior toward SCE, REG and MGT. Only
the transport layer MAY differ: framing, CRC, doorbell and interrupt mechanism (MSI-X vs IRQ pin plus cause
register), DMA vs programmed burst, and the queue-count and ring-size limits stated in Section 7.5. A host driver MUST
need only a transport shim to move between them. Any transport-specific behavior MUST be listed in HIF (12) as a
named deviation with the requirement ID that permits it.

---

## 4. Hardware / firmware partition (baseline)

- **EN-ARCH-003** [MUST] Every block MUST behave identically at its IFC interfaces regardless of whether it is realized in RTL,
firmware on the control CPU, or a mix. The realization is a module-owner decision within the baseline below;
deviations from the baseline that change an interface binding (IFC 01 Section 3.3) MUST be agreed with the Systems
Architect.

Baseline rationale: per-packet work at line rate stays in RTL (the **fast path**); per-connection and
infrequent work runs as firmware (the **slow path**) on the PLT control CPU.

| Work item | Fast path (RTL) | Slow path (firmware) |
|---|---|---|
| L2 framing, FCS, filtering, VLAN | MAC | - |
| IPv4/IPv6 parse, validate, checksum, header build | NET | - |
| Neighbor resolution, ICMP generation, DHCP, SLAAC, DNS | - | NET |
| IP reassembly | NET (bounded contexts) | - |
| TCP established-state RX/TX, ACK generation, retransmit from buffer | XPT | - |
| TCP handshake, close, RST handling, timers policy, congestion control computations | - | XPT |
| UDP send/receive | XPT | - |
| TLS record protect/unprotect (AEAD) | TLS record layer + CRY | - |
| TLS handshake, certificate validation, key schedule | - (uses CRY for primitives) | TLS |
| Socket command parsing, option handling | - | SCE |
| Socket data steering (rings <-> XPT/TLS) | SCE | - |
| Management, telemetry, configuration | - | MGT |

- **EN-ARCH-004** [MUST] The fast path MUST sustain full-duplex line rate (1 Gb/s baseline; 10 Gb/s when `FEAT_10G` is on)
without involving the control CPU per packet in the established state, under every mix below. Measurement is per
RFC 6349 at the design RTT of Section 7.6, after a documented ramp-up, for a sustained 60 s. In each direction the
aggregate application goodput MUST be >= 99% of the theoretical maximum for that mix (RFC 6349 Section 8, subtracting
L2/L3/L4 headers and, for TLS mixes, the TLS record header and AEAD expansion). Loss tolerance: zero frames dropped
inside the device (every EN-ARCH-018 device-internal drop counter remains 0; the test does not apply network
impairment). The mixes, each run at 1, 16 and (where enough capacity exists) `N_SOCKETS` or `N_TLS_SESSIONS`
connections, are: (a) plain TCP, MSS 1460, IPv4, Ethernet frame 1514 B; (b) TLS 1.3 with TLS_AES_128_GCM_SHA256,
16,384-byte application records; (c) a concurrent mix of floor(`N_SOCKETS`/2) plain-TCP flows as in (a) and
min(`N_TLS_SESSIONS`, `N_SOCKETS`-floor(`N_SOCKETS`/2)) TLS flows as in (b). Mix (c) is run once at those counts.
*Ref:* RFC 6349, VER TF-ARCH-01. *Verify:* PERF, RFC 6349, TOPO-6, 1G and `FEAT_10G`.

- **EN-ARCH-005** [MUST] Packets that the fast path does not handle (exceptions: unknown protocol, IP options requiring
processing, TCP segments for non-established connections, ICMP, ARP/ND, DHCP, DNS) MUST be steered to the owning
block's slow path through the same IFC interface, using the interface's exception channel; the fast path MUST NOT
drop them silently.

---

## 5. Data paths

### 5.1 Common principles

- Packet and payload bytes live in **PBM** buffers. Blocks pass **buffer descriptors** (handles + length + metadata),
  not bytes. Ownership of a buffer moves with its descriptor (IFC 01 Section 3.6).
- Every queue is **credit flow-controlled**; nothing is dropped inside the device except at the defined drop points
  in Section 7.4.
- Per-connection ordering is preserved end to end; there is no ordering guarantee across connections.

- **EN-ARCH-006** [MUST] Payload data MUST NOT be copied between PBM buffers on the data path except where a transformation
requires it (TLS encryption/decryption output, IP reassembly coalescing, TCP coalescing of small writes). Each copy
point MUST be identified in the owning module file.

### 5.2 TX: TLS socket write (host `send()` on a TLS socket)

```mermaid
sequenceDiagram
  autonumber
  participant APP as Host app
  participant LIB as Socket lib + driver
  participant HIF
  participant SCE
  participant TLS
  participant CRY
  participant XPT
  participant NET
  participant MAC
  participant PHY
  APP->>LIB: send(sock, buf, len)
  LIB->>HIF: write TX data ring entry + doorbell (X-02)
  HIF->>HIF: DMA / SPI burst into PBM buffers (IF-16)
  HIF->>SCE: tx_data(sock_id, buf_chain, len) (IF-13)
  SCE->>TLS: data_tx(sess_id, buf_chain) (IF-08)
  TLS->>CRY: aead_seal(key_h, nonce, aad=hdr, buf) (IF-09)
  CRY-->>TLS: ciphertext+tag in PBM buffer
  TLS->>XPT: send(conn_id, record bufs, PUSH) -> accepted (IF-07)
  TLS-->>SCE: data_tx_done(credits) (IF-08)
  SCE-->>HIF: completion + credit return (IF-13)
  HIF-->>LIB: CQ entry / IRQ (moderated)
  XPT->>NET: seg_tx(conn 5-tuple, TCP hdr+payload desc) (IF-04)
  NET->>MAC: frame_tx(desc with L2/L3 hdr) (IF-03)
  MAC->>PHY: symbols (IF-01)
  Note over XPT: record buffers held (refcount) in retransmit queue until ACKed, then freed (IF-16)
```

Step notes:
1. Host-side copy semantics: `send()` completes when the device has accepted the bytes into PBM (ownership
   transfer of host ring entry back to host). Zero-copy host semantics are an API (41) option (OI-ARCH-08).
2. SCE looks up `sock_id` -> `sess_id`. For a plain TCP socket SCE calls XPT IF-07 `send` directly; TLS is
   bypassed.
3. TLS coalesces plaintext into records of up to the negotiated record size limit, builds the 5-byte record header
   and 12-byte nonce from the per-direction sequence number, and submits an AEAD job. Keys are referenced by
   KEY handle; the key bytes travel only over IF-11.
4. XPT appends ciphertext buffers to the connection send buffer, segments by MSS within min(cwnd, rwnd), builds
   TCP headers, requests L4 checksum offload, and keeps references for retransmission.
5. NET selects source address and next hop, resolves the neighbor (hold queue + slow-path ARP/ND on miss, bounded),
   builds the IP header, and hands the frame to MAC.
6. MAC inserts VLAN tag if configured, pads, appends FCS, transmits, then frees (decrements refcount on) the header
   buffers (IF-16).

### 5.3 RX: TLS socket read (data arriving for a TLS socket)

```mermaid
sequenceDiagram
  autonumber
  participant PHY
  participant MAC
  participant NET
  participant XPT
  participant TLS
  participant CRY
  participant SCE
  participant HIF
  participant LIB as Socket lib + driver
  PHY->>MAC: symbols (IF-01)
  MAC->>MAC: FCS check, filter, VLAN strip, write to PBM RX pool (IF-16)
  MAC->>NET: frame_rx(desc, status, vlan, ts) (IF-03)
  NET->>NET: IP validate, checksum, reassembly if fragmented
  NET->>XPT: seg_rx(desc, l3 meta, l4 offset, csum ok) (IF-04)
  XPT->>XPT: 5-tuple lookup, seq check, reorder, ACK scheduling
  XPT->>TLS: tsi_event DATA_AVAILABLE(conn_id, bytes) (IF-07)
  TLS->>XPT: recv(conn_id, max) -> ciphertext bufs (IF-07)
  TLS->>CRY: aead_open(key_h, nonce, aad=hdr, buf) (IF-09)
  CRY-->>TLS: plaintext + tag status
  TLS->>SCE: data_rx(sess_id, buf_chain) (IF-08)
  SCE->>HIF: rx_data(sock_id, buf_chain) (IF-13)
  HIF->>LIB: DMA into posted host RX buffer / SPI read; CQ entry + IRQ (X-02)
  LIB-->>HIF: RX credit return (host consumed)
  HIF-->>SCE: credit (IF-13)
  SCE-->>TLS: credit (IF-08)
  TLS-->>XPT: recv_done(conn_id, bytes) -> rwnd opens (IF-07)
```

Step notes:
1. MAC drops frames with bad FCS, runts, or filter misses and counts them; frames are never forwarded with known
   corruption except when the descriptor `err` flag is set for diagnostics (MGT-configurable).
2. NET forwards ARP, ND, ICMP, DHCP and DNS-response traffic to its slow path; TCP/UDP to XPT.
3. XPT delivers in-order bytes only. For a TLS connection the consumer of the receive stream is TLS (the
   connection was opened by TLS with `owner = TLS`, IF-07 `open`), otherwise SCE.
4. TLS waits for a complete record (header length field), opens it via CRY, checks the tag. On tag failure TLS
   MUST raise `bad_record_mac` and abort the session (TLS 30). Non-application content types (handshake,
   alert, KeyUpdate, NewSessionTicket) go to the TLS slow path.
5. The receive window advertised by XPT reflects buffer space freed after TLS consumes ciphertext, and TLS consumes
   only when SCE has host credits or local plaintext buffer space (Section 7.3).

### 5.4 Plain TCP and UDP

- Plain TCP: identical to 5.2/5.3 with TLS and CRY removed; SCE <-> XPT via IF-07.
- RX on IF-07 is event + pull (`recv`) with explicit release (`recv_done`); on IF-08 it is push with consumer credits
  (`rx_credit`). In both cases the TCP window tracks the consumer (TCP EN-TCP-007, TLS EN-TLS-140).
- UDP: SCE -> XPT `dgram_tx` (IF-07) -> NET -> MAC. RX: XPT demuxes by local port/address to the socket and calls
  `dgram_rx`; datagrams that cannot be delivered for lack of credit are dropped and counted (UDP drop point,
  Section 7.4). DTLS is out of scope (OI-ARCH-11).

---

## 6. Control paths

### 6.1 TLS client socket setup

```mermaid
sequenceDiagram
  autonumber
  participant LIB as Host lib
  participant SCE
  participant NET
  participant XPT
  participant TLS
  participant KEY
  participant CRY
  LIB->>SCE: CMD socket(AF_INET6, STREAM, TLS) (IF-13 SQ)
  SCE->>TLS: sess_create(role=client, cfg: SNI, ALPN, trust_anchor_set, cert/key handles) (IF-08)
  SCE-->>LIB: CQE sock_id
  LIB->>SCE: CMD getaddrinfo(name) (optional)
  SCE->>NET: resolve(name, family) (IF-05)
  NET-->>SCE: addresses
  LIB->>SCE: CMD connect(sock_id, addr)
  SCE->>TLS: connect(sess_id, addr) + handshake (IF-08)
  TLS->>XPT: open(ACTIVE, remote=addr, owner=TLS) (IF-07)
  XPT-->>TLS: tsi_event CONNECTED (IF-07)
  TLS->>CRY: X25519 keygen, HKDF, signature verify (IF-09)
  TLS->>KEY: derive/import traffic secrets, verify chain vs trust anchors (IF-10)
  TLS-->>SCE: evt handshake_done(peer info) (IF-08)
  SCE-->>LIB: CQE connect complete
```

Note: for TLS sockets SCE asks TLS to connect and TLS opens the XPT connection with `owner = TLS` (TCP 21
Section 3.3), so TLS is the only consumer of that connection's events (OI-IFC-14 tracks the exact IF-08 op).
TLS server sockets: passive `open` on XPT; each accepted connection gets a session cloned from the listening socket's TLS
template; `accept` completes to the host only after the handshake finishes (default) or immediately (option, API 41).

### 6.2 Management path

Host driver -> REG mailbox (IF-14) -> MGT `mgt_cmd` (IF-15) -> blocks via CSR bus `cfg` (IF-18) or functional
interfaces (IF-02, IF-06, IF-10, IF-22). Blocks report errors/events to MGT via `evt` (IF-19); MGT notifies the host
through `hif_irq` (IF-23) and the mailbox event queue.

### 6.3 Boot

```mermaid
sequenceDiagram
  participant PLT
  participant BOOT
  participant KEY
  participant CRY
  participant MGT
  PLT->>BOOT: POR complete, CPU held, straps latched (IF-22)
  BOOT->>PLT: read FW image header + image (IF-24)
  BOOT->>CRY: hash + signature verify (IF-09)
  BOOT->>KEY: root key / anti-rollback counter (IF-10)
  BOOT->>PLT: release firmware, measurement record (IF-22)
  PLT->>MGT: firmware start; MGT applies persisted config (IF-18)
  MGT->>MGT: set READY in REG status; host may enable queues
```

- **EN-ARCH-007** [MUST] Blocks other than BOOT, PLT and the CRY/KEY services it uses MUST NOT leave reset before BOOT has authenticated
the firmware image, except the HIF logic needed to expose the REG identity/status registers to the host. *Ref:* VER TF-ARCH-02.

### 6.4 Error escalation

| Class | Example | Handling |
|---|---|---|
| Transaction error | Invalid socket op, buffer exhausted | Status code in the response (IFC 01 Section 3.7); no escalation |
| Connection/session error | RST, TLS alert, timeout | Event to the consumer of that connection; socket error to host |
| Block correctable | ECC single-bit, CRC retry | Counted; `evt` severity INFO/WARN |
| Block uncorrectable, contained | ECC double-bit in one buffer | Poison descriptor, abort affected connection, `evt` ERROR |
| Device fatal | Firmware watchdog, interconnect hang, BOOT failure | `evt` FATAL -> MGT -> REG fatal status + host IRQ; device enters FAULT state awaiting host reset |

- **EN-ARCH-008** [MUST] Every detected hardware or firmware error MUST be either returned as a transaction status, delivered as a
connection event, or reported on IF-19 `evt`. Silent discard of an error is not permitted.

---

## 7. Memory, buffering and flow control

### 7.1 Memory map (logical)

| Memory | Contents | Owner |
|---|---|---|
| Packet memory (`PKT_MEM_SIZE`, default 4 MiB on-chip SRAM from the Section 7.6 sizing; external DRAM option for larger builds and `FEAT_10G`) | RX/TX packet buffers, socket send/receive buffers, TLS record buffers | PBM |
| Connection table | XPT per-connection state (`N_SOCKETS` entries) | XPT |
| TLS session table | Per-session record state; secrets held in KEY | TLS |
| Key store SRAM | Key slots (not CPU-readable) | KEY |
| CPU TCM/SRAM | Firmware code/data, TLS handshake scratch (`TLS_MAX_HANDSHAKES` 8 x 24 KiB = 192 KiB, kept out of packet memory; OI-ARCH-20) | PLT |
| Host queue context | SQ/CQ/ring state | HIF |

### 7.2 Buffer pools

PBM provides fixed-size cells (`CELL_SIZE`, default 256 B, Architect default OI-ARCH-19; chains of cells carry larger
payloads and frames) in separate pools. Default quotas for the 4 MiB build derive from Section 7.6:

| Pool | Users | Purpose | Default quota (4 MiB build) |
|---|---|---|---|
| RX_INGRESS | MAC (alloc), all downstream | Received frames in flight | 128 KiB (512 cells) |
| REASM | NET | IP fragment reassembly (`L3.REASM_BYTES_MAX` 32 KiB, L3 20 Section 14) | 32 KiB |
| TX | HIF, TLS, XPT, NET | Host TX staging, transient header cells | 128 KiB |
| SOCK | XPT | Socket send/receive buffering: guaranteed per-socket minimum plus a shared elastic part | 2656 KiB |
| TLS_REC | TLS | Per-session TX and RX record buffers, 1 record each | 1056 KiB (`N_TLS_SESSIONS` 32) |
| CTRL (reserved) | NET/XPT/TLS slow path, MGT, internal DHCP/DNS connections | ACKs, RSTs, ARP/ND, ICMP, alerts, management responses, buffers of the `N_INT_CONN` internal connections | 96 KiB |

Pool quotas are build-time defaults. MGT MAY retune the SOCK/TX/RX_INGRESS split at runtime within PBM-defined limits;
the CTRL, REASM and TLS_REC quotas are fixed at build time.

- **EN-ARCH-009** [MUST] PBM MUST guarantee a reserved CTRL pool such that exhaustion of RX_INGRESS, TX or SOCK pools cannot prevent
generation of ACK, RST, ARP/ND, ICMP error messages, TLS alerts, or management responses.

### 7.3 Flow-control chain

```mermaid
flowchart LR
  HostRX[Host RX buffers posted] -- credits --> HIF -- IF-13 credits --> SCE -- IF-08 credits --> TLS -- IF-07 consume --> XPT -- rwnd --> Peer
  Peer -- ACK/rwnd/cwnd --> XPT -- IF-07 tx space --> TLS -- IF-08 credits --> SCE -- IF-13 credits --> HIF -- ring space --> HostTX[Host send]
```

- **EN-ARCH-010** [MUST] Backpressure MUST propagate end to end without unbounded internal queuing: a slow host reader MUST result in a
shrinking TCP receive window for that connection only, and a slow peer MUST result in host `send()` blocking or returning
EAGAIN for that socket only. The byte bound is: device-internal buffering of connection C MUST NOT exceed Q_sock(C) +
I_tls(C) x 2 x CEIL_CELL(L_rec) bytes, where Q_sock(C) is C's SOCK-pool quota (guaranteed minimum plus any elastic
share, Section 7.6) and I_tls(C) is 1 if C has a TLS session and 0 otherwise. After the host stops posting RX credits,
once already-in-flight bytes have been absorbed, the advertised receive window MUST reach 0 within 2 x `RTT_d`
(4 ms at the default). *Ref:* VER TF-ARCH-04.

### 7.4 Defined drop points

Frames/datagrams may be dropped only at: MAC RX (FCS error, filter miss, RX_INGRESS exhausted), NET RX (invalid
header, reassembly timeout/limit, no route for ICMP reply), XPT RX (out-of-window segments per RFC 9293, UDP no
socket/no credit), and neighbor hold-queue overflow.

- **EN-ARCH-018** [MUST] Every drop MUST be counted in a per-drop-point counter with a drop-reason code readable through IF-18, and
MUST be reported on IF-19 at a rate-limited severity (EN-ARCH-008 applies; adopts VER finding TF-ARCH-05).

### 7.5 Scaling parameters

Capacity is a build-time parameter set (OI-ARCH-04: provisional, pending Scott for the defaults).

| Parameter | Default | Range | Affects |
|---|---|---|---|
| `N_SOCKETS` | 64 | 16-1024 | SCE handle table, XPT connection table, HIF ring count, SOCK pool minimums |
| `N_TLS_SESSIONS` | 32 | 0-`N_SOCKETS` | TLS session table, TLS_REC pool |
| `N_INT_CONN` | 8 | 4-16 | Internal (non-host-visible) connections for DHCPv4/v6 and DNS, not counted in `N_SOCKETS` (L3 EN-L3-503) |
| `PKT_MEM_SIZE` | 4 MiB | 1 MiB - 64 MiB (DRAM above on-chip capacity) | PBM; derive with Section 7.6 |
| `CELL_SIZE` | 256 B | 128-2048 (power of 2) | PBM |
| `N_HQ` (host queue pairs) | 4 | PCIe 1-64, SPI/QSPI 1-2 | HIF, REG |
| `N_AEAD_LANES` | 1 (1G), 2 (when `FEAT_10G` is on) | 1-4 | CRY bulk AEAD throughput (OI-ARCH-07) |

### 7.6 Packet memory sizing

**Purpose.** Derive `PKT_MEM_SIZE` from the build parameters, line rate, round-trip time and buffer sizes, and choose the
default on-chip memory size. Every input below is an explicit assumption; change an input and recompute with the formula.

**Inputs and assumptions.**

| Symbol | Meaning | Default | Basis (assumption) |
|---|---|---|---|
| `N` = `N_SOCKETS` | Host-visible sockets | 64 | Project Lead |
| `T` = `N_TLS_SESSIONS` | TLS sessions (subset of the sockets) | 32 | Project Lead, provisional, pending Scott |
| `R` | Line rate per direction, bytes/s | 125,000,000 (1 GbE) | 1 Gb/s / 8; both directions loaded at once |
| `RTT_d` | Design round-trip time | 2 ms | A-1: edge device talking to on-premises or regional servers. A single flow reaches line rate only up to this RTT; at a longer RTT the connections together can still fill the link only if the SOCK pool grows (sensitivity table) |
| `K` | Window margin for loss recovery and out-of-order holes | 1.25 | A-2: send side holds data until ACKed, which stretches during one recovery round; receive side holds reordered data |
| `S_snd`, `S_rcv` | Guaranteed minimum send / receive buffer per socket | 8 KiB (8192 B) each | A-3: about 5 full segments, enough for ACK clocking and for small messages |
| `eta_t` | TX payload storage efficiency | 0.95 | A-4: send-buffer payload is stored packed in cells; the per-segment header cell is transient and counted in the TX pool |
| `eta_r` | RX payload storage efficiency | 0.90 | A-5: a full 1448 B segment arrives as a 1514 B frame in 6 cells of 256 B (1536 B), 0.94; 0.90 allows a mix with smaller segments. Small-segment streams are protected by cell ("truesize") accounting, EN-ARCH-017 |
| `CELL` | Cell size | 256 B | OI-ARCH-19 |
| `L_rec` | TLS record buffer, one direction | 16,384 + 261 = 16,645 B, i.e. 66 cells = 16,896 B | A-6: maximum plaintext record plus header and AEAD expansion (TLS 30 Section 16); no `record_size_limit` assumed |
| `M_rxi` | RX_INGRESS pool | 512 cells = 131,072 B | A-7: 344 us of worst-case minimum-size-frame arrival (1.488 Mpps) or about 1 ms of full-size frames (85 frames of 6 cells); beyond that MAC drops and counts |
| `M_tx` | TX pool | 131,072 B | A-8: host staging bursts plus transient header cells of in-flight frames |
| `M_reasm` | REASM pool | 32,768 B | L3 20 Section 14 proposal |
| `M_ctrl` | CTRL pool | 65,536 B + `N_INT_CONN` x 4 KiB = 98,304 B | A-9: control packets, plus 2 KiB send and 2 KiB receive per internal connection |
| `m` | Margin for pool granularity, cell fragmentation, per-pool slack | 10% | A-10 |

**Formula.** All terms in bytes; CEIL_CELL rounds up to a multiple of `CELL`.

```
BDP        = R x RTT_d
M_sock_min = N x ( S_snd / eta_t  +  S_rcv / eta_r )                 // guaranteed, reserved per socket
M_sock_el  = BDP x K / eta_t  +  BDP x K / eta_r                     // shared elastic part, both directions
M_sock     = M_sock_min + M_sock_el
M_tls      = T x 2 x CEIL_CELL(L_rec)                                // 1 TX + 1 RX record buffer per TLS session
PKT_MEM_SIZE >= (1 + m) x ( M_sock + M_tls + M_rxi + M_tx + M_reasm + M_ctrl )
```

The guaranteed minimum is added to, not subtracted from, the elastic part. This is conservative: the guaranteed buffers of
active sockets also count toward the BDP. TLS ciphertext is received into the TLS RX record buffer, so TLS sockets
need no larger SOCK minimum.

**Arithmetic for the defaults** (`N` = 64, `T` = 32, 1 GbE, `RTT_d` = 2 ms):

```
BDP         = 125,000,000 B/s x 0.002 s                  =   250,000 B
M_sock_min  = 64 x ( 8192/0.95 + 8192/0.90 )
            = 64 x ( 8,623 + 9,102 ) = 64 x 17,725       = 1,134,424 B
M_sock_el   = 250,000 x 1.25 / 0.95  +  250,000 x 1.25 / 0.90
            =   328,947 + 347,222                        =   676,169 B
M_sock      = 1,134,424 + 676,169                        = 1,810,594 B
M_tls       = 32 x 2 x 16,896                            = 1,081,344 B
M_rxi + M_tx + M_reasm + M_ctrl
            = 131,072 + 131,072 + 32,768 + 98,304        =   393,216 B
Subtotal    = 1,810,594 + 1,081,344 + 393,216            = 3,285,154 B   (3.13 MiB)
x (1 + 0.10)                                             = 3,613,669 B   (3.45 MiB)
```

**Default choice: `PKT_MEM_SIZE` = 4 MiB (4,194,304 B) on-chip SRAM.** It is the smallest power-of-two size that holds the
requirement; headroom is 580,635 B (13.8% of 4 MiB, about 567 KiB) above the margined total. With the Section 7.2 pool
quotas, SOCK = 4096 - (128 + 32 + 128 + 96 + 1056) = 2656 KiB, which after the 10% margin still covers the elastic part up to
`RTT_d` of about 4 ms (derivation: (2656 / 1.1 - 1107.8) KiB / 330.2 KiB per ms = 3.96 ms). Pool bookkeeping (cell link and
reference-count RAM: about 4 B + 1 B per cell, 16,384 cells = 80 KiB) is **not** included in the 4 MiB and is a separate
PBM memory (Hardware Engineer, MEM 13).

**Marginal costs (with the 10% margin).** Per added socket 17,725 B x 1.1 = 19,498 B (19.0 KiB). Per added TLS session
33,792 B x 1.1 = 37,171 B (36.3 KiB). Per additional millisecond of `RTT_d` at 1 GbE 338,085 B x 1.1 = 371,893 B (363 KiB).

**Sensitivity** (computed with the formula, margin included; `PKT_MEM_SIZE` tier is the next power of two):

| Case | Total | Tier |
|---|---|---|
| Default: N=64, T=32, 2 ms | 3.45 MiB | **4 MiB** |
| N=64, T=32, 1 ms | 3.09 MiB | 4 MiB |
| N=64, T=32, 4 ms | 4.16 MiB | 8 MiB |
| N=64, T=32, 10 ms | 6.28 MiB | 8 MiB |
| N=64, T=32, 20 ms | 9.83 MiB | 16 MiB or DRAM |
| N=64, T=64 (TLS draft's 64 sessions), 2 ms | 4.58 MiB | 8 MiB |
| N=32, T=16, 2 ms | 2.28 MiB | 4 MiB (2.5 MiB if non-power-of-two macros are allowed) |
| N=128, T=64, 2 ms | 5.77 MiB | 8 MiB |
| N=256, T=128, 2 ms | 10.42 MiB | 16 MiB or DRAM |
| N=1024, T=256, 2 ms | 29.24 MiB | DRAM |
| `FEAT_10G`: R = 1,250,000,000 B/s, N=64, T=32, 2 ms | 9.83 MiB | 16 MiB on-chip or DRAM |

SRAM macros need not be power-of-two sized; the tier column is a convention. Hardware Engineer may choose any size at or
above the formula result.

- **EN-ARCH-016** [MUST] The packet memory provisioned for a build MUST be >= the Section 7.6 formula result for that build's `N_SOCKETS`,
`N_TLS_SESSIONS`, line rate and `RTT_d`, using the stated efficiencies. MEM (13) MUST publish the memory size of each build
configuration, and any deviation from a Section 7.6 input MUST be recorded with its recomputed total.

- **EN-ARCH-017** [MUST] XPT and TLS MUST account buffer occupancy in PBM cells held (truesize), not in payload bytes: the advertised TCP
receive window, the per-socket send quota and the TLS record buffers MUST be computed from cells held, so that a stream of
small segments cannot consume more than its share of SOCK.

- **EN-ARCH-019** [MUST] Each socket's guaranteed minimum (`S_snd`, `S_rcv`) MUST be reserved in SOCK at socket creation and MUST NOT be
borrowed by other sockets; the elastic remainder MUST be allocated first-come within a per-socket cap set by XPT (TCP 21,
`TCP.SNDBUF_MAX`, `TCP.RCVBUF_MAX`). Socket creation MUST fail with `ST_NO_BUF` when the guaranteed minimum cannot be
reserved.

---

## 8. Clock, reset and power domains (high level)

### 8.1 Clock domains

| Domain | Typical frequency | Blocks | Source |
|---|---|---|---|
| `clk_rx` / `clk_tx` (line) | 125 MHz (1G GMII/SGMII); 156.25 MHz (`FEAT_10G`, 64-bit XGMII) | PHY, MAC line side | PHY recovered / reference clock |
| `clk_core` | 250 MHz (128-bit datapath, sufficient for `FEAT_10G`; 1G may run 125 MHz) | MAC core side, NET, XPT, TLS record, PBM, CRY | PLT PLL |
| `clk_cpu` | 200-400 MHz | Control CPU, firmware blocks | PLT PLL |
| `clk_pcie` | PCIe user clock (125/250 MHz) | HIF PCIe side | PCIe hard IP |
| `clk_spi` | Host-driven SCLK, up to 50 MHz (QSPI: 4 lanes) | HIF SPI side | Host |
| `clk_ao` | 32.768 kHz | Always-on: wake, RTC, reset sequencer | Crystal/internal RC |

- **EN-ARCH-011** [MUST] Every clock-domain crossing MUST occur inside a block or at an IFC interface whose binding declares the
crossing (IFC 01 Section 3.3); no undeclared CDC is permitted.

### 8.2 Reset domains

| Reset | Scope | Trigger |
|---|---|---|
| POR | Entire device | Power-on, brown-out |
| Device warm reset | All except AO domain and sticky error logs | Host register write, watchdog, MGT FATAL policy |
| Function reset | Host-facing state (HIF queues, SCE sockets) | PCIe FLR / SPI reset command |
| Link reset | PHY + MAC line side | Link down, MGT command |
| Block soft reset | Single block | MGT via `cfg` (debug/recovery) |

- **EN-ARCH-012** [MUST] Every reset MUST leave all interfaces of the reset block in their defined idle state (IFC 01 Section 3.9)
and MUST release all PBM buffers the block owned. PBM MUST expose per-owner and per-pool buffer counts through IF-18 so
that release is observable on silicon (adopts VER finding TF-ARCH-07).

### 8.3 Power domains and states

Domains: AO (always-on), CORE (all logic and memories), PHY (SerDes/analog), HOSTIF (PCIe PHY). Device states:
`OFF`, `BOOT`, `READY` (active), `IDLE` (clock-gated, link up, wake on packet or doorbell), `SLEEP` (CORE retained,
PHY low power, wake on host or WoL), `FAULT`. PCIe D-states and ASPM map onto these in HIF (12); detailed sequencing
in MEM (13).

---

## 9. Cross-cutting design rules

1. **Security partition.** Secret key material exists only in KEY and CRY (IF-11). Every other interface
   carries key *handles*.
   - **EN-ARCH-013** [MUST] Secret key bytes MUST NOT be carried on any interface other than IF-11, and MUST NOT be
     exposed by any CSR readable by the host or the control CPU. *Ref:* VER TF-ARCH-03.
2. **Lifecycle TEST and test mode (two nested layers, never independent).** The SEC (31) lifecycle state `TEST` is
   the gate, and is owned by the Security Engineer. ARCH "test mode" is a runtime enable that exists only inside
   that gate: it can be entered only while the lifecycle state is `TEST`, and only through the entry and exit
   procedure defined in `spec/31-security.md` (this file does not define that procedure). The two are not
   alternative or parallel mechanisms. *Ref:* Project Lead ruling closing OI-ARCH-21, 2026-12-04 19:10 PT.
   - **EN-ARCH-014** [MUST] Test mode MUST be enterable only while the device lifecycle state is `TEST`, and only
     through the entry and exit procedure defined by the Security Engineer in SEC (31). Leaving lifecycle `TEST`
     MUST force test mode off. Test mode MUST NOT be enterable in any later lifecycle state (including production)
     and MUST NOT be made available there by an authenticated procedure or any other path. The active or inactive
     state of test mode MUST be visible in a REG status register. *Ref:* OI-ARCH-21 resolved 2026-12-04.
   - **EN-ARCH-020** [MUST] IF-12 and IF-17 test-mode operations (`tm_seed`, `tm_reseed`, `tm_status`, `tm_scale`,
     `tm_warp`, `tm_freeze`), and IF-10 EPHEMERAL `key_import` used for RFC 8448 replay, MUST succeed only while
     test mode is active, which implies that the lifecycle state is `TEST`; they MUST return `ST_PERM` otherwise.
     While test mode is active: (a) IF-12 `get` is deterministic from the last `tm_seed`, and a `tm_seed` is
     required before the first `get`; (b) IF-17 time-acceleration, warp and freeze operations are available.
     Zeroization, sticky taint and attestation on entry and exit are defined by the Security Engineer in SEC (31),
     not here. *Ref:* IFC EN-IFC-029; SEC (31).
3. **Non-security diagnostics.** PHY and MAC loopbacks, counters, and buffer-occupancy snapshots that do not
   expose secret key material or TLS plaintext are ordinary management functions. They are not test mode.
   - **EN-ARCH-021** [MUST] Those non-security diagnostics MUST be available in every lifecycle state through MGT
     and MUST NOT be gated by test mode or by lifecycle `TEST`. Interface examples: IF-02 loopback and PRBS
     controls, IF-18 counters, IF-16 / IF-18 buffer-occupancy snapshots, and IF-20 transaction trace that does not
     carry keys or TLS plaintext (EN-IFC-026). Connecting IF-11 (the secret plane) to a trace or debug path is not
     a non-security diagnostic and remains gated by test mode (EN-IFC-025).
4. **Observability.** Every interface is monitorable (IFC 01 Section 3.10); the `trace` interface IF-20 is a
   non-security diagnostic as constrained by EN-ARCH-021 and EN-IFC-026.
5. **Configurability.** All runtime configuration flows through MGT; blocks do not read NVM directly except BOOT
   and KEY.

---

## 10. Key design decisions

| ID | Decision | Rationale | Alternatives rejected |
|---|---|---|---|
| D-01 | Logical blocks with transport-agnostic interfaces; realization (RTL/FW) per block | Lets owners move work between RTL and FW without changing neighbours; VER reuses BFMs (EN-VER-003) | Fixed RTL-only stack (inflexible, slow to spec), FW-only stack (cannot reach 1G/10G with TLS) |
| D-02 | Fast path in RTL, slow path in firmware on one control CPU | Line rate with bounded silicon; protocol corner cases stay in updatable firmware | Multiple CPUs (cost); all-RTL TCP control (verification burden) |
| D-03 | Shared packet memory with descriptor/handle passing, refcounts | Zero-copy across layers; retransmit without copy | Per-block private buffers (copies, memory fragmentation) |
| D-04 | Credit-based flow control on every queue; reserved CTRL pool | Bounded memory, deadlock freedom, per-connection isolation | Drop-on-full (breaks TCP semantics internally) |
| D-05 | Lower layer owns vertical data-path interfaces; server owns request/response; producer owns events | One owner per interface (charter rule) with a deterministic assignment | Architect owns all (bottleneck) |
| D-06 | TLS sits between SCE and XPT and owns (opens) the XPT connection of a TLS socket | Plain and TLS sockets share XPT and SCE; TLS can be enabled per socket | TLS inside XPT (couples owners), TLS on host (defeats purpose) |
| D-07 | Keys by handle; KEY<->CRY private secret plane | Minimises secret exposure; simplifies threat model | Keys in TLS session table (exposed to CPU) |
| D-08 | Both PCIe and SPI/QSPI behind one HIF queue model | Same SCE and socket semantics for PC and MCU hosts; one driver model | Separate device variants with different command sets |
| D-09 | Socket send = copy into device buffer (baseline) | Simple host buffer lifetime, fits SPI hosts | Zero-copy only (OI-ARCH-08: Architect default keeps copy for v1) |
| D-10 | Small buffer cells (`CELL_SIZE` 256 B) with chaining | Frames of 64 B to 1514 B waste at most 1 cell; storage efficiency 0.94 for full segments vs 0.71 with 2048 B cells, and small-segment floods cannot exhaust memory at 8x the rate | 2048 B cells (simple DMA, but 29% loss on full segments and 1 cell per tiny frame); two cell sizes (extra PBM complexity) |
| D-11 | Capacity is a build-time parameter set with a published sizing formula (Section 7.6) | Lets Scott change sockets, TLS sessions or design RTT and read off the memory cost; default fits 64 sockets + 32 TLS sessions in 4 MiB at 1 GbE | Fixed memory size with no derivation |
| D-12 | One host queue/command model over both PCIe and SPI/QSPI (EN-ARCH-015) | One SCE, one REG map and one driver core serve PC and MCU hosts | Separate command sets per transport |

---

## 11. Glossary

| Term | Definition |
|---|---|
| Block | A device component with explicit IFC interfaces and one owning module (Section 3.2). |
| Binding | The concrete transport of an interface: HW stream, descriptor ring, FW message, CSR (IFC 01 Section 3.3). |
| BFM | Bus functional model (VER usage). |
| Buffer cell | Fixed-size PBM memory unit (`CELL_SIZE`, default 256 B). |
| Buffer handle (`buf_h`) | Opaque reference to a PBM cell or chain; owning it means the right to read, write, pass or free it. |
| Credit | Permission for a producer to post one unit (descriptor, byte block) to a consumer. |
| conn_id | XPT connection-table index (internal). |
| sess_id | TLS session-table index (internal). |
| sock_id | Host-visible socket handle, mapped by SCE. |
| key_h | KEY key-slot handle. |
| Control CPU | Embedded processor in PLT running slow-path firmware for NET, XPT, TLS, SCE, MGT, BOOT stage 2. |
| Fast path / slow path | Per-packet RTL processing / exception and per-connection firmware processing (Section 4). |
| Exception channel | The part of an interface that carries packets the fast path hands to a slow path. |
| Feature tag | Name of an optional feature (`FEAT_10G`, `FEAT_PCIE`, `FEAT_QSPI`, `FEAT_TLS12`, `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_L2PT`, `FEAT_ZCOPY`). |
| Build configuration | Feature tags + numeric parameters (Section 7.5). |
| Drop point | A place where the device may discard a packet (Section 7.4). |
| Poisoned descriptor | Descriptor whose `err` flag marks data known to be corrupt. |
| Record | TLS record (header + protected payload). |
| SQ / CQ | Host submission / completion queue (HIF). |
| Doorbell | Host write that tells HIF a queue has new entries. |
| Test mode | Runtime enable that can be entered only while the SEC (31) lifecycle state is `TEST`, via the entry and exit procedure in SEC (31). Leaving `TEST` forces it off; it is permanently unavailable in later lifecycle states (Section 9, OI-ARCH-21 resolved). Not the same as non-security diagnostics (EN-ARCH-021). |
| `N_SOCKETS`, `N_TLS_SESSIONS` | Build-time capacity parameters: host-visible sockets (default 64) and TLS sessions (default 32). Replace the retired names `N_SOCK`, `N_TLS`. |
| BDP | Bandwidth-delay product, `R x RTT_d` (Section 7.6). |
| `RTT_d` | Design round-trip time used for buffer sizing (default 2 ms). |
| Truesize | Buffer occupancy measured in PBM cells held rather than payload bytes (EN-ARCH-017). |
| Elastic / guaranteed buffers | SOCK memory shared first-come per socket cap / per-socket minimum reserved at socket creation (EN-ARCH-019). |
| Cell | See Buffer cell; default 256 B. |
| Trust anchor | Root CA public key/certificate in KEY used for chain validation. |
| WoL | Wake on LAN. |

---

## 12. Open issues

Status values: **RESOLVED** (ruled by Project Lead, 2026-12-04), **PROVISIONAL, pending Scott** (Project Lead ruled provisionally,
2026-12-04), **Architect default** (decision delegated to the Systems Architect by the Project Lead, 2026-12-04), **OPEN**.

| ID | Status | Issue | Ruling / default and rationale | Needs |
|---|---|---|---|---|
| OI-ARCH-01 | RESOLVED (Project Lead, 2026-12-04) | Owner of the device-side socket command engine (SCE). | SCE is owned by the Host Software Interface Engineer in `spec/43-socket-engine.md`. The charter module map now includes this row. | none |
| OI-ARCH-02 | RESOLVED (Project Lead, 2026-12-04) | Owner of the control CPU and firmware platform. | Control CPU and firmware platform (runtime, task model, IPC, FW_MSG transport) are specified in `spec/13-platform.md`, Hardware Engineer. IFC Section 3.8 states only the interface-level behavior. | Hardware Engineer to include it in 13 |
| OI-ARCH-03 | RESOLVED (Project Lead, 2026-12-04) | PCIe and SPI/QSPI: one die or separate products. | One die, strap-selected, one active per boot, identical queue/command model above the transport: `EN-ARCH-015`. | Hardware Engineer (HIF 12), Host SW Interface Engineer (REG 40) conform |
| OI-ARCH-04 | PROVISIONAL, pending Scott (ruled by Project Lead, 2026-12-04) | Capacity: sockets, TLS sessions, memory. | Build-time parameters `N_SOCKETS` = 64 and `N_TLS_SESSIONS` = 32. Sizing formula and arithmetic in Section 7.6; default `PKT_MEM_SIZE` = 4 MiB on-chip (3.45 MiB required, 13.8% headroom). TLS (30) Section 16 assumed 64 sessions (needs 8 MiB at 2 ms RTT, Section 7.6 table); TLS to restate its limits as functions of `N_TLS_SESSIONS`. | Scott confirms defaults and `RTT_d`; TLS, MEM owners align |
| OI-ARCH-05 | Architect default | Mandatory TLS algorithm set. | TLS 1.3: TLS_AES_128_GCM_SHA256 MUST (RFC 8446 Section 9.1); TLS_AES_256_GCM_SHA384 SHOULD; TLS_CHACHA20_POLY1305_SHA256 SHOULD, in CRY hardware if area permits, no firmware fallback required at line rate, capability bit in REG. Key exchange: X25519 and secp256r1 MUST. Signatures: ecdsa_secp256r1_sha256 and rsa_pss_rsae_sha256 verify MUST; rsa_pkcs1_sha256 verify (certificates) MUST; ECDSA P-384 SHOULD; RSA signing MAY. Rationale: the RFC 8446 mandatory set plus what real servers present; AES-GCM is the line-rate engine. Post-quantum hybrids are not decided here (TLS OI-TLS-04). | Security Engineer object via OI-TLS/OI-SEC |
| OI-ARCH-06 | Architect default | Baseline HW/FW partition (Section 4). | As Section 4 until the owners object: per-packet work in RTL, per-connection and rare work in firmware. Rationale: line rate with bounded silicon and updatable corner cases. | Protocol Stack, Security, Hardware Engineers confirm |
| OI-ARCH-07 | Architect default | TLS throughput at `FEAT_10G`. | `EN-ARCH-004` applies when `FEAT_10G` is on for AES-GCM suites (AES_128 and AES_256); ChaCha20-Poly1305 is not required at 10G rate. Build parameter `N_AEAD_LANES` = 2 when `FEAT_10G` is on, 1 at 1G, where a lane is a fully pipelined 128-bit-per-cycle AES-GCM datapath at `clk_core` = 250 MHz (32 Gb/s per lane, so 10 Gb/s full duplex = 20 Gb/s needs 1 lane of throughput; the second lane gives independent TX/RX lanes and headroom). Packet memory for `FEAT_10G`: Section 7.6 (9.83 MiB at 2 ms). | Security Engineer (CRY area), Hardware Engineer |
| OI-ARCH-08 | Architect default | Host send/receive copy vs zero-copy. | v1 is copy: `send()` completes once bytes are in PBM, `recv()` copies into the host buffer (D-09). Zero-copy is not in v1; tag `FEAT_ZCOPY` is reserved for a PCIe-only option. Rationale: simple host buffer lifetime and SPI hosts cannot do zero-copy. | Host SW Interface Engineer (API 41, SCE 43) |
| OI-ARCH-09 | PROVISIONAL, pending Scott (ruled by Project Lead, 2026-12-04) | Raw Ethernet (L2 pass-through) path to a PC host. | Out of v1. IF-25 `l2pt` stays reserved; feature tag `FEAT_L2PT` reserved. Consequence: the device owns the IP addresses and ARP/ND of its interface; a PC host OS cannot share them. | Scott confirms |
| OI-ARCH-10 | Architect default | PTP / 802.1AS and hardware timestamps. | Out of v1. MAC keeps the 64-bit RX/TX timestamp field in descriptors (IF-03) for future use. Rationale: not in the working assumptions; field costs nothing. | none |
| OI-ARCH-11 | Architect default | DTLS, QUIC, raw IP sockets. | Out of v1. UDP and TCP sockets only. Rationale: not in the working assumptions; QUIC and DTLS would need a separate engine. | none |
| OI-ARCH-12 | Architect default | Jumbo frames. | Feature tag `FEAT_JUMBO`, off by default, MTU 1500; when enabled MTU 9000 (frame 9018 B). Cell chaining carries it with no PBM change. The Section 7.6 sizing assumes `FEAT_JUMBO` off. | Hardware Engineer (MAC) |
| OI-ARCH-13 | Architect default | Clock frequencies in Section 8.1. | Indicative only; final values in MEM (13). | Hardware Engineer |
| OI-ARCH-14 | RESOLVED (Verification Engineer aligned 2026-12-04; closed by Systems Architect in v0.7) | VER (50) Section 1.3 used a provisional block diagram and placeholder interface names. | VER Section 1.3 now points to ARCH Section 3, uses IF-xx IDs, the BFM table in VER Section 5.2.3 covers IF-01..27, and EN-VER-067 states that VER owns no interfaces. Remaining VER Section 16.2 / OI-VER-03/08/23 asks are addressed in v0.7: measurable EN-ARCH-004, MUST NOT wording in EN-ARCH-007/013 and EN-IFC-016, byte and time bound in EN-ARCH-010, drop counts already EN-ARCH-018 (no new ID), EN-IFC-023 MUST, IF-12/IF-17 test-mode IDL, latency classes in EN-IFC-017, canonical `FEAT_*` tags including `FEAT_EEE` and `FEAT_TLS12`. | none |
| OI-ARCH-15 | RESOLVED (Project Lead, 2026-12-04) | Trusted wall-clock time. | The host sets time through MGT (IF-17 `utc_set`); on-device SNTP is a MAY and, if built, disabled by default and enabled only by MGT policy. | none |
| OI-ARCH-16 | OPEN | SEC (31) sub-block names (CE, PKA, TRNG, DRBG, KS, OTP, SROM, SCTL) vs ARCH blocks. | ARCH keeps CRY, KEY, BOOT as architectural blocks that contain those sub-blocks (Section 3.2). | Security Engineer confirm |
| OI-ARCH-17 | Architect default | TLS 0-RTT and TCP data with SYN. | `FEAT_TFO` is an optional tag; the 0-RTT client is available only with `FEAT_TFO` or after ESTABLISHED. Keys by handle only (EN-ARCH-013 agrees with TLS EN-TLS-142). | Protocol Stack Engineer |
| OI-ARCH-18 | Architect default | Strap/fuse selection of host interface and PHY `IF_MODE`. | PLT latches `HOST_SEL[1:0]` (00 PCIe, 01 SPI, 10 QSPI, 11 reserved) and `IF_MODE[2:0]` (PHY 10 enumeration) from straps at POR. In lifecycle state production, a programmed OTP strap-override field (lockable, defined by SEC) takes precedence over the pins. The values are readable in a REG status register. Rationale: straps work in bring-up without OTP; OTP stops pin tampering in the field. | Hardware Engineer (13 bring-up table), Security Engineer (OTP map) |
| OI-ARCH-19 | Architect default | `CELL_SIZE`. Changes the earlier 2048 B assumption. | 256 B with chaining (D-10, Section 7.6). Data ports (DMA, CRY, MAC) MUST accept chained buffers. Rationale: storage efficiency and small-frame floods. | Hardware Engineer (PBM), Security Engineer (CRY scatter-gather) |
| OI-ARCH-20 | Architect default | Where TLS handshake memory lives. | In control-CPU SRAM, not packet memory: `TLS_MAX_HANDSHAKES` 8 x 24 KiB = 192 KiB (TLS 30 Section 16). MEM (13) CPU SRAM budget MUST include it. | Hardware Engineer |
| OI-ARCH-21 | RESOLVED (Project Lead, 2026-12-04 19:10 PT; supersedes the earlier Architect default) | "Test mode" vs lifecycle state `TEST`. | Two nested layers, never independent. Lifecycle `TEST`, owned by SEC, is the gate. ARCH test mode is a runtime enable that can be entered only while the lifecycle is `TEST`, through the entry and exit procedure in `spec/31-security.md`. Leaving `TEST` forces test mode off; test mode is permanently unavailable in later lifecycle states (not available in production after an authenticated SEC entry). Non-security diagnostics are not test mode and are available in every lifecycle through MGT (EN-ARCH-014, EN-ARCH-020, EN-ARCH-021, EN-IFC-029). | none |
| OI-ARCH-22 | Architect default | Socket buffer defaults in TCP (21) Section 8 (64 KiB send and 64 KiB receive default x 64 sockets = 8 MiB) exceed the SOCK pool. | Treat `TCP.SNDBUF_*` / `RCVBUF_*` as per-socket caps on an elastic share, with a guaranteed 8 KiB + 8 KiB per socket (EN-ARCH-019); SOCK pool is the `TCP.MEM_POOL_BYTES` value (2656 KiB at the 4 MiB default); `L3.REASM_BYTES_MAX` = 32 KiB adopted. Answers TCP OI-TCP-01 and L3 OI-L3-01. | Protocol Stack Engineer confirm |
| OI-ARCH-23 | Architect default | Internal (non-host-visible) connections. | `N_INT_CONN` = 8 (DHCPv4, DHCPv6 per LIF, `DNS_INFLIGHT_MAX` 4, one DNS-over-TCP), outside `N_SOCKETS`, buffers from CTRL (L3 EN-L3-503). | Protocol Stack Engineer confirm |
| OI-ARCH-24 | Architect default | Energy-Efficient Ethernet tag (VER TF-PHY-01, OI-VER-23). | `FEAT_EEE` is in the canonical list, default off. PHY (10) already specifies EEE behavior and used `FEAT_EEE`; that name is now official. | Hardware Engineer (PHY, MAC) |
