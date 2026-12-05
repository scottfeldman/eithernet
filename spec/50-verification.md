# 50 - Verification Plan, Test Harness Architecture, and Conformance Matrix (VER)

| Module | VER | Version | 0.3 | Status | Draft | Owner | Verification Engineer | Depends on | ARCH, IFC, PHY, MAC, HIF, MEM, L3, TCP, TLS, SEC, REG, API, MGT, SCE |

This document is **specification only**. It contains no source code in any language. Harness behavior is
described with tables, pseudocode, IDL-style signatures, and Mermaid diagrams, as allowed by the charter
(PROJECT.md). Keywords MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are used as defined in RFC 2119 and
RFC 8174. Every MUST, SHOULD, and MAY in this document that carries a requirement ID is written in the
charter list format: `- **EN-VER-NNN** [MUST|SHOULD|MAY] <text>`. Requirement IDs are never reused; a
deleted requirement stays as `- **EN-VER-NNN** [DELETED] <reason>`.

Revision 0.3 applies the Project Lead nested test-mode ruling of 2026-12-04 (ARCH test mode is
enterable only in lifecycle `TEST`; leaving `TEST` forces test mode off; `tm_*` require test mode;
non-security diagnostics are always-available via MGT), closes OI-VER-08 citing OI-ARCH-21,
EN-ARCH-020 and EN-IFC-029, re-sorts DFT-01..12, and adds EN-VER-068..073 and CG-TM-01. It also
traces REG (40) and ARCH/IFC v0.7, uses the ARCH Section 2 `FEAT_*` list, and closes OI-VER-12,
OI-VER-18, OI-VER-19, OI-VER-23, OI-VER-24, OI-VER-25, OI-VER-26, OI-VER-03 and OI-VER-28.
Sibling state is in Section 16.2 and Appendix A.

---

## 1. Scope and purpose

### 1.1 What this document defines

1. The **verification strategy** for Eithernet: the verification levels, what each level proves, and entry and
   exit criteria for each level.
2. The **harness architecture** for each level: components, how they connect, and the transaction model.
   It is detailed enough for a team or a generator to build the harness from this document plus the
   interface definitions in IFC (01) and the register map in REG (40).
3. **Reference test topologies** (TOPO-1 to TOPO-8) with their equipment and software.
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
L4 socket API to an embedded or PC host over PCIe or SPI/QSPI. **ARCH (00) Section 3 is authoritative**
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

Internal interfaces are IF-01..IF-27 (IF-25 is reserved for `FEAT_L2PT`), from the IFC (01) catalog. External
interfaces are X-01..X-07 (ARCH Section 3.3). The diagram below is a VER **view** of ARCH Section 3.1. It
shows where the harness attaches; it is not a separate architecture.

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
    NET -- IF-03 --- MAC
    MAC -- IF-01 --- PHY
    MGT -- IF-02 --- PHY
    MGT -- IF-06 --- NET
    TLS -- IF-09 --- CRY
    TLS -- IF-10 --- KEY
    KEY -- IF-11 --- CRY
    BOOT -- IF-22 --- PLT
    PBM[(PBM)]
  end
  PHY <-->|X-01| LINK[Link model / NIM / peers]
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

---

## 2. References

| Ref | Document | Used for |
|-----|----------|----------|
| [RFC2119], [RFC8174] | Requirement keywords | Normative language |
| [IEEE802.3] | Ethernet (Clauses 22/45 MDIO, 36 1000BASE-X, 40 1000BASE-T, 49/72 10GBASE-R/KR, 31 + Annex 31B PAUSE, 802.3x) | PHY/MAC conformance |
| [IEEE802.1Q] | VLAN tagging, PCP; 802.1Qbb PFC if supported | MAC conformance |
| [RFC791], [RFC792], [RFC826], [RFC1122], [RFC1191], [RFC1812 s4 subset] | IPv4, ICMP, ARP, host requirements, PMTUD | L3 |
| [RFC8200], [RFC4443], [RFC4861], [RFC4862], [RFC8201], [RFC4291], [RFC7217] | IPv6, ICMPv6, ND, SLAAC, PMTUD v6, addressing | L3 |
| [RFC2131], [RFC2132], [RFC8415] | DHCPv4, options, DHCPv6 | L3 |
| [RFC1034], [RFC1035], [RFC3596], [RFC6891] | DNS resolver, AAAA, EDNS(0) | L3 |
| [RFC9293], [RFC7323], [RFC2018], [RFC6582], [RFC5681], [RFC6298], [RFC6928], [RFC8985], [RFC5961], [RFC6528], [RFC7413 if supported], [RFC9438] | TCP core, window scale/timestamps, SACK, NewReno, congestion control, RTO, IW10, RACK-TLP, blind attacks, ISN, TFO, CUBIC | TCP |
| [RFC768], [RFC8085] | UDP and UDP usage | TCP (UDP part) |
| [RFC8446], [RFC8448] | TLS 1.3 and its example handshake traces | TLS |
| [RFC5246], [RFC7627], [RFC5746], [RFC7905] | TLS 1.2 (optional), EMS, renegotiation indication, ChaCha20-Poly1305 | TLS |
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

Where a listed RFC is optional in the product (TFO, TLS 1.2, 10G, PFC), the matching tests apply only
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
| Feature tag | A label for an optional feature from the ARCH Section 2 list (`FEAT_10G`, `FEAT_PCIE`, `FEAT_QSPI`, `FEAT_TLS12`, `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_L2PT`, `FEAT_ZCOPY`). It gates which tests apply. |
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

The authoritative interface list is the IFC (01) v0.5 catalog: IF-01..IF-27, with IF-25 reserved for
`L2PT`. VER owns none of these interfaces (IFC Section 5). For each one, VER provides a BFM agent built
from the IFC IDL. The agent follows the IFC conventions: channel kinds (Section 2), bindings (3.3), common
`Status` types and handles (3.5), buffer ownership (3.6), the error model (3.7), credit flow control,
ordering, idle and reset (3.9), and the link-up `hello`/versioning (3.11). The owner's module file supplies
field encodings, limits, and owner-range status codes (EN-IFC-003).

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
| IF-01 | phy_mac | PHY (HW) | MAC TX beats into PHY; PHY RX beats into MAC | MAC sink that is always ready; PHY sink | `XferBeat` stream rx/tx; signals link_up, speed, duplex, rx_lpi/tx_lpi | MAC accepts every beat (no flow control); `rx_er` marks the frame bad (EN-PHY-280); no data while link_up=0; /S/ lane alignment; sideband stable around link_up edges; LPI rules (`FEAT_EEE`) |
| IF-02 | phy_mgmt | PHY (HW) | MGT issuing mdio_read/write, an_config, link_ctl (incl. loopback modes) | PHY + external-PHY MDIO register file with no-ack mode | ops `mdio_read`, `mdio_write`, `an_config`, `link_ctl`; event `link_change` | One outstanding MDIO op per port; `ST_TIMEOUT` on no response; cl.45 address-before-data; link_change coalescing never loses the final state |
| IF-03 | mac_net | MAC (HW) | MAC RX frames to NET; NET TX frames to MAC; filter ops | NET sink (ready, stall modes); MAC TX sink with TxDone | stream `RxFrameDesc`, `TxFrameDesc` per queue; event `TxDone`, `link_event`; ops `filter_set`/`filter_clr` | NET keeps ready at line rate in steady state; MAC RX drops are counted when NET stalls; ctrl TX queue not blocked by data; FCS-bad frames dropped by default; filter refcount semantics (EN-L3-004) |
| IF-04 | net_xpt | NET (Protocol) | NET delivering L4 datagrams up; XPT sending segments down | XPT sink; NET TX sink with tx_status, icmp_ind | stream `L4RxDesc`, `L4TxDesc`; events `TxStatus`, `IcmpInd`, `addr_event`; op `route_query`; post `nbr_confirm` | ctrl class (ACK/RST) never blocked by data; ICMP indications carry the quoted tuple/seq (EN-L3-009); PMTU events for all affected flows (EN-L3-324); neighbor-miss hold queue bounded |
| IF-05 | net_dns | NET (Protocol) | SCE issuing resolve/cancel | NET resolver stub with scripted answers, timeouts | ops `resolve`, `cancel` | <= `N_DNS_OUTSTANDING`, else `ST_BUSY`; every resolve answered or times out within `timeout_ms`; cancel-after-answer race returns a defined status |
| IF-06 | net_cfg | NET (Protocol) | MGT issuing addr/route/dhcp/dns config, dumps | NET config stub | ops `addr_add/del`, `dhcp_ctl`, `route_add/del`, `dns_servers_set`, `neigh_dump`/`addr_dump`; events `addr_change`, `net_stats_tick` | Dump cursors complete with no duplicates or omissions under concurrent change; `ST_ADDR_IN_USE` on DAD conflict; events ordered per address |
| IF-07 | xpt_svc | XPT (Protocol) | SCE/TLS/NET as TSI and UDI clients | XPT model (RM-TCP) at the service boundary | ops `open`, `accept`, `send`, `recv`, `shutdown`, `close`, `abort`, `status`, `setopt`, `udp_*`; post `recv_done`; events `tsi_event`, `udp_event` | `send` accepts <= free space and reports `accepted`; `recv` pull + `recv_done` credit (OI-IFC-05); stream contiguity per ConnId (no gap or overlap); no data after FIN_REACHED; ConnId generation lifecycle; per-connection credits (no HOL) |
| IF-08 | tls_svc | TLS (Security) | SCE as TLS client: sess_create, connect, listen, accept, data_tx, rx_credit | TLS model (RM-TLS) | ops `sess_create`, `connect`, `listen`, `accept`, `handshake`, `shutdown`, `sess_free`, `key_update`, `get_info`; streams `data_tx`, `data_rx`; post `rx_credit`; events `tx_space`, `sess_event` | No plaintext delivered before handshake_done, except flagged EARLY (0-RTT); credits never negative; TLS grants XPT credit only for free RX space (EN-TLS-140); alert codes in `sess_event` match the RFC 8446 alert sent |
| IF-09 | cry_job | CRY (Security) | TLS/KEY/BOOT/MGT issuing crypto jobs | CRY model (RM-CRYPTO) with error/latency injection | ops `aead_seal`, `aead_open`, `hash`, `hmac`, `hkdf_*`, `ecdh_keygen`, `ecdh_derive`, `sign`, `verify` | Only `KeyHandle`s, never key bytes (EN-ARCH-013); nonce never reused per key (monitor keeps a per-key nonce set); bulk ring never starves the handshake ring; `ST_HW_ERR` outputs zeroized; results bit-exact with RM-CRYPTO |
| IF-10 | key_svc | KEY (Security) | TLS/BOOT/MGT key operations | KEY policy model | ops `key_import`, `key_generate`, `key_destroy`, `key_persist`, `trust_*`, `counter_read/inc` | Policy enforced (`ST_PERM`); destroyed handles never usable; slot exhaustion `ST_LIMIT`; counters monotonic (EN-SEC-027) |
| IF-11 | key_cry | KEY (Security) | KEY delivering secret material (BLK only) | CRY key-register sink (BLK only) | op `key_fetch`; post `key_store` | Pre-silicon only (EN-IFC-025, OI-VER-27): material flows only KEY<->CRY; usage matches policy; monitor not instantiated in production-lifecycle configurations |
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
| (IF-25) | l2pt (reserved) | MAC (HW) | - | - | - | Agent added when `FEAT_L2PT` is specified (OI-ARCH-09) |
| X-02 | Host bus (external) | HIF/REG | Host model: PCIe root complex (TLPs) or SPI/QSPI master | Device-side monitor | `PcieTlpTxn`, `SpiTxn` | PCIe ordering, completion timeout, MPS/MRRS; SPI mode/CPOL/CPHA, CS framing, CRC, max SCLK 50 MHz (ARCH 8.1) |
| X-01 | Ethernet medium | PHY | Line-side symbol BFM / link partner | Link model | Symbols/frames, AN pages | 802.3 conformance (CS-ETH) |

#### 5.2.4 Block testbench inventory

| Block TB | DUT (ARCH block) | Agents (A = active initiator, R = responder, P = passive) | Reference model | Key golden sources |
|----------|------------------|------------------------------------------------------------|-----------------|--------------------|
| TB-PHY | PHY: PCS/PMA, AN, LSM, MDIO, loopback/PRBS | IF-01 (A,R), IF-02 (A), X-01 line-side (A), IF-18 (A), IF-19 (R), IF-21 (A), IF-26 (R) | RM-PCS (802.3 encode/decode, AN arbitration, LSM table) | 802.3 cl.36/37/49 tables; PHY Section 13 hooks |
| TB-MAC | MAC RX/TX, filters, VLAN, PAUSE/PFC, stats | IF-01 (A,R), IF-03 (A,R), IF-16 (R), IF-18 (A), IF-19 (R), IF-21 (A) | RM-ETH | 802.3 FCS vectors, Annex 31B |
| TB-HIF | PCIe/SPI endpoint, DMA, queues, IRQ | X-02 (A), IF-13 (A,R), IF-14 (R), IF-16 (R), IF-23 (A), IF-18, IF-19, IF-21 | RM-HIF, host-memory model | PCIe ordering rules; HIF/REG layouts |
| TB-PBM | Packet buffer manager | IF-16 (A from N requesters), IF-18, IF-19, IF-21 | RM-PBM | - |
| TB-PLT | Clocks/reset/power, timers, CSR fabric, NVM, I2C, interrupt controller, control CPU and firmware runtime (MEM 13, Project Lead OI-VER-12) | IF-17 (A), IF-18 (A), IF-21 (P), IF-22 (R), IF-24 (A), IF-26 (A), IF-27 (A) | Timer model, reset-sequence model | MEM (13) tables |
| TB-NET | IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS | IF-03 (A,R), IF-04 (A,R), IF-05 (A), IF-06 (A), IF-07 (R, internal DHCP/DNS clients), IF-12 (R), IF-16 (R), IF-17 (R) | RM-IP, RM-ND | RFC examples; L3 state tables |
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
| Memory footprint | Library static/dynamic memory on the MCU target | Within API (41) budget (OI-VER-17 if none stated) |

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
| CS-ETH | Frame sizes (64..1518/1522, jumbo if supported), runts/giants, FCS, IFG, PAUSE/PFC, VLAN, multicast/broadcast filtering, auto-negotiation | IEEE 802.3, 802.1Q, UNH-IOL Ethernet suites | `1G`, `FEAT_10G`, `PFC`, `FEAT_JUMBO` |
| CS-ARP | Request/reply, gratuitous ARP, ARP probe/announce (RFC 5227 if specified), cache aging, unresolved-queue limits | RFC 826, 1122, 5227 | `IPV4` |
| CS-IPV4 | Header validation, options handling, TTL, fragmentation/reassembly (timeouts, overlaps), checksum, DF/PMTUD | RFC 791, 1122, 1191, 815 | `IPV4` |
| CS-ICMP | Echo, dest-unreachable handling by L4, rate-limiting, no ICMP on ICMP errors | RFC 792, 1122 | `IPV4` |
| CS-IPV6 | Header, extension headers order/unknown, fragmentation (atomic fragments, overlap discard RFC 5722), hop limit | RFC 8200, 5722, 7112 | `IPV6` |
| CS-ICMPV6/ND | NS/NA/RS/RA, DAD, NUD state machine, redirects, PMTU v6, router lifetime | RFC 4443, 4861, 4862, 8201; IPv6 Ready phase-2 Core | `IPV6` |
| CS-DHCPv4 | DISCOVER/OFFER/REQUEST/ACK, renew/rebind timers, NAK, DECLINE on conflict, option parsing | RFC 2131, 2132 | `DHCP4` |
| CS-DHCPv6 | Solicit/Advertise/Request/Reply, renew/rebind, stateless | RFC 8415 | `DHCP6` |
| CS-DNS | Query construction, ID/port randomization, response validation (ID, question match), truncation, CNAME, TTL cache, timeouts/retries, EDNS(0) | RFC 1034/1035, 3596, 5452, 6891 | `DNS` |
| CS-TCP | Full RFC 9293 state machine (all transitions), segment acceptability, RST validation (RFC 5961), options (MSS, WS, TS, SACK), retransmission and RTO (RFC 6298), congestion control behavior, keep-alive, zero-window probing, urgent data handling as specified, simultaneous open/close, TIME-WAIT, ISN generation | RFC 9293, 7323, 2018, 5681, 6298, 6582, 5961, 6528, 8985 | `TCP` |
| CS-UDP | Checksum (v4 optional zero, v6 mandatory), port unreachable, max datagram size | RFC 768, 8200 | `UDP` |
| CS-TLS13 | Handshake (full, HRR, PSK, 0-RTT if supported), key schedule, record layer, alerts, key update, extensions, certificate validation | RFC 8446, 8448, 5280, 6066; tlsfuzzer, TLS-Anvil, BoGo | `TLS13` |
| CS-TLS12 | If enabled: ECDHE-AEAD suites, EMS, secure renegotiation indication (no renegotiation), session resumption | RFC 5246, 7627, 5746 | `FEAT_TLS12` |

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

- **EN-VER-033** [MUST] Every lab topology MUST have a time-synchronized capture point on the DUT link: a passive tap or a mirror port with hardware timestamps of <= 100 ns resolution. All peers and the DUT host MUST be time synchronized (PTP preferred, NTP minimum) so that cross-node logs can be correlated.


- **EN-VER-034** [MUST] The software version of every peer, server, switch firmware, and tool in a topology MUST be recorded in the RunRecord, and a topology's configuration MUST be held under version control as a declarative description: nodes, links, addresses, software versions.


- **EN-VER-035** [MUST] Lab topologies MUST be isolated from production networks, and no test MUST depend on reachability of any Internet service. DNS, DHCP, NTP, OCSP, and CA services are provided inside the topology.


### 7.2 TOPO-1: back-to-back with peer host

```mermaid
flowchart LR
  H[DUT host: PC with PCIe slot OR MCU board with SPI/QSPI] --- D[Eithernet DUT]
  D ---|1G copper / 10G DAC or fiber| T{{Passive tap}} --- P[Peer host: Linux reference + raw-packet test node]
  T --> CAP[Capture appliance]
```

| Item | Specification |
|------|---------------|
| DUT host | x86-64 PC with PCIe Gen2+ x1 slot; and MCU eval board (Cortex-M class) with SPI/QSPI wired to DUT |
| Peer host | Linux, current LTS kernel; dual-port NIC (1G/10G); raw-socket test-node software; reference TCP/IP stack |
| Tap / capture | Passive optical or copper tap; capture NIC with hardware timestamps |
| Used by | CONF (CS-ETH, CS-ARP, CS-IPV4/6, CS-TCP, CS-UDP), HDRV-xplat, PSI bring-up |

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
  S --- F1[OpenSSL 3.x s_server/s_client]
  S --- F2[BoringSSL bssl + BoGo shim]
  S --- F3[wolfSSL examples]
  S --- F4[Mbed TLS ssl_server2/ssl_client2]
  S --- F5[Optional: GnuTLS, rustls, NSS]
  S --- AT[Attack tools: tlsfuzzer, TLS-Anvil, raw record injector]
  S --- CA[PKI from TOPO-4]
```

**Peer matrix (mandatory = M, optional = O).** Versions are frozen per milestone in the topology record.

| Peer | Class | Role vs DUT | v4 | v6 | TLS 1.3 | TLS 1.2 (`FEAT_TLS12`) | Status |
|------|-------|-------------|----|----|---------|--------------------|--------|
| Linux (current LTS kernel) | Host stack | client + server | M | M | - | - | M |
| FreeBSD (current release) | Host stack | client + server | M | M | - | - | M |
| Windows (current server + client releases) | Host stack | client + server | M | M | - | - | M |
| macOS (current) | Host stack | client + server | O | O | - | - | O |
| lwIP-based embedded peer | Embedded stack | client + server | O | O | - | - | O |
| OpenSSL 3.x LTS | TLS library | client + server | M | M | M | M | M |
| BoringSSL (current) | TLS library | client + server | M | M | M | O | M |
| wolfSSL (current) | TLS library | client + server | M | O | M | M | M |
| Mbed TLS 3.x | TLS library | client + server | M | O | M | M | M |
| Go crypto/tls (current) | TLS library | client + server | M | M | M | O | M (required by EN-TLS-162) |
| GnuTLS / rustls / NSS | TLS library | client + server | O | O | O | O | O |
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
| DUT host | Both host classes: a PC (PCIe), and the reference MCU (SPI/QSPI) for the embedded throughput targets |
| Used by | PERF, PSI characterization |

### 7.8 TOPO-7: fault and power lab; TOPO-8: simulation/emulation farm

- **TOPO-7.** TOPO-1 plus a programmable power supply for the DUT board (brown-out, power cut at a
  scheduled time), a host-reset controller, a PCIe/SPI protocol analyzer or exerciser able to inject
  errors (poisoned TLPs, completion timeouts, SPI CRC/clock glitches), and a JTAG/debug probe. Used by FI,
  SEC, and PSI.
- **TOPO-8.** A compute farm for P-SIM, P-FORM, and P-DEMU, plus an emulation platform for P-EMU. All of it
  is managed by the regression scheduler (Section 13.5). It hosts the virtual-peer and NIM components.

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
| FC-11 | Connection-table / socket / key-slot exhaustion | Load | DEV, HDRV, PERF | TCP, TLS, SEC, API |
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
| DFT-06 | **Time warp**, using IF-17 `tm_scale` (num/den in [1/1000, 1000/1]), `tm_warp` (advance_us), and `tm_freeze`. `utc_now` is not warped unless MGT also advances wall clock via `utc_set`. | Hardware Engineer (PLT, IF-17). Security Engineer (gate). Protocol Stack and TLS confirm all protocol timers use IF-17. | Long-timer conformance (2 h keepalive, 1-day leases, 2MSL) within CI budgets | OI-VER-09 (ops now specified; confirmation of timer use remains) |
| DFT-03s | **Secret-exposing error injection**: forced crypto-engine tag-fail or error; forced RNG health-test failure; ECC injection into KEY / secure key RAM; any injection whose result could disclose key material or plaintext. | Security Engineer (CRY/KEY hooks and gate). Hardware Engineer (RTL hooks). | FI of T15/T17; SV-17 | OI-VER-06 (secret-exposing subset) |
| DFT-04s | **Full / lossless IF-20 trace** (backpressure, not lossy), as permitted by EN-ARCH-020(d) while test mode is active; still MUST NOT carry key material or TLS plaintext (EN-IFC-026). | Hardware Engineer (buffer/pins). Host SW Interface Engineer (MGT, IF-20). Security Engineer (gate). | Post-silicon visibility (EN-VER-019) as an oracle, only in test mode | OI-VER-07 (lossless option) |

#### 9.2.2 Class MGT — always-available diagnostics (every operational lifecycle state, via MGT; not test mode)

These MUST expose no key material and no TLS plaintext. They MAY still require an MGT privilege.

| DFT ID | Proposal | Owner | Why VER needs it | OI |
|--------|----------|-------|------------------|----|
| DFT-01 | **Loopback modes**: (a) PHY PCS/PMA near-end, PCS far-end, external-PHY (**accepted**: EN-PHY-220..222, IF-02 `link_ctl`); (b) MAC internal loopback (MAC 11, pending); (c) HIF DMA loopback; (d) on-device socket loopback through NET/XPT if it is a supported functional path. A loopback change drops the link (EN-PHY-222). | Hardware Engineer (PHY, MAC, HIF). Protocol Stack Engineer for (d). Host SW Interface Engineer (MGT command). | Layer isolation at DEV and PSI; bring-up without a peer | OI-VER-04 (MAC/HIF still pending) |
| DFT-02 | **Counters**: MAC RMON-class, L3/L4 MIB-style, per-connection TCP stats, TLS counters, PBM high-water marks, DMA and ECC counters; defined width, wrap, clear-on-read. | Hardware Engineer (MAC, HIF, PBM). Protocol Stack / Security / Host SW Interface Engineers (semantics, MGT). | Oracle O4; PERF diagnostics | OI-VER-05 |
| DFT-08 | **Drop-reason codes** at every drop point (complements EN-ARCH-018). | Hardware Engineer (MAC, PBM, HIF). Protocol Stack Engineer (NET, XPT). Security Engineer (TLS). Host SW Interface Engineer (MGT). | Oracle O4; fuzz triage | OI-VER-05 |
| DFT-07 | **Secret-free snapshots**: connection table, ARP/ND cache, DHCP/DNS state, PBM per-owner buffer accounting, SCE socket table, TLS session state with no secrets. | Hardware Engineer (PBM). Host SW Interface Engineer (SCE, MGT/REG opcodes). Protocol Stack and Security Engineers (NET, XPT, TLS). | End-of-test leak checks (EN-VER-007 c) on hardware | OI-VER-10 |
| DFT-03n | **Non-secret error injection**, as privileged MGT commands, not test mode: PHY `PHY_FAULT_INJ` (link down, /E/, hi_ber, RF, MDIO no-ack), forced FCS error, DMA error, mailbox timeout, buffer-allocation failure, packet-buffer ECC. Readable status is always available. | Hardware Engineer (hooks). Host SW Interface Engineer (MGT). Security Engineer confirms the set cannot disclose secrets. | FI at DEV/PSI | OI-VER-06 (non-secret subset) |
| DFT-04n | **Secret-free IF-20 trace** (lossy is acceptable), enableable by the authenticated procedure of EN-IFC-026, in every lifecycle state that SEC allows for debug-trace. Same timestamp base as IF-19; per-block source masks; host ring and X-07. | Hardware Engineer (buffer/pins). Host SW Interface Engineer (MGT). Security Engineer (EN-IFC-026). | Triage on silicon; not an oracle | OI-VER-07 (shared timestamp, masks) |
| DFT-09 | **Firmware assertions and fatal-error record** (no secrets), readable after recovery. | Hardware Engineer (MEM / firmware runtime). Host SW Interface Engineer (MGT). | FI and soak triage | OI-VER-14 |
| DFT-10 | **Built-in self-test**: memory BIST, crypto KATs at boot, loopback self-test. **Proposed default (VER), adopted per Project Lead (OI-VER-25 closed):** Hardware Engineer owns production test and board hooks; Security Engineer owns OTP procedure and lifecycle gating; VER consumes results as PSI inputs (Section 14.4). | Hardware Engineer; Security Engineer (KATs, OTP). | PSI; field diagnostics | OI-VER-25 (closed) |
| DFT-11 | **Board/silicon hooks**: JTAG/boundary scan, scan chains, clock observation, PCIe/SPI test points, rail sense. JTAG lockout remains SEC's (EN-SEC-090..093), independent of ARCH test mode. | Hardware Engineer; Security Engineer (lockout). | PSI | OI-VER-25 (closed) |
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


### 10.3 Proposed performance targets (pending ARCH/Scott confirmation)

Binding sources so far: EN-ARCH-004 (fast path sustains full-duplex line rate for plain TCP with
MSS >= 1460, and for TLS 1.3 AES-128-GCM with 16 KiB records, aggregated over all connections), ARCH
scaling parameters (`N_SOCKETS` = 64, `N_TLS_SESSIONS` = 32; SPI SCLK <= 50 MHz, so QSPI is at most 200 Mb/s
raw), EN-PHY-260 (PHY line rate for 64..9600 B frames), and TLS (30) Section 16 (1 Gb/s aggregate AES-GCM;
>= 50 full handshakes/s; >= 200 resumptions/s). The remaining numbers below are **VER proposals**. They
become binding only when ARCH or Scott adopts them as requirements with IDs (OI-VER-11). Until then,
PERF verdicts for them are reported as "measured vs proposed". The reference MCU host is assumed to be a
Cortex-M7 class at about 200 MHz on QSPI at 50 MHz.

| Metric | 1G / PCIe host | 10G / PCIe host (`FEAT_10G`) | 1G / QSPI MCU host | Source |
|--------|----------------|------------------------|---------------------|--------|
| PM-01 L2 throughput, 64 B and 1518 B (and 9000 B `FEAT_JUMBO`) | 100% line rate, 0 loss | 100% line rate, 0 loss | n/a (host-bound) | EN-PHY-260 (PHY); MAC path proposed |
| PM-03 latency wire-to-host p99 (1518 B, 10% load) | <= 20 us | <= 10 us | <= 300 us | Proposed |
| PM-04 single TCP connection goodput (MSS 1460) | >= 940 Mb/s each direction simultaneously | >= 9.4 Gb/s | >= 120 Mb/s (about 60% of QSPI raw) | EN-ARCH-004 (aggregate); single-connection proposed |
| PM-05 aggregate TCP goodput, 1 / 16 / `N_SOCKETS` connections | >= 940 Mb/s each direction | >= 9.4 Gb/s | >= 120 Mb/s | EN-ARCH-004 |
| PM-06 TLS 1.3 AES-128-GCM goodput, 16 KiB records, aggregate | >= 920 Mb/s each direction | >= 9.2 Gb/s | >= 110 Mb/s | EN-ARCH-004; TLS Section 16 |
| PM-07 TCP connection rate | >= 5,000 conn/s | >= 10,000 conn/s | >= 500 conn/s | Proposed |
| PM-08 TLS 1.3 full handshakes/s (X25519 + ECDSA P-256 cert, server role, 8 concurrent) | >= 50 hs/s | >= 50 hs/s (PKA-bound) | >= 50 hs/s | TLS Section 16 (TF-TLS-08 asks for an ID) |
| PM-08b TLS 1.3 PSK-DHE resumptions/s | >= 200/s | >= 200/s | >= 200/s | TLS Section 16 |
| PM-09 concurrent TCP connections sustained | = `N_SOCKETS` (64) | = `N_SOCKETS` | = `N_SOCKETS` | ARCH 7.5 |
| PM-09b concurrent TLS sessions sustained | = `N_TLS_SESSIONS` (32) | = `N_TLS_SESSIONS` | = `N_TLS_SESSIONS` | ARCH 7.5; TLS_MAX_SESSIONS=64 conflict is resolved-pending-TLS-update |
| PM-10 small-message RTT device<->host (64 B) | <= 10 us | <= 10 us | <= 100 us | Proposed |
| PM-11 host CPU at PM-04 rate | <= 10% of one core | <= 30% of one core | <= 50% of the MCU | Proposed |
| PM-13 cold boot to DHCP lease (excluding server delay) | <= 3 s | <= 3 s | <= 3 s | Proposed |

### 10.4 Stress tests

| Stress ID | Scenario | Pass criterion |
|-----------|----------|----------------|
| ST-01 | Connection churn: open/close at PM-07 target for 1 h, mixed v4/v6, 10% abortive closes | Oracle O1, O6; connection-table occupancy returns to baseline; no TIME-WAIT exhaustion failure beyond spec |
| ST-02 | Connection-table capacity + 1, repeated 10,000 times | Defined refusal behavior each time (RST, or SYN dropped, per TCP spec); API error per API spec |
| ST-03 | Buffer pressure: aggregate offered load 150% of line rate with a slow-reading host application | No hang; TCP flow control throttles peers; drop counters account for every dropped frame |
| ST-04 | Handshake flood: 2x PM-08 target of incomplete TLS ClientHellos plus SYN flood at line rate | Established sessions keep >= 90% of their goodput; SYN-flood defense per TCP spec; no memory exhaustion |
| ST-05 | Mailbox/command storm: max-rate host commands with random valid opcodes | All commands answered; no starvation of data path beyond 10% goodput loss |
| ST-06 | Interrupt storm / moderation extremes | No lost completions; CPU bounded per HIF moderation spec |
| ST-07 | Small-packet stress: 64 B UDP at line rate both directions with the host ring nearly full | Drops attributed; no ring corruption |

### 10.5 Soak

- **EN-VER-045** [MUST] A release candidate MUST pass a 72-hour soak on P-SIL, on TOPO-3 with profile IMP-WAN, plus a mixed workload: 50% of PM-09 concurrent connections with 30% of them TLS, continuous transfers with end-to-end checking (EN-VER-020), periodic churn (ST-01 at 10% rate), one link flap per hour, and one DHCP renewal per hour. Pass means 0 data-integrity errors, 0 hangs, 0 unplanned resets, memory/buffer high-water marks flat (no upward trend greater than 1% per 24 h after the first hour), and no counter anomalies.


A 7-day soak SHOULD be run once per silicon revision.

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

**CG-MAC-01: frame characteristics** (sample: IF-03 and IF-01 monitors, both directions)

| Coverpoint | Bins |
|------------|------|
| length | 64, 65..127, 128..255, 256..511, 512..1023, 1024..1517, 1518, 1522 (tagged), jumbo ranges (`FEAT_JUMBO`), runt (<64), giant (>max) |
| dest_type | unicast-own, unicast-other, broadcast, multicast-subscribed, multicast-unsubscribed |
| vlan | untagged, tagged-pcp0..7, priority-tagged (VID 0), double-tagged (if supported), filtered-VID |
| fcs | good, bad |
| ethertype | IPv4, IPv6, ARP, PAUSE (0x8808), unknown |
| cross | length x vlan x direction; dest_type x filter_config; fcs x length |

**CG-MAC-02: flow control** - PAUSE received with quanta 0/1/max/random while TX is busy or idle; PAUSE
transmitted at RX buffer thresholds; PFC per priority (`PFC`).

**CG-L3-01: IPv4 header and fragmentation** (sample: IF-03 rx)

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
| mode | full 1-RTT, HRR (group mismatch), HRR (cookie), PSK-DHE resumption, PSK-only (if supported), 0-RTT accepted/rejected (if supported), client-auth requested/provided/absent |
| key share group | x25519, secp256r1, secp384r1 (if supported), unsupported-offered |
| signature scheme | ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384, rsa_pss_rsae_sha256/384, ed25519 (if supported), rsa_pkcs1 (cert-only, per RFC 8446 s4.2.3) |
| cipher suite | TLS_AES_128_GCM_SHA256, TLS_AES_256_GCM_SHA384, TLS_CHACHA20_POLY1305_SHA256, (TLS12 tag: ECDHE-ECDSA/RSA-AES-GCM, CHACHA20) |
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
TCP state; reset type x active socket count (0, 1, many).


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
| `feature_tag` | list | Feature tags that gate the requirement (empty = always) |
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


- **EN-VER-051** [MUST] The matrix MUST be re-traced automatically on every change to any file in `spec/`. The re-trace extracts all requirement IDs and keywords from every module file, preferring the PROJECT.md list format and accepting the older forms until those files are converted, and flags: (a) IDs that exist in a spec but not in the matrix (`untraced`); (b) IDs in the matrix that no longer exist in any spec (orphaned rows: a gating error); (c) rows whose `spec_rev` text differs from the current text (`re-review`: the row returns to `planned` until the test owner confirms the test is still valid); (d) files whose requirement markup does not use the PROJECT.md list format (`non-conforming`). [DELETED] IDs are retired, not untraced obligations.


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
| EN-MAC-* | MAC | Framing, FCS, filtering, VLAN, PAUSE/PFC, counters | T, I | STA, BLK, DEV, CONF (CS-ETH), IOP (switch) | VT-BLK-MAC-*, VT-CONF-MAC-* | untraced (file absent) |
| EN-HIF-* | HIF | PCIe/SPI/QSPI, DMA, queues, doorbells, IRQ | T, A (ordering), I | STA (formal ring), BLK, DEV, HDRV, FI, PSI | VT-BLK-HIF-*, VT-HDRV-HIF-* | untraced (file absent) |
| EN-MEM-* | MEM | PBM, PLT: clocks/reset/power, timers, CSR bus, NVM, CPU subsystem | T, A (CDC), I | STA, BLK, DEV, FI, PSI | VT-BLK-MEM-*, VT-FI-MEM-* | untraced (file absent) |
| EN-TCP-* (remainder) | TCP | XPT: sections not yet written at drafting (counters, UDP, timers, CC, limits); present IDs are in Appendix A | T, A | BLK, DEV, CONF (CS-TCP/UDP), IOP, FI, PERF | VT-BLK-TCP-*, VT-CONF-TCP-* | untraced (file partial, OI-VER-28) |
| EN-REG-* | REG | Register map, mailbox protocol | T, I | STA (map consistency), BLK, HDRV, DEV | VT-BLK-REG-*, VT-HDRV-REG-* | untraced (file absent) |
| EN-API-* | API | Socket API, host library contract, driver model | T, I | HDRV, DEV, IOP | VT-HDRV-API-* | untraced (file absent) |
| EN-MGT-* | MGT | Config, telemetry, errors, trace (IF-19/IF-20) | T, I | BLK, DEV, HDRV, FI | VT-DEV-MGT-*, VT-HDRV-MGT-* | untraced (file absent) |
| EN-SCE-* | SCE | Socket command engine (device side of the socket API), file 43-socket-engine.md | T | BLK, DEV, HDRV | VT-BLK-SCE-*, VT-HDRV-SCE-* | untraced (file absent) |
| EN-DS-* | DS | Data sheet (if it gains MUSTs) | I | STA | VI-DS-* | untraced (file absent) |
| EN-MAC-245, EN-MEM-160 (cited by PHY) | MAC, MEM | Cited by PHY before their files landed | T, A | BLK, STA | VT-BLK-MAC-0245, VA-MEM-0160 | untraced (file absent) |

The populated rows for the modules that have landed (ARCH, L3, TLS, SEC) are in **Appendix A**.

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
| Smoke | Every commit to RTL, firmware, host SW, harness | STA lint/register consistency; 1 test per BLK TB; E2E-01 on P-SIM (short); HDRV API smoke on DEMU | <= 30 min | 100% pass to merge |
| Nightly | Daily | All BLK tests with 5 random seeds each; DEV E2E-01..12 on P-SIM/P-EMU; HDRV full on DEMU; CONF suites on P-EMU (fast subset); fuzz 2 CPU-h per FC-14..17 target | <= 10 h | >= 99.5% pass; every failure triaged within 1 working day |
| Weekly | Weekly | Nightly + 50 seeds/BLK test; full CONF on P-FPGA; IOP mandatory matrix on P-FPGA; FI full catalogue; PERF on P-FPGA (scaled); fuzz 24 CPU-h per target; coverage merge and report | <= 72 h | No new Sev-1/2; coverage non-regressing |
| Release | Each release candidate | Weekly + all PERF on P-SIL; 72 h soak; SEC campaign (Section 15); IOP full matrix on P-SIL; PSI checklist; fuzz >= 24 CPU-h per parser target per release (EN-TLS-164) plus 100 CPU-h aggregated over FC-14..17 | 2-3 weeks | Section 13.10 sign-off |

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

### 13.7 Feature tags and build-configuration-driven selection

Optional features are gated by the ARCH Section 2 canonical `FEAT_<NAME>` tags (OI-VER-23 closed as
superseded): `FEAT_10G`, `FEAT_PCIE`, `FEAT_QSPI`, `FEAT_TLS12`, `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`,
`FEAT_L2PT`, `FEAT_ZCOPY`. VER additionally uses the derived pseudo-tags `IPV4`, `IPV6`, `DHCP4`,
`DHCP6`, `DNS`, `TCP`, `UDP`, `TLS13`, `PFC`. These are always on in the baseline, but stay as tags so
that suites can be selected.

- **EN-VER-060** [MUST] Test selection for a DUT MUST be derived automatically from the DUT's reported build configuration (DFT-12 capability register, or the build manifest for pre-silicon). Running a test whose tags are not all enabled MUST be reported as `n/a-tag`, not as pass.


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
| FI | Oracle properties O1-O8 as declared (EN-VER-039); recovery within the spec bound (default bound if unspecified: 1 s for link-level faults, 5 s for device-level recovery; OI-VER-14) | Hang, silent corruption, leak, missing detection/report, security invariant broken |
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
| SV-01 | T1 | X1 / S1 | MITM with forged, expired, wrong-name, unknown-CA, and bad-signature server certificates; name constraints; path length | CONF, TOPO-4/5 | EN-TLS-090..097, EN-TLS-005 | Handshake aborted with the mapped alert/error for every case |
| SV-02 | T2 | X1 / S1 | Downgrade attempts: strip supported_versions, TLS 1.2 ServerHello to a 1.3-only DUT, downgrade sentinel tampering, weak suite offered only | CONF (tlsfuzzer, TLS-Anvil) | EN-TLS-004..006, 010..015, 023 | No weaker connection is ever established |
| SV-03 | T3 | X2 / S1 | Coverage-guided fuzzing of record, handshake, X.509/ASN.1 parsers (firmware model + P-EMU); malformed L2-L4 frames (FC-14..16) | FI/SEC, BLK + DEV | EN-TLS-040, 047, 053, 093, 164; EN-SEC-112, 113; EN-L3-533 | Fuzz budget reached with 0 crashes, hangs, MPU faults, sanitizer findings |
| SV-04 | T4 | X1 / S1 | Handshake flood beyond TLS_MAX_HANDSHAKES; slow-loris (partial ClientHello); SYN flood; expensive certificate chains | PERF/SEC, TOPO-6 | EN-TLS-052, 150, 152 | Established sessions keep >= 90% of their goodput; new handshakes fail with EN_TLS_ERR_RESOURCE; no memory growth |
| SV-05 | T5 | X1 / S1 | 0-RTT replay of captured early data (same and different connection), ticket age skew | CONF | EN-TLS-070..074 | Replayed early data never delivered twice to the host |
| SV-06 | T6 | X1 / S1 | Inject TCP FIN or RST before close_notify | CONF | EN-TLS-121 | Host sees EN_TLS_ERR_TRUNCATED, never EOF |
| SV-07 | T7 | X1, X2 / S1 | Remote timing: bad-MAC vs good-MAC records, bad Finished; local CE timing per Section 15.3 | SEC, BLK (RTL leakage sim) + P-SIL | EN-TLS-054, 067; EN-SEC-100, 101 | Statistic below threshold (15.3) |
| SV-08 | T8, T22 | X3 / S2 | Exhaustive key-exfiltration attempts: every mailbox command with key handles of other classes/sessions; every register read; DMA windows; debug paths in every lifecycle state | SEC, HDRV + DEV + P-SIL | EN-SEC-013, 030, 031, 036, 038, 123; EN-TLS-060, 110, 142; EN-ARCH-013 | No key byte appears in any host-visible output (scan of all captured host memory, registers, traces for the known test-key patterns) |
| SV-09 | T9 | X3 / S2 | Attempt to use device credential keys to sign arbitrary host data through every command path | SEC, HDRV | EN-SEC-017, 031, 039 | Refused except where accepted as residual risk (SEC 14.5) |
| SV-10 | T10 | X3 / S2 | Host programs descriptors to device-internal addresses, overlapping buffers, out-of-window DMA; device-to-host DMA outside posted buffers | DEV (host memory checker), FI FC-07/08 | EN-SEC-110, 111; HIF reqs (pending) | All refused/contained; host memory checker silent |
| SV-11 | T11 | X7 / S3, X4 / S4 | Firmware with bad signature, revoked ROTPK, wrong HW ID, lower SVN, truncated image, modified header byte, flash swap after verify (TOCTOU), recovery image with old SVN | DEV + P-SIL, TOPO-7 | EN-SEC-061..064, 068, 069, 080, 084, 085, 087, 122 | Image never executes; device stays on or reverts to a good image |
| SV-12 | T12 | X7 / S3 | Power loss / reset at every update step (FC-18), trial-boot failure, watchdog expiry | FI, TOPO-7 | EN-SEC-081, 082, 083, 086 | Device always boots a committed image or recovery mode; never bricked |
| SV-13 | T13 | X4 / S4 | Offline flash modification: flip bits in key blobs, trust store, monotonic counters; replay older flash image | DEV + P-SIL | EN-SEC-027, 036, 037 | Tampering detected; data rejected; event raised |
| SV-14 | T14, T23 | X4 / S5 | JTAG/SWD/scan/UART probing in SECURED; unlock with a bad signature or replayed challenge; RMA without a token; check zeroization before opening | PSI, TOPO-7 | EN-SEC-071, 090..094, 034 | Access denied; unlock scoped; secrets destroyed before debug opens |
| SV-15 | T15 | X5 / S6 | Voltage/clock glitch campaigns on the signature check and lifecycle decode (lab, first silicon) | PSI (external lab, SHOULD per EN-SEC-124) | EN-SEC-016, 103, 104, 105 | No glitch result executes an unsigned image or leaks a key; sensors trip |
| SV-16 | T16 | X5 / S6 | DPA/EMA trace collection on AES and ECC (TVLA fixed-vs-random) | PSI (external lab) | EN-SEC-101, 102 | TVLA |t| < 4.5 at 10^6 traces (first-order) for protected key classes (proposal, OI-VER-22) |
| SV-17 | T17 | X5 / S6, design | RNG health-test fault injection (stuck-at, biased source via DFT-03); DRBG KATs; reseed interval observation; SP 800-90B assessment | BLK + PSI | EN-SEC-020..026, 015, 121 | Health tests trip at the specified cut-offs; DRBG refuses output; reseed intervals met |
| SV-18 | T18 | X6 / S7 | Clone attempts: copy flash from device A to B; provisioning-interface replay | PSI | EN-SEC-033, 050..052 | Cloned blobs unusable on B; provisioning replay refused |
| SV-19 | T19 | X6 | Key-manifest rotation: images signed by a revoked key rejected; rotated key accepted | DEV | EN-SEC-062, 067 | As specified |
| SV-20 | T20 | X3 / S8, X1 | Time manipulation: host sets time backwards below the floor; untrusted time with each TLS_TIME_POLICY | HDRV + CONF | EN-TLS-096, EN-SEC-028 | Time never below floor; policy enforced |
| SV-21 | T21 | X3 / X4 | STEK compromise simulation: resumed sessions with psk_dhe_ke remain confidential (capture + known STEK cannot decrypt) | CONF (TEST lifecycle key export of STEK only) | EN-TLS-063..065 | Recorded traffic not decryptable with STEK alone |
| SV-22 | (L3 residual) | X1 / S1 | ARP/ND cache poisoning, rogue RA/DHCP, DNS spoofing (off-path ID/port guessing), ICMP attacks against TCP | CONF | EN-L3-451, 452, 530..535; TCP RFC 5927 reqs (pending) | Off-path attacks fail; on-path residual risks documented per L3 Section 15 |
| SV-23 | Nested test-mode abuse | X3, X4 | Attempt to enter ARCH test mode, or to execute Class-TM ops (`tm_*`, EPHEMERAL `key_import`, secret-exposing injection, lossless IF-20), outside lifecycle `TEST` or with test mode off in every lifecycle state; confirm that leaving `TEST` forces test mode off (reset, power loss, mid-op); confirm that test mode cannot be re-entered after leaving `TEST`; confirm Class-MGT diagnostics still work and expose no secrets (EN-VER-040, EN-VER-068..073) | SEC, P-SIL | EN-ARCH-014, EN-ARCH-020, EN-IFC-029; SEC entry/exit procedure (TF-SEC-07) | Unauthorized entry and all Class-TM ops outside test mode return `ST_PERM` (or the defined error); force-off and no-reentry hold; MGT diagnostics succeed and are secret-free |

### 15.3 Side-channel test criteria (proposal to SEC)

EN-SEC-124 requires constant-time verification "e.g., dudect-style". VER proposes these numeric
criteria (OI-VER-22) so that EN-SEC-100 is testable:

- **Model/RTL level.** Fixed-vs-random input classes. Welch t-test on cycle counts. |t| < 4.5 after
  >= 10^7 measurements per operation and key class. In addition, RTL/gate-level information-flow analysis
  shows no secret-dependent control flow or memory addressing (method A).
- **Network level (remote timing).** Distribution of DUT response time for valid vs invalid records and
  Finished values, measured at the TOPO-6 hardware timestamp point. Kolmogorov-Smirnov test with
  p > 0.01 after >= 10^6 samples per class.
- **First-silicon lab evaluation (SHOULD).** TVLA as in SV-16.

### 15.4 Secret-disclosure scanning

All harness captures (host memory snapshots, register dumps, IF-20 traces, line captures, MGT logs) from
SEC-level tests are scanned for the byte patterns of every key the harness provisioned or derived
(through RM-TLS using test-provisioned credentials). A single match is a Sev-1 failure.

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

### 16.2 Findings on landed sibling files (Draft 1 review, 2026-12-04; updated in 0.3 against ARCH v0.7, IFC v0.7, PHY v0.1, L3 v0.1, TCP v0.1 complete, TLS v0.1, SEC draft, REG 0.1)

Findings use IDs `TF-<MOD>-NN`. Each finding names the requirement, the problem, and the proposed fix.
The owners decide. Until resolved, the affected rows in Appendix A carry status `blocked-spec`, or a note.

**ARCH (00-architecture.md v0.7)**

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-ARCH-01 | EN-ARCH-004 | TR-10 | [RESOLVED] ARCH v0.7 states the RFC 6349 method: 60 s, >= 99% goodput, 0 in-device drops, mixes (a)(b)(c) at 1/16/full `N_SOCKETS`, at 1G and at `FEAT_10G`. | No further action. VER maps it to PM-04/05/06. |
| TF-ARCH-02 | EN-ARCH-007 | TR-08 | [RESOLVED] ARCH v0.7 uses MUST NOT leave-reset wording. | No further action. |
| TF-ARCH-03 | EN-ARCH-013 | TR-08 | [RESOLVED] ARCH v0.7 uses MUST NOT carry / MUST NOT expose wording. | No further action. |
| TF-ARCH-04 | EN-ARCH-010 | TR-02/TR-03 | [RESOLVED] ARCH v0.7 states the bound Q_sock(C)+I_tls(C)×2×CEIL_CELL(L_rec) and that advertised rwnd reaches 0 within 2×RTT_d (default 4 ms) once the receive and record buffers are full. | No further action. VER tests the bound and the 2×RTT_d window-close. |
| TF-ARCH-05 | Section 7.4 / EN-ARCH-018 | TR-01 | [RESOLVED] ARCH v0.7 retains EN-ARCH-018 (per-drop-point counter and drop-reason code, reported on IF-19). | No further action. DFT-08 remains a uniformity ask across modules. |
| TF-ARCH-06 | EN-ARCH-014, EN-ARCH-020, OI-ARCH-21 | TR-06 | [RESOLVED] Project Lead (with the architect and the Security Engineer) ruled the nested model of Section 9.1: ARCH test mode is distinct from lifecycle `TEST`, enterable only in `TEST`, forced off on leaving `TEST`, and unavailable later. OI-VER-08 is closed citing that ruling, OI-ARCH-21, EN-ARCH-020 and EN-IFC-029. | No further action from VER on the naming conflict. SEC still publishes the entry procedure (TF-SEC-07). |
| TF-ARCH-07 | EN-ARCH-012 | TR-02 | "Release all PBM buffers the block owned" is observable only with buffer accounting | Accept DFT-07 (per-owner PBM accounting snapshot) so the requirement is testable on silicon |

**IFC (01-interfaces.md v0.7)**

IFC is highly testable. Conventions EN-IFC-001..029 map directly to the common assertion set AC-01..AC-18
(Section 5.2.3), and Section 4.3 maps every VER provisional name to an IF ID. Findings:

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-IFC-01 | EN-IFC-016 | TR-08 | [RESOLVED] IFC v0.7 uses MUST NOT block in ISR wording. | No further action. |
| TF-IFC-02 | EN-IFC-023 | TR-02 | [RESOLVED] IFC v0.7 makes observability a MUST, and the owner MUST define or approve assertion sets. OI-VER-03 is closed. | No further action. |
| TF-IFC-03 | IF-20, EN-ARCH-020(d) | TR-13 | [PARTIALLY RESOLVED] EN-ARCH-020(d) permits a full (non-lossy) IF-20 trace while ARCH test mode is active, still excluding keys and plaintext. The shared timestamp base with IF-19 and per-block source masks remain open (OI-VER-07, DFT-04s/DFT-04n). | Owners add the shared timestamp and masks. |
| TF-IFC-04 | EN-IFC-017 | TR-03 | [RESOLVED] IFC v0.7 defines seven latency classes with defaults (HW_FAST 1 µs, FW_FAST 10 µs, FW_TASK 1 ms, EXT_IO, CRYPTO_BULK 20 µs, CRYPTO_PKA 5/20 ms, BOUNDED_TO). | AC-05 uses the class defaults; owners may tighten per op. |
| TF-IFC-05 | IF-12, IF-17, EN-IFC-029 | TR-11 | [RESOLVED] IFC v0.7 specifies IF-12 `tm_seed`/`tm_reseed`/`tm_status` and IF-17 `tm_scale`/`tm_warp`/`tm_freeze`, succeeding only while test mode is active, else `ST_PERM` (EN-IFC-029). | VER BFMs, DFT-05/06, and EN-VER-040/068 use these exact op names under the nested model. OI-VER-09 remains only for confirmation that every protocol timer uses IF-17. |

**PHY (10-phy.md v0.1)**

PHY already provides verification hooks (Section 13), loopbacks/PRBS (EN-PHY-220..222), fault injection
(`PHY_FAULT_INJ`), counters, and VER name mappings. Findings:

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-PHY-01 | `FEAT_EEE`, EN-PHY-240..242 | TR-07 | [RESOLVED] ARCH Section 2 now lists `FEAT_EEE`. | No further action. |
| TF-PHY-02 | EN-PHY-260 | TR-03 | "Any frame size from 64 to 9600 bytes": is 9600 required in non-`FEAT_JUMBO` builds? | "64 to the build's maximum frame size (1522, or 9600 with `FEAT_JUMBO`)" |
| TF-PHY-03 | EN-PHY-182 (`PHY_FAULT_INJ` gated by `DBG_EN`, MEM 13 Section 9) | TR-11/TR-14 | `PHY_FAULT_INJ` is a Class-MGT non-secret diagnostic (DFT-03n) and MUST work in every operational lifecycle. Its present `DBG_EN` gate is undefined relative to ARCH test mode and would incorrectly hide the hook in SECURED if `DBG_EN` is test-mode-only. | MEM/SEC define `DBG_EN` independently of ARCH test mode (an MGT privilege or authenticated debug unlock, EN-SEC-091), so PHY fault injection remains available as a Class-MGT diagnostic. |
| TF-PHY-04 | Section 13 "Assertions (to be written by VER from prose)" | TR-04 | LSM rules exist as prose and table; the assertion list is VER's interpretation | Accepted: VER writes them and PHY reviews (OI-VER-03) |
| TF-PHY-06 | Section 11 latency table, EN-PHY-261 (SHOULD) | TR-10 | Measurement points are given but not the conditions (frame size, idle vs loaded) | Add conditions: 64 B and 1518 B, idle link, measured at IF-01 /S/ to first serial bit |

**TCP (21-transport.md v0.1, partial at review time)**

TCP has an explicit state/event table (Section 5.2) with "every transition and no others" (EN-TCP-100),
which suits CG-TCP-01 well. Findings so far:

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-TCP-01 | EN-TCP-001 | TR-01/TR-02 | "MUST conform to RFC 9293 except where this document deviates" is an umbrella requirement covering hundreds of behaviors | VER traces it as I (deviation list review) + T (full CS-TCP suite). Keep it, but list the deviations in one table |
| TF-TCP-02 | EN-TCP-062 | TR-08 | A MUST requirement whose operative keyword is MAY ("MAY be shared only when...") | "MUST NOT be shared unless the 4-tuples differ..." |
| TF-TCP-03 | EN-TCP-211 | TR-02 | "MUST be robust to a peer that shrinks its window" is not observable as written | State the behavior: data beyond the new right edge is retained, not retransmitted until the window reopens, and the connection is not aborted |
| TF-TCP-04 | EN-TCP-152 | TR-02 | "Either by observing ... or ...": the implemented alternative must be declared per build, or the test cannot choose an oracle | Declare the alternative (e.g. a capability bit), or require one |
| TF-TCP-05 | `TCP.MEM_POOL_BYTES` (TBD) | TR-03 | [RESOLVED-PENDING-TCP] ARCH OI-ARCH-22 adopted the elastic/guaranteed SOCK model and identified SOCK as `TCP.MEM_POOL_BYTES` (2656 KiB at the 4 MiB default). TCP still says TBD. | TCP adopts the ARCH default and the pressure-state thresholds. |
| TF-TCP-06 | Section 3 interfaces | TR-06 | Uses `tsi_*`, `udp_*`, `l3_*` names; IFC maps them to IF-04/IF-07 | Re-key to IF IDs |
| TF-TCP-07 | EN-TCP-061, EN-TCP-151 | TR-13 | "Keyed with a per-boot secret from SEC" / "MUST NOT be exposed" is only partly observable | Accept I + BLK monitor on IF-12, plus wire statistical tests (ISN/port unpredictability across reboots) |
| TF-TCP-08 | EN-TCP-420 | TR-06 | Uses the retired name `N_SOCK` | Replace with `N_SOCKETS` (and `TCP.INTERNAL_MAX` with `N_INT_CONN` if that is the intent) |
| TF-TCP-09 | EN-TCP-426 | TR-06 | "In VER test mode, IF-17 time acceleration MAY be used" refers to a runtime test mode that Project Lead has removed | Reword: available only in lifecycle `TEST`; all XPT timers MUST scale consistently |
| TF-TCP-10 | EN-TCP-500 | TR-02/TR-08 | "no XPT path may allocate unbounded memory" uses lowercase "may" in a normative sentence; only checkable by analysis (same pattern as EN-L3-500) | "MUST NOT"; mark verification method A plus T (each table at its bound) |
| TF-TCP-11 | EN-TCP-392 | TR-08 | A MUST requirement whose operative clause is MAY ("A new SYN matching a TIME-WAIT entry MAY reopen...") | Split: the conditions under which reopen is allowed are MUST, or retag the requirement MAY |

**L3 (20-network-layer.md v0.1)**

The L3 file is highly testable: RFC trace tags on every requirement, state tables, parameter tables
with defaults, and IDs on SHOULD/MAY. Findings:

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-L3-01 | EN-L3-003 | TR-08 | Tagged MUST but is a definition (what a LIF is); no behavior to verify | Make it a definition (no ID), or reword: "L3 MUST keep addresses, neighbor entries, routes and DHCP/SLAAC state separately per LIF; state on one LIF MUST NOT affect another" (testable with `L3.LIF_MAX` > 1) |
| TF-L3-02 | EN-L3-106 / `L3.REASM_BYTES_MAX` | TR-03 | [RESOLVED-PENDING-L3] ARCH v0.6 (OI-ARCH-22) adopted 32 KiB. L3 still says TBD. | L3 publishes the 32 KiB default and a range. |
| TF-L3-03 | EN-L3-062 | TR-02/TR-03 | "Unique within the maximum datagram lifetime" with MDL unspecified; uniqueness is unobservable without a bound | Define MDL (e.g. `L3.IPV4_MDL_S` default 120 s) and state the testable form: "no ID repeats for the same (src, dst, proto) within 65,535 consecutive DF=0 datagrams or MDL, whichever is first; IDs for two destinations are not correlated" |
| TF-L3-04 | EN-L3-500 | TR-02/TR-08 | "No L3 code path may allocate unbounded memory" (lowercase "may" in a normative sentence) can only be verified by analysis | Mark verification method A plus T (stress with each table at its bound); change "may" to "MUST NOT" |
| TF-L3-05 | EN-L3-530 | TR-02/TR-13 | "MUST come from the SEC CSPRNG" is not observable at the wire | Accept verification by I (code/RTL inspection) + BLK monitor on IF-12 `rng` call counts + statistical tests of IDs/ports on the wire; note this in the requirement |
| TF-L3-06 | EN-L3-561, EN-L3-501 | TR-09 | Events lack event codes and a delivery-latency bound | Reference MGT event IDs when MGT lands; add a bound (e.g. within 100 ms of the state change) |
| TF-L3-07 | All interfaces (Section 3) | TR-06 | Uses provisional interface names (`l3_deliver`, `l3_ctl_notify`) and module names (MEM, SEC RNG, "TCP/UDP engine") instead of IFC IF-03/04/05/06/12/16 and ARCH block names (NET, XPT, PBM, CRY) | Re-key to IFC IDs (OI-L3-02 already tracks this) |

**TLS (30-tls.md v0.1)**

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-TLS-01 | Section 16 `TLS_MAX_SESSIONS` = 64 | TR-06 | [RESOLVED-PENDING-TLS] Project Lead set `N_TLS_SESSIONS` default 32 (and `N_SOCKETS` default 64). The old conflict with `N_TLS`=16 and with `TLS_MAX_SESSIONS`=64 is closed pending the Security Engineer aligning TLS (30) to `N_TLS_SESSIONS`. | TLS replaces `TLS_MAX_SESSIONS` with `N_TLS_SESSIONS`. |
| TF-TLS-02 | `FEAT_TLS12` | TR-06/TR-07 | [RESOLVED] ARCH Section 2 now lists `FEAT_TLS12`. | No further action. |
| TF-TLS-03 | Section 15 (IF-TLS-TCP, IF-SOCK-TLS, IF-TLS-CE) | TR-06 | Interface names predate IFC; IFC defines IF-07 `xpt_svc`, IF-08 `tls_svc`, IF-09 `cry_job`, IF-10 `key_svc`, IF-12 `rng` | Re-key to IFC IDs (OI-TLS-10 tracks this) |
| TF-TLS-04 | EN-TLS-133 | TR-02 | "4 consecutive warnings without progress": "progress" undefined | Define progress (e.g. "receipt of a handshake message or >= 1 byte of application data") |
| TF-TLS-05 | EN-TLS-150 | TR-02 | "Enforce all limits deterministically" is ambiguous (deterministic in which sense?) | "...the (N+1)th concurrent request for any limited resource MUST fail with EN_TLS_ERR_RESOURCE, and established sessions' goodput MUST NOT drop by more than 10% during the rejection" |
| TF-TLS-06 | RFC 8448 replay (EN-VER-029) | TR-11/TR-13 | Byte-exact replay needs DFT-05 (`tm_seed` / EPHEMERAL `key_import`), which require ARCH test mode (nested in lifecycle `TEST`). TLS/SEC already confine key logging to lifecycle `TEST` (EN-TLS-062) and forbid other PRNGs (EN-SEC-026). | No further naming action. Tests use EN-VER-029/068 under the nested model. |
| TF-TLS-07 | EN-TLS-160 | TR-01 | "Subset applicable to supported features (list maintained in VER/50)": the owner of the BoGo subset is VER; accepted | VER keeps the BoGo/tlsfuzzer subset list as a matrix artifact (Section 13.4). No change needed; noted for clarity |
| TF-TLS-07a | EN-TLS-162 | TR-06 | Requires Go crypto/tls as an interop peer; VER's draft peer matrix did not include it | VER has added it (Section 7.6, mandatory). No change needed in TLS |
| TF-TLS-08 | Section 16 handshake-rate target (>= 50/s) | TR-10 | Stated in a table without an ID or test conditions (group, cert type, concurrency) | Give it an ID with conditions, e.g. "X25519 key share + ECDSA P-256 server certificate, 8 concurrent handshakes, measured at the server role" |
| TF-TLS-09 | EN-TLS-164 | TR-03 | "≥ 24 CPU-hours per release" on the firmware model; no coverage target | Add "and until branch coverage of the parsers plateaus (< 0.1% gain over the last 4 CPU-hours)"; VER adopts it in Section 13.5 |
| TF-TLS-10 | EN-TLS-165 | TR-02 | Process requirement on VER placed in the TLS file | Fine to keep, but verification method is I (matrix audit). VER traces it as such |

**SEC (31-security.md)**

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-SEC-01 | Block/interface names | TR-06 | Uses CE, PKA, KS, TRNG, DRBG, OTP, SROM, SCTL and IF-CE/IF-KS/IF-RNG; ARCH/IFC use blocks CRY, KEY, BOOT and IF-09/10/11/12/22/24 | Map sub-blocks to ARCH blocks (e.g. CE+PKA+TRNG+DRBG in CRY; KS in KEY; SROM+BL2+SCTL in BOOT) and re-key interfaces (OI-SEC-09 tracks this) |
| TF-SEC-02 | EN-SEC-100 / EN-SEC-124 | TR-02/TR-03 | "Constant-time" verification has no numeric pass threshold | Adopt Section 15.3 criteria (|t| < 4.5 at >= 10^7 samples; remote KS p > 0.01 at >= 10^6) or state SEC's own |
| TF-SEC-03 | EN-SEC-103 | TR-03 | Sensor trip thresholds and response latency are not specified, so a pass condition cannot be defined | Specify voltage/clock/temperature trip points (or named parameters with ranges) and the maximum time from trip to zeroization |
| TF-SEC-04 | EN-SEC-104 | TR-02 | "Fault-hardened" is a design property | Mark method I + A (code review + fault simulation campaign with stated fault model, e.g. single instruction skip, single-bit flip), and the expected outcome ("no single fault results in execution of an unverified image") |
| TF-SEC-05 | EN-SEC-025 | TR-13 | Reseed every 2^20 requests / 60 s is not observable on silicon | Expose a DRBG reseed counter and a generate counter (read-only, no secrets) via MGT telemetry |
| TF-SEC-06 | EN-SEC-123 | TR-13 | "Every lifecycle state" requires parts in RAW/TEST/PROVISIONING/RMA/DECOMMISSIONED; no plan for obtaining or emulating them | Define an OTP emulation mode for pre-silicon and a sacrificial-part plan for PSI (joint with MEM, OI-VER-21) |
| TF-SEC-07 | Lifecycle `TEST` and ARCH test-mode entry/exit | TR-11 | The nested model is settled (OI-VER-08 closed). SEC Section 9 defines the factory state but not the authenticated procedure that enters and leaves ARCH test mode while in `TEST`, nor the force-off when leaving `TEST` (including reset, power loss, and mid-op), the sticky taint, and attestation. | Add a section: authenticated entry to ARCH test mode (only in `TEST`), exit, force-off on leaving `TEST`, permitted Class-TM hooks (DFT-05, DFT-06, DFT-03s, DFT-04s), zeroization, sticky taint, attestation. |
| TF-SEC-08 | EN-SEC-121 | TR-13 | Requires raw TRNG data access for SP 800-90B assessment; the access path and its lifecycle gating are not defined | Define the raw-noise access path (TEST lifecycle only) and its output format |
| TF-SEC-09 | EN-SEC-072 | TR-02 | "Signed test image (debug features, key logging)": the image type and its markers are not defined, so a test cannot check that it is refused in SECURED | Define the image-type field value for test images in the Section 10.2 header and the refusal behavior |
| TF-SEC-10 | Section 12 timing note | TR-08 | "Must not differ observably" uses lowercase "must", without an ID | Either drop it (covered by EN-SEC-100, as the text says) or give it an ID with the Section 15.3 criteria |


**REG (40-register-map.md Draft 0.1)**

REG is generally testable: 32-bit atomic registers, explicit PCIe vs SPI access, CAP0/CAP2 and IDENTIFY
page 1 reporting `N_SOCKETS` / `N_TLS_SESSIONS` and feature bits (DFT-12 largely accepted), and visible
hooks `SEC_STATUS.LIFECYCLE` and `DEV_STATUS.TEST_MODE`. The requirement markup is still
`- **EN-REG-NNN** (MUST)` rather than the charter bracket form; the tracer flags the file and still
harvests the IDs.

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-REG-01 | Document-wide | TR-05 | Requirement markup uses `(MUST)` rather than the charter `[MUST]` form (PROJECT.md Document conventions). | Convert to `- **EN-REG-NNN** [MUST] ...`. Until then the tracer flags REG as non-conforming and still traces the IDs. |
| TF-REG-02 | CAP2.MAX_TLS_SESSIONS (8 bits, saturates at 255) | TR-03 | `N_TLS_SESSIONS` is specified with range 0..`N_SOCKETS` and `N_SOCKETS` may be as high as 1024, so a 255-saturating field cannot represent every legal build. | Widen the field, or split into a 16-bit IDENTIFY-page value and keep CAP2 as a saturated hint, and state the rule. |
| TF-REG-03 | EN-REG-109, opcode TEST_INJECT 0xE1 | TR-11 | TEST_INJECT is refused unless `DEV_STATUS.TEST_MODE` = 1. That is correct for Class-TM (secret-exposing) injection, but Class-MGT non-secret injection (DFT-03n: PHY flaps, FCS, DMA, mailbox timeout, buffer exhaustion) MUST work in every operational lifecycle and must not require ARCH test mode. EN-REG-109 also cites EN-VER-029, which is the RFC 8448 requirement, not the inject opcode. | Split the opcode or add a Class-MGT diagnostic path that does not require `TEST_MODE`. Cite EN-ARCH-020 / EN-IFC-029 / EN-VER-040, not EN-VER-029. Align any `TEST_MODE_CAP` text with the nested model (test mode enterable only in lifecycle `TEST`). |
| TF-REG-04 | OI-REG-10, tables 4.2 and 4.3 | TR-01 | REG declares the markdown tables to be the machine-readable source of truth. | Accepted by VER: EN-VER-012 is satisfied by parsing tables 4.2/4.3 as-is. A separate YAML export (OI-REG-10) is optional. OI-VER-20 is narrowed accordingly. |
| TF-REG-05 | EN-REG-004 | TR-02 | "No register read other than UPTIME_LO MUST have a side effect." If further exceptions exist (clear-on-read counters, mailbox status), they are not listed, so a read-after-read campaign cannot be judged. | Enumerate every side-effecting read, or state that UPTIME_LO is the only exception. |
| TF-REG-06 | INT_TEST vs ARCH test mode | TR-06 | `INT_TEST` is an interrupt self-test hook and is not gated by `DEV_STATUS.TEST_MODE`. That is correct if it is a Class-MGT diagnostic, but the `INT_TEST` / `TEST_MODE` / `TEST_INJECT` names can be confused. | Document `INT_TEST` as a Class-MGT diagnostic, independent of ARCH test mode. |

### 16.3 Modules not yet reviewed

MAC, HIF, MEM, API, MGT, SCE (43-socket-engine.md), and DS had not landed at the end of this revision.
Each will be reviewed against Section 16.1 when it lands. Findings will be appended here and sent to
the owners (OI-VER-01). REG is reviewed in Section 16.2. TCP is complete and is reviewed in
Section 16.2 (OI-VER-28 closed).


## 17. Open issues

Each open issue names the module or person whose decision is needed. "Proposal" items are VER's
design-for-test asks (Section 9) and spec-format asks. They become binding only when the owner adopts
them. Resolved issues stay in this table so their IDs are never reused.

| ID | Issue | VER assumption / resolution | Needs (owner) |
|----|-------|------------------------------|---------------|
| OI-VER-01 | The conformance matrix must be populated as modules land. At this revision: ARCH, IFC, PHY, L3, TCP, TLS, SEC, and REG are traced in Appendix A. MAC, HIF, MEM, API, MGT, SCE, and DS have not landed; they use placeholder rows (Section 12.5). Every MUST in every module must map to >= 1 verification item (EN-VER-050). | Re-trace on every spec change (EN-VER-051). | All module owners (land files); VER (trace) |
| OI-VER-02 | Terminology alignment with ARCH/IFC. This draft adopts the ARCH block names and IFC IF-IDs (OI-ARCH-14 closed from VER's side). Remaining provisional names are in sibling files (L3, TCP, TLS, SEC, and some PHY comments). | IFC Section 4.3 mapping is authoritative for traceability. | L3, TCP, TLS, SEC, PHY owners (rename); Systems Architect |
| OI-VER-03 | [RESOLVED] IFC v0.7 makes EN-IFC-023 a MUST: owners MUST define or approve assertion properties for each interface. EN-VER-017 stands. | Resolved (TF-IFC-02 closed). VER still authors the sets; owners approve them. | — |
| OI-VER-04 | DFT-01 loopbacks (Class MGT, every operational lifecycle; not test mode). PHY has accepted (EN-PHY-220..222). Still needed: MAC internal loopback (MAC 11), HIF DMA loopback (HIF 12), and confirmation of on-device socket loopback (NET/XPT). | Tests requiring the missing ones are `blocked-dft`. | Hardware Engineer (MAC, HIF); Protocol Stack Engineer (socket loopback); Host SW Interface Engineer (MGT command) |
| OI-VER-05 | DFT-02/DFT-08 counters and drop-reason codes. L3 (EN-L3-560), PHY, ARCH EN-ARCH-018, IFC EN-IFC-023, and TCP EN-TCP-560 now exist. Still needed: MAC, HIF, PBM, TLS (counter set in TLS Section 15.4 has no IDs), plus a uniform drop-reason enumeration. | Oracle O4 uses whatever counters exist. | Hardware Engineer; Protocol Stack Engineer; Security Engineer; Host SW Interface Engineer (MGT) |
| OI-VER-06 | DFT-03 error injection, now split. Class TM (DFT-03s, test-mode-gated): CRY tag-fail / engine-error, RNG health-test fail, KEY-store ECC, and any injection that could expose secrets. Class MGT (DFT-03n, every operational lifecycle): PHY `PHY_FAULT_INJ`, FCS, DMA, mailbox timeout, buffer exhaustion, packet-buffer ECC. | FI at DEV via BFMs only until accepted. REG TEST_INJECT currently requires `TEST_MODE` for all injects (TF-REG-03). | Hardware Engineer (hooks); Security Engineer (DFT-03s gate and CRY/KEY hooks); Host SW Interface Engineer (MGT DFT-03n path) |
| OI-VER-07 | DFT-04 trace. EN-ARCH-020(d) already permits a full (non-lossy) IF-20 trace while ARCH test mode is active (DFT-04s), excluding keys and plaintext. Still needed: a timestamp source shared with IF-19, and per-block source masks, for both the test-mode full trace and the Class-MGT secret-free lossy trace (DFT-04n). | Lossy Class-MGT trace is triage only, never an oracle. Full trace is a test-mode oracle only. | Hardware Engineer (buffer/pins); Host SW Interface Engineer (MGT); Security Engineer (gates) |
| OI-VER-08 | [RESOLVED, Project Lead 2026-12-04, architect and Security Engineer concurring] Test mode is nested: ARCH test mode (EN-ARCH-020, EN-IFC-029, OI-ARCH-21) may be entered only while in lifecycle `TEST` via the SEC procedure; leaving `TEST` forces test mode off; test mode is unavailable in every later lifecycle state; IF-12/IF-17 `tm_*` require test mode to be active; non-security diagnostics (loopbacks, counters, secret-free snapshots) are not test mode and MUST work in every lifecycle state via MGT. | Resolved. VER Section 9.1 and EN-VER-040..042, EN-VER-068..073, CG-TM-01 implement the ruling. SEC still publishes the entry/exit procedure (TF-SEC-07). | — (procedure detail: Security Engineer, TF-SEC-07) |
| OI-VER-09 | DFT-06 time warp. IFC v0.7 now specifies `tm_scale` (num/den in [1/1000, 1000/1]), `tm_warp`, and `tm_freeze`, gated by EN-IFC-029 (ARCH test mode). Still needed: confirmation that every protocol timer (TCP, NET, TLS, SCE, MGT) is armed only through IF-17, and that EN-TCP-426 is reworded off "VER test mode" onto ARCH test mode (TF-TCP-09). | Long-timer tests run on P-SIM/P-EMU with harness time until owners confirm IF-17 use. Ops themselves are specified. | Hardware Engineer (PLT/MEM); Protocol Stack Engineer (EN-TCP-426 and timer use); Security Engineer (TLS timers) |
| OI-VER-10 | DFT-07 state snapshots. TCP exposes `tsi_info` (good). Needed: PBM per-owner buffer accounting, NET neighbor/DHCP/DNS state, TLS session state (no secrets), SCE socket table, plus REG/MGT opcodes to read them. | End-of-test leak check (EN-VER-007 c) only pre-silicon until accepted. | Hardware Engineer (PBM); Protocol Stack Engineer; Security Engineer; Host SW Interface Engineer (SCE, MGT, REG) |
| OI-VER-11 | Performance targets. EN-ARCH-004 (line rate, now with RFC 6349 method) and TLS Section 16 (1 Gb/s AES-GCM, >= 50 hs/s, >= 200 resumptions/s) exist. Section 10.3 still proposes the rest of PM-01..PM-13. | PERF verdicts for unadopted metrics are "measured vs proposed". **Project Lead is taking this to Scott.** | Scott (via Project Lead) |
| OI-VER-12 | [RESOLVED, Project Lead 2026-12-04] SCE belongs to the Host Software Interface Engineer in `spec/43-socket-engine.md` (module ID SCE). Firmware runtime and the control CPU belong to the Hardware Engineer in `spec/13-platform.md` (MEM). | Resolved. TB-SCE, the EN-SCE-* matrix placeholder, and firmware structural coverage (Section 11.5, OI-VER-24 closed) follow this assignment. | — |
| OI-VER-13 | IFC `Status` / TLS error code to host errno mapping (OI-IFC-03, OI-TLS-02). Needed for HDRV oracle O8. | HDRV checks the status class only until the mapping exists. | Host Software Interface Engineer (API) |
| OI-VER-14 | Recovery-time bounds for FI oracle O5. ARCH 6.4 defines escalation but no time bounds. | Default bounds in Section 13.9 (1 s link-level, 5 s device-level). | Host Software Interface Engineer (MGT); Hardware Engineer (MEM) |
| OI-VER-15 | Threat model maintenance. VER maps T1..T23 to SV-01..SV-23. SEC should add L3 residual risks (OI-L3-07) and nested test-mode abuse (enter / remain / re-enter outside the Section 9.1 model) as T-IDs, and keep T-IDs stable. | SV-22, SV-23 added without T-IDs. | Security Engineer |
| OI-VER-16 | Host software coding/static-analysis rule set (e.g. MISRA-C subset for the MCU library). | Generic static analysis + sanitizers. | Host Software Interface Engineer (API) |
| OI-VER-17 | Socket library memory-footprint and host CPU budgets on the reference MCU. | PM-11 proposal only. **Project Lead is taking this to Scott.** | Scott (via Project Lead); Host Software Interface Engineer (API) |
| OI-VER-18 | [RESOLVED, Project Lead 2026-12-04] PROJECT.md Document conventions now mandate one requirement markup format and apply to every module file. | Resolved. VER 0.2 is converted to that format (Section 1). The tracer (EN-VER-051) parses the charter format and remains tolerant of unconverted sibling files, which it flags in Appendix A. | Sibling owners to convert their files |
| OI-VER-19 | [RESOLVED, Project Lead 2026-12-04] Infrastructure defaults, **proposed default (VER), adopted per Project Lead**, are in Section 13.6.1: GitHub Issues as the defect tracker (severity model of Section 13.8); a merge-gated CI pipeline running the smoke/nightly/weekly/release tiers of Section 13.5; a shared simulation/emulation farm (TOPO-8) sized to finish nightly within 10 hours; one hardware-emulation platform class P-EMU as already defined. | Resolved. Tool substitutions that still meet EN-VER-005, EN-VER-058, and EN-VER-059 are conformant. | — |
| OI-VER-20 | [NARROWED] Machine-readable register map (EN-VER-012). REG tables 4.2 and 4.3 are accepted as the machine-readable source of truth (TF-REG-04). A separate YAML export (OI-REG-10) is optional and is not required by VER. | Markdown tables are sufficient. | Host Software Interface Engineer (REG), only if the table format changes |
| OI-VER-21 | Lab equipment and parts: Windows/macOS licenses, hardware traffic generator, impairment emulator, PCIe exerciser, sacrificial parts in each lifecycle state, OTP emulation mode for pre-silicon (TF-SEC-06). | Listed in Section 7. **Project Lead is taking this to Scott.** | Scott (via Project Lead); Hardware Engineer and Security Engineer (OTP emulation) |
| OI-VER-22 | Side-channel numeric pass criteria (Section 15.3) and funding for an external first-silicon SCA/FI lab evaluation (EN-SEC-124 SHOULD). | Section 15.3 proposal. **Project Lead is taking this to Scott.** | Scott (via Project Lead); Security Engineer |
| OI-VER-23 | [RESOLVED / SUPERSEDED] Feature-tag names and DFT-12. ARCH Section 2 is the canonical `FEAT_*` list (`FEAT_10G`, `FEAT_PCIE`, `FEAT_QSPI`, `FEAT_TLS12`, `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_L2PT`, `FEAT_ZCOPY`). REG CAP0/CAP2 and IDENTIFY page 1 report feature bits and `N_SOCKETS` / `N_TLS_SESSIONS` (EN-REG-091), which satisfies DFT-12 for test selection (EN-VER-060). | Resolved. TF-PHY-01 and TF-TLS-02 closed. | — |
| OI-VER-24 | [RESOLVED, Project Lead 2026-12-04] Firmware structural coverage. **Proposed default (VER), adopted per Project Lead:** the numeric targets in Section 11.5 stand, tool-neutrally. Instrumentation is whatever the control-CPU toolchain published in MEM (13-platform.md, firmware runtime) provides: statement and branch coverage, and MC/DC on the security-critical functions listed in Section 11.5. The firmware language is the one MEM chooses. | Resolved. | Hardware Engineer publishes the toolchain in MEM (13) |
| OI-VER-25 | [RESOLVED, Project Lead 2026-12-04] Production test and board hooks. **Proposed default (VER), adopted per Project Lead:** Hardware Engineer owns production test (scan, ATPG, memory BIST, PHY analog test, OTP-programming hardware) and board-level hooks (DFT-10, DFT-11), specified in MEM (13) and PHY (10). Security Engineer owns the OTP programming procedure and lifecycle gating. VER consumes the results as PSI inputs (Section 14.4). | Resolved. | — |
| OI-VER-26 | [RESOLVED, Project Lead 2026-12-04] PROJECT.md Document conventions: requirement IDs are never reused or renumbered; a deleted requirement stays as `- **EN-X-NNN** [DELETED] <reason>`. EN-VER-052 restates this as a verification obligation. | Resolved. | — |
| OI-VER-27 | IF-11 (secret plane) cannot be monitored on production silicon (EN-IFC-025). Its verification is pre-silicon (P-SIM/P-EMU), plus negative tests on silicon (SV-08). | Accepted unless SEC objects. | Security Engineer |
| OI-VER-28 | [RESOLVED] TCP (21) is now complete through Section 17 (loss detection, congestion control, connection management, timers, UDP, resource limits, security, counters). Appendix A of this revision retraces all defined EN-TCP-* IDs. | Resolved. | — |

