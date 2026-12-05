# 60 - Eithernet Data Sheet (DS)

| Module | DS | Version | 0.4 | Status | Draft | Owner | Systems Architect | Depends on | ARCH, IFC, PHY, MAC, HIF, MEM, L3, TCP, TLS, SEC, REG, API, MGT, SCE, PKT, VER |
|---|---|---|---|---|---|---|---|---|---|

| Item | Value |
|---|---|
| File | spec/60-datasheet.md |
| Requirement / open-issue IDs | `EN-DS-NNN` / `OI-DS-NN` |
| Last updated | 2026-12-04 20:24 PT (America/Los_Angeles) |
| Character | Living summary. **Informative**: it restates, and never overrides, the module specs. Every value cites its source by file, section or ID (EN-DS-001, EN-DS-007). |
| Ruling | Module DS created and assigned to the Systems Architect by the Project Lead, 2026-12-04 (PDL-9). Hardware Engineer supplies pinout, electrical, timing, power and package content. |
| Source versions at this draft | ARCH 0.13, IFC 0.13; PHY 0.4, MAC 0.5, HIF 0.4, MEM 0.4 (hardware files still predate ARCH 0.12; see Section 13.8); L3 0.7.2, TCP 0.7.2; TLS 0.3.3, SEC 0.3.3; REG 0.6, API 0.2, MGT 0.2, SCE 0.3, PKT 0.1; VER 0.10.1. PROJECT.md Product decisions log (16 rows, 2026-12-04). No `spec/15-wifi-link.md` in v1 (ARCH Section 13 is the LAI hook). |

This document is **specification only**; it contains no source code. Keywords MUST, SHOULD and MAY are used as in RFC 2119 / RFC 8174 and appear only in the `EN-DS-NNN` governance requirements of Section 15. Everything else is descriptive. Units and endianness follow the charter: byte = 8 bits, registers little-endian, network fields big-endian, sizes in bytes unless stated, LSB = bit 0.

**How to read the status marks.** `[S]` = decided by Scott, 2026-12-04, recorded in the PROJECT.md Product decisions log and cited as PDL-n in table order (PDL-1 default capacity; PDL-2 PCIe and SPI/QSPI; PDL-3 L2 packet interface; PDL-4 Link Abstraction Interface, Wi-Fi next; PDL-5 TLS 1.3 only with hybrid post-quantum; PDL-6 open signed firmware, owner root of trust; PDL-7 EU CRA and FIPS-ready; PDL-8 fully open source; PDL-9 data sheet deliverable; PDL-10 external PHY chip; PDL-11 no PTP, timestamp hooks kept; PDL-12 1.2 V MDIO option; PDL-13 wipe-on-transfer, no KEEP_DATA; PDL-14 hybrid P-384 + ML-DSA-65 firmware signatures at every stage, LMS not in v1; PDL-15 whole-chip FIPS 140-3 boundary; PDL-16 specification license). `[R]` = ruled by Project Lead. `[D]` = Architect default, owners may object. `[T]` = target adopted by VER 50 as a "v1 spec target (revisable)", not an ARCH requirement. `[E]` = Hardware Engineer estimate pending synthesis and process selection. `TBD` = no source yet (placeholder only; no number is implied). `[RES]` = reserved, not in v1. `[RM]` = roadmap, after v1.

---

## 0. Scope-sensitive items (single update point)

All decisions below are Scott's of 2026-12-04 unless marked otherwise, and ARCH 0.13 records them. Other sections use **parameter names**; numeric defaults appear only here, in Section 2.1 and in Section 7 (EN-DS-003). When a value changes, update this table and re-run the Section 15 checklist.

| Item | Value | Status | Source |
|---|---|---|---|
| `N_SOCKETS` | 8 (range 4-1024) | `[S]` PDL-1 | ARCH 2, 7.5 |
| `N_TLS_SESSIONS` | 4 (range 0 to `N_SOCKETS`; 0 disables TLS) | `[S]` PDL-1 | ARCH 2, 7.5; EN-TLS-222 |
| `PKT_MEM_SIZE` default | 2 MiB (2,097,152 B) on-chip SRAM. Formula requirement with the L2 packet path: 1,598,138 B (1.524 MiB); headroom 499,014 B (23.8% of 2 MiB) | Derived | ARCH 7.6, EN-ARCH-016; OI-ARCH-28 |
| `PKT_MEM_SIZE` range | 1-64 MiB (on-chip SRAM up to the chosen array, typically 32 MiB class; larger or vendor-DRAM builds need `FEAT_EXTMEM`) | Derived | ARCH 7.5, 7.6; EN-ARCH-001 |
| 1.5 MiB cost-down | Allowed only for the 144-ball SPI-only package option of the same die (PCIe pins unbonded, SPI/QSPI fixed by strap; EN-ARCH-048): 1,381,869 B without the packet path (`FEAT_PKT_SPI` off), 1,544,071 B with `FEAT_PKT_SPI` (1.8% headroom). Withdrawn for any package that bonds PCIe (25,274 B short) | `[D]` / `[R]` 20:15 PT | ARCH 7.6; EN-ARCH-048; OI-ARCH-28 |
| `RTT_d` | 2 ms | Sizing input | ARCH 7.6 |
| Default pool quotas (2 MiB; 8/4) | RX_INGRESS 128 KiB; REASM 32 KiB; TX 72 KiB; SOCK 1428 KiB; TLS_REC 132 KiB; CTRL 64 KiB; PKT_RX 96 KiB; PKT_TX 96 KiB | Derived | ARCH 7.2, 7.6 |
| Control-CPU SRAM at 8/4 | 960 KiB (ITCM 512, DTCM 384, IPC 64), including 96 KiB TLS handshake scratch | Derived | ARCH 7.1; MEM 17.6 |
| `N_INT_CONN` | 8, derived per device: 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2 | `[D]` EN-ARCH-022 | ARCH 7.5 |
| `TMR_CAP` | 102 at the default (range 102 to 3,654 at `N_LINKS` 1), derived | `[D]` EN-ARCH-023 | ARCH 7.5; EN-IFC-030 |
| `N_LINKS` | 1 (range 1-4); one Ethernet link module in v1 | `[S]` PDL-4 | EN-ARCH-028 |
| `N_PKT_TXQ` / `N_PKT_RXQ` | 4 / 4 on PCIe (2-16 each); 1 / 1 on SPI/QSPI with `FEAT_PKT_SPI` | `[D]` | ARCH 7.5; EN-ARCH-031 |
| Host attach in v1 | PCIe **and** SPI/QSPI on one die, strap-selected, one active per boot | `[S]` PDL-2 | EN-ARCH-015 |
| 144-ball SPI-only package | Optional package option of the same die: PCIe pins unbonded, SPI/QSPI fixed by strap; not a separate product. 1.5 MiB packet memory is allowed only for this package | `[R]` 20:15 PT | EN-ARCH-048; ARCH 7.6 |
| L2 packet path | In v1, alongside the L4 sockets with no mode switch. Present in every `FEAT_PCIE` build (`FEAT_L2PT`); on SPI/QSPI only with `FEAT_PKT_SPI` (off by default) | `[S]` PDL-3 | EN-ARCH-030 |
| Packet-path steering | SEPARATE (two MAC addresses) is the default and the only mode unless `FEAT_SHARED_MAC` is built. SHARED (one MAC address, flow-table steering) is optional under `FEAT_SHARED_MAC` (CAP_FEAT bit 25): off by default, admin-enabled (allowed only with the LIF down) and lockable off until an ownership-authenticated change. In SHARED mode steering is by ownership and **an unmatched frame is DROP**, never miss-to-host. Isolation controls EN-SEC-238 to EN-SEC-244 | `[R]` Project Lead 19:59 PT | ARCH 2, 5.6; EN-ARCH-032; EN-SEC-238 to EN-SEC-244; OI-ARCH-43; OI-DS-15 |
| Packet-path offloads | Checksum (IPv4, TCP, UDP) and VLAN insert/strip required per EN-ARCH-031; `FEAT_TSO` on, `FEAT_RSS` on, `FEAT_LRO` off (and disabled at run time when built) | `[D]` | EN-ARCH-031; OI-ARCH-35 |
| Ethernet PHY | External PHY chip (or SFP/SFP+) in v1; no integrated PHY, no MDI balls, no PHY analog rail (the board powers the PHY) | `[S]` PDL-10 | EN-ARCH-044 |
| Ethernet attach | 10/100/1000 Mb/s (1 Gb/s nominal): RGMII v2.0 and SGMII required per EN-ARCH-044, 1000BASE-X optional. `FEAT_10G`: at least one of USXGMII or XFI/SFI (10GBASE-R) required, which one is OI-ARCH-40 | `[S]` / `[D]` | IFC IF-01; EN-ARCH-044 |
| MDIO | Clauses 22 and 45; a 1.2 V MDIO IO option is required per EN-IFC-038; other voltages are OI-ARCH-41 | `[S]` PDL-12 | IFC IF-02, EN-IFC-038 |
| Time and PTP | No IEEE 1588 / 802.1AS in v1 (`FEAT_PTP` reserved, CAP_FEAT bit 24). 64-bit RX/TX timestamp hooks are kept on every build; accuracy is that of the device timebase, not 1588 grade | `[S]` PDL-11 | EN-ARCH-045 |
| Link abstraction | Link Abstraction Interface (IF-29) in v1 with the Ethernet link module only | `[S]` PDL-4 | ARCH 3.4; EN-ARCH-027, EN-ARCH-028 |
| Wi-Fi | Roadmap only, after v1: no Wi-Fi RTL, firmware or placeholder file in v1. ARCH Section 13 is the LAI hook (reserved `FEAT_WIFI`, link-type code 1, IF-32, and a BFM or stub endpoint that exercises the upper layers) | `[RM]` `[R]` 19:59 PT / 20:15 PT | ARCH 13; OI-ARCH-32 |
| TLS | TLS 1.3 only; no 0-RTT; hybrid X25519MLKEM768 key exchange required in both roles (EN-ARCH-024) | `[S]` PDL-5 | EN-ARCH-043, EN-ARCH-024; EN-TLS-001, EN-TLS-070, EN-TLS-210 |
| Firmware | Open, signed and not encrypted; hybrid ECDSA P-384 + ML-DSA-65 at every boot stage (`FEAT_PQ_SIG` always on in v1; LMS not in v1); boot root of trust owned by the device owner and changed only by authenticated ownership transfer, which always wipes all device secrets (no KEEP_DATA) | `[S]` PDL-6, PDL-13, PDL-14 | EN-ARCH-024, EN-ARCH-040, EN-ARCH-041, EN-ARCH-046; EN-SEC-160 to EN-SEC-165, EN-SEC-168, EN-SEC-170 |
| Compliance | EU Cyber Resilience Act and FIPS-ready cryptography now; future FIPS 140-3 boundary is the whole chip (level target provisional, Security proposes Level 2); formal certification later (none claimed) | `[S]` PDL-7, PDL-15 | EN-ARCH-042, EN-ARCH-047; SEC 17 |
| Open source and license | Whole project open source. Specification license: CC BY-SA 4.0. License for RTL, firmware, ROM source, host software and tools: **TBD** (chosen when such content exists) | `[S]` PDL-8, PDL-16 | EN-ARCH-039; OI-ARCH-39 |
| Test mode | Only in lifecycle `TEST`, never in later states; ordinary diagnostics available in every state | `[R]` | EN-ARCH-014, EN-ARCH-021 |

---

## 1. Description

Eithernet is an edge Ethernet device (NIC class) that terminates the network in hardware and firmware and exposes an **L4 interface**: a full TCP/IP stack plus TLS 1.3, presented to the host as a socket API suited to embedded applications (PROJECT.md Goal). Alongside the sockets it offers an **L2 packet interface** for an OS network stack (for example a Linux netdev driver) (PDL-3; ARCH 5.5). It attaches to a host over SPI/QSPI (embedded MCU/SoC) or PCIe (a PC) (ARCH 2, EN-ARCH-015) and to the network through an **external Ethernet PHY chip** (PDL-10; EN-ARCH-044). Everything above the link uses the Link Abstraction Interface, so a Wi-Fi link module can follow after v1 (PDL-4; ARCH 3.4, 13).

Per-packet work at line rate runs in RTL (fast path); per-connection and rare work runs as firmware on one on-chip control CPU (ARCH 4, EN-ARCH-003, EN-ARCH-004). The whole project (specification, RTL, firmware, tools) is open source, and firmware is signed but never encrypted (PDL-6, PDL-8).

### 1.1 Key features (summary)

- 10/100/1000 Mb/s (1 Gb/s nominal) full-duplex baseline over an external PHY (RGMII v2.0 or SGMII, 1000BASE-X optional); 10 Gb/s option (`FEAT_10G`) over USXGMII or XFI/SFI. One network port; one link instance by default (`N_LINKS`) (EN-ARCH-044, EN-ARCH-028; EN-PHY-006).
- IPv4 and IPv6 dual stack, ARP, NDP, ICMPv4/v6, DHCPv4, SLAAC, DNS stub resolver; DHCPv6 client with `FEAT_DHCP6` (on in v1, SHOULD at product level) (ARCH 2; EN-ARCH-026; L3 20).
- TCP (NewReno default, CUBIC with `FEAT_CUBIC`, SACK, RACK-TLP) and UDP; TCP Fast Open as an option (`FEAT_TFO`) (ARCH 2; TCP 21).
- TLS 1.3 only, client and server, in the device: hybrid X25519MLKEM768 key exchange required (ML-KEM-768 in hardware), AES-128-GCM and AES-256-GCM required, ChaCha20-Poly1305 with `FEAT_CHACHA`, no 0-RTT, no TLS 1.2 (EN-ARCH-024, EN-ARCH-043; EN-TLS-001, EN-TLS-070, EN-TLS-210).
- L2 packet path for an OS host: separate packet queues and interrupt vectors per queue, checksum and VLAN offload, TSO and RSS (LRO optional), default-deny steering between the device stack and the host, anti-spoofing egress filter, fair-share transmit arbitration (EN-ARCH-030 to EN-ARCH-036).
- Pluggable link layer: Link Abstraction Interface with an Ethernet link module in v1; Wi-Fi is roadmap (EN-ARCH-027, EN-ARCH-037).
- Hardware crypto: AES-GCM, SHA-2, ECDSA/ECDH P-256 and P-384, X25519, ML-KEM-768, ML-DSA-65 verification (`FEAT_PQ_SIG`), RSA verify, TRNG and DRBG, with keys held by handle and never readable by the host (EN-SEC-010 to EN-SEC-013, EN-ARCH-013).
- Secure boot with hybrid ECDSA P-384 plus ML-DSA-65 signatures, A/B authenticated firmware update, anti-rollback, lifecycle states, debug lockdown, device identity and attestation; open signed firmware with an owner-controlled root of trust and ownership transfer (SEC 8 to 11).
- FIPS-ready cryptography (whole-chip module boundary, approved-only mode, self-tests) and EU CRA design controls; certification is later and not claimed (EN-ARCH-042; SEC 17).
- Capacity set at build time by `N_SOCKETS`, `N_TLS_SESSIONS` and `PKT_MEM_SIZE`, the last sized by the ARCH 7.6 formula; defaults are in Section 0 (EN-ARCH-016).
- One host queue and command model over both host transports (EN-ARCH-015); one register map for both (EN-REG-007).
- Counters on every drop point, event reporting, health, logs, crash dump, firmware update and attestation through the host command set (EN-ARCH-018, REG 9.3).
- No IEEE 1588 / PTP in v1; RX/TX timestamp hooks are kept (EN-ARCH-045).

---

## 2. Feature tags and build options

The canonical tag list is ARCH Section 2 (Systems Architect owns it). This table mirrors it, including the permanent `CAP_FEAT` bit numbers (REG register `CAP_FEAT`, one bit per tag); ARCH governs (EN-DS-004). A feature absent from the build is reported through REG `CAP_FEAT` and `CAP0` (REG 4.3, 4.5). A deleted tag's bit reads 0 and is never reused (OI-ARCH-37).

| Tag | Meaning | v1 default | CAP_FEAT bit | Source |
|---|---|---|---|---|
| `FEAT_10G` | 10 Gb/s Ethernet over USXGMII or XFI/SFI (10GBASE-R) to an external PHY or SFP+ | off (1 Gb/s baseline) | 0 | ARCH 2; EN-ARCH-044; OI-ARCH-40 |
| `FEAT_PCIE` | PCIe host-attach logic present | on (`[S]` PDL-2) | 1 | ARCH 2, 3.3; EN-ARCH-015 |
| `FEAT_QSPI` | SPI/QSPI host-attach logic present (SPI and QSPI modes) | on (`[S]` PDL-2) | 2 | ARCH 2, 3.3; EN-ARCH-015 |
| `FEAT_TLS12` | **[DELETED]** TLS 1.2: v1 is TLS 1.3 only. The name is retired, never reused | - | 3 (reads 0) | ARCH 2; EN-ARCH-043; EN-TLS-004 |
| `FEAT_TFO` | TCP Fast Open (RFC 7413). Not coupled to TLS: TLS-owned connections never use TFO SYN data | off | 4 | ARCH 2; EN-TCP-410, EN-TCP-411; EN-TLS-070 |
| `FEAT_JUMBO` | Jumbo frames, MTU 9000 (9018 B untagged, 9022 B with one VLAN tag) | off; MTU 1500 | 5 | ARCH 2; EN-ARCH-025 |
| `FEAT_EEE` | Energy-Efficient Ethernet (802.3az); applies only when the built adapter and the attached PHY both support it | off | 6 | ARCH 2; EN-ARCH-044; PHY 10 |
| `FEAT_L2PT` | L2 packet path to the host OS (PSW, IF-25, IF-30, IF-31) | on in every `FEAT_PCIE` build (`[S]` PDL-3) | 7 | ARCH 2, 5.5; EN-ARCH-030 |
| `FEAT_ZCOPY` | Host zero-copy buffers, PCIe only | `[RES]` not in v1 | 8 (reads 0) | ARCH 2, OI-ARCH-08 |
| `FEAT_FEC` | Clause 74 BASE-R FEC (needs `FEAT_10G` and PHY support) | off | 9 | ARCH 2 |
| `FEAT_PFC` | IEEE 802.1Qbb priority flow control in MAC (802.3x pause stays baseline) | off | 10 | ARCH 2 |
| `FEAT_DHCP6` | DHCPv6 client (RFC 8415) | on (recommended at product level, EN-ARCH-026) | 11 | ARCH 2; EN-ARCH-026 |
| `FEAT_SNTP` | On-device SNTP client | off | 12 | ARCH 2; OI-ARCH-15 |
| `FEAT_CHACHA` | ChaCha20-Poly1305 and TLS_CHACHA20_POLY1305_SHA256 | on (recommended per EN-ARCH-024; not required at `FEAT_10G` line rate) | 13 | ARCH 2; EN-ARCH-024; EN-TLS-201 |
| `FEAT_CUBIC` | CUBIC congestion control, in addition to mandatory NewReno | off | 14 | ARCH 2 |
| `FEAT_PKT_SPI` | L2 packet path also over SPI/QSPI (needs `FEAT_L2PT`) | off (optional) | 15 | ARCH 2; EN-ARCH-030 |
| `FEAT_TSO` | TCP segmentation offload (IPv4/IPv6) and UDP segmentation on the packet path | on | 16 | ARCH 2; EN-ARCH-031 |
| `FEAT_RSS` | Receive-side scaling across packet RX rings | on | 17 | ARCH 2; EN-ARCH-031 |
| `FEAT_LRO` | Large receive offload (in-order TCP coalescing into host buffers) | off; disabled at run time even when built | 18 | ARCH 2; EN-ARCH-031 |
| `FEAT_WIFI` | Wi-Fi link module behind the LAI | `[RES]` `[RM]` not in v1 | 19 (reserved) | ARCH 2, 13 |
| `FEAT_NTS` | On-device NTS client (RFC 8915) | off | 20 | ARCH 2; EN-SEC-156 |
| `FEAT_ROUGHTIME` | On-device Roughtime client | off | 21 | ARCH 2; EN-SEC-157 |
| `FEAT_PQ_SIG` | Post-quantum hybrid firmware signatures: ECDSA P-384 plus ML-DSA-65 at every boot stage | always on in v1 (MUST per EN-ARCH-024 / PDL-14; bit 22 kept; LMS not in v1) | 22 | ARCH 2; EN-ARCH-024; EN-SEC-168, EN-SEC-203 |
| `FEAT_EXT_PSK` | External (host-provisioned) TLS 1.3 PSKs | on | 23 | ARCH 2; TLS 7.2; OI-ARCH-37 |
| `FEAT_PTP` | IEEE 1588 / 802.1AS time synchronization | `[RES]` not in v1 (`[S]` PDL-11); timestamp hooks exist without the tag | 24 (reserved) | ARCH 2, 3.5; EN-ARCH-045 |
| `FEAT_SHARED_MAC` | SHARED steering mode of the packet path (one MAC address, flow-table steering) | off; admin-enabled and lockable (`[R]` 19:59 PT) | 25 | ARCH 2, 5.6; OI-ARCH-43 |
| `FEAT_EXTMEM` | External DRAM for packet memory | off (optional) | 26 | ARCH 2; OI-ARCH-44 |
| `FEAT_RSA_SIGN` | RSA-2048/3072 signing of device credentials | off (optional) | 27 | ARCH 2; EN-ARCH-024; TLS 30 |
| `FEAT_EARLY_DATA` | TLS 1.3 0-RTT early data | `[RES]` not in v1, never built (EN-TLS-070) | 28 (reads 0) | ARCH 2; EN-TLS-070 |

The table matches the ARCH 0.13 canonical list (bits 0 to 28; next free bit 29). Retired unprefixed names and the retired parameter `TCP.INTERNAL_MAX` are not used (ARCH 2). `FEAT_RSA_SIGN`, `FEAT_EXTMEM` and reserved `FEAT_EARLY_DATA` are now in the ARCH list (OI-DS-16 residual: MEM `PLT_BUILD_CFG` numbering). REG 40 v0.6 still needs bits 23-28 (OI-DS-17).

### 2.1 Build configuration descriptor and ordering

A build is the set of enabled `FEAT_` tags plus numeric parameters (EN-ARCH-001). The data sheet describes a variant with this descriptor; there is no part-number scheme yet (OI-DS-06).

| Field | Values | Default | Source |
|---|---|---|---|
| Line rate tag | `FEAT_10G` off or on | off | ARCH 2 |
| Host attach | `FEAT_PCIE`, `FEAT_QSPI` | both present on the die; one active per boot by strap. 144-ball SPI-only package: PCIe unbonded, strap fixed (EN-ARCH-048) | EN-ARCH-015, EN-ARCH-048 |
| Packet path | `FEAT_L2PT` (with `FEAT_PCIE`); `FEAT_PKT_SPI`; offload tags `FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO`; steering tag `FEAT_SHARED_MAC` | `FEAT_L2PT`, `FEAT_TSO`, `FEAT_RSS` on; `FEAT_PKT_SPI`, `FEAT_LRO`, `FEAT_SHARED_MAC` off | EN-ARCH-030, EN-ARCH-031 |
| Option tags off by default | `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_FEC`, `FEAT_PFC`, `FEAT_SNTP`, `FEAT_NTS`, `FEAT_ROUGHTIME`, `FEAT_CUBIC` | all off | ARCH 2 |
| Option tags on by default | `FEAT_DHCP6`, `FEAT_CHACHA`, `FEAT_EXT_PSK`; `FEAT_PQ_SIG` always on in v1 | on | ARCH 2; EN-ARCH-024 |
| Reserved tags | `FEAT_ZCOPY`, `FEAT_WIFI`, `FEAT_PTP`, `FEAT_EARLY_DATA` | not built in v1 | ARCH 2 |
| `N_SOCKETS` | 4-1024 | 8 `[S]` | ARCH 7.5 |
| `N_TLS_SESSIONS` | 0 to `N_SOCKETS` | 4 `[S]` | ARCH 7.5 |
| `N_INT_CONN` | derived, 8-14 for `L3.LIF_MAX` 1-4; not set independently | 8 (`L3.LIF_MAX` = 1) | ARCH 7.5; EN-ARCH-022 |
| `N_LINKS` | 1-4 | 1 | ARCH 7.5; EN-ARCH-028 |
| `PKT_MEM_SIZE` | 1-64 MiB (on-chip SRAM up to the chosen array; `FEAT_EXTMEM` for DRAM) | 2 MiB | ARCH 7.5, 7.6, EN-ARCH-016 |
| `CELL_SIZE` | 128-2048 B, power of 2 | 256 B `[D]` | ARCH 7.5, OI-ARCH-19 |
| `N_HQ` (host queue pairs) | PCIe 1-64; SPI/QSPI 1-2 | 4 | ARCH 7.5 |
| `N_PKT_TXQ`, `N_PKT_RXQ` | PCIe 2-16 each; SPI/QSPI 1; 0 without `FEAT_L2PT` | 4 / 4 (PCIe); 1 / 1 (SPI/QSPI with `FEAT_PKT_SPI`) | ARCH 7.5; EN-ARCH-031 |
| `PKT_RING_DEPTH` | 64-4096 descriptors, power of 2 (host memory, no packet-memory cost) | 512 | ARCH 7.5 |
| `N_AEAD_LANES` | 1-4 | 1 at 1G; 2 with `FEAT_10G` | ARCH 7.5, OI-ARCH-07 |
| `TMR_CAP` | derived; 102 to 3,654 over the supported range at `N_LINKS` 1 | 102 at 8/4 | ARCH 7.5; EN-ARCH-023, EN-IFC-030 |
| PHY build option `PHY_CFG` | `1G_RGMII`, `1G_SGMII`, `10G` (the on-die attach to the external PHY) | per board; refined at run time by strap/OTP and CSR | PHY 1 |

**Supported configurations by `PKT_MEM_SIZE`:** see Section 7.3.

---

## 3. Block diagram

Functional view (blocks per ARCH 3.2, EN-ARCH-002). The interface-labelled diagram with every IF ID is ARCH 3.1; the interface catalog is IFC 4 (30 active interfaces, IF-32 reserved for `FEAT_WIFI`, IF-03 retired).

```mermaid
flowchart TB
  subgraph HOST["Host"]
    APP["Application + socket library"] --> DRV["Host driver"]
    OSN["Host OS IP stack"] --> NDRV["Packet driver (netdev)"]
  end
  DRV <== "SPI/QSPI or PCIe (strap-selected)" ==> HIF
  NDRV <== "packet rings" ==> HIF

  subgraph DEV["Eithernet device (single die)"]
    direction TB
    HIF["HIF: host interface, queues, DMA, interrupts"]
    REG["REG: registers + mailbox"]
    SCE["SCE: socket command engine"]
    MGT["MGT: config, telemetry, errors"]
    TLS["TLS: record + handshake"]
    XPT["XPT: TCP/UDP engine"]
    NET["NET: IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS"]
    PSW["PSW: packet switch, steering, egress filter, offloads"]
    MAC["MAC: framing, filters, VLAN, pause, timestamps"]
    PHY["PHY: on-die xMII adapter (RGMII/SGMII/USXGMII/XFI), MDIO master"]
    PBM[("PBM: packet buffer manager + packet memory")]
    CRY["CRY: crypto engines + RNG"]
    KEY["KEY: key store, trust anchors"]
    BOOT["BOOT: secure boot, firmware update"]
    PLT["PLT: clocks, reset, power, CSR bus, NVM, control CPU"]

    HIF --- SCE
    HIF --- REG
    HIF --- PSW
    REG --- MGT
    SCE --- TLS
    SCE --- XPT
    TLS --- XPT
    XPT --- NET
    NET --- PSW
    PSW -- "LAI (IF-29)" --- MAC
    MAC --- PHY
    TLS --- CRY
    TLS --- KEY
    KEY --- CRY
    BOOT --- PLT
    MGT -.-> PHY
    MGT -.-> NET
  end
  PHY <== "RGMII or SGMII or USXGMII / XFI + MDIO" ==> EXTPHY["External PHY chip or SFP (board)"]
  EXTPHY <== "Ethernet medium (board)" ==> NETWORK((Ethernet))
```

Packet memory (PBM) is shared by MAC, PSW, HIF, NET, XPT, TLS and CRY through buffer handles (IF-16, EN-ARCH-006); the host packet path is limited by PBM hardware to the PKT_RX and PKT_TX pools (EN-ARCH-036). Platform services (RNG, timers, CSR bus, event and trace, reset/power, NVM, interrupts) are used by most blocks and are not drawn (ARCH 3.1, IFC 4). The Ethernet link module is the MAC core, the on-die PHY block and the external PHY chip together; the Link Abstraction Interface (LAI, IF-29) is its upper edge (ARCH 3.4).

| Block | Function | Realization | Owner role | Module |
|---|---|---|---|---|
| PHY | On-die MAC-side attach only: RGMII and SGMII adapters (1000BASE-X on the SGMII SerDes), USXGMII or XFI/SFI with `FEAT_10G`, MDIO master (clauses 22 and 45, 1.2 V option), `PHY_RST_N`, `PHY_INT_N`, PHY identification, link-state machine. No integrated BASE-T, no PMA analog (the PHY is an external chip) | RTL | Hardware Engineer | PHY (10) |
| MAC | Framing, FCS, filtering, VLAN, 802.3x pause, statistics, RX/TX timestamp hooks; implements the LAI for the Ethernet link module | RTL (+ link-management firmware) | Hardware Engineer | MAC (11) |
| HIF | PCIe endpoint or SPI/QSPI target, queue manager, packet rings, interrupts | RTL | Hardware Engineer | HIF (12) |
| PSW | Packet switch above the LAI: per-link RX steering, egress filter, TX arbitration, host-path offloads, steering tables | RTL | Hardware Engineer | MAC (11) Section 12 (OI-ARCH-29) |
| PBM | Packet memory, cells, pools, reference counts, ECC | RTL | Hardware Engineer | MEM (13) |
| PLT | Clocks, reset, power states, CSR bus, timers, NVM and I2C controllers, control CPU | RTL + CPU | Hardware Engineer | MEM (13) |
| NET | IPv4/IPv6, ARP/ND, ICMP, DHCP, SLAAC, DNS | RTL fast path + firmware | Protocol Stack Engineer | L3 (20) |
| XPT | TCP and UDP engine, connection table, timers, congestion control | RTL fast path + firmware | Protocol Stack Engineer | TCP (21) |
| TLS | TLS 1.3 record and handshake | RTL record layer + firmware | Security Engineer | TLS (30) |
| CRY | AES-GCM, SHA-2, ECC, X25519, ML-KEM-768, ML-DSA-65 verify, RSA verify, TRNG, DRBG | RTL | Security Engineer | SEC (31) |
| KEY | Key store, OTP, trust anchors, device identity | RTL + firmware policy | Security Engineer | SEC (31) |
| BOOT | Boot ROM, image authentication, update, lifecycle, ownership transfer, debug gate | ROM + RTL + firmware | Security Engineer | SEC (31) |
| SCE | Device side of the socket API, handle table, data steering | firmware + RTL steering | Host SW Interface Engineer | SCE (43) |
| REG | Register file and mailbox | RTL | Host SW Interface Engineer | REG (40) |
| MGT | Configuration, telemetry, error handling, update orchestration | firmware | Host SW Interface Engineer | MGT (42) |

External system interfaces (ARCH 3.3): X-01 MAC-PHY attach pins to the external PHY, X-02 host bus, X-03 socket API, X-04 host driver and library, X-05 NVM flash pins, X-06 clocks/reset/straps/power, X-07 debug (locked in production), X-08 host packet-driver contract (PKT 44).

---

## 4. Host interfaces

### 4.1 Transports

One die carries both host transports, and both stay in v1 (`[S]` PDL-2). A boot strap selects exactly one per boot, and above the transport they present an identical queue and command model, register map, status codes and completion formats (EN-ARCH-015). Only framing, CRC, doorbell/interrupt mechanism, DMA versus programmed burst, and queue-count and ring-size limits differ. Transport-specific deviations are listed in HIF (12).

| Property | SPI/QSPI (`FEAT_QSPI`) | PCIe (`FEAT_PCIE`) | Source |
|---|---|---|---|
| Target market | Embedded MCU/SoC | PC (NIC in a PC) | PROJECT.md Goal; ARCH 2 |
| Strap value `HOST_SEL[1:0]` | 01 = SPI, 10 = QSPI | 00 = PCIe; 11 reserved | ARCH OI-ARCH-18; MEM 17.1 |
| Link | SCLK up to 50 MHz, SPI modes 0 and 3, 1 lane (SPI) or 4 lanes (QSPI), CRC-protected frames | `PCIE_GEN` / `PCIE_LANES`: Gen3 x1 baseline; Gen3 x2 required with `FEAT_10G`; Gen4 x1 allowed | HIF 16.5; EN-HIF-146 |
| Interrupt | One IRQ output pin plus cause register | MSI-X (up to 64 vectors), MSI, INTx | HIF 16.5; EN-REG-011 |
| Host queue pairs `N_HQ` | 1-2 | 1-64 | ARCH 7.5 |
| Register window | 64 KiB `REGWIN`, same offsets | BAR0: 64-bit, non-prefetchable, 64 KiB | EN-REG-007, EN-REG-009; HIF 16.5 |
| Register access | 32-bit words, auto-incrementing bursts, CRC-protected frames | 32-bit aligned reads and writes | REG 3.3; EN-REG-010 |
| Ring and data buffer location | In device memory only | Host memory (DMA); device memory optional | EN-REG-012, REG 3.2 |
| Device-memory window | At least 16 KiB | Per capability register | EN-REG-013 |
| Payload throughput per direction | Raw 50 Mb/s (SPI) and 200 Mb/s (QSPI); socket goodput at least 40 Mb/s (SPI) and 160 Mb/s (QSPI); host-bound, below 1 GbE line rate | Gen3 x1 at least 6.4 Gb/s; Gen3 x2 or Gen4 x1 at least 12.8 Gb/s (a `FEAT_10G` build must sustain 10 Gb/s) | HIF 6.4, 7.4; EN-HIF-106, EN-HIF-145 |
| Small-command rate (NOP) | at least 60 k/s (QSPI), 15 k/s (SPI) | at least 1 M/s | HIF 14; EN-HIF-280 |
| PCI identity | n/a | Class code 0x028000; vendor, device and subsystem IDs from OTP (placeholders until assigned); READ_ID signature "ENET" on SPI/QSPI | HIF 16.5; EN-HIF-147 |
| Packet path (L2) | Optional: `FEAT_PKT_SPI`, off by default, 1 TX + 1 RX ring | Present in every build (`FEAT_L2PT`), `N_PKT_TXQ` / `N_PKT_RXQ` rings with per-queue vectors | Section 4.2; EN-ARCH-030 |

Host-bus errors, function reset (PCIe FLR, SPI reset command) and power-state mapping (PCIe D-states, ASPM) are in HIF (12) (ARCH 8.2, 8.3). Pin tables and timing are in Section 13.

**Host software model.** A BSD-like socket API in language-neutral IDL over three completion models (blocking, non-blocking, asynchronous), with TLS credential and session handles, DNS, poll and event queues, socket options and a single error model (API 41 Sections 4 to 8). The library core and driver core use only a transport abstraction (`EnTransport`) and an OS abstraction (`EnOsal`), so the same core runs over PCIe and SPI/QSPI on an RTOS, a general-purpose OS or bare metal (EN-API-003, EN-API-004; API 3). v1 data transfer is copy-only; zero-copy (`FEAT_ZCOPY`) is reserved (OI-ARCH-08).

### 4.2 L2 packet path (raw Ethernet frames for an OS host)

The packet path gives an OS host raw Ethernet II frames on every link instance, for example to a Linux netdev driver. It runs **alongside** the socket path, on the same link and at the same time, with no mode switch (`[S]` PDL-3; EN-ARCH-030). Enabling, disabling or reconfiguring either path does not reset or interrupt the other path's connections or queues.

| Item | Specification | Source |
|---|---|---|
| Availability | Every `FEAT_PCIE` build (`FEAT_L2PT`). On SPI/QSPI only with `FEAT_PKT_SPI` (off by default). The 144-ball SPI-only package (EN-ARCH-048) has no bonded PCIe, so the packet path there is optional (Section 13.6) | EN-ARCH-030; OI-ARCH-35 |
| Blocks | PSW (packet switch directly above the LAI) and HIF (host rings, descriptor DMA and validation); interfaces IF-25 (queues), IF-30 (to NET), IF-31 (steering and identity tables) | ARCH 5.5; MAC 12; HIF 11 |
| Queues | `N_PKT_TXQ` / `N_PKT_RXQ` (Section 7.1), interrupt vector per queue, moderation by time and by frame count; host ring depth `PKT_RING_DEPTH` | EN-ARCH-031; HIF 11.1 |
| Offloads (required per EN-ARCH-031) | TX checksum insertion and RX checksum verification for the IPv4 header and for TCP and UDP over IPv4 and IPv6, with per-frame status; 802.1Q VLAN insert on TX and strip on RX (one tag) | EN-ARCH-031 |
| Offloads (tag-gated) | `FEAT_TSO` (TCP segmentation for IPv4/IPv6, UDP segmentation optional) on; `FEAT_RSS` (Toeplitz hash, host-set key and indirection table) on; `FEAT_LRO` (in-order TCP coalescing) off and disabled at run time by default | EN-ARCH-031; OI-ARCH-35 |
| Steering | Per-link default-deny classifier before any packet-memory cell is allocated: device-stack frames go only to NET; frames needed by both paths reach the host as a copy; per-reason drop counters | EN-ARCH-032; ARCH 5.6 |
| Steering modes | SEPARATE (default): device stack `MAC_dev`, packet path `MAC_host`, each owning its own addresses. SHARED (one MAC address, flow-table steering, port ownership): only when `FEAT_SHARED_MAC` is built: admin-enabled with the LIF down, lockable off until an ownership-authenticated change, steering by ownership (a steering miss is DROP), ownership map published before traffic by atomic swap | EN-ARCH-032, EN-ARCH-033; EN-SEC-238 to EN-SEC-244; `[R]` 19:59 PT; OI-DS-15 |
| Transmit arbitration | Device control frames have strict priority within a token bucket; the rest is shared by byte-based deficit weighted round robin between device-stack data and the host class (default 1:1), and among host queues. A configuration giving the device stack less than 25% of the link under contention is refused | EN-ARCH-034; EN-SEC-220 |
| Egress filter | Anti-spoofing of source MAC, source IP (SEPARATE) or source port (SHARED), ARP/ND impersonation, and ethertype deny list; every drop counted per reason | EN-ARCH-035; EN-SEC-214 to EN-SEC-216 |
| Isolation | Host path limited by PBM hardware to the PKT_RX and PKT_TX pools; TLS plaintext and keys never enter it; host-path load or faults do not reduce device-stack resources | EN-ARCH-036; SEC 13.2 |
| Administration | Privileged `L2_ADMIN` commands (opcodes 0x90-0x98), independently lockable (`L2_LOCK`); driver registers in the L2 window; driver contract in PKT (44) | REG 4.6, 9.3; PKT 44; EN-SEC-217 |

---

## 5. Network interface

### 5.1 Ethernet attach and external PHY

The v1 Ethernet PHY is an **external chip** (or an SFP/SFP+ module); the device has no integrated PHY, no BASE-T transceiver, no MDI or magnetics balls and no PHY analog supply, and the board powers the PHY (`[S]` PDL-10; EN-ARCH-044; ARCH 8.3). The on-die PHY block is the MAC-side attach: xMII adapters (with the PCS and SerDes those adapters need), the MDIO master, `PHY_RST_N`, `PHY_INT_N` and the link-state machine (PHY 10).

| Item | Specification | Source |
|---|---|---|
| Rates | 1000 Mb/s full duplex in every build; 100 and 10 Mb/s full duplex through the external PHY in the 1G builds | EN-PHY-001, EN-PHY-002 |
| 1G attach (pins) | RGMII v2.0 (required per EN-ARCH-044) to an external 10/100/1000BASE-T PHY; SGMII (required per EN-ARCH-044) at 10/100/1000 Mb/s to an external SGMII PHY; 1000BASE-X on the SGMII SerDes (optional, SFP). No parallel GMII or XGMII pins in v1 | IFC IF-01; EN-ARCH-044 |
| 10G option (`FEAT_10G`) | At least one of USXGMII (to an external multi-rate PHY, 10G/5G/2.5G/1G/100M) and XFI/SFI 10GBASE-R at 10.3125 Gbaud (to an SFP+ or a 10G PHY) is required; which one is mandatory and the strap default are open (OI-ARCH-40). SGMII/1000BASE-X on the same lane | EN-ARCH-044; EN-PHY-003, EN-PHY-004; OI-ARCH-40 |
| Duplex | Full duplex only; half duplex resolves to link down | EN-PHY-005 |
| Ports | One network port | EN-PHY-006 |
| PHY management | MDC/MDIO master, clauses 22 and 45, MDC 2.5 MHz default (12.5 MHz maximum); `PHY_RST_N`, `PHY_INT_N`; after reset the PHY identifier is read and the link fails with a recorded error if none is found | IFC IF-02; EN-ARCH-044; PHY 15.4 |
| MDIO IO voltage | A 1.2 V MDIO IO option is required per EN-IFC-038 so a clause 45 10G PHY attaches without a level shifter (`[S]` PDL-12); which of 1.8, 2.5 and 3.3 V remain, and whether the option is its own bank, is OI-ARCH-41. PHY 10 still lists 1.8/2.5/3.3 V and an external level shifter for 1.2 V (OI-DS-20) | EN-IFC-038; OI-ARCH-41 |
| Integrated PHY | None in v1 | EN-ARCH-044 |
| Line-rate datapath | 100% line rate both directions at every supported speed; PHY FIFOs may be dimensioned for 64 to 9600 B as a design margin, not as a supported frame size | EN-PHY-260; EN-ARCH-025 |
| MAC functions | Framing, FCS, padding, per-link station-address filter, VLAN insert/strip, 802.3x pause (baseline); IEEE 802.1Qbb PFC with `FEAT_PFC` (RX-only, MAC 20); per-frame statistics and timestamps | ARCH 3.2; MAC 1 |
| Frame size (FCS included) | Without `FEAT_JUMBO`: 1518 B untagged, 1522 B with one VLAN tag. With `FEAT_JUMBO` (MTU 9000): 9018 B untagged, 9022 B with one VLAN tag. Longer frames are dropped and counted | EN-ARCH-025 |
| Address filters | 8 unicast exact, 32 multicast exact, 256-bin multicast hash per logical interface; up to 4 logical interfaces (VLANs) | MAC 18 |
| VLAN | One logical interface by default; build option of 4 | L3 14 (`L3.LIF_MAX`) |
| EEE | With `FEAT_EEE` (802.3az LPI), only when the adapter and the attached PHY both support it | EN-ARCH-044; EN-PHY-240 to EN-PHY-242 |
| FEC | Clause 74 BASE-R FEC, with `FEAT_FEC` (needs `FEAT_10G` and PHY support) | EN-PHY-071 |
| Timestamps / PTP | IEEE 1588 / 802.1AS is **not** in v1 (`[S]` PDL-11). 64-bit RX and TX timestamps are captured at the xMII boundary from the device timebase and carried in IF-29, IF-30 and IF-25 descriptors as hooks (zero means none); accuracy is that of the device timebase (MAC 4, OI-MAC-05: about +/- 16 ns), not 1588 grade | EN-ARCH-045; ARCH 3.5 |

### 5.2 Network layer

| Item | Specification | Source |
|---|---|---|
| IP | IPv4 and IPv6, header checksum, fragmentation and bounded reassembly, extension-header processing, PMTU discovery | L3 4, 5, 6, 10; EN-L3-100 |
| Address resolution | ARP; IPv6 Neighbor Discovery with a unified neighbor table | L3 7 |
| ICMP | ICMPv4 and ICMPv6 (echo, errors, PMTU) | L3 10 |
| Multicast | MLDv2 (required for ND); IGMPv3 optional | L3 6.3 |
| Address configuration | Static IPv4, DHCPv4 with address conflict detection, IPv6 SLAAC with DAD; DHCPv6 client when `FEAT_DHCP6` is on (on in v1; a build may omit it) | L3 8, 11, 12; EN-L3-270, EN-L3-380, EN-L3-420; EN-ARCH-026 |
| Name resolution | DNS stub resolver (UDP, TCP on truncation, EDNS(0) recommended per EN-L3-450) | L3 13; EN-L3-450 to EN-L3-454 |
| Not supported in v1 | IPsec, DTLS, QUIC, raw IP sockets (the host's own raw Ethernet frames use the L2 packet path, Section 4.2) | ARCH OI-ARCH-11; EN-L3-134 |

### 5.3 Transport

| Item | Specification | Source |
|---|---|---|
| Protocols | TCP and UDP, IPv4 and IPv6 | ARCH 2; TCP 21 |
| TCP options | Window Scale, SACK, Timestamps (each configurable per socket), MSS; ECN optional | EN-TCP-181 to EN-TCP-188 |
| Loss recovery | RACK-TLP with SACK; DupThresh 3 without SACK | EN-TCP-290, EN-TCP-294 |
| Congestion control | NewReno is mandatory and the default (ARCH 2). CUBIC is available when `FEAT_CUBIC` is on. Initial window 10 segments; HyStart++ recommended per EN-TCP-340. | ARCH 2; EN-TCP-330, EN-TCP-335, EN-TCP-340 |
| Listen-side protection | SYN cache, SYN cookies, RFC 5961 protections | EN-TCP-070 to EN-TCP-073; TCP 6.3 |
| Keepalive | Per connection, off by default | EN-TCP-395 |
| TCP Fast Open | With `FEAT_TFO` | EN-TCP-410, EN-TCP-411 |
| UDP | RFC 768, checksums, ICMP error delivery, bounded per-endpoint receive queue, multicast membership through NET | EN-TCP-450 to EN-TCP-460 |
| Connection capacity | `N_SOCKETS` host-visible sockets (any mix of TCP, UDP, listening) plus `N_INT_CONN` derived internal connections for DHCP, DNS and SNTP; TLS-owned connections never use TFO SYN data or early data | ARCH 7.5; EN-ARCH-022 |
| Overload behavior | Defined drop points, per-point counters, memory pressure states, reserved control pool | EN-ARCH-009, EN-ARCH-018; EN-TCP-500 to EN-TCP-505 |

### 5.4 Link abstraction and Wi-Fi roadmap

Every block above the link modules uses only the **Link Abstraction Interface** (LAI, IF-29), per link instance (`link_id`), with Ethernet II frames and metadata; link-type-specific behavior stays inside the link module (EN-ARCH-027). In v1 there is one link module, Ethernet (MAC core, on-die PHY block, external PHY chip), and `N_LINKS` is 1 (range 1-4, EN-ARCH-028). Steering, the packet path, NET, XPT, TLS, SCE and the host APIs are therefore the same for every link type (`[S]` PDL-4).

| Item | Specification | Source |
|---|---|---|
| LAI | Frames, link state (up/down, speed, duplex), MTU, capabilities (`link_caps`), power-save signals and link-management requests; per-link address list (at least `MAC_dev` and `MAC_host`) | ARCH 3.4; IFC IF-29; EN-ARCH-027 |
| Link-agnostic host view | REG exposes per link: a link-type code (0 Ethernet, 1 IEEE 802.11 reserved), a capability word mirroring `link_caps`, state, MTU and speed; link-independent MGT commands; link-type-specific commands in a separate gated range | EN-ARCH-037 |
| Link-layer secrets | Never cross the LAI or appear in a host-readable register; reserved secret plane IF-32 (`FEAT_WIFI` only) | EN-ARCH-029 |
| Wi-Fi link module | `[RM]` Roadmap, after v1 (module WIFI, `spec/15-wifi-link.md`, Hardware Engineer). **No Wi-Fi RTL, firmware or host command is part of v1** | ARCH 13; OI-ARCH-32 `[R]` 19:59 PT |
| v1 hook for the roadmap | No Wi-Fi file in v1. ARCH Section 13 is the LAI hook: `FEAT_WIFI` reserved (CAP_FEAT bit 19), link-type code 1 reserved, IF-32 reserved, and an IF-29 BFM or stub link-type-1 endpoint that drives NET, PSW, MGT and the host APIs without Ethernet-specific change | ARCH 13; EN-ARCH-027; OI-ARCH-32 |

---

## 6. TLS and cryptographic capabilities

Regenerated from TLS (30) v0.3.3, SEC (31) v0.3.3 and the ARCH 0.13 algorithm baseline (EN-ARCH-024). v1 is **TLS 1.3 only** (`[S]` PDL-5; EN-ARCH-043); the hybrid post-quantum group X25519MLKEM768 is **MUST**.

### 6.1 TLS engine

| Item | Specification | Source |
|---|---|---|
| Versions | TLS 1.3 (RFC 8446), client and server, the only version. SSL 3.0, TLS 1.0, 1.1 and 1.2 are never negotiated (a peer offering only those gets a `protocol_version` alert); the TLS 1.2 downgrade sentinels are checked. `FEAT_TLS12` is deleted | EN-TLS-001, EN-TLS-004, EN-TLS-216, EN-TLS-217; EN-ARCH-043 |
| TLS 1.3 cipher suites | TLS_AES_128_GCM_SHA256 (default first) and TLS_AES_256_GCM_SHA384 are required per EN-ARCH-024; TLS_CHACHA20_POLY1305_SHA256 is recommended (`FEAT_CHACHA`, on in v1, hardware only, not required at `FEAT_10G` line rate); AES-CCM not supported. Per-socket restriction and ordering | EN-ARCH-024; EN-TLS-010 to EN-TLS-012, EN-TLS-201, EN-TLS-202; TLS 3.1 |
| Key exchange groups | **X25519MLKEM768 (0x11EC) required in both roles** per EN-ARCH-024, first preference, ML-KEM-768 per FIPS 203, key shares of 1,216 B (client) and 1,120 B (server); x25519 and secp256r1 required; secp384r1 recommended; SecP256r1MLKEM768 (0x11EB) optional; finite-field groups, pure ML-KEM and other ML-KEM sizes not supported. A host option `TLS_REQUIRE_PQ` makes a non-hybrid handshake fail; default off | EN-ARCH-024; EN-TLS-014 to EN-TLS-017, EN-TLS-210, EN-TLS-212, EN-TLS-213, EN-TLS-218; TLS 3.3 |
| Signature verification | ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384, rsa_pss_rsae_sha256 required per EN-ARCH-024; rsa_pkcs1_sha256 required in certificates only; SHA-1 and MD5 refused; RSA 2048 to 4096 bits, smaller keys rejected | EN-ARCH-024; EN-TLS-020, EN-TLS-022 to EN-TLS-024 |
| Signing (own credentials) | ECDSA on P-256 and P-384 required per EN-ARCH-024, with non-exportable keys held in the key store; RSA signing optional (`FEAT_RSA_SIGN`, CAP_FEAT bit 27, default off) | EN-ARCH-024; EN-TLS-021, EN-TLS-200 |
| Record layer | 16 KiB records, separate 64-bit sequence numbers per epoch, KeyUpdate, AEAD usage limits, `record_size_limit` supported | EN-TLS-040 to EN-TLS-048 |
| Resumption | NewSessionTicket and PSK (`psk_dhe_ke` default), server tickets under a rotating device key (default rotation 86,400 s), ticket lifetime default 7,200 s and 7 days maximum; external PSKs are optional (`FEAT_EXT_PSK`, on) | EN-TLS-063 to EN-TLS-065; TLS 7.2 |
| Early data | There is no 0-RTT in v1: no `early_data` is sent in either role, and a peer that sends it is refused with an alert | EN-TLS-070, EN-TLS-175; TLS 8 |
| SNI and ALPN | Client SNI, server credential selection by SNI, ALPN lists per socket | EN-TLS-080 to EN-TLS-083 |
| Certificate validation | RFC 5280 path validation against a per-socket trust store, name check per RFC 9525 (no CN fallback), chain depth default 4 (1 to 8), verify mode REQUIRED by default, OCSP stapling `PREFER` by default (`REQUIRE` optional), host-loaded CRLs optional; no live OCSP or CRL fetch in v1 | EN-TLS-090 to EN-TLS-097, EN-TLS-206, EN-TLS-207 |
| Trusted time | Host-set through MGT; on-device SNTP (`FEAT_SNTP`), NTS and Roughtime are off by default and, if built, enabled only by MGT policy; no trusted time means certificate checks fail by default (`STRICT`); TLS never sets device time from peer data | OI-ARCH-15; EN-TLS-096, EN-TLS-184 to EN-TLS-186; EN-SEC-150 to EN-SEC-159 |
| Mutual TLS | Supported with client credentials; post-handshake client authentication not offered or accepted | EN-TLS-100 to EN-TLS-103 |
| Approved-only mode (FIPS-ready) | Policy `APPROVED_ONLY` (default off in the general build, required on in a certified configuration) restricts offers to suites 0x1301 and 0x1302 and to approved groups and signatures; the TLS 1.3 KDF is a module service | EN-TLS-215, EN-TLS-219, EN-TLS-220; EN-SEC-190 |
| Secure defaults | TLS 1.3 only, `verify_mode` REQUIRED, `time_policy` STRICT, no early data, no key logging; weakening any of them raises an event and is visible in `get_info` | EN-TLS-221; EU CRA Annex I part I |
| Alerts, errors | Defined alert behavior and error codes returned to the host | TLS 13, 14 |
| Concurrency | `N_TLS_SESSIONS` sessions, each bound 1:1 to a TCP connection; concurrent handshakes bounded by `TLS_MAX_HANDSHAKES` = min(8, `N_TLS_SESSIONS`), excess queued then `EN_TLS_ERR_RESOURCE`; `N_TLS_SESSIONS` = 0 disables TLS entirely | EN-TLS-190, EN-TLS-150, EN-TLS-222; TLS 16.1 |
| Handshake memory | 24 KiB per active handshake (24,576 B, hybrid exchange included: 6,132 B of auxiliary state at chain depth 4, inside the 8,188 B area), in control-CPU SRAM, not packet memory; total = `TLS_MAX_HANDSHAKES` x 24 KiB; ML-KEM decapsulation keys live in KEY secure RAM, not in scratch | EN-TLS-193; TLS 16.1; ARCH 7.6 |
| Host-managed credentials | Credential sets 16, trust anchors 64 (REG capability `CAP5`), not tied to `N_TLS_SESSIONS` | TLS 16.1; REG 4.3 |
| Performance | At least 50 full handshakes per second (server role, X25519MLKEM768, ECDSA P-256 with one intermediate, AES-128-GCM, no client authentication) and 200 resumptions per second; at least 50 per second with x25519 only | EN-TLS-194; Section 8 |

### 6.2 Crypto engines

| Function | Algorithms | Source |
|---|---|---|
| Bulk AEAD | AES-128/256-GCM (required per EN-ARCH-024); ChaCha20-Poly1305 when `FEAT_CHACHA` is on (recommended; on in v1; hardware only; not in approved mode) | EN-ARCH-024; SEC 3; EN-SEC-010 |
| Hash, MAC, KDF | SHA-256, SHA-384, HMAC, HKDF, SP 800-108 counter-mode KDF | SEC 3 |
| Key agreement | X25519 (standalone use is not approved), ECDH P-256 and P-384 | EN-SEC-012; EN-SEC-190 |
| Key encapsulation | **ML-KEM-768** (FIPS 203): key generation, encapsulation, decapsulation, each at most 250 us of PKA time; hybrid **X25519MLKEM768** (required per EN-ARCH-024) and optional SecP256r1MLKEM768, combined only inside CRY; capability bit `CAP_MLKEM` always 1 in v1 | EN-ARCH-024; EN-SEC-012, EN-SEC-138; EN-TLS-210 |
| Signatures | ECDSA P-256 and P-384 (sign and verify); **ML-DSA-65** (FIPS 204) verify is required for firmware at every boot stage (`FEAT_PQ_SIG`, always on in v1, EN-ARCH-024 / PDL-14); Ed25519 verify optional; RSA-PSS and PKCS#1 v1.5 verify 2048-4096 (RSA sign optional, `FEAT_RSA_SIGN`); LMS (SP 800-208) not in v1 | SEC 3; EN-SEC-012, EN-SEC-168, EN-SEC-169, EN-SEC-203 |
| Key wrap | AES-256-GCM wrapped blobs; AES-KW optional | SEC 3, 6.5 |
| Prohibited | MD5, SHA-1, DES/3DES, RC4, RSA below 2048 bits | EN-SEC-002 |
| Random numbers | Physical noise source per SP 800-90B with continuous health tests; conditioned; CTR_DRBG AES-256 per SP 800-90A | EN-SEC-020 to EN-SEC-026 |
| Engine channels | At least `CE_CHANNELS` = 8 independent command channels, each operation tagged with its requester domain | EN-SEC-014 |
| Self-test | Known-answer tests before the first cryptographic output after every reset (CAST list), pairwise consistency tests on generated key pairs, error state `SEC_FAULT` on failure | EN-SEC-015, EN-SEC-192 to EN-SEC-194 |
| Bulk throughput | At least 1 Gb/s full duplex AES-GCM (1G); at least 10 Gb/s full duplex with `FEAT_10G`; `N_AEAD_LANES` 1 (1G) or 2 (`FEAT_10G`) | EN-SEC-011; ARCH OI-ARCH-07 |
| Public-key rate | At least 50 ECDSA P-256 signatures, 500 X25519/ECDH operations and 250 ML-KEM-768 operations per second, concurrently | EN-SEC-012 |
| Latency bounds (IF-09) | ML-KEM operations 1 ms and ML-DSA-65 verification 5 ms, including queueing behind one other operation | IFC EN-IFC-017 |

---

## 7. Capacity and memory

All counts are build parameters. **v1 defaults, decided by Scott on 2026-12-04 (PDL-1) and recorded in ARCH 0.12: `N_SOCKETS` = 8, `N_TLS_SESSIONS` = 4, `PKT_MEM_SIZE` = 2 MiB.** Never copy a count into another section of this data sheet: use the parameter name (EN-DS-003).

### 7.1 Parameters

| Parameter | Meaning | v1 default | Range | Source |
|---|---|---|---|---|
| `N_SOCKETS` | Concurrent host-visible sockets (TCP, UDP, listening) | 8 `[S]` | 4-1024 | ARCH 7.5 |
| `N_TLS_SESSIONS` | Concurrent TLS sessions (subset of the sockets) | 4 `[S]` | 0-`N_SOCKETS` | ARCH 7.5 |
| `N_INT_CONN` | Internal connections for DHCP, DNS and SNTP, outside `N_SOCKETS`; derived per device, not set independently | 8 (`L3.LIF_MAX` = 1) | 8-14 for `L3.LIF_MAX` 1-4 | ARCH 7.5; EN-ARCH-022 |
| `N_LINKS` | Link instances; each carries at least one logical interface | 1 | 1-4 | EN-ARCH-028 |
| `PKT_MEM_SIZE` | Packet memory (on-chip SRAM; external DRAM option) | 2 MiB | 1-64 MiB; supported combinations in Section 7.3 | ARCH 7.5, 7.6, EN-ARCH-016 |
| `CELL_SIZE` | Packet memory cell | 256 B `[D]` | 128-2048 B | ARCH 7.5 |
| `N_HQ` | Host queue pairs | 4 | PCIe 1-64; SPI/QSPI 1-2 | ARCH 7.5 |
| `N_PKT_TXQ`, `N_PKT_RXQ` | L2 packet-path queues and interrupt vectors | 4 / 4 (PCIe); 1 / 1 (SPI/QSPI, `FEAT_PKT_SPI`) | PCIe 2-16 each; SPI/QSPI 1; 0 without `FEAT_L2PT` | ARCH 7.5; EN-ARCH-031 |
| `PKT_RING_DEPTH` | Host-memory ring size (no packet-memory cost) | 512 | 64-4096, power of 2 | ARCH 7.5 |
| `TMR_CAP` | IF-17 timer capacity, derived: sum of XPT, NET, TLS, SCE, MGT, LNK and spare budgets | 102 | 102 to 3,654 over the supported range at `N_LINKS` 1 | ARCH 7.5; EN-ARCH-023, EN-IFC-030 |
| `N_AEAD_LANES` | CRY bulk AEAD lanes | 1 (1G); 2 with `FEAT_10G` | 1-4 | ARCH 7.5 |

The device reports its built values to the host in the REG capability registers (maximum sockets, maximum TLS sessions, maximum handshakes, queue limits, memory sizes, credential limits, feature tags) (REG 4.3, 4.5: `CAP1` to `CAP6`, `CAP_FEAT`, `CAP_BUILD`).

### 7.2 Sizing rule and default pool split

`PKT_MEM_SIZE` must be at least the ARCH 7.6 formula result for the build's `N_SOCKETS`, `N_TLS_SESSIONS`, `N_PKT_TXQ`, `N_PKT_RXQ`, `N_LINKS`, line rate and `RTT_d`, using the stated efficiencies (EN-ARCH-016). A combination whose formula result exceeds the provisioned memory is rejected at build-configuration time. The formula, its inputs (8 KiB guaranteed send and receive per socket, one 16 KiB TLS record buffer per direction per session, scaled and fixed pools, the L2 packet-path pools, 10% margin) and the marginal costs (about 20 KiB per socket, 36 KiB per TLS session, 363 KiB per millisecond of `RTT_d` at 1 GbE, 9 KiB per added packet queue, all with margin) are in ARCH 7.6 and are not restated here.

At the default the requirement is 1,598,138 B (1.524 MiB) with the L2 packet path (1,381,869 B without it, so the packet path adds 216,269 B). 2 MiB is the smallest power-of-two size that holds a PCIe build, with 499,014 B (23.8%) headroom. With the pool quotas below, SOCK still covers the elastic part up to an `RTT_d` of about 3.5 ms (ARCH 7.6). Cell metadata RAM is outside `PKT_MEM_SIZE`: MEM 13 sizes it at 56 KiB (7 B per cell) at the 2 MiB default, and ARCH 7.6 now adopts that figure (the earlier 40 KiB estimate is withdrawn). Packet-queue descriptor caches are likewise outside `PKT_MEM_SIZE` (ARCH 7.6; MEM 17.6; OI-DS-19).

**Default pool split (2 MiB build, `N_SOCKETS` 8, `N_TLS_SESSIONS` 4, `N_INT_CONN` 8, packet path on with 4 + 4 queues; ARCH 7.2):**

| Pool | Purpose | Sizing rule | Default quota |
|---|---|---|---|
| RX_INGRESS | Received frames in flight (per link instance) | 512 cells x (line rate / 125 MB/s) x `N_LINKS` | 128 KiB |
| REASM | IP fragment reassembly | Fixed (`L3.REASM_BYTES_MAX`) | 32 KiB |
| TX | Host TX staging, transient headers | 64 KiB (line-rate scaled) + 1 KiB x `N_SOCKETS` | 72 KiB |
| SOCK | Socket send/receive buffering | All memory not assigned to other pools; never less than the ARCH 7.6 requirement | 1428 KiB |
| TLS_REC | TLS record buffers (one per direction per session) | `N_TLS_SESSIONS` x 2 x 16,896 B | 132 KiB |
| CTRL (reserved) | ACK, RST, ARP/ND, ICMP, alerts, management, internal connections | max(32 KiB, 16 KiB + 0.75 KiB x `N_SOCKETS`) + 4 KiB x `N_INT_CONN` | 64 KiB |
| PKT_RX | Host-path received frames and host copies; never lent to device pools | 64 KiB x (line rate / 125 MB/s) + 8 KiB x `N_PKT_RXQ`; 0 without `FEAT_L2PT` | 96 KiB |
| PKT_TX | Host-path transmit frames, including one 64 KiB TSO burst | 64 KiB x (line rate / 125 MB/s) + 8 KiB x `N_PKT_TXQ`; 0 without `FEAT_L2PT` | 96 KiB |

The quotas add up to the 2 MiB default. Quotas other than CTRL, REASM, TLS_REC, PKT_RX and PKT_TX may be retuned at run time by MGT within PBM limits (ARCH 7.2). PBM enforces in hardware which requesters may use each pool; the host packet path can use only PKT_RX and PKT_TX (EN-ARCH-036). Per-socket guaranteed buffers are reserved at socket creation, and creation fails with `ST_NO_BUF` when they cannot be reserved (EN-ARCH-019). A reserved CTRL pool keeps ACK, RST, ARP/ND, ICMP errors, TLS alerts and management responses alive when other pools are exhausted (EN-ARCH-009).

### 7.3 Supported configurations by `PKT_MEM_SIZE`

1 GbE, `RTT_d` 2 ms, packet path on with 4 + 4 queues, `FEAT_JUMBO` off; results of the ARCH 7.6 formula (EN-ARCH-016). A longer `RTT_d`, `FEAT_JUMBO`, more packet queues, more link instances or a different efficiency moves a build to another row; recompute with the formula. Regenerated whenever ARCH 7.6 changes (EN-DS-005).

| `PKT_MEM_SIZE` | Named configurations that fit | Largest `N_SOCKETS` with `T` = `N`/2 | Largest `N_SOCKETS` with `T` = `N` | `FEAT_10G` |
|---|---|---|---|---|
| 1.5 MiB | none with the packet path on a PCIe-bonded package (the default build needs 1.524 MiB); allowed only on the 144-ball SPI-only package (EN-ARCH-048) | 7 | 4 | not supported |
| **2 MiB (default)** | the default build and 16/8 and below (16/16 needs 2.11 MiB) | 21 | 14 | not supported |
| 4 MiB | 64/32, 32/32, 16/16 | 73 | 49 | not supported |
| 8 MiB | 64/64, 128/64 | 177 | 121 | not supported (minimum 11.00 MiB) |
| 16 MiB | 128/128, 256/128 | 387 | 264 | default build to 64/64 (up to 139 sockets at `T` = `N`/2) |
| 32 MiB | 512/128, 1024/256 | 806 | 550 | up to 557 sockets at `T` = `N`/2 |

Selected formula totals from ARCH 7.6 (margin included; the first number of a configuration is `N_SOCKETS`, the second `N_TLS_SESSIONS`): default 8/4 is 1.52 MiB; 16/8 is 1.82 MiB; 64/32 is 3.65 MiB; 128/64 is 6.10 MiB; 1024/256 is 31.25 MiB; with `FEAT_10G`, 8/4 is 11.00 MiB and 64/32 is 13.13 MiB (the 64 KiB terms of PKT_RX and PKT_TX scale with the line rate). Sensitivity at the default: `RTT_d` 1 ms 1.17 MiB, 4 ms 2.23 MiB, 10 ms 4.36 MiB.

### 7.4 Timer capacity

`TMR_CAP` = `TMR_XPT` + `TMR_NET` + `TMR_TLS` + `TMR_SCE` + `TMR_MGT` + `TMR_LNK` + `TMR_SPARE` (EN-ARCH-023). At the default (`L3.LIF_MAX` = 1, `N_LINKS` = 1): XPT 52, NET 20, TLS 12, SCE + MGT + LNK + spare 18, total **102** (rounded up to 112 in the PLT timer RAM). PSW and the HIF packet queues use no IF-17 timers.

### 7.5 On-chip memories (default build: 1 GbE, 8/4, 2 MiB; MEM 17.6)

| Memory | Size | Rule | Owner |
|---|---|---|---|
| Packet SRAM | 2 MiB (+ ECC) | `PKT_MEM_SIZE`, ARCH 7.6 | PBM |
| Cell metadata RAM | 56 KiB | MEM 5.1 | PBM |
| ITCM | 512 KiB | MEM 9.3 | PLT |
| DTCM | 384 KiB (includes 96 KiB TLS handshake scratch) | MEM 9.3 | PLT |
| IPC SRAM | 64 KiB | MEM 9.2 | PLT |
| **Control-CPU SRAM total** | **960 KiB** | ITCM + DTCM + IPC | PLT |
| Timer RAM | 112 entries x 12 B | `TMR_CAP` rounded up to 16 | PLT |
| Trace buffer | 16 KiB | MEM 15.4 | PLT |
| HIF DMEM (queue, packet-ring and staging regions) | 80 KiB | HIF 8 | HIF |
| MAC FIFOs | 4 + 4 + 1 KiB (1G) | MAC 9 | MAC |
| Key-store SRAM (not readable by CPU or host), including TLS ephemeral slots and ML-KEM large slots | about 14.1 KiB at `N_TLS_SESSIONS` = 4 for secure key RAM | SEC 6.1; EN-SEC-032 | KEY |
| Connection table, TLS session table | `N_SOCKETS` + `N_INT_CONN` entries plus a TIME-WAIT reserve; (`N_TLS_SESSIONS` + templates) x 512 B | ARCH 7.1; TLS 16.1 | XPT, TLS |

**Other limits (selected):**

| Item | Value | Source |
|---|---|---|
| Neighbor table | `L3.NBR_MAX` at least max(`N_SOCKETS` + `N_INT_CONN`, 16) entries | EN-ARCH-038; EN-L3-180; L3 14 |
| Routes, destination cache | 16; 2 x `N_SOCKETS` entries (build) | L3 14 (`L3.ROUTE_MAX`, `L3.DESTCACHE_MAX`) |
| IP reassembly | `L3.REASM_BYTES_MAX` = 32 KiB | L3 14; ARCH 7.2 |
| TCP out-of-order segments per connection | 32 (build) | TCP 15.1 (`TCP.OOO_SEGS_MAX`) |
| UDP receive queue per endpoint | 16 KiB / 32 datagrams | EN-TCP-454 |
| Persistent credential key slots | At least 16 persistent, 4 service; ephemeral slots scale with `N_TLS_SESSIONS` | EN-SEC-032 |
| Packet-path steering rules | `N_STEER` flow-steering rules, default 32 | MAC 18 |

---

## 8. Performance

Binding targets are those with an `EN-` requirement. `[T]` rows are VER targets adopted as "v1 spec targets (revisable)" in VER 50 v0.8 Section 10.3 (OI-VER-11 closed); they are not ARCH requirements and are open until ARCH or Scott adopts them (OI-DS-07). Network-side numbers are device targets; host-side throughput over SPI/QSPI is bounded by the host bus (Section 4.1).

| Metric | Target | Status | Source |
|---|---|---|---|
| Aggregate TCP and TLS 1.3 (AES-128-GCM, 16 KiB records) goodput, full duplex, at each occupancy of the EN-ARCH-004 mixes (1, 16 and `N_SOCKETS` connections where those differ), 60 s at `RTT_d` | At least 99% of theoretical maximum per direction, 0 frames dropped inside the device | Requirement | EN-ARCH-004 |
| MAC throughput | 1 Gb/s full duplex, 1.488 Mpps at 64 B; 10 Gb/s and 14.88 Mpps with `FEAT_10G`; every frame size up to the build maximum, no drop while NET and PBM meet their stall bounds | Requirement | EN-MAC-240; MAC 17 |
| MAC latency (idle link, PBM uncontended) | RX at most 1 us (0.5 us with `FEAT_10G`); TX at most 2 us (1.5 us with `FEAT_10G`) | Requirement | EN-MAC-241 |
| PHY datapath line rate | 100% in both directions, every speed, FIFOs dimensioned up to 9600 B as a design margin (supported frame size is EN-ARCH-025) | Requirement | EN-PHY-260; EN-ARCH-025 |
| On-die PHY latency, TX / RX (excludes the external PHY chip) | RGMII at most 64 / 80 ns; SGMII at most 120 / 150 ns; 10GBASE-R at most 150 / 200 ns | Requirement | EN-PHY-261; PHY 15.6 |
| Link-down detection; link-up debounce | At most 1 us (PCS); 10 ms default (CSR-programmable) | Requirement | EN-PHY-132, EN-PHY-133 |
| AEAD bulk throughput | At least 1 Gb/s full duplex (1G); at least 10 Gb/s full duplex (`FEAT_10G`) | Requirement | EN-SEC-011 |
| TLS 1.3 full handshakes | At least 50 per second with X25519MLKEM768 and ECDSA P-256 (server role); at least 50 per second with x25519 only | Requirement | EN-TLS-194 |
| TLS 1.3 PSK resumptions | At least 200 per second (`psk_dhe_ke` with X25519MLKEM768) | Requirement | EN-TLS-194 |
| ML-KEM-768 and ML-DSA-65 operation time | At most 250 us of PKA time per ML-KEM operation; IF-09 bounds of 1 ms (ML-KEM) and 5 ms (ML-DSA-65 verify) | Requirement | EN-SEC-138; EN-IFC-017 |
| Concurrent connections and sessions | `N_SOCKETS` connections and `N_TLS_SESSIONS` sessions sustained | Requirement (capacity) | ARCH 7.5; VER PM-09, PM-09b |
| Host-path fair share | Device stack keeps at least 25% of the link under contention; default 1:1 weights, shares within 2% | Requirement | EN-ARCH-034; EN-SEC-220 |
| Host interface throughput | PCIe at least 93% of the built link payload capacity per direction; QSPI socket goodput at least 160 Mb/s, SPI at least 40 Mb/s | Requirement | EN-HIF-145, EN-HIF-106 |
| Reset to READY | POR to READY at most 350 ms; warm reset to READY at most 400 ms; function reset to queues re-enabled at most 100 ms; link reset to link-up attempt at most 10 ms; host-visible bound at most 2 s (capability-reported) | Requirement | EN-MEM-193; EN-MGT-028; REG 4.3 (`CAP3`) |
| Command completion bounds | Class I at most 100 ms; class X at most 30 s (baseline capability values) | Requirement; values are capability-reported | EN-REG-080; REG 4.3 (`CAP3`) |
| Wire-to-host latency p99 (1518 B, 10% load) | PCIe 1G at most 20 us; QSPI at most 300 us | `[T]` | VER PM-03 |
| Single TCP connection goodput | At least 940 Mb/s (PCIe 1G); at least 120 Mb/s (QSPI) | `[T]` | VER PM-04 |
| TCP connection rate | At least 5,000 per second (PCIe 1G); at least 500 per second (QSPI) | `[T]` | VER PM-07 |
| Cold boot to DHCP lease | At most 3 s (excluding server delay) | `[T]` | VER PM-13 |

The boot-time budget (ECDSA P-384 plus ML-DSA-65 verification of BL2 in SROM) is provisional until Hardware confirms the ML-DSA-65 verify cost (OI-SEC-33; EN-SEC-203).

---

## 9. Register and command summary

Authoritative source: REG (40). The tables there (4.2 and 4.3) are the machine-readable source of truth (EN-REG-021); this section is a pointer and a snapshot of REG 0.4. Register offsets are identical on SPI/QSPI and PCIe (EN-REG-007).

| Window range (REG 3.1) | Block | Contents |
|---|---|---|
| 0x0000-0x00FF | ID | Magic ("ETHE"), device and revision, serial, factory MAC, active host interface, capability registers `CAP0`-`CAP7`, `CAP_FEAT`, `CAP_BUILD`, `CAP_CRY` |
| 0x0100-0x01FF | CTRL | Global control, status and state, reset, heartbeat, watchdog, uptime |
| 0x0200-0x02FF | INT | Interrupt status, mask, mode |
| 0x0300-0x03FF | MBOX | Bootstrap mailbox (usable before queues exist and in recovery) |
| 0x0400-0x05FF | AQ, DMEM | Admin queue configuration; device-memory window control |
| 0x0600-0x06FF | HLTH | Firmware status, fatal error capture, health |
| 0x0700-0x07FF | L2 | L2 packet-path driver registers: control, status, offloads, interrupts, multicast hash, moderation (`FEAT_L2PT`) |
| 0x0800-0x09FF | DROP, DIAG | Drop-reason counters; drop-counter control and test-mode error injection |
| 0x0A00-0x0AFF | L2RING | L2 TX and RX ring registers (`FEAT_L2PT`) |
| 0x1000-0x11FF, 0x1200-0x123F | DB, DB-L2 | Doorbells; L2 ring doorbells |
| 0x2000-0x3FFF | MSIX, PBA | MSI-X table and pending bits (`FEAT_PCIE`) |
| 0x8000-0xFFFF | WIN | Device-memory window |

**Device states seen by the host** (REG 5.1): OFF, BOOT, READY, ENABLING, RUN, DISABLING, IDLE, SLEEP, FW_ACTIVATE, RESETTING, FAULT (READY, ENABLING, RUN and DISABLING are sub-states of the ARCH state READY; FW_ACTIVATE is a BOOT sub-state).

**Command interface.** Host commands are submitted through the bootstrap mailbox or admin and I/O submission queues; completions return in completion queues with phase tags (REG 6, 7). Command classes are I (immediate), X (extended) and L (long-running) (REG 9.1). Opcode groups (REG 9.3):

| Opcode range | Group | Examples |
|---|---|---|
| 0x00-0x2F | Management | IDENTIFY, CONFIG_GET/SET/SAVE, NET_UP/DOWN, queue create/delete, STATS_GET, LOG_READ, HEALTH_GET, TIME_SET, SELF_TEST, DHCP_CONTROL, POWER_CTRL, MODULE_EEPROM_READ, TRACE_CONFIG, SNAPSHOT_GET, RESET, CRASHDUMP_READ, FWUP_*, SEC_ATTEST |
| 0x30-0x33 | Ownership and test mode | SEC_OWNER_UNLOCK, SEC_OWNER_CLAIM, SEC_TM_ENTER, SEC_TM_EXIT (hybrid-signed tokens) |
| 0x40-0x5F | Socket and TLS control | SOCK_OPEN/BIND/LISTEN/ACCEPT/CONNECT/SHUTDOWN/CLOSE/SETOPT/GETOPT, DNS_RESOLVE, TLS_HANDSHAKE, TLS_INFO, TLS_SESSION_SAVE, TLS_KEY_UPDATE, TLS_PEER_CERT, TLS_EXPORTER |
| 0x80-0x8F | Data path | SEND, SENDTO, RECV, RECVFROM (ZC_RELEASE reserved) |
| 0x90-0x9F | L2 packet path (`FEAT_L2PT`) | L2_ADMIN_SET/GET, L2_RULE_SET/GET, L2_LIST_SET/GET, L2_RING_SETUP/TEARDOWN, L2_ADMIN_SAVE |
| 0xC0-0xDF | Credentials | KEY_GENERATE, KEY_IMPORT_WRAPPED, CSR_CREATE, CRED_*, TRUST_STORE_CREATE, SEC_ZEROIZE_ALL |
| 0xE0-0xFF | Debug and test | LOOPBACK, TEST_INJECT |

Command privileges (configuration, firmware, credential administration, `L2_ADMIN`) are enforced per opcode and independently lockable (REG 9.2; EN-SEC-039, EN-SEC-084, EN-SEC-217, EN-SEC-230). Status and event code tables are shared across modules (REG 11, 12). Socket API semantics: API (41) and SCE (43); the per-call mapping to opcodes is API 10.

---

## 10. Security features

Source: SEC (31) v0.3.3 and ARCH 9. Threat model: SEC 14. The whole project is open source and firmware is open (PDL-6, PDL-8); security depends only on keys held in KEY and on the owner's signing keys, never on the secrecy of a design artifact (EN-ARCH-039).

| Feature | Summary | Source |
|---|---|---|
| Secure boot | Immutable boot ROM (SROM) verifies the next stage against a root key hash in OTP (at least 4 slots, per-slot revocation); each stage verifies the next; failure falls back to the alternate slot then recovery; boot measurement recorded | EN-SEC-060 to EN-SEC-066; EN-ARCH-007 |
| Hybrid firmware signatures | Every boot stage and firmware image carries ECDSA P-384 (SHA-384) plus ML-DSA-65 signatures over the same header and payload hash, and both must verify before the image runs (`FEAT_PQ_SIG`, always on in v1, CAP_FEAT bit 22 kept); ML-DSA-65 verification is in CRY, available out of reset; LMS is not in v1 (`[S]` PDL-14) | EN-ARCH-024; EN-SEC-168, EN-SEC-169, EN-SEC-203 |
| Open signed firmware | Firmware is never encrypted (the header flag is reserved and an image that sets it is rejected; no decryption key exists); the image format and signing tools are open specification and open-source software with test vectors; reproducible builds are recommended (EN-SEC-173); no secret in published artifacts | EN-ARCH-040; EN-SEC-170 to EN-SEC-173 |
| Owner-controlled root of trust | The creator controls only the first stage (SROM and BL2); main firmware is verified under the owner authority keys in a sealed owner control block, and the key changes only by authenticated ownership transfer (hybrid-signed unlock token, claim with proof of possession); optional irreversible hard ownership moves the ROM-level root to the owner | EN-ARCH-041; EN-SEC-160 to EN-SEC-167, EN-SEC-230, EN-SEC-231 |
| Wipe on ownership transfer | Field ownership transfer is allowed and always wipes all device secrets (no KEEP_DATA) (`[S]` PDL-13). A successful claim (and an owner-reset strap event) zeroizes every owner-derived and device secret except the factory device identity (credentials, trust stores, tickets, session keys, configuration, audit log) and advances the key epoch; creator and owner security versions never decrease | EN-ARCH-046; EN-SEC-163, EN-SEC-164, EN-SEC-174 |
| Anti-rollback | Security versions for the creator and owner domains; OTP thermometer counters advanced only after commit | EN-SEC-068, EN-SEC-069 |
| Firmware update | Authenticated only; A/B slots; trial boot with watchdog and bounded attempts; commit; recovery mode; privileged host command | EN-SEC-080 to EN-SEC-087 |
| Lifecycle | RAW, TEST, PROVISIONING, SECURED, RMA, DECOMMISSIONED; one-way, fail-closed, encoded in OTP; readable by the host | SEC 9; EN-SEC-070 to EN-SEC-072 |
| Debug lockdown | JTAG/SWD and scan disabled in hardware out of reset in SECURED; authenticated challenge-response unlock for non-secret debug; every unlock recorded | EN-SEC-090 to EN-SEC-094 |
| Key store | Keys addressed by handle; non-exportable; attributes fixed at creation; usage and domain binding enforced on every operation; ephemeral keys bound to one TLS session; persistent keys wrapped | EN-SEC-030 to EN-SEC-038; EN-ARCH-013 |
| Zeroization | On session end, reset, fault, tamper, RMA, ownership transfer, and on host command | EN-SEC-040, EN-SEC-041, EN-SEC-163 |
| Device identity and attestation | Factory identity key generated on device, never exported; signed attestation of lifecycle state, firmware version, owner state and key hash, and measurements | EN-SEC-050 to EN-SEC-052, EN-SEC-165 |
| FIPS-ready cryptography | Whole-chip FIPS 140-3 module boundary (single-chip embodiment) (`[S]` PDL-15); approved-only mode `APPROVED_ONLY`; approved-algorithm table including ML-KEM-768 and the module-enforced hybrid X25519MLKEM768 (standalone X25519 and ChaCha20-Poly1305 are non-approved); CASTs before first output, pairwise consistency tests, error state `SEC_FAULT`; provisional overall target Level 2 (Security proposes Level 2) with a Level 3-ready design; certification is later and not claimed | EN-ARCH-042, EN-ARCH-047; EN-SEC-190 to EN-SEC-199, EN-SEC-201, EN-SEC-202 |
| EU Cyber Resilience Act | Secure by default, SBOM in the signed image header, vulnerability-handling hooks, security support period of at least five years stored in the header, security logging and data erasure, attack-surface minimization | EN-SEC-180 to EN-SEC-188 |
| Packet-path isolation | Host packet path is a separate trust domain: default-deny steering, DEVICE_STACK frames never reach the host, host DMA limited to PKT_RX and PKT_TX, descriptors copied in and validated, egress anti-spoof filter, fair-share arbitration, per-queue fault containment | EN-ARCH-030 to EN-ARCH-036; EN-SEC-210 to EN-SEC-229 |
| Shared-MAC controls (`FEAT_SHARED_MAC`, off by default) | Enable only with the LIF down and by `L2_ADMIN`; lockable off by a sticky lock that survives reset until an ownership-authenticated change; steering by ownership with an unmatched frame DROP; host egress source MAC/IP/port ownership check; ownership map published before traffic by atomic swap and fail-closed; link-layer keys isolated from the host path | EN-SEC-238, EN-SEC-240 to EN-SEC-244; OI-DS-15 |
| Host isolation | DMA restricted to host-designated regions; mailbox commands range-checked; W^X and task separation on the control CPU; plaintext of one connection unreadable by another | EN-SEC-110 to EN-SEC-113 |
| Side-channel and fault resistance | Constant-time operations, blinding, first-order DPA countermeasures for long-term keys, voltage, clock and temperature sensors, fault-hardened boot decisions | EN-SEC-100 to EN-SEC-105 |
| Protocol hardening | SYN cookies, RFC 5961, randomized DNS IDs and ports, bounded reassembly, extension-header limits | TCP 6.3; EN-L3-451; EN-L3-135 |
| Conformance | Algorithm vectors (ACVP/Wycheproof), TRNG assessment, secure boot negative tests | EN-SEC-120 to EN-SEC-124 |

---

## 11. Management, diagnostics and telemetry

MGT (42) v0.2 owns configuration, telemetry, events, health, reset levels and recovery, crash dump, the host-side firmware update flow and attestation (MGT 1).

### 11.1 Configuration and control

Configuration, status, link and DHCP control, time setting, reset, power and firmware update are host commands handled by the management agent, which also applies persisted configuration after boot (REG 9.3; MGT 3, 4; ARCH 6.2, 6.3). Time is set by the host; on-device SNTP is a MAY (ARCH OI-ARCH-15). L2 packet-path administration (steering, allowed addresses, promiscuous mode, offload policy, shared-MAC enable) is by privileged `L2_ADMIN` commands, not by MGT configuration keys (REG 4.6; MGT 4.10). Link commands are link-type independent; link-type-specific commands sit in a separate gated range (EN-ARCH-037). Reset levels: R1 link, R2 function, R3 device warm, and power-on reset, with recovery-time bounds (MGT 8; EN-MGT-028).

### 11.2 Counters, events and logs

| Item | Summary | Source |
|---|---|---|
| Drop accounting | Every drop is counted per drop point with a reason code from the device-wide `DropCode` enumeration and reported at a rate-limited severity; separate counters for frames steered to the device stack and to the L2 path | EN-ARCH-018; EN-IFC-036; ARCH 7.4; MGT 5.2 |
| Error reporting | Every error becomes a transaction status, a connection event, or an event to MGT; no silent discard | EN-ARCH-008; ARCH 6.4 |
| Statistics, logs, health, crash dump | STATS_GET (20 counter groups: device, host interface, MAC, IPv4, IPv6, ICMP, UDP, TCP, TLS, SCE, socket, PBM, drop, MGT, SEC, PHY, per-path, L2), LOG_READ, HEALTH_GET, CRASHDUMP_READ, SNAPSHOT_GET | REG 9.3; MGT 5.2 |
| Events to host | Mailbox event queue plus interrupt | ARCH 6.2; REG 12 |
| Trace | Transaction-level trace export for debug and verification | IFC (IF-20); REG (TRACE_CONFIG) |
| Buffer accounting | Per-owner and per-pool buffer counts readable | EN-ARCH-012 |
| Error classes | Transaction, connection/session, correctable, uncorrectable-contained, device fatal (FAULT, host reset) | ARCH 6.4 |

### 11.3 Diagnostics

Ordinary (non-security) diagnostics are available in every lifecycle state through MGT and are not gated by test mode or by lifecycle `TEST` (EN-ARCH-021): PHY-adapter loopback modes and PRBS generation and checking on the on-die PHY block, MAC loopback and error injection hooks, counters and buffer-occupancy snapshots, and transaction trace that carries no key material or TLS plaintext (EN-PHY-220, EN-PHY-221; MAC 11; EN-ARCH-021). Loopback that reaches the external PHY chip depends on that PHY's capability.

### 11.4 Test mode

Test mode is a runtime enable (deterministic RNG output, key injection for replay, time acceleration, error injection) that can be entered only while the lifecycle state is `TEST`, only through the SEC entry and exit procedure (hybrid-signed tokens), is forced off when `TEST` is left, and is never available in later lifecycle states, including production (EN-ARCH-014, EN-ARCH-020; EN-SEC-231). Its state is visible in a REG status register (EN-ARCH-014). Zeroization on entry, sticky taint and attestation are defined by SEC (31). Key logging exists only in `TEST` and is reported in telemetry when active (EN-TLS-062).

---

## 12. Power, clocks and reset

Numbers below are from MEM (13) Section 17 and are engineering estimates `[E]` pending synthesis and process selection (OI-MEM-15). Structure from ARCH 8:

| Item | Summary | Source |
|---|---|---|
| Power domains | AO (always-on), CORE, SerDes analog, HOSTIF (PCIe PHY). There is **no PHY analog domain**: the Ethernet copper or fiber front end is powered on the board by the external PHY (PDL-10). An optional 1.2 V MDIO rail is OI-ARCH-41 | ARCH 8.3; EN-ARCH-044 |
| Device power states | OFF, BOOT, READY, IDLE (clock-gated, link up, wake on packet or doorbell), SLEEP (core retained, link low power, wake on host or Wake-on-LAN), FAULT | ARCH 8.3; REG 5.1 |
| Wake latency | From IDLE at most 0.01 ms; from SLEEP at most 2 ms | MEM 17.4 `[E]` |
| Host power mapping | PCIe D-states and ASPM map onto these in HIF (12) | ARCH 8.3 |
| Link power save | Signalled on the LAI (`ps_state` events, `ps_hint` op); Ethernet uses EEE LPI with `FEAT_EEE` when the external PHY supports it | ARCH 8.3; EN-ARCH-044 |
| Host power command | POWER_CTRL | REG 9.3 |
| Clock domains | `clk_ref` 25 MHz crystal or external (+/- 50 ppm); `clk_core` 250 MHz (1G builds may run 125 MHz); `clk_cpu` 400 MHz (200 MHz low-power profile); line clocks `clk_rx`/`clk_tx` 125 MHz (1G) or 156.25 MHz (`FEAT_10G`); PCIe PIPE clock 125/250 MHz from the 100 MHz REFCLK; SPI SCLK up to 50 MHz; NVM clock 100 MHz (flash SCK up to 50 MHz); always-on 32.768 kHz | MEM 6.1; ARCH 8.1 |
| Reset levels | Power-on, device warm, function (PCIe FLR or SPI reset command), link, block soft, host transport (PERST_N / SPI_RST_N) | ARCH 8.2; MEM 7.1 |
| Reset sequence | Strap latch, SROM verifies BL2 and BL2 verifies firmware (ECDSA P-384 and ML-DSA-65), `fw_release`, firmware init to READY | MEM 7.2; EN-MEM-193 |

---

## 13. Pinout, electrical, timing, power and package

These sections carry the Hardware Engineer's content (EN-DS-002): pinout, supplies, power, timing and package from MEM 13 Section 17 (the pin and package owner, which collects the others), PHY 10 Section 15, HIF 12 Section 16 and MAC 11 Section 18. Values marked `[E]` are the owner's estimates. All four files were last changed at 19:47 PT, before the external-PHY decisions (PDL-10 to PDL-12) were recorded in ARCH 0.12; where they differ from those decisions the difference is listed in Section 13.8 and in OI-DS-20, and the module file governs until its owner changes it (EN-DS-007).

### 13.1 Input status

| Expected input | Status at this draft (2026-12-04 20:08 PT) |
|---|---|
| spec/10-phy.md Section 15 (pins, DC, RGMII, MDIO and SerDes electrical, power, latency) | **Present** (PHY 0.4) |
| spec/11-mac.md Section 18 (no package pins; standards, filters, offloads, power share) | **Present** (MAC 0.5) |
| spec/12-host-interface.md Section 16 (host pins, DC, SPI/QSPI timing, PCIe timing, identity) | **Present** (HIF 0.4) |
| spec/13-platform.md Section 17 (pinout groups, package, supplies, timing, power, memories) | **Present** (MEM 0.4) |
| ESD, reliability, regulatory and certification data | **Absent: TBD** (OI-DS-10) |
| 1.2 V MDIO IO option (electrical, rail, pin) | **Absent: TBD** (OI-ARCH-41; OI-DS-20) |

### 13.2 Pinout

Signal groups of the 196-ball package (MEM 17.1). **84 signals** on the Gen3 x1 / Gen4 x1 baseline, **88** with `PCIE_LANES` = 2 (`FEAT_10G` Gen3 x2). There are no MDI, magnetics or PHY analog balls: the Ethernet medium belongs to the external PHY chip or SFP (EN-ARCH-044).

| Pin group | Pins | Count | Direction / type | Detail |
|---|---|---|---|---|
| Reference clocks | `XTAL_IN`, `XTAL_OUT` (25 MHz); `XTAL32_IN`, `XTAL32_OUT` (32.768 kHz, optional) | 4 | analog | MEM 6.1 |
| Reset, wake | `POR_N` (Schmitt), `WAKE_IN` | 2 | in | MEM 7, 8 |
| Straps | `HOST_SEL[1:0]`, `IF_MODE[2:0]`, `BOOT_SRC` | 6 | in, weak pull-down, sampled at POR | MEM 10.1 |
| Host: PCIe | `PCIE_REFCLK_P/N`, `PCIE_TX_P/N`, `PCIE_RX_P/N`, `PERST_N`, `CLKREQ_N`, `WAKE_N`; plus `PCIE_TX1_P/N`, `PCIE_RX1_P/N` when `PCIE_LANES` = 2 | 9 (x1) / 13 (x2) | diff / open-drain | HIF 16.1 |
| Host: SPI/QSPI | `SPI_SCLK`, `SPI_CS_N`, `SPI_IO[3:0]`, `SPI_IRQ_N`, `SPI_RST_N` | 8 | in / bidir / open-drain | HIF 16.1 |
| Ethernet RGMII (to the external PHY) | `RGMII_TXC`, `RGMII_TX_CTL`, `RGMII_TXD[3:0]`, `RGMII_RXC`, `RGMII_RX_CTL`, `RGMII_RXD[3:0]` | 12 | out / in | PHY 15.1 |
| Ethernet SerDes (SGMII, 1000BASE-X, USXGMII, XFI/SFI) | `SD_TX_P/N`, `SD_RX_P/N`, `SD_REFCLK_P/N` | 6 | diff | PHY 15.1 |
| PHY management | `MDC`, `MDIO`, `PHY_RST_N`, `PHY_INT_N` | 4 | out / bidir / out / in | PHY 15.1 |
| SFP sideband | `SFP_TX_DISABLE`, `SFP_TX_FAULT`, `SFP_LOS`, `SFP_MOD_ABS`, `SFP_RS0`, `SFP_RS1` | 6 | out / in | PHY 15.1 |
| I2C | `I2C0_SCL/SDA` (SFP), `I2C1_SCL/SDA` (board) | 4 | open-drain | MEM 12.2 |
| Flash (NVM) | `FL_SCK`, `FL_CS_N`, `FL_IO[3:0]` | 6 | out / bidir | MEM 12.1 |
| JTAG | `TCK`, `TMS`, `TDI`, `TDO`, `TRST_N` (locked in production) | 5 | in / out | MEM 15.7; SEC 11 |
| Debug | `UART_TX`, `UART_RX`, `TRACE_CLK`, `TRACE_D[3:0]`, `CLK_OBS` | 8 | out / in | MEM 15.4, 15.7 |
| GPIO | `GPIO[3:0]` (LEDs: link, activity by default) | 4 | bidir | MEM 13.2 |

Pins of the host transport not selected by `HOST_SEL` are held in their reset state (HIF 16.1). No external-DRAM pins are listed, although ARCH 7.6 allows an external DRAM option above the on-chip capacity (OI-DS-21).

### 13.3 Electrical characteristics

| Item | Value | Source |
|---|---|---|
| Supply rails | `VDD_CORE` 0.80 V +/-5%; `VDD_AO` 0.80 V +/-5% (may tie to `VDD_CORE` if SLEEP is not used); `VDDA_SD_L` / `VDDA_SD_H` 0.90 V / 1.80 V +/-3% (SerDes); `VDDA_PCIE_L` / `VDDA_PCIE_H` 0.90 V / 1.80 V +/-3%; `VDD_OTP` 1.80 V +/-5% (OTP program supply). No PHY analog rail | MEM 17.3; EN-ARCH-044 |
| I/O banks | `VDDIO_HOST` 1.8 V or 3.3 V +/-10%; `VDDIO_ETH` 1.8, 2.5 or 3.3 V +/-5% (RGMII 2.5 V typical; MDIO, `PHY_RST_N`, `PHY_INT_N`, SFP sideband); `VDDIO_FLASH` 1.8 V or 3.3 V +/-10%; `VDDIO_MISC` 1.8 V or 3.3 V +/-10% | MEM 17.3 |
| MDIO at 1.2 V (PDL-12) | **TBD**: the option is required per EN-IFC-038; MEM 17.3 and PHY 15.2 list no 1.2 V rail, and PHY 11 still says an external level shifter is needed | OI-ARCH-41; OI-DS-20 |
| Power sequencing | Any order permitted; `POR_N` stays low until all rails are within tolerance plus 1 ms; I/O are fail-safe (no back-powering) when their `VDDIO` is off | MEM 17.3 |
| DC, Ethernet bank (`VDDIO_ETH`) | VIH min / VIL max: 0.65 x VDDIO / 0.35 x VDDIO at 1.8 V; 1.7 / 0.7 V at 2.5 V; 2.0 / 0.8 V at 3.3 V. VOH min / VOL max: VDDIO - 0.45 / 0.45 V (1.8 V); 2.0 / 0.4 V (2.5 V); 2.4 / 0.4 V (3.3 V). Input capacitance at most 5 pF; RGMII driver impedance 50 ohm +/-20% | PHY 15.2 |
| DC, host bank (`VDDIO_HOST`) | VIH min / VIL max: 0.65 x VDDIO / 0.35 x VDDIO at 1.8 V; 2.0 / 0.8 V at 3.3 V. VOH min / VOL max: VDDIO - 0.45 / 0.45 V at 4 mA (1.8 V); 2.4 / 0.4 V at 8 mA (3.3 V). Weak pulls 30-90 kohm; Schmitt hysteresis at least 0.1 x VDDIO; open-drain sink at least 4 mA at 1.8 V and 8 mA at 3.3 V | HIF 16.2 |
| SerDes | SGMII / 1000BASE-X 1.25 Gbaud +/-100 ppm, 400-800 mVppd TX swing, RX operates at BER 1e-12 with 200 mVppd; 10GBASE-R 10.3125 Gbaud +/-100 ppm at the SFF-8431 host compliance point; reference clock 125 / 156.25 MHz, at most 1 ps RMS jitter (12 kHz-20 MHz); analog details `[IP-DEPENDENT]` | PHY 15.5 |
| PCIe | PCIe Base 4.0 transmitter and receiver specifications at the built `PCIE_GEN` (8.0 GT/s Gen3, 16.0 GT/s Gen4); REFCLK 100 MHz +/-300 ppm HCSL | HIF 16.4 |
| Operating temperature | Tj -40 to +105 C (industrial) `[E]`; theta-JA about 25 C/W on JEDEC 2s2p `[E]` | MEM 17.5 |
| Absolute maximum ratings, ESD, reliability | **TBD** (OI-DS-10) | none |

### 13.4 Timing characteristics

| Item | Value | Source |
|---|---|---|
| RGMII v2.0 (load 5 pF, at the device pins) | Period 7.2 / 8.0 / 8.8 ns (1G); duty 45-55%; TX skew +/-0.5 ns; internal delay 1.5-2.5 ns (2.0 nominal); RX setup and hold at least 1.0 ns; rise/fall at most 0.75 ns | PHY 15.3 |
| MDIO | MDC at most 12.5 MHz (2.5 MHz default); MDC high/low at least 40 ns; output setup/hold at least 10 ns; read data valid at most 300 ns after MDC rising; external PHY reset low at least 10 ms | PHY 15.4 |
| SPI/QSPI (load 15 pF) | SCLK up to 50 MHz; CS_N setup/hold 5 ns, CS_N high between frames at least 40 ns; data setup/hold 2 ns; output valid at most 7 ns; high-Z at most 8 ns after CS_N high; `SPI_RST_N` pulse at least 1 us, first frame 10 us after release; interrupt cause to `SPI_IRQ_N` at most 1 us | HIF 16.3 |
| PCIe | `PERST_N` assertion at least 100 us; release to LTSSM Detect at most 20 ms; to configuration requests accepted at most 100 ms; FLR completion at most 100 ms; L1 exit reported below 8 us | HIF 16.4; EN-HIF-143 |
| Device level | `POR_N` low pulse at least 10 us; strap setup 1 us and hold 100 us; crystal 25 MHz +/-50 ppm; POR to READY typical 200 ms, at most 350 ms; warm reset to READY typical 250 ms, at most 400 ms; TCK at most 25 MHz; flash SCK at most 50 MHz; I2C 100/400 kHz | MEM 17.4; EN-MEM-193 |

### 13.5 Power

Estimates `[E]` for a 22 nm-class low-power process, 25 C, typical silicon, from MEM 17.5. The Ethernet PHY chip, its magnetics and the SFP are on the board and are not included.

| State / build | Default build, 1G RGMII, QSPI host | 1G SGMII, PCIe Gen3 x1 | `FEAT_10G`, PCIe Gen3 x2 (or Gen4 x1) |
|---|---|---|---|
| RUN, line rate, TLS on all traffic | 0.55 W | 0.85 W | 2.4 W |
| READY, link up, idle traffic | 0.30 W | 0.55 W | 1.4 W |
| IDLE | 0.12 W | 0.30 W | 0.9 W |
| SLEEP (retention, link off) | 4 mW + 1.5 mW per MiB retained SRAM | same, plus PCIe L1.2 | same |

Block shares: on-die PHY block 20 mW digital plus RGMII I/O 35 mW at 2.5 V (RGMII); 45 mW total with SGMII; 180 mW total with 10GBASE-R (+15 mW with FEC) (PHY 15.6); MAC 25 mW at 1G and 140 mW at 10G (MAC 18); PCIe link at most 150 mW (Gen3 x1), 250 mW (Gen3 x2), 220 mW (Gen4 x1) (HIF 16.4). Wake latency is in Section 12.

### 13.6 Package

| Item | Specification | Source |
|---|---|---|
| Full package | 196-ball FCBGA, 0.8 mm pitch, 12 x 12 mm (proposal): 84 signals + 112 power/ground/analog supply balls on the baseline; 88 signals + 108 with `PCIE_LANES` = 2. Differential pairs on the outer two rows | MEM 17.2 |
| SPI-only option | 144-ball, 0.65 mm pitch, 9 x 9 mm (proposal): package option of the same die, not a separate product (EN-ARCH-048, `[R]` 20:15 PT). PCIe pins unbonded and SPI/QSPI fixed by strap. MEM 17.2 also omits SerDes balls in this sketch, so Ethernet would be RGMII only there (no SGMII, 1000BASE-X or `FEAT_10G`) — confirm with Hardware Engineer. The L2 packet path exists only with `FEAT_PKT_SPI`. 1.5 MiB packet memory is allowed only for this package (ARCH 7.6) | MEM 17.2; PHY 15.1; EN-ARCH-048; OI-ARCH-28 |
| `FEAT_10G` builds | Need PCIe Gen3 x2 or Gen4 x1 and the 196-ball package | HIF 7.4, 16.5 |
| Ball map, ordering package codes | **TBD** | MEM 17.2 (proposal) |

### 13.7 Compliance and standards

No regulatory, interoperability or security certification is claimed or specified in the module specs (OI-DS-10). Standards the design addresses: IEEE 802.3 full duplex, 802.1Q (single tag), 802.3x PAUSE, 802.3az EEE (`FEAT_EEE`), 802.1Qbb PFC receive (`FEAT_PFC`), RGMII v2.0, Cisco SGMII, USXGMII, SFF-8431 (SFI), PCIe Base 4.0 and CEM, TLS 1.3 (RFC 8446) with hybrid ML-KEM (FIPS 203), ML-DSA (FIPS 204) (MAC 18; PHY 15; HIF 16; TLS 3; SEC 3). Design targets: EU Cyber Resilience Act and FIPS 140-3 readiness (provisional Level 2), with certification later (PDL-7; EN-SEC-202); IEC 62443-4-2 is informative only (SEC 17.3). Algorithm conformance testing is specified in EN-SEC-120.

### 13.8 Reconciliation with the external-PHY decision and stale hardware inputs

The pin tables above already match an external PHY: PHY 10 Section 15.1 drives an "external PHY reset" and takes an "external PHY interrupt", has no MDI pins, and MEM 13 Section 17.1 lists no analog Ethernet balls. The on-die SerDes and PCS are retained (PHY 10 Section 2). What is stale:

| Owner file | Stale or conflicting item (the module governs until its owner changes it) | Open issue |
|---|---|---|
| PHY 10 v0.4 | OI-PHY-01 (integrated 1000BASE-T "deferred to Scott"), OI-PHY-06 (PTP) and OI-PHY-08 (MDIO voltage) are still open; Section 11 says a 1.2 V clause 45 PHY needs an external level shifter, and Section 15.2 has no 1.2 V row. PDL-10, PDL-11 and PDL-12 decide all three. 10G attach (SFP+/SFI or USXGMII) is consistent with EN-ARCH-044 but not yet with OI-ARCH-40 | OI-DS-20 |
| MAC 11 v0.5 | Still owns and specifies IF-03 (retired in IFC 0.10; replaced by IF-29 and IF-30) and IF-25 (owner is now PSW, IFC 0.12.1); SHARED_MAC is a plain optional mode with `MISS_ACT` default TO_HOST (EN-SEC-240 and ARCH 5.6: `FEAT_SHARED_MAC`, steering miss DROP); keeps OI-MAC-05 (PTP) open; no MAC block shown with the PSW name | OI-DS-15, OI-DS-20 |
| HIF 12 v0.4 | Header "aligned with ARCH v0.9"; IF-25 consumed from MAC, "activation pending in IFC" (OI-HIF-01); `FEAT_PKT_SPI` and PKT pools listed as requests | OI-DS-20 |
| MEM 13 v0.4 | Header "aligned with ARCH v0.9"; `PLT_BUILD_CFG` lists `FEAT_TLS12` at bit 3 and a requested `FEAT_EXTMEM` at bit 9, a numbering that differs from REG `CAP_FEAT` (ARCH now registers `FEAT_EXTMEM` at bit 26); pools PKT_RX/PKT_TX are "proposed" and the host-frame pools were absent in v0.9; cell metadata RAM 56 KiB is now adopted in ARCH 7.6; no 1.2 V MDIO bank, no external-DRAM pins | OI-DS-16, OI-DS-19, OI-DS-20, OI-DS-21 |

---

## 14. Revision history

| Version | Date (PT) | Change |
|---|---|---|
| 0.1 | 2026-12-04 | First draft: all content sections; pinout, electrical, timing, power and package carried as TBD placeholders except PHY pins and timing. Scope-sensitive items collected in Section 0. |
| 0.2 | 2026-12-04 | ARCH/IFC 0.9: filled capacity and memory from ARCH 7.5/7.6 (default `PKT_MEM_SIZE` 2 MiB, supported-configuration table, pool quotas, `TMR_CAP`); applied EN-ARCH-024/025/026 and the new feature tags; closed OI-DS-03, OI-DS-04, OI-DS-05, OI-DS-08, OI-DS-09. Hardware inputs still absent except PHY. |
| 0.3 | 2026-12-04 | ARCH/IFC 0.12.1, TLS/SEC 0.3.3, REG 0.5, L3/TCP 0.7. Added the L2 packet path (PSW, IF-25 queues, offloads, `FEAT_PKT_SPI`, separate and optional shared MAC), LAI and `N_LINKS`, Wi-Fi roadmap, open-source/CRA/FIPS-ready/owner-root-of-trust content, external PHY, no PTP with timestamp hooks, 1.2 V MDIO option; regenerated Section 6 (TLS 1.3 only, no 0-RTT, X25519MLKEM768, ML-KEM-768, ML-DSA-65, hybrid firmware signatures); rebuilt Sections 2, 7 and 13; feature tag table with `CAP_FEAT` bits 0 to 25; closed OI-DS-01 and OI-DS-02; opened OI-DS-14 to OI-DS-21; added EN-DS-008, EN-DS-009. |
| 0.4 | 2026-12-04 20:24 PT | Synced to ARCH/IFC 0.13 and PDL rows 13-16 (wipe-on-transfer, hybrid P-384 + ML-DSA-65 MUST at every stage with `FEAT_PQ_SIG` always on, whole-chip FIPS boundary, license now PDL-16). 144-ball SPI-only package recorded as a package option (EN-ARCH-048) and tied to the 1.5 MiB sizing note. Tags `FEAT_EXTMEM`, `FEAT_RSA_SIGN`, reserved `FEAT_EARLY_DATA` added. RFC 2119 keywords in descriptive table rows attributed or lowercased (CR-15). Cell metadata RAM 56 KiB adopted. Closed OI-DS-18; ARCH halves of OI-DS-16, OI-DS-19 and OI-DS-21 closed. |

---


## 15. Requirements (document governance)

The data sheet is informative; these requirements govern how it is maintained.

- **EN-DS-001** [MUST] Every quantitative value, feature statement and limit in this data sheet MUST cite its source by module file and section or requirement ID, or be explicitly marked with a status mark of the header (`[S]`, `[R]`, `[D]`, `[T]`, `[E]`, `[RES]`, `[RM]`) or TBD. *Ref:* PROJECT.md Document conventions. *Verify:* Document review checklist; script check that every cited `EN-` and `OI-` ID exists in the spec directory.
- **EN-DS-002** [MUST] Pinout, electrical, timing, power and package values MUST come from Hardware Engineer-owned files (10, 11, 12, 13); where those files lack them the data sheet MUST show a TBD placeholder naming the missing source and MUST NOT state an invented number. *Ref:* EN-DS-001. *Verify:* Review that every number in Section 13 traces to a PHY, HIF or MEM section. (v0.4: the four inputs are present; the 1.2 V MDIO option remains TBD.)
- **EN-DS-003** [MUST] Capacity MUST be expressed with the names `N_SOCKETS`, `N_TLS_SESSIONS`, `N_INT_CONN` and `PKT_MEM_SIZE`; numeric defaults MUST appear only in Section 0, Section 2.1 and Section 7 and be labelled as defaults. *Ref:* PROJECT.md Document conventions. *Verify:* Text search for hard-coded counts outside those sections.
- **EN-DS-004** [MUST] Optional features MUST be identified by the `FEAT_` tags of the canonical list in ARCH Section 2; the data sheet MUST NOT introduce tags or aliases, and sibling tags missing from ARCH MUST be listed as open items. *Ref:* ARCH Section 2. *Verify:* Compare the Section 2 table with ARCH Section 2.
- **EN-DS-005** [SHOULD] Values derived from another module (for example memory sizing from ARCH 7.6) SHOULD be regenerated, and the source-version row in the file header updated, whenever the source module's version changes. *Ref:* EN-DS-001. *Verify:* Review at each Project Lead consistency pass.
- **EN-DS-006** [MUST] Values that are Architect defaults, adopted targets or Hardware Engineer estimates MUST be marked `[D]`, `[T]` or `[E]`, and values with no source yet MUST be marked TBD; neither MAY be stated as a final number until the owner or Scott confirms them. *Ref:* ARCH Section 12. *Verify:* Section 0 review. (v0.4: the `[P]` provisional mark remains retired because PDL-1 and PDL-2 are decided; the ID is kept.)
- **EN-DS-007** [MUST] The data sheet MUST NOT override a module specification; when the data sheet and a module specification differ, the module specification governs and the difference MUST be logged as an open issue in this file. *Ref:* PROJECT.md Rules. *Verify:* Open-issue list review.
- **EN-DS-008** [MUST] A function that v1 does not have (TLS 1.2, 0-RTT early data, an integrated Ethernet PHY, IEEE 1588 / PTP, Wi-Fi RTL or firmware) MUST be stated only as absent or as roadmap, never as "supported but disabled", and a deleted tag (`FEAT_TLS12`) MUST appear only as deleted. *Ref:* PDL-5, PDL-10, PDL-11, PDL-4; EN-ARCH-043, EN-ARCH-044, EN-ARCH-045; SEC OI-SEC-35. *Verify:* Text search of this file for those terms.
- **EN-DS-009** [MUST] Each hardware input whose owner file predates the ARCH version cited in the source-version row MUST be listed in Section 13.8 with an open issue, and the module file governs until its owner updates it. *Ref:* EN-DS-007. *Verify:* Compare file modification times and header version rows with ARCH.

---


## 16. Open issues

| ID | Status | Issue | Default / proposed handling | Needs |
|---|---|---|---|---|
| OI-DS-01 | RESOLVED (v0.3) | Hardware Engineer inputs. All four are present: 13-platform Section 17, 12-host-interface Section 16, 10-phy Section 15 and 11-mac Section 18 (pins, supplies, timing, power, package). Residual stale items are OI-DS-20 and OI-DS-21. | Section 13 carries them. Kept for ID stability. | none |
| OI-DS-02 | RESOLVED (v0.3) | TLS and SEC session counts. TLS 30 v0.3.3 and SEC 31 v0.3.3 express limits as functions of `N_TLS_SESSIONS` (EN-TLS-222, EN-SEC-032); Section 6 is regenerated from them. VER performance text may still use old counts (checked only for the Section 8 rows). | DS Sections 6 and 7 use `N_TLS_SESSIONS` and `N_SOCKETS`. | none |
| OI-DS-03 | RESOLVED | TLS algorithm strength. Closed by EN-ARCH-024 (ARCH 0.9): AES-256-GCM and ECDSA P-384 (verify and sign) are MUST. Residual nits move to SEC or TLS. | DS Section 6 follows EN-ARCH-024 and TLS/SEC 0.3.3. Kept for ID stability. | Security Engineer |
| OI-DS-04 | RESOLVED | Sibling tags missing from ARCH. Closed in ARCH 0.9 (OI-ARCH-25). | DS Section 2 mirrors ARCH 2. Kept for ID stability. | none |
| OI-DS-05 | RESOLVED | Maximum frame size. Closed by EN-ARCH-025 (1518/1522 B; 9018/9022 B with `FEAT_JUMBO`). | DS Sections 5.1 and 8 follow EN-ARCH-025. Kept for ID stability. | Hardware Engineer |
| OI-DS-06 | OPEN | No product naming, part-number or ordering-code scheme exists. | Descriptor in Section 2.1 only. Needs a naming decision. | Project Lead, Scott |
| OI-DS-07 | OPEN | Performance rows marked `[T]` (formerly `[V]`) are VER targets (OI-VER-11, VER 50 Section 10.3), not ARCH requirements; QSPI host throughput is bus-bound (50 MHz x 4 lanes is 200 Mb/s raw). | Shown as targets. ARCH or Scott adopts or rejects them. | Systems Architect, Scott |
| OI-DS-08 | RESOLVED | Internal connection count. Closed by EN-ARCH-022: `N_INT_CONN` is derived per device. | DS uses `N_INT_CONN`. Kept for ID stability. | none |
| OI-DS-09 | RESOLVED | DHCPv6 normative strength. Closed by EN-ARCH-026 (SHOULD, `FEAT_DHCP6` on in v1). | DS Sections 2 and 5.2 follow EN-ARCH-026. Kept for ID stability. | none |
| OI-DS-10 | OPEN | No source for absolute maximum ratings, ESD, reliability, regulatory or certification claims. Operating temperature and theta-JA exist only as MEM estimates. | TBD in Sections 13.3 and 13.7. | Hardware Engineer, Project Lead |
| OI-DS-11 | RESOLVED | v1 scope: both PCIe and SPI/QSPI stay (2026-12-04). Note: "raw Ethernet out" of the 19:14 PT decision was reversed by PDL-3 (L2 packet path in v1). | DS Sections 4 and 4.2 follow PDL-2 and PDL-3. Kept for ID stability. | none |
| OI-DS-12 | RESOLVED | Test mode scope (EN-ARCH-014, EN-ARCH-020, EN-ARCH-021). | DS Section 11.4 follows ARCH. Kept for ID stability. | none |
| OI-DS-13 | OPEN | Source drift. This draft follows ARCH/IFC 0.13, TLS/SEC 0.3.3, REG 0.6, L3/TCP 0.7.2 and VER 0.10.1; sources keep moving and several hardware files predate ARCH 0.12. | Regenerate derived rows when a source changes (EN-DS-005, EN-DS-009). | Systems Architect |
| OI-DS-14 | OPEN | Items that follow open ARCH issues and may change a DS number or wording: OI-ARCH-39 (RTL/firmware/tool license; the specification license is CC BY-SA 4.0, PDL-16), OI-ARCH-40 (which 10G attach is mandatory, USXGMII or XFI/SFI, and the strap default), OI-ARCH-41 (which MDIO voltages remain and whether the 1.2 V option is its own bank). | DS shows the PDL and ARCH wording and marks the license TBD. Update Sections 0, 5.1 and 13 when ARCH resolves them. | Systems Architect, Hardware Engineer, Scott |
| OI-DS-15 | OPEN | `FEAT_SHARED_MAC` sync. ARCH 0.12.1 and SEC 0.3.3 settle the steering-miss action (DROP) and the controls EN-SEC-238 to EN-SEC-244; MAC 11 still shows `MISS_ACT` default TO_HOST and SHARED as an ordinary mode; REG 40 v0.5 has no `CAP_FEAT` bit 25 and no sticky `ADMIN_LOCK` bit (proposed `SHARED_MAC_OFF`); MGT, L3 20 (Section 17) and PKT 44 are not yet aligned. | DS states DROP (EN-SEC-240). Owners align their files. | Hardware Engineer, Host SW Interface Engineer, Protocol Stack Engineer |
| OI-DS-16 | OPEN (ARCH half closed in v0.4) | Tags outside the ARCH list or deleted. | ARCH 0.13 registers `FEAT_EXTMEM` (bit 26, default off), `FEAT_RSA_SIGN` (bit 27, default off) and reserved `FEAT_EARLY_DATA` (bit 28, never built in v1, EN-TLS-070). Residual: MEM `PLT_BUILD_CFG` still lists `FEAT_TLS12` at bit 3 and `FEAT_EXTMEM` at bit 9, which is `FEAT_FEC` in CAP_FEAT (CR-24). Owners adopt the ARCH numbering. | Hardware Engineer, Host SW Interface Engineer |
| OI-DS-17 | OPEN | REG 40 v0.6 `CAP_FEAT` may still lag ARCH 2, which assigns bits 23-28 (`FEAT_EXT_PSK`, reserved `FEAT_PTP`, `FEAT_SHARED_MAC`, `FEAT_EXTMEM`, `FEAT_RSA_SIGN`, reserved `FEAT_EARLY_DATA`). | DS Section 2 follows ARCH. REG adds bits 23-28. | Host SW Interface Engineer |
| OI-DS-18 | RESOLVED (ARCH 0.13, PDL-14, 2026-12-04 20:15 PT) | `FEAT_PQ_SIG` strength. | ARCH EN-ARCH-024 now makes ML-DSA-65 verification MUST; hybrid P-384 + ML-DSA-65 is required at every boot stage; LMS is not in v1; the tag is always on in v1 and keeps CAP_FEAT bit 22. Aligns with SEC EN-SEC-168 and EN-SEC-203. Residual: boot-time budget remains provisional (OI-SEC-33). | none |
| OI-DS-19 | OPEN (ARCH half closed in v0.4) | Memory sizing differences. | ARCH 7.6 now adopts the MEM 56 KiB CMR figure (7 B per cell at 2 MiB; `CIW`+36+7 ECC), still outside `PKT_MEM_SIZE` (CR-27). Residual: MEM pool rows PKT_RX and PKT_TX are still "proposed"; MEM header aligned only with ARCH 0.9. | Hardware Engineer |
| OI-DS-20 | OPEN | Hardware files predate ARCH 0.12 (19:47 PT versus 20:00 PT): PHY 10 (OI-PHY-01, OI-PHY-06, OI-PHY-08 and the 1.2 V level-shifter statement), MAC 11 (IF-03, IF-25 owner, timestamps OI-MAC-05, shared-MAC wording), HIF 12 (IF-25 provider and request wording), MEM 13 (feature bits, 1.2 V MDIO bank). See Section 13.8. | DS follows ARCH 0.13 and flags each stale item. Owners update their files. | Hardware Engineer |
| OI-DS-21 | OPEN (ARCH half closed in v0.4) | External DRAM. | ARCH 0.13 registers `FEAT_EXTMEM` (bit 26, default off, OI-ARCH-44). Configurations that fit the chosen on-chip SRAM, including 1024/256 at 31.25 MiB in a 32 MiB array, do not require DRAM. Residual: no DRAM pins, supplies or package option exist in MEM 13 Section 17. | Hardware Engineer |
