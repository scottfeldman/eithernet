# 60 - Eithernet Data Sheet (DS)

| Module | DS | Version | 0.2 | Status | Draft | Owner | Systems Architect | Depends on | ARCH, IFC, PHY, MAC, HIF, MEM, L3, TCP, TLS, SEC, REG, API, MGT, SCE, VER |
|---|---|---|---|---|---|---|---|---|---|

| Item | Value |
|---|---|
| File | spec/60-datasheet.md |
| Requirement / open-issue IDs | `EN-DS-NNN` / `OI-DS-NN` |
| Last updated | 2026-12-04 19:28 PT (America/Los_Angeles) |
| Character | Living summary. **Informative**: it restates, and never overrides, the module specs. Every value cites its source by file, section or ID (EN-DS-001, EN-DS-007). |
| Ruling | Module DS created and assigned to the Systems Architect by the Project Lead, 2026-12-04. Hardware Engineer supplies pinout, electrical, timing, power and package content. |
| Source versions at this draft | ARCH 0.9, IFC 0.9, PHY 0.2, L3 0.3, TCP 0.3, TLS 0.1, SEC 0.1, REG 0.1, SCE 0.1, VER Draft 1. Not yet present: MAC (11), HIF (12), MEM (13), API (41), MGT (42). |

This document is **specification only**; it contains no source code. Keywords MUST, SHOULD and MAY are used as in RFC 2119 / RFC 8174 and appear only in the `EN-DS-NNN` governance requirements of Section 15. Everything else is descriptive. Units and endianness follow the charter: byte = 8 bits, registers little-endian, network fields big-endian, sizes in bytes unless stated, LSB = bit 0.

**How to read the status marks.** `[S]` = decided by Scott, 2026-12-04 19:14 PT (now in ARCH 0.9). `[P]` = provisional, pending Scott. `[D]` = Architect default, owners may object. `[R]` = ruled by Project Lead. `[V]` = VER proposal, not yet a requirement. `TBD` = no source yet (placeholder only; no number is implied). `[RES]` = reserved, not in v1.

---

## 0. Scope-sensitive items (single update point)

Scott decided the v1 scope on 2026-12-04 19:14 PT; ARCH 0.9 records those decisions (OI-ARCH-04 and OI-ARCH-09 resolved) and the Section 7.6 re-size. Other sections use **parameter names**; numeric defaults appear only here, in Section 2.1 and in Section 7 (EN-DS-003). When a value changes, update this table and re-run the Section 15 checklist.

| Item | Value | Status | Source |
|---|---|---|---|
| `N_SOCKETS` | 8 | `[S]` | ARCH 2, 7.5; OI-ARCH-04 resolved |
| `N_SOCKETS` range | 4-1024 | `[S]` / ARCH 7.5 | ARCH 7.5 |
| `N_TLS_SESSIONS` | 4 | `[S]` | ARCH 2, 7.5; OI-ARCH-04 resolved |
| `N_TLS_SESSIONS` range | 0 to `N_SOCKETS` | `[S]` | ARCH 7.5 |
| `PKT_MEM_SIZE` default | 2 MiB (2,097,152 B) on-chip SRAM | Derived; formula result 1.32 MiB (1,381,869 B), 34.1% headroom | ARCH 7.6, EN-ARCH-016; OI-ARCH-28 |
| `PKT_MEM_SIZE` range | 1-64 MiB (external DRAM above on-chip capacity); supported combinations in ARCH 7.6 and Section 7 | Derived | ARCH 7.5, 7.6, EN-ARCH-016 |
| 1.5 MiB cost-down | Possible (12.1% headroom at the default; `RTT_d` about 2.6 ms) | `[D]` | ARCH 7.6, OI-ARCH-28 |
| `RTT_d` | 2 ms | Sizing input | ARCH 7.6 |
| Default pool quotas (2 MiB; 8/4) | RX_INGRESS 128 KiB; REASM 32 KiB; TX 72 KiB; SOCK 1620 KiB; TLS_REC 132 KiB; CTRL 64 KiB | Derived | ARCH 7.2, 7.6 |
| `N_INT_CONN` | 8, derived per device: 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2 (8 to 14 for `L3.LIF_MAX` 1 to 4); not set independently | `[D]`, EN-ARCH-022 | ARCH 7.5 |
| `TMR_CAP` | 100 at the default (range 100 to 3,652), derived | `[D]`, EN-ARCH-023 | ARCH 7.5; EN-IFC-030 |
| Host attach in v1 | PCIe **and** SPI/QSPI on one die, strap-selected | `[S]` both stay in v1 | EN-ARCH-015; OI-ARCH-03, OI-ARCH-18 |
| Raw L2 pass-through | Out of v1 (`FEAT_L2PT` reserved) | `[S]` | ARCH 2; OI-ARCH-09 resolved |
| Test mode | Only in lifecycle `TEST`, never in later states; ordinary diagnostics available in every state | `[R]` | EN-ARCH-014, EN-ARCH-021; OI-ARCH-21 |

---

## 1. Description

Eithernet is an edge Ethernet device (NIC class) that terminates the network in hardware and firmware and exposes an **L4 interface**: a full TCP/IP stack plus TLS, presented to the host as a socket API suited to embedded applications (PROJECT.md Goal). It attaches to a host over SPI/QSPI (embedded MCU/SoC) or PCIe (a PC) (ARCH 2, EN-ARCH-015). The host never sees Ethernet frames in v1 (OI-ARCH-09).

Per-packet work at line rate runs in RTL (fast path); per-connection and rare work runs as firmware on one on-chip control CPU (ARCH 4, EN-ARCH-003, EN-ARCH-004).

### 1.1 Key features (summary)

- 1 Gb/s full-duplex baseline; 10 Gb/s option (`FEAT_10G`). One network port (EN-PHY-001, EN-PHY-003, EN-PHY-006).
- IPv4 and IPv6 dual stack, ARP, NDP, ICMPv4/v6, DHCPv4, SLAAC, DNS stub resolver; DHCPv6 client with `FEAT_DHCP6` (on in v1, SHOULD at product level) (ARCH 2; EN-ARCH-026; L3 20).
- TCP (NewReno default, CUBIC with `FEAT_CUBIC`, SACK, RACK-TLP) and UDP; TCP Fast Open as an option (`FEAT_TFO`) (ARCH 2; TCP 21).
- TLS 1.3 client and server in the device (AES-128-GCM and AES-256-GCM required; ChaCha20-Poly1305 with `FEAT_CHACHA`, on in v1, SHOULD); TLS 1.2 as an option (`FEAT_TLS12`) (EN-ARCH-024, EN-TLS-001, EN-TLS-002).
- Hardware crypto: AES-GCM, SHA-2, ECDSA/ECDH P-256 and P-384, X25519, RSA verify, TRNG and DRBG, with keys held by handle and never readable by the host (EN-SEC-010 to EN-SEC-013, EN-ARCH-013).
- Secure boot with A/B authenticated firmware update, anti-rollback, lifecycle states, debug lockdown, device identity and attestation (SEC 8 to 11).
- Capacity set at build time by `N_SOCKETS` (default 8) and `N_TLS_SESSIONS` (default 4); default `PKT_MEM_SIZE` 2 MiB, sized by the ARCH 7.6 formula (EN-ARCH-016).
- One host queue and command model over both host transports (EN-ARCH-015); one register map for both (EN-REG-007).
- Counters on every drop point, event reporting, health, logs, crash dump, firmware update and attestation through the host command set (EN-ARCH-018, REG 9.3).

---

## 2. Feature tags and build options

The canonical tag list is ARCH Section 2 (Systems Architect owns it). This table mirrors it; ARCH governs (EN-DS-004). A feature absent from the build is reported through the REG capability registers (REG 4.3, CAP0).

| Tag | Meaning | v1 default | Source |
|---|---|---|---|
| `FEAT_10G` | 10 Gb/s Ethernet (10GBASE-R, USXGMII) | off (1 Gb/s baseline) | ARCH 2; EN-PHY-003, EN-PHY-004 |
| `FEAT_PCIE` | PCIe host-attach logic present | on (both transports stay in v1, `[S]`) | ARCH 2, 3.3; EN-ARCH-015 |
| `FEAT_QSPI` | SPI/QSPI host-attach logic present (SPI and QSPI modes) | on | ARCH 2, 3.3; EN-ARCH-015 |
| `FEAT_TLS12` | TLS 1.2 in addition to required TLS 1.3 | off | ARCH 2; EN-TLS-002, EN-TLS-013 |
| `FEAT_TFO` | TCP Fast Open (RFC 7413); also enables TLS 1.3 0-RTT data with SYN | off | ARCH 2, OI-ARCH-17; EN-TCP-410 |
| `FEAT_JUMBO` | Jumbo frames, MTU 9000 (9018 B untagged, 9022 B with one VLAN tag) | off; MTU 1500 | ARCH 2; EN-ARCH-025 |
| `FEAT_EEE` | Energy-Efficient Ethernet (IEEE 802.3az) | off | ARCH 2; EN-PHY-240 to EN-PHY-242 |
| `FEAT_L2PT` | Raw L2 pass-through to host | `[RES]` not in v1 (`[S]`) | ARCH 2, OI-ARCH-09 |
| `FEAT_ZCOPY` | Host zero-copy buffers, PCIe only | `[RES]` not in v1 | ARCH 2, OI-ARCH-08 |
| `FEAT_FEC` | Clause 74 BASE-R FEC on 10GBASE-R | off (needs `FEAT_10G`) | ARCH 2; EN-PHY-071 |
| `FEAT_PFC` | IEEE 802.1Qbb priority flow control in MAC (802.3x pause stays baseline) | off | ARCH 2 |
| `FEAT_DHCP6` | DHCPv6 client (RFC 8415) | on in v1 (SHOULD at product level) | ARCH 2; EN-ARCH-026 |
| `FEAT_SNTP` | On-device SNTP client | off | ARCH 2; OI-ARCH-15 |
| `FEAT_CHACHA` | ChaCha20-Poly1305 and TLS_CHACHA20_POLY1305_SHA256 | on (SHOULD; not required at `FEAT_10G` line rate) | ARCH 2; EN-ARCH-024; OI-ARCH-07 |
| `FEAT_CUBIC` | CUBIC congestion control, in addition to mandatory NewReno | off | ARCH 2 |

The table matches the ARCH 0.9 canonical list. Retired unprefixed names and the retired parameter `TCP.INTERNAL_MAX` are not used (ARCH 2).

### 2.1 Build configuration descriptor and ordering

A build is the set of enabled `FEAT_` tags plus numeric parameters (EN-ARCH-001). The data sheet describes a variant with this descriptor; there is no part-number scheme yet (OI-DS-06).

| Field | Values | Default | Source |
|---|---|---|---|
| Line rate tag | `FEAT_10G` off or on | off | ARCH 2 |
| Host attach | `FEAT_PCIE`, `FEAT_QSPI` | both present; one active per boot by strap | EN-ARCH-015 |
| Option tags off by default | `FEAT_TLS12`, `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_FEC`, `FEAT_PFC`, `FEAT_SNTP`, `FEAT_CUBIC` | all off | ARCH 2 |
| Option tags on by default | `FEAT_DHCP6`, `FEAT_CHACHA` | on | ARCH 2; EN-ARCH-026, EN-ARCH-024 |
| `N_SOCKETS` | 4-1024 | 8 `[S]` | ARCH 7.5 |
| `N_TLS_SESSIONS` | 0 to `N_SOCKETS` | 4 `[S]` | ARCH 7.5 |
| `N_INT_CONN` | derived, 8-14 for `L3.LIF_MAX` 1-4; not set independently | 8 (`L3.LIF_MAX` = 1) | ARCH 7.5; EN-ARCH-022 |
| `PKT_MEM_SIZE` | 1-64 MiB (external DRAM above on-chip capacity) | 2 MiB | ARCH 7.5, 7.6, EN-ARCH-016 |
| `CELL_SIZE` | 128-2048 B, power of 2 | 256 B `[D]` | ARCH 7.5, OI-ARCH-19 |
| `N_HQ` (host queue pairs) | PCIe 1-64; SPI/QSPI 1-2 | 4 | ARCH 7.5 |
| `N_AEAD_LANES` | 1-4 | 1 at 1G; 2 with `FEAT_10G` | ARCH 7.5, OI-ARCH-07 |
| `TMR_CAP` | derived; 100 to 3,652 over the supported range | 100 at 8/4 | ARCH 7.5; EN-ARCH-023, EN-IFC-030 |
| PHY build option `PHY_CFG` | `1G_RGMII`, `1G_SGMII`, `10G` | per board; runtime refined by strap/OTP and CSR | PHY 1 |

**Supported configurations by `PKT_MEM_SIZE`** (1 GbE, `RTT_d` 2 ms, `FEAT_JUMBO` off; results of the ARCH 7.6 formula, EN-ARCH-016). A longer `RTT_d`, `FEAT_JUMBO` or a different efficiency moves a build to another row; recompute with the formula. Regenerated whenever ARCH 7.6 changes (EN-DS-005).

| `PKT_MEM_SIZE` | Named configurations that fit | Largest `N_SOCKETS` with `T` = `N`/2 | Largest `N_SOCKETS` with `T` = `N` | `FEAT_10G` |
|---|---|---|---|---|
| 1.5 MiB (cost-down option, OI-ARCH-28) | 8/4, 8/8 | 13 | 8 | not supported |
| **2 MiB (default)** | 16/16 and below | 26 | 17 | not supported |
| 4 MiB | 64/32, 32/32 | 78 | 53 | not supported |
| 8 MiB | 64/64, 128/64 | 183 | 125 | not supported (minimum 9.56 MiB) |
| 16 MiB | 128/128, 256/128 | 393 | 268 | 8/4 (9.56 MiB), 64/32 (11.69 MiB), 64/64 (12.82 MiB); up to 177 sockets at `T` = `N`/2 |
| 32 MiB | 512/128, 1024/256 | 811 | 554 | up to 595 sockets at `T` = `N`/2 |

Selected formula totals from ARCH 7.6 (margin included; tier is the next power of two): default 8/4 is 1.32 MiB (2 MiB); 64/32 is 3.45 MiB (4 MiB); `FEAT_10G` 8/4 is 9.56 MiB (16 MiB).

---

## 3. Block diagram

Functional view (blocks per ARCH 3.2, EN-ARCH-002). The interface-labelled diagram with every IF ID is ARCH 3.1; the interface catalog is IFC 4.

```mermaid
flowchart TB
  subgraph HOST["Host"]
    APP["Application + socket library"] --> DRV["Host driver"]
  end
  DRV <== "SPI/QSPI or PCIe (strap-selected)" ==> HIF

  subgraph DEV["Eithernet device (single die)"]
    direction TB
    HIF["HIF: host interface, queues, DMA, interrupts"]
    REG["REG: registers + mailbox"]
    SCE["SCE: socket command engine"]
    MGT["MGT: config, telemetry, errors"]
    TLS["TLS: record + handshake"]
    XPT["XPT: TCP/UDP engine"]
    NET["NET: IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS"]
    MAC["MAC: RX/TX, filters, VLAN, pause"]
    PHY["PHY: PCS/SerDes, MDIO, autoneg"]
    PBM[("PBM: packet buffer manager + packet memory")]
    CRY["CRY: crypto engines + RNG"]
    KEY["KEY: key store, trust anchors"]
    BOOT["BOOT: secure boot, firmware update"]
    PLT["PLT: clocks, reset, power, CSR bus, NVM, control CPU"]

    HIF --- SCE
    HIF --- REG
    REG --- MGT
    SCE --- TLS
    SCE --- XPT
    TLS --- XPT
    XPT --- NET
    NET --- MAC
    MAC --- PHY
    TLS --- CRY
    TLS --- KEY
    KEY --- CRY
    BOOT --- PLT
    MGT -.-> PHY
    MGT -.-> NET
  end
  PHY <== "RGMII or SGMII or 10GBASE-R / USXGMII" ==> NETWORK((Ethernet))
```

Packet memory (PBM) is shared by MAC, HIF, NET, XPT, TLS and CRY through buffer handles (IF-16, EN-ARCH-006). Platform services (RNG, timers, CSR bus, event and trace, reset/power, NVM, interrupts) are used by most blocks and are not drawn (ARCH 3.1, IFC 4).

| Block | Function | Realization | Owner role | Module |
|---|---|---|---|---|
| PHY | PCS/SerDes, RGMII/SGMII/USXGMII adaptation, MDIO master, autonegotiation, link state | RTL | Hardware Engineer | PHY (10) |
| MAC | Framing, FCS, filtering, VLAN, 802.3x pause, statistics | RTL | Hardware Engineer | MAC (11) |
| HIF | PCIe endpoint or SPI/QSPI target, queue manager, interrupts | RTL | Hardware Engineer | HIF (12) |
| PBM | Packet memory, cells, pools, reference counts, ECC | RTL | Hardware Engineer | MEM (13) |
| PLT | Clocks, reset, power states, CSR bus, timers, NVM and I2C controllers, control CPU | RTL + CPU | Hardware Engineer | MEM (13) |
| NET | IPv4/IPv6, ARP/ND, ICMP, DHCP, SLAAC, DNS | RTL fast path + firmware | Protocol Stack Engineer | L3 (20) |
| XPT | TCP and UDP engine, connection table, timers, congestion control | RTL fast path + firmware | Protocol Stack Engineer | TCP (21) |
| TLS | TLS 1.3 (and 1.2) record and handshake | RTL record layer + firmware | Security Engineer | TLS (30) |
| CRY | AES-GCM, SHA-2, ECC, RSA verify, TRNG, DRBG | RTL | Security Engineer | SEC (31) |
| KEY | Key store, OTP, trust anchors, device identity | RTL + firmware policy | Security Engineer | SEC (31) |
| BOOT | Boot ROM, image authentication, update, lifecycle, debug gate | ROM + RTL + firmware | Security Engineer | SEC (31) |
| SCE | Device side of the socket API, handle table, data steering | firmware + RTL steering | Host SW Interface Engineer | SCE (43) |
| REG | Register file and mailbox | RTL | Host SW Interface Engineer | REG (40) |
| MGT | Configuration, telemetry, error handling, update orchestration | firmware | Host SW Interface Engineer | MGT (42) |

---

## 4. Host interfaces

One die carries both host transports, and both stay in v1 (`[S]`). A boot strap selects exactly one per boot, and above the transport they present an identical queue and command model, register map, status codes and completion formats (EN-ARCH-015). Only framing, CRC, doorbell/interrupt mechanism, DMA versus programmed burst, and queue-count and ring-size limits differ (EN-ARCH-015). Transport-specific deviations are listed in HIF (12).

| Property | SPI/QSPI (`FEAT_QSPI`) | PCIe (`FEAT_PCIE`) | Source |
|---|---|---|---|
| Target market | Embedded MCU/SoC | PC (NIC in a PC) | PROJECT.md; Project Lead assumptions |
| Strap value `HOST_SEL[1:0]` | 01 = SPI, 10 = QSPI | 00 = PCIe | ARCH OI-ARCH-18 `[D]`; 11 reserved |
| Clock | Host SCLK, up to 50 MHz, 4 lanes in QSPI mode (indicative) | PCIe user clock 125/250 MHz (indicative) | ARCH 8.1, OI-ARCH-13 |
| Interrupt | One IRQ output pin plus cause register | MSI-X | EN-ARCH-015; REG 3.3 |
| Host queue pairs `N_HQ` (default 4) | 1-2 | 1-64 | ARCH 7.5 |
| Register window | 64 KiB `REGWIN`, same offsets | BAR0: 64-bit, non-prefetchable, 64 KiB | EN-REG-007, EN-REG-009 |
| Register access | 32-bit words, auto-incrementing bursts, CRC-protected frames | 32-bit aligned reads and writes (larger only in mailbox, doorbell, window ranges) | REG 3.3; EN-REG-010 |
| Ring and data buffer location | In device memory (DEV) only | Host memory (DMA); device memory optional | EN-REG-012, REG 3.2 |
| Device-memory window | At least 16 KiB | Per capability register | EN-REG-013 |
| Interrupt vectors | 1 | At least the capability-reported count | EN-REG-011; REG 4.3 CAP1 |
| Bus throughput | Raw 50 MHz x 4 lanes = 200 Mb/s (derived from the indicative clock; host-bound, below 1 GbE line rate) | TBD (HIF 12) | ARCH 8.1; VER 10.3 (PM-01 "host-bound") |
| Link speed / lane count / SPI mode and command framing / pin table | TBD (HIF 12) | TBD (HIF 12) | **TBD: spec/12-host-interface.md not present** |

Host-bus errors, function reset (PCIe FLR, SPI reset command) and power-state mapping (PCIe D-states, ASPM) are in HIF (12) (ARCH 8.2, 8.3). TBD until HIF lands.

Host-visible software model: BSD-like socket API on top of a host driver and the shared command set (API 41, REG 9). API (41) is not present yet; TBD.

---

## 5. Network interface

### 5.1 Ethernet

| Item | Specification | Source |
|---|---|---|
| Rates | 1000 Mb/s full duplex in every build; 100 and 10 Mb/s full duplex through the external PHY in the 1G builds | EN-PHY-001, EN-PHY-002 |
| 10G option | 10GBASE-R at 10.3125 Gbaud, plus SGMII/1000BASE-X on the same lane; USXGMII to an external multi-rate PHY (SHOULD; 10G/5G/2.5G/1G/100M) | EN-PHY-003, EN-PHY-004 |
| Duplex | Full duplex only; half duplex resolves to link down | EN-PHY-005 |
| Ports | One network port | EN-PHY-006 |
| Line interfaces (`PHY_CFG`) | `1G_RGMII` (RGMII v2.0 to an external 10/100/1000BASE-T PHY), `1G_SGMII` (SGMII or 1000BASE-X over an integrated SerDes, including SFP), `10G` (SFP+ or USXGMII PHY) | PHY 1 |
| Integrated BASE-T PHY | Not in v1 | PHY 1 (OI-PHY-01) |
| Line-rate datapath | 100% line rate both directions at every supported speed; PHY FIFOs MAY be dimensioned for 64 to 9600 B as a design margin, not as a supported frame size | EN-PHY-260; EN-ARCH-025 |
| MAC functions | Framing, FCS, padding, address filtering, VLAN insert/strip, 802.3x pause (baseline); IEEE 802.1Qbb PFC with `FEAT_PFC`; per-frame statistics and timestamps | ARCH 2, 3.2; MAC 11 TBD |
| Frame size (FCS included) | Without `FEAT_JUMBO`: 1518 B untagged, 1522 B with one VLAN tag. With `FEAT_JUMBO` (MTU 9000): 9018 B untagged, 9022 B with one VLAN tag. Longer frames are dropped and counted. | EN-ARCH-025 |
| VLAN | One logical interface by default; build option of 4 | L3 14 (`L3.LIF_MAX`) |
| EEE | With `FEAT_EEE` (802.3az LPI) | EN-PHY-240 to EN-PHY-242 |
| FEC | Clause 74 BASE-R FEC, with `FEAT_FEC` (needs `FEAT_10G`) | EN-PHY-071 |
| Timestamps / PTP | 64-bit timestamp field kept for future use; PTP out of v1 | ARCH OI-ARCH-10 |

### 5.2 Network layer

| Item | Specification | Source |
|---|---|---|
| IP | IPv4 and IPv6, header checksum, fragmentation and bounded reassembly, extension-header processing, PMTU discovery | L3 4, 5, 6, 10; EN-L3-100 |
| Address resolution | ARP; IPv6 Neighbor Discovery with a unified neighbor table | L3 7 |
| ICMP | ICMPv4 and ICMPv6 (echo, errors, PMTU) | L3 10 |
| Multicast | MLDv2 (required for ND); IGMPv3 optional | L3 6.3 |
| Address configuration | Static IPv4, DHCPv4 with address conflict detection, IPv6 SLAAC with DAD; DHCPv6 client when `FEAT_DHCP6` is on (on in v1; a build MAY omit it) | L3 8, 11, 12; EN-L3-270, EN-L3-380, EN-L3-420; EN-ARCH-026 |
| Name resolution | DNS stub resolver (UDP, TCP on truncation, EDNS(0) SHOULD) | L3 13; EN-L3-450 to EN-L3-454 |
| Not supported in v1 | IPsec, DTLS, QUIC, raw IP sockets, raw L2 pass-through | ARCH OI-ARCH-09, OI-ARCH-11; EN-L3-134 |

### 5.3 Transport

| Item | Specification | Source |
|---|---|---|
| Protocols | TCP and UDP, IPv4 and IPv6 | ARCH 2; TCP 21 |
| TCP options | Window Scale, SACK, Timestamps (each configurable per socket), MSS; ECN MAY | EN-TCP-181 to EN-TCP-188 |
| Loss recovery | RACK-TLP with SACK; DupThresh 3 without SACK | EN-TCP-290, EN-TCP-294 |
| Congestion control | NewReno is mandatory and the default (ARCH 2). CUBIC is available when `FEAT_CUBIC` is on. Initial window 10 segments; HyStart++ SHOULD. (EN-TCP-330 still names CUBIC as the TCP default; ARCH governs, EN-DS-007.) | ARCH 2; EN-TCP-330, EN-TCP-335, EN-TCP-340 |
| Listen-side protection | SYN cache, SYN cookies, RFC 5961 protections | EN-TCP-070 to EN-TCP-073; TCP 6.3 |
| Keepalive | Per connection, off by default | EN-TCP-395 |
| TCP Fast Open | With `FEAT_TFO` | EN-TCP-410, EN-TCP-411 |
| UDP | RFC 768, checksums, ICMP error delivery, bounded per-endpoint receive queue, multicast membership through NET | EN-TCP-450 to EN-TCP-460 |
| Connection capacity | `N_SOCKETS` host-visible sockets (any mix of TCP, UDP, listening) plus `N_INT_CONN` derived internal connections for DHCP, DNS and SNTP | ARCH 7.5; EN-ARCH-022 |
| Overload behavior | Defined drop points, per-point counters, memory pressure states, reserved control pool | EN-ARCH-009, EN-ARCH-018; EN-TCP-500 to EN-TCP-505 |

---

## 6. TLS and cryptographic capabilities

Summary of TLS (30), SEC (31) and the ARCH 0.9 algorithm baseline (EN-ARCH-024).

### 6.1 TLS engine

| Item | Specification | Source |
|---|---|---|
| Versions | TLS 1.3 (RFC 8446), client and server, required. TLS 1.2 only with `FEAT_TLS12`, ECDHE and AEAD only, Extended Master Secret required, no renegotiation. SSL 3.0, TLS 1.0 and 1.1 refused. | EN-TLS-001 to EN-TLS-006 |
| TLS 1.3 cipher suites | TLS_AES_128_GCM_SHA256 (default first) and TLS_AES_256_GCM_SHA384 are MUST; TLS_CHACHA20_POLY1305_SHA256 is SHOULD (`FEAT_CHACHA`, on in v1, not required at `FEAT_10G` line rate); AES-CCM not supported. Per-socket restriction and ordering. | EN-ARCH-024; EN-TLS-010 to EN-TLS-012; TLS 3.1 |
| TLS 1.2 cipher suites (`FEAT_TLS12`) | 0xC02B and 0xC02F at minimum | EN-TLS-013 |
| Key exchange groups | x25519 and secp256r1 required; secp384r1 SHOULD; X25519MLKEM768 hybrid MAY (open); finite-field groups not supported | EN-TLS-014, EN-TLS-015; TLS 3.3 |
| Signature verification | ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384, rsa_pss_rsae_sha256, and rsa_pkcs1_sha256 on certificates, are MUST; SHA-1 and MD5 refused; RSA 2048 to 4096 bits | EN-ARCH-024; EN-TLS-020, EN-TLS-022 to EN-TLS-024 |
| Signing (own credentials) | ECDSA on P-256 and P-384 is MUST; non-exportable keys held in the key store. RSA signing is MAY. | EN-ARCH-024; EN-TLS-021, EN-TLS-102 |
| Record layer | 16 KiB records, separate 64-bit sequence numbers per epoch, KeyUpdate, AEAD usage limits, `record_size_limit` supported | EN-TLS-040 to EN-TLS-048 |
| Resumption | NewSessionTicket and PSK (`psk_dhe_ke` default), server tickets under a rotating device key, lifetime default 7200 s, 7 days maximum | EN-TLS-063 to EN-TLS-065 |
| 0-RTT early data | Supported but disabled by default in both roles; server needs an anti-replay store; not with TLS 1.2 | EN-TLS-070 to EN-TLS-074 |
| SNI and ALPN | Client SNI, server credential selection by SNI, ALPN lists per socket | EN-TLS-080 to EN-TLS-083 |
| Certificate validation | RFC 5280 path validation against a per-socket trust store, name check per RFC 9525 (no CN fallback), chain depth default 4 (1 to 8), certificate up to `TLS_MAX_CERT_LEN` (default 4096 B), verify mode REQUIRED by default, optional OCSP stapling requirement | EN-TLS-090 to EN-TLS-097 |
| Trusted time | Host-set through MGT; on-device SNTP (`FEAT_SNTP`) is off by default and, if built, enabled only by MGT policy; no trusted time means certificate checks fail by default (`STRICT`) | ARCH OI-ARCH-15; EN-TLS-096; EN-SEC-028 |
| Mutual TLS | Supported with client credentials; post-handshake client authentication not offered or accepted | EN-TLS-100 to EN-TLS-103 |
| Alerts, errors | Defined alert behavior and error codes returned to the host | TLS 13, 14 |
| Concurrency | `N_TLS_SESSIONS` sessions, each bound 1:1 to a TCP connection; concurrent handshakes bounded by `TLS_MAX_HANDSHAKES` (8), excess queued then `EN_TLS_ERR_RESOURCE` | EN-TLS-030, EN-TLS-150; TLS 16 |
| Handshake memory | At most 24 KiB per active handshake, kept in control-CPU SRAM, not in packet memory; total budget = `TLS_MAX_HANDSHAKES` x 24 KiB (may shrink with `N_TLS_SESSIONS`, to be confirmed by TLS 16 and MEM 13) | TLS 16; ARCH OI-ARCH-20 `[D]` |
| Host-managed credentials | Credential sets 16, trust stores 64 (TLS 16 assumptions; host-visible limits in REG capability register CAP5) | TLS 16; REG 4.3 |

### 6.2 Crypto engines

| Function | Algorithms | Source |
|---|---|---|
| Bulk AEAD | AES-128/256-GCM (MUST); ChaCha20-Poly1305 when `FEAT_CHACHA` is on (SHOULD; on in v1) | EN-ARCH-024; SEC 3; EN-SEC-010 |
| Hash, MAC, KDF | SHA-256, SHA-384, HMAC, HKDF, SP 800-108 counter-mode KDF | SEC 3 |
| Key agreement | X25519, ECDH P-256 and P-384 | EN-SEC-012 |
| Signatures | ECDSA P-256 and P-384 (sign and verify); Ed25519 verify (sign MAY); RSA-PSS and PKCS#1 v1.5 verify 2048-4096 (RSA sign MAY) | SEC 3; EN-SEC-012 |
| Prohibited | MD5, SHA-1, DES/3DES, RC4, RSA below 2048 bits | EN-SEC-002 |
| Random numbers | Physical noise source per SP 800-90B with continuous health tests; conditioned; CTR_DRBG AES-256 per SP 800-90A | EN-SEC-020 to EN-SEC-026 |
| Engine channels | At least `CE_CHANNELS` = 8 independent command channels, each operation tagged with its requester domain | EN-SEC-014 |
| Self-test | Known-answer tests at power-up and on demand | EN-SEC-015 |
| Bulk throughput | At least 1 Gb/s full duplex AES-128-GCM (1G); at least 10 Gb/s full duplex with `FEAT_10G`; `N_AEAD_LANES` 1 (1G) or 2 (`FEAT_10G`) | EN-SEC-011; ARCH OI-ARCH-07 |
| Public-key rate | At least 50 P-256 ECDSA signs/s together with at least 100 ECDHE/s | EN-SEC-012 |

---

## 7. Capacity and memory

All counts are build parameters. **v1 defaults, decided by Scott on 2026-12-04 19:14 PT and recorded in ARCH 0.9: `N_SOCKETS` = 8, `N_TLS_SESSIONS` = 4, `PKT_MEM_SIZE` = 2 MiB.** Never copy a count into another section of this data sheet: use the parameter name (EN-DS-003).

| Parameter | Meaning | v1 default | Range | Source |
|---|---|---|---|---|
| `N_SOCKETS` | Concurrent host-visible sockets (TCP, UDP, listening) | 8 `[S]` | 4-1024 | ARCH 7.5 |
| `N_TLS_SESSIONS` | Concurrent TLS sessions (subset of the sockets) | 4 `[S]` | 0-`N_SOCKETS` | ARCH 7.5 |
| `N_INT_CONN` | Internal connections for DHCP, DNS and SNTP, outside `N_SOCKETS`; derived per device, not set independently | 8 (`L3.LIF_MAX` = 1) | 8-14 for `L3.LIF_MAX` 1-4 | ARCH 7.5; EN-ARCH-022 |
| `PKT_MEM_SIZE` | Packet memory (on-chip SRAM; external DRAM option) | 2 MiB | 1-64 MiB; supported combinations in the Section 2.1 / ARCH 7.6 table | ARCH 7.5, 7.6, EN-ARCH-016 |
| `CELL_SIZE` | Packet memory cell | 256 B `[D]` | 128-2048 B | ARCH 7.5 |
| `N_HQ` | Host queue pairs | 4 | PCIe 1-64; SPI/QSPI 1-2 | ARCH 7.5 |
| `TMR_CAP` | IF-17 timer capacity, derived: sum of XPT, NET, TLS, SCE, MGT and spare budgets | 100 | 100 to 3,652 over the supported range | ARCH 7.5; EN-ARCH-023, EN-IFC-030 |
| `N_AEAD_LANES` | CRY bulk AEAD lanes | 1 (1G); 2 with `FEAT_10G` | 1-4 | ARCH 7.5 |

The device reports its built values to the host in the REG capability registers (maximum sockets, maximum TLS sessions, maximum handshakes, queue limits, memory sizes, credential limits) (REG 4.3, CAP1 to CAP6).

**Sizing rule.** `PKT_MEM_SIZE` must be at least the ARCH 7.6 formula result for the build's `N_SOCKETS`, `N_TLS_SESSIONS`, line rate and `RTT_d`, using the stated efficiencies (EN-ARCH-016). A combination whose formula result exceeds the provisioned memory is rejected at build-configuration time. The formula, its inputs (8 KiB guaranteed send and receive per socket, one 16 KiB TLS record buffer per direction per session, scaled and fixed pools, 10% margin) and the marginal costs (about 20 KiB per socket, 36 KiB per TLS session, 363 KiB per millisecond of `RTT_d` at 1 GbE, with margin) are in ARCH 7.6 and are not restated here. At the default the requirement is 1,381,869 B (1.32 MiB); 2 MiB is the smallest power-of-two size with useful headroom (715,283 B, 34.1%). A 1.5 MiB build is a possible cost-down (OI-ARCH-28).

**Default pool split (2 MiB build, `N_SOCKETS` 8, `N_TLS_SESSIONS` 4, `N_INT_CONN` 8; ARCH 7.2):**

| Pool | Purpose | Sizing rule | Default quota |
|---|---|---|---|
| RX_INGRESS | Received frames in flight | Fixed: 512 cells at 1 Gb/s, scales with line rate | 128 KiB |
| REASM | IP fragment reassembly | Fixed (`L3.REASM_BYTES_MAX`) | 32 KiB |
| TX | Host TX staging, transient headers | 64 KiB (line-rate scaled) + 1 KiB x `N_SOCKETS` | 72 KiB |
| SOCK | Socket send/receive buffering | All memory not assigned to other pools; never less than the Section 7.6 requirement | 1620 KiB |
| TLS_REC | TLS record buffers (one per direction per session) | `N_TLS_SESSIONS` x 2 x 16,896 B | 132 KiB |
| CTRL (reserved) | ACK, RST, ARP/ND, ICMP, alerts, management, internal connections | max(32 KiB, 16 KiB + 0.75 KiB x `N_SOCKETS`) + 4 KiB x `N_INT_CONN` | 64 KiB |

Quotas other than CTRL, REASM and TLS_REC may be retuned at run time by MGT within PBM limits (ARCH 7.2). Per-socket guaranteed buffers are reserved at socket creation, and creation fails with `ST_NO_BUF` when they cannot be reserved (EN-ARCH-019). Pool bookkeeping RAM (about 40 KiB at 2 MiB) is separate from `PKT_MEM_SIZE` (ARCH 7.6).

**Timer capacity.** `TMR_CAP` = `TMR_XPT` + `TMR_NET` + `TMR_TLS` + `TMR_SCE` + `TMR_MGT` + `TMR_SPARE`. At the default (`L3.LIF_MAX` = 1): XPT 52, NET 20, TLS 12, SCE + MGT + spare 16, total **100** (EN-ARCH-023). The TLS term is still an open confirmation (ARCH OI-ARCH-26).

**Other on-chip memories** (sizes TBD in MEM 13): connection table (`N_SOCKETS` entries), TLS session table, key-store SRAM (not readable by CPU or host), control-CPU SRAM (including the handshake budget), host queue contexts (ARCH 7.1). **TBD: spec/13-platform.md not present.**

**Other limits (selected):**

| Item | Value | Source |
|---|---|---|
| Neighbor table, routes, destination cache | 64, 16, 128 entries (build) | L3 14 (`L3.NBR_MAX`, `L3.ROUTE_MAX`, `L3.DESTCACHE_MAX`) |
| IP reassembly | `L3.REASM_BYTES_MAX` = 32 KiB | ARCH OI-ARCH-22 `[D]` |
| TCP SYN cache; TIME-WAIT; out-of-order segments per connection | 128; 256; 32 (build) | TCP 15.1 |
| UDP receive queue per endpoint | 16 KiB / 32 datagrams | EN-TCP-454 |
| Persistent credential key slots | At least 16 persistent, 4 service | EN-SEC-032 (ephemeral slot count scales with `N_TLS_SESSIONS`; SEC text still assumes a larger session count, OI-DS-02) |

---

## 8. Performance

Binding targets are those with an `EN-` requirement. VER proposals (`[V]`) are not binding until adopted (VER 10.3; OI-VER-11). Network-side numbers are device targets; host-side throughput over SPI/QSPI is bounded by the host bus (Section 4).

| Metric | Target | Status | Source |
|---|---|---|---|
| Aggregate TCP and TLS 1.3 (AES-128-GCM, 16 KiB records) goodput, full duplex, with 1, 16 and `N_SOCKETS` connections, 60 s at `RTT_d` | At least 99% of theoretical maximum per direction, 0 frames dropped inside the device | Requirement | EN-ARCH-004 |
| PHY datapath line rate | 100% in both directions, every speed, with FIFOs dimensioned up to 9600 B as a design margin (supported MAC frame size is EN-ARCH-025), no FIFO under/overflow | Requirement | EN-PHY-260; EN-ARCH-025 |
| AEAD bulk throughput | At least 1 Gb/s full duplex (1G); at least 10 Gb/s full duplex (`FEAT_10G`) | Requirement | EN-SEC-011 |
| TLS 1.3 full handshakes | At least 50 per second (X25519 + ECDSA P-256) | Target (TLS 16), supported by EN-SEC-012 | TLS 16; EN-SEC-012 |
| TLS 1.3 PSK resumptions | At least 200 per second | Target | TLS 16 |
| Concurrent connections and sessions | `N_SOCKETS` connections and `N_TLS_SESSIONS` sessions sustained | Requirement (capacity) | ARCH 7.5; VER PM-09, PM-09b |
| PHY latency, TX / RX (excludes external PHY) | RGMII at most 64 / 80 ns; SGMII at most 120 / 150 ns; 10GBASE-R at most 150 / 200 ns | SHOULD | EN-PHY-261; PHY 11 |
| Link-down detection | At most 1 us (PCS) | Requirement | EN-PHY-132 |
| Link-up debounce | 10 ms default | Requirement (CSR-programmable) | EN-PHY-133 |
| Command completion bounds | Class I at most 100 ms; class X at most 30 s (baseline capability values) | Requirement; values are capability-reported | EN-REG-080; REG 4.3 (CAP3) |
| Reset to READY | Baseline 2 s (capability-reported) | Capability | REG 4.3 (CAP3) |
| Wire-to-host latency p99 (1518 B, 10% load): PCIe 1G at most 20 us; QSPI at most 300 us | | `[V]` | VER PM-03 |
| Single TCP connection goodput: at least 940 Mb/s (PCIe 1G); at least 120 Mb/s (QSPI) | | `[V]` | VER PM-04 |
| TCP connection rate: at least 5,000 per second (PCIe 1G); at least 500 per second (QSPI) | | `[V]` | VER PM-07 |
| Cold boot to DHCP lease at most 3 s | | `[V]` | VER PM-13 |

---

## 9. Register and command summary

Authoritative source: REG (40). The tables there (4.2 and 4.3) are the machine-readable source of truth (EN-REG-021); this section is a pointer and a snapshot of REG 0.1. Register offsets are identical on SPI/QSPI and PCIe (EN-REG-007).

| Window range (REG 3.1) | Block | Contents |
|---|---|---|
| 0x0000-0x00FF | ID | Magic ("ETHE"), device and revision, serial, factory MAC, active host interface, capability registers CAP0-CAP7 |
| 0x0100-0x01FF | CTRL | Global control, status and state, reset, heartbeat, watchdog, uptime |
| 0x0200-0x02FF | INT | Interrupt status, mask, mode |
| 0x0300-0x03FF | MBOX | Bootstrap mailbox (usable before queues exist and in recovery) |
| 0x0400-0x05FF | AQ, DMEM | Admin queue configuration; device-memory window control |
| 0x0600-0x06FF | HLTH | Firmware status, fatal error capture, health |
| 0x0700-0x07FF | L2PT | Reserved for `FEAT_L2PT`; reads 0 |
| 0x1000-0x11FF | DB | Doorbells |
| 0x2000-0x3FFF | MSIX, PBA | MSI-X table and pending bits (`FEAT_PCIE`) |
| 0x8000-0xFFFF | WIN | Device-memory window |

**Device states seen by the host** (REG 5.1): OFF, BOOT, READY, ENABLING, RUN, DISABLING, IDLE, SLEEP, FW_ACTIVATE, RESETTING, FAULT.

**Command interface.** Host commands are submitted through the bootstrap mailbox or admin and I/O submission queues; completions return in completion queues with phase tags (REG 6, 7). Command classes are I (immediate), X (extended) and L (long-running) (REG 9.1). Opcode groups (REG 9.3):

| Opcode range | Group | Examples |
|---|---|---|
| 0x00-0x2F | Management | IDENTIFY, CONFIG_GET/SET/SAVE, NET_UP/DOWN, queue create/delete, STATS_GET, LOG_READ, HEALTH_GET, TIME_SET, SELF_TEST, DHCP_CONTROL, POWER_CTRL, MODULE_EEPROM_READ, TRACE_CONFIG, RESET, CRASHDUMP_READ, FWUP_*, SEC_ATTEST |
| 0x40-0x5F | Socket and TLS control | SOCK_OPEN/BIND/LISTEN/ACCEPT/CONNECT/SHUTDOWN/CLOSE/SETOPT/GETOPT, DNS_RESOLVE, TLS_HANDSHAKE, TLS_INFO, TLS_SESSION_SAVE, TLS_KEY_UPDATE, TLS_PEER_CERT, TLS_EXPORTER |
| 0x80-0x8F | Data path | SEND, SENDTO, RECV, RECVFROM |
| 0xC0-0xDF | Credentials | KEY_GENERATE, KEY_IMPORT_WRAPPED, CSR_CREATE, CRED_*, TRUST_STORE_CREATE, SEC_ZEROIZE_ALL |

Command privileges (configuration, firmware, credential administration) are enforced per opcode (REG 9.2; EN-SEC-039, EN-SEC-084). Status and event code tables are shared across modules (REG 11, 12). Socket API semantics: API (41) and SCE (43); BSD-like function list TBD until API lands.

---

## 10. Security features

Source: SEC (31) and ARCH 9. Threat model: SEC 14.

| Feature | Summary | Source |
|---|---|---|
| Secure boot | Immutable boot ROM verifies the next stage (ECDSA P-384 / SHA-384) against a root key hash in OTP (at least 4 slots, per-slot revocation); each stage verifies the next; failure falls back to the alternate slot then recovery; boot measurement recorded | EN-SEC-060 to EN-SEC-066; EN-ARCH-007 |
| Anti-rollback | 32-bit security version per image; OTP thermometer counter advanced only after commit | EN-SEC-068, EN-SEC-069 |
| Firmware update | Authenticated only; A/B slots; trial boot with watchdog and bounded attempts; commit; recovery mode; privileged host command | EN-SEC-080 to EN-SEC-087 |
| Lifecycle | RAW, TEST, PROVISIONING, SECURED, RMA, DECOMMISSIONED, one-way, fail-closed, encoded in OTP; readable by the host | SEC 9; EN-SEC-070 to EN-SEC-072 |
| Debug lockdown | JTAG/SWD and scan disabled in hardware out of reset in SECURED; authenticated challenge-response unlock for non-secret debug; every unlock recorded | EN-SEC-090 to EN-SEC-094 |
| Key store | Keys addressed by handle; non-exportable; attributes fixed at creation; usage and domain binding enforced on every operation; ephemeral keys bound to one TLS session; persistent keys wrapped | EN-SEC-030 to EN-SEC-038; EN-ARCH-013 |
| Zeroization | On session end, reset, fault, tamper, RMA, and on host command | EN-SEC-040, EN-SEC-041 |
| Device identity and attestation | Factory identity key generated on device, never exported; signed attestation of lifecycle state, firmware version and measurements | EN-SEC-050 to EN-SEC-052 |
| Side-channel and fault resistance | Constant-time operations, blinding, first-order DPA countermeasures for long-term keys, voltage, clock and temperature sensors, fault-hardened boot decisions | EN-SEC-100 to EN-SEC-105 |
| Host isolation | DMA restricted to host-designated regions; mailbox commands range-checked; W^X and task separation on the control CPU; plaintext of one connection unreadable by another | EN-SEC-110 to EN-SEC-113 |
| Protocol hardening | SYN cookies, RFC 5961, randomized DNS IDs and ports, bounded reassembly, extension-header limits | TCP 6.3; EN-L3-451; EN-L3-135 |
| Conformance | Algorithm vectors (ACVP/Wycheproof), TRNG assessment, secure boot negative tests | EN-SEC-120 to EN-SEC-124 |

---

## 11. Management, diagnostics and telemetry

MGT (42) is not present yet; this section summarizes ARCH, IFC and REG and is TBD where only MGT can answer.

### 11.1 Configuration and control

Configuration, status, link and DHCP control, time setting, reset, power and firmware update are host commands handled by the management agent, which also applies persisted configuration after boot (REG 9.3; ARCH 6.2, 6.3). Time is set by the host; on-device SNTP is a MAY (ARCH OI-ARCH-15).

### 11.2 Counters, events and logs

| Item | Summary | Source |
|---|---|---|
| Drop accounting | Every drop is counted per drop point with a reason code and reported at a rate-limited severity | EN-ARCH-018; ARCH 7.4 |
| Error reporting | Every error becomes a transaction status, a connection event, or an event to MGT; no silent discard | EN-ARCH-008; ARCH 6.4 |
| Statistics, logs, health, crash dump | STATS_GET, LOG_READ, HEALTH_GET, CRASHDUMP_READ | REG 9.3 |
| Events to host | Mailbox event queue plus interrupt | ARCH 6.2; REG 12 |
| Trace | Transaction-level trace export for debug and verification | IFC (IF-20); REG (TRACE_CONFIG) |
| Buffer accounting | Per-owner and per-pool buffer counts readable | EN-ARCH-012 |
| Error classes | Transaction, connection/session, correctable, uncorrectable-contained, device fatal (FAULT, host reset) | ARCH 6.4 |

### 11.3 Diagnostics

Ordinary (non-security) diagnostics are available in every lifecycle state through MGT and are not gated by test mode or by lifecycle `TEST` (EN-ARCH-021): PHY loopback modes (PCS near-end, PMA near-end, PCS far-end, external PHY), PRBS generation and checking, counters and buffer-occupancy snapshots, and transaction trace that carries no key material or TLS plaintext (EN-PHY-220, EN-PHY-221; EN-ARCH-021). MAC loopback is owned by MAC (11), TBD.

### 11.4 Test mode

Test mode is a runtime enable (deterministic RNG output, key injection for replay, time acceleration, error injection) that can be entered only while the lifecycle state is `TEST`, only through the SEC entry and exit procedure, is forced off when `TEST` is left, and is never available in later lifecycle states, including production (EN-ARCH-014, EN-ARCH-020; OI-ARCH-21 resolved). Its state is visible in a REG status register (EN-ARCH-014). Zeroization on entry, sticky taint and attestation are defined by SEC (31). Key logging exists only in `TEST` and is reported in telemetry when active (EN-TLS-062).

---

## 12. Power, clocks and reset

Numbers (power, current, wake latencies) are **TBD: spec/13-platform.md not present**. High-level structure from ARCH 8:

| Item | Summary | Source |
|---|---|---|
| Power domains | AO (always-on), CORE, PHY (SerDes/analog), HOSTIF (PCIe PHY) | ARCH 8.3 |
| Device power states | OFF, BOOT, READY, IDLE (clock-gated, link up, wake on packet or doorbell), SLEEP (core retained, PHY low power, wake on host or Wake-on-LAN), FAULT | ARCH 8.3; REG 5.1 |
| Host power mapping | PCIe D-states and ASPM map onto these in HIF (12) | ARCH 8.3 |
| Energy-efficient Ethernet | `FEAT_EEE`, off by default | EN-PHY-240 to EN-PHY-242 |
| Host power command | POWER_CTRL | REG 9.3 |
| Clock domains (indicative) | Line clocks 125 MHz (1G) or 156.25 MHz (`FEAT_10G`); core 250 MHz; control CPU 200-400 MHz; PCIe user clock 125/250 MHz; SPI SCLK up to 50 MHz; always-on 32.768 kHz | ARCH 8.1; OI-ARCH-13 (final values in MEM 13) |
| Reset levels | Power-on, device warm, function (PCIe FLR or SPI reset command), link, block soft | ARCH 8.2 |

---

## 13. Pinout, electrical, timing, power and package

These sections belong to the Hardware Engineer's content (EN-DS-002). The data sheet only summarizes what exists and marks the rest TBD.

### 13.1 Input status

| Expected input | Status at this draft (2026-12-04 19:28 PT) |
|---|---|
| spec/10-phy.md Section 3.4 (device pins) and Section 11 (timing, electrical) | **Present** (PHY 0.2); summarized below |
| spec/12-host-interface.md pin and timing tables | **Absent: TBD** |
| spec/13-platform.md "Datasheet inputs" section | **Absent: TBD** |
| spec/11-mac.md | Absent (no pins expected; MAC statistics and frame-size limits TBD) |

### 13.2 Pinout

| Pin group | Pins | Build | Notes | Source |
|---|---|---|---|---|
| RGMII | `RGMII_TXC`, `RGMII_TXD[3:0]`, `RGMII_TX_CTL`, `RGMII_RXC`, `RGMII_RXD[3:0]`, `RGMII_RX_CTL` | `1G_RGMII` | 1.8 / 2.5 / 3.3 V I/O bank (`VDDIO_ETH`) | PHY 3.4 |
| SerDes | `SD_TXP/N`, `SD_RXP/N`, `SD_REFCLKP/N` | SGMII, 10G | CML, AC-coupled | PHY 3.4 |
| MDIO | `MDC`, `MDIO` (external pull-up) | all | | PHY 3.4 |
| PHY control | `PHY_RST_N`, `PHY_INT_N` | all | | PHY 3.4 |
| SFP sideband | `SFP_MOD_ABS`, `SFP_RX_LOS`, `SFP_TX_FAULT`, `SFP_TX_DISABLE`, `SFP_RS0/RS1` | SGMII, 10G | SFP EEPROM over the I2C master | PHY 3.4 |
| Host: SPI/QSPI | Chip select, clock, data lanes, IRQ | `FEAT_QSPI` | **TBD** | HIF 12 (absent) |
| Host: PCIe | Lanes, reference clock, reset, wake | `FEAT_PCIE` | **TBD** | HIF 12 (absent) |
| NVM (QSPI flash) | **TBD** | all | | MEM 13 (absent); ARCH X-05 |
| I2C master (SFP, sensors) | **TBD** | all | | MEM 13 (absent) |
| Clocks, reset, straps (`HOST_SEL`, `IF_MODE`), power pins | **TBD** | all | Strap meanings: ARCH OI-ARCH-18 | MEM 13 (absent); ARCH X-06 |
| Debug: JTAG/SWD, trace | **TBD**; locked in production | all | | MEM 13, SEC 11 (EN-SEC-090) |

### 13.3 Electrical characteristics

| Item | Value | Source |
|---|---|---|
| Absolute maximum ratings, recommended operating conditions, DC characteristics, supply voltages (core, I/O, analog) | **TBD** | MEM 13 "Datasheet inputs" (absent) |
| Ethernet I/O bank | `VDDIO_ETH` 1.8 / 2.5 / 3.3 V; MDIO at that level, a 1.2 V clause 45 PHY needs an external level shifter | PHY 3.4, 11 (OI-PHY-08) |
| SerDes reference clock | 125 MHz (1G) / 156.25 MHz (10G), HCSL/LVDS, at most 1 ps RMS jitter (12 kHz-20 MHz) | PHY 11 |
| Operating temperature, ESD, reliability | **TBD** (OI-DS-10) | MEM 13 (absent) |

### 13.4 Timing characteristics

| Item | Value | Source |
|---|---|---|
| RGMII clocks | 125 MHz +/-50 ppm (1G), 25 MHz, 2.5 MHz; duty 45-55% | PHY 11 |
| RGMII data setup/hold at receiver (clock delayed) | At least 1.0 ns / 1.0 ns; transmitter skew +/-0.5 ns | PHY 11 |
| RGMII internal delay | 2.0 ns nominal (1.5-2.5 ns over PVT) | PHY 11; EN-PHY-061 |
| SGMII / 1000BASE-X line rate | 1.25 Gbaud +/-100 ppm | PHY 11 |
| 10GBASE-R line rate | 10.3125 Gbaud +/-100 ppm | PHY 11 |
| MDC | 2.5 MHz default, 12.5 MHz maximum; MDIO setup/hold at least 10 ns; read data valid at most 300 ns after MDC rising | PHY 11 |
| External PHY reset | Assert at least 10 ms; wait 5 ms before MDIO | PHY 11; EN-PHY-131 |
| Host timing (SPI/QSPI AC characteristics, PCIe), NVM timing, power-up and reset sequencing, strap setup and hold | **TBD** | HIF 12, MEM 13 (absent) |

### 13.5 Power

Supply currents, power by state, power-up sequence and thermal data: **TBD**, source MEM 13 "Datasheet inputs" (absent). Power-state structure is in Section 12.

### 13.6 Package

Package type, ball map, dimensions, thermal resistance, ordering package codes: **TBD**, source MEM 13 "Datasheet inputs" (absent).

### 13.7 Compliance

No regulatory, interoperability or security certification (for example IEEE 802.3 conformance, PCI-SIG compliance, FIPS) is claimed or specified in the module specs. TBD (OI-DS-10). Algorithm conformance testing is specified in EN-SEC-120.

---

## 14. Revision history

| Version | Date (PT) | Change |
|---|---|---|
| 0.1 | 2026-12-04 | First draft: all content sections; pinout, electrical, timing, power and package carried as TBD placeholders except PHY pins and timing. Scope-sensitive items collected in Section 0. |
| 0.2 | 2026-12-04 | ARCH/IFC 0.9: filled capacity and memory from ARCH 7.5/7.6 (default `PKT_MEM_SIZE` 2 MiB, supported-configuration table, pool quotas, `TMR_CAP`); applied EN-ARCH-024/025/026 and the new feature tags; closed OI-DS-03, OI-DS-04, OI-DS-05, OI-DS-08, OI-DS-09. Hardware inputs still absent except PHY. |

---

## 15. Requirements (document governance)

The data sheet is informative; these requirements govern how it is maintained.

- **EN-DS-001** [MUST] Every quantitative value, feature statement and limit in this data sheet MUST cite its source by module file and section or requirement ID, or be explicitly marked TBD, `[P]`, `[D]` or `[V]`. *Ref:* PROJECT.md Document conventions. *Verify:* Document review checklist; script check that every cited `EN-` and `OI-` ID exists in the spec directory.
- **EN-DS-002** [MUST] Pinout, electrical, timing, power and package values MUST come from Hardware Engineer-owned files (10, 11, 12, 13); where those files lack them the data sheet MUST show a TBD placeholder naming the missing source and MUST NOT state an invented number. *Ref:* EN-DS-001. *Verify:* Review that every number in Section 13 traces to a PHY, HIF or MEM section.
- **EN-DS-003** [MUST] Capacity MUST be expressed with the names `N_SOCKETS`, `N_TLS_SESSIONS`, `N_INT_CONN` and `PKT_MEM_SIZE`; numeric defaults MUST appear only in Section 0, Section 2.1 and Section 7 and be labelled as defaults. *Ref:* PROJECT.md Document conventions. *Verify:* Text search for hard-coded counts outside those sections.
- **EN-DS-004** [MUST] Optional features MUST be identified by the `FEAT_` tags of the canonical list in ARCH Section 2; the data sheet MUST NOT introduce tags or aliases, and sibling tags missing from ARCH MUST be listed as open items. *Ref:* ARCH Section 2. *Verify:* Compare the Section 2 table with ARCH Section 2.
- **EN-DS-005** [SHOULD] Values derived from another module (for example memory sizing from ARCH 7.6) SHOULD be regenerated, and the source-version row in the file header updated, whenever the source module's version changes. *Ref:* EN-DS-001. *Verify:* Review at each Project Lead consistency pass.
- **EN-DS-006** [MUST] Values that a Project Lead or Architect ruling holds as provisional MUST be marked `[P]`, and values with no source yet MUST be marked TBD; neither MAY be stated as a final number until the owner or Scott confirms them. *Ref:* ARCH Section 12. *Verify:* Section 0 review.
- **EN-DS-007** [MUST] The data sheet MUST NOT override a module specification; when the data sheet and a module specification differ, the module specification governs and the difference MUST be logged as an open issue in this file. *Ref:* PROJECT.md Rules. *Verify:* Open-issue list review.

---

## 16. Open issues

| ID | Status | Issue | Default / proposed handling | Needs |
|---|---|---|---|---|
| OI-DS-01 | OPEN | Hardware Engineer inputs absent at drafting: 13-platform.md "Datasheet inputs", pin and timing tables in 12-host-interface.md, 11-mac.md. Only PHY pins and timing are present. | TBD placeholders in Section 13 name the missing source. Replace as files land. | Hardware Engineer |
| OI-DS-02 | OPEN (narrowed) | ARCH 0.9 filled the capacity defaults, ranges, `PKT_MEM_SIZE` (2 MiB), pool quotas and `TMR_CAP`. TLS 16 and SEC EN-SEC-032 still assume a larger session count (`TLS_MAX_SESSIONS`); VER performance text may still use retired names or old counts. | DS uses ARCH 0.9 values. TLS, SEC and VER should restate limits as functions of `N_TLS_SESSIONS` and `N_SOCKETS`. | Security Engineer, Verification Engineer |
| OI-DS-03 | RESOLVED | TLS algorithm strength. Closed by EN-ARCH-024 (ARCH 0.9): AES-256-GCM and ECDSA P-384 (verify and sign) are MUST, matching TLS and SEC; ChaCha20-Poly1305 and the secp384r1 key-exchange group remain SHOULD (`FEAT_CHACHA`). Ed25519 verify is still listed only in SEC, and the RSA key-size wording still differs slightly between ARCH (2048/3072) and TLS (2048-4096). | DS Section 6 follows EN-ARCH-024. Residual algorithm-list nits can be raised against SEC or TLS; this ID is kept for stability. | Security Engineer |
| OI-DS-04 | RESOLVED | Sibling tags missing from ARCH. Closed in ARCH 0.9 (OI-ARCH-25): `FEAT_FEC`, `FEAT_PFC`, `FEAT_CUBIC`, `FEAT_DHCP6`, `FEAT_SNTP` and `FEAT_CHACHA` are in the canonical list. | DS Section 2 mirrors ARCH 2. Kept for ID stability. | none |
| OI-DS-05 | RESOLVED | Maximum frame size. Closed by EN-ARCH-025 (ARCH 0.9): 1518/1522 B without `FEAT_JUMBO`, 9018/9022 B with it. EN-PHY-260's 9600 B is a PHY FIFO design margin, not a supported frame size. | DS Sections 5.1 and 8 follow EN-ARCH-025. Hardware Engineer may keep or shrink the PHY margin (OI-ARCH-12). Kept for ID stability. | Hardware Engineer |
| OI-DS-06 | OPEN | No product naming, part-number or ordering-code scheme exists. | Descriptor in Section 2.1 only. Needs a naming decision. | Project Lead, Scott |
| OI-DS-07 | OPEN | Performance rows marked `[V]` are VER proposals (OI-VER-11); QSPI host throughput is bus-bound (50 MHz x 4 lanes is 200 Mb/s raw, derived from indicative ARCH clock). | Shown as proposals. ARCH or Scott adopts or rejects them. | Systems Architect, Scott |
| OI-DS-08 | RESOLVED | Internal connection count. Closed by EN-ARCH-022 (ARCH 0.9): `N_INT_CONN` is derived per device (8 for v1); the name `TCP.INTERNAL_MAX` is retired. | DS uses `N_INT_CONN`. Protocol Stack Engineer to finish retiring the old name in TCP 21 if any remains. Kept for ID stability. | Protocol Stack Engineer |
| OI-DS-09 | RESOLVED | DHCPv6 normative strength. Closed by EN-ARCH-026 (ARCH 0.9): SHOULD at product level, `FEAT_DHCP6` on in v1; L3 MUST behaviors apply when the tag is on; REG `CAP0.DHCPV6` mirrors the tag. | DS Sections 2 and 5.2 follow EN-ARCH-026. Kept for ID stability. | Protocol Stack Engineer, Host SW Interface Engineer (REG) |
| OI-DS-10 | OPEN | No source for operating temperature, ESD, reliability, regulatory or certification claims. | TBD placeholders in Sections 13.3 and 13.7. | Hardware Engineer, Project Lead |
| OI-DS-11 | RESOLVED | v1 scope question (PCIe dropped?) is closed: Scott kept both PCIe and SPI/QSPI in v1 and kept raw Ethernet out (2026-12-04 19:14 PT). ARCH 0.9 records OI-ARCH-03 and OI-ARCH-09 as resolved. | DS shows both transports as baseline. Kept for ID stability. | none |
| OI-DS-12 | RESOLVED | Test mode scope. Closed by Project Lead's OI-ARCH-21 ruling (2026-12-04 19:10 PT), in ARCH from 0.8 (EN-ARCH-014, EN-ARCH-020, EN-ARCH-021): test mode only in lifecycle `TEST`, ordinary diagnostics available in all states. | DS Section 11 follows ARCH. Kept for ID stability. SEC and REG (CAP0 `TEST_MODE_CAP`) to check consistency. | Security Engineer |
| OI-DS-13 | OPEN | Source drift: this draft is aligned to ARCH 0.9 and IFC 0.9. MAC, HIF, MEM, API and MGT are still absent (SCE is present at 0.1, not summarized in depth). | DS cites by ID and section; regenerate derived rows when ARCH 7.6 changes (EN-DS-005). Pull Hardware Engineer datasheet inputs when 11, 12 or 13 land (OI-DS-01). | Systems Architect |
