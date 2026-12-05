# 00 - System Architecture (ARCH)

| Module | ARCH | Version | 0.13.1 | Status | Draft | Owner | Systems Architect | Depends on | IFC |

Companion: spec/01-interfaces.md (IFC). The Systems Architect also owns the living data sheet DS
(spec/60-datasheet.md), which summarizes features, the block diagram, interfaces, capacity, performance and
the register map; pinout, electrical, timing, power and package come from the Hardware Engineer. DS is not
normative over ARCH or IFC. Reports to Project Lead. Last updated 2026-12-04 20:28 PT (America/Los_Angeles).

Sibling state at this revision: PHY (10) v0.4, MAC (11) v0.5, HIF (12) v0.4, MEM (13) v0.4, L3 (20) v0.7.2, TCP (21) v0.7.2,
TLS (30) v0.3.3, SEC (31) v0.3.3, REG (40) v0.6, API (41) v0.2, MGT (42) v0.2, SCE (43) v0.3, PKT (44) v0.1, VER (50) v0.10.1,
DS (60) v0.4. No `spec/15-wifi-link.md` in v1 (ARCH Section 13 is the LAI hook; OI-ARCH-32).

v0.13 (2026-12-04): Project Lead rulings 20:15 PT applied. CR-01: ML-DSA-65 firmware-signature verification is MUST;
hybrid ECDSA P-384 + ML-DSA-65 at every boot stage (PDL-14); LMS not in v1; `FEAT_PQ_SIG` is always on in v1 and keeps
CAP_FEAT bit 22 (EN-ARCH-024). Product constraints record wipe-on-transfer (PDL-13, EN-ARCH-046) and the whole-chip
FIPS 140-3 boundary (PDL-15, EN-ARCH-047). CR-23: 144-ball SPI-only package is a MAY option of the same die (EN-ARCH-048),
tied to the 1.5 MiB SPI-only sizing note. Tags `FEAT_EXTMEM` (bit 26), `FEAT_RSA_SIGN` (bit 27) and reserved `FEAT_EARLY_DATA`
(bit 28) registered. Feature-gated requirements use `- **EN-X-NNN** [LEVEL] [FEAT_X] text` with no backticks on the tag
(CR-48; EN-ARCH-001). Versions 0.x or 0.x.y are allowed (CR-49). Section 13 is the LAI hook; no Wi-Fi placeholder file
(CR-50). Cell metadata RAM adopted at 56 KiB (MEM 13). New requirements EN-ARCH-046 to EN-ARCH-048. No ID reused.

v0.12.2 (2026-12-04 20:12 PT): SHARED-mode host forwarding of IP fragments uses physical copies of the original fragments,
not the reassembled datagram, on IF-30 `to_host`; orphan or failed host forwarding is dropped with 0x1017/0x1018; 0x1019
`L2_MISROUTE` assigned. No new ARCH IDs.

v0.12.1 (2026-12-04 20:07 PT): OI-ARCH-17 closed (TFO is XPT-only; 0-RTT is not in v1). OI-ARCH-43 closed: SEC published
EN-SEC-238..244; in SHARED mode a steering miss is DROP (EN-SEC-240). TLS drop code 0x1203 reserved for rejected early data
and stays 0 in v1.

v0.12 (2026-12-04): Scott decisions then cited as PDL-10 to PDL-13 (Section 1.1; three later PDL rows shifted the license
to PDL-16). The v1 Ethernet PHY is an external chip (PDL-10): the
on-die PHY block is the xMII adapter and MDIO master only (EN-ARCH-044). IEEE 1588 / PTP is out of v1; timestamp hooks are
kept (PDL-11, EN-ARCH-045, `FEAT_PTP` reserved). MDIO has a 1.2 V IO option (PDL-12). The specification is licensed CC BY-SA
4.0; the license for RTL, firmware and tools is still open (now PDL-16, OI-ARCH-39). New requirements EN-ARCH-044, EN-ARCH-045.
Project Lead rulings 2026-12-04 19:59 PT: OI-ARCH-29 and OI-ARCH-32 resolved; SHARED_MAC kept as optional `FEAT_SHARED_MAC` (CAP_FEAT bit 25, default off).

v0.11 (2026-12-04): the packet-switch block is renamed PSW (was PKT in v0.10), because PKT is the module ID of the Host SW
Interface Engineer's packet driver contract (44); content unchanged. READY sub-states adopted from REG (Section 8.3); CAP_FEAT
bit numbers recorded in the tag table; `FEAT_EXT_PSK` added; SCE and MGT timer budgets confirmed; drop-reason codes are the IFC
`DropCode` enum (EN-ARCH-018). No ID reused.

v0.10 (2026-12-04): Scott decisions PDL-3 to PDL-8 (Section 1.1). Link Abstraction Interface and link modules (Section 3.4,
IF-29); L2 packet path with new block PSW (Sections 5.5, 5.6; IF-25 activated, IF-29 to IF-32 new, IF-03 retired);
PKT_RX/PKT_TX pools and re-sizing (Section 7.6, default stays 2 MiB); TLS 1.3 only (`FEAT_TLS12` deleted) and hybrid
X25519MLKEM768 MUST (EN-ARCH-024); IF-28 `sec_ctl` from SEC; Wi-Fi roadmap (Section 13). New requirements EN-ARCH-027 to
EN-ARCH-043.

v0.9 (2026-12-04): scope decision by Scott applied (defaults `N_SOCKETS` = 8, `N_TLS_SESSIONS` = 4; PCIe and SPI/QSPI both
stay in v1; raw Ethernet out); packet memory re-sized (Section 7.6, default 2 MiB); derived `N_INT_CONN` and `TMR_CAP`
(Section 7.5); mandatory algorithm baseline, frame size and DHCPv6 rulings (EN-ARCH-024..026); new feature tags
`FEAT_FEC`, `FEAT_PFC`, `FEAT_DHCP6`, `FEAT_SNTP`, `FEAT_CHACHA`, `FEAT_CUBIC`; UDP naming fixed in Section 5.4.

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
9. The link abstraction (Section 3.4), the L2 packet path (Sections 5.5-5.6) and the Wi-Fi roadmap (Section 13).

The living data sheet DS (60) is an ARCH companion output, not a source of requirements.

### 1.1 Product-level constraints (Scott decisions)

Scott's product decisions are recorded in the canonical **Product decisions log** in PROJECT.md. This file cites its rows
as PDL-1 to PDL-16 in table order: PDL-1 default capacity 8/4; PDL-2 both PCIe and SPI/QSPI; PDL-3 L2 packet interface
concurrent with sockets; PDL-4 pluggable Link Abstraction Interface, Ethernet first, Wi-Fi next; PDL-5 TLS 1.3 only, hybrid
X25519MLKEM768 MUST; PDL-6 open, signed, unencrypted firmware and owner-controlled boot root of trust; PDL-7 EU CRA plus
FIPS-ready crypto, certification later; PDL-8 fully open source; PDL-9 data sheet deliverable; PDL-10 external Ethernet PHY
chip, no integrated PHY; PDL-11 no IEEE 1588 PTP in v1, timestamp hooks kept; PDL-12 1.2 V MDIO IO option; PDL-13 field
ownership transfer is allowed and always wipes all device secrets (no KEEP_DATA); PDL-14 firmware signing is hybrid ECDSA
P-384 + ML-DSA-65 at every boot stage in v1 (MUST; LMS not in v1); PDL-15 the future FIPS 140-3 boundary is the whole chip
(level target provisional, Security proposes Level 2); PDL-16 specification license CC BY-SA 4.0, with the license for
future RTL, firmware and tools still to be chosen. All are dated 2026-12-04.

- **EN-ARCH-039** [MUST] Open source (PDL-8, PDL-16): every specification, RTL, firmware, ROM source, host driver and library, tool
  (including image signing and verification tools and the image format) and test of the project MUST be publishable under an
  open-source license. Device security MUST NOT depend on the secrecy of any design artifact; it depends only on keys held in
  KEY and on the owner's signing keys. The specification itself is licensed under CC BY-SA 4.0 (PDL-16). The license for RTL,
  firmware, ROM source, host software, tools and tests is not yet chosen and MUST be an open-source license when it is
  (OI-ARCH-39). This requirement does not name that future license. *Ref:* PDL-8, PDL-16; SEC 31 Section 8.3. *Verify:* I (release review).
- **EN-ARCH-040** [MUST] Firmware images MUST be signed and MUST NOT be encrypted (PDL-6): every executable image is readable
  in plain form, its integrity and origin are proven by signature verification in BOOT, and no device key exists whose purpose
  is firmware decryption. Signing is the hybrid algorithm of EN-ARCH-024 / PDL-14. *Ref:* PDL-6, PDL-14; SEC 31 Section 8.3. *Verify:* I + T (image inspection; boot of a tampered image fails).
- **EN-ARCH-041** [MUST] The boot root of trust MUST be owner-controlled (PDL-6): the key that authorizes main firmware
  belongs to the current device owner, and it MUST change only through the authenticated ownership-transfer procedure defined
  by SEC (31) Section 8.5. ARCH does not define that procedure. A successful transfer always wipes device secrets (EN-ARCH-046). *Ref:* PDL-6, PDL-13; SEC 31 Section 8.5. *Verify:* T (per SEC 31).
- **EN-ARCH-042** [MUST] Compliance target (PDL-7): the design MUST meet the EU Cyber Resilience Act essential requirements
  and use FIPS-ready cryptography (approved algorithms and an approved-only mode, self-tests, a defined module boundary), as
  specified in SEC (31) Section 17. The future FIPS 140-3 cryptographic boundary is the whole chip (EN-ARCH-047). Formal certification is later and is not a v1 deliverable. *Ref:* PDL-7, PDL-15; SEC 31 Section 17; TLS EN-TLS-215. *Verify:* I (SEC 31 Section 17 checklist).
- **EN-ARCH-043** [MUST] TLS 1.3 only (PDL-5): the device MUST NOT negotiate TLS 1.2 or earlier, in either role. `FEAT_TLS12`
  is deleted from the canonical tag list and MUST NOT be used. *Ref:* PDL-5; TLS 30. *Verify:* T (a TLS 1.2-only peer fails with `protocol_version`).
- **EN-ARCH-046** [MUST] Field ownership transfer is allowed and MUST always wipe all device secrets. There is no KEEP_DATA option. *Ref:* PDL-13; SEC EN-SEC-163, EN-SEC-164, EN-SEC-174. *Verify:* T (per SEC 31: a successful claim leaves no previous-owner secret).
- **EN-ARCH-047** [MUST] The future FIPS 140-3 cryptographic boundary is the whole chip (single-chip embodiment). The FIPS level target is provisional (Security proposes Level 2). Formal certification remains later (PDL-7, EN-ARCH-042). *Ref:* PDL-15; SEC 31 Section 17. *Verify:* I (SEC 31 boundary description matches the whole chip).
- External PHY and PTP hooks are EN-ARCH-044 and EN-ARCH-045 (Sections 3.2-3.4 and 3.5). The 144-ball SPI-only package option is EN-ARCH-048 (Section 3.3).


Status vocabulary used in Section 12: **RESOLVED** (ruled by Project Lead, decided by Scott and recorded in the PROJECT.md Product decisions log (cited as PDL-n, Section 1.1), or closed with the named owner, with date; no item is provisional), **Architect default** (decision delegated to the Systems Architect by the Project Lead on 2026-12-04; owners may object through their own Open issues), **OPEN** (needs another owner).

ARCH does **not** define block internals, register addresses, wire formats on the host bus, or protocol
behavior. Those belong to the module owners listed in Section 3. Interface contracts between blocks are in IFC (01).

---

## 2. Product baseline and feature tags

Working assumptions from Project Lead (2026-12-04). Any disagreement is recorded as an open issue.

| Item | Baseline | Option (feature tag) |
|---|---|---|
| Ethernet attach | External PHY chip on RGMII or SGMII (and 1000BASE-X), 10/100/1000 Mb/s (1 Gb/s nominal) full duplex, no integrated PHY (PDL-10, EN-ARCH-044) | 10 Gb/s (`FEAT_10G`) via USXGMII or XFI/SFI (10GBASE-R) to an external PHY or SFP+ (OI-ARCH-40); Energy-Efficient Ethernet (`FEAT_EEE`) and BASE-R FEC (`FEAT_FEC`) when the attach and the external PHY support them |
| Host attach | PCIe (`FEAT_PCIE`) **and** SPI/QSPI (`FEAT_QSPI`) on one die, strap-selected, one active per boot; identical queue/command model above the transport (EN-ARCH-015; OI-ARCH-03 resolved). Both transports stay in v1 (PDL-2) | A 144-ball SPI-only package option of the same die (PCIe pins unbonded, SPI/QSPI fixed by strap) is MAY (EN-ARCH-048); 1.5 MiB packet memory remains only a MAY for that package (Section 7.6) |
| Network layer | IPv4 + IPv6 dual stack, ARP, NDP, ICMPv4/v6, DHCPv4, SLAAC, DNS stub resolver | DHCPv6 client (`FEAT_DHCP6`, SHOULD at product level, on in v1; EN-ARCH-026) |
| Transport | TCP and UDP, NewReno congestion control by default | TCP Fast Open (`FEAT_TFO`); CUBIC (`FEAT_CUBIC`) |
| Security | TLS 1.3 client and server, TLS 1.3 only (PDL-5, EN-ARCH-043); hybrid X25519MLKEM768 key exchange MUST (EN-ARCH-024); hybrid P-384 + ML-DSA-65 firmware signatures MUST at every boot stage (`FEAT_PQ_SIG`, always on in v1; PDL-14) | RSA signing (`FEAT_RSA_SIGN`, MAY, off) |
| Host data paths | L4 socket interface, and an L2 packet interface (raw Ethernet frames, e.g. Linux netdev) running alongside it (PDL-3, Section 5.5) | Packet path over SPI/QSPI (`FEAT_PKT_SPI`); TSO/GSO (`FEAT_TSO`), RSS (`FEAT_RSS`), LRO (`FEAT_LRO`) |
| Link | Link Abstraction Interface (IF-29) with one Ethernet link module (MAC + on-die xMII/MDIO + external PHY), `N_LINKS` = 1 (PDL-4, PDL-10, Section 3.4) | Wi-Fi link module (`FEAT_WIFI`, reserved; Section 13) |
| Time | Host-set time through MGT (OI-ARCH-15); time floor never below firmware build time (SEC EN-SEC-150..159). IEEE 1588 / PTP and 802.1AS are out of v1; 64-bit RX/TX timestamp hooks are kept (PDL-11, EN-ARCH-045) | SNTP (`FEAT_SNTP`), NTS (`FEAT_NTS`), Roughtime (`FEAT_ROUGHTIME`); PTP (`FEAT_PTP`, reserved) |
| Sockets | `N_SOCKETS` = 8 concurrent host-visible sockets (any mix of TCP/UDP/listen); build-time parameter (PDL-1) | Scalable, 4 to 1024 (memory per Section 7.6) |
| TLS sessions | `N_TLS_SESSIONS` = 4 concurrent TLS sessions; build-time parameter (PDL-1; OI-ARCH-04 resolved) | 0 to `N_SOCKETS`; 0 disables TLS (TLS EN-TLS-222) |

The **canonical feature-tag list** is the table below. The Systems Architect owns it; new tags are requested here
(charter: Document conventions). Module files and VER use these names and do not invent unprefixed aliases
(`TLS12`, `10G`, `EEE`, `JUMBO`, and so on) or other prefixes (EN-ARCH-001).

| Tag | Meaning | v1 default | Notes | CAP_FEAT bit |
|---|---|---|---|---|
| `FEAT_10G` | 10 Gb/s Ethernet attach: USXGMII and/or XFI/SFI (10GBASE-R) to an external PHY or SFP+ | off (1 Gb/s baseline) | Memory and AEAD-lane consequences in Sections 7.5-7.6 and OI-ARCH-07; attach choice OI-ARCH-40 | 0 |
| `FEAT_PCIE` | PCIe host-attach logic is present | on | Both `FEAT_PCIE` and `FEAT_QSPI` are on in the one-die design; a boot strap selects which is active (EN-ARCH-015). The 144-ball SPI-only package leaves the PCIe pins unbonded and fixes the strap to SPI/QSPI (EN-ARCH-048); the die still implements the logic | 1 |
| `FEAT_QSPI` | SPI/QSPI host-attach logic is present | on | Covers SPI and QSPI modes of the same target | 2 |
| `FEAT_TLS12` | [DELETED] TLS 1.2 in addition to TLS 1.3 | - | Deleted in v0.10: TLS 1.3 only (PDL-5, EN-ARCH-043). The name is retired and MUST NOT be reused | 3 |
| `FEAT_TFO` | TCP Fast Open | off | TCP data with SYN for TCP sockets (XPT, EN-TCP-411); not used by TLS, since 0-RTT is not in v1 (EN-TLS-070; OI-ARCH-17) | 4 |
| `FEAT_JUMBO` | Jumbo frames, MTU 9000 (frame 9018 B untagged, 9022 B with one VLAN tag) | off | Frame-size rule: EN-ARCH-025. Section 7.6 sizing assumes this tag is off (OI-ARCH-12) | 5 |
| `FEAT_EEE` | Energy-Efficient Ethernet: on-die LPI signalling on the xMII (SGMII / USXGMII); medium EEE only if the external PHY advertises it | off | IEEE 802.3az; reported in LAI `link_caps` only when both the adapter and the PHY support it (EN-ARCH-044) | 6 |
| `FEAT_L2PT` | L2 packet path to the host OS: PSW block, IF-25, IF-30, IF-31 (Section 5.5) | on (required in every build with `FEAT_PCIE`) | Activated in v0.10 (PDL-3; OI-ARCH-09 overturned); was reserved. REG `CAP_FEAT` bit 7 | 7 |
| `FEAT_ZCOPY` | Host zero-copy send/receive, PCIe only | reserved, not in v1 | OI-ARCH-08 | 8 |
| `FEAT_FEC` | Clause 74 BASE-R FEC on a 10G attach (in the on-die 10G PCS for XFI/SFI, or in the external PHY for USXGMII) | off | Needs `FEAT_10G` and PHY capability, discovered over MDIO | 9 |
| `FEAT_PFC` | IEEE 802.1Qbb priority flow control in MAC | off | 802.3x pause stays a baseline MAC function. VER's unprefixed `PFC` is retired (OI-ARCH-25) | 10 |
| `FEAT_DHCP6` | DHCPv6 client (RFC 8415) in NET | on | EN-ARCH-026; REG `CAP0.DHCPV6` mirrors this tag (OI-ARCH-27) | 11 |
| `FEAT_SNTP` | On-device SNTP client | off | OI-ARCH-15; uses the spare internal connection (EN-ARCH-022); REG `CAP0.SNTP` mirrors it | 12 |
| `FEAT_CHACHA` | ChaCha20-Poly1305 in CRY and the suite TLS_CHACHA20_POLY1305_SHA256 | on | SHOULD level (EN-ARCH-024); not required at `FEAT_10G` line rate (OI-ARCH-07) | 13 |
| `FEAT_CUBIC` | CUBIC congestion control in XPT, in addition to the mandatory NewReno default | off | Project Lead ruling relayed with TCP OI-TCP-17/19; XPT `cc_algo` `CC_CUBIC` needs this tag | 14 |
| `FEAT_PKT_SPI` | L2 packet path also over SPI/QSPI | off | MAY (Project Lead ruling (d)); needs `FEAT_L2PT` | 15 |
| `FEAT_TSO` | TCP segmentation offload (IPv4/IPv6) and UDP segmentation on the packet path | on | EN-ARCH-031 | 16 |
| `FEAT_RSS` | Receive-side scaling across packet RX rings | on | EN-ARCH-031 | 17 |
| `FEAT_LRO` | Large receive offload (in-order TCP coalescing into host buffers) | off | EN-ARCH-031; disabled at run time by default even when built | 18 |
| `FEAT_WIFI` | Wi-Fi (IEEE 802.11) link module behind the LAI | reserved, not in v1 | Section 13; IF-32 and link-type code 1 reserved | 19 |
| `FEAT_NTS` | On-device NTS client (RFC 8915) | off | SEC EN-SEC-156; time source code 3 | 20 |
| `FEAT_ROUGHTIME` | On-device Roughtime client | off | SEC EN-SEC-157; time source code 4 | 21 |
| `FEAT_PQ_SIG` | Post-quantum hybrid firmware signatures: ECDSA P-384 plus ML-DSA-65 (FIPS 204) at every boot stage | always on in v1 | MUST (PDL-14, EN-ARCH-024). The tag stays in the list and keeps CAP_FEAT bit 22; it is not retired. LMS is not in v1. SEC EN-SEC-168, EN-SEC-169, EN-SEC-203 | 22 |
| `FEAT_EXT_PSK` | External (host-provisioned) TLS 1.3 PSKs, RFC 8446 Section 2.2 / RFC 9258 | on | TLS 30 (OPTIONAL feature); REG `CAP0.PSK` mirrors it (OI-ARCH-37) | 23 |
| `FEAT_PTP` | IEEE 1588 / 802.1AS (PTP) time synchronization | reserved, not in v1 | PDL-11, EN-ARCH-045; timestamp hooks are present without the tag | 24 |
| `FEAT_SHARED_MAC` | SHARED steering mode: both paths use `MAC_dev`, with flow-table steering (Section 5.6) | off | Project Lead, 2026-12-04 19:59 PT (OI-SEC-37). Admin-enabled and lockable; SEPARATE (two MAC addresses) is the default. Needed for single-MAC links (Wi-Fi station mode, switch ports with port security) | 25 |
| `FEAT_EXTMEM` | External DRAM attached to the packet-memory controller, for builds whose Section 7.6 formula exceeds the chosen on-chip SRAM | off | MAY. Default and all 1G configurations that fit in on-chip SRAM (up to the 32 MiB class) do not require it. Pins, controller and SKUs are OI-ARCH-44 (answers MEM OI-MEM-03) | 26 |
| `FEAT_RSA_SIGN` | RSA-2048/3072 signing of device credentials (RSA verify is baseline) | off | MAY (EN-ARCH-024; TLS 30). Device-generated credentials remain ECDSA | 27 |
| `FEAT_EARLY_DATA` | TLS 1.3 0-RTT early data | reserved, not in v1 | Never built in v1 (EN-TLS-070). The name is reserved so it is not reused; CAP_FEAT bit 28 reads 0 | 28 |

CAP_FEAT bit numbers (REG 40) are permanent: a new tag takes the next free bit, and a deleted tag's bit reads 0 and is never
reused (OI-ARCH-37). The next free bit is 29.

Retired unprefixed names (`10G`, `PCIE`, `QSPI`, `TLS12`, `TFO`, `JUMBO`, `L2PT`, `ZCOPY`, `PFC`, `DHCP6`, `EEE`,
`FEC`, `CUBIC`), the capacity names `N_SOCK` / `N_TLS` and the name `TCP.INTERNAL_MAX` are not used in new text (EN-ARCH-001).
Capacity parameters are `N_SOCKETS` (default 8) and `N_TLS_SESSIONS` (default 4).

- **EN-ARCH-001** [MUST] Every optional feature MUST be identified by a tag from the canonical list in this section,
  using the `FEAT_` prefix exactly. A build configuration is the set of enabled feature tags plus the numeric
  build-time parameters (`N_SOCKETS`, `N_TLS_SESSIONS`, `PKT_MEM_SIZE`, `CELL_SIZE`, `N_HQ`, `N_LINKS`, `N_PKT_TXQ`, `N_PKT_RXQ`, plus the derived `N_INT_CONN` and `TMR_CAP`; Section 7.5).
  Module files MUST mark requirements that apply only under a tag in the form `- **EN-X-NNN** [MUST] [FEAT_X] text` (or another RFC 2119 level), with no backticks on the tag, and MUST NOT introduce unprefixed
  or alternate tag names or reuse retired unprefixed aliases (`10G`, `PCIE`, `QSPI`, `TLS12`, `TFO`, `JUMBO`, `L2PT`, `ZCOPY`, `PFC`, `DHCP6`, `EEE`, `FEC`, `CUBIC`), `N_SOCK`, `N_TLS` or `TCP.INTERNAL_MAX`. *Ref:* charter Document conventions (CR-48).

- **EN-ARCH-024** [MUST] The mandatory algorithm baseline is: TLS 1.3 cipher suites TLS_AES_128_GCM_SHA256 and
  TLS_AES_256_GCM_SHA384; key exchange X25519MLKEM768 (hybrid, codepoint 0x11EC, both roles; PDL-5), X25519 and secp256r1; signature verification ecdsa_secp256r1_sha256,
  ecdsa_secp384r1_sha384, rsa_pss_rsae_sha256 and (certificates) rsa_pkcs1_sha256; ECDSA signing on P-256 and P-384; and
  CRY PKA support for ECDH and ECDSA on P-256 and P-384 and for ML-KEM-768 key generation, encapsulation and decapsulation
  (FIPS 203). Firmware signing is hybrid ECDSA P-384 + ML-DSA-65 (FIPS 204) at every boot stage (PDL-14): ML-DSA-65 verification is MUST. `FEAT_PQ_SIG` is always on in v1 and keeps CAP_FEAT bit 22. LMS is not in v1. TLS_CHACHA20_POLY1305_SHA256 (`FEAT_CHACHA`) and the secp384r1
  key-exchange group are SHOULD; RSA signing is MAY (`FEAT_RSA_SIGN`). *Ref:* PDL-5, PDL-14; TLS EN-TLS-011, EN-TLS-020, EN-TLS-021, EN-TLS-210; SEC EN-SEC-012, EN-SEC-133, EN-SEC-168, EN-SEC-203; OI-ARCH-05. *Verify:* T: negotiate each mandatory suite, group and signature with a reference peer (VER); boot and stage-to-stage verification of a hybrid-signed image, and rejection of an image that fails either half.

- **EN-ARCH-025** [MUST] Maximum frame size, FCS included: without `FEAT_JUMBO` MAC MUST accept frames up to 1518 B untagged and
  1522 B with one VLAN tag; with `FEAT_JUMBO` (MTU 9000) up to 9018 B untagged and 9022 B with one VLAN tag. MAC MUST drop
  and count longer frames at the MAC RX drop point and MUST NOT transmit them. The PHY datapath and FIFOs MAY be dimensioned
  for 9600 B (EN-PHY-260, EN-PHY-063) as design margin; that is a capability bound, not a supported frame size, and no other
  block may rely on frames longer than 9022 B. *Ref:* OI-ARCH-12; IEEE 802.3 Clause 4 and 3.2.7. *Verify:* T: send frames of 9022, 9023 and 9600 B with `FEAT_JUMBO` and 1522, 1523 B without; the first is accepted and the rest are dropped and counted.
- **EN-ARCH-026** [MUST] The DHCPv6 client is SHOULD at product level: the default build includes it (`FEAT_DHCP6` on) and a
  build MAY omit it. When `FEAT_DHCP6` is on, the DHCPv6 requirements of L3 (EN-L3-420 and following) MUST apply in full and
  REG `CAP0.DHCPV6` MUST read 1. When it is off, NET MUST NOT send DHCPv6 messages, `CAP0.DHCPV6` MUST read 0, and SLAAC
  remains the IPv6 address method. Module files MUST mark DHCPv6 requirements as `- **EN-X-NNN** [LEVEL] [FEAT_DHCP6] text`. *Ref:* RFC 8415; OI-ARCH-27. *Verify:* T: build with the tag on and off; check wire behavior and the capability bit.


---

## 3. Block decomposition

### 3.1 Block diagram

```mermaid
flowchart TB
  subgraph HOST["Host (PC or embedded MCU)"]
    APP[Application] --> LIB["Socket library (API)"]
    LIB --> DRV["Host driver (API/REG)"]
    OSN["Host OS IP stack"] --> NDRV["netdev driver (L2 packet path)"]
  end

  DRV <== "PCIe or SPI/QSPI (X-02)" ==> HIF
  NDRV <== "X-02 packet rings" ==> HIF

  subgraph DEV["Eithernet device"]
    direction TB
    HIF["HIF<br/>host interface, DMA, queues, IRQ"]
    REG["REG<br/>registers + mailbox"]
    SCE["SCE<br/>socket command engine"]
    MGT["MGT<br/>config, telemetry, errors"]
    TLS["TLS<br/>record + handshake"]
    XPT["XPT<br/>TCP/UDP engine"]
    NET["NET<br/>IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS"]
    PSW["PSW<br/>packet switch + packet path:<br/>steering, egress filter,<br/>TX arbitration, offloads"]
    MAC["MAC core<br/>LAI, address filter, VLAN, pause"]
    PHY["PHY (on-die)<br/>xMII adapter, PCS/SerDes, MDIO master"]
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
    NET -- IF-30 --- PSW
    PSW -- "IF-29 lai" --- MAC
    HIF -- IF-25 --- PSW
    MAC -- IF-01 --- PHY
    MGT -- IF-02 --- PHY
    MGT -- "IF-29 control" --- MAC
    MGT -- IF-06 --- NET
    TLS -- IF-09 --- CRY
    TLS -- IF-10 --- KEY
    KEY -- IF-11 --- CRY
    BOOT -- IF-22 --- PLT
  end
  PHY <== "xMII + MDIO + PHY_RST_N/PHY_INT_N (X-01)" ==> EXTPHY["External PHY chip (PDL-10)"]
  EXTPHY <== "MDI" ==> WIRE((Network))
```

Platform-service interfaces used by many blocks (not drawn as edges): IF-12 `rng`, IF-16 `buf`, IF-17 `tmr`,
IF-18 `cfg`, IF-19 `evt`, IF-20 `trace`, IF-21 `crp`, IF-23 `hif_irq` (host notifications only), IF-24 `nvm`,
IF-26 `cpu_irq` (internal interrupts to firmware), IF-27 `i2c` (SFP/board management), IF-28 `sec_ctl` (SEC hardware
signals), IF-31 `steer` (steering and identity tables), IF-32 `key_lnk` (reserved, `FEAT_WIFI`). IF-03 is retired. See IFC (01) Section 4.

### 3.2 Block list and responsibilities

- **EN-ARCH-002** [MUST] The device MUST be composed of exactly the blocks in the table below. A block MUST communicate with
another block only through an interface listed in the IFC (01) catalog. Adding, removing or splitting a block
requires a change to this table by the Systems Architect.

| Block | Name | Module (file) | Owner role | Responsibilities | Baseline realization |
|---|---|---|---|---|---|
| PHY | On-die MAC-side PHY interface (xMII adapter and MDIO master). The Ethernet PHY itself is an external chip (PDL-10, EN-ARCH-044) | PHY (10) | Hardware Engineer | RGMII and SGMII adapters (and 1000BASE-X), optional USXGMII and XFI/SFI (10GBASE-R PCS) when `FEAT_10G` is on; MDIO/MDC master (IEEE 802.3 clauses 22 and 45) with a 1.2 V IO option (PDL-12); `PHY_RST_N` and `PHY_INT_N`; PHY identifier and capability discovery; link-state machine; LPI signalling when `FEAT_EEE` is on and the PHY advertises it. No integrated BASE-T / PMA analog | RTL |
| MAC | Ethernet MAC (with the on-die PHY adapter and the external PHY chip: the Ethernet link module) | MAC (11) | Hardware Engineer | Implements the LAI (IF-29) for the Ethernet link module: framing, preamble/SFD, FCS gen/check, padding, IFG, per-link station-address filter (at least `MAC_dev` and `MAC_host`), multicast/broadcast/promiscuous accept, VLAN tag insert/strip from LAI metadata, optional RX checksum status, 802.3x pause and PFC (`FEAT_PFC`), RX/TX statistics, RX/TX timestamp capture at the xMII boundary (EN-ARCH-045), writing RX frames into PBM and reading TX frames from PBM; the Ethernet link-management service (MDIO, reset, identifier discovery and AN policy through IF-01/IF-02) behind the IF-29 control ops | RTL (+ link-management firmware) |
| HIF | Host interface | HIF (12) | Hardware Engineer | PCIe endpoint (BARs, MSI-X, DMA engine) **or** SPI/QSPI target (framing, CRC, IRQ pin); host queue manager (submission/completion queues, socket data rings, doorbells); packet-queue rings, DMA, doorbells and per-queue vectors for the L2 packet path with descriptor copy-in and validation (IF-25 to PSW; SEC EN-SEC-222..226); interrupt moderation; host-bus error handling | RTL |
| PSW | Packet switch and L2 packet path (above the LAI) | MAC (11) Section 12 | Hardware Engineer | Per-link RX steering classifier between NET and the host path (Section 5.6), host copies of frames needed by both, egress filter (anti-spoof, ethertype deny), TX arbitration between the device stack and the host class, steering and identity tables (IF-31), host-path offloads (checksum, VLAN, TSO, RSS, LRO), PKT_RX/PKT_TX pool use, forwarding of link events to NET (IF-30). Link-type independent: a separable sub-block whose lower edge is IF-29. Host packet queues are in HIF (12), Hardware Engineer; host-visible registers are in REG (40) and the netdev driver contract (X-08) is in PKT (44), both Host Software Interface Engineer (OI-ARCH-29 resolved; PROJECT.md PKT row) | RTL |
| PBM | Packet buffer manager | MEM (13) | Hardware Engineer | Packet memory (on-chip SRAM, optional external DRAM under `FEAT_EXTMEM`), fixed-size buffer cells, free lists per pool, reference counts, chaining, ECC, pool pressure signalling | RTL |
| PLT | Platform | MEM (13) | Hardware Engineer | Clock generation and domains, reset sequencing, power states, internal CSR bus fabric, hardware timer wheel service and wall clock, NVM (QSPI flash) controller, generic I2C master (SFP, sensors), interrupt controller for firmware, strap latching, control CPU subsystem (CPU, ITCM/DTCM, IPC mailboxes) on which firmware blocks run | RTL (+ CPU HW) |
| NET | Network layer | L3 (20) | Protocol Stack Engineer | IPv4/IPv6 header build/parse/validate, header checksum, fragmentation/reassembly, source address and route selection, neighbor cache (ARP/NDP), ICMPv4/v6 (echo, errors, PMTU), DHCPv4 client, SLAAC/DHCPv6, DAD, DNS stub resolver, multicast membership (MLD/IGMP as needed for ND). DHCP and DNS run as internal clients of XPT's UDP/TCP service (IF-07) from a reserved pool | Fast path RTL; control/ARP/ND/ICMP-gen/DHCP/DNS firmware |
| XPT | Transport engine | TCP (21) | Protocol Stack Engineer | TCP state machine, connection table (`N_SOCKETS`), 5-tuple lookup, sequence/ACK processing, reassembly queue, send/receive buffers, segmentation (MSS), retransmission, RTO/delayed-ACK/keepalive/TIME_WAIT timers, congestion control, flow control (rwnd), UDP send/receive, L4 checksums, ephemeral port allocation, ISN generation | Established-state fast path RTL; setup/teardown, congestion control, timers firmware |
| TLS | TLS engine | TLS (30) | Security Engineer | TLS 1.3 handshake state machines (TLS 1.3 only, EN-ARCH-043; hybrid X25519MLKEM768) (client/server), certificate chain validation, key schedule, record layer framing, sequence numbers, record protection via CRY, alerts, KeyUpdate, session tickets/PSK resumption, SNI/ALPN | Record layer RTL; handshake firmware |
| CRY | Crypto engines (SEC sub-blocks CE, PKA, TRNG, DRBG) | SEC (31) | Security Engineer | AES-128/256-GCM, ChaCha20-Poly1305 (`FEAT_CHACHA`), SHA-256/384, HMAC, HKDF, X25519, ML-KEM-768 (FIPS 203), ECDH/ECDSA P-256 and P-384 sign and verify (EN-ARCH-024), ML-DSA-65 verify (`FEAT_PQ_SIG`, always on in v1; LMS not in v1), RSA-2048/3072 verify (RSA sign MAY, `FEAT_RSA_SIGN`), DRBG (SP 800-90A) seeded from TRNG (SP 800-90B) | RTL |
| KEY | Key store (SEC sub-blocks KS, OTP) | SEC (31) | Security Engineer | OTP root-of-trust/lifecycle/anti-rollback fuses, key slots referenced by handle, key import/generate/derive, key usage policy, device identity key, trust-anchor store, sealed persistence via NVM; secret material never leaves KEY/CRY | RTL + firmware policy |
| BOOT | Secure boot, lifecycle, debug gate (SEC sub-blocks SROM, SCTL) | SEC (31) | Security Engineer | Boot ROM, firmware image authentication and anti-rollback, measured boot record, A/B firmware update, owner-controlled root of trust and ownership transfer (EN-ARCH-041), lifecycle FSM and its hardware signals on IF-28 `sec_ctl`, debug lockdown, tamper/fault sensors, zeroization, test-mode gating | ROM + RTL + firmware |
| SCE | Socket command engine | SCE (43, spec/43-socket-engine.md; requirement prefix `EN-SCE-NNN` proposed; OI-ARCH-01 resolved) | Host Software Interface Engineer | Device-side socket layer: parse host socket commands, socket handle table (host `sock_id` -> `conn_id`/`sess_id`), dispatch to XPT/TLS/NET, per-socket TX/RX data steering between HIF rings and XPT/TLS, completion generation, socket-level options and errors, host credit accounting | Firmware command parsing; RTL data steering |
| REG | Register file + mailbox | REG (40) | Host Software Interface Engineer | Host-visible register map (identity, capability, control, status, queue configuration), mailbox protocol for management commands, register-level access control | RTL |
| MGT | Management agent | MGT (42) | Host Software Interface Engineer | Device configuration (persisted and runtime), management command handling, statistics/telemetry aggregation, error/event collection and escalation, link management policy, firmware update orchestration (with BOOT), debug trace | Firmware |

Notes:
- Owner roles follow the charter module map in PROJECT.md, which includes SCE, DS, PKT and WIFI. SCE is owned by the Host
  Software Interface Engineer in `spec/43-socket-engine.md` (OI-ARCH-01 resolved). The control CPU, firmware runtime, task
  model, IPC and FW_MSG transport are specified in `spec/13-platform.md` by the Hardware Engineer (OI-ARCH-02). PKT (44) is
  the host netdev driver contract, Host Software Interface Engineer; the Hardware Engineer owns the switch (MAC 11
  Section 12, the PSW block) and the packet queues (HIF 12) (OI-ARCH-29 resolved, Project Lead, 2026-12-04 19:59 PT). WIFI
  is `spec/15-wifi-link.md` after v1, Hardware Engineer; v1 has no Wi-Fi file, and ARCH Section 13 is the LAI hook
  (OI-ARCH-32 resolved, wording 20:15 PT).
- The Verification Engineer owns no device block. VER consumes every interface through monitors (IFC 01
  Section 3.10) and the `trace` interface IF-20.

### 3.3 External interfaces (system boundary)

| ID | Interface | Device block | Specified in | Owner role |
|---|---|---|---|---|
| X-01 | Ethernet MAC-PHY attach in v1: RGMII or SGMII (and 1000BASE-X) data pins, optional USXGMII or XFI/SFI when `FEAT_10G` is on, plus MDC, MDIO, `PHY_RST_N` and `PHY_INT_N`. The network medium (MDI, magnetics, fiber) belongs to the external PHY or SFP and is not a device pin. Radio or radio-chip bus for a `FEAT_WIFI` link module (Section 13) | On-die PHY adapter (link module) | PHY (10); pinout MEM (13) | Hardware Engineer |
| X-02 | Host bus: PCIe endpoint, or SPI/QSPI target + IRQ pin | HIF, REG | HIF (12) transport; REG (40) registers and command formats | Hardware Engineer / Host SW Interface Engineer |
| X-03 | Socket API to host applications | (host) | API (41) | Host SW Interface Engineer |
| X-04 | Host driver <-> socket library (host internal) | (host) | API (41) | Host SW Interface Engineer |
| X-05 | NVM (QSPI flash) pins | PLT | MEM (13) | Hardware Engineer |
| X-06 | Clocks, reset, straps, power pins | PLT | MEM (13) | Hardware Engineer |
| X-07 | Debug: JTAG/SWD, trace pins (locked in production) | PLT, MGT | MEM (13), MGT (42), SEC (31) for locking | Hardware Engineer |
| X-08 | Host L2 network-device driver contract (e.g. Linux netdev over the packet queues) | (host) | PKT (44) packet driver contract; ring and descriptor layouts REG (40) | Host SW Interface Engineer |

- **EN-ARCH-015** [MUST] PCIe and SPI/QSPI host attach MUST be implemented on one die, selected by a boot strap (OI-ARCH-18), with
exactly one active per boot. Above the host transport the two MUST present an identical queue and command model:
the same SQ/CQ and socket data-ring semantics, the same command and completion encodings, the same register map
and mailbox, the same status/error codes, and the same IF-13 / IF-14 / IF-23 behavior toward SCE, REG and MGT. Only
the transport layer MAY differ: framing, CRC, doorbell and interrupt mechanism (MSI-X vs IRQ pin plus cause
register), DMA vs programmed burst, and the queue-count and ring-size limits stated in Section 7.5. A host driver MUST
need only a transport shim to move between them. Any transport-specific behavior MUST be listed in HIF (12) as a
named deviation with the requirement ID that permits it.

- **EN-ARCH-048** [MAY] A package option of the same die MAY leave the PCIe pins unbonded and fix the host transport to SPI/QSPI by strap (the 144-ball SPI-only package). It is a package option, not a separate product: the die still implements both transports (EN-ARCH-015). That SKU cannot select PCIe. Feature tags and `CAP_FEAT` describe the shipped part (die build and package bonding together): on this package `FEAT_PCIE` reads 0, and `FEAT_L2PT` follows `FEAT_PKT_SPI` (EN-ARCH-030). Packet-memory cost-down to 1.5 MiB remains withdrawn for any package that bonds PCIe, and remains only a MAY for this SPI-only package (Section 7.6). *Ref:* PDL-2; Project Lead, 2026-12-04 20:15 PT (CR-23). *Verify:* I (package bond diagram versus die).

### 3.4 Link abstraction and link modules

A **link module** turns one network medium into Ethernet II frames for everything above it. In v1 there is one link-module
type: **Ethernet**, made of the MAC core, the on-die xMII adapter and MDIO master (the PHY block), the Ethernet
link-management service (reset, identifier discovery, auto-negotiation policy over IF-01 and IF-02), and an **external PHY
chip** (PDL-10, EN-ARCH-044). The next module after v1 is a **Wi-Fi link module** (`FEAT_WIFI`,
reserved; Section 13). Every block above the link modules uses only the **Link Abstraction Interface** (LAI, IF-29), per
link instance (`link_id`). PSW, the packet switch and packet-path engine, sits directly above the LAI. It steers frames between
the device stack (NET) and the host packet path, and arbitrates transmit. So steering, the packet path, NET, XPT, TLS, SCE and
host APIs are the same for every link type (PDL-4).

```mermaid
flowchart TB
  NET["NET (L3)"] -- "IF-30 pkt_net" --- PSW
  HIF["HIF (host rings)"] -- "IF-25 l2pt" --- PSW
  NET -. "IF-31 steer (identity)" .- PSW
  MGT -- "IF-29 control ops" --- ETH
  PSW["PSW: steering, egress filter, TX arbitration, host-path offloads"] -- "IF-29 lai (per link_id)" --- ETH
  subgraph ETH["Ethernet link module (v1)"]
    MACC["MAC core"] -- IF-01 --- XMII["On-die xMII adapter + MDIO"]
    XMII -- "IF-02 MDIO, reset, IRQ" --- MGT2[MGT]
    XMII <== "X-01" ==> EXT["External PHY chip"]
  end
  PSW -. "IF-29 lai (FEAT_WIFI, roadmap)" .- WLN["Wi-Fi link module (Section 13)"]
  KEY -. "IF-32 key_lnk (reserved, FEAT_WIFI)" .- WLN
```

| Aspect | LAI behavior (all link types) | Ethernet link module (v1) | Wi-Fi link module (roadmap) |
|---|---|---|---|
| Framing | Ethernet II frames (DA, SA, EtherType, payload), no FCS; at most one 802.1Q tag carried as metadata `vlan_tci` | MAC adds and strips preamble, FCS, padding and the VLAN tag | 802.11 to and from Ethernet II conversion (802.1H / RFC 1042 LLC-SNAP), A-MSDU handling, inside the module |
| Addresses | Per link: a list of `N_LINK_UCAST` unicast station addresses (at least 2: `MAC_dev` and `MAC_host`), multicast filter, broadcast, promiscuous | MAC address filter | Station address(es); a link that offers fewer than 2 unicast addresses supports only `STEER_MODE` SHARED (`link_caps`) |
| MTU | Per link `mtu`, with an event when it changes | 1500; 9000 with `FEAT_JUMBO` (EN-ARCH-025) | Set by the module (normally 1500) |
| State and events | UP, DOWN, speed, duplex; association, disassociation, roam start and done (new BSSID), signal and rate updates | UP/DOWN, speed, duplex | All |
| Link security | Link-layer keys never cross the LAI; only handles and status (EN-ARCH-029) | None in v1 | WPA2/WPA3 keys via IF-32 from KEY |
| Power save | `ps_state` events (AWAKE, DOZE, frames held) and the `ps_hint` op (traffic pending or idle) | EEE LPI on the xMII when `FEAT_EEE` is on and the external PHY advertises EEE | 802.11 power save, U-APSD, TWT, DTIM handling |
| Capabilities | `link_caps`: link type, speeds, `max_mtu`, unicast address count, multicast filter size, VLAN, RX checksum status, power-save modes, security suites | Filled after PHY identifier and ability discovery over MDIO (EEE, FEC, speeds, pause) | Module-defined |
| Instances | `link_id` 0 to `N_LINKS` - 1 in every transaction | `N_LINKS` = 1 | 1 or more |

Checksum offload and VLAN offload for the packet path are done in PSW, not in the link module, so they do not depend on the
link type. RX checksum status from a link module is optional (`link_caps`): when it is absent, NET, XPT and PSW compute.

- **EN-ARCH-027** [MUST] Every block above the link modules (PSW, NET and the link-type-independent part of MGT) MUST
  exchange frames, link state, MTU, capabilities, power-save signals and link-management requests with a link module only
  through IF-29 `lai`, using Ethernet II framing and the LAI metadata. Link-type-specific behavior (Ethernet preamble, FCS,
  PHY management through IF-01 and IF-02; 802.11 conversion, association, roaming, link security, radio, regulatory) MUST stay
  inside the link module. Adding a link-module type MUST NOT require a change to NET, XPT, TLS, SCE, PSW, existing REG
  layouts or host APIs. When a link lacks an optional LAI capability it reports that through `link_caps`, and consumers MUST
  use the fallback IFC IF-29 states. *Ref:* PDL-4; IFC IF-29. *Verify:* I (no upper-layer requirement names a link type) + BLK (LAI BFM driving Ethernet and a synthetic second link type).
- **EN-ARCH-028** [MUST] Link instances: `N_LINKS` (default 1, range 1-4) is a build parameter. Every LAI transaction, steering
  rule, counter and host-visible link record MUST carry or be indexed by `link_id`. `L3.LIF_MAX` MUST be >= `N_LINKS`, because
  each link carries at least one logical interface (VLAN LIFs add more). `N_INT_CONN`, `TMR_CAP` and the RX_INGRESS pool
  therefore grow with `N_LINKS` (Section 7.5, 7.6). *Ref:* PDL-4. *Verify:* I + BLK (build with `N_LINKS` = 2 in simulation).
- **EN-ARCH-029** [MUST] Link-layer secrets (Wi-Fi PMK, PTK, GTK, IGTK and SAE secrets, and any later MACsec key) MUST stay
  inside KEY and the link module. They MUST NOT appear on IF-29 or in any CSR readable by the host or the control CPU. They MUST
  reach a link module only from KEY over the dedicated secret plane IF-32 (reserved, `FEAT_WIFI`), referenced by key handle,
  under the rules of IF-11 (EN-ARCH-013). Link credentials provisioned by the host (passphrase, SAE password, 802.1X
  certificates) go to KEY through IF-10, like TLS credentials. *Ref:* SEC 31 EN-SEC-212 (isolation model); EN-ARCH-013. *Verify:* I (Wi-Fi module spec review against this rule).
- **EN-ARCH-037** [MUST] Link-agnostic host view: REG MUST expose for each link instance a link-type code (0 Ethernet,
  1 IEEE 802.11, others reserved), a capability word that mirrors LAI `link_caps`, link state, current MTU and speed, and
  association state where the link type has one. MGT MUST provide link-type-independent link commands (enable, disable, query,
  set MTU, address lists, power-save policy). Link-type-specific commands (for example Wi-Fi scan and connect) MUST be in a
  separate command range gated by the capability word. A host driver that uses only the independent fields and commands MUST
  work unchanged on any link type. REG (40) and MGT (42) define the encodings. *Ref:* PDL-4. *Verify:* I + T (driver run against an Ethernet build and a stub link type).


- **EN-ARCH-044** [MUST] In v1 the Ethernet PHY MUST be an external chip (PDL-10). The device MUST NOT integrate a BASE-T
  transceiver, a fiber PMA, or any other analog PHY. The on-die PHY block is only the MAC-side attach: xMII data adapters
  (including any PCS and SerDes those adapters need), the MDIO/MDC master, `PHY_RST_N`, `PHY_INT_N`, and the link-state
  machine. Attach variants (IFC IF-01): RGMII v2.0 is MUST at 10/100/1000 Mb/s; SGMII is MUST at 10/100/1000 Mb/s;
  1000BASE-X on the SGMII SerDes is MAY. When `FEAT_10G` is on, at least one of USXGMII (to an external multi-rate PHY)
  and XFI/SFI / 10GBASE-R (to an SFP+ or a 10G PHY) is MUST; whether both are required, and which is the default, is
  OI-ARCH-40. A parallel XGMII pin interface is not required in v1. `FEAT_EEE` and `FEAT_FEC` apply only when the built
  adapter and the attached PHY both support the feature, as discovered over MDIO and reported in LAI `link_caps`. After
  `PHY_RST_N` is released the link-management service MUST read the PHY identifier (clause 22 registers 2 and 3, or the
  clause 45 equivalent) and MUST fail the link with a recorded error if none is found. *Ref:* PDL-10; PHY 10; IFC IF-01,
  IF-02. *Verify:* I (no requirement names an integrated BASE-T) + T (bring-up against a clause 22 and a clause 45 PHY).

### 3.5 Time-synchronization hooks (PTP out of v1)

IEEE 1588 and 802.1AS (PTP) are out of scope for v1 (PDL-11). The tag `FEAT_PTP` is reserved. The hooks below are present
so a later PTP module can be added without changing the frame path (EN-ARCH-045):

1. The MAC captures a 64-bit RX timestamp and a 64-bit TX timestamp at the xMII boundary (first SFD beat on IF-01), from
   the IF-17 `time_ns` / `now()` timebase.
2. Those timestamps are carried in the reserved `timestamp` fields of IF-29 `LaiRx` / `LaiTxDone`, IF-30 `RxFrameDesc` /
   `TxDone`, and IF-25 `PktRxDesc` / `PktTxDone`. A zero value means "no timestamp" (for example a `from_stack` frame).
3. The timebase itself is IF-17 (host-set wall clock plus the monotonic counter). A future PTP module would steer that
   timebase; v1 does not.

The v1 accuracy is that of the IF-17 counter at the xMII boundary (MAC 11 Section 4, on the order of tens of nanoseconds).
It is not IEEE 1588 grade.

- **EN-ARCH-045** [MUST] The device MUST NOT implement IEEE 1588 or 802.1AS in v1. `FEAT_PTP` MUST NOT be built in v1. The device MUST provide the timestamp hooks
  listed above on every build. *Ref:* PDL-11; OI-ARCH-10. *Verify:* I (no PTP state machine or header parse in v1; the tag is off) + T (RX
  and TX descriptor timestamps are monotonic around a loopback frame).

Architecture-level consequences of the external PHY (not a memory change: Section 7.6 is unchanged). Removing an
integrated BASE-T analog front end saves die area, analog IP and MDI / magnetics package balls. The device instead
exposes an xMII, MDIO, `PHY_RST_N` and `PHY_INT_N` (already in MEM 13 Section 17). A 1.2 V MDIO option (PDL-12) may need
its own IO bank (`VDDIO_MDIO`); whether 1.8 V, 2.5 V and 3.3 V stay on `VDDIO_ETH` is OI-ARCH-41. The board supplies the
PHY chip and, for copper, the magnetics. SGMII and 10G attaches still need the on-die SerDes. Device power domains lose
a PHY analog rail; board-level power must include the PHY. PHY (10) is the external-PHY attach and management
requirements specification; MEM (13) owns the pinout (OI-ARCH-42).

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
| L2 framing, FCS, address filtering, VLAN tag (Ethernet link module) | MAC | - |
| xMII adaptation, MDIO master, external-PHY reset and discovery | PHY (on-die adapter) | Link-management firmware |
| L2 steering, egress filter, TX arbitration, checksum/VLAN/TSO/RSS/LRO offloads | PSW | Steering-table and identity programming (NET, MGT firmware) |
| Packet-queue rings and descriptor validation | HIF | - |
| Link management (Ethernet MDIO/AN policy; later Wi-Fi association and roaming) | - | Link-module service |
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
  participant PSW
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
  NET->>PSW: frame_tx(link_id, desc with L2/L3 hdr) (IF-30)
  PSW->>MAC: lai_tx after arbitration (IF-29)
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
   builds the IP header, and hands the frame to PSW (IF-30), which arbitrates and passes it to the link module (IF-29).
6. MAC inserts VLAN tag if configured, pads, appends FCS, transmits, then frees (decrements refcount on) the header
   buffers (IF-16).

### 5.3 RX: TLS socket read (data arriving for a TLS socket)

```mermaid
sequenceDiagram
  autonumber
  participant PHY
  participant MAC
  participant PSW
  participant NET
  participant XPT
  participant TLS
  participant CRY
  participant SCE
  participant HIF
  participant LIB as Socket lib + driver
  PHY->>MAC: symbols (IF-01)
  MAC->>MAC: FCS check, filter, VLAN strip, write to PBM RX pool (IF-16)
  MAC->>PSW: lai_rx(link_id, desc, status, vlan, ts) (IF-29)
  PSW->>NET: frame_rx, classified DEVICE_STACK (IF-30)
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
- UDP: SCE -> XPT `udp_sendto` (IF-07 op) -> NET -> MAC. RX: XPT demuxes by local port/address to the endpoint and raises
  `udp_event(DATA_AVAILABLE)`; the consumer pulls the datagram with `udp_recvfrom` (the same pull model as TCP `recv`);
  datagrams that cannot be queued because the endpoint's receive quota is exhausted are dropped and counted (UDP drop
  point, Section 7.4). DTLS is out of scope (OI-ARCH-11).

### 5.5 L2 packet path (raw Ethernet frames for OS hosts)

The L2 packet path gives an OS host, for example a Linux netdev driver, raw Ethernet II frames on every link instance. It
runs alongside the socket path (PDL-3) at the same time and on the same link, with no mode switch. Feature tag:
`FEAT_L2PT` (present whenever `FEAT_PCIE` is built); `FEAT_PKT_SPI` adds it over SPI/QSPI. Blocks: **PSW**, the packet
switch and packet-path engine directly above the LAI (steering classifier, copying, egress filter, TX arbitration, host-path
offloads; specified in MAC (11) Section 12), and HIF (host rings, descriptor DMA and validation; HIF (12)). Security
requirements on this path are in SEC (31) Section 13.2 (EN-SEC-210 to EN-SEC-229); ARCH adopts them, and EN-ARCH-030 to
EN-ARCH-036 place them in the blocks.

```mermaid
sequenceDiagram
  autonumber
  participant OS as Host OS stack + netdev driver
  participant HIF
  participant PSW
  participant LNK as Link module (MAC core + PHY)
  OS->>HIF: TX descriptors on packet TX queue q + doorbell (X-02)
  HIF->>HIF: copy descriptor in, validate (EN-SEC-222); DMA frame into PKT_TX cells (IF-16)
  HIF->>PSW: PktTxDesc(queue, flags, vlan_tci, mss, cookie) (IF-25 tx)
  PSW->>PSW: egress filter (EN-ARCH-035); VLAN insert, checksum insert, TSO (FEAT_TSO); weighted arbitration (EN-ARCH-034)
  PSW->>LNK: lai_tx(link_id, frame, meta) (IF-29)
  LNK-->>PSW: tx_done
  PSW-->>HIF: PktTxDone(cookie, status) (IF-25 tx_done); PKT_TX cells freed
  HIF->>OS: completion write-back + moderated interrupt on the queue vector (IF-23)
```

```mermaid
sequenceDiagram
  autonumber
  participant LNK as Link module (MAC core + PHY)
  participant PSW
  participant NET
  participant HIF
  participant OS as Host OS stack + netdev driver
  LNK->>PSW: lai_rx(link_id, frame, meta: vlan, csum status, timestamp) (IF-29)
  PSW->>PSW: classify before the first cell is allocated (Section 5.6): DEVICE_STACK, HOST, both (host copy) or DROP
  PSW->>NET: frame_rx (IF-30) for device-stack frames (RX_INGRESS cells)
  PSW->>PSW: host frames into PKT_RX cells; RSS queue select (FEAT_RSS), checksum status, VLAN strip, LRO (FEAT_LRO)
  PSW->>HIF: PktRxDesc(queue, status, vlan_tci, rss_hash) (IF-25 rx)
  HIF->>OS: DMA into a host-posted RX buffer, descriptor write-back, moderated interrupt (IF-23)
  Note over PSW,HIF: no posted host buffer or PKT_RX full: drop and count at the PSW drop point; never back-pressures the link or the device path
```

Step notes:
1. Descriptors are untrusted (EN-SEC-222 to EN-SEC-226): HIF copies each one into device storage, validates it against the
   registered host regions and the frame-size limits of EN-ARCH-025, and then performs the DMA. Device-internal addresses never
   appear in host-visible structures (EN-SEC-224). Host rings are HIF-internal and host-visible through REG (40); IF-25 carries
   only validated internal descriptors.
2. PSW offloads (checksum, VLAN, TSO, RSS, LRO) work on Ethernet II frames and do not depend on the link type.
3. Frames classified for the device stack are never delivered to the host path. Frames needed by both paths (Section 5.6) are
   delivered to the host as a copy in PKT_RX cells, never as cells shared with the device path (EN-SEC-210, EN-SEC-211).

### 5.6 Steering, address ownership and coexistence

Each link instance has a steering mode, set by a privileged `L2_ADMIN` command (EN-SEC-217). The default, and the only
mode in a build without `FEAT_SHARED_MAC`, is **SEPARATE**: each path has its own unicast MAC address. **SHARED** (both
paths use `MAC_dev`, with flow-table steering) is an optional mode, present only when `FEAT_SHARED_MAC` is built (CAP_FEAT
bit 25, default off). It is admin-enabled, changeable only with the link down, and lockable (`L2_LOCK`). The rationale is
links that can offer only one station address: a Wi-Fi station, or a switch port with port security (Project Lead,
2026-12-04 19:59 PT, keeping SHARED_MAC in answer to OI-SEC-37). Security's mandatory controls for this mode are
EN-SEC-238..244 (SEC 31 v0.3.3; OI-ARCH-43 resolved). MAC (11) Section 12.1 encodes the modes as `MAC_PKT_CFG.MODE` 1 SEPARATE_MAC and 2 SHARED_MAC (0 OFF in
builds without `FEAT_L2PT`). `MAC_dev` is the device stack's station address.
`MAC_host` (MAC 11: `MAC_HOST_SA`) is the packet path's address: a second factory/OTP address by default, or one set by
`L2_ADMIN`. It MUST differ from `MAC_dev` and MUST be unicast.

| Item | SEPARATE (default) | SHARED (one MAC address) |
|---|---|---|
| Unicast MAC | Device stack `MAC_dev`; packet path `MAC_host` | Both use `MAC_dev` |
| Device-stack identity | `MAC_dev`, the device-stack IP addresses (v4, v6, link-local, DHCP-assigned) and their flows | The device-stack L4 flows: TO_DEVICE steering entries (link, IP version, local IP, TCP/UDP, local port or range) installed by NET and XPT for bound, listening and connected device endpoints, the `N_INT_CONN` internal connections (DHCP client port 68 included) and the reserved device ephemeral port range |
| IP address ownership | Each stack owns its own addresses. NET answers ARP/NS, runs DAD/ACD and DHCP only for device-stack addresses | The host and the device share the station IP addresses; the host owns the L4 ports it binds (reported by the host driver through REG). Which side answers ARP/NS and runs DHCP for the shared address is set per link by `L2_ADMIN` (default: the device stack, which already owns the address lifecycle); the other side MUST NOT |
| Unicast RX | DA `MAC_dev` to NET; DA `MAC_host` to PSW host queues; other DA dropped by the link filter, or to the host only in host promiscuous mode | Steering table first match; a miss is dropped (`MISS_ACT` DROP; TO_HOST is not permitted as the miss action in SHARED mode, SEC EN-SEC-240) and counted with the PSW drop code |
| ARP request or NS | Target is a device-stack address: NET only. Any other target: host only | To the side that owns ARP/ND for the shared address; NS/ARP for host-only addresses: host only |
| ARP reply, NA, RA, Redirect, gratuitous ARP | Unicast by DA. Broadcast or multicast: to both (host copy) | Same |
| Other broadcast | Per `BCAST_POLICY` (default BOTH; DEV_ONLY; HOST_ONLY), host copy | Same; a TO_DEVICE entry (for example DHCP) wins |
| Multicast | Each path has its own group list and per-path ALLMULTI (MAC 11 Section 12.4); a frame goes to every path whose list matches (host copy) | Same |
| ICMP / ICMPv6 errors | By DA | Steering entry on ICMP type; otherwise the miss action (DROP) |
| IP fragments | By DA | All fragments to NET (MAC never reassembles). NET reassembles in REASM only to classify and keeps datagrams for device flows; for host flows it returns physical copies of the original fragments, not the reassembled datagram, to PSW for the host (IF-30 `to_host`; delivered with `from_stack` = 1; EN-MAC-290, SEC; MAC 11 Section 12.5). Orphan or failed host forwarding is dropped with 0x1017/0x1018 |
| Path to path | No internal delivery by default (EN-SEC-219). `ALLOW_HOST_TO_DEV` delivers host frames for the device stack into NET as ordinary wire ingress; `ALLOW_DEV_TO_HOST` delivers device-stack frames for `MAC_host` into the host path. Both default off, `L2_ADMIN` only | Same |
| Host promiscuous | Delivers frames not addressed to `MAC_host`, never a DEVICE_STACK frame or a frame to `MAC_dev` (EN-SEC-218); `L2_ADMIN`; no mirroring of device traffic in v1 | Same |

- **EN-ARCH-030** [MUST] Packet-path presence (PDL-3): the L2 packet path MUST be present and usable whenever PCIe is the active
  host transport (`FEAT_L2PT` is on in every build with `FEAT_PCIE`). On SPI/QSPI it is present only when `FEAT_PKT_SPI` is built
  (MAY). It MUST run alongside the socket path on every link instance, with no mode switch. Enabling or disabling either
  path, or changing steering configuration, MUST NOT reset or interrupt the other path's connections or queues; steering
  updates are atomic at a frame boundary (MAC 11 EN-MAC-286). *Ref:* PDL-3; Project Lead rulings (a), (d), 2026-12-04 19:29 PT. *Verify:* T: sustained socket traffic while the packet path is enabled, disabled and reconfigured; no connection loss.
- **EN-ARCH-031** [MUST] [FEAT_L2PT] Packet-path features: on PCIe, at least 2 TX and 2 RX queues (`N_PKT_TXQ`, `N_PKT_RXQ`, default 4
  each; 1 each on SPI/QSPI with `FEAT_PKT_SPI`); interrupt vectors per queue with moderation by time and by frame count (IF-23);
  TX checksum insertion and RX checksum verification for the IPv4 header and for TCP and UDP over IPv4 and IPv6, with per-frame
  status; 802.1Q VLAN tag insert on TX and strip on RX (one tag). Optional, tag-gated: `FEAT_TSO` (TCP segmentation offload for
  IPv4/IPv6; UDP segmentation optional within the tag), `FEAT_RSS` (Toeplitz hash over IP addresses and ports with a
  host-set key and indirection table), `FEAT_LRO` (coalescing of in-order TCP segments of one flow; disabled at run time by
  default). PSW implements these offloads independently of the link type. *Ref:* Project Lead ruling (c); MAC 11 Section 12.8; HIF 12. *Verify:* T (per-offload conformance against a reference NIC driver test suite) + BLK.
- **EN-ARCH-032** [MUST] Steering: PSW MUST classify every received frame per link instance according to the steering mode and
  the table above, by default-deny hardware rules applied before any cell is allocated (EN-SEC-211; MAC 11 EN-MAC-289). A frame
  that matches device-stack identity MUST go only to NET. Frames needed by both paths MUST reach the host path as a copy in
  PKT_RX cells, never as shared cells. Defaults: SEPARATE, `BCAST_POLICY` BOTH, ALLMULTI off, promiscuous off, no path-to-path
  delivery. SHARED mode MUST be offered only when `FEAT_SHARED_MAC` is built; a request to enter it MUST be refused if the tag
  is off, if `L2_LOCK` is set, or if the link is up. Steering MUST NOT depend on the link type. *Ref:* Project Lead ruling (b), 2026-12-04 19:59 PT; SEC EN-SEC-211, EN-SEC-218, EN-SEC-219. *Verify:* T: per-row frame tests in SEPARATE and, when the tag is on, in SHARED (VER).
- **EN-ARCH-033** [MUST] [FEAT_SHARED_MAC] Address and port ownership: when `FEAT_SHARED_MAC` is on and SHARED mode is enabled, NET and XPT MUST
  install a TO_DEVICE steering entry (IF-31) before the first frame of a device endpoint is sent, and remove it when the
  endpoint is closed, after TIME-WAIT. Device active opens MUST use the reserved device ephemeral port range
  `XPT.EPH_SHARED_LO`..`HI`, which the host driver MUST reserve in the host OS (API 41). Exactly one side MUST answer ARP/NS,
  run DAD/ACD and run DHCP for each address. In a build without the tag, or with SHARED disabled, those IF-31 SHARED-mode flow
  entries and the SHARED ARP/ND rules MUST NOT be used. *Ref:* Project Lead ruling (b), 2026-12-04 19:59 PT. *Verify:* T: SHARED-mode ARP/ND, DHCP and port-collision tests when the tag is on; a build without the tag refuses SHARED.
- **EN-ARCH-034** [MUST] TX arbitration per link (PSW): device-stack control frames (ACK, RST, ARP/ND, ICMP, TLS alerts) have
  strict priority within a token bucket (MAC 11 Section 12.6, default 20% of line rate). The rest is shared by byte-based deficit
  weighted round robin between device-stack data and the host class, with weights `MAC_TX_W_STACK`:`MAC_TX_W_HOST` (default
  1:1, each 1-15, set by `L2_ADMIN`), and by DWRR among host TX queues. It is work-conserving. A configuration that would give
  the device stack less than 25% of the link rate under contention MUST be refused (EN-SEC-220). A host-class rate cap (default:
  link rate) applies on top. *Ref:* Project Lead ruling (e); SEC EN-SEC-220; MAC 11 EN-MAC-293..295. *Verify:* PERF: both paths saturated at 1:1, 1:3 and 3:1; shares within 2%.
- **EN-ARCH-035** [MUST] Egress filter (anti-spoof, PSW): every host TX frame MUST pass the SEC EN-SEC-214 to EN-SEC-216 checks,
  realized by MAC 11 Section 12.7. Source MAC MUST be in the host allowed list (default only `MAC_host`, or `MAC_dev` in SHARED
  mode). In SEPARATE mode the source IP MUST NOT be a device-stack address (unless `ALLOW_DEV_IP`). In SHARED mode the source
  port MUST be a host-owned port. ARP and ND MUST NOT claim a device-stack address or `MAC_dev`. Ethertypes in the deny list
  (default 0x8808 and 0x8809) are dropped. Every drop is counted per reason and reported on IF-19 (rate-limited). The checks
  and allowances are `L2_ADMIN`-only and lockable (`L2_LOCK`). *Ref:* Project Lead ruling (f); SEC EN-SEC-214..217. *Verify:* T (SEC EN-SEC-229 negative tests).
- **EN-ARCH-036** [MUST] Packet-path isolation: the host-path functions of PSW and HIF MUST NOT be connected to IF-08, IF-09,
  IF-10, IF-11, IF-32, REG or MGT command paths, and read IF-28 only for status. Host-path requesters MUST be limited by PBM
  hardware to the PKT_RX and PKT_TX pools (EN-SEC-210, EN-SEC-212). TLS plaintext and keys never enter the host path: the device
  stack hands PSW only complete frames, whose TLS content is ciphertext. Host-path load or faults MUST NOT reduce device-stack
  resources or availability: separate pools, drops at the PSW drop point, no PAUSE from host-path pressure by default (MAC 11
  EN-MAC-292), faults confined to the host queues (EN-SEC-221). *Ref:* Project Lead ruling (f); SEC 31 Section 13.2. *Verify:* T + BLK (EN-SEC-229; IF-16 access monitor).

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
interfaces (IF-29 link control, IF-06, IF-10, IF-22, IF-31). Blocks report errors/events to MGT via `evt` (IF-19); MGT notifies the host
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

### 6.5 Link and packet-path control

- Link management: MGT uses the IF-29 control ops (`link_caps`, `link_cfg`, `ps_policy`) for every link type. Ethernet PHY
  details (IF-02) stay inside the Ethernet link module. Link events (up, down, MTU, association, roaming) go from the link
  module to PSW and MGT on IF-29; PSW forwards them to NET on IF-30, and MGT reflects them in REG per link and notifies the
  host (IF-23).
- Packet-path configuration: privileged `L2_ADMIN` commands (REG, then MGT) set the steering mode, `MAC_host`, the allowance
  flags, the ethertype deny list, promiscuous mode and the arbitration weights through IF-31 `steer` (owner PSW). Ordinary
  host data-path queues cannot change them (EN-SEC-217). Queue setup (regions, sizes, interrupt moderation, RSS key) is a host
  driver function through REG and HIF.
- Device-stack identity: NET installs its addresses, multicast groups and internal-client flows on IF-31; XPT installs device
  endpoint flows (SHARED mode) on IF-31; the host driver's port bindings reach PSW through REG and MGT. Each writer is limited
  to its own entries.

---

## 7. Memory, buffering and flow control

### 7.1 Memory map (logical)

| Memory | Contents | Owner |
|---|---|---|
| Packet memory (`PKT_MEM_SIZE`, default 2 MiB on-chip SRAM from the Section 7.6 sizing; on-chip SRAM up to the 32 MiB class, or external DRAM when `FEAT_EXTMEM` is on) | RX/TX packet buffers, socket send/receive buffers, TLS record buffers, L2 packet-path buffers (PKT_RX, PKT_TX) | PBM |
| Connection table | XPT per-connection state (`N_SOCKETS` + `N_INT_CONN` entries plus the TIME-WAIT reserve) | XPT |
| TLS session table | Per-session record state; secrets held in KEY | TLS |
| Key store SRAM | Key slots (not CPU-readable) | KEY |
| CPU TCM/SRAM (960 KiB at 8/4: ITCM 512 KiB, DTCM 384 KiB (512 KiB at 64/32), IPC 64 KiB; MEM 13 Section 9) | Firmware code/data, TLS handshake scratch (min(`TLS_MAX_HANDSHAKES`, `N_TLS_SESSIONS`) x 24 KiB: 96 KiB at the defaults, 192 KiB from 8 sessions up; kept out of packet memory and included in DTCM; confirmed by Hardware and Security Engineers, OI-ARCH-20) | PLT |
| Host queue context | SQ/CQ/ring state; packet-ring descriptor caches (PSW-internal SRAM, about 4 KiB at 4 ring pairs; not packet memory) | HIF, PSW |

### 7.2 Buffer pools

PBM provides fixed-size cells (`CELL_SIZE`, default 256 B, Architect default OI-ARCH-19; chains of cells carry larger
payloads and frames) in separate pools. Each pool follows a sizing rule from Section 7.6 (fixed, or scaled with the
build parameters). The quotas below are for the default build (2 MiB, `N_SOCKETS` 8, `N_TLS_SESSIONS` 4,
`N_INT_CONN` 8, packet path on with 4 ring pairs) and, for reference, the former 64/32 build in 4 MiB with the packet path:

| Pool | Users | Purpose | Sizing rule | Default build (2 MiB; 8/4) | Reference (4 MiB; 64/32) |
|---|---|---|---|---|---|
| RX_INGRESS | MAC (alloc), all downstream | Received frames in flight | Fixed: 512 cells at 1 Gb/s, scales with line rate | 128 KiB (512 cells) | 128 KiB |
| REASM | NET | IP fragment reassembly (`L3.REASM_BYTES_MAX` 32 KiB, L3 20 Section 14) | Fixed | 32 KiB | 32 KiB |
| TX | HIF, TLS, XPT, NET | Host TX staging, transient header cells | 64 KiB (line-rate scaled) + 1 KiB x `N_SOCKETS` | 72 KiB | 128 KiB |
| SOCK | XPT | Socket send/receive buffering: guaranteed per-socket minimum plus a shared elastic part | All memory not assigned to other pools; never less than the Section 7.6 requirement | 1428 KiB | 2464 KiB |
| TLS_REC | TLS | Per-session TX and RX record buffers, 1 record each | `N_TLS_SESSIONS` x 2 x 16,896 B | 132 KiB | 1056 KiB |
| CTRL (reserved) | NET/XPT/TLS slow path, MGT, internal DHCP/DNS/SNTP connections | ACKs, RSTs, ARP/ND, ICMP, alerts, management responses, buffers of the `N_INT_CONN` internal connections | max(32 KiB, 16 KiB + 0.75 KiB x `N_SOCKETS`) + 4 KiB x `N_INT_CONN` | 64 KiB | 96 KiB |
| PKT_RX | PSW (alloc for host-path frames and host copies), HIF (DMA read) | Host-path received frames; never lent to or borrowed from device pools (SEC EN-SEC-210) | 64 KiB x (`R` / 125 MB/s) + 8 KiB x `N_PKT_RXQ`; 0 without `FEAT_L2PT` | 96 KiB | 96 KiB |
| PKT_TX | HIF (DMA write), PSW (read, free) | Host-path transmit frames, including one 64 KiB TSO burst | 64 KiB x (`R` / 125 MB/s) + 8 KiB x `N_PKT_TXQ`; 0 without `FEAT_L2PT` | 96 KiB | 96 KiB |

Pool quotas are build-time defaults. MGT MAY retune the SOCK/TX/RX_INGRESS split at runtime within PBM-defined limits;
the CTRL, REASM and TLS_REC quotas are fixed at build time, and PKT_RX/PKT_TX are never lent to device pools. PBM MUST enforce in
hardware which requesters may allocate from, read or write each pool: the host-path requesters (HIF packet-queue DMA and the
host side of PSW) only PKT_RX and PKT_TX, and no device-path requester reads them (EN-IFC-034). SEC 31 v0.3.3 uses the same
PKT_RX/PKT_TX names (OI-ARCH-31 item (1) closed) (SEC EN-SEC-210, EN-SEC-212).

Cells move between SOCK and TLS_REC by a charge transfer, without a copy (IF-16 `recharge`). Received ciphertext that TLS
takes with IF-07 `recv` is re-charged from SOCK to TLS_REC. A sealed record that XPT accepts with IF-07 `send` is re-charged from
TLS_REC to SOCK: the TLS_REC TX buffer is staging only, and retransmission data is SOCK's. This answers TLS OI-TLS-17
(OI-IFC-24).

- **EN-ARCH-009** [MUST] PBM MUST guarantee a reserved CTRL pool such that exhaustion of RX_INGRESS, TX or SOCK pools cannot prevent
generation of ACK, RST, ARP/ND, ICMP error messages, TLS alerts, or management responses.

### 7.3 Flow-control chain

```mermaid
flowchart LR
  HostRX[Host RX buffers posted] -- credits --> HIF -- IF-13 credits --> SCE -- IF-08 credits --> TLS -- IF-07 consume --> XPT -- rwnd --> Peer
  Peer -- ACK/rwnd/cwnd --> XPT -- IF-07 tx space --> TLS -- IF-08 credits --> SCE -- IF-13 credits --> HIF -- ring space --> HostTX[Host send]
  HostL2[Host posted L2 RX buffers] -- HIF descriptors --> HIF2[HIF] -- IF-25 credits --> PSW -. drop when none, no back-pressure .- LNK[Link module RX]
  HostL2TX[Host L2 TX queue] -- HIF --> HIF3[HIF] -- IF-25 per-queue credits --> PSW -- arbitration grant --> LNKT[Link module TX]
```

- **EN-ARCH-010** [MUST] Backpressure MUST propagate end to end without unbounded internal queuing: a slow host reader MUST result in a
shrinking TCP receive window for that connection only, and a slow peer MUST result in host `send()` blocking or returning
EAGAIN for that socket only. The byte bound is: device-internal buffering of connection C MUST NOT exceed Q_sock(C) +
I_tls(C) x 2 x CEIL_CELL(L_rec) bytes, where Q_sock(C) is C's SOCK-pool quota (guaranteed minimum plus any elastic
share, Section 7.6) and I_tls(C) is 1 if C has a TLS session and 0 otherwise. After the host stops posting RX credits,
once already-in-flight bytes have been absorbed, the advertised receive window MUST reach 0 within 2 x `RTT_d`
(4 ms at the default). *Ref:* VER TF-ARCH-04.

### 7.4 Defined drop points

Frames/datagrams may be dropped only at: link-module RX (FCS error, address-filter miss, RX_INGRESS exhausted), PSW (RX
steering default-deny or DROP entry, PKT_RX exhausted or IF-25 stalled; TX egress filter, ethertype deny, host rate cap), HIF
packet queues (no posted host buffer; TX descriptor rejected by validation, EN-SEC-222), NET RX (invalid
header, reassembly timeout/limit, no route for ICMP reply), XPT RX (out-of-window segments per RFC 9293, UDP no
socket/no credit), and neighbor hold-queue overflow.

- **EN-ARCH-018** [MUST] Every drop MUST be counted in a per-drop-point counter with a drop-reason code (the device-wide `DropCode`, IFC Section 3.12, EN-IFC-036) readable through IF-18, and
MUST be reported on IF-19 at a rate-limited severity (EN-ARCH-008 applies; adopts VER finding TF-ARCH-05).

### 7.5 Scaling parameters

Capacity is a build-time parameter set. Scott decided the defaults (PDL-1):
`N_SOCKETS` = 8 and `N_TLS_SESSIONS` = 4 (OI-ARCH-04 resolved). Everything else in this section follows from them.

| Parameter | Default | Range | Affects |
|---|---|---|---|
| `N_SOCKETS` | 8 | 4-1024 | SCE handle table, XPT connection table, HIF ring count, SOCK pool minimums, TX and CTRL pool sizes |
| `N_TLS_SESSIONS` | 4 | 0-`N_SOCKETS`; 0 disables TLS (TLS EN-TLS-222) | TLS session table, TLS_REC pool, handshake scratch in CPU SRAM |
| `N_INT_CONN` (derived, EN-ARCH-022) | 8 | 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2 (8 to 14 for `L3.LIF_MAX` 1 to 4); not set independently | Internal (non-host-visible) connections for DHCPv4/v6, DNS and SNTP, not counted in `N_SOCKETS` (L3 EN-L3-503); CTRL pool |
| `PKT_MEM_SIZE` | 2 MiB | 1 MiB - 64 MiB (on-chip SRAM up to the chosen array, typically 32 MiB class; larger or vendor-DRAM builds need `FEAT_EXTMEM`); supported combinations in Section 7.6 | PBM; derive with Section 7.6 |
| `CELL_SIZE` | 256 B | 128-2048 (power of 2) | PBM |
| `N_HQ` (host queue pairs) | 4 | PCIe 1-64, SPI/QSPI 1-2 | HIF, REG |
| `N_AEAD_LANES` | 1 (1G), 2 (when `FEAT_10G` is on) | 1-4 | CRY bulk AEAD throughput (OI-ARCH-07) |
| `TMR_CAP` (derived, EN-ARCH-023) | 102 | Sum of the budgets below; 102 to 5,190 over the supported range at `N_LINKS` 1 (3,654 at 1024/256, 5,190 at 1024/1024) | PLT IF-17 timer capacity (EN-IFC-030) |
| `N_LINKS` | 1 | 1-4 | Link instances (EN-ARCH-028): RX_INGRESS pool, `TMR_LNK`, `L3.LIF_MAX` lower bound, REG per-link records |
| `N_PKT_TXQ`, `N_PKT_RXQ` | 4 / 4 (PCIe); 1 / 1 (SPI/QSPI with `FEAT_PKT_SPI`) | PCIe 2-16 each; SPI/QSPI 1; 0 without `FEAT_L2PT` | Packet-path TX/RX queues and interrupt vectors (EN-ARCH-031), PKT_TX/PKT_RX pools, HIF vectors (names as HIF 12 and MEM 13) |
| `PKT_RING_DEPTH` | 512 descriptors | 64-4096 (power of 2) | Host-memory ring size only; no packet-memory cost (descriptors and buffers live in host memory) |
| `L3.NBR_MAX` floor (EN-ARCH-038) | 16 | >= max(`N_SOCKETS` + `N_INT_CONN`, 16) | L3 neighbor cache (OI-L3-01) |

- **EN-ARCH-022** [MUST] `N_INT_CONN` MUST be a derived, per-device parameter: `N_INT_CONN` = 2 x `L3.LIF_MAX` +
  `L3.DNS_INFLIGHT_MAX` + 2. It is per device because the DNS resolver and the SNTP client are device-wide, while the
  per-network-interface part (one DHCPv4 and one DHCPv6 client per `L3.LIF_MAX` interface) is already in the formula.
  The default build has one link instance (`N_LINKS` = 1, EN-ARCH-028) and one network interface (`L3.LIF_MAX` = 1) and `L3.DNS_INFLIGHT_MAX` = 4, so
  `N_INT_CONN` = 8: DHCPv4, DHCPv6, four DNS-over-UDP queries, one DNS-over-TCP connection and one spare (used by the
  SNTP client when `FEAT_SNTP` is on, otherwise kept free for DHCP and DNS overlap). XPT MUST reserve exactly
  `N_INT_CONN` connection-table entries for `owner = NET` that host sockets cannot consume (L3 EN-L3-503), and every
  module that quotes the count MUST write `N_INT_CONN`, not a number or the retired name `TCP.INTERNAL_MAX`. *Ref:* L3 EN-L3-503; TCP OI-TCP-16; OI-ARCH-23. *Verify:* T: with `N_SOCKETS` host sockets open, force a DHCP renew, a DNS query and (if `FEAT_SNTP`) an SNTP poll; all succeed.

**Timer budget.** IF-17 carries the timers of six consumers. Each consumer multiplexes its per-object deadlines onto a
fixed budget; the capacity PLT must provide is the sum. The budgets of XPT and NET are those the Protocol Stack Engineer
wrote (TCP EN-TCP-420, L3 EN-L3-027); the TLS term is TCP's proposal, confirmed by the Security Engineer (TLS 30 v0.2); SCE, MGT and LNK
are Architect defaults. PSW and the HIF packet queues use no IF-17 timers: their moderation and coalescing timers are hardware counters.

| Consumer | Budget | Basis | Confirms |
|---|---|---|---|
| XPT | `TMR_XPT` = 3 x (`N_SOCKETS` + `N_INT_CONN`) + 4 | Three per-entry slots (retransmit/RACK, delayed-ACK/persist, keepalive/user timeout) plus four class timers (SYN cache, TIME-WAIT list as one timer, UDP/misc, spare); TCP EN-TCP-420 | TCP (done) |
| NET | `TMR_NET` = `L3.TMR_MAX` = 16 + 4 x `L3.LIF_MAX` | Neighbor, DAD, RS, MLD/IGMP, reassembly, PMTU aging, ACD, DHCP, DNS deadlines multiplexed; L3 EN-L3-027 | L3 (done) |
| TLS | `TMR_TLS` = 2 x `N_TLS_SESSIONS` + 4 | Handshake timeout and record-flush timer per session, four class timers (ticket lifetime, anti-replay rotation, certificate time check, spare); 0 when `N_TLS_SESSIONS` = 0 (TLS EN-TLS-222) | Security Engineer (confirmed, TLS 30 v0.2; OI-ARCH-26 resolved) |
| SCE | `TMR_SCE` = 4 | SQE `TIMEOUT_MS` deadlines, linger and event coalescing are kept in expiry-ordered lists and share 3 timers, plus 1 spare; no per-socket timer | Host SW Interface Engineer (confirmed, SCE 43 EN-SCE-052) |
| MGT | `TMR_MGT` = 8 | Statistics tick, watchdog service, link policy, SNTP poll, persistent-config debounce, update timeout, mailbox command timeout, spare | Host SW Interface Engineer (confirmed, MGT 42 Section 12) |
| LNK | `TMR_LNK` = 2 x `N_LINKS` | Ethernet link module: link-state poll / auto-negotiation supervision and one spare per link. A Wi-Fi link module states its own budget (Section 13) | Hardware Engineer |
| Slack | `TMR_SPARE` = 4 | PLT-side margin | Hardware Engineer |

`TMR_CAP` = `TMR_XPT` + `TMR_NET` + `TMR_TLS` + `TMR_SCE` + `TMR_MGT` + `TMR_LNK` + `TMR_SPARE`. The closed form (for `N_TLS_SESSIONS` >= 1) is
`TMR_CAP` = 3 x (`N_SOCKETS` + `N_INT_CONN`) + 2 x `N_TLS_SESSIONS` + 44 + 4 x (`L3.LIF_MAX` - 1) + 2 x `N_LINKS` (the constant 44 is the 4 XPT class timers, 20 NET timers at one
network interface, 4 TLS class timers, 4 SCE, 8 MGT and 4 spare timers; 46 at one link). With `N_TLS_SESSIONS` = 0 subtract the 4 TLS class timers.

| Config (`N_SOCKETS`/`N_TLS_SESSIONS`, `N_INT_CONN` 8, `L3.LIF_MAX` 1, `N_LINKS` 1) | XPT | NET | TLS | SCE + MGT + LNK + spare | `TMR_CAP` | Rounded up to 16 | Old rule `4 x N_SOCKETS` |
|---|---|---|---|---|---|---|---|
| 8/4 (default) | 52 | 20 | 12 | 18 | **102** | 112 | 32 |
| 16/8 | 76 | 20 | 20 | 18 | 134 | 144 | 64 |
| 32/16 | 124 | 20 | 36 | 18 | 198 | 208 | 128 |
| 64/32 | 220 | 20 | 68 | 18 | 326 | 336 | 256 |
| 64/64 | 220 | 20 | 132 | 18 | 390 | 400 | 256 |
| 128/64 | 412 | 20 | 132 | 18 | 582 | 592 | 512 |
| 256/128 | 796 | 20 | 260 | 18 | 1,094 | 1,104 | 1,024 |
| 1024/256 | 3,100 | 20 | 516 | 18 | 3,654 | 3,664 | 4,096 |
| 1024/1024 (range maximum, `N_TLS_SESSIONS` = `N_SOCKETS`) | 3,100 | 20 | 2,052 | 18 | 5,190 | 5,200 | 4,096 |

The old fixed rule (`4 x N_SOCKETS`, and the earlier 256 at 64 sockets) was too small even at the default: XPT alone needs
52 against 32. TCP's closed form `4 x (N_SOCKETS + N_INT_CONN) + 2 x N_TLS_SESSIONS + 32` (104 at 8/4) also satisfies the
rule (104 >= 102) but grows at 4 timers per entry instead of 3 and over-provisions at large `N_SOCKETS`; the sum above is
adopted instead. `expiry_us` stays `u32` (about 71.6 min): longer deadlines (2 h keepalive) re-arm in steps (TCP EN-TCP-423,
L3 EN-L3-027), which costs one re-arm per consumer slot per 71 minutes.

- **EN-ARCH-023** [MUST] The IF-17 timer capacity MUST be the derived parameter `TMR_CAP` above, recomputed for every build
  configuration from `N_SOCKETS`, `N_TLS_SESSIONS`, `N_INT_CONN`, `L3.LIF_MAX` and `N_LINKS`. A fixed timer count (256, `4 x N_SOCKETS` or any
  other literal) MUST NOT appear as a requirement. Each consumer MUST NOT have more timers armed than its budget; PLT's
  obligation is EN-IFC-030. *Ref:* IFC EN-IFC-030; TCP EN-TCP-420; L3 EN-L3-027; OI-ARCH-26. *Verify:* BLK: IF-17 monitor records the maximum concurrently armed timers per consumer during VER ST-03; each must be <= its budget, and the total <= `TMR_CAP`.

- **EN-ARCH-038** [MUST] Neighbor-cache floor: `L3.NBR_MAX` MUST be >= max(`N_SOCKETS` + `N_INT_CONN`, 16) (16 at 8/4; 72 at 64/32),
  so that every connection can have a distinct on-link peer, with room for routers and DNS/DHCP servers. Neighbor entries learned
  for SHARED addresses are the host's and do not count (EN-ARCH-033). *Ref:* L3 OI-L3-01. *Verify:* I (L3 parameter table) + T (`N_SOCKETS` + `N_INT_CONN` distinct on-link peers resolved at once).

### 7.6 Packet memory sizing

**Purpose.** Derive `PKT_MEM_SIZE` from the build parameters, line rate, round-trip time and buffer sizes, and choose the
default on-chip memory size. Every input below is an explicit assumption; change an input and recompute with the formula.
v0.9 re-runs the v0.8 formula at the new defaults (8 sockets, 4 TLS sessions); the guaranteed and elastic terms, efficiencies,
margin and `RTT_d` are unchanged. The only change to the model is that the TX and CTRL pools scale with `N_SOCKETS` (below). v0.10 adds the PKT_RX and PKT_TX pools
for the L2 packet path (`M_l2`, on in every PCIe build; rules of MEM 13 Section 5.3, OI-MEM-18) and makes RX_INGRESS per link instance.

**Inputs and assumptions.**

| Symbol | Meaning | Default | Basis (assumption) |
|---|---|---|---|
| `N` = `N_SOCKETS` | Host-visible sockets | 8 | PDL-1 |
| `T` = `N_TLS_SESSIONS` | TLS sessions (subset of the sockets) | 4 | PDL-1 |
| `I` = `N_INT_CONN` | Internal connections | 8 | EN-ARCH-022 |
| `R` | Line rate per direction, bytes/s | 125,000,000 (1 GbE) | 1 Gb/s / 8; both directions loaded at once |
| `RTT_d` | Design round-trip time | 2 ms | A-1: edge device talking to on-premises or regional servers. A single flow reaches line rate only up to this RTT; at a longer RTT the connections together can still fill the link only if the SOCK pool grows (sensitivity table) |
| `K` | Window margin for loss recovery and out-of-order holes | 1.25 | A-2: send side holds data until ACKed, which stretches during one recovery round; receive side holds reordered data |
| `S_snd`, `S_rcv` | Guaranteed minimum send / receive buffer per socket | 8 KiB (8192 B) each | A-3: about 5 full segments, enough for ACK clocking and for small messages (kept; TCP caps stay 64 KiB) |
| `eta_t` | TX payload storage efficiency | 0.95 | A-4: send-buffer payload is stored packed in cells; the per-segment header cell is transient and counted in the TX pool |
| `eta_r` | RX payload storage efficiency | 0.90 | A-5: a full 1448 B segment arrives as a 1514 B frame in 6 cells of 256 B (1536 B), 0.94; 0.90 allows a mix with smaller segments. Small-segment streams are protected by cell ("truesize") accounting, EN-ARCH-017 |
| `CELL` | Cell size | 256 B | OI-ARCH-19 |
| `L_rec` | TLS record buffer, one direction | 16,384 + 261 = 16,645 B, i.e. 66 cells = 16,896 B | A-6: maximum plaintext record plus header and AEAD expansion (TLS 30 Section 16); no `record_size_limit` assumed |
| `M_rxi` | RX_INGRESS pool | 512 cells = 131,072 B x (`R` / 125 MB/s) x `N_LINKS` (each link at its own rate) | A-7: 344 us of worst-case minimum-size-frame arrival (1.488 Mpps) or about 1 ms of full-size frames (85 frames of 6 cells); beyond that MAC drops and counts. **Fixed** in `N`, because it is set by line rate; v0.9 makes it proportional to `R`, as its time basis implies |
| `M_tx` | TX pool | 64 KiB x (`R` / 125 MB/s) + 1 KiB x `N` | A-8: a fixed part for host staging bursts and header cells of in-flight frames, plus 1 KiB of header cells per socket. **Scaled** (v0.8 used 128 KiB flat, which equals this at `N` = 64) |
| `M_reasm` | REASM pool | 32,768 B | L3 20 Section 14. **Fixed**: fragments arrive from peers regardless of `N` |
| `M_ctrl` | CTRL pool | max(32 KiB, 16 KiB + 0.75 KiB x `N`) + 4 KiB x `I` | A-9: control packets (a 32 KiB floor, then 0.75 KiB per socket for ACK/RST bursts), plus 2 KiB send and 2 KiB receive per internal connection. **Scaled** (v0.8 used 64 KiB + 4 KiB x `I`, which equals this at `N` = 64) |
| `Q_rx`, `Q_tx` = `N_PKT_RXQ`, `N_PKT_TXQ` | Packet-path queues | 4, 4 | EN-ARCH-031; 0 without `FEAT_L2PT` |
| `M_l2` | PKT_RX + PKT_TX pools | PKT_RX = 64 KiB x (`R` / 125 MB/s) + 8 KiB x `Q_rx`; PKT_TX = 64 KiB x (`R` / 125 MB/s) + 8 KiB x `Q_tx` | A-11 (MEM 13 Section 5.3, adopted): RX 64 KiB is about 524 us at line rate for host interrupt moderation and DMA latency; TX 64 KiB holds one maximum TSO burst; 8 KiB (five full frames) per queue. Descriptor rings and LRO aggregation live in host memory and cost no packet memory |
| `m` | Margin for pool granularity, cell fragmentation, per-pool slack | 10% | A-10 |

**Formula.** All terms in bytes; CEIL_CELL rounds up to a multiple of `CELL`.

```
BDP        = R x RTT_d
M_sock_min = N x ( S_snd / eta_t  +  S_rcv / eta_r )                 // guaranteed, reserved per socket
M_sock_el  = BDP x K / eta_t  +  BDP x K / eta_r                     // shared elastic part, both directions
M_sock     = M_sock_min + M_sock_el
M_tls      = T x 2 x CEIL_CELL(L_rec)                                // 1 TX + 1 RX record buffer per TLS session
M_fixed    = M_rxi + M_tx + M_reasm + M_ctrl                         // pool rules in the inputs table
M_l2       = M_l2rx + M_l2tx                                         // PKT_RX + PKT_TX; 0 without FEAT_L2PT
PKT_MEM_SIZE >= (1 + m) x ( M_sock + M_tls + M_fixed + M_l2 )
```

The guaranteed minimum is added to, not subtracted from, the elastic part. This is conservative: the guaranteed buffers of
active sockets also count toward the BDP. TLS ciphertext is received into the TLS RX record buffer, so TLS sockets
need no larger SOCK minimum.

**Arithmetic for the defaults** (`N` = 8, `T` = 4, `I` = 8, `Q_rx` = `Q_tx` = 4, `N_LINKS` = 1, 1 GbE, `RTT_d` = 2 ms; components rounded to the nearest byte):

```
BDP         = 125,000,000 B/s x 0.002 s                  =   250,000 B
M_sock_min  = 8 x ( 8192/0.95 + 8192/0.90 )
            = 8 x ( 8,623 + 9,102 ) = 8 x 17,725         =   141,803 B
M_sock_el   = 250,000 x 1.25 / 0.95  +  250,000 x 1.25 / 0.90
            =   328,947 + 347,222                        =   676,170 B   (rounded from 676,169.6)
M_sock      = 141,803 + 676,170                          =   817,973 B
M_tls       = 4 x 2 x 16,896                             =   135,168 B
M_rxi       = 512 x 256                                  =   131,072 B
M_tx        = 65,536 + 8 x 1,024                         =    73,728 B
M_reasm                                                  =    32,768 B
M_ctrl      = max(32,768; 16,384 + 6,144) + 8 x 4,096
            = 32,768 + 32,768                            =    65,536 B
M_fixed     = 131,072 + 73,728 + 32,768 + 65,536         =   303,104 B
PKT_RX      = 65,536 + 4 x 8,192                         =    98,304 B   (96 KiB)
PKT_TX      = 65,536 + 4 x 8,192                         =    98,304 B   (96 KiB)
M_l2        = 98,304 + 98,304                            =   196,608 B
Subtotal    = 817,973 + 135,168 + 303,104 + 196,608      = 1,452,853 B   (1.386 MiB)
x (1 + 0.10)                                             = 1,598,138 B   (1.524 MiB)   (computed unrounded)
```

The packet path adds 196,608 x 1.1 = 216,269 B (211.2 KiB) at the defaults. Without it (`M_l2` = 0, as in an SPI build without
`FEAT_PKT_SPI`) the result is the v0.9 figure, 1,381,869 B (1.318 MiB). At 64/32 without `M_l2` the formula gives 3,613,669 B
(3.446 MiB), identical to v0.8, which confirms that the scaled TX and CTRL pools reproduce the earlier model; with `M_l2` it is 3.653 MiB.

**What dominates at small `N`.** Shares of the 8/4 socket-path subtotal (1,256,245 B, without `M_l2`): the shared elastic BDP term 53.8% (676,170 B), the guaranteed
per-socket term 11.3% (141,803 B), TLS record buffers 10.8% (135,168 B), fixed and scaled pools 24.1% (303,104 B, of which
RX_INGRESS and REASM, which are independent of `N`, are 163,840 B or 13.0%). So 66.8% of the requirement (elastic term plus
RX_INGRESS plus REASM) does not shrink with `N` or `T`; going from 64/32 to 8/4 cuts the requirement by 61.8% (3.446 MiB to
1.318 MiB), not by 87.5%. The per-socket guaranteed term overtakes the elastic term only above about 38 sockets
(676,170 / 17,725).

**Should the fixed pools scale down?** Decided per pool (OI-ARCH-28). TX and CTRL scale with `N`, because they hold per-socket
transient state: that frees 56 KiB and 32 KiB at 8 sockets (88 KiB, 7.2% of the subtotal) and reproduces the v0.8 values at 64.
RX_INGRESS stays fixed (it must absorb a burst at line rate whatever the socket count) and is now proportional to `R`
(so `FEAT_10G` gets 1.25 MiB). REASM stays fixed (peer-driven; L3 sets 32 KiB). The elastic term cannot shrink with `N`: one
connection with a large window can use the whole BDP (EN-ARCH-019 caps per socket, but not below the BDP for one flow), so it is
the cost of the `RTT_d` assumption, not of the socket count. The remaining lever is `RTT_d`. PKT_RX/PKT_TX are fixed in `N` and `T`
(they depend on line rate and the queue counts); each added queue costs 8 KiB x 1.1 = 9,011 B.

**Default choice: `PKT_MEM_SIZE` = 2 MiB (2,097,152 B) on-chip SRAM, unchanged with the packet path.** Requirement 1,598,138 B;
headroom 499,014 B (23.8% of 2 MiB, 487.3 KiB). 1.5 MiB (1,572,864 B) no longer holds a PCIe build (25,274 B short), so the
1.5 MiB cost-down is withdrawn for any package that bonds PCIe (OI-ARCH-28). It remains only a MAY for the 144-ball SPI-only
package option (EN-ARCH-048): an SPI/QSPI build without the packet path keeps the v0.9 figure
(1,381,869 B), and one with `FEAT_PKT_SPI` (1 + 1 queues) needs 1,544,071 B, which fits 1.5 MiB with only 1.8% headroom. With
the Section 7.2 quotas the default build gives SOCK = 2048 - (128 + 32 + 72 + 132 + 64 + 96 + 96) = 1428 KiB (as MEM 13), which
after the 10% margin still covers the elastic part up to `RTT_d` of about 3.5 ms (derivation: (1428 / 1.1 - 138.5) KiB / 330.1
KiB per ms = 3.51 ms). The SOCK requirement itself is 817,973 B (798.8 KiB) before margin and 878.7 KiB with margin; TCP's
estimate of "about 900 KiB" for SOCK is this figure rounded, so TCP and ARCH agree. TCP's 64 KiB per-direction caps and 8 KiB
guaranteed minimum are kept: eight sockets at 128 KiB each need 1 MiB, which fits in 1428 KiB. Cell metadata RAM (CMR) is
outside `PKT_MEM_SIZE`. MEM 13 Sections 5.1 and 17.6 size it at (`CIW` + 36 payload bits + 7 ECC) = 56 bits, 7 B per cell:
56 KiB at the 2 MiB default (8,192 cells). The earlier ARCH estimate of about 4 B + 1 B per cell (40 KiB) was short and is
withdrawn (OI-MEM-05, CR-27). Packet-queue descriptor caches are likewise outside the 2 MiB (Hardware Engineer, MEM 13).

**Handshake memory and crypto budget with hybrid X25519MLKEM768 (PDL-5).** ML-KEM-768 sizes (FIPS 203): encapsulation key 1,184 B,
ciphertext 1,088 B, shared secret 32 B, decapsulation key 2,400 B. The hybrid key share is 1,216 B (client) and 1,120 B (server)
with the X25519 part. TLS 30 counts the handshake auxiliary space for the hybrid exchange as 6,132 B at certificate-chain depth 4
(6,900 B at its maximum column), inside the 24 KiB (24,576 B) per-handshake scratch in CPU SRAM (Section 7.1); 18,444 B remains.
The check holds: the largest public items (own key share 1,216 B, peer share 1,120 B, transcript and certificate parsing state)
fit, and the decapsulation key and both shared secrets never enter the scratch. They stay in KEY secure RAM as large key slots
(2,432 B each, IF-10), one per handshake in progress: min(8, `T`) x 2,432 B = 9,728 B of KEY RAM at the defaults, 19,456 B from
8 sessions up. Packet memory is unchanged. Crypto budget: each ML-KEM operation takes at most 250 us of PKA time (SEC EN-SEC-138);
a client handshake adds key generation and decapsulation (<= 0.5 ms of PKA), and a server handshake adds encapsulation
(<= 0.25 ms), on top of X25519 and the signature work. IFC EN-IFC-017 assigns ML-KEM operations a 1 ms CRYPTO_PKA bound
(250 us plus queueing behind one other operation) and ML-DSA-65 verification the 5 ms bound.

**Marginal costs (with the 10% margin).** Per added socket 20,624 B (20.1 KiB; (17,725 + 1,024 of TX) x 1.1) up to 21 sockets, and
21,469 B (21.0 KiB) beyond, where the CTRL pool grows by 768 B per socket. Per added TLS session 33,792 B x 1.1 = 37,171 B (36.3 KiB).
Per additional millisecond of `RTT_d` at 1 GbE 338,085 B x 1.1 = 371,893 B (363 KiB).

**Sensitivity at the defaults** (`N` = 8, `T` = 4, 4 + 4 packet queues, 1 GbE; margin included):

| `RTT_d` | Total | Tier |
|---|---|---|
| 0.5 ms | 0.99 MiB | 1 MiB |
| 1 ms | 1.17 MiB | 1.5 MiB |
| 2 ms (default) | 1.52 MiB | **2 MiB** |
| 4 ms | 2.23 MiB | 3 MiB (just over 2 MiB; 4 MiB if power of two) |
| 10 ms | 4.36 MiB | 8 MiB |
| 20 ms | 7.91 MiB | 8 MiB |

**Reference configurations** (1 GbE, `RTT_d` 2 ms, `N_INT_CONN` 8, packet path on with 4 + 4 queues, `FEAT_JUMBO` off; margin included; tier = next power of two):

| `N_SOCKETS`/`N_TLS_SESSIONS` | Total | Tier |
|---|---|---|
| 8/4 (default) | 1.52 MiB | **2 MiB** |
| 8/8 | 1.67 MiB | 2 MiB |
| 16/8 | 1.82 MiB | 2 MiB |
| 16/16 | 2.11 MiB | 4 MiB (over 2 MiB) |
| 32/16 | 2.43 MiB | 4 MiB |
| 32/32 | 3.00 MiB | 4 MiB |
| 64/32 | 3.65 MiB | 4 MiB |
| 64/64 (TLS draft's 64 sessions) | 4.79 MiB | 8 MiB |
| 128/64 | 6.10 MiB | 8 MiB |
| 128/128 | 8.37 MiB | 16 MiB |
| 256/128 | 10.99 MiB | 16 MiB on-chip, or `FEAT_EXTMEM` |
| 512/128 | 16.23 MiB | 32 MiB on-chip, or `FEAT_EXTMEM` |
| 1024/256 (range maximum) | 31.25 MiB | 32 MiB on-chip, or `FEAT_EXTMEM` |
| `FEAT_10G`, 8/4 (`R` = 1,250,000,000 B/s) | 11.00 MiB | 16 MiB |
| `FEAT_10G`, 64/32 | 13.13 MiB | 16 MiB |
| `FEAT_10G`, 64/64 | 14.27 MiB | 16 MiB |

At 10 GbE the elastic term is ten times larger (6.76 MB), so even the smallest build needs more than 8 MiB; at 10 GbE PKT_RX + PKT_TX are 1.31 MiB of
the 11.00 MiB (their 64 KiB terms scale with `R`).

**Supported parameter range by `PKT_MEM_SIZE`** (1 GbE, `RTT_d` 2 ms, packet path on with 4 + 4 queues, `FEAT_JUMBO` off; results of the formula, EN-ARCH-016):

| `PKT_MEM_SIZE` | Named configurations that fit | Largest `N_SOCKETS` with `T` = `N`/2 | Largest `N_SOCKETS` with `T` = `N` | `FEAT_10G` |
|---|---|---|---|---|
| 1.5 MiB | none with the packet path on a PCIe-bonded package (8/4 needs 1.524 MiB); MAY on the 144-ball SPI-only package only (EN-ARCH-048) | 7 | 4 | not supported |
| **2 MiB (default)** | 16/8 and below (16/16 needs 2.11 MiB) | 21 | 14 | not supported |
| 4 MiB | **64/32**, 32/32, 16/16 | 73 | 49 | not supported |
| 8 MiB | **64/64**, 128/64 | 177 | 121 | not supported (minimum 11.00 MiB) |
| 16 MiB | 128/128, 256/128 | 387 | 264 | 8/4 to 64/64 (up to 139 sockets at `T` = `N`/2) |
| 32 MiB | 512/128, 1024/256 | 806 | 550 | up to 557 sockets at `T` = `N`/2 |

A longer `RTT_d`, `FEAT_JUMBO`, more packet queues, more link instances or a different efficiency moves a build to another row;
recompute with the formula. SPI/QSPI builds without `FEAT_PKT_SPI` use the v0.9 figures (`M_l2` = 0).

- **EN-ARCH-016** [MUST] The packet memory provisioned for a build MUST be >= the Section 7.6 formula result for that build's `N_SOCKETS`,
`N_TLS_SESSIONS`, `N_PKT_TXQ`, `N_PKT_RXQ`, `N_LINKS`, line rate and `RTT_d`, using the stated efficiencies. MEM (13) MUST publish the memory size of each build
configuration, and any deviation from a Section 7.6 input MUST be recorded with its recomputed total. The supported-range tables in Section 7.6 are results of the formula, not independent limits: a build-time parameter combination whose formula result exceeds the provisioned memory MUST be rejected at build-configuration time.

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
| `clk_rx` / `clk_tx` (line) | 125 MHz (1G RGMII/SGMII); 156.25 MHz (`FEAT_10G`, 64-bit internal datapath) | On-die xMII adapter, MAC line side | RGMII_RXC, recovered SerDes clock, or reference clock |
| `clk_core` | 250 MHz (128-bit datapath, sufficient for `FEAT_10G`; 1G may run 125 MHz) | MAC core side, PSW, NET, XPT, TLS record, PBM, CRY | PLT PLL |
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
| Function reset | Host-facing state (HIF queues, SCE sockets, host packet queues; teardown within 100 us, SEC EN-SEC-225) | PCIe FLR / SPI reset command |
| Link reset | Ethernet link module (on-die adapter and MAC line side) and `PHY_RST_N` to the external PHY; PSW and NET see link DOWN on IF-29 | Link down, MGT command |
| Block soft reset | Single block | MGT via `cfg` (debug/recovery) |

- **EN-ARCH-012** [MUST] Every reset MUST leave all interfaces of the reset block in their defined idle state (IFC 01 Section 3.9)
and MUST release all PBM buffers the block owned. PBM MUST expose per-owner and per-pool buffer counts through IF-18 so
that release is observable on silicon (adopts VER finding TF-ARCH-07).

### 8.3 Power domains and states

There is no on-die PHY analog power domain. The Ethernet copper or fiber front end is powered on the board, on the
external PHY. The device has a digital IO bank for the xMII and MDIO (`VDDIO_ETH`, and a 1.2 V `VDDIO_MDIO` if that
option is a separate rail, PDL-12, OI-ARCH-41). SGMII and 10G attaches still have a SerDes analog rail.


Domains: AO (always-on), CORE (all logic and memories), PHY (SerDes/analog), HOSTIF (PCIe PHY). Device states:
`OFF`, `BOOT`, `READY` (active), `IDLE` (clock-gated, link up, wake on packet or doorbell), `SLEEP` (CORE retained,
PHY low power, wake on host or WoL), `FAULT`. PCIe D-states and ASPM map onto these in HIF (12); detailed sequencing
in MEM (13). REG (40) Section 5.1 refines `READY` into the host-visible sub-states READY (queues disabled), ENABLING, RUN and
DISABLING, and adds FW_ACTIVATE (a `BOOT` sub-state while rebooting into a committed image) and RESETTING (transitional, R1-R3);
ARCH adopts that refinement (OI-ARCH-36). Link power-save state is signalled on the LAI (`ps_state` events, `ps_hint` op; EEE LPI for Ethernet), so the
power manager does not depend on the link type.

---

## 9. Cross-cutting design rules

1. **Security partition.** Secret key material exists only in KEY and CRY (IF-11). Every other interface
   carries key *handles*.
- **EN-ARCH-013** [MUST] Secret key bytes MUST NOT be carried on any interface other than IF-11 (and the reserved link
  secret plane IF-32, EN-ARCH-029), and MUST NOT be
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
6. **Packet-path isolation.** The host packet path is a separate trust domain (EN-ARCH-036; SEC 31 Section 13.2).
7. **Hardware security signals.** Lifecycle, test-mode, debug, ownership, tamper and zeroize signals are distributed only on
   IF-28 `sec_ctl`, owned by SEC/BOOT (SEC EN-SEC-130).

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
| D-11 | Capacity is a build-time parameter set with a published sizing formula (Section 7.6) | Lets Scott change sockets, TLS sessions or design RTT and read off the memory cost; default (8 sockets + 4 TLS sessions, Scott 2026-12-04) fits in 2 MiB at 1 GbE; 64/32 needs 4 MiB, 64/64 needs 8 MiB, `FEAT_10G` needs 16 MiB | Fixed memory size with no derivation |
| D-12 | One host queue/command model over both PCIe and SPI/QSPI (EN-ARCH-015) | One SCE, one REG map and one driver core serve PC and MCU hosts | Separate command sets per transport |
| D-13 | Link Abstraction Interface (IF-29) with link modules; Ethernet II framing above it; IF-03 retired (PDL-4) | A Wi-Fi link module plugs in with no upper-layer change; steering and the packet path are written once | Re-cutting IF-03 in place (its MAC-specific semantics and owner would change under the same ID) |
| D-14 | One PSW block above the LAI for steering, egress filter, arbitration and host-path offloads, specified in MAC (11) Section 12 for v1 | Adopts the Hardware Engineer's design; one classifier and one TX scheduler; link-type independent because its lower edge is IF-29 | Steering inside each link module (duplicated per link type); separate switch and offload blocks (one more interface for no gain) |
| D-15 | Host copies of frames needed by both paths, not shared cells | SEC confinement (EN-SEC-210): the host-path DMA never reads device-pool cells; only broadcast/multicast control traffic is copied, so the cost is small | Shared refcounted cells (MAC 11 v0 draft) |
| D-16 | Product constraints PDL-5..8 stated as requirements (EN-ARCH-039..043) | Scott's decisions become verifiable | Leaving them in PROJECT.md only |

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
| Feature tag | Name of an optional feature (`FEAT_10G`, `FEAT_PCIE`, `FEAT_QSPI`, `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_L2PT`, `FEAT_PKT_SPI`, `FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO`, `FEAT_WIFI`, `FEAT_ZCOPY`, `FEAT_FEC`, `FEAT_PFC`, `FEAT_DHCP6`, `FEAT_SNTP`, `FEAT_NTS`, `FEAT_ROUGHTIME`, `FEAT_CHACHA`, `FEAT_CUBIC`, `FEAT_PQ_SIG`; canonical list in Section 2; `FEAT_TLS12` is deleted). |
| Build configuration | Feature tags + numeric parameters (Section 7.5). |
| Drop point | A place where the device may discard a packet (Section 7.4). |
| Poisoned descriptor | Descriptor whose `err` flag marks data known to be corrupt. |
| Record | TLS record (header + protected payload). |
| SQ / CQ | Host submission / completion queue (HIF). |
| Doorbell | Host write that tells HIF a queue has new entries. |
| Test mode | Runtime enable that can be entered only while the SEC (31) lifecycle state is `TEST`, via the entry and exit procedure in SEC (31). Leaving `TEST` forces it off; it is permanently unavailable in later lifecycle states (Section 9, OI-ARCH-21 resolved). Not the same as non-security diagnostics (EN-ARCH-021). |
| `N_SOCKETS`, `N_TLS_SESSIONS` | Build-time capacity parameters: host-visible sockets (default 8) and TLS sessions (default 4). Replace the retired names `N_SOCK`, `N_TLS`. |
| `N_INT_CONN` | Derived count of internal (non-host-visible) connections for DHCP, DNS and SNTP, per device (EN-ARCH-022). |
| `TMR_CAP` | Derived IF-17 timer capacity (EN-ARCH-023, EN-IFC-030). |
| BDP | Bandwidth-delay product, `R x RTT_d` (Section 7.6). |
| `RTT_d` | Design round-trip time used for buffer sizing (default 2 ms). |
| Truesize | Buffer occupancy measured in PBM cells held rather than payload bytes (EN-ARCH-017). |
| Elastic / guaranteed buffers | SOCK memory shared first-come per socket cap / per-socket minimum reserved at socket creation (EN-ARCH-019). |
| Cell | See Buffer cell; default 256 B. |
| Trust anchor | Root CA public key/certificate in KEY used for chain validation. |
| WoL | Wake on LAN. |
| LAI | Link Abstraction Interface, IF-29: the only interface between a link module and the blocks above it (Section 3.4). |
| Link module | Everything that turns one medium into Ethernet II frames behind the LAI; v1 Ethernet: MAC core + on-die xMII/MDIO adapter + external PHY chip. |
| Link instance (`link_id`) | One attached link; `N_LINKS` per build (EN-ARCH-028). |
| Link type | Host-visible code of a link module: 0 Ethernet, 1 IEEE 802.11 (EN-ARCH-037). |
| Packet path (L2 packet path) | Raw Ethernet frames between the network and a host OS through HIF packet queues and PSW (Section 5.5). |
| PSW | Packet switch and packet-path engine above the LAI (Section 3.2); named PKT in v0.10. |
| PKT (module) | Packet driver contract, spec/44-packet-driver.md (Host SW Interface Engineer): the host side of the L2 packet path (X-08). |
| SEPARATE / SHARED | Steering modes (Section 5.6): own host MAC address (default, always present) / one shared MAC address with flow steering (`FEAT_SHARED_MAC` only). |
| `MAC_dev`, `MAC_host` | Device-stack station address; packet-path unicast address (MAC 11 `MAC_HOST_SA`). |
| PKT_RX, PKT_TX | PBM pools of the host packet path (SEC 31 v0.3.3 uses these names; earlier SEC drafts called the pair `L2_HOST`). |
| Egress filter | Anti-spoof and ethertype checks on host TX frames (EN-ARCH-035). |
| `L2_ADMIN` | Privilege class for packet-path configuration (SEC EN-SEC-217). |
| PDL-n | Row n of the PROJECT.md Product decisions log (Section 1.1). |
| External PHY | The off-die Ethernet PHY chip (or SFP/SFP+ module) attached on X-01; not a device block (EN-ARCH-044). |
| xMII | A MAC-PHY media-independent interface at the pins: RGMII, SGMII, 1000BASE-X, USXGMII or XFI/SFI in v1. |
| Timestamp hook | 64-bit RX/TX capture at the xMII boundary from IF-17, reserved for a future `FEAT_PTP` module (EN-ARCH-045). |

---

## 12. Open issues

Status values: **RESOLVED** (ruled by Project Lead or Scott, dated), **Architect default** (decision delegated to the Systems Architect by the Project Lead, 2026-12-04), **OPEN**.

| ID | Status | Issue | Ruling / default and rationale | Needs |
|---|---|---|---|---|
| OI-ARCH-01 | RESOLVED (Project Lead, 2026-12-04) | Owner of the device-side socket command engine (SCE). | SCE is owned by the Host Software Interface Engineer in `spec/43-socket-engine.md`. The charter module map now includes this row. | none |
| OI-ARCH-02 | RESOLVED (Project Lead, 2026-12-04) | Owner of the control CPU and firmware platform. | Control CPU and firmware platform (runtime, task model, IPC, FW_MSG transport) are specified in `spec/13-platform.md`, Hardware Engineer. IFC Section 3.8 states only the interface-level behavior. | Hardware Engineer to include it in 13 |
| OI-ARCH-03 | RESOLVED (Project Lead, 2026-12-04; confirmed by Scott, PDL-2) | PCIe and SPI/QSPI: one die or separate products. | One die, strap-selected, one active per boot, identical queue/command model above the transport: `EN-ARCH-015`. Both transports stay in v1. | Hardware Engineer (HIF 12), Host SW Interface Engineer (REG 40) conform |
| OI-ARCH-04 | RESOLVED (Scott, PDL-1) | Capacity: sockets, TLS sessions, memory. | Build-time parameters; defaults `N_SOCKETS` = 8 and `N_TLS_SESSIONS` = 4 (the earlier 64/32 default is withdrawn). Sizing at 8/4 in Section 7.6: 1,598,138 B (1.524 MiB) with the packet path (v0.10; 1,381,869 B without); default `PKT_MEM_SIZE` = 2 MiB (23.8% headroom). Supported ranges by memory size in Section 7.6 (up to 64/32 at 4 MiB, 64/64 at 8 MiB, `FEAT_10G` at 16 MiB). TLS (30) Section 16 still states `TLS_MAX_SESSIONS` 64 and handshake limits as fixed numbers: TLS restates them as functions of `N_TLS_SESSIONS` (handshakes = min(8, `N_TLS_SESSIONS`)). | TLS, MEM owners align |
| OI-ARCH-05 | RESOLVED (Scott, PDL-5 and PDL-14, for TLS version, PQ KEX and firmware signatures; algorithm set confirmed by Security Engineer, TLS 30 / SEC 31) | Mandatory TLS algorithm set and firmware signatures. | EN-ARCH-024. TLS 1.3: TLS_AES_128_GCM_SHA256 and TLS_AES_256_GCM_SHA384 MUST; TLS_CHACHA20_POLY1305_SHA256 SHOULD (`FEAT_CHACHA`). Key exchange: X25519MLKEM768, X25519 and secp256r1 MUST, secp384r1 SHOULD. Signatures: ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384, rsa_pss_rsae_sha256 verify MUST, rsa_pkcs1_sha256 verify (certificates) MUST; ECDSA signing P-256 and P-384 MUST; RSA signing MAY (`FEAT_RSA_SIGN`). v0.10: TLS 1.3 only and hybrid X25519MLKEM768 MUST (PDL-5). v0.13: ML-DSA-65 verification of hybrid P-384 + ML-DSA-65 firmware signatures is MUST at every boot stage (PDL-14, CR-01); `FEAT_PQ_SIG` is always on in v1 and keeps bit 22; LMS is not in v1. Aligns with SEC EN-SEC-168, EN-SEC-203. | none |
| OI-ARCH-06 | Architect default | Baseline HW/FW partition (Section 4). | As Section 4 until the owners object: per-packet work in RTL, per-connection and rare work in firmware. Rationale: line rate with bounded silicon and updatable corner cases. | Protocol Stack, Security, Hardware Engineers confirm |
| OI-ARCH-07 | Architect default | TLS throughput at `FEAT_10G`. | `EN-ARCH-004` applies when `FEAT_10G` is on for AES-GCM suites (AES_128 and AES_256); ChaCha20-Poly1305 is not required at 10G rate. Build parameter `N_AEAD_LANES` = 2 when `FEAT_10G` is on, 1 at 1G, where a lane is a fully pipelined 128-bit-per-cycle AES-GCM datapath at `clk_core` = 250 MHz (32 Gb/s per lane, so 10 Gb/s full duplex = 20 Gb/s needs 1 lane of throughput; the second lane gives independent TX/RX lanes and headroom). Packet memory for `FEAT_10G`: Section 7.6 (11.00 MiB at 8/4 and 13.13 MiB at 64/32 with the packet path, 2 ms; 16 MiB tier). | Security Engineer (CRY area), Hardware Engineer |
| OI-ARCH-08 | Architect default | Host send/receive copy vs zero-copy. | v1 is copy: `send()` completes once bytes are in PBM, `recv()` copies into the host buffer (D-09). Zero-copy is not in v1; tag `FEAT_ZCOPY` is reserved for a PCIe-only option. Rationale: simple host buffer lifetime and SPI hosts cannot do zero-copy. | Host SW Interface Engineer (API 41, SCE 43) |
| OI-ARCH-09 | RESOLVED (Scott, PDL-3; overturns the earlier out-of-v1 ruling) | Raw Ethernet (L2 pass-through) path to a PC host. | In v1: an L2 packet interface runs alongside the socket interface (Sections 5.5, 5.6; EN-ARCH-030..036). `FEAT_L2PT` is active and on with `FEAT_PCIE`; IF-25 is active. The Project Lead's rulings (a)-(f) of 2026-12-04 19:29 PT are requirements EN-ARCH-030..035. | none |
| OI-ARCH-10 | RESOLVED (Scott, PDL-11; closes PHY OI-PHY-06 and MAC OI-MAC-05) | PTP / 802.1AS and hardware timestamps. | Out of v1. Timestamp hooks are required (EN-ARCH-045): 64-bit RX/TX capture at the xMII boundary from IF-17, carried in IF-25, IF-29 and IF-30; `FEAT_PTP` reserved, CAP_FEAT bit 24, not built in v1. Accuracy is not IEEE 1588 grade. | none |
| OI-ARCH-11 | Architect default | DTLS, QUIC, raw IP sockets. | Out of v1. UDP and TCP sockets only. Rationale: not in the working assumptions; QUIC and DTLS would need a separate engine. | none |
| OI-ARCH-12 | Architect default (frame-size ruling added v0.9) | Jumbo frames and maximum frame size. | Feature tag `FEAT_JUMBO`, off by default, MTU 1500; when enabled MTU 9000. EN-ARCH-025 fixes the frame limits: 1518 B untagged and 1522 B with one VLAN tag without jumbo; 9018 B and 9022 B with `FEAT_JUMBO`. PHY EN-PHY-260 and EN-PHY-063 use 9600 B: that is a PHY datapath and FIFO design margin (a superset), not a supported frame size; MAC enforces the limits above. Cell chaining carries jumbo frames with no PBM change. The Section 7.6 sizing assumes `FEAT_JUMBO` off. | Hardware Engineer (PHY keeps 9600 B as margin or aligns to 9022 B; MAC) |
| OI-ARCH-13 | Architect default | Clock frequencies in Section 8.1. | Indicative only; final values in MEM (13). | Hardware Engineer |
| OI-ARCH-14 | RESOLVED (Verification Engineer aligned 2026-12-04; closed by Systems Architect in v0.7) | VER (50) Section 1.3 used a provisional block diagram and placeholder interface names. | VER Section 1.3 now points to ARCH Section 3, uses IF-xx IDs, the BFM table in VER Section 5.2.3 covers IF-01..27, and EN-VER-067 states that VER owns no interfaces. Remaining VER Section 16.2 / OI-VER-03/08/23 asks are addressed in v0.7: measurable EN-ARCH-004, MUST NOT wording in EN-ARCH-007/013 and EN-IFC-016, byte and time bound in EN-ARCH-010, drop counts already EN-ARCH-018 (no new ID), EN-IFC-023 MUST, IF-12/IF-17 test-mode IDL, latency classes in EN-IFC-017, canonical `FEAT_*` tags including `FEAT_EEE` and `FEAT_TLS12`. | none |
| OI-ARCH-15 | RESOLVED (Project Lead, 2026-12-04) | Trusted wall-clock time. | The host sets time through MGT (IF-17 `utc_set`); on-device SNTP is a MAY and, if built, disabled by default and enabled only by MGT policy. | none |
| OI-ARCH-16 | RESOLVED (Security Engineer confirmed, SEC 31 v0.2, 2026-12-04) | SEC (31) sub-block names vs ARCH blocks. | CRY = CE + PKA + TRNG + DRBG; KEY = KS + OTP; BOOT = SROM + SCTL. SCTL's signals are IF-28 `sec_ctl`. | none |
| OI-ARCH-17 | RESOLVED (v0.12.1) | TLS 0-RTT and TCP data with SYN. | 0-RTT is not in v1 (EN-ARCH-024, TLS EN-TLS-070). `FEAT_TFO` is an XPT-only option for TCP data with SYN (EN-TCP-411) and has no TLS consumer; the earlier "0-RTT client with `FEAT_TFO`" text is withdrawn (Security Engineer, 2026-12-04 20:04 PT). Keys by handle only (EN-ARCH-013 agrees with TLS EN-TLS-142). | Protocol Stack Engineer |
| OI-ARCH-18 | Architect default | Strap/fuse selection of host interface and PHY `IF_MODE`. | PLT latches `HOST_SEL[1:0]` (00 PCIe, 01 SPI, 10 QSPI, 11 reserved) and `IF_MODE[2:0]` (PHY 10 enumeration) from straps at POR. In lifecycle state production, a programmed OTP strap-override field (lockable, defined by SEC) takes precedence over the pins. The values are readable in a REG status register. Rationale: straps work in bring-up without OTP; OTP stops pin tampering in the field. | Hardware Engineer (13 bring-up table), Security Engineer (OTP map) |
| OI-ARCH-19 | Architect default | `CELL_SIZE`. Changes the earlier 2048 B assumption. | 256 B with chaining (D-10, Section 7.6). Data ports (DMA, CRY, MAC) MUST accept chained buffers. Rationale: storage efficiency and small-frame floods. | Hardware Engineer (PBM), Security Engineer (CRY scatter-gather) |
| OI-ARCH-20 | RESOLVED (confirmed by Security Engineer, TLS 30 v0.2, and Hardware Engineer, MEM 13 Section 9.3, 2026-12-04) | Where TLS handshake memory lives. | In control-CPU SRAM, not packet memory: min(`TLS_MAX_HANDSHAKES`, `N_TLS_SESSIONS`) x 24 KiB (TLS 30 Section 16 gives 8 x 24 KiB = 192 KiB as the maximum; 96 KiB at the 4-session default). MEM (13) includes it in DTCM (384 KiB at 8/4; 960 KiB CPU SRAM in total). The hybrid X25519MLKEM768 exchange fits (6,132 B at chain depth 4; Section 7.6). | none |
| OI-ARCH-21 | RESOLVED (Project Lead, 2026-12-04 19:10 PT; supersedes the earlier Architect default) | "Test mode" vs lifecycle state `TEST`. | Two nested layers, never independent. Lifecycle `TEST`, owned by SEC, is the gate. ARCH test mode is a runtime enable that can be entered only while the lifecycle is `TEST`, through the entry and exit procedure in `spec/31-security.md`. Leaving `TEST` forces test mode off; test mode is permanently unavailable in later lifecycle states (not available in production after an authenticated SEC entry). Non-security diagnostics are not test mode and are available in every lifecycle through MGT (EN-ARCH-014, EN-ARCH-020, EN-ARCH-021, EN-IFC-029). | none |
| OI-ARCH-22 | Architect default | Socket buffer defaults in TCP (21) Section 8 (64 KiB send and 64 KiB receive default x `N_SOCKETS`) can exceed the SOCK pool when `N_SOCKETS` is large (8 MiB at 64 sockets; 1 MiB at the 8-socket default, which fits). | Treat `TCP.SNDBUF_*` / `RCVBUF_*` as per-socket caps on an elastic share, with a guaranteed 8 KiB + 8 KiB per socket (EN-ARCH-019); SOCK pool is the `TCP.MEM_POOL_BYTES` value (1428 KiB at the default 2 MiB build with the packet path; at least 879 KiB is required at 8/4 with margin, Section 7.6); the 8 KiB guaranteed minimum and 64 KiB cap are kept; `L3.REASM_BYTES_MAX` = 32 KiB adopted. Answers TCP OI-TCP-01 and L3 OI-L3-01. | Protocol Stack Engineer confirm |
| OI-ARCH-23 | Architect default (revised v0.9: derived parameter) | Internal (non-host-visible) connections. | `N_INT_CONN` is derived (EN-ARCH-022): 2 x `L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2 = 8 for the one network interface of v1. It is per device. It equals the 8-socket default only by coincidence and is not reduced with `N_SOCKETS`: its size follows protocols (DHCPv4, DHCPv6, 4 DNS queries, DNS-over-TCP, one spare), costs 4 KiB of CTRL each (32 KiB) and no host-visible resource. Reducing `L3.DNS_INFLIGHT_MAX` to 2 would give 6 and save 8 KiB; not worth the DNS latency. The value 7 seen as `TCP.INTERNAL_MAX` (VER TF-TCP-08, DS OI-DS-08) is the same set without the spare; TCP v0.4 and L3 v0.4 already use `N_INT_CONN` = 8 and the old name is retired. | Protocol Stack Engineer confirm; Verification Engineer updates TF-TCP-08 |
| OI-ARCH-24 | Architect default | Energy-Efficient Ethernet tag (VER TF-PHY-01, OI-VER-23). | `FEAT_EEE` is in the canonical list, default off. PHY (10) already specifies EEE behavior and used `FEAT_EEE`; that name is now official. | Hardware Engineer (PHY, MAC) |
| OI-ARCH-25 | Architect default | Feature tags requested by sibling files: `FEAT_FEC` (PHY EN-PHY-071), PFC (VER used unprefixed `PFC`), `FEAT_CUBIC` (TCP OI-TCP-19), and tags implied by earlier optional-feature rulings. | Added to the canonical list in v0.9: `FEAT_FEC` (off, needs `FEAT_10G`), `FEAT_PFC` (off), `FEAT_CUBIC` (off; NewReno is the default), `FEAT_DHCP6` (on), `FEAT_SNTP` (off), `FEAT_CHACHA` (on). Rationale: EN-ARCH-001 requires a tag for every optional feature, and all six are already optional in the owning files. | PHY/MAC (FEC, PFC), VER (rename `PFC`, `DHCP6`), TCP (CUBIC), L3 (DHCPv6, SNTP), TLS/SEC (ChaCha) use the tags |
| OI-ARCH-26 | Architect default | IF-17 timer capacity (TCP OI-TCP-04, L3 OI-L3-16). The earlier fixed `4 x N_SOCKETS` capacity is not a valid bound. | Derived `TMR_CAP` (EN-ARCH-023, EN-IFC-030): sum of per-consumer budgets, 102 at 8/4 (TCP's proposed closed form gives 104, L3's proposed sum 88). Per-consumer budgets for XPT and NET adopted as the owners wrote them; TLS term `2 x N_TLS_SESSIONS + 4` is TCP's proposal and confirmed by the Security Engineer (TLS 30 v0.2; 0 at `N_TLS_SESSIONS` = 0); SCE (4 multiplexed timers, confirmed by SCE 43 EN-SCE-052) and MGT (8, confirmed by MGT 42 Section 12) were Architect defaults; LNK (2 per link, v0.10) is an Architect default. v0.10 total 102 at 8/4. PLT implements the value rounded up to 16 (112 at 8/4, 336 at 64/32): accepted as implementation rounding, because the requirement is >= `TMR_CAP`. | none |
| OI-ARCH-27 | Architect default | DHCPv6 normative strength differed (ARCH SHOULD, L3 EN-L3-420 MUST, REG optional capability bit). | EN-ARCH-026: SHOULD at product level, tag `FEAT_DHCP6` on in v1; L3's MUST behaviors apply when the tag is on; REG `CAP0.DHCPV6` mirrors the tag. All three positions are then consistent. | Protocol Stack Engineer (mark EN-L3-420..425 with `FEAT_DHCP6`), Host SW Interface Engineer (REG) |
| OI-ARCH-28 | Architect default (revised v0.13) | Default packet memory at 8/4 and scaling of fixed pools. | 2 MiB default, unchanged with the packet path: 1,598,138 B required, 23.8% headroom. The 1.5 MiB cost-down is withdrawn for any package that bonds PCIe (25,274 B short) and remains only a MAY for the 144-ball SPI-only package option (EN-ARCH-048): 1.318 MiB without the packet path; 1.472 MiB with `FEAT_PKT_SPI`, 1.8% headroom. TX and CTRL pools scale with `N_SOCKETS`; RX_INGRESS scales with line rate and `N_LINKS`; REASM fixed; PKT_RX/PKT_TX per MEM 13 Section 5.3 (OI-MEM-18 adopted). Cell metadata RAM is 56 KiB at 2 MiB, outside `PKT_MEM_SIZE` (MEM 13, CR-27). | Hardware Engineer (MEM 13) confirm |
| OI-ARCH-29 | RESOLVED (Project Lead, 2026-12-04 19:59 PT), as proposed | Owner and spec file of the packet path. | The Hardware Engineer owns the packet switch (PSW) in MAC (11) Section 12 and the host packet queues in HIF (12). The Host Software Interface Engineer owns the host-visible registers in REG (40) and the netdev driver contract in PKT (44). The LAI contract stays in IFC (Systems Architect). The PROJECT.md module map has a PKT row with this split. A later move of PSW into `spec/14-packet-path.md` is not required for v1. | none |
| OI-ARCH-30 | Architect default | Project Lead's "RX steering in the MAC filter" vs steering above the LAI (PDL-4). | Realized as the link module's address filter (accepts `MAC_dev`, `MAC_host`, multicast) plus the PSW classifier directly above IF-29. In v1 both are in MAC (11) RTL, so the ruling holds physically; logically steering is link-independent. | Project Lead note |
| OI-ARCH-31 | Architect default (item (1) closed in v0.13) | Naming and semantics conflicts between SEC 31 Section 13.2, MAC 11 Section 12 and MEM 13. | (1) Closed: SEC 31 v0.3.3 uses PKT_RX/PKT_TX (IF-16 enum 6/7), matching this file, IFC, MEM, MAC and HIF. (2) Frames for both paths: host copy, not shared cells (D-15); MAC EN-MAC-290 must change (v0.12.2: host flows get physical fragment copies, not the reassembled datagram). (3) SEC EN-SEC-211 "exactly one destination" should read "exactly one destination per copy; a host copy only for frames not classified DEVICE_STACK". (4) SHARED mode: SEC EN-SEC-214 needs a SHARED clause (source IP = shared device address allowed; source port must be host-owned, as MAC 11 `PORT_CHK`); EN-SEC-238..244 cover related controls. (5) Ethertype deny list default 0x8808 and 0x8809: MAC 11 Section 12.7 adds 0x8809. (6) ARP/ND for a device address must not be copied to the host (MAC 11 steps 2-3 classify by target address). (7) Arbitration weights 1-15 (MAC) with SEC's 25% device floor enforced on write. | Hardware Engineer (2, 5, 6, 7); Security Engineer (3, 4 residual) |
| OI-ARCH-32 | RESOLVED (Project Lead, 2026-12-04 19:59 PT; wording updated 20:15 PT, CR-50) | Owner of the future Wi-Fi link module. | After v1: module WIFI, `spec/15-wifi-link.md`, owned by the Hardware Engineer (PDL-4). Security contributes link-security (IF-32). v1 has no Wi-Fi placeholder file and no `spec/15-wifi-link.md`. ARCH Section 13 is the LAI hook: reserved `FEAT_WIFI`, link-type code 1, IF-32, and an IF-29 BFM that exercises the upper layers with a second, non-Ethernet link type (EN-ARCH-027). | Hardware Engineer after v1; Verification Engineer (LAI hook in v1) |
| OI-ARCH-33 | Architect default | `FEAT_L2PT` meaning and REG exposure. | Redefined from "reserved" to "packet path present, on with `FEAT_PCIE`"; REG keeps `CAP_FEAT` bit 7 and its 0x0700-0x07FF range and opcodes 0x90-0x9F; adds per-link link-type and capability records (EN-ARCH-037). | Host SW Interface Engineer (REG 40, MGT 42), Verification Engineer |
| OI-ARCH-34 | Architect default | Neighbor-table size (L3 OI-L3-01: 8 is tight). | EN-ARCH-038: `L3.NBR_MAX` >= max(`N_SOCKETS` + `N_INT_CONN`, 16), 16 at 8/4. | Protocol Stack Engineer adopt |
| OI-ARCH-35 | Architect default (answers MAC OI-MAC-07, HIF OI-HIF-02) | Defaults of the optional packet-path tags. | `FEAT_TSO` on, `FEAT_RSS` on, `FEAT_LRO` off (and disabled at run time when built), `FEAT_PKT_SPI` off. LRO off because it alters frames seen by host bridges and firewalls. The 144-ball SPI-only package (MEM 13 Section 17.2) has no PCIe, so `FEAT_L2PT` is available there only with `FEAT_PKT_SPI`; its data-sheet entry lists the packet path as optional. | Hardware Engineer, DS |
| OI-ARCH-36 | Architect default (answers REG OI-REG-04) | REG sub-states of `READY`. | Adopted as written in REG 40 Section 5.1 (Section 8.3): READY, ENABLING, RUN, DISABLING are sub-states of ARCH `READY`; FW_ACTIVATE is a `BOOT` sub-state; RESETTING is transitional. | none |
| OI-ARCH-37 | Architect default (answers REG OI-REG-17, OI-REG-20, OI-REG-27) | Untagged CAP0 capabilities; CAP_FEAT bit assignment; `FEAT_TLS12`. | External PSK is an optional product feature (TLS 30), so it gets `FEAT_EXT_PSK` (bit 23, on); `CAP0.PSK` mirrors it. Persistent configuration, A/B slots, crash dump, INLINE, SGL and MSIX are implementation capabilities with no tag (confirmed). CAP_FEAT bits follow the tag table column (bits 0-25); bits never move. `FEAT_TLS12` is `[DELETED]`, bit 3 reads 0 and is not reused. | Host SW Interface Engineer (REG 40) |
| OI-ARCH-38 | Architect default | Block name clash: ARCH v0.10 named the packet switch PKT, the module ID of spec/44-packet-driver.md. | Block renamed PSW in v0.11 (no content change); PKT stays the packet driver contract module. IF-25, IF-30 and IF-31 owner block is PSW. | Hardware Engineer (MAC 11 Section 12 wording), Verification Engineer |
| OI-ARCH-39 | OPEN (for Project Lead / Scott) | License for RTL, firmware, ROM source, host software, tools and tests. | The specification is licensed CC BY-SA 4.0 (PDL-16). EN-ARCH-039 requires those other artifacts to be publishable under an open-source license but does not name one; PDL-16 leaves that choice until such content exists. No license is assumed here. | Project Lead, Scott, when the first RTL or firmware is published |
| OI-ARCH-40 | OPEN (for Hardware Engineer) | Default and required 10G attach when `FEAT_10G` is on. | EN-ARCH-044 requires at least one of USXGMII (external multi-rate PHY) and XFI/SFI / 10GBASE-R (SFP+ or 10G PHY). PHY 10 today treats 10GBASE-R as the `10G` mode and USXGMII as SHOULD. Confirm whether both must be built, which is the strap default, and whether a parallel XGMII pin interface is ever needed (ARCH says no in v1). | Hardware Engineer (PHY 10) |
| OI-ARCH-41 | OPEN (for Hardware Engineer) | MDIO IO voltages besides 1.2 V. | A 1.2 V MDIO option is MUST (PDL-12, EN-IFC-038), so a clause 45 10G PHY can attach without an external level shifter. PHY 10 currently lists 1.8 / 2.5 / 3.3 V on `VDDIO_ETH`. Confirm which of those remain required, on the same bank or a second bank, and the default for 1G PHYs. | Hardware Engineer (PHY 10, MEM 13 pinout) |
| OI-ARCH-42 | Architect default | Follow-up in PHY (10) and MEM (13). | PHY (10) is the external-PHY attach and management requirements specification (no integrated PHY language remains; OI-PHY-01, OI-PHY-06 and OI-PHY-08 are closed by PDL-10..12). MEM (13) Section 17 updates the pinout and package: no MDI balls, xMII + MDIO + `PHY_RST_N` / `PHY_INT_N`, optional 1.2 V MDIO bank, board-level PHY power. | Hardware Engineer |
| OI-ARCH-43 | RESOLVED (v0.12.1) | Security controls for `FEAT_SHARED_MAC`. | The Project Lead (2026-12-04 19:59 PT) kept SHARED_MAC as an optional, off-by-default, admin-enabled and lockable mode under `FEAT_SHARED_MAC` (CAP_FEAT bit 25). Security published the mandatory controls as EN-SEC-238..244 (SEC 31 v0.3.3); EN-SEC-235 is deleted and OI-SEC-37 is resolved. ARCH Section 5.6 points to them; in SHARED mode a steering miss is DROP (EN-SEC-240). Shared IP under separate MACs is unchanged (EN-SEC-239). | MAC 11 (`MISS_ACT` DROP in SHARED), REG 40, MGT 42, L3 20, PKT 44 align |
| OI-ARCH-44 | OPEN (for Hardware Engineer) | External DRAM (`FEAT_EXTMEM`, CAP_FEAT bit 26, default off). | Registered in v0.13 to answer MEM OI-MEM-03 and CR-03/CR-13. v1 default and every 1G configuration whose Section 7.6 formula fits the chosen on-chip SRAM (including 1024/256 at 31.25 MiB in a 32 MiB array) do not require DRAM. `FEAT_EXTMEM` is a MAY for builds that exceed the chosen on-chip array, or for a vendor who prefers DRAM. Hardware Engineer specifies the controller, pins, supplies, package balls and which SKUs offer it. | Hardware Engineer (MEM 13) |

---

## 13. Roadmap: Wi-Fi link module (LAI hook)

Scott decided that Wi-Fi is the next module after v1 (PDL-4). The Project Lead assigned it (OI-ARCH-32 resolved,
2026-12-04 19:59 PT; wording 20:15 PT, CR-50) as module WIFI, to be `spec/15-wifi-link.md` after v1, owned by the
Hardware Engineer. Security contributes link-security (IF-32).

v1 carries no Wi-Fi RTL, firmware, or placeholder file: there is no `spec/15-wifi-link.md` in v1. This section is the
LAI hook (module map). v1 carries reserved `FEAT_WIFI` (CAP_FEAT bit 19), link-type code 1, IF-32 `key_lnk`, the LAI
capability, event and power-save fields already on IF-29, and an IF-29 BFM (or stub link-type-1 endpoint) that drives
NET, PSW, MGT and the host APIs with no Ethernet-specific change (EN-ARCH-027). The future Wi-Fi link-module
specification is expected to cover at least:

1. **Radio attach options**: integrated 802.11 MAC/baseband/radio, or an external radio chip on SDIO, SPI, PCIe or USB, with the
   split of 802.11 MAC functions (full MAC in the radio vs soft MAC in the device), firmware download and the bus security of an
   external chip.
2. **Frame conversion**: 802.11 data frames to and from Ethernet II at the LAI (802.1H / RFC 1042 LLC-SNAP), A-MSDU and A-MPDU,
   QoS (WMM access categories from DSCP/PCP), 4-address mode if bridging is ever needed, and the MTU it reports.
3. **Security**: WPA2-Personal, WPA3-Personal (SAE, H2E), WPA2/3-Enterprise (802.1X/EAP-TLS reusing the TLS engine and trust
   stores), PMF (802.11w), OWE; the 4-way and group handshakes; where the supplicant runs; PMK/PTK/GTK/IGTK only in KEY and the
   link module over IF-32 (EN-ARCH-029); the cipher engines (CCMP-128, GCMP-256, BIP) and whether they live in CRY or in the
   module.
4. **Connection management**: scan, network selection, association, roaming (802.11r/k/v), and the LAI events for each. It must
   say how NET treats roaming (keep addresses, re-run DAD and DHCP confirm on a BSS change, no impact on TCP/TLS sessions).
5. **Power save**: legacy PS, U-APSD, TWT, DTIM and beacon handling, and the LAI `ps_state` / `ps_hint` behavior, including the
   effect on TCP timers and on the packet path (frames held while dozing).
6. **Regulatory**: country and regulatory domain, channel and power limits, DFS, the required persistent configuration, and
   certification needs (radio equipment rules in addition to CRA).
7. **Coexistence**: with Bluetooth or other radios (PTA signals), and with an Ethernet link when `N_LINKS` > 1 (link selection,
   failover and steering per link).
8. **Steering on Wi-Fi**: how `MAC_host` is supported (multiple station addresses, or SHARED mode only, reported in
   `link_caps`), and multicast and broadcast behavior on Wi-Fi.
9. **Host-visible additions**: the Wi-Fi command range and capability bits (EN-ARCH-037), with no change to the link-independent
   registers.
10. **Sizing and timers**: Wi-Fi RX_INGRESS and aggregation buffers, its `TMR_LNK` budget (scan, beacon loss, SA query,
    roaming, handshakes), CPU load, and the effect on the Section 7.6 tables.
11. **Verification**: an 802.11 BFM behind the LAI, and the proof that the upper layers need no change (EN-ARCH-027).
