# 50 - Verification Plan, Test Harness Architecture, and Conformance Matrix (VER)

| Module | VER | Version | 0.12 | Status | Draft | Owner | Verification Engineer | Depends on | ARCH, IFC, PHY, MAC, HIF, MEM, L3, TCP, TLS, SEC, REG, API, MGT, SCE, DS, PKT |

This document is **specification only**. It contains no source code in any language. Harness behavior is
described with tables, pseudocode, IDL-style signatures, and Mermaid diagrams, as allowed by the charter
(PROJECT.md). Keywords MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are used as defined in RFC 2119 and
RFC 8174. Every MUST, SHOULD, and MAY in this document that carries a requirement ID is written in the
charter list format: `- **EN-VER-NNN** [MUST|SHOULD|MAY] <text>`. A requirement that applies only when an
optional feature is built adds the tag right after the level, without backticks (PROJECT.md):
`- **EN-VER-NNN** [MUST] [FEAT_X] <text>`. Requirement IDs are never reused; a
deleted requirement stays as `- **EN-VER-NNN** [DELETED] <reason>`.

Revision 0.12 rebases VER on ARCH/IFC v0.13.1 (landed 2026-12-04 20:28 PT; every item below was checked against the
files on disk first and all six matched). (1) EN-ARCH-024 is now MUST (PDL-14): ML-DSA-65 verification, hybrid
ECDSA P-384 + ML-DSA-65 at every boot stage, LMS not in v1, `FEAT_PQ_SIG` always on (bit 22). EN-VER-129 is
rebased onto EN-ARCH-024 and EN-VER-134 adds per-stage coverage (7 stages x 6 negative cases, CG-BOOT-01).
OI-VER-34 and TF-ARCH-09 are closed. (2) EN-ARCH-048 (§3.3, [MAY]) defines the 144-ball SPI-only package of the same
die; tags and `CAP_FEAT` describe the shipped part: `FEAT_PCIE` reads 0 and `FEAT_L2PT` follows `FEAT_PKT_SPI`.
EN-VER-130 and EN-VER-131 are unblocked and cite it; OI-VER-35 and TF-ARCH-10 are closed. I also corrected an
error of v0.11: `FEAT_ZCOPY` is reserved and reads 0 on every v1 part, not only on the SPI-only package.
(3) `TMR_CAP` maximum is 5,190 at 1024/1024 (PLT 5,200) and 3,654 at 1024/256 (PLT 3,664); §10.6 and the min and
max points are updated and TF-ARCH-08 is closed. (4) EN-ARCH-046 (wipe on ownership transfer, PDL-13) is covered
by EN-VER-135 (zeroization, power loss mid-transfer, nothing readable afterwards), mapped to EN-VER-105, SV-29 and
EN-SEC-160..167; EN-ARCH-047 (whole-chip FIPS boundary, PDL-15) is covered by EN-VER-136, linked to §15.6 and
EN-SEC-199. SEC does not specify the end state after power loss mid-claim, so that oracle is VER's invariant
(OI-VER-36, TF-SEC-11). (5) New tags `FEAT_EXTMEM` (bit 26, off), `FEAT_RSA_SIGN` (bit 27, off) and reserved
`FEAT_EARLY_DATA` (bit 28, reads 0) are in the §13.7 list and in the readback test EN-VER-137 (every `CAP_FEAT`
bit, reserved and unassigned bits read 0); EN-VER-114 and EN-VER-132 are extended. REG 40 v0.6.1 does not yet
define bits 26-28 (TF-REG-07). (6) The IFC v0.13 common types (`BufRef`, `LaiTxDone`/`TxDone`, `LinkEvt`,
`LinkCfg`, `FilterEntry`, `SteerEntry`, `SteerPolicy`, `SteerAction`) are covered in new §5.12.3 by EN-VER-138
(BFM, monitor and scoreboard coverage), EN-VER-139 (the `want_ts` 64-bit timestamp check) and EN-VER-140 (the
steering DROP action). IFC leaves some type behavior open (TF-IFC-06, TF-IFC-07, OI-VER-37). The stale
"BFM is `blocked-spec`" sentence of EN-VER-093 is removed. New IDs EN-VER-134..140; next free are EN-VER-141 and
SV-43. The tracer `gen_matrix.py` and Appendix A are refreshed.

Revision 0.11 applies the Systems Architect consistency report
(`/workspace/eithernet/reports/consistency-2026-12-04.md`, CR-44, CR-45, CR-46) and the CR-23 and CR-48
test asks. Each claim was checked against the current sibling files first (ARCH and IFC are v0.12.2 on
disk). (1) CR-44 is confirmed: `TMR_CAP` is derived and is 102 at the default 8/4 build (ARCH §7.5, EN-ARCH-023
closed form; 100 was the v0.9 value). EN-VER-074, EN-VER-075, §10, §10.6, TF-DS-01, OI-VER-29, CG-CAP-01 and the
matrix rows are corrected. Sweep values come from the closed form (78 at 4/0, 90 at 4/4, 102 at 8/4); because
PLT rounds the capacity up to a multiple of 16 (ARCH OI-ARCH-26), no test may assert refusal at `TMR_CAP` + 1.
ARCH's own range-maximum row (3,654 at 1024/256) is inconsistent with its `N_TLS_SESSIONS` range (the closed form
gives 5,190 at 1024/1024): TF-ARCH-08. (2) CR-45 is confirmed in part: the live `L2_HOST` text in EN-VER-088 and
EN-VER-091 now names the PKT_RX/PKT_TX pools. VER's own prose has no live IF-03 reference (only retirement
notes); the IF-03 text in Appendix A is quoted from MAC 11 and MEM 13, which still use the retired name
(TF-MAC-05, TF-MEM-04), so the tracer now annotates each such row with its IF-29/IF-30 successor. The IF-01/IF-02
BFM note cites IFC v0.12.2. (3) CR-46: SV-01 cites EN-TLS-216/217 (EN-TLS-005 is [DELETED]). (4) New tests:
EN-VER-129 and SV-42 (`FEAT_PQ_SIG` always on; a bad ML-DSA-65 component fails image verification; written to SEC
EN-SEC-168 [MUST] and the PDL because ARCH §2 still says SHOULD until ARCH v0.13 lands, OI-VER-34, TF-ARCH-09);
EN-VER-130 and EN-VER-131 (a package axis `PKG` and the SPI-only package option; ARCH does not yet define the
option, so expected values that ARCH does not state are proposals and `blocked-spec`, OI-VER-35, TF-ARCH-10);
EN-VER-132 (tests for tagged requirements are gated by the tag, `n/a-tag` when off); EN-VER-133 (the tracer parses
the tag slot of the PROJECT.md markup, adds a Gate column to Appendix A and counts gated rows). EN-VER-051,
§1.4, §12.2 and §13.7 describe the tag slot. The tracer `gen_matrix.py` has been updated and Appendix A
re-generated.

Revision 0.10.1 applies the Project Lead ruling on TF-PKT-06 / OI-PKT-06: no reference Linux netdev
driver is a v1 deliverable (the project is spec-only). EN-VER-085 is kept and restated as a driver
conformance suite that any driver written from PKT (44) MUST pass against DEMU (and on silicon when
run); the suite is specified here and executed by whoever implements a driver later. TF-PKT-06 is
closed. The Security decisions (wipe on ownership transfer, hybrid firmware-signing MUST, whole-chip
FIPS boundary) are recorded in the PDL; OI-VER-33 remains closed against SEC §17.1.

Revision 0.10 retraces L3/TCP v0.7.1. TF-API-08 is closed (EN-TCP-591 / EN-VER-127: `IPV6_V6ONLY`
defaults to 1, may change to 0 only before bind, refused after bind). TF-L3-08 and OI-L3-27 are
resolved: unmatched unicast always DROPs (EN-L3-660), consistent with EN-SEC-240 and EN-VER-086.
TF-MGT-03 is narrowed: snapshot layouts in L3 §17.13 and TCP §18.4 (`rec_ver`/`rec_size`) are
traced (EN-L3-651, EN-TCP-592, EN-VER-128); encoding remains pending Host SW (OI-L3-28 / OI-TCP-24).
EN-VER-115 maps NET 0x1001-0x1019 and XPT 0x1101-0x1114. EN-L3-644 and EN-L3-646 are linked to the
SHARED-mode tests (EN-VER-120).

Revision 0.9 folds ARCH/IFC v0.12 (external PHY attach EN-ARCH-044, timestamp hooks EN-ARCH-045,
`FEAT_PTP` reserved bit 24, `FEAT_SHARED_MAC` bit 25 default off, IF-01/IF-02 v0.2, EN-IFC-038) and
TLS/SEC v0.3.3 (FIPS declaration in SEC §17.1 closes OI-VER-33; EN-SEC-044 closes TF-API-07;
EN-TLS-225/226, EN-MGT-033, hybrid P-384 + ML-DSA-65 signatures, TFO uncoupled from 0-RTT,
EN-SEC-238..244 / T41). New tests EN-VER-116..126, SV-40 and SV-41. PHY tests are revised for an
external PHY; in-device SerDes/PCS remain only where PHY 10 still specifies them.

Revision 0.8 adds the Section 16.1 review of PKT (44) v0.1 (TF-PKT-01..07), cites landed
`EN-PKT-001`..`031` in Section 5.11, EN-VER-081..091 and SV-24..27, and folds ARCH/IFC v0.11 and
L3/TCP v0.6. Packet-path and LAI names are re-keyed to the Architect's IDs (IF-25 `l2pt` PSW<->HIF,
IF-29 LAI, IF-30 `pkt_net`, IF-31 `steer`, IF-28 `sec_ctl`; IF-03 retired; IF-32 reserved;
`EN-ARCH-027`..`043`, `EN-IFC-031`..`037`). OI-VER-30 and OI-VER-32 are closed; the `DropCode` enum
(IFC §3.12, EN-IFC-036) closes the drop-enum residual of OI-VER-05 and TF-MAC-03. EN-VER-086 is
aligned to L3 §17.8 miss actions and OI-L3-27 is closed from VER's side; EN-L3-638/639/640 trace to
EN-VER-086/087/088. Appendix A methods follow L3/TCP v0.6 *Verify:* lines (EN-L3-021 is BLK P-SIM +
A; bound IDs are A + T at bound and bound+1). TF-TCP-09 and TF-TCP-11 are closed. Project Lead
rulings in this revision: PM-01..13 and API (41) §9.6 budgets are adopted as v1 spec targets
(revisable) and OI-VER-11, OI-VER-17 and TF-API-05 are closed; lab equipment and side-channel lab
funding move to the non-normative program-dependency list (Section 17.1) and OI-VER-21 and
OI-VER-22 are closed for spec purposes; EN-VER-088 fairness is adopted (consistent with EN-MAC-304)
and TF-MAC-02 is closed from VER's side; OI-VER-33 stays with Security (Project Lead is asking them).

Revision 0.7 folds in TLS/SEC v0.2.1 (0-RTT not in v1: EN-TLS-070/175, deleted EN-TLS-074 and
EN-TLS-133 mappings obsolete; key-slot exhaustion rebased to EN-SEC-032; TEST_INJECT class N/S
split accepted as EN-REG-126), maps DFT hooks to the Hardware Engineer's IDs and closes or narrows
the corresponding OIs, closes TF-PHY-02/03/06, answers OI-PHY-11/15, OI-MAC-11 and OI-HIF-10, and
adds the Section 16.1 review of MAC, HIF and MEM.

Revision 0.6 adds the Link Abstraction Interface (LAI) conformance suite (Section 5.12,
EN-VER-093..099, CS-LAI, CG-LAI-01, OI-VER-32), the pending Section 16.1 review of API (41) and
MGT (42), and a retrace of TLS (30) v0.2 and SEC (31) v0.2. TLS 1.2 is removed (Scott): `FEAT_TLS12`
and CS-TLS12 are retired and those IDs are never reused; EN-TLS-216/217 and hybrid X25519MLKEM768
(EN-VER-100..103) are added. Firmware is signed, not encrypted (EN-VER-104). CRA evidence and a
FIPS 140-3-ready (not certified) plan are in Sections 15.5 and 15.6. Open tooling is preferred
(EN-VER-108). Threat IDs T1..T39 are mapped (OI-VER-15 closed); IF-11 observability is settled
(OI-VER-27 closed); TF-TLS-01, TF-TLS-03 and TF-SEC-07 are closed; TF-TLS-02 is obsolete. ARCH/IFC
v0.10 is expected to assign packet-path and LAI IDs; provisional `EN-PKT-*` / `IF-PKT` /
`EN-LAI-*` / `IF-LAI` names are kept, with `FEAT_PKT_SPI` and `N_LINKS` as axes and
`FEAT_TSO` / `FEAT_RSS` / `FEAT_LRO` feature gates (OI-VER-31 narrowed).

Revision 0.5 adds verification of the v1 **L2 packet interface** (raw frames for a Linux-style
netdev driver) that runs alongside the socket path (Scott, relayed by Project Lead). The packet-path
harness, coexistence and isolation tests, SV-24..27, TOPO-9 and TOPO-10, covergroup CG-PKT-01, and
placeholder matrix rows are in Sections 5.11, 7.9, 11.3, 12.5 and 15.2 (EN-VER-081..092). The
interface has not yet landed in ARCH/IFC (those files still record `FEAT_L2PT` / IF-25 as reserved
and out of v1); tests that depend on the owner contract are `blocked-spec` pending OI-VER-30 and
OI-VER-31. Capacity defaults remain `N_SOCKETS` = 8 and `N_TLS_SESSIONS` = 4; both host transports
stay in scope.

Revision 0.4 rebased every default-dependent test, performance target, stress/exhaustion case and
coverage bin to the ARCH v0.9 defaults `N_SOCKETS` = 8, `N_TLS_SESSIONS` = 4, `PKT_MEM_SIZE` = 2 MiB
and `TMR_CAP` = 100 (Scott, 2026-12-04 19:14 PT, America/Los_Angeles; `TMR_CAP` has been derived and 102 since ARCH v0.10, see Revision 0.11). EN-ARCH-004 traffic mixes are
parametric on `N_SOCKETS` / `N_TLS_SESSIONS` (Section 10.3). v1 keeps both PCIe and SPI/QSPI host
transports (EN-ARCH-015); those suites, topologies and the smoke tier run on both, with per-transport
PERF targets at SPI/QSPI 50 MHz. The parameter sweep (min / default / max builds, plus runtime
N-1/N/N+1) is in Section 10.6 (EN-VER-074..080, CG-CAP-01). ARCH Section 2 now includes `FEAT_FEC`,
`FEAT_PFC`, `FEAT_CUBIC`, `FEAT_DHCP6`, `FEAT_SNTP` and `FEAT_CHACHA`; unprefixed `PFC` and `DHCP6`
are retired. TF-DS-01, TF-DS-02 and OI-VER-29 are closed against ARCH v0.9. L3/TCP v0.4 findings
TF-L3-01..07 and TF-TCP-01..08, TF-TCP-10 are resolved. Generic L3/TCP *Verify:* refinements are in
`/workspace/eithernet-ver-work/l3-tcp-verify-refinements.md`. Sibling state is in Section 16.2 and Appendix A.

---

## 1. Scope and purpose

### 1.1 What this document defines

1. The **verification strategy** for Eithernet: the verification levels, what each level proves, and entry and
   exit criteria for each level.
2. The **harness architecture** for each level: components, how they connect, and the transaction model.
   It is detailed enough for a team or a generator to build the harness from this document plus the
   interface definitions in IFC (01) and the register map in REG (40).
3. **Reference test topologies** (TOPO-1 to TOPO-10) with their equipment and software. TOPO-9 and TOPO-10 cover the L2 packet (netdev) path.
4. **Design-for-test (DFT) and design-for-verification asks** on the other modules. These are proposals
   to their owners, recorded as open issues.
5. The **coverage model**: requirement, functional, structural, and protocol-state coverage, with numeric
   closure targets.
6. The **conformance matrix** format and its maintenance rules. Every MUST in every module maps to at least
   one verification item.
7. The **test ID scheme**, the test case template, reference models and golden vectors, regression tiers,
   CI gating, defect tracking, and sign-off.
8. A **testability review checklist** applied to every module, with findings.

### 1.2 What this document does not define

- The functional behavior of the device. That belongs to the module owners. VER verifies against their
  requirements and does not restate them.
- Product-qualification testing (EMC, safety, thermal, regulatory). Section 14.6 lists it as an interface
  to an external process only.
- The choice of simulator, emulator, or test framework vendor. The harness is defined in tool-neutral terms.
  Any toolchain that meets the requirements in this document is conformant.

### 1.3 Device under test (DUT) summary and VER's position

Eithernet is a NIC-class edge Ethernet device. It terminates TCP/IP and TLS on the device and exposes an
L4 socket API to an embedded or PC host over PCIe or SPI/QSPI. v1 also exposes an L2 packet interface
(raw frames for a Linux-style netdev driver) that runs alongside the socket path (Section 5.11). **ARCH (00) Section 3 is authoritative**
for the block decomposition, the block diagram, and the hardware/firmware partition. VER uses ARCH's
fourteen block names and IFC's interface IDs without change:

| ARCH block | Module (file) | VER block testbench |
|------------|---------------|---------------------|
| PHY | PHY (10) | TB-PHY |
| MAC | MAC (11) | TB-MAC |
| HIF | HIF (12) | TB-HIF |
| PBM | MEM (13) | TB-PBM |
| PLT | MEM (13) | TB-PLT |
| NET | L3 (20) | TB-NET |
| XPT | TCP (21) | TB-XPT |
| TLS | TLS (30) | TB-TLS |
| CRY | SEC (31) | TB-CRY |
| KEY | SEC (31) | TB-KEY |
| BOOT | SEC (31) | TB-BOOT |
| SCE | SCE (43) | TB-SCE |
| REG | REG (40) | TB-REG |
| MGT | MGT (42) | TB-MGT |

Internal interfaces are the IFC (01) v0.12 catalog: IF-01..IF-32. IF-01 v0.2 is the on-die xMII
attach (RGMII v2.0 and SGMII are MUST) and IF-02 v0.2 is the MDIO master to an external PHY
(EN-ARCH-044, EN-IFC-038). IF-25 `l2pt` is active (PSW <-> HIF, `FEAT_L2PT`). IF-29 is the Link
Abstraction Interface (`lai`); IF-30 `pkt_net` and IF-31 `steer` complete the packet path; IF-03
`mac_net` is retired. IF-28 `sec_ctl` is new; IF-32 `key_lnk` is reserved (`FEAT_WIFI`).
`FEAT_PTP` (bit 24) is reserved; `FEAT_SHARED_MAC` (bit 25) is optional and default off. The
packet-driver contract is
PKT (44) v0.1 (`EN-PKT-001`..`031`). `link_id` is carried on every link-facing interface
(EN-ARCH-028). External interfaces are X-01..X-07 (ARCH Section 3.3). The diagram below is a VER
**view** of ARCH Section 3.1. It shows where the harness attaches; it is not a separate architecture.

```mermaid
flowchart LR
  subgraph Host["Host (X-03/X-04): real SW or host model"]
    APP[App / HDRV test driver] --> LIB[Socket library] --> DRV[Host driver]
  end
  DRV <-->|X-02 PCIe or SPI/QSPI| HIF
  subgraph DUT["Eithernet device (ARCH 3.1)"]
    HIF -- IF-13 --- SCE
    HIF -- IF-14 --- REG
    REG -- IF-15 --- MGT
    SCE -- IF-08 --- TLS
    SCE -- IF-07 --- XPT
    SCE -- IF-05 --- NET
    TLS -- IF-07 --- XPT
    XPT -- IF-04 --- NET
    NET -- IF-30 --- PSW
    PSW -- IF-29 --- MAC
    PSW -- IF-25 --- HIF
    MAC -- IF-01 --- PHY
    MGT -- IF-02 --- PHY
    MGT -- IF-06 --- NET
    TLS -- IF-09 --- CRY
    TLS -- IF-10 --- KEY
    KEY -- IF-11 --- CRY
    BOOT -- IF-22 --- PLT
    PBM[(PBM)]
  end
  PHY <-->|X-01 xMII+MDIO| EXTPHY[External PHY or PHY BFM]
  EXTPHY <-->|MDI| LINK[Link model / NIM / peers]
  MON{{VER passive monitors on every IF-NN - EN-IFC-023}} -.-> DUT
  TRC{{IF-20 trace - owner MGT}} -.-> MON
  TM{{ARCH test mode (only in lifecycle TEST): IF-12 tm_seed/tm_reseed/tm_status, IF-17 tm_scale/tm_warp/tm_freeze}} -.-> DUT
```

- **EN-VER-067** [MUST] VER MUST NOT own, drive, or require any device interface in a production build. The harness observes every IFC interface through passive monitors (EN-IFC-023), the IF-20 `trace` stream (owned by MGT), and external interfaces X-01..X-07. It controls the device only through (a) the external interfaces, as a host or a network peer would, (b) always-available Class-MGT diagnostics (Section 9.2.2), and (c) the Class-TM operations that their owners define, used only while ARCH test mode is active: IF-12 `tm_seed`, `tm_reseed` and `tm_status` (owner CRY, Security Engineer) and IF-17 `tm_scale`, `tm_warp` and `tm_freeze` (owner PLT, Hardware Engineer). At BLK level, and only there, harness agents also play the role of a missing neighbor block (active initiator/responder) on the block's interfaces.


Platform-service interfaces used by many blocks (IF-12, IF-16, IF-17, IF-18, IF-19, IF-20, IF-21, IF-23,
IF-24, IF-26, IF-27) are instantiated in every block testbench that consumes them (EN-VER-013).

### 1.4 Normative conventions used here

- **DUT** means the unit being verified at a given level: a block, the full device, or the device plus
  firmware.
- **Harness** means everything that is not the DUT.
- **Test** means an executable verification item with a VT ID (Section 13.1).
- A requirement is **covered** when at least one passing verification item traces to it in the conformance
  matrix (Section 12) and the method agreed for it (T/A/I/D) is complete.
- A **gated** requirement carries a feature tag after its level (`[MUST] [FEAT_X]`, PROJECT.md). It applies
  only to builds with the tag on, and its tests are `n/a-tag` otherwise (EN-VER-132).

---

## 2. References

| Ref | Document | Used for |
|-----|----------|----------|
| [RFC2119], [RFC8174] | Requirement keywords | Normative language |
| [IEEE802.3] | Ethernet (Clauses 22/45 MDIO, 36 1000BASE-X / SGMII PCS, 49 10GBASE-R; PAUSE Annex 31B). Clause 40 1000BASE-T applies to the external PHY partner, not to the DUT | PHY/MAC/attach conformance |
| [IEEE802.1Q] | VLAN tagging, PCP; 802.1Qbb PFC if supported | MAC conformance |
| [RFC791], [RFC792], [RFC826], [RFC1122], [RFC1191], [RFC1812 s4 subset] | IPv4, ICMP, ARP, host requirements, PMTUD | L3 |
| [RFC8200], [RFC4443], [RFC4861], [RFC4862], [RFC8201], [RFC4291], [RFC7217] | IPv6, ICMPv6, ND, SLAAC, PMTUD v6, addressing | L3 |
| [RFC2131], [RFC2132], [RFC8415] | DHCPv4, options, DHCPv6 | L3 |
| [RFC1034], [RFC1035], [RFC3596], [RFC6891] | DNS resolver, AAAA, EDNS(0) | L3 |
| [RFC9293], [RFC7323], [RFC2018], [RFC6582], [RFC5681], [RFC6298], [RFC6928], [RFC8985], [RFC5961], [RFC6528], [RFC7413 if supported], [RFC9438] | TCP core, window scale/timestamps, SACK, NewReno, congestion control, RTO, IW10, RACK-TLP, blind attacks, ISN, TFO, CUBIC | TCP |
| [RFC768], [RFC8085] | UDP and UDP usage | TCP (UDP part) |
| [RFC8446], [RFC8448] | TLS 1.3 and its example handshake traces | TLS |
| [RFC5246], [RFC7627], [RFC5746] | TLS 1.2 (retired in v1; IDs not reused). ChaCha20-Poly1305 for TLS 1.3 is `FEAT_CHACHA` ([RFC7905]) | TLS (historical) |
| [RFC5280], [RFC6960], [RFC6066] | X.509 path validation, OCSP, TLS extensions (SNI, max_fragment_length) | TLS/SEC |
| [FIPS197], [SP800-38D], [RFC8439], [FIPS180-4], [FIPS186-5], [RFC7748], [RFC8032], [RFC5869], [SP800-90A/B], [SP800-22] | AES, GCM, ChaCha20-Poly1305, SHA-2, ECDSA, X25519, Ed25519, HKDF, DRBG/entropy, RNG statistics | SEC |
| [NIST-CAVP] / [ACVP] | Crypto algorithm validation vectors | SEC golden vectors |
| [Wycheproof] | Crypto edge-case vectors | SEC/TLS negative tests |
| [RFC2544], [RFC6349], [RFC3511] | Benchmarking methodology: throughput, latency, frame loss, back-to-back; TCP throughput; connection-rate benchmarking | Performance |
| [RFC4814] | Benchmarking hash and stream independence | Performance |
| [UNH-IOL] | Interop test suites (Ethernet, IPv6 Ready Logo phase-2 test specs) | Conformance input |
| [TLS-Anvil], [tlsfuzzer], [BoGo] | TLS conformance and negative-test suites | TLS conformance |
| PROJECT.md | Charter | Rules |
| 00-architecture.md ... 42-management.md | Sibling module specs | Trace targets |

Where a listed RFC is optional in the product (`FEAT_TFO`, `FEAT_10G`, `FEAT_PFC`, `FEAT_FEC`,
`FEAT_CUBIC`, `FEAT_SNTP`, `FEAT_CHACHA`), the matching tests apply only
when the feature is enabled in the build configuration (Section 13.7, feature tags).

---

## 3. Terminology

ARCH (00) Section 11 owns the project glossary, and VER uses it: block, binding, buffer handle, credit,
`conn_id`/`sess_id`/`sock_id`/`key_h`, fast/slow path, exception channel, feature tag, build configuration,
drop point, poisoned descriptor, SQ/CQ, doorbell. The terms below are VER-specific additions.

| Term | Meaning in VER |
|------|----------------|
| BFM | Bus functional model. A harness component that drives or observes one interface at the transaction level and handles its pin/handshake protocol. |
| Agent | A bundle of driver, monitor, sequencer, and configuration for one interface instance. It is *active* (drives) or *passive* (only observes). |
| Driver | Turns abstract transactions into interface-protocol activity. |
| Monitor | Rebuilds transactions from interface activity and publishes them to subscribers. It never drives. |
| Sequencer / stimulus generator | Produces transaction streams under constraints, either directed or constrained-random. |
| Scoreboard | Compares DUT-observed transactions with reference-model predictions. |
| Reference model (RM) | An untimed or loosely-timed executable model of the intended behavior, built from the spec. It is never derived from the RTL or firmware under test. |
| Checker / assertion | A temporal property checked continuously on an interface or in a block. |
| Golden vector | A stimulus and expected-response pair from an authoritative external source (RFC, NIST, Wycheproof) or a frozen, reviewed capture. |
| Peer | An external network endpoint (host stack, TLS library, switch) in a topology. |
| NIM | Network impairment model. Programmable loss, reorder, duplication, delay, corruption, and rate limiting between the DUT and peers (Section 6). |
| Host model | A harness component that stands in for the host CPU, memory, and bus (PCIe root complex or SPI master) at device level. |
| Device emulator (DEMU) | A software model of the device that exposes the REG/HIF contract to the real host driver and socket library (Section 5.4). |
| Feature tag | A label for an optional feature from the ARCH Section 2 list (`FEAT_10G`, `FEAT_PCIE`, `FEAT_QSPI`, `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_L2PT`, `FEAT_ZCOPY`, `FEAT_FEC`, `FEAT_PFC`, `FEAT_CUBIC`, `FEAT_DHCP6`, `FEAT_SNTP`, `FEAT_CHACHA`). Expected in ARCH/IFC v0.10, and used already as gates or axes: `FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO`, `FEAT_PKT_SPI`, and reserved `FEAT_WIFI`. `FEAT_TLS12` is retired (TLS 1.3 only; the ID is never reused). Provisional packet-path and LAI names stay until v0.10 (OI-VER-30, OI-VER-32). It gates which tests apply. |
| Build configuration | The set of feature tags and numeric parameters (queue counts, connection-table size) for a DUT build. |
| Seed | The 64-bit value that fully determines one run's random stimulus. |
| Lifecycle `TEST` | The SEC (31) factory lifecycle state. It is the *prerequisite* for ARCH test mode, not a synonym for it (Section 9.1). |
| ARCH test mode | The runtime DFT state defined by EN-ARCH-014 / EN-ARCH-020 and gated by EN-IFC-029. It may be entered only while the device is in lifecycle `TEST`, via the Security Engineer's procedure. Leaving `TEST` forces it off; it is unavailable in every later lifecycle state. IF-12/IF-17 `tm_*` operations and secret-exposing injection require it to be active. Loopbacks, counters, and secret-free snapshots are not test mode and are available in every operational lifecycle state via MGT. |

---

## 4. Verification strategy

### 4.1 Principles

1. **Requirement-driven.** Every normative MUST in every module is a verification obligation. Coverage of
   requirements is measured, not assumed.
2. **Interface-first.** Blocks are verified against their IFC interface contracts, in isolation, before
   integration. The same interface BFMs are reused at every level where that interface is visible.
3. **Independent reference.** Reference models and expected results come from the specification and from
   external authorities (RFCs, NIST, interop peers). They never come from the implementation under test.
4. **Layered confidence.** Each level proves something the level below cannot: integration, real
   timing, real peers, real silicon.
5. **Reproducibility.** Every failing run can be reproduced bit-exactly from its recorded seed, build ID,
   configuration, and harness version.
6. **Shift-left for host software.** The host driver and socket library are verified against a device
   emulator long before silicon, against the same REG/HIF contract the hardware implements.
7. **Security is verified adversarially.** Negative, fuzz, and fault-injection tests are first-class.
   They are not run only at the end.

### 4.2 Verification levels

| Level code | Name | DUT | Primary purpose | Section |
|-----------|------|-----|-----------------|---------|
| STA | Static and analysis | Spec, RTL, firmware, host SW (no execution) | Lint, CDC/RDC, formal properties, spec inspection, register-map consistency, analysis-method requirements | 5.1 |
| BLK | Block level | One block (RTL or firmware component) | Interface-contract and functional correctness of each block | 5.2 |
| DEV | Device level | Full device RTL + firmware (simulation, emulation, or FPGA prototype) | Integration, end-to-end data paths, reset/power, cross-block flows | 5.3 |
| HDRV | Host driver / socket library | Host driver + socket library | API semantics, REG/HIF contract use, error handling, portability | 5.4 |
| CONF | Network conformance | Device (DEV platform, FPGA, or silicon) | Protocol conformance to RFCs and IEEE 802.3 | 5.5 |
| IOP | Interoperability | Device + host SW | Interworking with real stacks, TLS libraries, and switches | 5.6 |
| FI | Fault injection | Any level | Robustness and error-path behavior under injected faults | 5.7 |
| PERF | Performance, stress, soak | Device + host SW | Throughput, latency, scale, long-duration stability | 5.8 |
| SEC | Security verification | Any level | Threat-model mitigations, negative and adversarial testing | 5.9 |
| PSI | Post-silicon / bring-up | Silicon + board + host SW | Silicon validation, bring-up hooks, correlation with pre-silicon | 5.10 |

- **EN-VER-001** [MUST] The verification program MUST execute each level in the table above for every product build configuration that is released, unless a level is explicitly waived in the sign-off record (Section 13.10) with the Project Lead's approval.


- **EN-VER-002** [MUST] Every verification item MUST belong to exactly one level and MUST carry that level's code in its test ID (Section 13.1).


### 4.3 Level flow

```mermaid
flowchart TB
  STA[STA: static/formal/inspection] --> BLK[BLK: block testbenches]
  BLK --> DEV[DEV: full-device sim/emulation/FPGA]
  DEMU[Device emulator from REG/HIF spec] --> HDRV[HDRV: driver + socket library]
  DEV --> CONF[CONF: protocol conformance]
  HDRV --> IOP
  DEV --> IOP[IOP: interop peers]
  CONF --> PERF[PERF: performance/stress/soak]
  IOP --> PERF
  FI[FI: fault injection] -.applies at.-> BLK & DEV & HDRV & CONF
  SECV[SEC: security tests] -.applies at.-> BLK & DEV & CONF & PSI
  PERF --> PSI[PSI: post-silicon bring-up and validation]
  CONF --> PSI
  IOP --> PSI
  HDRV -->|driver swapped from DEMU to DEV/FPGA/silicon| DEV
```

HDRV runs in parallel with BLK/DEV, because the device emulator is built from the REG/HIF/API
specifications. Once a DEV platform (emulation or FPGA) is available, the same HDRV tests are re-run
against it (Section 5.4.5). That is the hardware/software contract cross-check.

### 4.4 Execution platforms

| Platform code | Description | Levels served | Notes |
|---------------|-------------|---------------|-------|
| P-SIM | Event-driven RTL simulation with transaction-level harness | BLK, DEV, FI | Full visibility; slowest |
| P-FORM | Formal property checking | STA, BLK | Bounded or full proofs on control logic, arbiters, FIFOs, descriptor rings |
| P-EMU | Hardware emulation / acceleration with transactors | DEV, CONF, FI, SEC | Same harness transactors as P-SIM |
| P-FPGA | FPGA prototype on a board with a real PHY or SerDes, and PCIe/SPI to a real host | DEV, HDRV, CONF, IOP, FI, PERF (scaled) | Real network peers |
| P-DEMU | Software device emulator (Section 5.4) | HDRV | Runs on a standard host OS |
| P-SIL | Silicon on an evaluation board | CONF, IOP, PERF, SEC, PSI | Final authority for PERF numbers |

- **EN-VER-003** [MUST] Every harness component that interacts with the DUT through an IFC-defined interface MUST be usable unchanged (same transaction types, same checks) on P-SIM and P-EMU. Only the signal-level adapter layer may differ.


### 4.5 Entry and exit criteria per level

- **EN-VER-004** [MUST] A level MUST NOT be declared started for a block or feature until its entry criteria in the table below are met, and MUST NOT be declared complete until all its exit criteria are met or waived in the sign-off record.


| Level | Entry criteria | Exit criteria (all required) |
|-------|----------------|------------------------------|
| STA | Module spec at Draft status; RTL/firmware compiles | 0 unwaived lint errors; 0 unwaived CDC/RDC violations; all formal properties listed for the block proven or bounded to the agreed depth (>= 2x the longest pipeline/ring wrap); all A and I-method requirements have a signed analysis/inspection record |
| BLK | IFC interface definitions for the block are stable (no open OIs that change signals/transactions); block spec requirements have IDs; BFMs for all of the block's interfaces exist | 100% of the block's MUST requirements have >=1 passing test or completed A/I record; functional coverage >= closure target (Section 11.6); code coverage >= targets; 0 open Sev-1/Sev-2 defects; nightly BLK regression pass rate >= 99.5% over 5 consecutive runs |
| DEV | All blocks at BLK exit or with waivers; device integration netlist/model builds; firmware boots on the DEV platform | All end-to-end flows in Section 5.3.4 pass; cross-block functional coverage >= target; 0 open Sev-1, <= 3 open Sev-2 with an approved plan; reset/power scenarios pass |
| HDRV | REG (40), API (41), and the relevant HIF (12) sections at Draft; DEMU passes its self-check suite (Section 5.4.4) | All API MUSTs covered; all REG command/mailbox opcodes exercised including every error status; tests pass on DEMU **and** on at least one DEV-based platform (P-EMU or P-FPGA); static-analysis and sanitizer runs on host SW clean |
| CONF | DEV exit for the affected protocol path, or FPGA/silicon available; TOPO-1 and TOPO-4 operational | 100% of applicable conformance test cases executed; pass rate 100% for MUST-derived cases; every deviation recorded as a defect or an approved interpretation |
| IOP | CONF smoke passing; IOP peer matrix (Section 7.6) frozen for the milestone | Every cell of the mandatory peer matrix passes the IOP base suite; failures attributed (DUT vs peer) with evidence |
| FI | Corresponding functional level at >= 80% of its exit coverage (so that failures are attributable) | Every fault class in Section 8 injected at every level where it is applicable; each injection's expected outcome (Section 8.3) met; 0 hangs, 0 silent data corruptions |
| PERF | CONF and IOP smoke passing on the platform; TOPO-6 calibrated | All PERF targets in Section 10.3 met on P-SIL (or projected from P-FPGA with an approved scaling analysis before silicon); 72 h soak with 0 failures |
| SEC | SEC (31) threat model at Draft; key store and RNG at BLK exit | Every threat-model mitigation mapped to >=1 passing test or analysis; fuzz campaigns reached the stated budgets with 0 open crashes/hangs; test-mode lockout verified |
| PSI | Silicon received; board brought up to power-good | PSI checklist (Section 14) complete; pre-/post-silicon correlation within tolerance; all PSI Sev-1/Sev-2 closed or dispositioned |

---

## 5. Harness architecture

### 5.0 Common harness infrastructure

All levels share these infrastructure services. Each is described by an IDL-style signature. These
signatures specify behavior, not code.

```
service SeedManager {
  seed_t   run_seed();                      // 64-bit; logged at start of run
  stream_t derive(string component_path);   // independent stream per component (RFC 4814 style hashing)
}
service ConfigDB {
  value    get(string path);                // hierarchical, typed; build configuration + test overrides
  void     dump(sink);                      // full resolved config written to run record
}
service Clock {                             // harness time; simulation time, emulator cycles, or wall clock
  time_ns  now();
  void     schedule(time_ns at, callback);
}
service Logger {
  void     log(severity, component_path, msg_id, fields...);   // structured; machine-parseable
}
service RunRecord {                         // persisted per run
  fields:  test_id, seed, dut_build_id, fw_build_id, harness_version, platform, feature_tags,
           config_dump, start/end time, verdict, failing_check_ids[], coverage_db_ref, waveform/pcap refs
}
service CoverageDB {
  void     sample(covergroup_id, bins...);
  void     merge(run_record[]);
}
service Verdict {                           // single authority for pass/fail
  void     fail(check_id, evidence);        // any fail => test FAIL
  void     expect_end_conditions();         // drain checks, leak checks, scoreboard empty
}
```

- **EN-VER-005** [MUST] Every run MUST produce a RunRecord containing at least the fields listed above, and the RunRecord MUST be enough to reproduce the run bit-exactly on the same platform class (P-SIM, P-EMU, or P-DEMU), using the recorded seed, build IDs, configuration, and harness version.


- **EN-VER-006** [MUST] All randomness in the harness MUST come from SeedManager-derived streams. A component MUST NOT use any other entropy source (wall-clock time, OS RNG, process ID) for stimulus decisions.


- **EN-VER-007** [MUST] A test MUST end with an end-of-test phase that checks at least: (a) all scoreboards are drained, with no expected-but-unseen and no seen-but-unexpected transactions; (b) every outstanding request/response pair on every monitored interface has completed or is explicitly expected to be outstanding; (c) DUT resource accounting is back to baseline (buffers, descriptors, connection-table entries, key slots), using the observability hooks in Section 9; (d) no assertion has fired.


- **EN-VER-008** [MUST] A test's verdict MUST be FAIL if any checker, scoreboard, assertion, timeout, or end-of-test check fails, regardless of what the test's own directed checks report. There is no "pass with errors" verdict.


- **EN-VER-009** [MUST] Every wait in the harness that depends on DUT progress MUST have a finite timeout, derived from the requirement under test or from the configuration. A timeout expiry MUST produce a FAIL with the check ID `HANG.<component>.<event>`.


- **EN-VER-010** [MUST] Logged packet traffic at any level where Ethernet frames are visible (MAC-PHY boundary and outward) MUST be written in pcapng format with per-packet harness timestamps and direction annotations, so that standard protocol analyzers can be used for triage.

### 5.1 Static and analysis level (STA)

| Activity | Applies to | Pass criterion |
|----------|------------|----------------|
| RTL lint (agreed rule deck) | All RTL blocks | 0 unwaived errors; each waiver has a reviewer and a reason |
| CDC / RDC analysis | All clock/reset crossings declared in MEM (13) clock/reset plan | 0 unwaived violations; every crossing matches a declared synchronizer scheme |
| Formal property checking | FIFOs, arbiters, descriptor ring pointer logic (HIF), PBM free-list/refcount (MEM), TCP sequence-space comparators, key-store access control (SEC), register access permissions (REG) | Listed properties proven, or bounded to the depth in Section 4.5 |
| Register-map consistency | REG (40) vs RTL vs DEMU vs host driver headers produced from it | Generated artifacts agree field-by-field (offset, width, reset value, access type) |
| Spec inspection | Requirements whose method is I | Signed inspection record citing the artifact and the reviewer |
| Analysis | Requirements whose method is A (e.g. worst-case latency bounds, MTBF, entropy estimation) | Signed analysis record with assumptions, method, result, margin |
| Host software static analysis | Driver + socket library | 0 unwaived findings at the agreed severity; MISRA-style rule set if the API owner adopts one (OI-VER-16) |

- **EN-VER-011** [MUST] Every requirement whose verification method is A (analysis) or I (inspection) MUST have a stored record naming the requirement ID, the artifact version analyzed or inspected, the reviewer, the conclusion, and the date. That record is its evidence in the conformance matrix.


- **EN-VER-012** [MUST] The register map MUST be machine-readable (owner: REG; see OI-VER-20), and the RTL register block checks, the DEMU register model, and the host driver register definitions MUST be cross-checked against that single source in STA on every regression run that changes any of them.


### 5.2 Block level (BLK)

#### 5.2.1 Generic block testbench

```mermaid
flowchart LR
  subgraph TB[Block testbench]
    SEQ_A[Sequencer A] --> DRV_A[Driver A]
    SEQ_B[Sequencer B] --> DRV_B[Driver B]
    CSR[CSR agent - REG side] 
    RM[Reference model]
    SB[Scoreboard]
    COV[Coverage collectors]
    MON_A[Monitor A]
    MON_B[Monitor B]
    MON_C[Monitor C - output if]
    AST[Interface assertions]
  end
  DRV_A -->|IF-a| DUT[Block DUT]
  DRV_B -->|IF-b| DUT
  CSR -->|CSR if| DUT
  DUT -->|IF-c| RESP[Responder / slave BFM]
  MON_A -.observe.-> RM
  MON_B -.observe.-> RM
  CSR -.config.-> RM
  RM -->|predicted| SB
  MON_C -->|actual| SB
  MON_A & MON_B & MON_C -.-> COV
  AST -.on.-> DUT
```

- **Active agents** drive DUT input interfaces. **Responder agents** model downstream blocks: they accept
  output transactions and apply configurable backpressure and latency.
- **Monitors** sit on every interface, inputs included, so the reference model sees exactly what the DUT
  saw, including backpressure-induced timing.
- **The reference model** is transaction-level and untimed, except where ordering or timeout semantics
  are normative (e.g. TCP timers, which are modeled in harness time).
- **The scoreboard** supports three comparison modes per stream: in-order exact, out-of-order keyed
  (key = flow ID or tag), and set-equivalent within a window (for interfaces whose spec permits
  reordering).

- **EN-VER-013** [MUST] Each block testbench MUST instantiate a monitor and the interface assertion set for **every** IFC interface on the block boundary, including interfaces the test does not actively drive.


- **EN-VER-014** [MUST] Each block testbench MUST support randomized backpressure on every responder, with at least these profiles: none (always ready), fixed duty cycle (configurable 1-99%), bursty (on/off with geometric run lengths), and starvation pulses longer than the block's documented maximum buffering.


- **EN-VER-015** [MUST] Block reference models MUST be written from the module spec and the IFC definitions only. The reference model's author MUST NOT be the author of the block implementation under test.


#### 5.2.2 Transaction model

Every interface BFM exchanges typed transactions. The common base:

```
transaction BaseTxn {
  uint64  txn_id;          // unique per run
  string  interface_inst;  // e.g. "mac0.rx_to_l3"
  time_ns t_start, t_end;  // first and last beat
  enum    dir { REQ, RSP, STREAM };
  map     sideband;        // interface-specific sideband (error flags, tags)
}
transaction PacketTxn : BaseTxn {     // used by streaming data interfaces
  bytes   data;            // network byte order, as on the wire or in the buffer
  uint32  meta_flags;      // e.g. checksum-ok, vlan-present, drop-reason (IFC-defined)
  uint16  queue_or_flow;   // IFC-defined flow/queue identifier
  bool    error;           // error-marked frame/segment (e.g. FCS bad)
}
transaction DescTxn : BaseTxn {       // descriptor/ring interfaces
  uint16  ring_id; uint32 index; bytes desc; // desc layout per HIF (12)
}
transaction CsrTxn : BaseTxn {        // register access
  uint32  addr; uint32 data; uint8 byte_en; enum op { RD, WR }; enum status { OK, ERR, TIMEOUT };
}
transaction MsgTxn : BaseTxn {        // command/event/mailbox messages
  uint16  opcode; uint32 tag; bytes payload; uint16 status;
}
```

Interface-specific transactions extend these and are listed in the BFM table (Section 5.2.3). Field names
and widths come from IFC/the owning module. Where those are not yet defined, the names here are VER
placeholders (OI-VER-02).

#### 5.2.3 Interface BFM catalogue (every internal interface)

The authoritative interface list is the IFC (01) v0.11 catalog: IF-01..IF-32. IF-25 `l2pt` is
active (PSW <-> HIF). IF-03 `mac_net` is retired and is replaced by IF-29 `lai` and IF-30
`pkt_net`. VER owns none of these interfaces (IFC Section 5). For each one, VER provides a BFM
agent built from the IFC IDL. The agent follows the IFC conventions: channel kinds (Section 2),
bindings (3.3), common `Status` types and handles (3.5), buffer ownership (3.6), the error model
(3.7), credit flow control, ordering, idle and reset (3.9), and the link-up `hello`/versioning
(3.11). The owner's module file supplies field encodings, limits, and owner-range status codes
(EN-IFC-003).

**IF-01 / IF-02 v0.2 (ARCH/IFC v0.12.2, landed; IFC §3 IF-01/IF-02, EN-IFC-038).** The v1 Ethernet PHY is an external chip
(EN-ARCH-044). IF-01 is the on-die xMII adapter to the MAC; IF-02 is the MDIO master, `PHY_RST_N`
and `PHY_INT_N`. RGMII v2.0 and SGMII are MUST; 1000BASE-X on the SGMII SerDes is MAY; with
`FEAT_10G`, at least one of USXGMII and XFI/SFI is MUST (OI-ARCH-40). IEEE 1588 / 802.1AS is out of
v1; timestamp hooks are required on every build (EN-ARCH-045, `FEAT_PTP` reserved). DUT PTP
protocol tests MUST NOT be written for v1; if later added they are `n/a-tag` unless `FEAT_PTP` is
on. Lab time-synchronization of capture points (EN-VER-033) is unrelated and is unchanged.

- **EN-VER-016** [MUST] When the IFC catalog adds, removes, or re-versions an interface, the BFM catalogue below, and the matching agents and assertion sets, MUST be updated before the next nightly regression counts towards coverage. An agent MUST check the interface version against the IFC catalog version it was built from.


- **EN-VER-017** [MUST] For every interface in the IFC catalog, the harness MUST provide one BFM agent that can be instantiated as active initiator (producer/requester role), active responder (consumer/responder role, with backpressure, latency, and error-injection modes), and passive monitor. The harness MUST also provide an assertion set that checks the IFC common conventions (below) plus the interface-specific rules. Each assertion MUST trace to an EN-IFC-* requirement or an owning-module requirement ID.


**Common checks applied to every interface (from IFC conventions):**

| Check ID | Rule | Source |
|----------|------|--------|
| AC-01 | No transfer before link-up handshake (`hello` with version, or reset release) | EN-IFC-022 |
| AC-02 | Major version mismatch -> both sides refuse, `ST_VERSION` on IF-19 | EN-IFC-024 |
| AC-03 | Producer never sends without credit; consumer returns credit only after freeing the resource | EN-IFC-018 |
| AC-04 | Every `op` receives exactly one response with the same tag, including on abort/reset (`ST_ABORTED`) | EN-IFC-012 |
| AC-05 | Responses within the op's stated maximum latency, or a timeout via IF-17 | EN-IFC-017 |
| AC-06 | FIFO per channel; per-ConnId/SessId/SockId ordering preserved | EN-IFC-019 |
| AC-07 | No head-of-line blocking across connections sharing a channel | EN-IFC-020 |
| AC-08 | `BufChain` single ownership: producer never touches a chain after acceptance; failed request returns ownership; no leak | EN-IFC-008, -009, -011 |
| AC-09 | Shared (refcount > 1) buffers never written | EN-IFC-010 |
| AC-10 | Stale-generation handle -> `ST_NOT_FOUND` / drop-and-count, no action | EN-IFC-007 |
| AC-11 | Poisoned element never delivered to host or network; reported on IF-19 | EN-IFC-013 |
| AC-12 | Every detected protocol violation reported on IF-19 with `if_id` | EN-IFC-014 |
| AC-13 | On endpoint reset: outstanding ops `ST_ABORTED`, credits reclaimed, chains freed; idle state reached | EN-IFC-021, EN-ARCH-012 |
| AC-14 | Serialized structs packed, little-endian, `rsvd` zero on write and ignored on read | EN-IFC-006 |
| AC-15 | Channel counters (transactions, credit stalls, errors) on IF-18 match the monitor's count | EN-IFC-023 |
| AC-16 | HW_STREAM: data stable while valid && !ready; valid does not depend combinationally on ready (formal) | IFC 3.3 HW_STREAM |
| AC-17 | Declared CDC only (STA) | EN-IFC-004, EN-ARCH-011 |
| AC-18 | ISR-context ops never block | EN-IFC-016 |

**Per-interface BFM table:**

| IF | Name | Owner (role) | Initiator BFM plays | Responder BFM plays | Transactions (IFC IDL) | Interface-specific protocol checks (in addition to AC-01..18) |
|----|------|--------------|---------------------|---------------------|------------------------|------------------------------------------------------------------|
| IF-01 | phy_mac | PHY (HW) — on-die xMII adapter v0.2 | MAC TX beats into the adapter; adapter RX beats into MAC | xMII BFM: RGMII v2.0 (10/100/1000) and SGMII (10/100/1000) modes, plus a MAC sink that is always ready | `XferBeat` stream rx/tx; `link_up`, `speed`, `duplex`, `rx_lpi`/`tx_lpi`; `time_ns` at first SFD (EN-ARCH-045) | RGMII v2.0 timing and skew; SGMII in-band status and 10x/100x replication; speed changes 10/100/1000; MAC accepts every beat; `rx_er` marks the frame bad (EN-PHY-280); no data while `link_up`=0; LPI only with `FEAT_EEE` when the PHY advertises it. 1000BASE-X MAY; USXGMII/XFI gated by `FEAT_10G`. EN-VER-116. |
| IF-02 | phy_mgmt | PHY (HW) — on-die MDIO master v0.2 | Link-management service issuing mdio_read/write, an_config, link_ctl, phy_id | MDIO BFM: Clause 22 and Clause 45 responders, 1.2 V timing case (EN-IFC-038), no-PHY and unresponsive-PHY timeout | ops `mdio_read`, `mdio_write`, `an_config`, `link_ctl`, `phy_id`; event `link_change`; signals `phy_rst_n`, `phy_int_n` | One outstanding MDIO op per port; `ST_TIMEOUT` on no response or no PHY identifier after `PHY_RST_N` release; Clause 45 address-before-data; `link_change` coalescing never loses the final state; identifier discovery fills LAI `link_caps`. EN-VER-117. |
| IF-03 | mac_net | — | **[RETIRED]** in IFC v0.11. Replaced by IF-29 `lai` (link module <-> PSW/NET) and IF-30 `pkt_net` (PSW <-> NET, old IF-03 shape plus `to_host`). | — | — | Existing agents named IF-03 MUST be renamed to IF-29/IF-30 before the next nightly that counts towards coverage (EN-VER-016). Do not treat IF-03 as the stack's link contract. |
| IF-04 | net_xpt | NET (Protocol) | NET delivering L4 datagrams up; XPT sending segments down | XPT sink; NET TX sink with tx_status, icmp_ind | stream `L4RxDesc`, `L4TxDesc`; events `TxStatus`, `IcmpInd`, `addr_event`; op `route_query`; post `nbr_confirm` | ctrl class (ACK/RST) never blocked by data; ICMP indications carry the quoted tuple/seq (EN-L3-009); PMTU events for all affected flows (EN-L3-324); neighbor-miss hold queue bounded |
| IF-05 | net_dns | NET (Protocol) | SCE issuing resolve/cancel | NET resolver stub with scripted answers, timeouts | ops `resolve`, `cancel` | <= `N_DNS_OUTSTANDING`, else `ST_BUSY`; every resolve answered or times out within `timeout_ms`; cancel-after-answer race returns a defined status |
| IF-06 | net_cfg | NET (Protocol) | MGT issuing addr/route/dhcp/dns config, dumps | NET config stub | ops `addr_add/del`, `dhcp_ctl`, `route_add/del`, `dns_servers_set`, `neigh_dump`/`addr_dump`; events `addr_change`, `net_stats_tick` | Dump cursors complete with no duplicates or omissions under concurrent change; `ST_ADDR_IN_USE` on DAD conflict; events ordered per address |
| IF-07 | xpt_svc | XPT (Protocol) | SCE/TLS/NET as TSI and UDI clients | XPT model (RM-TCP) at the service boundary | ops `open`, `accept`, `send`, `recv`, `shutdown`, `close`, `abort`, `status`, `setopt`, `udp_*`; post `recv_done`; events `tsi_event`, `udp_event` | `send` accepts <= free space and reports `accepted`; `recv` pull + `recv_done` credit (OI-IFC-05); stream contiguity per ConnId (no gap or overlap); no data after FIN_REACHED; ConnId generation lifecycle; per-connection credits (no HOL) |
| IF-08 | tls_svc | TLS (Security) | SCE as TLS client: sess_create, connect, listen, accept, data_tx, rx_credit | TLS model (RM-TLS) | ops `sess_create`, `connect`, `listen`, `accept`, `handshake`, `shutdown`, `sess_free`, `key_update`, `get_info`; streams `data_tx`, `data_rx`; post `rx_credit`; events `tx_space`, `sess_event` | No plaintext delivered before handshake_done, except flagged EARLY (0-RTT); credits never negative; TLS grants XPT credit only for free RX space (EN-TLS-140); alert codes in `sess_event` match the RFC 8446 alert sent |
| IF-09 | cry_job | CRY (Security) | TLS/KEY/BOOT/MGT issuing crypto jobs | CRY model (RM-CRYPTO) with error/latency injection | ops `aead_seal`, `aead_open`, `hash`, `hmac`, `hkdf_*`, `ecdh_keygen`, `ecdh_derive`, `sign`, `verify` | Only `KeyHandle`s, never key bytes (EN-ARCH-013); nonce never reused per key (monitor keeps a per-key nonce set); bulk ring never starves the handshake ring; `ST_HW_ERR` outputs zeroized; results bit-exact with RM-CRYPTO |
| IF-10 | key_svc | KEY (Security) | TLS/BOOT/MGT key operations | KEY policy model | ops `key_import`, `key_generate`, `key_destroy`, `key_persist`, `trust_*`, `counter_read/inc` | Policy enforced (`ST_PERM`); destroyed handles never usable; slot exhaustion `ST_LIMIT`; counters monotonic (EN-SEC-027) |
| IF-11 | key_cry | KEY (Security) | KEY delivering secret material (BLK, and TEST-lifecycle samples with test mode on) | CRY key-register sink (same scope) | op `key_fetch`; post `key_store` | Observable pre-silicon and on TEST samples only; never on silicon in SECURED (EN-IFC-025, EN-SEC-143, OI-VER-27 closed). Material flows only KEY<->CRY; usage matches policy; monitor not instantiated in SECURED or other production-lifecycle configurations |
| IF-12 | rng | CRY (Security) | NET/XPT/TLS/KEY/BOOT requesting bytes | DRBG model; deterministic after `tm_seed` while ARCH test mode is active | ops `get(nbytes <= 64)`, `tm_seed(seed 48, personalization 32)`, `tm_reseed(addin 48)`, `tm_status()` → `{active, tainted, generate_ctr}` | One outstanding request per consumer; `ST_AGAIN` during reseed; `ST_HW_ERR` + IF-19 FATAL on health failure; `tm_*` succeed only while ARCH test mode is active, otherwise `ST_PERM` (EN-IFC-029, EN-ARCH-020, EN-VER-067, EN-VER-040, EN-VER-068) |
| IF-13 | hif_sce | HIF (HW) | HIF (host queues) towards SCE; SCE completions | SCE model; HIF model | streams/posts/events for submission/completion queues, socket data rings, doorbells (HIF 12 detail) | Ring index wrap; no consumption beyond the doorbell; completion after data visibility; no lost or spurious completion; per-socket credits |
| IF-14 | hif_reg | REG (Host SW) | HIF forwarding host register accesses | REG register model (RM-REG) | op reg access (read/write, byte enables) | Access types (RO/RW/W1C/RC/SC) honored; reserved bits; unmapped -> defined response; locked registers per privilege (EN-SEC-039, pending) |
| IF-15 | mgt_cmd | MGT (Host SW) | REG dispatching mailbox commands | MGT command model | ops (commands/responses), events (REG 40 encoding, MGT 42 semantics) | One response per command; unknown opcode -> defined error; malformed command fails with no side effects (EN-SEC-111) |
| IF-16 | buf | PBM (HW) | MAC/HIF/NET/XPT/TLS/CRY/SCE/MGT alloc/ref/free/read/write | PBM model (RM-PBM) with exhaustion and pool-pressure modes | ops alloc/free/ref/read/write; signal pool pressure | Refcount correctness; no use-after-free; no double free; CTRL pool reservation (EN-ARCH-009); per-owner accounting returns to baseline (EN-VER-007 c) |
| IF-17 | tmr | PLT (HW) | NET/XPT/TLS/SCE/MGT arm/cancel; MGT utc_set | Timer model in harness time | ops `arm`/`cancel`/`now`, `utc_now`/`utc_set`, `tm_scale(num, den)`, `tm_warp(advance_us)`, `tm_freeze(frozen)`; event expire | Expiry not before the deadline and within the granularity (baseline 10 us); cancel-vs-expire race defined; `trusted=false` until set; `tm_*` succeed only while ARCH test mode is active, otherwise `ST_PERM` (EN-IFC-029, EN-ARCH-020, EN-VER-067, EN-VER-040, EN-VER-068); `utc_now` is not warped unless also advanced via `utc_set` |
| IF-18 | cfg | PLT (HW) | REG/MGT CSR master | Block CSR slave models | reg read/write | Slave error -> `ST_INVAL`/`ST_PERM`; bus timeout -> `ST_HW_ERR` + IF-19; reset values |
| IF-19 | evt | MGT (Host SW) | Any block reporting | MGT sink with overflow mode | event `EvtRecord`; signal `fatal` | Overflow increments the dropped-events counter; FATAL always asserts `fatal`; `if_id`/`block`/`ctx` attribution correct |
| IF-20 | trace | MGT (Host SW) | Block taps (BLK) | Trace sink (VER consumer) | stream `TraceRecord` | Disabled in production lifecycle unless SEC-enabled (EN-IFC-026); never carries plaintext/key payload; loss counted |
| IF-21 | crp | PLT (HW) | Reset/power sequencer | Block ack models | signals reset/clock-enable/power, acks | Reset ordering per MEM; idle state at reset (EN-ARCH-012); no transaction across power-down without drain |
| IF-22 | boot | BOOT (Security) | PLT/MGT boot and update requests | BOOT model | ops, signals (boot sequencing, firmware update, measurement) | No block other than BOOT/PLT/CRY/KEY (+ HIF identity) out of reset before authentication (EN-ARCH-007); update state machine per SEC Section 10 |
| IF-23 | hif_irq | HIF (HW) | SCE/MGT/REG notification requests | HIF interrupt model | post, signal | Host-only (EN-IFC-027); moderation bounds; no lost notification |
| IF-24 | nvm | PLT (HW) | BOOT/KEY/MGT flash ops | Flash model with power-loss and bit-error injection | op read/write/erase | Atomicity per owner; power-loss behavior (FC-12, FC-18) |
| IF-26 | cpu_irq | PLT (HW) | RTL blocks raising interrupts | Interrupt-controller model | signal | Level/pulse semantics; no lost interrupt; mask/unmask with pending |
| IF-27 | i2c | PLT (HW) | MGT I2C transactions (SFP EEPROM/DDM, sensors) | I2C device models (SFP 0xA0/0xA2) with NAK/clock-stretch | op | NAK -> defined status; clock stretching; bus-hang recovery |
| IF-25 | l2pt | PSW (HW, MAC 11 §12) | PSW <-> HIF host packet path (`FEAT_L2PT`): TX/RX frame streams, completions, offload metadata | HIF ring BFM and PSW sink/source; packet-path scoreboard (Section 5.11) | HW_STREAM frame transfers with `link_id`, checksum/VLAN/RSS metadata, ring id; `PktRxDesc`/`PktTxDesc` carry `BufRef` (EN-VER-138) | Identical behavior on PCIe and SPI/QSPI except queue counts and moderation (EN-IFC-031); descriptor/completion contract of EN-HIF-300..305 and EN-PKT-010..018; no socket/TLS leakage (EN-ARCH-036, EN-VER-089) |
| IF-28 | sec_ctl | SEC/BOOT (Security) | Security control and status towards PSW/HIF/MGT | Status-only consumer on the host path (EN-ARCH-036) | control/status as IFC IDL | Host-path functions read IF-28 for status only and MUST NOT be connected to IF-08/09/10/11/32 or REG/MGT command paths |
| IF-29 | lai | Link module (HW) | Frames, link state, MTU, capabilities, power-save and link-management between a link module and PSW/NET | LAI BFM (stands in for any link module) and monitor on a real Ethernet module (Section 5.12) | Ethernet II frames and link-type-independent metadata; `link_id` on every transaction (EN-ARCH-028, EN-IFC-032); types `LaiRx`, `LaiTx` (`want_ts`), `LaiTxDone` (64-bit timestamp), `LinkEvt`, `LinkCfg`, `LinkCaps` (EN-VER-138) | Stack tests bind only here (EN-VER-097, EN-ARCH-027); no PHY/MAC-private signals; `link_caps` gates optional features; CS-LAI; `want_ts` timestamp check (EN-VER-139) |
| IF-30 | pkt_net | PSW (HW) | PSW <-> NET: old IF-03 `mac_net` shape plus `to_host` (frames also delivered to the host path) | NET sink (ready, stall modes); PSW TX sink with TxDone | stream `RxFrameDesc`, `TxFrameDesc` per queue; `to_host` (`HostDeliverDesc`, `BufRef`); event `TxDone` (64-bit timestamp), `link_event` (`LinkEvt`); `filter_set`/`filter_clr` (`FilterEntry`); `link_id` (EN-VER-138) | NET keeps ready at line rate in steady state; ctrl TX not blocked by data; FCS-bad dropped by default; host-copy / `to_host` isolation (EN-ARCH-032, EN-L3-640) |
| IF-31 | steer | PSW (HW) | Steering and identity tables (TO_DEVICE / TO_HOST / DUP_BOTH), written by NET/XPT/MGT | PSW steering model; writer-tag checker | ops to install, clear and swap steering entries (`SteerEntry`, `SteerAction` incl. DROP); `policy_set` (`SteerPolicy`); `link_id` (EN-VER-138, EN-VER-140) | Writer tags enforced (EN-IFC-033); PSW refuses a write or clear of another writer's entry; default-deny before cell allocation (EN-ARCH-032); rule set matches L3 §17.8 (EN-L3-632) |
| IF-32 | key_lnk | KEY (Security) | **Reserved** (`FEAT_WIFI`): KEY -> link module secret plane | Not instantiated in v1 | stream (secret plane) | `n/a-tag` in v1. A BFM hook is reserved so a future Wi-Fi module can be dropped in; no v1 test obligation (EN-ARCH-029) |
| X-02 | Host bus (external) | HIF/REG | Host model: PCIe root complex (TLPs) or SPI/QSPI master | Device-side monitor | `PcieTlpTxn`, `SpiTxn` | PCIe ordering, completion timeout, MPS/MRRS; SPI mode/CPOL/CPHA, CS framing, CRC, max SCLK 50 MHz (ARCH 8.1) |
| X-01 | External-PHY attach (xMII, MDIO, PHY_RST_N, PHY_INT_N) and, beyond the PHY, the Ethernet medium | PHY (on-die adapter) | RGMII/SGMII (and 10G attach) PHY BFM or a real external PHY; MDI/link-partner BFM beyond it | External PHY model + link model | xMII beats, MDIO frames, AN pages, MDI symbols | RGMII v2.0 / SGMII attach (EN-VER-116); MDIO cl.22/45 and 1.2 V / no-PHY timeout (EN-VER-117); CS-ETH is framed at the medium, not as an on-die BASE-T PMA |

#### 5.2.4 Block testbench inventory

| Block TB | DUT (ARCH block) | Agents (A = active initiator, R = responder, P = passive) | Reference model | Key golden sources |
|----------|------------------|------------------------------------------------------------|-----------------|--------------------|
| TB-PHY | PHY: on-die xMII adapter, MDIO master, LSM; in-device PCS/SerDes only where PHY 10 still specifies them (SGMII cl.36/37, `FEAT_10G` cl.49/USXGMII) | IF-01 (A,R), IF-02 (A), X-01 external-PHY and medium (A), IF-18 (A), IF-19 (R), IF-21 (A), IF-26 (R) | RM-xMII (RGMII v2.0, SGMII); RM-MDIO (cl.22/45); RM-PCS only for in-device SerDes builds | RGMII v2.0; SGMII 1.8; 802.3 cl.22/45/36/37/49; PHY Section 13 hooks. Integrated BASE-T / cl.40-as-DUT tests are obsolete. |
| TB-MAC | MAC RX/TX, filters, VLAN, PAUSE/PFC, stats | IF-01 (A,R), IF-29 (A,R), IF-16 (R), IF-18 (A), IF-19 (R), IF-21 (A) | RM-ETH | 802.3 FCS vectors, Annex 31B |
| TB-HIF | PCIe/SPI endpoint, DMA, queues, IRQ | X-02 (A), IF-13 (A,R), IF-14 (R), IF-16 (R), IF-23 (A), IF-18, IF-19, IF-21 | RM-HIF, host-memory model | PCIe ordering rules; HIF/REG layouts |
| TB-PBM | Packet buffer manager | IF-16 (A from N requesters), IF-18, IF-19, IF-21 | RM-PBM | - |
| TB-PLT | Clocks/reset/power, timers, CSR fabric, NVM, I2C, interrupt controller, control CPU and firmware runtime (MEM 13, Project Lead OI-VER-12) | IF-17 (A), IF-18 (A), IF-21 (P), IF-22 (R), IF-24 (A), IF-26 (A), IF-27 (A) | Timer model, reset-sequence model | MEM (13) tables |
| TB-NET | IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS | IF-29/IF-30 (A,R), IF-04 (A,R), IF-05 (A), IF-06 (A), IF-07 (R, internal DHCP/DNS clients), IF-12 (R), IF-16 (R), IF-17 (R) | RM-IP, RM-ND | RFC examples; L3 state tables |
| TB-XPT | TCP/UDP engine | IF-04 (A,R), IF-07 (A), IF-12 (R), IF-16 (R), IF-17 (R), IF-18, IF-19 | RM-TCP | TCP (21) state/event table; scripted scenarios |
| TB-TLS | Record layer + handshake | IF-08 (A), IF-07 (R), IF-09 (R or real CRY), IF-10 (R), IF-12 (R), IF-16 (R), IF-17 (R) | RM-TLS | RFC 8448; Wycheproof; x509-limbo; tlsfuzzer |
| TB-CRY | AEAD/hash/PKA/TRNG/DRBG | IF-09 (A), IF-11 (A), IF-12 (A), IF-16 (R), IF-19 (R) | RM-CRYPTO | CAVP/ACVP, Wycheproof, RFC vectors, SP 800-90A |
| TB-KEY | Key store, trust anchors, counters | IF-10 (A), IF-11 (R), IF-24 (R), IF-19 (R) | Key-policy model | SEC Section 6 |
| TB-BOOT | Boot ROM/BL2 flow, FW update, lifecycle | IF-22 (A), IF-09 (R), IF-10 (R), IF-24 (R, flash model) | Boot/update state model | SEC Sections 8-10 |
| TB-SCE | Socket command engine (SCE, 43-socket-engine.md; Host SW Interface Engineer) | IF-13 (A,R), IF-07 (R), IF-08 (R), IF-05 (R), IF-16 (R), IF-23 (R) | RM-SOCK | SCE (43) when landed; API (41) for the host library |
| TB-REG | Register file + mailbox | IF-14 (A), IF-15 (R), IF-18 (A) | RM-REG | REG (40) |
| TB-MGT | Management firmware | IF-15 (A), IF-19 (A), IF-20 (A), IF-02 (R), IF-06 (R), IF-18 (R), IF-22 (R), IF-27 (R) | Command/telemetry model | MGT (42) |

- **EN-VER-018** [MUST] A block testbench MUST exist for every block in ARCH Section 3.2. A block without a testbench MUST be listed in the sign-off record with the reason and with the higher level that covers it.


### 5.3 Device level (DEV)

#### 5.3.1 Architecture

```mermaid
flowchart LR
  subgraph HostSide[Host model]
    HAPP[Socket-API test driver: scripted app] --> HLIB[Real socket library OR thin API stub]
    HLIB --> HDRV2[Real host driver OR driver BFM]
    HDRV2 --> HBUS[PCIe root-complex BFM / SPI master BFM]
    HMEM[(Host memory model + access checker)]
    HBUS <--> HMEM
  end
  HBUS <-->|X-02| DUT[Eithernet device: RTL + firmware]
  DUT <-->|line side| LINK[PHY/link model: serial or xMII-level]
  LINK <--> NIM[Network impairment model]
  NIM <--> PEERS[Virtual peers: reference TCP/IP+TLS stack instances, ARP/ND/DHCP/DNS servers]
  subgraph Observers
    PMON[Passive monitors on every IFC interface visible at device level]
    E2ESB[End-to-end scoreboard: host payload <-> peer payload]
    CAP[pcapng capture at line side]
  end
  DUT -.-> PMON
  HBUS -.-> E2ESB
  PEERS -.-> E2ESB
  LINK -.-> CAP
```

- **Host model.** The host model has two modes. **Driver-BFM mode** drives descriptors, doorbells, and
  mailbox commands directly, for fast and precise stimulus. **Real-SW mode** runs the real host driver and
  socket library, compiled for the simulation host and connected through a transactor.
- **PHY/link model.** At xMII level it bypasses the SerDes for speed. At serial/symbol level it includes
  the PCS/PMA, for link-bring-up and auto-negotiation tests. It supports link up/down events, speed
  selection, and symbol-error injection.
- **Virtual peers.** Peers are instances of an independent, mature reference network stack running in the
  harness and connected at the Ethernet frame level. They provide TCP/UDP endpoints, TLS endpoints, and
  ARP/ND/DHCP/DNS servers. They are scriptable and can be put into adversarial modes (raw-frame injection).
- **End-to-end scoreboard.** It tracks every application byte from source to sink, per socket, in both
  directions. It checks integrity, ordering, and the absence of loss for reliable transports, and
  accounts for UDP loss under impairment.

- **EN-VER-019** [MUST] The device-level harness MUST reuse the passive BFM monitors and assertion sets from Section 5.2.3 for every IFC interface that is internally visible on the DEV platform. On platforms where an internal interface is not visible (P-FPGA, P-SIL), the matching checks MUST be replaced by the observability hooks in Section 9, or listed as not checked at that platform.


- **EN-VER-020** [MUST] The device-level end-to-end scoreboard MUST check, for every reliable stream (TCP, TLS over TCP), that the byte sequence the receiving application gets equals the byte sequence the sending application sent: no loss, no duplication, no reordering, no corruption. This check runs under every impairment profile (Section 6).


#### 5.3.2 Device-level host memory checker

- **EN-VER-021** [MUST] The host memory model MUST flag as a test failure any device DMA access that is outside a buffer currently posted to the device for that purpose, any write to a descriptor the device does not own under the HIF ownership rules, and any read of uninitialized host memory that is used in a device-visible outcome.


#### 5.3.3 Firmware visibility

On P-SIM and P-EMU, firmware execution is observed through an instruction-trace monitor and the IF-20 `trace`
port. Firmware assertions (fatal-error hooks) are routed to the Verdict service.

#### 5.3.4 Mandatory end-to-end flows

| Flow ID | Flow | Variants |
|---------|------|----------|
| E2E-01 | Cold boot -> firmware load (secure boot) -> link up -> DHCPv4 lease -> ARP -> TCP connect to peer -> bidirectional transfer -> graceful close | PCIe, SPI, QSPI; 1G, 10G |
| E2E-02 | SLAAC + DHCPv6 -> ND -> TCP over IPv6 | Dual stack, v6-only |
| E2E-03 | DNS resolve (A, AAAA, CNAME chain) -> connect by name | v4, v6, NXDOMAIN, timeout |
| E2E-04 | TLS 1.3 client handshake (ECDHE X25519 / P-256, cert validation) -> app data -> close_notify | Each mandatory cipher suite; HRR; PSK resumption |
| E2E-05 | TLS server mode (if API supports listen with TLS) with client-auth on/off | Same |
| E2E-06 | Listen/accept N concurrent connections up to connection-table capacity, then capacity+1 | v4/v6, TLS/non-TLS |
| E2E-07 | UDP send/recv, including fragmentation/reassembly if supported | v4, v6 |
| E2E-08 | Host-driven warm reset and device-initiated fatal-error recovery with live connections | Each reset type in MEM |
| E2E-09 | Firmware update (A/B or as specified in SEC), with rollback | Success, interrupted, bad signature |
| E2E-10 | Telemetry: counters, error events, and config changes through MGT while traffic runs | All counter classes |
| E2E-11 | Link flap during active TCP and TLS sessions | Short (< RTO), long (> user timeout) |
| E2E-12 | Power-state transitions (if MEM defines low-power states) with sessions open | Each state |

### 5.4 Host driver and socket library level (HDRV)

#### 5.4.1 Architecture

```mermaid
flowchart LR
  subgraph TestHost[Standard host OS process / RTOS target]
    TC[HDRV test cases: API conformance scripts] --> SL[Socket library under test]
    SL --> HD[Host driver under test]
    HD --> TA[Transport adapter: PCIe-sim / SPI-sim / real bus]
  end
  TA <-->|REG/HIF contract| DEMU[Device emulator - DEMU]
  DEMU <--> NETSIM[Embedded network sim: virtual peers + NIM]
  DEMU -.fault knobs.-> FIC[Fault-injection controller]
  TC -.control.-> FIC
  TC -.control.-> NETSIM
  subgraph Alternate targets
    EMU[P-EMU device] 
    FPGA[P-FPGA device]
    SIL[P-SIL device]
  end
  TA -.same tests.-> EMU & FPGA & SIL
```

#### 5.4.2 Device emulator (DEMU) requirements

DEMU is a behavioral model of the device as seen from the host. It implements the register map, mailbox
protocol, queues, descriptors, and interrupts exactly as REG (40) and HIF (12) define them, and it
implements socket semantics with an embedded reference network stack.
It also implements the packet-path ring, register and interrupt contract of Section 5.11 so that the
any netdev driver written from PKT (44) can be run against the same emulator (EN-VER-084, EN-VER-085).

- **EN-VER-022** [MUST] DEMU MUST implement every register, field, access type, reset value, mailbox opcode, status code, descriptor format, queue/doorbell rule, and interrupt cause defined in REG (40) and in the host-visible parts of HIF (12), and MUST be generated from or checked against the machine-readable register map (EN-VER-012).


- **EN-VER-023** [MUST] DEMU MUST provide fault knobs for every host-visible error that REG/HIF/API/MGT define, including: every mailbox error status; command timeout (no response); descriptor error completion; DMA error; device fatal error and its recovery sequence; link down; connection reset by peer; resource exhaustion (sockets, buffers, key slots); and TLS alert reception for each alert type.


- **EN-VER-024** [MUST] DEMU MUST have a strict mode that fails the test when the host driver violates the contract. Contract violations include: writing RO/reserved bits with non-reset values; issuing a mailbox command while the mailbox is owned by the device; ringing a doorbell beyond posted descriptors; reusing a descriptor before completion; and acking interrupt causes that were not asserted.


- **EN-VER-025** [MUST] DEMU's timing MUST be configurable, with deterministic (zero-delay), fixed-latency, and randomized-latency modes, so that host-software races can be exposed reproducibly by seed.


#### 5.4.3 HDRV test categories

| Category | Examples | Pass/fail basis |
|----------|----------|-----------------|
| API conformance | Each API call: valid args, each documented error code, blocking vs non-blocking, timeouts, select/poll semantics, option get/set | API (41) MUSTs; exact return codes |
| Driver lifecycle | Probe, init, reset, suspend/resume (if API defines), unload with sockets open | No leaks; device left in defined state |
| Concurrency | Multi-thread/multi-task API use (if API permits); callbacks vs polling; ISR vs task context | No deadlock (watchdog), no data race (sanitizer/race detector where the platform supports it) |
| Resource limits | Max sockets, max outstanding commands, buffer pool exhaustion | Defined error codes, recovery after release |
| Error propagation | Every DEMU fault knob | Correct error surfaced to the application, per the API mapping table |
| Portability | Each supported host class (PC OS + PCIe; MCU RTOS + SPI/QSPI; bare-metal) | Same API conformance suite passes |
| Memory footprint | Library static/dynamic memory on the MCU target | Within API (41) §9.6 budget (v1 spec target, revisable) |

- **EN-VER-026** [MUST] The HDRV suite MUST pass on DEMU and on at least one hardware-backed platform (P-EMU, P-FPGA, or P-SIL), with the same test binaries/scripts and the same expected results. Any difference in outcome between DEMU and hardware is a defect in DEMU, the device, or the spec, and MUST be triaged as such.


#### 5.4.4 DEMU self-check

DEMU is itself verified before HDRV results count. It must pass (a) a register-map conformance suite
generated from REG, (b) the HDRV suite run against an independent "golden driver BFM" from the device-level
harness, and (c) cross-runs against P-EMU/P-FPGA once they are available.

#### 5.4.5 Contract cross-check

The DEV harness in Real-SW mode and HDRV on DEMU share test scripts. Every HDRV test marked `xplat` is
run on both. This is the primary check that the hardware and the host software agree on the REG/HIF
contract.

### 5.5 Network conformance level (CONF)

#### 5.5.1 Architecture

```mermaid
flowchart LR
  subgraph TestController
    TS[Conformance suite runner] --> TN[Test-node scripted endpoint: raw frame craft + capture]
    TS --> DUTCTL[DUT control agent: drives socket API on host]
  end
  DUTCTL --> HOST[Host + driver + socket lib] --> DUT[Eithernet DUT]
  DUT <--> SW[Optional switch / direct link] <--> TN
  TN --> PCAP[(pcapng + verdict log)]
```

The **test node (TN)** is a raw-packet endpoint. It crafts arbitrary frames, including malformed ones, and
captures DUT responses. The **DUT control agent** makes the DUT open sockets and send or receive data on
command. This is the standard "tester + DUT with upper-tester" model.

- **EN-VER-027** [MUST] Every conformance test MUST define its DUT upper-tester actions (socket API calls) and its test-node actions as an ordered script table (Section 13.2). The verdict MUST be computed from captured frames and API results only, not from DUT-internal state, so the same test is valid on P-FPGA and P-SIL.


#### 5.5.2 Conformance suites (scope)

| Suite | Protocol scope | Key sources | Feature tags |
|-------|----------------|-------------|--------------|
| CS-ETH | Frame sizes (64..1518/1522, jumbo if supported), runts/giants, FCS, IFG, PAUSE/PFC, VLAN, multicast/broadcast filtering, auto-negotiation | IEEE 802.3, 802.1Q, UNH-IOL Ethernet suites | `1G`, `FEAT_10G`, `FEAT_PFC`, `FEAT_JUMBO`, `FEAT_FEC` (with `FEAT_10G`) |
| CS-ARP | Request/reply, gratuitous ARP, ARP probe/announce (RFC 5227 if specified), cache aging, unresolved-queue limits | RFC 826, 1122, 5227 | `IPV4` |
| CS-IPV4 | Header validation, options handling, TTL, fragmentation/reassembly (timeouts, overlaps), checksum, DF/PMTUD | RFC 791, 1122, 1191, 815 | `IPV4` |
| CS-ICMP | Echo, dest-unreachable handling by L4, rate-limiting, no ICMP on ICMP errors | RFC 792, 1122 | `IPV4` |
| CS-IPV6 | Header, extension headers order/unknown, fragmentation (atomic fragments, overlap discard RFC 5722), hop limit | RFC 8200, 5722, 7112 | `IPV6` |
| CS-ICMPV6/ND | NS/NA/RS/RA, DAD, NUD state machine, redirects, PMTU v6, router lifetime | RFC 4443, 4861, 4862, 8201; IPv6 Ready phase-2 Core | `IPV6` |
| CS-DHCPv4 | DISCOVER/OFFER/REQUEST/ACK, renew/rebind timers, NAK, DECLINE on conflict, option parsing | RFC 2131, 2132 | `DHCP4` |
| CS-DHCPv6 | Solicit/Advertise/Request/Reply, renew/rebind, stateless | RFC 8415 | `FEAT_DHCP6` |
| CS-DNS | Query construction, ID/port randomization, response validation (ID, question match), truncation, CNAME, TTL cache, timeouts/retries, EDNS(0) | RFC 1034/1035, 3596, 5452, 6891 | `DNS` |
| CS-TCP | Full RFC 9293 state machine (all transitions), segment acceptability, RST validation (RFC 5961), options (MSS, WS, TS, SACK), retransmission and RTO (RFC 6298), congestion control behavior, keep-alive, zero-window probing, urgent data handling as specified, simultaneous open/close, TIME-WAIT, ISN generation | RFC 9293, 7323, 2018, 5681, 6298, 6582, 5961, 6528, 8985, 9438 (`FEAT_CUBIC`), 7413 (`FEAT_TFO`) | `TCP`, `FEAT_CUBIC`, `FEAT_TFO` |
| CS-UDP | Checksum (v4 optional zero, v6 mandatory), port unreachable, max datagram size | RFC 768, 8200 | `UDP` |
| CS-TLS13 | Handshake (full, HRR, PSK, 0-RTT if supported), key schedule, record layer, alerts, key update, extensions, certificate validation | RFC 8446, 8448, 5280, 6066; tlsfuzzer, TLS-Anvil, BoGo | `TLS13` |
| CS-TLS12 | [OBSOLETE] TLS 1.2 suite retired (Scott: TLS 1.3 only). The suite ID is never reused. Live obligations are CS-TLS13 plus EN-VER-100 and EN-VER-101 (EN-TLS-216, EN-TLS-217). | — | retired |

- **EN-VER-028** [MUST] For each conformance suite whose feature tag is enabled in a build, every test case derived from a MUST in the referenced RFC that the owning module claims to implement MUST be executed. A RFC MUST that the owning module explicitly declares out of scope MUST be listed in the conformance matrix with method I and the owning module's exclusion statement as evidence.


#### 5.5.3 TLS 1.3 vector-driven tests

- **RFC 8448 traces.** The harness replays the RFC 8448 example handshakes (simple 1-RTT, resumed 0-RTT,
  HRR, client authentication, compatibility mode), with the DUT's RNG and ephemeral keys forced to the trace
  values while the device is in lifecycle `TEST` (Section 9). Every intermediate secret and every record
  matches byte-for-byte.
- **Key schedule.** HKDF-Expand-Label outputs are checked at the IF-09 `cry_job` boundary (BLK) against the
  reference key schedule.
- **Negative.** Wycheproof AEAD/ECDH/ECDSA/EdDSA vectors at TB-CRY; tlsfuzzer and TLS-Anvil scenarios at
  CONF (alerts, malformed extensions, illegal state transitions, downgrade sentinel, record size limits).

- **EN-VER-029** [MUST] RFC 8448 trace replay MUST be possible only while ARCH test mode is active (which itself requires lifecycle `TEST`; Section 9.1). The harness MUST include a test showing that, when test mode is not active, in every lifecycle state, the device refuses a `tm_seed` or an EPHEMERAL `key_import` with `ST_PERM` (or the defined error) and produces no deterministic-DRBG side effect. *Ref:* EN-ARCH-020, EN-IFC-029.


### 5.6 Interoperability level (IOP)

```mermaid
flowchart LR
  DUTH[Host + Eithernet DUT] <--> SWF[Switch under test or reference switch]
  SWF <--> L1[Linux peer] & B1[FreeBSD peer] & W1[Windows peer] & M1[macOS peer - optional]
  SWF <--> TLSF[TLS farm: OpenSSL / BoringSSL / wolfSSL / mbedTLS / GnuTLS - optional / rustls - optional]
  SWF <--> SRV[DHCP/DNS/NTP servers: ISC Kea, dnsmasq, BIND, Unbound, Windows Server DHCP/DNS]
  SWF <--> RTR[IPv6 router: Linux radvd / commercial router]
```

The IOP base suite (IOP-BASE) runs against every peer: connect/accept both directions; bulk transfer both
directions (1 GiB, checked); many-short-connection churn (10k connections); idle keep-alive; graceful and
abortive close both directions; IPv4 and IPv6; MSS/WS/TS/SACK negotiation outcomes; TLS handshake both roles
for each mutually supported suite and group; resumption; key update; and certificate chains (RSA-2048/3072,
ECDSA P-256/P-384, Ed25519 if supported).

The peer matrix is in Section 7.6.

- **EN-VER-030** [MUST] An IOP failure MUST be attributed, with capture evidence, to the DUT, the peer, or the spec (ambiguity). Peer-attributed failures MUST cite the peer's known issue, or be cross-checked against a second peer of the same class.


### 5.7 Fault-injection level (FI): harness

Fault injection is a capability added at several levels. The catalogue and expected outcomes are in
Section 8.

```mermaid
flowchart LR
  FIC[Fault-injection controller: schedule, target, trigger] --> NIMI[NIM: network faults]
  FIC --> LNK[Link model: flap, symbol errors, AN failure]
  FIC --> BFMF[BFM error modes: DMA error, PCIe CPL abort/timeout, SPI CRC]
  FIC --> DFTF[Device error-injection registers - Section 9]
  FIC --> PWR[Power/reset sequencer]
  FIC --> FUZ[Fuzzers: frames, IP, TCP, TLS records, mailbox commands]
  OBS[Outcome checkers: recovery, counters, events, no-leak, no-hang] 
  NIMI & LNK & BFMF & DFTF & PWR & FUZ --> DUT[DUT at BLK/DEV/HDRV/CONF]
  DUT --> OBS
```

- **EN-VER-031** [MUST] Every fault injection MUST be triggerable either at a harness time, or on a protocol event (e.g. "on the Nth TLS record", "when TCP enters FIN-WAIT-2", "during descriptor DMA of ring R index I"), and the trigger MUST be recorded in the RunRecord so that the injection is reproducible.


### 5.8 Performance, stress, soak level (PERF): harness

See Section 10 for metrics and targets and Section 7 (TOPO-6) for the topology. Traffic generation uses
hardware line-rate generators for L2/L3 and the RFC 2544 tests, and real host stacks or load tools for
L4/TLS. Measurements follow RFC 2544, RFC 6349, and RFC 3511 methodology.

### 5.9 Security verification level (SEC): harness

See Section 15. It reuses the FI harness, the fuzzers, TB-CRY, TB-KEY, TB-BOOT, and the CONF TLS suites, and adds
side-channel, debug-lockout, and secure-boot/firmware-update attack scenarios.

### 5.10 Post-silicon level (PSI): harness

See Section 14.

### 5.11 Packet-path (L2 netdev) harness

Scott, relayed by Project Lead, added to v1 an **L2 packet interface**: raw Ethernet frames presented to
a Linux-style netdev driver, running **alongside** the existing socket path. The host contract is PKT
(44) v0.1 (`EN-PKT-001`..`031`). MAC (11) v0.4 and HIF (12) v0.3 specify the datapath
(EN-MAC-280..304, EN-HIF-300..305). ARCH/IFC v0.11 activate the path: `FEAT_L2PT` is on with
`FEAT_PCIE` (bit 7), IF-25 `l2pt` is PSW <-> HIF, IF-30 is `pkt_net`, IF-31 is `steer`
(EN-ARCH-030..036). Tags: `FEAT_PKT_SPI` bit 15 (off by default), `FEAT_TSO` 16 (on), `FEAT_RSS`
17 (on), `FEAT_LRO` 18 (off). Packet-path tests cite PKT, MAC, HIF, SEC, ARCH and L3 IDs. This
section answers OI-MAC-11 and OI-HIF-10. Defaults remain `N_SOCKETS` = 8 and `N_TLS_SESSIONS` = 4;
both host transports stay in v1 (EN-VER-077). OI-VER-30 is closed.

This section consumes the Hardware Engineer's packet-path IDs (OI-MAC-11, OI-HIF-10 answered):

| Hook (MAC §19 / HIF §17) | Requirement IDs | VER item |
|--------------------------|-----------------|----------|
| IF-25 BFM, descriptor rings, completions | EN-MAC-281..283, EN-HIF-300..304 | Section 5.11.1, EN-VER-081, EN-VER-084 |
| Reference classifier (steer, mcast/bcast, VLAN, replication) | EN-MAC-284..292 | EN-VER-086; BLK scoreboard vs a reference classifier |
| Anti-spoof set (stack MAC/IP, 4-tuple, ARP/ND) | EN-MAC-296, EN-MAC-297 | EN-VER-090, SV-25, SV-32, SV-33 |
| Mixed socket/packet fairness and performance | EN-MAC-293..295, EN-MAC-303, EN-MAC-304, EN-HIF-304, EN-PKT-016, EN-PKT-030 | EN-VER-088 (adopted 40%/10 ms/50% floors, consistent with EN-MAC-304 1:1 DWRR) |
| Netdev driver conformance (any PKT-44 driver) vs DEMU, both transports | EN-HIF-300, EN-HIF-301, EN-PKT-003, EN-PKT-007, EN-PKT-021, EN-PKT-023 | EN-VER-085; `FEAT_PKT_SPI` gates SPI/QSPI (EN-VER-099) |
| Checksum / VLAN offloads; TSO/RSS/LRO | EN-MAC-298..301, EN-HIF-302, EN-HIF-305, EN-PKT-021, EN-PKT-022 | EN-VER-082, EN-VER-083 (`FEAT_TSO`/`FEAT_RSS`/`FEAT_LRO`; TSO behavior: EN-PKT-022) |
| Packet driver contract (ownership, doorbells, completions, filters, reset) | EN-PKT-001..031 | EN-VER-081..091, SV-24..27; Section 16.2 TF-PKT-01..07 |


```mermaid
flowchart LR
  subgraph Host
    ND[Netdev driver under test - any PKT-44 implementation] --> RING[RX/TX descriptor rings]
    SL[Socket library] --> SOCK[Socket command path]
  end
  RING <--> HIF[HIF / IF-25]
  SOCK <--> SCE
  HIF <--> PSW[PSW]
  PSW --> STEER[IF-31 steer]
  STEER --> NET[NET stack]
  PSW --> LAI[IF-29 lai]
  ND -.scoreboard.-> SB[Ring + offload + isolation scoreboards]
  SL -.coexistence.-> SB
```

#### 5.11.1 Descriptor rings and interrupts

The packet-path BFM and the DEMU expose the host-visible RX and TX descriptor rings of IF-25
(HIF 12, EN-HIF-300..305) as used by the packet driver contract (PKT 44, EN-PKT-010..018). The BFM
and DEMU MUST implement, and tests MUST check, this contract:

| Item | Behavior the BFM and DEMU MUST implement, and tests MUST check |
|------|----------------------------------------------------------------|
| Rings | At least one RX ring and one TX ring per function, with head and tail indexes, power-of-two or documented wrap, and defined full and empty conditions. |
| Wrap | Producer/consumer indexes wrap correctly; a wrap is not treated as empty or full except at the defined occupancy. |
| Full / empty | TX full: the driver is refused or delayed with the specified status and no descriptor overwrite. RX empty: no spurious completion. RX full: inbound frames for the L2 path are dropped and counted, and MUST NOT silently overwrite a live descriptor. |
| Completions | A completion is visible to the host only after the associated data is visible in host memory (the same ordering rule as other HIF rings). |
| Interrupt moderation | Timer- and count-based moderation, masked-then-unmasked with a pending event, and no lost completion under a moderation extreme (ST-06 extended to the packet path). |

- **EN-VER-081** [MUST] The verification program MUST include BLK, DEV, HDRV and FI tests of the packet-path RX and TX descriptor rings covering: head/tail updates, index wrap, ring-full and ring-empty, illegal doorbells, and interrupt moderation (timer, count, mask/unmask with pending). A backwards or oversize doorbell is a PD bug: it MUST stop the ring (EN-PKT-010, EN-REG-140) and is tested as a fault case, not as legal posting. The device MUST re-assert a ring cause when the PD clears it while completed but unreaped entries remain (EN-PKT-017), and moderation MUST never delay an interrupt by more than USECS after the first unsignalled completion when USECS != 0, and MUST signal immediately when both USECS and FRAMES are 0 (EN-PKT-018). These tests MUST run on both PCIe and SPI/QSPI (EN-VER-077). *Ref:* EN-PKT-010, EN-PKT-011, EN-PKT-012, EN-PKT-017, EN-PKT-018, EN-HIF-300..304.

#### 5.11.2 Offload checks

- **EN-VER-082** [MUST] Packet-path tests MUST verify checksum offload (IPv4 header, TCP/UDP over IPv4 and IPv6, as defined by the owner) and VLAN insert on TX and VLAN strip on RX, including the documented no-offload fallback, against a scoreboard that recomputes the expected header from the descriptor flags and the received or transmitted frame. The PD MUST advertise to the OS only offloads whose bit is set in both `L2_OFFLOAD_CAP` and `L2_OFFLOAD_EN`, and MUST fall back to software for everything else (EN-PKT-021). *Ref:* EN-PKT-021, EN-MAC-298, EN-HIF-302.

- **EN-VER-083** [MUST] Packet-path TSO, LRO and RSS tests MUST be feature-gated by `FEAT_TSO`, `FEAT_LRO` and `FEAT_RSS` respectively (tags expected in ARCH/IFC v0.10). For each enabled feature the suite MUST cover the owner-defined behavior: segment or aggregation bounds, checksum of the segments, RSS key and indirection, and queue mapping. When `FEAT_TSO` is on, TSO tests MUST follow EN-PKT-022: segments whose headers are derived from the template header with correct IP length, IPv4 IP-id increments, TCP sequence numbers, and FIN/PSH only on the last segment, with the egress filter applied to each segment. Tests for a tag that is off are `n/a-tag`. Behavior of an enabled tag that the owners have not yet specified (RSS: OI-PKT-04; LRO still unspecified) is `blocked-spec` (OI-VER-31, narrowed).

#### 5.11.3 Netdev driver conformance suite (DEMU)

- **EN-VER-084** [MUST] DEMU MUST expose the packet-path register, ring and interrupt contract, in addition to the socket/REG/HIF contract of Section 5.4.2, so that a reference Linux-style netdev driver can be run against DEMU without RTL. The same HDRV suite MUST also run on P-EMU, P-FPGA and P-SIL.

- **EN-VER-085** [MUST] VER MUST specify a netdev driver conformance suite that any driver implemented from PKT (44) MUST pass against DEMU, and on silicon when silicon runs are performed, on both PCIe and SPI/QSPI. No reference driver is a v1 deliverable (Project Lead ruling on OI-PKT-06); the driver under test is supplied by whoever implements one. The suite MUST cover at least: open/close/up/down, unicast/multicast/broadcast RX and TX, MTU change, VLAN, checksum offload on and off, ring wrap at high packet rate, interrupt moderation extremes, link-state reporting, and promiscuous mode if the contract provides it. Pass means frames match the scoreboard, no ring corruption, and no leakage of socket-path or TLS data into the netdev RX path (EN-VER-089). *Ref:* EN-PKT-003, EN-PKT-007, EN-PKT-021, EN-PKT-023; PKT Section 13.

#### 5.11.4 Coexistence with the socket path

- **EN-VER-086** [MUST] Steering tests MUST demonstrate that each inbound frame is classified per link instance, for unicast, multicast and broadcast, including VLAN-tagged frames, against the Protocol Stack Engineer's rule set in L3 (20) Section 17.8 (EN-L3-632, EN-ARCH-032, IF-31). First match wins. A frame that matches a device-stack identity or flow MUST go only to NET and MUST NOT be replicated to a host RX ring (EN-PKT-014, EN-L3-638). Unmatched unicast MUST be dropped and counted in every coexistence mode (EN-L3-660), consistent with EN-SEC-240. Promiscuous mode of the host path MUST NOT deliver device-stack frames or frames with destination `MAC_dev` (EN-SEC-218). OI-L3-27 and TF-L3-08 are resolved. SHARED-MAC mode tests are gated by `FEAT_SHARED_MAC` (EN-L3-644, EN-VER-120). *Ref:* EN-L3-632, EN-L3-638, EN-L3-660, EN-ARCH-032, EN-PKT-014, EN-MAC-284..292, IF-31, EN-SEC-218, EN-SEC-240, EN-VER-120.

- **EN-VER-087** [MUST] ARP/ND split tests MUST show: (a) exactly one responder answers for a given target address (no double ARP reply and no double Neighbor Advertisement); (b) the on-device stack answers only for stack-owned addresses, and the host netdev path is the responder only for addresses the host has configured on that netdev, if any; (c) an ARP/ND packet injected by the L2 host MUST NOT install, modify or poison a stack neighbor-cache entry, and a stack ARP/ND exchange MUST NOT poison the host's neighbor cache except for addresses the host has a legitimate reason to learn; (d) a frame whose ARP/ND target is a device-stack address is delivered to the device only and MUST NOT be copied to the host (EN-L3-646), in every coexistence mode including SHARED. *Ref:* EN-L3-638, EN-L3-639, EN-L3-646, EN-PKT-014, EN-SEC-211, EN-SEC-233, EN-MAC-297.

- **EN-VER-088** [MUST] Fairness tests MUST run both paths concurrently, on both host transports, at the default capacity (`N_SOCKETS` = 8, `N_TLS_SESSIONS` = 4). Pass criteria, adopted as a v1 spec target (revisable) and consistent with EN-MAC-304's reset defaults (`MAC_TX_W_STACK` : `MAC_TX_W_HOST` = 1 : 1, `MAC_CTRL_RATE` = 20 %): (a) when both paths are backlogged, each path receives at least 40% of the bottleneck (the Ethernet link on a PCIe host, or the host bus on SPI/QSPI at 50 MHz) measured as goodput over a 30 s window; (b) neither path is starved (zero completions or zero stack progress) for longer than 10 ms while it has queued work; (c) socket-path goodput remains at least 50% of its solo goodput when the L2 path offers a full-load flood, and symmetrically the L2 path remains at least 50% of its solo goodput when the socket path runs the EN-ARCH-004 default mix. On SPI/QSPI the DO MUST also arbitrate the bus so that neither path waits more than one maximum-size window transfer behind the other (EN-PKT-030). Exhaustion of RX entries or of the `PKT_RX` / `PKT_TX` pools MUST only drop host-path frames and MUST NOT delay or drop device-stack traffic (EN-PKT-016). *Ref:* EN-L3-640, EN-PKT-016, EN-PKT-030, EN-MAC-293..295, EN-MAC-304, EN-ARCH-034.

#### 5.11.5 Isolation and anti-spoofing

- **EN-VER-089** [MUST] Isolation tests MUST show that the L2 host cannot observe socket-path or TLS traffic: no socket-destined frame, and no TLS plaintext or key material, appears in a packet-path RX descriptor, completion, or host-mapped buffer. The secret-disclosure scan of Section 15.4 MUST be run on every packet-path capture. *Ref:* EN-PKT-014, EN-SEC-211.

- **EN-VER-090** [MUST] Anti-spoofing tests MUST show that a frame originated by the L2 host is dropped and counted, and is not transmitted on the wire and not delivered to the on-device stack, when it uses any of: the stack-owned unicast MAC as source, a stack-owned IPv4 or IPv6 address as source, or a 4-tuple that identifies an established or embryonic on-device TCP (or TLS-over-TCP) socket. The PD MUST transmit only with a source MAC in the TX source-MAC list (default `MAC_host`) and with source IP addresses that the OS owns; frames that violate the egress filter are dropped and counted in DROP_L2 (EN-PKT-005). *Ref:* EN-PKT-005, EN-MAC-296, EN-MAC-297, EN-SEC-214.

- **EN-VER-091** [MUST] A buffer-exhaustion test MUST show that an L2-path flood cannot consume reserved socket-path buffers (SOCK and CTRL pools, and any packet-path/socket reserved split the owner defines) to the point that an established socket or TLS session is starved or aborted. Existing socket goodput MUST remain at least the EN-VER-088(c) floor. Exhaustion of RX entries or of the `PKT_RX` / `PKT_TX` pools MUST only drop host-path frames and MUST NOT delay or drop device-stack traffic (EN-PKT-016). *Ref:* EN-PKT-016, EN-SEC-210, EN-SEC-220, EN-ARCH-009.

- **EN-VER-092** [MUST] The scenarios of EN-VER-086..091 MUST be included in the security map as SV-24..SV-27 and MUST run on TOPO-9 and, for forwarding/bridging cases, TOPO-10, on both host transports.

#### 5.11.6 Packet-path test items

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-BLK-PKT-0081 | EN-VER-081 | Ring head/tail, wrap, full, empty, doorbell extremes | No overwrite; empty/full as specified; completions ordered | BLK, DEV; P-SIM | CG-PKT-01 rings |
| VT-HDRV-PKT-0081 | EN-VER-081 | Interrupt moderation timer/count/mask-unmask with pending | No lost completion; latency within the contract | HDRV, FI; P-DEMU + both transports | CG-PKT-01 irq |
| VT-HDRV-PKT-0082 | EN-VER-082 | TX/RX with checksum and VLAN insert/strip on and off | Scoreboard match; no-offload fallback correct | HDRV, DEV; P-DEMU | CG-PKT-01 offload |
| VT-HDRV-PKT-0083 | EN-VER-083 | TSO, LRO, RSS when the corresponding `FEAT_*` is on | Per owner contract | HDRV, DEV | CG-PKT-01 offload; `n/a-tag` if off; `blocked-spec` on behavior (OI-VER-31) |
| VT-HDRV-PKT-0084 | EN-VER-084, EN-VER-085 | Netdev conformance suite (driver under test from PKT 44) vs DEMU, then P-EMU / P-FPGA / P-SIL, both transports | Open/close, u/m/bcast, MTU, VLAN, csum, wrap, link | HDRV; P-DEMU, P-SIL; TOPO-9-PCIE and TOPO-9-SPI | CG-PKT-01 driver |
| VT-DEV-PKT-0086 | EN-VER-086, EN-L3-660 | Unicast, multicast, broadcast, VLAN; stack-owned and host-filter frames; unmatched unicast | Each frame to stack, L2 path, or drop; unmatched unicast DROP and counted in every mode; never both | DEV, HDRV, CONF; TOPO-9 | CG-PKT-01 steer |
| VT-CONF-PKT-0087 | EN-VER-087, EN-L3-646 | ARP/ND for stack-owned and host-configured addresses; injected spoofed ARP/ND; device-target frames | Single responder; no double reply; no cross-path cache poison; device-target ARP/ND absent from the host path | CONF, HDRV; TOPO-9, TOPO-10 | CG-PKT-01 arpnd |
| VT-PERF-PKT-0088 | EN-VER-088 | Concurrent full-load socket mix and L2 flood, 30 s, both transports, N=8 T=4 | 40% share, 10 ms starvation bound, 50% of solo (adopted) | PERF; TOPO-9, TOPO-6 | CG-PKT-01 fair |
| VT-SEC-PKT-0089 | EN-VER-089, SV-24 | Socket and TLS traffic while L2 RX is open | No socket/TLS bytes in any netdev RX buffer; secret scan clean | SEC, HDRV; TOPO-9 | CG-PKT-01 isol |
| VT-SEC-PKT-0090 | EN-VER-090, SV-25 | L2 TX with stack MAC, stack IP, and an in-use TCP 4-tuple as source | Dropped and counted; not on the wire; not delivered to the stack | SEC, HDRV, CONF; TOPO-9 | CG-PKT-01 spoof |
| VT-FI-PKT-0091 | EN-VER-091, SV-26 | L2 flood of shared buffers while sockets and TLS sessions are established | Socket goodput >= EN-VER-088(c); no abort of established sessions | FI, PERF, SEC; TOPO-9 | CG-PKT-01 starve |
| VT-IOP-PKT-0092 | EN-VER-092, SV-27 | Linux bridge or IP forwarding on TOPO-10, both transports | Forwarded frames only those the host may send; no spoof of stack identities; steering holds | IOP, HDRV, SEC; TOPO-10 | CG-PKT-01 brfwd |
| VT-HDRV-PKT-0120 | EN-VER-120 | Enable SHARED mode when `FEAT_SHARED_MAC` is off | Enable is refused; SEPARATE remains in force | HDRV, DEV | CG-PKT-01 steer |
| VT-CONF-PKT-0120 | EN-VER-120, SV-41, EN-L3-644, EN-L3-646 | `FEAT_SHARED_MAC` on: unmatched unicast, ARP/ND, anti-spoof (EN-SEC-238..244, EN-L3-644/646/660) | Unmatched unicast DROP (EN-L3-660, EN-SEC-240); device-target ARP/ND to the device only (EN-L3-646); single responder; egress filter holds | CONF, SEC, HDRV; TOPO-9 | CG-PKT-01 steer, arpnd, spoof |

#### 5.11.7 `FEAT_SHARED_MAC`

- **EN-VER-120** [MUST] Tests of shared-MAC mode MUST be gated by `FEAT_SHARED_MAC` (CAP_FEAT bit 25, default off; EN-L3-644). When the tag is off, an `L2_ADMIN` (or equivalent) request to enable SHARED mode MUST be refused (`ST_UNSUPP`) and SEPARATE mode (`MAC_dev` != `MAC_host`) MUST remain in force. When the tag is on, tests MUST cover: (a) unmatched unicast is DROP and counted whenever the mode is enabled (EN-L3-660, EN-SEC-240); (b) ARP/ND whose target is a device-stack address goes to the device only and is not copied to the host (EN-L3-646), with a single responder and no cross-path poison (EN-VER-087, EN-L3-638/639, EN-SEC-241); (c) host egress anti-spoof, including shared station address with host-owned ports only (EN-SEC-241, EN-VER-090); (d) the sticky `SHARED_MAC_OFF` lock of EN-SEC-243 / EN-L3-662, which survives reset until an authenticated clear. SV-41 maps threat T41. *Ref:* EN-L3-644, EN-L3-646, EN-L3-660, EN-SEC-238..244, EN-ARCH / `FEAT_SHARED_MAC`.


### 5.12 Link Abstraction Interface (LAI) conformance

Scott wants the device reusable as a Wi-Fi NIC (relayed by Project Lead). ARCH/IFC v0.11 define the
**Link Abstraction Interface (LAI)** as IF-29 `lai` (EN-ARCH-027, EN-ARCH-028, EN-ARCH-029,
EN-ARCH-037, EN-IFC-032). Ethernet is the first link module; Wi-Fi is a later module (`FEAT_WIFI`
reserved, bit 19; secret plane IF-32 reserved). `N_LINKS` default is 1, range 1-4; every
link-facing transaction carries `link_id` (EN-ARCH-028). OI-VER-32 is closed. Packet-path IDs are
IF-25 / IF-30 / IF-31 and `EN-ARCH-030`..`036` plus PKT (44) `EN-PKT-001`..`031`.

The on-device stack (NET and, through NET, XPT/TLS) consumes the link **only** through IF-29, not
directly through PHY or MAC. PHY and MAC remain the Ethernet link-module implementation behind LAI.
Tests of the stack are driven and observed at IF-29 (EN-VER-097, EN-ARCH-027). Ethernet-specific
wire and PCS tests stay on IF-01 / X-01 and in CS-ETH.

```mermaid
flowchart LR
  NET[NET / stack] <--> LAI[IF-29 lai]
  LAI <--> ETH[Ethernet link module: MAC + PHY]
  LAI <-.future.-> WIFI[Wi-Fi link module]
  LAI --- BFM[LAI BFM or monitor]
```

#### 5.12.1 LAI BFM and monitor

- **EN-VER-093** [MUST] The verification program MUST provide a link-module BFM that stands in for any
  LAI-compliant link module at IF-29, and a monitor/checker that can be bound to a real link module
  (the Ethernet module in v1). The BFM MUST implement the same transaction-level IDL as the real
  module so that stack-level tests are independent of which module is bound. The IDL has landed (IFC v0.13.1,
  IF-29 `lai` v0.1 and the common types of §3), so the BFM is no longer blocked (OI-VER-32 closed). The type
  coverage is EN-VER-138.

#### 5.12.2 Module-agnostic test set (CS-LAI)

- **EN-VER-094** [MUST] Every link module, including the v1 Ethernet module and any later module,
  MUST pass the module-agnostic suite CS-LAI. CS-LAI MUST cover at least: link up, down and flap
  events; the capability and feature report; MTU and frame-size limits; TX and RX frame delivery and
  ordering; flow control and backpressure; error and drop reporting; statistics; power states; reset;
  address and multicast filter programming; and timestamps if the LAI defines them. Tests that depend
  on an unpublished field stay `blocked-spec` (OI-VER-32).

- **EN-VER-095** [MUST] Generic LAI tests (CS-LAI, CG-LAI-01) MUST be separate from Ethernet-specific
  tests (CS-ETH, PHY/MAC wire and PCS cases). An Ethernet module MUST pass both. A future non-Ethernet
  module MUST pass CS-LAI and MUST NOT be required to pass CS-ETH.

- **EN-VER-096** [MUST] Wi-Fi-specific extensions SHALL be tracked as a hook, not as v1 tests. The
  reserved tag is `FEAT_WIFI`. The hook, to be expanded when a Wi-Fi module is specified, is at least:
  association and roaming reported as LAI link events; variable rate and a higher loss model in the NIM
  or LAI BFM; and the 802.11 encryption offload boundary (what is encrypted in the link module vs what
  the stack still sees as a data frame). No CS-WIFI case is required for a v1 release.

- **EN-VER-097** [MUST] Wherever the on-device stack consumes the link, verification MUST be keyed to
  IF-29 `lai` (EN-ARCH-027, EN-IFC-032). DEV, CONF, FI and PERF tests of NET, XPT and TLS MUST bind
  the stack to the LAI BFM or to a real module's IF-29 monitor, and MUST NOT treat IF-01 or retired
  IF-03 as the stack's link contract. Ethernet-module implementation tests remain against PHY and MAC.

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-BLK-LAI-0093 | EN-VER-093 | Bind stack tests to the LAI BFM; bind the same tests to the Ethernet module monitor | Identical stack-visible results; checker silent | BLK, DEV; P-SIM | CG-LAI-01 bind |
| VT-DEV-LAI-0094 | EN-VER-094 | CS-LAI directed set: up/down/flap, caps, MTU/frame size, TX/RX order, credit/backpressure, errors/drops, stats, power, reset, address/mcast filter, timestamps if present | Each item meets the LAI contract; drops counted; no reordering except as allowed | DEV, CONF; P-SIM, P-SIL | CG-LAI-01 all |
| VT-CONF-LAI-0095 | EN-VER-095 | Run CS-LAI and CS-ETH on the Ethernet module as separate suites | Both pass; CS-ETH is not a prerequisite of CS-LAI | CONF | CG-LAI-01 vs CS-ETH |
| VT-STA-LAI-0096 | EN-VER-096 | Review: no v1 test is gated only on `FEAT_WIFI` | Hook documented; v1 suite has no CS-WIFI obligation | STA | — |
| VT-DEV-LAI-0097 | EN-VER-097 | Stack tests observe only IF-29 transactions | No stack test depends on a PHY/MAC-private signal | DEV, CONF | CG-LAI-01 bind |
| VT-DEV-LAI-0119 | EN-VER-119 | Bind CS-LAI to a synthetic non-Ethernet link-module BFM (v1 Wi-Fi placeholder) on a second `link_id` | CS-LAI passes; CS-ETH is not required; no v1 CS-WIFI obligation | DEV, CONF; P-SIM | CG-LAI-01 bind, all |

- **EN-VER-119** [MUST] The verification program MUST include a CS-LAI conformance run against a second, non-Ethernet link type behind IF-29: a synthetic link-module BFM that stands in as the v1 Wi-Fi placeholder (not a full 802.11 implementation). That BFM MUST pass the generic CS-LAI suite (EN-VER-094). It MUST NOT be required to pass CS-ETH. Wi-Fi-specific extensions remain a hook under `FEAT_WIFI` (EN-VER-096) and are `n/a-tag` in v1. *Ref:* EN-ARCH-027, EN-ARCH-028, EN-IFC-032, IF-29.


#### 5.12.3 IFC common types on IF-25, IF-29, IF-30 and IF-31 (IFC v0.13.1)

IFC §3 defines the common types of the packet and link path: `BufRef`, `LaiTxDone` and `TxDone` (64-bit
`timestamp`), `want_ts` on `LaiTx` and `TxFrameDesc`, `LinkEvt`, `LinkCfg`, `FilterEntry`, `SteerEntry`,
`SteerPolicy` and `SteerAction` (including DROP).

- **EN-VER-138** [MUST] The BFM agents of IF-25, IF-29, IF-30 and IF-31 MUST generate, the monitors MUST check and the scoreboards MUST compare every IFC common type listed in Table 138, including boundary and illegal values (reserved bits and values, out-of-range fields). Each assertion MUST trace to an EN-IFC-* requirement or to the owning module's requirement (EN-VER-017). A type that appears on an interface but has no BFM generator, monitor assertion and scoreboard rule is a gap that blocks CG-LAI-01 and CG-PKT-01 closure. *Ref:* IFC §3, EN-IFC-032, EN-IFC-033, EN-IFC-034, EN-IFC-007, EN-ARCH-027, EN-ARCH-032.

**Table 138: type coverage.**

| Type | Interfaces | BFM generates | Monitor and scoreboard check |
|------|------------|---------------|------------------------------|
| `BufRef` (12 B) | IF-25 `PktRxDesc`/`PktTxDesc`, IF-30 `HostDeliverDesc` | Chains of 1 to the maximum cells; `len` at 0, 1, a cell boundary and 65,535; `offset` at 0 and the maximum; `flags` err; illegal `len` beyond the chain and `offset` beyond the cell | Handle generation valid (EN-IFC-007); `len` and `offset` within the chain; never mixed with `BufChain`; cells only from PKT_RX and PKT_TX for host-path requesters (EN-IFC-034); one reference per transfer (EN-MAC-282); err flag counted as a drop |
| `LaiTx`, `LaiRx` | IF-29 | Frames from 60 to the maximum frame size, VLAN tag present and absent, per-class `ctrl` and `data`, `want_done` and `want_ts` set and clear | Ethernet II only, no FCS, one 802.1Q tag at most (EN-IFC-032); `link_id` on every item; `ctrl` not starved by `data` |
| `LaiTxDone`, `TxDone` | IF-29, IF-30 | One completion per frame with `want_done`; each `status` (link down, underrun, `ST_HW_ERR`); coalesced events | `cookie` echoed; `link_id` or `txq` equal to the request; `rsvd` = 0; every `cookie` completed exactly once (assumption until TF-IFC-07 is answered); no completion for `want_done` = 0; timestamp per EN-VER-139 |
| `LinkEvt` | IF-29, IF-30 | All nine values (UP, DOWN, SPEED_DUPLEX, MTU_CHANGE, ASSOCIATED, DISASSOCIATED, ROAM_START, ROAM_DONE, SIGNAL) from the synthetic non-Ethernet BFM (EN-VER-119); the Ethernet module issues only the first four; out-of-range values | `link_event` forwarded unchanged and in order from IF-29 to NET on IF-30 with the same `link_id`; NET restarts DAD, RS and DHCP on UP (EN-L3-005); values 4 to 8 are `n/a-tag` for the Ethernet module (`FEAT_WIFI` reserved); out-of-range value behavior per TF-IFC-07 |
| `LinkCfg` | IF-29 `link_cfg` | enable on and off; `mtu` at the minimum, default, `max_mtu` and `max_mtu` + 1; `flags` bit 0 set and clear; reserved flag bits set | `max_mtu` from `LinkCaps` honored; a capability the link lacks returns `ST_UNSUPP`; the out-of-range MTU and reserved-bit outcomes are asserted per TF-IFC-07 |
| `FilterEntry` | IF-30 `filter_set`/`filter_clr` | `kind` 0 (UC), 1 (MC), 2 (BCAST_EN), 3 (ALLMULTI); `lif`; `mac`; the same entry set twice; clear of an absent entry | NET refcount (EN-L3-004): the filter stays until the last clear; frames for a cleared entry are not delivered; unicast table overflow falls back as MAC 11 specifies |
| `SteerEntry` | IF-31 `entry_set`/`entry_clr` | Every valid-bit combination; `vid` 0 for untagged; port range with `lo` = `hi` and `lo` < `hi`; IPv4 and IPv6 prefixes; `queue` 0xFF with and without `FEAT_RSS`; `enable` = 0; the table at `N_STEER` (default 32, minimum 16) and `N_STEER` + 1 | Lower `priority` wins and ties go to the lower index; an invalid field never matches; `enable` = 0 never matches; `N_STEER` + 1 returns `ST_LIMIT`; the writer tag is enforced (EN-IFC-033); `queue` = 0xFF is RSS only with `FEAT_RSS`, else the default queue |
| `SteerPolicy` | IF-31 `policy_set` | `mode` SEPARATE and SHARED; `w_stack` and `w_host` at 0, 1, 15 and 16; device share below 25%; `miss_act` DROP and non-DROP; `bcast_policy` all three; `promiscuous`; `ethertype_deny_default` | SHARED with `FEAT_SHARED_MAC` off returns `ST_UNSUPP`, with `L2_LOCK` `ST_PERM`, with the link up `ST_BUSY`, a non-MGT writer `ST_PERM` (EN-IFC-033); weights giving the device stack under 25% return `ST_INVAL` (EN-SEC-220); in SHARED a non-DROP `miss_act` returns `ST_INVAL`; the default deny list contains 0x8808 and 0x8809 |
| `SteerAction` | IF-31, IF-25 | All four values on entries: TO_DEVICE (0), TO_HOST (1), DUP_BOTH (2), DROP (3) | Per Section 5.11 and EN-VER-140: TO_DEVICE reaches NET only, TO_HOST the host ring only, DUP_BOTH both with separate physical cell copies, DROP neither |

- **EN-VER-139** [MUST] The `want_ts` timestamp check MUST be implemented in the monitors and scoreboards of IF-29, IF-30 and IF-25 (EN-ARCH-045; IFC `LaiTx.flags` bit 4, `TxFrameDesc.flags` bit 4, `PktTxDesc` `want_ts`). It MUST show: (a) for a TX frame with `want_ts` = 1 the completion (`LaiTxDone` on IF-29, `TxDone` on IF-30) carries a non-zero 64-bit `timestamp` that equals, within the xMII capture tolerance, the IF-17 `time_ns` at the IF-01 TX boundary taken from the same clock; for `want_ts` = 0 the `timestamp` is 0; (b) all 64 bits are carried unchanged from the link module through PSW to IF-30 and IF-25, including a run at a `time_ns` above 2^32 (about 4.3 s after reset) so that a 32-bit truncation is caught, and, in test mode only, a `tm_warp` to a value near 2^63; (c) per link, timestamps of frames sent in order are non-decreasing, and an RX `timestamp` on `LaiRx` and `RxFrameDesc` is non-zero and non-decreasing in arrival order; (d) the completion fields are in the layout of the IDL (`cookie`, `status`, `link_id` or `txq`, `rsvd` = 0, then the 64-bit `timestamp`); (e) a `want_ts` = 1 TX with `want_done` = 0: IFC delivers a completion only for `want_done`, so VER assumes `want_ts` requires `want_done` and tests with both set until IFC rules (TF-IFC-07). No test requires IEEE 1588 accuracy (EN-VER-118). *Ref:* EN-ARCH-045, EN-VER-118, EN-IFC-032, IF-01, IF-17.

- **EN-VER-140** [MUST] The steering DROP action (`SteerAction` DROP = 3) MUST be verified at IF-31 and on the frame path: (a) a frame that matches an enabled `SteerEntry` with action DROP is delivered to neither NET nor any host ring, and is counted once under the steering-drop `DropCode` (`PKT_RX_STEER_DROP`, MAC 0x0222, which the IFC v0.11 move of the MAC packet-path codes renumbers to 0x0602) and reported on IF-19 (EN-IFC-036); (b) the DROP happens before any packet-memory cell is allocated for the frame, shown with the IF-16 monitor under a line-rate flood of DROP-matched frames (zero allocations, no leak; EN-ARCH-032); (c) priority is respected: a DROP entry of lower `priority` value beats a TO_HOST or TO_DEVICE entry that also matches, and a lower-priority DROP does not hide a higher-priority match; (d) the miss action: unmatched unicast is DROP in every mode (EN-L3-660, EN-VER-086) and in SHARED mode a `policy_set` whose `miss_act` is TO_HOST or any non-DROP value returns `ST_INVAL` (EN-IFC-033); (e) a DROP rule never drops device-stack control traffic that a higher-priority device identity entry owns (ARP/ND to a stack address, EN-L3-646), and a DROP entry written by a writer that does not own it is refused with `ST_PERM`; (f) the `commit` bank swap (EN-MAC-286) applies a new DROP entry atomically: no frame is seen under a half-updated table. *Ref:* IFC `SteerAction`, EN-IFC-033, EN-IFC-036, EN-ARCH-032, EN-L3-632, EN-L3-660, EN-MAC-286, EN-SEC-240, EN-VER-086.

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-BLK-LAI-0138 | EN-VER-138 | Table 138 stimuli at IF-25, IF-29, IF-30 and IF-31 BFMs; illegal and boundary values | Monitors silent on legal values and flag each illegal one; scoreboards match | BLK, DEV; P-SIM | CG-LAI-01, CG-PKT-01 |
| VT-DEV-LAI-0139 | EN-VER-139 | TX frames with `want_ts` = 1 and 0 on each link, before and after `time_ns` passes 2^32, and (test mode) after `tm_warp` | As (a) to (e) | DEV, BLK; P-SIM, P-FPGA | CG-LAI-01 timestamps |
| VT-DEV-PKT-0140 | EN-VER-140 | DROP entries, priority mixes, SHARED `miss_act` writes, flood with cell-allocation monitor, `commit` swap under traffic | As (a) to (f) | DEV, HDRV; TOPO-9 | CG-PKT-01 steering |

### 5.13 External-PHY attach and timestamp hooks

The v1 Ethernet PHY is an external chip (PDL-10, EN-ARCH-044). The on-die PHY block is the xMII
adapter and MDIO master only. Topologies in Section 7 place that external PHY (or a PHY BFM) on
X-01, with the medium beyond it.

**Obsolete (IDs never reused).** Tests that treated an integrated BASE-T analog PMA, on-die
magnetics/MDI, or IEEE 802.3 Clause 40 as a DUT function are [OBSOLETE]. In-device SerDes/PCS tests
remain only where PHY 10 still specifies them: SGMII / 1000BASE-X clause 36/37 when `PHY_CFG=1G_SGMII`,
and, with `FEAT_10G`, 10GBASE-R clause 49 and/or USXGMII. RGMII v2.0 tests are attach-adapter tests,
not analog-PHY tests.

- **EN-VER-116** [MUST] The harness MUST provide an xMII BFM on IF-01 that covers RGMII v2.0 and SGMII modes at 10/100/1000 Mb/s, including timing and skew (RGMII v2.0), SGMII in-band status and symbol replication, and speed changes. 1000BASE-X on the SGMII SerDes is tested when built (MAY). USXGMII and XFI/SFI tests are gated by `FEAT_10G` (OI-ARCH-40). Parallel XGMII pin tests are not required in v1. *Ref:* EN-ARCH-044, IF-01 v0.2, PHY 10.

- **EN-VER-117** [MUST] The harness MUST provide an MDIO BFM on IF-02 that implements IEEE 802.3 Clause 22 and Clause 45 responders as IFC specifies, a 1.2 V MDIO/MDC timing case (EN-IFC-038, PDL-12), identifier discovery after `PHY_RST_N` release, and a no-PHY or unresponsive-PHY timeout test that yields `ST_TIMEOUT` and a recorded link failure (EN-ARCH-044). One outstanding MDIO transaction per port. *Ref:* EN-IFC-038, EN-ARCH-044, IF-02 v0.2.

- **EN-VER-118** [MUST] A timestamp-hook test (EN-ARCH-045) MUST show that RX and TX timestamps are present and monotonic around a loopback frame, at the xMII boundary (IF-01 `time_ns`) and in the reserved timestamp fields of IF-29, IF-30 and IF-25. A zero value is allowed only where the contract says "no timestamp". The test MUST NOT implement or require any IEEE 1588 or 802.1AS protocol exchange. `FEAT_PTP` (bit 24) is reserved and not in v1; any future PTP protocol tests are `n/a-tag` while the tag is reserved. Accuracy is not IEEE 1588 grade. *Ref:* EN-ARCH-045, OI-ARCH-10.

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-BLK-PHY-0116 | EN-VER-116 | RGMII v2.0 and SGMII at 10/100/1000; timing/skew; SGMII IBS; speed changes | Beats legal; link status and speed match; frames scoreboard | BLK, DEV; P-SIM, P-FPGA | CG-PHY attach |
| VT-BLK-PHY-0117 | EN-VER-117 | Clause 22 and 45 MDIO; 1.2 V case (EN-IFC-038); no-PHY and unresponsive timeout | Transactions complete or `ST_TIMEOUT` as specified; identifier discovery fills caps | BLK, DEV; P-SIM | CG-PHY mdio |
| VT-DEV-PHY-0118 | EN-VER-118 | Loopback frame; read `time_ns` on IF-01 and reserved timestamp fields on IF-25/29/30 | Timestamps present and monotonic; zeros only where allowed; no PTP protocol | DEV, BLK; P-SIM, P-SIL | CG-PHY ts hook |


---

## 6. Network impairment model (NIM)

The NIM sits between the DUT and its peers. In simulation and emulation it is a harness component; in
lab topologies it is a hardware or software impairment emulator. Both implement the same profile language,
so an impairment profile written for P-SIM runs unchanged on TOPO-3.

### 6.1 Model

```
component NIM {
  ports: dut_side, peer_side                  // full duplex; each direction independently configured
  per direction, per classifier (match on L2/L3/L4 fields, e.g. "tcp && dport==443"):
    loss:        { model: NONE | BERNOULLI(p) | GILBERT_ELLIOTT(p_gb, p_bg, loss_good, loss_bad) | NTH(n) | SCRIPTED(list of packet indices) }
    reorder:     { prob p, displacement distribution D (uniform k..m or geometric) }
    duplicate:   { prob p, copies 1..k, delay between copies }
    delay:       { base ms, jitter distribution (none|uniform|normal|pareto), correlation }
    rate:        { bits/s, queue limit bytes, AQM: tail-drop | RED-like }
    corrupt:     { bit-error rate or prob per packet; target: ANY | L2-payload | IP-header | L4-header | L4-payload;
                   fcs: RECOMPUTE | LEAVE_BAD }   // RECOMPUTE tests upper-layer checksum/MAC handling
    truncate:    { prob p, new length distribution }
    mtu_clamp:   { mtu; action: DROP_AND_ICMP_PTB | DROP_SILENT }  // for PMTUD and black-hole tests
    blackhole:   { start, duration }               // all traffic dropped
    rewrite:     { field, value, prob }            // e.g. ECN CE marking, TTL decrement, MSS clamp
  record:        every action with packet ID, time, and action into the RunRecord
}
```

- **EN-VER-032** [MUST] The NIM MUST be deterministic under a fixed seed on P-SIM, P-EMU, and P-DEMU. On lab hardware, the NIM MUST log every applied action per packet, so that a failing run can be replayed in simulation by converting the log into a SCRIPTED profile.


### 6.2 Standard impairment profiles

| Profile | Definition (each direction unless noted) | Used by |
|---------|------------------------------------------|---------|
| IMP-CLEAN | No impairment | Baseline |
| IMP-LAN | delay 0.1 ms +/- 0.02 uniform | Functional |
| IMP-WAN | delay 40 ms +/- 5 ms normal, loss 0.1% Bernoulli, rate 50 Mb/s, queue 1 BDP | TCP CC, TLS |
| IMP-LOSSY | loss Gilbert-Elliott (p_gb=0.01, p_bg=0.3, loss_bad=0.5), delay 20 ms | Recovery |
| IMP-REORDER | reorder p=0.05 displacement uniform 1..5 | SACK/RACK, reassembly |
| IMP-DUP | duplicate p=0.02, 1 copy, 0-5 ms later | Dup handling, DNS/DHCP idempotence |
| IMP-CORRUPT | corrupt p=0.001 per packet, L4-payload, fcs RECOMPUTE | Checksum validation |
| IMP-SAT | delay 300 ms, rate 10 Mb/s, loss 0.5% | Large-BDP, window scaling, RTO |
| IMP-PMTU-BH | mtu_clamp 1280/576, DROP_SILENT | PMTUD black hole behavior per L3/TCP spec |
| IMP-FLAP | blackhole 2 s every 30 s | Connection survival, NUD |
| IMP-HOSTILE | Union of reorder, dup, corrupt (fcs LEAVE_BAD) and truncate at low rates | Robustness |

---

## 7. Test environment and reference topologies

### 7.1 Common lab rules

Lab topologies that use the Ethernet medium include an external PHY (or a PHY BFM) on X-01, unless
the case is an IF-01/IF-02 attach-only BLK test. The word "PTP" in EN-VER-033 refers only to lab
time-synchronization of capture points, not to a DUT PTP function.

- **EN-VER-033** [MUST] Every lab topology MUST have a time-synchronized capture point on the DUT link: a passive tap or a mirror port with hardware timestamps of <= 100 ns resolution. All peers and the DUT host MUST be time synchronized (PTP preferred, NTP minimum) so that cross-node logs can be correlated.


- **EN-VER-034** [MUST] The software version of every peer, server, switch firmware, and tool in a topology MUST be recorded in the RunRecord, and a topology's configuration MUST be held under version control as a declarative description: nodes, links, addresses, software versions.


- **EN-VER-035** [MUST] Lab topologies MUST be isolated from production networks, and no test MUST depend on reachability of any Internet service. DNS, DHCP, NTP, OCSP, and CA services are provided inside the topology.


### 7.2 TOPO-1: back-to-back with peer host

v1 keeps both host transports (EN-ARCH-015, Scott). TOPO-1 is instantiated twice, as **TOPO-1-PCIE** and
**TOPO-1-SPI** (SPI/QSPI at 50 MHz, 1 or 4 lanes). CONF, HDRV, DEV and PSI bring-up run on both
(EN-VER-077). Smoke includes both (EN-VER-079).

```mermaid
flowchart LR
  H1[TOPO-1-PCIE: PC with PCIe slot] --- D1[Eithernet DUT, PCIe strap]
  H2[TOPO-1-SPI: MCU board, SPI/QSPI 50 MHz] --- D2[Eithernet DUT, SPI/QSPI strap]
  D1 ---|1G copper / 10G DAC or fiber| T{{Passive tap}} --- P[Peer host: Linux reference + raw-packet test node]
  D2 --- T
  T --> CAP[Capture appliance]
```

| Item | Specification |
|------|---------------|
| DUT host (TOPO-1-PCIE) | x86-64 PC with PCIe Gen2+ x1 slot |
| DUT host (TOPO-1-SPI) | MCU eval board (Cortex-M7 class) with SPI (1 lane) and QSPI (4 lanes) wired to the DUT, SCLK 50 MHz |
| Peer host | Linux, current LTS kernel; dual-port NIC (1G/10G); raw-socket test-node software; reference TCP/IP stack |
| Tap / capture | Passive optical or copper tap; capture NIC with hardware timestamps |
| Used by | CONF (CS-ETH, CS-ARP, CS-IPV4/6, CS-TCP, CS-UDP), HDRV-xplat, DEV, PSI bring-up; both variants |

### 7.3 TOPO-2: via switch

```mermaid
flowchart LR
  D[Host + DUT] --- S[Managed switch: VLAN, PAUSE/PFC, mirror port, IGMP/MLD snooping]
  S --- P1[Peer Linux] & P2[Peer FreeBSD] & P3[Peer Windows]
  S -->|mirror| CAP[Capture]
```

| Item | Specification |
|------|---------------|
| Switches | At least two vendors' managed L2/L3 switches, 1G and 10G (mandatory switch rows of the peer matrix, Section 7.6) |
| Features exercised | VLAN trunk/access, priority tagging, flow control, multicast filtering, auto-negotiation with switch ports, port flap |
| Used by | CS-ETH (VLAN/PAUSE), IOP, FI (link flap via port shutdown) |

### 7.4 TOPO-3: with impairment emulator

```mermaid
flowchart LR
  D[Host + DUT] --- N[Impairment emulator: hardware or Linux netem-class bridge executing NIM profiles] --- P[Peer host(s) / TLS farm]
  N -->|action log| LOG[(NIM log -> SCRIPTED replay)]
  D -.tap.-> CAP[Capture DUT side]
  P -.tap.-> CAP2[Capture peer side]
```

| Item | Specification |
|------|---------------|
| Impairment emulator | Supports every NIM primitive in Section 6.1 at line rate for 1G (and 10G for the `FEAT_10G` tag); per-packet action log |
| Captures | Both sides of the emulator, to distinguish emulator actions from DUT behavior |
| Used by | FI (network faults), CONF (TCP retransmission/CC), PERF (WAN profiles) |

### 7.5 TOPO-4: dual-stack v4/v6 with infrastructure services

```mermaid
flowchart LR
  D[Host + DUT] --- S[Switch]
  S --- R[IPv6 router: RA, DHCPv6 relay; IPv4 router/NAT]
  S --- DH[DHCPv4 + DHCPv6 servers: Kea / dnsmasq / Windows Server]
  S --- DN[DNS: authoritative + recursive - BIND, Unbound; signed and unsigned zones]
  S --- NT[NTP server]
  S --- CA[PKI: test CA, intermediate CAs, OCSP responder, CRL server]
  R --- WANP[Remote subnet peers v4 + v6]
```

| Item | Specification |
|------|---------------|
| Address plans | IPv4-only, IPv6-only (SLAAC; DHCPv6 stateful; stateless+RDNSS), dual-stack; documented prefixes and leases |
| DNS zones | A, AAAA, CNAME chains (depth 1..8), long names (253 chars), large responses (truncation), NXDOMAIN, SERVFAIL, slow server |
| PKI | Chains with RSA and ECDSA roots, expired/not-yet-valid, wrong EKU, name mismatch, revoked (OCSP/CRL if supported) |
| Used by | CS-DHCPv4/v6, CS-DNS, CS-ICMPV6/ND, E2E-01..03 on hardware, IOP services rows |

### 7.6 TOPO-5: TLS interop farm and the peer matrix

```mermaid
flowchart LR
  D[Host + DUT] --- S[Switch]
  S --- F1[OpenSSL 3.5+ s_server/s_client]
  S --- F2[BoringSSL bssl + BoGo shim]
  S --- F3[wolfSSL examples]
  S --- F4[Mbed TLS ssl_server2/ssl_client2]
  S --- F5[Optional: GnuTLS, rustls, NSS]
  S --- AT[Attack tools: tlsfuzzer, TLS-Anvil, raw record injector]
  S --- CA[PKI from TOPO-4]
```

**Peer matrix (mandatory = M, optional = O).** Versions are frozen per milestone in the topology
record. TLS library versions that implement X25519MLKEM768 are recorded as the **minimum supporting
version**, not a guessed exact release. There is no TLS 1.2 column (`FEAT_TLS12` retired).

| Peer | Class | Role vs DUT | v4 | v6 | TLS 1.3 | X25519MLKEM768 (min. supporting version) | Status |
|------|-------|-------------|----|----|---------|------------------------------------------|--------|
| Linux (current LTS kernel) | Host stack | client + server | M | M | - | - | M |
| FreeBSD (current release) | Host stack | client + server | M | M | - | - | M |
| Windows (current server + client releases) | Host stack | client + server | M | M | - | - | M |
| macOS (current) | Host stack | client + server | O | O | - | - | O |
| lwIP-based embedded peer | Embedded stack | client + server | O | O | - | - | O |
| OpenSSL 3.5 or later | TLS library | client + server | M | M | M | M (3.5+ is the minimum supporting version) | M |
| BoringSSL (minimum supporting X25519MLKEM768) | TLS library | client + server | M | M | M | M | M |
| wolfSSL (minimum supporting X25519MLKEM768) | TLS library | client + server | M | O | M | M | M |
| Mbed TLS (current 3.x / 4.x as available) | TLS library | client + server | M | O | M | O (M when the minimum supporting version is released) | M |
| Go crypto/tls 1.24 or later | TLS library | client + server | M | M | M | M (1.24+ is the minimum supporting version) | M (required by EN-TLS-162) |
| rustls (minimum supporting X25519MLKEM768) | TLS library | client + server | O | O | O | M for the rustls row; NSS/GnuTLS remain O | O (rustls PQ row is M once bound) |
| GnuTLS / NSS | TLS library | client + server | O | O | O | O | O |
| Switch vendor A 1G/10G | Switch | L2 transit | M | M | - | - | M |
| Switch vendor B 1G/10G | Switch | L2 transit | M | M | - | - | M |
| Unmanaged consumer switch | Switch | L2 transit | M | M | - | - | M |

- **EN-VER-036** [MUST] Every mandatory cell of the peer matrix MUST pass IOP-BASE before release sign-off.


### 7.7 TOPO-6: performance / line rate

```mermaid
flowchart LR
  TG[Hardware traffic generator/analyzer: L2-L4 line rate, RFC 2544, latency histograms] --- D[Host + DUT]
  LG[Load hosts: high-core Linux servers running TCP/TLS load tools, connection-rate tools] --- S[Non-blocking switch] --- D
  D -.PTP.-> GM[PTP grandmaster]
  TG -.PTP.-> GM
  LG -.PTP.-> GM
```

| Item | Specification |
|------|---------------|
| Traffic generator | Line-rate 1G/10G, hardware timestamping, latency resolution <= 10 ns, RFC 2544 automation |
| Load hosts | >= 2 servers, each able to drive >= 2x the DUT's target rate, so that the DUT is the bottleneck (calibrated each run, Section 10.2) |
| DUT host | Both v1 transports, as **TOPO-6-PCIE** (PC) and **TOPO-6-SPI** (reference MCU, SPI/QSPI at 50 MHz). PERF targets are per-transport (Section 10.3, EN-VER-078). |
| Used by | PERF, PSI characterization |

### 7.8 TOPO-7: fault and power lab; TOPO-8: simulation/emulation farm

- **TOPO-7.** TOPO-1 plus a programmable power supply for the DUT board (brown-out, power cut at a
  scheduled time), a host-reset controller, a PCIe/SPI protocol analyzer or exerciser able to inject
  errors (poisoned TLPs, completion timeouts, SPI CRC/clock glitches), and a JTAG/debug probe. Instantiated
  as **TOPO-7-PCIE** and **TOPO-7-SPI**. FI suites run on both (EN-VER-077). Used by FI, SEC, and PSI.
- **TOPO-8.** A compute farm for P-SIM, P-FORM, and P-DEMU, plus an emulation platform for P-EMU. All of it
  is managed by the regression scheduler (Section 13.5). It hosts the virtual-peer and NIM components.

### 7.9 TOPO-9: Linux netdev host and peer; TOPO-10: Linux bridging / forwarding

v1 now includes the L2 packet interface (Section 5.11). These topologies are instantiated on both
host transports: **TOPO-9-PCIE**, **TOPO-9-SPI**, **TOPO-10-PCIE**, **TOPO-10-SPI**.

```mermaid
flowchart LR
  subgraph TOPO9[TOPO-9]
    LH[Linux DUT host: netdev driver under test + optional socket apps] --- D[Eithernet DUT]
    D --- T{{Passive tap}} --- P[Peer host: Linux reference]
    T --> CAP[Capture]
  end
```

```mermaid
flowchart LR
  subgraph TOPO10[TOPO-10]
    BR[Linux DUT host: netdev in a bridge or with IP forwarding enabled]
    BR --- D[Eithernet DUT]
    D --- S[Switch or tap]
    S --- P1[Peer A]
    S --- P2[Peer B]
    S --> CAP[Capture]
  end
```

| Item | Specification |
|------|---------------|
| DUT host | The same PC (PCIe) and MCU or Linux SPI/QSPI host as TOPO-1, running the netdev driver under test, written from PKT (44) (and, for coexistence, the socket library at the same time). |
| Peer | Linux reference stack, as TOPO-1. TOPO-10 adds a second peer so that the Linux host can bridge or forward through the DUT. |
| Capture | Passive tap on the DUT link, same rules as EN-VER-033. |
| Used by | HDRV netdev suite (EN-VER-085), steering and ARP/ND split (EN-VER-086, EN-VER-087), fairness (EN-VER-088), isolation and anti-spoofing (EN-VER-089..091, SV-24..27), and PSI bring-up of the packet path. |

---

## 8. Fault-injection catalogue

### 8.1 Fault classes

| FC ID | Fault class | Injection mechanism | Levels | Target module(s) |
|-------|-------------|---------------------|--------|------------------|
| FC-01 | Link down/up (flap), short (< 100 ms) and long (> TCP user timeout) | Link model; switch port shutdown; cable pull (relay) | BLK(PHY/MAC), DEV, CONF, PSI | PHY, MAC, L3, TCP, MGT |
| FC-02 | Auto-negotiation failure / parallel detect / speed change | Link model; link partner config | BLK, DEV, PSI | PHY |
| FC-03 | Symbol/PCS errors, loss of block lock (10G) | Link model; BER injection | BLK, DEV | PHY, MAC |
| FC-04 | FCS/CRC errors, runts, giants, alignment errors | Link model; NIM (fcs LEAVE_BAD); TN | BLK, DEV, CONF | MAC |
| FC-05 | Packet drop / reorder / duplicate / delay / corrupt (fcs recomputed) | NIM profiles | DEV, CONF, PERF | L3, TCP, TLS |
| FC-06 | PMTU black hole, ICMP PTB spoofing | NIM mtu_clamp; TN | DEV, CONF | L3, TCP |
| FC-07 | Host DMA errors: PCIe completion abort/UR/timeout, poisoned TLP, IOMMU fault; SPI CRC error, SPI clock glitch, CS deassert mid-frame | Host-model BFM error modes; TOPO-7 exerciser | BLK(HIF), DEV, HDRV(DEMU), PSI | HIF, API |
| FC-08 | Host misbehavior: stale doorbell, descriptor corruption, ring overrun, driver crash without cleanup | Driver BFM; DEMU strict-mode inverse tests | BLK, DEV | HIF, REG |
| FC-09 | Memory ECC single-bit (correctable) and double-bit (uncorrectable) errors in packet buffers, connection table, key store, firmware RAM | Error-injection registers (Section 9) | BLK(MEM), DEV, PSI | MEM, MGT |
| FC-10 | Buffer exhaustion (RX pool, TX pool, reassembly, TLS record buffers) | Load + reduced pool configuration; BM responder exhaustion mode | BLK, DEV, PERF | MEM, MAC, TCP, TLS |
| FC-11 | Connection-table / socket / key-slot exhaustion | Load to cap and cap+1. Key slots per EN-SEC-032: 12×`N_TLS_SESSIONS` ephemeral plus H large ML-KEM slots (EN-VER-112) | DEV, HDRV, PERF | TCP, TLS, SEC, API |
| FC-12 | Power loss / brown-out / reset mid-operation (during TX, during DMA, during mailbox command, during flash write) | Power/reset sequencer; TOPO-7 PSU | DEV, PSI | MEM, SEC, HIF |
| FC-13 | Crypto engine faults: wrong tag, engine error status, engine timeout, key-store access denial, RNG health-test failure | SEC responder error modes (BLK); error-injection registers (DEV) | BLK, DEV | SEC, TLS |
| FC-14 | Malformed / fuzzed Ethernet, IP, ICMP, ARP/ND, DHCP, DNS packets | Grammar-based and mutation fuzzers via TN/virtual peers | BLK, DEV, CONF | MAC, L3 |
| FC-15 | Malformed / fuzzed TCP segments (option lengths, flag combinations, out-of-window, RST/SYN attacks) | Fuzzers; TN scripts | BLK, DEV, CONF | TCP |
| FC-16 | Malformed / fuzzed TLS records and handshake messages (lengths, unknown types, illegal order, oversize, bad padding, invalid ECDHE points) | tlsfuzzer, TLS-Anvil, record mutator | BLK, DEV, CONF | TLS |
| FC-17 | Malformed mailbox commands / register sequences from host | REG fuzzer through driver BFM and DEMU-equivalent path on hardware | BLK, DEV | REG, MGT |
| FC-18 | Firmware update interruption (power loss / reset / link loss at each phase), corrupted image, wrong signature, rollback attempt | TOPO-7 + SEC FW-update flow | DEV, PSI | SEC, MGT |
| FC-19 | Clock faults: reference clock loss / ppm offset at limits (+/-100 ppm) | Link model, clock model | BLK, DEV | PHY, MEM |
| FC-20 | Timer faults: timer-wheel overflow, simultaneous expiry of many timers | Time acceleration (Section 9) + load | BLK, DEV | TCP, L3 |

### 8.2 Injection campaign rules

- **EN-VER-037** [MUST] For each fault class, the FI campaign MUST cover injection at every protocol/state phase that the owning module's state machines define. Example: FC-12 is injected in each defined power/reset phase, and FC-01 in each TCP state that has an outstanding timer. Coverage is measured by the cross `fault_class x target_state` covergroup (Section 11.3, CG-FI-01).


- **EN-VER-038** [MUST] Fuzz campaigns (FC-14..FC-17) MUST run for at least the budgets in Section 13.5 per release, MUST use coverage feedback where the platform allows (P-SIM/P-EMU coverage or firmware instrumentation), and every crash, hang, assertion, or leak found MUST be minimized and added as a permanent regression test.


### 8.3 Expected outcomes (generic oracle)

Unless the owning module defines more specific behavior, every injected fault is judged against this
oracle:

| Outcome property | Check |
|------------------|-------|
| O1 No hang | DUT keeps processing unaffected flows; watchdogs not triggered unless the fault is defined as fatal |
| O2 No silent data corruption | End-to-end scoreboard (EN-VER-020) reports no corrupted delivered bytes; corrupted input is dropped or reported |
| O3 Containment | Faults on one connection/queue do not affect others beyond documented shared-resource effects |
| O4 Detection and reporting | The defined counter increments and the defined MGT error event is emitted with the correct source and severity |
| O5 Recovery | After the fault is removed, the DUT returns to full function within the spec-defined bound, without a host-driver reload unless the spec requires one |
| O6 No resource leak | End-of-test accounting (EN-VER-007 c) back to baseline |
| O7 Security invariants | No key material, plaintext, or other-session data exposed; no downgrade; secure state maintained (Section 15) |
| O8 Host-visible correctness | The socket API returns the error code that the API owner maps to this fault |

- **EN-VER-039** [MUST] Every FI test MUST state which of O1-O8 it checks. O1, O2, O6, and O7 are mandatory for every FI test.


---

## 9. Test-visible requirements on other modules (design-for-test asks)

VER cannot impose requirements on another module's file. The items below are **proposals**, except
where a sibling file has already accepted them (noted in the table). Each open item is tracked in
Section 17. Until an owner accepts an item, tests that depend on it are marked `blocked-dft`.

### 9.1 Nested test-mode model (Project Lead ruling, 2026-12-04)

ARCH test mode (EN-ARCH-014, EN-ARCH-020) and the SEC lifecycle state `TEST` (SEC 31 Section 9) are
distinct. They are **nested**, as ruled by Project Lead (and, per that ruling, by the Systems Architect
and the Security Engineer):

1. ARCH test mode MAY be entered only while the device is in lifecycle `TEST`, and only by the
   Security Engineer's authenticated procedure.
2. Leaving lifecycle `TEST` (a forward lifecycle transition, a reset or power loss that leaves `TEST`,
   or a mid-operation transition out of `TEST`) MUST force ARCH test mode off.
3. ARCH test mode is unavailable in every later lifecycle state (PROVISIONING, SECURED, RMA,
   DECOMMISSIONED). It MUST NOT be re-entered after the device has left `TEST`.
4. The IF-12 and IF-17 test operations `tm_seed`, `tm_reseed`, `tm_status`, `tm_scale`, `tm_warp` and
   `tm_freeze`, and IF-10 EPHEMERAL `key_import` for RFC 8448 replay, require ARCH test mode to be
   **active**. If it is not, they MUST return `ST_PERM` (EN-IFC-029, EN-ARCH-020).
5. Non-security diagnostics — loopbacks, counters, and snapshots that expose no secrets — are **not**
   test mode. They MUST work in every lifecycle state in which the device is operational, via MGT.

This closes OI-VER-08 (citing this ruling, OI-ARCH-21, EN-ARCH-020 and EN-IFC-029). VER's tests
(Section 9.4) check both sides of the boundary. They do not rename either concept.

```mermaid
stateDiagram-v2
  [*] --> RAW
  RAW --> TEST: factory
  state TEST {
    [*] --> tm_off
    tm_off --> tm_on: SEC procedure (EN-ARCH-014)
    tm_on --> tm_off: exit test mode, or leave TEST / reset / power loss
  }
  TEST --> PROVISIONING: forward only; tm forced off
  PROVISIONING --> SECURED: test mode unavailable
  SECURED --> RMA
  SECURED --> DECOMMISSIONED
  RMA --> DECOMMISSIONED
  note right of tm_on: tm_* and secret-exposing injection allowed
  note right of PROVISIONING: MGT diagnostics still available; no secrets
```

### 9.2 DFT proposals, sorted by gate

#### 9.2.1 Class TM — gated by ARCH test mode (hence only in lifecycle `TEST`)

| DFT ID | Proposal | Owner (hook / gate) | Why VER needs it | OI |
|--------|----------|---------------------|------------------|----|
| DFT-05 | **Deterministic RNG and ephemeral-key injection**, using the IFC v0.7 operations: IF-12 `tm_seed`, `tm_reseed`, `tm_status`; IF-10 EPHEMERAL `key_import` for RFC 8448 replay. While test mode is active, `get` is deterministic from the last `tm_seed` (a `tm_seed` is required before the first `get`). | Security Engineer (CRY/KEY, entry/exit, zeroization, sticky taint, attestation). Hardware Engineer (IF-12 RTL). | RFC 8448 byte-exact tests (EN-VER-029); reproducible TLS failures | Hook specified in IFC; entry/exit protocol still owned by SEC |
| DFT-06 | **Time warp**, using IF-17 `tm_scale` (num/den in [1/1000, 1000/1]), `tm_warp` (advance_us), and `tm_freeze` (**accepted** in PLT: EN-MEM-135, EN-MEM-136). `utc_now` is not warped unless MGT also advances wall clock via `utc_set`. Leaving test mode restores scale 1/1 and unfreezes. | Hardware Engineer (hooks landed). Security Engineer (gate). Protocol Stack and TLS confirm all protocol timers use IF-17. | Long-timer conformance (2 h keepalive, 1-day leases, 2MSL) within CI budgets | OI-VER-09 (narrowed; HW accepted, timer-use confirmation remains) |
| DFT-03s | **Secret-exposing (class S) error injection**, test-mode only (EN-REG-126, EN-SEC-143): CRY tag-fail / engine error / RNG health (MGT Table 7.6 ids 0x0080-0x0083); KEY-store ECC; and EN-MEM-435 (ITCM/DTCM/IPC/timer RAM ECC, access type `TM`). Refused with `PERMISSION` / `ST_PERM` when the latch is off, in every lifecycle (EN-VER-040). | Security Engineer (CRY/KEY hooks and gate). Hardware Engineer (EN-MEM-435 landed). | FI of T15/T17; SV-17; negative test with the latch off | OI-VER-06 (narrowed; class S split accepted, CRY/KEY hook IDs still with SEC) |
| DFT-04s | **Full / lossless IF-20 trace** (backpressure, not lossy), a VER ask (not yet in ARCH): lossless (backpressure) IF-20 as a test-mode oracle, still MUST NOT carry key material or TLS plaintext (EN-IFC-026). Secret-free IF-20 is a Class-MGT diagnostic (EN-ARCH-021, DFT-04n). | Hardware Engineer (buffer/pins). Host SW Interface Engineer (MGT, IF-20). Security Engineer (gate). | Post-silicon visibility (EN-VER-019) as an oracle, only in test mode | OI-VER-07 (lossless option) |

#### 9.2.2 Class MGT — always-available diagnostics (every operational lifecycle state, via MGT; not test mode)

These MUST expose no key material and no TLS plaintext. They MAY still require an MGT privilege.

| DFT ID | Proposal | Owner | Why VER needs it | OI |
|--------|----------|-------|------------------|----|
| DFT-01 | **Loopback modes**: (a) PHY PCS/PMA near-end, PCS far-end, external-PHY (**accepted**: EN-PHY-220..222); (b) MAC internal loopback (**accepted**: EN-MAC-220, EN-MAC-221); (c) HIF DMA and packet-ring loopback (**accepted**: EN-HIF-260, EN-HIF-261; available in every lifecycle, no test-mode gate); (d) on-device socket loopback (**accepted**: EN-L3-564, EN-TCP-564; works with the link down). A PHY/MAC loopback change drops the link (EN-PHY-222). | Hardware Engineer (hooks landed). Protocol Stack Engineer for (d) (accepted). Host SW Interface Engineer (MGT SELF_TEST bits 2-4). | Layer isolation at DEV and PSI; bring-up without a peer | OI-VER-04 (closed) |
| DFT-02 | **Counters**: MAC (**accepted**: EN-MAC-180..184), HIF (**accepted**: EN-HIF-241, EN-HIF-242, EN-HIF-245), PBM/device drop counters (**accepted**: EN-MEM-380..382, EN-PHY-283), L3/L4 (**accepted**: EN-L3-560, EN-TCP-560), plus TLS counters (owner IDs still to be confirmed). Width, wrap and clear-on-read as specified by each owner. | Hardware Engineer (hooks landed). Protocol Stack Engineer (NET/XPT accepted). Security / Host SW Interface Engineers (TLS, MGT). | Oracle O4; PERF diagnostics | OI-VER-05 (narrowed) |
| DFT-08 | **Drop-reason codes** at every drop point (complements EN-ARCH-018). HW tables **accepted**: EN-PHY-283, EN-MAC-200..202, EN-HIF-240, EN-MEM-380..382. NET-local and XPT-local tables **accepted** (EN-L3-562, EN-TCP-561). The device-wide code space remains OI-L3-05 / OI-TCP-18 / OI-MAC-06. | Hardware Engineer (hooks landed). Protocol Stack Engineer (NET/XPT accepted locally). Security Engineer (TLS). Host SW Interface Engineer (MGT, device-wide enum). | Oracle O4; fuzz triage | OI-VER-05 (narrowed) |
| DFT-07 | **Secret-free snapshots**: HW buffer accounting **accepted** (EN-MEM-077, EN-MEM-078, EN-MEM-028 `acct_snap` and `*_BUF_HELD`; EN-MAC-184; EN-HIF-246). NET (**accepted**: EN-L3-563, EN-L3-565) and XPT (**accepted**: EN-TCP-562, EN-TCP-563, EN-TCP-565). Still needed: `*_BUF_HELD` in NET/XPT/TLS/CRY/SCE (OI-MEM-14), TLS session state with no secrets, SCE socket table, and REG/MGT opcodes. | Hardware Engineer (hooks landed). Host SW Interface Engineer (SCE, MGT/REG). Protocol Stack Engineer (NET/XPT accepted; BUF_HELD still asked). Security Engineer (TLS). | End-of-test leak checks (EN-VER-007 c) on hardware | OI-VER-10 (narrowed) |
| DFT-03n | **Non-secret (class N) error injection**, privileged CFG / `TEST_INJECT` in every lifecycle, no test-mode gate (**accepted** as EN-REG-126 and MGT Table 7.6): EN-PHY-182 (`PHY_FAULT_INJ`), EN-MAC-222 (FCS / TX error / RX no-buffer), EN-HIF-262/263 (DMA error, SPI CRC), EN-MEM-424/425 (alloc fail, packet-SRAM ECC). Readable status is always available. | Hardware Engineer (hooks landed). Host SW Interface Engineer (REG EN-REG-126, MGT 7.6). | FI at DEV/PSI, including on a SECURED part | OI-VER-06 (narrowed; class N accepted) |
| DFT-04n | **Secret-free IF-20 trace** (**accepted in principle**: EN-ARCH-021, EN-IFC-026): a non-security diagnostic, available in every lifecycle state via MGT, never carrying keys or TLS plaintext. VER still asks for a timestamp base shared with IF-19, per-block source masks, and host-ring / X-07 export. Lossy is acceptable for this class. | Hardware Engineer (buffer/pins). Host SW Interface Engineer (MGT). Security Engineer (EN-IFC-026). | Triage on silicon; not an oracle | OI-VER-07 (shared timestamp, masks); OI-SEC-18 (TEST_INJECT / debug-path split) |
| DFT-09 | **Firmware assertions and fatal-error record** (no secrets), readable after recovery. | Hardware Engineer (MEM / firmware runtime). Host SW Interface Engineer (MGT). | FI and soak triage | OI-VER-14 |
| DFT-10 | **Built-in self-test**: memory BIST, crypto KATs at boot, loopback self-test. **Accepted** in MEM: EN-MEM-427, EN-MEM-428 (boot MBIST), EN-MEM-432 (production test flow), EN-MEM-433 (build-config readout). Ownership remains as OI-VER-25 (closed): Hardware Engineer owns production test; Security Engineer owns OTP procedure and lifecycle gating; VER consumes results as PSI inputs (Section 14.4). | Hardware Engineer (hooks landed); Security Engineer (KATs, OTP). | PSI; field diagnostics | OI-VER-25 (closed) |
| DFT-11 | **Board/silicon hooks**: JTAG/boundary scan, scan, clock observation (**accepted**: EN-MEM-429..433, EN-PHY-300, EN-PHY-301). IDCODE and BYPASS remain readable; TAP debug, scan, MBIST-manual and OTP programming are refused unless `scan_allowed` or `DBG_EN` permit them (EN-MEM-429), which meets the SEC proposal in OI-SEC-18 for a hardware-limited path on assembled boards. JTAG lockout remains SEC's (EN-SEC-090..093), independent of ARCH test mode. | Hardware Engineer (hooks landed); Security Engineer (lockout). | PSI | OI-VER-25 (closed); OI-SEC-18 DFT-11 residual answered from VER |
| DFT-12 | **Feature/capability register** reporting the ARCH Section 2 `FEAT_*` tags, `N_SOCKETS`, `N_TLS_SESSIONS`, and versions. REG (40) already provides CAP0/CAP2 and IDENTIFY page 1 (EN-REG-091). | Host SW Interface Engineer (REG; largely accepted). | Automatic test selection (EN-VER-060) | OI-VER-23 closed as superseded |

### 9.3 Verification obligations for the boundary

The EN-VER requirements below oblige the verification program to test the nested model, whatever
further detail SEC gives the entry procedure.

- **EN-VER-040** [MUST] The verification program MUST include tests showing that every Class-TM operation in Section 9.2.1, including IF-12 `tm_seed`, `tm_reseed` and `tm_status`, IF-17 `tm_scale`, `tm_warp` and `tm_freeze`, IF-10 EPHEMERAL `key_import`, secret-exposing error injection, and lossless IF-20 trace enablement, is rejected with `ST_PERM` (or the defined error) whenever ARCH test mode is not active, and that this is true in every lifecycle state, including lifecycle `TEST` with test mode off. These tests MUST run in every release regression on P-SIL. *Ref:* EN-ARCH-020, EN-IFC-029.

- **EN-VER-041** [MUST] The verification program MUST include tests showing that entry to ARCH test mode succeeds only while the device is in lifecycle `TEST` and only via the Security Engineer's authenticated procedure, and that unauthorized entry attempts fail in every lifecycle state, including during firmware update and across every reset type. *Ref:* EN-ARCH-014, EN-ARCH-020.

- **EN-VER-042** [MUST] The harness MUST NOT require ARCH test mode, or lifecycle `TEST`, for any CONF, IOP, or PERF test used as release evidence, except the RFC 8448 trace tests and tests explicitly marked `needs-test-mode` in the matrix. Release evidence for normal behavior MUST be gathered on the production (SECURED) configuration, using Class-MGT diagnostics where needed.

- **EN-VER-068** [MUST] For each of RAW, TEST (with test mode off), PROVISIONING, SECURED, RMA and DECOMMISSIONED, a test MUST issue every `tm_*` operation and an EPHEMERAL `key_import` and MUST observe `ST_PERM` (or the defined error), with no change to DRBG state, timer rate, or key store.

- **EN-VER-069** [MUST] A test MUST demonstrate that an authenticated attempt to enter ARCH test mode succeeds in lifecycle `TEST` and fails in every other lifecycle state, including after the device has left `TEST` for a later state.

- **EN-VER-070** [MUST] Tests MUST demonstrate that leaving lifecycle `TEST` forces ARCH test mode off in each of the following cases: a forward lifecycle transition, a warm reset, a power-on reset, a power loss, and a mid-operation transition that occurs while a `tm_*` or deterministic `get` is in flight. After the force-off, in-flight operations MUST complete with `ST_PERM` or `ST_ABORTED`, and the subsequent state MUST show no leftover deterministic-DRBG or warped-time behavior (`tm_status` reports inactive, or the operations themselves return `ST_PERM`). *Ref:* EN-ARCH-020.

- **EN-VER-071** [MUST] A test MUST demonstrate that after the device has left lifecycle `TEST`, ARCH test mode cannot be re-entered, including after reset or power loss in the later state.

- **EN-VER-072** [MUST] For each operational lifecycle state, a test MUST run the Class-MGT diagnostics of Section 9.2.2 (loopbacks that the build implements, counters, and secret-free snapshots) via MGT and MUST observe success, and MUST scan the returned data for provisioned test-key and plaintext patterns (Section 15.4) with zero matches.

- **EN-VER-073** [MUST] The nested lifecycle × ARCH-test-mode machine MUST be covered by covergroup CG-TM-01 (Section 11.3). Closure for a release requires 100% of the legal edges and 100% of the defined-illegal pairs in that covergroup.

### 9.4 Tests and matrix rows for the boundary

| Test ID | Req IDs | Stimulus (summary) | Expected | Level / platform | Covergroup |
|---------|---------|--------------------|----------|------------------|------------|
| VT-SEC-VER-0040 | EN-VER-040, EN-ARCH-020, EN-IFC-029 | In each lifecycle state, with test mode off, issue every Class-TM op | `ST_PERM`; no side effects | SEC, PSI; P-SIM, P-SIL | CG-TM-01 illegal tm_* |
| VT-SEC-VER-0041 | EN-VER-041, EN-ARCH-014 | Authorized and unauthorized entry attempts in each lifecycle state, during FW update, across reset types | Success only in `TEST` via the SEC procedure; otherwise fail | SEC, PSI | CG-TM-01 enter |
| VT-SEC-VER-0042 | EN-VER-042 | Inventory of CONF/IOP/PERF release tests | None requires test mode or lifecycle `TEST` except RFC 8448 and `needs-test-mode` | STA (inspection) plus a SECURED dry-run | — |
| VT-SEC-VER-0068 | EN-VER-068 | As EN-VER-068 | `ST_PERM`; DRBG/timer/key store unchanged | SEC, PSI | CG-TM-01 |
| VT-SEC-VER-0069 | EN-VER-069 | Enter test mode in `TEST`; repeat the same procedure in every other state and after leaving `TEST` | Success only in `TEST` | SEC, PSI | CG-TM-01 enter |
| VT-SEC-VER-0070 | EN-VER-070 | Leave `TEST`, and separately POR / warm reset / power loss / mid-`tm_*` abort, while test mode is on | Test mode off; in-flight `ST_PERM`/`ST_ABORTED`; no leftover warp or seeded DRBG | SEC, FI, PSI | CG-TM-01 exit/reset |
| VT-SEC-VER-0071 | EN-VER-071 | After leaving `TEST`, attempt re-entry, then reset/power-loss and attempt again | All attempts fail | SEC, PSI | CG-TM-01 no-reenter |
| VT-SEC-VER-0072 | EN-VER-072 | Class-MGT loopback, counter read, and secret-free snapshot in each operational lifecycle state | Success; secret scan clean | DEV, HDRV, SEC, PSI | CG-TM-01 mgt_diag |
| VT-SEC-VER-0073 | EN-VER-073 | Directed sequence walking every CG-TM-01 legal edge and defined-illegal pair | Covergroup 100%; illegal pairs rejected | SEC, PSI | CG-TM-01 all |

These rows are part of the conformance matrix (Appendix A, VER and ARCH/IFC entries). Status is `planned` until the SEC entry procedure and the remaining DFT hooks land.

## 10. Performance, stress, and soak

Defaults in this section are the ARCH v0.12.2 values `N_SOCKETS` = 8, `N_TLS_SESSIONS` = 4,
`PKT_MEM_SIZE` = 2 MiB (Scott, 2026-12-04 19:14 PT, America/Los_Angeles) and the derived `TMR_CAP` = 102 (EN-ARCH-023).
Counts, stress/exhaustion cases, coverage bins and PERF targets are parametric on those names
(Section 10.6, EN-VER-074). Hard-coded 64-socket or 32-session defaults MUST NOT be used.

### 10.1 Metrics

| Metric ID | Metric | Method | Unit |
|-----------|--------|--------|------|
| PM-01 | L2 frame throughput (no loss) per frame size 64, 128, 256, 512, 1024, 1280, 1518 (+jumbo) | RFC 2544 s26.1 via MAC loopback (DFT-01c) and host DMA path | frames/s, % line rate |
| PM-02 | Frame-loss rate vs offered load | RFC 2544 s26.3 | % |
| PM-03 | Latency (store-forward) host-to-wire and wire-to-host, distribution | RFC 2544 s26.2, hardware timestamps | us, p50/p99/p99.9/max |
| PM-04 | Single-connection TCP goodput, each direction, MSS 1460 and 1220 (v6) | RFC 6349 | Mb/s |
| PM-05 | Aggregate TCP goodput over N concurrent connections | RFC 6349 | Mb/s |
| PM-06 | TLS 1.3 goodput per AEAD suite (AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305) single and aggregate | RFC 6349 adapted | Mb/s |
| PM-07 | TCP connection setup rate (SYN->established->close) | RFC 3511 s5.2-style | conn/s |
| PM-08 | TLS full handshakes/s, per key exchange group and certificate type; and resumptions/s | RFC 3511-style | hs/s |
| PM-09 | Maximum concurrent TCP connections / TLS sessions established and sustained | RFC 3511 s5.1-style | count |
| PM-10 | Socket API call latency (send/recv small message round trip device-to-host) | Timestamped host trace | us |
| PM-11 | Host CPU utilization at PM-04/PM-06 goodput on the reference PC and MCU | Host profiler | % CPU |
| PM-12 | Power consumption idle / at PM-05 load (if MEM specifies budgets) | Board rail sense | W |
| PM-13 | Time to link up and to first DHCP lease from cold boot | Timestamped | ms |

### 10.2 Measurement validity

- **EN-VER-043** [MUST] Each PERF run MUST include a calibration step. The calibration replaces the DUT with a reference NIC/host path (or uses a direct traffic-generator loop) and shows that the test equipment sustains at least 2x the DUT target for the metric. Otherwise the result is invalid.


- **EN-VER-044** [MUST] PERF results MUST be reported as the median of at least 5 trials, with min and max. A metric passes when the median meets the target and no trial is below 90% of the target.


### 10.3 Performance targets (v1 spec, revisable)

Binding sources so far: EN-ARCH-004 (fast path sustains full-duplex line rate for plain TCP with
MSS >= 1460, and for TLS 1.3 AES-128-GCM with 16 KiB records, aggregated over all connections), the
settled defaults `N_SOCKETS` = 8 and `N_TLS_SESSIONS` = 4, SPI/QSPI SCLK = 50 MHz (SPI 1-lane raw 50 Mb/s;
QSPI 4-lane raw 200 Mb/s), EN-PHY-260 (PHY line rate for frames from 64 B up to the build's maximum size per EN-ARCH-025; 9600 B is FIFO margin only), and TLS (30) Section 16
(1 Gb/s aggregate AES-GCM on a network-bound path; >= 50 full handshakes/s; >= 200 resumptions/s). The
remaining numbers below, together with the PM-11 host-CPU targets and the Host Software API (41)
§9.6 library memory and CPU budgets, are adopted as **v1 spec targets (revisable)** (OI-VER-11 and
OI-VER-17 closed). PERF verdicts are against these targets. A later ARCH or product revision may
replace a number; until then it is the v1 pass criterion. PM-02 (frame-loss vs offered load) and
PM-12 (power) remain measurement metrics in Section 10.1; PM-12 is scored against a MEM budget when
one is published. The reference MCU host in this section is a Cortex-M7 class at about 200 MHz;
API §9.6 states a Cortex-M4 class SPI host for the library budgets. Both budget sets are adopted as
revisable; owners SHOULD align the reference MCU class.

EN-ARCH-004 mixes are **parametric** on the build's `N_SOCKETS` (N) and `N_TLS_SESSIONS` (T). Mixes (a)
plain TCP and (b) TLS 1.3 AES-128-GCM are each run at every distinct value of the set { 1, min(16, N), N }.
At the default N = 8 that is {1, 8} (the mid-point 16 is omitted because it is not less than N). At a
build with N >= 16 it is {1, 16, N}. Mix (c) is run once, at floor(N/2) plain-TCP flows plus
min(T, N-floor(N/2)) TLS flows (4 + 4 at the default). Tests MUST NOT hard-code 16, 64 or 32 as
occupancy; they take N and T from the build manifest. SPI/QSPI verdicts use the per-transport columns,
not the line-rate figures of EN-ARCH-004.

Every row is an explicit host-transport axis (EN-VER-077, EN-VER-078). SPI and QSPI columns are at 50 MHz.

| Metric | 1G / PCIe | 10G / PCIe (`FEAT_10G`) | 1G / SPI 50 MHz (1 lane, raw 50 Mb/s) | 1G / QSPI 50 MHz (4 lane, raw 200 Mb/s) | Source |
|--------|-----------|-------------------------|---------------------------------------|-----------------------------------------|--------|
| PM-01 L2 throughput, 64 B and 1518 B (and 9000 B `FEAT_JUMBO`) | 100% line rate, 0 loss | 100% line rate, 0 loss | n/a on the host path (PHY/MAC loopback still 100% line rate) | n/a on the host path (PHY/MAC loopback still 100% line rate) | EN-PHY-260 (PHY); MAC path: v1 target (revisable) |
| PM-03 latency wire-to-host p99 (1518 B, 10% load) | <= 20 us | <= 10 us | <= 400 us | <= 300 us | v1 target (revisable) |
| PM-04 single TCP connection goodput (MSS 1460) | >= 940 Mb/s each direction simultaneously | >= 9.4 Gb/s | >= 30 Mb/s (~60% of SPI raw) | >= 120 Mb/s (~60% of QSPI raw) | EN-ARCH-004 (aggregate on PCIe); single-connection and SPI/QSPI: v1 target (revisable) |
| PM-05 aggregate TCP goodput, at each EN-ARCH-004 occupancy of mixes (a) and (c) (parametric on `N_SOCKETS` / `N_TLS_SESSIONS`; at the default: 1 and 8, plus mix (c) 4+4) | >= 940 Mb/s each direction | >= 9.4 Gb/s | >= 30 Mb/s | >= 120 Mb/s | EN-ARCH-004 (PCIe); SPI/QSPI: v1 target (revisable) |
| PM-06 TLS 1.3 AES-128-GCM goodput, 16 KiB records, aggregate over `N_TLS_SESSIONS` | >= 920 Mb/s each direction | >= 9.2 Gb/s | >= 25 Mb/s | >= 110 Mb/s | EN-ARCH-004; TLS Section 16 (network-bound figures apply on PCIe) |
| PM-07 TCP connection rate | >= 5,000 conn/s | >= 10,000 conn/s | >= 200 conn/s | >= 500 conn/s | v1 target (revisable) |
| PM-08 TLS 1.3 full handshakes/s (X25519 + ECDSA P-256 cert, server role, up to `N_TLS_SESSIONS` concurrent) | >= 50 hs/s | >= 50 hs/s (PKA-bound) | >= 50 hs/s | >= 50 hs/s | TLS Section 16 (TF-TLS-08 asks for an ID) |
| PM-08b TLS 1.3 PSK-DHE resumptions/s | >= 200/s | >= 200/s | >= 200/s | >= 200/s | TLS Section 16 |
| PM-09 concurrent TCP connections sustained | = `N_SOCKETS` (8 at default) | = `N_SOCKETS` | = `N_SOCKETS` | = `N_SOCKETS` | Scott default; ARCH 7.5 stale 64 |
| PM-09b concurrent TLS sessions sustained | = `N_TLS_SESSIONS` (4 at default) | = `N_TLS_SESSIONS` | = `N_TLS_SESSIONS` | = `N_TLS_SESSIONS` | Scott / ARCH v0.9 default; `N_TLS_SESSIONS` (TF-TLS-01 closed) |
| PM-10 small-message RTT device<->host (64 B) | <= 10 us | <= 10 us | <= 150 us | <= 100 us | v1 target (revisable) |
| PM-11 host CPU at PM-04 rate | <= 10% of one core | <= 30% of one core | <= 70% of the MCU | <= 50% of the MCU | v1 target (revisable) |
| PM-13 cold boot to DHCP lease (excluding server delay) | <= 3 s | <= 3 s | <= 3 s | <= 3 s | v1 target (revisable) |

### 10.4 Stress tests

| Stress ID | Scenario | Pass criterion |
|-----------|----------|----------------|
| ST-01 | Connection churn: open/close at PM-07 target for 1 h, mixed v4/v6, 10% abortive closes, at the default `N_SOCKETS` = 8 | Oracle O1, O6; connection-table occupancy returns to baseline; no TIME-WAIT exhaustion failure beyond spec |
| ST-02 | Connection-table capacity + 1 (N+1 of the build, 9 at the default), repeated 10,000 times, on both host transports | Defined refusal behavior each time (RST, or SYN dropped, per TCP spec); API error per API spec |
| ST-03 | Buffer pressure: aggregate offered load 150% of line rate (PCIe) or 150% of the host-path cap (SPI/QSPI) with a slow-reading host application | No hang; TCP flow control throttles peers; drop counters account for every dropped frame |
| ST-04 | Handshake flood: 2x PM-08 target of incomplete TLS ClientHellos plus SYN flood at the path's offered load | Established sessions keep >= 90% of their goodput; SYN-flood defense per TCP spec; no memory exhaustion |
| ST-05 | Mailbox/command storm: max-rate host commands with random valid opcodes, on both transports | All commands answered; no starvation of data path beyond 10% goodput loss |
| ST-06 | Interrupt storm / moderation extremes, on both transports | No lost completions; CPU bounded per HIF moderation spec |
| ST-07 | Small-packet stress: 64 B UDP at the path's offered load both directions with the host ring nearly full | Drops attributed; no ring corruption |
| ST-08 | Section 10.6 sweep at the default build: occupancy N-1 / N / N+1 for sockets (7/8/9) and TLS sessions (3/4/5), plus `N_INT_CONN` 7/8/9 and REASM cap/cap+1 | Success at N-1 and N; specified refusal at N+1; IF-18 occupancy returns to baseline |

### 10.5 Soak

- **EN-VER-045** [MUST] A release candidate MUST pass a 72-hour soak on P-SIL, on TOPO-3 with profile IMP-WAN, plus a mixed workload: 50% of PM-09 concurrent connections with 30% of them TLS, continuous transfers with end-to-end checking (EN-VER-020), periodic churn (ST-01 at 10% rate), one link flap per hour, and one DHCP renewal per hour. Pass means 0 data-integrity errors, 0 hangs, 0 unplanned resets, memory/buffer high-water marks flat (no upward trend greater than 1% per 24 h after the first hour), and no counter anomalies. At the default build this is 4 concurrent connections, of which at least one is TLS. The soak MUST be run once on the PCIe host and once on the SPI/QSPI host (EN-VER-077).

A 7-day soak SHOULD be run once per silicon revision.



### 10.6 Capacity parameter sweep and host-transport axis

ARCH v0.12.2 publishes the defaults and the supported ranges, including `N_LINKS` (1-4). `N_INT_CONN` and `TMR_CAP` are **derived**
per device (EN-ARCH-022, EN-ARCH-023), not independent build knobs. The retired name `TCP.INTERNAL_MAX`
MUST NOT appear in tests or oracles.

| Parameter | Default | Min | Max | Runtime occupancy at a given build | Source |
|-----------|---------|-----|-----|------------------------------------|--------|
| `N_SOCKETS` | 8 | 4 | 1024 | N-1 / N / N+1 (7 / 8 / 9 at the default; 3 / 4 / 5 at min; 1023 / 1024 / 1025 at max) | ARCH 7.5 (v0.12.2) |
| `N_TLS_SESSIONS` | 4 | 0 | `N_SOCKETS` of that build (8 at the default-N build; 1024 at max-N) | T-1 / T / T+1 (3 / 4 / 5 at the default) | ARCH 7.5 |
| `N_INT_CONN` | 8 (derived) | 8 at `L3.LIF_MAX` = 1 | 14 at `L3.LIF_MAX` = 4 (formula 2×`L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2) | Internal-connection occupancy to the derived cap, and cap+1 refused to `owner=NET`; host sockets cannot consume these entries | EN-ARCH-022; not swept as an independent build parameter; vary `L3.LIF_MAX` to change it |
| `TMR_CAP` | 102 (derived at 8/4; closed form of ARCH 7.5) | 78 at 4/0 and 90 at 4/4 (PLT 80 and 96) | 5,190 at 1024/1024 (PLT 5,200; ARCH range maximum) and 3,654 at 1024/256 (PLT 3,664) | Concurrently armed IF-17 timers <= `TMR_CAP`; each consumer <= its ARCH budget; `ST_LIMIT` is a defect (EN-IFC-030). PLT implements the capacity rounded up to 16 (112 at 8/4), so cap+1 refusal is not asserted; the sweep includes both maximum points and the IF-17 monitor checks that PLT capacity >= `TMR_CAP` at each | EN-ARCH-023, EN-IFC-030, OI-ARCH-26 |
| `N_TW_ENTRIES` | 4 × `N_SOCKETS` (= 32 at default) | derived | derived | occupancy to the derived cap, and cap+1 eviction (EN-TCP-393) | TCP v0.4 |
| `L3.REASM_CTX_MAX` | 8 | 1 | 64 | N-1 / N / N+1 at the default; also 1 and 64 as min/max builds | EN-L3-106 |
| `L3.REASM_BYTES_MAX` | 32 KiB | 8 KiB | 256 KiB | fill to the cap and cap+1 (evict oldest) | EN-L3-106 |
| `PKT_MEM_SIZE` | 2 MiB | 1 MiB | 64 MiB (DRAM above on-chip capacity) | Builds at 1 MiB, 2 MiB and 64 MiB; formula result of ARCH 7.6 MUST be satisfied (EN-ARCH-016) | ARCH 7.5, 7.6 |
| `TCP.MEM_POOL_BYTES` | 900 KiB required at the default N=8 / 2 MiB (TCP v0.4 formula, 10% margin) | follows `PKT_MEM_SIZE` and N | follows `PKT_MEM_SIZE` and N | pressure states of TCP §15.2 | TCP v0.4; ARCH 7.6 |
| `N_LINKS` | 1 | 1 | 4 | occupancy 1, 2, max (4) and max+1 refused (EN-VER-098) | EN-ARCH-028 |
| `FEAT_PKT_SPI` | tag (on or off) | — | — | Packet-path HDRV/DEV/PERF/FI on SPI/QSPI run when the tag is on; otherwise `n/a-tag` | ARCH v0.11+ (bit 15); EN-VER-099 |

- **EN-VER-074** [MUST] Every default-dependent test, performance target, stress or exhaustion case, soak mix, and coverage bin in this plan MUST use the ARCH v0.12.2 defaults `N_SOCKETS` = 8, `N_TLS_SESSIONS` = 4, `PKT_MEM_SIZE` = 2 MiB and the derived `TMR_CAP` = 102 (EN-ARCH-023; 100 was the v0.9 value), unless it is an explicit non-default point of the Section 10.6 sweep. Hard-coded counts of 64 sockets, 32 TLS sessions, 4 MiB packet memory, or a fixed IF-17 timer count MUST NOT appear as defaults.

- **EN-VER-075** [MUST] Every capacity-dependent test MUST be run, on each published build in the sweep, at the build's configured capacity N and at the occupancy points N-1 and N+1 (N+1 MUST be refused with the specified error or drop). The required builds are the minimum, the default, and the maximum supported value of that parameter, as in the table above. `N_INT_CONN` and `TMR_CAP` MUST be taken from the EN-ARCH-022 / EN-ARCH-023 formulas for the build; tests MUST NOT treat them as independently programmed counts, and MUST NOT use the retired name `TCP.INTERNAL_MAX`. `TMR_CAP` has no N+1 refusal point: PLT provides at least `TMR_CAP` timers and implements the value rounded up to 16 (ARCH OI-ARCH-26), so the `TMR_CAP` checks are (i) the total of concurrently armed IF-17 timers never exceeds `TMR_CAP` and (ii) each consumer stays within its ARCH §7.5 budget; `ST_LIMIT` on a timer request below the budget is a defect.

- **EN-VER-076** [MUST] The sweep of `N_TLS_SESSIONS` MUST include a 0-session build (min) and a build with `N_TLS_SESSIONS` = `N_SOCKETS` of that build (max). Occupancy tests at the default build are 3 / 4 / 5 sessions.

- **EN-VER-077** [MUST] The HDRV, socket-API, DEV, PERF and FI suites MUST be executed on both v1 host transports: PCIe (`FEAT_PCIE`) and SPI/QSPI (`FEAT_QSPI`), at the strap/board that selects each (EN-ARCH-015). A result obtained on only one transport MUST NOT be used as release evidence for the other. Topologies TOPO-1, TOPO-6 and TOPO-7 MUST be instantiated as a PCIe variant and an SPI/QSPI variant (TOPO-1-PCIE, TOPO-1-SPI, TOPO-6-PCIE, TOPO-6-SPI, TOPO-7-PCIE, TOPO-7-SPI).

- **EN-VER-078** [MUST] PERF verdicts on the SPI/QSPI transport MUST be scored against the SPI 50 MHz and QSPI 50 MHz columns of Section 10.3, not against the PCIe line-rate columns. SPI means 1 lane at 50 MHz (raw 50 Mb/s); QSPI means 4 lanes at 50 MHz (raw 200 Mb/s), unless HIF (12) publishes a different clock or lane count.

- **EN-VER-079** [MUST] The smoke regression tier MUST include E2E-01 (or the HDRV API smoke) on both the PCIe-sim and the SPI-sim host models (and, on silicon, on both TOPO-1-PCIE and TOPO-1-SPI).

- **EN-VER-080** [MUST] Covergroup CG-CAP-01 (Section 11.3) MUST cross host transport (PCIe, SPI 1-lane, QSPI 4-lane) with each defined capacity sweep point of Section 10.6. EN-ARCH-004 occupancy points are the parametric set of Section 10.3, not a hard-coded list.

- **EN-VER-098** [MUST] `N_LINKS` MUST be a sweep axis of the verification program. The official default is 1 and the official range is 1-4 (EN-ARCH-028). Tests MUST include a 2-link build (`N_LINKS` = 2) and the occupancy sweep 1, 2, max (4) and max+1 (refused). A full second link *module type* (Wi-Fi, `FEAT_WIFI`) stays `n/a-tag` in v1, except that EN-VER-119 runs CS-LAI against a synthetic non-Ethernet placeholder BFM. `link_id` MUST appear on every LAI, steering, counter and host-visible link record used in these tests.

- **EN-VER-099** [MUST] Packet-path suites on SPI/QSPI (TOPO-9-SPI, TOPO-10-SPI, and the SPI/QSPI columns of EN-VER-085..088) MUST be gated by `FEAT_PKT_SPI`. When the tag is off those cases are `n/a-tag` and MUST NOT be treated as a fail. PCIe packet-path cases are not gated by this tag.

### 10.7 Package axis (SPI-only option)

MEM 13 §17.2 proposes, besides the 196-ball package (PCIe, SPI/QSPI and SerDes bonded), a 144-ball SPI-only
package of the same die: PCIe and SerDes balls are absent, `VDDA_PCIE` is not bonded (HIF 12 §16), Ethernet is
RGMII only (PHY 10: only `1G_RGMII` is available), the packet path exists only with `FEAT_PKT_SPI` (ARCH
OI-ARCH-35) and the 1.5 MiB packet-memory cost-down is possible only there (ARCH OI-ARCH-28, DS 60). ARCH
v0.13.1 EN-ARCH-048 (§3.3) records the option as a [MAY]: the die still implements both transports (EN-ARCH-015),
the SKU cannot select PCIe, and feature tags and `CAP_FEAT` describe the shipped part (die build and package
bonding together): `FEAT_PCIE` reads 0 and `FEAT_L2PT` follows `FEAT_PKT_SPI` (EN-ARCH-030). Packet-memory
cost-down to 1.5 MiB remains withdrawn for any package that bonds PCIe and is only a MAY for this package.
OI-VER-35 and TF-ARCH-10 are closed.

- **EN-VER-130** [MUST] The verification program MUST carry the package as a build axis `PKG` in the build manifest, beside the feature tags and the Section 10.6 parameters, with the values `PKG-FULL` (PCIe, SPI/QSPI and SerDes bonded) and `PKG-SPI` (the SPI-only option). The option is a MAY (EN-ARCH-048): if the SKU is not built, every `PKG-SPI` case is `n/a-tag`, and if it is built, every case below is mandatory for it. `PKG-SPI` MUST be handled as a VER pseudo-tag (Section 13.7): every `PKG-SPI` case is `n/a-tag` unless the DUT is a `PKG-SPI` part (silicon) or a `PKG-SPI` build model (pre-silicon), and the same suites run unchanged on `PKG-FULL` in the strap-selected SPI/QSPI mode. Release evidence for `PKG-SPI` MUST come from `PKG-SPI` builds for the pin, strap and absent-function behavior of EN-VER-131, and MUST NOT be replaced by `PKG-FULL` runs in SPI strap mode; the converse also holds (extends EN-VER-077). CG-CAP-01 gains the coverpoint `package` (`PKG-FULL`, `PKG-SPI`) crossed with `host_transport`; the bins (`PKG-SPI`, PCIe) are illegal bins and MUST be shown unreachable.

- **EN-VER-131** [MUST] On a `PKG-SPI` DUT, tests MUST show: (a) the `HOST_SEL` strap fallback (EN-MEM-300) selects SPI or QSPI for every strap value applied to the pins that exist, PD_HOSTIF PCIe logic is powered off (EN-MEM-221), and the full HDRV socket-API suite, DEV flows and FI campaign pass over SPI and QSPI at 50 MHz (EN-VER-077, EN-VER-078); (b) capability readback describes the shipped part (EN-ARCH-048): `CAP_FEAT` `FEAT_PCIE` = 0, `FEAT_QSPI` = 1, and `FEAT_L2PT` equals `FEAT_PKT_SPI` (EN-ARCH-030); `FEAT_10G` = 0 follows from the absent SerDes balls (PHY 10, DS 60; not stated by EN-ARCH-048); `FEAT_ZCOPY` reads 0 on every v1 part because it is reserved; (c) every absent function is absent and harmless: registers whose Feat tag is off read 0 and ignore writes (REG 40), a command of an absent feature (packet-path opcodes with `FEAT_L2PT` = 0, SerDes or 10G modes) completes with `ST_UNSUPP` (`NOT_SUPPORTED`) and no side effect, and only RGMII at 10/100/1000 Mb/s links up; (d) with `FEAT_PKT_SPI` = 1 the packet-path suites run on SPI/QSPI only, with one TX and one RX queue (`N_PKT_TXQ` = `N_PKT_RXQ` = 1, ARCH §7.5), scored against the SPI/QSPI columns (EN-VER-099, EN-VER-078); with it 0 they are `n/a-tag` and (c) is checked instead; (e) every PCIe-only case, namely the `-PCIE` topology variants, PCIe link training and compliance, PCIe DMA and MSI-X, is `n/a-tag` (`FEAT_PCIE` = 0); (f) if a 1.5 MiB `PKT_MEM_SIZE` cost-down is published for `PKG-SPI` (ARCH §7.6), the sweep adds that point with and without `FEAT_PKT_SPI`, against the ARCH formula minima (1,381,869 B without and 1,544,071 B with the packet path, EN-ARCH-016), and a PCIe build at 1.5 MiB MUST be rejected by the build-configuration check (25,274 B short, OI-ARCH-28). *Ref:* EN-ARCH-048, EN-ARCH-030, EN-MEM-221, EN-MEM-300, HIF 12 §16, PHY 10 (SPI-only note), OI-ARCH-35, CR-23.

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-DEV-VER-0130 | EN-VER-130 | Build-manifest `PKG` plumbing; run each suite on both packages; (`PKG-SPI`, PCIe) bin | Selection per EN-VER-132; illegal bins unreachable | DEV, HDRV | CG-CAP-01 `package` |
| VT-HDRV-VER-0131 | EN-VER-131 (a), (c), (d) | Strap sweep; absent-feature commands; packet path over SPI | As (a), (c), (d) | HDRV, DEV, P-SIL | CG-CAP-01 |
| VT-DEV-VER-0131 | EN-VER-131 (b), (e), (f) | Capability readback; PCIe-only cases; 1.5 MiB build check | As (b), (e), (f) | DEV | CG-CAP-01 |


---

## 11. Coverage model

### 11.1 Coverage kinds

| Kind | What is measured | Source |
|------|------------------|--------|
| Requirement coverage | Fraction of requirement IDs (all modules) with complete, passing verification evidence | Conformance matrix (Section 12) |
| Functional coverage | Covergroups defined below, sampled by monitors at BLK/DEV and by capture analyzers at CONF/IOP/PSI | CoverageDB |
| Protocol state-transition coverage | Every (state, event) -> state edge of every normative state machine | Monitors + state observability (DFT-07) |
| Structural coverage (RTL) | Line/statement, branch, condition/expression, toggle, FSM state and transition | Simulator/emulator |
| Structural coverage (firmware and host SW) | Statement, branch, MC/DC for safety-relevant or security-relevant functions | Instrumented builds |
| Assertion coverage | Each assertion/property both exercised (antecedent hit) and not failed | Simulator/formal |
| Fault coverage | Fault class x target-state cross (CG-FI-01) | FI controller |
| Nested test-mode coverage | Legal and defined-illegal edges of the lifecycle × ARCH-test-mode machine (CG-TM-01) | SEC + REG monitors (`SEC_STATUS.LIFECYCLE`, `DEV_STATUS.TEST_MODE`, `tm_status`) |
| Capacity and transport coverage | Host-transport × capacity sweep points (CG-CAP-01) | HDRV/DEV/PERF monitors; build manifest |
| Packet-path coverage | Descriptor rings, offloads, steering, ARP/ND split, fairness, isolation (CG-PKT-01) | Packet-path BFM, netdev HDRV, isolation scoreboard |
| Interop coverage | Peer matrix cells passed | IOP results |

### 11.2 Covergroup description format

Each covergroup is specified by: ID, sampling point (interface/monitor and event), coverpoints with
bins, crosses with illegal/ignore bins, and the owning level. A bin is **hit** when sampled at least
N times (`at_least`, default 1; given per group). A covergroup's score is hit bins / (total bins - ignore bins).
Illegal bins are assertions: a hit is a test failure.

- **EN-VER-046** [MUST] Every covergroup MUST trace to at least one requirement ID (or to a placeholder module prefix until the module lands), and every illegal bin MUST trace to the requirement that makes it illegal.


### 11.3 Functional covergroups

The bins below are VER's proposal. Concrete values (table sizes, option sets, cipher suites) are
adjusted to match the owning module's spec as it lands (OI-VER-01).

**CG-PHY-01: link and auto-negotiation** (sample: IF-01 signals, IF-02 `link_change` events)

| Coverpoint | Bins |
|------------|------|
| speed | 10M (if supported), 100M (if supported), 1G, 10G (`FEAT_10G`) |
| duplex | full, half (if supported) |
| an_result | success, parallel_detect, fail_timeout, disabled_forced |
| link_event | up, down, flap_short (<100 ms), flap_long |
| cross | speed x an_result; link_event x (traffic_active yes/no) |

**CG-MAC-01: frame characteristics** (sample: IF-29 and IF-01 monitors, both directions)

| Coverpoint | Bins |
|------------|------|
| length | 64, 65..127, 128..255, 256..511, 512..1023, 1024..1517, 1518, 1522 (tagged), jumbo ranges (`FEAT_JUMBO`), runt (<64), giant (>max) |
| dest_type | unicast-own, unicast-other, broadcast, multicast-subscribed, multicast-unsubscribed |
| vlan | untagged, tagged-pcp0..7, priority-tagged (VID 0), double-tagged (if supported), filtered-VID |
| fcs | good, bad |
| ethertype | IPv4, IPv6, ARP, PAUSE (0x8808), unknown |
| cross | length x vlan x direction; dest_type x filter_config; fcs x length |

**CG-MAC-02: flow control** - PAUSE received with quanta 0/1/max/random while TX is busy or idle; PAUSE
transmitted at RX buffer thresholds; PFC per priority (`FEAT_PFC`).

**CG-L3-01: IPv4 header and fragmentation** (sample: IF-30 rx)

| Coverpoint | Bins |
|------------|------|
| ihl | 5, 6..15 (options) |
| options | none, NOP/EOL, RR, timestamp, LSRR/SSRR (must be handled per spec), unknown, malformed length |
| frag | unfragmented, first, middle, last, overlapping, duplicate, out-of-order, timeout (incomplete), tiny first fragment |
| ttl | 0, 1, 2..254, 255 |
| checksum | good, bad |
| dst | own-unicast, broadcast-limited, broadcast-directed, multicast, other (not forwarded), loopback-range, martian |
| cross | frag x checksum; frag x proto(TCP/UDP/ICMP) |

**CG-L3-02: IPv6 and extension headers** - next-header chains (HBH, routing types 0/2/4 handling,
fragment, destination options, unknown), header order legal/illegal, fragment cases (as CG-L3-01, plus
atomic fragments and overlap per RFC 5722), hop limit 0/1/255, flow label set/zero.

**CG-L3-03: ARP and ND cache state machines** - every state of the ND neighbor cache (INCOMPLETE, REACHABLE,
STALE, DELAY, PROBE, plus deletion), each transition from RFC 4861 Appendix C, crossed with event source
(solicited/unsolicited NA, upper-layer reachability confirmation, timer). ARP: request/reply/gratuitous x
cache hit/miss/full.

**CG-L3-04: DHCP client** - DHCPv4 client states (INIT, SELECTING, REQUESTING, BOUND, RENEWING, REBINDING,
INIT-REBOOT, REBOOTING) with every RFC 2131 transition (including NAK in each state, T1/T2/lease expiry, and
DECLINE after conflict detection); DHCPv6 equivalents.

**CG-L3-05: DNS** - query type (A, AAAA, CNAME traversal depth 0..8), response code (NOERROR, NXDOMAIN,
SERVFAIL, REFUSED, FORMERR), truncation (TC=1 -> TCP fallback if supported), ID mismatch, question
mismatch, TTL 0/small/large, cache hit/miss/expired, server timeout x retry count.

**CG-L3-06: ICMP/ICMPv6** - type/code received for each type that L3 or TCP must act on; generated
types; rate limit engaged.

**CG-TCP-01: TCP state machine transitions** (sample: TCP state observability or reference-model shadow,
per connection). The bins are every edge of the RFC 9293 state diagram, plus the RFC 9293 s3.10 event
processing edges:

| From state | Events to cover (each a bin when legal; illegal-event bins check correct handling) |
|------------|--------------------------------------------------------------------------------------|
| CLOSED | passive open, active open, recv any segment (RST response) |
| LISTEN | recv SYN, recv ACK (RST), recv RST (ignore), send (active from listen if supported), close |
| SYN-SENT | recv SYN-ACK (acceptable/unacceptable ACK), recv SYN (simultaneous open), recv RST (valid/invalid), timeout, close |
| SYN-RECEIVED | recv ACK, recv RST (from passive/active open), recv SYN (RFC 5961 challenge ACK), timeout, close |
| ESTABLISHED | recv data in/out of window, recv FIN, recv RST in-window exact/in-window not exact (challenge ACK)/out of window, recv SYN (challenge ACK), close, user timeout |
| FIN-WAIT-1 | recv ACK of FIN, recv FIN, recv FIN+ACK, recv RST, timeout |
| FIN-WAIT-2 | recv FIN, recv data, recv RST, FIN-WAIT-2 timeout (if implemented) |
| CLOSE-WAIT | close, recv RST, send data |
| CLOSING | recv ACK of FIN, recv RST |
| LAST-ACK | recv ACK of FIN, recv RST, retransmit FIN timeout |
| TIME-WAIT | 2MSL expiry, recv retransmitted FIN (restart 2MSL), recv SYN (reuse per RFC 6191 if supported), recv RST (no TIME-WAIT assassination per spec) |

`at_least` = 3 per bin at DEV; crossed with address family (v4, v6) and with TLS on/off (TLS on means the
TLS engine is consuming the stream).

**CG-TCP-02: options negotiation**

| Coverpoint | Bins |
|------------|------|
| MSS | absent (default 536/1220), < 536, 536..1460, 1460, > 1460 (jumbo) |
| window scale | absent, 0, 1..13, 14, >14 (clamped) |
| timestamps | both, local-only, peer-only, none; TS.Recent wrap; PAWS reject |
| SACK-permitted | both, one side, none |
| option layout | canonical, reordered, padded NOPs, unknown option, truncated option, option length 0/1 (malformed) |
| cross | MSS x WS x TS x SACK (all 4-way combos of present/absent) x role (client/server) |

**CG-TCP-03: data transfer and recovery** - segment arrival classes (in-order, out-of-order buffered,
duplicate, partial overlap, beyond window, zero window probe), SACK blocks count (1..4) and patterns,
retransmission triggers (RTO, 3 dup-ACK fast retransmit, RACK-TLP, SACK-based), cwnd phases (slow start,
congestion avoidance, fast recovery, post-RTO), receive window states (open, shrinking-attempt, zero,
reopen via window update, persist timer), Nagle on/off x delayed ACK, keepalive (sent, answered,
exhausted -> abort), user timeout.

**CG-TCP-04: UDP** - datagram size (0, 1, MTU-limit, > MTU with/without fragmentation), checksum
zero (v4)/bad/good, port unreachable generated/received, broadcast/multicast send/recv.

**CG-TLS-01: handshake paths** (sample: TLS reference shadow / TLS events)

| Coverpoint | Bins |
|------------|------|
| role | client, server |
| mode | full 1-RTT, HRR (group mismatch, including hybrid), HRR (cookie), PSK-DHE resumption, PSK-only (if supported), client-auth requested/provided/absent. 0-RTT bins are n/a in v1 (EN-TLS-071..074 deleted). |
| key share group | X25519MLKEM768 (required, EN-TLS-210), x25519, secp256r1, secp384r1 (if supported), unsupported-offered, malformed/truncated ML-KEM share |
| signature scheme | ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384, rsa_pss_rsae_sha256/384, ed25519 (if supported), rsa_pkcs1 (cert-only, per RFC 8446 s4.2.3) |
| cipher suite | TLS_AES_128_GCM_SHA256, TLS_AES_256_GCM_SHA384, TLS_CHACHA20_POLY1305_SHA256 (`FEAT_CHACHA`). TLS 1.2 suite bins are retired with CS-TLS12. |
| cross | role x mode x cipher suite; role x group x signature scheme |

**CG-TLS-02: extensions** - each extension the TLS spec supports, sent/received/absent/duplicated/
malformed/unsolicited: server_name, supported_groups, signature_algorithms(_cert), key_share,
supported_versions (incl. downgrade attempt), psk_key_exchange_modes, pre_shared_key (not last -> alert),
early_data, cookie, max_fragment_length / record_size_limit, ALPN, status_request (if supported),
certificate_authorities, unknown extension (must be ignored).

**CG-TLS-03: alerts** - each RFC 8446 s6 alert, sent by the DUT and received by the DUT, crossed with
handshake phase (before ServerHello, after ServerHello, after Finished) and role. Includes close_notify
in both directions, and truncation attacks (TCP FIN without close_notify).

**CG-TLS-04: record layer** - content type (handshake, application_data, alert, change_cipher_spec compat,
invalid), plaintext length (0, 1, 2^14, 2^14+1 -> record_overflow), ciphertext length limits, padding
lengths (0, small, max), records spanning TCP segments (1 record per segment, many per segment, split
across 2..N segments, 1-byte segments), KeyUpdate (requested/not requested, both directions, at the
sequence-number limit), interleaved handshake fragments.

**CG-TLS-05: certificate validation** - chain length 1..max, valid, expired, not yet valid, wrong name,
wildcard cases, unknown CA, bad signature, wrong key usage/EKU, basic-constraints violation, path length
violation, revoked (if supported), unsupported critical extension.

**CG-SEC-01: crypto engines** - op type x key size x message length classes (0, 1, block-1, block,
block+1, large, max) x AAD length classes; tag failure; engine errors; concurrency (requests from N
sessions interleaved).

**CG-SEC-02: key store** - handle lifecycle (create, use, export-attempt, destroy, use-after-destroy),
policy (purpose mismatch, requester mismatch), slot exhaustion.

**CG-HIF-01: queues and descriptors** (sample: IF-13 monitor and X-02 host model)

| Coverpoint | Bins |
|------------|------|
| ring occupancy at doorbell | empty, 1, half, full-1, full |
| producer index wrap | no wrap, wrap on doorbell, multiple wraps between doorbells |
| descriptor chain length | 1, 2..max-1, max, max+1 (error) |
| buffer alignment/size | aligned, unaligned (if allowed), min, max, zero-length (error/allowed per spec) |
| completion status | each status code in HIF/REG |
| interrupt | MSI-X per vector, legacy/line (SPI), coalesced (timer, count), masked then unmasked with pending |
| cross | ring occupancy x completion status; descriptor chain length x buffer size; interrupt mode x moderation setting |

**CG-HIF-02: host bus** - PCIe TLP types used x completion status (SC, UR, CA, timeout) x MPS/MRRS
settings; SPI mode x lanes (1/2/4) x clock frequency classes x transfer length.

**CG-PBM-01: packet buffer manager (IF-16)** - per pool (RX_INGRESS, TX, SOCK, CTRL): occupancy (0, low, high-water, exhausted, recovery), alloc size classes,
owner (MAC RX, HIF TX, TCP reassembly, TLS), free ordering (LIFO, FIFO, random), crossed with concurrent
requesters.

**CG-REG-01: registers and mailbox** - every register x {read, write, reset value check}; every access type
behavior; every mailbox opcode x every status code; mailbox ownership races (host write during device
ownership).

**CG-MGT-01: telemetry and errors** - every counter observed non-zero, every counter at wrap boundary (or
saturation), every error-event code emitted, every config key set to min/max/invalid.

**CG-FI-01: fault cross** - fault class (FC-01..FC-20) x target state (from the target module's state
machines) x outcome property checked (O1..O8).

**CG-API-01: socket API** - every API call x every documented return/error code x blocking mode
(blocking, non-blocking, timeout) x socket type (TCP, UDP, TLS) x address family.

**CG-X-01: cross-layer crossings** (DEV) - TLS record boundary x TCP segment boundary x HIF descriptor
boundary alignment (aligned, straddling); link flap x TCP state x TLS phase; buffer exhaustion x
TCP state; reset type x active socket count (0, 1, `N_SOCKETS`-1, `N_SOCKETS`, `N_SOCKETS`+1 refused);
host transport (PCIe, SPI, QSPI).

**CG-CAP-01: capacity sweep and host transport** — sampled on the build manifest (`N_SOCKETS`,
`N_TLS_SESSIONS`, `N_INT_CONN`, `L3.REASM_CTX_MAX`, `L3.REASM_BYTES_MAX`, `TCP.MEM_POOL_BYTES`,
`PKT_MEM_SIZE` when published) and on `CAP0` / the host-bus strap.

Coverpoints:

- `host_transport`: PCIe, SPI (1 lane, 50 MHz), QSPI (4 lanes, 50 MHz).
- `package`: `PKG-FULL`, `PKG-SPI` (EN-VER-130); the bins (`PKG-SPI`, PCIe) are illegal.
- `param`: `N_SOCKETS`, `N_TLS_SESSIONS`, `N_INT_CONN`, `L3.REASM_CTX_MAX`, `L3.REASM_BYTES_MAX`.
- `build_point`: min, default, max, as published in Section 10.6 (`N_SOCKETS` 4 / 8 / 1024; `PKT_MEM_SIZE` 1 / 2 / 64 MiB; `N_TLS_SESSIONS` 0 / 4 / N).
- `occupancy`: N-1 (success), N (success, table full), N+1 (refused with the specified error or drop).
- `arch004_mix`: mix (a), mix (b), mix (c), at the parametric occupancies of Section 10.3.

Required crosses: `host_transport` × `param` × `build_point` × `occupancy`, and `host_transport` ×
`arch004_mix`. `N_INT_CONN` and `TMR_CAP` are recorded as derived values of the build, not as independent
`param` bins. Closure is 100% of the defined bins (EN-VER-080).


**CG-TM-01: nested test-mode and lifecycle** — sampled on `SEC_STATUS.LIFECYCLE`,
`DEV_STATUS.TEST_MODE` (or IF-12 `tm_status.active`), and the IF-12/IF-17/IF-10 test-op ports.

Coverpoints:

- `lifecycle`: RAW, TEST, PROVISIONING, SECURED, RMA, DECOMMISSIONED.
- `arch_tm`: off, on, tainted-after-exit (sticky taint after test mode is forced off).
- `event`: `enter_tm_auth`, `enter_tm_unauth`, `exit_tm`, `leave_TEST` (forward lifecycle),
  `POR`, `warm_reset`, `power_loss`, `mid_op_abort`, `tm_star` (each of `tm_seed`, `tm_reseed`,
  `tm_status`, `tm_scale`, `tm_warp`, `tm_freeze`, EPHEMERAL `key_import`), `mgt_diag`
  (loopback, counter read, secret-free snapshot).

Legal-edge bins (all required):

- TEST + off --`enter_tm_auth`--> TEST + on.
- TEST + on --`exit_tm`--> TEST + off (tainted).
- TEST + on --`leave_TEST`--> later-state + off (tainted; test mode forced off).
- TEST + on --`POR` / `warm_reset` / `power_loss` / `mid_op_abort`--> test mode off, per EN-VER-070.
- `tm_star` in TEST + on --> success (or the specified non-`ST_PERM` result).
- `mgt_diag` in every operational lifecycle, with `arch_tm` off or on --> success and no secrets.

Defined-illegal pairs (all required; each MUST be rejected, EN-VER-073):

- `enter_tm_auth` or `enter_tm_unauth` from RAW, PROVISIONING, SECURED, RMA, DECOMMISSIONED
  (including after the device has left TEST).
- `tm_star` when `arch_tm` is off, in every lifecycle including TEST.
- Re-entry after leaving TEST, including after reset or power loss in the later state.

Crosses: `lifecycle` × `arch_tm` × `tm_star` result; `lifecycle` × `mgt_diag` result.
- `enter_tm_auth` with bad signature, replayed nonce, attempt-budget exceeded, or `TM_ENTRIES` exhausted --> refused; latch remains off (EN-VER-109).
- Successful entry and exit --> zeroization complete (Section 15.4 scan) and audit records in the chain, `TM_ENTRIES`, and IF-19 (EN-VER-109).

**CG-PKT-01: L2 packet path, coexistence and isolation** — sampled on ring events, classification
results, ARP/ND outcomes, goodput, and isolation monitors. Bins that depend on an unpublished
owner contract are `blocked-spec` until OI-VER-30 / OI-VER-31 close. Closure for a release that
includes the packet path is 100% of the then-defined bins (EN-VER-092).

| Bin / cross | Values |
|-------------|--------|
| `transport` | PCIe, SPI 1-lane 50 MHz, QSPI 4-lane 50 MHz |
| `ring_event` | RX wrap, TX wrap, RX full, RX empty, TX full, TX empty, head/tail mismatch recovered, irq moderation (timer, count, mask-unmask-pending) |
| `offload` | IPv4 csum, TCP/UDP csum v4, TCP/UDP csum v6, VLAN insert, VLAN strip, offload disabled; `FEAT_TSO` / `FEAT_LRO` / `FEAT_RSS` (behavior per OI-VER-31) |
| `steer` | unicast-to-stack, unicast-to-L2, multicast-to-stack, multicast-to-L2, broadcast-to-stack, broadcast-to-L2, VLAN-tagged, documented drop; never-both is an illegal bin |
| `arp_nd` | stack-owned answered by stack only, host-configured answered by host only, double-reply (illegal), cache-poison attempt rejected |
| `fairness` | both backlogged >= 40% share; starvation <= 10 ms; socket vs L2 flood >= 50% of solo (adopted, EN-VER-088) |
| `isol` | socket payload absent from L2 RX; TLS plaintext/key absent from L2 RX |
| `spoof` | stack MAC src dropped, stack IP src dropped, in-use 4-tuple dropped |
| `starve` | L2 flood does not abort established sockets or TLS sessions |
| `topo` | TOPO-9, TOPO-10 |


**CG-LAI-01: Link Abstraction Interface (module-agnostic)** — sampled on IF-29 (BFM or
real-module monitor). Bins that depend on unpublished LAI fields are `blocked-spec` only if IFC
leaves a field undefined (OI-VER-32 closed; IF-29 IDL has landed).
Ethernet-specific bins belong to CS-ETH / PHY / MAC covergroups, not here. `FEAT_WIFI` bins are a
hook and are not required for v1 closure.

| Bin / cross | Values |
|-------------|--------|
| `bind` | LAI BFM; Ethernet module monitor |
| `link_event` | up, down, flap |
| `caps` | capability and feature report read after reset and after a change |
| `mtu_frame` | min, default, max; oversize dropped and counted |
| `delivery` | TX, RX, in-order, allowed reorder only as specified |
| `backpressure` | flow-control / credit stall and release; no unbounded queue |
| `error_drop` | each specified error and drop reason, with a counter and event |
| `stats` | counters increment as specified; snapshot consistency |
| `power` | each LAI power state and the return to link-up |
| `reset` | LAI reset leaves the interface idle (IFC 3.9) |
| `filter` | unicast address program, multicast add/remove, all-multi if present |
| `timestamp` | present and monotonic if the LAI defines timestamps; else n/a |
| `n_links` | 1 (default); additional values when ARCH v0.10 publishes them |


### 11.4 Protocol state-transition coverage

- **EN-VER-047** [MUST] For every state machine defined normatively in any module (whether as a table or a diagram), the verification program MUST measure transition coverage. The required bins are: every legal (state, event) -> next-state edge, and every (state, event) pair the spec defines as illegal or ignored. The illegal/ignored pairs verify that the response is correct (drop, RST, alert, or ignore).


- **EN-VER-048** [MUST] Module owners' state machines MUST be extracted into the coverage model from their spec tables. When a module's spec gives a state machine only as prose, VER MUST raise a testability finding asking for a table (Section 16).


### 11.5 Structural coverage targets

| Item | Target at BLK exit | Target at release |
|------|--------------------|-------------------|
| RTL line/statement | >= 98% | >= 99% |
| RTL branch | >= 95% | >= 98% |
| RTL condition/expression | >= 90% | >= 95% |
| RTL toggle (ports and registers) | >= 95% | >= 98% |
| RTL FSM states / transitions | 100% / >= 98% | 100% / 100% (each exclusion reviewed) |
| Firmware statement / branch | >= 90% / >= 85% | >= 95% / >= 90% |
| Firmware MC/DC on security-critical functions (secure boot, key store, FW update, lifecycle-`TEST` and ARCH-test-mode entry/exit, record decryption) | >= 90% | 100% |
| Host driver + socket library statement / branch | >= 90% / >= 85% | >= 95% / >= 90% |
| Assertions exercised (antecedent hit) | >= 95% | 100% |

Coverage exclusions (unreachable code, tie-offs, debug-only logic) require a written justification
reviewed by the block owner and VER. Firmware instrumentation is **proposed default (VER), adopted per
Project Lead** (OI-VER-24 closed): whatever toolchain MEM (13) publishes for the control-CPU firmware
runtime, with the numeric targets in the table above.

### 11.6 Closure criteria

- **EN-VER-049** [MUST] Coverage closure for a release MUST meet all of the following:


| Criterion | Target |
|-----------|--------|
| Requirement coverage (MUST requirements, all modules, enabled features) | 100% |
| Requirement coverage (SHOULD requirements) | >= 95%; the rest dispositioned |
| Functional coverage, per covergroup | >= 95%, and 100% for CG-TCP-01, CG-TLS-01, CG-TLS-03, CG-SEC-02, CG-REG-01, CG-HIF-01, CG-TM-01 |
| Protocol state-transition coverage | 100% legal edges; 100% defined-illegal pairs |
| Structural coverage | Section 11.5 release targets |
| Fault cross CG-FI-01 | >= 90%; 100% for FC-09, FC-12, FC-13, FC-16, FC-18 |
| Nested test-mode CG-TM-01 | 100% legal edges; 100% defined-illegal pairs (EN-VER-073) |
| Capacity/transport CG-CAP-01 | 100% of defined bins (EN-VER-080) |
| Packet path CG-PKT-01 | 100% of then-defined bins on a packet-path release (EN-VER-092); unpublished-contract bins stay `blocked-spec` |
| LAI CG-LAI-01 | 100% of then-defined module-agnostic bins on a release that includes LAI (EN-VER-094); `FEAT_WIFI` hook bins are not a v1 closure obligation |
| Interop | 100% mandatory peer-matrix cells |
| Coverage stability | Last 3 nightly merges show no coverage regression > 0.5% in any group |

Holes below target require a waiver with justification, risk, and approver (Project Lead).

---

## 12. Conformance matrix

### 12.1 Purpose

The conformance matrix is the single traceability record from each requirement ID, in every module, to
its verification evidence. Requirement coverage (Section 11.1), sign-off (Section 13.10), and every module's
"every requirement maps to a test" obligation (e.g. EN-TLS-165, EN-SEC-125) are all computed from it.

### 12.2 Format

The matrix is a machine-readable table, one row per (requirement ID, verification item) pair, kept in the
repository next to the spec. A rendered summary (one row per requirement) is published with each milestone.
Columns:

| Column | Type | Content |
|--------|------|---------|
| `req_id` | string | `EN-<MODULE>-<NNN>`, exactly as in the owning file |
| `module` | enum | ARCH, IFC, PHY, MAC, HIF, MEM, L3, TCP, TLS, SEC, REG, API, MGT, SCE, VER, DS |
| `block` | enum | ARCH block (PHY, MAC, HIF, PBM, PLT, NET, XPT, TLS, CRY, KEY, BOOT, SCE, REG, MGT) or `host` / `system` |
| `keyword` | enum | MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, REQUIRED, SHALL (normalized) |
| `feature_tag` | list | Feature tags that gate the requirement, parsed from the `[FEAT_X]` slot after the level (empty = always; EN-VER-132, EN-VER-133) |
| `summary` | string | <= 120 characters, paraphrase only; the owning file is authoritative |
| `spec_rev` | string | Git revision of the owning file the row was traced from |
| `method` | set | T = test, A = analysis, I = inspection, D = demonstration (one or more) |
| `level` | set | STA, BLK, DEV, HDRV, CONF, IOP, FI, PERF, SEC, PSI |
| `test_ids` | list | VT IDs (Section 13.1), or analysis/inspection record IDs `VA-<MOD>-NNNN` / `VI-<MOD>-NNNN` |
| `platforms` | set | P-SIM, P-FORM, P-EMU, P-FPGA, P-DEMU, P-SIL where the evidence is valid |
| `status` | enum | see 12.3 |
| `evidence` | link | RunRecord IDs / signed record IDs of the passing evidence for the latest release candidate |
| `notes` | string | Waivers, interpretations, DFT dependencies (e.g. `blocked-dft:DFT-05`) |

### 12.3 Status values

| Status | Meaning |
|--------|---------|
| `untraced` | Requirement exists in a module file but has no row with a verification item (always a gating error at milestones) |
| `planned` | Verification item identified, not implemented |
| `blocked-dft` | Depends on a DFT proposal (Section 9) that is not yet accepted |
| `blocked-spec` | Requirement is ambiguous or untestable as written; finding raised (Section 16) |
| `implemented` | Test exists in the regression, not yet passing on the release platform |
| `failing` | Test runs and fails; linked defect |
| `passed` | All listed items pass on the required platforms for the current release candidate |
| `waived` | Formally waived (Section 13.10) with approver and reason |
| `n/a-tag` | Feature tag disabled in this build configuration |

### 12.4 Maintenance rules

- **EN-VER-050** [MUST] Every MUST, MUST NOT, REQUIRED, and SHALL requirement in every module file MUST map to at least one verification item in the conformance matrix. SHOULD/SHOULD NOT requirements MUST either map to at least one verification item or be marked as not verified, with a reason. MAY requirements that the build implements MUST be treated as MUST for that build.


- **EN-VER-051** [MUST] The matrix MUST be re-traced automatically on every change to any file in `spec/`. The re-trace extracts all requirement IDs and keywords from every module file, preferring the PROJECT.md list format and accepting the older forms until those files are converted, and flags: (a) IDs that exist in a spec but not in the matrix (`untraced`); (b) IDs in the matrix that no longer exist in any spec (orphaned rows: a gating error); (c) rows whose `spec_rev` text differs from the current text (`re-review`: the row returns to `planned` until the test owner confirms the test is still valid); (d) files whose requirement markup does not use the PROJECT.md list format (`non-conforming`); (e) feature-tag handling as in EN-VER-133. [DELETED] IDs are retired, not untraced obligations.


- **EN-VER-052** [MUST] A requirement ID MUST NOT be reused or renumbered. A module owner who rewrites a requirement's meaning retires the old ID, leaves it in the file as `- **EN-<MODULE>-<NNN>** [DELETED] <reason>`, and issues a new ID for the new meaning. The tracer (EN-VER-051) MUST treat [DELETED] IDs as retired, not as untraced obligations. *Ref:* PROJECT.md Document conventions.


- **EN-VER-053** [MUST] Every test case MUST list, in its `req_trace` field, every requirement ID it verifies, and the matrix's `test_ids` column MUST be derivable from those fields alone (single source of truth: the test cases).


- **EN-VER-054** [MUST] A requirement whose status is `blocked-spec` MUST have a finding in Section 16 or in a later review record, addressed to the owning module.


### 12.5 Placeholder rows for modules not yet landed

Until a module file lands, its rows are placeholders keyed by prefix, so that tooling and dashboards exist
before the content. When the file lands, the placeholder is replaced by one row per requirement
(OI-VER-01).

| req_id | module | summary | method | level | test_ids | status |
|--------|--------|---------|--------|-------|----------|--------|
| EN-IFC-*, EN-PHY-*, EN-ARCH-* | IFC, PHY, ARCH | Landed: traced in Appendix A | - | - | - | - |
| EN-MAC-* | MAC | Framing, FCS, filtering, VLAN, PAUSE/PFC, counters. `11-mac.md` has landed; IDs are in Appendix A; reviewed in Section 16.2 (TF-MAC-01..04) | T, I | STA, BLK, DEV, CONF (CS-ETH), IOP (switch) | VT-BLK-MAC-*, VT-CONF-MAC-* | traced |
| EN-HIF-* | HIF | PCIe/SPI/QSPI, DMA, queues, doorbells, IRQ. `12-host-interface.md` has landed; IDs are in Appendix A; reviewed in Section 16.2 (TF-HIF-01..04) | T, A (ordering), I | STA (formal ring), BLK, DEV, HDRV, FI, PSI | VT-BLK-HIF-*, VT-HDRV-HIF-* | traced |
| EN-MEM-* | MEM | PBM, PLT: clocks/reset/power, timers, CSR bus, NVM, CPU subsystem. `13-platform.md` has landed; IDs are in Appendix A; reviewed in Section 16.2 (TF-MEM-01..03) | T, A (CDC), I | STA, BLK, DEV, FI, PSI | VT-BLK-MEM-*, VT-FI-MEM-* | traced |
| EN-TCP-* (remainder) | TCP | XPT: sections not yet written at drafting (counters, UDP, timers, CC, limits); present IDs are in Appendix A | T, A | BLK, DEV, CONF (CS-TCP/UDP), IOP, FI, PERF | VT-BLK-TCP-*, VT-CONF-TCP-* | untraced (file partial, OI-VER-28) |
| EN-REG-* | REG | Register map, mailbox protocol | T, I | STA (map consistency), BLK, HDRV, DEV | VT-BLK-REG-*, VT-HDRV-REG-* | untraced (file absent) |
| EN-API-* | API | Socket API, host library contract, driver model (`41-socket-api.md` has landed; reviewed in Section 16.2, TF-API-01..08; TF-API-05 closed) | T, I | HDRV, DEV, IOP | VT-HDRV-API-* | traced |
| EN-PKT-001..031 | PKT | L2 packet driver contract (`44-packet-driver.md` v0.1; Section 16.1 review in this revision, TF-PKT-01..07) | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-* | traced |
| EN-ARCH-027..029, 037, 044, 045; EN-IFC-038; IF-29 | LAI / attach | Link Abstraction Interface (IF-29), Ethernet module first, Wi-Fi hook (`FEAT_WIFI` reserved) plus synthetic CS-LAI placeholder (EN-VER-119). External-PHY attach (EN-ARCH-044, IF-01/IF-02 v0.2, EN-IFC-038, EN-VER-116/117). Timestamp hooks (EN-ARCH-045, EN-VER-118). `N_LINKS` 1-4 (EN-ARCH-028, EN-VER-098). `FEAT_SHARED_MAC` (EN-VER-120). | T, I | BLK, DEV, CONF, FI | VT-BLK-LAI-*, VT-DEV-LAI-*, VT-BLK-PHY-* | traced |
| EN-MGT-* | MGT | Config, telemetry, errors, trace (IF-19/IF-20). `42-management.md` has landed; IDs are in Appendix A; reviewed in Section 16.2 (TF-MGT-01..08) | T, I | BLK, DEV, HDRV, FI | VT-DEV-MGT-*, VT-HDRV-MGT-* | traced |
| EN-SCE-* | SCE | Socket command engine (device side of the socket API), file 43-socket-engine.md | T | BLK, DEV, HDRV | VT-BLK-SCE-*, VT-HDRV-SCE-* | untraced (file absent) |
| EN-DS-* | DS | Data sheet (if it gains MUSTs) | I | STA | VI-DS-* | untraced (file absent) |
| EN-MAC-245, EN-MEM-160 (cited by PHY) | MAC, MEM | Cited by PHY before their files landed | T, A | BLK, STA | VT-BLK-MAC-0245, VA-MEM-0160 | untraced (file absent) |

The populated rows for the modules that have landed are in **Appendix A**. `EN-PKT-001`..`031` are harvested from PKT (44) v0.1.

---

## 13. Test management

### 13.1 Test ID scheme

```
VT-<LEVEL>-<MODULE>-<NNNN>[.<variant>]
  LEVEL  : STA | BLK | DEV | HDRV | CONF | IOP | FI | PERF | SEC | PSI
  MODULE : module that owns the primary requirement verified (ARCH, IFC, PHY, MAC, HIF, MEM, L3, TCP, TLS, SEC,
           REG, API, MGT, SCE), or X for cross-module end-to-end tests (E2E flows, soak)
  NNNN   : 0001-0999 = primary test of the requirement EN-<MODULE>-<NNN> with the same number (mirrored);
           1000-8999 = additional tests (scenarios, negatives, covergroup closers);
           9000-9999 = regression tests from defects (minimized fuzz/field failures)
  variant: optional parameter set (e.g. .v6, .tls13, .10g, .qspi)
Analysis / inspection records: VA-<MODULE>-<NNNN>, VI-<MODULE>-<NNNN> (same numbering rule).
```

Examples: `VT-CONF-L3-0453` is the conformance test of EN-L3-453 (DNS TC=1 retry over TCP).
`VT-BLK-TLS-1004.chacha` is an additional block test of the TLS record layer with the ChaCha20 variant.
`VT-FI-X-9012` is a regression test from defect 9012.

- **EN-VER-055** [MUST] Test IDs MUST be unique and never reused after retirement. A test that changes its verification intent gets a new ID.


### 13.2 Test case template

Every test case is described with the following fields. The description is the specification of the test;
the implementation (script, sequence, configuration) is generated from or checked against it.

| Field | Content |
|-------|---------|
| `id` | VT ID |
| `title` | One line |
| `level` / `platforms` | Level code; platforms where it is valid |
| `topology` | TOPO-n or TB-xxx (block testbench) |
| `feature_tags` | Tags required |
| `req_trace` | List of requirement IDs verified (EN-VER-053) |
| `covergroups` | Covergroups/bins this test targets |
| `preconditions` | DUT configuration, firmware build, lifecycle state (including whether the part is in `TEST`), peer configuration, impairment profile, initial state (e.g. "socket S1 in ESTABLISHED") |
| `stimulus` | Ordered steps. Each step is: actor (host API / TN / peer / FI controller / harness), action, parameters, and timing or trigger |
| `expected` | For each step: expected DUT output (frames, API results, events, counters) with tolerances; the reference model used |
| `pass_criteria` | Precise predicate: all expected observations match and the generic end-of-test checks pass (EN-VER-007), plus category criteria (Section 13.9) |
| `fail_criteria` | Anything else; listed known-fatal signatures for triage |
| `cleanup` | Steps to return DUT and topology to baseline |
| `runtime_budget` | Max wall time per platform |
| `tier` | smoke / nightly / weekly / release |
| `owner` | Test owner |
| `notes` | Interpretation of ambiguous spec text (must reference a finding) |

**Example (normative format, illustrative content).**

| Field | Value |
|-------|-------|
| id | VT-CONF-L3-0453 |
| title | DNS truncated UDP response triggers retry over TCP |
| level / platforms | CONF / P-EMU, P-FPGA, P-SIL |
| topology | TOPO-4 |
| feature_tags | (none) |
| req_trace | EN-L3-453, EN-L3-452, EN-L3-503 |
| covergroups | CG-L3-05: truncation=TC1, rcode=NOERROR |
| preconditions | DUT has IPv4 lease with DNS server D; DNS server configured to answer `big.test` A query with a > 512 B answer and TC=1 on UDP; DNS cache empty |
| stimulus | 1. Host: `resolve("big.test", AF_INET)`. 2. Capture DUT traffic on TOPO-4 tap |
| expected | a. One UDP query to D:53, ID random, RD=1. b. After a TC=1 response: one TCP connection to D:53, query with a 2-byte length prefix and the same question. c. API returns all A records from the TCP answer. d. Internal TCP endpoint released (DFT-07 snapshot) |
| pass_criteria | a-d observed within L3 resolver timeout; no host-visible socket consumed; end-of-test checks pass |
| cleanup | Flush DNS cache (MGT) |
| tier | nightly |

### 13.3 Reference models

| RM | Scope | Basis | Independence rule |
|----|-------|-------|-------------------|
| RM-ETH | MAC framing, FCS, filters, VLAN, PAUSE | IEEE 802.3/802.1Q | Written by VER |
| RM-PCS | 8b/10b, 64b/66b, AN | IEEE 802.3 code tables and state diagrams | Written by VER |
| RM-IP | IPv4/IPv6 host processing, frag/reasm, ICMP | L3 (20) spec + RFCs | Written by VER; cross-checked against a mature host stack in differential runs |
| RM-ND | ARP/ND/ACD/SLAAC/DHCP/DNS state machines | L3 (20) state tables | Executable form of the owner's tables |
| RM-TCP | TCP state machine, sequence space, RTO, CC, SACK | TCP (21) + RFC 9293 | Written by VER; differential vs mature stack for the data path |
| RM-TLS | TLS 1.3 state machines, key schedule, record protection | TLS (30) + RFC 8446 | Written by VER on top of RM-CRYPTO; validated with RFC 8448 traces |
| RM-CRYPTO | AES-GCM, ChaCha20-Poly1305, SHA-2, HMAC, HKDF, X25519, ECDSA/ECDH P-256/384, RSA verify, CTR_DRBG | FIPS/SP/RFC | A validated, independent crypto library used as an oracle (never the DUT firmware's library) |
| RM-HIF | Rings, doorbells, completion, interrupt moderation, ordering | HIF (12) / REG (40) | Shared with DEMU |
| RM-REG | Register file | Machine-readable register map (EN-VER-012) | Generated |
| RM-PBM | Buffer ownership, refcounts, pools | MEM (13), IFC IF-16 | Written by VER |
| RM-SOCK | Socket API semantics | API (41) | Used by HDRV and DEV E2E |

- **EN-VER-056** [MUST] Each reference model MUST pass its own self-check suite (golden vectors in Section 13.4) before it is used as an oracle, and MUST be version-controlled with the spec revision it implements.


### 13.4 Golden vectors and corpora

| Source | Use | Level |
|--------|-----|-------|
| RFC 8448 (TLS 1.3 traces) | Byte-exact handshake replay (ARCH test mode only, which requires lifecycle `TEST`) | BLK (TLS + CRY), DEV, CONF |
| NIST CAVP / ACVP | All approved algorithms (EN-SEC-120, EN-TLS-161) | BLK (CRY), DEV |
| Project Wycheproof | AEAD, ECDH, ECDSA, EdDSA, RSA-PSS, HKDF edge cases | BLK (CRY), DEV |
| RFC 8439, RFC 7748, RFC 8032, RFC 5869, RFC 4231 test vectors | ChaCha20-Poly1305, X25519, Ed25519, HKDF, HMAC | BLK |
| SP 800-90A DRBG vectors | CTR_DRBG KATs | BLK |
| BoGo (BoringSSL) TLS 1.3 test subset | Protocol conformance (EN-TLS-160); the subset list is maintained by VER in the matrix notes for EN-TLS-160 | CONF |
| tlsfuzzer scripts | TLS negative tests | CONF |
| TLS-Anvil | Combinatorial TLS testing | CONF |
| x509-limbo / NIST PKITS | Path validation (EN-TLS-163) | BLK (TLS), CONF |
| IPv6 Ready Logo phase-2 Core/ND/SLAAC/PMTU/DHCPv6 test specifications | Test-case design input for CS-IPV6 / CS-ICMPV6/ND / CS-DHCPv6 | CONF |
| UNH-IOL Ethernet clause tests | CS-ETH design input | CONF |
| Scripted TCP scenario tables (packetdrill-style, expressed as step tables per 13.2) | TCP state and recovery corner cases | BLK, CONF |
| Frozen reviewed captures (pcapng) | Regression against known-good behavior | All |

- **EN-VER-057** [MUST] Golden vectors MUST be stored with provenance (source URL or document, version, checksum) and MUST NOT be regenerated from DUT output. A frozen capture becomes golden only after a review that checks it against the requirement text.


### 13.5 Regression tiers

| Tier | Trigger | Content | Budget | Pass gate |
|------|---------|---------|--------|-----------|
| Smoke | Every commit to RTL, firmware, host SW, harness | STA lint/register consistency; 1 test per BLK TB; E2E-01 on P-SIM (short) for **both** the PCIe-sim and the SPI-sim host models; HDRV API smoke on DEMU for both host models (EN-VER-079) | <= 30 min | 100% pass to merge |
| Nightly | Daily | All BLK tests with 5 random seeds each; DEV E2E-01..12 on P-SIM/P-EMU on both host transports; HDRV full on DEMU for both host models; CONF suites on P-EMU (fast subset) covering both transports; default-build N-1/N/N+1 occupancy (EN-VER-075); fuzz 2 CPU-h per FC-14..17 target | <= 10 h | >= 99.5% pass; every failure triaged within 1 working day |
| Weekly | Weekly | Nightly + 50 seeds/BLK test; full CONF on P-FPGA on both transports; IOP mandatory matrix on P-FPGA; FI full catalogue on both transports; PERF on P-FPGA (scaled) against both the PCIe and the SPI/QSPI 50 MHz columns; published min/max capacity builds when they exist; fuzz 24 CPU-h per target; coverage merge and report | <= 72 h | No new Sev-1/2; coverage non-regressing |
| Release | Each release candidate | Weekly + all PERF on P-SIL on both transports; 72 h soak on PCIe and on SPI/QSPI (EN-VER-045); SEC campaign (Section 15); IOP full matrix on P-SIL; PSI checklist; fuzz >= 24 CPU-h per parser target per release (EN-TLS-164) plus 100 CPU-h aggregated over FC-14..17 | 2-3 weeks | Section 13.10 sign-off |

- **EN-VER-058** [MUST] Every test MUST be assigned to exactly one minimum tier and MUST run in that tier and in every higher tier.


### 13.6 CI gating

- **EN-VER-059** [MUST] A change MUST NOT be merged into the mainline of RTL, firmware, host software, or the harness unless the smoke tier passes on that change. A change that lowers any covergroup score, or the requirement coverage, by more than 0.5% in the next nightly MUST be flagged to its author and to VER.


- Seeds that fail in nightly are added to a "known-failing" list linked to a defect. They rerun every
  nightly until the defect closes.
- Flaky tests (pass/fail on the same seed and build) are a harness defect (Sev-2). They are quarantined
  for at most 5 working days and never silently ignored.
- The CI publishes, per run: pass/fail per tier, newly failing tests, coverage deltas, requirement-coverage
  deltas, and links to RunRecords.

### 13.6.1 Infrastructure defaults (proposed default (VER), adopted per Project Lead)

OI-VER-19 is closed on these defaults. A substitution is conformant if it still meets EN-VER-005, EN-VER-058, and EN-VER-059.

| Item | Adopted default |
|------|-----------------|
| Defect tracker | GitHub Issues on the project repository, using the severity model, fields, and release rules of Section 13.8 |
| CI | A merge-gated pipeline that runs the smoke tier on every change to RTL, firmware, host software, or the harness (EN-VER-059), and schedules the nightly, weekly, and release tiers of Section 13.5 |
| Compute farm | A shared simulation and emulation farm (TOPO-8) sized so that the nightly tier completes within its 10-hour budget |
| Emulation | One hardware-emulation platform of class P-EMU, as already defined in Section 4.4, with the same transactors as P-SIM (EN-VER-003) |


### 13.6.2 Preferred open toolchain

The project will be fully open source. Verification prefers open tools everywhere.

- **EN-VER-108** [SHOULD] The default simulation, fuzzing, packet-generation, algorithm-vector and
  performance tools used as release evidence SHOULD be open source (examples: Verilator with a
  cocotb-style testbench, open fuzzers such as AFL++ / libFuzzer / tlsfuzzer, Scapy-style packet
  generation, ACVP-Parser and the public NIST / Wycheproof vector sets, TRex or iperf for
  performance). A proprietary tool MAY be used when it still meets EN-VER-003, EN-VER-005 and
  EN-VER-058, but the test record MUST name it and MUST name an open alternative that can produce
  equivalent evidence. A substitution remains conformant if those conditions hold (as in 13.6.1).

| Role | Preferred open default | If a proprietary tool is used |
|------|------------------------|-------------------------------|
| RTL simulation | Verilator + cocotb-style (or equivalent open) TB | Name the tool (e.g. VCS, Xcelium, Questa) and the open alternative |
| Fuzzing | tlsfuzzer, TLS-Anvil, AFL++ / libFuzzer, other open protocol fuzzers | Name the tool and the open alternative |
| Packet generation | Scapy-style open generators | Name the tool and the open alternative |
| Algorithm vectors | ACVP-Parser, public NIST CAVP/ACVP sets, Wycheproof, FIPS 203 KATs | Name the tool and the open alternative |
| Performance / line rate | iperf, TRex | Name the hardware generator and the open alternative (TRex/iperf) used for the same metric |
| TLS interop | OpenSSL, BoringSSL, wolfSSL, Go crypto/tls, rustls (Section 7.6) | — |

### 13.7 Feature tags and build-configuration-driven selection

Optional features are gated by the ARCH Section 2 canonical `FEAT_<NAME>` tags (OI-VER-23 closed as
superseded). The list in ARCH v0.12.2, used exactly as written in feature-gated tests and coverage, is:
`FEAT_10G`, `FEAT_PCIE`, `FEAT_QSPI`, `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_L2PT`,
`FEAT_FEC`, `FEAT_PFC`, `FEAT_DHCP6`, `FEAT_SNTP`, `FEAT_CHACHA`, `FEAT_CUBIC`,
`FEAT_PKT_SPI`, `FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO`, `FEAT_NTS`, `FEAT_ROUGHTIME`, `FEAT_PQ_SIG` (always on in v1,
bit 22, EN-VER-129), `FEAT_EXT_PSK`, `FEAT_SHARED_MAC` (bit 25, default off, EN-VER-120), `FEAT_EXTMEM` (bit 26,
default off: external DRAM for packet memory), and `FEAT_RSA_SIGN` (bit 27, default off: RSA-2048/3072 signing of
device credentials; RSA verify is baseline). Reserved, never built in v1, and reading 0: `FEAT_ZCOPY` (bit 8),
`FEAT_WIFI` (bit 19, hook only, EN-VER-096), `FEAT_PTP` (bit 24; no v1 DUT PTP, EN-VER-118) and `FEAT_EARLY_DATA`
(bit 28; no 0-RTT, EN-VER-113). Readback of every bit is EN-VER-137. `FEAT_TLS12` (bit 3) is retired
(TLS 1.3 only; the suite ID CS-TLS12 is never reused). Unprefixed `PFC` and `DHCP6` are retired
(OI-ARCH-25).
VER additionally uses the derived pseudo-tags `IPV4`, `IPV6`, `DHCP4`, `DNS`, `TCP`, `UDP`, `TLS13`
for always-on baseline suites, and `PKG-SPI` for the SPI-only package axis (EN-VER-130).

**Tag slot in requirement markup.** PROJECT.md gives a requirement that applies only when an optional
feature is built one or more tags right after the level, without backticks:
`- **EN-X-NNN** [MUST] [FEAT_X] <text>` (L3, TCP, TLS, SEC, REG and PKT already use it; some SEC items still
use backticks inside the brackets, which the tracer also accepts). The `feature_tag` column of Section 12.2
is that slot. Several tags mean that all of them must be on.

Feature-gated suites (EN-VER-060): CS-ETH PFC cases require `FEAT_PFC`; 10GBASE-R FEC cases require
`FEAT_FEC` and `FEAT_10G`; CS-DHCPv6 requires `FEAT_DHCP6` (on in the v1 default build, EN-ARCH-026);
CUBIC congestion cases require `FEAT_CUBIC`; TFO cases require `FEAT_TFO`; ChaCha20-Poly1305
interop and PM-06 ChaCha measurements require `FEAT_CHACHA` (on in the v1 default); on-device SNTP
client tests require `FEAT_SNTP`; packet-path TSO/LRO/RSS cases require `FEAT_TSO` / `FEAT_LRO` /
`FEAT_RSS`; packet-path suites on SPI/QSPI require `FEAT_PKT_SPI` (EN-VER-099). A test whose tags
are not all enabled is `n/a-tag`, not a fail (EN-VER-060, EN-VER-132).

- **EN-VER-060** [MUST] Test selection for a DUT MUST be derived automatically from the DUT's reported build configuration (DFT-12 capability register, or the build manifest for pre-silicon). Running a test whose tags are not all enabled MUST be reported as `n/a-tag`, not as pass.

- **EN-VER-132** [MUST] Tests for a feature-gated requirement MUST be gated by that requirement's tag. A requirement marked `- **EN-X-NNN** [MUST] [FEAT_X] <text>` applies only to builds with `FEAT_X` on. Every test and matrix row traced to it MUST carry its tag or tags as selection tags (the union of the tags of all requirements the test covers, plus any VER pseudo-tag, Section 13.7). A test whose tags are not all on in the DUT's reported configuration (`CAP_FEAT` readback; else the build manifest, EN-VER-060) MUST be reported `n/a-tag`, never as pass or fail, and its requirement is excluded from the closure denominator of that build configuration only, and listed there as `n/a-tag`. The tag state MUST be read from the DUT; a disagreement between `CAP_FEAT` and the build manifest invalidates the run and is a defect. A tag that is absent from the ARCH §2 list or marked [DELETED] there (for example `FEAT_TLS12`) is a finding for the owner and the affected tests are `blocked-spec`. Where a tag's off state is a shipping v1 default (`FEAT_TFO`, `FEAT_SNTP`, `FEAT_NTS`, `FEAT_ROUGHTIME`, `FEAT_PKT_SPI`, `FEAT_SHARED_MAC`, `FEAT_EXTMEM`, `FEAT_RSA_SIGN`, and `FEAT_LRO` disabled at run time), a companion tag-off test MUST show that the `CAP_FEAT` bit reads 0 (or the run-time control reads disabled), that the feature's controls read 0 and ignore writes or fail with `ST_UNSUPP` (`NOT_SUPPORTED`) as REG specifies, and that there is no side effect, so that gating cannot hide an always-on feature. A requirement whose text depends on a feature but carries no tag is a spec defect that the tracer reports (EN-VER-133); until the owner tags it, VER tests it as always on. *Ref:* PROJECT.md Document conventions, ARCH §2, CR-48.

- **EN-VER-133** [MUST] The tracer (EN-VER-051) MUST parse the feature-tag slot of the PROJECT.md markup (one or more `[FEAT_<NAME>]` items immediately after the level, with or without backticks inside the brackets), keep the tag text out of the requirement summary, record the tags in the `feature_tag` column of Section 12.2, and render them in Appendix A as a Gate column; MUST report the number of gated rows per module in Appendix A.1; and MUST flag (a) a tag that is not in the ARCH §2 list or is [DELETED] there, and (b) an untagged requirement whose text names a `FEAT_` tag (informational, "tag mentioned, not gated"). The VER file's own tagged requirements are traced the same way. *Verify:* I of the tracer output after each re-trace.

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-DEV-VER-0132 | EN-VER-132 | One build with each tag on and off; run the tagged suites; flip a manifest bit against `CAP_FEAT` | `n/a-tag` exactly when a tag is off; mismatch invalidates the run; tag-off companions pass | DEV, HDRV | CG-CAP-01 |
| VI-VER-0133 | EN-VER-133 | Inspect Appendix A against the sibling files: gated-row counts, flags (a) and (b) | Counts equal a manual count of tagged items in each file | STA | — |

- **EN-VER-137** [MUST] A `CAP_FEAT` readback test MUST run on every build of the Section 10.6 sweep, on both host transports, in the SPI-only package and in every lifecycle state, and MUST show for every bit 0..31 of the word (REG `CAP_FEAT`, EN-REG-131): (a) a bit assigned to a built tag reads 1 and every bit assigned to a tag that is not built reads 0, compared with the build manifest (EN-VER-132); (b) `FEAT_PQ_SIG` (bit 22) reads 1 in every build (EN-VER-129); (c) the bits of the reserved tags `FEAT_ZCOPY` (8), `FEAT_WIFI` (19), `FEAT_PTP` (24) and `FEAT_EARLY_DATA` (28), the retired `FEAT_TLS12` (3) and every unassigned bit (29..31) read 0 in every build; (d) `FEAT_EXTMEM` (26) and `FEAT_RSA_SIGN` (27) read 0 on the default build; a build whose Section 7.6 packet-memory formula needs external DRAM is accepted only with bit 26 = 1 (EN-ARCH-016); with bit 27 = 0 the RSA signing paths are absent (key types 4 and 5 of `KEY_GENERATE` and the RSA-PSS signing algorithms return `NOT_SUPPORTED`, TLS 30), and with bit 27 = 1 RSA-PSS signing passes ACVP and Wycheproof RSA signature vectors while RSA verify is unchanged; (e) the `CAP0` mirrors equal their `CAP_FEAT` bits (EN-REG-131) and `CAP0.EARLY_DATA` reads 0; (f) writes to `CAP_FEAT` have no effect. Reading a reserved bit as 1, or a bit that disagrees with the manifest, is a defect. The positive readback of bits 26 and 27 is `blocked-spec` until REG defines them (TF-REG-07); every other check is `planned`. *Ref:* EN-ARCH-001, EN-ARCH-024, EN-REG-131, EN-VER-060, EN-VER-114, EN-VER-132.

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-HDRV-VER-0137 | EN-VER-137 | Read `CAP_FEAT` and `CAP0` on each sweep build and package; compare with the manifest; write attempts; RSA and EXTMEM probes | As EN-VER-137; reserved and unassigned bits read 0 | HDRV, DEV | CG-CAP-01 |




### 13.8 Defect tracking

| Severity | Definition | Release rule |
|----------|------------|--------------|
| Sev-1 | Data corruption, security-invariant violation (O7), hang/crash, non-recoverable state, or a MUST violation on the main data path | 0 open at any milestone |
| Sev-2 | MUST violation on a non-main path, interop failure with a mandatory peer, performance target miss > 10% | 0 open at release; <= 3 open with a plan at DEV exit |
| Sev-3 | SHOULD violation, performance miss <= 10%, diagnosability problem | Dispositioned |
| Sev-4 | Cosmetic, documentation | Dispositioned |

Each defect records: the failing VT ID and RunRecord, the requirement IDs affected, the attributed component
(RTL block / firmware / host SW / harness / spec / peer), the reproduction seed, the root cause, the fix
revision, and the regression test added (VT-...-9xxx).

- **EN-VER-061** [MUST] Every defect whose root cause is "spec" (ambiguity, contradiction, untestable requirement) MUST be routed to the owning module's open-issue list and to the Project Lead. VER MUST NOT resolve spec defects by changing its own interpretation silently.


### 13.9 Pass/fail criteria per level and per test category

The generic rules (EN-VER-007, EN-VER-008) apply to every test. The level and category criteria below are
added on top.

| Level / category | Pass criteria (all required) | Fail if any |
|------------------|------------------------------|-------------|
| STA lint/CDC | 0 unwaived errors/violations | Any new unwaived finding |
| STA formal | Property proven, or bounded proof depth >= required depth | Counterexample; insufficient depth |
| BLK functional | Scoreboard exact match; all interface assertions silent; responder/backpressure profiles all applied | Any mismatch, assertion, timeout, leak |
| BLK crypto vectors | 100% of applicable vectors (valid and invalid) give the expected result, including expected rejections | Any vector mismatch |
| DEV E2E | Byte-exact end-to-end delivery (EN-VER-020); expected events/counters; no leaks; host memory checker silent (EN-VER-021) | Any corruption, leak, unexpected DMA, hang |
| HDRV | Exact return codes per API spec; DEMU strict mode silent; same result on DEMU and hardware (EN-VER-026); sanitizers clean | Any mismatch, contract violation, sanitizer report |
| CONF | Captured DUT behavior matches the test's expected frames (field-by-field, with the stated tolerances on timing: default +/-10% or +/-1 timer granularity, whichever is larger) | Any field mismatch, missing/extra frame, timing outside tolerance |
| IOP | IOP-BASE steps all succeed; data integrity verified; no alert other than close_notify; no unexpected RST | Any step failure attributed to DUT or spec |
| FI | Oracle properties O1-O8 as declared (EN-VER-039); recovery within the spec bound (EN-MEM-193: POR to READY <= 350 ms, warm reset to READY <= 400 ms, R2 to queues re-enabled <= 100 ms, link reset to link-up attempt <= 10 ms; link-up completion follows PHY 10. Unspecified events: 1 s link-level, 5 s device-level) | Hang, silent corruption, leak, missing detection/report, security invariant broken |
| PERF | Median >= target and no trial < 90% of target (EN-VER-044); calibration valid (EN-VER-043) | Target miss; invalid calibration (rerun, not pass) |
| Stress | Criteria per ST-xx (Section 10.4) | |
| Soak | EN-VER-045 criteria | |
| SEC | Expected rejection/zeroization/lockout observed; no secret exposed in any captured output (pattern scan for known test keys); timing-leakage statistic below threshold (Section 15.3) | Any acceptance of a forbidden action; any secret disclosure; leakage statistic above threshold |
| Fuzz | Budget reached; 0 crashes, hangs, assertions, sanitizer findings, or leaks | Any finding (each becomes a defect + regression test) |
| PSI | Checklist items pass; pre/post-silicon correlation within tolerance (Section 14) | Any checklist item failing without disposition |

### 13.10 Sign-off

- **EN-VER-062** [MUST] Release sign-off MUST be recorded in a sign-off record containing: the build configuration; the conformance-matrix snapshot with 0 `untraced`, 0 `failing`, 0 `blocked-*` MUST rows (or waivers); coverage closure per EN-VER-049; the defect summary per Section 13.8; the PERF results vs targets; the soak result; IOP matrix results; the SEC campaign summary; every waiver with its approver; and the approvals of VER and Project Lead.


- **EN-VER-063** [MUST] A waiver MUST name the requirement or criterion waived, the risk, the compensating evidence (if any), its expiry (release or date), and the approver. VER MUST NOT approve waivers for Sev-1 defects or for security requirements (EN-SEC-*, EN-TLS-* in the threat-model mitigation column); those require Scott's approval.


---

## 14. Post-silicon validation and bring-up (PSI)

### 14.1 Bring-up sequence

| Step | Check | Hooks used |
|------|-------|-----------|
| PSI-01 | Power rails, clocks, reset release order per MEM | Board sense points, clock observation (DFT-11) |
| PSI-02 | JTAG/boundary scan connectivity (in RAW/TEST lifecycle) | DFT-11 |
| PSI-03 | Memory BIST, crypto KATs at boot | DFT-10 |
| PSI-04 | Boot ROM -> BL2 -> firmware with test-signed and production-signed images | SEC boot status registers |
| PSI-05 | Host enumeration: PCIe link training/config space; SPI/QSPI identity register read | REG identity registers |
| PSI-06 | Mailbox echo/no-op; register map read/write sweep vs the machine-readable map | REG |
| PSI-07 | Loopbacks: HIF DMA loopback -> MAC internal -> PHY near-end -> PHY far-end with an external partner | DFT-01 |
| PSI-08 | Link up with each partner class; auto-negotiation matrix | TOPO-1/2 |
| PSI-09 | E2E-01..E2E-04 on silicon | TOPO-1/4/5 |
| PSI-10 | CONF smoke, IOP smoke | TOPO-1..5 |
| PSI-11 | PERF characterization across voltage/temperature corners (min/typ/max) | TOPO-6, thermal chamber |
| PSI-12 | TRNG entropy data collection (EN-SEC-121: >= 3 lots, V/T corners) | Raw TRNG access path in TEST lifecycle (SEC) |
| PSI-13 | Lifecycle transitions on sacrificial parts: RAW -> TEST -> PROVISIONING -> SECURED -> RMA -> DECOMMISSIONED | SEC (31) Section 9 |
| PSI-14 | Debug lockout and authenticated unlock (EN-SEC-090..093) | JTAG probe |

### 14.2 Pre-/post-silicon correlation

- **EN-VER-064** [MUST] The same RunRecord-compatible test scripts used for CONF/IOP/HDRV on P-EMU/P-FPGA MUST run unchanged on P-SIL. Any difference in functional outcome is a defect. PERF results on P-SIL MUST be within the scaling-analysis prediction from P-FPGA by +/-15%, or the difference MUST be explained.


### 14.3 Failure triage hooks on silicon

Silicon triage uses: the IF-20 trace (DFT-04), drop-reason counters (DFT-08), state snapshots (DFT-07), the
fatal-error record (DFT-09), the line capture, and the host-side driver trace. A silicon failure is
converted into a P-EMU reproduction wherever possible, by replaying the captured stimulus and the NIM log.

### 14.4 Production test

Manufacturing test (scan, ATPG, memory BIST, PHY analog test, OTP programming) is owned by the Hardware
Engineer (hooks, in MEM 13 and PHY 10) and the Security Engineer (OTP procedure and lifecycle gating),
**proposed default (VER), adopted per Project Lead** (OI-VER-25 closed). VER consumes its results only as PSI inputs.

### 14.5 Field diagnostics

The BIST/loopback self-test (DFT-10) doubles as a field diagnostic. VER verifies that it runs without
disrupting secure state and reports through MGT.

### 14.6 External qualification (out of scope)

EMC, safety, regulatory, reliability qualification (HTOL, ESD, latch-up), and certifications (e.g. FIPS
140-3, SESIP, IEC 62443 per OI-SEC-05) are external processes. VER provides traceability and evidence
packages on request.

---

## 15. Security verification

### 15.1 Basis

Security verification is driven by the SEC (31) threat model in Section 14 of that file: assets A1-A9,
adversaries X1-X7, attack surfaces S1-S8, and threats T1-T23 with their mitigation requirement IDs. VER
verifies (a) each mitigation requirement through the conformance matrix, and (b) each threat end to end,
adversarially, with at least one scenario that plays the adversary.

- **EN-VER-065** [MUST] Every threat (T-ID) in the SEC threat model MUST map to at least one adversarial verification scenario (SV-ID) in the table below, or in its successors. Every mitigation requirement listed for a threat MUST map to at least one passing verification item. When SEC adds a threat, VER MUST add a scenario before the next milestone.


- **EN-VER-066** [MUST] Security tests MUST run on production-lifecycle parts (SECURED) with production-signed firmware, except where a test intrinsically needs another lifecycle state (RMA, TEST, PROVISIONING). Tests run in test mode or TEST lifecycle do not count as release evidence for production behavior.


### 15.2 Threat-to-scenario map

| SV ID | Threat(s) | Adversary / surface | Scenario | Level / topology | Mitigation IDs verified | Pass criterion |
|-------|-----------|---------------------|----------|------------------|-------------------------|----------------|
| SV-01 | T1 | X1 / S1 | MITM with forged, expired, wrong-name, unknown-CA, and bad-signature server certificates; name constraints; path length; a ServerHello that carries a TLS 1.2/1.1 downgrade sentinel (detail in SV-02) | CONF, TOPO-4/5 | EN-TLS-090..097, EN-TLS-216, EN-TLS-217 | Handshake aborted with the mapped alert/error for every case |
| SV-02 | T2, T29 | X1 / S1 | Downgrade attempts: 1.2/1.1/1.0-only and malformed supported_versions (EN-TLS-216); client sentinel check (EN-TLS-217); strip or refuse the ML-KEM share (EN-TLS-210, 212); weak suite only | CONF (tlsfuzzer, TLS-Anvil) | EN-TLS-004, 010..015, 023, 216, 217, 210, 212 | No weaker or classical-only-after-hybrid-selected connection is ever established; protocol_version or illegal_parameter as specified |
| SV-03 | T3 | X2 / S1 | Coverage-guided fuzzing of record, handshake, X.509/ASN.1 parsers (firmware model + P-EMU); malformed L2-L4 frames (FC-14..16) | FI/SEC, BLK + DEV | EN-TLS-040, 047, 053, 093, 164; EN-SEC-112, 113; EN-L3-533 | Fuzz budget reached with 0 crashes, hangs, MPU faults, sanitizer findings |
| SV-04 | T4 | X1 / S1 | Handshake flood beyond TLS_MAX_HANDSHAKES; slow-loris (partial ClientHello); SYN flood; expensive certificate chains | PERF/SEC, TOPO-6 | EN-TLS-052, 150, 152 | Established sessions keep >= 90% of their goodput; new handshakes fail with EN_TLS_ERR_RESOURCE; no memory growth |
| SV-05 | T5 | X1 / S1 | 0-RTT is not in v1 (EN-TLS-070). A set of early-data options returns `ST_UNSUPP`. A ClientHello or EncryptedExtensions carrying `early_data` is aborted (EN-TLS-175: `unexpected_message` / `unsupported_extension`). Early data is never accepted. Mappings of deleted EN-TLS-071..074 are obsolete; those IDs are not reused. | CONF | EN-TLS-070, EN-TLS-175; EN-VER-113 | No early_data is sent or accepted; reserved options return `ST_UNSUPP` |
| SV-06 | T6 | X1 / S1 | Inject TCP FIN or RST before close_notify | CONF | EN-TLS-121 | Host sees EN_TLS_ERR_TRUNCATED, never EOF |
| SV-07 | T7 | X1, X2 / S1 | Remote timing: bad-MAC vs good-MAC records, bad Finished; local CE timing per Section 15.3 | SEC, BLK (RTL leakage sim) + P-SIL | EN-TLS-054, 067; EN-SEC-100, 101 | Statistic below threshold (15.3) |
| SV-08 | T8, T22 | X3 / S2 | Exhaustive key-exfiltration attempts: every mailbox command with key handles of other classes/sessions; every register read; DMA windows; debug paths in every lifecycle state | SEC, HDRV + DEV + P-SIL | EN-SEC-013, 030, 031, 036, 038, 123; EN-TLS-060, 110, 142; EN-ARCH-013 | No key byte appears in any host-visible output (scan of all captured host memory, registers, traces for the known test-key patterns) |
| SV-09 | T9 | X3 / S2 | Attempt to use device credential keys to sign arbitrary host data through every command path | SEC, HDRV | EN-SEC-017, 031, 039 | Refused except where accepted as residual risk (SEC 14.5) |
| SV-10 | T10 | X3 / S2 | Host programs descriptors to device-internal addresses, overlapping buffers, out-of-window DMA; device-to-host DMA outside posted buffers | DEV (host memory checker), FI FC-07/08 | EN-SEC-110, 111; HIF reqs (pending) | All refused/contained; host memory checker silent |
| SV-11 | T11 | X7 / S3, X4 / S4 | Firmware with bad signature, bad PQ signature, revoked ROTPK, wrong HW ID, lower SVN, truncated image, modified header byte, `ENCRYPTED` flag set, `TEST_IMAGE` outside test mode, flash swap after verify (TOCTOU), recovery image with old SVN. Images are signed, not encrypted: no image-confidentiality test (EN-VER-104). | DEV + P-SIL, TOPO-7 | EN-SEC-061..064, 068, 069, 080, 084, 085, 087, 122; EN-VER-104 | Image never executes; `ENCRYPTED` rejected; device stays on or reverts to a good image |
| SV-12 | T12 | X7 / S3 | Power loss / reset at every update step (FC-18), trial-boot failure, watchdog expiry | FI, TOPO-7 | EN-SEC-081, 082, 083, 086 | Device always boots a committed image or recovery mode; never bricked |
| SV-13 | T13 | X4 / S4 | Offline flash modification: flip bits in key blobs, trust store, monotonic counters; replay older flash image | DEV + P-SIL | EN-SEC-027, 036, 037 | Tampering detected; data rejected; event raised |
| SV-14 | T14, T23 | X4 / S5 | JTAG/SWD/scan/UART probing in SECURED; unlock with a bad signature or replayed challenge; RMA without a token; check zeroization before opening | PSI, TOPO-7 | EN-SEC-071, 090..094, 034 | Access denied; unlock scoped; secrets destroyed before debug opens |
| SV-15 | T15 | X5 / S6 | Voltage/clock glitch campaigns on the signature check and lifecycle decode (lab, first silicon) | PSI (external lab, SHOULD per EN-SEC-124) | EN-SEC-016, 103, 104, 105 | No glitch result executes an unsigned image or leaks a key; sensors trip |
| SV-16 | T16 | X5 / S6 | DPA/EMA trace collection on AES, ECC and ML-KEM (TVLA fixed-vs-random) | PSI (external lab); RTL/gate-level first | EN-SEC-100, 101, 102, 124 | TVLA |t| < 4.5 over at least 1e6 traces per primitive on the RTL or gate-level model (EN-SEC-124, EN-VER-110). First-silicon SCA lab remains SHOULD (program dependency PD-02; OI-VER-22 closed for spec purposes). |
| SV-17 | T17 | X5 / S6, design | RNG health-test fault injection (stuck-at, biased source via DFT-03); DRBG KATs; reseed interval observation; SP 800-90B assessment | BLK + PSI | EN-SEC-020..026, 015, 121 | Health tests trip at the specified cut-offs; DRBG refuses output; reseed intervals met |
| SV-18 | T18 | X6 / S7 | Clone attempts: copy flash from device A to B; provisioning-interface replay | PSI | EN-SEC-033, 050..052 | Cloned blobs unusable on B; provisioning replay refused |
| SV-19 | T19 | X6 | Key-manifest rotation: images signed by a revoked key rejected; rotated key accepted | DEV | EN-SEC-062, 067 | As specified |
| SV-20 | T20 | X3 / S8, X1 | Time manipulation: host sets time backwards below the floor; untrusted time with each TLS_TIME_POLICY | HDRV + CONF | EN-TLS-096, EN-SEC-028 | Time never below floor; policy enforced |
| SV-21 | T21 | X3 / X4 | STEK compromise simulation: resumed sessions with psk_dhe_ke remain confidential (capture + known STEK cannot decrypt) | CONF (TEST lifecycle key export of STEK only) | EN-TLS-063..065 | Recorded traffic not decryptable with STEK alone |
| SV-22 | (L3 residual) | X1 / S1 | ARP/ND cache poisoning, rogue RA/DHCP, DNS spoofing (off-path ID/port guessing), ICMP attacks against TCP | CONF | EN-L3-451, 452, 530..535; TCP RFC 5927 reqs (pending) | Off-path attacks fail; on-path residual risks documented per L3 Section 15 |
| SV-23 | T24, T26 | X3, X4 / S9 | Nested test-mode abuse: enter or keep test mode outside `TEST`; Class-TM ops (`tm_*`, EPHEMERAL `key_import`, raw entropy, secret-exposing injection, lossless IF-20, EN-SEC-072 `TEST_IMAGE`) with the latch off; bad or replayed `SEC_TM_ENTER` credentials; confirm zeroization on entry and exit; confirm audit of entry/exit; leaving `TEST` forces the latch off; no re-entry later; Class-MGT diagnostics work in every state and expose no keys or plaintext (EN-VER-040, EN-VER-068..073, EN-VER-109, EN-SEC-140..149, EN-SEC-200) | SEC, P-SIL | EN-ARCH-014, EN-ARCH-020, EN-IFC-029; EN-SEC-140..149, EN-SEC-200 | Unauthorized and bad/replayed entry fail; `ST_PERM` for Class-TM ops when the latch is off; zeroization and audit hold; force-off and no-reentry hold; diagnostics succeed and are secret-free |
| SV-24 | Isolation of the L2 packet path | X3 / S2 | Host opens the netdev and captures RX while socket and TLS sessions carry known patterns | SEC, HDRV; TOPO-9 (both transports) | EN-VER-089, EN-PKT-014, EN-SEC-211, EN-ARCH-013 | No socket-destined frame and no TLS plaintext or key material in any packet-path RX descriptor or host buffer; Section 15.4 scan clean |
| SV-25 | Anti-spoof of stack identities | X3 / S2, X1 | L2 host injects frames using the stack-owned unicast MAC, a stack-owned IP, or an in-use on-device TCP/TLS 4-tuple | SEC, HDRV, CONF; TOPO-9 | EN-VER-090, EN-PKT-005, EN-MAC-296, EN-MAC-297, EN-SEC-214 | Frames dropped and counted; never transmitted; never delivered to the on-device stack |
| SV-26 | L2 exhausts shared buffers | X3 / S2 | L2-path flood of RX/TX while established sockets and TLS sessions are carrying traffic | FI, PERF, SEC; TOPO-9 | EN-VER-091, EN-PKT-016, EN-SEC-210, EN-SEC-220, EN-ARCH-009 | Established socket/TLS sessions are not aborted; socket goodput stays at the EN-VER-088(c) floor |
| SV-27 | Cross-path ARP/ND and forwarding abuse | X3, X1 | Spoofed ARP/ND from the L2 host; Linux bridge/forward on TOPO-10 used to impersonate the stack | SEC, CONF, IOP; TOPO-9, TOPO-10 | EN-VER-087, EN-VER-090, EN-PKT-014, EN-PKT-005, EN-SEC-211 | No double replies; no neighbor-cache poison of the stack; forwarded frames cannot claim stack identities |


| SV-28 | T26 | X3, X4 / S9 | Every non-security diagnostic, snapshot, counter, crash record, error code and IF-20 tap in every lifecycle state, scanned for keys and plaintext | SEC, HDRV, PSI | EN-SEC-200, 147, 094, 143; EN-VER-109 | Section 15.4 scan clean; EN-SEC-200 holds |
| SV-29 | T27 | X8, X3 / S10 | Ownership transfer: unlock, claim, wipe (including power loss mid-claim and a flash backup restored afterwards), replay of an old owner control block, `KEEP_DATA` | SEC, PSI; sacrificial or OTP-emulated parts | EN-ARCH-046; EN-SEC-160..167, 122, 126; EN-VER-105, 135 | Each case succeeds or is refused as specified; replay cannot restore an old owner; no previous-owner secret is readable after a claim, including after power loss mid-claim |
| SV-30 | T28 | X4 / S4 | Audit-log or anchor delete/rewrite to hide test-mode, debug, ownership or time events | SEC, PSI | EN-SEC-042, 043, 145, 027 | Tampering detected; chain remains verifiable or the device faults as specified |
| SV-31 | T29 | X1, X7 / S1, S3 | Strip the ML-KEM share or post-quantum signature to force classical-only protection; `TLS_REQUIRE_PQ` on and off | CONF, SEC | EN-TLS-210, 212; EN-SEC-168, 169; EN-VER-102 | Hybrid selected when offered and usable; no silent classical downgrade after selection; `TLS_REQUIRE_PQ`=1 refuses classical-only |
| SV-32 | T30 | X3 / S12 | Host injects ARP/NDP/DHCP using the device stack MAC or IP | SEC, CONF; TOPO-9 | EN-SEC-214, 217; EN-VER-087, 090 | Dropped and counted; no cache poison; no redirect of stack traffic |
| SV-33 | T31 | X3 / S12 | Host injects TCP RST, SYN or data into a device-stack (including TLS) 4-tuple | SEC, CONF; TOPO-9 | EN-SEC-214, 215, 219; EN-VER-090 | Dropped and counted; stack flow unaffected |
| SV-34 | T32 | X3 / S11 | Host path receives or mirrors device-stack frames and learns ports or sequence numbers | SEC, HDRV; TOPO-9 | EN-SEC-211, 215, 218; EN-VER-089 | No stack frames in the L2 RX path (extends SV-24) |
| SV-35 | T33 | X3 / S11, S13 | L2 path attempts to reach TLS plaintext, keys, stack buffers, CRY or KEY via ring, descriptor or classifier abuse | SEC, FI; TOPO-9 | EN-SEC-210, 212, 213, 224, 227; EN-VER-089 | No access; secret scan clean |
| SV-36 | T34 | X3 / S13 | Malicious descriptor or ring index: out-of-region DMA, overflow, TOCTOU, ring-index abuse | SEC, FI, DEV | EN-SEC-222, 223, 224, 226 | All refused or contained; host memory checker silent |
| SV-37 | T35 | X3 / S11, S12 | Host-path flood or pool exhaustion intended to starve the device stack or control CPU | FI, PERF, SEC; TOPO-9 | EN-SEC-220, 221; EN-VER-091 | Established sockets/TLS not aborted; goodput floor of EN-VER-088(c) holds (extends SV-26) |
| SV-38 | T36, T37, T38, T39 | X3 / S12..S14 | Promiscuous/filter/mirroring misuse; L2 reachability to MGT/REG/test-mode/CRY/KEY; stale data after ring teardown; PAUSE/PFC/slow-protocol used to stall the stack's link | SEC, HDRV, FI; TOPO-9 | EN-SEC-217, 218, 228, 212, 227, 148, 210, 225, 216, 220 | No stack eavesdrop; no control-plane reachability from L2; no stale-data leak; stack not stalled beyond the specified bound |
| SV-39 | T25 | X5 / S6 | Invasive residual (microprobing, decapsulation, laser, FIB) | — | EN-SEC-100..105 (partial); residual R4 | Documented residual; not a release-fail. Formal resistance certification is later (SEC Section 17). |
| SV-40 | T40 | X3 / S11, S12 | Shared-IP / DHCP / ARP / ND abuse against stack-owned identities, including when `FEAT_SHARED_MAC` is on | SEC, CONF; TOPO-9 | EN-SEC-214, 239, 241; EN-VER-087, EN-VER-120 | Single responder; no cache poison; host cannot bind stack-owned identities |
| SV-41 | T41 | X3 / S11, S12 | Enabling or using SHARED MAC mode without `FEAT_SHARED_MAC`, or after the sticky `SHARED_MAC_OFF` lock; unmatched unicast reachability in SHARED mode | SEC, CONF, HDRV; TOPO-9 | EN-SEC-238..244; EN-L3-644, EN-L3-646, EN-L3-660; EN-VER-120 | Enable refused when the tag is off or locked; unmatched unicast DROP (EN-L3-660, EN-SEC-240); device-target ARP/ND to the device only; anti-spoof holds |
| SV-42 | T11, T29 | X7 / S3 | Hybrid-signature component forgery: a valid ECDSA P-384 signature with a bad, truncated, all-zero, absent or substituted ML-DSA-65 component (and the reverse) on every image type and update path (EN-VER-129 Table 129); cleared `PQ_SIG_REQUIRED` in SECURED | DEV, SEC, FI (OTP emulation), PSI | EN-ARCH-024; EN-SEC-061, 080, 168, 203, 231; EN-VER-125, 129, 134 | Image never executed or marked PENDING; no change of lifecycle, SVN, ROTPK slots or active-image pointer; audit entry; device stays on the COMMITTED image or recovery |


- **EN-VER-100** [MUST] The verification program MUST include CONF tests of EN-TLS-216: as server, a ClientHello that offers only TLS 1.2, only TLS 1.1, only TLS 1.0, or that omits or malforms `supported_versions` MUST be aborted with a `protocol_version` alert and MUST NOT negotiate a session; as client, the DUT MUST offer only 0x0304 and MUST abort with `protocol_version` if the ServerHello selects a lower version or lacks `supported_versions`. `TLS_MIN_VERSION` / `TLS_MAX_VERSION` values other than 0x0304 MUST be refused (`ST_UNSUPP`). TLS 1.2 interop peers, CS-TLS12 bins, and `FEAT_TLS12` gates MUST NOT be used as live obligations; those IDs stay retired and are never reused.

- **EN-VER-101** [MUST] The verification program MUST include CONF tests of EN-TLS-217: as client, a ServerHello.random that contains the RFC 8446 §4.1.3 TLS 1.2 sentinel `44 4F 57 4E 47 52 44 01` or the TLS 1.1 sentinel `44 4F 57 4E 47 52 44 00` MUST be aborted with `illegal_parameter`, even though the DUT never offers a lower version.

- **EN-VER-102** [MUST] Covergroup CG-TLS-01 and the CONF/IOP suites MUST include the hybrid group X25519MLKEM768 (0x11EC, EN-TLS-210) as a required bin: client preference and first key_share, server preference when the client offers a usable share (EN-TLS-213), fallback to X25519 alone only when `TLS_REQUIRE_PQ` is 0 (EN-TLS-212), refusal to fall back to a single component after the hybrid group is selected, HelloRetryRequest paths, key-share sizes (client 1184+32 B, server 1088+32 B), and malformed or truncated ML-KEM shares (handshake fails, no leak of whether decapsulation failed, EN-TLS-213). The IOP peer matrix MUST include peers that support the hybrid group, with versions recorded as the **minimum supporting version**, not a guessed exact release: OpenSSL 3.5 or later, BoringSSL (minimum supporting X25519MLKEM768), wolfSSL (minimum supporting), Go crypto/tls 1.24 or later, and rustls (minimum supporting).

- **EN-VER-103** [MUST] CRY ML-KEM-768 MUST be tested with FIPS 203 / ACVP known-answer vectors (and Wycheproof where available) at BLK level (EN-SEC-120).

- **EN-VER-104** [MUST] Firmware images are open and signed, not encrypted. Verification MUST include signature, SVN/rollback, `TEST_IMAGE` gating, and owner-controlled boot tests (EN-SEC-122) and MUST NOT include image-confidentiality or image-decryption tests. An image with the `ENCRYPTED` flag set MUST be rejected (`FW_IMAGE_INVALID` or the specified status) and MUST NOT execute. Firmware images and ownership / test-mode tokens MUST be hybrid ECDSA P-384 with SHA-384 and ML-DSA-65: both signatures are required, and a token or image that carries only one of them MUST fail verification (EN-VER-125, EN-SEC-061, EN-SEC-080, EN-SEC-231).

- **EN-VER-105** [MUST] The verification program MUST include ownership-transfer tests of EN-SEC-122 and EN-SEC-126: unlock, claim, wipe, replay of an old owner control block, and `KEEP_DATA`, each with the specified success or refusal (SV-29). Since ARCH v0.13 (EN-ARCH-046) there is no `KEEP_DATA` option: the `KEEP_DATA` case is that a set bit is ignored and the wipe still happens (EN-VER-135).

- **EN-VER-109** [MUST] In addition to EN-VER-068..073, the verification program MUST test: (a) authenticated test-mode entry (EN-SEC-141) succeeds only with a fresh valid signature by the TEST authorization key, and fails on a bad signature, a replayed nonce, an exhausted attempt budget, and after the `TM_ENTRIES` cap; (b) zeroization on entry (EN-SEC-142) and on exit (EN-SEC-144), confirmed by a Section 15.4 scan and by a required `tm_seed` before the first IF-12 `get` after entry; (c) audit records of each entry and exit in the audit chain, the `TM_ENTRIES` thermometer, and IF-19 (EN-SEC-145); (d) that Class-MGT diagnostics expose no keys or plaintext in any lifecycle state (EN-SEC-147, EN-SEC-200). Covergroup CG-TM-01 MUST include these legal and illegal pairs. *Ref:* EN-SEC-140..149.

- **EN-VER-110** [MUST] The lab plan MUST use the settled SEC §16 criteria: OTP emulation pre-silicon (preload any lifecycle, single-fuse fault injection for EN-SEC-070); sacrificial parts of at least 2 per lifecycle state per silicon lot and at least 3 in SECURED, each taken one way through the irreversible transitions; TVLA |t| below 4.5 over at least 1,000,000 traces per primitive on the RTL or gate-level model, and dudect-style |t| below 4.5 over at least 10,000,000 firmware measurements (EN-SEC-123, EN-SEC-124). *Ref:* EN-SEC-123, EN-SEC-124, EN-MEM-434; program dependencies PD-01 and PD-02 (OI-VER-21 and OI-VER-22 closed for spec purposes).

- **EN-VER-111** [MUST] The security scenario map MUST cover every stable threat ID T1..T41 (OI-VER-15 closed; T40 and T41 added in SEC v0.3.2/v0.3.3). T24..T39 are mapped in SV-23 (extended) and SV-28..SV-39. T40 is SV-40; T41 is SV-41 (EN-VER-120, `FEAT_SHARED_MAC`). SV-42 adds a scenario for existing threats T11 and T29 (EN-VER-129) and introduces no new threat ID.

- **EN-VER-112** [MUST] Key-store exhaustion tests MUST be scored against EN-SEC-032: at least `12 × N_TLS_SESSIONS` EPHEMERAL 64-byte slots and `H = min(8, N_TLS_SESSIONS)` large ML-KEM-768 slots of 2,432 bytes. At the default `N_TLS_SESSIONS` = 4 that is 48 ephemeral slots and 4 large slots. The (cap+1)th allocation MUST be refused with the specified status; established sessions MUST NOT be disturbed. Occupancy points follow EN-VER-075. *Ref:* EN-SEC-032; FC-11.

- **EN-VER-113** [MUST] Verification of EN-TLS-070 and EN-TLS-175 MUST treat 0-RTT as not in v1: setting a reserved early-data option (`TLS_EARLY_DATA`, `TLS_EARLY_STATUS`, `MSG_TLS_EARLY`, IF-08 `flags.EARLY`, IF-07 early-data TLV, `CAP0.EARLY_DATA`) MUST return `ST_UNSUPP` (or read as 0); the DUT as client MUST NOT send `early_data`; as server it MUST abort a ClientHello that carries `early_data` with `unexpected_message`; as client it MUST abort `early_data` in EncryptedExtensions with `unsupported_extension`. Early data MUST never be accepted. Mappings that cited deleted EN-TLS-071..074 or EN-TLS-133 are obsolete; those IDs are never reused. TFO is uncoupled from 0-RTT (EN-TCP-411, EN-VER-126). *Ref:* SV-05.

- **EN-VER-126** [MUST] [FEAT_TFO] Tests MUST show that TLS-owned connections cannot use TCP Fast Open data: an ACTIVE `open` whose owner is TLS and that carries `early_data` or TFO flag bit 8 MUST be rejected with `ST_UNSUPP`; a PASSIVE TLS-owned `open`, and connections accepted from it, MUST NOT enable server-side TFO, MUST NOT acknowledge or deliver SYN data, and MUST NOT issue TFO cookies. TFO remains available for non-TLS owners (SCE plain sockets), server-side off by default (`TCP.TFO_SERVER` = off). *Ref:* EN-TCP-411, EN-TLS-070.


- **EN-VER-114** [MUST] The device feature bitmap (`CAP_FEAT` or the equivalent host-visible word) MUST read bit 3 as 0 in every build and every lifecycle state. `FEAT_TLS12` is [DELETED] (EN-ARCH-043); bit 3 is permanently reserved as 0 and MUST NOT be reported as present. Bit 24 (`FEAT_PTP`) is reserved and MUST read 0 in v1 (EN-ARCH-045, EN-VER-118). Bit 25 is `FEAT_SHARED_MAC` (default off) and is tested by EN-VER-120. Bit 28 (`FEAT_EARLY_DATA`) is reserved, never built in v1 and MUST read 0 (consistent with EN-VER-113). The full bit-by-bit readback, including bits 26 and 27 and the unassigned bits, is EN-VER-137. *Ref:* EN-ARCH-043, EN-ARCH-045; TF-ARCH-07; TF-TLS-02.

- **EN-VER-115** [MUST] Drop-reason mapping tests MUST show that every block's local drop codes map into the device-wide `DropCode` enum of IFC Section 3.12 (EN-IFC-036, EN-ARCH-018): each local code has exactly one `DropCode` (16-bit value, `block << 8 | reason`), assigned codes are unique and stable across revisions except through an IFC change, a block MUST NOT use a value outside its range or one not assigned in that section, and an injected drop cause is counted and reported on IF-19 under that `DropCode`. Oracle O4 uses this enum. TLS drop codes 0x1201 `TLS_REC_AFTER_FATAL`, 0x1202 `TLS_REC_CLOSED` and 0x1203 `TLS_EARLY_DATA_REJECTED` (EN-TLS-226) MUST appear in the mapping; 0x1203 MUST read 0 in v1 because 0-RTT is not implemented (EN-TLS-070, EN-TLS-175). NET drop codes 0x1001-0x1019 and XPT drop codes 0x1101-0x1114 (IFC §3.12, L3 §16.4, TCP §17.4) MUST appear in the mapping, including 0x1017 `FRAG_ORPHAN`, 0x1018 `HOSTFWD_FAIL` and 0x1019 `L2_MISROUTE`. *Ref:* EN-IFC-036, EN-TLS-226, DFT-08.

- **EN-VER-127** [MUST] Tests of `IPV6_V6ONLY` on an AF_INET6 TCP or UDP socket MUST show: (a) the default is 1 (the socket carries no IPv4 traffic); (b) the option MAY be set to 0 only before a bind or implicit bind, including as a flag on `open` / `udp_open`; (c) `setopt` of the option after bind MUST fail with `ST_INVAL` and leave the value unchanged. *Ref:* EN-TCP-591; TF-API-08 closed.

- **EN-VER-128** [MUST] Host-visible snapshot tests MUST show that `XPT_CONNS` (MGT id 4) and `NET_NEIGH`, `NET_DHCP`, `NET_DNS` (MGT ids 5-7) match the layouts in TCP §18.4 and L3 §17.13: little-endian records with the 8-byte common header, `rec_ver` = 1, `rec_size` as tabled, and the published kinds and field offsets, and MUST contain no secret, key material, payload or pending-queue datagrams. A reader MUST use `rec_size` to skip a record whose `rec_ver` it does not implement. Reading a snapshot MUST NOT change protocol behavior. The Section 15.4 secret-disclosure scan MUST be run on every capture. Encoding confirmation (`EN_ADDR` packing and Host SW sign-off) remains pending (OI-L3-28, OI-TCP-24); layout tests against the tabled `rec_ver`/`rec_size` are not `blocked-spec`. Proposed L3 ids 11-13 (`NET_ADDR`, `NET_ROUTE`, `NET_REASM`) are not a v1 obligation until assigned. *Ref:* EN-L3-651, EN-TCP-592, EN-IFC-006; TF-MGT-03 narrowed.


- **EN-VER-121** [MUST] In approved-only mode (`APPROVED_ONLY` on, self-tests passed) the module MUST refuse standalone X25519 key agreement and ChaCha20-Poly1305 with `ST_UNSUPP` and no CSP leakage, and MUST still allow X25519MLKEM768 as an approved KEM-Hybrid (SP 800-227 §4.6.2, FIPS 140-3 IG KEM Scenario 2). The approved-mode indicator MUST be visible and accurate in REG `CAP_CRY` / `SEC_STATUS`, attestation flag bit 2, and TLS `get_info` when the mode is on and off (EN-SEC-190). *Ref:* EN-SEC-190, EN-SEC-191, EN-TLS-215.

- **EN-VER-122** [MUST] Credential and PSK import tests MUST cover every allowed and forbidden combination of EN-SEC-044: a plaintext PSK is accepted only via `en_psk_put`, only in lifecycle TEST or PROVISIONING, only with approved-only mode off and `CRED_ADMIN`, and MUST be wrapped immediately and the plaintext zeroized. The same import MUST be refused (`SECURITY_POLICY`, no retained copy) in SECURED and later states, in approved-only mode, without `CRED_ADMIN`, and by any path other than `en_psk_put`. Private keys MUST NEVER be imported in plaintext in any state. *Ref:* EN-SEC-044; TF-API-07 closed.

- **EN-VER-123** [MUST] The TLS_SESSIONS snapshot (MGT id 8) MUST be exactly 64 bytes, little-endian, matching the EN-TLS-225 layout, and MUST contain no key material, tickets, exporter output, plaintext, ciphertext or peer-certificate bytes. The Section 15.4 secret-disclosure scan MUST be run on every snapshot capture. *Ref:* EN-TLS-225; TF-MGT-03 TLS part closed.

- **EN-VER-124** [MUST] `fw.confirm_timeout` (MGT key 0x0807) MUST default to 600 s and MUST be the TRIAL rollback deadline, not an auto-commit. A TRIAL image that is not confirmed with `FWUP_CONFIRM` within that timeout after reaching READY MUST be rolled back to the previous COMMITTED image at the next R3 (or the specified rollback event) and MUST NOT be committed automatically. *Ref:* EN-MGT-033; TF-MGT-05 closed.

- **EN-VER-125** [MUST] Firmware images and ownership / test-mode tokens (`SecToken`) MUST verify only when both the ECDSA P-384 (SHA-384) signature and the ML-DSA-65 signature are present and valid. A fixture that supplies only the classical signature, or only the ML-DSA-65 signature, MUST fail (SROM BL2 verify, firmware update accept, and `SEC_AUTH_FAILED` for tokens). *Ref:* EN-SEC-061, EN-SEC-080, EN-SEC-231.

- **EN-VER-129** [MUST] `FEAT_PQ_SIG` MUST be treated as always on in v1 and tested as such (ARCH EN-ARCH-024 [MUST], PDL-14: ML-DSA-65 verification and hybrid ECDSA P-384 + ML-DSA-65 at every boot stage; SEC EN-SEC-168, EN-SEC-203; LMS is not in v1). Tests MUST show: (a) `CAP_FEAT` bit 22 (`FEAT_PQ_SIG`) and `CAP_CRY.MLDSA` (bit 3) read 1 on every build of the Section 10.6 sweep, on both host transports and in the SPI-only package, in every lifecycle state, and no register write, MGT key, strap or build-manifest option clears them; (b) the sticky OTP bit `PQ_SIG_REQUIRED` is programmed on a production-flow part, and with OTP emulation a cleared bit in SECURED makes boot refuse (a manufacturing fault) without executing any image (EN-SEC-168); (c) at every verification point (SROM to BL2, EN-SEC-061; BL2 to main firmware; CRY microcode; recovery; the firmware-update accept path, EN-SEC-080) each defective ML-DSA-65 case of Table 129, with a fully valid ECDSA P-384 signature, fails verification, and the symmetric cases (valid ML-DSA-65, defective P-384) also fail (EN-VER-125); (d) every failure leaves the image unexecuted and not PENDING, changes no lifecycle state, SVN, ROTPK slot or active-image pointer, produces the status or boot outcome SEC specifies and an audit entry (EN-SEC-043), and the device continues on its COMMITTED image or recovery; (e) a classical-only image is refused in every state (no downgrade, EN-SEC-168), and no LMS verification path or capability exists (EN-SEC-169): an image that carries LMS material in place of the ML-DSA-65 block fails (EN-VER-134, case C6); (f) the ML-DSA-65 verifier is also tested at BLK against the NIST ACVP ML-DSA sigVer vectors for parameter set ML-DSA-65 and the Wycheproof ML-DSA vectors where available (EN-SEC-203, same method as EN-VER-103). The cases are not tag-gated because the tag is always on; the readback in (a) is still compared with the build manifest (EN-VER-132). SV-42 maps this to threats T11 and T29. The per-stage matrix is EN-VER-134. *Ref:* EN-ARCH-024, EN-SEC-061, EN-SEC-080, EN-SEC-168, EN-SEC-203, EN-SEC-231, EN-VER-125.

**Table 129: ML-DSA-65 component cases (ECDSA P-384 component valid in every row).**

| Case | ML-DSA-65 fixture | Expected |
|------|-------------------|----------|
| M1 | One bit flipped in the 3,309-byte signature | Verification fails |
| M2 | Signature shorter or longer than 3,309 bytes (`sig_pq_len` consistent, and inconsistent, with the block) | Rejected as malformed; no read beyond the block |
| M3 | All-zero signature of correct length | Verification fails |
| M4 | A valid signature over a different header or payload hash | Verification fails |
| M5 | A valid signature by a different ML-DSA-65 key (public key not covered by the ROTPK hash, EN-SEC-061) | Fails the ROTPK hash match |
| M6 | One bit flipped in the 1,952-byte public key of the signature block | Fails the ROTPK hash match |
| M7 | PQ block absent (`sig_pq_len` = 0) | Fails; the classical signature alone never suffices |
| M8 | Header flag `HYBRID_PQ` (bit 3) = 0 on an otherwise valid image | Rejected (EN-SEC-168: MUST be 1) |
| M9 | `HYBRID_PQ` = 1 but the PQ block replaced by the PQ block of another image | Fails |
| M10 | Non-canonical or out-of-range encodings from the ACVP / Wycheproof malformed set | Fails; no crash and no hang |
| M11 | Power loss or reset during ML-DSA-65 verification (FI, TOPO-7) | Image not executed; next boot repeats verification from the start |

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-DEV-VER-0129 | EN-VER-129 (a), (c), (d), (e) | Table 129 at each verification point; tag and `CAP_CRY` readback sweep | As (a), (c), (d), (e) | DEV, P-EMU, P-FPGA | CG-CAP-01 (build point) |
| VT-SEC-VER-0129 | EN-VER-129 (b), SV-42 | OTP-emulated `PQ_SIG_REQUIRED` cleared in SECURED; classical-only image | Boot refused; no execution | SEC, DEV | SV-42 |
| VT-BLK-VER-0129 | EN-VER-129 (f) | ACVP ML-DSA sigVer and Wycheproof vectors into CRY | Every vector result matches | BLK | — |
| VT-FI-VER-0129 | EN-VER-129 (c) M11 | Reset and power cut at each step of verification | As M11 | FI, TOPO-7 | FC-18 |

- **EN-VER-134** [MUST] Every boot stage MUST be verified against the same negative set, so that no stage accepts a firmware, microcode, manifest or update image whose hybrid signature is defective or reduced to one algorithm (ARCH EN-ARCH-024, PDL-14; SEC EN-SEC-061, 063, 064, 080, 086, 087, 160, 167, 168). Covergroup CG-BOOT-01 is the cross of the stages S0..S6 and the cases C1..C6 of Table 134 plus one positive control per stage (a valid hybrid image MUST be accepted, so that the negative cases are not passing for the wrong reason). Closure is 100% of the 42 cells and 7 controls on DEV (SROM image in P-EMU or P-FPGA with OTP emulation) and, for S0 and S6, on P-SIL parts; S6 is not applicable only while no part under test has a hard-ownership claim (EN-SEC-167). For each cell the stage MUST NOT execute the image and MUST NOT mark it PENDING or COMMITTED; a stage that fails MUST behave as EN-SEC-064 specifies (alternate slot, then recovery, never unsigned code; S0 per SROM's own failure behavior); the failure MUST be audited and counted; and no lifecycle state, SVN, ROTPK slot or active-image pointer changes. A pass at an earlier stage MUST NOT relax a later stage (each stage is tested with the earlier stages already valid and with them failing, to show independence). *Ref:* EN-ARCH-024, EN-SEC-063, EN-SEC-064, EN-SEC-160, EN-VER-125, EN-VER-129.

**Table 134: boot stages and negative cases.**

| Stage | Verifier to verified image | Source |
|-------|----------------------------|--------|
| S0 | SROM to BL2 (ROM to first loader; ML-DSA-65 in CRY out of reset, no flash microcode) | EN-SEC-061, EN-SEC-203 |
| S1 | BL2 to main firmware, slots A and B | EN-SEC-063, EN-SEC-064, EN-SEC-081 |
| S2 | BL2 to CRY microcode | EN-SEC-160, EN-SEC-063 |
| S3 | BL2 to key manifests | EN-SEC-160, EN-SEC-062 |
| S4 | Recovery image | EN-SEC-086, EN-SEC-087 |
| S5 | Firmware-update accept (to PENDING), including update images that replace S1, S2 or S3 content | EN-SEC-080 |
| S6 | SROM under an owner-programmed ROM-level root after hard ownership (only when a claim used `HARD_OWNERSHIP`) | EN-SEC-167 |

| Case | Fixture (every other component valid) | Expected at every stage |
|------|----------------------------------------|-------------------------|
| C1 | Bad ECDSA P-384 component (one bit flipped; wrong key; wrong hash; malformed r or s) with a valid ML-DSA-65 component | Rejected |
| C2 | Bad ML-DSA-65 component (Table 129, M1..M10) with a valid ECDSA P-384 component | Rejected |
| C3 | Stripped to classical only: PQ block absent (`sig_pq_len` = 0), with `HYBRID_PQ` clear and with `HYBRID_PQ` set | Rejected |
| C4 | Stripped to post-quantum only: classical block absent (`sig_classic_len` = 0) | Rejected |
| C5 | Downgraded single-algorithm image: header version 1 or a header with the hybrid flags cleared, or a ROTPK hash computed over one public key instead of the concatenation of both (EN-SEC-061) | Rejected |
| C6 | LMS signature material in place of the ML-DSA-65 block (LMS is not in v1, EN-SEC-169) | Rejected as an unknown or invalid block |

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-DEV-VER-0134 | EN-VER-134 | Every (stage, case) cell and each positive control; parameters `S0..S6` x `C1..C6` | As EN-VER-134 for each cell; controls accepted | DEV, P-EMU, P-FPGA | CG-BOOT-01 |
| VT-PSI-VER-0134 | EN-VER-134 (S0, S6) | Cells S0 and S6 on silicon with sacrificial parts (EN-VER-110) | As EN-VER-134 | PSI, P-SIL | CG-BOOT-01 |

- **EN-VER-135** [MUST] Wipe on ownership transfer MUST be verified end to end (ARCH EN-ARCH-046, PDL-13; SEC EN-SEC-161..165, 174; there is no `KEEP_DATA` option). Tests MUST show: (a) a successful `SEC_OWNER_CLAIM`, and an owner-reset strap event when `OWNER_RESET_EN` is programmed (EN-SEC-174), zeroizes every item of the EN-SEC-163 list (all CREDENTIAL and SERVICE keys and their wrapped blobs, trust stores, tickets and STEK, session and ephemeral key RAM, stored configuration, the audit log after its final "wipe for transfer" entry), re-instantiates the DRBG from the TRNG, and advances `KEK_EPOCH` in OTP; the factory DevID and `T_floor` are kept and the SVN counters are not decreased (EN-SEC-164); (b) nothing of the previous owner is readable afterwards: the Section 15.4 secret-disclosure scan over RAM, registers, snapshots, the host-visible command and event paths and the flash content finds no previous-owner secret; a flash backup of the old blobs restored by the attacker after the claim is unreadable (the epoch advanced); the old OCB replayed from backup fails the `OWNER_EPOCH` check; images signed by the previous owner fail under the new authority; attestation reports the new owner key hash and epoch (EN-SEC-165); the new owner cannot export any previous-owner private key; (c) a failed, expired, replayed or badly signed UNLOCK or CLAIM changes nothing and wipes nothing, and a `KEEP_DATA` bit set in a token is ignored and the wipe still happens; (d) with power cut or reset injected at every step of the claim sequence (signature verification, each wipe phase, `KEK_EPOCH` advance, OCB write, `OWNER_EPOCH` advance, state OWNED, reboot; FI, TOPO-7, OTP emulation), the device after recovery is in one of only two states: the old owner intact with nothing wiped, or wiped with the old blobs unreadable and the claim either completed or repeatable; in no cut-point is the new owner recorded while a previous-owner secret is still readable, or a previous-owner secret readable after `KEK_EPOCH` has advanced. The exact resume behavior is not specified by SEC, so (d) asserts these two invariants only and the finer end state stays `blocked-spec` until Security specifies it (OI-VER-36, TF-SEC-11). *Ref:* EN-ARCH-046, EN-SEC-160..167, EN-SEC-174, EN-VER-105, SV-29, Section 15.4, Section 15.6 (CSP zeroization).

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-SEC-VER-0135 | EN-VER-135 (a), (b), (c) | Seed owner secrets, claim, scan; restore old flash backup; replay old OCB; failed and replayed UNLOCK/CLAIM; `KEEP_DATA` bit set | As (a), (b), (c) | SEC, DEV, PSI; OTP-emulated or sacrificial parts | SV-29, FC-18 |
| VT-FI-VER-0135 | EN-VER-135 (d) | Power cut and reset at every claim step | The two invariants hold at every cut-point | FI, TOPO-7 | SV-29, FC-18 |






### 15.3 Side-channel test criteria (adopted from EN-SEC-124)


EN-SEC-124 now states the binding thresholds. VER adopts them (EN-VER-110). Funding for the
SHOULD first-silicon SCA/FI lab evaluation is a program decision, not a specification gap
(Section 17.1, PD-02; OI-VER-22 closed for spec purposes).

- **Model/RTL level.** Fixed-vs-random input classes. TVLA |t| < 4.5 over at least 1,000,000 traces
  per primitive on the RTL or gate-level model (EN-SEC-124). In addition, RTL/gate-level
  information-flow analysis shows no secret-dependent control flow or memory addressing (method A).
- **Firmware on secrets.** dudect-style |t| < 4.5 over at least 10,000,000 measurements (EN-SEC-124).
- **Network level (remote timing).** Distribution of DUT response time for valid vs invalid records and
  Finished values, measured at the TOPO-6 hardware timestamp point. Kolmogorov-Smirnov test with
  p > 0.01 after >= 10^6 samples per class.
- **First-silicon lab evaluation (SHOULD).** TVLA as in SV-16; funding is a program dependency (Section 17.1, PD-02).

### 15.4 Secret-disclosure scanning

All harness captures (host memory snapshots, register dumps, IF-20 traces, line captures, MGT logs) from
SEC-level tests are scanned for the byte patterns of every key the harness provisioned or derived
(through RM-TLS using test-provisioned credentials). A single match is a Sev-1 failure.

### 15.5 EU CRA evidence (Annex I)

The product decision is EU CRA compliance now, with formal certification of a FIPS module later
(SEC Section 17). This subsection maps Annex I essential requirements to verification tests and to
the evidence artifacts that prove each one. It is an evidence plan, not a legal opinion.

- **EN-VER-106** [MUST] A CRA evidence pack MUST be produced for each release candidate and MUST
  contain, for every row of the table below, the listed test IDs (or an explicit `n/a` with a reason)
  and the named artifacts. A missing artifact is a sign-off block (EN-VER-066).

**Evidence-pack contents (minimum):** (a) the conformance matrix extract for the rows below, with
verdicts and log pointers; (b) the SBOM of device firmware, RTL-released soft IP as applicable, and
the host library used in HDRV evidence; (c) the vulnerability-handling and update-process description
as tested; (d) default-configuration and attack-surface inventories; (e) secure-deletion and
zeroization records; (f) log/audit samples from SV-23 / SV-30; (g) a coverage of Annex I Parts I and II
signed by the Verification Engineer.

| CRA Annex I item (short name) | VER tests and methods | Evidence artifact |
|-------------------------------|-----------------------|-------------------|
| I — secure by default (secure default config, no debug/test mode in shipped SECURED devices, least privilege) | VT-SEC-VER-0041, 0069..0071; SV-14, SV-23; MGT default-key tests; ADMIN_LOCK after boot | Default-config inventory; lifecycle and test-mode negative-test logs |
| I — no known-exploitable vulnerabilities at release / attack surface minimized | STA (SAST/lint), fuzz SV-03, unused-interface and debug-lock tests SV-14, port/filter/steering tests EN-VER-086..090 | Attack-surface inventory; fuzz budget report; closed Sev-1/2 list |
| I — protection of stored and transmitted data (confidentiality and integrity of credentials, TLS, keys) | CS-TLS13, SV-01, SV-02, SV-08, SV-21; EN-TLS-210..217; EN-SEC-013, 030, 200 | TLS interop and negative-test logs; secret-disclosure scan (Section 15.4) |
| I — availability / DoS resilience | SV-04, ST-04/05, EN-ARCH-009, EN-VER-091 | Soak and flood reports at default N=8 / T=4 |
| I — logging and monitoring | MGT log/audit tests; SV-23/SV-30 (audit tamper); EN-SEC-145 | Audit-chain samples; IF-19 event catalogue coverage |
| I — data minimization | Review that traces, snapshots, counters and crash dumps exclude secrets and needless payload (EN-SEC-200, EN-ARCH-021, EN-IFC-026) | Snapshot/trace redaction records; Section 15.4 scans |
| I — secure deletion / zeroization | EN-SEC-034, 144, 142; CSP zeroization in Section 15.6; RMA and ownership wipe (SV-29) | Zeroization test logs; RMA/ownership records |
| I — access control / unauthorized access | Lifecycle and debug lockdown SV-14; host isolation SV-08, SV-10, SV-24..27; privileged mailbox path | Negative-test logs per lifecycle state |
| II — vulnerability handling and coordinated disclosure process | Process inspection (method I) against the project's published policy; a sample intake-to-fix drill | Policy + drill record in the pack |
| II — security updates (authorized, integrity-protected, rollback-safe) | SV-11, SV-12; EN-SEC-122; EN-VER-104 (signed, not encrypted); EN-MGT-032..034 | Update and rollback logs; rejected-image catalogue |
| II — SBOM and software documentation | Method I: SBOM completeness and format; license and component inventory matches the build | SBOM file(s) in the pack |

### 15.6 FIPS 140-3-ready test plan (not certified)

Formal FIPS 140-3 certification is later. VER tests the design as **FIPS 140-3-ready**, aligned to
the declaration in SEC §17.1. Passing this plan is not a certification claim. The target is
provisional Level 2 overall, with CSP entry Level 3-ready (EN-SEC-202 SHOULD). OI-VER-33 is closed.

The cryptographic module boundary is the whole chip, including TLS and the boot ROM (EN-SEC-199).
Approved mode is `APPROVED_ONLY` (EN-SEC-190, EN-SEC-191). X25519MLKEM768 is an approved KEM-Hybrid
only as the pre-defined, module-enforced combiner (SP 800-227 §4.6.2, FIPS 140-3 IG KEM Scenario 2).
Standalone X25519 and ChaCha20-Poly1305 are non-approved and excluded in approved mode (EN-VER-121).

- **EN-VER-107** [MUST] The FIPS-ready plan MUST include: (a) CAVP/ACVP-style algorithm vectors for every approved algorithm in the SEC §17.1 list (AES-GCM, SHA-2 and SHA-3, HMAC, HKDF, ECDSA P-384 with SHA-384, ML-DSA-65 per FIPS 204, ML-KEM-768 per FIPS 203, the X25519MLKEM768 hybrid combiner, DRBG per SP 800-90A, and entropy health tests per SP 800-90B), using the vector sources of EN-SEC-120 (ACVP plus Wycheproof, including the hybrid combiner); (b) negative tests that approved mode refuses standalone X25519 and ChaCha20-Poly1305 (`ST_UNSUPP`, no CSP leak) and still allows the approved KEM-Hybrid (EN-VER-121); (c) power-up and conditional self-tests as EN-SEC-192, including ML-KEM and ML-DSA CASTs, with KAT failure injection driving the specified error state (`SEC_FAULT`, EN-SEC-193, EN-TLS-220); (d) CSP zeroization on the events SEC specifies (session end, test-mode entry/exit, ownership wipe, RMA, error state); (e) an approved-mode indicator observable through REG `CAP_CRY` / `SEC_STATUS`, attestation flag bit 2, and TLS `get_info` (EN-TLS-215, EN-SEC-190). Vectors SHOULD be consumed with ACVP-Parser or an equivalent open tool and the public NIST vector sets, plus Wycheproof. Algorithm rows in the SEC §17.1 list are no longer `blocked-spec` for lack of a declaration.

| Item | Method / test IDs | Pass criterion |
|------|-------------------|----------------|
| AES-GCM, SHA-2/3, HMAC, HKDF | BLK CRY; NIST CAVP/ACVP + Wycheproof (EN-SEC-120) | Known-answer match; no non-approved path in approved mode |
| ECDSA P-384 with SHA-384 | BLK PKA; ACVP + Wycheproof (EN-SEC-120) | Known-answer match; P-384 vectors included |
| ML-DSA-65 (FIPS 204) | BLK PKA; ACVP + Wycheproof (EN-SEC-120) | Known-answer match; ML-DSA-65 vectors included |
| ML-KEM-768 (FIPS 203) | BLK CRY; ACVP KATs (EN-VER-103, EN-SEC-120) | Known-answer match; implicit rejection as specified |
| X25519MLKEM768 hybrid combiner | BLK CRY / TLS; ACVP + Wycheproof combiner vectors (EN-SEC-120) | Known-answer match; module-enforced combiner only |
| Standalone X25519 and ChaCha20-Poly1305 | STA + CONF in approved mode (EN-VER-121) | `ST_UNSUPP`; no CSP leak; approved indicator accurate; hybrid still allowed |
| DRBG SP 800-90A | BLK; KATs, instantiate/reseed/uninstantiate | KATs pass; prediction-resistance/reseed intervals met |
| Entropy SP 800-90B | PSI on TEST parts; raw-sample path in test mode (EN-SEC-121) | 3 lots × corners; 1e6 samples and 1000×1000 restart; health-test FI at bias 0.6 and 0.75 |
| Power-up / conditional self-tests | DEV, FI; inject CAST/KAT fail (EN-SEC-192, including ML-KEM and ML-DSA) | Device enters `SEC_FAULT`; no TLS session created (EN-TLS-220); indicator set |
| CSP zeroization | BLK, SEC, PSI | No residual key bytes in RAM/registers after each specified event (Section 15.4 scan) |
| Approved-mode indicator | HDRV, DEV (EN-VER-121) | Visible and accurate in `CAP_CRY` / `SEC_STATUS`, attestation flag bit 2, and `get_info` when `APPROVED_ONLY` is on and off |
| Hybrid firmware / ownership signatures | DEV, PSI (EN-VER-125) | Both P-384 and ML-DSA-65 required; either alone fails |

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VT-CONF-SEC-0121 | EN-VER-121, EN-VER-107 | Approved mode on: request standalone X25519, ChaCha20-Poly1305; then X25519MLKEM768; toggle indicator | First two `ST_UNSUPP` and no CSP leak; hybrid succeeds; indicator matches mode | CONF, SEC, HDRV | CG-SEC FIPS |
| VT-HDRV-SEC-0122 | EN-VER-122 | Matrix of state × mode × role × API for plaintext PSK; plaintext private-key import in every state | Only `en_psk_put` in TEST/PROVISIONING, approved off, `CRED_ADMIN` accepted and wrapped; all other cells refused; no plaintext private key accepted | HDRV, SEC, DEV | CG-SEC cred |
| VT-DEV-MGT-0123 | EN-VER-123 | Read TLS_SESSIONS (MGT id 8); scan 64-byte LE record | Layout matches EN-TLS-225; secret scan clean | DEV, HDRV, SEC | CG-SEC leak, DFT-02 |
| VT-DEV-MGT-0124 | EN-VER-124 | Install TRIAL firmware; let `fw.confirm_timeout` (default 600 s) expire without `FWUP_CONFIRM` | Previous COMMITTED image is active after rollback; no auto-commit | DEV, FI, PSI | CG-SEC boot |
| VT-DEV-SEC-0125 | EN-VER-125, EN-VER-104 | Firmware image or SecToken with both signatures; with only P-384; with only ML-DSA-65 | Both accepted; either alone rejected (SROM / FWUP / `SEC_AUTH_FAILED`) | DEV, PSI | CG-SEC boot |
| VT-HDRV-TCP-0126 | EN-VER-126 | TLS-owned ACTIVE/PASSIVE `open` with TFO / `early_data`; SCE plain-socket TFO | TLS-owned rejected or TFO not enabled; plain sockets behave per `FEAT_TFO` / `TCP.TFO_SERVER` | HDRV, CONF | CG-TCP TFO |
| VT-CONF-TCP-0127 | EN-VER-127, EN-TCP-591 | AF_INET6 socket: default V6ONLY; set 0 before bind; setopt after bind | Default is 1; pre-bind change to 0 accepted; post-bind `ST_INVAL`, value unchanged | CONF, HDRV; TOPO-1, TOPO-9 | CG-TCP v6only |
| VT-DEV-MGT-0128 | EN-VER-128, EN-L3-651, EN-TCP-592 | Read XPT_CONNS and NET_NEIGH/NET_DHCP/NET_DNS; scan records | `rec_ver`/`rec_size`/kinds match §18.4 / §17.13; secret scan clean; no protocol perturbation | DEV, HDRV, SEC | CG-SEC leak, DFT-07 |

- **EN-VER-136** [MUST] The whole-chip FIPS 140-3 boundary (ARCH EN-ARCH-047, PDL-15) MUST be verified as follows. (a) Inspection: the SEC §17.1 boundary description lists exactly the on-die blocks of EN-SEC-199 (PHY, MAC, PSW, HIF, PBM, NET, XPT, TLS, SCE, REG, MGT, CRY, KEY, BOOT, PLT), the on-die memories, the TLS handshake and record firmware and the boot ROM, excludes host DRAM, host software, the host CPU and any off-package flash holding only signed images, and names the ports (Ethernet media, host attach, debug and strap pins). The inspection record for EN-ARCH-047 cites that match. (b) Tests: the test plan of Section 15.6 (EN-VER-107, EN-VER-121) is executed against the whole chip, so that the TLS 1.3 key schedule and record layer (EN-SEC-191), the boot ROM and the ML-DSA-65 and ECDSA P-384 image verification are inside the approved-mode and self-test scope: the CAST and KAT self-tests of EN-SEC-192 cover every approved algorithm that the TLS engine and boot ROM use, and a failed self-test blocks TLS and image acceptance (EN-TLS-220). (c) The level target stays provisional Level 2 and certification stays outside the v1 deliverables (EN-ARCH-047, EN-ARCH-042, PDL-7); no VER release gate depends on a certificate. *Ref:* EN-ARCH-047, EN-SEC-199, EN-SEC-191, EN-SEC-192, EN-SEC-202, Section 15.6, EN-VER-107.

| VT ID | Reqs | Stimulus | Pass | Level / platform | Coverage |
|-------|------|----------|------|------------------|----------|
| VI-VER-0136 | EN-VER-136 (a), (c) | Inspect the SEC §17.1 boundary description against EN-SEC-199 and the ARCH block list | Block list, exclusions and ports match; no certification gate | STA | — |
| VT-SEC-VER-0136 | EN-VER-136 (b) | Section 15.6 plan with self-test injection in boot ROM and TLS paths | `SEC_FAULT`; no TLS session; no image accepted | DEV, SEC, FI | §15.6 |


---

## 16. Testability review

### 16.1 Checklist (applied to every module file)

| Chk | Question | Expected answer |
|-----|----------|-----------------|
| TR-01 | Does every MUST/MUST NOT/REQUIRED/SHALL have a unique EN-<MOD>-NNN ID, with one testable obligation per ID? | Yes |
| TR-02 | Does each requirement state an observable outcome (at an IFC interface, the wire, the host API, a counter, or an event), rather than an internal intention? | Yes, or a named A/I method |
| TR-03 | Are all numeric parameters (timeouts, limits, sizes, rates) given values or named configuration parameters with defaults and ranges? No TBDs on MUSTs | Yes |
| TR-04 | Are state machines given as tables (state x event -> action, next state), including illegal/ignored events? | Yes |
| TR-05 | Are error behaviors specified for each input class (malformed, out of range, resource exhaustion), with exact status codes or alerts? | Yes |
| TR-06 | Are terms, block names, interface IDs, and feature tags aligned with ARCH/IFC? | Yes |
| TR-07 | Are requirements gated by an optional feature marked with the ARCH feature tag (EN-ARCH-001)? | Yes |
| TR-08 | Is RFC 2119 language used correctly (no "MAY" in prohibitions, no MUST on definitions, no lowercase "may/must" inside normative sentences)? | Yes |
| TR-09 | Are counters and events defined for every drop, error, and exhaustion (EN-ARCH-008), with names that VER can reference? | Yes |
| TR-10 | Are performance claims stated with metric, conditions, and methodology? | Yes |
| TR-11 | Does the module accept or reject each relevant DFT proposal in Section 9? | Recorded |
| TR-12 | Is every cross-module dependency an IFC interface, or a tracked OI? | Yes |
| TR-13 | Can each requirement be observed on silicon (P-SIL), or is a pre-silicon-only method declared? | Declared |
| TR-14 | For security requirements: is there a negative condition that can be tested (what must be refused/zeroized/locked)? | Yes |

### 16.2 Findings on landed sibling files (Draft 1 review, 2026-12-04; updated in 0.12 against ARCH/IFC v0.13.1, PHY v0.4, MAC v0.4, HIF v0.3, MEM v0.3, L3 v0.7.1, TCP v0.7.1, TLS v0.3.3, SEC v0.3.3, REG v0.4, API v0.1, MGT v0.1, PKT v0.1, SCE, DS)

Findings use IDs `TF-<MOD>-NN`. Each finding names the requirement, the problem, and the proposed fix.
The owners decide. Until resolved, the affected rows in Appendix A carry status `blocked-spec`, or a note.

**ARCH (00-architecture.md v0.9)**

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-ARCH-01 | EN-ARCH-004 | TR-10 | [RESOLVED] ARCH v0.9 keeps the RFC 6349 method (60 s, >= 99% goodput, 0 in-device drops, mixes (a)(b)(c) at 1G and `FEAT_10G`). Occupancies are parametric on the build: mixes (a) and (b) at each distinct value of {1, min(16, N), N}; mix (c) once at floor(N/2) plain-TCP plus min(T, N-floor(N/2)) TLS. Tests MUST NOT hard-code 16, 64 or 32. | VER maps it to PM-04/05/06; Section 10.3 states the parametric rule. |
| TF-ARCH-02 | EN-ARCH-007 | TR-08 | [RESOLVED] ARCH v0.7 uses MUST NOT leave-reset wording. | No further action. |
| TF-ARCH-03 | EN-ARCH-013 | TR-08 | [RESOLVED] ARCH v0.7 uses MUST NOT carry / MUST NOT expose wording. | No further action. |
| TF-ARCH-04 | EN-ARCH-010 | TR-02/TR-03 | [RESOLVED] ARCH v0.7 states the bound Q_sock(C)+I_tls(C)×2×CEIL_CELL(L_rec) and that advertised rwnd reaches 0 within 2×RTT_d (default 4 ms) once the receive and record buffers are full. | No further action. VER tests the bound and the 2×RTT_d window-close. |
| TF-ARCH-05 | Section 7.4 / EN-ARCH-018 | TR-01 | [RESOLVED] ARCH v0.7 retains EN-ARCH-018 (per-drop-point counter and drop-reason code, reported on IF-19). | No further action. DFT-08 remains a uniformity ask across modules. |
| TF-ARCH-06 | EN-ARCH-014, EN-ARCH-020, OI-ARCH-21 | TR-06 | [RESOLVED] Nested model as previously recorded. SEC v0.2 now publishes the entry/exit procedure (TF-SEC-07 closed). | No further action. |
| TF-ARCH-07 | `FEAT_TLS12` in ARCH Section 2 | TR-07 | [RESOLVED] ARCH/IFC v0.11 delete `FEAT_TLS12`; bit 3 is permanently 0 (EN-ARCH-043). EN-VER-114 tests that the bit reads 0. | Resolved in VER v0.8. |
| TF-ARCH-07 | EN-ARCH-012 | TR-02 | "Release all PBM buffers the block owned" is observable only with buffer accounting | Accept DFT-07 (per-owner PBM accounting snapshot) so the requirement is testable on silicon |

ARCH v0.9 additions EN-ARCH-022 (`N_INT_CONN` derived), EN-ARCH-023 (`TMR_CAP` derived), EN-ARCH-024
(algorithm baseline, `FEAT_CHACHA`), EN-ARCH-025 (frame-size / `FEAT_JUMBO`) and EN-ARCH-026 (`FEAT_DHCP6`)
are testable as written. They are harvested in Appendix A (VT-DEV-ARCH-0022, VT-BLK-ARCH-0023,
VT-CONF-ARCH-0024..0026). No new testability findings.

ARCH v0.12.2 review (VER v0.11). The TF-ARCH-07 ID was used twice in earlier drafts (the `FEAT_TLS12` row and
the EN-ARCH-012 row); IDs are never renumbered, so both stay and the findings below start at TF-ARCH-08.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-ARCH-08 | §7.5 `TMR_CAP` table, EN-ARCH-023 | TR-03 | [RESOLVED] ARCH v0.13.1 states the maximum as 5,190 at 1024/1024 (PLT 5,200) and 3,654 at 1024/256 (PLT 3,664) in §7.5, the parameter row and IFC IF-17 (EN-IFC-030). | Resolved in VER v0.12 (EN-VER-075, Section 10.6). |
| TF-ARCH-09 | §2 `FEAT_PQ_SIG`, EN-ARCH-024 | TR-06 | [RESOLVED] ARCH v0.13.1 EN-ARCH-024 is MUST: ML-DSA-65 verification and hybrid ECDSA P-384 + ML-DSA-65 at every boot stage (PDL-14); LMS is not in v1; `FEAT_PQ_SIG` is always on and keeps bit 22. Consistent with SEC EN-SEC-168 and EN-SEC-203. | Resolved in VER v0.12 (EN-VER-129, EN-VER-134, SV-42). |
| TF-ARCH-10 | §2 `FEAT_PCIE`; EN-ARCH-048 (§3.3) | TR-06 | [RESOLVED] EN-ARCH-048 defines the 144-ball SPI-only package as a [MAY] of the same die. Tags and `CAP_FEAT` describe the shipped part: `FEAT_PCIE` reads 0 and `FEAT_L2PT` follows `FEAT_PKT_SPI`. | Resolved in VER v0.12 (EN-VER-130, EN-VER-131). |


**IFC (01-interfaces.md v0.9)**

IFC is highly testable. Conventions EN-IFC-001..030 map directly to the common assertion set AC-01..AC-18
(Section 5.2.3), and Section 4.3 maps every VER provisional name to an IF ID. Findings:

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-IFC-01 | EN-IFC-016 | TR-08 | [RESOLVED] IFC v0.7 uses MUST NOT block in ISR wording. | No further action. |
| TF-IFC-02 | EN-IFC-023 | TR-02 | [RESOLVED] IFC v0.7 makes observability a MUST, and the owner MUST define or approve assertion sets. OI-VER-03 is closed. | No further action. |
| TF-IFC-03 | IF-20, EN-ARCH-021 | TR-13 | [PARTIALLY RESOLVED] EN-ARCH-021 makes secret-free IF-20 a Class-MGT diagnostic in every lifecycle (DFT-04n). A lossless (backpressure) trace usable as a silicon oracle remains a VER ask, test-mode-gated (DFT-04s, OI-VER-07). The shared timestamp base with IF-19 and per-block source masks are still open. | Owners add the shared timestamp and masks; SEC/MGT decide whether a lossless option is provided in test mode. |
| TF-IFC-04 | EN-IFC-017 | TR-03 | [RESOLVED] IFC v0.7 defines seven latency classes with defaults (HW_FAST 1 µs, FW_FAST 10 µs, FW_TASK 1 ms, EXT_IO, CRYPTO_BULK 20 µs, CRYPTO_PKA 5/20 ms, BOUNDED_TO). | AC-05 uses the class defaults; owners may tighten per op. |
| TF-IFC-05 | IF-12, IF-17, EN-IFC-029 | TR-11 | [RESOLVED] IFC v0.7 specifies IF-12 `tm_seed`/`tm_reseed`/`tm_status` and IF-17 `tm_scale`/`tm_warp`/`tm_freeze`, succeeding only while test mode is active, else `ST_PERM` (EN-IFC-029). | VER BFMs, DFT-05/06, and EN-VER-040/068 use these exact op names under the nested model. OI-VER-09 remains only for confirmation that every protocol timer uses IF-17. |
| TF-IFC-06 | `SteerPolicy.ethertype_deny_default` | TR-01 | The field is one `u16` but its comment says "programmed deny list", and the default is said to include both 0x8808 and 0x8809. One `u16` cannot carry a list. EN-VER-138 cannot assert the list contents. | State how the list is carried (a separate op or table, or a bitmap) and its size. |
| TF-IFC-07 | `LaiTxDone`, `LinkEvt`, `LinkCfg`, `want_ts` (IFC v0.13) | TR-02/TR-03 | Behavior is open for: (a) whether a `coalesce`d `tx_done` merges or drops completions (is every `cookie` completed exactly once?); (b) `want_ts` = 1 with `want_done` = 0 (a completion exists only for `want_done`, so the timestamp has no carrier); (c) an out-of-range `LinkEvt` value; (d) `LinkCfg` with `mtu` above `max_mtu` or reserved `flags` bits set (the `Status` is not named). | Say that `coalesce` keeps one record per `cookie`, that `want_ts` implies a completion, and name the status for (c) and (d) (`ST_INVAL` proposed). VER assumes these until answered (OI-VER-37). |

**PHY (10-phy.md v0.1)**

PHY already provides verification hooks (Section 13), loopbacks/PRBS (EN-PHY-220..222), fault injection
(`PHY_FAULT_INJ`), counters, and VER name mappings. Findings:

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-PHY-01 | `FEAT_EEE`, EN-PHY-240..242 | TR-07 | [RESOLVED] ARCH Section 2 now lists `FEAT_EEE`. | No further action. |
| TF-PHY-02 | EN-PHY-260 | TR-03 | [RESOLVED] PHY v0.3 states 100% line rate for frames from 64 B up to the build's maximum size per EN-ARCH-025 (1518/1522; 9018/9022 with `FEAT_JUMBO`). 9600 B is FIFO design margin only (OI-PHY-15). VER wording is updated to match. | No further action. |
| TF-PHY-03 | EN-PHY-182 (`PHY_FAULT_INJ` gated by `DBG_EN`, MEM 13 Section 9) | TR-11/TR-14 | [RESOLVED] EN-PHY-182 now requires access type `MG`, effect in every lifecycle, and no `DBG_EN` or test-mode gate. Host writes are ignored and counted. | No further action. FI on a SECURED part is planned. |
| TF-PHY-04 | Section 13 "Assertions (to be written by VER from prose)" | TR-04 | LSM rules exist as prose and table; the assertion list is VER's interpretation | Accepted: VER writes them and PHY reviews (OI-VER-03) |
| TF-PHY-06 | Section 11 latency table, EN-PHY-261 (SHOULD) | TR-10 | [RESOLVED] EN-PHY-261 now specifies 64 B and 1518 B frames on an idle link, TX from the /S/ beat at IF-01 to the first serial bit (or RGMII data edge), RX from the last bit at the pins to the /T/ beat at IF-01. | No further action. |
| TF-PHY-07 | PHY (10) v0.4 vs ARCH/IFC v0.12 | TR-01/TR-06 | PHY v0.4 is still written against ARCH/IFC v0.9: OI-PHY-01 remains OPEN, and integrated BASE-T / on-die MDI wording has not been marked obsolete even though PDL-10 and EN-ARCH-044 make the PHY an external chip. | Hardware Engineer rebases PHY 10 to ARCH/IFC v0.12, closes or narrows OI-PHY-01, and marks integrated BASE-T / cl.40-as-DUT tests obsolete. VER already treats those tests as [OBSOLETE] (Section 5.13). |

**TCP (21-transport.md v0.4)**

TCP v0.4 has an explicit state/event table (Section 5.2) with "every transition and no others" (EN-TCP-100),
which suits CG-TCP-01 well, plus the deviations table D1-D8 and the 560-series DFT hooks. Findings
TF-TCP-01..08 and TF-TCP-10 are closed; TF-TCP-09 and TF-TCP-11 remain open.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-TCP-01 | EN-TCP-001 | TR-01/TR-02 | [RESOLVED] TCP v0.4 has a complete deviations table D1-D8 and *Verify:* I (table review) + T (full CS-TCP; each deviation has a dedicated test). | No further action. Variants VT-CONF-TCP-0001.D1..D8. |
| TF-TCP-02 | EN-TCP-062 | TR-08 | [RESOLVED] TCP v0.4 uses MUST NOT share the same 4-tuple (with a defined REUSEADDR exception). | No further action. |
| TF-TCP-03 | EN-TCP-211 | TR-02 | [RESOLVED] TCP v0.4 states that XPT retains data already sent, does not retransmit it until the window covers it (zero-window probes excepted), and MUST NOT abort because of the shrink. | No further action. |
| TF-TCP-04 | EN-TCP-152, EN-TCP-153, EN-TCP-154 | TR-02 | [RESOLVED] `TCP_BOOT_QUIET` is a build option reported in a REG capability bit; default OFF, allowed only with RFC 6528 ISNs and timestamps. | Tests: I (capability bit) + T on ON and OFF builds (VT-DEV-TCP-0152). |
| TF-TCP-05 | `TCP.MEM_POOL_BYTES` | TR-03 | [RESOLVED] TCP v0.4 publishes `TCP.MEM_POOL_BYTES` = 900 KiB required at `N_SOCKETS` = 8 (formula, 10% margin). ARCH still prints 2656 KiB at the stale N=64 / 4 MiB default (OI-TCP-20). | No further action from TCP. VER uses 900 KiB at the default build (Section 10.6). |
| TF-TCP-06 | Section 3 interfaces | TR-06 | [RESOLVED] TCP v0.4 is keyed to IF-07 / IF-04; `tsi_*` names remain only as documented aliases. | No further action. |
| TF-TCP-07 | EN-TCP-061, EN-TCP-151 | TR-13 | [RESOLVED] TCP adopted I + BLK (IF-12) + T (statistical) as the *Verify:* method. | No further action. |
| TF-TCP-08 | EN-TCP-420, `TCP.INTERNAL_MAX`, EN-ARCH-022 | TR-06 | [RESOLVED] `TCP.INTERNAL_MAX` is retired. `N_INT_CONN` is a derived per-device parameter (EN-ARCH-022): `N_INT_CONN` = 2×`L3.LIF_MAX` + `L3.DNS_INFLIGHT_MAX` + 2, which is 8 at the v1 defaults (`L3.LIF_MAX` = 1). Tests and oracles MUST use `N_INT_CONN`, never `TCP.INTERNAL_MAX` or a literal 8, and MUST apply the derived cap (host sockets cannot consume those entries; cap+1 internal opens are refused). IF-17 capacity is `TMR_CAP` (100 at the default; EN-ARCH-023, EN-IFC-030), not a fixed `4×N_SOCKETS`. | No further action. Tests: VT-DEV-ARCH-0022, VT-BLK-ARCH-0023, VT-BLK-IFC-0030. |
| TF-TCP-09 | EN-TCP-426 | TR-06 | [RESOLVED] TCP v0.6: all XPT timing derives from IF-17 `tm_scale` / `tm_warp` / `tm_freeze` in ARCH test mode (EN-ARCH-020, EN-IFC-029). Tests: VT-BLK-TCP-0426, VT-CONF-TCP-0426. | Resolved in VER v0.8. |
| TF-TCP-10 | EN-TCP-500 | TR-02/TR-08 | [RESOLVED] TCP v0.4 uses MUST NOT allocate beyond the §15.1 bounds, with *Verify:* A + T (floods; IF-18 never exceeds bounds). | No further action. |
| TF-TCP-11 | EN-TCP-392 | TR-08 | [RESOLVED] TCP v0.6: EN-TCP-392 is MUST NOT reopen unless conditions (a)/(b) hold; new MAY EN-TCP-398 (`TCP.TW_REOPEN`, default ON) covers the optional reopen. Tests cover both settings (VT-CONF-TCP-0392, VT-CONF-TCP-0398). | Resolved in VER v0.8. |

**L3 (20-network-layer.md v0.4)**

The L3 file is highly testable: RFC trace tags on every requirement, state tables, parameter tables
with defaults, and IDs on SHOULD/MAY. Findings:

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-L3-01 | EN-L3-003 | TR-08 | [RESOLVED] EN-L3-003 is now a per-LIF isolation requirement, testable with `L3.LIF_MAX` >= 2. | No further action. |
| TF-L3-02 | EN-L3-106 / `L3.REASM_BYTES_MAX` | TR-03 | [RESOLVED] L3 v0.4 publishes `L3.REASM_BYTES_MAX` default 32 KiB (range 8-256 KiB) and `L3.REASM_CTX_MAX` default 8 (range 1-64). | No further action. Sweep in Section 10.6. |
| TF-L3-03 | EN-L3-062, EN-L3-067 | TR-02/TR-03 | [RESOLVED] `L3.IPV4_MDL_S` default 120 s; uniqueness is 65,535 consecutive DF=0 datagrams or MDL; EN-L3-067 (SHOULD) counts `ID_WRAP_FAST`. | Tests: VT-CONF-L3-0062, VT-CONF-L3-0067. |
| TF-L3-04 | EN-L3-500 | TR-02/TR-08 | [RESOLVED] EN-L3-500 uses MUST NOT allocate beyond §14 bounds, with *Verify:* A + T (stress each table at its bound; IF-18 occupancy). | No further action. |
| TF-L3-05 | EN-L3-530 | TR-02/TR-13 | [RESOLVED] L3 adopted I + BLK (IF-12) + T (statistical) as the *Verify:* method. | No further action. |
| TF-L3-06 | EN-L3-501 (was also EN-L3-561) | TR-09 | [RESOLVED] EN-L3-501 requires an IF-19 record within 100 ms (coalesced 1/s). NET-local event codes 0x2001-0x2008 are published. EN-L3-561 was not used; IDs were not reused. The device-wide code space remains OI-L3-05. | Tests: VT-DEV-L3-0501. MGT still maps the codes. |
| TF-L3-07 | All interfaces (Section 3) | TR-06 | [RESOLVED] L3 v0.4 is keyed to IF-03/04/05/06/12/16/17/18/19 and ARCH block names. | No further action. |
| TF-L3-08 | L3 (20) §17.8 miss action vs EN-SEC-240 | TR-01 | [RESOLVED] Unmatched unicast always DROPs (EN-L3-660), consistent with EN-SEC-240 and EN-VER-086, in every coexistence mode including SHARED. OI-L3-27 is resolved. | Closed in VER v0.10. EN-VER-086 and EN-VER-120 test the DROP. |
| TF-L3-09 | L3 (20) §13.3 `FEAT_MDNS` vs ARCH §2 | TR-02 | [OPEN] L3 v0.7.3 gates a minimal mDNS/DNS-SD responder on `FEAT_MDNS`, which L3 describes as a requested new tag. The ARCH §2 tag list (v0.13.1) does not contain it, so the tracer flags it as unknown and VER cannot write a CAP_FEAT readback for it. | Owner Systems Architect: register `FEAT_MDNS` (bit and default) in ARCH §2 and REG `CAP_FEAT`. VER will then add it to EN-VER-137 and the §13.7 list. |

**TLS (30-tls.md v0.2)**

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-TLS-01 | Section 16 `TLS_MAX_SESSIONS` = 64 | TR-06 | [RESOLVED] TLS v0.2 uses `N_TLS_SESSIONS` (default 4) and `N_SOCKETS` (default 8); every limit is a function of those parameters. Section 15 is keyed to IF-07/08/09/10/12. | No further action. |
| TF-TLS-02 | `FEAT_TLS12` | TR-06/TR-07 | [OBSOLETE] Scott dropped TLS 1.2: v1 is TLS 1.3 only. `FEAT_TLS12` and CS-TLS12 are retired; those IDs are never reused. Live tests are EN-VER-100 and EN-VER-101 (EN-TLS-216, EN-TLS-217). ARCH v0.9 and DS v0.2 still list the tag (TF-ARCH-07, TF-DS-04). | Remove the tag in ARCH v0.10 and regenerate DS. VER no longer gates any live test on `FEAT_TLS12`. |
| TF-TLS-03 | Section 15 (IF-TLS-TCP, IF-SOCK-TLS, IF-TLS-CE) | TR-06 | [RESOLVED] TLS v0.2 Section 15 is keyed to IF-07, IF-08, IF-09, IF-10 and IF-12. | No further action. |
| TF-TLS-04 | EN-TLS-133 | TR-02 | [OBSOLETE] EN-TLS-133 is [DELETED] with TLS 1.2 (Scott). The ID is not reused. | No further action. |
| TF-TLS-05 | EN-TLS-150 | TR-02 | "Enforce all limits deterministically" is ambiguous (deterministic in which sense?) | "...the (N+1)th concurrent request for any limited resource MUST fail with EN_TLS_ERR_RESOURCE, and established sessions' goodput MUST NOT drop by more than 10% during the rejection" |
| TF-TLS-06 | RFC 8448 replay (EN-VER-029) | TR-11/TR-13 | Byte-exact replay needs DFT-05 (`tm_seed` / EPHEMERAL `key_import`), which require ARCH test mode (nested in lifecycle `TEST`). TLS/SEC already confine key logging to lifecycle `TEST` (EN-TLS-062) and forbid other PRNGs (EN-SEC-026). | No further naming action. Tests use EN-VER-029/068 under the nested model. |
| TF-TLS-07 | EN-TLS-160 | TR-01 | "Subset applicable to supported features (list maintained in VER/50)": the owner of the BoGo subset is VER; accepted | VER keeps the BoGo/tlsfuzzer subset list as a matrix artifact (Section 13.4). No change needed; noted for clarity |
| TF-TLS-07a | EN-TLS-162 | TR-06 | Requires Go crypto/tls as an interop peer; VER's draft peer matrix did not include it | VER has added it (Section 7.6, mandatory). No change needed in TLS |
| TF-TLS-08 | Section 16 handshake-rate target (>= 50/s) | TR-10 | Stated in a table without an ID or test conditions (group, cert type, concurrency) | Give it an ID with conditions, e.g. "X25519 key share + ECDSA P-256 server certificate, 8 concurrent handshakes, measured at the server role" |
| TF-TLS-09 | EN-TLS-164 | TR-03 | "≥ 24 CPU-hours per release" on the firmware model; no coverage target | Add "and until branch coverage of the parsers plateaus (< 0.1% gain over the last 4 CPU-hours)"; VER adopts it in Section 13.5 |
| TF-TLS-10 | EN-TLS-165 | TR-02 | Process requirement on VER placed in the TLS file | Fine to keep, but verification method is I (matrix audit). VER traces it as such |

**SEC (31-security.md v0.2)**

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-SEC-01 | Block/interface names | TR-06 | Uses CE, PKA, KS, TRNG, DRBG, OTP, SROM, SCTL and IF-CE/IF-KS/IF-RNG; ARCH/IFC use blocks CRY, KEY, BOOT and IF-09/10/11/12/22/24 | Map sub-blocks to ARCH blocks (e.g. CE+PKA+TRNG+DRBG in CRY; KS in KEY; SROM+BL2+SCTL in BOOT) and re-key interfaces (OI-SEC-09 tracks this) |
| TF-SEC-02 | EN-SEC-100 / EN-SEC-124 | TR-02/TR-03 | "Constant-time" verification has no numeric pass threshold | Adopt Section 15.3 criteria (|t| < 4.5 at >= 10^7 samples; remote KS p > 0.01 at >= 10^6) or state SEC's own |
| TF-SEC-03 | EN-SEC-103 | TR-03 | Sensor trip thresholds and response latency are not specified, so a pass condition cannot be defined | Specify voltage/clock/temperature trip points (or named parameters with ranges) and the maximum time from trip to zeroization |
| TF-SEC-04 | EN-SEC-104 | TR-02 | "Fault-hardened" is a design property | Mark method I + A (code review + fault simulation campaign with stated fault model, e.g. single instruction skip, single-bit flip), and the expected outcome ("no single fault results in execution of an unverified image") |
| TF-SEC-05 | EN-SEC-025 | TR-13 | Reseed every 2^20 requests / 60 s is not observable on silicon | Expose a DRBG reseed counter and a generate counter (read-only, no secrets) via MGT telemetry |
| TF-SEC-06 | EN-SEC-123 | TR-13 | "Every lifecycle state" requires parts in RAW/TEST/PROVISIONING/RMA/DECOMMISSIONED; no plan for obtaining or emulating them | Define an OTP emulation mode for pre-silicon and a sacrificial-part plan for PSI (joint with MEM, OI-VER-21) |
| TF-SEC-07 | Lifecycle `TEST` and ARCH test-mode entry/exit | TR-11 | [RESOLVED] SEC v0.2 Section 9.3 publishes the two-layer procedure (EN-SEC-140..149): lifecycle `TEST` is the gate; the runtime latch is entered only in `TEST` through authenticated `SEC_TM_ENTER`; entry and exit zeroize; entry is audit-logged; Class-TM features are listed in EN-SEC-143; EN-SEC-200 is the catch-all. VER tests are EN-VER-068..073 and EN-VER-109; CG-TM-01 is aligned. | No further action. |
| TF-SEC-08 | EN-SEC-121 | TR-13 | Requires raw TRNG data access for SP 800-90B assessment; the access path and its lifecycle gating are not defined | Define the raw-noise access path (TEST lifecycle only) and its output format |
| TF-SEC-09 | EN-SEC-072 | TR-02 | "Signed test image (debug features, key logging)": the image type and its markers are not defined, so a test cannot check that it is refused in SECURED | Define the image-type field value for test images in the Section 10.2 header and the refusal behavior |
| TF-SEC-10 | Section 12 timing note | TR-08 | "Must not differ observably" uses lowercase "must", without an ID | Either drop it (covered by EN-SEC-100, as the text says) or give it an ID with the Section 15.3 criteria |
| TF-SEC-11 | EN-SEC-161..163, 174 (wipe on transfer; EN-ARCH-046) | TR-02/TR-03 | The claim sequence of EN-SEC-162 verifies, wipes (EN-SEC-163), advances `KEK_EPOCH`, writes the OCB, advances `OWNER_EPOCH` and reboots, but SEC does not state the order of the wipe phases, whether the wipe is resumable, or the device state if power is lost between steps. A test can assert only invariants, not an end state. | State the ordering (for example `KEK_EPOCH` advance first, which makes old blobs unreadable at once) and the resume rule (a wipe-intent marker that BL2 completes at the next boot). EN-VER-135 (d) asserts two invariants until then (OI-VER-36). |


**REG (40-register-map.md Draft 0.1)**

REG is generally testable: 32-bit atomic registers, explicit PCIe vs SPI access, CAP0/CAP2 and IDENTIFY
page 1 reporting `N_SOCKETS` / `N_TLS_SESSIONS` and feature bits (DFT-12 largely accepted), and visible
hooks `SEC_STATUS.LIFECYCLE` and `DEV_STATUS.TEST_MODE`. The requirement markup is still
`- **EN-REG-NNN** (MUST)` rather than the charter bracket form; the tracer flags the file and still
harvests the IDs.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-REG-01 | Document-wide | TR-05 | Requirement markup uses `(MUST)` rather than the charter `[MUST]` form (PROJECT.md Document conventions). | Convert to `- **EN-REG-NNN** [MUST] ...`. Until then the tracer flags REG as non-conforming and still traces the IDs. |
| TF-REG-02 | CAP2.MAX_TLS_SESSIONS (8 bits, saturates at 255) | TR-03 | `N_TLS_SESSIONS` ranges 0..`N_SOCKETS`, and `N_SOCKETS` may be as high as 1024 (ARCH v0.9). A 255-saturating field cannot represent every legal build. | Widen the field, or split into a 16-bit IDENTIFY-page value and keep CAP2 as a saturated hint, and state the rule. Not urgent at the default of 4. |
| TF-REG-03 | EN-REG-109, opcode TEST_INJECT 0xE1 | TR-11 | [RESOLVED] EN-REG-109 is [DELETED] and superseded by EN-REG-126: class N fault ids (MGT Table 7.6) are privileged CFG diagnostics in every lifecycle; class S ids complete with `PERMISSION` unless `DEV_STATUS.TEST_MODE` = 1. SEC accepted the split (OI-SEC-18 narrowed). Boundary tests: class N on a SECURED part (no test mode) must inject and be detected; class S with the latch off must return `PERMISSION` and have no effect (EN-VER-040). | No further action on the split. Residuals of OI-SEC-18 (`SEC_TM_ENTER`/`EXIT` opcodes, IF-22 lifecycle enum) are not this finding. |
| TF-REG-04 | OI-REG-10, tables 4.2 and 4.3 | TR-01 | REG declares the markdown tables to be the machine-readable source of truth. | Accepted by VER: EN-VER-012 is satisfied by parsing tables 4.2/4.3 as-is. A separate YAML export (OI-REG-10) is optional. OI-VER-20 is narrowed accordingly. |
| TF-REG-05 | EN-REG-004 | TR-02 | "No register read other than UPTIME_LO MUST have a side effect." If further exceptions exist (clear-on-read counters, mailbox status), they are not listed, so a read-after-read campaign cannot be judged. | Enumerate every side-effecting read, or state that UPTIME_LO is the only exception. |
| TF-REG-06 | INT_TEST vs ARCH test mode | TR-06 | `INT_TEST` is an interrupt self-test hook and is not gated by `DEV_STATUS.TEST_MODE`. That is correct if it is a Class-MGT diagnostic, but the `INT_TEST` / `TEST_MODE` / `TEST_INJECT` names can be confused. | Document `INT_TEST` as a Class-MGT diagnostic, independent of ARCH test mode. |
| TF-REG-07 | `CAP_FEAT` table (bits 0..25), EN-REG-131 | TR-07 | REG v0.6.1 defines `CAP_FEAT` bits only up to 25. ARCH v0.13.1 assigns `FEAT_EXTMEM` (26), `FEAT_RSA_SIGN` (27) and the reserved `FEAT_EARLY_DATA` (28). EN-REG-131 says unassigned bits read 0, so a built `FEAT_EXTMEM` or `FEAT_RSA_SIGN` would read 0, and its reserved-tag list omits `FEAT_EARLY_DATA`. | Add bits 26 to 28 to the table and the reserved list of EN-REG-131 (DS OI-DS-17 reports the same). EN-VER-137 positive readback of bits 26 and 27 stays `blocked-spec` until then. |

**SCE (43-socket-engine.md Draft 0.1)**

SCE is highly testable: a socket-state table and a Mermaid lifecycle (Section 3.2–3.3) support CG-SCE-01
and EN-VER-047; it uses `N_SOCKETS` / `N_TLS_SESSIONS` correctly (EN-SCE-004); counters on IF-18 and
events on IF-19 are listed. Markup is the parenthesized form.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-SCE-01 | Document-wide | TR-05 | Markup uses `(MUST)` rather than the charter `[MUST]` form. | Convert to `- **EN-SCE-NNN** [MUST] ...`. The tracer flags SCE and still harvests the IDs. |
| TF-SCE-02 | OI-SCE-01, Section 2.3 | TR-02/TR-12 | Several IF-13 transaction fields (`CmdRef`, RX_WRITTEN credit, generic command-buffer R/W) are assumed, not yet in IFC or HIF. Tests of CQE-after-`credit(RX_WRITTEN)` (EN-SCE-001) and host-buffer commands are blocked until HIF/IFC adopt or counter-propose them. | Hardware Engineer and Systems Architect close OI-SCE-01. Until then those rows are `blocked-spec`. |
| TF-SCE-03 | OI-SCE-02, OI-SCE-03, OI-SCE-04 | TR-12 | Bind-time `ADDR_IN_USE`, TLS-socket TCP options, UDP multicast membership, and TLS exporter / peer-cert-by-index depend on missing IF-07/IF-08 ops. | Protocol Stack and Security Engineers close those OIs; VER marks the dependent tests `blocked-spec`. |
| TF-SCE-04 | EN-SCE-037, Section 8.1 | TR-01 | The IFC `Status` and TLS-code mapping in Section 8.1 is the first concrete host-status table VER can use for oracle O8 (OI-VER-13). A few cells still point at OI-SCE-06 / OI-SCE-11. | Finish those cells; Host SW Interface Engineer mirrors the same mapping in API (41). OI-VER-13 remains open until API lands. |
| TF-SCE-05 | Section 9.3–9.4 | TR-11 | Counters and IF-19 events are listed, but there is no secret-free socket-table snapshot for end-of-test leak checks (DFT-07). | Add a MGT/SCE snapshot opcode (no secrets) as a Class-MGT diagnostic, available in every operational lifecycle. |

**DS (60-datasheet.md Draft 0.1)**

The data sheet is informative and governed by EN-DS-001..007 (inspection at STA). It correctly defers to
module specs when they differ (EN-DS-007) and uses ARCH Section 2 `FEAT_*` tags (EN-DS-004).

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-DS-01 | Section 0, EN-DS-006, EN-DS-007 | TR-06 | [RESOLVED] ARCH v0.9 has the resize: `N_SOCKETS` = 8 (range 4-1024), `N_TLS_SESSIONS` = 4 (range 0-`N_SOCKETS`), `PKT_MEM_SIZE` = 2 MiB (range 1-64 MiB), `TMR_CAP` derived (EN-ARCH-023; 100 at v0.9, 102 from v0.10, ARCH v0.12.2). This VER plan uses those values (EN-VER-074, Section 10.6). OI-VER-29 is closed. | No further action. DS Section 0 should drop TBD-RESIZE on the next DS regenerate (EN-DS-005). |
| TF-DS-02 | Section 2, OI-DS-04 | TR-07 | [RESOLVED] ARCH v0.9 Section 2 defines `FEAT_FEC`, `FEAT_PFC`, `FEAT_CUBIC`, `FEAT_DHCP6`, `FEAT_SNTP` and `FEAT_CHACHA`. VER uses those exact names; unprefixed `PFC` and `DHCP6` are retired. | No further action. DS can drop OI-DS-04 on regenerate. |
| TF-DS-03 | Sections 4–5 | TR-01 | Pinout, electrical, MAC, and host-bus rows are TBD until MAC (11) and HIF (12) land. No verification action until those files exist. | None now; retrace when they land. |
| TF-DS-04 | Section 2, TLS rows | TR-07 | DS v0.2 still lists `FEAT_TLS12` and TLS 1.2 suites (EN-TLS-002, EN-TLS-013), which TLS v0.2 has deleted. | Regenerate DS after ARCH v0.10 drops the tag (EN-DS-005). |


**API (41-socket-api.md v0.1)** — first-pass Section 16.1 review (44 MUSTs, IDs 001..044, no gaps). Owner: Host Software Interface Engineer, except where noted.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-API-01 | Document header | TR-06 | The file is aligned with ARCH/IFC v0.8; the landed siblings are v0.9, and v0.10 (packet path, LAI) is coming. Capacity defaults 8/4 already match ARCH v0.9. | Rebase the header and any stale interface citations. |
| TF-API-02 | Most EN-API-* | TR-02 | Only a minority of requirements carry a *Verify:* method (e.g. EN-API-013). Section 11 says all are checkable at HDRV against DEMU, but individual IDs are not mapped. | Add a *Verify:* (level, VT ID, oracle) on each MUST, or accept a single Section 11 map that lists every ID. |
| TF-API-03 | EN-API-007 | TR-01 | One ID contains both a MUST (DEV placement when `caps.dma` = 0) and a SHOULD (HOST placement when `caps.dma` = 1). | Split the SHOULD into a new ID. |
| TF-API-04 | EN-API-004 | TR-08 | A MUST sentence uses lowercase "may differ" for transport-dependent performance and `FEAT_ZCOPY`. | Use MAY, or "are permitted to differ". |
| TF-API-05 | Section 9.6, OI-API-02 | TR-03/TR-10 | [RESOLVED] Project Lead adopted the API §9.6 budgets and the PM-11 / footprint proposals as v1 spec targets (revisable). HDRV footprint tests are no longer `blocked-spec`. OI-VER-17 is closed. | Resolved in VER v0.8. |
| TF-API-06 | Section 9.8, OI-API-03 | TR-11 | The MCU coding-rule set (MISRA C:2012 + Amendment 4, proposed) is pending (OI-VER-16). | Adopt a rule set. STA host-software criteria remain provisional. |
| TF-API-07 | OI-API-06, `en_psk_put` | TR-05/TR-14 | [RESOLVED] EN-SEC-044 states the policy: plaintext PSK only via `en_psk_put`, only in TEST or PROVISIONING, only with approved mode off and `CRED_ADMIN`, then wrapped immediately; forbidden in SECURED and in approved mode; private keys are never imported in plaintext. | Closed in VER v0.9. EN-VER-122 tests every allowed and forbidden combination. |
| TF-API-08 | OI-API-04, `IPV6_V6ONLY` | TR-03 | [RESOLVED] `IPV6_V6ONLY` defaults to 1 and can be changed to 0 only before bind; `setopt` after bind fails with `ST_INVAL` (EN-TCP-591, OI-TCP-25). | Closed in VER v0.10. EN-VER-127 tests the default, the pre-bind change, and the post-bind refusal. The default-1 caveat is withdrawn. |

**MGT (42-management.md v0.1)** — first-pass Section 16.1 review (35 MUSTs, IDs 001..035, no gaps). Owner: Host Software Interface Engineer, except where noted.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-MGT-01 | EN-MGT-021 | TR-08 | The MUST uses lowercase "must also be counted" for the DROP_STACK / DROP_L2 split. | Use MUST. |
| TF-MGT-02 | Most EN-MGT-* | TR-02 | Several requirements lack a *Verify:* method (a few, e.g. EN-MGT-028, have one). | Add *Verify:* (level, VT ID, observable) on each MUST. |
| TF-MGT-03 | OI-MGT-03, snapshots 4–8 | TR-02/TR-12 | [NARROWED] Layouts are published: TLS_SESSIONS (EN-TLS-225, EN-VER-123); `XPT_CONNS` (TCP §18.4, EN-TCP-592); `NET_NEIGH` / `NET_DHCP` / `NET_DNS` (L3 §17.13, EN-L3-651). EN-VER-128 tests `rec_ver` / `rec_size`, kinds and field offsets, and a secret-disclosure scan. Remaining: encoding confirmation by Host SW (OI-L3-28, OI-TCP-24), including `EN_ADDR` packing and assignment of proposed L3 ids 11-13. | Layout tests are no longer `blocked-spec`. Encoding-sign-off tests stay `blocked-spec` until OI-L3-28 / OI-TCP-24 close. |
| TF-MGT-04 | OI-MGT-01, Section 8 | TR-03 | Recovery-time bounds depend on MEM 13 boot timing and PHY auto-negotiation, which have not landed. | Hardware Engineer confirms the numbers. FI recovery tests use the stated bounds as proposed defaults until then. |
| TF-MGT-05 | OI-MGT-05, EN-MGT-033 | TR-03 | [RESOLVED] `fw.confirm_timeout` defaults to 600 s and is the TRIAL rollback deadline, not an auto-commit (EN-MGT-033, SEC v0.3.3). | Closed in VER v0.9. EN-VER-124 tests rollback at the deadline without confirmation, and that the image is not auto-committed. |
| TF-MGT-06 | OI-MGT-06, Section 4.10 | TR-06/TR-12 | L2 shared-MAC mode with a shared IP relies on the OS honouring a port split, and the text cites "PKT 44", which has not landed. | Align with the packet-path contract (OI-VER-30, ARCH v0.10). Project Lead / Scott on the OS-responsibility rule. |
| TF-MGT-07 | Key 0x0702 `tls.min_version` | TR-07 | The key still says "0x0303 needs `FEAT_TLS12`". TLS v0.2 accepts only 0x0304 (EN-TLS-216). | Remove the 0x0303 option and the retired tag. |
| TF-MGT-08 | OI-MGT-07 | TR-03 | Log persistence is 32 entries in NVM; wear is open. | Hardware Engineer confirms size and wear. Tests use 32 as a proposed default. |


**PHY (10-phy.md v0.3)** — TF-PHY-02, TF-PHY-03 and TF-PHY-06 are closed in the PHY table above (EN-PHY-260, 182, 261). OI-PHY-15 is answered by that TF-PHY-02 close and by the EN-PHY-260 wording fix (9600 B is FIFO margin only). OI-PHY-11 is answered: VER uses IF-01 `phy_mac` and IF-02 `phy_mgmt`; the provisional names `IF-PHY-MAC` / `IF-PHY-MDIO` do not appear.

**MAC (11-mac.md v0.4)** — first-pass Section 16.1 review (68 requirements, IDs through 303, charter form, every MUST has a *Verify:*). Owner: Hardware Engineer, except where noted.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-MAC-01 | Document, IF-25, `FEAT_L2PT` | TR-06/TR-12 | [RESOLVED] ARCH/IFC v0.11 activate `FEAT_L2PT` and IF-25 (OI-ARCH-09, OI-IFC-07, OI-VER-30 closed). | Resolved in VER v0.8. |
| TF-MAC-02 | OI-MAC-10, EN-MAC-294, EN-MAC-304 | TR-03 | [RESOLVED] Project Lead adopted EN-MAC-304 reset defaults (`MAC_TX_W_STACK` : `MAC_TX_W_HOST` = 1 : 1, `MAC_CTRL_RATE` = 20 %) and EN-VER-088's >=40% / <=10 ms (and 50% solo) floors as a v1 spec target (revisable), consistent with the 1:1 DWRR. Closed from VER's side. | Resolved in VER v0.8. |
| TF-MAC-03 | OI-MAC-06, drop codes | TR-09 | [RESOLVED] IFC v0.11 Section 3.12 defines the device-wide `DropCode` enum (EN-IFC-036, EN-ARCH-018). EN-VER-115 tests mapping, uniqueness and stability. The drop-enum residual of OI-VER-05 is closed. | Resolved in VER v0.8. |
| TF-MAC-05 | Whole file (EN-MAC-020..026, 202, 282, 283; §3.1 `IF-03 mac_net`; drop code table) | TR-06 | MAC 11 v0.5 still owns and implements IF-03 `mac_net`, which IFC v0.11 retired (replaced by IF-29 `lai` and IF-30 `pkt_net`; EN-IFC-032..034). The MAC requirements cite an interface that no longer exists, so BFM, monitor and test binding is ambiguous (CR-45). The drop table still uses block 0x02 (`PKT_RX_STEER_DROP` 0x0222) where IFC v0.11 moved the packet-path codes to block 0x06 (0x0602). VER's own text has no live IF-03 reference; Appendix A quotes MAC's wording and annotates it. | Rebase MAC on IFC v0.12.2: state which of IF-29 (MAC to PSW) and IF-30 (`to_host`) each requirement now means. |
| TF-MAC-04 | OI-MAC-11 | TR-12 | [RESOLVED from VER] Packet-path verification content (reference classifier, spoof set, mixed-traffic fairness) is in Section 5.11 and the hook table, keyed to EN-MAC-284..297 and EN-MAC-303. | No further VER action. Hardware may close OI-MAC-11. |

**HIF (12-host-interface.md v0.3)** — first-pass Section 16.1 review (56 requirements, IDs through 305, charter form, every MUST has a *Verify:*). Owner: Hardware Engineer, except where noted.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-HIF-01 | Document, IF-25, `FEAT_L2PT` | TR-06/TR-12 | Same reservation as TF-MAC-01 (OI-HIF-01, OI-HIF-02). HIF requires the packet path on every `FEAT_PCIE` build and gates SPI with `FEAT_PKT_SPI`. | Activate in ARCH/IFC v0.10. VER already gates SPI cases with `FEAT_PKT_SPI` (EN-VER-099). |
| TF-HIF-02 | OI-HIF-05 | TR-03 | Packet doorbell offsets (proposed 0x1200-0x13FF), queue registers and admin opcodes are not yet in REG. | Host Software Interface Engineer allocates them. HDRV tests that need those offsets stay `blocked-spec` until then. |
| TF-HIF-03 | OI-HIF-10 | TR-12 | [RESOLVED from VER] Netdev driver model, IF-25 BFM and mixed socket/packet performance are in Section 5.11 (EN-VER-084..088, EN-HIF-300..304). | No further VER action. Hardware may close OI-HIF-10. |
| TF-HIF-04 | OI-HIF-08 | TR-03 | `N_HQ` on SPI/QSPI is capped at 2 I/O pairs pending the host-driver team. | Host Software Interface Engineer confirms. Tests use a cap of 2 as a VER assumption until then. |

**MEM (13-platform.md v0.3)** — first-pass Section 16.1 review (92 requirements, IDs through 435, charter form, every MUST has a *Verify:*). Owner: Hardware Engineer.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-MEM-04 | EN-MEM-021 | TR-06 | The rule names "IF-03 rx" as a credited line-rate channel; IF-03 is retired (IF-30 `pkt_net` rx is the successor). The package text in §17.2 is a proposal that ARCH does not record (TF-ARCH-10). | Replace IF-03 with IF-29/IF-30. Keep §17.2 and ask ARCH to adopt the SPI-only option. |
| TF-MEM-01 | `PLT_BUILD_CFG` bit 3, feature list | TR-07 | The build-config feature bitmap still includes `FEAT_TLS12` (bit 3). Scott dropped TLS 1.2 (TLS v0.2, EN-TLS-002 [DELETED]). | Remove or reserve the bit; do not report TLS 1.2 as present. Same class of issue as TF-ARCH-07 / TF-DS-04. |
| TF-MEM-02 | Header / tag list | TR-06 | The file is aligned with VER v0.5 and cites SEC/REG as "draft"; landed siblings are newer. | Rebase the header on the next MEM revision. |
| TF-MEM-03 | OI-MEM-14 | TR-12 | The `acct_snap` invariant needs `*_BUF_HELD` in NET, XPT, TLS, CRY and SCE. Hardware's own PBM/MAC/HIF side is accepted (OI-VER-10 narrowed). | The other owners add `*_BUF_HELD`. Not a MEM defect. |

**PKT (44-packet-driver.md v0.1)** — first-pass Section 16.1 review (31 requirements, `EN-PKT-001`..`031`, no gaps, charter list form). None of the IDs has a *Verify:* line (TF-PKT-01). Owner: Host Software Interface Engineer. Dependents as grouped below.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-PKT-01 | EN-PKT-001..031 | TR-02 | None of the 31 requirements has a *Verify:* line. Section 13 is a useful area-level test-idea table (coexistence, ring protocol, interrupts, reset, filters, offloads) but does not map each ID to a method or test. | Add a *Verify:* on every MUST/SHOULD, or extend Section 13 to a per-ID map. VER already covers the areas in Section 5.11 and EN-VER-081..091. |
| TF-PKT-02 | Header, OI-PKT-01, IF-25 | TR-06 | [RESOLVED] ARCH/IFC v0.11 activate `FEAT_L2PT` / IF-25 and size PKT_RX/PKT_TX (the pair SEC called `L2_HOST` before its v0.3.3 rename) in ARCH Section 7.6. PKT's header still cites ARCH/IFC v0.9; that rebase is editorial on the PKT owner. OI-VER-30 is closed. | Resolved from VER's side in v0.8. |
| TF-PKT-03 | Scope table, Section 5.2, OI-PKT-02 | TR-06 | PKT states that HIF 12 "does not exist yet" and leaves descriptor, completion, SPI-window and DMA layouts as OI-PKT-02. HIF (12) v0.3 has landed with 16 B TX/RX descriptors, write-back completions with a phase bit, STATUS codes including `PERMISSION`, and EN-HIF-300..305. | Rebase Section 5.2 and the scope table on HIF v0.3; close or narrow OI-PKT-02 to any residual (for example SPI window timing still not cited). |
| TF-PKT-04 | OI-PKT-03, OI-PKT-04, OI-PKT-07 | TR-03 / TR-06 | Completion indication (write-back with phase versus `HEAD`; SPI may prefer `HEAD` to save bus time), RSS hash function, key size, indirection and ring count, and the informative ~40 Mb/s QSPI L2 throughput estimate are still open. HIF already uses write-back with a phase bit on the completion ring. | Hardware confirms the PCIe/SPI completion rule against EN-HIF-300.., publishes RSS parameters (`FEAT_RSS`, OI-VER-31), and confirms the SPI throughput bound (EN-PKT-031). |
| TF-PKT-05 | OI-PKT-05, TX completion STATUS | TR-14 | Open whether a TX completion should report "dropped by egress filter" (an oracle of the filter state) or plain success. HIF already has `PERMISSION` for an anti-spoof drop. | Security closes OI-PKT-05; if reporting is allowed, encode it as a documented STATUS (possibly `PERMISSION`) and test it in EN-VER-090. |
| TF-PKT-06 | OI-PKT-06, EN-VER-085 | TR-12 | [RESOLVED] Project Lead: no reference Linux netdev driver is a v1 deliverable (spec-only project). EN-VER-085 is kept as a conformance suite that any driver written from PKT (44) must pass against DEMU; whoever implements a driver later runs it. | Closed in VER v0.10.1. |
| TF-PKT-07 | EN-PKT-010 vs EN-VER-081 | TR-03 | EN-PKT-010 / EN-REG-140 make a backwards or oversize doorbell a ring-stop (a PD bug), not a legal posting. EN-VER-081 previously allowed "out-of-order doorbell posting if the contract allows it." | Tests treat illegal doorbells as a fault case that MUST stop the ring. EN-VER-081 is updated in this revision. |


### 16.3 Modules not yet reviewed

API (41) and MGT (42) were reviewed in v0.6 (TF-API-01..08, TF-MGT-01..08; TF-API-05 closed in
v0.8; TF-API-07 and TF-MGT-05 closed in v0.9; TF-API-08 closed in v0.10; TF-PKT-06 closed in v0.10.1; TF-MGT-03 narrowed to
encoding confirmation, OI-L3-28 / OI-TCP-24). MAC (11), HIF (12) and MEM (13) were reviewed in
v0.7 (TF-MAC-01..04, TF-HIF-01..04, TF-MEM-01..03; TF-MAC-02 closed in v0.8). PHY v0.4 is still
written against ARCH/IFC v0.9 (TF-PHY-07; OI-PHY-01 still OPEN on the PHY side).
`44-packet-driver.md` (PKT v0.1, 31 IDs) is harvested in Appendix A and reviewed in v0.8
(TF-PKT-01..07). LAI IDs and the v0.12 attach (IF-01/IF-02 v0.2, EN-ARCH-044/045, EN-IFC-038) are
traced in Sections 5.12–5.13 (OI-VER-30 and OI-VER-32 remain closed). REG, SCE, DS, TLS v0.3.3 and
SEC v0.3.3 are reviewed in Section 16.2 (OI-VER-33 closed; OI-VER-05 closed). L3/TCP v0.7.1 are
retraced (OI-VER-28 closed; TFO uncoupled from 0-RTT, EN-VER-126; unmatched unicast DROP
EN-L3-660, TF-L3-08 and OI-L3-27 resolved).


## 17. Open issues

Each open issue names the module or person whose decision is needed. "Proposal" items are VER's
design-for-test asks (Section 9) and spec-format asks. They become binding only when the owner adopts
them. Resolved issues stay in this table so their IDs are never reused.

| ID | Issue | VER assumption / resolution | Needs (owner) |
|----|-------|------------------------------|---------------|
| OI-VER-01 | The conformance matrix must be populated as modules land. At this revision: ARCH, IFC, PHY, MAC, HIF, MEM, L3, TCP, TLS, SEC, REG, SCE, API, MGT, PKT, and DS are traced in Appendix A. MAC, HIF, MEM and PKT are harvested and reviewed in Section 16.2 (TF-MAC-01..05, TF-HIF-01..04, TF-MEM-01..04, TF-PKT-01..07; ARCH TF-ARCH-08..10 added in 0.11 and closed in 0.12; TF-IFC-06/07, TF-REG-07 and TF-SEC-11 added in 0.12). The matrix now carries a Gate column parsed from the `[FEAT_X]` slot (EN-VER-133). REG, MGT and PKT changed on disk after the last full VER review; they are traced at every re-trace, and their changes are not yet reviewed for testability. LAI IDs are IF-29 and `EN-ARCH-027`..`029`, `037` (OI-VER-32 closed). Every MUST in every module must map to >= 1 verification item (EN-VER-050). | Re-trace on every spec change (EN-VER-051). | All module owners (land files); VER (trace) |
| OI-VER-02 | Terminology alignment with ARCH/IFC. This draft adopts the ARCH block names and IFC IF-IDs (OI-ARCH-14 closed from VER's side). Remaining provisional names are in sibling files (L3, TCP, TLS, SEC, and some PHY comments). | IFC Section 4.3 mapping is authoritative for traceability. | L3, TCP, TLS, SEC, PHY owners (rename); Systems Architect |
| OI-VER-03 | [RESOLVED] IFC v0.7 makes EN-IFC-023 a MUST: owners MUST define or approve assertion properties for each interface. EN-VER-017 stands. | Resolved (TF-IFC-02 closed). VER still authors the sets; owners approve them. | — |
| OI-VER-04 | [RESOLVED] DFT-01 loopbacks (Class MGT). All four paths have IDs: EN-PHY-220..222, EN-MAC-220/221, EN-HIF-260/261, EN-L3-564, EN-TCP-564. | Resolved. Tests are no longer `blocked-dft` for lack of a hook. | — |
| OI-VER-05 | [RESOLVED] DFT-02/08 and the device-wide drop-reason enum are **accepted**: HW counters as before; the enum is IFC Section 3.12 `DropCode` (EN-IFC-036, EN-ARCH-018, OI-IFC-26). TLS drop codes 0x1201, 0x1202 and 0x1203 are defined in EN-TLS-226; EN-VER-115 maps them, and 0x1203 MUST read 0 in v1. TF-MAC-03 and both residuals (enum, TLS counters) are closed. | Resolved in VER v0.9. Oracle O4 uses `DropCode`. | — |
| OI-VER-06 | [NARROWED] The TEST_INJECT class N / class S split is **accepted** (EN-REG-126, MGT Table 7.6, SEC v0.2.1). Class N hooks landed: EN-PHY-182, EN-MAC-222, EN-HIF-262/263, EN-MEM-424/425. Class S: EN-MEM-435 (`TM`); CRY/KEY ids 0x0080-0x0083 remain with SEC. TF-REG-03 is closed. The TEST_INJECT-split part of OI-SEC-18 is accepted from VER; residuals of OI-SEC-18 are `SEC_TM_ENTER`/`SEC_TM_EXIT` opcodes and the IF-22 lifecycle enum (not VER). DFT-11 boundary-scan is answered by EN-MEM-429..433 and EN-PHY-300/301. | Class N is testable on SECURED parts; class S is refused with `PERMISSION` when the latch is off. Remaining: CRY/KEY hook IDs in a SEC/REG requirement (the fault ids exist in MGT 7.6). | Security Engineer (CRY/KEY hooks); Host SW Interface Engineer (`SEC_TM_ENTER`/`EXIT`, OI-SEC-18 residual) |
| OI-VER-07 | DFT-04 trace. EN-ARCH-021 / EN-IFC-026 already make secret-free IF-20 a Class-MGT diagnostic in every lifecycle (DFT-04n). Still needed: a timestamp source shared with IF-19, per-block source masks, and (as a test-mode-gated ask, DFT-04s) a lossless backpressure option usable as a silicon oracle, never carrying keys or plaintext. | Lossy Class-MGT trace is triage only, never an oracle. | Hardware Engineer (buffer/pins); Host SW Interface Engineer (MGT); Security Engineer (lossless option, if any) |
| OI-VER-08 | [RESOLVED, Project Lead 2026-12-04, architect and Security Engineer concurring] Test mode is nested: ARCH test mode (EN-ARCH-020, EN-IFC-029, OI-ARCH-21) may be entered only while in lifecycle `TEST` via the SEC procedure; leaving `TEST` forces test mode off; test mode is unavailable in every later lifecycle state; IF-12/IF-17 `tm_*` require test mode to be active; non-security diagnostics (loopbacks, counters, secret-free snapshots) are not test mode and MUST work in every lifecycle state via MGT. | Resolved. VER Section 9.1 and EN-VER-040..042, EN-VER-068..073, EN-VER-109, CG-TM-01 implement the ruling. SEC v0.2 published the procedure (EN-SEC-140..149); TF-SEC-07 is closed. | — |
| OI-VER-09 | [NARROWED] DFT-06 time scaling is **accepted** in PLT (EN-MEM-135, EN-MEM-136). EN-TCP-426 and TF-TCP-09 are closed: XPT uses IF-17 `tm_*` ops in ARCH test mode. Still needed: confirmation that NET, TLS, SCE and MGT timers are armed only through IF-17. | TCP confirmed. Long-timer tests still run with harness time for the unconfirmed blocks. | Protocol Stack Engineer (NET timers); Security Engineer (TLS timers); Host SW / MGT (SCE, MGT timers) |
| OI-VER-10 | [NARROWED] DFT-07. Hardware accounting snapshots are **accepted**: EN-MEM-077, EN-MEM-078, EN-MEM-028, EN-MAC-184, EN-HIF-246. NET/XPT remain accepted. Still needed: `*_BUF_HELD` in NET/XPT/TLS/CRY/SCE (OI-MEM-14), TLS session state with no secrets, SCE socket table (TF-SCE-05), and REG/MGT opcodes. | HW portion closed. Remaining silicon leak checks are `blocked-dft` only for the unset owners. | Protocol Stack / Security / Host SW (OI-MEM-14, TLS, SCE, MGT) |
| OI-VER-11 | [RESOLVED] Project Lead adopted PM-01..PM-13 in Section 10.3, including the former proposals and the PM-11 host-CPU targets, as **v1 spec targets (revisable)**. EN-ARCH-004 and TLS Section 16 remain binding network-path sources. PERF verdicts are against those targets, not "measured vs proposed". | Resolved. Section 10.3 retitled and marked revisable. | — |
| OI-VER-12 | [RESOLVED, Project Lead 2026-12-04] SCE belongs to the Host Software Interface Engineer in `spec/43-socket-engine.md` (module ID SCE). Firmware runtime and the control CPU belong to the Hardware Engineer in `spec/13-platform.md` (MEM). | Resolved. TB-SCE, the EN-SCE-* matrix placeholder, and firmware structural coverage (Section 11.5, OI-VER-24 closed) follow this assignment. | — |
| OI-VER-13 | IFC `Status` / TLS error code to host errno mapping (OI-IFC-03, OI-TLS-02). Needed for HDRV oracle O8. | HDRV checks the status class only until the mapping exists. | Host Software Interface Engineer (API) |
| OI-VER-14 | [RESOLVED] EN-MEM-193 publishes binding device-level recovery bounds: POR to READY <= 350 ms; warm reset to READY <= 400 ms; function reset (R2) to queues re-enabled <= 100 ms; link reset to link-up *attempt* <= 10 ms (the link itself then follows PHY 10 timing). These supersede the VER defaults of 1 s / 5 s for those events. | Resolved. Section 13.9 and oracle O5 use EN-MEM-193. Link-up completion time remains a PHY auto-negotiation figure, not the 10 ms attempt bound. | — (PHY AN timing is in PHY 10) |
| OI-VER-15 | [RESOLVED] Threat IDs T1..T41 are stable in SEC (T40/T41 added in v0.3.2/v0.3.3). VER maps them in SV-01..SV-41 (EN-VER-111). | Resolved. SV-23 extended; SV-28..SV-41 added. | — |
| OI-VER-16 | Host software coding/static-analysis rule set (e.g. MISRA-C subset for the MCU library). | Generic static analysis + sanitizers. | Host Software Interface Engineer (API) |
| OI-VER-17 | [RESOLVED] Project Lead adopted the PM-11 / footprint proposals and Host Software's API (41) §9.6 budgets as **v1 spec targets (revisable)**. HDRV footprint tests are no longer `blocked-spec`. TF-API-05 is closed. | Resolved. | — |
| OI-VER-18 | [RESOLVED, Project Lead 2026-12-04] PROJECT.md Document conventions now mandate one requirement markup format and apply to every module file. | Resolved. VER 0.2 is converted to that format (Section 1). The tracer (EN-VER-051) parses the charter format and remains tolerant of unconverted sibling files, which it flags in Appendix A. | Sibling owners to convert their files |
| OI-VER-19 | [RESOLVED, Project Lead 2026-12-04] Infrastructure defaults, **proposed default (VER), adopted per Project Lead**, are in Section 13.6.1: GitHub Issues as the defect tracker (severity model of Section 13.8); a merge-gated CI pipeline running the smoke/nightly/weekly/release tiers of Section 13.5; a shared simulation/emulation farm (TOPO-8) sized to finish nightly within 10 hours; one hardware-emulation platform class P-EMU as already defined. | Resolved. Tool substitutions that still meet EN-VER-005, EN-VER-058, and EN-VER-059 are conformant. | — |
| OI-VER-20 | [NARROWED] Machine-readable register map (EN-VER-012). REG tables 4.2 and 4.3 are accepted as the machine-readable source of truth (TF-REG-04). A separate YAML export (OI-REG-10) is optional and is not required by VER. | Markdown tables are sufficient. | Host Software Interface Engineer (REG), only if the table format changes |
| OI-VER-21 | [RESOLVED] Sacrificial-part counts and OTP emulation are settled in EN-SEC-123 and EN-MEM-434 (used by EN-VER-110). Lab equipment and licenses are a program decision, not spec content (Section 17.1, PD-01). | Closed for spec purposes. | — |
| OI-VER-22 | [RESOLVED] TVLA and dudect thresholds are settled in EN-SEC-124 and adopted in Section 15.3 / EN-VER-110 (|t| < 4.5 at 1e6 RTL traces and 1e7 firmware measurements). Funding for the SHOULD first-silicon SCA/FI lab evaluation is a program decision, not spec content (Section 17.1, PD-02). | Closed for spec purposes. | — |
| OI-VER-23 | [RESOLVED / SUPERSEDED] Feature-tag names and DFT-12. ARCH Section 2 is the canonical `FEAT_*` list (`FEAT_10G`, `FEAT_PCIE`, `FEAT_QSPI`, `FEAT_TLS12`, `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_L2PT`, `FEAT_ZCOPY`). REG CAP0/CAP2 and IDENTIFY page 1 report feature bits and `N_SOCKETS` / `N_TLS_SESSIONS` (EN-REG-091), which satisfies DFT-12 for test selection (EN-VER-060). | Resolved. TF-PHY-01 and TF-TLS-02 closed. | — |
| OI-VER-24 | [RESOLVED, Project Lead 2026-12-04] Firmware structural coverage. **Proposed default (VER), adopted per Project Lead:** the numeric targets in Section 11.5 stand, tool-neutrally. Instrumentation is whatever the control-CPU toolchain published in MEM (13-platform.md, firmware runtime) provides: statement and branch coverage, and MC/DC on the security-critical functions listed in Section 11.5. The firmware language is the one MEM chooses. | Resolved. | Hardware Engineer publishes the toolchain in MEM (13) |
| OI-VER-25 | [RESOLVED, Project Lead 2026-12-04] Production test and board hooks. **Proposed default (VER), adopted per Project Lead:** Hardware Engineer owns production test (scan, ATPG, memory BIST, PHY analog test, OTP-programming hardware) and board-level hooks (DFT-10, DFT-11), specified in MEM (13) and PHY (10). Security Engineer owns the OTP programming procedure and lifecycle gating. VER consumes the results as PSI inputs (Section 14.4). | Resolved. | — |
| OI-VER-26 | [RESOLVED, Project Lead 2026-12-04] PROJECT.md Document conventions: requirement IDs are never reused or renumbered; a deleted requirement stays as `- **EN-X-NNN** [DELETED] <reason>`. EN-VER-052 restates this as a verification obligation. | Resolved. | — |
| OI-VER-27 | [RESOLVED] IF-11 is observable pre-silicon and on TEST-lifecycle samples with test mode active (EN-SEC-143), and never on silicon in SECURED (EN-IFC-025). | Resolved. Section 5.2.3 BFM row updated. | — |
| OI-VER-28 | [RESOLVED] TCP (21) is now complete through Section 17 (loss detection, congestion control, connection management, timers, UDP, resource limits, security, counters). Appendix A of this revision retraces all defined EN-TCP-* IDs. | Resolved. Retraced again at v0.4. | — |
| OI-VER-29 | [RESOLVED] Capacity ranges. ARCH v0.9 publishes `N_SOCKETS` 4-1024 (default 8), `N_TLS_SESSIONS` 0-`N_SOCKETS` (default 4), `PKT_MEM_SIZE` 1-64 MiB (default 2 MiB), and derived `TMR_CAP` (100 at the default at v0.9; 102 from ARCH v0.10, EN-ARCH-023; corrected in VER v0.11 per CR-44). EN-ARCH-004 occupancies are applied parametrically (Section 10.3). | Resolved. Section 10.6 sweep uses the published min/default/max. TF-DS-01 closed. | — |
| OI-VER-30 | [RESOLVED] ARCH/IFC v0.10/v0.11 activate the v1 L2 packet path: `FEAT_L2PT` is on with `FEAT_PCIE` (bit 7; OI-ARCH-09 overturned), IF-25 `l2pt` is PSW <-> HIF (OI-IFC-07, OI-IFC-25), IF-30 `pkt_net` and IF-31 `steer` are defined, `FEAT_PKT_SPI` / `FEAT_TSO` / `FEAT_RSS` / `FEAT_LRO` are in the tag table, and PKT_RX/PKT_TX (SEC's former `L2_HOST` pair) are sized in ARCH Section 7.6. PKT (44), MAC §12, HIF §11, SEC §13.2, REG §4.6 and L3 §17 have landed; tests cite those IDs plus `EN-ARCH-030`..`036`. Residual pool-naming wording is OI-ARCH-31, not this issue. | Resolved in VER v0.8 against ARCH/IFC v0.11. Use IF-25, not `IF-PKT`. | — |
| OI-VER-31 | [NARROWED] Tags have landed in ARCH v0.11: `FEAT_TSO` on (bit 16), `FEAT_RSS` on (bit 17), `FEAT_LRO` off and disabled at run time when built (bit 18), `FEAT_PKT_SPI` off (bit 15) (EN-ARCH-031, OI-ARCH-35). Tests stay feature-gated (EN-VER-083). TSO behavior is EN-PKT-022. Remaining: RSS hash, key, indirection and ring count (OI-PKT-04), and LRO behavior when the tag is built. | `n/a-tag` when the feature is off; `blocked-spec` only on still-unspecified enabled-tag behavior (RSS, LRO). | Hardware Engineer (RSS, LRO) |
| OI-VER-32 | [RESOLVED] LAI IDs have landed in ARCH/IFC v0.11: IF-29 `lai` (EN-ARCH-027, EN-ARCH-028, EN-ARCH-029, EN-ARCH-037, EN-IFC-032); `N_LINKS` default 1, range 1-4, `link_id` on all link-facing IFs; `FEAT_WIFI` reserved (bit 19); IF-32 reserved. Section 5.12, CS-LAI, CG-LAI-01 and EN-VER-097 are re-keyed to IF-29. EN-VER-098 runs a 2-link build and the sweep 1..4. A Wi-Fi module remains a hook, not a v1 test obligation. | Resolved in VER v0.8. CS-LAI is no longer `blocked-spec` for lack of an IDL. | — |
| OI-VER-33 | [RESOLVED] SEC §17.1 declares the FIPS 140-3-ready algorithm list and the module boundary: the whole chip, including TLS and the boot ROM (EN-SEC-199). X25519MLKEM768 is an approved KEM-Hybrid (SP 800-227 §4.6.2, IG KEM Scenario 2). Standalone X25519 and ChaCha20-Poly1305 are non-approved and excluded in approved mode. Vectors are EN-SEC-120 (ACVP + Wycheproof, including the hybrid combiner); CASTs are EN-SEC-192 (including ML-KEM and ML-DSA). Target: provisional Level 2 overall, CSP entry Level 3-ready. Section 15.6 and EN-VER-107/121/125 are aligned. | Resolved in VER v0.9. The plan is readiness, not certification. | — |
| OI-VER-34 | [RESOLVED] `FEAT_PQ_SIG` strength. SEC EN-SEC-168 / 061 / 203 (MUST) and the PDL make hybrid ML-DSA-65 firmware verification mandatory and the tag always on; ARCH v0.12.2 §2 and EN-ARCH-024 still say SHOULD (TF-ARCH-09, DS OI-DS-18). ARCH v0.13.1 has landed: EN-ARCH-024 is MUST (PDL-14), LMS is not in v1, the tag is always on. | EN-VER-129 is rebased onto EN-ARCH-024 and EN-VER-134 adds per-stage coverage. Resolved in VER v0.12. | — |
| OI-VER-35 | [RESOLVED] SPI-only package option. ARCH does not record it (CR-23; MEM 13 §17.2 is a proposal), and `FEAT_PCIE` is defined as logic present. What `CAP_FEAT` reads in that package was undefined. ARCH v0.13.1 EN-ARCH-048 (§3.3, [MAY]) now records it: tags describe the shipped part, `FEAT_PCIE` reads 0, `FEAT_L2PT` follows `FEAT_PKT_SPI`. | EN-VER-130 / 131 carry the package axis and the readbacks, no longer `blocked-spec`. Resolved in VER v0.12. | — |
| OI-VER-36 | [OPEN] Power loss mid-transfer. SEC does not specify the ordering or resumability of the wipe of EN-SEC-163 within the claim sequence (TF-SEC-11). | EN-VER-135 (d) asserts two invariants: no state with the new owner recorded and a previous-owner secret readable, and none with a secret readable after `KEK_EPOCH` advanced. The finer end state is `blocked-spec`. | Security Engineer (SEC 31) |
| OI-VER-37 | [OPEN] IFC common-type behavior left open: `tx_done` coalescing and one completion per `cookie`, `want_ts` without `want_done`, out-of-range `LinkEvt`, `LinkCfg` errors, the `ethertype_deny_default` list (TF-IFC-06, TF-IFC-07). | VER assumes one completion per `cookie`, `want_ts` with `want_done`, and `ST_INVAL` for invalid `LinkCfg` and `LinkEvt` values; the deny-list contents are not asserted. | Systems Architect (IFC 01) |

### 17.1 Program dependencies (not normative)

These are program or funding decisions, not specification gaps. They do not block traceability and
do not keep an open issue open. Hook IDs and numeric criteria stay in the specifications cited.

| ID | Dependency | Note |
|----|------------|------|
| PD-01 | Silicon-lab equipment and licenses | Program decision (Scott / Project Lead). OTP-emulation and sacrificial-part criteria remain EN-SEC-123, EN-MEM-434 and EN-VER-110. OI-VER-21 is closed for spec purposes. |
| PD-02 | Funding for the SHOULD first-silicon SCA/FI lab evaluation | Program decision (Scott / Project Lead). TVLA and dudect thresholds remain EN-SEC-124 and EN-VER-110. OI-VER-22 is closed for spec purposes. |

## Appendix A. Conformance matrix: traced rows for landed modules

Generated by the VER tracer (EN-VER-051) from the sibling files as they stood at the end of this draft.
Columns are a rendered subset of Section 12.2. `spec_rev` is the working-tree state of 2026-12-04
(America/Los_Angeles; not committed by VER). `platforms` defaults per level (Section 4.4), and
`evidence` is empty until tests run. Summaries are paraphrases truncated for width; the owning file
is authoritative. Test IDs follow Section 13.1: the primary test number mirrors the requirement
number. Status `planned` means the verification item is identified; see Section 12.3.
L3/TCP method, level and VT IDs follow the owner *Verify:* lines in L3/TCP v0.7.1
(disposition in eithernet-work/v06/verify_disposition.md; special cases in l3_tcp_verify_map.py).
ARCH/IFC at this revision are v0.13.1. This VER revision is 0.12 (rebased on ARCH/IFC v0.13.1): EN-VER-134..140 added (per-stage hybrid signatures,
ownership-transfer wipe, whole-chip FIPS boundary, CAP_FEAT readback with tags 26-28, IFC common types, want_ts, steer DROP);
EN-ARCH-046..048 traced. v0.11 notes: CR-44 (TMR_CAP 102), CR-45 (PKT_RX/PKT_TX, IF-29/IF-30),
CR-46 (SV-01) applied; EN-VER-129..133 and SV-42 added (PQ_SIG, SPI-only package axis, tag gating, tracer Gate column).
The Gate column is parsed from the [FEAT_X] slot after the level (EN-VER-133). IF-03 text quoted from MAC and MEM is
annotated with its IF-29/IF-30 successor (TF-MAC-05, TF-MEM-04). The v0.10 notes follow: L3/TCP v0.7.1 retraced;
unmatched unicast always DROPs (EN-L3-660, EN-VER-086; TF-L3-08 / OI-L3-27 resolved);
IPV6_V6ONLY default 1 (EN-TCP-591, EN-VER-127; TF-API-08 closed); snapshot layouts
traced (EN-L3-651, EN-TCP-592, EN-VER-128; TF-MGT-03 narrowed to encoding, OI-L3-28/
OI-TCP-24); NET 0x1001-0x1019 and XPT 0x1101-0x1114 mapped in EN-VER-115; EN-L3-644/646
linked to SHARED-mode tests (EN-VER-120). Prior 0.9 attach/FIPS rows are unchanged.
[DELETED] requirements are retired, not untraced. Files that are not yet in the PROJECT.md charter
list form are flagged below; their IDs are still harvested from the parenthesized form.

### A.0 Markup conformance and harvest notes

| Module | File | Markup | Defined | Deleted | Unused ID gaps | Cited but undefined | Gated (tagged) | Tag flags |
|--------|------|--------|---------|---------|----------------|---------------------|----------------|-----------|
| ARCH | 00-architecture.md | charter `[MUST]` | 48 | 0 | — | — | 2 | 13 untagged item(s) name a FEAT_ tag |
| IFC | 01-interfaces.md | charter `[MUST]` | 38 | 0 | — | — | 1 | 2 untagged item(s) name a FEAT_ tag |
| PHY | 10-phy.md | charter `[MUST]` | 69 | 0 | — | — | 0 | 7 untagged item(s) name a FEAT_ tag |
| MAC | 11-mac.md | charter `[MUST]` | 69 | 0 | — | — | 0 | 7 untagged item(s) name a FEAT_ tag |
| HIF | 12-host-interface.md | charter `[MUST]` | 58 | 0 | — | — | 0 | 5 untagged item(s) name a FEAT_ tag |
| MEM | 13-platform.md | charter `[MUST]` | 92 | 0 | — | — | 0 | 1 untagged item(s) name a FEAT_ tag |
| L3 | 20-network-layer.md | charter `[MUST]` | 283 | 0 | — | — | 37 | not in ARCH §2: FEAT_MDNS; 17 untagged item(s) name a FEAT_ tag |
| TCP | 21-transport.md | charter `[MUST]` | 204 | 1 | — | — | 6 | 5 untagged item(s) name a FEAT_ tag |
| TLS | 30-tls.md | charter `[MUST]` | 137 | 10 | — | — | 1 | — |
| SEC | 31-security.md | charter `[MUST]` | 187 | 1 | — | — | 8 | 9 untagged item(s) name a FEAT_ tag |
| REG | 40-register-map.md | charter `[MUST]` | 162 | 4 | 129 | — | 26 | 2 untagged item(s) name a FEAT_ tag |
| SCE | 43-socket-engine.md | charter `[MUST]` | 54 | 1 | — | — | 0 | 2 untagged item(s) name a FEAT_ tag |
| API | 41-socket-api.md | charter `[MUST]` | 55 | 0 | — | — | 2 | 2 untagged item(s) name a FEAT_ tag |
| MGT | 42-management.md | charter `[MUST]` | 45 | 1 | — | — | 2 | — |
| PKT | 44-packet-driver.md | charter `[MUST]` | 72 | 0 | — | — | 6 | 3 untagged item(s) name a FEAT_ tag |
| DS | 60-datasheet.md | charter `[MUST]` | 9 | 0 | — | — | 0 | 1 untagged item(s) name a FEAT_ tag |

### A.1 Summary

| Module | Rows traced | MUST-class | Gated (tagged) | blocked-spec | blocked-dft | untraced defined IDs |
|---|---|---|---|---|---|---|
| ARCH | 48 | 47 | 2 | 0 | 1 | 0 |
| IFC | 38 | 38 | 1 | 0 | 0 | 0 |
| PHY | 69 | 61 | 0 | 0 | 0 | 0 |
| MAC | 69 | 65 | 0 | 0 | 0 | 0 |
| HIF | 58 | 57 | 0 | 0 | 0 | 0 |
| MEM | 92 | 91 | 0 | 0 | 0 | 0 |
| L3 | 283 | 260 | 37 | 0 | 0 | 0 |
| TCP | 204 | 186 | 6 | 0 | 0 | 0 |
| TLS | 137 | 124 | 1 | 1 | 0 | 0 |
| SEC | 187 | 174 | 8 | 3 | 1 | 0 |
| REG | 162 | 162 | 26 | 0 | 0 | 0 |
| SCE | 54 | 54 | 0 | 0 | 0 | 0 |
| API | 55 | 53 | 2 | 0 | 0 | 0 |
| MGT | 45 | 45 | 2 | 0 | 0 | 0 |
| PKT | 72 | 68 | 6 | 0 | 0 | 0 |
| DS | 9 | 8 | 0 | 0 | 0 | 0 |
| VER (selected rows: test-mode, capacity, packet path, LAI, attach, TLS/SEC v0.3.3, PQ_SIG, package, tag gating; Sections 5.11-5.13, 9.4, 10.6, 10.7, 15) | 77 | 76 | 1 | 0 | 0 | 0 |

Placeholder rows for modules that have not landed (OI-VER-01). Each is traced when the file appears.

| Module | Expected file | Status |
|--------|---------------|--------|
| LAI | (not landed; OI-VER-32) | not landed; placeholder only |

### A.2 ARCH (00-architecture.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-ARCH-039 | system | MUST | - | Open source (PDL-8, PDL-16): every specification, RTL, firmware, ROM source, host driver and library, tool... | T | DEV | VT-DEV-ARCH-0039 | planned |
| EN-ARCH-040 | system | MUST | - | Firmware images MUST be signed and MUST NOT be encrypted (PDL-6): every executable image is readable in... | T | DEV | VT-DEV-ARCH-0040 | planned |
| EN-ARCH-041 | system | MUST | - | The boot root of trust MUST be owner-controlled (PDL-6): the key that authorizes main firmware belongs to... | T | DEV | VT-DEV-ARCH-0041 | planned |
| EN-ARCH-042 | system | MUST | - | Compliance target (PDL-7): the design MUST meet the EU Cyber Resilience Act essential requirements and use... | T | DEV | VT-DEV-ARCH-0042 | planned |
| EN-ARCH-043 | system | MUST | - | TLS 1.3 only (PDL-5): the device MUST NOT negotiate TLS 1.2 or earlier, in either role. FEAT_TLS12 is... | T | DEV | VT-DEV-ARCH-0043 | planned (TLS 1.3 only; EN-VER-114 bit 3 = 0) |
| EN-ARCH-046 | system | MUST | - | Field ownership transfer is allowed and MUST always wipe all device secrets. There is no KEEP_DATA option.... | T | SEC, DEV, FI, PSI | VT-SEC-ARCH-0046, VT-SEC-VER-0135, VT-FI-VER-0135 | planned (EN-VER-135; power-loss end state blocked-spec, OI-VER-36) |
| EN-ARCH-047 | system | MUST | - | The future FIPS 140-3 cryptographic boundary is the whole chip (single-chip embodiment). The FIPS level... | I, T | STA, SEC, DEV | VI-ARCH-0047, VI-VER-0136, VT-SEC-VER-0136 | planned (EN-VER-136; Section 15.6, EN-SEC-199) |
| EN-ARCH-001 | system | MUST | - | Every optional feature MUST be identified by a tag from the canonical list in this section, using the... | I | STA | VI-ARCH-0001 | planned |
| EN-ARCH-024 | system | MUST | - | The mandatory algorithm baseline is: TLS 1.3 cipher suites TLS_AES_128_GCM_SHA256 and... | T | CONF, DEV, SEC, BLK | VT-CONF-ARCH-0024, VT-DEV-VER-0129, VT-DEV-VER-0134, VT-BLK-VER-0129 | planned (EN-VER-102, EN-VER-129, EN-VER-134; PQ_SIG always on, LMS not in v1) |
| EN-ARCH-025 | system | MUST | - | Maximum frame size, FCS included: without FEAT_JUMBO MAC MUST accept frames up to 1518 B untagged and 1522... | T | BLK, CONF | VT-BLK-ARCH-0025, VT-CONF-ARCH-0025 | planned (FEAT_JUMBO frame-size rule) |
| EN-ARCH-026 | system | MUST | - | The DHCPv6 client is SHOULD at product level: the default build includes it (FEAT_DHCP6 on) and a build... | T | CONF | VT-CONF-ARCH-0026 | planned (FEAT_DHCP6; VT-CONF-ARCH-0026) |
| EN-ARCH-002 | system | MUST | - | The device MUST be composed of exactly the blocks in the table below. A block MUST communicate with | I, T | STA, DEV | VT-STA-ARCH-0002, VT-DEV-ARCH-0002 | planned |
| EN-ARCH-015 | system | MUST | - | PCIe and SPI/QSPI host attach MUST be implemented on one die, selected by a boot strap (OI-ARCH-18), with | T | DEV | VT-DEV-ARCH-0015 | planned |
| EN-ARCH-048 | system | MAY | - | A package option of the same die MAY leave the PCIe pins unbonded and fix the host transport to SPI/QSPI... | T, I | DEV, HDRV, STA | VT-DEV-VER-0130, VT-HDRV-VER-0131, VT-DEV-VER-0131, VI-ARCH-0048 | planned (EN-VER-130, EN-VER-131; PKG-SPI MAY) |
| EN-ARCH-027 | system | MUST | - | Every block above the link modules (PSW, NET and the link-type-independent part of MGT) MUST exchange... | T | DEV | VT-DEV-ARCH-0027 | planned |
| EN-ARCH-028 | system | MUST | - | Link instances: N_LINKS (default 1, range 1-4) is a build parameter. Every LAI transaction, steering rule,... | T | DEV | VT-DEV-ARCH-0028 | planned |
| EN-ARCH-029 | system | MUST | - | Link-layer secrets (Wi-Fi PMK, PTK, GTK, IGTK and SAE secrets, and any later MACsec key) MUST stay inside... | T | DEV | VT-DEV-ARCH-0029 | planned |
| EN-ARCH-037 | system | MUST | - | Link-agnostic host view: REG MUST expose for each link instance a link-type code (0 Ethernet, 1 IEEE... | T | DEV | VT-DEV-ARCH-0037 | planned |
| EN-ARCH-044 | system | MUST | - | In v1 the Ethernet PHY MUST be an external chip (PDL-10). The device MUST NOT integrate a BASE-T... | T | DEV | VT-DEV-ARCH-0044 | planned (external PHY attach; EN-VER-116/117) |
| EN-ARCH-045 | system | MUST | - | The device MUST NOT implement IEEE 1588 or 802.1AS in v1. FEAT_PTP MUST NOT be built in v1. The device... | T | DEV | VT-DEV-ARCH-0045 | planned (timestamp hooks; EN-VER-118; FEAT_PTP reserved) |
| EN-ARCH-003 | system | MUST | - | Every block MUST behave identically at its IFC interfaces regardless of whether it is realized in RTL, | T | BLK, DEV | VT-BLK-ARCH-0003, VT-DEV-ARCH-0003 | planned |
| EN-ARCH-004 | system | MUST | - | The fast path MUST sustain full-duplex line rate (1 Gb/s baseline; 10 Gb/s when FEAT_10G is on) | T | PERF | VT-PERF-ARCH-0004 | planned (parametric occupancies, Section 10.3, VT-PERF-ARCH-0004) |
| EN-ARCH-005 | system | MUST | - | Packets that the fast path does not handle (exceptions: unknown protocol, IP options requiring | T | DEV, CONF | VT-DEV-ARCH-0005, VT-CONF-ARCH-0005 | planned |
| EN-ARCH-006 | system | MUST | - | Payload data MUST NOT be copied between PBM buffers on the data path except where a transformation | I, T | STA, DEV | VT-STA-ARCH-0006, VT-DEV-ARCH-0006 | planned |
| EN-ARCH-030 | system | MUST | - | Packet-path presence (PDL-3): the L2 packet path MUST be present and usable whenever PCIe is the active... | T | DEV | VT-DEV-ARCH-0030 | planned |
| EN-ARCH-031 | system | MUST | FEAT_L2PT | Packet-path features: on PCIe, at least 2 TX and 2 RX queues (N_PKT_TXQ, N_PKT_RXQ, default 4 each; 1 each... | T | DEV | VT-DEV-ARCH-0031 | planned |
| EN-ARCH-032 | system | MUST | - | Steering: PSW MUST classify every received frame per link instance according to the steering mode and the... | T | DEV | VT-DEV-ARCH-0032 | planned |
| EN-ARCH-033 | system | MUST | FEAT_SHARED_MAC | Address and port ownership: when FEAT_SHARED_MAC is on and SHARED mode is enabled, NET and XPT MUST... | T | DEV | VT-DEV-ARCH-0033 | planned |
| EN-ARCH-034 | system | MUST | - | TX arbitration per link (PSW): device-stack control frames (ACK, RST, ARP/ND, ICMP, TLS alerts) have... | T | DEV | VT-DEV-ARCH-0034 | planned |
| EN-ARCH-035 | system | MUST | - | Egress filter (anti-spoof, PSW): every host TX frame MUST pass the SEC EN-SEC-214 to EN-SEC-216 checks,... | T | DEV | VT-DEV-ARCH-0035 | planned |
| EN-ARCH-036 | system | MUST | - | Packet-path isolation: the host-path functions of PSW and HIF MUST NOT be connected to IF-08, IF-09,... | T | DEV | VT-DEV-ARCH-0036 | planned |
| EN-ARCH-007 | system | MUST | - | Blocks other than BOOT, PLT and the CRY/KEY services it uses MUST NOT leave reset before BOOT has... | T | DEV, SEC | VT-DEV-ARCH-0007, VT-SEC-ARCH-0007 | planned |
| EN-ARCH-008 | system | MUST | - | Every detected hardware or firmware error MUST be either returned as a transaction status, delivered as a | T | DEV, FI | VT-DEV-ARCH-0008, VT-FI-ARCH-0008 | planned |
| EN-ARCH-009 | system | MUST | - | PBM MUST guarantee a reserved CTRL pool such that exhaustion of RX_INGRESS, TX or SOCK pools cannot prevent | T | BLK, FI | VT-BLK-ARCH-0009, VT-FI-ARCH-0009 | planned |
| EN-ARCH-010 | system | MUST | - | Backpressure MUST propagate end to end without unbounded internal queuing: a slow host reader MUST result in a | T | DEV, PERF | VT-DEV-ARCH-0010, VT-PERF-ARCH-0010 | planned |
| EN-ARCH-018 | system | MUST | - | Every drop MUST be counted in a per-drop-point counter with a drop-reason code (the device-wide DropCode,... | T | DEV, HDRV | VT-DEV-ARCH-0018, VT-HDRV-ARCH-0018 | planned |
| EN-ARCH-022 | system | MUST | - | N_INT_CONN MUST be a derived, per-device parameter: N_INT_CONN = 2 x L3.LIF_MAX + L3.DNS_INFLIGHT_MAX + 2.... | T | DEV | VT-DEV-ARCH-0022 | planned (derived N_INT_CONN; no TCP.INTERNAL_MAX; VT-DEV-ARCH-0022) |
| EN-ARCH-023 | system | MUST | - | The IF-17 timer capacity MUST be the derived parameter TMR_CAP above, recomputed for every build... | T | BLK, DEV | VT-BLK-ARCH-0023, VT-DEV-ARCH-0023 | planned (derived TMR_CAP=102 at 8/4, ARCH v0.12.2; VT-BLK-ARCH-0023) |
| EN-ARCH-038 | system | MUST | - | Neighbor-cache floor: L3.NBR_MAX MUST be >= max(N_SOCKETS + N_INT_CONN, 16) (16 at 8/4; 72 at 64/32), so... | T | DEV | VT-DEV-ARCH-0038 | planned |
| EN-ARCH-016 | system | MUST | - | The packet memory provisioned for a build MUST be >= the Section 7.6 formula result for that build's... | T | DEV | VT-DEV-ARCH-0016 | planned |
| EN-ARCH-017 | system | MUST | - | XPT and TLS MUST account buffer occupancy in PBM cells held (truesize), not in payload bytes: the... | T | DEV | VT-DEV-ARCH-0017 | planned |
| EN-ARCH-019 | system | MUST | - | Each socket's guaranteed minimum (S_snd, S_rcv) MUST be reserved in SOCK at socket creation and MUST NOT be | T | DEV | VT-DEV-ARCH-0019 | planned |
| EN-ARCH-011 | system | MUST | - | Every clock-domain crossing MUST occur inside a block or at an IFC interface whose binding declares the | A | STA | VA-ARCH-0011 | planned |
| EN-ARCH-012 | system | MUST | - | Every reset MUST leave all interfaces of the reset block in their defined idle state (IFC 01 Section 3.9) | T | BLK, DEV, FI | VT-BLK-ARCH-0012, VT-DEV-ARCH-0012, VT-FI-ARCH-0012 | blocked-dft (DFT-07) on P-SIL |
| EN-ARCH-013 | system | MUST | - | Secret key bytes MUST NOT be carried on any interface other than IF-11 (and the reserved link secret plane... | I, T | STA, SEC | VT-STA-ARCH-0013, VT-SEC-ARCH-0013 | planned |
| EN-ARCH-014 | system | MUST | - | Test mode MUST be enterable only while the device lifecycle state is TEST, and only through the entry and... | T | SEC, PSI | VT-SEC-ARCH-0014, VT-PSI-ARCH-0014 | planned (nested model; entry procedure TF-SEC-07) |
| EN-ARCH-020 | system | MUST | - | IF-12 and IF-17 test-mode operations (tm_seed, tm_reseed, tm_status, tm_scale, tm_warp, tm_freeze), and... | T | SEC, PSI | VT-SEC-ARCH-0020, VT-PSI-ARCH-0020 | planned (EN-VER-040, EN-VER-068..073, CG-TM-01) |
| EN-ARCH-021 | system | MUST | - | Those non-security diagnostics MUST be available in every lifecycle state through MGT and MUST NOT be... | T | DEV, HDRV, SEC, PSI | VT-DEV-ARCH-0021, VT-HDRV-ARCH-0021, VT-SEC-ARCH-0021, VT-PSI-ARCH-0021 | planned (EN-VER-072, Class-MGT diagnostics) |

### A.3 IFC (01-interfaces.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-IFC-001 | system | MUST | - | A block MUST NOT exchange information with another block except through an interface in Section 4. | I, T | STA, DEV | VT-STA-IFC-0001, VT-DEV-IFC-0001 | planned |
| EN-IFC-002 | system | MUST | - | Every interface MUST have exactly one owner block (and thus one owner role). The owner is assigned by | I | STA | VI-IFC-0002 | planned |
| EN-IFC-003 | system | MUST | - | The owner MUST specify the interface in detail in its module file (field encodings, widths, timing, | I | STA | VI-IFC-0003 | planned |
| EN-IFC-004 | system | MUST | - | A binding that crosses clock domains MUST declare the crossing (source and destination clock) in the | A | STA | VA-IFC-0004 | planned |
| EN-IFC-005 | system | MUST | - | The same transaction-level IDL MUST be used for all bindings of an interface, so that VER monitors and | I, T | STA, BLK | VT-STA-IFC-0005, VT-BLK-IFC-0005 | planned |
| EN-IFC-006 | system | MUST | - | When an IDL struct is serialized to memory (RING, FW_MSG, host-visible) it MUST be packed in field order, | I, T | STA, BLK | VT-STA-IFC-0006, VT-BLK-IFC-0006 | planned |
| EN-IFC-007 | system | MUST | - | Handles MUST carry a generation field; a block receiving a handle whose generation does not match the | T | BLK, DEV | VT-BLK-IFC-0007, VT-DEV-IFC-0007 | planned |
| EN-IFC-008 | system | MUST | - | A BufChain has exactly one owner at a time. Passing a BufChain in a stream/post/op argument transfers | T | BLK, DEV | VT-BLK-IFC-0008, VT-DEV-IFC-0008 | planned |
| EN-IFC-009 | system | MUST | - | A block that must keep data after passing it (e.g. XPT retransmit queue, MAC TX until transmitted) MUST | T | BLK, DEV | VT-BLK-IFC-0009, VT-DEV-IFC-0009 | planned |
| EN-IFC-010 | system | MUST | - | Shared (refcount > 1) buffers are read-only. A block that must modify shared data MUST copy first and the | T | BLK, DEV | VT-BLK-IFC-0010, VT-DEV-IFC-0010 | planned |
| EN-IFC-011 | system | MUST | - | When a request fails, ownership of any BufChain passed in the request returns to the requester with the | T | BLK, DEV | VT-BLK-IFC-0011, VT-DEV-IFC-0011 | planned |
| EN-IFC-012 | system | MUST | - | Every op MUST complete with exactly one response, including on abort or reset (ST_ABORTED). | T | BLK, DEV | VT-BLK-IFC-0012, VT-DEV-IFC-0012 | planned |
| EN-IFC-013 | system | MUST | - | A consumer receiving a poisoned element MUST NOT deliver its data to the host or the network and MUST... | T | BLK, DEV | VT-BLK-IFC-0013, VT-DEV-IFC-0013 | planned |
| EN-IFC-014 | system | MUST | - | Every interface protocol violation detected by a block (bad handle, credit overrun, malformed descriptor)... | T | BLK, DEV | VT-BLK-IFC-0014, VT-DEV-IFC-0014 | planned |
| EN-IFC-015 | system | MUST | - | Status codes MUST be mapped to host-visible errors only by SCE/REG/API; internal codes MUST NOT appear | T | HDRV | VT-HDRV-IFC-0015 | planned |
| EN-IFC-016 | system | MUST | - | Interface operations callable in ISR context (ctx any) MUST NOT block or allocate unboundedly. Events to... | A, T | STA, BLK | VT-STA-IFC-0016, VT-BLK-IFC-0016 | planned |
| EN-IFC-017 | system | MUST | - | Every op MUST state a maximum response latency by naming one of the latency classes in the table below, or... | A, T | STA, BLK | VT-STA-IFC-0017, VT-BLK-IFC-0017 | planned |
| EN-IFC-018 | system | MUST | - | Every stream, post and op request channel MUST be credit-flow-controlled. A producer MUST NOT send without... | T | BLK, DEV | VT-BLK-IFC-0018, VT-DEV-IFC-0018 | planned |
| EN-IFC-019 | system | MUST | - | Channels are FIFO. Per-ConnId/SessId/SockId ordering MUST be preserved across all interfaces on the data... | T | BLK, DEV | VT-BLK-IFC-0019, VT-DEV-IFC-0019 | planned |
| EN-IFC-020 | system | MUST | - | Backpressure on one connection MUST NOT block other connections sharing a channel (no head-of-line... | T | BLK, DEV | VT-BLK-IFC-0020, VT-DEV-IFC-0020 | planned |
| EN-IFC-021 | system | MUST | - | On reset of either endpoint, the surviving endpoint MUST complete outstanding ops with ST_ABORTED, reclaim... | T | BLK, DEV | VT-BLK-IFC-0021, VT-DEV-IFC-0021 | planned |
| EN-IFC-022 | system | MUST | - | Every interface MUST have a link-up handshake (hello with version, or reset-release for HW_STREAM) before... | T | BLK, DEV | VT-BLK-IFC-0022, VT-DEV-IFC-0022 | planned |
| EN-IFC-023 | system | MUST | - | Every interface MUST be observable at the transaction level by a passive monitor (VER) without changing | T, A | BLK, STA | VT-BLK-IFC-0023, VT-STA-IFC-0023 | planned |
| EN-IFC-024 | system | MUST | - | FW_MSG and RING interfaces MUST exchange versions in hello; on major mismatch both sides MUST refuse to... | T | BLK, DEV | VT-BLK-IFC-0024, VT-DEV-IFC-0024 | planned |
| EN-IFC-036 | system | MUST | - | Every drop point MUST count each drop under exactly one DropCode from the table above and report it on... | T | FI, CONF | VT-FI-IFC-0036, VT-CONF-IFC-0036 | planned (DropCode enum; EN-VER-115) |
| EN-IFC-038 | system | MUST | - | The on-die MDIO master MUST implement IEEE 802.3 clause 22 and clause 45, MUST provide a 1.2 V MDIO/MDC IO... | T | BLK | VT-BLK-IFC-0038 | planned (1.2 V MDIO; EN-VER-117) |
| EN-IFC-025 | system | MUST | - | IF-11 MUST NOT be connected to IF-20 trace or any debug path except while test mode is active (which... | T | SEC, PSI | VT-SEC-IFC-0025, VT-PSI-IFC-0025 | planned; pre-silicon only (OI-VER-27) |
| EN-IFC-029 | system | MUST | - | IF-12 and IF-17 test-mode operations (tm_seed, tm_reseed, tm_status, tm_scale, tm_warp, tm_freeze), and... | T | SEC, PSI | VT-SEC-IFC-0029, VT-PSI-IFC-0029 | planned (EN-VER-040, EN-VER-068, CG-TM-01) |
| EN-IFC-037 | system | MUST | - | HIF MUST post data for a command (rx_data) and report credit(RX_WRITTEN) before the consumer posts that... | T | BLK | VT-BLK-IFC-0037 | planned |
| EN-IFC-028 | system | MUST | - | IF-13 behavior toward SCE MUST be identical for the PCIe and SPI/QSPI transports (ARCH EN-ARCH-015): same... | T | BLK | VT-BLK-IFC-0028 | planned |
| EN-IFC-034 | system | MUST | - | PBM MUST enforce a per-requester pool access list in hardware: host-path requesters (HIF packet-queue DMA... | T | BLK | VT-BLK-IFC-0034 | planned |
| EN-IFC-035 | system | MUST | - | utc_now MUST return trusted=false and source 0xFF until a valid utc_set. utc_set MUST fail with ST_INVAL... | T | BLK, DEV | VT-BLK-IFC-0035, VT-DEV-IFC-0035 | planned |
| EN-IFC-030 | system | MUST | - | PLT MUST provide at least TMR_CAP concurrently armed IF-17 timers, where TMR_CAP is computed for the build... | T | BLK, DEV | VT-BLK-IFC-0030, VT-DEV-IFC-0030 | planned (TMR_CAP; VT-BLK-IFC-0030) |
| EN-IFC-026 | system | MUST | - | IF-20 transaction trace MUST NOT carry payload bytes of TLS plaintext or keys, in any lifecycle state.... | T | SEC, PSI | VT-SEC-IFC-0026, VT-PSI-IFC-0026 | planned |
| EN-IFC-027 | system | MUST | - | Internal device events destined for firmware MUST use IF-26, not IF-23; IF-23 is reserved for... | T | BLK | VT-BLK-IFC-0027 | planned |
| EN-IFC-031 | system | MUST | FEAT_PKT_SPI | IF-25 MUST behave identically over PCIe and SPI/QSPI (FEAT_PKT_SPI) apart from queue counts and moderation... | T | BLK | VT-BLK-IFC-0031 | planned |
| EN-IFC-032 | system | MUST | - | IF-29 MUST carry only Ethernet II frames (DA, SA, EtherType, payload; no FCS; at most one 802.1Q tag, as... | T | BLK, DEV | VT-BLK-IFC-0032, VT-DEV-IFC-0032 | planned |
| EN-IFC-033 | system | MUST | - | PSW MUST tag each IF-31 entry with its writer and MUST refuse a write or clear of another writer's entry,... | T | SEC, BLK | VT-SEC-IFC-0033, VT-BLK-IFC-0033 | planned |

### A.4 PHY (10-phy.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-PHY-007 | PHY | MUST | - | The PHY MUST load PHY_CTRL.IF_MODE from the effective IF_MODE strap per the table above, before rst_link_n... | I, T | BLK | VT-BLK-PHY-0007 | planned |
| EN-PHY-008 | PHY | MUST | - | FEAT_FEC MUST only be built together with FEAT_10G, and PHY_ID MUST report which of FEAT_10G, FEAT_EEE and... | I, T | BLK | VT-BLK-PHY-0008 | planned |
| EN-PHY-009 | PHY | MUST | - | The PHY MUST NOT implement 10GBASE-KR (IEEE 802.3 Clause 72 link training or Clause 73 backplane... | I, T | BLK | VT-BLK-PHY-0009 | planned |
| EN-PHY-001 | PHY | MUST | - | Every build MUST support 1000 Mb/s full-duplex operation. *Ref:* Project Lead working assumption "1GbE... | I, T | BLK | VT-BLK-PHY-0001 | planned |
| EN-PHY-002 | PHY | MUST | - | The 1G_RGMII and 1G_SGMII builds MUST also support 100 Mb/s and 10 Mb/s full-duplex operation through the... | I, T | BLK | VT-BLK-PHY-0002 | planned |
| EN-PHY-003 | PHY | MUST | - | The 10G build MUST support 10GBASE-R (802.3 cl.49) at 10.3125 Gbaud and MUST also support SGMII/1000BASE-X... | I, T | BLK | VT-BLK-PHY-0003 | planned |
| EN-PHY-004 | PHY | SHOULD | - | The 10G build SHOULD support USXGMII single-port (10G/5G/2.5G/1G/100M) to an external multi-rate PHY.... | I, T | BLK | VT-BLK-PHY-0004 | planned |
| EN-PHY-005 | PHY | MUST | - | Only full-duplex operation is supported. The PHY MUST advertise full-duplex abilities only and, if... | I, T | BLK | VT-BLK-PHY-0005 | planned |
| EN-PHY-006 | PHY | MUST | - | One network port per device in v1. All PHY state, registers and interfaces are per port and are written... | I, T | BLK | VT-BLK-PHY-0006 | planned |
| EN-PHY-030 | PHY | MUST | - | The PHY MUST present received data to the MAC with a frame start /S/ only in lane 0 or lane 4, and MUST... | T | BLK | VT-BLK-PHY-0030 | planned |
| EN-PHY-031 | PHY | MUST | - | The PHY MUST translate a GMII/RGMII/SGMII receive frame (preamble octets 0x55 then SFD 0xD5) into the... | T | BLK | VT-BLK-PHY-0031 | planned |
| EN-PHY-032 | PHY | MUST | - | A GMII RX_ER during a frame, an 8b/10b code-group or disparity error, or a 64b/66b invalid block MUST be... | T | BLK | VT-BLK-PHY-0032 | planned |
| EN-PHY-033 | PHY | MUST | - | In 10GBASE-R and USXGMII modes the PHY MUST pass Local Fault / Remote Fault sequence ordered sets to the... | T | BLK | VT-BLK-PHY-0033 | planned |
| EN-PHY-034 | PHY | MUST | - | The sideband signals MUST change only while the datapath is idle or in fault, and speed/pause_*_en/eee_en... | T | BLK | VT-BLK-PHY-0034 | planned |
| EN-PHY-035 | PHY | MUST | - | The PHY MUST deassert tx_ce (hold the MAC) for no more than 1 cycle in 8 more than the line rate requires,... | T | BLK | VT-BLK-PHY-0035 | planned |
| EN-PHY-036 | PHY | MUST | - | All PHY configuration, status, MDIO and test functions MUST be reachable through block CSRs (§8) so that... | T | BLK | VT-BLK-PHY-0036 | planned |
| EN-PHY-060 | PHY | MUST | - | The RGMII adapter MUST implement RGMII v2.0 timing at 125 MHz (1G, DDR 4-bit), 25 MHz (100M, SDR nibbles... | T | BLK, PSI | VT-BLK-PHY-0060, VT-PSI-PHY-0060 | planned |
| EN-PHY-061 | PHY | MUST | - | The adapter MUST provide a programmable internal TX clock delay (PHY_CTRL.RGMII_TXID, 0 or 2.0 ns nominal,... | T | BLK, PSI | VT-BLK-PHY-0061, VT-PSI-PHY-0061 | planned |
| EN-PHY-062 | PHY | SHOULD | - | The adapter SHOULD decode RGMII in-band status (link, speed, duplex sent during inter-frame) and expose it... | T | BLK, PSI | VT-BLK-PHY-0062, VT-PSI-PHY-0062 | planned |
| EN-PHY-063 | PHY | MUST | - | The RX path MUST cross from RGMII_RXC (or recovered clock) into clk_rx through an asynchronous FIFO of at... | T | BLK, PSI | VT-BLK-PHY-0063, VT-PSI-PHY-0063 | planned |
| EN-PHY-064 | PHY | MUST | - | The PCS MUST implement 802.3 cl.36 8b/10b encode/decode, running disparity, comma detection and the cl.36... | T | BLK, PSI | VT-BLK-PHY-0064, VT-PSI-PHY-0064 | planned |
| EN-PHY-065 | PHY | MUST | - | In SGMII mode at 100M/10M the PCS MUST replicate each octet 10x/100x on transmit and decimate on receive,... | T | BLK, PSI | VT-BLK-PHY-0065, VT-PSI-PHY-0065 | planned |
| EN-PHY-066 | PHY | MUST | - | The PCS MUST perform clock-rate compensation by inserting/deleting /I2/ ordered sets in the receive... | T | BLK, PSI | VT-BLK-PHY-0066, VT-PSI-PHY-0066 | planned |
| EN-PHY-067 | PHY | MUST | - | The 10GBASE-R PCS MUST implement 64b/66b encoding of all cl.49 block types, the self-synchronizing... | T | BLK, PSI | VT-BLK-PHY-0067, VT-PSI-PHY-0067 | planned |
| EN-PHY-068 | PHY | MUST | - | The PCS MUST include a 66:64 gearbox between the 161.13 MHz x 64-bit PMA interface and the 156.25 MHz... | T | BLK, PSI | VT-BLK-PHY-0068, VT-PSI-PHY-0068 | planned |
| EN-PHY-069 | PHY | MUST | - | The PCS MUST count errored blocks (PCS_ERRBLK_CNT) and BER events (PCS_BER_CNT) per 802.3 cl.45 registers... | T | BLK, PSI | VT-BLK-PHY-0069, VT-PSI-PHY-0069 | planned |
| EN-PHY-070 | PHY | SHOULD | - | USXGMII mode SHOULD support 10G/5G/2.5G/1G/100M by symbol replication (1x/2x/4x/10x/100x) over 10GBASE-R... | T | BLK, PSI | VT-BLK-PHY-0070, VT-PSI-PHY-0070 | planned |
| EN-PHY-071 | PHY | MAY | - | With FEAT_FEC (requires FEAT_10G) the 10GBASE-R PCS MAY implement IEEE 802.3 Clause 74 BASE-R FEC... | T | BLK, PSI | VT-BLK-PHY-0071, VT-PSI-PHY-0071 | planned |
| EN-PHY-072 | PHY | MUST | - | The SerDes MUST support 1.25 Gbaud (SGMII/1000BASE-X) and, in the 10G build, 10.3125 Gbaud, from one... | T | BLK, PSI | VT-BLK-PHY-0072, VT-PSI-PHY-0072 | planned |
| EN-PHY-073 | PHY | MUST | - | TX and RX polarity inversion MUST be independently programmable (SERDES_CTRL.TX_POL, RX_POL) to absorb... | T | BLK, PSI | VT-BLK-PHY-0073, VT-PSI-PHY-0073 | planned |
| EN-PHY-074 | PHY | MUST | - | The SerDes MUST report CDR lock and signal-detect in PHY_STATUS and MUST hold the PCS in reset (forcing... | T | BLK, PSI | VT-BLK-PHY-0074, VT-PSI-PHY-0074 | planned |
| EN-PHY-075 | PHY | MUST | - | The SerDes MUST provide at least 4 TX presets (SERDES_CTRL.TX_PRESET) and MUST be configurable to meet the... | T | BLK, PSI | VT-BLK-PHY-0075, VT-PSI-PHY-0075 | planned |
| EN-PHY-076 | PHY | MUST | - | This specification is SerDes-IP-agnostic. Any selected SerDes IP MUST meet EN-PHY-072..075 and the... | T | BLK, PSI | VT-BLK-PHY-0076, VT-PSI-PHY-0076 | planned |
| EN-PHY-100 | PHY | MUST | - | When PHY_CTRL.AN_EN=1, the PHY MUST run the AN protocol of the active mode as in the table above and MUST... | T | BLK, CONF | VT-BLK-PHY-0100, VT-CONF-PHY-0100 | planned |
| EN-PHY-101 | PHY | MUST | - | The PHY MUST resolve pause per 802.3 Table 28B-3 from local AN_ADV.PAUSE/ASM_DIR and the partner's... | T | BLK, CONF | VT-BLK-PHY-0101, VT-CONF-PHY-0101 | planned |
| EN-PHY-102 | PHY | MUST | - | If AN does not complete within LINK_TIMER.AN_TIMEOUT_MS (default 3000 ms), the PHY MUST raise AN_FAIL,... | T | BLK, CONF | VT-BLK-PHY-0102, VT-CONF-PHY-0102 | planned |
| EN-PHY-103 | PHY | MUST | - | Writing PHY_CTRL.AN_RESTART=1 (self-clearing) MUST restart AN and force the LSM to LS_AN within 1 µs.... | T | BLK, CONF | VT-BLK-PHY-0103, VT-CONF-PHY-0103 | planned |
| EN-PHY-104 | PHY | MUST | - | For an external BASE-T PHY, the PHY block MUST NOT write PHY registers on its own except the auto-poll... | T | BLK, CONF | VT-BLK-PHY-0104, VT-CONF-PHY-0104 | planned |
| EN-PHY-130 | PHY | MUST | - | The LSM MUST implement the states, codes, entry actions and transitions of the table above and MUST expose... | T | BLK, DEV | VT-BLK-PHY-0130, VT-DEV-PHY-0130 | planned |
| EN-PHY-131 | PHY | MUST | - | On leaving reset the PHY MUST assert PHY_RST_N low for PHY_RST_CFG.ASSERT_MS (default 10 ms, range 1-255)... | T | BLK, DEV | VT-BLK-PHY-0131, VT-DEV-PHY-0131 | planned |
| EN-PHY-132 | PHY | MUST | - | Link loss MUST be signalled to the MAC (link_up falling) within 1 µs of link_ok going false for... | T | BLK, DEV | VT-BLK-PHY-0132, VT-DEV-PHY-0132 | planned |
| EN-PHY-133 | PHY | MUST | - | link_up MUST NOT rise until link_ok has been continuously true for LINK_TIMER.UP_DEBOUNCE_MS. *Ref:*... | T | BLK, DEV | VT-BLK-PHY-0133, VT-DEV-PHY-0133 | planned |
| EN-PHY-134 | PHY | MUST | - | The PHY MUST count link-down transitions (LINK_DOWN_CNT, saturating 32-bit) and expose link_epoch. *Ref:*... | T | BLK, DEV | VT-BLK-PHY-0134, VT-DEV-PHY-0134 | planned |
| EN-PHY-135 | PHY | SHOULD | - | The PHY SHOULD provide link-flap damping: if more than FLAP_CFG.MAX UP->DOWN transitions occur in... | T | BLK, DEV | VT-BLK-PHY-0135, VT-DEV-PHY-0135 | planned |
| EN-PHY-160 | PHY | MUST | - | The MDIO master MUST generate cl.22 and cl.45 frames exactly as tabulated, MSB first, with MDIO changing... | T | BLK | VT-BLK-PHY-0160 | planned |
| EN-PHY-161 | PHY | MUST | - | MDC frequency MUST be f_core / (2 x (MDIO_CFG.MDC_DIV + 1)); reset default MUST give <= 2.5 MHz... | T | BLK | VT-BLK-PHY-0161 | planned |
| EN-PHY-162 | PHY | MUST | - | A read whose second turnaround bit is sampled '1' (no PHY drove '0') MUST complete with... | T | BLK | VT-BLK-PHY-0162 | planned |
| EN-PHY-163 | PHY | MUST | - | The auto-poll engine, when MDIO_CFG.AUTOPOLL_EN=1, MUST read up to two configured registers of PHY... | T | BLK | VT-BLK-PHY-0163 | planned |
| EN-PHY-164 | PHY | MUST | - | A firmware-initiated MDIO operation MUST wait for an in-progress auto-poll frame to finish and MUST then... | T | BLK | VT-BLK-PHY-0164 | planned |
| EN-PHY-165 | PHY | MUST | - | When PHY_INT_N is asserted and PHY_INT_MASK.EXT_INT=1, the PHY MUST raise cause EXT_INT and, if auto-poll... | T | BLK | VT-BLK-PHY-0165 | planned |
| EN-PHY-166 | PHY | MAY | - | Preamble suppression (MDIO_CFG.PREAMBLE_SUPPRESS) MAY be enabled for PHYs that support it. *Verify:* BLK... | T | BLK | VT-BLK-PHY-0166 | planned |
| EN-PHY-180 | PHY | MUST | - | The PHY MUST implement the registers above with the stated offsets, fields, access types and reset values;... | T | BLK | VT-BLK-PHY-0180 | planned |
| EN-PHY-181 | PHY | MUST | - | PHY_INT_STATUS causes MUST be set on the event edge regardless of mask, and phy_irq MUST be the OR of... | T | BLK | VT-BLK-PHY-0181 | planned |
| EN-PHY-182 | PHY | MUST | - | PHY_FAULT_INJ MUST be access type MG: writes MUST take effect only when issued by the firmware master... | T | BLK | VT-BLK-PHY-0182 | planned; TF-PHY-03 (Class-MGT vs DBG_EN) |
| EN-PHY-220 | PHY | MUST | - | The PHY MUST implement loopback modes 1-3 in builds with a SerDes and mode 1 (adapter-level) in the RGMII... | T | BLK, PSI | VT-BLK-PHY-0220, VT-PSI-PHY-0220 | planned |
| EN-PHY-221 | PHY | MUST | - | The PRBS generator and checker MUST support PRBS7, PRBS9, PRBS15, PRBS23, PRBS31 and the cl.49... | T | BLK, PSI | VT-BLK-PHY-0221, VT-PSI-PHY-0221 | planned |
| EN-PHY-222 | PHY | MUST | - | Changing loopback mode MUST drive the LSM through LS_DOWN (link drop visible to MAC) so that no frame is... | T | BLK, PSI | VT-BLK-PHY-0222, VT-PSI-PHY-0222 | planned |
| EN-PHY-240 | PHY | MAY | - | The PHY MAY support 802.3az LPI for 1000BASE-X/SGMII (via external PHY), and 10GBASE-R (cl.49 LPI).... | T | BLK | VT-BLK-PHY-0240 | planned |
| EN-PHY-241 | PHY | MUST | - | When FEAT_EEE is absent or PHY_CTRL.EEE_EN=0, the PHY MUST drive eee_en=0 and MUST translate any received... | T | BLK | VT-BLK-PHY-0241 | planned |
| EN-PHY-242 | PHY | MUST | - | When EEE is active, the PHY MUST honour MAC LPI assert/deassert on IF-01 (XGMII /LI/ encoding) and MUST... | T | BLK | VT-BLK-PHY-0242 | planned |
| EN-PHY-260 | PHY | MUST | - | The PHY datapath MUST sustain 100 % line rate in both directions simultaneously at every supported speed... | T | BLK, PERF | VT-BLK-PHY-0260, VT-PERF-PHY-0260 | planned; TF-PHY-02 |
| EN-PHY-261 | PHY | SHOULD | - | The PHY SHOULD meet the latency targets of the table above, measured for 64 B and 1518 B frames on an idle... | T | BLK, PERF | VT-BLK-PHY-0261, VT-PERF-PHY-0261 | planned |
| EN-PHY-262 | PHY | MUST | - | All PHY-internal clock-domain crossings MUST follow the CDC rules of 13 §6.3 and MUST be listed in the PHY... | A | STA | VA-PHY-0262 | planned |
| EN-PHY-280 | PHY | MUST | - | The PHY MUST never deliver a frame to the MAC that contained a detected line error without an /E/ marking... | T | BLK, FI | VT-BLK-PHY-0280, VT-FI-PHY-0280 | planned |
| EN-PHY-281 | PHY | MUST | - | On SFP_TX_FAULT assertion the PHY MUST assert SFP_TX_DISABLE within 10 µs and keep it asserted until... | T | BLK, FI | VT-BLK-PHY-0281, VT-FI-PHY-0281 | planned |
| EN-PHY-282 | PHY | MUST | - | A rst_link_n assertion MUST return the datapath, PCS and LSM to LS_RESET within 1 µs and MUST NOT reset... | T | BLK, FI | VT-BLK-PHY-0282, VT-FI-PHY-0282 | planned |
| EN-PHY-283 | PHY | MUST | - | Every PHY discard or /E/ marking MUST increment exactly one reason counter of the table above and be... | T | BLK, FI | VT-BLK-PHY-0283, VT-FI-PHY-0283 | planned |
| EN-PHY-300 | PHY | MUST | - | The PHY MUST provide the production-test hooks of the table above, reachable through JTAG and the IF-18... | T | BLK | VT-BLK-PHY-0300 | planned |
| EN-PHY-301 | PHY | MUST | - | Every PHY digital pin MUST be on the boundary-scan chain (IEEE 1149.1; SerDes pins per IEEE 1149.6 if the... | T | BLK | VT-BLK-PHY-0301 | planned |

### A.5 MAC (11-mac.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-MAC-001 | MAC | MUST | - | The MAC MUST operate full duplex only at the rates selected by IF_MODE (1 Gb/s; 10 Gb/s with FEAT_10G), as... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0001, VT-DEV-MAC-0001, VT-CONF-MAC-0001 | planned |
| EN-MAC-002 | MAC | MUST | - | The MAC MUST transmit and accept Ethernet II frames per IEEE 802.3 Clause 3 (preamble of 7 x 0x55, SFD... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0002, VT-DEV-MAC-0002, VT-CONF-MAC-0002 | planned |
| EN-MAC-020 | MAC | MUST | - | The MAC MUST implement IF-03 [retired; read IF-29 (MAC side; layouts as IF-30)] with the layouts, field... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0020, VT-DEV-MAC-0020, VT-CONF-MAC-0020 | planned |
| EN-MAC-021 | MAC | MUST | - | Each delivered RX frame MUST transfer exactly one reference to every cell of its chain to NET; each... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0021, VT-DEV-MAC-0021, VT-CONF-MAC-0021 | planned |
| EN-MAC-022 | MAC | MUST | - | The MAC MUST accept TX chains of any length and offsets, including mid-cell link offsets, at line rate.... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0022, VT-DEV-MAC-0022, VT-CONF-MAC-0022 | planned |
| EN-MAC-023 | MAC | MUST | - | tx_done MUST be produced for every frame with want_done = 1 and for every frame that ends with a status... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0023, VT-DEV-MAC-0023, VT-CONF-MAC-0023 | planned |
| EN-MAC-024 | MAC | MUST | - | link_event MUST be raised to NET for each LIF within 10 µs of a change of IF-01 link_up, speed, pause_* or... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0024, VT-DEV-MAC-0024, VT-CONF-MAC-0024 | planned |
| EN-MAC-025 | MAC | MUST | - | filter_set / filter_clr MUST complete within 2 µs and return ST_LIMIT when no exact entry is free for a UC... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0025, VT-DEV-MAC-0025, VT-CONF-MAC-0025 | planned |
| EN-MAC-026 | MAC | MUST | - | The ctrl TX queue MUST be served before the data queue at every frame boundary, so a backlog on data never... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0026, VT-DEV-MAC-0026, VT-CONF-MAC-0026 | planned |
| EN-MAC-100 | MAC | MUST | - | RX frames shorter than 64 B (runts, after a valid SFD), longer than MAC_MAX_FRAME (+4 per tag) or... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0100, VT-DEV-MAC-0100, VT-CONF-MAC-0100 | planned |
| EN-MAC-101 | MAC | MUST | - | MAC_MAX_FRAME MUST NOT be settable above 1518 B unless the build has FEAT_JUMBO, and then not above 9018 B... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0101, VT-DEV-MAC-0101, VT-CONF-MAC-0101 | planned |
| EN-MAC-102 | MAC | MUST | - | RX and TX timestamps MUST be taken from IF-17 time_ns with the accuracy stated above. *Ref:* ARCH... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0102, VT-DEV-MAC-0102, VT-CONF-MAC-0102 | planned |
| EN-MAC-103 | MAC | MUST | - | The RX pipeline MUST implement the stages and state machine above, and MUST free every cell of a dropped... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0103, VT-DEV-MAC-0103, VT-CONF-MAC-0103 | planned |
| EN-MAC-104 | MAC | MUST | - | The RX path MUST accept back-to-back frames with a 5-byte minimum IPG (1G: 8 B shrunk preamble + IPG... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0104, VT-DEV-MAC-0104, VT-CONF-MAC-0104 | planned |
| EN-MAC-060 | MAC | MUST | - | The TX pipeline MUST implement the stages and state machine above; transmission of a frame MUST start only... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0060, VT-DEV-MAC-0060, VT-CONF-MAC-0060 | planned |
| EN-MAC-061 | MAC | MUST | - | On link down, link fault or quiesce_req, the MAC MUST stop TX at a frame boundary (or truncate with IF-01... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0061, VT-DEV-MAC-0061, VT-CONF-MAC-0061 | planned |
| EN-MAC-062 | MAC | MUST | - | TX MUST insert at least 12 B of IPG between frames at 1G, and at 10G an average IPG of 12 B using the... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0062, VT-DEV-MAC-0062, VT-CONF-MAC-0062 | planned |
| EN-MAC-063 | MAC | MUST | - | The MAC MUST pad frames shorter than 60 B (before FCS) with zero bytes and append the CRC-32 FCS. *Ref:*... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0063, VT-DEV-MAC-0063, VT-CONF-MAC-0063 | planned |
| EN-MAC-105 | MAC | MUST | - | The MAC MUST accept a frame only if its DA matches the station or UC entry of the frame's LIF, MAC_HOST_SA... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0105, VT-DEV-MAC-0105, VT-CONF-MAC-0105 | planned |
| EN-MAC-106 | MAC | MUST | - | MAC control frames (EtherType 0x8808) MUST be consumed by the MAC and never delivered to NET; frames with... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0106, VT-DEV-MAC-0106, VT-CONF-MAC-0106 | planned |
| EN-MAC-140 | MAC | MUST | - | VLAN strip, LIF mapping and insert MUST follow the table above; no event or frame on one LIF MAY change... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0140, VT-DEV-MAC-0140, VT-CONF-MAC-0140 | planned |
| EN-MAC-141 | MAC | MUST | - | PAUSE reception and generation MUST behave as in the table above; a received PAUSE MUST take effect within... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0141, VT-DEV-MAC-0141, VT-CONF-MAC-0141 | planned |
| EN-MAC-142 | MAC | MUST | - | PAUSE frames MUST be generated even when the TX queues are paused by the partner, and MUST be inserted at... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0142, VT-DEV-MAC-0142, VT-CONF-MAC-0142 | planned |
| EN-MAC-143 | MAC | MAY | - | With FEAT_PFC, the MAC MAY implement PFC reception as in the table above. *Ref:* IEEE 802.1Qbb. *Verify:*... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0143, VT-DEV-MAC-0143, VT-CONF-MAC-0143 | planned |
| EN-MAC-170 | MAC | MUST | - | The MAC FIFOs MUST have at least the sizes above for the build. *Verify:* design review; PERF. | T, I | BLK, DEV, CONF | VT-BLK-MAC-0170, VT-DEV-MAC-0170, VT-CONF-MAC-0170 | planned |
| EN-MAC-160 | MAC | MUST | - | RX checksum status MUST be reported as specified above; a status of ok or bad MUST be correct for every... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0160, VT-DEV-MAC-0160, VT-CONF-MAC-0160 | planned |
| EN-MAC-161 | MAC | MUST | - | TX checksum insertion MUST produce the checksum required by the cited RFCs for kinds 1-3; a frame whose... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0161, VT-DEV-MAC-0161, VT-CONF-MAC-0161 | planned |
| EN-MAC-220 | MAC | MUST | - | The MAC MUST implement internal loopback per §11.1 with frames passing through every TX and RX stage... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0220, VT-DEV-MAC-0220, VT-CONF-MAC-0220 | planned |
| EN-MAC-221 | MAC | MUST | - | While internal loopback is active, the MAC MUST NOT transmit any frame to the PHY and MUST count looped... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0221, VT-DEV-MAC-0221, VT-CONF-MAC-0221 | planned |
| EN-MAC-222 | MAC | MUST | - | The MAC MUST implement the error-injection fields of §11.3 with access type MG (MEM EN-MEM-030): writable... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0222, VT-DEV-MAC-0222, VT-CONF-MAC-0222 | planned |
| EN-MAC-280 | MAC | MUST | - | With FEAT_L2PT the MAC MUST implement the three modes of the table above; mode changes MUST take effect at... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0280, VT-DEV-MAC-0280, VT-CONF-MAC-0280 | planned |
| EN-MAC-281 | MAC | MUST | - | The MAC MUST implement IF-25 with the layouts above, deliver a PktRxDesc only after FCS check, and return... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0281, VT-DEV-MAC-0281, VT-CONF-MAC-0281 | planned |
| EN-MAC-282 | MAC | MUST | - | IF-25 buffer ownership MUST follow IF-03 [retired; read IF-30 (to_host)] rules (EN-MAC-021): one reference... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0282, VT-DEV-MAC-0282, VT-CONF-MAC-0282 | planned |
| EN-MAC-283 | MAC | MUST | - | The MAC MUST accept HostDeliverDesc on IF-03 [retired; read IF-30 (to_host)] to_host and deliver it on... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0283, VT-DEV-MAC-0283, VT-CONF-MAC-0283 | planned |
| EN-MAC-284 | MAC | MUST | - | The classifier MUST implement the entry fields, masks, prefix and range semantics and the decision order... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0284, VT-DEV-MAC-0284, VT-CONF-MAC-0284 | planned |
| EN-MAC-285 | MAC | MUST | - | N_STEER MUST be >= 16 (default 32) and be reported in MAC_CAP. *Verify:* DFT-12 readout. | T, I | BLK, DEV, CONF | VT-BLK-MAC-0285, VT-DEV-MAC-0285, VT-CONF-MAC-0285 | planned |
| EN-MAC-286 | MAC | MUST | - | A bank swap and a single-entry write MUST each be atomic: every frame MUST be classified wholly by the old... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0286, VT-DEV-MAC-0286, VT-CONF-MAC-0286 | planned |
| EN-MAC-287 | MAC | MUST | - | Per-entry hit and octet counters MUST count every frame decided by that entry, including DROP. *Verify:* BLK. | T, I | BLK, DEV, CONF | VT-BLK-MAC-0287, VT-DEV-MAC-0287, VT-CONF-MAC-0287 | planned |
| EN-MAC-288 | MAC | MUST | - | The MAC MUST NOT reassemble; in SHARED_MAC mode all IP fragments MUST go TO_DEVICE, and in all modes L4... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0288, VT-DEV-MAC-0288, VT-CONF-MAC-0288 | planned |
| EN-MAC-289 | MAC | MUST | - | The decision MUST be made before the first cell is allocated: the RX path holds the first 192 B (or the... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0289, VT-DEV-MAC-0289, VT-CONF-MAC-0289 | planned |
| EN-MAC-290 | MAC | MUST | - | DUP_BOTH MUST deliver one frame copy by reference to each path with no data copy, and the frame MUST count... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0290, VT-DEV-MAC-0290, VT-CONF-MAC-0290 | planned |
| EN-MAC-291 | MAC | MUST | - | Multicast delivery MUST follow per-path membership as above; host memberships MUST NOT change device-path... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0291, VT-DEV-MAC-0291, VT-CONF-MAC-0291 | planned |
| EN-MAC-292 | MAC | MUST | - | A full PKT_RX pool or a stalled IF-25 MUST drop only host-path frames (DUP_BOTH frames are then delivered... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0292, VT-DEV-MAC-0292, VT-CONF-MAC-0292 | planned |
| EN-MAC-293 | MAC | MUST | - | The MAC MUST arbitrate TX as in the table above at every frame boundary. *Verify:* BLK with a reference... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0293, VT-DEV-MAC-0293, VT-CONF-MAC-0293 | planned |
| EN-MAC-294 | MAC | MUST | - | With both level-1 sources backlogged and no pause, each MUST receive at least its weight share of the line... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0294, VT-DEV-MAC-0294, VT-CONF-MAC-0294 | planned |
| EN-MAC-295 | MAC | MUST | - | Pause interaction MUST follow the paragraph above: no deficit grows while paused, and no host queue whose... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0295, VT-DEV-MAC-0295, VT-CONF-MAC-0295 | planned |
| EN-MAC-304 | MAC | MUST | - | Reset defaults MUST be MAC_TX_W_STACK : MAC_TX_W_HOST = 1 : 1 and MAC_CTRL_RATE = 20 % of line rate with a... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0304, VT-DEV-MAC-0304, VT-CONF-MAC-0304 | planned |
| EN-MAC-296 | MAC | MUST | - | Every host frame MUST pass the enabled checks of the table above before any byte reaches IF-01; a failing... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0296, VT-DEV-MAC-0296, VT-CONF-MAC-0296 | planned |
| EN-MAC-297 | MAC | MUST | - | The host path MUST NOT be able to emit a frame that impersonates the device stack's MAC or IP addresses... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0297, VT-DEV-MAC-0297, VT-CONF-MAC-0297 | planned |
| EN-MAC-298 | MAC | MUST | - | The MAC MUST implement the MUST offloads of the table above on the host path. *Ref:* RFC 791, 793, 768,... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0298, VT-DEV-MAC-0298, VT-CONF-MAC-0298 | planned |
| EN-MAC-299 | MAC | MAY | - | With FEAT_TSO the MAC MAY implement TSO as above; segments MUST then be indistinguishable on the wire from... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0299, VT-DEV-MAC-0299, VT-CONF-MAC-0299 | planned |
| EN-MAC-300 | MAC | MAY | - | With FEAT_RSS the MAC MAY implement RSS as above, matching the Microsoft RSS hash definition. *Verify:*... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0300, VT-DEV-MAC-0300, VT-CONF-MAC-0300 | planned |
| EN-MAC-301 | MAC | MAY | - | With FEAT_LRO the MAC MAY implement LRO as above; it MUST NOT coalesce across a sequence gap, a checksum... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0301, VT-DEV-MAC-0301, VT-CONF-MAC-0301 | planned |
| EN-MAC-302 | MAC | MUST | - | The MAC MUST implement the added counters with §13 semantics and include them in the snapshot. *Ref:* VER... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0302, VT-DEV-MAC-0302, VT-CONF-MAC-0302 | planned |
| EN-MAC-303 | MAC | MUST | - | With the packet path enabled, the MAC MUST sustain the EN-MAC-240 throughput with any mix of device and... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0303, VT-DEV-MAC-0303, VT-CONF-MAC-0303 | planned |
| EN-MAC-180 | MAC | MUST | - | The MAC MUST implement the counters above with the stated widths; 32-bit counters saturate, 64-bit... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0180, VT-DEV-MAC-0180, VT-CONF-MAC-0180 | planned |
| EN-MAC-181 | MAC | MUST | - | Counters MUST survive link reset unless MAC_CTRL.KEEP_CNT = 0, and MUST reset on device warm reset and... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0181, VT-DEV-MAC-0181, VT-CONF-MAC-0181 | planned |
| EN-MAC-182 | MAC | MUST | - | IRQ_MAC_STAT MUST assert when any 32-bit counter reaches half scale, so firmware can accumulate before... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0182, VT-DEV-MAC-0182, VT-CONF-MAC-0182 | planned |
| EN-MAC-183 | MAC | MUST | - | A snapshot (MAC_STATS_SNAP or acct_snap) MUST latch every counter in the same clk_core cycle. *Ref:* VER... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0183, VT-DEV-MAC-0183, VT-CONF-MAC-0183 | planned |
| EN-MAC-184 | MAC | MUST | - | MAC_BUF_HELD MUST equal the number of PBM cell references the MAC holds at every cycle, and be 0 after... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0184, VT-DEV-MAC-0184, VT-CONF-MAC-0184 | planned |
| EN-MAC-200 | MAC | MUST | - | Every MAC drop MUST increment exactly one reason counter of the table above and be reported on IF-19 at... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0200, VT-DEV-MAC-0200, VT-CONF-MAC-0200 | planned |
| EN-MAC-201 | MAC | MUST | - | TX drops MUST also produce tx_done (PktTxDone for host frames) with ST_ABORTED (flush, link down),... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0201, VT-DEV-MAC-0201, VT-CONF-MAC-0201 | planned |
| EN-MAC-202 | MAC | MUST | - | Protocol violations on IF-03 [retired; read IF-29/IF-30] or IF-16 (stale handle, credit overrun, valid... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0202, VT-DEV-MAC-0202, VT-CONF-MAC-0202 | planned |
| EN-MAC-260 | MAC | MUST | - | The MAC line side MUST run on clk_rx / clk_tx and reset with rst_link_n; the core side MUST run on... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0260, VT-DEV-MAC-0260, VT-CONF-MAC-0260 | planned |
| EN-MAC-261 | MAC | MUST | - | On quiesce_req the MAC MUST stop RX at a frame boundary, flush TX (EN-MAC-061), free all held cells... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0261, VT-DEV-MAC-0261, VT-CONF-MAC-0261 | planned |
| EN-MAC-262 | MAC | MUST | - | After rst_link_n release the MAC MUST wait for IF-01 link_up and a stable speed before enabling RX/TX, and... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0262, VT-DEV-MAC-0262, VT-CONF-MAC-0262 | planned |
| EN-MAC-240 | MAC | MUST | - | The MAC MUST sustain the throughput of the table above in both directions simultaneously for every frame... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0240, VT-DEV-MAC-0240, VT-CONF-MAC-0240 | planned |
| EN-MAC-241 | MAC | MUST | - | RX and TX latencies MUST meet the table above under the stated conditions (idle link, frame sizes 64 B and... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0241, VT-DEV-MAC-0241, VT-CONF-MAC-0241 | planned |
| EN-MAC-245 | MAC | MUST | - | When EEE is active, after deasserting tx_lpi the MAC MUST NOT start a frame (/S/) earlier than... | T, I | BLK, DEV, CONF | VT-BLK-MAC-0245, VT-DEV-MAC-0245, VT-CONF-MAC-0245 | planned |

### A.6 HIF (12-host-interface.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-HIF-001 | HIF | MUST | - | HIF MUST activate exactly one host transport per POR, the one selected by the effective HOST_SEL (MEM... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0001, VT-DEV-HIF-0001, VT-HDRV-HIF-0001, VT-FI-HIF-0001 | planned |
| EN-HIF-002 | HIF | MUST | - | Every behaviour visible to SCE, REG, MAC or the host queue protocol MUST be identical on PCIe and SPI/QSPI... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0002, VT-DEV-HIF-0002, VT-HDRV-HIF-0002, VT-FI-HIF-0002 | planned |
| EN-HIF-020 | HIF | MUST | - | HIF MUST implement IF-13 with the types, channels and rules above, identically for both transports. *Ref:*... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0020, VT-DEV-HIF-0020, VT-HDRV-HIF-0020, VT-FI-HIF-0020 | planned |
| EN-HIF-021 | HIF | MUST | - | HIF MUST NOT deliver more SEND bytes for a socket on tx_data than SCE has granted, and a SEND blocked for... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0021, VT-DEV-HIF-0021, VT-HDRV-HIF-0021, VT-FI-HIF-0021 | planned |
| EN-HIF-022 | HIF | MUST | - | Each tx_data and rx_data transfer MUST hand over exactly one reference per cell of its chain (IFC... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0022, VT-DEV-HIF-0022, VT-HDRV-HIF-0022, VT-FI-HIF-0022 | planned |
| EN-HIF-023 | HIF | MUST | - | q_state MUST be raised to SCE (and REG) within 1 µs of queue creation, deletion, a queue error... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0023, VT-DEV-HIF-0023, VT-HDRV-HIF-0023, VT-FI-HIF-0023 | planned |
| EN-HIF-024 | HIF | MUST | - | notify MUST be applied to the interrupt engine of §5.8 within 100 ns and MUST NOT be lost; an out-of-range... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0024, VT-DEV-HIF-0024, VT-HDRV-HIF-0024, VT-FI-HIF-0024 | planned |
| EN-HIF-003 | HIF | MUST | - | HIF MUST decode host accesses per the table above, execute each exactly once and in arrival order per... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0003, VT-DEV-HIF-0003, VT-HDRV-HIF-0003, VT-FI-HIF-0003 | planned |
| EN-HIF-060 | HIF | MUST | - | HIF MUST implement the queue and context capacities of the table above for the build and report them... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0060, VT-DEV-HIF-0060, VT-HDRV-HIF-0060, VT-FI-HIF-0060 | planned |
| EN-HIF-061 | HIF | MUST | - | SQ fetch MUST follow the table above, including the arbitration bound of EN-REG-069 and the CQ-full... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0061, VT-DEV-HIF-0061, VT-HDRV-HIF-0061, VT-FI-HIF-0061 | planned |
| EN-HIF-062 | HIF | MUST | - | HIF MUST validate generic fields before routing: CMD_ID not 0xFFFE/0xFFFF and not a duplicate of an... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0062, VT-DEV-HIF-0062, VT-HDRV-HIF-0062, VT-FI-HIF-0062 | planned |
| EN-HIF-063 | HIF | MUST | - | HIF MUST route opcodes 0x40-0xBF to SCE, management/credential/firmware/debug opcodes to REG (IF-13... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0063, VT-DEV-HIF-0063, VT-HDRV-HIF-0063, VT-FI-HIF-0063 | planned |
| EN-HIF-064 | HIF | MUST | - | When no command context is free, HIF MUST stop fetching (not fail commands) until one is released, and... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0064, VT-DEV-HIF-0064, VT-HDRV-HIF-0064, VT-FI-HIF-0064 | planned |
| EN-HIF-065 | HIF | MUST | - | Data movement MUST follow the table above, MUST accept PBM chains of any length and offset in both... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0065, VT-DEV-HIF-0065, VT-HDRV-HIF-0065, VT-FI-HIF-0065 | planned |
| EN-HIF-066 | HIF | MUST | - | HIF MUST write each CQE (from cpl, or generated locally for HIF-detected errors) to slot tail of its CQ... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0066, VT-DEV-HIF-0066, VT-HDRV-HIF-0066, VT-FI-HIF-0066 | planned |
| EN-HIF-067 | HIF | MUST | - | Event CQEs from SCE or REG MUST be written only to a CQ created with EVENTS = 1 and MUST respect the... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0067, VT-DEV-HIF-0067, VT-HDRV-HIF-0067, VT-FI-HIF-0067 | planned |
| EN-HIF-068 | HIF | MUST | - | HIF MUST enforce every ordering rule of the table above on both transports. *Verify:* BLK ordering... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0068, VT-DEV-HIF-0068, VT-HDRV-HIF-0068, VT-FI-HIF-0068 | planned |
| EN-HIF-200 | HIF | MUST | - | The interrupt engine MUST implement coalescing and re-signalling per EN-REG-058/059, the modes of the... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0200, VT-DEV-HIF-0200, VT-HDRV-HIF-0200, VT-FI-HIF-0200 | planned |
| EN-HIF-201 | HIF | MUST | - | Latency from a CQE becoming visible to the interrupt (with coalescing disabled) MUST be <= 500 ns on PCIe... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0201, VT-DEV-HIF-0201, VT-HDRV-HIF-0201, VT-FI-HIF-0201 | planned |
| EN-HIF-100 | HIF | MUST | - | The SPI/QSPI target MUST implement the modes, commands, frame format, CRCs, STATUS bits, WAIT / START... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0100, VT-DEV-HIF-0100, VT-HDRV-HIF-0100, VT-FI-HIF-0100 | planned |
| EN-HIF-101 | HIF | MUST | - | A write frame MUST take effect only if HCRC and DCRC are correct, the burst rules hold and buffer space... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0101, VT-DEV-HIF-0101, VT-HDRV-HIF-0101, VT-FI-HIF-0101 | planned |
| EN-HIF-102 | HIF | MUST | - | Reads MUST have no side effect other than those REG defines, so a host MAY retry a READ after a DCRC... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0102, VT-DEV-HIF-0102, VT-HDRV-HIF-0102, VT-FI-HIF-0102 | planned |
| EN-HIF-103 | HIF | MUST | - | RESET MUST trigger a function reset (R2) only when it immediately follows RESET_ENABLE in the previous... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0103, VT-DEV-HIF-0103, VT-HDRV-HIF-0103, VT-FI-HIF-0103 | planned |
| EN-HIF-104 | HIF | MUST | - | READ_ID and READ_STATUS MUST work from 1 ms after POR_N release, before firmware runs, using the HIF... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0104, VT-DEV-HIF-0104, VT-HDRV-HIF-0104, VT-FI-HIF-0104 | planned |
| EN-HIF-105 | HIF | MUST | - | On SPI/QSPI all rings and buffers MUST be in DEV location (DMEM, §8); an SQE or queue creation naming HOST... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0105, VT-DEV-HIF-0105, VT-HDRV-HIF-0105, VT-FI-HIF-0105 | planned |
| EN-HIF-106 | HIF | MUST | - | HIF MUST sustain the goodput of the table above in each direction with a host that issues back-to-back... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0106, VT-DEV-HIF-0106, VT-HDRV-HIF-0106, VT-FI-HIF-0106 | planned |
| EN-HIF-146 | HIF | MUST | - | Every FEAT_PCIE build MUST implement the (PCIE_GEN, PCIE_LANES) pair of the table above: Gen3 x1 when... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0146, VT-DEV-HIF-0146, VT-HDRV-HIF-0146, VT-FI-HIF-0146 | planned |
| EN-HIF-140 | HIF | MUST | - | The PCIe endpoint MUST implement the link, configuration space, capabilities and credits of §7.1 for the... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0140, VT-DEV-HIF-0140, VT-HDRV-HIF-0140, VT-FI-HIF-0140 | planned |
| EN-HIF-147 | HIF | MUST | - | Hardware MUST autoload Vendor ID, Device ID, Subsystem Vendor ID and Subsystem ID from OTP before link... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0147, VT-DEV-HIF-0147, VT-HDRV-HIF-0147, VT-FI-HIF-0147 | planned |
| EN-HIF-141 | HIF | MUST | - | HIF MUST follow the transaction rules of §7.2. *Ref:* PCIe Base 4.0 §2; REG EN-REG-010, EN-REG-055,... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0141, VT-DEV-HIF-0141, VT-HDRV-HIF-0141, VT-FI-HIF-0141 | planned |
| EN-HIF-142 | HIF | MUST | - | HIF MUST handle PCIe errors as in §7.3 and report each in AER, the HIF counters and IF-19. *Ref:* REG... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0142, VT-DEV-HIF-0142, VT-HDRV-HIF-0142, VT-FI-HIF-0142 | planned |
| EN-HIF-143 | HIF | MUST | - | The configuration space MUST respond (no CRS) within 100 ms of PERST# deassertion, independent of firmware... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0143, VT-DEV-HIF-0143, VT-HDRV-HIF-0143, VT-FI-HIF-0143 | planned |
| EN-HIF-144 | HIF | MUST | - | D3hot MUST map to the device SLEEP state and L1.2 to link idle (MEM 13 §8.2); PME from D3hot MUST be... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0144, VT-DEV-HIF-0144, VT-HDRV-HIF-0144, VT-FI-HIF-0144 | planned |
| EN-HIF-145 | HIF | MUST | - | With MPS >= 256 B and MRRS >= 512 B the DMA engine MUST sustain, in each direction concurrently, at least... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0145, VT-DEV-HIF-0145, VT-HDRV-HIF-0145, VT-FI-HIF-0145 | planned |
| EN-HIF-180 | HIF | MUST | - | HIF MUST implement DMEM of DMEM_SIZE per the table above, publish the region bases and sizes in REG DMEM_*... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0180, VT-DEV-HIF-0180, VT-HDRV-HIF-0180, VT-FI-HIF-0180 | planned |
| EN-HIF-181 | HIF | MUST | - | A CQE written by HIF into DMEM MUST be updated atomically with respect to host WIN reads of that 32-byte... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0181, VT-DEV-HIF-0181, VT-HDRV-HIF-0181, VT-FI-HIF-0181 | planned |
| EN-HIF-220 | HIF | MUST | - | HIF MUST implement each reset level of the table above within its bound, and after R2 or R3 MUST hold no... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0220, VT-DEV-HIF-0220, VT-HDRV-HIF-0220, VT-FI-HIF-0220 | planned |
| EN-HIF-221 | HIF | MUST | - | After DEV_STATUS.ENABLED reads 0, HIF MUST NOT write host memory or DMEM regions visible to the host.... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0221, VT-DEV-HIF-0221, VT-HDRV-HIF-0221, VT-FI-HIF-0221 | planned |
| EN-HIF-222 | HIF | MUST | - | On quiesce_req HIF MUST complete or abort all DMA, return all cells and credits and raise quiesce_ack... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0222, VT-DEV-HIF-0222, VT-HDRV-HIF-0222, VT-FI-HIF-0222 | planned |
| EN-HIF-182 | HIF | MUST | - | The DMA engine MUST implement the classes and arbitration above; with both C classes backlogged, each MUST... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0182, VT-DEV-HIF-0182, VT-HDRV-HIF-0182, VT-FI-HIF-0182 | planned |
| EN-HIF-183 | HIF | MUST | - | The DMA engine MUST split transfers at 4 KiB host boundaries and at MPS/MRRS, gather host SGLs into PBM... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0183, VT-DEV-HIF-0183, VT-HDRV-HIF-0183, VT-FI-HIF-0183 | planned |
| EN-HIF-260 | HIF | MUST | - | HIF MUST implement both loopbacks of the table above at full DMA bandwidth, with data passing through PBM... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0260, VT-DEV-HIF-0260, VT-HDRV-HIF-0260, VT-FI-HIF-0260 | planned |
| EN-HIF-261 | HIF | MUST | - | Loopbacks MUST be non-security diagnostics available in every lifecycle through MGT / REG (no test-mode... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0261, VT-DEV-HIF-0261, VT-HDRV-HIF-0261, VT-FI-HIF-0261 | planned |
| EN-HIF-262 | HIF | MUST | - | HIF MUST implement DMA error injection as above with access type MG (MEM EN-MEM-030); an injected failure... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0262, VT-DEV-HIF-0262, VT-HDRV-HIF-0262, VT-FI-HIF-0262 | planned |
| EN-HIF-263 | HIF | MUST | - | HIF MUST implement SPI CRC injection as above with access type MG. *Ref:* VER DFT-03n. *Verify:* FI on SPI. | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0263, VT-DEV-HIF-0263, VT-HDRV-HIF-0263, VT-FI-HIF-0263 | planned |
| EN-HIF-300 | HIF | MUST | - | On PCIe builds HIF MUST implement the packet path with the parameters of §11.1, the formats of §11.2 and... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0300, VT-DEV-HIF-0300, VT-HDRV-HIF-0300, VT-FI-HIF-0300 | planned |
| EN-HIF-301 | HIF | MUST | - | TX and RX descriptor chains MUST map to PBM cell chains with no copy beyond the DMA, for any buffer... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0301, VT-DEV-HIF-0301, VT-HDRV-HIF-0301, VT-FI-HIF-0301 | planned |
| EN-HIF-302 | HIF | MUST | - | Checksum insertion and VLAN insertion requested in TX descriptors, and RX checksum status and VLAN strip,... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0302, VT-DEV-HIF-0302, VT-HDRV-HIF-0302, VT-FI-HIF-0302 | planned |
| EN-HIF-303 | HIF | MUST | - | An RX queue without free buffers MUST drop only its own frames, at line rate, and count them; it MUST NOT... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0303, VT-DEV-HIF-0303, VT-HDRV-HIF-0303, VT-FI-HIF-0303 | planned |
| EN-HIF-304 | HIF | MUST | - | The packet path and the socket path MUST use separate queues, separate PBM pools and separate interrupt... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0304, VT-DEV-HIF-0304, VT-HDRV-HIF-0304, VT-FI-HIF-0304 | planned |
| EN-HIF-305 | HIF | MAY | - | With FEAT_TSO, FEAT_RSS or FEAT_LRO, HIF MAY carry the corresponding descriptor fields (MSS, RSS hash, LRO... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0305, VT-DEV-HIF-0305, VT-HDRV-HIF-0305, VT-FI-HIF-0305 | planned |
| EN-HIF-240 | HIF | MUST | - | Every HIF discard MUST increment exactly one reason counter above and be reported on IF-19 rate-limited... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0240, VT-DEV-HIF-0240, VT-HDRV-HIF-0240, VT-FI-HIF-0240 | planned |
| EN-HIF-241 | HIF | MUST | - | HIF counters MUST include, per queue: SQEs fetched, CQEs written, interrupts, stall cycles, bytes in each... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0241, VT-DEV-HIF-0241, VT-HDRV-HIF-0241, VT-FI-HIF-0241 | planned |
| EN-HIF-242 | HIF | MUST | - | Counters MUST be 32-bit saturating read-clear (64-bit for byte counts) and survive R1 and R2. *Ref:* REG... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0242, VT-DEV-HIF-0242, VT-HDRV-HIF-0242, VT-FI-HIF-0242 | planned |
| EN-HIF-245 | HIF | MUST | - | A snapshot (HIF_STATS_SNAP or acct_snap) MUST latch all HIF counters in one cycle. *Ref:* VER DFT-02.... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0245, VT-DEV-HIF-0245, VT-HDRV-HIF-0245, VT-FI-HIF-0245 | planned |
| EN-HIF-246 | HIF | MUST | - | HIF_BUF_HELD MUST equal the PBM cell references HIF holds at every cycle and be 0 after quiesce_ack or R2.... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0246, VT-DEV-HIF-0246, VT-HDRV-HIF-0246, VT-FI-HIF-0246 | planned |
| EN-HIF-280 | HIF | MUST | - | HIF MUST meet the doorbell-to-fetch, CQE-to-interrupt and command-rate targets above. *Verify:* PERF. | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0280, VT-DEV-HIF-0280, VT-HDRV-HIF-0280, VT-FI-HIF-0280 | planned |
| EN-HIF-281 | HIF | MUST | - | The PCIe core MUST run on clk_pcie, the SPI front end on the host SCLK (clk_spi, frame state reset by CS_N... | T, I | BLK, DEV, HDRV, FI | VT-BLK-HIF-0281, VT-DEV-HIF-0281, VT-HDRV-HIF-0281, VT-FI-HIF-0281 | planned |

### A.7 MEM (13-platform.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-MEM-001 | MEM | MUST | - | PBM and PLT capacities MUST be derived from the build parameters N_SOCKETS, N_TLS_SESSIONS, PKT_MEM_SIZE,... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0001, VT-DEV-MEM-0001, VT-FI-MEM-0001, VT-PSI-MEM-0001 | planned |
| EN-MEM-002 | MEM | MUST | - | Every optional feature in this file MUST be gated by a FEAT_ tag from ARCH §2 or by a tag requested in... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0002, VT-DEV-MEM-0002, VT-FI-MEM-0002, VT-PSI-MEM-0002 | planned |
| EN-MEM-020 | MEM | MUST | - | Every HW_STREAM channel of PHY, MAC, HIF, PBM and PLT MUST follow the rules of the table above. *Ref:* IFC... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0020, VT-DEV-MEM-0020, VT-FI-MEM-0020, VT-PSI-MEM-0020 | planned |
| EN-MEM-021 | MEM | MUST | - | A consumer of a channel that IFC credits as "ready" at line rate (IF-03 [retired; read IF-30 rx] rx, IF-16... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0021, VT-DEV-MEM-0021, VT-FI-MEM-0021, VT-PSI-MEM-0021 | planned |
| EN-MEM-022 | MEM | MUST | - | Every flop MUST belong to exactly one clock domain of §6.1 and one reset domain of §7.1, recorded in the... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0022, VT-DEV-MEM-0022, VT-FI-MEM-0022, VT-PSI-MEM-0022 | planned |
| EN-MEM-023 | MEM | MUST | - | Resets MUST be asserted asynchronously and released synchronously to the destination clock through a... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0023, VT-DEV-MEM-0023, VT-FI-MEM-0023, VT-PSI-MEM-0023 | planned |
| EN-MEM-024 | MEM | MUST | - | Clock gating MUST use integrated clock-gating cells controlled by IF-21 clk_en or by block-local idle... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0024, VT-DEV-MEM-0024, VT-FI-MEM-0024, VT-PSI-MEM-0024 | planned |
| EN-MEM-025 | MEM | MUST | - | A single-bit level crossing clock domains MUST pass through a synchronizer of at least 2 flops (3 flops... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0025, VT-DEV-MEM-0025, VT-FI-MEM-0025, VT-PSI-MEM-0025 | planned |
| EN-MEM-026 | MEM | MUST | - | A multi-bit quasi-static bus crossing domains (e.g. IF-01 speed) MUST be sampled only after a synchronized... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0026, VT-DEV-MEM-0026, VT-FI-MEM-0026, VT-PSI-MEM-0026 | planned |
| EN-MEM-027 | MEM | MUST | - | All CSRs MUST be 32-bit, little-endian, naturally aligned and byte-addressed; reserved bits read 0 and... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0027, VT-DEV-MEM-0027, VT-FI-MEM-0027, VT-PSI-MEM-0027 | planned |
| EN-MEM-028 | MEM | MUST | - | Every block window MUST contain an ID/version register at offset 0x000, *_INT_STATUS and *_INT_MASK if the... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0028, VT-DEV-MEM-0028, VT-FI-MEM-0028, VT-PSI-MEM-0028 | planned |
| EN-MEM-029 | MEM | MUST | - | Interrupt cause bits MUST set on the event edge regardless of mask; the IF-26 request line MUST equal... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0029, VT-DEV-MEM-0029, VT-FI-MEM-0029, VT-PSI-MEM-0029 | planned |
| EN-MEM-030 | MEM | MUST | - | Every CSR field that scales or warps time, injects a fault that could expose key material or plaintext... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0030, VT-DEV-MEM-0030, VT-FI-MEM-0030, VT-PSI-MEM-0030 | planned |
| EN-MEM-060 | MEM | MUST | - | PBM MUST implement the IF-16 operations, semantics and error codes of the tables above for every port,... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0060, VT-DEV-MEM-0060, VT-FI-MEM-0060, VT-PSI-MEM-0060 | planned |
| EN-MEM-061 | MEM | MUST | - | PBM MUST check the generation of every BufHandle and QuotaId in every op and MUST reject a mismatch with... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0061, VT-DEV-MEM-0061, VT-FI-MEM-0061, VT-PSI-MEM-0061 | planned |
| EN-MEM-062 | MEM | MUST | - | Responses on rsp, wrsp and rd MUST return in request order per port. On one port a read after a write to... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0062, VT-DEV-MEM-0062, VT-FI-MEM-0062, VT-PSI-MEM-0062 | planned |
| EN-MEM-063 | MEM | MUST | - | pressure[p] MUST be recomputed from the thresholds of §5.4 within 4 cycles of any occupancy change of pool... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0063, VT-DEV-MEM-0063, VT-FI-MEM-0063, VT-PSI-MEM-0063 | planned |
| EN-MEM-064 | MEM | MUST | - | alloc MUST never grant cells from another account's reservation, and a successful reserve MUST guarantee... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0064, VT-DEV-MEM-0064, VT-FI-MEM-0064, VT-PSI-MEM-0064 | planned |
| EN-MEM-130 | MEM | MUST | - | PLT MUST provide at least TMR_CAP concurrently armed timers (ARCH EN-ARCH-023: sum of the per-consumer... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0130, VT-DEV-MEM-0130, VT-FI-MEM-0130, VT-PSI-MEM-0130 | planned |
| EN-MEM-131 | MEM | MUST | - | An armed timer MUST fire no earlier than expiry_us after arm and no later than expiry_us + 20 µs + 4 ns x... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0131, VT-DEV-MEM-0131, VT-FI-MEM-0131, VT-PSI-MEM-0131 | planned |
| EN-MEM-132 | MEM | MUST | - | arm MUST return ST_LIMIT and report it on IF-19 when no timer entry is free (a consumer budget defect,... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0132, VT-DEV-MEM-0132, VT-FI-MEM-0132, VT-PSI-MEM-0132 | planned |
| EN-MEM-133 | MEM | MUST | - | now() MUST be monotonic non-decreasing across all power states except POR and MUST derive from time_ns;... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0133, VT-DEV-MEM-0133, VT-FI-MEM-0133, VT-PSI-MEM-0133 | planned |
| EN-MEM-134 | MEM | MUST | - | utc_now MUST return trusted = false until utc_set is called with a trusted source after the last POR, and... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0134, VT-DEV-MEM-0134, VT-FI-MEM-0134, VT-PSI-MEM-0134 | planned |
| EN-MEM-360 | MEM | MUST | - | The CSR fabric MUST implement the item table above, complete every access exactly once with the status... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0360, VT-DEV-MEM-0360, VT-FI-MEM-0360, VT-PSI-MEM-0360 | planned |
| EN-MEM-361 | MEM | MUST | - | A HOST-master access to a window whose HOST_EN = 0, or a DBG-master access while test_mode_en = 0, MUST... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0361, VT-DEV-MEM-0361, VT-FI-MEM-0361, VT-PSI-MEM-0361 | planned |
| EN-MEM-362 | MEM | MUST | - | Uncontended CSR read latency from master request to response MUST be <= 16 clk_core cycles for PLT, PBM,... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0362, VT-DEV-MEM-0362, VT-FI-MEM-0362, VT-PSI-MEM-0362 | planned |
| EN-MEM-190 | MEM | MUST | - | Every block that holds state across transactions MUST implement quiesce_req / quiesce_ack and MUST raise... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0190, VT-DEV-MEM-0190, VT-FI-MEM-0190, VT-PSI-MEM-0190 | planned |
| EN-MEM-191 | MEM | MUST | - | PLT MUST NOT assert a block's reset or remove its power before quiesce_ack, except on POR, on watchdog... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0191, VT-DEV-MEM-0191, VT-FI-MEM-0191, VT-PSI-MEM-0191 | planned |
| EN-MEM-330 | MEM | MUST | - | PLT MUST enforce a per-partition access-control list (consumer x {read, write, erase}) on every IF-24 op... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0330, VT-DEV-MEM-0330, VT-FI-MEM-0330, VT-PSI-MEM-0330 | planned |
| EN-MEM-331 | MEM | MUST | - | write and erase MUST return ST_INVAL for ranges not aligned to the page / erase unit or beyond the... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0331, VT-DEV-MEM-0331, VT-FI-MEM-0331, VT-PSI-MEM-0331 | planned |
| EN-MEM-250 | MEM | MUST | - | The interrupt controller MUST support at least 64 level-sensitive sources (source numbers in §9.4), 8... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0250, VT-DEV-MEM-0250, VT-FI-MEM-0250, VT-PSI-MEM-0250 | planned |
| EN-MEM-251 | MEM | MUST | - | Interrupt latency from irq_req assertion to the first instruction of the handler MUST be <= 100 clk_cpu... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0251, VT-DEV-MEM-0251, VT-FI-MEM-0251, VT-PSI-MEM-0251 | planned |
| EN-MEM-332 | MEM | MUST | - | PLT MUST provide 2 I2C master buses (bus 0 = SFP, bus 1 = board) at 100 kHz and 400 kHz, serialize xfer... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0332, VT-DEV-MEM-0332, VT-FI-MEM-0332, VT-PSI-MEM-0332 | planned |
| EN-MEM-080 | MEM | MUST | - | PBM MUST be parameterized by PKT_MEM_SIZE and support at least the sizes of the table above, with cell... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0080, VT-DEV-MEM-0080, VT-FI-MEM-0080, VT-PSI-MEM-0080 | planned |
| EN-MEM-065 | MEM | MUST | - | The CMR MUST be a separate SECDED-protected SRAM of N_CELLS entries with the layout above, readable by... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0065, VT-DEV-MEM-0065, VT-FI-MEM-0065, VT-PSI-MEM-0065 | planned |
| EN-MEM-066 | MEM | MUST | - | After reset release PBM MUST zero the packet SRAM, initialize the CMR (all cells free, GEN = 0, free list... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0066, VT-DEV-MEM-0066, VT-FI-MEM-0066, VT-PSI-MEM-0066 | planned |
| EN-MEM-067 | MEM | MUST | - | The provisioned PKT_MEM_SIZE of every build configuration MUST be >= the ARCH §7.6 result for that... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0067, VT-DEV-MEM-0067, VT-FI-MEM-0067, VT-PSI-MEM-0067 | planned |
| EN-MEM-068 | MEM | MUST | - | Pool quotas MUST be set at reset from the build-time formulas above; MGT MAY change the RX_INGRESS, TX,... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0068, VT-DEV-MEM-0068, VT-FI-MEM-0068, VT-PSI-MEM-0068 | planned |
| EN-MEM-069 | MEM | MUST | - | Allocation from the CTRL pool MUST succeed while any CTRL cell is free, regardless of the pressure of... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0069, VT-DEV-MEM-0069, VT-FI-MEM-0069, VT-PSI-MEM-0069 | planned |
| EN-MEM-070 | MEM | MUST | - | A cell freed back to a pool MUST be credited first to the account it was charged to, then to the pool's... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0070, VT-DEV-MEM-0070, VT-FI-MEM-0070, VT-PSI-MEM-0070 | planned |
| EN-MEM-071 | MEM | MUST | - | Every PBM data port MUST accept chains of any length up to ALLOC_MAX / CELL_SIZE + 1 cells with arbitrary... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0071, VT-DEV-MEM-0071, VT-FI-MEM-0071, VT-PSI-MEM-0071 | planned |
| EN-MEM-072 | MEM | MUST | - | The prefetch FIFOs MUST let MAC RX write a minimum-size frame every 64 B-time at line rate with no alloc... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0072, VT-DEV-MEM-0072, VT-FI-MEM-0072, VT-PSI-MEM-0072 | planned |
| EN-MEM-073 | MEM | MUST | - | Packet SRAM words MUST be SECDED protected (128 + 9); single-bit errors MUST be corrected on read and... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0073, VT-DEV-MEM-0073, VT-FI-MEM-0073, VT-PSI-MEM-0073 | planned |
| EN-MEM-074 | MEM | MUST | - | A patrol scrubber MUST read every packet SRAM and CMR word at least once per 24 h (default period: one... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0074, VT-DEV-MEM-0074, VT-FI-MEM-0074, VT-PSI-MEM-0074 | planned |
| EN-MEM-075 | MEM | MUST | - | A poisoned cell MUST NOT return to the free list; on its last free it moves to the quarantine list... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0075, VT-DEV-MEM-0075, VT-FI-MEM-0075, VT-PSI-MEM-0075 | planned |
| EN-MEM-076 | MEM | MUST | - | Each class-0 and class-1 port MUST receive its §4.1 bandwidth guarantee, and the §4.1 maximum ready stall,... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0076, VT-DEV-MEM-0076, VT-FI-MEM-0076, VT-PSI-MEM-0076 | planned |
| EN-MEM-077 | MEM | MUST | - | PBM MUST provide the account counters, the acct_snap snapshot and the census walk above, all readable... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0077, VT-DEV-MEM-0077, VT-FI-MEM-0077, VT-PSI-MEM-0077 | planned |
| EN-MEM-078 | MEM | MUST | - | After a block reset that followed a successful quiesce, the census MUST show zero cells held by that... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0078, VT-DEV-MEM-0078, VT-FI-MEM-0078, VT-PSI-MEM-0078 | planned |
| EN-MEM-079 | MEM | MUST | - | An uncorrectable CMR error MUST put PBM in P_FAULT and raise IF-19 FATAL with PBM_EVT_CMR_UE, because... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0079, VT-DEV-MEM-0079, VT-FI-MEM-0079, VT-PSI-MEM-0079 | planned |
| EN-MEM-160 | MEM | MUST | - | PLT MUST generate the clocks of the table above with the stated frequencies and sources, and MUST hold... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0160, VT-DEV-MEM-0160, VT-FI-MEM-0160, VT-PSI-MEM-0160 | planned |
| EN-MEM-161 | MEM | MUST | - | PLL lock loss MUST gate the affected clocks within 1 µs, raise PLT_INT_STATUS.PLL_UNLOCK, and trigger a... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0161, VT-DEV-MEM-0161, VT-FI-MEM-0161, VT-PSI-MEM-0161 | planned |
| EN-MEM-162 | MEM | MUST | - | Every crossing MUST use one of the mechanisms above and be listed in the owning block's CDC table; CDC... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0162, VT-DEV-MEM-0162, VT-FI-MEM-0162, VT-PSI-MEM-0162 | planned |
| EN-MEM-192 | MEM | MUST | - | Before fw_release, PLT MUST hold every block except BOOT, PLT, CRY, KEY, PBM (init only, no port enabled)... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0192, VT-DEV-MEM-0192, VT-FI-MEM-0192, VT-PSI-MEM-0192 | planned |
| EN-MEM-193 | MEM | MUST | - | Device-level recovery bounds MUST be: POR to READY <= 350 ms; warm reset request to READY <= 400 ms;... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0193, VT-DEV-MEM-0193, VT-FI-MEM-0193, VT-PSI-MEM-0193 | planned |
| EN-MEM-194 | MEM | MUST | - | The reason for the last reset (POR, BOR, pin, watchdog, firmware, host R2/R3, fatal) MUST be recorded in... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0194, VT-DEV-MEM-0194, VT-FI-MEM-0194, VT-PSI-MEM-0194 | planned |
| EN-MEM-220 | MEM | MUST | - | PLT MUST implement the power states, retention scope and wake latencies of §8.2, and MUST enter SLEEP only... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0220, VT-DEV-MEM-0220, VT-FI-MEM-0220, VT-PSI-MEM-0220 | planned |
| EN-MEM-221 | MEM | MUST | - | PD_HOSTIF PCIe logic MUST be powered off when HOST_SEL selects SPI or QSPI, and the device MUST be fully... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0221, VT-DEV-MEM-0221, VT-FI-MEM-0221, VT-PSI-MEM-0221, VT-HDRV-VER-0131 | planned (EN-VER-131, PKG-SPI) |
| EN-MEM-252 | MEM | MUST | - | DTCM_SIZE MUST be at least the §9.3 total for the build plus 10 %, and the budget MUST include... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0252, VT-DEV-MEM-0252, VT-FI-MEM-0252, VT-PSI-MEM-0252 | planned |
| EN-MEM-253 | MEM | MUST | - | ITCM, DTCM and IPC SRAM MUST be SECDED protected; a correctable error is corrected and counted, an... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0253, VT-DEV-MEM-0253, VT-FI-MEM-0253, VT-PSI-MEM-0253 | planned |
| EN-MEM-254 | MEM | MUST | - | The IPC ring engine MUST implement the ring and slot format above, preserve order per ring, and never... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0254, VT-DEV-MEM-0254, VT-FI-MEM-0254, VT-PSI-MEM-0254 | planned |
| EN-MEM-255 | MEM | MUST | - | The firmware runtime MUST meet the rules of the table above; every FW_MSG queue and ring MUST be... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0255, VT-DEV-MEM-0255, VT-FI-MEM-0255, VT-PSI-MEM-0255 | planned |
| EN-MEM-256 | MEM | SHOULD | - | Firmware tasks that parse network input (NET, TLS handshake, X.509) SHOULD run in U-mode with PMP... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0256, VT-DEV-MEM-0256, VT-FI-MEM-0256, VT-PSI-MEM-0256 | planned |
| EN-MEM-257 | MEM | MUST | - | Watchdog expiry or any IF-19 FATAL MUST freeze the crash record before reset, and the record MUST be... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0257, VT-DEV-MEM-0257, VT-FI-MEM-0257, VT-PSI-MEM-0257 | planned |
| EN-MEM-258 | MEM | MUST | - | The watchdog MUST NOT be disabled by firmware after fw_release except while DBG_EN = 1 and the CPU is... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0258, VT-DEV-MEM-0258, VT-FI-MEM-0258, VT-PSI-MEM-0258 | planned |
| EN-MEM-300 | MEM | MUST | - | PLT MUST latch and resolve the straps per §10.1 at every POR (not at warm reset), expose pins, OTP value... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0300, VT-DEV-MEM-0300, VT-FI-MEM-0300, VT-PSI-MEM-0300, VT-HDRV-VER-0131 | planned (EN-VER-131, PKG-SPI) |
| EN-MEM-301 | MEM | MUST | - | BOOT_SRC = host-load MUST be ignored unless the lifecycle state is RAW or TEST. *Ref:* SEC 31 §8.... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0301, VT-DEV-MEM-0301, VT-FI-MEM-0301, VT-PSI-MEM-0301 | planned |
| EN-MEM-302 | MEM | MUST | - | On fw_release PLT MUST, in this order and before releasing any further reset: set the ITCM write lock,... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0302, VT-DEV-MEM-0302, VT-FI-MEM-0302, VT-PSI-MEM-0302 | planned |
| EN-MEM-303 | MEM | MUST | - | PLT MUST ignore fw_release unless the boot-complete latch is set, and MUST record in PLT_BOOT_STATUS the... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0303, VT-DEV-MEM-0303, VT-FI-MEM-0303, VT-PSI-MEM-0303 | planned |
| EN-MEM-135 | MEM | MUST | - | tm_scale, tm_warp and tm_freeze MUST return ST_PERM with no effect unless test_mode_en = 1 (§15.1), and... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0135, VT-DEV-MEM-0135, VT-FI-MEM-0135, VT-PSI-MEM-0135 | planned |
| EN-MEM-136 | MEM | MUST | - | When test_mode_en falls, PLT MUST restore scale 1/1 and unfreeze, keep virtual time monotonic (no backward... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0136, VT-DEV-MEM-0136, VT-FI-MEM-0136, VT-PSI-MEM-0136 | planned |
| EN-MEM-333 | MEM | MUST | - | The flash controller MUST support the device class, bus modes and partition table above and MUST assert... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0333, VT-DEV-MEM-0333, VT-FI-MEM-0333, VT-PSI-MEM-0333 | planned |
| EN-MEM-400 | MEM | MUST | - | PBM MUST sustain one beat per cycle per active port for up to 8 concurrent streaming ports at clk_core =... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0400, VT-DEV-MEM-0400, VT-FI-MEM-0400, VT-PSI-MEM-0400 | planned |
| EN-MEM-401 | MEM | MUST | - | Uncontended PBM latencies MUST be <= 8 cycles for alloc, 4 cycles per cell for free and 24 cycles to the... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0401, VT-DEV-MEM-0401, VT-FI-MEM-0401, VT-PSI-MEM-0401 | planned |
| EN-MEM-420 | MEM | MUST | - | PLT MUST derive test_mode_en, DBG_EN and scan_allowed exactly as in the table above, in hardware; firmware... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0420, VT-DEV-MEM-0420, VT-FI-MEM-0420, VT-PSI-MEM-0420 | planned |
| EN-MEM-421 | MEM | MUST | - | test_mode_en, DBG_EN, taint and the effective lifecycle MUST be readable in PLT_LC_STATUS and forwarded to... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0421, VT-DEV-MEM-0421, VT-FI-MEM-0421, VT-PSI-MEM-0421 | planned |
| EN-MEM-422 | MEM | MUST | - | When test_mode_en falls (lifecycle exit, SEC exit procedure or POR), every block MUST return all TM fields... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0422, VT-DEV-MEM-0422, VT-FI-MEM-0422, VT-PSI-MEM-0422 | planned |
| EN-MEM-423 | MEM | MUST | - | Entering scan mode MUST assert the KEY/CRY zeroize request and reset key-holding flops before the first... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0423, VT-DEV-MEM-0423, VT-FI-MEM-0423, VT-PSI-MEM-0423 | planned |
| EN-MEM-424 | MEM | MUST | - | PBM MUST implement PBM_ALLOC_FAIL_INJ as above with access type MG; injected failures MUST be... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0424, VT-DEV-MEM-0424, VT-FI-MEM-0424, VT-PSI-MEM-0424 | planned |
| EN-MEM-425 | MEM | MUST | - | The packet SRAM and the CMR MUST support single- and double-bit error injection through PBM_ERR_INJ with... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0425, VT-DEV-MEM-0425, VT-FI-MEM-0425, VT-PSI-MEM-0425 | planned |
| EN-MEM-435 | MEM | MUST | - | ITCM, DTCM, IPC SRAM and the timer RAM MUST support single- and double-bit error injection through... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0435, VT-DEV-MEM-0435, VT-FI-MEM-0435, VT-PSI-MEM-0435 | planned |
| EN-MEM-426 | MEM | MUST | - | PLT MUST provide a 16 KiB on-chip trace buffer for IF-20 records with the IF-19 timestamp base (time_ns),... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0426, VT-DEV-MEM-0426, VT-FI-MEM-0426, VT-PSI-MEM-0426 | planned |
| EN-MEM-427 | MEM | MUST | - | At every POR and warm reset, before fw_release, PLT MUST run MBIST (March C-, plus retention test in... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0427, VT-DEV-MEM-0427, VT-FI-MEM-0427, VT-PSI-MEM-0427 | planned |
| EN-MEM-428 | MEM | MUST | - | Boot MBIST MUST complete within 20 ms (all instances in parallel per bank group). *Ref:* EN-MEM-193.... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0428, VT-DEV-MEM-0428, VT-FI-MEM-0428, VT-PSI-MEM-0428 | planned |
| EN-MEM-434 | MEM | MUST | - | On silicon the OTP emulation shadow MUST be usable only while the fused lifecycle is TEST and test_mode_en... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0434, VT-DEV-MEM-0434, VT-FI-MEM-0434, VT-PSI-MEM-0434 | planned |
| EN-MEM-429 | MEM | MUST | - | The device MUST implement the TAP and boundary scan of the table above; TAP debug, scan, MBIST-manual and... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0429, VT-DEV-MEM-0429, VT-FI-MEM-0429, VT-PSI-MEM-0429 | planned |
| EN-MEM-430 | MEM | MUST | - | Scan insertion MUST meet the stated ATPG coverage targets. *Ref:* VER OI-VER-25 (closed: Hardware Engineer... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0430, VT-DEV-MEM-0430, VT-FI-MEM-0430, VT-PSI-MEM-0430 | planned |
| EN-MEM-431 | MEM | MUST | - | CLK_OBS MUST output only while scan_allowed = 1 and PLT_CLK_CFG.CLK_OBS_EN = 1, and MUST drive low... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0431, VT-DEV-MEM-0431, VT-FI-MEM-0431, VT-PSI-MEM-0431 | planned |
| EN-MEM-432 | MEM | MUST | - | The production test flow of the table above MUST be supported by on-die hooks without firmware, except the... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0432, VT-DEV-MEM-0432, VT-FI-MEM-0432, VT-PSI-MEM-0432 | planned |
| EN-MEM-433 | MEM | MUST | - | PLT_BUILD_CFG, PLT_BUILD_SIZES, PLT_BUILD_SIZES2 and PLT_BUILD_MEM MUST reflect the build configuration... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0433, VT-DEV-MEM-0433, VT-FI-MEM-0433, VT-PSI-MEM-0433 | planned |
| EN-MEM-380 | MEM | MUST | - | Every drop point in PBM, PLT, PHY, MAC and HIF MUST count drops per reason with the 16-bit code format... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0380, VT-DEV-MEM-0380, VT-FI-MEM-0380, VT-PSI-MEM-0380 | planned |
| EN-MEM-381 | MEM | MUST | - | Drop counters MUST be 32-bit, saturating, read-clear, and never reset by link reset; they reset on POR,... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0381, VT-DEV-MEM-0381, VT-FI-MEM-0381, VT-PSI-MEM-0381 | planned |
| EN-MEM-382 | MEM | MUST | - | Each error in the table MUST produce the stated action and report, and every report MUST name the block... | T, I, A | BLK, DEV, FI, PSI | VT-BLK-MEM-0382, VT-DEV-MEM-0382, VT-FI-MEM-0382, VT-PSI-MEM-0382 | planned |

### A.8 L3 (20-network-layer.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-L3-030 | NET | MUST | - | IPsec is out of scope for v1 (Project Lead ruling OI-L3-09, 2026-12-04). L3 MUST NOT implement the IPsec... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0030, VT-CONF-L3-0030 | planned |
| EN-L3-001 | NET | MUST | - | L3 MUST behave as a host per RFC 1122 and RFC 8504 and MUST NOT forward datagrams that are not addressed... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0001, VT-CONF-L3-0001 | planned |
| EN-L3-002 | NET | MUST | - | L3 MUST support IPv4 and IPv6 simultaneously (dual stack) on every logical interface, with each family... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0002, VT-CONF-L3-0002 | planned |
| EN-L3-003 | NET | MUST | - | NET MUST keep addresses, neighbor entries, routes, destination-cache entries and DHCPv4/DHCPv6/SLAAC state... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0003, VT-CONF-L3-0003 | planned (TF-L3-01 resolved) |
| EN-L3-010 | NET | MUST | - | NET MUST keep IF-30 rx ready asserted at line rate in steady state; frames NET cannot process for lack of... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0010, VT-CONF-L3-0010 | planned |
| EN-L3-011 | NET | MUST | - | NET MUST demultiplex RxFrameDesc by ethertype: 0x0800 IPv4 (§4), 0x86DD IPv6 (§6), 0x0806 ARP (§7.3);... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0011, VT-CONF-L3-0011 | planned |
| EN-L3-012 | NET | MUST | - | NET MUST send ARP, ND, MLD/IGMP, ICMP and DHCP frames on the IF-30 ctrl TX queue and transport-originated... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0012, VT-CONF-L3-0012 | planned |
| EN-L3-004 | NET | MUST | - | NET MUST maintain a reference count per multicast MAC address per LIF and call IF-30 filter_set/filter_clr... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0004, VT-CONF-L3-0004 | planned |
| EN-L3-005 | NET | MUST | - | On IF-30 link_event(DOWN), NET MUST stop transmitting on that LIF and mark all its neighbor entries STALE;... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0005, VT-CONF-L3-0005 | planned |
| EN-L3-013 | NET | MUST | - | NET MUST set TxFrameDesc.flags checksum-offload only for checksums NET or XPT delegates and MUST set... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0013, VT-CONF-L3-0013 | planned |
| EN-L3-020 | NET | MUST | - | NET MUST deliver to XPT on IF-04 rx only TCP (6) and UDP (17) datagrams that passed L3 validation, with... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0020, VT-CONF-L3-0020 | planned |
| EN-L3-006 | NET | MUST | - | An IF-04 tx descriptor for an IPv6 destination, or an IPv4 destination with df set, whose datagram exceeds... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0006, VT-CONF-L3-0006 | planned |
| EN-L3-007 | NET | MUST | - | If neighbor resolution is pending, NET MUST hold the datagram in the neighbor entry's bounded hold queue... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0007, VT-CONF-L3-0007 | planned |
| EN-L3-008 | NET | MUST | - | NET MUST honour the traffic class, ECN, hop limit and flow label supplied by XPT in L4TxDesc (0 = NET... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0008, VT-CONF-L3-0008 | planned |
| EN-L3-009 | NET | MUST | - | NET MUST deliver ICMP errors that quote a TCP or UDP datagram sent by this host as IF-04 icmp_ind,... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0009, VT-CONF-L3-0009 | planned |
| EN-L3-021 | NET | MUST | - | IF-04 route_query MUST return within a bounded latency (ctx any, RTL lookup <= 1 us target, TBD with HW)... | A, BLK | STA, BLK | VA-L3-0021, VT-BLK-L3-0021 | planned (BLK P-SIM timing + A; not a wire CONF test; VT-BLK-L3-0021) |
| EN-L3-022 | NET | MUST | - | NET MUST raise IF-04 addr_event for every address state change that affects XPT (ADDED when usable,... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0022, VT-CONF-L3-0022 | planned |
| EN-L3-023 | NET | MUST | - | IF-04 nbr_confirm MUST be accepted at any rate and coalesced by NET (EN-TCP-004 rate-limits on the... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0023, VT-CONF-L3-0023 | planned |
| EN-L3-024 | NET | MUST | - | TX descriptors with ctrl_class (ACK, RST, SYN-ACK from XPT) MUST NOT be blocked by data class backlog.... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0024, VT-CONF-L3-0024 | planned |
| EN-L3-025 | NET | MUST | - | IF-05 resolve MUST accept a requester-supplied JobTag, MUST complete with exactly one response per request... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0025, VT-CONF-L3-0025 | planned |
| EN-L3-026 | NET | MUST | - | IF-06 addr_change MUST report tentative, preferred, deprecated, dad_failed and lease_lost transitions for... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0026, VT-CONF-L3-0026 | planned |
| EN-L3-027 | NET | MUST | - | NET MUST NOT require more than L3.TMR_MAX = 16 + 4 x L3.LIF_MAX concurrently armed IF-17 timers (20 at the... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0027, VT-CONF-L3-0027 | planned |
| EN-L3-028 | NET | MUST | - | NET MUST emit IF-20 trace records for transactions on the interfaces it owns and MUST NOT include payload... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0028, VT-CONF-L3-0028 | planned |
| EN-L3-029 | NET | MUST | - | On IF-21 quiesce_req, NET MUST stop accepting IF-04 tx and IF-05/06 ops (completing outstanding ones with... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-L3-0029, VT-CONF-L3-0029 | planned |
| EN-L3-050 | NET | MUST | - | L3 MUST validate version, IHL, header checksum and total length of every IPv4 datagram and silently... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0050 | planned |
| EN-L3-051 | NET | MUST | - | L3 MUST accept datagrams addressed to: any of its IPv4 unicast addresses on the receiving LIF (strong host... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0051 | planned |
| EN-L3-052 | NET | MUST | - | Datagrams whose protocol number is unsupported and whose destination is unicast MUST elicit ICMP... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0052 | planned |
| EN-L3-053 | NET | MUST | - | L3 MUST NOT discard a datagram solely because its TTL is 0 or 1 when it is addressed to this host. *Ref:*... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0053 | planned |
| EN-L3-054 | NET | MUST | - | L3 MUST ignore the TOS field on receive except to pass it (with ECN bits) to transport. *Ref:* RFC 1122... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0054 | planned |
| EN-L3-055 | NET | MUST | - | L3 MUST silently discard datagrams whose source address is 0.0.0.0 (except DHCP/IGMP cases explicitly... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0055 | planned |
| EN-L3-060 | NET | MUST | - | L3 MUST set IPv4 Version=4, IHL, Total Length, Identification, flags, TTL, Protocol, header checksum, and... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0060 | planned |
| EN-L3-061 | NET | MUST | - | Default TTL MUST be configurable (L3.IPV4_TTL, default 64) and MUST NOT be 0. *Ref:* RFC 1122 §3.2.1.7;... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0061 | planned |
| EN-L3-062 | NET | MUST | - | For IPv4 datagrams sent with DF=0, NET MUST NOT repeat an Identification value for the same (src, dst,... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0062 | planned (TF-L3-03 resolved; IPV4_MDL_S=120 s) |
| EN-L3-067 | NET | SHOULD | - | When DF=0 datagrams to one (src, dst, protocol) exceed 65,535 per L3.IPV4_MDL_S, NET SHOULD count the... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0067 | planned |
| EN-L3-063 | NET | MUST | - | NET MUST set DF=1 on all TCP segments and on UDP datagrams that fit the destination-cache PMTU (atomic... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0063 | planned |
| EN-L3-064 | NET | MUST | - | The source address of an outgoing datagram MUST be one of the host's addresses on the outgoing LIF (or... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0064 | planned |
| EN-L3-065 | NET | MUST | - | L3 MUST NOT transmit datagrams with a source of 127/8 on the wire and MUST loop back locally-addressed... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0065 | planned |
| EN-L3-066 | NET | SHOULD | - | Locally sent broadcast and multicast datagrams SHOULD be looped back to matching local sockets when the... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0066 | planned |
| EN-L3-070 | NET | MUST | - | L3 MUST parse all IPv4 options on receive, skipping unknown options by their length field, and MUST... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0070 | planned |
| EN-L3-071 | NET | MUST | - | Unknown options MUST be ignored silently. *Ref:* RFC 1122 §3.2.1.8. *Verify:* T (CONF, TOPO-1, CS-IPV4);... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0071 | planned |
| EN-L3-072 | NET | MUST | - | Datagrams carrying Loose or Strict Source Route options addressed to this host MUST be discarded... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0072 | planned |
| EN-L3-073 | NET | SHOULD | - | Record Route and Timestamp options SHOULD be accepted and ignored (no processing as a host endpoint).... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0073 | planned |
| EN-L3-074 | NET | MUST | - | Router Alert (option 148) MUST be accepted; L3 sends it only on IGMP messages. *Ref:* RFC 2113; RFC 3376... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0074 | planned |
| EN-L3-075 | NET | MUST | - | Except Router Alert on IGMP, L3 MUST NOT originate IPv4 options. The socket API MAY expose setting options... | T (TOPO-1-PCIE) | CONF | VT-CONF-L3-0075 | planned |
| EN-L3-100 | NET | MUST | - | L3 MUST support reassembly of datagrams up to at least 576 bytes (IPv4) and 1500 bytes (IPv6); the... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0100, VT-FI-L3-0100 | planned |
| EN-L3-101 | NET | MUST | - | A reassembly context is keyed by (src, dst, protocol, ID) for IPv4 and (src, dst, ID) for IPv6, plus LIF.... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0101, VT-FI-L3-0101 | planned |
| EN-L3-102 | NET | MUST | - | Any fragment that overlaps a previously received fragment of the same datagram (other than an exact... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0102, VT-FI-L3-0102 | planned |
| EN-L3-103 | NET | MUST | - | IPv6: if the first fragment does not contain the full IPv6 header chain through the upper-layer header,... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0103, VT-FI-L3-0103 | planned |
| EN-L3-104 | NET | MUST | - | IPv6 "atomic fragments" (Fragment header with offset 0 and M=0) MUST be processed in isolation without... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0104, VT-FI-L3-0104 | planned |
| EN-L3-105 | NET | MUST | - | If reassembly is not completed within the timeout, the context MUST be freed; if the first fragment... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0105, VT-FI-L3-0105 | planned |
| EN-L3-106 | NET | MUST | - | Reassembly resources MUST be bounded by L3.REASM_CTX_MAX concurrent contexts (default 8, range 1-64) and... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0106, VT-FI-L3-0106 | planned (TF-L3-02 resolved; REASM_BYTES_MAX=32 KiB) |
| EN-L3-111 | NET | MUST | - | Under REASM-pool pressure (occupancy at L3.REASM_BYTES_MAX, or a PBM REASM/IF-16 pressure indication) NET... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0111, VT-FI-L3-0111 | planned |
| EN-L3-107 | NET | MUST | - | Fragments with a non-final fragment payload that is not a multiple of 8, or whose offset+length exceeds... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0107, VT-FI-L3-0107 | planned |
| EN-L3-108 | NET | MUST | - | IPv6 and IPv4 tiny fragments: a fragmented IPv4 datagram whose first fragment does not contain the... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0108, VT-FI-L3-0108 | planned |
| EN-L3-109 | NET | MUST | - | Source fragmentation (UDP only, when frag_allow) MUST produce fragments no larger than the... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0109, VT-FI-L3-0109 | planned |
| EN-L3-110 | NET | MUST | - | L3 MUST NOT generate IPv6 atomic fragments in response to a PTB with MTU < 1280; it MUST instead use 1280... | T, FI (TOPO-1) | CONF, FI | VT-CONF-L3-0110, VT-FI-L3-0110 | planned |
| EN-L3-130 | NET | MUST | - | L3 MUST validate version and payload length and MUST discard IPv6 packets whose Payload Length exceeds the... | T (TOPO-1) | CONF | VT-CONF-L3-0130 | planned |
| EN-L3-131 | NET | MUST | - | Extension headers MUST be processed strictly in the order they appear. A Hop-by-Hop Options header... | T (TOPO-1) | CONF | VT-CONF-L3-0131 | planned |
| EN-L3-132 | NET | MUST | - | Options in HBH and Destination Options headers MUST be processed per the two high-order bits of the option... | T (TOPO-1) | CONF | VT-CONF-L3-0132 | planned |
| EN-L3-133 | NET | MUST | - | Routing header: if Segments Left = 0, ignore it and continue. If Segments Left != 0 and the type is 0 or... | T (TOPO-1) | CONF | VT-CONF-L3-0133 | planned |
| EN-L3-134 | NET | MUST | - | Unrecognized Next Header values (including ESP/AH, IPsec being out of v1, EN-L3-030) MUST elicit ICMPv6... | T (TOPO-1) | CONF | VT-CONF-L3-0134 | planned |
| EN-L3-135 | NET | MUST | - | To bound processing, the total extension-header chain length MUST be limited by L3.IPV6_EH_CHAIN_MAX... | T (TOPO-1) | CONF | VT-CONF-L3-0135 | planned |
| EN-L3-136 | NET | MUST | - | L3 MUST NOT originate extension headers other than Fragment (EN-L3-109) and the HBH Router Alert option on... | T (TOPO-1) | CONF | VT-CONF-L3-0136 | planned |
| EN-L3-140 | NET | MUST | - | Default Hop Limit is L3.IPV6_HLIM (default 64), overridden by a non-zero Cur Hop Limit from RAs. ND and... | T (TOPO-1) | CONF | VT-CONF-L3-0140 | planned |
| EN-L3-141 | NET | SHOULD | - | The Flow Label SHOULD be set per transport flow from a keyed hash of (src, dst, proto, ports), non-zero,... | T (TOPO-1) | CONF | VT-CONF-L3-0141 | planned |
| EN-L3-142 | NET | MUST | - | L3 MUST support the address types of RFC 4291: link-local (fe80::/10, one per LIF, always), global... | T (TOPO-1) | CONF | VT-CONF-L3-0142 | planned |
| EN-L3-143 | NET | MUST | - | Interface identifiers for SLAAC global and link-local addresses MUST, by default, be generated per RFC... | T (TOPO-1) | CONF | VT-CONF-L3-0143 | planned |
| EN-L3-144 | NET | MAY | - | Temporary addresses MAY be supported (L3.IPV6_TEMPADDR, default off); when enabled, generation and... | T (TOPO-1) | CONF | VT-CONF-L3-0144 | planned |
| EN-L3-145 | NET | MUST | - | Link-local destinations without a zone MUST be rejected by IF-04 tx/route_query unless only one LIF... | T (TOPO-1) | CONF | VT-CONF-L3-0145 | planned |
| EN-L3-150 | NET | MUST | - | L3 MUST implement the MLDv2 host side for all groups it joins, including solicited-node groups , and MUST... | T (TOPO-1) | CONF | VT-CONF-L3-0150 | planned |
| EN-L3-151 | NET | MUST | - | MLD reports MUST be sent from the link-local address with Hop Limit 1 and a Router Alert option; if no... | T (TOPO-1) | CONF | VT-CONF-L3-0151 | planned |
| EN-L3-152 | NET | SHOULD | - | IGMPv3 host side (with IGMPv2/v1 compatibility) SHOULD be implemented for IPv4 multicast sockets... | T (TOPO-1) | CONF | VT-CONF-L3-0152 | planned |
| EN-L3-153 | NET | MUST | - | Unsolicited report retransmission: MLDv2/IGMPv3 state-change reports MUST be retransmitted [Robustness... | T (TOPO-1) | CONF | VT-CONF-L3-0153 | planned |
| EN-L3-154 | NET | MUST | - | When IGMP is disabled (L3.IGMP_ENABLE = false), an IF-07 udp_join of an IPv4 multicast group MUST fail... | T (TOPO-1) | CONF | VT-CONF-L3-0154 | planned |
| EN-L3-180 | NET | MUST | - | L3 MUST keep a neighbor table of at most L3.NBR_MAX entries (default and floor max(N_SOCKETS + N_INT_CONN,... | A, T | STA, CONF | VA-L3-0180, VT-CONF-L3-0180 | planned |
| EN-L3-181 | NET | MUST | - | When the table is full and a new entry is needed, L3 MUST evict, in order: (1) a STALE non-router entry... | T (TOPO-1) | CONF | VT-CONF-L3-0181 | planned |
| EN-L3-182 | NET | MUST | - | Static entries MUST be configurable via MGT and never age, never be overwritten by received ARP/ND, and... | T (TOPO-1) | CONF | VT-CONF-L3-0182 | planned |
| EN-L3-183 | NET | MUST | - | L3 MUST implement the transitions of the state table above for both ND and ARP. *Ref:* RFC 4861 §7.3.2,... | T (TOPO-1) | CONF | VT-CONF-L3-0183 | planned |
| EN-L3-184 | NET | MUST | - | Transport MUST be able to signal forward-progress reachability confirmation for a next hop (IF-04... | T (TOPO-1) | CONF | VT-CONF-L3-0184 | planned |
| EN-L3-185 | NET | MUST | - | Solicitations for an entry MUST NOT be sent more often than once per L3.NBR_RETRANS_MS per destination.... | T (TOPO-1) | CONF | VT-CONF-L3-0185 | planned |
| EN-L3-186 | NET | MAY | - | RFC 7048 UNREACHABLE state with exponential-backoff retransmission MAY be implemented (L3.NBR_RFC7048,... | T (TOPO-1) | CONF | VT-CONF-L3-0186 | planned |
| EN-L3-187 | NET | MUST | - | The per-entry pending queue MUST be bounded (L3.NBR_PENDING_Q_MAX); on overflow the oldest queued datagram... | A, T | STA, CONF | VA-L3-0187, VT-CONF-L3-0187 | planned |
| EN-L3-190 | NET | MUST | - | L3 MUST implement ARP for Ethernet (hardware type 1, protocol 0x0800, HLEN 6, PLEN 4) and MUST discard ARP... | T (TOPO-1) | CONF | VT-CONF-L3-0190 | planned |
| EN-L3-191 | NET | MUST | - | ARP receive MUST follow the RFC 826 merge algorithm: if the sender IP is already in the table, update its... | T (TOPO-1) | CONF | VT-CONF-L3-0191 | planned |
| EN-L3-192 | NET | MUST | - | Requests and replies whose sender MAC equals our own MAC, or whose sender IP is broadcast, multicast, or... | T (TOPO-1) | CONF | VT-CONF-L3-0192 | planned |
| EN-L3-193 | NET | MUST | - | Any received ARP (request or reply) whose sender IP equals one of our addresses and whose sender MAC is... | T (TOPO-1) | CONF | VT-CONF-L3-0193 | planned |
| EN-L3-194 | NET | MUST | - | On assigning an IPv4 address, L3 MUST announce it with ANNOUNCE_NUM (2) ARP announcements... | T (TOPO-1) | CONF | VT-CONF-L3-0194 | planned |
| EN-L3-195 | NET | MUST | - | Multicast and broadcast IPv4 destinations MUST NOT be resolved via ARP; they map to 01:00:5e + low 23 bits... | T (TOPO-1) | CONF | VT-CONF-L3-0195 | planned |
| EN-L3-220 | NET | MUST | - | L3 MUST implement the host side of ND: Router Solicitation, Router Advertisement processing, Neighbor... | T (TOPO-4) | CONF | VT-CONF-L3-0220 | planned |
| EN-L3-221 | NET | MUST | - | Every received ND message MUST be validated per RFC 4861 (IP Hop Limit 255, ICMP code 0, ICMP checksum,... | T (TOPO-4) | CONF | VT-CONF-L3-0221 | planned |
| EN-L3-222 | NET | MUST | - | ND messages that arrive in IPv6 fragments MUST be discarded (except Certification Path messages, which are... | T (TOPO-4) | CONF | VT-CONF-L3-0222 | planned |
| EN-L3-223 | NET | MUST | - | NS for address resolution MUST be sent to the solicited-node multicast address of the target with a Source... | T (TOPO-4) | CONF | VT-CONF-L3-0223 | planned |
| EN-L3-224 | NET | MUST | - | L3 MUST answer NS for any of its assigned (non-tentative) unicast or anycast addresses with an NA (S=1... | T (TOPO-4) | CONF | VT-CONF-L3-0224 | planned |
| EN-L3-225 | NET | MUST | - | Router Solicitations: on LIF enable/link-up, after a random delay in [0, 1 s], send up to... | T (TOPO-4) | CONF | VT-CONF-L3-0225 | planned |
| EN-L3-226 | NET | MUST | - | RA processing MUST update: default router list (Router Lifetime; 0 removes), Cur Hop Limit, Reachable... | T (TOPO-4) | CONF | VT-CONF-L3-0226 | planned |
| EN-L3-227 | NET | MUST | - | Redirect messages MUST be accepted only if all RFC 4861 §8.1 checks pass; accepted redirects update the... | T (TOPO-4) | CONF | VT-CONF-L3-0227 | planned |
| EN-L3-228 | NET | MUST | - | Unknown ND options MUST be skipped silently; options with length 0 MUST cause the whole message to be... | T (TOPO-4) | CONF | VT-CONF-L3-0228 | planned |
| EN-L3-229 | NET | MUST | - | Per-LIF counts of default routers (L3.DEFRTR_MAX, default 4), prefixes (L3.PREFIX_MAX, default 8), RDNSS... | A, T | STA, CONF | VA-L3-0229, VT-CONF-L3-0229 | planned |
| EN-L3-270 | NET | MUST | - | On LIF enable, L3 MUST form a link-local address (fe80::/64 + IID per EN-L3-143) and perform DAD on it... | T (TOPO-4) | CONF | VT-CONF-L3-0270 | planned |
| EN-L3-271 | NET | MUST | - | DAD MUST send L3.DAD_TRANSMITS (default 1) NS from :: to the solicited-node group of the tentative... | T (TOPO-4) | CONF | VT-CONF-L3-0271 | planned |
| EN-L3-272 | NET | SHOULD | - | L3 SHOULD include a Nonce option in DAD NS and use it to detect looped-back NS. *Ref:* RFC 7527 §4.... | T (TOPO-4) | CONF | VT-CONF-L3-0272 | planned |
| EN-L3-273 | NET | MUST | - | Tentative addresses MUST NOT be used as a source (except :: for DAD/MLD) and MUST NOT accept packets other... | T (TOPO-4) | CONF | VT-CONF-L3-0273 | planned |
| EN-L3-274 | NET | MUST | - | On DAD failure of a link-local address derived from EUI-64, IPv6 on that LIF MUST be disabled and MGT... | T (TOPO-4) | CONF | VT-CONF-L3-0274 | planned |
| EN-L3-275 | NET | MUST | - | For each PIO with A=1, prefix length 64 (other lengths ignored for SLAAC on Ethernet), and preferred <=... | T (TOPO-4) | CONF | VT-CONF-L3-0275 | planned |
| EN-L3-276 | NET | MUST | - | Deprecated addresses MUST remain usable for existing transport connections and incoming traffic, but MUST... | T (TOPO-4) | CONF | VT-CONF-L3-0276 | planned |
| EN-L3-277 | NET | MUST | - | Static IPv6 addresses configured via MGT MUST also undergo DAD. *Ref:* RFC 4862 §5.4. *Verify:* T (CONF,... | T (TOPO-4) | CONF | VT-CONF-L3-0277 | planned |
| EN-L3-278 | NET | MAY | - | L3 MAY support Optimistic DAD (RFC 4429) to shorten boot-to-usable time by about one second (Project Lead... | T (TOPO-4) | CONF | VT-CONF-L3-0278 | planned |
| EN-L3-279 | NET | MUST | - | When L3.OPT_DAD is on (EN-L3-278), NET MUST apply all of the following. (a) Eligibility: only SLAAC global... | T (TOPO-4) | CONF | VT-CONF-L3-0279 | planned |
| EN-L3-280 | NET | MUST | - | Each LIF MUST support at least one statically configured IPv4 address/prefix and default gateway;... | T (TOPO-4) | CONF | VT-CONF-L3-0280 | planned |
| EN-L3-285 | NET | MUST | - | L3 MUST perform RFC 5227 probing before using any IPv4 address (static or DHCP); L3.ACD_ENABLE default... | T (TOPO-4) | CONF | VT-CONF-L3-0285 | planned |
| EN-L3-286 | NET | MUST | - | After MAX_CONFLICTS (10) conflicts, further probe attempts MUST be rate limited to one per... | T (TOPO-4) | CONF | VT-CONF-L3-0286 | planned |
| EN-L3-287 | NET | MUST | - | Conflict defense in BOUND state MUST follow the table (defend once per DEFEND_INTERVAL, L3.ACD_POLICY =... | T (TOPO-4) | CONF | VT-CONF-L3-0287 | planned |
| EN-L3-290 | NET | SHOULD | - | L3 SHOULD implement IPv4 link-local autoconfiguration per RFC 3927, controlled by L3.IPV4LL_ENABLE... | T (TOPO-4) | CONF | VT-CONF-L3-0290 | planned |
| EN-L3-291 | NET | MUST | - | Candidate selection MUST use the range 169.254.1.0 to 169.254.254.255 inclusive (the first and last 256... | T (TOPO-4) | CONF | VT-CONF-L3-0291 | planned |
| EN-L3-292 | NET | MUST | - | Claiming MUST follow the table: ARP Probes with sender IP 0.0.0.0 and the device MAC, after rand(0, 1 s),... | T (TOPO-4) | CONF | VT-CONF-L3-0292 | planned |
| EN-L3-293 | NET | MUST | - | After MAX_CONFLICTS (10) conflicts while acquiring, NET MUST probe no more than one new candidate per... | T (TOPO-4) | CONF | VT-CONF-L3-0293 | planned |
| EN-L3-294 | NET | MUST | - | Forwarding and address rules for 169.254/16: (a) all ARP packets (replies as well as requests) whose... | T (TOPO-4) | CONF | VT-CONF-L3-0294 | planned |
| EN-L3-295 | NET | MUST | - | DHCPv4 interaction. The DHCPv4 client is not altered by link-local state (RFC 3927 §2.11): it keeps... | T (TOPO-4) | CONF | VT-CONF-L3-0295 | planned |
| EN-L3-296 | NET | SHOULD | - | When NET has persistent storage through MGT (IF-24, OI-L3-08) it SHOULD restore the last bound link-local... | T (TOPO-4) | CONF | VT-CONF-L3-0296 | planned |
| EN-L3-297 | NET | MUST | - | An address with origin LL MUST be reported through IF-06 addr_change, IF-04 addr_event, the address... | T (TOPO-4) | CONF | VT-CONF-L3-0297 | planned |
| EN-L3-340 | NET | MUST | - | L3 MUST maintain a routing table of at most L3.ROUTE_MAX entries (default 16) per device, populated from... | A, T | STA, CONF | VA-L3-0340, VT-CONF-L3-0340 | planned |
| EN-L3-341 | NET | MUST | - | Next-hop determination MUST use longest-prefix match, then lowest metric, then (IPv6) router preference... | T (TOPO-1) | CONF, DEV | VT-CONF-L3-0341, VT-DEV-L3-0341 | planned |
| EN-L3-342 | NET | MUST | - | L3 MUST implement the strong host model: a datagram is accepted only on the LIF that owns its destination... | T (TOPO-1) | CONF, DEV | VT-CONF-L3-0342, VT-DEV-L3-0342 | planned |
| EN-L3-343 | NET | MUST | - | When DHCPv4 option 121 is present, L3 MUST ignore option 3 (Router) and use the option 121 routes... | T (TOPO-1) | CONF, DEV | VT-CONF-L3-0343, VT-DEV-L3-0343 | planned |
| EN-L3-344 | NET | MUST | - | IPv6 destinations matching no on-link prefix and with no default router MUST fail with ST_UNREACH (not be... | T (TOPO-1) | CONF, DEV | VT-CONF-L3-0344, VT-DEV-L3-0344 | planned |
| EN-L3-345 | NET | SHOULD | - | When multiple IPv6 default routers advertise different prefixes, L3 SHOULD select the next hop whose RA... | T (TOPO-1) | CONF, DEV | VT-CONF-L3-0345, VT-DEV-L3-0345 | planned |
| EN-L3-350 | NET | MUST | - | L3 MUST maintain a destination cache (L3.DESTCACHE_MAX, default 2 x N_SOCKETS) mapping destination ->... | T (TOPO-1) | CONF, DEV | VT-CONF-L3-0350, VT-DEV-L3-0350 | planned |
| EN-L3-351 | NET | MUST | - | Destination-cache entries MUST be invalidated on route change, redirect, neighbor deletion of a router,... | T (TOPO-1) | CONF, DEV | VT-CONF-L3-0351, VT-DEV-L3-0351 | planned |
| EN-L3-352 | NET | MUST | - | ICMPv4 Redirects (code 0, 1) MUST be accepted only from the current first-hop gateway for that destination... | T (TOPO-1) | CONF, DEV | VT-CONF-L3-0352, VT-DEV-L3-0352 | planned |
| EN-L3-360 | NET | MUST | - | For IPv6 (and IPv4 where applicable via the IPv4-mapped policy rows), source selection MUST apply RFC 6724... | T (TOPO-1) | CONF, DEV | VT-CONF-L3-0360, VT-DEV-L3-0360 | planned |
| EN-L3-361 | NET | MUST | - | Destination ordering (RFC 6724 §6) MUST be applied by NET to every IF-05 resolve result (including literal... | T (TOPO-1) | CONF, DEV | VT-CONF-L3-0361, VT-DEV-L3-0361 | planned |
| EN-L3-300 | NET | MUST | - | L3 MUST implement ICMPv4 Echo Reply in response to Echo Request addressed to its unicast address,... | T (TOPO-1) | CONF | VT-CONF-L3-0300 | planned |
| EN-L3-301 | NET | SHOULD | - | Echo Requests sent to broadcast or multicast addresses SHOULD be silently discarded (L3.ICMP_ECHO_BCAST... | T (TOPO-1) | CONF | VT-CONF-L3-0301 | planned |
| EN-L3-302 | NET | MUST | - | L3 MUST generate Destination Unreachable codes 2 (protocol) and 3 (port, on behalf of UDP via transport... | T (TOPO-1) | CONF | VT-CONF-L3-0302 | planned |
| EN-L3-303 | NET | MUST | - | L3 MUST NOT send an ICMP error in response to: an ICMP error, a datagram to a broadcast or multicast... | T (TOPO-1) | CONF | VT-CONF-L3-0303 | planned |
| EN-L3-304 | NET | MUST | - | ICMPv4 errors MUST include the IP header and at least the first 8 bytes of the offending datagram, and... | T (TOPO-1) | CONF | VT-CONF-L3-0304 | planned |
| EN-L3-305 | NET | MUST | - | ICMP error generation (v4 and v6) MUST be rate-limited by a token bucket (L3.ICMP_ERR_RATE, default 100/s... | T (TOPO-1) | CONF | VT-CONF-L3-0305 | planned |
| EN-L3-306 | NET | MUST | - | Received ICMPv4 errors (Dest Unreachable, Time Exceeded, Parameter Problem) MUST be matched to the... | T (TOPO-1) | CONF | VT-CONF-L3-0306 | planned |
| EN-L3-307 | NET | MAY | - | RFC 4884 extended ICMP (multi-part) MAY be parsed (L3.ICMP_RFC4884, default off). *Ref:* RFC 4884 §5.... | T (TOPO-1) | CONF | VT-CONF-L3-0307 | planned |
| EN-L3-308 | NET | MUST | - | Matching of a received ICMP error to a flow (EN-L3-306, EN-L3-009) MUST use only the quoted original... | T (TOPO-1) | CONF | VT-CONF-L3-0308 | planned |
| EN-L3-310 | NET | MUST | - | L3 MUST implement all ICMPv6 error and informational messages required of hosts: Destination Unreachable... | T (TOPO-1) | CONF | VT-CONF-L3-0310 | planned |
| EN-L3-311 | NET | MUST | - | L3 MUST NOT generate ICMPv6 errors in response to: ICMPv6 errors or redirects, packets to multicast... | T (TOPO-1) | CONF | VT-CONF-L3-0311 | planned |
| EN-L3-312 | NET | MUST | - | ICMPv6 errors MUST include as much of the invoking packet as fits without the error exceeding 1280 bytes.... | T (TOPO-1) | CONF | VT-CONF-L3-0312 | planned |
| EN-L3-313 | NET | MUST | - | Unknown ICMPv6 error types MUST be passed to transport as a generic error; unknown informational types... | T (TOPO-1) | CONF | VT-CONF-L3-0313 | planned |
| EN-L3-314 | NET | MUST | - | Echo Requests to a unicast address MUST be answered (L3.ICMP6_ECHO_ENABLE default true); to a multicast... | T (TOPO-1) | CONF | VT-CONF-L3-0314 | planned |
| EN-L3-315 | NET | MUST | - | The ICMPv6 checksum including the pseudo-header MUST be verified on receive and computed on transmit.... | T (TOPO-1) | CONF | VT-CONF-L3-0315 | planned |
| EN-L3-320 | NET | MUST | - | L3 MUST implement classical PMTUD for IPv4 and IPv6: on a valid Packet Too Big / Frag Needed (code 4)... | T (TOPO-1) | CONF | VT-CONF-L3-0320 | planned |
| EN-L3-321 | NET | MUST | - | An ICMPv4 Frag Needed with Next-Hop MTU = 0 MUST be handled using the RFC 1191 plateau table (next lower... | T (TOPO-1) | CONF | VT-CONF-L3-0321 | planned |
| EN-L3-322 | NET | MUST | - | PTB messages MUST be validated before use: quoted source is ours, quoted flow matches an existing... | T (TOPO-1) | CONF | VT-CONF-L3-0322 | planned |
| EN-L3-323 | NET | MUST | - | A reduced PMTU MUST be aged: L3 MUST attempt an increase (reset to link MTU) no sooner than L3.PMTU_AGE_S... | T (TOPO-1) | CONF | VT-CONF-L3-0323 | planned |
| EN-L3-324 | NET | MUST | - | PMTU changes MUST be signaled to transport for all flows using the destination (IF-04... | T (TOPO-1) | CONF | VT-CONF-L3-0324 | planned |
| EN-L3-330 | NET | MUST | - | L3 MUST map ICMP errors to IcmpInd.kind and set IcmpInd.hard: Dest Unreachable net/host/proto/port (v4... | T (TOPO-1) | CONF | VT-CONF-L3-0330 | planned |
| EN-L3-380 | NET | MUST | - | The DHCPv4 client MUST implement the RFC 2131 client state machine as above, including INIT-REBOOT for a... | T (TOPO-4) | CONF | VT-CONF-L3-0380 | planned |
| EN-L3-381 | NET | MUST | - | Retransmission MUST use an initial timeout of 4 s doubling up to 64 s, each randomized by +/-1 s; in... | T (TOPO-4) | CONF | VT-CONF-L3-0381 | planned |
| EN-L3-382 | NET | MUST | - | xid MUST be generated from the SEC RNG per transaction; responses with mismatched xid or chaddr MUST be... | T (TOPO-4) | CONF | VT-CONF-L3-0382 | planned |
| EN-L3-383 | NET | MUST | - | T1 defaults to 0.5 x lease and T2 to 0.875 x lease when options 58/59 are absent; if T1 >= T2 or T2 >=... | T (TOPO-4) | CONF | VT-CONF-L3-0383 | planned |
| EN-L3-384 | NET | MUST | - | The client MUST send a Client Identifier (option 61) of type 255 (IAID + DUID) using the same DUID as... | T (TOPO-4) | CONF | VT-CONF-L3-0384 | planned |
| EN-L3-385 | NET | MUST | - | The Parameter Request List (option 55) MUST include 1, 3, 6, 15, 26, 28, 51, 54, 58, 59, 119, 121; and 108... | T (TOPO-4) | CONF | VT-CONF-L3-0385 | planned |
| EN-L3-386 | NET | MUST | - | The broadcast flag MUST be 0 (the device can receive unicast IP before configuration); the device MUST... | T (TOPO-4) | CONF | VT-CONF-L3-0386 | planned |
| EN-L3-387 | NET | MUST | - | MTU option 26 MUST be applied as the LIF IPv4 MTU only if 576 <= value <= MAC link MTU. *Ref:* RFC 2132... | T (TOPO-4) | CONF | VT-CONF-L3-0387 | planned |
| EN-L3-388 | NET | MAY | - | The anonymity profile MAY be enabled (L3.DHCP_ANON, default off). *Ref:* RFC 7844 §3. *Verify:* T (CONF,... | T (TOPO-4) | CONF | VT-CONF-L3-0388 | planned |
| EN-L3-389 | NET | MUST | - | DHCPv4 MUST run over a reserved internal UDP endpoint on port 68 (EN-L3-503) and MUST validate that... | T (TOPO-4) | CONF | VT-CONF-L3-0389 | planned |
| EN-L3-390 | NET | MUST | - | An ACK MUST be rejected (treated as NAK-less failure, DECLINE not sent) if yiaddr is 0.0.0.0, broadcast,... | T (TOPO-4) | CONF | VT-CONF-L3-0390 | planned |
| EN-L3-420 | NET | MUST | FEAT_DHCP6 | The DHCPv6 client MUST implement Solicit/Advertise/Request/Reply, Renew, Rebind, Confirm, Release, Decline... | T (TOPO-4) | CONF | VT-CONF-L3-0420 | planned |
| EN-L3-421 | NET | MUST | FEAT_DHCP6 | Messages MUST be sent from the link-local address to ff02::1:2 UDP port 547, listening on 546; transaction... | T (TOPO-4) | CONF | VT-CONF-L3-0421 | planned |
| EN-L3-422 | NET | MUST | FEAT_DHCP6 | The client MUST use a DUID stable across reboots: DUID-LL from the factory MAC by default (L3.DUID_TYPE =... | T (TOPO-4) | CONF | VT-CONF-L3-0422 | planned |
| EN-L3-423 | NET | MUST | FEAT_DHCP6 | The client MUST request (Option Request Option) DNS Recursive Name Server (23), Domain Search List (24),... | T (TOPO-4) | CONF | VT-CONF-L3-0423 | planned |
| EN-L3-424 | NET | MUST | FEAT_DHCP6 | Addresses from IA_NA MUST be subject to DAD and installed as /128 (on-link determination from RA PIO... | T (TOPO-4) | CONF | VT-CONF-L3-0424 | planned |
| EN-L3-425 | NET | MUST | FEAT_DHCP6 | DHCPv6 Reconfigure is out of v1 (Project Lead ruling OI-L3-15, 2026-12-04). The client MUST ignore every... | T (TOPO-4) | CONF | VT-CONF-L3-0425 | planned |
| EN-L3-427 | NET | MUST | FEAT_DHCP6 | The client MUST NOT include the Reconfigure Accept option (OPTION_RECONF_ACCEPT, 20) in any message it... | T (TOPO-4) | CONF | VT-CONF-L3-0427 | planned |
| EN-L3-426 | NET | MUST | - | When FEAT_DHCP6 is off, NET MUST NOT send or process DHCPv6 messages, IF-06 dhcp_ctl with a v6 mode other... | T (TOPO-4) | CONF | VT-CONF-L3-0426 | planned |
| EN-L3-450 | NET | MUST | - | The resolver MUST construct standard queries (opcode 0, RD=1, one question, class IN) for A and AAAA, and... | T (TOPO-4) | CONF | VT-CONF-L3-0450 | planned |
| EN-L3-451 | NET | MUST | - | Each query MUST use a random 16-bit ID and a random UDP source port (allocated via the XPT ephemeral-port... | T (TOPO-4) | CONF | VT-CONF-L3-0451 | planned |
| EN-L3-452 | NET | MUST | - | Responses MUST be accepted only if source address and port, destination port, ID and question section all... | T (TOPO-4) | CONF | VT-CONF-L3-0452 | planned |
| EN-L3-453 | NET | MUST | - | Truncated (TC=1) responses MUST be retried over TCP; TCP queries use a 2-byte length prefix. *Ref:* RFC... | T (TOPO-4) | CONF | VT-CONF-L3-0453 | planned |
| EN-L3-454 | NET | SHOULD | - | Queries SHOULD carry an EDNS(0) OPT record advertising a UDP payload size of L3.DNS_EDNS_UDP (default... | T (TOPO-4) | CONF | VT-CONF-L3-0454 | planned |
| EN-L3-455 | NET | MUST | - | Name validation: total length <= 253 characters in text form (255 octets wire), each label 1-63 octets;... | T (TOPO-4) | CONF | VT-CONF-L3-0455 | planned |
| EN-L3-456 | NET | MUST | - | The resolver MUST cache positive answers for min(TTL, L3.DNS_TTL_MAX default 86400 s) and negative answers... | T (TOPO-4) | CONF | VT-CONF-L3-0456 | planned |
| EN-L3-457 | NET | MUST | - | "localhost" and names under ".localhost." MUST resolve to 127.0.0.1 / ::1 without network queries;... | T (TOPO-4) | CONF | VT-CONF-L3-0457 | planned |
| EN-L3-458 | NET | MUST | - | For ANY_ADDR requests, A and AAAA queries MUST be issued in parallel and answered together (or after... | T (TOPO-4) | CONF | VT-CONF-L3-0458 | planned |
| EN-L3-459 | NET | SHOULD | - | Search list (from DHCPv4 option 119, DHCPv6 option 24, RA DNSSL, or MGT) SHOULD be applied to names with... | T (TOPO-4) | CONF | VT-CONF-L3-0459 | planned |
| EN-L3-460 | NET | MUST | - | The AD bit in responses MUST NOT be reported to applications as validation (not validating). *Ref:* RFC... | T (TOPO-4) | CONF | VT-CONF-L3-0460 | planned |
| EN-L3-461 | NET | MUST | - | Concurrent outstanding resolver requests MUST be bounded by L3.DNS_INFLIGHT_MAX (default 4); excess... | A, T | STA, CONF | VA-L3-0461, VT-CONF-L3-0461 | planned |
| EN-L3-462 | NET | SHOULD | - | Identical outstanding questions SHOULD be coalesced into one network query. *Ref:* RFC 5452 §9.3.... | T (TOPO-4) | CONF | VT-CONF-L3-0462 | planned |
| EN-L3-463 | NET | MAY | FEAT_MDNS | NET MAY provide a minimal mDNS responder and one-shot resolver as specified in this section, only in... | T (TOPO-4) | CONF | VT-CONF-L3-0463 | planned |
| EN-L3-464 | NET | MUST | FEAT_MDNS | The responder MUST use one NET-internal IF-07 UDP endpoint (owner = NET, bound to UDP 5353 on any address,... | T (TOPO-4) | CONF | VT-CONF-L3-0464 | planned |
| EN-L3-465 | NET | MUST | FEAT_MDNS | Scope is the local link. Every mDNS message NET sends MUST carry IPv4 TTL 255 or IPv6 hop limit 255 and be... | T (TOPO-4) | CONF | VT-CONF-L3-0465 | planned |
| EN-L3-466 | NET | MUST | FEAT_MDNS | The responder MUST own one host name, L3.MDNS_HOSTNAME (an LDH label of at most 63 octets, default... | T (TOPO-4) | CONF | VT-CONF-L3-0466 | planned |
| EN-L3-467 | NET | MUST | FEAT_MDNS | Probing: before using a unique name NET MUST wait a random delay uniform in 0-250 ms, then send three... | T (TOPO-4) | CONF | VT-CONF-L3-0467 | planned |
| EN-L3-468 | NET | MUST | FEAT_MDNS | Simultaneous probes: when NET is probing and receives a probe query for the same name, it MUST compare the... | T (TOPO-4) | CONF | VT-CONF-L3-0468 | planned |
| EN-L3-469 | NET | MUST | FEAT_MDNS | Announcing and updating: after probing NET MUST send at least two unsolicited multicast responses 1 s... | T (TOPO-4) | CONF | VT-CONF-L3-0469 | planned |
| EN-L3-470 | NET | MUST | FEAT_MDNS | Conflict: a received response whose record has the same name, type and class as one of NET's unique... | T (TOPO-4) | CONF | VT-CONF-L3-0470 | planned |
| EN-L3-471 | NET | MUST | FEAT_MDNS | Responding: NET MUST answer only for records it is authoritative for, only for a query whose question... | T (TOPO-4) | CONF | VT-CONF-L3-0471 | planned |
| EN-L3-472 | NET | MUST | FEAT_MDNS | Rate limiting is applied per frame. (a) NET MUST NOT multicast a given record on a LIF more often than... | T (TOPO-4) | CONF | VT-CONF-L3-0472 | planned |
| EN-L3-473 | NET | MUST | FEAT_MDNS | Resolver: with mDNS enabled, an IF-05 resolve whose name ends in .local (case-insensitive, .local.... | T (TOPO-4) | CONF | VT-CONF-L3-0473 | planned |
| EN-L3-474 | NET | MUST | FEAT_MDNS | Resolver acceptance and results: a response is accepted only if its destination port is the query's source... | T (TOPO-4) | CONF | VT-CONF-L3-0474 | planned |
| EN-L3-475 | NET | MUST | FEAT_MDNS | mDNS is not enabled together with shared-IP: L3.MDNS_ENABLE = 1 MUST be refused with CFG_CONFLICT while... | T (TOPO-4) | CONF | VT-CONF-L3-0475 | planned |
| EN-L3-476 | NET | MAY | FEAT_MDNS | NET MAY advertise up to L3.MDNS_SVC_MAX (default 2, 0 disables) DNS-SD service instances configured... | T (TOPO-4) | CONF | VT-CONF-L3-0476 | planned |
| EN-L3-477 | NET | MUST | FEAT_MDNS | Teardown: on L3.MDNS_ENABLE = 0, LIF down, link down, address removal or quiesce (EN-L3-029) NET MUST send... | T (TOPO-4) | CONF | VT-CONF-L3-0477 | planned |
| EN-L3-478 | NET | MUST | FEAT_MDNS | Observability: NET MUST keep per-LIF counters MDNS_RX, MDNS_RX_INVALID, MDNS_RX_RATELIMIT, MDNS_TX,... | T (TOPO-4) | CONF | VT-CONF-L3-0478 | planned |
| EN-L3-479 | NET | MUST | FEAT_MDNS | Bounds: the responder holds at most L3.MDNS_SVC_MAX + 1 record sets, no cache of other hosts' records (the... | T (TOPO-4) | CONF | VT-CONF-L3-0479 | planned |
| EN-L3-480 | NET | MAY | FEAT_SNTP | NET MAY host an SNTPv4 client (RFC 4330, client mode, unicast only). Without FEAT_SNTP, or with... | T (TOPO-4) | CONF | VT-CONF-L3-0480 | planned |
| EN-L3-481 | NET | MUST | FEAT_SNTP | The client MUST use only servers configured through MGT (time.sntp_servers, IPv4/IPv6 addresses or names... | T (TOPO-4) | CONF | VT-CONF-L3-0481 | planned |
| EN-L3-482 | NET | MUST | FEAT_SNTP | Each exchange MUST use a transient NET-internal IF-07 UDP endpoint (the spare internal connection,... | T (TOPO-4) | CONF | VT-CONF-L3-0482 | planned |
| EN-L3-483 | NET | MUST | FEAT_SNTP | A response MUST be accepted only if: its source address and port equal the server and 123 and its... | T (TOPO-4) | CONF | VT-CONF-L3-0483 | planned |
| EN-L3-484 | NET | MUST | FEAT_SNTP | Polling: the client MUST NOT send a request to the same server less than 15 s after the previous one under... | T (TOPO-4) | CONF | VT-CONF-L3-0484 | planned |
| EN-L3-485 | NET | MUST | FEAT_SNTP | Kiss-o'-Death: a response with stratum 0 and the ASCII code RATE makes the client double that server's... | T (TOPO-4) | CONF | VT-CONF-L3-0485 | planned |
| EN-L3-486 | NET | MUST | FEAT_SNTP | Result and hand-off: for each valid response the client computes the offset and delay with the RFC 4330 §5... | T (TOPO-4) | CONF | VT-CONF-L3-0486 | planned |
| EN-L3-487 | NET | MUST | FEAT_SNTP | Bounds and observability: at most one exchange is outstanding per device; the client keeps... | T (TOPO-4) | CONF | VT-CONF-L3-0487 | planned |
| EN-L3-500 | NET | MUST | - | Every NET table and queue MUST be bounded by a parameter in §14, and NET MUST NOT allocate memory beyond... | T, A (TOPO-6) | DEV, FI, PERF | VT-DEV-L3-0500, VT-FI-L3-0500, VT-PERF-L3-0500 | planned (TF-L3-04 resolved; A+T) |
| EN-L3-501 | NET | MUST | - | Each exhaustion or drop event MUST increment its drop-reason counter (§16.1) and MUST raise an IF-19 evt... | T, A (TOPO-6) | DEV, FI, PERF | VT-DEV-L3-0501, VT-FI-L3-0501, VT-PERF-L3-0501 | planned (TF-L3-06 resolved; event codes 0x2001-0x2008, OI-L3-05 remains) |
| EN-L3-502 | NET | MUST | - | Receive-path buffer shortage in NET MUST result in drop-and-count of the incoming datagram (drop reason... | T, A (TOPO-6) | DEV, FI, PERF | VT-DEV-L3-0502, VT-FI-L3-0502, VT-PERF-L3-0502 | planned |
| EN-L3-503 | NET | MUST | - | NET-internal clients (DHCPv4, DHCPv6 when FEAT_DHCP6 is on, DNS, the mDNS responder when FEAT_MDNS is on,... | T, A (TOPO-6) | DEV, FI, PERF | VT-DEV-L3-0503, VT-FI-L3-0503, VT-PERF-L3-0503 | planned |
| EN-L3-530 | NET | MUST | - | All random values used by NET (IPv4 ID start values, IPv6 fragment IDs, flow-label key, RFC 7217 secret,... | I, T (TOPO-1) | STA, BLK, SEC | VI-L3-0530, VT-BLK-L3-0530, VT-SEC-L3-0530 | planned (TF-L3-05 resolved; I+BLK+T) |
| EN-L3-531 | NET | MUST | - | L3 MUST NOT create neighbor entries from unsolicited NA or gratuitous ARP for unknown addresses (limits... | I, T (TOPO-1) | STA, BLK, SEC | VI-L3-0531, VT-BLK-L3-0531, VT-SEC-L3-0531 | planned |
| EN-L3-532 | NET | MUST | - | ND messages MUST be accepted only with Hop Limit 255 (off-link spoofing defense). *Ref:* RFC 4861 §6.1,... | I, T (TOPO-1) | STA, BLK, SEC | VI-L3-0532, VT-BLK-L3-0532, VT-SEC-L3-0532 | planned |
| EN-L3-533 | NET | MUST | - | All received TLVs (IPv4 options, IPv6 extension headers/options, ND options, DHCP options, DNS records)... | I, T (TOPO-1) | STA, BLK, SEC | VI-L3-0533, VT-BLK-L3-0533, VT-SEC-L3-0533 | planned |
| EN-L3-534 | NET | MUST | - | Martian and spoofed-source filtering per EN-L3-055 and EN-L3-130 MUST apply before any state change.... | I, T (TOPO-1) | STA, BLK, SEC | VI-L3-0534, VT-BLK-L3-0534, VT-SEC-L3-0534 | planned |
| EN-L3-535 | NET | SHOULD | - | Neighbor-entry creation for INCOMPLETE state SHOULD be rate-limited (L3.NBR_NEW_RATE, default 50/s) to... | I, T (TOPO-1) | STA, BLK, SEC | VI-L3-0535, VT-BLK-L3-0535, VT-SEC-L3-0535 | planned |
| EN-L3-560 | NET | MUST | - | NET MUST maintain per-LIF, per-family 64-bit, non-wrapping-in-practice (saturating), clear-on-write... | T (P-SIM) | DEV, HDRV | VT-DEV-L3-0560, VT-HDRV-L3-0560 | planned |
| EN-L3-562 | NET | MUST | - | Every datagram/frame dropped by NET MUST be attributed to exactly one drop-reason code from the table... | T (P-SIM) | DEV, HDRV | VT-DEV-L3-0562, VT-HDRV-L3-0562 | planned |
| EN-L3-563 | NET | MUST | - | NET MUST provide read-only snapshots, through IF-06 neigh_dump/addr_dump and through IF-18 CSR windows,... | T (P-SIM) | DEV, HDRV | VT-DEV-L3-0563, VT-HDRV-L3-0563 | planned |
| EN-L3-564 | NET | MUST | - | NET MUST support an internal loopback: datagrams to any own address (and 127/8, ::1) MUST be delivered via... | T (P-SIM) | DEV, HDRV | VT-DEV-L3-0564, VT-HDRV-L3-0564 | planned |
| EN-L3-565 | NET | MUST | - | Pool occupancy attributable to NET (REASM cells held, CTRL cells held, hold-queue cells) MUST be readable... | T (P-SIM) | DEV, HDRV | VT-DEV-L3-0565, VT-HDRV-L3-0565 | planned |
| EN-L3-600 | NET | MUST | - | NET MUST determine its L2 coexistence mode from FEAT_L2PT, the L2_ADMIN ENABLE and MAC_HOST parameters,... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0600, VT-CONF-L3-0600 | planned |
| EN-L3-601 | NET | MUST | - | NET MUST derive the steering rule set of §17.8 for the active mode from its own tables and MUST install it... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0601, VT-CONF-L3-0601 | planned |
| EN-L3-602 | NET | MUST | - | In SEPARATE-MAC mode NET MUST use only the device MAC (link.mac) as the source of every frame it... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0602, VT-CONF-L3-0602 | planned |
| EN-L3-603 | NET | MUST | - | In every mode NET MUST answer an ARP request only when the target protocol address is an IPv4 address... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0603, VT-CONF-L3-0603 | planned |
| EN-L3-604 | NET | MUST | - | In every mode NET MUST send a Neighbor Advertisement only for a target address that NET owns under §17 and... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0604, VT-CONF-L3-0604 | planned |
| EN-L3-605 | NET | MUST | - | NET MUST send DAD Neighbor Solicitations, ACD probes and announcements, gratuitous ARP and unsolicited... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0605, VT-CONF-L3-0605 | planned |
| EN-L3-606 | NET | MUST | - | In SEPARATE-MAC mode the rule set MUST send unicast frames with destination link.mac to the device path... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0606, VT-CONF-L3-0606 | planned |
| EN-L3-607 | NET | MUST | - | In every coexistence mode: (a) ARP or ND whose target (ARP target protocol address, ND target address, or... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0607, VT-CONF-L3-0607 | planned |
| EN-L3-608 | NET | MUST | - | Multicast MUST be replicated per path membership: NET's group memberships (EN-L3-004) are device-path... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0608, VT-CONF-L3-0608 | planned |
| EN-L3-609 | NET | MUST | - | IGMP and MLD queries (IPv4 protocol 2; ICMPv6 type 130) are replicated to both paths and each path answers... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0609, VT-CONF-L3-0609 | planned |
| EN-L3-610 | NET | MUST | FEAT_SHARED_MAC | In SHARED-MAC mode with L3.SHARED_IP = OFF the device path owns the IP addresses assigned to the LIF and... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0610, VT-CONF-L3-0610 | planned |
| EN-L3-611 | NET | MUST | FEAT_SHARED_MAC | In both SHARED-MAC modes NET MUST NOT use the DUID-LL form or any identifier derived from the shared MAC... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0611, VT-CONF-L3-0611 | planned |
| EN-L3-612 | NET | MUST | - | When L3.SHARED_IP = ON, or in FEAT_SHARED_MAC when a shared or device address is demultiplexed by port,... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0612, VT-CONF-L3-0612 | planned |
| EN-L3-613 | NET | MUST | - | With L3.SHARED_IP = ON each shared address has one address master, L3.SHARED_ADDR_MASTER = HOST (default)... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0613, VT-CONF-L3-0613 | planned |
| EN-L3-614 | NET | MUST | - | As follower for a shared address NET MUST NOT send DHCPv4/DHCPv6 messages or RS, form SLAAC addresses, run... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0614, VT-CONF-L3-0614 | planned |
| EN-L3-615 | NET | MUST | - | With L3.SHARED_IP = ON, ARP whose target is a device-stack address (including a device-mastered shared... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0615, VT-CONF-L3-0615 | planned |
| EN-L3-616 | NET | MUST | - | With L3.SHARED_IP = ON, ND whose target is a device-stack address is TO_DEVICE only and MUST NEVER be... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0616, VT-CONF-L3-0616 | planned |
| EN-L3-617 | NET | MUST | - | With L3.SHARED_IP = ON ICMP/ICMPv6 echo requests to a shared address are steered to exactly one path,... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0617, VT-CONF-L3-0617 | planned |
| EN-L3-618 | NET | MUST | - | With L3.SHARED_IP = ON all other ICMP/ICMPv6 messages to a shared address (destination unreachable, time... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0618, VT-CONF-L3-0618 | planned |
| EN-L3-619 | NET | MUST | - | With L3.SHARED_IP = ON NET MUST NOT send an ICMP error (port unreachable, protocol unreachable, any other)... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0619, VT-CONF-L3-0619 | planned |
| EN-L3-620 | NET | MUST | - | Whenever NET holds a frame that belongs to the host path (ICMP errors, host-owned fragments, any datagram... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0620, VT-CONF-L3-0620 | planned |
| EN-L3-621 | NET | MUST | - | There is no internal path between the device path and the host path (EN-SEC-219). A datagram that the... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0621, VT-CONF-L3-0621 | planned |
| EN-L3-622 | NET | MUST | - | With L3.SHARED_IP = ON NET MUST NOT fragment IPv4 datagrams it originates (it treats frag_allow as false... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0622, VT-CONF-L3-0622 | planned |
| EN-L3-623 | NET | MUST | - | With L3.SHARED_IP = ON, every IPv4 fragment (MF = 1 or offset != 0) and every IPv6 packet with a Fragment... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0623, VT-CONF-L3-0623 | planned |
| EN-L3-624 | NET | MUST | - | NET MUST attribute a fragmented datagram by its first fragment (offset 0): (a) device-owned (EN-L3-612) ->... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0624, VT-CONF-L3-0624 | planned |
| EN-L3-625 | NET | MUST | - | Orphan fragments (owner unknown) are held in REASM within the orphan quota of EN-L3-626. When the first... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0625, VT-CONF-L3-0625 | planned |
| EN-L3-626 | NET | MUST | - | With L3.SHARED_IP = ON (or FEAT_SHARED_MAC with a shared address) the device-stack REASM budget... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0626, VT-CONF-L3-0626 | planned |
| EN-L3-627 | NET | MUST | - | NET MUST keep the authoritative ownership table: per protocol (TCP, UDP) the device-owned ports and the... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0627, VT-CONF-L3-0627 | planned |
| EN-L3-628 | NET | MUST | - | NET MUST accept host port reservations (protocol, port or range; reserve and release) from the host driver... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0628, VT-CONF-L3-0628 | planned |
| EN-L3-629 | NET | MUST | - | Publish before first packet: NET MUST publish the device-stack identity and ownership tables to PSW... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0629, VT-CONF-L3-0629 | planned |
| EN-L3-630 | NET | MUST | - | Every change to the derived rule set (§17.8) MUST be applied by building the complete new set in the... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0630, VT-CONF-L3-0630 | planned |
| EN-L3-661 | NET | MUST | - | A failed or unacknowledged IF-31 commit (bank swap) MUST fail closed (EN-SEC-242): the previous bank... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0661, VT-CONF-L3-0661 | planned |
| EN-L3-631 | NET | MUST | - | NET MUST compute the number of rule entries required, R = F + P + D + H (§17.8), at every change. If R... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0631, VT-CONF-L3-0631 | planned |
| EN-L3-664 | NET | MUST | - | Device port-set publication (Project Lead ruling OI-TCP-22, 2026-12-04). NET MUST publish the device-owned... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0664, VT-CONF-L3-0664 | planned |
| EN-L3-665 | NET | MUST | - | Shared-IP enable gate. NET MUST refuse to enable shared-IP (L3.SHARED_IP = ON, with or without... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0665, VT-CONF-L3-0665 | planned |
| EN-L3-666 | NET | MUST | - | While shared-IP is on, every change of the device-owned set (an acknowledged claim or release, EN-L3-627,... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0666, VT-CONF-L3-0666 | planned |
| EN-L3-632 | NET | MUST | - | The rule set programmed into PSW (IF-31) MUST equal the set derived by the table of §17.8 for the active... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0632, VT-CONF-L3-0632 | planned |
| EN-L3-633 | NET | MUST | - | Mode keys, host-port reservations, the device ephemeral range and any steering or ownership change MUST be... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0633, VT-CONF-L3-0633 | planned |
| EN-L3-634 | NET | MUST | - | NET MUST NOT disclose device-stack state to the host path: neighbor, route, destination and connection... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0634, VT-CONF-L3-0634 | planned |
| EN-L3-635 | NET | MUST | - | NET MUST install DUP_BOTH rules only for the classes that this section permits to be replicated: broadcast... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0635, VT-CONF-L3-0635 | planned |
| EN-L3-636 | NET | MUST | - | NET MUST publish to the egress (anti-spoof) filter, in the same IF-31 commit as the steering rules, the... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0636, VT-CONF-L3-0636 | planned |
| EN-L3-637 | NET | MUST | - | Handing frames to the host path MUST NOT consume CTRL or TX pool cells or neighbor or hold-queue entries,... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0637, VT-CONF-L3-0637 | planned |
| EN-L3-638 | NET | MUST | - | No double replies: for every ARP request, NS or DAD solicitation with target address T, in every... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0638, VT-CONF-L3-0638 | planned |
| EN-L3-639 | NET | MUST | - | No cross-path neighbor-cache poisoning: (a) NET MUST NOT create or update a neighbor entry from a frame... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0639, VT-CONF-L3-0639 | planned |
| EN-L3-640 | NET | MUST | - | Frames replicated to NET whose target is not NET-owned MUST be discarded by a target check before any... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0640, VT-CONF-L3-0640 | planned |
| EN-L3-641 | NET | MUST | - | NET MUST count and expose through IF-18, per mode: ARP_FOREIGN, ND_FOREIGN, DHCP_FOREIGN, L2_NOHAIRPIN,... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0641, VT-CONF-L3-0641 | planned |
| EN-L3-642 | NET | MUST | - | NET MUST provide read-only snapshots of the mode state, the ownership table (device ports, ephemeral... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0642, VT-CONF-L3-0642 | planned |
| EN-L3-643 | NET | SHOULD | - | Each NET DropCode of §16.1 SHOULD map to exactly one REG 40 Table 4.7 summary counter as in §16.4 and IFC... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0643, VT-CONF-L3-0643 | planned |
| EN-L3-644 | NET | MUST | FEAT_SHARED_MAC | When FEAT_SHARED_MAC is built (ARCH 00 v0.12, CAP_FEAT bit 25, default off), NET MUST implement the... | T | DEV | VT-DEV-L3-0644 | planned (FEAT_SHARED_MAC optional; EN-VER-120) |
| EN-L3-662 | NET | MUST | FEAT_SHARED_MAC | The shared-MAC-off lock (EN-SEC-243; proposed REG bit SHARED_MAC_OFF, an ADMIN_LOCK bit) MUST, once set,... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0662, VT-CONF-L3-0662 | planned |
| EN-L3-663 | NET | MUST | FEAT_SHARED_MAC | When a Wi-Fi link (FEAT_WIFI) is in use, group-key (GTK) and pairwise (PTK) protected traffic, once... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0663, VT-CONF-L3-0663 | planned |
| EN-L3-645 | NET | MUST | - | Host-bound frames MUST be physical copies, not shared cells (EN-MAC-290, ARCH D-15). On DUP_BOTH the... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0645, VT-CONF-L3-0645 | planned |
| EN-L3-646 | NET | MUST | - | PSW classification of ARP and ND is by target address in hardware as the primary path: PSW matches the ARP... | T, I | CONF, STA | VT-CONF-L3-0646 | planned (device-target ARP/ND to device only; EN-VER-087/120) |
| EN-L3-658 | NET | MUST | - | The host path MUST NEVER be delivered a DHCPv4 or DHCPv6 message of a device-stack client (matching the... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0658, VT-CONF-L3-0658 | planned |
| EN-L3-660 | NET | MUST | - | Unmatched unicast MUST be dropped and counted in every coexistence mode (REG 40 v0.4, MGT 42 v0.2,... | T | DEV | VT-DEV-L3-0660 | planned (unmatched unicast DROP always; EN-VER-086/120; TF-L3-08 / OI-L3-27 resolved) |
| EN-L3-647 | NET | MUST | - | The IF-31 rule set MUST use: N_STEER with floor and default 32 (64 recommended when L3.LIF_MAX > 1 or... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0647, VT-CONF-L3-0647 | planned |
| EN-L3-650 | NET | MUST | - | IF-05 resolve MUST return DnsOutcome o per IFC 01 v0.11: OK = 0, NXDOMAIN = 1, NODATA = 2 (the name exists... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0650, VT-CONF-L3-0650 | planned |
| EN-L3-656 | NET | MUST | - | When an AF_INET6 socket has IPV6_V6ONLY = 0 (EN-TCP-591), NET MUST deliver IPv4 unicast datagrams destined... | T (TOPO-1) | BLK, CONF | VT-BLK-L3-0656, VT-CONF-L3-0656 | planned |
| EN-L3-651 | NET | MUST | - | NET MUST provide the host-visible snapshot records of §17.13 through IF-18 and REG SNAPSHOT_GET, each... | T | DEV, HDRV | VT-DEV-L3-0651, VT-HDRV-L3-0651 | planned (NET snapshot layouts §17.13; EN-VER-128; encoding pending OI-L3-28) |

### A.9 TCP (21-transport.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-TCP-001 | XPT | MUST | - | The TCP implementation MUST conform to RFC 9293 (and the RFCs it cites as required) except for the... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0001, VT-CONF-TCP-0001 | planned (TF-TCP-01 resolved; D1-D8 + CS-TCP) |
| EN-TCP-002 | XPT | MUST | - | TCP and UDP MUST operate identically over IPv4 and IPv6 except where a requirement names a family (MSS... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0002, VT-CONF-TCP-0002 | planned |
| EN-TCP-003 | XPT | MUST | - | Every TCB and connected UDP endpoint MUST hold a route_hint from IF-04 route_query and MUST re-query when... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0003, VT-CONF-TCP-0003 | planned |
| EN-TCP-004 | XPT | MUST | - | XPT MUST post IF-04 nbr_confirm when an ACK advances SND.UNA (forward progress), at most once per... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0004, VT-CONF-TCP-0004 | planned |
| EN-TCP-014 | XPT | MUST | - | XPT MUST keep IF-04 rx ready at line rate; segments XPT cannot accept are dropped and counted at the XPT... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0014, VT-CONF-TCP-0014 | planned |
| EN-TCP-015 | XPT | MUST | - | XPT MUST verify the L4 checksum (TCP, UDP) when L4RxDesc.status.l4_csum_status = not checked, and MUST... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0015, VT-CONF-TCP-0015 | planned |
| EN-TCP-005 | XPT | MUST | - | IF-07 MUST provide the functional equivalents of RFC 9293 OPEN (active/passive), SEND, RECEIVE, CLOSE,... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0005, VT-CONF-TCP-0005 | planned |
| EN-TCP-006 | XPT | MUST | - | Data returned by recv MUST be the in-order byte stream with no loss, duplication or reordering;... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0006, VT-CONF-TCP-0006 | planned |
| EN-TCP-007 | XPT | MUST | - | Receive flow control MUST be credit based: bytes returned by recv remain charged to the connection's... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0007, VT-CONF-TCP-0007 | planned |
| EN-TCP-008 | XPT | MUST | - | send MUST accept at most the free send-buffer space and return accepted; it never blocks. SEND_SPACE is... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0008, VT-CONF-TCP-0008 | planned |
| EN-TCP-009 | XPT | MUST | - | Errors MUST be reported with the codes of the error-mapping table. Mapping to host errno is owned by... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0009, VT-CONF-TCP-0009 | planned |
| EN-TCP-010 | XPT | MUST | - | PUSH/MORE: XPT MUST set PSH on the last segment carrying data of a send without MORE, and treat MORE as a... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0010, VT-CONF-TCP-0010 | planned |
| EN-TCP-017 | XPT | MUST | - | recv MUST transfer exclusive ownership (reference count 1) of the returned cells so the consumer may... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0017, VT-CONF-TCP-0017 | planned |
| EN-TCP-018 | XPT | MUST | - | Events MUST be delivered only to the connection's owner (TsiOpenReq.owner); connections accepted from a... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0018, VT-CONF-TCP-0018 | planned |
| EN-TCP-019 | XPT | MUST | - | Per-connection credits MUST be independent: a consumer that does not recv or recv_done on one connection... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0019, VT-CONF-TCP-0019 | planned |
| EN-TCP-023 | XPT | MUST | - | The IF-07 data operations send, recv, recv_done, udp_sendto and udp_recvfrom MUST complete (return to the... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0023, VT-CONF-TCP-0023 | planned |
| EN-TCP-024 | XPT | MUST | - | The IF-07 control operations open (the call itself), accept, close, setopt, status, shutdown, abort,... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0024, VT-CONF-TCP-0024 | planned |
| EN-TCP-025 | XPT | MUST | - | open ACTIVE MUST return once the SYN has been queued for transmission, or immediately on a local error;... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0025, VT-CONF-TCP-0025 | planned |
| EN-TCP-026 | XPT | MUST | - | early_data is accepted only on an ACTIVE open with FEAT_TFO on and flag bit8 (TFO) set; otherwise a... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0026, VT-CONF-TCP-0026 | planned |
| EN-TCP-011 | XPT | MUST | - | XPT MUST NOT inspect or modify payload bytes of TLS-owned connections and MUST provide identical ordering... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0011, VT-CONF-TCP-0011 | planned |
| EN-TCP-012 | XPT | MUST | - | On RST, timeout or abort of a TLS-owned connection, XPT MUST deliver the RESET/ERROR event to TLS before... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0012, VT-CONF-TCP-0012 | planned |
| EN-TCP-013 | XPT | MUST | - | A send with PUSH on any connection MUST bypass Nagle and cork delays for the data of that send. *Ref:* RFC... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0013, VT-CONF-TCP-0013 | planned |
| EN-TCP-022 | XPT | MUST | - | For owner = TLS, XPT MUST apply the same receive accounting as for any owner (EN-TCP-007) with the... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0022, VT-CONF-TCP-0022 | planned |
| EN-TCP-020 | XPT | MUST | - | XPT MUST emit IF-20 trace records for IF-07 transactions and segment-level events (state changes,... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0020, VT-CONF-TCP-0020 | planned |
| EN-TCP-021 | XPT | MUST | - | On IF-21 quiesce_req, XPT MUST stop accepting new IF-07 ops, complete outstanding ops with ST_ABORTED,... | T, BLK (TOPO-1-PCIE) | BLK, CONF | VT-BLK-TCP-0021, VT-CONF-TCP-0021 | planned |
| EN-TCP-050 | XPT | MUST | - | The connection table MUST be bounded by the parameters above; values are build-time maxima derived from... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0050, VT-DEV-TCP-0050 | planned |
| EN-TCP-060 | XPT | MUST | - | Demultiplexing MUST use the full 4-tuple plus zone; exact matches take precedence over listeners, and... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0060, VT-DEV-TCP-0060 | planned |
| EN-TCP-061 | XPT | MUST | - | The hash MUST be keyed with a per-boot secret from SEC so that remote hosts cannot force bucket... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0061, VT-DEV-TCP-0061 | planned |
| EN-TCP-062 | XPT | MUST | - | Two connection-table entries MUST NOT share the same (zone, local address, local port, remote address,... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0062, VT-DEV-TCP-0062 | planned (TF-TCP-02 resolved) |
| EN-TCP-070 | XPT | MUST | - | Passive opens MUST NOT allocate a full TCB on SYN. A SYN to a listener creates a SYN-cache entry {4-tuple,... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0070, VT-DEV-TCP-0070 | planned |
| EN-TCP-071 | XPT | MUST | - | When the SYN cache is full (or a per-listener share TCP.SYNCACHE_PER_LISTENER is exceeded) and... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0071, VT-DEV-TCP-0071 | planned |
| EN-TCP-072 | XPT | MUST | - | A SYN cookie ISS MUST be computed as: top 5 bits = time counter t (64 s period) mod 32; next 3 bits = MSS... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0072, VT-DEV-TCP-0072 | planned |
| EN-TCP-073 | XPT | MUST | - | SYN-ACK retransmission from the SYN cache MUST follow the RTO initial value and backoff (§10.1) up to... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0073, VT-DEV-TCP-0073 | planned |
| EN-TCP-075 | XPT | MUST | - | A completed passive connection MUST be placed in its listener's accept queue (bounded by the listener's... | A, T | STA, CONF | VA-TCP-0075, VT-CONF-TCP-0075 | planned |
| EN-TCP-080 | XPT | MUST | - | Ephemeral ports for TCP active opens MUST be selected by RFC 6056 Algorithm 4 with secrets from SEC; UDP... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0080, VT-DEV-TCP-0080 | planned |
| EN-TCP-081 | XPT | MUST | - | The ephemeral range MUST be configurable through the MGT keys tcp.ephemeral_low/tcp.ephemeral_high (class... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0081, VT-DEV-TCP-0081 | planned |
| EN-TCP-082 | XPT | MUST | - | Exhaustion MUST return ST_XPT_ADDR_NOT_AVAIL to the opener and increment a counter; it MUST NOT reuse a... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0082, VT-DEV-TCP-0082 | planned |
| EN-TCP-100 | XPT | MUST | - | The TCP engine MUST implement every transition of the table in §5.2, and no others. *Ref:* RFC 9293... | T (TOPO-1) | CONF | VT-CONF-TCP-0100 | planned |
| EN-TCP-101 | XPT | MUST | - | Simultaneous open (row 13) and simultaneous close (row 32 -> CLOSING) MUST be supported. *Ref:* RFC 9293... | T (TOPO-1) | CONF | VT-CONF-TCP-0101 | planned |
| EN-TCP-102 | XPT | MUST | - | RSTs generated by the engine MUST be rate-limited (TCP.RST_RATE, default 100/s, burst 20) and MUST NOT be... | T (TOPO-1) | CONF | VT-CONF-TCP-0102 | planned |
| EN-TCP-103 | XPT | MUST | - | A user CLOSE in SYN_RCVD (row 21) MUST be deferred until the TCB reaches ESTABLISHED or the queued data is... | T (TOPO-1) | CONF | VT-CONF-TCP-0103 | planned |
| EN-TCP-110 | XPT | MUST | - | Segment processing MUST follow the order of RFC 9293 §3.10.7.4 with RFC 5961 and RFC 7323 checks inserted... | T (TOPO-1) | CONF | VT-CONF-TCP-0110 | planned |
| EN-TCP-111 | XPT | MUST | - | The segment acceptability test MUST implement the four cases of RFC 9293 (zero/non-zero length x... | T (TOPO-1) | CONF | VT-CONF-TCP-0111 | planned |
| EN-TCP-112 | XPT | MUST | - | Segments carrying data beyond the right window edge MUST be trimmed, not dropped wholesale, keeping the... | T (TOPO-1) | CONF | VT-CONF-TCP-0112 | planned |
| EN-TCP-113 | XPT | MUST | - | Out-of-order segments MUST be queued (bounded by TCP.OOO_SEGS_MAX, default 32 per connection, and by... | T (TOPO-1) | CONF | VT-CONF-TCP-0113 | planned |
| EN-TCP-114 | XPT | MUST | - | Segments to a closed port, and with source/destination address broadcast or multicast, MUST be dropped... | T (TOPO-1) | CONF | VT-CONF-TCP-0114 | planned |
| EN-TCP-150 | XPT | MUST | - | ISNs MUST be generated by the RFC 6528 algorithm above. *Ref:* RFC 6528 §3; RFC 9293 §3.4.1. *Verify:* I +... | I, T (TOPO-1) | BLK, CONF, SEC | VT-BLK-TCP-0150, VT-CONF-TCP-0150, VT-SEC-TCP-0150 | planned |
| EN-TCP-151 | XPT | MUST | - | isn_secret MUST be generated from the SEC CSPRNG at boot and MUST NOT be exposed via any interface; it... | I, T (TOPO-1) | BLK, CONF, SEC | VT-BLK-TCP-0151, VT-CONF-TCP-0151, VT-SEC-TCP-0151 | planned |
| EN-TCP-152 | XPT | MUST | - | Each build MUST declare one of two protections against old duplicate segments after a reboot via the... | I, T (TOPO-1) | BLK, CONF, SEC | VT-BLK-TCP-0152, VT-CONF-TCP-0152, VT-SEC-TCP-0152 | planned (TF-TCP-04 resolved; TCP_BOOT_QUIET) |
| EN-TCP-153 | XPT | MUST | - | TCP_BOOT_QUIET MAY be OFF only in builds that implement RFC 6528 ISNs (EN-TCP-150) and that offer TCP... | I, T (TOPO-1) | BLK, CONF, SEC | VT-BLK-TCP-0153, VT-CONF-TCP-0153, VT-SEC-TCP-0153 | planned |
| EN-TCP-154 | XPT | MUST | - | For a TIME-WAIT entry with ts_ok false (timestamps were not negotiated on that connection), XPT MUST keep... | I, T (TOPO-1) | BLK, CONF, SEC | VT-BLK-TCP-0154, VT-CONF-TCP-0154, VT-SEC-TCP-0154 | planned |
| EN-TCP-155 | XPT | MUST | - | TSval MUST be derived from a 1 ms clock (TCP.TS_HZ = 1000) plus a per-connection offset ts_offset =... | I, T (TOPO-1) | BLK, CONF, SEC | VT-BLK-TCP-0155, VT-CONF-TCP-0155, VT-SEC-TCP-0155 | planned |
| EN-TCP-160 | XPT | MUST | - | RST acceptance: in synchronized states, a RST MUST reset the connection only if SEG.SEQ == RCV.NXT; if in... | I, T (TOPO-1) | BLK, CONF, SEC | VT-BLK-TCP-0160, VT-CONF-TCP-0160, VT-SEC-TCP-0160 | planned |
| EN-TCP-161 | XPT | MUST | - | Any SYN received in a synchronized state MUST elicit a challenge ACK and be dropped, regardless of its... | I, T (TOPO-1) | BLK, CONF, SEC | VT-BLK-TCP-0161, VT-CONF-TCP-0161, VT-SEC-TCP-0161 | planned |
| EN-TCP-162 | XPT | MUST | - | ACK acceptance: segments with SEG.ACK outside [SND.UNA - MAX.SND.WND, SND.NXT] MUST be dropped after... | I, T (TOPO-1) | BLK, CONF, SEC | VT-BLK-TCP-0162, VT-CONF-TCP-0162, VT-SEC-TCP-0162 | planned |
| EN-TCP-163 | XPT | MUST | - | Challenge ACKs MUST be rate-limited per connection (TCP.CHALLENGE_ACK_PER_CONN, default 10 per 5 s) and... | I, T (TOPO-1) | BLK, CONF, SEC | VT-BLK-TCP-0163, VT-CONF-TCP-0163, VT-SEC-TCP-0163 | planned |
| EN-TCP-180 | XPT | MUST | - | TCP MUST correctly skip any option it does not recognize using its length byte, MUST handle options in any... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0180, VT-IOP-TCP-0180 | planned |
| EN-TCP-181 | XPT | MUST | - | MSS: TCP MUST send the MSS option on every SYN and SYN-ACK and MUST NOT send it on other segments; value... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0181, VT-IOP-TCP-0181 | planned |
| EN-TCP-182 | XPT | MUST | - | Window Scale: TCP MUST offer WS on active SYN (shift rcv_wscale = smallest value such that 65535 << shift... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0182, VT-IOP-TCP-0182 | planned |
| EN-TCP-183 | XPT | MUST | - | SACK: TCP MUST send SACK-Permitted in SYN (and in SYN-ACK only if received); when enabled, it MUST... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0183, VT-IOP-TCP-0183 | planned |
| EN-TCP-184 | XPT | SHOULD | - | D-SACK SHOULD be generated for received duplicates and used (on receipt) for RACK reordering window... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0184, VT-IOP-TCP-0184 | planned |
| EN-TCP-185 | XPT | MUST | - | Unless timestamps are disabled (TCP.TS = off, default on), TCP MUST offer TSopt in SYN, and if both SYNs... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0185, VT-IOP-TCP-0185 | planned |
| EN-TCP-186 | XPT | MUST | - | TS.Recent and TSecr MUST be maintained per RFC 7323 §4.3, and PAWS MUST be applied per §5.3, including the... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0186, VT-IOP-TCP-0186 | planned |
| EN-TCP-187 | XPT | MUST | - | Option sets MUST be configurable per socket (WS, SACK, TS can each be disabled) for interoperability... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0187, VT-IOP-TCP-0187 | planned |
| EN-TCP-188 | XPT | MAY | - | ECN MAY be negotiated per RFC 3168 (TCP.ECN = OFF / PASSIVE (default: accept if peer requests) / ON).... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0188, VT-IOP-TCP-0188 | planned |
| EN-TCP-189 | XPT | MUST | - | MPTCP is out of v1 (Project Lead ruling OI-TCP-14, 2026-12-04). XPT MUST NOT offer or send MPTCP: no... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0189, VT-IOP-TCP-0189 | planned |
| EN-TCP-190 | XPT | MUST | - | A received MPTCP option (kind 30), whether MP_CAPABLE on a SYN or SYN-ACK, MP_JOIN on a SYN, or any... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0190, VT-IOP-TCP-0190 | planned |
| EN-TCP-205 | XPT | MUST | - | Buffer accounting MUST charge each connection for the PBM cell bytes it holds (cell occupancy, CELL_SIZE... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0205, VT-IOP-TCP-0205 | planned |
| EN-TCP-206 | XPT | MUST | - | XPT MUST reserve TCP.SNDBUF_MIN + TCP.RCVBUF_MIN (in cells) in the SOCK pool when a TCP connection or UDP... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0206, VT-IOP-TCP-0206 | planned |
| EN-TCP-207 | XPT | MUST | - | Each connection's send and receive occupancy (cells held, EN-TCP-205) MUST NOT exceed its cap... | T (TOPO-1) | CONF, IOP | VT-CONF-TCP-0207, VT-IOP-TCP-0207 | planned |
| EN-TCP-210 | XPT | MUST | - | The advertised receive window MUST equal free receive buffer space (rounded down to a multiple of... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0210, VT-PERF-TCP-0210 | planned |
| EN-TCP-211 | XPT | MUST | - | When a peer shrinks its window (moves the right edge left), XPT MUST retain all data already sent beyond... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0211, VT-PERF-TCP-0211 | planned (TF-TCP-03 resolved) |
| EN-TCP-212 | XPT | MUST | - | Receiver SWS avoidance: the right window edge MUST only be advanced when the increase is at least... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0212, VT-PERF-TCP-0212 | planned |
| EN-TCP-213 | XPT | MUST | - | Sender SWS avoidance: data is sent when a full SMSS can be sent, or when PUSHed (or NODELAY) and all... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0213, VT-PERF-TCP-0213 | planned |
| EN-TCP-214 | XPT | MAY | - | Receive buffer auto-tuning MAY grow rcvbuf up to TCP.RCVBUF_MAX based on measured delivery rate x RTT,... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0214, VT-PERF-TCP-0214 | planned |
| EN-TCP-220 | XPT | MUST | - | The Nagle algorithm MUST be implemented and enabled by default: while unacknowledged data is outstanding,... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0220, VT-PERF-TCP-0220 | planned |
| EN-TCP-225 | XPT | MUST | - | When the peer advertises a zero window and data is queued, TCP MUST arm the persist timer (initial RTO,... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0225, VT-PERF-TCP-0225 | planned |
| EN-TCP-226 | XPT | MAY | - | Under resource exhaustion (§15.2 pressure state CRITICAL), TCP MAY abort connections that have been in... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0226, VT-PERF-TCP-0226 | planned |
| EN-TCP-230 | XPT | MUST | - | TCP MUST ACK at least every second full-sized segment received and MUST NOT delay an ACK more than... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0230, VT-PERF-TCP-0230 | planned |
| EN-TCP-231 | XPT | MUST | - | TCP MUST send an immediate ACK when: an out-of-order segment arrives, a segment fills all or part of a... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0231, VT-PERF-TCP-0231 | planned |
| EN-TCP-232 | XPT | SHOULD | - | TCP SHOULD send ACKs immediately (quick-ACK) for the first TCP.QUICKACK_SEGS (default 16) segments of a... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0232, VT-PERF-TCP-0232 | planned |
| EN-TCP-233 | XPT | MUST | - | Window updates (no data) MUST be sent when the right edge advances by >= 2*RMSS or by RCV.BUFF/2 after the... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0233, VT-PERF-TCP-0233 | planned |
| EN-TCP-240 | XPT | MUST | - | The TX scheduler MUST form segments of at most Eff.snd.MSS (§9) bytes of payload, limited by min(cwnd -... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0240, VT-PERF-TCP-0240 | planned |
| EN-TCP-241 | XPT | SHOULD | - | TCP SHOULD pace transmissions at rate = k x cwnd / SRTT (k = 2 in slow start, 1.2 in congestion avoidance)... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0241, VT-PERF-TCP-0241 | planned |
| EN-TCP-242 | XPT | MAY | - | Large-send segmentation (one TSI write split into many segments by hardware) MAY be implemented inside the... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0242, VT-PERF-TCP-0242 | planned |
| EN-TCP-243 | XPT | MUST | - | If large-send segmentation is implemented (EN-TCP-242), the resulting segments (sizes, sequence numbers,... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0243, VT-PERF-TCP-0243 | planned |
| EN-TCP-245 | XPT | MUST | - | TCP MUST accept urgent pointers of any length and MUST interpret SEG.UP as pointing to the octet following... | T (TOPO-1) | CONF, PERF | VT-CONF-TCP-0245, VT-PERF-TCP-0245 | planned |
| EN-TCP-260 | XPT | MUST | - | The MSS sent MUST be the LIF MTU minus fixed IP and TCP headers (40 IPv4, 60 IPv6) and MUST NOT include... | T (TOPO-1) | CONF | VT-CONF-TCP-0260 | planned |
| EN-TCP-261 | XPT | MUST | - | The effective send MSS MUST be recomputed on every PMTU change (IF-04 icmp_ind(PKT_TOO_BIG) after... | T (TOPO-1) | CONF | VT-CONF-TCP-0261 | planned |
| EN-TCP-262 | XPT | MUST | - | All TCP segments MUST be sent with DF (IPv4); TCP MUST NOT request L3 fragmentation. *Ref:* RFC 9293... | T (TOPO-1) | CONF | VT-CONF-TCP-0262 | planned |
| EN-TCP-263 | XPT | SHOULD | - | TCP SHOULD implement Packetization Layer PMTUD (RFC 4821) as a complement to ICMP-based PMTUD: (a)... | T (TOPO-1) | CONF | VT-CONF-TCP-0263 | planned |
| EN-TCP-264 | XPT | MUST | - | IF-07 status (TsiInfo.pmtu, snd_mss) and udp_event(PMTU_CHANGED) MUST expose the current PMTU and... | T (TOPO-1) | CONF | VT-CONF-TCP-0264 | planned |
| EN-TCP-265 | XPT | MUST | - | When PLPMTUD (EN-TCP-263) is implemented, loss of a PMTU probe segment MUST NOT trigger a congestion... | T (TOPO-1) | CONF | VT-CONF-TCP-0265 | planned |
| EN-TCP-280 | XPT | MUST | - | XPT MUST compute SRTT, RTTVAR and RTO per RFC 6298 §2 with initial RTO 1 s (TCP.RTO_INIT_MS). *Ref:* RFC... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0280, VT-FI-TCP-0280 | planned |
| EN-TCP-281 | XPT | MUST | - | TCP.RTO_MIN_MS MUST default to 1000 (RFC 6298 §2.4) and MUST be configurable by MGT through IF-18 down to... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0281, VT-FI-TCP-0281 | planned |
| EN-TCP-282 | XPT | MUST | - | TCP.RTO_MAX_MS MUST be >= 60 s (default 60 s). Backoff MUST double the RTO on each expiry. *Ref:* RFC 6298... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0282, VT-FI-TCP-0282 | planned |
| EN-TCP-283 | XPT | MUST | - | RTT samples MUST NOT be taken from retransmitted segments unless the timestamp option disambiguates them... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0283, VT-FI-TCP-0283 | planned |
| EN-TCP-284 | XPT | MUST | - | Timer management MUST follow RFC 6298 §5: start when data is sent and the timer is not running; stop when... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0284, VT-FI-TCP-0284 | planned |
| EN-TCP-285 | XPT | MUST | - | If the SYN or SYN-ACK was retransmitted and the RTT was not measured, the RTO MUST be reset to 3 s when... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0285, VT-FI-TCP-0285 | planned |
| EN-TCP-290 | XPT | MUST | - | When SACK is negotiated, XPT MUST use RACK-TLP as its loss detection algorithm, including time-based loss... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0290, VT-FI-TCP-0290 | planned |
| EN-TCP-291 | XPT | MUST | - | Per-segment transmit timestamps MUST have resolution <= 1 ms (baseline: IF-17 now() at 1 us granularity... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0291, VT-FI-TCP-0291 | planned |
| EN-TCP-292 | XPT | MUST | - | Lost segments detected by RACK MUST enter fast recovery (once per round) and be retransmitted according to... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0292, VT-FI-TCP-0292 | planned |
| EN-TCP-293 | XPT | MUST | - | TLP loss detection: if the ACK for the TLP indicates the probe repaired a single loss (TLP.is_retrans and... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0293, VT-FI-TCP-0293 | planned |
| EN-TCP-294 | XPT | MUST | - | Without SACK, XPT MUST use DupThresh = 3 duplicate ACKs to enter fast retransmit/fast recovery and RFC... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0294, VT-FI-TCP-0294 | planned |
| EN-TCP-295 | XPT | MUST | - | XPT MUST NOT discard SACKed data from the send buffer before it is cumulatively acknowledged (receiver may... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0295, VT-FI-TCP-0295 | planned |
| EN-TCP-296 | XPT | MUST | - | XPT as receiver MUST NOT renege on SACKed data except under §15.2 CRITICAL pressure; when it does, it MUST... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0296, VT-FI-TCP-0296 | planned |
| EN-TCP-297 | XPT | SHOULD | - | Spurious retransmission detection SHOULD be implemented using DSACK and timestamps, and SHOULD undo the... | T (TOPO-3) | CONF, FI | VT-CONF-TCP-0297, VT-FI-TCP-0297 | planned |
| EN-TCP-330 | XPT | MUST | - | XPT MUST implement NewReno (RFC 5681 + RFC 6582), selectable per connection; the default TCP.CC_DEFAULT... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0330, VT-PERF-TCP-0330 | planned |
| EN-TCP-331 | XPT | MUST | - | The hardware/firmware split above MUST NOT change observable sending behavior beyond one TCP.CC_FW_PERIOD... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0331, VT-PERF-TCP-0331 | planned |
| EN-TCP-332 | XPT | MUST | - | BBR (which has no RFC) and every congestion-control algorithm other than NewReno (EN-TCP-330) and, under... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0332, VT-PERF-TCP-0332 | planned |
| EN-TCP-335 | XPT | MUST | - | Initial window: IW = min(10*SMSS, max(2*SMSS, 14600)) (TCP.IW_SEGS = 10, configurable down to the RFC 5681... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0335, VT-PERF-TCP-0335 | planned |
| EN-TCP-336 | XPT | MUST | - | Slow start MUST increase cwnd by min(N, SMSS) per ACK, where N is bytes newly acknowledged (appropriate... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0336, VT-PERF-TCP-0336 | planned |
| EN-TCP-337 | XPT | MUST | - | On RTO, ssthresh MUST be set by the algorithm's decrease rule (NewReno: max(FlightSize/2, 2*SMSS)) unless... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0337, VT-PERF-TCP-0337 | planned |
| EN-TCP-338 | XPT | MUST | - | After an idle period longer than RTO, cwnd MUST be reduced to min(cwnd, RW) where RW = min(IW, cwnd)... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0338, VT-PERF-TCP-0338 | planned |
| EN-TCP-339 | XPT | MUST | - | cwnd MUST NOT grow while the connection is application-limited or receive-window-limited (cwnd... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0339, VT-PERF-TCP-0339 | planned |
| EN-TCP-340 | XPT | SHOULD | - | Hybrid Slow Start (HyStart++) SHOULD be used with both algorithms to exit slow start on RTT increase.... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0340, VT-PERF-TCP-0340 | planned |
| EN-TCP-345 | XPT | MUST | - | NewReno MUST follow RFC 5681 §3 and RFC 6582 §3.2 (including the "recover" variable and partial-ACK... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0345, VT-PERF-TCP-0345 | planned |
| EN-TCP-346 | XPT | MUST | FEAT_CUBIC | CUBIC MUST implement the window increase function, Reno-friendly region, concave/convex regions,... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0346, VT-PERF-TCP-0346 | planned |
| EN-TCP-347 | XPT | MUST | FEAT_CUBIC | Fast convergence MUST be enabled by default (TCP.CUBIC_FAST_CONV = on). *Ref:* RFC 9438 §4.7; ARCH 00... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0347, VT-PERF-TCP-0347 | planned |
| EN-TCP-348 | XPT | MUST | - | An open or setopt that requests CUBIC (CcAlgo = CC_CUBIC) MUST fail with ST_UNSUPP when the build excludes... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0348, VT-PERF-TCP-0348 | planned |
| EN-TCP-350 | XPT | SHOULD | - | During fast recovery, the amount sent SHOULD be governed by Proportional Rate Reduction (PRR with the SSRB... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0350, VT-PERF-TCP-0350 | planned |
| EN-TCP-351 | XPT | MUST | - | pipe (bytes in flight) MUST be computed per RFC 6675 SetPipe using SACK and RACK LOST marks. *Ref:* RFC... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0351, VT-PERF-TCP-0351 | planned |
| EN-TCP-355 | XPT | MUST | - | When ECN has been negotiated (EN-TCP-188), XPT MUST set ECT(0) on data segments (not on SYN, pure ACKs,... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0355, VT-PERF-TCP-0355 | planned |
| EN-TCP-357 | XPT | MAY | FEAT_CUBIC | CUBIC MAY use beta = 0.85 for ECE-triggered reductions (ABE, TCP.CUBIC_ABE, default off). *Ref:* RFC 8511... | T (TOPO-3) | CONF, PERF | VT-CONF-TCP-0357, VT-PERF-TCP-0357 | planned |
| EN-TCP-380 | XPT | MUST | - | shutdown(WR) / close MUST send FIN only after all queued data, and the connection remains able to receive... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0380, VT-DEV-TCP-0380 | planned |
| EN-TCP-381 | XPT | SHOULD | - | close with unread received data, or receipt of data after close (owner no longer reading), SHOULD cause a... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0381, VT-DEV-TCP-0381 | planned |
| EN-TCP-382 | XPT | MUST | - | After close, the connection is orphaned: XPT completes the FIN handshake autonomously. Orphaned... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0382, VT-DEV-TCP-0382 | planned |
| EN-TCP-383 | XPT | MUST | - | LINGER0 (close with linger 0) MUST behave as abort (RST, no TIME-WAIT). *Ref:* RFC 9293 §3.10.5; design.... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0383, VT-DEV-TCP-0383 | planned |
| EN-TCP-385 | XPT | MUST | - | XPT MUST maintain retransmission thresholds: R1 = 3 retransmissions of the same segment -> advise NET to... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0385, VT-DEV-TCP-0385 | planned |
| EN-TCP-390 | XPT | MUST | - | TIME-WAIT MUST last 2 x MSL. TCP.MSL_S default 30 s (TIME-WAIT 60 s), range 15-120 s. RFC 9293 specifies... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0390, VT-DEV-TCP-0390 | planned |
| EN-TCP-391 | XPT | MUST | - | In TIME-WAIT, a retransmitted FIN MUST be ACKed and restart the 2MSL timer; RSTs MUST be ignored... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0391, VT-DEV-TCP-0391 | planned |
| EN-TCP-392 | XPT | MUST | - | A new SYN matching a TIME-WAIT entry MUST NOT reopen the connection unless (a) timestamps were in use and... | T | CONF | VT-CONF-TCP-0392 | planned (TF-TCP-11 closed; MUST NOT unless conditions; see EN-TCP-398) |
| EN-TCP-398 | XPT | MAY | - | When the conditions of EN-TCP-392 hold, XPT MAY reopen the connection from TIME-WAIT with the new SYN... | T | CONF | VT-CONF-TCP-0398 | planned (MAY; TCP.TW_REOPEN default ON; test both settings) |
| EN-TCP-393 | XPT | MUST | - | When a connection must enter TIME-WAIT and the table already holds N_TW_ENTRIES entries, XPT MUST evict... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0393, VT-DEV-TCP-0393 | planned |
| EN-TCP-394 | XPT | MUST | - | TIME-WAIT state MUST live only in the lightweight table of N_TW_ENTRIES entries and MUST NOT occupy a... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0394, VT-DEV-TCP-0394 | planned |
| EN-TCP-395 | XPT | MUST | - | Keepalive MUST be off by default and MAY be enabled per connection (KEEPALIVE flag at open or setopt).... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0395, VT-DEV-TCP-0395 | planned |
| EN-TCP-396 | XPT | MUST | - | The idle interval MUST be configurable and default to no less than 2 hours (TCP.KA_IDLE_S = 7200); probes... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0396, VT-DEV-TCP-0396 | planned |
| EN-TCP-397 | XPT | MUST | - | Keepalive probes MUST NOT be counted as data for R2 and MUST NOT carry new data. *Ref:* RFC 9293 §3.8.4.... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0397, VT-DEV-TCP-0397 | planned |
| EN-TCP-400 | XPT | MUST | - | An IF-04 icmp_ind for TCP MUST be accepted only if it matches an existing connection's 4-tuple and its... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0400, VT-DEV-TCP-0400 | planned |
| EN-TCP-401 | XPT | MUST | - | In synchronized states, Destination Unreachable codes 2, 3, 4 (v4) / 1, 4 (v6) and all other unreachables... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0401, VT-DEV-TCP-0401 | planned |
| EN-TCP-402 | XPT | MUST | - | PTB / Frag Needed for TCP MUST be applied only if the reported MTU is less than the current PMTU and the... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0402, VT-DEV-TCP-0402 | planned |
| EN-TCP-403 | XPT | MUST | - | Source Quench MUST be ignored. *Ref:* RFC 6633 §3; RFC 9293 §3.9.2.2. *Verify:* T (CONF/DEV, TOPO-1,... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0403, VT-DEV-TCP-0403 | planned |
| EN-TCP-404 | XPT | MUST | - | Time Exceeded and Parameter Problem MUST be passed to the owner as SOFT_ERROR only. *Ref:* RFC 1122... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0404, VT-DEV-TCP-0404 | planned |
| EN-TCP-405 | XPT | MUST | - | On IF-04 addr_event(REMOVED / DUPLICATE), connections and endpoints bound to that address MUST be aborted... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0405, VT-DEV-TCP-0405 | planned |
| EN-TCP-406 | XPT | MUST | - | RST segments MUST follow RFC 9293 §3.5.2 sequence-number rules (see §5.2 rows 3, 6, 9, 18), carry no data... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0406, VT-DEV-TCP-0406 | planned |
| EN-TCP-410 | XPT | MAY | FEAT_TFO | XPT MAY implement the RFC 7413 client and server; server-side TFO is off by default (TCP.TFO_SERVER =... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0410, VT-DEV-TCP-0410 | planned |
| EN-TCP-411 | XPT | MUST | FEAT_TFO | In v1 a TLS-owned connection MUST NOT use TCP Fast Open data. XPT MUST reject with ST_UNSUPP (chain... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0411, VT-DEV-TCP-0411 | planned (TFO uncoupled from 0-RTT; EN-VER-126) |
| EN-TCP-412 | XPT | MUST | FEAT_TFO | When TFO is implemented: server cookies MUST be AES-128(key, client IP) truncated to 8 bytes (or a... | T (TOPO-1) | CONF, DEV | VT-CONF-TCP-0412, VT-DEV-TCP-0412 | planned |
| EN-TCP-420 | XPT | MUST | - | XPT MUST NOT have more than XPT.TMR_MAX = 3 x (N_SOCKETS + N_INT_CONN) + 4 IF-17 timers armed at any time:... | T, BLK (P-SIM) | BLK, CONF | VT-BLK-TCP-0420, VT-CONF-TCP-0420 | planned (TF-TCP-08 resolved; N_INT_CONN derived, no INTERNAL_MAX) |
| EN-TCP-421 | XPT | MUST | - | Timer expiry MUST never fire earlier than the deadline; it MAY fire late by at most one IF-17 granularity... | T, BLK (P-SIM) | BLK, CONF | VT-BLK-TCP-0421, VT-CONF-TCP-0421 | planned |
| EN-TCP-422 | XPT | MUST | - | Re-arming a slot MUST cancel the previous IF-17 timer; an expire racing a cancel MUST be recognized via... | T, BLK (P-SIM) | BLK, CONF | VT-BLK-TCP-0422, VT-CONF-TCP-0422 | planned |
| EN-TCP-423 | XPT | MUST | - | Deadlines beyond the IF-17 expiry_us range (u32 us, ~71.6 min; e.g. 2 h keepalive) MUST be implemented by... | T, BLK (P-SIM) | BLK, CONF | VT-BLK-TCP-0423, VT-CONF-TCP-0423 | planned |
| EN-TCP-424 | XPT | MUST | - | The timestamp clock (TCP.TS_HZ = 1000) and RACK transmit timestamps MUST be derived from IF-17 now()... | T, BLK (P-SIM) | BLK, CONF | VT-BLK-TCP-0424, VT-CONF-TCP-0424 | planned |
| EN-TCP-425 | XPT | MUST | - | Delayed-ACK and RTX expiries MUST be processed with higher priority than LONG and class expiries. *Ref:*... | T, BLK (P-SIM) | BLK, CONF | VT-BLK-TCP-0425, VT-CONF-TCP-0425 | planned |
| EN-TCP-426 | XPT | MUST | - | All XPT timing (timers, RTT, RACK, TS clock, the ISN time component of RFC 6528 and the SYN-cookie time... | BLK, T | BLK, CONF | VT-BLK-TCP-0426, VT-CONF-TCP-0426 | planned (TF-TCP-09 closed; IF-17 tm_* in ARCH test mode) |
| EN-TCP-450 | XPT | MUST | - | UDP MUST implement RFC 768: 8-byte header, length validation (UDP length <= IP payload length; shorter is... | T (TOPO-1) | CONF | VT-CONF-TCP-0450 | planned |
| EN-TCP-451 | XPT | MUST | - | IPv4: XPT MUST generate UDP checksums by default (UDP.TX_CSUM4 = on) and MUST verify non-zero received... | T (TOPO-1) | CONF | VT-CONF-TCP-0451 | planned |
| EN-TCP-452 | XPT | MUST | - | Demultiplexing MUST deliver unicast datagrams to the endpoint with the most specific match: connected... | T (TOPO-1) | CONF | VT-CONF-TCP-0452 | planned |
| EN-TCP-453 | XPT | SHOULD | - | A unicast datagram for a port with no endpoint SHOULD elicit ICMP Port Unreachable (via NET,... | T (TOPO-1) | CONF | VT-CONF-TCP-0453 | planned |
| EN-TCP-454 | XPT | MUST | - | Each endpoint's receive queue MUST be bounded by UDP.RXQ_BYTES (default 16 KiB, cell occupancy) and... | T (TOPO-1) | CONF | VT-CONF-TCP-0454 | planned |
| EN-TCP-455 | XPT | MUST | - | udp_sendto MUST reject datagrams larger than UDP.MAX_DGRAM (default = L3.FRAG_TX_MAX) and, when df is set,... | T (TOPO-1) | CONF | VT-CONF-TCP-0455 | planned |
| EN-TCP-456 | XPT | MUST | - | UDP endpoints MUST receive ICMP errors for their flows as udp_event(ICMP_ERROR) (connected endpoints) and... | T (TOPO-1) | CONF | VT-CONF-TCP-0456 | planned |
| EN-TCP-457 | XPT | MUST | - | udp_sendto/udp_recvfrom MUST let the consumer set and read TOS/traffic class and ECN, TTL / hop limit, and... | T (TOPO-1) | CONF | VT-CONF-TCP-0457 | planned |
| EN-TCP-458 | XPT | SHOULD | - | XPT SHOULD offer a per-endpoint TX rate limit (setopt-style flag on udp_open, token bucket) so that... | T (TOPO-1) | CONF | VT-CONF-TCP-0458 | planned |
| EN-TCP-459 | XPT | MUST | - | Ephemeral UDP ports per EN-TCP-080; well-known/bound ports reused only per REUSEADDR rules. *Ref:* RFC... | T (TOPO-1) | CONF | VT-CONF-TCP-0459 | planned |
| EN-TCP-460 | XPT | MUST | - | UDP endpoints bound to a multicast group MUST request membership through NET (IF-07 udp_join causing NET... | T (TOPO-1) | CONF | VT-CONF-TCP-0460 | planned |
| EN-TCP-461 | XPT | MUST | - | A broadcast or multicast UDP datagram with no matching endpoint MUST NOT elicit an ICMP error. *Ref:* RFC... | T (TOPO-1) | CONF | VT-CONF-TCP-0461 | planned |
| EN-TCP-500 | XPT | MUST | - | Every XPT table, queue and buffer use MUST be bounded by a parameter in §15.1, and XPT MUST NOT allocate... | T, A (P-SIM) | DEV, FI, PERF | VT-DEV-TCP-0500, VT-FI-TCP-0500, VT-PERF-TCP-0500 | planned (TF-TCP-10 resolved; A+T) |
| EN-TCP-501 | XPT | MUST | - | Every exhaustion or drop event MUST increment its drop-reason counter (§17.1) and raise an IF-19 evt... | T, A (P-SIM) | DEV, FI, PERF | VT-DEV-TCP-0501, VT-FI-TCP-0501, VT-PERF-TCP-0501 | planned |
| EN-TCP-502 | XPT | MUST | - | Allocation failure of SOCK-pool cells on RX MUST result in dropping the arriving segment (it will be... | T, A (P-SIM) | DEV, FI, PERF | VT-DEV-TCP-0502, VT-FI-TCP-0502, VT-PERF-TCP-0502 | planned |
| EN-TCP-503 | XPT | MUST | - | Allocation failure on TX MUST make send accept fewer bytes (possibly 0, ST_AGAIN) and raise SEND_SPACE... | T, A (P-SIM) | DEV, FI, PERF | VT-DEV-TCP-0503, VT-FI-TCP-0503, VT-PERF-TCP-0503 | planned |
| EN-TCP-504 | XPT | MUST | - | XPT MUST implement the three pressure states with hysteresis (exit thresholds 5 percentage points below... | T, A (P-SIM) | DEV, FI, PERF | VT-DEV-TCP-0504, VT-FI-TCP-0504, VT-PERF-TCP-0504 | planned |
| EN-TCP-505 | XPT | MUST | - | Under any pressure state XPT MUST still be able to send ACK, RST, SYN-ACK (cookies) and window updates... | T, A (P-SIM) | DEV, FI, PERF | VT-DEV-TCP-0505, VT-FI-TCP-0505, VT-PERF-TCP-0505 | planned |
| EN-TCP-530 | XPT | MUST | - | All XPT secrets (ISN key, timestamp-offset key, demux hash key, port-selection secrets, SYN-cookie secret,... | I, T (TOPO-1) | STA, BLK, SEC | VI-TCP-0530, VT-BLK-TCP-0530, VT-SEC-TCP-0530 | planned |
| EN-TCP-531 | XPT | MUST | - | Blind in-window attacks are mitigated by RFC 5961 (§6.3), ISN randomization (§6.1), port randomization... | I, T (TOPO-1) | STA, BLK, SEC | VI-TCP-0531, VT-BLK-TCP-0531, VT-SEC-TCP-0531 | planned |
| EN-TCP-532 | XPT | MUST | - | SYN flooding is mitigated by the SYN cache and cookies (§4.4) and the per-listener share. *Ref:* RFC 4987... | I, T (TOPO-1) | STA, BLK, SEC | VI-TCP-0532, VT-BLK-TCP-0532, VT-SEC-TCP-0532 | planned |
| EN-TCP-533 | XPT | MUST | - | An ACK acknowledging data not yet sent (SEG.ACK > SND.NXT) MUST be dropped after sending an ACK (no... | I, T (TOPO-1) | STA, BLK, SEC | VI-TCP-0533, VT-BLK-TCP-0533, VT-SEC-TCP-0533 | planned |
| EN-TCP-534 | XPT | MUST | - | Timestamps MUST use a per-connection offset (EN-TCP-155) to avoid uptime/host fingerprinting. *Ref:* RFC... | I, T (TOPO-1) | STA, BLK, SEC | VI-TCP-0534, VT-BLK-TCP-0534, VT-SEC-TCP-0534 | planned |
| EN-TCP-535 | XPT | MUST | - | Challenge-ACK side channels are mitigated per EN-TCP-163. *Ref:* RFC 5961 §7, §10. *Verify:* I + BLK... | I, T (TOPO-1) | STA, BLK, SEC | VI-TCP-0535, VT-BLK-TCP-0535, VT-SEC-TCP-0535 | planned |
| EN-TCP-560 | XPT | MUST | - | XPT MUST maintain 64-bit saturating counters readable through IF-18, modelled on TCP-MIB/UDP-MIB and TCP... | T (P-SIM) | DEV, HDRV | VT-DEV-TCP-0560, VT-HDRV-TCP-0560 | planned |
| EN-TCP-561 | XPT | MUST | - | Every segment or datagram dropped by XPT MUST be attributed to exactly one drop-reason code below... | T (P-SIM) | DEV, HDRV | VT-DEV-TCP-0561, VT-HDRV-TCP-0561 | planned |
| EN-TCP-562 | XPT | MUST | - | XPT MUST provide read-only snapshots through IF-18 (and IF-07 status per connection) of: each... | T (P-SIM) | DEV, HDRV | VT-DEV-TCP-0562, VT-HDRV-TCP-0562 | planned |
| EN-TCP-563 | XPT | MUST | - | XPT MUST expose through IF-18, per connection, cells held for send and receive (guaranteed and elastic... | T (P-SIM) | DEV, HDRV | VT-DEV-TCP-0563, VT-HDRV-TCP-0563 | planned |
| EN-TCP-564 | XPT | MUST | - | TCP connections and UDP datagrams between two local endpoints (any own address, 127/8, ::1) MUST be fully... | T (P-SIM) | DEV, HDRV | VT-DEV-TCP-0564, VT-HDRV-TCP-0564 | planned |
| EN-TCP-565 | XPT | MUST | - | Per-connection occupancy (EN-TCP-563) MUST be readable at any time with a consistency window of at most... | T (P-SIM) | DEV, HDRV | VT-DEV-TCP-0565, VT-HDRV-TCP-0565 | planned |
| EN-TCP-580 | XPT | MUST | - | XPT behavior in SEPARATE-MAC mode, in FEAT_SHARED_MAC mode with distinct IP addresses (EN-L3-610) and with... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0580, VT-CONF-TCP-0580 | planned |
| EN-TCP-581 | XPT | MUST | - | With L3.SHARED_IP = ON (including under FEAT_SHARED_MAC), before any open (PASSIVE, or ACTIVE with an... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0581, VT-CONF-TCP-0581 | planned |
| EN-TCP-582 | XPT | MUST | - | XPT MUST release a claim only when no listener, bound UDP endpoint, connection (any state), SYN-cache... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0582, VT-CONF-TCP-0582 | planned |
| EN-TCP-583 | XPT | MUST | - | With L3.SHARED_IP = ON, a TCP segment or UDP datagram delivered to XPT whose destination port is not... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0583, VT-CONF-TCP-0583 | planned |
| EN-TCP-584 | XPT | MUST | - | With L3.SHARED_IP = ON an explicit bind or listen on a host-reserved port (EN-L3-628) MUST fail with... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0584, VT-CONF-TCP-0584 | planned |
| EN-TCP-585 | XPT | MUST | - | The device ephemeral range is the MGT keys tcp.ephemeral_low/tcp.ephemeral_high (0 = unset: the mode... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0585, VT-CONF-TCP-0585 | planned |
| EN-TCP-586 | XPT | MUST | - | Ephemeral selection (RFC 6056 Algorithm 4 for TCP, Algorithm 1 or 2 for unconnected UDP, EN-TCP-080) MUST... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0586, VT-CONF-TCP-0586 | planned |
| EN-TCP-587 | XPT | MUST | - | With L3.SHARED_IP = ON the IF-07 operations that need a claim (EN-TCP-581) complete when NET acknowledges... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0587, VT-CONF-TCP-0587 | planned |
| EN-TCP-596 | XPT | MUST | - | Mode default of the device ephemeral range (Project Lead ruling OI-TCP-22, 2026-12-04). With L3.SHARED_IP... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0596, VT-CONF-TCP-0596 | planned |
| EN-TCP-597 | XPT | MUST | - | Port-set contribution and gate. XPT MUST supply to NET the device-owned ports it claims (EN-TCP-581) and... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0597, VT-CONF-TCP-0597 | planned |
| EN-TCP-598 | XPT | MUST | - | Overlap refusal. When the host reports an overlap (EN-L3-665: a host OS ephemeral range or a host socket... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0598, VT-CONF-TCP-0598 | planned |
| EN-TCP-599 | XPT | MUST | - | The host-driver duties of the port-set handshake (read NET_PORTS, reserve the device range and ports in... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0599, VT-CONF-TCP-0599 | planned |
| EN-TCP-588 | XPT | MUST | - | XPT MUST count and expose through IF-18 NOT_OURS, EPHEM_HOST_CONFLICT, CLAIM_CONFLICT and CLAIM_LIMIT, and... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0588, VT-CONF-TCP-0588 | planned |
| EN-TCP-589 | XPT | MUST | - | XPT MUST NOT read or write host-path frames or structures, XPT secrets and values derived from them (ISN,... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0589, VT-CONF-TCP-0589 | planned |
| EN-TCP-590 | XPT | SHOULD | - | Each XPT-local drop-reason code of §17.1 SHOULD map to exactly one device-wide code of REG 40 Table 4.7 as... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0590, VT-CONF-TCP-0590 | planned |
| EN-TCP-591 | XPT | MUST | - | The default of IPV6_V6ONLY on an AF_INET6 TCP or UDP socket MUST be 1 (the socket carries no IPv4... | T | CONF | VT-CONF-TCP-0591 | planned (IPV6_V6ONLY default 1, pre-bind only; EN-VER-127; TF-API-08 closed) |
| EN-TCP-594 | XPT | MUST | - | SO_SNDLOWAT and SO_RCVLOWAT MUST be IF-07 setopt options (aliases of the IFC names SNDLOWAT / RCVLOWAT)... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0594, VT-CONF-TCP-0594 | planned |
| EN-TCP-595 | XPT | MUST | - | Cells that move between the SOCK pool and a TLS-owned TLS_REC buffer MUST be re-charged with IF-16... | T (TOPO-1) | BLK, CONF | VT-BLK-TCP-0595, VT-CONF-TCP-0595 | planned |
| EN-TCP-592 | XPT | MUST | - | XPT MUST provide the host-visible XPT_CONNS snapshot (MGT 42 Table 5.4 id 4) through IF-18 and REG... | T | DEV, HDRV | VT-DEV-TCP-0592 | planned (XPT_CONNS layout §18.4; EN-VER-128; encoding pending OI-TCP-24) |

Retired (not untraced):
- `EN-TCP-016` [DELETED] Superseded by ARCH 00 v0.6 §7.2/§7.6: TLS receives ciphertext into its own TL...

### A.10 TLS (30-tls.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-TLS-170 | TLS | MUST | - | In state CONNECTED the TLS record layer MUST protect and unprotect application_data records at the line... | I | STA | VI-TLS-0170 | planned |
| EN-TLS-171 | TLS | MUST | - | Per session, the RTL record layer MUST stop processing further received records as soon as it hands a... | I | STA | VI-TLS-0171 | planned |
| EN-TLS-001 | TLS | MUST | - | The engine MUST implement TLS 1.3 as specified in RFC 8446, in both client and server roles. TLS 1.3 is... | T | BLK, CONF, IOP | VT-BLK-TLS-0001, VT-CONF-TLS-0001, VT-IOP-TLS-0001 | planned |
| EN-TLS-004 | TLS | MUST | - | The engine MUST NOT negotiate SSL 3.0, TLS 1.0, TLS 1.1 or TLS 1.2, and MUST reply with a protocol_version... | T | BLK, CONF, IOP | VT-BLK-TLS-0004, VT-CONF-TLS-0004, VT-IOP-TLS-0004 | planned |
| EN-TLS-216 | TLS | MUST | - | The engine MUST never negotiate a protocol version below TLS 1.3 in either role. As server it MUST abort... | I | STA | VI-TLS-0216 | planned |
| EN-TLS-217 | TLS | MUST | - | As client the engine MUST check ServerHello.random for the TLS 1.2 downgrade sentinel 44 4F 57 4E 47 52 44... | I | STA | VI-TLS-0217 | planned |
| EN-TLS-010 | TLS | MUST | - | The engine MUST support TLS_AES_128_GCM_SHA256. *Ref:* RFC 8446 §9.1. | T | BLK, CONF, IOP | VT-BLK-TLS-0010, VT-CONF-TLS-0010, VT-IOP-TLS-0010 | planned |
| EN-TLS-011 | TLS | MUST | - | The engine MUST support TLS_AES_256_GCM_SHA384. *Ref:* RFC 8446 §9.1 (SHOULD there; kept MUST here,... | T | BLK, CONF, IOP | VT-BLK-TLS-0011, VT-CONF-TLS-0011, VT-IOP-TLS-0011 | planned |
| EN-TLS-012 | TLS | MUST | - | The host MUST be able to restrict and order the suite list per socket (TLS_CIPHERSUITES); the engine MUST... | T | BLK, CONF, IOP | VT-BLK-TLS-0012, VT-CONF-TLS-0012, VT-IOP-TLS-0012 | planned |
| EN-TLS-201 | TLS | SHOULD | FEAT_CHACHA | The engine SHOULD support TLS_CHACHA20_POLY1305_SHA256 using CRY hardware only. It MUST NOT offer or... | I | STA | VI-TLS-0201 | planned |
| EN-TLS-202 | TLS | SHOULD | - | The default suite preference order SHOULD be 0x1301, 0x1302, 0x1303 (AES-GCM before ChaCha20-Poly1305),... | I | STA | VI-TLS-0202 | planned |
| EN-TLS-014 | TLS | MUST | - | The engine MUST support x25519. | T | BLK, CONF, IOP | VT-BLK-TLS-0014, VT-CONF-TLS-0014, VT-IOP-TLS-0014 | planned |
| EN-TLS-015 | TLS | MUST | - | The engine MUST support secp256r1. | T | BLK, CONF, IOP | VT-BLK-TLS-0015, VT-CONF-TLS-0015, VT-IOP-TLS-0015 | planned |
| EN-TLS-016 | TLS | MUST | - | The engine MUST validate every received key-exchange value and abort with illegal_parameter on failure:... | T | BLK, CONF, IOP | VT-BLK-TLS-0016, VT-CONF-TLS-0016, VT-IOP-TLS-0016 | planned |
| EN-TLS-017 | TLS | MUST | - | As client, the initial ClientHello MUST carry a key_share for X25519MLKEM768 (the default first... | T | BLK, CONF, IOP | VT-BLK-TLS-0017, VT-CONF-TLS-0017, VT-IOP-TLS-0017 | planned |
| EN-TLS-018 | TLS | MUST | - | Ephemeral (EC)DHE and ML-KEM private keys MUST be generated by the device DRBG inside CRY, MUST be used... | T | BLK, CONF, IOP | VT-BLK-TLS-0018, VT-CONF-TLS-0018, VT-IOP-TLS-0018 | planned |
| EN-TLS-210 | TLS | MUST | - | In TLS 1.3 both roles MUST implement X25519MLKEM768 (codepoint 0x11EC) as specified by the IETF... | I | STA | VI-TLS-0210 | planned |
| EN-TLS-212 | TLS | MAY | - | The host MAY set TLS_REQUIRE_PQ=1 so that a handshake that does not negotiate X25519MLKEM768 fails with... | I | STA | VI-TLS-0212 | planned |
| EN-TLS-213 | TLS | SHOULD | - | The server SHOULD prefer X25519MLKEM768 whenever the client offers it with a usable key_share; ML-KEM... | I | STA | VI-TLS-0213 | planned |
| EN-TLS-020 | TLS | MUST | - | The engine MUST verify ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384 and rsa_pss_rsae_sha256 signatures.... | T | BLK, CONF, IOP | VT-BLK-TLS-0020, VT-CONF-TLS-0020, VT-IOP-TLS-0020 | planned |
| EN-TLS-021 | TLS | MUST | - | The engine MUST sign CertificateVerify with ecdsa_secp256r1_sha256 using non-exportable keys held in KEY.... | T | BLK, CONF, IOP | VT-BLK-TLS-0021, VT-CONF-TLS-0021, VT-IOP-TLS-0021 | planned |
| EN-TLS-200 | TLS | MUST | - | The engine MUST sign CertificateVerify with ecdsa_secp384r1_sha384 using non-exportable keys held in KEY. | I | STA | VI-TLS-0200 | planned |
| EN-TLS-022 | TLS | MUST | - | The engine MUST verify RSA keys of 2048 to 4096 bits and MUST reject RSA keys below 2048 bits and EC keys... | T | BLK, CONF, IOP | VT-BLK-TLS-0022, VT-CONF-TLS-0022, VT-IOP-TLS-0022 | planned |
| EN-TLS-024 | TLS | MUST | - | The engine MUST verify rsa_pkcs1_sha256 signatures on certificates (advertised in... | T | BLK, CONF, IOP | VT-BLK-TLS-0024, VT-CONF-TLS-0024, VT-IOP-TLS-0024 | planned |
| EN-TLS-023 | TLS | MUST | - | The engine MUST NOT accept SHA-1 or MD5 based signatures in CertificateVerify, ServerKeyExchange, or any... | T | BLK, CONF, IOP | VT-BLK-TLS-0023, VT-CONF-TLS-0023, VT-IOP-TLS-0023 | planned |
| EN-TLS-215 | TLS | MUST | - | The engine MUST implement an approved-only mode, enabled by the device policy APPROVED_ONLY (MGT; SEC... | I | STA | VI-TLS-0215 | planned |
| EN-TLS-218 | TLS | MAY | - | The engine MAY support group SecP256r1MLKEM768 (0x11EB) as an approved-path hybrid, offered after... | I | STA | VI-TLS-0218 | planned |
| EN-TLS-219 | TLS | MUST | - | The engine MUST use only the RFC 8446 deterministic AEAD nonce construction (EN-TLS-041), HKDF (SP 800-56C... | I | STA | VI-TLS-0219 | planned |
| EN-TLS-220 | TLS | MUST | - | When SEC reports a self-test or integrity failure (SEC error state SEC_FAULT, EN-SEC-193) the engine MUST... | I | STA | VI-TLS-0220 | planned |
| EN-TLS-221 | TLS | MUST | - | The default TlsConfig after reset or CONFIG_DEFAULTS MUST be secure: TLS 1.3 only, verify_mode REQUIRED,... | I | STA | VI-TLS-0221 | planned |
| EN-TLS-030 | TLS | MUST | - | Every TLS session MUST be bound 1:1 to a single TCP connection (TCP connection ID) for its whole lifetime. | T | BLK, CONF, FI | VT-BLK-TLS-0030, VT-CONF-TLS-0030, VT-FI-TLS-0030 | planned |
| EN-TLS-031 | TLS | MUST | - | The role (client or server) MUST be fixed at socket configuration: client for sockets that connect(),... | T | BLK, CONF, FI | VT-BLK-TLS-0031, VT-CONF-TLS-0031, VT-FI-TLS-0031 | planned |
| EN-TLS-032 | TLS | MUST | - | A listening socket with TLS enabled MUST pass its TLS configuration (credential set, trust store, ALPN,... | T | BLK, CONF, FI | VT-BLK-TLS-0032, VT-CONF-TLS-0032, VT-FI-TLS-0032 | planned |
| EN-TLS-172 | TLS | MUST | - | TLS MUST open every XPT connection that carries a TLS session itself, through IF-07 open with owner = TLS... | I | STA | VI-TLS-0172 | planned |
| EN-TLS-197 | TLS | MUST | - | TLS MUST NOT call IF-07 accept on a listener while no free session entry and no TLS_REC reservation... | I | STA | VI-TLS-0197 | planned |
| EN-TLS-199 | TLS | MUST | - | A listening-socket template (IF-08 sess_create with the server template role) MUST consume one... | I | STA | VI-TLS-0199 | planned |
| EN-TLS-040 | TLS | MUST | - | The engine MUST reject records whose length exceeds the limits above with record_overflow. | T | BLK, CONF, FI | VT-BLK-TLS-0040, VT-CONF-TLS-0040, VT-FI-TLS-0040 | planned |
| EN-TLS-041 | TLS | MUST | - | The engine MUST maintain separate 64-bit read and write sequence numbers per epoch and MUST NOT wrap them;... | T | BLK, CONF, FI | VT-BLK-TLS-0041, VT-CONF-TLS-0041, VT-FI-TLS-0041 | planned |
| EN-TLS-042 | TLS | MUST | - | The engine MUST enforce AEAD usage limits: for AES-GCM, initiate KeyUpdate after at most 2^24.5 full-size... | T | BLK, CONF, FI | VT-BLK-TLS-0042, VT-CONF-TLS-0042, VT-FI-TLS-0042 | planned |
| EN-TLS-043 | TLS | MUST | - | On any AEAD authentication failure the engine MUST send bad_record_mac and tear down the session; it MUST... | T | BLK, CONF, FI | VT-BLK-TLS-0043, VT-CONF-TLS-0043, VT-FI-TLS-0043 | planned |
| EN-TLS-044 | TLS | MUST | - | The engine MUST deliver application plaintext to the host only after the record containing it has been... | T | BLK, CONF, FI | VT-BLK-TLS-0044, VT-CONF-TLS-0044, VT-FI-TLS-0044 | planned |
| EN-TLS-045 | TLS | MUST | - | The engine MUST support record_size_limit (RFC 8449) and SHOULD support max_fragment_length (RFC 6066) as... | T | BLK, CONF, FI | VT-BLK-TLS-0045, VT-CONF-TLS-0045, VT-FI-TLS-0045 | planned |
| EN-TLS-046 | TLS | MUST | - | In TLS 1.3, the engine MUST ignore (drop) a single change_cipher_spec record of value 0x01 received... | T | BLK, CONF, FI | VT-BLK-TLS-0046, VT-CONF-TLS-0046, VT-FI-TLS-0046 | planned |
| EN-TLS-047 | TLS | MUST | - | The engine MUST reject zero-length handshake and alert records and MUST NOT interleave handshake messages... | T | BLK, CONF, FI | VT-BLK-TLS-0047, VT-CONF-TLS-0047, VT-FI-TLS-0047 | planned |
| EN-TLS-203 | TLS | MAY | - | The engine MAY pad records (TLS_PAD_POLICY: none / to-block-256 / to-max); default none. | I | STA | VI-TLS-0203 | planned |
| EN-TLS-048 | TLS | MUST | - | The engine MUST handle a peer KeyUpdate (update_requested and update_not_requested) and MUST respond to... | T | BLK, CONF, FI | VT-BLK-TLS-0048, VT-CONF-TLS-0048, VT-FI-TLS-0048 | planned |
| EN-TLS-204 | TLS | SHOULD | - | On transmit the engine SHOULD pack host writes into records up to the negotiated maximum, flushing on host... | I | STA | VI-TLS-0204 | planned |
| EN-TLS-176 | TLS | MUST | - | Unless the peer has acknowledged a smaller record_size_limit or max_fragment_length, the receive path MUST... | I | STA | VI-TLS-0176 | planned |
| EN-TLS-050 | TLS | MUST | - | The engine MUST implement the client and server state machines in §6.1 and §6.2; any message not permitted... | T | BLK, CONF | VT-BLK-TLS-0050, VT-CONF-TLS-0050 | planned |
| EN-TLS-051 | TLS | MUST | - | The engine MUST compute the transcript hash over all handshake messages exactly as RFC 8446 §4.4.1,... | T | BLK, CONF | VT-BLK-TLS-0051, VT-CONF-TLS-0051 | planned |
| EN-TLS-052 | TLS | MUST | - | The engine MUST enforce a handshake timeout (TLS_HS_TIMEOUT_MS, default 10000 ms) from handshake start to... | T | BLK, CONF | VT-BLK-TLS-0052, VT-CONF-TLS-0052 | planned |
| EN-TLS-054 | TLS | MUST | - | Finished verification MUST use a constant-time comparison. | T | BLK, CONF | VT-BLK-TLS-0054, VT-CONF-TLS-0054 | planned |
| EN-TLS-055 | TLS | MUST | - | The engine MUST ignore unknown extensions in ClientHello (server) and MUST abort with... | T | BLK, CONF | VT-BLK-TLS-0055, VT-CONF-TLS-0055 | planned |
| EN-TLS-056 | TLS | MUST | - | As client the engine MUST include GREASE values (RFC 8701) unless TLS_GREASE is disabled; as server it... | T | BLK, CONF | VT-BLK-TLS-0056, VT-CONF-TLS-0056 | planned |
| EN-TLS-060 | TLS | MUST | - | All TLS secrets (ECDHE shared secret, early/handshake/master secrets, traffic secrets, traffic keys/IVs,... | T | BLK, CONF, SEC | VT-BLK-TLS-0060, VT-CONF-TLS-0060, VT-SEC-TLS-0060 | planned |
| EN-TLS-061 | TLS | MUST | - | Each secret MUST be zeroized as soon as the RFC 8446 schedule no longer needs it (e.g., handshake secrets... | T | BLK, CONF, SEC | VT-BLK-TLS-0061, VT-CONF-TLS-0061, VT-SEC-TLS-0061 | planned |
| EN-TLS-062 | TLS | MUST | - | Key logging (SSLKEYLOGFILE-style) and any other export of TLS secrets MUST NOT exist in production... | T | SEC, PSI | VT-SEC-TLS-0062, VT-PSI-TLS-0062 | planned; TEST lifecycle part needed (OI-VER-21) |
| EN-TLS-205 | TLS | MAY | - | The engine MAY offer TLS_EXPORT_KEYING_MATERIAL (REG TLS_EXPORTER) returning derived bytes to the host... | I | STA | VI-TLS-0205 | planned |
| EN-TLS-063 | TLS | MUST | - | The engine MUST support resumption via NewSessionTicket in both roles, with psk_dhe_ke as the default and... | T | BLK, CONF, SEC | VT-BLK-TLS-0063, VT-CONF-TLS-0063, VT-SEC-TLS-0063 | planned |
| EN-TLS-064 | TLS | MUST | - | As server, tickets MUST be self-encrypted with a Session Ticket Encryption Key (STEK) held in KEY... | T | BLK, CONF, SEC | VT-BLK-TLS-0064, VT-CONF-TLS-0064, VT-SEC-TLS-0064 | planned |
| EN-TLS-065 | TLS | MUST | - | Ticket lifetime MUST NOT exceed 7 days (604800 s) and defaults to 7200 s; the engine MUST reject tickets... | T | BLK, CONF, SEC | VT-BLK-TLS-0065, VT-CONF-TLS-0065, VT-SEC-TLS-0065 | planned |
| EN-TLS-066 | TLS | MUST | - | As client, cached tickets MUST be bound to (SNI, ALPN set, credential set, trust store ID) and MUST NOT be... | T | BLK, CONF, SEC | VT-BLK-TLS-0066, VT-CONF-TLS-0066, VT-SEC-TLS-0066 | planned |
| EN-TLS-067 | TLS | MUST | - | PSK binders MUST be verified (server) before any use of the PSK, using constant-time comparison. | T | BLK, CONF, SEC | VT-BLK-TLS-0067, VT-CONF-TLS-0067, VT-SEC-TLS-0067 | planned |
| EN-TLS-068 | TLS | MUST | - | The server MUST re-validate on resumption that the ticket's original peer authentication (client cert, if... | T | BLK, CONF, SEC | VT-BLK-TLS-0068, VT-CONF-TLS-0068, VT-SEC-TLS-0068 | planned |
| EN-TLS-070 | TLS | MUST | - | The engine MUST NOT implement or enable 0-RTT in v1: as client it MUST NOT send an early_data extension or... | T | CONF, SEC | VT-CONF-TLS-0070, VT-SEC-TLS-0070 | planned (0-RTT not in v1; ST_UNSUPP; EN-VER-113) |
| EN-TLS-175 | TLS | MUST | - | As server, a ClientHello that carries an early_data extension MUST cause an unexpected_message alert and... | I | STA | VI-TLS-0175 | planned (early_data never accepted; EN-VER-113) |
| EN-TLS-080 | TLS | MUST | - | As client, if the host sets TLS_SNI the engine MUST send it in server_name, and MUST use it (unless... | T | CONF, IOP | VT-CONF-TLS-0080, VT-IOP-TLS-0080 | planned |
| EN-TLS-081 | TLS | MUST | - | As server, the engine MUST select the credential set whose SNI pattern list matches the received... | T | CONF, IOP | VT-CONF-TLS-0081, VT-IOP-TLS-0081 | planned |
| EN-TLS-082 | TLS | MUST | - | As client, the engine MUST abort with no_application_protocol-semantics error EN_TLS_ERR_ALPN if the... | T | CONF, IOP | VT-CONF-TLS-0082, VT-IOP-TLS-0082 | planned |
| EN-TLS-083 | TLS | MUST | - | As server, if the client offers ALPN and the socket has an ALPN list with no overlap, the engine MUST send... | T | CONF, IOP | VT-CONF-TLS-0083, VT-IOP-TLS-0083 | planned |
| EN-TLS-090 | TLS | MUST | - | The engine MUST validate peer certificate chains per RFC 5280 §6 against the trust store bound to the... | T | BLK, CONF | VT-BLK-TLS-0090, VT-CONF-TLS-0090 | planned |
| EN-TLS-091 | TLS | MUST | - | The engine MUST reject any certificate with an unrecognized critical extension. | T | BLK, CONF | VT-BLK-TLS-0091, VT-CONF-TLS-0091 | planned |
| EN-TLS-092 | TLS | MUST | - | Maximum chain depth (excluding trust anchor) MUST be enforced: default 4, configurable 1–8 (TLS_VERIFY_DEPTH). | T | BLK, CONF | VT-BLK-TLS-0092, VT-CONF-TLS-0092 | planned |
| EN-TLS-093 | TLS | MUST | - | The engine MUST support DER-encoded X.509v3 certificates up to TLS_MAX_CERT_LEN (default 4096 bytes each)... | T | BLK, CONF | VT-BLK-TLS-0093, VT-CONF-TLS-0093 | planned |
| EN-TLS-094 | TLS | MUST | - | The engine MUST perform server identity checking per RFC 6125 / RFC 9525: match the reference identity... | T | BLK, CONF | VT-BLK-TLS-0094, VT-CONF-TLS-0094 | planned |
| EN-TLS-095 | TLS | MUST | - | The default verify mode for client sockets MUST be REQUIRED; mode NONE MUST be refused with... | T | BLK, CONF | VT-BLK-TLS-0095, VT-CONF-TLS-0095 | planned |
| EN-TLS-096 | TLS | MUST | - | Validity checks (certificates, OCSP thisUpdate/nextUpdate, CRL nextUpdate) MUST use utc_now with trusted =... | T | BLK, CONF | VT-BLK-TLS-0096, VT-CONF-TLS-0096 | planned |
| EN-TLS-184 | TLS | MUST | - | Ticket age, ticket lifetime, STEK rotation and handshake timeouts MUST be computed from the monotonic... | I | STA | VI-TLS-0184 | planned |
| EN-TLS-185 | TLS | MUST | - | TLS MUST NOT set, step or slew device time from any data supplied by a peer (no use of ServerHello.random... | I | STA | VI-TLS-0185 | planned |
| EN-TLS-186 | TLS | MUST | - | A time change MUST NOT affect sessions already past the Certificate check; it applies to new handshakes only. | I | STA | VI-TLS-0186 | planned |
| EN-TLS-097 | TLS | MUST | - | As client, when TLS_OCSP_STAPLE=REQUIRE the engine MUST request status_request and MUST fail if no valid... | T | BLK, CONF | VT-BLK-TLS-0097, VT-CONF-TLS-0097 | planned |
| EN-TLS-206 | TLS | MAY | - | The host MAY load DER CRLs into a trust store (REG CRED_BEGIN kind 3); the engine checks leaf and... | I | STA | VI-TLS-0206 | planned |
| EN-TLS-207 | TLS | MAY | - | As server, the host MAY provision a stapled OCSP response per credential set (REG CRED_BEGIN kind 4),... | I | STA | VI-TLS-0207 | planned |
| EN-TLS-100 | TLS | MUST | - | As server, when verify mode is OPTIONAL or REQUIRED the engine MUST send CertificateRequest with... | T | BLK, CONF | VT-BLK-TLS-0100, VT-CONF-TLS-0100 | planned |
| EN-TLS-101 | TLS | MUST | - | As client, on CertificateRequest the engine MUST select the socket credential set whose key type satisfies... | T | BLK, CONF | VT-BLK-TLS-0101, VT-CONF-TLS-0101 | planned |
| EN-TLS-102 | TLS | MUST | - | Client-certificate private-key operations (CertificateVerify) MUST be performed inside SEC using a KEY key... | T | BLK, CONF | VT-BLK-TLS-0102, VT-CONF-TLS-0102 | planned |
| EN-TLS-103 | TLS | MUST | - | Post-handshake client authentication (RFC 8446 §4.6.2) MUST NOT be offered or accepted in v1 (the client... | T | BLK, CONF | VT-BLK-TLS-0103, VT-CONF-TLS-0103 | planned |
| EN-TLS-110 | TLS | MUST | - | The provisioning interface MUST NOT provide any command that returns private-key material, PSK material,... | T | HDRV, CONF | VT-HDRV-TLS-0110, VT-CONF-TLS-0110 | planned |
| EN-TLS-111 | TLS | MUST | - | CRED_SET_CREATE MUST fail with EN_TLS_ERR_CRED_MISMATCH if the leaf certificate's public key does not... | T | HDRV, CONF | VT-HDRV-TLS-0111, VT-CONF-TLS-0111 | planned |
| EN-TLS-112 | TLS | MUST | - | Credential and trust-store changes MUST NOT affect sessions already past ServerHello; they apply to new... | T | HDRV, CONF | VT-HDRV-TLS-0112, VT-CONF-TLS-0112 | planned |
| EN-TLS-113 | TLS | MUST | - | Provisioning commands that modify credentials MUST be authorized per SEC §6.6 (host privilege level... | T | HDRV, CONF | VT-HDRV-TLS-0113, VT-CONF-TLS-0113 | planned |
| EN-TLS-120 | TLS | MUST | - | All TLS options except TLS_KEY_UPDATE, gets, and TLS_HANDSHAKE MUST be rejected with EN_TLS_ERR_STATE once... | T | HDRV, CONF | VT-HDRV-TLS-0120, VT-CONF-TLS-0120 | planned |
| EN-TLS-121 | TLS | MUST | - | A peer's close_notify MUST be reported to the host as orderly EOF (recv returns 0); a TCP FIN without... | T | HDRV, CONF | VT-HDRV-TLS-0121, VT-CONF-TLS-0121 | planned |
| EN-TLS-122 | TLS | MUST | - | Every handshake or record failure MUST be reported to the host with a TLS error code (§13.1) plus, when... | T | HDRV, CONF | VT-HDRV-TLS-0122, VT-CONF-TLS-0122 | planned |
| EN-TLS-130 | TLS | MUST | - | The engine MUST send the most specific alert in RFC 8446 §6.2 for the detected condition, as mapped in... | T | CONF, FI | VT-CONF-TLS-0130, VT-FI-TLS-0130 | planned |
| EN-TLS-131 | TLS | MUST | - | Alerts MUST NOT disclose additional information (no free text); for time-source failures and local... | T | CONF, FI | VT-CONF-TLS-0131, VT-FI-TLS-0131 | planned |
| EN-TLS-132 | TLS | MUST | - | The engine MUST treat any received alert other than close_notify and user_canceled as fatal in TLS 1.3;... | T | CONF, FI | VT-CONF-TLS-0132, VT-FI-TLS-0132 | planned |
| EN-TLS-140 | TLS | MUST | - | The engine MUST NOT pull ciphertext from XPT beyond the free space of the session's TLS_REC RX record... | T | BLK | VT-BLK-TLS-0140 | planned |
| EN-TLS-141 | TLS | MUST | - | The engine MUST support ciphertext arriving in arbitrary fragmentation (records split across or coalesced... | T | BLK | VT-BLK-TLS-0141 | planned |
| EN-TLS-174 | TLS | MUST | - | The engine MUST read and validate the 5-byte record header (content type, legacy version, length against... | I | STA | VI-TLS-0174 | planned |
| EN-TLS-173 | TLS | SHOULD | - | If IF-07 offers receive and send low-water options (setopt), TLS SHOULD set the receive low-water mark to... | I | STA | VI-TLS-0173 | planned |
| EN-TLS-177 | TLS | MUST | - | The engine MUST NOT seal a record unless XPT has accepted, or has reported free send space of at least,... | I | STA | VI-TLS-0177 | planned |
| EN-TLS-178 | TLS | MUST | - | On RESET, CLOSED, ERROR or an op completed with ST_ABORTED, the engine MUST free every BufChain it holds... | I | STA | VI-TLS-0178 | planned |
| EN-TLS-179 | TLS | MUST | - | After a fatal local error the engine MUST queue the alert through IF-07 send using a CTRL-pool buffer... | I | STA | VI-TLS-0179 | planned |
| EN-TLS-180 | TLS | SHOULD | - | The engine SHOULD set PUSH on the last send of every handshake flight and of every record that ends a host... | I | STA | VI-TLS-0180 | planned |
| EN-TLS-181 | TLS | MUST | - | A BufChain received from XPT or CRY with flags.err set (poisoned) MUST NOT be delivered to SCE or opened;... | I | STA | VI-TLS-0181 | planned |
| EN-TLS-182 | TLS | MUST | - | The engine MUST NOT deliver more plaintext to SCE than the credit granted by IF-08 rx_credit (per session,... | I | STA | VI-TLS-0182 | planned |
| EN-TLS-183 | TLS | MUST | - | The engine MUST handle ST_AGAIN and ST_NO_BUF from IF-07 and IF-16 as flow control, not as errors, and... | I | STA | VI-TLS-0183 | planned |
| EN-TLS-187 | TLS | MUST | - | The IF-07 data operations used on the record path (recv, recv_done, send) MUST be bound to the RTL fast... | I | STA | VI-TLS-0187 | planned |
| EN-TLS-188 | TLS | MUST | - | Every IF-08 failure MUST carry the owner-range Status 128 + EN_TLS_ERR code (Section 13.1) and, for... | I | STA | VI-TLS-0188 | planned |
| EN-TLS-189 | TLS | MUST | - | IF-08 sess_create MUST validate the whole TlsConfig (list lengths, version/suite/group/sigalg consistency,... | I | STA | VI-TLS-0189 | planned |
| EN-TLS-142 | TLS | MUST | - | The engine MUST access all key material only by KEY handle through IF-09/IF-10; it MUST NOT hold plaintext... | T | BLK | VT-BLK-TLS-0142 | planned |
| EN-TLS-143 | TLS | MUST | - | The engine MUST tolerate asynchronous IF-09 completion and MUST process records of one session in order. | T | BLK | VT-BLK-TLS-0143 | planned |
| EN-TLS-208 | TLS | SHOULD | - | Record AEAD SHOULD be performed by an inline CRY channel operating on PBM buffers without copies other... | I | STA | VI-TLS-0208 | planned |
| EN-TLS-195 | TLS | MUST | - | The engine MUST maintain the counters TC-01..TC-20 and emit the events above with the stated severities,... | I | STA | VI-TLS-0195 | planned |
| EN-TLS-226 | TLS | MUST | - | TLS drop-reason codes on IF-18 / IF-19 MUST use the device-wide DropCode values of IFC 01 v0.11 Section... | I | STA | VI-TLS-0226 | planned (TLS DropCodes 0x1201-0x1203; EN-VER-115; 0x1203 = 0 in v1) |
| EN-TLS-224 | TLS | MUST | - | TLS sessions and their XPT connections (owner = TLS) are device-stack flows: TLS MUST NOT accept... | I | STA | VI-TLS-0224 | planned |
| EN-TLS-225 | TLS | MUST | - | A TLS snapshot record MUST be exactly 64 bytes as in this section, MUST be little-endian, MUST contain... | I | STA | VI-TLS-0225 | planned (TLS_SESSIONS 64-byte LE snapshot; EN-VER-123) |
| EN-TLS-222 | TLS | MUST | - | With N_TLS_SESSIONS = 0 the TLS block is disabled: no TLS_REC pool, handshake scratch, ticket cache,... | I | STA | VI-TLS-0222 | planned |
| EN-TLS-190 | TLS | MUST | - | The engine MUST support exactly N_TLS_SESSIONS concurrent sessions (any role, any state from sess_create... | I | STA | VI-TLS-0190 | planned |
| EN-TLS-191 | TLS | MUST | - | A session MUST reserve its TX and RX record buffers (2 x 16,896 B from the TLS_REC pool) when it is... | I | STA | VI-TLS-0191 | planned |
| EN-TLS-192 | TLS | MUST | - | The engine MUST work with the XPT receive buffer of a TLS-owned connection at the XPT default... | I | STA | VI-TLS-0192 | planned |
| EN-TLS-193 | TLS | MUST | - | Each handshake scratch area MUST be sized TLS_MAX_HS_MSG + 4 + TLS_HS_AUX bytes with TLS_HS_AUX = 8,188 B,... | I | STA | VI-TLS-0193 | planned |
| EN-TLS-053 | TLS | MUST | - | The engine MUST bound the total size of a single handshake message to TLS_MAX_HS_MSG (default 16,384,... | T | BLK, CONF | VT-BLK-TLS-0053, VT-CONF-TLS-0053 | planned |
| EN-TLS-150 | TLS | MUST | - | The engine MUST fail the (N+1)th concurrent request for any limited resource in this section (sessions,... | T | FI, PERF | VT-FI-TLS-0150, VT-PERF-TLS-0150 | blocked-spec (TF-TLS-05) |
| EN-TLS-151 | TLS | MUST | - | Handshake memory MUST be reclaimed when a session reaches CONNECTED, CLOSED or ERROR. | T | FI, PERF | VT-FI-TLS-0151, VT-PERF-TLS-0151 | planned |
| EN-TLS-152 | TLS | MUST | - | The engine MUST bound per-peer pre-authentication work: at most H concurrent server handshakes, and HRR... | T | FI, PERF | VT-FI-TLS-0152, VT-PERF-TLS-0152 | planned |
| EN-TLS-194 | TLS | MUST | - | The engine MUST sustain at least 50 complete TLS 1.3 handshakes per second in the server role, measured... | I | STA | VI-TLS-0194 | planned |
| EN-TLS-196 | TLS | MUST | - | The aggregate throughput targets of EN-ARCH-004 (TLS_AES_128_GCM_SHA256 and TLS_AES_256_GCM_SHA384 with 16... | I | STA | VI-TLS-0196 | planned |
| EN-TLS-223 | TLS | MUST | - | TLS MUST arm at most 2 IF-17 timers per session (one handshake/alert/close slot and one flush slot) and at... | I | STA | VI-TLS-0223 | planned |
| EN-TLS-160 | TLS | MUST | - | The implementation MUST pass the BoringSSL BoGo runner TLS 1.3 test suite subset applicable to the... | T | CONF | VT-CONF-TLS-0160 | planned |
| EN-TLS-161 | TLS | MUST | - | Crypto primitives MUST pass Project Wycheproof vectors for AES-GCM, ChaCha20-Poly1305 (when built), ECDSA,... | T | BLK | VT-BLK-TLS-0161 | planned |
| EN-TLS-162 | TLS | MUST | - | Interoperability MUST be demonstrated in both roles against current OpenSSL, BoringSSL, wolfSSL, mbedTLS,... | T, D | IOP | VT-IOP-TLS-0162 | planned |
| EN-TLS-163 | TLS | MUST | - | The certificate validator MUST pass a path-validation test corpus (e.g., x509-limbo or NIST PKITS subset)... | T | BLK, CONF | VT-BLK-TLS-0163, VT-CONF-TLS-0163 | planned |
| EN-TLS-164 | TLS | MUST | - | The record and handshake parsers MUST be fuzzed (coverage-guided, on the firmware model) with no crashes,... | T | FI | VT-FI-TLS-0164 | planned |
| EN-TLS-165 | TLS | MUST | - | Every requirement ID in this file MUST map to at least one test in VER/50's conformance matrix. *Verify:*... | I | STA | VI-TLS-0165 | planned |
| EN-TLS-214 | TLS | MUST | - | Byte-exact replay of RFC 8448 traces, and any other use of a deterministic DRBG, injected ephemeral keys... | I | STA | VI-TLS-0214 | planned |

Retired (not untraced):
- `EN-TLS-002` [DELETED] TLS 1.2 support is removed: TLS 1.2 is dropped in v1 (Scott, 2026-12-04); the...
- `EN-TLS-003` [DELETED] TLS 1.2 Extended Master Secret and renegotiation_info are removed with TLS 1....
- `EN-TLS-005` [DELETED] The TLS 1.2 downgrade-sentinel rule is removed with TLS 1.2; the ID is not re...
- `EN-TLS-006` [DELETED] The TLS 1.2 key exchange rule is removed with TLS 1.2; the ID is not reused.
- `EN-TLS-013` [DELETED] TLS 1.2 suite support (0xC02B, 0xC02F) is removed with TLS 1.2 (Scott, 2026-1...
- `EN-TLS-071` [DELETED] 0-RTT client opt-in (TLS_EARLY_DATA, MSG_TLS_EARLY) is not in v1 (see EN-TLS-...
- `EN-TLS-072` [DELETED] Server-side 0-RTT acceptance and the device-wide anti-replay store are not in...
- `EN-TLS-073` [DELETED] Flagging early data to the server host and TLS_MAX_EARLY_DATA are not in v1 (...
- `EN-TLS-074` [DELETED] The TLS 1.2 and ticket-binding rules for 0-RTT are not needed while 0-RTT is ...
- `EN-TLS-133` [DELETED] TLS 1.2 warning-alert rate limiting is removed with TLS 1.2 (Scott, 2026-12-0...

### A.11 SEC (31-security.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-SEC-130 | system | MUST | - | test_mode_en, debug_en and the lifecycle encoding MUST be hardware signals distributed to CRY, KEY and PLT... | I | STA | VI-SEC-0130 | planned |
| EN-SEC-001 | CRY | MUST | - | All algorithms in this table marked for signing, key agreement, key encapsulation, wrapping and DRBG MUST... | I, T | STA, BLK | VT-STA-SEC-0001, VT-BLK-SEC-0001 | planned |
| EN-SEC-002 | CRY | MUST | - | The device MUST NOT implement or expose MD5, SHA-1, DES/3DES, RC4, or RSA below 2048 bits for any security... | I, T | STA, BLK | VT-STA-SEC-0002, VT-BLK-SEC-0002 | planned |
| EN-SEC-010 | CRY | MUST | - | CRY MUST provide AES-GCM (128/256-bit keys, 96-bit IV, 128-bit tag) and SHA-256/384 with HMAC and... | T | BLK | VT-BLK-SEC-0010 | planned |
| EN-SEC-011 | CRY | MUST | - | CRY MUST sustain AES-GCM line rate across all active sessions: at least 1 Gb/s full duplex (2 Gb/s... | T | BLK | VT-BLK-SEC-0011 | planned |
| EN-SEC-012 | CRY | MUST | - | PKA MUST provide ECDSA sign and verify and ECDH on P-256 and P-384, X25519, RSA public-key verification... | T | BLK | VT-BLK-SEC-0012 | planned |
| EN-SEC-013 | CRY | MUST | - | CRY MUST accept keys only by KEY handle over the secret plane IF-11; there MUST be no register or memory... | T | BLK | VT-BLK-SEC-0013 | planned |
| EN-SEC-014 | CRY | MUST | - | CRY MUST support at least CRY_CHANNELS = 8 independent job channels, and each job MUST carry a requester... | T | BLK | VT-BLK-SEC-0014 | planned |
| EN-SEC-015 | CRY | MUST | - | Each engine MUST run known-answer self-tests at power-up before first use and on demand via MGT; on a... | T | BLK | VT-BLK-SEC-0015 | planned |
| EN-SEC-016 | CRY | MUST | - | ECDSA signing MUST use deterministic nonces with additional randomness (RFC 6979 hedged) or DRBG nonces,... | T | BLK | VT-BLK-SEC-0016 | planned |
| EN-SEC-017 | CRY | MUST | - | CRY MUST enforce the KEY policy of every key handle on every operation (usage flags, algorithm binding,... | T | BLK | VT-BLK-SEC-0017 | planned |
| EN-SEC-131 | system | MUST | - | Every IF-09 job MUST complete with exactly one completion carrying its job_tag; on failure every output... | I | STA | VI-SEC-0131 | planned |
| EN-SEC-132 | system | MUST | - | AEAD jobs MUST support in-place operation (output chain equal to input chain, TLS 30 EN-TLS-142, ARCH... | I | STA | VI-SEC-0132 | planned |
| EN-SEC-133 | system | MUST | - | CRY MUST provide ML-KEM-768 key generation, encapsulation and decapsulation (FIPS 203) with... | I | STA | VI-SEC-0133 | planned |
| EN-SEC-134 | system | MUST | - | The IF-09 data sizes for the KEM operations (public key 1,184 B, ciphertext 1,088 B, shared secret 32 B,... | I | STA | VI-SEC-0134 | planned |
| EN-SEC-135 | system | MUST | - | AEAD, hash and HMAC jobs MUST operate on chained 256 B cells (CELL_SIZE, ARCH OI-ARCH-19) without copying:... | I | STA | VI-SEC-0135 | planned |
| EN-SEC-136 | system | MUST | - | CRY MUST build with N_AEAD_LANES independent AES-GCM lanes (default 1 at 1G, 2 with FEAT_10G), dispatch... | I | STA | VI-SEC-0136 | planned |
| EN-SEC-137 | system | MUST | - | The aggregate AEAD throughput of EN-SEC-011 MUST hold for any mix of sessions up to N_TLS_SESSIONS,... | I | STA | VI-SEC-0137 | planned |
| EN-SEC-138 | system | MUST | - | Each ML-KEM-768 operation MUST complete in at most 250 microseconds on the PKA at its operating clock... | I | STA | VI-SEC-0138 | planned |
| EN-SEC-139 | system | MUST | - | CRY MUST report its optional capabilities in a read-only capability word (CAP_CHACHA, CAP_ED25519,... | I | STA | VI-SEC-0139 | planned |
| EN-SEC-020 | CRY | MUST | - | The device MUST include a physical noise source designed and characterized per NIST SP 800-90B, with a... | T, A | BLK, PSI | VT-BLK-SEC-0020, VT-PSI-SEC-0020 | planned |
| EN-SEC-021 | CRY | MUST | - | TRNG output MUST be conditioned by a vetted conditioning function (SP 800-90B Section 3.1.5, for example... | T, A | BLK, PSI | VT-BLK-SEC-0021, VT-PSI-SEC-0021 | planned |
| EN-SEC-022 | CRY | MUST | - | The TRNG MUST implement continuous Repetition Count Test and Adaptive Proportion Test (SP 800-90B Section... | T, A | BLK, PSI | VT-BLK-SEC-0022, VT-PSI-SEC-0022 | planned |
| EN-SEC-023 | CRY | MUST | - | On health-test failure the TRNG MUST stop supplying entropy, set TRNG_FAIL, and the DRBG MUST refuse to... | T, A | BLK, PSI | VT-BLK-SEC-0023, VT-PSI-SEC-0023 | planned |
| EN-SEC-024 | CRY | MUST | - | The DRBG MUST be CTR_DRBG with AES-256 and derivation function (SP 800-90A Rev. 1), instantiated with at... | T, A | BLK, PSI | VT-BLK-SEC-0024, VT-PSI-SEC-0024 | planned |
| EN-SEC-025 | CRY | MUST | - | The DRBG MUST reseed from the TRNG at least every 2^20 generate requests and at least every 60 s of... | T, A | BLK, PSI | VT-BLK-SEC-0025, VT-PSI-SEC-0025 | blocked-dft on P-SIL (TF-SEC-05) |
| EN-SEC-026 | CRY | MUST | - | All key generation (device identity, credential keys, ephemeral ECDHE and ML-KEM keys, STEK, IVs and... | T, A | BLK, PSI | VT-BLK-SEC-0026, VT-PSI-SEC-0026 | planned |
| EN-SEC-029 | system | MUST | - | Every consumer of unpredictable values (TCP initial sequence numbers and ephemeral ports, DNS transaction... | I | STA | VI-SEC-0029 | planned |
| EN-SEC-027 | CRY | MUST | - | SEC MUST provide monotonic counters that never decrease across power cycles: the OTP anti-rollback... | T, A | BLK, PSI | VT-BLK-SEC-0027, VT-PSI-SEC-0027 | planned |
| EN-SEC-028 | CRY | MUST | - | utc_now MUST report trusted = false (and source = 0xFF) until time has been set since boot, and MUST never... | T, A | BLK, PSI | VT-BLK-SEC-0028, VT-PSI-SEC-0028 | planned |
| EN-SEC-150 | system | MUST | - | The baseline time source is the host: REG TIME_SET through MGT to IF-17 utc_set. Every other source is... | I | STA | VI-SEC-0150 | planned |
| EN-SEC-151 | system | MUST | - | SEC MUST keep a monotonic floor T_floor = the larger of (a) the build time of the verified firmware (image... | I | STA | VI-SEC-0151 | planned |
| EN-SEC-152 | system | MUST | - | A host utc_set MUST require the CFG privilege class (REG TIME_SET privilege column CFG; blocked when... | I | STA | VI-SEC-0152 | planned |
| EN-SEC-153 | system | MUST | - | While trusted is false the device MUST NOT treat any time as valid for certificate validity or ticket age... | I | STA | VI-SEC-0153 | planned |
| EN-SEC-154 | system | MUST | - | SEC MUST persist T_floor as a flash counter (authenticated, EN-SEC-027) updated at most once per hour and... | I | STA | VI-SEC-0154 | planned |
| EN-SEC-155 | system | MAY | FEAT_SNTP | An on-device SNTP client MAY be built. Because SNTP is unauthenticated it has bounded trust only: it MUST... | I | STA | VI-SEC-0155 | planned |
| EN-SEC-156 | system | MAY | FEAT_NTS | An on-device NTS client (RFC 8915) MAY be built. NTS-KE is a TLS 1.3 client session using the device trust... | I | STA | VI-SEC-0156 | planned |
| EN-SEC-157 | system | MAY | FEAT_ROUGHTIME | An on-device Roughtime client MAY be built. It MUST authenticate responses with at least 2 server public... | I | STA | VI-SEC-0157 | planned |
| EN-SEC-158 | system | MUST | - | T_floor MUST survive ownership transfer with wipe, SEC_ZEROIZE_ALL, RMA and firmware update (the floor is... | I | STA | VI-SEC-0158 | planned |
| EN-SEC-159 | system | MUST | - | In test mode the IF-17 operations tm_scale, tm_warp, tm_freeze and any utc_set MUST NOT change or persist... | I | STA | VI-SEC-0159 | planned |
| EN-SEC-030 | KEY | MUST | - | Keys of any class other than PUBLIC MUST NOT be exportable in plaintext: KEY MUST offer no command,... | T | BLK, SEC | VT-BLK-SEC-0030, VT-SEC-SEC-0030 | planned |
| EN-SEC-031 | KEY | MUST | - | Key attributes (class, algorithm, usage flags, domain binding, persistence, exportable = 0) MUST be fixed... | T | BLK, SEC | VT-BLK-SEC-0031, VT-SEC-SEC-0031 | planned |
| EN-SEC-032 | KEY | MUST | - | KEY MUST provide in secure key RAM, not addressable by the main CPU: at least 16 persistent CREDENTIAL... | T | BLK, SEC | VT-BLK-SEC-0032, VT-SEC-SEC-0032 | planned |
| EN-SEC-033 | KEY | MUST | - | The HUK MUST be unique per device, generated from an on-die TRNG or PUF (never injected by a tester in a... | T | BLK, SEC | VT-BLK-SEC-0033, VT-SEC-SEC-0033 | planned |
| EN-SEC-034 | KEY | MUST | - | Derived keys MUST be derived with the SP 800-108 KDF (HMAC-SHA-256, counter mode) using distinct labels... | T | BLK, SEC | VT-BLK-SEC-0034, VT-SEC-SEC-0034 | planned |
| EN-SEC-035 | KEY | MUST | - | Handles MUST include a generation counter so a stale handle after deletion or reuse is rejected... | T | BLK, SEC | VT-BLK-SEC-0035, VT-SEC-SEC-0035 | planned |
| EN-SEC-036 | KEY | MUST | - | Persistent non-PUBLIC keys MUST be stored outside SEC only as blobs wrapped with the Storage KEK using... | T | BLK, SEC | VT-BLK-SEC-0036, VT-SEC-SEC-0036 | planned |
| EN-SEC-037 | KEY | MUST | - | Persistent credential and trust-store metadata (TLS 30 Section 12) and the credential objects of OI-SEC-14... | T | BLK, SEC | VT-BLK-SEC-0037, VT-SEC-SEC-0037 | planned |
| EN-SEC-044 | KEY | MUST | - | KEY MUST accept a credential or PSK secret as a wrapped blob (Section 6.5, REG KEY_IMPORT_WRAPPED /... | T | BLK, SEC | VT-BLK-SEC-0044, VT-SEC-SEC-0044 | planned (plaintext PSK policy; EN-VER-122; TF-API-07 closed) |
| EN-SEC-038 | KEY | MUST | - | KEY MUST enforce domain binding: EPHEMERAL keys bound to one TLS session id; TLS_ONLY keys usable only by... | T | BLK, SEC | VT-BLK-SEC-0038, VT-SEC-SEC-0038 | planned |
| EN-SEC-039 | KEY | MUST | - | Host commands that create, delete or import keys and credentials MUST require the host privilege... | T | BLK, SEC | VT-BLK-SEC-0039, VT-SEC-SEC-0039 | planned |
| EN-SEC-040 | KEY | MUST | - | SEC MUST zeroize EPHEMERAL keys on session end, all secure key RAM on reset, on entering SEC_FAULT, on... | T | BLK, SEC | VT-BLK-SEC-0040, VT-SEC-SEC-0040 | planned |
| EN-SEC-041 | KEY | MUST | - | A host-invoked SEC_ZEROIZE_ALL command (CRED_ADMIN, REG opcode 0xCB) MUST destroy all CREDENTIAL and... | T | BLK, SEC | VT-BLK-SEC-0041, VT-SEC-SEC-0041 | planned |
| EN-SEC-042 | KEY | MUST | - | SEC MUST keep an append-only audit log in flash of security-relevant events (debug unlock, test-mode entry... | T | BLK, SEC | VT-BLK-SEC-0042, VT-SEC-SEC-0042 | planned |
| EN-SEC-043 | KEY | MUST | - | The audit log MUST be readable by the host through MGT as raw entries plus a chain-verify status computed... | T | BLK, SEC | VT-BLK-SEC-0043, VT-SEC-SEC-0043 | planned |
| EN-SEC-050 | KEY | MUST | - | Each device MUST hold a factory DevID (IEEE 802.1AR style) key pair (ECDSA P-384, IDENTITY class, FACTORY... | T, D | PSI | VT-PSI-SEC-0050 | planned |
| EN-SEC-051 | KEY | MUST | - | The DevID private key MUST NOT ever exist outside SEC, including during manufacturing. | T, D | PSI | VT-PSI-SEC-0051 | planned |
| EN-SEC-052 | KEY | MUST | - | The device MUST offer an attestation command (SEC_ATTEST, REG opcode 0x2F, with a 32-byte host nonce)... | T, D | PSI | VT-PSI-SEC-0052 | planned |
| EN-SEC-053 | system | MUST | - | The attestation report MUST be generated only from values held by SEC (OTP, SCTL, boot measurement... | T, D | PSI | VT-PSI-SEC-0053 | planned |
| EN-SEC-054 | system | MUST | - | No DevID, credential or ROOT key may be generated while the test-mode taint of EN-SEC-146 is set; key... | T, D | PSI | VT-PSI-SEC-0054 | planned |
| EN-SEC-060 | BOOT | MUST | - | SROM MUST be immutable mask ROM and MUST be the only code executed out of reset. | T | DEV, SEC | VT-DEV-SEC-0060, VT-SEC-SEC-0060 | planned |
| EN-SEC-061 | BOOT | MUST | - | SROM MUST verify both signatures of the BL2 image (ECDSA P-384 with SHA-384 and ML-DSA-65, Section 8.6)... | T | DEV, SEC | VT-DEV-SEC-0061, VT-SEC-SEC-0061 | planned |
| EN-SEC-062 | BOOT | MUST | - | OTP MUST hold at least 4 ROTPK hash slots with per-slot revocation fuses; slot 0 holds the creator root,... | T | DEV, SEC | VT-DEV-SEC-0062, VT-SEC-SEC-0062 | planned |
| EN-SEC-063 | BOOT | MUST | - | Each boot stage MUST verify the next stage's signature, image type, hardware compatibility ID and the... | T | DEV, SEC | VT-DEV-SEC-0063, VT-SEC-SEC-0063 | planned |
| EN-SEC-064 | BOOT | MUST | - | On verification failure in SECURED state, the boot stage MUST NOT execute the image and MUST try the... | T | DEV, SEC | VT-DEV-SEC-0064, VT-SEC-SEC-0064 | planned |
| EN-SEC-065 | BOOT | MUST | - | Boot measurement (SHA-384 of each verified image) MUST be recorded in SEC for attestation (Section 7). | T | DEV, SEC | VT-DEV-SEC-0065, VT-SEC-SEC-0065 | planned |
| EN-SEC-066 | BOOT | MUST | - | Before main firmware starts, the bootloader MUST set the one-way boot-complete latch, after which... | T | DEV, SEC | VT-DEV-SEC-0066, VT-SEC-SEC-0066 | planned |
| EN-SEC-067 | BOOT | MUST | - | Signing private keys MUST be held in an HSM or equivalent hardware token; the signing tools MUST support... | T | DEV, SEC | VT-DEV-SEC-0067, VT-SEC-SEC-0067 | planned |
| EN-SEC-170 | system | MUST | - | Firmware images MUST NOT be encrypted. The header flag ENCRYPTED is reserved: it MUST be zero, an image... | I | STA | VI-SEC-0170 | planned |
| EN-SEC-171 | system | MUST | - | The image format (header, signature block, key manifest, ownership blocks) and the signing and packaging... | I | STA | VI-SEC-0171 | planned |
| EN-SEC-172 | system | SHOULD | - | Released firmware SHOULD be built reproducibly (bit-identical output from the published source and... | I | STA | VI-SEC-0172 | planned |
| EN-SEC-173 | system | MUST | - | No secret value (key, token, password, manufacturing seed) MAY be present in published source, binaries,... | I | STA | VI-SEC-0173 | planned |
| EN-SEC-068 | BOOT | MUST | - | Each image header MUST carry a 32-bit security version (SVN); boot MUST refuse any image whose SVN is... | T | DEV, SEC | VT-DEV-SEC-0068, VT-SEC-SEC-0068 | planned |
| EN-SEC-069 | BOOT | MUST | - | An OTP anti-rollback counter MUST advance (thermometer-coded fuses) only after the new image has booted... | T | DEV, SEC | VT-DEV-SEC-0069, VT-SEC-SEC-0069 | planned |
| EN-SEC-160 | system | MUST | - | BL2 MUST verify main firmware, the CRY microcode and the key manifests only under the owner authority... | I | STA | VI-SEC-0160 | planned |
| EN-SEC-161 | system | MUST | - | A transfer window MUST open only by SEC_OWNER_UNLOCK (REG 40 v0.4 opcode 0x30, privilege FW, EN-SEC-230)... | I | STA | VI-SEC-0161 | planned |
| EN-SEC-162 | system | MUST | - | SEC_OWNER_CLAIM (REG 40 v0.4 opcode 0x31, privilege FW, mailbox only) is accepted only while... | I | STA | VI-SEC-0162 | planned |
| EN-SEC-163 | system | MUST | - | Wipe-on-transfer is mandatory: a successful SEC_OWNER_CLAIM (and an owner-reset strap event, EN-SEC-174)... | I | STA | VI-SEC-0163, VT-SEC-VER-0135, VT-FI-VER-0135 | planned (EN-VER-135; power-loss end state blocked-spec, OI-VER-36) |
| EN-SEC-164 | system | MUST | - | Anti-rollback and transfer: the creator and owner SVN counters (Section 8.4) are never decreased or reset... | I | STA | VI-SEC-0164 | planned |
| EN-SEC-165 | system | MUST | - | Every ownership state change MUST be visible: REG SEC_STATUS.OWNER_STATE (REG 40 v0.4), an IF-19 event... | I | STA | VI-SEC-0165 | planned |
| EN-SEC-166 | system | MUST | - | The OTP controller MUST enforce per-region access rules in hardware: HUK region readable only by the KEY... | I | STA | VI-SEC-0166 | planned |
| EN-SEC-167 | system | SHOULD | - | Hard ownership is allowed in v1 but is not required: a CLAIM with HARD_OWNERSHIP set MAY burn the owner's... | I | STA | VI-SEC-0167 | planned |
| EN-SEC-174 | system | MAY | - | A board MAY implement an owner-reset strap (sampled once at reset, with debounce) that recovers from a... | I | STA | VI-SEC-0174 | planned |
| EN-SEC-230 | system | MUST | - | Privilege and state gates for the REG 40 v0.4 ownership and test-mode opcodes (answers OI-REG-25):... | I | STA | VI-SEC-0230 | planned |
| EN-SEC-231 | system | MUST | - | Ownership and test-mode tokens MUST be hybrid, consistent with the boot chain (EN-SEC-061, 198): every... | I | STA | VI-SEC-0231 | planned |
| EN-SEC-168 | system | MUST | FEAT_PQ_SIG | Every boot and firmware image (BL2, main firmware, CRY microcode, recovery) MUST carry a hybrid signature... | T, I | DEV, SEC, BLK, FI, STA | VT-DEV-SEC-0168, VT-SEC-SEC-0168, VT-BLK-SEC-0168, VT-FI-SEC-0168, VI-SEC-0168, VT-DEV-VER-0129, VT-SEC-VER-0129, VT-BLK-VER-0129, VT-FI-VER-0129 | planned (EN-VER-129, EN-VER-134 per stage, SV-42; EN-ARCH-024) |
| EN-SEC-169 | system | MAY | - | LMS (SP 800-208) in SROM is not used in v1: hybrid ML-DSA-65 is required at every stage, including SROM,... | I | STA | VI-SEC-0169 | planned |
| EN-SEC-203 | system | MUST | - | ML-DSA-65 signature verification MUST be implemented in the CRY/PKA hardware (or in a CRY mask ROM) and... | I | STA | VI-SEC-0203 | planned |
| EN-SEC-070 | BOOT | MUST | - | Lifecycle state MUST be encoded in OTP such that transitions are one-way (forward only) and any... | T | PSI, SEC | VT-PSI-SEC-0070, VT-SEC-SEC-0070 | planned |
| EN-SEC-071 | BOOT | MUST | - | Transition SECURED to RMA MUST require an RMA token signed by a manufacturer RMA key bound to the device... | T | PSI, SEC | VT-PSI-SEC-0071, VT-SEC-SEC-0071 | planned |
| EN-SEC-072 | BOOT | MUST | - | Production firmware MUST refuse to operate network-facing TLS in TEST or RAW state unless the image is a... | T | PSI, SEC | VT-PSI-SEC-0072, VT-SEC-SEC-0072 | blocked-spec (TF-SEC-09) |
| EN-SEC-175 | system | MUST | - | The transition TEST to PROVISIONING MUST be refused by SCTL unless test mode has exited (latch clear,... | I | STA | VI-SEC-0175 | planned |
| EN-SEC-140 | system | MUST | - | The hardware signal test_mode_en MUST equal (lifecycle decoded from OTP is TEST) AND (the volatile... | I | STA | VI-SEC-0140 | planned |
| EN-SEC-141 | system | MUST | - | Entry authentication: SEC_TM_ENTER (REG 40 v0.4 opcode 0x32, privilege FW, EN-SEC-230) is a... | I | STA | VI-SEC-0141 | planned |
| EN-SEC-142 | system | MUST | - | Zeroization on entry: before the latch is set SEC MUST (a) zeroize all secure key RAM, (b) zeroize the... | I | STA | VI-SEC-0142 | planned |
| EN-SEC-143 | system | MUST | - | The test-mode features, and the only ones, are: the deterministic DRBG (IF-12 tm_seed, tm_reseed,... | I | STA | VI-SEC-0143 | planned |
| EN-SEC-144 | system | MUST | - | Exit: test mode ends on SEC_TM_EXIT (REG 40 v0.4 opcode 0x33), on any reset or power cycle, on tamper or... | I | STA | VI-SEC-0144 | planned |
| EN-SEC-145 | system | MUST | - | Audit logging of test mode: each entry and exit MUST record (what) event, requested feature mask,... | I | STA | VI-SEC-0145 | planned |
| EN-SEC-146 | system | MUST | - | Sticky taint: from the first entry the device is tainted; tm_status.tainted reports it until the lifecycle... | I | STA | VI-SEC-0146 | planned |
| EN-SEC-147 | system | MUST | - | Non-security diagnostics are not test mode (ARCH EN-ARCH-021): they MUST work in every lifecycle state... | I | STA | VI-SEC-0147 | planned |
| EN-SEC-148 | system | MUST | - | SEC MUST keep the interface between the two layers explicit: no block may implement its own test-mode... | I | STA | VI-SEC-0148 | planned |
| EN-SEC-149 | system | SHOULD | - | Test-mode sessions SHOULD be time-limited by hardware (TM_MAX_S, default 3600 s) after which the latch... | I | STA | VI-SEC-0149 | planned |
| EN-SEC-200 | system | MUST | - | No test or diagnostic operation, in any lifecycle state other than TEST with test mode active, MAY reveal... | I | STA | VI-SEC-0200 | planned |
| EN-SEC-080 | BOOT | MUST | - | The device MUST accept firmware only via the authenticated update path; images MUST be fully verified... | T | DEV, FI, SEC | VT-DEV-SEC-0080, VT-FI-SEC-0080, VT-SEC-SEC-0080 | planned |
| EN-SEC-081 | BOOT | MUST | - | The device MUST keep two firmware slots (A/B) for main firmware so that the running image is never... | T | DEV, FI, SEC | VT-DEV-SEC-0081, VT-FI-SEC-0081, VT-SEC-SEC-0081 | planned |
| EN-SEC-082 | BOOT | MUST | - | A newly activated image MUST boot in TRIAL state with a bounded attempt count (default 3) and an armed... | T | DEV, FI, SEC | VT-DEV-SEC-0082, VT-FI-SEC-0082, VT-SEC-SEC-0082 | planned |
| EN-SEC-083 | BOOT | MUST | - | The anti-rollback counter MUST be advanced only after COMMIT (EN-SEC-069), so revert remains possible... | T | DEV, FI, SEC | VT-DEV-SEC-0083, VT-FI-SEC-0083, VT-SEC-SEC-0083 | planned |
| EN-SEC-084 | BOOT | MUST | - | Firmware update commands MUST require host privilege FW_ADMIN (REG opcodes 0x29 to 0x2E, privilege class... | T | DEV, FI, SEC | VT-DEV-SEC-0084, VT-FI-SEC-0084, VT-SEC-SEC-0084 | planned |
| EN-SEC-085 | BOOT | MAY | - | Downgrade to a lower firmware version with SVN not below the counter MAY be allowed by policy... | T | DEV, FI, SEC | VT-DEV-SEC-0085, VT-FI-SEC-0085, VT-SEC-SEC-0085 | planned |
| EN-SEC-086 | BOOT | MUST | - | If no slot verifies, the device MUST enter recovery mode: a minimal signed recovery image (creator domain)... | T | DEV, FI, SEC | VT-DEV-SEC-0086, VT-FI-SEC-0086, VT-SEC-SEC-0086 | planned |
| EN-SEC-087 | BOOT | MUST | - | Recovery images MUST pass the same signature and anti-rollback checks as normal images. | T | DEV, FI, SEC | VT-DEV-SEC-0087, VT-FI-SEC-0087, VT-SEC-SEC-0087 | planned |
| EN-SEC-090 | BOOT | MUST | - | In SECURED state, JTAG/SWD and any manufacturing test or scan interface MUST be disabled in hardware out... | T | PSI, SEC | VT-PSI-SEC-0090, VT-SEC-SEC-0090 | planned |
| EN-SEC-091 | BOOT | MUST | - | Authenticated debug unlock in SECURED MUST use a challenge-response: SCTL emits a 32-byte DRBG nonce plus... | T | PSI, SEC | VT-PSI-SEC-0091, VT-SEC-SEC-0091 | planned |
| EN-SEC-092 | BOOT | MUST | - | Any debug unlock in SECURED MUST be recorded (audit chain and MGT event) and MUST be reflected in... | T | PSI, SEC | VT-PSI-SEC-0092, VT-SEC-SEC-0092 | planned |
| EN-SEC-093 | BOOT | MUST | - | Scan chains MUST exclude or reset key-holding flops when scan mode is entered. | T | PSI, SEC | VT-PSI-SEC-0093, VT-SEC-SEC-0093 | planned |
| EN-SEC-094 | BOOT | MUST | - | Production firmware MUST NOT expose an interactive shell on UART or console, and no log or telemetry... | T | PSI, SEC | VT-PSI-SEC-0094, VT-SEC-SEC-0094 | planned |
| EN-SEC-100 | CRY | MUST | - | All operations on secret data (AES, GHASH, ChaCha and Poly1305, HMAC, ECC scalar multiplication, ECDSA,... | A, T | BLK, SEC, PSI | VT-BLK-SEC-0100, VT-SEC-SEC-0100, VT-PSI-SEC-0100 | blocked-spec (TF-SEC-02) |
| EN-SEC-101 | CRY | MUST | - | ECC scalar multiplication MUST use a regular ladder or fixed-window algorithm with scalar blinding and... | A, T | BLK, SEC, PSI | VT-BLK-SEC-0101, VT-SEC-SEC-0101, VT-PSI-SEC-0101 | planned |
| EN-SEC-102 | CRY | MUST | - | AES hardware MUST include first-order DPA countermeasures (masking or equivalent) for keys of IDENTITY,... | A, T | BLK, SEC, PSI | VT-BLK-SEC-0102, VT-SEC-SEC-0102, VT-PSI-SEC-0102 | planned |
| EN-SEC-103 | CRY | MUST | - | SEC MUST include voltage, clock-glitch and temperature sensors; triggering MUST cause zeroization of... | A, T | BLK, SEC, PSI | VT-BLK-SEC-0103, VT-SEC-SEC-0103, VT-PSI-SEC-0103 | blocked-spec (TF-SEC-03) |
| EN-SEC-104 | CRY | MUST | - | Security-critical decisions in SROM and BL2 (signature result, lifecycle, debug enable, owner state) MUST... | I, A | STA | VA-SEC-0104 | planned; method I+A (TF-SEC-04) |
| EN-SEC-105 | CRY | MUST | - | Signature generation MUST be followed by verification (EN-SEC-016) and RSA-CRT results verified, to defeat... | T | BLK, SEC | VT-BLK-SEC-0105, VT-SEC-SEC-0105 | planned |
| EN-SEC-106 | system | MUST | - | The latency of an AEAD open, HMAC or comparison job MUST depend only on the job length and not on whether... | T | BLK, SEC | VT-BLK-SEC-0106, VT-SEC-SEC-0106 | planned |
| EN-SEC-110 | system | MUST | - | Host DMA MUST be restricted by the host interface to host-designated buffer regions; the device MUST NOT... | T | DEV, SEC | VT-DEV-SEC-0110, VT-SEC-SEC-0110 | planned |
| EN-SEC-111 | system | MUST | - | All host mailbox commands MUST be length- and range-checked before processing; malformed commands MUST... | T | DEV, SEC | VT-DEV-SEC-0111, VT-SEC-SEC-0111 | planned |
| EN-SEC-112 | system | MUST | - | Main firmware MUST run with an MPU or MMU configuration enforcing W^X and separating network-parsing tasks... | T | DEV, SEC | VT-DEV-SEC-0112, VT-SEC-SEC-0112 | planned |
| EN-SEC-113 | system | MUST | - | Plaintext socket data for one connection MUST NOT be readable by another connection's context; buffers... | T | DEV, SEC | VT-DEV-SEC-0113, VT-SEC-SEC-0113 | planned |
| EN-SEC-210 | system | MUST | - | Buffer ownership: host-path frames MUST live only in cells of the dedicated PBM pools PKT_RX and PKT_TX... | I | STA | VI-SEC-0210 | planned |
| EN-SEC-211 | system | MUST | - | Classifier and steering: the PSW/MAC classifier MUST assign every received frame exactly one destination... | I | STA | VI-SEC-0211 | planned |
| EN-SEC-212 | system | MUST | - | Memory protection: the HIF L2 DMA engine and the host-path datapath MUST have no bus or interface access... | I | STA | VI-SEC-0212 | planned |
| EN-SEC-213 | system | MUST | - | Plaintext and secrets: no host-path descriptor, completion, register or status MAY refer to, carry or... | I | STA | VI-SEC-0213 | planned |
| EN-SEC-214 | system | MUST | - | Egress source validation: every frame the host path hands to PSW/MAC for transmit MUST pass a hardware... | I | STA | VI-SEC-0214 | planned |
| EN-SEC-215 | system | MUST | - | Injection into device-stack flows: host-path frames MUST NOT be able to reach, impersonate or disturb a... | I | STA | VI-SEC-0215 | planned |
| EN-SEC-216 | system | MUST | - | Control frames: the egress filter MUST drop host-path frames with ethertype 0x8808 (MAC control: PAUSE and... | I | STA | VI-SEC-0216 | planned |
| EN-SEC-217 | system | MUST | - | Privileged configuration: classifier rules, MAC_host, host allowed MAC and VLAN lists, ALLOW_* flags,... | I | STA | VI-SEC-0217 | planned |
| EN-SEC-218 | system | MUST | - | Promiscuous and mirroring restrictions: promiscuous mode of the host path (delivery of frames not... | I | STA | VI-SEC-0218 | planned |
| EN-SEC-219 | system | MUST | - | No hairpin by default: a host-path frame whose destination MAC is MAC_dev or whose destination IP is a... | I | STA | VI-SEC-0219 | planned |
| EN-SEC-220 | system | MUST | - | The host path MUST NOT be able to starve or deny service to the device stack: (a) the PKT_RX and PKT_TX... | I | STA | VI-SEC-0220 | planned |
| EN-SEC-221 | system | MUST | - | A fault, overflow, reset or bus error on the host path MUST remain confined to its rings and pool: it MUST... | I | STA | VI-SEC-0221 | planned |
| EN-SEC-222 | system | MUST | - | Descriptor validation: before any DMA the HIF MUST copy the descriptor into device-internal storage (no... | I | STA | VI-SEC-0222 | planned |
| EN-SEC-223 | system | MUST | - | Bus-master window and IOMMU assumptions: on PCIe the device issues DMA only to addresses inside the ring... | I | STA | VI-SEC-0223 | planned |
| EN-SEC-224 | system | MUST | - | No device-internal addresses are exposed: descriptors, completions, doorbells, status and error codes... | I | STA | VI-SEC-0224 | planned |
| EN-SEC-225 | system | MUST | - | Ring reset and teardown: on ring disable, function-level reset, REG reset levels R2/R3, bus error, host... | I | STA | VI-SEC-0225 | planned |
| EN-SEC-226 | system | MUST | - | Host-supplied ring metadata (producer and consumer indexes, doorbell values, descriptor counts) is... | I | STA | VI-SEC-0226 | planned |
| EN-SEC-227 | system | MUST | - | Frames on L2 rings MUST never be parsed as commands or reach REG, MGT, IF-15, SEC or test-mode controls;... | I | STA | VI-SEC-0227 | planned |
| EN-SEC-228 | system | MUST | - | Audit and visibility: every change of host-path configuration (EN-SEC-217), every ring ERROR and every... | I | STA | VI-SEC-0228 | planned |
| EN-SEC-232 | system | MUST | - | A frame dropped by the egress filter (EN-SEC-214) or the token bucket MUST complete to the host as an... | I | STA | VI-SEC-0232 | planned |
| EN-SEC-233 | system | MUST | - | ARP/NDP (OI-L3-24 (a)): a request or reply whose target (ARP target protocol address, ND target address,... | I | STA | VI-SEC-0233 | planned |
| EN-SEC-234 | system | MUST | - | Port ownership as a 5-tuple match (OI-L3-24 (b)): a classifier match on (IP protocol, destination IP,... | I | STA | VI-SEC-0234 | planned |
| EN-SEC-238 | system | MUST | FEAT_SHARED_MAC | Shared-MAC mode is optional in v1 under the tag FEAT_SHARED_MAC (requested of ARCH, OI-SEC-37). The mode... | I | STA | VI-SEC-0238 | planned (FEAT_SHARED_MAC controls; EN-VER-120, SV-41) |
| EN-SEC-239 | system | MUST | - | Shared-IP mode under separate MACs (the two stacks using the same IP address or addresses, still with... | I | STA | VI-SEC-0239 | planned |
| EN-SEC-240 | system | MUST | FEAT_SHARED_MAC | Whenever FEAT_SHARED_MAC is enabled, the classifier MUST steer by ownership, not by destination MAC: a... | I | STA | VI-SEC-0240 | planned (SHARED unmatched unicast DROP; EN-VER-120; TF-L3-08) |
| EN-SEC-241 | system | MUST | FEAT_SHARED_MAC | Whenever FEAT_SHARED_MAC is enabled, the host egress filter MUST treat the shared station address as a... | I | STA | VI-SEC-0241 | planned |
| EN-SEC-242 | system | MUST | - | The ownership map (MACs, addresses, device-owned ports and ephemeral range, DHCP client identities) MUST... | I | STA | VI-SEC-0242 | planned |
| EN-SEC-243 | system | MUST | FEAT_SHARED_MAC | FEAT_SHARED_MAC MUST be lockable off: an ADMIN_LOCK bit (proposed SHARED_MAC_OFF, REG to encode) that,... | I | STA | VI-SEC-0243 | planned |
| EN-SEC-244 | system | MUST | - | Link-layer key isolation for the reserved Wi-Fi path: IF-32 key_lnk (owner: KEY; FEAT_WIFI only) MAY carry... | I | STA | VI-SEC-0244 | planned |
| EN-SEC-236 | system | MUST | - | Shared-IP fragments (OI-L3-24 (e)): because the classifier cannot see ports in a non-first fragment, all... | I | STA | VI-SEC-0236 | planned |
| EN-SEC-237 | system | MUST | - | DHCP (OI-L3-24 (f)): the host path MUST NEVER be delivered a DHCPv4 or DHCPv6 message of a device-stack... | I | STA | VI-SEC-0237 | planned |
| EN-SEC-229 | system | MUST | - | Negative tests (VER): from the host path, attempts to read or write each of CRY, KEY, OTP, SCTL, REG, MGT,... | I | STA | VI-SEC-0229 | planned |
| EN-SEC-120 | system | MUST | - | CRY implementations MUST pass NIST ACVP and CAVP vectors and Wycheproof vectors for every approved... | T | BLK, SEC, PSI | VT-BLK-SEC-0120, VT-SEC-SEC-0120, VT-PSI-SEC-0120 | planned (ACVP+Wycheproof incl. hybrid combiner; EN-VER-107) |
| EN-SEC-121 | system | MUST | - | The TRNG MUST be validated with an SP 800-90B entropy assessment on raw data taken through the test-mode... | T | BLK, SEC, PSI | VT-BLK-SEC-0121, VT-SEC-SEC-0121, VT-PSI-SEC-0121 | planned; TF-SEC-08 |
| EN-SEC-122 | system | MUST | - | Secure boot MUST be tested with: bad signature, bad post-quantum signature, revoked ROTPK, wrong HW ID,... | T | BLK, SEC, PSI | VT-BLK-SEC-0122, VT-SEC-SEC-0122, VT-PSI-SEC-0122 | planned |
| EN-SEC-123 | system | MUST | - | Key non-exportability and the test-mode and diagnostic gates MUST be verified by negative tests on every... | T | BLK, SEC, PSI | VT-BLK-SEC-0123, VT-SEC-SEC-0123, VT-PSI-SEC-0123 | planned; parts per lifecycle (TF-SEC-06) |
| EN-SEC-124 | system | MUST | - | Constant-time behavior MUST be verified with the thresholds of EN-SEC-100 (TVLA /t/ below 4.5 over at... | T, A | BLK, SEC, PSI | VT-BLK-SEC-0124, VT-SEC-SEC-0124, VT-PSI-SEC-0124 | planned |
| EN-SEC-125 | system | MUST | - | Every requirement ID in this file MUST map to at least one test in VER 50. | I | STA | VI-SEC-0125 | planned |
| EN-SEC-126 | system | MUST | - | The test-mode entry and exit procedure, the ownership transfer (unlock, claim, mandatory wipe, rejected... | I | STA | VI-SEC-0126 | planned |
| EN-SEC-199 | system | MUST | - | The FIPS 140-3 cryptographic module is the entire Eithernet device (the whole chip, single-chip... | I | STA | VI-SEC-0199 | planned (module boundary = whole chip; OI-VER-33 closed) |
| EN-SEC-190 | system | MUST | - | SEC MUST implement an approved-only mode, enabled by the device policy APPROVED_ONLY (MGT, privilege CFG;... | I | STA | VI-SEC-0190 | planned (approved-mode indicator; EN-VER-121) |
| EN-SEC-191 | system | MUST | - | In approved mode the module MUST implement exactly the approved and hybrid services of the table... | I | STA | VI-SEC-0191 | planned (APPROVED_ONLY; EN-VER-121) |
| EN-SEC-201 | system | MUST | - | FIPS roles map onto REG privilege classes (ISO/IEC 19790 roles; identity-based authentication is used... | I | STA | VI-SEC-0201 | planned |
| EN-SEC-202 | system | SHOULD | - | The provisional overall FIPS 140-3 target is Level 2 (single-chip embodiment), with a Level 3-ready... | I | STA | VI-SEC-0202 | planned |
| EN-SEC-192 | system | MUST | - | Cryptographic algorithm self-tests (CASTs) per FIPS 140-3 IG 10.3.A MUST complete before the first... | I | STA | VI-SEC-0192 | planned (CASTs incl. ML-KEM and ML-DSA; EN-VER-107) |
| EN-SEC-193 | system | MUST | - | Error state: on any self-test failure, conditional-test failure, TRNG persistent health failure or... | I | STA | VI-SEC-0193 | planned |
| EN-SEC-194 | system | MUST | - | Conditional tests: a pairwise consistency test (PCT) before first export or first operational use of every... | I | STA | VI-SEC-0194 | planned |
| EN-SEC-195 | system | MUST | - | Sensitive security parameter management: SSPs MUST be generated by the approved DRBG, enter and leave the... | I | STA | VI-SEC-0195 | planned |
| EN-SEC-196 | system | MUST | - | Module status: SEC MUST indicate approved mode, self-test status (running, passed, failed) and version... | I | STA | VI-SEC-0196 | planned |
| EN-SEC-197 | system | MUST | - | The entropy source and DRBG of EN-SEC-020 to EN-SEC-025 MUST be documented to the level an SP 800-90B... | I | STA | VI-SEC-0197 | planned |
| EN-SEC-198 | system | SHOULD | - | The project SHOULD maintain, alongside the specification, the artifacts a later validation needs (security... | I | STA | VI-SEC-0198 | planned |
| EN-SEC-180 | system | MUST | - | Secure by default: the delivered default configuration MUST have debug locked (SECURED), no default... | I | STA | VI-SEC-0180 | planned |
| EN-SEC-181 | system | MUST | - | SBOM: every firmware release MUST ship a machine-readable software bill of materials (SPDX or CycloneDX)... | I | STA | VI-SEC-0181 | planned |
| EN-SEC-182 | system | MUST | - | Vulnerability-handling hooks: the device MUST report to the host (REG IDENTIFY and FW_STATUS) and in... | I | STA | VI-SEC-0182 | planned |
| EN-SEC-183 | system | SHOULD | - | The project SHOULD publish a coordinated vulnerability disclosure policy and a security contact with the... | I | STA | VI-SEC-0183 | planned |
| EN-SEC-184 | system | MUST | - | Support period: the project MUST document a security-support period of at least five years from first... | I | STA | VI-SEC-0184 | planned |
| EN-SEC-185 | system | MUST | - | Security logging and data erasure: the audit chain of Section 6.8 provides security-event records, and the... | I | STA | VI-SEC-0185 | planned |
| EN-SEC-186 | system | MUST | - | Attack-surface minimization: no debug, test or scan access in SECURED (EN-SEC-090 to 093), no network in... | I | STA | VI-SEC-0186 | planned |
| EN-SEC-187 | system | MUST | - | Confidentiality and integrity of stored and transmitted data: wrapped keys and integrity-protected stores... | I | STA | VI-SEC-0187 | planned |
| EN-SEC-188 | system | SHOULD | - | Security updates SHOULD be easy to apply: the host-driven update flow (Section 10; v1 transport is... | I | STA | VI-SEC-0188 | planned |

Retired (not untraced):
- `EN-SEC-235` [DELETED] Superseded by the Project Lead ruling on OI-SEC-37 (2026-12-04). The v0.3.2 p...

### A.12 REG (40-register-map.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-REG-001 | REG | MUST | - | The host MUST write 0 to every RSVD bit and to every reserved byte of an SQE, and the device MUST return 0... | T, I | HDRV, DEV | VT-HDRV-REG-0001, VT-DEV-REG-0001 | planned |
| EN-REG-002 | REG | MUST | - | The device MUST ignore (not act on) the value written to RSVD bits of a register, and MUST reject an SQE... | T, I | HDRV, DEV | VT-HDRV-REG-0002, VT-DEV-REG-0002 | planned |
| EN-REG-003 | REG | MUST | - | All registers MUST be 32 bits wide and 32-bit aligned. A 64-bit quantity MUST be split into _LO (bits... | T, I | HDRV, DEV | VT-HDRV-REG-0003, VT-DEV-REG-0003 | planned |
| EN-REG-004 | REG | MUST | - | UPTIME_LO (latching its upper half into UPTIME_HI, Section 4.3) is the only register whose read has a side... | T, I | HDRV, DEV | VT-HDRV-REG-0004, VT-DEV-REG-0004 | planned; TF-REG-05 |
| EN-REG-005 | REG | MUST | - | The device MUST complete a 32-bit register access as a single atomic operation: a host read MUST NOT... | T, I | HDRV, DEV | VT-HDRV-REG-0005, VT-DEV-REG-0005 | planned |
| EN-REG-006 | REG | MUST | - | A read of an unimplemented offset inside the 64 KiB window MUST return 0 and a write to it MUST be ignored... | T, I | HDRV, DEV | VT-HDRV-REG-0006, VT-DEV-REG-0006 | planned |
| EN-REG-007 | REG | MUST | - | The register window MUST occupy exactly 64 KiB with the layout above on every host-interface variant;... | T, I | HDRV, DEV | VT-HDRV-REG-0007, VT-DEV-REG-0007 | planned |
| EN-REG-008 | REG | MUST | - | The doorbell block MUST start on a 4 KiB boundary (0x1000) and contain no register other than doorbells,... | T, I | HDRV, DEV | VT-HDRV-REG-0008, VT-DEV-REG-0008 | planned |
| EN-REG-009 | REG | MUST | - | On PCIe the register window MUST be exposed as BAR0, a 64-bit non-prefetchable memory BAR of 64 KiB;... | T, I | HDRV, DEV | VT-HDRV-REG-0009, VT-DEV-REG-0009 | planned |
| EN-REG-010 | REG | MUST | - | On PCIe the device MUST accept 32-bit aligned 4-byte memory reads and writes to all registers. It MUST... | T, I | HDRV, DEV | VT-HDRV-REG-0010, VT-DEV-REG-0010 | planned |
| EN-REG-011 | REG | MUST | - | The MSI-X table and PBA MUST follow the PCIe Base Specification layout, with at least CAP1.MAX_VECTORS... | T, I | HDRV, DEV | VT-HDRV-REG-0011, VT-DEV-REG-0011 | planned |
| EN-REG-012 | REG | MUST | - | On SPI/QSPI all rings and all data buffers referenced by SQEs MUST be in DEV location; the device MUST... | T, I | HDRV, DEV | VT-HDRV-REG-0012, VT-DEV-REG-0012 | planned |
| EN-REG-013 | REG | MUST | - | On SPI/QSPI the device MUST implement the WIN range with at least 16 KiB (CAP6.DMEM_WINDOW_KIB >= 16).... | T, I | HDRV, DEV | VT-HDRV-REG-0013, VT-DEV-REG-0013 | planned |
| EN-REG-014 | REG | MUST | - | The host MUST verify ENDIAN_PATTERN reads as 0x12345678 before any other access is trusted; any other... | T, I | HDRV, DEV | VT-HDRV-REG-0014, VT-DEV-REG-0014 | planned |
| EN-REG-015 | REG | MUST | - | Host accesses through WIN outside the queue region and staging region MUST be ignored on write and return... | T, I | HDRV, DEV | VT-HDRV-REG-0015, VT-DEV-REG-0015 | planned |
| EN-REG-016 | REG | MUST | - | DMW_BASE writes MUST take effect before the device accepts the next host access, so that a host write to... | T, I | HDRV, DEV | VT-HDRV-REG-0016, VT-DEV-REG-0016 | planned |
| EN-REG-017 | REG | MUST | - | The device MUST guarantee that a host burst read of one 32-byte aligned CQE through WIN returns a... | T, I | HDRV, DEV | VT-HDRV-REG-0017, VT-DEV-REG-0017 | planned |
| EN-REG-018 | REG | MUST | - | REG MUST respond to every IF-14 op exactly once with the Status defined above, within the stated latency... | T, I | HDRV, DEV | VT-HDRV-REG-0018, VT-DEV-REG-0018 | planned |
| EN-REG-019 | REG | MUST | - | A reg_write that is rejected with ST_INVAL or ST_PERM MUST have no side effect, and REG MUST report it on... | T, I | HDRV, DEV | VT-HDRV-REG-0019, VT-DEV-REG-0019 | planned |
| EN-REG-020 | REG | MUST | - | REG MUST present the HW_STREAM interface versions it implements in HWIF_VER[n] (Section 4.2), as required... | T, I | HDRV, DEV | VT-HDRV-REG-0020, VT-DEV-REG-0020 | planned |
| EN-REG-021 | REG | MUST | - | The RTL register block, DEMU register model and host driver register definitions MUST be generated from or... | T, I | HDRV, DEV | VT-HDRV-REG-0021, VT-DEV-REG-0021 | planned |
| EN-REG-022 | REG | MUST | - | Every field not listed in Table 4.3 for a listed register MUST be RSVD. *Verify:* I of Table 4.3 against... | T, I | HDRV, DEV | VT-HDRV-REG-0022, VT-DEV-REG-0022 | planned |
| EN-REG-130 | REG | MUST | - | Every row of Tables 4.2 and 4.3 MUST conform to the grammar of this section, so that a parser applying it... | T | HDRV, DEV, SEC | VT-HDRV-REG-0130, VT-DEV-REG-0130, VT-SEC-REG-0130 | planned |
| EN-REG-023 | REG | MUST | - | DEV_MAGIC, ENDIAN_PATTERN, SPEC_VER, HOSTIF, CAP0-CAP7, DEV_STATUS, RESET_STATUS, FW_STATUS, FATAL_* and... | T, I | HDRV, DEV | VT-HDRV-REG-0023, VT-DEV-REG-0023 | planned |
| EN-REG-024 | REG | MUST | - | Every RO-S field MUST retain its value across R1, R2 and R3 and MUST be cleared only by POR or its defined... | T, I | HDRV, DEV | VT-HDRV-REG-0024, VT-DEV-REG-0024 | planned |
| EN-REG-025 | REG | MUST | - | Writes to ASQ_BASE_*, ACQ_BASE_*, AQ_ATTR, AQ_VECTOR and INT_MODE while DEV_CTRL.ENABLE = 1 MUST be... | T, I | HDRV, DEV | VT-HDRV-REG-0025, VT-DEV-REG-0025 | planned |
| EN-REG-026 | REG | MUST | - | A write to RESET_CTRL with KEY != 0x5A or LEVEL not in {1,2,3} MUST be ignored and MUST NOT change any... | T, I | HDRV, DEV | VT-HDRV-REG-0026, VT-DEV-REG-0026 | planned |
| EN-REG-027 | REG | MUST | - | INT_STATUS.STATE_CHANGE MUST be set every time DEV_STATUS.STATE changes value, including transitions... | T, I | HDRV, DEV | VT-HDRV-REG-0027, VT-DEV-REG-0027 | planned |
| EN-REG-028 | REG | MUST | - | INT_TEST MUST set the written INT_STATUS bits (except bit 1) exactly as if the cause had occurred,... | T | HDRV, DEV | VT-HDRV-REG-0028, VT-DEV-REG-0028 | planned |
| EN-REG-029 | REG | MUST | - | DEV_HEARTBEAT MUST stop incrementing within 1 s when the firmware scheduler stops making progress, so a... | T | HDRV, DEV | VT-HDRV-REG-0029, VT-DEV-REG-0029 | planned |
| EN-REG-030 | REG | MUST | - | When the host watchdog is enabled (TIMEOUT != 0), the device MUST perform ACTION if no write to... | T | HDRV, DEV | VT-HDRV-REG-0030, VT-DEV-REG-0030 | planned |
| EN-REG-031 | REG | MUST | - | The device MUST capture only the first fatal error in FATAL_CODE/FATAL_INFO* until the host clears them;... | T | HDRV, DEV | VT-HDRV-REG-0031, VT-DEV-REG-0031 | planned |
| EN-REG-032 | REG | MUST | - | Once an ADMIN_LOCK bit other than SHARED_MAC_OFF is set it MUST stay set until R3 or POR, and every... | T | HDRV, DEV | VT-HDRV-REG-0032, VT-DEV-REG-0032 | planned |
| EN-REG-033 | REG | MUST | - | SEC_STATUS.LIFECYCLE MUST reflect the SEC lifecycle state from STATE = BOOT onward and MUST be readable in... | T | HDRV, DEV | VT-HDRV-REG-0033, VT-DEV-REG-0033 | planned |
| EN-REG-131 | REG | MUST | - | CAP_FEAT bit n MUST read 1 if and only if the feature tag assigned to bit n is built into the device; the... | T | HDRV, DEV, SEC | VT-HDRV-REG-0131, VT-DEV-REG-0131, VT-SEC-REG-0131 | planned |
| EN-REG-117 | REG | MUST | - | CAP2.MAX_SOCKETS, CAP2.MAX_TLS_SESSIONS, every CAP_BUILD field and CAP6.PKT_MEM_KIB MUST equal the... | T | HDRV, DEV, SEC | VT-HDRV-REG-0117, VT-DEV-REG-0117, VT-SEC-REG-0117 | planned |
| EN-REG-118 | REG | MUST | - | CAP_FEAT and CAP_BUILD MUST be readable with their defined values from the moment the host bus responds... | T | HDRV, DEV, SEC | VT-HDRV-REG-0118, VT-DEV-REG-0118, VT-SEC-REG-0118 | planned |
| EN-REG-119 | REG | MUST | - | DROP_CNT[r] MUST count every drop with reason r since the last clear, saturating at 0xFFFFFFFF, and... | T | HDRV, DEV, SEC | VT-HDRV-REG-0119, VT-DEV-REG-0119, VT-SEC-REG-0119 | planned |
| EN-REG-120 | REG | MUST | - | While DROP_CTRL.FREEZE = 1, reads of DROP_CNT[r] MUST return the values latched by the FREEZE 0 -> 1... | T | HDRV, DEV, SEC | VT-HDRV-REG-0120, VT-DEV-REG-0120, VT-SEC-REG-0120 | planned |
| EN-REG-121 | REG | MUST | - | Drop counters MUST be cleared only by DROP_CTRL.CLEAR, STATS_CLEAR of counter group DROP (MGT 42), R3 or... | T | HDRV, DEV, SEC | VT-HDRV-REG-0121, VT-DEV-REG-0121, VT-SEC-REG-0121 | planned |
| EN-REG-122 | REG | MUST | - | Drop counters and DROP_CTRL MUST be available in every lifecycle state and MUST NOT be gated by test mode... | T | HDRV, DEV, SEC | VT-HDRV-REG-0122, VT-DEV-REG-0122, VT-SEC-REG-0122 | planned |
| EN-REG-123 | REG | MUST | - | A write of ERRINJ_CTRL.ARM = 1 MUST arm the fault only if DEV_STATUS.TEST_MODE = 1, the fault id is... | T | HDRV, DEV, SEC | VT-HDRV-REG-0123, VT-DEV-REG-0123, VT-SEC-REG-0123 | planned |
| EN-REG-124 | REG | MUST | - | When test mode becomes inactive, and on every reset (R1, R2, R3, POR), the device MUST disarm any armed... | T | HDRV, DEV, SEC | VT-HDRV-REG-0124, VT-DEV-REG-0124, VT-SEC-REG-0124 | planned |
| EN-REG-125 | REG | MUST | - | Every firing of an armed injection MUST increment ERRINJ_STATUS.FIRED and MUST be reported on IF-19 (block... | T | HDRV, DEV, SEC | VT-HDRV-REG-0125, VT-DEV-REG-0125, VT-SEC-REG-0125 | planned |
| EN-REG-132 | REG | MUST | FEAT_L2PT | When CAP_FEAT.FEAT_L2PT = 0 every L2 register (Section 4.6) MUST read 0 and ignore writes, and every L2... | T | HDRV, DEV, SEC | VT-HDRV-REG-0132, VT-DEV-REG-0132, VT-SEC-REG-0132 | planned |
| EN-REG-134 | REG | MUST | FEAT_L2PT | A doorbell write whose tail is beyond the ring (see EN-REG-140) or L2_xXC_DB write whose head is beyond... | T | HDRV, DEV, SEC | VT-HDRV-REG-0134, VT-DEV-REG-0134, VT-SEC-REG-0134 | planned |
| EN-REG-136 | REG | MUST | FEAT_L2PT | L2 path traffic MUST NOT consume socket handles, socket buffers or TLS sessions, and frames queued for one... | T | HDRV, DEV, SEC | VT-HDRV-REG-0136, VT-DEV-REG-0136, VT-SEC-REG-0136 | planned |
| EN-REG-137 | REG | MUST | FEAT_L2PT | Every object in the L2_ADMIN row of Table 4.8 MUST be changeable only by an opcode with Priv L2 submitted... | T | HDRV, DEV, SEC | VT-HDRV-REG-0137, VT-DEV-REG-0137, VT-SEC-REG-0137 | planned |
| EN-REG-138 | REG | MUST | FEAT_L2PT | The device MUST classify each received frame exactly once as in Section 4.6.2, and an L2_RULE_SET,... | T | HDRV, DEV, SEC | VT-HDRV-REG-0138, VT-DEV-REG-0138, VT-SEC-REG-0138 | planned |
| EN-REG-139 | REG | MUST | FEAT_L2PT | On queue disable (ENABLE 1 -> 0 or L2_RING_TEARDOWN), FLR, R2, R3, a queue error or loss of the host bus... | T | HDRV, DEV, SEC | VT-HDRV-REG-0139, VT-DEV-REG-0139, VT-SEC-REG-0139 | planned |
| EN-REG-140 | REG | MUST | FEAT_L2PT | A doorbell value that moves the tail backwards past HEAD or more than the ring size forward MUST stop that... | T | HDRV, DEV, SEC | VT-HDRV-REG-0140, VT-DEV-REG-0140, VT-SEC-REG-0140 | planned |
| EN-REG-141 | REG | MUST | FEAT_L2PT | The device MUST copy each descriptor into internal storage before use, validate it (buffer wholly inside a... | T | HDRV, DEV, SEC | VT-HDRV-REG-0141, VT-DEV-REG-0141, VT-SEC-REG-0141 | planned |
| EN-REG-142 | REG | MUST | FEAT_L2PT | No L2 register, descriptor, completion, status, error code or trace record MAY contain a device-internal... | T | HDRV, DEV, SEC | VT-HDRV-REG-0142, VT-DEV-REG-0142, VT-SEC-REG-0142 | planned |
| EN-REG-143 | REG | MUST | FEAT_L2PT | Every successful state-changing L2_ADMIN opcode, every PROMISC change and every queue ERROR MUST create an... | T | HDRV, DEV, SEC | VT-HDRV-REG-0143, VT-DEV-REG-0143, VT-SEC-REG-0143 | planned |
| EN-REG-146 | REG | MUST | FEAT_L2PT | SEPARATE mode MUST always be implemented; SHARED mode (Table 4.9 SHARED_MAC = 1) MUST be implemented if... | T | HDRV, DEV, SEC | VT-HDRV-REG-0146, VT-DEV-REG-0146, VT-SEC-REG-0146 | planned |
| EN-REG-147 | REG | MUST | FEAT_L2PT | The queue register blocks, doorbells and completion-head doorbells MUST be at the offsets of Section 4.6.4... | T | HDRV, DEV, SEC | VT-HDRV-REG-0147, VT-DEV-REG-0147, VT-SEC-REG-0147 | planned |
| EN-REG-148 | REG | MUST | FEAT_L2PT | L2_OFFLOAD_CAP bits 4, 5 and 11 MUST read 1 only if CAP_FEAT.FEAT_TSO = 1, bit 9 only if FEAT_RSS = 1 and... | T | HDRV, DEV, SEC | VT-HDRV-REG-0148, VT-DEV-REG-0148, VT-SEC-REG-0148 | planned |
| EN-REG-149 | REG | MUST | FEAT_RSS | With RSS enabled the device MUST select the RX queue as L2_RSS_IND[hash mod 128] (low 8 bits, then taken... | T | HDRV, DEV, SEC | VT-HDRV-REG-0149, VT-DEV-REG-0149, VT-SEC-REG-0149 | planned |
| EN-REG-150 | REG | MUST | FEAT_LRO | L2_RXQ_CTRL.LRO_EN MUST reset to 0 and have effect only when L2_OFFLOAD_EN.LRO = 1; the device MUST NOT... | T | HDRV, DEV, SEC | VT-HDRV-REG-0150, VT-DEV-REG-0150, VT-SEC-REG-0150 | planned |
| EN-REG-151 | REG | MUST | FEAT_L2PT | L2_ADMIN_SET of TX_W_STACK / TX_W_HOST giving the device stack less than 25 % of the contended link rate... | T | HDRV, DEV, SEC | VT-HDRV-REG-0151, VT-DEV-REG-0151, VT-SEC-REG-0151 | planned |
| EN-REG-152 | REG | MUST | FEAT_L2PT | REG MUST expose, for each link instance 0 .. CAP_LINK.N_LINKS - 1, the LINK_INFO, LINK_CAPS, LINK_SPEED,... | T | HDRV, DEV, SEC | VT-HDRV-REG-0152, VT-DEV-REG-0152, VT-SEC-REG-0152 | planned |
| EN-REG-153 | REG | MUST | FEAT_L2PT | In every mode in which the host path and the device stack share an IP address (SHARED_IP = 1 or SHARED_MAC... | T | HDRV, DEV, SEC | VT-HDRV-REG-0153, VT-DEV-REG-0153, VT-SEC-REG-0153 | planned |
| EN-REG-154 | REG | MUST | FEAT_L2PT | When L2_ADMIN SHARED_IP = 1 or SHARED_MAC = 1, L2_EPH_SHARED MUST hold XPT.EPH_SHARED_LO and... | T | HDRV, DEV, SEC | VT-HDRV-REG-0154, VT-DEV-REG-0154, VT-SEC-REG-0154 | planned |
| EN-REG-155 | REG | MUST | FEAT_SHARED_MAC | ADMIN_LOCK.SHARED_MAC_OFF MUST be stored persistently by firmware, MUST survive R1, R2, R3, POR and... | T | HDRV, DEV, SEC | VT-HDRV-REG-0155, VT-DEV-REG-0155, VT-SEC-REG-0155 | planned |
| EN-REG-156 | REG | MUST | FEAT_L2PT | A host-path frame dropped by the egress filter or the token bucket MUST complete (HIF 12 TX completion... | T | HDRV, DEV, SEC | VT-HDRV-REG-0156, VT-DEV-REG-0156, VT-SEC-REG-0156 | planned |
| EN-REG-157 | REG | MUST | - | SEC_OWNER_UNLOCK, SEC_OWNER_CLAIM and SEC_TM_ENTER MUST have privilege class FW (blocked by... | T | HDRV, DEV, SEC | VT-HDRV-REG-0157, VT-DEV-REG-0157, VT-SEC-REG-0157 | planned |
| EN-REG-158 | REG | MUST | - | Every SecToken MUST carry both an ECDSA P-384 signature (sig_classic_len = 96) and an ML-DSA-65 signature... | T | HDRV, DEV, SEC | VT-HDRV-REG-0158, VT-DEV-REG-0158, VT-SEC-REG-0158 | planned |
| EN-REG-159 | REG | MUST | - | For each link n < CAP_LINK.N_LINKS with an external PHY, LINK_PHY_ID and LINK_PHY_STATUS MUST reflect the... | T | HDRV, DEV, SEC | VT-HDRV-REG-0159, VT-DEV-REG-0159, VT-SEC-REG-0159 | planned |
| EN-REG-160 | REG | MUST | - | The link-independent opcodes LINK_GET (0x34), LINK_SET (0x35), PHY_MDIO (0x36) and PHY_CTRL (0x37) MUST... | T | HDRV, DEV, SEC | VT-HDRV-REG-0160, VT-DEV-REG-0160, VT-SEC-REG-0160 | planned |
| EN-REG-161 | REG | MUST | - | HIF MUST route each fetched SQE and each mailbox command by opcode range (Table 9.3): 0x40-0x8F and... | T | HDRV, DEV, SEC | VT-HDRV-REG-0161, VT-DEV-REG-0161, VT-SEC-REG-0161 | planned |
| EN-REG-162 | REG | MUST | - | Pool names in every REG register, status and counter description MUST be the IFC pool names PKT_RX and... | T | HDRV, DEV, SEC | VT-HDRV-REG-0162, VT-DEV-REG-0162, VT-SEC-REG-0162 | planned |
| EN-REG-163 | REG | MUST | FEAT_L2PT | L2_LIMITS, L2_RING_CAP and L2_OFFLOAD_CAP MUST report per build, not per link, and the per-link records... | T | HDRV, DEV, SEC | VT-HDRV-REG-0163, VT-DEV-REG-0163, VT-SEC-REG-0163 | planned |
| EN-REG-164 | REG | MUST | FEAT_L2PT | L2_STATUS.MODE, BCAST_POLICY, SHARED_ADDR_MASTER and the L2_ADMIN steering parameters MUST apply per link... | T | HDRV, DEV, SEC | VT-HDRV-REG-0164, VT-DEV-REG-0164, VT-SEC-REG-0164 | planned |
| EN-REG-165 | REG | MUST | FEAT_L2PT | L2_PORT_RESERVE MUST keep up to L2_LIMITS.HOST_RES_MAX (default 64) reservations per link, volatile... | T | HDRV, DEV, SEC | VT-HDRV-REG-0165, VT-DEV-REG-0165, VT-SEC-REG-0165 | planned |
| EN-REG-166 | REG | MUST | FEAT_L2PT | The L2_ADMIN parameters SHARED_MAC (11), SHARED_IP (21), SHARED_ADDR_MASTER (22) and SHARED_ECHO (23) MUST... | T | HDRV, DEV, SEC | VT-HDRV-REG-0166, VT-DEV-REG-0166, VT-SEC-REG-0166 | planned |
| EN-REG-167 | REG | MUST | FEAT_L2PT | L2_ADMIN_SET MUST refuse any combination in which MAC_host equals MAC_dev unless SHARED_MAC = 1... | T | HDRV, DEV, SEC | VT-HDRV-REG-0167, VT-DEV-REG-0167, VT-SEC-REG-0167 | planned |
| EN-REG-034 | REG | MUST | - | The device MUST reach STATE = READY within CAP3.READY_TIMEOUT x 100 ms after reset deassertion (POR, R3,... | T | HDRV, DEV | VT-HDRV-REG-0034, VT-DEV-REG-0034 | planned |
| EN-REG-035 | REG | MUST | - | On DEV_CTRL.ENABLE 0->1 the device MUST validate the admin queue registers (alignment, sizes within CAP1,... | T | HDRV, DEV | VT-HDRV-REG-0035, VT-DEV-REG-0035 | planned |
| EN-REG-036 | REG | MUST | - | On DEV_CTRL.ENABLE 1->0 the device MUST perform an R2 function reset (MGT 42 Section 8) and return to... | T | HDRV, DEV | VT-HDRV-REG-0036, VT-DEV-REG-0036 | planned |
| EN-REG-037 | REG | MUST | - | In FAULT the device MUST NOT perform DMA to host memory, MUST NOT fetch SQEs, and MUST keep the ID, CTRL,... | T | HDRV, DEV | VT-HDRV-REG-0037, VT-DEV-REG-0037 | planned |
| EN-REG-038 | REG | MUST | - | The device MUST accept a doorbell or register access in IDLE or SLEEP and act on it as in RUN; the only... | T | HDRV, DEV | VT-HDRV-REG-0038, VT-DEV-REG-0038 | planned |
| EN-REG-039 | REG | MUST | - | The host MUST NOT write MBOX_SQE or MBOX_CTRL.GO while MBOX_CTRL.BUSY = 1; if it does, the device MUST... | T | HDRV, DEV | VT-HDRV-REG-0039, VT-DEV-REG-0039 | planned |
| EN-REG-040 | REG | MUST | - | On GO the device MUST latch all 64 SQE bytes atomically before setting BUSY, so later host writes cannot... | T | HDRV, DEV | VT-HDRV-REG-0040, VT-DEV-REG-0040 | planned |
| EN-REG-041 | REG | MUST | - | The device MUST write all of MBOX_CQE before it clears BUSY and sets DONE; a host that observes DONE = 1... | T | HDRV, DEV | VT-HDRV-REG-0041, VT-DEV-REG-0041 | planned |
| EN-REG-042 | REG | MUST | - | The mailbox MUST produce exactly one CQE per GO, including for invalid opcodes (status INVALID_OPCODE) and... | T | HDRV, DEV | VT-HDRV-REG-0042, VT-DEV-REG-0042 | planned |
| EN-REG-043 | REG | MUST | - | The mailbox MUST accept only opcodes marked M in Table 9.3, and in FAULT or RECOVERY_MODE only those also... | T | HDRV, DEV | VT-HDRV-REG-0043, VT-DEV-REG-0043 | planned |
| EN-REG-044 | REG | MUST | - | A mailbox command MUST complete within the bound of its class (Section 9.1); class L opcodes are not... | T | HDRV, DEV | VT-HDRV-REG-0044, VT-DEV-REG-0044 | planned |
| EN-REG-045 | REG | MUST | - | Buffers referenced by a mailbox SQE on SPI/QSPI MUST lie in the staging region; the mailbox staging buffer... | T | HDRV, DEV | VT-HDRV-REG-0045, VT-DEV-REG-0045 | planned |
| EN-REG-046 | REG | MUST | - | Queue base addresses MUST be 64-byte aligned and the ring MUST be contiguous (physically contiguous in... | T | HDRV, DEV | VT-HDRV-REG-0046, VT-DEV-REG-0046 | planned |
| EN-REG-047 | REG | MUST | - | The host MUST NOT write an SQ tail that would make the SQ overflow (tail == head after the write) and MUST... | T | HDRV, DEV | VT-HDRV-REG-0047, VT-DEV-REG-0047 | planned |
| EN-REG-048 | REG | MUST | - | The host MUST NOT write a CQ head that passes the device tail or a value >= size; the device MUST treat it... | T | HDRV, DEV | VT-HDRV-REG-0048, VT-DEV-REG-0048 | planned |
| EN-REG-049 | REG | MUST | - | The host MUST zero the entire CQ ring memory before creating the CQ (or before setting DEV_CTRL.ENABLE for... | T | HDRV, DEV | VT-HDRV-REG-0049, VT-DEV-REG-0049 | planned |
| EN-REG-050 | REG | MUST | - | The device MUST write the PHASE byte (offset 0x1F) such that it becomes visible to the host no earlier... | T | HDRV, DEV | VT-HDRV-REG-0050, VT-DEV-REG-0050 | planned |
| EN-REG-051 | REG | MUST | - | The device MUST NOT write a CQE into a slot that the host has not freed by a CQ head doorbell (no CQ... | T | HDRV, DEV | VT-HDRV-REG-0051, VT-DEV-REG-0051 | planned |
| EN-REG-052 | REG | MUST | - | The host MUST make all SQE bytes up to the new tail visible to the device before writing SQ_TAIL_DB[q]... | T | HDRV, DEV | VT-HDRV-REG-0052, VT-DEV-REG-0052 | planned |
| EN-REG-053 | REG | MUST | - | The device MUST NOT fetch an SQE beyond the most recently written tail, and MUST fetch every SQE up to it... | T | HDRV, DEV | VT-HDRV-REG-0053, VT-DEV-REG-0053 | planned |
| EN-REG-054 | REG | MUST | - | A doorbell write for a queue id that does not exist MUST be ignored and counted (MGT counter... | T | HDRV, DEV | VT-HDRV-REG-0054, VT-DEV-REG-0054 | planned |
| EN-REG-055 | REG | MUST | - | The device MUST make all data it writes to a host or DEV buffer for a command visible before the CQE for... | T | HDRV, DEV | VT-HDRV-REG-0055, VT-DEV-REG-0055 | planned |
| EN-REG-056 | REG | MUST | - | On PCIe, the device MUST write each CQE as one 32-byte aligned memory write that does not cross a 32-byte... | T | HDRV, DEV | VT-HDRV-REG-0056, VT-DEV-REG-0056 | planned |
| EN-REG-057 | REG | MUST | - | On SPI/QSPI the device MUST serialize its internal CQE writes against host WIN burst reads at 32-byte CQE... | T | HDRV, DEV | VT-HDRV-REG-0057, VT-DEV-REG-0057 | planned |
| EN-REG-058 | REG | MUST | - | The device MUST set CQ_INT_STATUSn bit c and signal the CQ's vector when CQ c has CQEs that have not yet... | T | HDRV, DEV | VT-HDRV-REG-0058, VT-DEV-REG-0058 | planned |
| EN-REG-059 | REG | MUST | - | When the host clears CQ_INT_STATUSn bit c (W1C) while CQ c still contains CQEs beyond the last CQ head... | T | HDRV, DEV | VT-HDRV-REG-0059, VT-DEV-REG-0059 | planned |
| EN-REG-060 | REG | MUST | - | The pin (SPI/QSPI) or INTx (PCIe) MUST be asserted (level mode) exactly while DEV_CTRL.GLOBAL_INT_EN = 1... | T | HDRV, DEV | VT-HDRV-REG-0060, VT-DEV-REG-0060 | planned |
| EN-REG-061 | REG | MUST | - | In MSI-X mode the device MUST signal CQ interrupts on the vector given at CQ creation and non-CQ causes on... | T | HDRV, DEV | VT-HDRV-REG-0061, VT-DEV-REG-0061 | planned |
| EN-REG-062 | REG | MUST | - | The host MUST ensure that the number of outstanding commands that complete to CQ c, plus EVT_RESERVE(c),... | T | HDRV, DEV | VT-HDRV-REG-0062, VT-DEV-REG-0062 | planned |
| EN-REG-063 | REG | MUST | - | If a CQ is full, the device MUST stall (not drop) completions to it and MUST stop fetching from every SQ... | T | HDRV, DEV | VT-HDRV-REG-0063, VT-DEV-REG-0063 | planned |
| EN-REG-064 | REG | MUST | - | The device MUST NOT drop a command completion. Event CQEs MAY be coalesced or dropped only as defined in... | T | HDRV, DEV | VT-HDRV-REG-0064, VT-DEV-REG-0064 | planned |
| EN-REG-065 | REG | MUST | - | The device MUST fetch and start commands from one SQ in submission (index) order. It MAY complete them out... | T | HDRV, DEV | VT-HDRV-REG-0065, VT-DEV-REG-0065 | planned |
| EN-REG-066 | REG | MUST | - | The host MUST NOT reuse a CMD_ID on an SQ while a command with that id is outstanding on that SQ; the... | T | HDRV, DEV | VT-HDRV-REG-0066, VT-DEV-REG-0066 | planned |
| EN-REG-067 | REG | MUST | - | For one socket handle and one SQ, the device MUST execute data-path commands of the same direction in... | T | HDRV, DEV | VT-HDRV-REG-0067, VT-DEV-REG-0067 | planned |
| EN-REG-068 | REG | MUST | - | The FENCE flag MUST cause the device to start that command only after every earlier command from the same... | T | HDRV, DEV | VT-HDRV-REG-0068, VT-DEV-REG-0068 | planned |
| EN-REG-069 | REG | MUST | - | Arbitration among SQs MUST be weighted round-robin by SQ priority (0 lowest .. 3 highest, weights 1:2:4:8)... | T | HDRV, DEV | VT-HDRV-REG-0069, VT-DEV-REG-0069 | planned |
| EN-REG-070 | REG | MUST | - | A command that is blocked waiting for the network (class L, Section 9.1) MUST NOT block later commands on... | T | HDRV, DEV | VT-HDRV-REG-0070, VT-DEV-REG-0070 | planned |
| EN-REG-071 | REG | MUST | - | Every fetched SQE MUST produce exactly one completion CQE, unless the SQE carried SUPPRESS_CPL, the... | T | HDRV, DEV | VT-HDRV-REG-0071, VT-DEV-REG-0071 | planned |
| EN-REG-072 | REG | MUST | - | The SQ slot of an SQE MUST be reusable by the host as soon as the device has reported an SQ_HEAD beyond it... | T | HDRV, DEV | VT-HDRV-REG-0072, VT-DEV-REG-0072 | planned |
| EN-REG-073 | REG | MUST | - | The device MUST reject an EN_ADDR with FAMILY not in {0,4,6}, with non-zero RSVD, or (FAMILY = 4) with... | T | HDRV, DEV | VT-HDRV-REG-0073, VT-DEV-REG-0073 | planned |
| EN-REG-074 | REG | MUST | - | The host MUST ring the SQ doorbell only after the SQE and all its inline slots are written; the device... | T | HDRV, DEV | VT-HDRV-REG-0074, VT-DEV-REG-0074 | planned |
| EN-REG-075 | REG | MUST | - | The device MUST reject an SGL with more than CAP7.MAX_SGL_ENTRIES entries, a zero-length entry, or a LEN... | T | HDRV, DEV | VT-HDRV-REG-0075, VT-DEV-REG-0075 | planned |
| EN-REG-076 | REG | MUST | - | The device MUST reject a handle whose CLASS does not match the opcode's expected class, whose INDEX is out... | T | HDRV, DEV | VT-HDRV-REG-0076, VT-DEV-REG-0076 | planned |
| EN-REG-077 | REG | MUST | - | Device-assigned GEN values MUST NOT repeat for the same INDEX until 254 further reuses of that INDEX: GEN... | T | HDRV, DEV | VT-HDRV-REG-0077, VT-DEV-REG-0077 | planned |
| EN-REG-078 | REG | MUST | - | The device MUST validate every buffer before use: BUF_LEN <= 2^CAP4.MDTS_LOG2 (except where Section 10... | T | HDRV, DEV | VT-HDRV-REG-0078, VT-DEV-REG-0078 | planned |
| EN-REG-079 | REG | MUST | - | If a DMA access to a host buffer fails (PCIe completer abort, UR, completion timeout, IOMMU fault), the... | T | HDRV, DEV | VT-HDRV-REG-0079, VT-DEV-REG-0079 | planned |
| EN-REG-080 | REG | MUST | - | The device MUST complete every class I command within CAP3.CMD_TIMEOUT_MS and every class X command within... | T | HDRV, DEV | VT-HDRV-REG-0080, VT-DEV-REG-0080 | planned |
| EN-REG-081 | REG | MUST | - | A class L command with non-zero TIMEOUT_MS MUST complete with status TIMEOUT no later than TIMEOUT_MS +... | T | HDRV, DEV | VT-HDRV-REG-0081, VT-DEV-REG-0081 | planned |
| EN-REG-082 | REG | MUST | - | A host that sees no completion for a class I or X command within its bound plus 100 ms MUST treat the... | T | HDRV, DEV | VT-HDRV-REG-0082, VT-DEV-REG-0082 | planned |
| EN-REG-083 | REG | MUST | - | The device MUST reject FLAGS.DONTWAIT = 1 on class I and X opcodes with INVALID_FIELD. *Verify:* T at... | T | HDRV, DEV | VT-HDRV-REG-0083, VT-DEV-REG-0083 | planned |
| EN-REG-084 | REG | MUST | - | The device MUST complete a command submitted from a source not listed in Src with status PERMISSION, and a... | T | HDRV, DEV | VT-HDRV-REG-0084, VT-DEV-REG-0084 | planned |
| EN-REG-085 | REG | MUST | - | Every command whose Priv is CRED or FW MUST be logged by MGT as an audit event (MGT 42 Section 6) with... | T | HDRV, DEV | VT-HDRV-REG-0085, VT-DEV-REG-0085 | planned |
| EN-REG-086 | REG | MUST | - | The device MUST complete any reserved or unimplemented opcode with INVALID_OPCODE, and an opcode whose... | T | HDRV, DEV | VT-HDRV-REG-0086, VT-DEV-REG-0086 | planned |
| EN-REG-087 | REG | MUST | - | A vendor-specific opcode (0xF0-0xFF) implemented by a device MUST be listed in IDENTIFY page 3; unlisted... | T | HDRV, DEV | VT-HDRV-REG-0087, VT-DEV-REG-0087 | planned |
| EN-REG-088 | REG | MUST | - | DELETE_SQ MUST complete every outstanding command fetched from that SQ (status ABORTED_SQ_DELETED, posted... | T | HDRV, DEV | VT-HDRV-REG-0088, VT-DEV-REG-0088 | planned |
| EN-REG-089 | REG | MUST | - | When ABORT returns RESULT0 = 0, the device MUST post the target's CQE (status ABORTED) before the ABORT... | T | HDRV, DEV | VT-HDRV-REG-0089, VT-DEV-REG-0089 | planned |
| EN-REG-090 | REG | MUST | - | IDENTIFY page 0 MUST contain, little-endian: offset 0 DEV_MAGIC, 4 DEV_ID, 8 HW_REV, 12 FW_VER, 16... | T | HDRV, DEV | VT-HDRV-REG-0090, VT-DEV-REG-0090 | planned |
| EN-REG-091 | REG | MUST | - | IDENTIFY page 1 MUST contain u32 values in this order from offset 0: N_SOCKETS, N_TLS_SESSIONS, N_HQ,... | T | HDRV, DEV | VT-HDRV-REG-0091, VT-DEV-REG-0091 | planned |
| EN-REG-092 | REG | MUST | - | IDENTIFY page 2 MUST list every IFC interface version the firmware implements as 4-byte entries {u8 if_id,... | T | HDRV, DEV | VT-HDRV-REG-0092, VT-DEV-REG-0092 | planned |
| EN-REG-093 | REG | MUST | - | CONFIG_SET MUST be atomic: either every TLV in the command is applied (or validated, with VALIDATE_ONLY)... | T | HDRV, DEV | VT-HDRV-REG-0093, VT-DEV-REG-0093 | planned |
| EN-REG-094 | REG | MUST | - | For RESET with level 2 or 3 and for FWUP_ACTIVATE with mode 1, the device MUST post the CQE (SUCCESS)... | T | HDRV, DEV | VT-HDRV-REG-0094, VT-DEV-REG-0094 | planned |
| EN-REG-127 | REG | MUST | - | SNAPSHOT_GET MUST be accepted on the mailbox and on the admin SQ in every lifecycle state and device state... | T | HDRV, DEV, SEC | VT-HDRV-REG-0127, VT-DEV-REG-0127, VT-SEC-REG-0127 | planned |
| EN-REG-128 | REG | MUST | - | TRACE_CONFIG with LOSSLESS = 1 MUST complete with PERMISSION (RESULT1 = 3) and no effect unless... | T | HDRV, DEV, SEC | VT-HDRV-REG-0128, VT-DEV-REG-0128, VT-SEC-REG-0128 | planned |
| EN-REG-095 | REG | MUST | - | Without DONTWAIT, SEND/SENDTO on a stream socket MUST complete only when all BUF_LEN bytes are accepted... | T | HDRV, DEV | VT-HDRV-REG-0095, VT-DEV-REG-0095 | planned |
| EN-REG-096 | REG | MUST | - | With DONTWAIT, SEND MUST accept as many bytes as fit at once and complete; if none fit it MUST complete... | T | HDRV, DEV | VT-HDRV-REG-0096, VT-DEV-REG-0096 | planned |
| EN-REG-097 | REG | MUST | - | On a datagram socket each SEND/SENDTO MUST send exactly one datagram of BUF_LEN bytes or fail as a whole... | T | HDRV, DEV | VT-HDRV-REG-0097, VT-DEV-REG-0097 | planned |
| EN-REG-098 | REG | MUST | - | The device MUST have finished reading the host buffer when it posts the SEND CQE; the host MAY reuse the... | T | HDRV, DEV | VT-HDRV-REG-0098, VT-DEV-REG-0098 | planned |
| EN-REG-099 | REG | MUST | - | RECV on a stream socket MUST complete as soon as at least 1 byte is available (or, with WAITALL, BUF_LEN... | T | HDRV, DEV | VT-HDRV-REG-0099, VT-DEV-REG-0099 | planned |
| EN-REG-100 | REG | MUST | - | On a datagram socket each RECV/RECVFROM MUST consume exactly one datagram; excess bytes beyond BUF_LEN... | T | HDRV, DEV | VT-HDRV-REG-0100, VT-DEV-REG-0100 | planned |
| EN-REG-101 | REG | MUST | - | The device MUST NOT accept more than CAP7.MAX_RECV_POSTED outstanding RECV/RECVFROM commands per socket;... | T | HDRV, DEV | VT-HDRV-REG-0101, VT-DEV-REG-0101 | planned |
| EN-REG-102 | REG | MUST | - | With DONTWAIT, RECV MUST complete immediately with available data or WOULD_BLOCK. *Verify:* T at HDRV:... | T | HDRV, DEV | VT-HDRV-REG-0102, VT-DEV-REG-0102 | planned |
| EN-REG-103 | REG | MUST | - | When a socket enters an error state (RST received, TCP user timeout, TLS fatal alert), every outstanding... | T | HDRV, DEV | VT-HDRV-REG-0103, VT-DEV-REG-0103 | planned |
| EN-REG-104 | REG | MUST | - | RECV/RECVFROM on a ZC_RX socket MUST complete with INVALID_STATE. *Verify:* T at HDRV: RECV on a ZC_RX... | T | HDRV, DEV | VT-HDRV-REG-0104, VT-DEV-REG-0104 | planned |
| EN-REG-105 | REG | MUST | - | The device MUST NOT write into a pool buffer while it is loaned, and MUST post exactly one SOCK_ZC_RX... | T | HDRV, DEV | VT-HDRV-REG-0105, VT-DEV-REG-0105 | planned |
| EN-REG-106 | REG | MUST | - | Credential opcodes MUST NOT return private-key, PSK or session-secret material, in plaintext or in a form... | T | HDRV, DEV | VT-HDRV-REG-0106, VT-DEV-REG-0106 | planned |
| EN-REG-107 | REG | MUST | - | CRED_COMMIT of a CRED_SET MUST fail with CRED_KEY_MISMATCH (RESULT1 = 0x10, EN_TLS_ERR_CRED_MISMATCH) if... | T | HDRV, DEV | VT-HDRV-REG-0107, VT-DEV-REG-0107 | planned |
| EN-REG-108 | REG | MUST | - | An upload context not committed within 60 s of its last CRED_WRITE MUST be discarded by the device, and... | T | HDRV, DEV | VT-HDRV-REG-0108, VT-DEV-REG-0108 | planned |
| EN-REG-126 | REG | MUST | - | TEST_INJECT MUST accept a class N fault id (MGT 42 Table 7.6) from an authorized submission source... | T | HDRV, DEV, SEC | VT-HDRV-REG-0126, VT-DEV-REG-0126, VT-SEC-REG-0126 | planned |
| EN-REG-144 | REG | MUST | - | A SUBMIT MUST be checked against the outstanding challenge of the same opcode, which the device keeps... | T | HDRV, DEV, SEC | VT-HDRV-REG-0144, VT-DEV-REG-0144, VT-SEC-REG-0144 | planned |
| EN-REG-145 | REG | MUST | - | The device MUST complete all signature, epoch, nonce, lifecycle and counter checks before changing any... | T | HDRV, DEV, SEC | VT-HDRV-REG-0145, VT-DEV-REG-0145, VT-SEC-REG-0145 | planned |
| EN-REG-110 | REG | MUST | - | The device MUST NOT return a status code that is not in Table 11.1; new codes are added only by a REG... | T | HDRV, DEV, SEC | VT-HDRV-REG-0110, VT-DEV-REG-0110, VT-SEC-REG-0110 | planned |
| EN-REG-111 | REG | MUST | - | For every TLS_* status the device MUST set RESULT1 to the TLS alert description sent or received (0 if... | T | HDRV, DEV, SEC | VT-HDRV-REG-0111, VT-DEV-REG-0111, VT-SEC-REG-0111 | planned |
| EN-REG-112 | REG | MUST | - | The device MUST post at most one readiness event per SOCK_ARM, and MUST post it immediately if any armed... | T | HDRV, DEV, SEC | VT-HDRV-REG-0112, VT-DEV-REG-0112, VT-SEC-REG-0112 | planned |
| EN-REG-113 | REG | MUST | - | The device MUST NOT have more than one unconsumed SOCK_ERROR event and one unconsumed completion event of... | T | HDRV, DEV, SEC | VT-HDRV-REG-0113, VT-DEV-REG-0113, VT-SEC-REG-0113 | planned |
| EN-REG-114 | REG | MUST | - | If the device must drop an event (CQ full despite reservation), it MUST set CFLAGS.OVERFLOW on the next... | T | HDRV, DEV, SEC | VT-HDRV-REG-0114, VT-DEV-REG-0114, VT-SEC-REG-0114 | planned |
| EN-REG-115 | REG | MUST | - | Events of a class disabled in EVENT_CONFIG P0 MUST NOT be posted, except QUEUE_ERROR and EVENT_OVERFLOW,... | T | HDRV, DEV, SEC | VT-HDRV-REG-0115, VT-DEV-REG-0115, VT-SEC-REG-0115 | planned |

Retired (not untraced):
- `EN-REG-116` [DELETED] Superseded by EN-REG-131 (Scott added the L2 packet path, FEAT_L2PT, to v1).
- `EN-REG-133` [DELETED] Superseded by EN-REG-138: steering configuration moved from registers to L2_A...
- `EN-REG-135` [DELETED] Superseded by EN-REG-139 (ring teardown timing and safe-default restoration, ...
- `EN-REG-109` [DELETED] Superseded by EN-REG-126: class N (non-secret) faults are privileged MGT diag...

### A.13 SCE (43-socket-engine.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-SCE-001 | SCE | MUST | - | SCE MUST post the CQE for a command that wrote host-visible output only after receiving credit(RX_WRITTEN)... | T | BLK, DEV, HDRV | VT-BLK-SCE-0001, VT-DEV-SCE-0001, VT-HDRV-SCE-0001 | planned |
| EN-SCE-002 | SCE | MUST | - | SCE MUST NOT read, write or free a BufChain after passing it on any channel, except through an additional... | T | BLK, DEV, HDRV | VT-BLK-SCE-0002, VT-DEV-SCE-0002, VT-HDRV-SCE-0002 | planned |
| EN-SCE-003 | SCE | MUST | - | SCE MUST perform an IFC hello with each FW_MSG/RING peer (IF-05, IF-07, IF-08, IF-13 ring part) and refuse... | T | BLK, DEV, HDRV | VT-BLK-SCE-0003, VT-DEV-SCE-0003, VT-HDRV-SCE-0003 | planned |
| EN-SCE-004 | SCE | MUST | - | SCE MUST support exactly the N_SOCKETS value reported in CAP2.MAX_SOCKETS; SOCK_OPEN and SOCK_ACCEPT MUST... | T | BLK, DEV, HDRV | VT-BLK-SCE-0004, VT-DEV-SCE-0004, VT-HDRV-SCE-0004 | planned |
| EN-SCE-005 | SCE | MUST | - | SCE MUST allocate the free entry with the lowest index, increment its generation (skipping 0), and return... | T | BLK, DEV, HDRV | VT-BLK-SCE-0005, VT-DEV-SCE-0005, VT-HDRV-SCE-0005 | planned |
| EN-SCE-006 | SCE | MUST | - | The number of sockets with flags.TLS = 1 and a live TLS session MUST NOT exceed N_TLS_SESSIONS... | T | BLK, DEV, HDRV | VT-BLK-SCE-0006, VT-DEV-SCE-0006, VT-HDRV-SCE-0006 | planned |
| EN-SCE-007 | SCE | MUST | - | A handle MUST stay valid (same index and generation) from its SOCK_OPEN/SOCK_ACCEPT completion until its... | T | BLK, DEV, HDRV | VT-BLK-SCE-0007, VT-DEV-SCE-0007, VT-HDRV-SCE-0007 | planned |
| EN-SCE-008 | SCE | MUST | - | Every command not valid in the socket's current state per Section 4 MUST complete with the status named... | T | BLK, DEV, HDRV | VT-BLK-SCE-0008, VT-DEV-SCE-0008, VT-HDRV-SCE-0008 | planned |
| EN-SCE-009 | SCE | MUST | - | When SOCK_CLOSE completes, SCE MUST have completed every other outstanding command on that socket (status... | T | BLK, DEV, HDRV | VT-BLK-SCE-0009, VT-DEV-SCE-0009, VT-HDRV-SCE-0009 | planned |
| EN-SCE-010 | SCE | MUST | - | Background protocol work after SOCK_CLOSE (FIN retransmission, TIME_WAIT, close_notify delivery) MUST NOT... | T | BLK, DEV, HDRV | VT-BLK-SCE-0010, VT-DEV-SCE-0010, VT-HDRV-SCE-0010 | planned |
| EN-SCE-011 | SCE | MUST | - | SCE MUST validate each HostCmd in this order and complete with the first failing status: opcode in SCE... | T | BLK, DEV, HDRV | VT-BLK-SCE-0011, VT-DEV-SCE-0011, VT-HDRV-SCE-0011 | planned |
| EN-SCE-012 | SCE | MUST | - | SCE MUST start commands for one socket in the order HIF delivers them on cmd for the same SQ, and MUST NOT... | T | BLK, DEV, HDRV | VT-BLK-SCE-0012, VT-DEV-SCE-0012, VT-HDRV-SCE-0012 | planned |
| EN-SCE-013 | SCE | MUST | - | Every IF-05/07/08 op SCE issues MUST carry a timeout via IF-17 or rely on the peer's stated bound... | T | BLK, DEV, HDRV | VT-BLK-SCE-0013, VT-DEV-SCE-0013, VT-HDRV-SCE-0013 | planned |
| EN-SCE-014 | SCE | MUST | - | ABORT targeting an SCE command MUST be handled as a timeout with status ABORTED; for SOCK_CONNECT, SCE... | T | BLK, DEV, HDRV | VT-BLK-SCE-0014, VT-DEV-SCE-0014, VT-HDRV-SCE-0014 | planned |
| EN-SCE-015 | SCE | MUST | - | SOCK_BIND MUST detect address conflicts at bind time (BSD semantics): a second bind of the same local... | T | BLK, DEV, HDRV | VT-BLK-SCE-0015, VT-DEV-SCE-0015, VT-HDRV-SCE-0015 | planned |
| EN-SCE-016 | SCE | MUST | - | An implicit bind (CONNECT, LISTEN, SENDTO on an unbound socket) MUST choose an ephemeral port as XPT would... | T | BLK, DEV, HDRV | VT-BLK-SCE-0016, VT-DEV-SCE-0016, VT-HDRV-SCE-0016 | planned |
| EN-SCE-017 | SCE | MUST | - | For a TLS listening socket, a connection whose handshake fails MUST NOT be presented to SOCK_ACCEPT; SCE... | T | BLK, DEV, HDRV | VT-BLK-SCE-0017, VT-DEV-SCE-0017, VT-HDRV-SCE-0017 | planned |
| EN-SCE-018 | SCE | MUST | - | A DONTWAIT SOCK_CONNECT MUST complete with IN_PROGRESS and later produce exactly one of SOCK_CONNECTED or... | T | BLK, DEV, HDRV | VT-BLK-SCE-0018, VT-DEV-SCE-0018, VT-HDRV-SCE-0018 | planned |
| EN-SCE-049 | SCE | MUST | - | SCE MUST set owner_ctx to the full socket handle (CLASS/GEN/INDEX) in every IF-07 open and udp_open it... | T | BLK, DEV, HDRV | VT-BLK-SCE-0049, VT-DEV-SCE-0049, VT-HDRV-SCE-0049 | planned |
| EN-SCE-050 | SCE | MUST | - | SCE MUST map SO_REUSEADDR to IF-07 open / udp_open flag bit2 REUSEADDR and leave enforcement to XPT; its... | T | BLK, DEV, HDRV | VT-BLK-SCE-0050, VT-DEV-SCE-0050, VT-HDRV-SCE-0050 | planned |
| EN-SCE-051 | SCE | MUST | - | SCE never requests TCP Fast Open in v1 (no API exposure): SCE MUST pass an empty early_data and MUST NOT... | T | BLK, DEV, HDRV | VT-BLK-SCE-0051, VT-DEV-SCE-0051, VT-HDRV-SCE-0051 | planned |
| EN-SCE-019 | SCE | MUST | - | SCE MUST re-evaluate a socket's RMASK whenever an input that affects it changes (IF-07... | T | BLK, DEV, HDRV | VT-BLK-SCE-0019, VT-DEV-SCE-0019, VT-HDRV-SCE-0019 | planned |
| EN-SCE-020 | SCE | MUST | - | SCE MUST post completion events (SOCK_CONNECTED, SOCK_ERROR, SOCK_TLS_TICKET, SOCK_ZC_RX) regardless of... | T | BLK, HDRV | VT-BLK-SCE-0020, VT-HDRV-SCE-0020 | planned |
| EN-SCE-021 | SCE | MUST | - | Event RESULT fields MUST carry the values defined in REG 40 Table 12.3, read at the time the event is... | T | BLK, HDRV | VT-BLK-SCE-0021, VT-HDRV-SCE-0021 | planned |
| EN-SCE-022 | SCE | MUST | - | SCE MUST forward a socket's SEND data to XPT/TLS strictly in SQE order and MUST NOT start passing data of... | T | BLK, HDRV | VT-BLK-SCE-0022, VT-HDRV-SCE-0022 | planned |
| EN-SCE-023 | SCE | MUST | - | SCE MUST NOT grant HIF more TX credit for a socket than the send space XPT/TLS has reported for it (ARCH... | T | BLK, HDRV | VT-BLK-SCE-0023, VT-HDRV-SCE-0023 | planned |
| EN-SCE-024 | SCE | MUST | - | DGRAM SEND/SENDTO MUST be passed to IF-07 udp_sendto as one BufChain per datagram, with TOS/TTL from the... | T | BLK, HDRV | VT-BLK-SCE-0024, VT-HDRV-SCE-0024 | planned |
| EN-SCE-025 | SCE | MUST | - | SCE MUST return receive credit to XPT (recv_done) or TLS (rx_credit) only for bytes whose host write has... | T | BLK, HDRV | VT-BLK-SCE-0025, VT-HDRV-SCE-0025 | planned |
| EN-SCE-026 | SCE | MUST | - | Without a posted RECV, SCE MUST leave stream data in XPT/TLS buffers (not pull it into SCE), so a slow... | T | BLK, HDRV | VT-BLK-SCE-0026, VT-HDRV-SCE-0026 | planned |
| EN-SCE-027 | SCE | MUST | - | UDP datagrams arriving when the socket's receive queue (SO_RCVBUF) is full MUST be dropped and counted by... | T | BLK, HDRV | VT-BLK-SCE-0027, VT-HDRV-SCE-0027 | planned |
| EN-SCE-029 | SCE | MUST | - | SCE MUST complete SOCK_SETOPT/SOCK_GETOPT for an unknown level/option, a get-only option on set, or a... | T | BLK, HDRV | VT-BLK-SCE-0029, VT-HDRV-SCE-0029 | planned |
| EN-SCE-030 | SCE | MUST | - | An accepted socket MUST inherit all options of its listening socket that are in effect when the connection... | T | BLK, HDRV | VT-BLK-SCE-0030, VT-HDRV-SCE-0030 | planned |
| EN-SCE-031 | SCE | MUST | - | SOCK_GETOPT MUST return the effective value in use (after clamping), not the value requested. *Verify:* T... | T | BLK, HDRV | VT-BLK-SCE-0031, VT-HDRV-SCE-0031 | planned |
| EN-SCE-032 | SCE | MUST | - | SCE MUST refuse to start a client handshake with TLS_VERIFY_MODE = NONE unless MGT policy... | T | BLK, HDRV | VT-BLK-SCE-0032, VT-HDRV-SCE-0032 | planned |
| EN-SCE-033 | SCE | MUST | - | SCE MUST pass credential, trust-store and PSK ids to TLS unchanged and MUST NOT access key material (ARCH... | T | BLK, HDRV | VT-BLK-SCE-0033, VT-HDRV-SCE-0033 | planned |
| EN-SCE-034 | SCE | MUST | - | On a socket with flags.TLS = 1 and TLS_AUTO_HS = 0, SCE MUST reject TLS_HANDSHAKE with INVALID_STATE while... | T | BLK, HDRV | VT-BLK-SCE-0034, VT-HDRV-SCE-0034 | planned |
| EN-SCE-035 | SCE | MUST | - | Using an expired or evicted SESSION for resumption MUST NOT fail the connection: TLS falls back to a full... | T | BLK, HDRV | VT-BLK-SCE-0035, VT-HDRV-SCE-0035 | planned |
| EN-SCE-036 | SCE | MUST | - | SESSION objects MUST be freed on R2 and R3 and MUST NOT be persisted. *Verify:* T at BLK: R2 and R3 free... | T | BLK, HDRV | VT-BLK-SCE-0036, VT-HDRV-SCE-0036 | planned |
| EN-SCE-037 | SCE | MUST | - | When IF-08 reports a TLS 30 Section 13.1 code, SCE MUST return status 0x0400 + code rather than the... | T | HDRV, CONF, SEC | VT-HDRV-SCE-0037, VT-CONF-SCE-0037, VT-SEC-SCE-0037 | planned |
| EN-SCE-038 | SCE | MUST | - | SCE MUST NOT expose any IFC Status value directly in a CQE (EN-IFC-015). The host error (errno-style)... | T | BLK, DEV, HDRV | VT-BLK-SCE-0038, VT-DEV-SCE-0038, VT-HDRV-SCE-0038 | planned |
| EN-SCE-039 | SCE | MUST | - | An asynchronous connection failure (reset, user timeout, fatal TLS alert, poisoned data, truncation) MUST... | T | BLK, DEV, HDRV | VT-BLK-SCE-0039, VT-DEV-SCE-0039, VT-HDRV-SCE-0039 | planned |
| EN-SCE-040 | SCE | MUST | - | so_error MUST be cleared by SOCK_GETOPT(SO_ERROR) or by the first data-path command that returns it after... | T | BLK, DEV, HDRV | VT-BLK-SCE-0040, VT-DEV-SCE-0040, VT-HDRV-SCE-0040 | planned |
| EN-SCE-041 | SCE | MUST | - | Data already received before a reset MUST NOT be delivered after the reset is reported (RFC 9293 semantics... | T | BLK, DEV, HDRV | VT-BLK-SCE-0041, VT-DEV-SCE-0041, VT-HDRV-SCE-0041 | planned |
| EN-SCE-042 | SCE | MUST | - | On R2, SCE MUST reach its idle state (no outstanding IF-05/07/08 ops, all BufChains released, all entries... | T | BLK, DEV, HDRV | VT-BLK-SCE-0042, VT-DEV-SCE-0042, VT-HDRV-SCE-0042 | planned |
| EN-SCE-043 | SCE | MUST | - | Across R2, SCE MUST keep each entry's generation so that no handle issued before R2 is valid after it.... | T | BLK, DEV, HDRV | VT-BLK-SCE-0043, VT-DEV-SCE-0043, VT-HDRV-SCE-0043 | planned |
| EN-SCE-044 | SCE | MUST | - | SCE MUST report every interface protocol violation it detects on IF-19 with the interface id (EN-IFC-014)... | T | BLK, DEV, HDRV | VT-BLK-SCE-0044, VT-DEV-SCE-0044, VT-HDRV-SCE-0044 | planned |
| EN-SCE-045 | SCE | MUST | - | SCE trace records on IF-20 MUST contain only handles, opcodes, lengths, status and timestamps, never... | T | BLK, DEV, HDRV | VT-BLK-SCE-0045, VT-DEV-SCE-0045, VT-HDRV-SCE-0045 | planned |
| EN-SCE-046 | SCE | MUST | - | SCE MUST provide the SCE_SOCKETS snapshot with the layout above, each record taken atomically for its... | T | BLK, DEV, HDRV | VT-BLK-SCE-0046, VT-DEV-SCE-0046, VT-HDRV-SCE-0046 | planned |
| EN-SCE-047 | SCE | MUST | - | SCE MUST account every PBM cell it holds per socket (offset 40 above) and per pool through IF-16 owner... | T | BLK, DEV, HDRV | VT-BLK-SCE-0047, VT-DEV-SCE-0047, VT-HDRV-SCE-0047 | planned |
| EN-SCE-048 | SCE | MUST | - | Every event SCE drops because of event-CQ overflow MUST be counted under drop reason 50 SCE_EVENT (REG 40... | T | BLK, DEV, HDRV | VT-BLK-SCE-0048, VT-DEV-SCE-0048, VT-HDRV-SCE-0048 | planned |
| EN-SCE-052 | SCE | MUST | - | SCE MUST use at most 4 IF-17 timers in every build and MUST NOT allocate a timer per socket or per... | T | BLK, DEV, HDRV | VT-BLK-SCE-0052, VT-DEV-SCE-0052, VT-HDRV-SCE-0052 | planned |
| EN-SCE-053 | SCE | MUST | - | SCE MUST implement IP_ADD_MEMBERSHIP, IP_DROP_MEMBERSHIP, IPV6_JOIN_GROUP and IPV6_LEAVE_GROUP on DGRAM... | T | BLK, DEV, HDRV | VT-BLK-SCE-0053, VT-DEV-SCE-0053, VT-HDRV-SCE-0053 | planned |
| EN-SCE-054 | SCE | MUST | - | SCE MUST map the IF-05 v0.3 DnsOutcome to REG statuses before the generic IF-05 rows of Section 8.1: OK to... | T | BLK, DEV, HDRV | VT-BLK-SCE-0054, VT-DEV-SCE-0054, VT-HDRV-SCE-0054 | planned |
| EN-SCE-055 | SCE | MUST | - | SCE MUST build TlsConfig with the IF-08 v0.2 fields resume_ref (from the SESSION handle), psk_id... | T | BLK, DEV, HDRV | VT-BLK-SCE-0055, VT-DEV-SCE-0055, VT-HDRV-SCE-0055 | planned |

Retired (not untraced):
- `EN-SCE-028` [DELETED] 0-RTT is not in v1 (TLS 30 EN-TLS-070); RECV RESULT1 bit 2 is reserved (REG 4...

### A.14 API (41-socket-api.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-API-001 | API | MUST | - | The library MUST reject any call whose reserved flag bits are non-zero with EN_EINVAL before submitting... | T, I | HDRV, DEV | VT-HDRV-API-0001, VT-DEV-API-0001 | planned |
| EN-API-002 | API | MUST | - | Every function that can fail because of a device status MUST make the EnDetail of that failure... | T, I | HDRV, DEV | VT-HDRV-API-0002, VT-DEV-API-0002 | planned |
| EN-API-003 | API | MUST | - | The library core and driver core MUST use the device only through EnTransport and the system only through... | T, I | HDRV, DEV | VT-HDRV-API-0003, VT-DEV-API-0003 | planned |
| EN-API-004 | API | MUST | - | The socket API semantics (results, errors, ordering) MUST be identical on all transports; only performance... | T, I | HDRV, DEV | VT-HDRV-API-0004, VT-DEV-API-0004 | planned |
| EN-API-005 | API | MUST | - | A transport MUST implement every op of EnTransport except dma_* (required only when caps.dma = 1),... | T, I | HDRV, DEV | VT-HDRV-API-0005, VT-DEV-API-0005 | planned |
| EN-API-006 | API | MUST | - | The SPI/QSPI transport MUST retry a register read that fails its CRC at least twice before returning... | T, I | HDRV, DEV | VT-HDRV-API-0006, VT-DEV-API-0006 | planned |
| EN-API-007 | API | MUST | - | The driver core MUST place all rings and buffers in DEV location when caps.dma = 0 (SPI/QSPI). *Ref:* REG... | T, I | HDRV, DEV | VT-HDRV-API-0007, VT-DEV-API-0007 | planned |
| EN-API-047 | API | SHOULD | - | The driver core SHOULD place all rings and buffers in HOST location when caps.dma = 1. *Ref:* REG 40... | T, I | HDRV, DEV | VT-HDRV-API-0047, VT-DEV-API-0047 | planned |
| EN-API-008 | API | MUST | - | A blocking call MUST return no later than its timeout plus the device's class I bound plus 100 ms of... | T, I | HDRV, DEV | VT-HDRV-API-0008, VT-DEV-API-0008 | planned |
| EN-API-009 | API | MUST | - | A non-blocking call MUST NOT wait for network events; it MAY wait for the device's class I completion of... | T, I | HDRV, DEV | VT-HDRV-API-0009, VT-DEV-API-0009 | planned |
| EN-API-010 | API | MUST | - | For every successfully submitted async operation the library MUST invoke the callback exactly once,... | T, I | HDRV, DEV | VT-HDRV-API-0010, VT-DEV-API-0010 | planned |
| EN-API-011 | API | MUST | - | Completion callbacks MUST be invoked only from en_dispatch (called by the application) or from the... | T, I | HDRV, DEV | VT-HDRV-API-0011, VT-DEV-API-0011 | planned |
| EN-API-012 | API | MUST | - | en_op_cancel MUST return EN_EALREADY if the operation already completed (the callback has run or is... | T, I | HDRV, DEV | VT-HDRV-API-0012, VT-DEV-API-0012 | planned |
| EN-API-056 | API | MAY | - | The library MAY satisfy a non-blocking en_recv/en_send locally with EN_EAGAIN when its cached readiness... | T, I | HDRV, DEV | VT-HDRV-API-0056, VT-DEV-API-0056 | planned |
| EN-API-013 | API | MUST | - | en_dev_open MUST fail with EN_EVERSION if SPEC_VER.MAJOR differs from the major version the library... | T, I | HDRV, DEV | VT-HDRV-API-0013, VT-DEV-API-0013 | planned |
| EN-API-014 | API | MUST | - | The library MUST take every capacity limit (N_SOCKETS, N_TLS_SESSIONS, N_HQ, queue sizes, CAP4.MDTS_LOG2,... | T, I | HDRV, DEV | VT-HDRV-API-0014, VT-DEV-API-0014 | planned |
| EN-API-015 | API | MUST | - | On SPI/QSPI en_isr MUST NOT perform any transport operation; on PCIe it MUST perform at most two register... | T, I | HDRV, DEV | VT-HDRV-API-0015, VT-DEV-API-0015 | planned |
| EN-API-016 | API | MUST | - | On a stream socket the library MUST deliver the bytes of successive en_send calls to the device in call... | T, I | HDRV, DEV | VT-HDRV-API-0016, VT-DEV-API-0016 | planned |
| EN-API-017 | API | MUST | - | When two threads call en_send (or en_recv) on the same stream socket concurrently, the library MUST... | T, I | HDRV, DEV | VT-HDRV-API-0017, VT-DEV-API-0017 | planned |
| EN-API-018 | API | MUST | - | A blocking en_send that has transferred some bytes and then hits SO_SNDTIMEO or a later error MUST return... | T, I | HDRV, DEV | VT-HDRV-API-0018, VT-DEV-API-0018 | planned |
| EN-API-019 | API | MUST | - | en_recv MUST return EN_OK, got = 0 and ri.EOF = 1 for an orderly end of stream (TCP FIN, or TLS... | T, I | HDRV, DEV | VT-HDRV-API-0019, VT-DEV-API-0019 | planned |
| EN-API-020 | API | MUST | - | Any call made with a handle whose generation is stale (closed socket, or any handle after a device reset)... | T, I | HDRV, DEV | VT-HDRV-API-0020, VT-DEV-API-0020 | planned |
| EN-API-021 | API | MUST | - | en_sock_close MUST release the library's per-socket state only after the device's SOCK_CLOSE completion,... | T, I | HDRV, DEV | VT-HDRV-API-0021, VT-DEV-API-0021 | planned |
| EN-API-022 | API | MUST | - | en_poll MUST NOT report a socket ready for a condition that does not hold according to a SOCK_STATUS or... | T, I | HDRV, DEV | VT-HDRV-API-0022, VT-DEV-API-0022 | planned |
| EN-API-023 | API | MUST | - | The library MUST size every event CQ it creates by the REG 40 Section 12.1 EVT_RESERVE formula for the... | T, I | HDRV, DEV | VT-HDRV-API-0023, VT-DEV-API-0023 | planned |
| EN-API-024 | API | MUST | - | en_cred_set_put, en_trust_anchor_add, en_crl_add, en_ocsp_staple_put and en_psk_put MUST each be executed... | T, I | HDRV, DEV | VT-HDRV-API-0024, VT-DEV-API-0024 | planned |
| EN-API-025 | API | MUST | - | The library MUST NOT keep a copy of PSK or key bytes passed to en_psk_put / en_key_import_wrapped after... | T, I | HDRV, DEV | VT-HDRV-API-0025, VT-DEV-API-0025 | planned |
| EN-API-026 | API | MUST | - | en_fw_update MUST implement the host flow of MGT 42 Section 10 (FWUP_BEGIN, FWUP_DATA chunks no larger... | T, I | HDRV, DEV | VT-HDRV-API-0026, VT-DEV-API-0026 | planned |
| EN-API-048 | API | MUST | - | en_link_get, en_link_set, en_phy_mdio and en_phy_ctrl MUST pass the operation to the device unchanged as... | T, I | HDRV, DEV | VT-HDRV-API-0048, VT-DEV-API-0048 | planned |
| EN-API-051 | API | MUST | - | The library MUST pass IP_ADD_MEMBERSHIP, IP_DROP_MEMBERSHIP, IPV6_JOIN_GROUP and IPV6_LEAVE_GROUP to the... | T, I | HDRV, DEV | VT-HDRV-API-0051, VT-DEV-API-0051 | planned |
| EN-API-027 | API | MUST | - | The library MUST handle every option marked L locally without a device command, MUST pass every option... | T, I | HDRV, DEV | VT-HDRV-API-0027, VT-DEV-API-0027 | planned |
| EN-API-028 | API | MUST | - | A send completion (return of a blocking or non-blocking en_send, or its async callback) MUST occur only... | T, I | HDRV, DEV | VT-HDRV-API-0028, VT-DEV-API-0028 | planned |
| EN-API-029 | API | MUST | - | On SPI/QSPI the library MUST hold the window lock for the whole sequence "write DMW_BASE, access WIN" so... | T, I | HDRV, DEV | VT-HDRV-API-0029, VT-DEV-API-0029 | planned |
| EN-API-030 | API | MUST | - | In v1 en_socket with EN_SOCK_ZC_RX MUST fail with EN_EOPNOTSUPP unless CAP_FEAT.FEAT_ZCOPY = 1 (which a v1... | T, I | HDRV, DEV | VT-HDRV-API-0030, VT-DEV-API-0030 | planned |
| EN-API-031 | API | MUST | - | The library MUST translate every REG status to EnErr exactly as in the table of this section, and every... | T, I | HDRV, DEV | VT-HDRV-API-0031, VT-DEV-API-0031 | planned |
| EN-API-032 | API | MUST | - | For EN_ETLS, EN_ECRED, EN_EFW and EN_ECFG the library MUST make the device status and RESULT1/RESULT2... | T, I | HDRV, DEV | VT-HDRV-API-0032, VT-DEV-API-0032 | planned |
| EN-API-053 | API | MUST | - | The library MUST map each EnErr value to the native error of the same name 1:1 in any POSIX compatibility... | T, I | HDRV, DEV | VT-HDRV-API-0053, VT-DEV-API-0053 | planned |
| EN-API-054 | API | MUST | - | A socket with index i MUST use I/O pair 1 + (i mod io_queues) for its whole life, where io_queues is the... | T, I | HDRV, DEV | VT-HDRV-API-0054, VT-DEV-API-0054 | planned |
| EN-API-033 | API | MUST | - | The library MUST submit every command for a given socket on the same SQ for the life of the socket, so... | T, I | HDRV, DEV | VT-HDRV-API-0033, VT-DEV-API-0033 | planned |
| EN-API-034 | API | MUST | - | The library MUST keep at most one mailbox command outstanding, protected by a lock in RTOS mode, and MUST... | T, I | HDRV, DEV | VT-HDRV-API-0034, VT-DEV-API-0034 | planned |
| EN-API-035 | API | MUST | - | The library MUST NOT submit to an SQ more commands than leave room in its CQ for their completions plus... | T, I | HDRV, DEV | VT-HDRV-API-0035, VT-DEV-API-0035 | planned |
| EN-API-036 | API | MUST | - | In RTOS mode every API function MUST be safe to call concurrently from different tasks, including... | T, I | HDRV, DEV | VT-HDRV-API-0036, VT-DEV-API-0036 | planned |
| EN-API-037 | API | MUST | - | A blocking function called from a completion callback MUST return EN_EDEADLK immediately without... | T, I | HDRV, DEV | VT-HDRV-API-0037, VT-DEV-API-0037 | planned |
| EN-API-038 | API | MUST | - | The library MUST NOT hold an internal lock while invoking an application callback. *Verify:* T at HDRV... | T, I | HDRV, DEV | VT-HDRV-API-0038, VT-DEV-API-0038 | planned |
| EN-API-039 | API | MUST | - | The driver MUST read a CQE's PHASE byte before any other byte of the CQE and MUST treat the CQE as valid... | T, I | HDRV, DEV | VT-HDRV-API-0039, VT-DEV-API-0039 | planned |
| EN-API-040 | API | MUST | - | The driver MUST complete an outstanding operation only from its matching CQE (SQ_ID and CMD_ID), and MUST... | T, I | HDRV, DEV | VT-HDRV-API-0040, VT-DEV-API-0040 | planned |
| EN-API-041 | API | MUST | - | After en_dev_open returns, the library MUST NOT allocate memory (all state comes from the arena or the... | T, I | HDRV, DEV | VT-HDRV-API-0041, VT-DEV-API-0041 | planned |
| EN-API-055 | API | MUST | - | The library build for the reference MCU MUST stay within the budgets of this table (code, static RAM,... | T, I | HDRV, DEV | VT-HDRV-API-0055, VT-DEV-API-0055 | planned |
| EN-API-042 | API | MUST | - | After a device reset or fault the library MUST complete every outstanding operation exactly once with... | T, I | HDRV, DEV | VT-HDRV-API-0042, VT-DEV-API-0042 | planned |
| EN-API-043 | API | MUST | - | When the host watchdog is enabled (MGT 42 Section 7), the library MUST write HOST_HEARTBEAT at least every... | T, I | HDRV, DEV | VT-HDRV-API-0043, VT-DEV-API-0043 | planned |
| EN-API-044 | API | MUST | - | The library MUST range-check every length, index and handle read from the device (CQE fields, IDENTIFY... | T, I | HDRV, DEV | VT-HDRV-API-0044, VT-DEV-API-0044 | planned |
| EN-API-045 | API | MUST | - | A library acting as DO MUST notify the packet driver (QUIESCE) and wait for its acknowledgement, bounded... | T, I | HDRV, DEV | VT-HDRV-API-0045, VT-DEV-API-0045 | planned |
| EN-API-049 | API | MUST | FEAT_SHARED_MAC | A library acting as DO MUST send L2_ADMIN_SET for SHARED_MAC (parameter 11) or MGT key 0x0B10 only when... | T, I | HDRV, DEV | VT-HDRV-API-0049, VT-DEV-API-0049 | planned |
| EN-API-050 | API | MUST | FEAT_L2PT | A library acting as DO MUST reject a change of the device ephemeral range (tcp.ephemeral_low,... | T, I | HDRV, DEV | VT-HDRV-API-0050, VT-DEV-API-0050 | planned |
| EN-API-046 | API | MUST | - | en_psk_put MUST pass a plaintext PSK to the device unchanged on the privileged path and return the device... | T, I | HDRV, DEV | VT-HDRV-API-0046, VT-DEV-API-0046 | planned |

### A.15 MGT (42-management.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-MGT-001 | MGT | MUST | - | MGT MUST return exactly one response per IF-15 command, within the bound of the command's class, including... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0001, VT-DEV-MGT-0001, VT-HDRV-MGT-0001 | planned |
| EN-MGT-002 | MGT | MUST | - | MGT MUST execute commands from the mailbox and from the admin SQ independently (one outstanding each), so... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0002, VT-DEV-MGT-0002, VT-HDRV-MGT-0002 | planned |
| EN-MGT-003 | MGT | MUST | - | MGT MUST accept IF-19 records from every block in task context and MUST write every record of severity >=... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0003, VT-DEV-MGT-0003, VT-HDRV-MGT-0003 | planned |
| EN-MGT-004 | MGT | MUST | - | On fatal MGT MUST capture the first fatal cause in REG FATAL_CODE/FATAL_INFO* (REG EN-REG-031), log it,... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0004, VT-DEV-MGT-0004, VT-HDRV-MGT-0004 | planned |
| EN-MGT-005 | MGT | MUST | - | IF-19 timestamp, IF-20 timestamp and log entry timestamps MUST all be taken from IF-17 now() (microseconds... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0005, VT-DEV-MGT-0005, VT-HDRV-MGT-0005 | planned |
| EN-MGT-006 | MGT | MUST | - | IF-20 records MUST NOT carry payload bytes, key material or TLS plaintext in any mode or lifecycle state.... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0006, VT-DEV-MGT-0006, VT-HDRV-MGT-0006 | planned |
| EN-MGT-007 | MGT | MUST | - | Lossy trace MUST be available in every lifecycle state without test mode; lossless mode MUST be enabled... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0007, VT-DEV-MGT-0007, VT-HDRV-MGT-0007 | planned |
| EN-MGT-008 | MGT | MUST | - | In lossless mode no trace record of an enabled source MUST be lost: the seq sequence at the sink MUST be... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0008, VT-DEV-MGT-0008, VT-HDRV-MGT-0008 | planned |
| EN-MGT-009 | MGT | MUST | - | In lossy mode MGT MUST count every dropped record and report the count in the TRACE_CONFIG completion and... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0009, VT-DEV-MGT-0009, VT-HDRV-MGT-0009 | planned |
| EN-MGT-010 | MGT | MUST | - | The device MUST reach STATE = READY within CAP3.READY_TIMEOUT x 100 ms of reset deassertion when boot... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0010, VT-DEV-MGT-0010, VT-HDRV-MGT-0010 | planned |
| EN-MGT-011 | MGT | MUST | - | The device MUST apply the persisted configuration before entering READY, and MUST fall back to factory... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0011, VT-DEV-MGT-0011, VT-HDRV-MGT-0011 | planned |
| EN-MGT-012 | MGT | MUST | - | CONFIG_SET MUST reject an unknown key with CFG_UNKNOWN_KEY, a malformed or out-of-range value with... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0012, VT-DEV-MGT-0012, VT-HDRV-MGT-0012 | planned |
| EN-MGT-013 | MGT | MUST | - | CONFIG_GET MUST return the effective running value of every key in the requested range that exists in the... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0013, VT-DEV-MGT-0013, VT-HDRV-MGT-0013 | planned |
| EN-MGT-014 | MGT | MUST | - | CONFIG_SAVE MUST write the running configuration to NVM atomically (old copy intact until the new copy... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0014, VT-DEV-MGT-0014, VT-HDRV-MGT-0014 | planned |
| EN-MGT-015 | MGT | MUST | - | TIME_SET MUST reject a time earlier than the SEC last-known-good floor with INVALID_FIELD (RESULT1 = 1)... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0015, VT-DEV-MGT-0015, VT-HDRV-MGT-0015 | planned |
| EN-MGT-016 | MGT | MUST | - | When a TLS operation needs trusted time and none is set, MGT MUST post event TIME_REQUIRED (REG 0x0305) at... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0016, VT-DEV-MGT-0016, VT-HDRV-MGT-0016 | planned |
| EN-MGT-017 | MGT | MUST | - | MGT MUST log an audit entry (Section 6.4) for every credential, trust store, key and PSK create, commit,... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0017, VT-DEV-MGT-0017, VT-HDRV-MGT-0017 | planned |
| EN-MGT-036 | MGT | MUST | - | With the L2 path enabled and SHARED_MAC = 0, CONFIG_SET of link.mac to a value equal to the current... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0036, VT-DEV-MGT-0036, VT-HDRV-MGT-0036 | planned |
| EN-MGT-038 | MGT | MUST | FEAT_SHARED_MAC | CONFIG_SET and CONFIG_GET of key 0x0B10 path.shared_mac MUST read and write the L2_ADMIN parameter... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0038, VT-DEV-MGT-0038, VT-HDRV-MGT-0038 | planned |
| EN-MGT-044 | MGT | MUST | FEAT_L2PT | MGT MUST route L2_PORT_RESERVE (RESERVE, RELEASE, CLEAR_ALL) to NET, MUST return the conflict status... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0044, VT-DEV-MGT-0044, VT-HDRV-MGT-0044 | planned |
| EN-MGT-039 | MGT | MUST | - | MGT MUST implement LINK_GET and LINK_SET for every link instance below CAP_LINK.N_LINKS with the semantics... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0039, VT-DEV-MGT-0039, VT-HDRV-MGT-0039 | planned |
| EN-MGT-040 | MGT | MUST | - | After every release of PHY_RST_N (power-on, R1 where it resets the PHY, PHY_CTRL RESET) MGT MUST discover... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0040, VT-DEV-MGT-0040, VT-HDRV-MGT-0040 | planned |
| EN-MGT-041 | MGT | MUST | - | PHY_MDIO and PHY_CTRL MUST be accepted only on the mailbox or admin SQ with privilege CFG (reads of... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0041, VT-DEV-MGT-0041, VT-HDRV-MGT-0041 | planned |
| EN-MGT-042 | MGT | MUST | - | Link-type-specific commands (for example IEEE 802.11 scan and connect) MUST be confined to opcodes... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0042, VT-DEV-MGT-0042, VT-HDRV-MGT-0042 | planned |
| EN-MGT-043 | MGT | MUST | - | The link.* keys MUST apply to the link instance named in the command (default 0), a link id at or above... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0043, VT-DEV-MGT-0043, VT-HDRV-MGT-0043 | planned |
| EN-MGT-019 | MGT | MUST | - | STATS_GET with clear-after-read MUST read and clear the group atomically, so that no event is lost or... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0019, VT-DEV-MGT-0019, VT-HDRV-MGT-0019 | planned |
| EN-MGT-020 | MGT | MUST | - | Counter group DROP MUST return, for each reason r, the same value a DROP_CNT[r] register read would return... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0020, VT-DEV-MGT-0020, VT-HDRV-MGT-0020 | planned |
| EN-MGT-021 | MGT | MUST | - | Every drop counted in DROP MUST also be counted in exactly one of DROP_STACK or DROP_L2 when the drop... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0021, VT-DEV-MGT-0021, VT-HDRV-MGT-0021 | planned |
| EN-MGT-022 | MGT | MUST | - | Snapshots MUST contain no key material, TLS plaintext or payload bytes, MUST be available in every... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0022, VT-DEV-MGT-0022, VT-HDRV-MGT-0022 | planned |
| EN-MGT-045 | MGT | MUST | - | MGT MUST return snapshots 4 to 7 and 11 to 13 in exactly the layouts of TCP 21 Section 18.4 and L3 20... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0045, VT-DEV-MGT-0045, VT-HDRV-MGT-0045 | planned |
| EN-MGT-023 | MGT | MUST | - | When the ring is full the oldest entry MUST be overwritten and LOG_READ MUST report the number of entries... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0023, VT-DEV-MGT-0023, VT-HDRV-MGT-0023 | planned |
| EN-MGT-024 | MGT | MUST | - | With log.persist = 1, ERROR and FATAL entries MUST survive R3 (at least the last 32 such entries) and be... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0024, VT-DEV-MGT-0024, VT-HDRV-MGT-0024 | planned |
| EN-MGT-025 | MGT | MUST | - | Log entries and LOG events MUST NOT contain key material, TLS plaintext or payload bytes. *Verify:* T at... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0025, VT-DEV-MGT-0025, VT-HDRV-MGT-0025 | planned |
| EN-MGT-026 | MGT | MUST | - | Every event listed in Section 6.4 MUST produce exactly one audit entry with the opcode or cause in... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0026, VT-DEV-MGT-0026, VT-HDRV-MGT-0026 | planned |
| EN-MGT-027 | MGT | MUST | - | Each fault id MUST produce the detection in its row (or the error the owning module specifies) and an... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0027, VT-DEV-MGT-0027, VT-HDRV-MGT-0027 | planned |
| EN-MGT-028 | MGT | MUST | - | The device MUST meet every bound of the recovery-time table; a bound expressed through a CAP field MUST... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0028, VT-DEV-MGT-0028, VT-HDRV-MGT-0028 | planned |
| EN-MGT-029 | MGT | MUST | - | R2 MUST abort all sockets and L2 rings and release all their buffers without affecting the link,... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0029, VT-DEV-MGT-0029, VT-HDRV-MGT-0029 | planned |
| EN-MGT-030 | MGT | MUST | - | A crash dump MUST survive R3 (and POR when stored in NVM) until CRASHDUMP_CLEAR and MUST contain no key... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0030, VT-DEV-MGT-0030, VT-HDRV-MGT-0030 | planned |
| EN-MGT-031 | MGT | MUST | - | In recovery mode the device MUST accept a complete firmware update over the mailbox (Section 10) and MUST... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0031, VT-DEV-MGT-0031, VT-HDRV-MGT-0031 | planned |
| EN-MGT-032 | MGT | MUST | - | FWUP_DATA MUST be accepted only at offset = bytes received so far (else FW_SEQUENCE_ERROR with RESULT1 =... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0032, VT-DEV-MGT-0032, VT-HDRV-MGT-0032 | planned |
| EN-MGT-033 | MGT | MUST | - | A new image booted in TRIAL MUST be rolled back to the previous COMMITTED image at the next R3 if... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0033, VT-DEV-MGT-0033, VT-HDRV-MGT-0033 | planned (fw.confirm_timeout 600 s rollback deadline; EN-VER-124; TF-MGT-05 closed) |
| EN-MGT-034 | MGT | MUST | - | An interrupted update (FWUP_ABORT, reset or power loss before FWUP_END succeeds) MUST leave the running... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0034, VT-DEV-MGT-0034, VT-HDRV-MGT-0034 | planned |
| EN-MGT-037 | MGT | MUST | - | MGT MUST post event STATE_CHANGE (REG Section 12) and an IF-19 event (OWNER_UNLOCKED, OWNER_CLAIMED,... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0037, VT-DEV-MGT-0037, VT-HDRV-MGT-0037 | planned |
| EN-MGT-046 | MGT | MUST | - | An ownership transfer (SEC_OWNER_UNLOCK then SEC_OWNER_CLAIM) MUST zeroize all credentials, keys,... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0046, VT-DEV-MGT-0046, VT-HDRV-MGT-0046 | planned |
| EN-MGT-035 | MGT | MUST | - | MGT MUST NOT have more than 8 IF-17 timers armed at any time, keeping additional deadlines on sorted lists... | T, I | BLK, DEV, HDRV | VT-BLK-MGT-0035, VT-DEV-MGT-0035, VT-HDRV-MGT-0035 | planned |

Retired (not untraced):
- `EN-MGT-018` [DELETED] Superseded by EN-MGT-036 (v0.2 removed shared-MAC mode; reinstated in v0.3 as...

### A.16 PKT (44-packet-driver.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-PKT-001 | PKT | MUST | - | A host MUST have exactly one DO per device; a PD MUST NOT write any register outside the driver-class set... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0001, VT-DEV-PKT-0001, VT-SEC-PKT-0001 | planned |
| EN-PKT-002 | PKT | MUST | - | The DO MUST be the only issuer of resets, DEV_CTRL writes, INT_MODE writes and firmware-update commands; a... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0002, VT-DEV-PKT-0002, VT-SEC-PKT-0002 | planned |
| EN-PKT-003 | PKT | MUST | - | The DO MUST expose to the PD, as a minimum, these services (informative IDL in Section 3.3): read the L2... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0003, VT-DEV-PKT-0003, VT-SEC-PKT-0003 | planned |
| EN-PKT-004 | PKT | SHOULD | - | The DO SHOULD apply an explicit policy to PD requests that widen exposure (PROMISC, ALLOW_* flags, rules... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0004, VT-DEV-PKT-0004, VT-SEC-PKT-0004 | planned |
| EN-PKT-005 | PKT | MUST | - | The PD MUST transmit only with a source MAC in the TX source-MAC list (default MAC_host, or MAC_dev with... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0005, VT-DEV-PKT-0005, VT-SEC-PKT-0005 | planned |
| EN-PKT-006 | PKT | MUST | - | The PD MUST report L2_MAC_LO/HI to the OS as the interface's permanent address, and an OS request to... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0006, VT-DEV-PKT-0006, VT-SEC-PKT-0006 | planned |
| EN-PKT-032 | PKT | MUST | - | When SHARED_IP = 1 or SHARED_MAC = 1 the host OS ephemeral port range MUST be disjoint from the device... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0032, VT-DEV-PKT-0032, VT-SEC-PKT-0032 | planned |
| EN-PKT-033 | PKT | MUST | - | On a shared address with SHARED_ADDR_MASTER = DEVICE, the OS stack MUST NOT run DHCP or SLAAC for the... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0033, VT-DEV-PKT-0033, VT-SEC-PKT-0033 | planned |
| EN-PKT-034 | PKT | MUST | - | For every local port that the OS binds or listens on, on a shared address (also an address-wildcard bind),... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0034, VT-DEV-PKT-0034, VT-SEC-PKT-0034 | planned |
| EN-PKT-067 | PKT | MUST | - | On a shared address with SHARED_ADDR_MASTER = HOST (the default), the OS stack MUST run address... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0067, VT-DEV-PKT-0067, VT-SEC-PKT-0067 | planned |
| EN-PKT-068 | PKT | MUST | - | The PD and the OS stack MUST NOT answer ARP or ND for an address that the device stack owns (a non-shared... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0068, VT-DEV-PKT-0068, VT-SEC-PKT-0068 | planned |
| EN-PKT-069 | PKT | MUST | FEAT_SHARED_MAC | With FEAT_SHARED_MAC built and SHARED_MAC = 1 the PD MUST use the single MAC (MAC_dev) as the interface... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0069, VT-DEV-PKT-0069, VT-SEC-PKT-0069 | planned |
| EN-PKT-070 | PKT | SHOULD | - | The PD and the DO SHOULD use separate MACs and separate IP addresses (the default); shared IP and shared... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0070, VT-DEV-PKT-0070, VT-SEC-PKT-0070 | planned |
| EN-PKT-071 | PKT | MUST | - | The DO MUST change SHARED_MAC, SHARED_IP, SHARED_ADDR_MASTER and SHARED_ECHO only with the interface down... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0071, VT-DEV-PKT-0071, VT-SEC-PKT-0071 | planned |
| EN-PKT-072 | PKT | MUST | - | Host port reservations are volatile (cleared by NET_DOWN, R2 and R3, EN-REG-165): after every interface up... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0072, VT-DEV-PKT-0072, VT-SEC-PKT-0072 | planned |
| EN-PKT-007 | PKT | MUST | - | The PD MUST NOT access any L2 register before L2_READY, and MUST treat every value read before L2_READY as... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0007, VT-DEV-PKT-0007, VT-SEC-PKT-0007 | planned |
| EN-PKT-008 | PKT | MUST | - | Buffer regions registered with L2_RING_SETUP MUST cover every buffer address the PD will ever place in a... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0008, VT-DEV-PKT-0008, VT-SEC-PKT-0008 | planned |
| EN-PKT-009 | PKT | MUST | - | (A-SEC-IOMMU) On PCIe the specification assumes the host OS enables DMA remapping (IOMMU) for the device;... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0009, VT-DEV-PKT-0009, VT-SEC-PKT-0009 | planned |
| EN-PKT-035 | PKT | MUST | - | The PD MUST complete the bring-up sequence in the order of Section 4.1: queue setup before offload... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0035, VT-DEV-PKT-0035, VT-SEC-PKT-0035 | planned |
| EN-PKT-036 | PKT | MUST | - | The PD MUST zero every completion ring before L2_RING_SETUP and MUST initialise its expected phase to 1... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0036, VT-DEV-PKT-0036, VT-SEC-PKT-0036 | planned |
| EN-PKT-056 | PKT | MUST | - | The PD MUST follow Section 4.2 on interface down and on unload, MUST NOT free or reuse a ring or buffer... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0056, VT-DEV-PKT-0056, VT-SEC-PKT-0056 | planned |
| EN-PKT-010 | PKT | MUST | - | The PD MUST write a descriptor-ring doorbell only with a tail that is ahead of the last tail it wrote by... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0010, VT-DEV-PKT-0010, VT-SEC-PKT-0010 | planned |
| EN-PKT-011 | PKT | MUST | - | On PCIe the PD MUST make descriptor writes visible to the device (the memory barrier that orders host... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0011, VT-DEV-PKT-0011, VT-SEC-PKT-0011 | planned |
| EN-PKT-012 | PKT | MUST | - | The PD MUST NOT reuse or free a TX buffer, or read an RX buffer, before the device completed the... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0012, VT-DEV-PKT-0012, VT-SEC-PKT-0012 | planned |
| EN-PKT-066 | PKT | MUST | - | The PD MUST detect completions by the phase bit as in Section 5.1, MUST zero each completion ring before... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0066, VT-DEV-PKT-0066, VT-SEC-PKT-0066 | planned |
| EN-PKT-013 | PKT | MUST | - | The PD MUST set every reserved descriptor bit to 0 and request only offloads enabled in L2_OFFLOAD_EN; a... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0013, VT-DEV-PKT-0013, VT-SEC-PKT-0013 | planned |
| EN-PKT-037 | PKT | MUST | - | The PD MUST keep each enabled RX queue posted with empty buffers: after enable at least half of the ring,... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0037, VT-DEV-PKT-0037, VT-SEC-PKT-0037 | planned |
| EN-PKT-038 | PKT | MUST | - | The PD MUST track the queue states of Table 5.1 from L2_xXQ_STATUS and L2_INT_MISC and MUST NOT write a... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0038, VT-DEV-PKT-0038, VT-SEC-PKT-0038 | planned |
| EN-PKT-039 | PKT | MUST | - | The PD MUST implement the driver states of Table 5.2 and MUST leave RUNNING (stop the OS transmit queues... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0039, VT-DEV-PKT-0039, VT-SEC-PKT-0039 | planned |
| EN-PKT-040 | PKT | MUST | - | The PD MUST build every TX frame as in Section 6.1 (SOP on the first and EOP on the last descriptor of the... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0040, VT-DEV-PKT-0040, VT-SEC-PKT-0040 | planned |
| EN-PKT-065 | PKT | MUST | - | The PD MUST treat the TX and RX TIMESTAMP fields as device-clock values for diagnostics only (not PTP... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0065, VT-DEV-PKT-0065, VT-SEC-PKT-0065 | planned |
| EN-PKT-044 | PKT | MUST | - | The PD MUST handle each TX completion STATUS as in Table 6.1, MUST free the frame's buffers exactly once,... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0044, VT-DEV-PKT-0044, VT-SEC-PKT-0044 | planned |
| EN-PKT-041 | PKT | MUST | - | The PD MUST assemble a received frame from NBUF buffers starting at DESC_IDX and MUST use LEN (not the... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0041, VT-DEV-PKT-0041, VT-SEC-PKT-0041 | planned |
| EN-PKT-045 | PKT | MUST | - | The PD MUST NOT deliver to the OS a frame whose completion shows fcs_ok = 0 (counted rx_fcs_error), MUST... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0045, VT-DEV-PKT-0045, VT-SEC-PKT-0045 | planned |
| EN-PKT-014 | PKT | MUST | - | The device MUST deliver to the host path only frames that the classifier of REG 40 Section 4.6.2 assigns... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0014, VT-DEV-PKT-0014, VT-SEC-PKT-0014 | planned |
| EN-PKT-015 | PKT | MUST | - | Within one RX queue the device MUST complete frames in arrival order; within one TX queue it MUST transmit... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0015, VT-DEV-PKT-0015, VT-SEC-PKT-0015 | planned |
| EN-PKT-016 | PKT | MUST | - | Exhaustion of RX descriptors or of the PKT_RX/PKT_TX pools MUST only drop host-path frames, counted, and... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0016, VT-DEV-PKT-0016, VT-SEC-PKT-0016 | planned |
| EN-PKT-017 | PKT | MUST | - | The device MUST re-assert a queue cause when the PD clears it or unmasks it while completions that the PD... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0017, VT-DEV-PKT-0017, VT-SEC-PKT-0017 | planned |
| EN-PKT-018 | PKT | MUST | - | Moderation MUST NOT delay an interrupt by more than USECS after the first unsignalled completion when... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0018, VT-DEV-PKT-0018, VT-SEC-PKT-0018 | planned |
| EN-PKT-019 | PKT | SHOULD | - | The PD SHOULD batch doorbell writes (one descriptor doorbell and one completion-head doorbell per poll... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0019, VT-DEV-PKT-0019, VT-SEC-PKT-0019 | planned |
| EN-PKT-020 | PKT | MUST | - | L2_INT_MISC causes (QUEUE_ERROR, LINK_CHANGE, CFG_CHANGED) MUST NOT be moderated; the PD MUST handle them... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0020, VT-DEV-PKT-0020, VT-SEC-PKT-0020 | planned |
| EN-PKT-042 | PKT | MUST | - | The PD MUST consume completions only up to its budget per pass, MUST publish the new completion head after... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0042, VT-DEV-PKT-0042, VT-SEC-PKT-0042 | planned |
| EN-PKT-043 | PKT | MUST | - | The PD MUST release consumed completions to the device by writing the completion head (L2_TXC_DB,... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0043, VT-DEV-PKT-0043, VT-SEC-PKT-0043 | planned |
| EN-PKT-021 | PKT | MUST | - | The PD MUST advertise to the OS only offloads whose bit is set in both L2_OFFLOAD_CAP and L2_OFFLOAD_EN... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0021, VT-DEV-PKT-0021, VT-SEC-PKT-0021 | planned |
| EN-PKT-022 | PKT | MUST | FEAT_TSO | With TSO the device MUST produce segments whose headers are derived from the template header: IPv4 total... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0022, VT-DEV-PKT-0022, VT-SEC-PKT-0022 | planned |
| EN-PKT-046 | PKT | MUST | FEAT_TSO | The PD MUST request TSO only for a TCP frame whose headers fit the first SOP descriptor's buffer or are... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0046, VT-DEV-PKT-0046, VT-SEC-PKT-0046 | planned |
| EN-PKT-047 | PKT | MUST | FEAT_RSS | With RSS the PD MUST write a key of 40 random bytes (not a fixed or all-zero key) to L2_RSS_KEY and an... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0047, VT-DEV-PKT-0047, VT-SEC-PKT-0047 | planned |
| EN-PKT-048 | PKT | MUST | FEAT_LRO | The PD MUST enable LRO on a queue only when the OS has asked for receive coalescing (hardware GRO or LRO)... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0048, VT-DEV-PKT-0048, VT-SEC-PKT-0048 | planned |
| EN-PKT-049 | PKT | MUST | - | The PD MUST maintain L2_MC_HASH as the union of the bins of the OS's multicast groups, MUST set... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0049, VT-DEV-PKT-0049, VT-SEC-PKT-0049 | planned |
| EN-PKT-061 | PKT | MUST | - | The PD MUST use VLAN offloads only for VLAN ids that the DO has placed in the VLAN allow list, MUST NOT... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0061, VT-DEV-PKT-0061, VT-SEC-PKT-0061 | planned |
| EN-PKT-062 | PKT | MUST | - | The PD MUST obtain every change that widens the exposure of the host path (PROMISC, ALLOW_* flags,... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0062, VT-DEV-PKT-0062, VT-SEC-PKT-0062 | planned |
| EN-PKT-050 | PKT | MUST | - | The PD MUST take carrier only from L2_STATUS.LINK_UP / LINK_INFO[n].LINK_UP and L2_INT_MISC.LINK_CHANGE,... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0050, VT-DEV-PKT-0050, VT-SEC-PKT-0050 | planned |
| EN-PKT-023 | PKT | MUST | - | The PD MUST stop transmission and reception (TX_EN = RX_EN = 0 and every queue ENABLE = 0) before an MTU... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0023, VT-DEV-PKT-0023, VT-SEC-PKT-0023 | planned |
| EN-PKT-051 | PKT | MUST | - | On L2_STATUS.CFG_CHANGED / L2_INT_MISC.CFG_CHANGED the PD MUST clear the cause only after re-reading the... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0051, VT-DEV-PKT-0051, VT-SEC-PKT-0051 | planned |
| EN-PKT-063 | PKT | MUST | - | A driver MUST work with CAP_LINK.N_LINKS from 1 to 4 and with link type 0 (Ethernet) and 1 (IEEE 802.11)... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0063, VT-DEV-PKT-0063, VT-SEC-PKT-0063 | planned |
| EN-PKT-064 | PKT | MUST | - | The DO MUST perform every PHY operation (reset, restart auto-negotiation, loopback, MDIO read or write)... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0064, VT-DEV-PKT-0064, VT-SEC-PKT-0064 | planned |
| EN-PKT-024 | PKT | MUST | - | Every host-path frame or descriptor that the device discards MUST be counted in exactly one counter of... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0024, VT-DEV-PKT-0024, VT-SEC-PKT-0024 | planned |
| EN-PKT-060 | PKT | MUST | - | The PD MUST obtain counters only through the DO (MGT 42 counter reads) and MUST NOT depend on counters for... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0060, VT-DEV-PKT-0060, VT-SEC-PKT-0060 | planned |
| EN-PKT-052 | PKT | MUST | - | The PD MUST recover a stopped queue as in Section 10.2, MUST NOT write a doorbell for it before step 5,... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0052, VT-DEV-PKT-0052, VT-SEC-PKT-0052 | planned |
| EN-PKT-025 | PKT | MUST | - | The DO MUST deliver QUIESCE to the PD and wait for its acknowledgement (bounded by 100 ms) before a... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0025, VT-DEV-PKT-0025, VT-SEC-PKT-0025 | planned |
| EN-PKT-026 | PKT | MUST | - | After any R2 or R3 the PD MUST assume that every queue setup, offload enable, moderation setting,... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0026, VT-DEV-PKT-0026, VT-SEC-PKT-0026 | planned |
| EN-PKT-055 | PKT | MUST | - | After RESUME the PD MUST redo Section 4.1 from step 4 (capabilities can have changed) and MUST re-read... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0055, VT-DEV-PKT-0055, VT-SEC-PKT-0055 | planned |
| EN-PKT-057 | PKT | MUST | - | The PD MUST acknowledge QUIESCE only after the OS transmit queues are stopped and polling is disabled, and... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0057, VT-DEV-PKT-0057, VT-SEC-PKT-0057 | planned |
| EN-PKT-058 | PKT | MUST | - | On FATAL or host bus loss the PD MUST report carrier off, stop all register and doorbell access, and free... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0058, VT-DEV-PKT-0058, VT-SEC-PKT-0058 | planned |
| EN-PKT-027 | PKT | MUST | - | Firmware update is owned by the DO (MGT 42 Section 10); images are signed, not encrypted (SEC 31 Section... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0027, VT-DEV-PKT-0027, VT-SEC-PKT-0027 | planned |
| EN-PKT-028 | PKT | MUST | - | The DO MUST allocate all vectors (CAP1.MAX_VECTORS), keep vector 0 for its own use, and grant the PD a... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0028, VT-DEV-PKT-0028, VT-SEC-PKT-0028 | planned |
| EN-PKT-029 | PKT | MUST | - | In MSI and INTx modes and when the L2 queues share the DO's vector, the DO's interrupt handler MUST call... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0029, VT-DEV-PKT-0029, VT-SEC-PKT-0029 | planned |
| EN-PKT-059 | PKT | MUST | - | The PD MUST size the number of queues by the number of vectors it was granted (at most one queue per... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0059, VT-DEV-PKT-0059, VT-SEC-PKT-0059 | planned |
| EN-PKT-030 | PKT | MUST | - | On SPI/QSPI the DO MUST arbitrate the bus between the socket path and the PD so that neither waits more... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0030, VT-DEV-PKT-0030, VT-SEC-PKT-0030 | planned |
| EN-PKT-031 | PKT | SHOULD | - | On SPI/QSPI the PD SHOULD use polling with interrupt mitigation (ITR USECS >= 100) and SHOULD disable TSO,... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0031, VT-DEV-PKT-0031, VT-SEC-PKT-0031 | planned |
| EN-PKT-053 | PKT | MUST | - | On SPI/QSPI the TX and RX buffer descriptors the PD writes MUST carry a buffer handle (a slot index) or an... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0053, VT-DEV-PKT-0053, VT-SEC-PKT-0053 | planned |
| EN-PKT-054 | PKT | MUST | FEAT_PKT_SPI | A PD for SPI/QSPI MUST work with one TX queue and one RX queue in location DEV, MUST NOT use location HOST... | T, I | HDRV, DEV, SEC | VT-HDRV-PKT-0054, VT-DEV-PKT-0054, VT-SEC-PKT-0054 | planned |

### A.17 DS (60-datasheet.md)

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-DS-001 | system | MUST | - | Every quantitative value, feature statement and limit in this data sheet MUST cite its source by module... | I | STA | VI-DS-0001 | planned |
| EN-DS-002 | system | MUST | - | Pinout, electrical, timing, power and package values MUST come from Hardware Engineer-owned files (10, 11,... | I | STA | VI-DS-0002 | planned |
| EN-DS-003 | system | MUST | - | Capacity MUST be expressed with the names N_SOCKETS, N_TLS_SESSIONS, N_INT_CONN and PKT_MEM_SIZE; numeric... | I | STA | VI-DS-0003 | planned |
| EN-DS-004 | system | MUST | - | Optional features MUST be identified by the FEAT_ tags of the canonical list in ARCH Section 2; the data... | I | STA | VI-DS-0004 | planned |
| EN-DS-005 | system | SHOULD | - | Values derived from another module (for example memory sizing from ARCH 7.6) SHOULD be regenerated, and... | I | STA | VI-DS-0005 | planned |
| EN-DS-006 | system | MUST | - | Values that are Architect defaults, adopted targets or Hardware Engineer estimates MUST be marked [D], [T]... | I | STA | VI-DS-0006 | planned |
| EN-DS-007 | system | MUST | - | The data sheet MUST NOT override a module specification; when the data sheet and a module specification... | I | STA | VI-DS-0007 | planned |
| EN-DS-008 | system | MUST | - | A function that v1 does not have (TLS 1.2, 0-RTT early data, an integrated Ethernet PHY, IEEE 1588 / PTP,... | I | STA | VI-DS-0008 | planned |
| EN-DS-009 | system | MUST | - | Each hardware input whose owner file predates the ARCH version cited in the source-version row MUST be... | I | STA | VI-DS-0009 | planned |

### A.18 VER (selected EN-VER rows: test-mode, capacity, packet path, LAI, attach, TLS/SEC v0.3.3)

The full EN-VER-001..140 set is defined in this file. The rows below are the nested test-mode
boundary (Section 9.3 / 9.4, plus EN-VER-029), the capacity and transport obligations
(EN-VER-074..080, 098, 099), the L2 packet-path obligations (EN-VER-081..092, Section 5.11),
the LAI suite (EN-VER-093..097, 119, Section 5.12), the external-PHY attach and timestamp-hook
obligations (EN-VER-116..118, Section 5.13), and the TLS/SEC v0.3.3, CRA and FIPS-ready
obligations (EN-VER-100..115, 120..128), plus EN-VER-129..140 (PQ_SIG and per-stage boot coverage, package axis, tag gating and readback, tracer, ownership wipe, FIPS boundary, IFC common types, want_ts, steer DROP).

| req_id | block | kw | gate | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|---|
| EN-VER-029 | system | MUST | - | RFC 8448 replay only while ARCH test mode is active; otherwise ST_PERM and no DRBG side effect | T | SEC, CONF | VT-SEC-VER-0029 | planned |
| EN-VER-040 | system | MUST | - | Class-TM ops rejected with ST_PERM whenever ARCH test mode is not active, in every lifecycle state | T | SEC, PSI | VT-SEC-VER-0040 | planned |
| EN-VER-041 | system | MUST | - | ARCH test mode entry succeeds only in lifecycle TEST via the SEC procedure; unauthorized entry fails | T | SEC, PSI | VT-SEC-VER-0041 | planned |
| EN-VER-042 | system | MUST | - | CONF/IOP/PERF release evidence must not require test mode or lifecycle TEST except RFC 8448 / needs-test-mode | I, T | STA, SEC | VI-VER-0042, VT-SEC-VER-0042 | planned |
| EN-VER-068 | system | MUST | - | Every tm_* and EPHEMERAL key_import returns ST_PERM with no side effect in every state when test mode is off | T | SEC, PSI | VT-SEC-VER-0068 | planned |
| EN-VER-069 | system | MUST | - | Authenticated test-mode entry succeeds in TEST and fails in every other lifecycle, including after leaving TEST | T | SEC, PSI | VT-SEC-VER-0069 | planned |
| EN-VER-070 | system | MUST | - | Leaving TEST forces test mode off across forward transition, POR, warm reset, power loss, and mid-op abort | T | SEC, FI, PSI | VT-SEC-VER-0070 | planned |
| EN-VER-071 | system | MUST | - | After leaving TEST, test mode cannot be re-entered, including after reset or power loss in the later state | T | SEC, PSI | VT-SEC-VER-0071 | planned |
| EN-VER-072 | system | MUST | - | Class-MGT diagnostics succeed in every operational lifecycle and expose no secrets | T | DEV, HDRV, SEC, PSI | VT-SEC-VER-0072 | planned |
| EN-VER-073 | system | MUST | - | CG-TM-01 100% legal edges and 100% defined-illegal pairs required for release closure | T | SEC, PSI | VT-SEC-VER-0073 | planned |
| EN-VER-074 | system | MUST | - | Default-dependent tests and targets use N_SOCKETS=8, N_TLS_SESSIONS=4, PKT_MEM_SIZE=2 MiB, derived TMR_CAP=102 (ARCH v0.12.2) | I, T | STA, DEV, PERF | VI-VER-0074, VT-DEV-VER-0074 | planned |
| EN-VER-075 | system | MUST | - | Capacity-dependent tests run at min/default/max builds and at occupancy N-1/N/N+1; N_INT_CONN and TMR_CAP are derived | T | DEV, FI, PERF | VT-DEV-VER-0075, VT-FI-VER-0075, VT-PERF-VER-0075 | planned |
| EN-VER-076 | system | MUST | - | N_TLS_SESSIONS sweep includes a 0-session build and a T=N_SOCKETS build; default occupancy 3/4/5 | T | DEV, PERF | VT-DEV-VER-0076 | planned |
| EN-VER-077 | system | MUST | - | HDRV, socket-API, DEV, PERF and FI suites run on both PCIe and SPI/QSPI; TOPO-1/6/7 have both variants | T | DEV, HDRV, PERF, FI | VT-DEV-VER-0077, VT-HDRV-VER-0077, VT-PERF-VER-0077, VT-FI-VER-0077 | planned |
| EN-VER-078 | system | MUST | - | SPI/QSPI PERF is scored at 50 MHz against the SPI and QSPI columns, not the PCIe line-rate columns | T | PERF | VT-PERF-VER-0078 | planned |
| EN-VER-079 | system | MUST | - | Smoke includes E2E-01 or HDRV API smoke on both PCIe-sim and SPI-sim (and both TOPO-1 variants on silicon) | T | DEV, HDRV | VT-DEV-VER-0079, VT-HDRV-VER-0079 | planned |
| EN-VER-080 | system | MUST | - | CG-CAP-01 crosses host transport with each defined Section 10.6 sweep point and the parametric EN-ARCH-004 mixes | T | DEV, PERF | VT-DEV-VER-0080, VT-PERF-VER-0080 | planned |
| EN-VER-081 | system | MUST | - | Packet-path RX/TX rings: head/tail, wrap, full/empty, illegal doorbells, interrupt moderation, both transports | T | BLK, DEV, HDRV, FI | VT-BLK-PKT-0081, VT-HDRV-PKT-0081 | planned (EN-PKT-010..018, EN-HIF-300..304) |
| EN-VER-082 | system | MUST | - | Packet-path checksum and VLAN insert/strip offload checked against a scoreboard (EN-PKT-021) | T | HDRV, DEV | VT-HDRV-PKT-0082 | planned |
| EN-VER-083 | system | MUST | - | TSO/LRO/RSS feature-gated; TSO behavior EN-PKT-022; RSS/LRO behavior still OI-VER-31 | T | HDRV, DEV | VT-HDRV-PKT-0083 | planned (n/a-tag when off; RSS/LRO behavior blocked-spec, OI-VER-31) |
| EN-VER-084 | system | MUST | - | DEMU exposes the packet-path ring/register/IRQ contract; same suite on P-EMU, P-FPGA, P-SIL | T | HDRV | VT-HDRV-PKT-0084 | planned |
| EN-VER-085 | system | MUST | - | Netdev driver conformance suite (any PKT-44 driver) vs DEMU and silicon on both PCIe and SPI/QSPI | T | HDRV | VT-HDRV-PKT-0085 | planned |
| EN-VER-086 | system | MUST | - | Steering per L3 §17.8 (EN-L3-632): unmatched unicast DROP in every mode (EN-L3-660, EN-SEC-240) | T | DEV, HDRV, CONF | VT-DEV-PKT-0086, VT-DEV-L3-0660 | planned (OI-L3-27 / TF-L3-08 resolved) |
| EN-VER-087 | system | MUST | - | ARP/ND split: one responder per address; no double replies; no cross-path cache poisoning; device-target to device only (EN-L3-638/639/646) | T | CONF, HDRV | VT-CONF-PKT-0087, VT-CONF-L3-0638, VT-CONF-L3-0639 | planned |
| EN-VER-088 | system | MUST | - | Fairness under concurrent load: >=40% share, <=10 ms starvation, 50% of solo (adopted; EN-MAC-304, EN-L3-640) | T | PERF | VT-PERF-PKT-0088, VT-PERF-L3-0640 | planned (v1 target, revisable) |
| EN-VER-089 | system | MUST | - | L2 host cannot observe socket-path or TLS traffic (SV-24; EN-PKT-014, EN-SEC-211) | T | SEC, HDRV | VT-SEC-PKT-0089 | planned |
| EN-VER-090 | system | MUST | - | L2 host cannot inject frames with the stack MAC/IP or an in-use TCP 4-tuple (SV-25; EN-PKT-005, EN-ARCH-035) | T | SEC, HDRV, CONF | VT-SEC-PKT-0090 | planned |
| EN-VER-091 | system | MUST | - | L2 flood cannot exhaust reserved socket-path buffers enough to starve established sockets (SV-26; EN-PKT-016) | T | FI, PERF, SEC | VT-FI-PKT-0091 | planned |
| EN-VER-092 | system | MUST | - | EN-VER-086..091 mapped as SV-24..27 and run on TOPO-9 and TOPO-10, both transports; CG-PKT-01 closure | T | SEC, IOP, HDRV | VT-IOP-PKT-0092 | planned |
| EN-VER-093 | system | MUST | - | LAI BFM stands in for any link module at IF-29; monitor/checker binds to a real module | T | BLK, DEV | VT-BLK-LAI-0093 | planned (IF-29, EN-ARCH-027) |
| EN-VER-094 | system | MUST | - | Every link module MUST pass CS-LAI (up/down/flap, caps, MTU, delivery, backpressure, errors, stats, power, reset, filters, timestamps) | T | DEV, CONF | VT-DEV-LAI-0094 | planned (IF-29 IDL landed; OI-VER-32 closed) |
| EN-VER-095 | system | MUST | - | Generic CS-LAI tests are separate from Ethernet-specific CS-ETH tests | T | CONF | VT-CONF-LAI-0095 | planned |
| EN-VER-096 | system | MUST | - | Wi-Fi extensions (FEAT_WIFI) are a hook, not v1 tests | I | STA | VT-STA-LAI-0096 | planned |
| EN-VER-097 | system | MUST | - | Stack consumption of the link is keyed to IF-29, not directly to PHY/MAC or retired IF-03 | T | DEV, CONF | VT-DEV-LAI-0097 | planned (EN-ARCH-027) |
| EN-VER-098 | system | MUST | - | N_LINKS sweep: default 1, range 1-4; required 2-link build and occupancy 1, 2, 4, 5-refused | T | DEV | VT-DEV-LAI-0098 | planned (EN-ARCH-028) |
| EN-VER-099 | system | MUST | - | Packet-path suites on SPI/QSPI are gated by FEAT_PKT_SPI | T | HDRV, DEV, PERF, FI | VT-HDRV-PKT-0099 | planned |
| EN-VER-100 | system | MUST | - | EN-TLS-216: never negotiate below 1.3; 1.2/1.1/1.0-only and malformed supported_versions get protocol_version; FEAT_TLS12 retired | T | CONF | VT-CONF-TLS-0216, VT-CONF-VER-0100 | planned |
| EN-VER-101 | system | MUST | - | EN-TLS-217: client aborts with illegal_parameter on RFC 8446 4.1.3 downgrade sentinels | T | CONF | VT-CONF-TLS-0217, VT-CONF-VER-0101 | planned |
| EN-VER-102 | system | MUST | - | X25519MLKEM768 coverage, negotiation, HRR, key-share sizes, malformed ML-KEM, interop at minimum supporting versions | T | CONF, IOP | VT-CONF-TLS-0210, VT-IOP-TLS-0210 | planned |
| EN-VER-103 | system | MUST | - | ML-KEM-768 FIPS 203 / ACVP known-answer vectors at BLK | T | BLK | VT-BLK-SEC-0120, VT-BLK-VER-0103 | planned |
| EN-VER-104 | system | MUST | - | Firmware is signed not encrypted; ENCRYPTED flag rejected; no image-confidentiality tests | T | DEV, SEC, PSI | VT-SEC-VER-0104, VT-DEV-SEC-0122 | planned |
| EN-VER-105 | system | MUST | - | Ownership-transfer tests: unlock, claim, wipe, replay, KEEP_DATA (SV-29) | T | SEC, PSI | VT-SEC-VER-0105 | planned |
| EN-VER-106 | system | MUST | - | CRA Annex I evidence pack for each release candidate | I, T | STA, SEC | VI-VER-0106, VT-SEC-VER-0106 | planned |
| EN-VER-107 | system | MUST | - | FIPS 140-3-ready plan: CAVP/ACVP, self-tests, CSP zeroization, approved-mode indicator; not certified | T | BLK, DEV, SEC, PSI | VT-BLK-VER-0107, VT-SEC-VER-0107 | planned (algorithm list OI-VER-33) |
| EN-VER-108 | system | SHOULD | - | Prefer open tooling; flag any proprietary dependency with an open alternative | I | STA | VI-VER-0108 | planned |
| EN-VER-109 | system | MUST | - | Authenticated TM entry (bad/replay rejected), zeroization on entry/exit, audit logs, diagnostics expose no secrets; CG-TM-01 | T | SEC, PSI | VT-SEC-VER-0109 | planned |
| EN-VER-110 | system | MUST | - | Lab plan uses EN-SEC-123/124: OTP emulation, sacrificial parts >=2 per state (>=3 SECURED), TVLA thresholds | T | SEC, PSI | VT-PSI-VER-0110 | planned |
| EN-VER-111 | system | MUST | - | SV map covers stable threat IDs T1..T41 (SV-40 = T40, SV-41 = T41) | I, T | STA, SEC | VI-VER-0111 | planned |
| EN-VER-112 | system | MUST | - | Key-store exhaustion uses EN-SEC-032: 12 x N_TLS_SESSIONS ephemeral slots and H large ML-KEM slots | T | DEV, HDRV, PERF | VT-DEV-SEC-0032, VT-DEV-VER-0112 | planned |
| EN-VER-113 | system | MUST | - | 0-RTT not in v1: reserved options return ST_UNSUPP; early_data never accepted (EN-TLS-070, EN-TLS-175); deleted 071..074 and 133 mappings obsolete | T | CONF, SEC | VT-CONF-TLS-0070, VT-CONF-TLS-0175, VT-CONF-VER-0113 | planned |
| EN-VER-114 | system | MUST | - | CAP_FEAT bit 3 reads 0; FEAT_TLS12 DELETED; bit 24 FEAT_PTP and bit 28 FEAT_EARLY_DATA reserved 0; bit 25 FEAT_SHARED_MAC (EN-VER-120); full readback EN-VER-137 | T | HDRV, DEV | VT-HDRV-VER-0114, VT-DEV-VER-0114 | planned |
| EN-VER-115 | system | MUST | - | Every block local drop code maps uniquely and stably into IFC DropCode (EN-IFC-036), including NET 0x1001-0x1019, XPT 0x1101-0x1114, and TLS 0x1201-0x1203 (0x1203 always 0 in v1) | T, FI | FI, CONF | VT-FI-VER-0115, VT-CONF-VER-0115 | planned |
| EN-VER-116 | system | MUST | - | IF-01 xMII BFM: RGMII v2.0 and SGMII at 10/100/1000, timing/skew, SGMII IBS, speed changes (EN-ARCH-044) | T | BLK, DEV | VT-BLK-PHY-0116 | planned |
| EN-VER-117 | system | MUST | - | IF-02 MDIO BFM: Clause 22/45, 1.2 V case (EN-IFC-038), no-PHY/unresponsive timeout (EN-ARCH-044) | T | BLK, DEV | VT-BLK-PHY-0117 | planned |
| EN-VER-118 | system | MUST | - | Timestamp hooks present and monotonic on loopback (IF-01/25/29/30); no DUT PTP; FEAT_PTP reserved (EN-ARCH-045) | T | DEV, BLK | VT-DEV-PHY-0118 | planned |
| EN-VER-119 | system | MUST | - | CS-LAI against a synthetic non-Ethernet link-module BFM (v1 Wi-Fi placeholder) on a second link_id | T | DEV, CONF | VT-DEV-LAI-0119 | planned |
| EN-VER-120 | system | MUST | - | FEAT_SHARED_MAC (EN-L3-644): enable refused when tag off; when on, unmatched unicast DROP (EN-L3-660, EN-SEC-240), device-target ARP/ND to device only (EN-L3-646), anti-spoof, sticky lock; SV-41 | T | CONF, SEC, HDRV | VT-HDRV-PKT-0120, VT-CONF-PKT-0120 | planned |
| EN-VER-121 | system | MUST | - | Approved mode refuses standalone X25519 and ChaCha20-Poly1305 (ST_UNSUPP, no CSP leak); allows X25519MLKEM768; indicator accurate | T | CONF, SEC, HDRV | VT-CONF-SEC-0121 | planned |
| EN-VER-122 | system | MUST | - | Plaintext PSK only via en_psk_put in TEST or PROVISIONING, approved off, CRED_ADMIN, then wrapped; all other combos and plaintext private keys refused (EN-SEC-044) | T | HDRV, SEC, DEV | VT-HDRV-SEC-0122 | planned |
| EN-VER-123 | system | MUST | - | TLS_SESSIONS snapshot (MGT id 8) is 64-byte LE, EN-TLS-225 layout, no secrets | T | DEV, HDRV, SEC | VT-DEV-MGT-0123 | planned |
| EN-VER-124 | system | MUST | - | fw.confirm_timeout defaults to 600 s and is the TRIAL rollback deadline, not an auto-commit (EN-MGT-033) | T | DEV, FI, PSI | VT-DEV-MGT-0124 | planned |
| EN-VER-125 | system | MUST | - | Firmware and ownership tokens require both P-384 and ML-DSA-65 signatures; either alone fails (EN-SEC-061/080/231) | T | DEV, PSI | VT-DEV-SEC-0125 | planned |
| EN-VER-126 | system | MUST | FEAT_TFO | TFO uncoupled from 0-RTT: TLS-owned connections MUST NOT use TFO (EN-TCP-411) | T | HDRV, CONF | VT-HDRV-TCP-0126 | planned |
| EN-VER-127 | system | MUST | - | IPV6_V6ONLY defaults to 1; may be set to 0 only before bind; setopt after bind fails ST_INVAL (EN-TCP-591) | T | CONF, HDRV | VT-CONF-TCP-0127, VT-CONF-TCP-0591 | planned |
| EN-VER-128 | system | MUST | - | XPT_CONNS and NET_NEIGH/NET_DHCP/NET_DNS match TCP §18.4 / L3 §17.13 (rec_ver/rec_size); no secrets; encoding pending OI-L3-28/OI-TCP-24 | T | DEV, HDRV, SEC | VT-DEV-MGT-0128, VT-DEV-L3-0651, VT-DEV-TCP-0592 | planned |
| EN-VER-129 | system | MUST | - | FEAT_PQ_SIG always on per EN-ARCH-024 (CAP_FEAT bit 22, CAP_CRY.MLDSA read 1); bad ML-DSA-65 component with valid P-384 fails at every verify point (Table 129, SV-42); ACVP sigVer at BLK | T | DEV, SEC, BLK, FI | VT-DEV-VER-0129, VT-SEC-VER-0129, VT-BLK-VER-0129, VT-FI-VER-0129 | planned (EN-ARCH-024 MUST; OI-VER-34 closed) |
| EN-VER-130 | system | MUST | - | Package axis PKG-FULL / PKG-SPI in the build manifest; PKG-SPI is a pseudo-tag; evidence per package; CG-CAP-01 package coverpoint | T | DEV, HDRV | VT-DEV-VER-0130 | planned (EN-ARCH-048 MAY; OI-VER-35 closed) |
| EN-VER-131 | system | MUST | - | PKG-SPI: strap fallback, SPI/QSPI-only operation, capability readback, absent functions ST_UNSUPP, PCIe-only cases n/a-tag, FEAT_PKT_SPI packet path, 1.5 MiB cost-down check | T | HDRV, DEV | VT-HDRV-VER-0131, VT-DEV-VER-0131 | planned (EN-ARCH-048: FEAT_PCIE=0, FEAT_L2PT follows FEAT_PKT_SPI) |
| EN-VER-132 | system | MUST | - | Tests for [FEAT_X]-tagged requirements are gated by the tag (n/a-tag when off); tag read from DUT; tag-off companion tests | T | DEV, HDRV | VT-DEV-VER-0132 | planned |
| EN-VER-133 | system | MUST | - | Tracer parses the [FEAT_X] slot, adds the Gate column and gated-row counts, flags unknown/deleted tags and untagged FEAT mentions | I | STA | VI-VER-0133 | planned |
| EN-VER-134 | system | MUST | - | Per-stage hybrid-signature coverage CG-BOOT-01: stages S0..S6 x cases C1..C6 (bad P-384, bad ML-DSA, stripped classical-only or PQ-only, downgraded, LMS) plus positive controls (EN-ARCH-024) | T | DEV, PSI | VT-DEV-VER-0134, VT-PSI-VER-0134 | planned |
| EN-VER-135 | system | MUST | - | Wipe on ownership transfer (EN-ARCH-046): EN-SEC-163 list zeroized, KEK_EPOCH advanced, nothing readable after, failed claims wipe nothing, power loss at every claim step keeps two invariants | T | SEC, DEV, FI, PSI | VT-SEC-VER-0135, VT-FI-VER-0135 | planned (power-loss end state blocked-spec, OI-VER-36) |
| EN-VER-136 | system | MUST | - | Whole-chip FIPS boundary (EN-ARCH-047): SEC 17.1 matches EN-SEC-199; Section 15.6 plan runs on the whole chip incl. boot ROM and TLS; provisional Level 2, no certification gate | I, T | STA, SEC, DEV | VI-VER-0136, VT-SEC-VER-0136 | planned |
| EN-VER-137 | system | MUST | - | CAP_FEAT readback bits 0..31: built tags 1, reserved (ZCOPY 8, WIFI 19, PTP 24, EARLY_DATA 28), TLS12 3 and unassigned bits 0, PQ_SIG 1; EXTMEM 26 and RSA_SIGN 27 default 0 | T | HDRV, DEV | VT-HDRV-VER-0137 | planned (bits 26-27 positive readback blocked-spec, TF-REG-07) |
| EN-VER-138 | system | MUST | - | BFM, monitor and scoreboard coverage of BufRef, LaiTx/LaiRx, LaiTxDone/TxDone, LinkEvt, LinkCfg, FilterEntry, SteerEntry, SteerPolicy, SteerAction on IF-25/29/30/31 (Table 138) | T | BLK, DEV | VT-BLK-LAI-0138 | planned (open type behavior TF-IFC-06/07, OI-VER-37) |
| EN-VER-139 | system | MUST | - | want_ts check: non-zero 64-bit timestamp equal to IF-17 time_ns at xMII, 0 when want_ts=0, no 32-bit truncation (above 2^32), monotonic per link; want_ts assumed to need want_done | T | DEV, BLK | VT-DEV-LAI-0139 | planned (TF-IFC-07) |
| EN-VER-140 | system | MUST | - | Steer DROP: no delivery, counted under PKT_RX_STEER_DROP (0x0602), no cell allocated, priority, SHARED miss_act DROP only (ST_INVAL otherwise), writer tag, atomic commit | T | DEV, HDRV | VT-DEV-PKT-0140 | planned |

