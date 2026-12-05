# 00 - System Architecture (ARCH)

| Field | Value |
|---|---|
| Module ID | ARCH |
| File | spec/00-architecture.md |
| Owner | Systems Architect |
| Reports to | Project Lead |
| Status | Draft 1 (first cut, being refined in place) |
| Version | 0.5 |
| Last updated | 2026-12-04 |
| Companion | spec/01-interfaces.md (IFC): interface conventions and the internal interface catalog |
| Sibling state at drafting | VER (50), L3 (20), TLS (30), SEC (31) drafts present (all written before ARCH/IFC). ARCH adopts VER's feature tags and test-mode asks (Section 9); IFC 01 Section 4.3 maps their provisional interface names to IF IDs. |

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

ARCH does **not** define block internals, register addresses, wire formats on the host bus, or protocol
behavior. Those belong to the module owners listed in Section 3. Interface contracts between blocks are in IFC (01).

---

## 2. Product baseline and feature tags

Working assumptions from Project Lead (2026-12-04). Any disagreement is recorded as an open issue.

| Item | Baseline | Option (feature tag) |
|---|---|---|
| Ethernet rate | 1000BASE-T / SGMII / RGMII, 1 Gb/s full duplex | 10 Gb/s (`10G`): XGMII/USXGMII/10GBASE-R |
| Host attach | PCIe (`PCIE`) **and** SPI/QSPI (`QSPI`) in the same design; one active per boot (A-ARCH-02) | - |
| Network layer | IPv4 + IPv6 dual stack, ARP, NDP, ICMPv4/v6, DHCPv4, SLAAC (+ DHCPv6 SHOULD), DNS stub resolver | - |
| Transport | TCP and UDP | TCP Fast Open (`TFO`) |
| Security | TLS 1.3 client and server (required) | TLS 1.2 (`TLS12`) |
| Sockets | `N_SOCK` = 64 concurrent sockets (any mix of TCP/UDP/listen) | Design parameter, up to 1024 |
| TLS sessions | `N_TLS` concurrent TLS sessions; baseline 16 (A-ARCH-05, OI-ARCH-04) | Up to `N_SOCK` |

`EN-ARCH-001` Every optional feature MUST be identified by a feature tag. A build configuration is the set of
enabled feature tags plus numeric parameters (`N_SOCK`, `N_TLS`, `PKT_MEM_SIZE`, `N_HQ`). Module files MUST
mark requirements that apply only under a tag with that tag.

Feature tags (shared with VER): `10G`, `PCIE`, `QSPI`, `TLS12`, `TFO`, `JUMBO`, `L2PT` (raw L2 pass-through,
OI-ARCH-09).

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

`EN-ARCH-002` The device MUST be composed of exactly the blocks in the table below. A block MUST communicate with
another block only through an interface listed in the IFC (01) catalog. Adding, removing or splitting a block
requires a change to this table by the Systems Architect.

| Block | Name | Module (file) | Owner role | Responsibilities | Baseline realization |
|---|---|---|---|---|---|
| PHY | PHY / PCS / SerDes | PHY (10) | Hardware Engineer | Line coding (1000BASE-X/SGMII PCS, 10GBASE-R PCS for `10G`), RGMII/SGMII/USXGMII adaptation to external copper PHY, MDIO master (C22/C45), auto-negotiation, link-state detection, EEE (MAY) | RTL |
| MAC | Ethernet MAC | MAC (11) | Hardware Engineer | Framing, preamble/SFD, FCS gen/check, padding, IFG, unicast/multicast/broadcast filtering, VLAN tag insert/strip, 802.3x pause and PFC (MAY), RX/TX statistics, frame timestamps, writing RX frames into PBM and reading TX frames from PBM | RTL |
| HIF | Host interface | HIF (12) | Hardware Engineer | PCIe endpoint (BARs, MSI-X, DMA engine) **or** SPI/QSPI target (framing, CRC, IRQ pin); host queue manager (submission/completion queues, socket data rings, doorbells); interrupt moderation; host-bus error handling | RTL |
| PBM | Packet buffer manager | MEM (13) | Hardware Engineer | Packet memory (on-chip SRAM, optional external DRAM), fixed-size buffer cells, free lists per pool, reference counts, chaining, ECC, pool pressure signalling | RTL |
| PLT | Platform | MEM (13) | Hardware Engineer | Clock generation and domains, reset sequencing, power states, internal CSR bus fabric, hardware timer wheel service and wall clock, NVM (QSPI flash) controller, generic I2C master (SFP, sensors), interrupt controller for firmware, strap latching, control CPU subsystem (CPU, ITCM/DTCM, IPC mailboxes) on which firmware blocks run | RTL (+ CPU HW) |
| NET | Network layer | L3 (20) | Protocol Stack Engineer | IPv4/IPv6 header build/parse/validate, header checksum, fragmentation/reassembly, source address and route selection, neighbor cache (ARP/NDP), ICMPv4/v6 (echo, errors, PMTU), DHCPv4 client, SLAAC/DHCPv6, DAD, DNS stub resolver, multicast membership (MLD/IGMP as needed for ND). DHCP and DNS run as internal clients of XPT's UDP/TCP service (IF-07) from a reserved pool | Fast path RTL; control/ARP/ND/ICMP-gen/DHCP/DNS firmware |
| XPT | Transport engine | TCP (21) | Protocol Stack Engineer | TCP state machine, connection table (`N_SOCK`), 5-tuple lookup, sequence/ACK processing, reassembly queue, send/receive buffers, segmentation (MSS), retransmission, RTO/delayed-ACK/keepalive/TIME_WAIT timers, congestion control, flow control (rwnd), UDP send/receive, L4 checksums, ephemeral port allocation, ISN generation | Established-state fast path RTL; setup/teardown, congestion control, timers firmware |
| TLS | TLS engine | TLS (30) | Security Engineer | TLS 1.3 (and `TLS12`) handshake state machines (client/server), certificate chain validation, key schedule, record layer framing, sequence numbers, record protection via CRY, alerts, KeyUpdate, session tickets/PSK resumption, SNI/ALPN | Record layer RTL; handshake firmware |
| CRY | Crypto engines (SEC sub-blocks CE, PKA, TRNG, DRBG) | SEC (31) | Security Engineer | AES-GCM, ChaCha20-Poly1305, SHA-256/384, HMAC, HKDF, X25519, ECDH/ECDSA P-256 (P-384 SHOULD), RSA-2048/3072 verify (RSA sign MAY), DRBG (SP 800-90A) seeded from TRNG (SP 800-90B) | RTL |
| KEY | Key store (SEC sub-blocks KS, OTP) | SEC (31) | Security Engineer | OTP root-of-trust/lifecycle/anti-rollback fuses, key slots referenced by handle, key import/generate/derive, key usage policy, device identity key, trust-anchor store, sealed persistence via NVM; secret material never leaves KEY/CRY | RTL + firmware policy |
| BOOT | Secure boot, lifecycle, debug gate (SEC sub-blocks SROM, SCTL) | SEC (31) | Security Engineer | Boot ROM, firmware image authentication and anti-rollback, measured boot record, A/B firmware update, lifecycle FSM, debug lockdown, tamper/fault sensors, zeroization, test-mode gating | ROM + RTL + firmware |
| SCE | Socket command engine | API (41) - see OI-ARCH-01 | Host Software Interface Engineer | Device-side socket layer: parse host socket commands, socket handle table (host `sock_id` -> `conn_id`/`sess_id`), dispatch to XPT/TLS/NET, per-socket TX/RX data steering between HIF rings and XPT/TLS, completion generation, socket-level options and errors, host credit accounting | Firmware command parsing; RTL data steering |
| REG | Register file + mailbox | REG (40) | Host Software Interface Engineer | Host-visible register map (identity, capability, control, status, queue configuration), mailbox protocol for management commands, register-level access control | RTL |
| MGT | Management agent | MGT (42) | Host Software Interface Engineer | Device configuration (persisted and runtime), management command handling, statistics/telemetry aggregation, error/event collection and escalation, link management policy, firmware update orchestration (with BOOT), debug trace | Firmware |

Notes:
- Owner roles are from the charter module map. Two blocks (SCE, control CPU) are not named in the charter module
  map; ARCH assigns them provisionally (OI-ARCH-01, OI-ARCH-02).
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

---

## 4. Hardware / firmware partition (baseline)

`EN-ARCH-003` Every block MUST behave identically at its IFC interfaces regardless of whether it is realized in RTL,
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

`EN-ARCH-004` The fast path MUST sustain full-duplex line rate (1 Gb/s baseline; 10 Gb/s with `10G`) for plain TCP
with MSS >= 1460 and for TLS 1.3 with TLS_AES_128_GCM_SHA256 and 16 KiB records, aggregated over all connections,
without involving the control CPU per packet in the established state.

`EN-ARCH-005` Packets that the fast path does not handle (exceptions: unknown protocol, IP options requiring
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

`EN-ARCH-006` Payload data MUST NOT be copied between PBM buffers on the data path except where a transformation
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

`EN-ARCH-007` No block other than BOOT, PLT and the CRY/KEY services it uses MAY leave reset before BOOT has authenticated
the firmware image, except the HIF logic needed to expose the REG identity/status registers to the host.

### 6.4 Error escalation

| Class | Example | Handling |
|---|---|---|
| Transaction error | Invalid socket op, buffer exhausted | Status code in the response (IFC 01 Section 3.7); no escalation |
| Connection/session error | RST, TLS alert, timeout | Event to the consumer of that connection; socket error to host |
| Block correctable | ECC single-bit, CRC retry | Counted; `evt` severity INFO/WARN |
| Block uncorrectable, contained | ECC double-bit in one buffer | Poison descriptor, abort affected connection, `evt` ERROR |
| Device fatal | Firmware watchdog, interconnect hang, BOOT failure | `evt` FATAL -> MGT -> REG fatal status + host IRQ; device enters FAULT state awaiting host reset |

`EN-ARCH-008` Every detected hardware or firmware error MUST be either returned as a transaction status, delivered as a
connection event, or reported on IF-19 `evt`. Silent discard of an error is not permitted.

---

## 7. Memory, buffering and flow control

### 7.1 Memory map (logical)

| Memory | Contents | Owner |
|---|---|---|
| Packet memory (`PKT_MEM_SIZE`, baseline 2 MiB on-chip SRAM; external DRAM option, OI-ARCH-04) | RX/TX packet buffers, socket send/receive buffers, TLS record buffers | PBM |
| Connection table | XPT per-connection state (`N_SOCK` entries) | XPT |
| TLS session table | Per-session record state; secrets held in KEY | TLS |
| Key store SRAM | Key slots (not CPU-readable) | KEY |
| CPU TCM/SRAM | Firmware code/data | PLT |
| Host queue context | SQ/CQ/ring state | HIF |

### 7.2 Buffer pools

PBM provides fixed-size cells (`CELL_SIZE` baseline 2048 B; chaining for larger payloads) in separate pools:

| Pool | Users | Purpose |
|---|---|---|
| RX_INGRESS | MAC (alloc), all downstream | Received frames |
| TX | HIF, TLS, XPT, NET | Host TX data, records, headers |
| SOCK | XPT, TLS | Socket send/receive buffering beyond in-flight frames |
| CTRL (reserved) | NET/XPT/TLS slow path, MGT | ACKs, RSTs, ARP/ND, ICMP, handshake messages |

`EN-ARCH-009` PBM MUST guarantee a reserved CTRL pool such that exhaustion of RX_INGRESS, TX or SOCK pools cannot prevent
generation of ACK, RST, ARP/ND, ICMP error messages, TLS alerts, or management responses.

### 7.3 Flow-control chain

```mermaid
flowchart LR
  HostRX[Host RX buffers posted] -- credits --> HIF -- IF-13 credits --> SCE -- IF-08 credits --> TLS -- IF-07 consume --> XPT -- rwnd --> Peer
  Peer -- ACK/rwnd/cwnd --> XPT -- IF-07 tx space --> TLS -- IF-08 credits --> SCE -- IF-13 credits --> HIF -- ring space --> HostTX[Host send]
```

`EN-ARCH-010` Backpressure MUST propagate end to end without unbounded internal queuing: a slow host reader MUST result in a
shrinking TCP receive window for that connection only, and a slow peer MUST result in host `send()` blocking or returning
EAGAIN for that socket only.

### 7.4 Defined drop points

Frames/datagrams may be dropped only at: MAC RX (FCS error, filter miss, RX_INGRESS exhausted), NET RX (invalid
header, reassembly timeout/limit, no route for ICMP reply), XPT RX (out-of-window segments per RFC 9293, UDP no
socket/no credit), and neighbor hold-queue overflow. Every drop MUST be counted (EN-ARCH-008 applies).

### 7.5 Scaling parameters

| Parameter | Baseline | Range | Affects |
|---|---|---|---|
| `N_SOCK` | 64 | 16-1024 | SCE handle table, XPT connection table, HIF ring count |
| `N_TLS` | 16 | 0-`N_SOCK` | TLS session table, record buffers |
| `PKT_MEM_SIZE` | 2 MiB | 512 KiB - 64 MiB (DRAM) | PBM |
| `N_HQ` (host queue pairs) | 4 | 1-64 (SPI: 1-2) | HIF, REG |
| `CELL_SIZE` | 2048 | 256-2048 (power of 2) | PBM |

---

## 8. Clock, reset and power domains (high level)

### 8.1 Clock domains

| Domain | Typical frequency | Blocks | Source |
|---|---|---|---|
| `clk_rx` / `clk_tx` (line) | 125 MHz (1G GMII/SGMII); 156.25 MHz (`10G`, 64-bit XGMII) | PHY, MAC line side | PHY recovered / reference clock |
| `clk_core` | 250 MHz (128-bit datapath, sufficient for `10G`; 1G may run 125 MHz) | MAC core side, NET, XPT, TLS record, PBM, CRY | PLT PLL |
| `clk_cpu` | 200-400 MHz | Control CPU, firmware blocks | PLT PLL |
| `clk_pcie` | PCIe user clock (125/250 MHz) | HIF PCIe side | PCIe hard IP |
| `clk_spi` | Host-driven SCLK, up to 50 MHz (QSPI: 4 lanes) | HIF SPI side | Host |
| `clk_ao` | 32.768 kHz | Always-on: wake, RTC, reset sequencer | Crystal/internal RC |

`EN-ARCH-011` Every clock-domain crossing MUST occur inside a block or at an IFC interface whose binding declares the
crossing (IFC 01 Section 3.3); no undeclared CDC is permitted.

### 8.2 Reset domains

| Reset | Scope | Trigger |
|---|---|---|
| POR | Entire device | Power-on, brown-out |
| Device warm reset | All except AO domain and sticky error logs | Host register write, watchdog, MGT FATAL policy |
| Function reset | Host-facing state (HIF queues, SCE sockets) | PCIe FLR / SPI reset command |
| Link reset | PHY + MAC line side | Link down, MGT command |
| Block soft reset | Single block | MGT via `cfg` (debug/recovery) |

`EN-ARCH-012` Every reset MUST leave all interfaces of the reset block in their defined idle state (IFC 01 Section 3.9)
and MUST release all PBM buffers the block owned.

### 8.3 Power domains and states

Domains: AO (always-on), CORE (all logic and memories), PHY (SerDes/analog), HOSTIF (PCIe PHY). Device states:
`OFF`, `BOOT`, `READY` (active), `IDLE` (clock-gated, link up, wake on packet or doorbell), `SLEEP` (CORE retained,
PHY low power, wake on host or WoL), `FAULT`. PCIe D-states and ASPM map onto these in HIF (12); detailed sequencing
in MEM (13).

---

## 9. Cross-cutting design rules

1. **Security partition.** Secret key material exists only in KEY and CRY (IF-11). Every other interface
   carries key *handles*. `EN-ARCH-013` No interface other than IF-11 MAY carry secret key bytes, and no CSR readable
   by the host or the control CPU MAY expose them.
2. **Test mode (VER ask).** A SEC-gated test mode MAY enable deterministic RNG output (IF-12) and time acceleration
   (IF-17). `EN-ARCH-014` Test mode MUST be unavailable in production lifecycle state unless enabled by an authenticated
   BOOT/SEC procedure, and its state MUST be visible in a REG status register.
3. **Observability.** Every interface is monitorable (IFC 01 Section 3.10); the `trace` interface IF-20 exports
   transaction-level events for debug and post-silicon.
4. **Configurability.** All runtime configuration flows through MGT; blocks do not read NVM directly except BOOT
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
| D-09 | Socket send = copy into device buffer (baseline) | Simple host buffer lifetime, fits SPI hosts | Zero-copy only (OI-ARCH-08 keeps as option) |

---

## 11. Glossary

| Term | Definition |
|---|---|
| Block | A device component with explicit IFC interfaces and one owning module (Section 3.2). |
| Binding | The concrete transport of an interface: HW stream, descriptor ring, FW message, CSR (IFC 01 Section 3.3). |
| BFM | Bus functional model (VER usage). |
| Buffer cell | Fixed-size PBM memory unit (`CELL_SIZE`). |
| Buffer handle (`buf_h`) | Opaque reference to a PBM cell or chain; owning it means the right to read, write, pass or free it. |
| Credit | Permission for a producer to post one unit (descriptor, byte block) to a consumer. |
| conn_id | XPT connection-table index (internal). |
| sess_id | TLS session-table index (internal). |
| sock_id | Host-visible socket handle, mapped by SCE. |
| key_h | KEY key-slot handle. |
| Control CPU | Embedded processor in PLT running slow-path firmware for NET, XPT, TLS, SCE, MGT, BOOT stage 2. |
| Fast path / slow path | Per-packet RTL processing / exception and per-connection firmware processing (Section 4). |
| Exception channel | The part of an interface that carries packets the fast path hands to a slow path. |
| Feature tag | Name of an optional feature (`10G`, `PCIE`, `QSPI`, `TLS12`, `TFO`, `JUMBO`, `L2PT`). |
| Build configuration | Feature tags + numeric parameters (Section 7.5). |
| Drop point | A place where the device may discard a packet (Section 7.4). |
| Poisoned descriptor | Descriptor whose `err` flag marks data known to be corrupt. |
| Record | TLS record (header + protected payload). |
| SQ / CQ | Host submission / completion queue (HIF). |
| Doorbell | Host write that tells HIF a queue has new entries. |
| Test mode | SEC-gated DFT state (Section 9). |
| Trust anchor | Root CA public key/certificate in KEY used for chain validation. |
| WoL | Wake on LAN. |

---

## 12. Open issues

Assumptions made by ARCH are labelled `A-ARCH-NN` and are tracked by the matching open issue.

| ID | Issue | Assumption in this draft | Needs |
|---|---|---|---|
| OI-ARCH-01 | The charter module map has no module for the device-side socket command engine (SCE). | A-ARCH-01: SCE belongs to API (41), owner Host SW Interface Engineer; or a new file `spec/43-socket-engine.md` with the same owner. | Project Lead decision |
| OI-ARCH-02 | No module covers the control CPU and the firmware runtime (RTOS, IPC, scheduling). | A-ARCH-02a: CPU hardware + IPC in MEM (13), Hardware Engineer; firmware runtime conventions in IFC (01) Section 3.8. | Project Lead decision |
| OI-ARCH-03 | PCIe and SPI/QSPI: one die with both, selected by strap, or separate SKUs? | A-ARCH-02: one design, both present, strap-selected, one active per boot. | Project Lead / Scott |
| OI-ARCH-04 | Packet memory size and TLS concurrency. 16 KiB max TLS record per direction per session makes 64 TLS sessions in 2 MiB tight. **Conflict:** TLS (30) Section 16 assumes `TLS_MAX_SESSIONS` = 64 (~2.1 MiB of TLS buffers alone, its OI-TLS-08). | A-ARCH-05: `PKT_MEM_SIZE` 2 MiB on-chip, `N_TLS` = 16 baseline, TLS SHOULD negotiate record_size_limit (RFC 8449); external DRAM option, or ~4.5 MiB on-chip, for `N_TLS` = 64. | Project Lead / Scott; TLS, MEM owners |
| OI-ARCH-05 | Mandatory TLS algorithm set. | A-ARCH-06: TLS_AES_128_GCM_SHA256 MUST; TLS_AES_256_GCM_SHA384 and TLS_CHACHA20_POLY1305_SHA256 SHOULD; X25519 + secp256r1; ECDSA P-256, RSA-PSS/PKCS1 verify. | Security Engineer |
| OI-ARCH-06 | Baseline HW/FW partition (Section 4) is an ARCH assumption. | A-ARCH-03 as in Section 4. | Protocol Stack, Security, Hardware Engineers confirm |
| OI-ARCH-07 | Throughput target for TLS at `10G` (crypto engine count/area). | A-ARCH-07: EN-ARCH-004 applies to `10G` too. | Project Lead / Scott |
| OI-ARCH-08 | Host send/receive semantics: copy vs zero-copy. | D-09 copy baseline; zero-copy optional for PCIe. | Host SW Interface Engineer |
| OI-ARCH-09 | "NIC in a PC": does the host OS also need a normal L2 NIC path (raw frames to the host stack) alongside offloaded sockets? Affects IP address sharing and ARP ownership. | A-ARCH-09: not in baseline; feature tag `L2PT` reserved, interface IF-25 reserved in IFC. | Project Lead / Scott |
| OI-ARCH-10 | Time sync (PTP/802.1AS) and hardware timestamps. | Out of scope; MAC keeps RX/TX timestamp field in descriptors for future use. | Project Lead |
| OI-ARCH-11 | DTLS, QUIC, raw IP sockets. | Out of scope for v1. | Project Lead |
| OI-ARCH-12 | Jumbo frames. | Optional tag `JUMBO` (9000 B MTU), cell chaining handles it. | Hardware Engineer |
| OI-ARCH-13 | Clock frequencies in Section 8.1 are indicative. | Final values in MEM (13). | Hardware Engineer |
| OI-ARCH-14 | VER (50) Section 1.3 uses a provisional block diagram (FW/control-plane box, MEM as buffer manager). | ARCH Section 3 supersedes it, as VER itself states; VER to realign (its OI-VER-02). | Verification Engineer |
| OI-ARCH-15 | Trusted wall-clock time for certificate validation (TLS OI-TLS-05, SEC OI-SEC-07). | Provided by PLT IF-17 `utc_now`; set by MGT from host; on-device SNTP/NTS optional (IFC OI-IFC-10). | Project Lead / Scott |
| OI-ARCH-16 | SEC (31) sub-block names (CE, PKA, TRNG, DRBG, KS, OTP, SROM, SCTL) vs ARCH blocks. | ARCH keeps CRY/KEY/BOOT as architectural blocks containing those sub-blocks (Section 3.2). | Security Engineer confirm |
| OI-ARCH-17 | TLS (30) EN-TLS-142 and ARCH EN-ARCH-013 agree that keys are by handle only; TLS 0-RTT needs TCP to queue data with SYN (`TFO`). | `TFO` is an optional tag; 0-RTT client is available only with `TFO` or after ESTABLISHED. | Protocol Stack Engineer |
| OI-ARCH-18 | Strap/OTP selection of host interface (PCIe vs SPI/QSPI) and PHY `IF_MODE` at boot (PHY OI-PHY-10). | Latched by PLT at POR, OTP override defined by SEC; listed in MEM (13) bring-up table. | Hardware Engineer, Security Engineer |
