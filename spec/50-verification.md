# 50 - Verification Plan, Test Harness Architecture, and Conformance Matrix (VER)

| Field | Value |
|-------|-------|
| Module ID | VER |
| File | spec/50-verification.md |
| Owner | Verification Engineer |
| Reports to | Project Lead |
| Status | Draft 1 (first complete draft) |
| Depends on | ARCH (00), IFC (01), PHY (10), MAC (11), HIF (12), MEM (13), L3 (20), TCP (21), TLS (30), SEC (31), REG (40), API (41), MGT (42) |
| Sibling state at drafting | Started with `spec/` empty. By the end of the draft these had landed and were traced: ARCH v0.2, IFC v0.5, PHY v0.1, L3 v0.1, TCP v0.1 (partial, still being written), TLS v0.1, SEC (draft). MAC, HIF, MEM, REG, API, and MGT had not landed; they use placeholder rows (Section 12.5, OI-VER-01). |

This document is **specification only**. It contains no source code in any language. Harness behavior is
described with tables, pseudocode, IDL-style signatures, and Mermaid diagrams, as allowed by the charter
(PROJECT.md). Keywords MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are used as defined in RFC 2119 and
RFC 8174. Every MUST in this document has an ID of the form `EN-VER-NNN`.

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
| SCE | API (41), provisional (OI-ARCH-01) | TB-SCE |
| REG | REG (40) | TB-REG |
| MGT | MGT (42) | TB-MGT |

Internal interfaces are IF-01..IF-27 (IF-25 is reserved for `L2PT`), from the IFC (01) catalog. External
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
  TM{{Test-mode controls: IF-12 rng deterministic seed, IF-17 tmr acceleration}} -.-> DUT
```

`EN-VER-067` VER MUST NOT own, drive, or require any device interface in a production build. The harness
observes every IFC interface through passive monitors (EN-IFC-023), the IF-20 `trace` stream (owned by MGT),
and external interfaces X-01..X-07. It controls the device only through (a) the external interfaces, as a
host or a network peer would, and (b) the test-mode controls that their owners define: IF-12 `rng`
deterministic seeding (owner CRY) and IF-17 `tmr` time acceleration (owner PLT), gated by EN-ARCH-014. At
BLK level, and only there, harness agents also play the role of a missing neighbor block (active
initiator/responder) on the block's interfaces.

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
drop point, poisoned descriptor, SQ/CQ, doorbell, test mode. The terms below are VER-specific additions.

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
| Feature tag | A label for an optional feature (e.g. `10G`, `TLS12`, `TFO`, `QSPI`, `PCIE`). It gates which tests apply. |
| Build configuration | The set of feature tags and numeric parameters (queue counts, connection-table size) for a DUT build. |
| Seed | The 64-bit value that fully determines one run's random stimulus. |
| Test mode | A device state, gated by SEC, in which DFT features such as deterministic RNG and time acceleration can be enabled (Section 9). |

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

`EN-VER-001` The verification program MUST execute each level in the table above for every product build
configuration that is released, unless a level is explicitly waived in the sign-off record (Section 13.10)
with the Project Lead's approval.

`EN-VER-002` Every verification item MUST belong to exactly one level and MUST carry that level's code in its
test ID (Section 13.1).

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

`EN-VER-003` Every harness component that interacts with the DUT through an IFC-defined interface MUST be
usable unchanged (same transaction types, same checks) on P-SIM and P-EMU. Only the signal-level adapter
layer may differ.

### 4.5 Entry and exit criteria per level

`EN-VER-004` A level MUST NOT be declared started for a block or feature until its entry criteria in the
table below are met, and MUST NOT be declared complete until all its exit criteria are met or waived in the
sign-off record.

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

`EN-VER-005` Every run MUST produce a RunRecord containing at least the fields listed above, and the
RunRecord MUST be enough to reproduce the run bit-exactly on the same platform class (P-SIM, P-EMU, or
P-DEMU), using the recorded seed, build IDs, configuration, and harness version.

`EN-VER-006` All randomness in the harness MUST come from SeedManager-derived streams. A component MUST NOT
use any other entropy source (wall-clock time, OS RNG, process ID) for stimulus decisions.

`EN-VER-007` A test MUST end with an end-of-test phase that checks at least: (a) all scoreboards are
drained, with no expected-but-unseen and no seen-but-unexpected transactions; (b) every outstanding
request/response pair on every monitored interface has completed or is explicitly expected to be
outstanding; (c) DUT resource accounting is back to baseline (buffers, descriptors, connection-table entries,
key slots), using the observability hooks in Section 9; (d) no assertion has fired.

`EN-VER-008` A test's verdict MUST be FAIL if any checker, scoreboard, assertion, timeout, or end-of-test check
fails, regardless of what the test's own directed checks report. There is no "pass with errors" verdict.

`EN-VER-009` Every wait in the harness that depends on DUT progress MUST have a finite timeout, derived from
the requirement under test or from the configuration. A timeout expiry MUST produce a FAIL with the check
ID `HANG.<component>.<event>`.

Logged packet traffic at any level where Ethernet frames are visible (MAC-PHY boundary and outward) MUST be
written in pcapng format with per-packet harness timestamps and direction annotations
(`EN-VER-010`), so that standard protocol analyzers can be used for triage.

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

`EN-VER-011` Every requirement whose verification method is A (analysis) or I (inspection) MUST have a
stored record naming the requirement ID, the artifact version analyzed or inspected, the reviewer, the
conclusion, and the date. That record is its evidence in the conformance matrix.

`EN-VER-012` The register map MUST be machine-readable (owner: REG; see OI-VER-20), and the RTL register
block checks, the DEMU register model, and the host driver register definitions MUST be cross-checked
against that single source in STA on every regression run that changes any of them.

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

`EN-VER-013` Each block testbench MUST instantiate a monitor and the interface assertion set for **every**
IFC interface on the block boundary, including interfaces the test does not actively drive.

`EN-VER-014` Each block testbench MUST support randomized backpressure on every responder, with at least
these profiles: none (always ready), fixed duty cycle (configurable 1-99%), bursty (on/off with geometric
run lengths), and starvation pulses longer than the block's documented maximum buffering.

`EN-VER-015` Block reference models MUST be written from the module spec and the IFC definitions only.
The reference model's author MUST NOT be the author of the block implementation under test.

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

`EN-VER-016` When the IFC catalog adds, removes, or re-versions an interface, the BFM catalogue below, and
the matching agents and assertion sets, MUST be updated before the next nightly regression counts towards
coverage. An agent MUST check the interface version against the IFC catalog version it was built from.

`EN-VER-017` For every interface in the IFC catalog, the harness MUST provide one BFM agent that can be
instantiated as active initiator (producer/requester role), active responder (consumer/responder role,
with backpressure, latency, and error-injection modes), and passive monitor. The harness MUST also provide
an assertion set that checks the IFC common conventions (below) plus the interface-specific rules. Each
assertion MUST trace to an EN-IFC-* requirement or an owning-module requirement ID.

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
| IF-01 | phy_mac | PHY (HW) | MAC TX beats into PHY; PHY RX beats into MAC | MAC sink that is always ready; PHY sink | `XferBeat` stream rx/tx; signals link_up, speed, duplex, rx_lpi/tx_lpi | MAC accepts every beat (no flow control); `rx_er` marks the frame bad (EN-PHY-280); no data while link_up=0; /S/ lane alignment; sideband stable around link_up edges; LPI rules (`EEE`) |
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
| IF-12 | rng | CRY (Security) | NET/XPT/TLS/KEY/BOOT requesting bytes | DRBG model, deterministic in test mode | op `get(nbytes <= 64)` | One outstanding request per consumer; `ST_AGAIN` during reseed; `ST_HW_ERR` + IF-19 FATAL on health failure; **test-mode control**: seeded deterministic output (EN-VER-067; OI-VER-08) |
| IF-13 | hif_sce | HIF (HW) | HIF (host queues) towards SCE; SCE completions | SCE model; HIF model | streams/posts/events for submission/completion queues, socket data rings, doorbells (HIF 12 detail) | Ring index wrap; no consumption beyond the doorbell; completion after data visibility; no lost or spurious completion; per-socket credits |
| IF-14 | hif_reg | REG (Host SW) | HIF forwarding host register accesses | REG register model (RM-REG) | op reg access (read/write, byte enables) | Access types (RO/RW/W1C/RC/SC) honored; reserved bits; unmapped -> defined response; locked registers per privilege (EN-SEC-039, pending) |
| IF-15 | mgt_cmd | MGT (Host SW) | REG dispatching mailbox commands | MGT command model | ops (commands/responses), events (REG 40 encoding, MGT 42 semantics) | One response per command; unknown opcode -> defined error; malformed command fails with no side effects (EN-SEC-111) |
| IF-16 | buf | PBM (HW) | MAC/HIF/NET/XPT/TLS/CRY/SCE/MGT alloc/ref/free/read/write | PBM model (RM-PBM) with exhaustion and pool-pressure modes | ops alloc/free/ref/read/write; signal pool pressure | Refcount correctness; no use-after-free; no double free; CTRL pool reservation (EN-ARCH-009); per-owner accounting returns to baseline (EN-VER-007 c) |
| IF-17 | tmr | PLT (HW) | NET/XPT/TLS/SCE/MGT arm/cancel; MGT utc_set | Timer model in harness time | ops arm/cancel, `utc_now`, `utc_set`; event expire | Expiry not before the deadline and within the granularity (baseline 10 us); cancel-vs-expire race defined; `trusted=false` until set; **test-mode control**: time-acceleration factor (OI-VER-09) |
| IF-18 | cfg | PLT (HW) | REG/MGT CSR master | Block CSR slave models | reg read/write | Slave error -> `ST_INVAL`/`ST_PERM`; bus timeout -> `ST_HW_ERR` + IF-19; reset values |
| IF-19 | evt | MGT (Host SW) | Any block reporting | MGT sink with overflow mode | event `EvtRecord`; signal `fatal` | Overflow increments the dropped-events counter; FATAL always asserts `fatal`; `if_id`/`block`/`ctx` attribution correct |
| IF-20 | trace | MGT (Host SW) | Block taps (BLK) | Trace sink (VER consumer) | stream `TraceRecord` | Disabled in production lifecycle unless SEC-enabled (EN-IFC-026); never carries plaintext/key payload; loss counted |
| IF-21 | crp | PLT (HW) | Reset/power sequencer | Block ack models | signals reset/clock-enable/power, acks | Reset ordering per MEM; idle state at reset (EN-ARCH-012); no transaction across power-down without drain |
| IF-22 | boot | BOOT (Security) | PLT/MGT boot and update requests | BOOT model | ops, signals (boot sequencing, firmware update, measurement) | No block other than BOOT/PLT/CRY/KEY (+ HIF identity) out of reset before authentication (EN-ARCH-007); update state machine per SEC Section 10 |
| IF-23 | hif_irq | HIF (HW) | SCE/MGT/REG notification requests | HIF interrupt model | post, signal | Host-only (EN-IFC-027); moderation bounds; no lost notification |
| IF-24 | nvm | PLT (HW) | BOOT/KEY/MGT flash ops | Flash model with power-loss and bit-error injection | op read/write/erase | Atomicity per owner; power-loss behavior (FC-12, FC-18) |
| IF-26 | cpu_irq | PLT (HW) | RTL blocks raising interrupts | Interrupt-controller model | signal | Level/pulse semantics; no lost interrupt; mask/unmask with pending |
| IF-27 | i2c | PLT (HW) | MGT I2C transactions (SFP EEPROM/DDM, sensors) | I2C device models (SFP 0xA0/0xA2) with NAK/clock-stretch | op | NAK -> defined status; clock stretching; bus-hang recovery |
| (IF-25) | l2pt (reserved) | MAC (HW) | - | - | - | Agent added when `L2PT` is specified (OI-ARCH-09) |
| X-02 | Host bus (external) | HIF/REG | Host model: PCIe root complex (TLPs) or SPI/QSPI master | Device-side monitor | `PcieTlpTxn`, `SpiTxn` | PCIe ordering, completion timeout, MPS/MRRS; SPI mode/CPOL/CPHA, CS framing, CRC, max SCLK 50 MHz (ARCH 8.1) |
| X-01 | Ethernet medium | PHY | Line-side symbol BFM / link partner | Link model | Symbols/frames, AN pages | 802.3 conformance (CS-ETH) |

#### 5.2.4 Block testbench inventory

| Block TB | DUT (ARCH block) | Agents (A = active initiator, R = responder, P = passive) | Reference model | Key golden sources |
|----------|------------------|------------------------------------------------------------|-----------------|--------------------|
| TB-PHY | PHY: PCS/PMA, AN, LSM, MDIO, loopback/PRBS | IF-01 (A,R), IF-02 (A), X-01 line-side (A), IF-18 (A), IF-19 (R), IF-21 (A), IF-26 (R) | RM-PCS (802.3 encode/decode, AN arbitration, LSM table) | 802.3 cl.36/37/49 tables; PHY Section 13 hooks |
| TB-MAC | MAC RX/TX, filters, VLAN, PAUSE/PFC, stats | IF-01 (A,R), IF-03 (A,R), IF-16 (R), IF-18 (A), IF-19 (R), IF-21 (A) | RM-ETH | 802.3 FCS vectors, Annex 31B |
| TB-HIF | PCIe/SPI endpoint, DMA, queues, IRQ | X-02 (A), IF-13 (A,R), IF-14 (R), IF-16 (R), IF-23 (A), IF-18, IF-19, IF-21 | RM-HIF, host-memory model | PCIe ordering rules; HIF/REG layouts |
| TB-PBM | Packet buffer manager | IF-16 (A from N requesters), IF-18, IF-19, IF-21 | RM-PBM | - |
| TB-PLT | Clocks/reset/power, timers, CSR fabric, NVM, I2C, interrupt controller | IF-17 (A), IF-18 (A), IF-21 (P), IF-22 (R), IF-24 (A), IF-26 (A), IF-27 (A) | Timer model, reset-sequence model | MEM (13) tables |
| TB-NET | IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS | IF-03 (A,R), IF-04 (A,R), IF-05 (A), IF-06 (A), IF-07 (R, internal DHCP/DNS clients), IF-12 (R), IF-16 (R), IF-17 (R) | RM-IP, RM-ND | RFC examples; L3 state tables |
| TB-XPT | TCP/UDP engine | IF-04 (A,R), IF-07 (A), IF-12 (R), IF-16 (R), IF-17 (R), IF-18, IF-19 | RM-TCP | TCP (21) state/event table; scripted scenarios |
| TB-TLS | Record layer + handshake | IF-08 (A), IF-07 (R), IF-09 (R or real CRY), IF-10 (R), IF-12 (R), IF-16 (R), IF-17 (R) | RM-TLS | RFC 8448; Wycheproof; x509-limbo; tlsfuzzer |
| TB-CRY | AEAD/hash/PKA/TRNG/DRBG | IF-09 (A), IF-11 (A), IF-12 (A), IF-16 (R), IF-19 (R) | RM-CRYPTO | CAVP/ACVP, Wycheproof, RFC vectors, SP 800-90A |
| TB-KEY | Key store, trust anchors, counters | IF-10 (A), IF-11 (R), IF-24 (R), IF-19 (R) | Key-policy model | SEC Section 6 |
| TB-BOOT | Boot ROM/BL2 flow, FW update, lifecycle | IF-22 (A), IF-09 (R), IF-10 (R), IF-24 (R, flash model) | Boot/update state model | SEC Sections 8-10 |
| TB-SCE | Socket command engine | IF-13 (A,R), IF-07 (R), IF-08 (R), IF-05 (R), IF-16 (R), IF-23 (R) | RM-SOCK | API (41) when landed |
| TB-REG | Register file + mailbox | IF-14 (A), IF-15 (R), IF-18 (A) | RM-REG | REG (40) |
| TB-MGT | Management firmware | IF-15 (A), IF-19 (A), IF-20 (A), IF-02 (R), IF-06 (R), IF-18 (R), IF-22 (R), IF-27 (R) | Command/telemetry model | MGT (42) |

`EN-VER-018` A block testbench MUST exist for every block in ARCH Section 3.2. A block without a testbench
MUST be listed in the sign-off record with the reason and with the higher level that covers it.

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

`EN-VER-019` The device-level harness MUST reuse the passive BFM monitors and assertion sets from Section
5.2.3 for every IFC interface that is internally visible on the DEV platform. On platforms where an internal
interface is not visible (P-FPGA, P-SIL), the matching checks MUST be replaced by the observability hooks
in Section 9, or listed as not checked at that platform.

`EN-VER-020` The device-level end-to-end scoreboard MUST check, for every reliable stream (TCP, TLS over
TCP), that the byte sequence the receiving application gets equals the byte sequence the sending
application sent: no loss, no duplication, no reordering, no corruption. This check runs under every
impairment profile (Section 6).

#### 5.3.2 Device-level host memory checker

`EN-VER-021` The host memory model MUST flag as a test failure any device DMA access that is outside a
buffer currently posted to the device for that purpose, any write to a descriptor the device does not own
under the HIF ownership rules, and any read of uninitialized host memory that is used in a device-visible
outcome.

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

`EN-VER-022` DEMU MUST implement every register, field, access type, reset value, mailbox opcode, status
code, descriptor format, queue/doorbell rule, and interrupt cause defined in REG (40) and in the
host-visible parts of HIF (12), and MUST be generated from or checked against the machine-readable register
map (EN-VER-012).

`EN-VER-023` DEMU MUST provide fault knobs for every host-visible error that REG/HIF/API/MGT define,
including: every mailbox error status; command timeout (no response); descriptor error completion; DMA
error; device fatal error and its recovery sequence; link down; connection reset by peer; resource
exhaustion (sockets, buffers, key slots); and TLS alert reception for each alert type.

`EN-VER-024` DEMU MUST have a strict mode that fails the test when the host driver violates the contract.
Contract violations include: writing RO/reserved bits with non-reset values; issuing a mailbox command
while the mailbox is owned by the device; ringing a doorbell beyond posted descriptors; reusing a
descriptor before completion; and acking interrupt causes that were not asserted.

`EN-VER-025` DEMU's timing MUST be configurable, with deterministic (zero-delay), fixed-latency, and
randomized-latency modes, so that host-software races can be exposed reproducibly by seed.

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

`EN-VER-026` The HDRV suite MUST pass on DEMU and on at least one hardware-backed platform (P-EMU, P-FPGA, or
P-SIL), with the same test binaries/scripts and the same expected results. Any difference in outcome
between DEMU and hardware is a defect in DEMU, the device, or the spec, and MUST be triaged as such.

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

`EN-VER-027` Every conformance test MUST define its DUT upper-tester actions (socket API calls) and its
test-node actions as an ordered script table (Section 13.2). The verdict MUST be computed from captured
frames and API results only, not from DUT-internal state, so the same test is valid on P-FPGA and P-SIL.

#### 5.5.2 Conformance suites (scope)

| Suite | Protocol scope | Key sources | Feature tags |
|-------|----------------|-------------|--------------|
| CS-ETH | Frame sizes (64..1518/1522, jumbo if supported), runts/giants, FCS, IFG, PAUSE/PFC, VLAN, multicast/broadcast filtering, auto-negotiation | IEEE 802.3, 802.1Q, UNH-IOL Ethernet suites | `1G`, `10G`, `PFC`, `JUMBO` |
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
| CS-TLS12 | If enabled: ECDHE-AEAD suites, EMS, secure renegotiation indication (no renegotiation), session resumption | RFC 5246, 7627, 5746 | `TLS12` |

`EN-VER-028` For each conformance suite whose feature tag is enabled in a build, every test case derived from
a MUST in the referenced RFC that the owning module claims to implement MUST be executed. A RFC MUST that
the owning module explicitly declares out of scope MUST be listed in the conformance matrix with method I
and the owning module's exclusion statement as evidence.

#### 5.5.3 TLS 1.3 vector-driven tests

- **RFC 8448 traces.** The harness replays the RFC 8448 example handshakes (simple 1-RTT, resumed 0-RTT,
  HRR, client authentication, compatibility mode), with the DUT's RNG and ephemeral keys forced to the trace
  values through the deterministic test mode (Section 9). Every intermediate secret and every record
  matches byte-for-byte.
- **Key schedule.** HKDF-Expand-Label outputs are checked at the IF-09 `cry_job` boundary (BLK) against the
  reference key schedule.
- **Negative.** Wycheproof AEAD/ECDH/ECDSA/EdDSA vectors at TB-CRY; tlsfuzzer and TLS-Anvil scenarios at
  CONF (alerts, malformed extensions, illegal state transitions, downgrade sentinel, record size limits).

`EN-VER-029` RFC 8448 trace replay MUST be possible only in SEC-guarded test mode (Section 9.2). The harness
MUST include a test showing that, outside test mode, the deterministic RNG and key-injection hooks cannot be
enabled and that the DUT's handshake randomness differs between runs.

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

`EN-VER-030` An IOP failure MUST be attributed, with capture evidence, to the DUT, the peer, or the spec
(ambiguity). Peer-attributed failures MUST cite the peer's known issue, or be cross-checked against a second
peer of the same class.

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

`EN-VER-031` Every fault injection MUST be triggerable either at a harness time, or on a protocol event
(e.g. "on the Nth TLS record", "when TCP enters FIN-WAIT-2", "during descriptor DMA of ring R index I"), and
the trigger MUST be recorded in the RunRecord so that the injection is reproducible.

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

`EN-VER-032` The NIM MUST be deterministic under a fixed seed on P-SIM, P-EMU, and P-DEMU. On lab hardware,
the NIM MUST log every applied action per packet, so that a failing run can be replayed in simulation by
converting the log into a SCRIPTED profile.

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

`EN-VER-033` Every lab topology MUST have a time-synchronized capture point on the DUT link: a passive tap
or a mirror port with hardware timestamps of <= 100 ns resolution. All peers and the DUT host MUST be time
synchronized (PTP preferred, NTP minimum) so that cross-node logs can be correlated.

`EN-VER-034` The software version of every peer, server, switch firmware, and tool in a topology MUST be
recorded in the RunRecord, and a topology's configuration MUST be held under version control as a
declarative description: nodes, links, addresses, software versions.

`EN-VER-035` Lab topologies MUST be isolated from production networks, and no test MUST depend on
reachability of any Internet service. DNS, DHCP, NTP, OCSP, and CA services are provided inside the
topology.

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
| Impairment emulator | Supports every NIM primitive in Section 6.1 at line rate for 1G (and 10G for the `10G` tag); per-packet action log |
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

| Peer | Class | Role vs DUT | v4 | v6 | TLS 1.3 | TLS 1.2 (`TLS12`) | Status |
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

`EN-VER-036` Every mandatory cell of the peer matrix MUST pass IOP-BASE before release sign-off.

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

`EN-VER-037` For each fault class, the FI campaign MUST cover injection at every protocol/state phase that
the owning module's state machines define. Example: FC-12 is injected in each defined power/reset phase,
and FC-01 in each TCP state that has an outstanding timer. Coverage is measured by the cross
`fault_class x target_state` covergroup (Section 11.3, CG-FI-01).

`EN-VER-038` Fuzz campaigns (FC-14..FC-17) MUST run for at least the budgets in Section 13.5 per release,
MUST use coverage feedback where the platform allows (P-SIM/P-EMU coverage or firmware instrumentation),
and every crash, hang, assertion, or leak found MUST be minimized and added as a permanent regression test.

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

`EN-VER-039` Every FI test MUST state which of O1-O8 it checks. O1, O2, O6, and O7 are mandatory for
every FI test.

---

## 9. Test-visible requirements on other modules (design-for-test asks)

VER cannot impose requirements on another module's file. The items below are **proposals to the owning
modules**. Each is tracked by an open issue (Section 17). Once an owner accepts an item, it becomes a
requirement in that owner's file with that owner's ID, and the VER plan references it. Until then, tests
that depend on a DFT item are marked `blocked-dft` in the conformance matrix.

### 9.1 DFT proposal table

| DFT ID | Proposal | Proposed owner(s) | Why VER needs it | Security guard | OI |
|--------|----------|-------------------|------------------|----------------|----|
| DFT-01 | **Loopback modes**: (a) PHY PCS near-end, PMA near-end, PCS far-end, and external-PHY loopback (**accepted**: EN-PHY-220..222, IF-02 `link_ctl`); (b) MAC internal loopback, TX->RX before PHY (MAC 11 Section 11, pending); (c) host-interface DMA loopback, TX ring -> RX ring without the MAC (HIF); (d) on-device socket loopback, socket-to-socket through NET/XPT | PHY (done), MAC, HIF, NET/XPT | Isolate faults by layer at DEV and PSI; bring-up without a peer; boot BIST | Not security-sensitive; proposed rule: never entered while production traffic flows unless explicitly commanded; a loopback change drops the link (EN-PHY-222) | OI-VER-04 |
| DFT-02 | **Counters**: per-port MAC RMON-class counters (802.3 Clause 30 / RFC 2819 set), per-protocol L3/L4 MIB-style counters (RFC 4293 IP-MIB, RFC 4022 TCP-MIB subsets), per-connection TCP stats (retransmits, RTT, cwnd, dup ACKs, SACK blocks), TLS counters (handshakes ok/failed per alert, records in/out, decrypt failures), BM pool high-water marks, DMA error counters, ECC corrected/uncorrected counters; all with defined width, wrap, and clear-on-read semantics | MAC, L3, TCP, TLS, MEM, HIF, MGT | Oracle O4; PERF diagnostics; correlation of pre/post silicon | Counters must not leak secret-dependent timing beyond the threat model | OI-VER-05 |
| DFT-03 | **Error-injection registers**: single/double-bit ECC injection per memory instance; forced DMA error on the next N transfers; forced crypto-engine error/tag-fail; forced RNG health-test failure; forced buffer-allocation failure; forced FCS error on the next TX frame; forced mailbox timeout | MEM, HIF, SEC, MAC, REG | FI at DEV/PSI, where BFM error modes are unavailable | Writable only in test mode (Section 9.2); readable status always | OI-VER-06 |
| DFT-04 | **Debug/trace**: IF-20 `trace` (owner MGT) exists in IFC with `TraceRecord {block, if_id, channel, kind, handle, len, timestamp}`, lossy with loss counts, and SEC-gated in production (EN-IFC-026). VER additionally asks for: a test-mode lossless (backpressure) option, the same timestamp base as IF-19, per-block source masks, and export via a host trace ring and X-07 | MGT (IF-20 owner); all blocks emit | Post-silicon visibility of internal interfaces (EN-VER-019); triage | Already gated by EN-IFC-026; never carries plaintext or keys | OI-VER-07 |
| DFT-05 | **Deterministic RNG / known-answer mode** on IF-12 `rng` (IFC lists "test mode: deterministic, seeded" as a VER ask): the DRBG is instantiated from a harness-supplied seed, and ephemeral (EC)DHE private keys can be injected through IF-10 `key_import` as EPHEMERAL keys, for RFC 8448 replay and reproducibility | CRY/KEY (SEC) | RFC 8448 byte-exact tests (EN-VER-029); reproducible TLS failures | Test mode only (EN-ARCH-014); entering it zeroizes KEY and sets a sticky taint until POR; identity/credential keys unusable while tainted; reflected in attestation | OI-VER-08 |
| DFT-06 | **Time acceleration** on IF-17 `tmr` (IFC lists it as a VER ask): a test-mode factor (1x..1000x) applied to timers armed through IF-17 by NET, XPT, TLS, SCE, MGT (RTO/persist/keepalive/TIME-WAIT, neighbor aging, DHCP leases, DNS TTL, reassembly, handshake timeout); `utc_now` reports `trusted=false` while accelerated; or a harness-steppable virtual clock on P-SIM/P-EMU | PLT (IF-17 owner); NET, XPT, TLS confirm all protocol timers use IF-17 | Long-timer conformance (2 h keepalive, 1-day leases, 2MSL) within CI budgets | Test mode only; the factor is visible in telemetry | OI-VER-09 |
| DFT-07 | **Internal-state observability**: read-only snapshot commands for: connection table entry (state, snd/rcv seq vars, windows, timers), ARP/ND cache, DHCP state, buffer-pool occupancy with per-owner accounting, socket table, TLS session state (no secrets) | TCP, L3, MEM, TLS, MGT (command path), REG (opcode) | End-of-test leak checks (EN-VER-007 c) on hardware; triage | Secrets excluded by construction; available in production at a privilege level MGT defines | OI-VER-10 |
| DFT-08 | **Drop-reason codes**: every packet drop in any block attributed to an enumerated reason code, counted and traceable | MAC, L3, TCP, TLS, MEM | Oracle O4; fuzz triage | None | OI-VER-05 |
| DFT-09 | **Firmware assertions and fatal-error record**: persistent crash record (PC, cause, block, last trace entries) readable after recovery | MGT, MEM | Triage of FI and soak failures | No secrets in record | OI-VER-14 |
| DFT-10 | **Built-in self-test**: memory BIST, crypto known-answer tests at boot, loopback self-test command | MEM, SEC, MGT | PSI bring-up; field diagnostics | KATs are not test mode; they are production | OI-VER-25 |
| DFT-11 | **Board/silicon hooks**: JTAG/boundary scan, scan chains, clock observation pins, PCIe/SPI test points, power-rail sense points on the evaluation board | MEM (platform), ARCH | PSI | JTAG lockable per SEC (debug lockout) | OI-VER-25 |
| DFT-12 | **Feature/capability register** reporting build configuration (feature tags, table sizes, versions) | REG, MGT | Test selection (Section 13.7) must be automatic per DUT | None | OI-VER-23 |

### 9.2 Test-mode security requirements (proposed to SEC, mirrored here as verification obligations)

Test mode has a security impact: deterministic RNG, key injection, error injection, full trace, and time
acceleration could all be abused. VER proposes the following contract to SEC (OI-VER-08). The
EN-VER requirements below oblige the verification program to **test** that contract, whatever form SEC
gives it.

`EN-VER-040` The verification program MUST include tests showing that every DFT feature marked "test mode
only" in Section 9.1 is unavailable (writes ignored or rejected with the defined error, reads return the
defined safe value) when the device is not in test mode. These tests MUST run in every release regression
on P-SIL.

`EN-VER-041` The verification program MUST include tests showing that entering and leaving test mode follows
the SEC-defined protocol (authentication, zeroization, sticky "tainted" indication), including attempts to
enter test mode without authorization, during firmware update, and across every reset type.

`EN-VER-042` The harness MUST NOT require test mode for any CONF, IOP, or PERF test that is used as
release evidence, except the RFC 8448 trace tests and tests explicitly marked `needs-testmode` in the
matrix. Release evidence for normal behavior is gathered on the production configuration.

---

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

`EN-VER-043` Each PERF run MUST include a calibration step. The calibration replaces the DUT with a
reference NIC/host path (or uses a direct traffic-generator loop) and shows that the test equipment
sustains at least 2x the DUT target for the metric. Otherwise the result is invalid.

`EN-VER-044` PERF results MUST be reported as the median of at least 5 trials, with min and max. A
metric passes when the median meets the target and no trial is below 90% of the target.

### 10.3 Proposed performance targets (pending ARCH/Scott confirmation)

Binding sources so far: EN-ARCH-004 (fast path sustains full-duplex line rate for plain TCP with
MSS >= 1460, and for TLS 1.3 AES-128-GCM with 16 KiB records, aggregated over all connections), ARCH
scaling parameters (`N_SOCK` = 64, `N_TLS` = 16 baseline; SPI SCLK <= 50 MHz, so QSPI is at most 200 Mb/s
raw), EN-PHY-260 (PHY line rate for 64..9600 B frames), and TLS (30) Section 16 (1 Gb/s aggregate AES-GCM;
>= 50 full handshakes/s; >= 200 resumptions/s). The remaining numbers below are **VER proposals**. They
become binding only when ARCH or Scott adopts them as requirements with IDs (OI-VER-11). Until then,
PERF verdicts for them are reported as "measured vs proposed". The reference MCU host is assumed to be a
Cortex-M7 class at about 200 MHz on QSPI at 50 MHz.

| Metric | 1G / PCIe host | 10G / PCIe host (`10G`) | 1G / QSPI MCU host | Source |
|--------|----------------|------------------------|---------------------|--------|
| PM-01 L2 throughput, 64 B and 1518 B (and 9000 B `JUMBO`) | 100% line rate, 0 loss | 100% line rate, 0 loss | n/a (host-bound) | EN-PHY-260 (PHY); MAC path proposed |
| PM-03 latency wire-to-host p99 (1518 B, 10% load) | <= 20 us | <= 10 us | <= 300 us | Proposed |
| PM-04 single TCP connection goodput (MSS 1460) | >= 940 Mb/s each direction simultaneously | >= 9.4 Gb/s | >= 120 Mb/s (about 60% of QSPI raw) | EN-ARCH-004 (aggregate); single-connection proposed |
| PM-05 aggregate TCP goodput, 1 / 16 / `N_SOCK` connections | >= 940 Mb/s each direction | >= 9.4 Gb/s | >= 120 Mb/s | EN-ARCH-004 |
| PM-06 TLS 1.3 AES-128-GCM goodput, 16 KiB records, aggregate | >= 920 Mb/s each direction | >= 9.2 Gb/s | >= 110 Mb/s | EN-ARCH-004; TLS Section 16 |
| PM-07 TCP connection rate | >= 5,000 conn/s | >= 10,000 conn/s | >= 500 conn/s | Proposed |
| PM-08 TLS 1.3 full handshakes/s (X25519 + ECDSA P-256 cert, server role, 8 concurrent) | >= 50 hs/s | >= 50 hs/s (PKA-bound) | >= 50 hs/s | TLS Section 16 (TF-TLS-08 asks for an ID) |
| PM-08b TLS 1.3 PSK-DHE resumptions/s | >= 200/s | >= 200/s | >= 200/s | TLS Section 16 |
| PM-09 concurrent TCP connections sustained | = `N_SOCK` (64 baseline) | = `N_SOCK` | = `N_SOCK` | ARCH 7.5 |
| PM-09b concurrent TLS sessions sustained | = `N_TLS` (16 baseline) | = `N_TLS` | = `N_TLS` | ARCH 7.5 (TF-TLS-01) |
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

`EN-VER-045` A release candidate MUST pass a 72-hour soak on P-SIL, on TOPO-3 with profile IMP-WAN, plus a
mixed workload: 50% of PM-09 concurrent connections with 30% of them TLS, continuous transfers with
end-to-end checking (EN-VER-020), periodic churn (ST-01 at 10% rate), one link flap per hour, and one DHCP
renewal per hour. Pass means 0 data-integrity errors, 0 hangs, 0 unplanned resets, memory/buffer
high-water marks flat (no upward trend greater than 1% per 24 h after the first hour), and no counter
anomalies.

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
| Interop coverage | Peer matrix cells passed | IOP results |

### 11.2 Covergroup description format

Each covergroup is specified by: ID, sampling point (interface/monitor and event), coverpoints with
bins, crosses with illegal/ignore bins, and the owning level. A bin is **hit** when sampled at least
N times (`at_least`, default 1; given per group). A covergroup's score is hit bins / (total bins - ignore bins).
Illegal bins are assertions: a hit is a test failure.

`EN-VER-046` Every covergroup MUST trace to at least one requirement ID (or to a placeholder module prefix
until the module lands), and every illegal bin MUST trace to the requirement that makes it illegal.

### 11.3 Functional covergroups

The bins below are VER's proposal. Concrete values (table sizes, option sets, cipher suites) are
adjusted to match the owning module's spec as it lands (OI-VER-01).

**CG-PHY-01: link and auto-negotiation** (sample: IF-01 signals, IF-02 `link_change` events)

| Coverpoint | Bins |
|------------|------|
| speed | 10M (if supported), 100M (if supported), 1G, 10G (`10G`) |
| duplex | full, half (if supported) |
| an_result | success, parallel_detect, fail_timeout, disabled_forced |
| link_event | up, down, flap_short (<100 ms), flap_long |
| cross | speed x an_result; link_event x (traffic_active yes/no) |

**CG-MAC-01: frame characteristics** (sample: IF-03 and IF-01 monitors, both directions)

| Coverpoint | Bins |
|------------|------|
| length | 64, 65..127, 128..255, 256..511, 512..1023, 1024..1517, 1518, 1522 (tagged), jumbo ranges (`JUMBO`), runt (<64), giant (>max) |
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

### 11.4 Protocol state-transition coverage

`EN-VER-047` For every state machine defined normatively in any module (whether as a table or a diagram),
the verification program MUST measure transition coverage. The required bins are: every legal
(state, event) -> next-state edge, and every (state, event) pair the spec defines as illegal or
ignored. The illegal/ignored pairs verify that the response is correct (drop, RST, alert, or ignore).

`EN-VER-048` Module owners' state machines MUST be extracted into the coverage model from their spec
tables. When a module's spec gives a state machine only as prose, VER MUST raise a testability finding
asking for a table (Section 16).

### 11.5 Structural coverage targets

| Item | Target at BLK exit | Target at release |
|------|--------------------|-------------------|
| RTL line/statement | >= 98% | >= 99% |
| RTL branch | >= 95% | >= 98% |
| RTL condition/expression | >= 90% | >= 95% |
| RTL toggle (ports and registers) | >= 95% | >= 98% |
| RTL FSM states / transitions | 100% / >= 98% | 100% / 100% (each exclusion reviewed) |
| Firmware statement / branch | >= 90% / >= 85% | >= 95% / >= 90% |
| Firmware MC/DC on security-critical functions (secure boot, key store, FW update, test-mode entry, record decryption) | >= 90% | 100% |
| Host driver + socket library statement / branch | >= 90% / >= 85% | >= 95% / >= 90% |
| Assertions exercised (antecedent hit) | >= 95% | 100% |

Coverage exclusions (unreachable code, tie-offs, debug-only logic) require a written justification
reviewed by the block owner and VER.

### 11.6 Closure criteria

`EN-VER-049` Coverage closure for a release MUST meet all of the following:

| Criterion | Target |
|-----------|--------|
| Requirement coverage (MUST requirements, all modules, enabled features) | 100% |
| Requirement coverage (SHOULD requirements) | >= 95%; the rest dispositioned |
| Functional coverage, per covergroup | >= 95%, and 100% for CG-TCP-01, CG-TLS-01, CG-TLS-03, CG-SEC-02, CG-REG-01, CG-HIF-01 |
| Protocol state-transition coverage | 100% legal edges; 100% defined-illegal pairs |
| Structural coverage | Section 11.5 release targets |
| Fault cross CG-FI-01 | >= 90%; 100% for FC-09, FC-12, FC-13, FC-16, FC-18 |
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
| `module` | enum | ARCH, IFC, PHY, MAC, HIF, MEM, L3, TCP, TLS, SEC, REG, API, MGT, VER |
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

`EN-VER-050` Every MUST, MUST NOT, REQUIRED, and SHALL requirement in every module file MUST map to at least
one verification item in the conformance matrix. SHOULD/SHOULD NOT requirements MUST either map to at least
one verification item or be marked as not verified, with a reason. MAY requirements that the build
implements MUST be treated as MUST for that build.

`EN-VER-051` The matrix MUST be re-traced automatically on every change to any file in `spec/`. The
re-trace extracts all requirement IDs and keywords from every module file, and flags: (a) IDs that exist
in a spec but not in the matrix (`untraced`); (b) IDs in the matrix that no longer exist in any spec
(orphaned rows: a gating error); (c) rows whose `spec_rev` text differs from the current text
(`re-review`: the row returns to `planned` until the test owner confirms the test is still valid).

`EN-VER-052` A requirement ID MUST NOT be reused for different behavior. A module owner who rewrites a
requirement's meaning retires the old ID and issues a new one. (This is a proposal to all owners and the
Project Lead; OI-VER-26.)

`EN-VER-053` Every test case MUST list, in its `req_trace` field, every requirement ID it verifies, and the
matrix's `test_ids` column MUST be derivable from those fields alone (single source of truth: the test
cases).

`EN-VER-054` A requirement whose status is `blocked-spec` MUST have a finding in Section 16 or in a later
review record, addressed to the owning module.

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
| EN-API-* | API | Socket API, host library contract, driver model, SCE (per OI-ARCH-01) | T, I | HDRV, DEV, IOP | VT-HDRV-API-* | untraced (file absent) |
| EN-MGT-* | MGT | Config, telemetry, errors, trace (IF-19/IF-20) | T, I | BLK, DEV, HDRV, FI | VT-DEV-MGT-*, VT-HDRV-MGT-* | untraced (file absent) |
| EN-MAC-245, EN-MEM-160 (cited by PHY) | MAC, MEM | Cited by PHY before their files landed | T, A | BLK, STA | VT-BLK-MAC-0245, VA-MEM-0160 | untraced (file absent) |

The populated rows for the modules that have landed (ARCH, L3, TLS, SEC) are in **Appendix A**.

---

## 13. Test management

### 13.1 Test ID scheme

```
VT-<LEVEL>-<MODULE>-<NNNN>[.<variant>]
  LEVEL  : STA | BLK | DEV | HDRV | CONF | IOP | FI | PERF | SEC | PSI
  MODULE : module that owns the primary requirement verified (ARCH, IFC, PHY, MAC, HIF, MEM, L3, TCP, TLS, SEC,
           REG, API, MGT), or X for cross-module end-to-end tests (E2E flows, soak)
  NNNN   : 0001-0999 = primary test of the requirement EN-<MODULE>-<NNN> with the same number (mirrored);
           1000-8999 = additional tests (scenarios, negatives, covergroup closers);
           9000-9999 = regression tests from defects (minimized fuzz/field failures)
  variant: optional parameter set (e.g. .v6, .tls13, .10g, .qspi)
Analysis / inspection records: VA-<MODULE>-<NNNN>, VI-<MODULE>-<NNNN> (same numbering rule).
```

Examples: `VT-CONF-L3-0453` is the conformance test of EN-L3-453 (DNS TC=1 retry over TCP).
`VT-BLK-TLS-1004.chacha` is an additional block test of the TLS record layer with the ChaCha20 variant.
`VT-FI-X-9012` is a regression test from defect 9012.

`EN-VER-055` Test IDs MUST be unique and never reused after retirement. A test that changes its
verification intent gets a new ID.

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
| `preconditions` | DUT configuration, firmware build, lifecycle state, test-mode state, peer configuration, impairment profile, initial state (e.g. "socket S1 in ESTABLISHED") |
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

`EN-VER-056` Each reference model MUST pass its own self-check suite (golden vectors in Section 13.4)
before it is used as an oracle, and MUST be version-controlled with the spec revision it implements.

### 13.4 Golden vectors and corpora

| Source | Use | Level |
|--------|-----|-------|
| RFC 8448 (TLS 1.3 traces) | Byte-exact handshake replay (test mode) | BLK (TLS + CRY), DEV, CONF |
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

`EN-VER-057` Golden vectors MUST be stored with provenance (source URL or document, version, checksum) and
MUST NOT be regenerated from DUT output. A frozen capture becomes golden only after a review that checks it
against the requirement text.

### 13.5 Regression tiers

| Tier | Trigger | Content | Budget | Pass gate |
|------|---------|---------|--------|-----------|
| Smoke | Every commit to RTL, firmware, host SW, harness | STA lint/register consistency; 1 test per BLK TB; E2E-01 on P-SIM (short); HDRV API smoke on DEMU | <= 30 min | 100% pass to merge |
| Nightly | Daily | All BLK tests with 5 random seeds each; DEV E2E-01..12 on P-SIM/P-EMU; HDRV full on DEMU; CONF suites on P-EMU (fast subset); fuzz 2 CPU-h per FC-14..17 target | <= 10 h | >= 99.5% pass; every failure triaged within 1 working day |
| Weekly | Weekly | Nightly + 50 seeds/BLK test; full CONF on P-FPGA; IOP mandatory matrix on P-FPGA; FI full catalogue; PERF on P-FPGA (scaled); fuzz 24 CPU-h per target; coverage merge and report | <= 72 h | No new Sev-1/2; coverage non-regressing |
| Release | Each release candidate | Weekly + all PERF on P-SIL; 72 h soak; SEC campaign (Section 15); IOP full matrix on P-SIL; PSI checklist; fuzz >= 24 CPU-h per parser target per release (EN-TLS-164) plus 100 CPU-h aggregated over FC-14..17 | 2-3 weeks | Section 13.10 sign-off |

`EN-VER-058` Every test MUST be assigned to exactly one minimum tier and MUST run in that tier and in every
higher tier.

### 13.6 CI gating

`EN-VER-059` A change MUST NOT be merged into the mainline of RTL, firmware, host software, or the harness
unless the smoke tier passes on that change. A change that lowers any covergroup score, or the
requirement coverage, by more than 0.5% in the next nightly MUST be flagged to its author and to VER.

- Seeds that fail in nightly are added to a "known-failing" list linked to a defect. They rerun every
  nightly until the defect closes.
- Flaky tests (pass/fail on the same seed and build) are a harness defect (Sev-2). They are quarantined
  for at most 5 working days and never silently ignored.
- The CI publishes, per run: pass/fail per tier, newly failing tests, coverage deltas, requirement-coverage
  deltas, and links to RunRecords.

### 13.7 Feature tags and build-configuration-driven selection

The tags come from ARCH Section 2: `10G`, `PCIE`, `QSPI`, `TLS12`, `TFO`, `JUMBO`, `L2PT`. PHY uses `FEAT_EEE` and TLS uses `FEAT_TLS12`; VER maps these to `EEE` and `TLS12` (OI-VER-23). VER additionally
uses the derived pseudo-tags `IPV4`, `IPV6`, `DHCP4`, `DHCP6`, `DNS`, `TCP`, `UDP`, `TLS13`, `PFC`. These are
always on in the baseline, but stay as tags so that suites can be selected.

`EN-VER-060` Test selection for a DUT MUST be derived automatically from the DUT's reported build
configuration (DFT-12 capability register, or the build manifest for pre-silicon). Running a test whose
tags are not all enabled MUST be reported as `n/a-tag`, not as pass.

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

`EN-VER-061` Every defect whose root cause is "spec" (ambiguity, contradiction, untestable requirement) MUST
be routed to the owning module's open-issue list and to the Project Lead. VER MUST NOT resolve
spec defects by changing its own interpretation silently.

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

`EN-VER-062` Release sign-off MUST be recorded in a sign-off record containing: the build configuration;
the conformance-matrix snapshot with 0 `untraced`, 0 `failing`, 0 `blocked-*` MUST rows (or waivers);
coverage closure per EN-VER-049; the defect summary per Section 13.8; the PERF results vs targets; the soak
result; IOP matrix results; the SEC campaign summary; every waiver with its approver; and the approvals of
VER and Project Lead.

`EN-VER-063` A waiver MUST name the requirement or criterion waived, the risk, the compensating evidence
(if any), its expiry (release or date), and the approver. VER MUST NOT approve waivers for Sev-1 defects
or for security requirements (EN-SEC-*, EN-TLS-* in the threat-model mitigation column); those require
Scott's approval.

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

`EN-VER-064` The same RunRecord-compatible test scripts used for CONF/IOP/HDRV on P-EMU/P-FPGA MUST run
unchanged on P-SIL. Any difference in functional outcome is a defect. PERF results on P-SIL MUST be within
the scaling-analysis prediction from P-FPGA by +/-15%, or the difference MUST be explained.

### 14.3 Failure triage hooks on silicon

Silicon triage uses: the IF-20 trace (DFT-04), drop-reason counters (DFT-08), state snapshots (DFT-07), the
fatal-error record (DFT-09), the line capture, and the host-side driver trace. A silicon failure is
converted into a P-EMU reproduction wherever possible, by replaying the captured stimulus and the NIM log.

### 14.4 Production test

Manufacturing test (scan, ATPG, memory BIST, PHY analog test, OTP programming) is owned by the Hardware
Engineer and SEC (provisioning). VER consumes its results only as PSI inputs. OI-VER-25 tracks the need for a
production-test owner.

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

`EN-VER-065` Every threat (T-ID) in the SEC threat model MUST map to at least one adversarial verification
scenario (SV-ID) in the table below, or in its successors. Every mitigation requirement listed for a threat
MUST map to at least one passing verification item. When SEC adds a threat, VER MUST add a scenario before
the next milestone.

`EN-VER-066` Security tests MUST run on production-lifecycle parts (SECURED) with production-signed
firmware, except where a test intrinsically needs another lifecycle state (RMA, TEST, PROVISIONING). Tests
run in test mode or TEST lifecycle do not count as release evidence for production behavior.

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
| SV-23 | Test-mode abuse | X3, X4 | Attempt to enable test mode / DFT features in SECURED without authorization; check sticky taint and zeroization (EN-VER-040/041) | SEC, P-SIL | EN-ARCH-014; SEC test-mode reqs (pending, OI-VER-08) | All attempts refused; taint visible |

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

### 16.2 Findings on landed sibling files (Draft 1 review, 2026-12-04; ARCH v0.2, IFC v0.5, PHY v0.1, L3 v0.1, TCP v0.1 partial, TLS v0.1, SEC draft)

Findings use IDs `TF-<MOD>-NN`. Each finding names the requirement, the problem, and the proposed fix.
The owners decide. Until resolved, the affected rows in Appendix A carry status `blocked-spec`, or a note.

**ARCH (00-architecture.md v0.2)**

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-ARCH-01 | EN-ARCH-004 | TR-10 | "Sustain full-duplex line rate" has no loss criterion, frame/record size mix, connection count, duration, or measurement method | "...measured per RFC 6349 with 1, 16, and `N_SOCK` connections for 60 s, the aggregate goodput MUST be >= 99% of the theoretical maximum for the MSS/record size in each direction simultaneously, with 0 frames dropped inside the device." VER maps it to PM-04/05/06 |
| TF-ARCH-02 | EN-ARCH-007 | TR-08 | "No block ... MAY leave reset" uses MAY in a prohibition | Change to "MUST NOT leave reset" |
| TF-ARCH-03 | EN-ARCH-013 | TR-08 | "No interface other than IF-11 MAY carry ... no CSR ... MAY expose" uses MAY in a prohibition | "MUST NOT carry / MUST NOT expose" |
| TF-ARCH-04 | EN-ARCH-010 | TR-02/TR-03 | "Without unbounded internal queuing" is not measurable | State the bound: e.g. "per-connection device-internal buffering MUST NOT exceed (SOCK pool quota + 1 max record) bytes"; plus an observable: the advertised rwnd reaches 0 within X ms of the host reader stalling |
| TF-ARCH-05 | Section 7.4 | TR-01 | "Every drop MUST be counted" has no requirement ID | Give it an ID (or fold it explicitly into EN-ARCH-008), and require a drop-reason code per drop point (DFT-08) |
| TF-ARCH-06 | EN-ARCH-014 vs SEC Section 9 | TR-06 | "Test mode" (a runtime DFT state, ARCH) and lifecycle state `TEST` (a factory state, SEC) are different concepts with confusable names. SEC does not yet define the runtime test-mode procedure that EN-ARCH-014 delegates to it | Rename one (e.g. "DFT mode") and have SEC define its entry protocol, scope (deterministic DRBG, ephemeral-key injection, error injection, time acceleration), and taint/zeroization behavior (OI-VER-08) |
| TF-ARCH-07 | EN-ARCH-012 | TR-02 | "Release all PBM buffers the block owned" is observable only with buffer accounting | Accept DFT-07 (per-owner PBM accounting snapshot) so the requirement is testable on silicon |

**IFC (01-interfaces.md v0.5)**

IFC is highly testable. Conventions EN-IFC-001..027 map directly to the common assertion set AC-01..AC-18
(Section 5.2.3), and Section 4.3 maps every VER provisional name to an IF ID. Findings:

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-IFC-01 | EN-IFC-016 | TR-08 | "No interface operation callable in ISR context MAY block" uses MAY in a prohibition | "MUST NOT block or allocate unboundedly" |
| TF-IFC-02 | EN-IFC-023 (SHOULD part) | TR-02 | Owners only SHOULD define assertion properties; without owner-approved properties, VER's assertion sets are interpretations | Make it MUST, or state that VER-authored assertion sets, reviewed by the owner, are normative (OI-VER-03) |
| TF-IFC-03 | IF-20 | TR-13 | "Lossy by design" makes the trace unusable as a silicon oracle | Add a test-mode lossless (backpressure) option and a shared timestamp base with IF-19 (OI-VER-07) |
| TF-IFC-04 | EN-IFC-017 | TR-03 | Each op must state a max latency, but the catalog entries do not yet give the values (OI-IFC-06 placeholders) | Owners fill the numbers in their files; VER's AC-05 uses them |
| TF-IFC-05 | IF-12, IF-17 "Test mode ... (VER ask)" | TR-11 | Test-mode behavior is noted but not specified (seed injection op, acceleration-factor op, gating) | Add IDL ops (e.g. `tm_seed`, `tm_time_scale`) gated by EN-ARCH-014, specified by CRY and PLT owners (OI-VER-08/09) |

**PHY (10-phy.md v0.1)**

PHY already provides verification hooks (Section 13), loopbacks/PRBS (EN-PHY-220..222), fault injection
(`PHY_FAULT_INJ`), counters, and VER name mappings. Findings:

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-PHY-01 | `FEAT_EEE`, EN-PHY-240..242 | TR-07 | Feature tag is not in the ARCH tag list | ARCH adds `EEE`, and PHY uses it (OI-VER-23) |
| TF-PHY-02 | EN-PHY-260 | TR-03 | "Any frame size from 64 to 9600 bytes": is 9600 required in non-`JUMBO` builds? | "64 to the build's maximum frame size (1522, or 9600 with `JUMBO`)" |
| TF-PHY-03 | EN-PHY-182 (`PHY_FAULT_INJ` gated by `DBG_EN`, MEM 13 Section 9) | TR-11/TR-14 | The relation between the platform `DBG_EN` and ARCH test mode (EN-ARCH-014) / SEC lifecycle is undefined, so SV-23 cannot state the expected gating on SECURED parts | MEM/SEC define `DBG_EN` as settable only in test mode (or authenticated debug unlock, EN-SEC-091). PHY then cites it |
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
| TF-TCP-05 | `TCP.MEM_POOL_BYTES` (TBD) | TR-03 | Shared pool size and pressure thresholds are TBD (OI-TCP-01), so the ST-03 stress oracle cannot be set | Give defaults pending MEM |
| TF-TCP-06 | Section 3 interfaces | TR-06 | Uses `tsi_*`, `udp_*`, `l3_*` names; IFC maps them to IF-04/IF-07 | Re-key to IF IDs |
| TF-TCP-07 | EN-TCP-061, EN-TCP-151 | TR-13 | "Keyed with a per-boot secret from SEC" / "MUST NOT be exposed" is only partly observable | Accept I + BLK monitor on IF-12, plus wire statistical tests (ISN/port unpredictability across reboots) |

**L3 (20-network-layer.md v0.1)**

The L3 file is highly testable: RFC trace tags on every requirement, state tables, parameter tables
with defaults, and IDs on SHOULD/MAY. Findings:

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-L3-01 | EN-L3-003 | TR-08 | Tagged MUST but is a definition (what a LIF is); no behavior to verify | Make it a definition (no ID), or reword: "L3 MUST keep addresses, neighbor entries, routes and DHCP/SLAAC state separately per LIF; state on one LIF MUST NOT affect another" (testable with `L3.LIF_MAX` > 1) |
| TF-L3-02 | EN-L3-106 / `L3.REASM_BYTES_MAX` | TR-03 | Bound is TBD; boundary tests cannot be written | Fix a default (the proposal of 32 KiB is fine) and a range |
| TF-L3-03 | EN-L3-062 | TR-02/TR-03 | "Unique within the maximum datagram lifetime" with MDL unspecified; uniqueness is unobservable without a bound | Define MDL (e.g. `L3.IPV4_MDL_S` default 120 s) and state the testable form: "no ID repeats for the same (src, dst, proto) within 65,535 consecutive DF=0 datagrams or MDL, whichever is first; IDs for two destinations are not correlated" |
| TF-L3-04 | EN-L3-500 | TR-02/TR-08 | "No L3 code path may allocate unbounded memory" (lowercase "may" in a normative sentence) can only be verified by analysis | Mark verification method A plus T (stress with each table at its bound); change "may" to "MUST NOT" |
| TF-L3-05 | EN-L3-530 | TR-02/TR-13 | "MUST come from the SEC CSPRNG" is not observable at the wire | Accept verification by I (code/RTL inspection) + BLK monitor on IF-12 `rng` call counts + statistical tests of IDs/ports on the wire; note this in the requirement |
| TF-L3-06 | EN-L3-561, EN-L3-501 | TR-09 | Events lack event codes and a delivery-latency bound | Reference MGT event IDs when MGT lands; add a bound (e.g. within 100 ms of the state change) |
| TF-L3-07 | All interfaces (Section 3) | TR-06 | Uses provisional interface names (`l3_deliver`, `l3_ctl_notify`) and module names (MEM, SEC RNG, "TCP/UDP engine") instead of IFC IF-03/04/05/06/12/16 and ARCH block names (NET, XPT, PBM, CRY) | Re-key to IFC IDs (OI-L3-02 already tracks this) |

**TLS (30-tls.md v0.1)**

| TF ID | Req | Checklist | Problem | Proposed fix |
|-------|-----|-----------|---------|--------------|
| TF-TLS-01 | Section 16 `TLS_MAX_SESSIONS` = 64 | TR-06 | Conflicts with ARCH `N_TLS` baseline 16 (A-ARCH-05) | Use `N_TLS` from ARCH; state limits as functions of build parameters |
| TF-TLS-02 | `FEAT_TLS12` | TR-06/TR-07 | Feature tag name differs from ARCH `TLS12` | Use `TLS12` |
| TF-TLS-03 | Section 15 (IF-TLS-TCP, IF-SOCK-TLS, IF-TLS-CE) | TR-06 | Interface names predate IFC; IFC defines IF-07 `xpt_svc`, IF-08 `tls_svc`, IF-09 `cry_job`, IF-10 `key_svc`, IF-12 `rng` | Re-key to IFC IDs (OI-TLS-10 tracks this) |
| TF-TLS-04 | EN-TLS-133 | TR-02 | "4 consecutive warnings without progress": "progress" undefined | Define progress (e.g. "receipt of a handshake message or >= 1 byte of application data") |
| TF-TLS-05 | EN-TLS-150 | TR-02 | "Enforce all limits deterministically" is ambiguous (deterministic in which sense?) | "...the (N+1)th concurrent request for any limited resource MUST fail with EN_TLS_ERR_RESOURCE, and established sessions' goodput MUST NOT drop by more than 10% during the rejection" |
| TF-TLS-06 | RFC 8448 replay (EN-TLS-160/161 spirit; VER EN-VER-029) | TR-11/TR-13 | Byte-exact replay of RFC 8448 needs a deterministic DRBG and injected ephemeral keys. TLS/SEC define key logging only in lifecycle TEST (EN-TLS-062) and forbid other PRNGs (EN-SEC-026) | SEC/TLS to accept DFT-05 as a test-mode feature, or VER verifies RFC 8448 only at BLK against the firmware model with hooks (weaker) |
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
| TF-SEC-07 | Test mode (EN-ARCH-014) | TR-11 | SEC has no runtime test-mode definition (see TF-ARCH-06); DFT-03, DFT-05, DFT-06 depend on it | Add a section defining test-mode entry (authenticated), permitted features, zeroization on entry, sticky taint, attestation reflection |
| TF-SEC-08 | EN-SEC-121 | TR-13 | Requires raw TRNG data access for SP 800-90B assessment; the access path and its lifecycle gating are not defined | Define the raw-noise access path (TEST lifecycle only) and its output format |
| TF-SEC-09 | EN-SEC-072 | TR-02 | "Signed test image (debug features, key logging)": the image type and its markers are not defined, so a test cannot check that it is refused in SECURED | Define the image-type field value for test images in the Section 10.2 header and the refusal behavior |
| TF-SEC-10 | Section 12 timing note | TR-08 | "Must not differ observably" uses lowercase "must", without an ID | Either drop it (covered by EN-SEC-100, as the text says) or give it an ID with the Section 15.3 criteria |

### 16.3 Modules not yet reviewed

MAC, HIF, MEM, REG, API, and MGT had not landed at the end of this draft, and TCP was partial. Each will be
reviewed against Section 16.1 when it lands or is complete. Findings will be appended here and sent to
the owners (OI-VER-01, OI-VER-28).

---

## Appendix A. Conformance matrix: traced rows for landed modules

Generated by the VER tracer (EN-VER-051) from the sibling files as they stood at the end of this draft. Columns are
a rendered subset of Section 12.2. `spec_rev` is the working-tree state of 2026-12-04 (not yet committed),
`platforms` defaults per level (Section 4.4), and `evidence` is empty until tests run. Summaries are paraphrases
truncated for width; the owning file is authoritative. Test IDs follow Section 13.1: the primary test number
mirrors the requirement number. Status `planned` means the verification item is identified; see Section 12.3.
`MUST NOT*` = written with MAY in a prohibition; traced as MUST NOT pending the owner fix (TR-08). TCP IDs referenced
but not yet defined in the partial TCP file (EN-TCP-420, 500, 501, 530, 560) are not listed (OI-VER-28).

### A.1 Summary

| Module | Rows traced | MUST-class | blocked-spec | blocked-dft | untraced |
|---|---|---|---|---|---|
| ARCH | 14 | 14 | 2 | 1 | 0 |
| IFC | 27 | 27 | 1 | 0 | 0 |
| PHY | 62 | 53 | 0 | 0 | 0 |
| L3 | 179 | 164 | 3 | 0 | 0 |
| TCP | 81 | 73 | 2 | 0 | 0 |
| TLS | 93 | 93 | 2 | 0 | 0 |
| SEC | 76 | 76 | 3 | 1 | 0 |

### A.2 ARCH (00-architecture.md)

| req_id | block | kw | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|
| EN-ARCH-001 | system | MUST | Every optional feature MUST be identified by a feature tag. A build configuration is the set of | I | STA | VI-ARCH-0001 | planned |
| EN-ARCH-002 | system | MUST | The device MUST be composed of exactly the blocks in the table below. A block MUST communicate with | I, T | STA, DEV | VI-ARCH-0002, VT-DEV-ARCH-0002 | planned |
| EN-ARCH-003 | system | MUST | Every block MUST behave identically at its IFC interfaces regardless of whether it is realized in RTL, | T | BLK, DEV | VT-BLK-ARCH-0003, VT-DEV-ARCH-0003 | planned |
| EN-ARCH-004 | system | MUST | The fast path MUST sustain full-duplex line rate (1 Gb/s baseline; 10 Gb/s with 10G) for plain TCP | T | PERF | VT-PERF-ARCH-0004 | blocked-spec (TF-ARCH-01) |
| EN-ARCH-005 | system | MUST | Packets that the fast path does not handle (exceptions: unknown protocol, IP options requiring | T | DEV, CONF | VT-DEV-ARCH-0005, VT-CONF-ARCH-0005 | planned |
| EN-ARCH-006 | system | MUST NOT | Payload data MUST NOT be copied between PBM buffers on the data path except where a transformation | I, T | STA, DEV | VI-ARCH-0006, VT-DEV-ARCH-0006 | planned |
| EN-ARCH-007 | system | MUST NOT* | No block other than BOOT, PLT and the CRY/KEY services it uses MAY leave reset before BOOT has authenticated | T | DEV, SEC | VT-DEV-ARCH-0007, VT-SEC-ARCH-0007 | planned; wording TF-ARCH-02 |
| EN-ARCH-008 | system | MUST | Every detected hardware or firmware error MUST be either returned as a transaction status, delivered as a | T | DEV, FI | VT-DEV-ARCH-0008, VT-FI-ARCH-0008 | planned |
| EN-ARCH-009 | system | MUST | PBM MUST guarantee a reserved CTRL pool such that exhaustion of RX_INGRESS, TX or SOCK pools cannot prevent | T | BLK, FI | VT-BLK-ARCH-0009, VT-FI-ARCH-0009 | planned |
| EN-ARCH-010 | system | MUST | Backpressure MUST propagate end to end without unbounded internal queuing: a slow host reader MUST result in a | T | DEV, PERF | VT-DEV-ARCH-0010, VT-PERF-ARCH-0010 | blocked-spec (TF-ARCH-04) |
| EN-ARCH-011 | system | MUST | Every clock-domain crossing MUST occur inside a block or at an IFC interface whose binding declares the | A | STA | VA-ARCH-0011 | planned |
| EN-ARCH-012 | system | MUST | Every reset MUST leave all interfaces of the reset block in their defined idle state (IFC 01 Section 3.9) | T | BLK, DEV, FI | VT-BLK-ARCH-0012, VT-DEV-ARCH-0012, VT-FI-ARCH-0012 | blocked-dft (DFT-07) on P-SIL |
| EN-ARCH-013 | system | MUST NOT* | No interface other than IF-11 MAY carry secret key bytes, and no CSR readable by the host or the control... | I, T | STA, SEC | VI-ARCH-0013, VT-SEC-ARCH-0013 | planned; wording TF-ARCH-03 |
| EN-ARCH-014 | system | MUST | Test mode MUST be unavailable in production lifecycle state unless enabled by an authenticated BOOT/SEC... | T | SEC, PSI | VT-SEC-ARCH-0014, VT-PSI-ARCH-0014 | planned; TF-ARCH-06 |

### A.3 IFC (01-interfaces.md)

| req_id | block | kw | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|
| EN-IFC-001 | system | MUST NOT | A block MUST NOT exchange information with another block except through an interface in Section 4. | I, T | STA, DEV | VI-IFC-0001, VT-DEV-IFC-0001 | planned |
| EN-IFC-002 | system | MUST | Every interface MUST have exactly one owner block (and thus one owner role). The owner is assigned by | I | STA | VI-IFC-0002 | planned |
| EN-IFC-003 | system | MUST | The owner MUST specify the interface in detail in its module file (field encodings, widths, timing, | I | STA | VI-IFC-0003 | planned |
| EN-IFC-004 | system | MUST | A binding that crosses clock domains MUST declare the crossing (source and destination clock) in the | A | STA | VA-IFC-0004 | planned |
| EN-IFC-005 | system | MUST | The same transaction-level IDL MUST be used for all bindings of an interface, so that VER monitors and | I, T | STA, BLK | VI-IFC-0005, VT-BLK-IFC-0005 | planned |
| EN-IFC-006 | system | MUST | When an IDL struct is serialized to memory (RING, FW_MSG, host-visible) it MUST be packed in field order, | I, T | STA, BLK | VI-IFC-0006, VT-BLK-IFC-0006 | planned |
| EN-IFC-007 | system | MUST | Handles MUST carry a generation field; a block receiving a handle whose generation does not match the | T | BLK, DEV | VT-BLK-IFC-0007, VT-DEV-IFC-0007 | planned |
| EN-IFC-008 | system | MUST | A BufChain has exactly one owner at a time. Passing a BufChain in a stream/post/op argument transfers | T | BLK, DEV | VT-BLK-IFC-0008, VT-DEV-IFC-0008 | planned |
| EN-IFC-009 | system | MUST | A block that must keep data after passing it (e.g. XPT retransmit queue, MAC TX until transmitted) MUST | T | BLK, DEV | VT-BLK-IFC-0009, VT-DEV-IFC-0009 | planned |
| EN-IFC-010 | system | MUST | Shared (refcount > 1) buffers are read-only. A block that must modify shared data MUST copy first and the | T | BLK, DEV | VT-BLK-IFC-0010, VT-DEV-IFC-0010 | planned |
| EN-IFC-011 | system | MUST | When a request fails, ownership of any BufChain passed in the request returns to the requester with the | T | BLK, DEV | VT-BLK-IFC-0011, VT-DEV-IFC-0011 | planned |
| EN-IFC-012 | system | MUST | Every op MUST complete with exactly one response, including on abort or reset (ST_ABORTED). | T | BLK, DEV | VT-BLK-IFC-0012, VT-DEV-IFC-0012 | planned |
| EN-IFC-013 | system | MUST NOT | A consumer receiving a poisoned element MUST NOT deliver its data to the host or the network and MUST... | T | BLK, DEV | VT-BLK-IFC-0013, VT-DEV-IFC-0013 | planned |
| EN-IFC-014 | system | MUST | Every interface protocol violation detected by a block (bad handle, credit overrun, malformed descriptor)... | T | BLK, DEV | VT-BLK-IFC-0014, VT-DEV-IFC-0014 | planned |
| EN-IFC-015 | system | MUST NOT | Status codes MUST be mapped to host-visible errors only by SCE/REG/API; internal codes MUST NOT appear | T | HDRV | VT-HDRV-IFC-0015 | planned |
| EN-IFC-016 | system | MUST NOT* | No interface operation callable in ISR context MAY block or allocate unboundedly. Events to firmware are... | A, T | STA, BLK | VA-IFC-0016, VT-BLK-IFC-0016 | planned; wording TF-IFC-01 |
| EN-IFC-017 | system | MUST NOT | Every op MUST state a maximum response latency or "unbounded with timeout via IF-17"; requesters MUST NOT... | T | BLK, DEV | VT-BLK-IFC-0017, VT-DEV-IFC-0017 | blocked-spec (TF-IFC-04) |
| EN-IFC-018 | system | MUST NOT | Every stream, post and op request channel MUST be credit-flow-controlled. A producer MUST NOT send without... | T | BLK, DEV | VT-BLK-IFC-0018, VT-DEV-IFC-0018 | planned |
| EN-IFC-019 | system | MUST | Channels are FIFO. Per-ConnId/SessId/SockId ordering MUST be preserved across all interfaces on the data... | T | BLK, DEV | VT-BLK-IFC-0019, VT-DEV-IFC-0019 | planned |
| EN-IFC-020 | system | MUST NOT | Backpressure on one connection MUST NOT block other connections sharing a channel (no head-of-line... | T | BLK, DEV | VT-BLK-IFC-0020, VT-DEV-IFC-0020 | planned |
| EN-IFC-021 | system | MUST | On reset of either endpoint, the surviving endpoint MUST complete outstanding ops with ST_ABORTED, reclaim... | T | BLK, DEV | VT-BLK-IFC-0021, VT-DEV-IFC-0021 | planned |
| EN-IFC-022 | system | MUST | Every interface MUST have a link-up handshake (hello with version, or reset-release for HW_STREAM) before... | T | BLK, DEV | VT-BLK-IFC-0022, VT-DEV-IFC-0022 | planned |
| EN-IFC-023 | system | MUST | Every interface MUST be observable at the transaction level by a passive monitor (VER) without changing | T | BLK, DEV | VT-BLK-IFC-0023, VT-DEV-IFC-0023 | planned |
| EN-IFC-024 | system | MUST | FW_MSG and RING interfaces MUST exchange versions in hello; on major mismatch both sides MUST refuse to... | T | BLK, DEV | VT-BLK-IFC-0024, VT-DEV-IFC-0024 | planned |
| EN-IFC-025 | system | MUST NOT | IF-11 MUST NOT be connected to IF-20 trace or any debug path in production lifecycle state; VER monitors... | T | SEC, PSI | VT-SEC-IFC-0025, VT-PSI-IFC-0025 | planned; pre-silicon only (OI-VER-27) |
| EN-IFC-026 | system | MUST NOT | Trace MUST be disabled in production lifecycle state unless enabled by an authenticated SEC procedure, and... | T | SEC, PSI | VT-SEC-IFC-0026, VT-PSI-IFC-0026 | planned |
| EN-IFC-027 | system | MUST | Internal device events destined for firmware MUST use IF-26, not IF-23; IF-23 is reserved for... | T | BLK | VT-BLK-IFC-0027 | planned |

### A.4 PHY (10-phy.md)

| req_id | block | kw | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|
| EN-PHY-001 | PHY | MUST | Every build MUST support 1000 Mb/s full-duplex operation. | I, T | BLK | VT-BLK-PHY-0001 | planned |
| EN-PHY-002 | PHY | MUST | The 1G_RGMII and 1G_SGMII builds MUST also support 100 Mb/s and 10 Mb/s full-duplex operation through the... | I, T | BLK | VT-BLK-PHY-0002 | planned |
| EN-PHY-003 | PHY | MUST | The 10G build MUST support 10GBASE-R (802.3 cl.49) at 10.3125 Gbaud and MUST also support SGMII/1000BASE-X... | I, T | BLK | VT-BLK-PHY-0003 | planned |
| EN-PHY-004 | PHY | SHOULD | The 10G build SHOULD support USXGMII single-port (10G/5G/2.5G/1G/100M) to an external multi-rate PHY. | I, T | BLK | VT-BLK-PHY-0004 | planned |
| EN-PHY-005 | PHY | MUST | Only full-duplex operation is supported. The PHY MUST advertise full-duplex abilities only and, if... | I, T | BLK | VT-BLK-PHY-0005 | planned |
| EN-PHY-006 | PHY | MUST | One network port per device in v1. All PHY state, registers and interfaces are per port and are written... | I, T | BLK | VT-BLK-PHY-0006 | planned |
| EN-PHY-030 | PHY | MUST | The PHY MUST present received data to the MAC with a frame start /S/ only in lane 0 or lane 4, and MUST... | T | BLK | VT-BLK-PHY-0030 | planned |
| EN-PHY-031 | PHY | MUST | The PHY MUST translate a GMII/RGMII/SGMII receive frame (preamble octets 0x55 then SFD 0xD5) into the... | T | BLK | VT-BLK-PHY-0031 | planned |
| EN-PHY-032 | PHY | MUST | A GMII RX_ER during a frame, an 8b/10b code-group or disparity error, or a 64b/66b invalid block MUST be... | T | BLK | VT-BLK-PHY-0032 | planned |
| EN-PHY-033 | PHY | MUST | In 10GBASE-R and USXGMII modes the PHY MUST pass Local Fault / Remote Fault sequence ordered sets to the... | T | BLK | VT-BLK-PHY-0033 | planned |
| EN-PHY-034 | PHY | MUST | The sideband signals MUST change only while the datapath is idle or in fault, and speed/pause_*_en/eee_en... | T | BLK | VT-BLK-PHY-0034 | planned |
| EN-PHY-035 | PHY | MUST | The PHY MUST deassert tx_ce (hold the MAC) for no more than 1 cycle in 8 more than the line rate requires,... | T | BLK | VT-BLK-PHY-0035 | planned |
| EN-PHY-036 | PHY | MUST | All PHY configuration, status, MDIO and test functions MUST be reachable through block CSRs (§8) so that... | T | BLK | VT-BLK-PHY-0036 | planned |
| EN-PHY-060 | PHY | MUST | The RGMII adapter MUST implement RGMII v2.0 timing at 125 MHz (1G, DDR 4-bit), 25 MHz (100M, SDR nibbles... | T | BLK, PSI | VT-BLK-PHY-0060, VT-PSI-PHY-0060 | planned |
| EN-PHY-061 | PHY | MUST | The adapter MUST provide a programmable internal TX clock delay (PHY_CTRL.RGMII_TXID, 0 or 2.0 ns nominal,... | T | BLK, PSI | VT-BLK-PHY-0061, VT-PSI-PHY-0061 | planned |
| EN-PHY-062 | PHY | SHOULD | The adapter SHOULD decode RGMII in-band status (link, speed, duplex sent during inter-frame) and expose it... | T | BLK, PSI | VT-BLK-PHY-0062, VT-PSI-PHY-0062 | planned |
| EN-PHY-063 | PHY | MUST | The RX path MUST cross from RGMII_RXC (or recovered clock) into clk_rx through an asynchronous FIFO of at... | T | BLK, PSI | VT-BLK-PHY-0063, VT-PSI-PHY-0063 | planned |
| EN-PHY-064 | PHY | MUST | The PCS MUST implement 802.3 cl.36 8b/10b encode/decode, running disparity, comma detection and the cl.36... | T | BLK, PSI | VT-BLK-PHY-0064, VT-PSI-PHY-0064 | planned |
| EN-PHY-065 | PHY | MUST | In SGMII mode at 100M/10M the PCS MUST replicate each octet 10x/100x on transmit and decimate on receive,... | T | BLK, PSI | VT-BLK-PHY-0065, VT-PSI-PHY-0065 | planned |
| EN-PHY-066 | PHY | MUST | The PCS MUST perform clock-rate compensation by inserting/deleting /I2/ ordered sets in the receive... | T | BLK, PSI | VT-BLK-PHY-0066, VT-PSI-PHY-0066 | planned |
| EN-PHY-067 | PHY | MUST | The 10GBASE-R PCS MUST implement 64b/66b encoding of all cl.49 block types, the self-synchronizing... | T | BLK, PSI | VT-BLK-PHY-0067, VT-PSI-PHY-0067 | planned |
| EN-PHY-068 | PHY | MUST | The PCS MUST include a 66:64 gearbox between the 161.13 MHz x 64-bit PMA interface and the 156.25 MHz... | T | BLK, PSI | VT-BLK-PHY-0068, VT-PSI-PHY-0068 | planned |
| EN-PHY-069 | PHY | MUST | The PCS MUST count errored blocks (PCS_ERRBLK_CNT) and BER events (PCS_BER_CNT) per 802.3 cl.45 registers... | T | BLK, PSI | VT-BLK-PHY-0069, VT-PSI-PHY-0069 | planned |
| EN-PHY-070 | PHY | SHOULD | USXGMII mode SHOULD support 10G/5G/2.5G/1G/100M by symbol replication (1x/2x/4x/10x/100x) over 10GBASE-R... | T | BLK, PSI | VT-BLK-PHY-0070, VT-PSI-PHY-0070 | planned |
| EN-PHY-071 | PHY | MAY | cl.74 BASE-R FEC MAY be implemented (FEAT_FEC, default absent). | T | BLK, PSI | VT-BLK-PHY-0071, VT-PSI-PHY-0071 | planned |
| EN-PHY-072 | PHY | MUST | The SerDes MUST support 1.25 Gbaud (SGMII/1000BASE-X) and, in the 10G build, 10.3125 Gbaud, from one... | T | BLK, PSI | VT-BLK-PHY-0072, VT-PSI-PHY-0072 | planned |
| EN-PHY-073 | PHY | MUST | TX and RX polarity inversion MUST be independently programmable (SERDES_CTRL.TX_POL, RX_POL) to absorb... | T | BLK, PSI | VT-BLK-PHY-0073, VT-PSI-PHY-0073 | planned |
| EN-PHY-074 | PHY | MUST | The SerDes MUST report CDR lock and signal-detect in PHY_STATUS and MUST hold the PCS in reset (forcing... | T | BLK, PSI | VT-BLK-PHY-0074, VT-PSI-PHY-0074 | planned |
| EN-PHY-075 | PHY | SHOULD | TX amplitude and pre/post-cursor emphasis SHOULD be programmable from at least 4 presets... | T | BLK, PSI | VT-BLK-PHY-0075, VT-PSI-PHY-0075 | planned |
| EN-PHY-100 | PHY | MUST | When PHY_CTRL.AN_EN=1, the PHY MUST run the AN protocol of the active mode as in the table above and MUST... | T | BLK, CONF | VT-BLK-PHY-0100, VT-CONF-PHY-0100 | planned |
| EN-PHY-101 | PHY | MUST | The PHY MUST resolve pause per 802.3 Table 28B-3 from local AN_ADV.PAUSE/ASM_DIR and the partner's... | T | BLK, CONF | VT-BLK-PHY-0101, VT-CONF-PHY-0101 | planned |
| EN-PHY-102 | PHY | MUST | If AN does not complete within LINK_TIMER.AN_TIMEOUT_MS (default 3000 ms), the PHY MUST raise AN_FAIL,... | T | BLK, CONF | VT-BLK-PHY-0102, VT-CONF-PHY-0102 | planned |
| EN-PHY-103 | PHY | MUST | Writing PHY_CTRL.AN_RESTART=1 (self-clearing) MUST restart AN and force the LSM to LS_AN within 1 µs. | T | BLK, CONF | VT-BLK-PHY-0103, VT-CONF-PHY-0103 | planned |
| EN-PHY-104 | PHY | MUST | For an external BASE-T PHY, the PHY block MUST NOT write PHY registers on its own except the auto-poll... | T | BLK, CONF | VT-BLK-PHY-0104, VT-CONF-PHY-0104 | planned |
| EN-PHY-130 | PHY | MUST | The LSM MUST implement the states, codes, entry actions and transitions of the table above and MUST expose... | T | BLK, DEV | VT-BLK-PHY-0130, VT-DEV-PHY-0130 | planned |
| EN-PHY-131 | PHY | MUST | On leaving reset the PHY MUST assert PHY_RST_N low for PHY_RST_CFG.ASSERT_MS (default 10 ms, range 1-255)... | T | BLK, DEV | VT-BLK-PHY-0131, VT-DEV-PHY-0131 | planned |
| EN-PHY-132 | PHY | MUST | Link loss MUST be signalled to the MAC (link_up falling) within 1 µs of link_ok going false for... | T | BLK, DEV | VT-BLK-PHY-0132, VT-DEV-PHY-0132 | planned |
| EN-PHY-133 | PHY | MUST | link_up MUST NOT rise until link_ok has been continuously true for LINK_TIMER.UP_DEBOUNCE_MS. | T | BLK, DEV | VT-BLK-PHY-0133, VT-DEV-PHY-0133 | planned |
| EN-PHY-134 | PHY | MUST | The PHY MUST count link-down transitions (LINK_DOWN_CNT, saturating 32-bit) and expose link_epoch. | T | BLK, DEV | VT-BLK-PHY-0134, VT-DEV-PHY-0134 | planned |
| EN-PHY-135 | PHY | SHOULD | The PHY SHOULD provide link-flap damping: if more than FLAP_CFG.MAX UP->DOWN transitions occur in... | T | BLK, DEV | VT-BLK-PHY-0135, VT-DEV-PHY-0135 | planned |
| EN-PHY-160 | PHY | MUST | The MDIO master MUST generate cl.22 and cl.45 frames exactly as tabulated, MSB first, with MDIO changing... | T | BLK | VT-BLK-PHY-0160 | planned |
| EN-PHY-161 | PHY | MUST | MDC frequency MUST be f_core / (2 x (MDIO_CFG.MDC_DIV + 1)); reset default MUST give <= 2.5 MHz... | T | BLK | VT-BLK-PHY-0161 | planned |
| EN-PHY-162 | PHY | MUST | A read whose second turnaround bit is sampled '1' (no PHY drove '0') MUST complete with... | T | BLK | VT-BLK-PHY-0162 | planned |
| EN-PHY-163 | PHY | MUST | The auto-poll engine, when MDIO_CFG.AUTOPOLL_EN=1, MUST read up to two configured registers of PHY... | T | BLK | VT-BLK-PHY-0163 | planned |
| EN-PHY-164 | PHY | MUST | A firmware-initiated MDIO operation MUST wait for an in-progress auto-poll frame to finish and MUST then... | T | BLK | VT-BLK-PHY-0164 | planned |
| EN-PHY-165 | PHY | MUST | When PHY_INT_N is asserted and PHY_INT_MASK.EXT_INT=1, the PHY MUST raise cause EXT_INT and, if auto-poll... | T | BLK | VT-BLK-PHY-0165 | planned |
| EN-PHY-166 | PHY | MAY | Preamble suppression (MDIO_CFG.PREAMBLE_SUPPRESS) MAY be enabled for PHYs that support it. | T | BLK | VT-BLK-PHY-0166 | planned |
| EN-PHY-180 | PHY | MUST | The PHY MUST implement the registers above with the stated offsets, fields, access types and reset values;... | T | BLK | VT-BLK-PHY-0180 | planned |
| EN-PHY-181 | PHY | MUST | PHY_INT_STATUS causes MUST be set on the event edge regardless of mask, and phy_irq MUST be the OR of... | T | BLK | VT-BLK-PHY-0181 | planned |
| EN-PHY-182 | PHY | MUST | PHY_FAULT_INJ MUST have no effect unless the platform debug enable DBG_EN is set (13 §9), so a production... | T | BLK | VT-BLK-PHY-0182 | planned |
| EN-PHY-220 | PHY | MUST | The PHY MUST implement loopback modes 1-3 in builds with a SerDes and mode 1 (adapter-level) in the RGMII... | T | BLK, PSI | VT-BLK-PHY-0220, VT-PSI-PHY-0220 | planned |
| EN-PHY-221 | PHY | MUST | The PRBS generator and checker MUST support PRBS7, PRBS9, PRBS15, PRBS23, PRBS31 and the cl.49... | T | BLK, PSI | VT-BLK-PHY-0221, VT-PSI-PHY-0221 | planned |
| EN-PHY-222 | PHY | MUST | Changing loopback mode MUST drive the LSM through LS_DOWN (link drop visible to MAC) so that no frame is... | T | BLK, PSI | VT-BLK-PHY-0222, VT-PSI-PHY-0222 | planned |
| EN-PHY-240 | PHY | MAY | The PHY MAY support 802.3az LPI for 1000BASE-X/SGMII (via external PHY), and 10GBASE-R (cl.49 LPI).... | T | BLK | VT-BLK-PHY-0240 | planned |
| EN-PHY-241 | PHY | MUST | When FEAT_EEE is absent or PHY_CTRL.EEE_EN=0, the PHY MUST drive eee_en=0 and MUST translate any received... | T | BLK | VT-BLK-PHY-0241 | planned |
| EN-PHY-242 | PHY | MUST | When EEE is active, the PHY MUST honour MAC LPI assert/deassert on IF-01 (XGMII /LI/ encoding) and MUST... | T | BLK | VT-BLK-PHY-0242 | planned |
| EN-PHY-260 | PHY | MUST | The PHY datapath MUST sustain 100 % line rate in both directions simultaneously at every supported speed... | T | BLK, PERF | VT-BLK-PHY-0260, VT-PERF-PHY-0260 | planned; TF-PHY-02 |
| EN-PHY-261 | PHY | SHOULD | The PHY SHOULD meet the latency targets of the table above. | T | BLK, PERF | VT-BLK-PHY-0261, VT-PERF-PHY-0261 | planned |
| EN-PHY-262 | PHY | MUST | All PHY-internal clock-domain crossings MUST follow the CDC rules of 13 §6.3 and MUST be listed in the PHY... | A | STA | VA-PHY-0262 | planned |
| EN-PHY-280 | PHY | MUST | The PHY MUST never deliver a frame to the MAC that contained a detected line error without an /E/ marking... | T | BLK, FI | VT-BLK-PHY-0280, VT-FI-PHY-0280 | planned |
| EN-PHY-281 | PHY | MUST | On SFP_TX_FAULT assertion the PHY MUST assert SFP_TX_DISABLE within 10 µs and keep it asserted until... | T | BLK, FI | VT-BLK-PHY-0281, VT-FI-PHY-0281 | planned |
| EN-PHY-282 | PHY | MUST | A rst_link_n assertion MUST return the datapath, PCS and LSM to LS_RESET within 1 µs and MUST NOT reset... | T | BLK, FI | VT-BLK-PHY-0282, VT-FI-PHY-0282 | planned |

### A.5 L3 (20-network-layer.md)

| req_id | block | kw | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|
| EN-L3-001 | NET | MUST | L3 MUST behave as a host per RFC 1122 and RFC 8504 and MUST NOT forward datagrams that are not addressed... | T | BLK, CONF | VT-BLK-L3-0001, VT-CONF-L3-0001 | planned |
| EN-L3-002 | NET | MUST | L3 MUST support IPv4 and IPv6 simultaneously (dual stack) on every logical interface, with each family... | T | BLK, CONF | VT-BLK-L3-0002, VT-CONF-L3-0002 | planned |
| EN-L3-003 | NET | MUST | A "logical interface" (LIF) is one (port, VLAN) pair delivered by MAC. All per-interface state in this... | T | BLK, CONF | VT-BLK-L3-0003, VT-CONF-L3-0003 | blocked-spec (TF-L3-01) |
| EN-L3-010 | NET | MUST | NET MUST keep IF-03 rx ready asserted at line rate in steady state; frames NET cannot process for lack of... | T | BLK, CONF | VT-BLK-L3-0010, VT-CONF-L3-0010 | planned |
| EN-L3-011 | NET | MUST | NET MUST demultiplex RxFrameDesc by ethertype: 0x0800 IPv4 (§4), 0x86DD IPv6 (§6), 0x0806 ARP (§7.3);... | T | BLK, CONF | VT-BLK-L3-0011, VT-CONF-L3-0011 | planned |
| EN-L3-012 | NET | MUST | NET MUST send ARP, ND, MLD/IGMP, ICMP and DHCP frames on the IF-03 ctrl TX queue and transport-originated... | T | BLK, CONF | VT-BLK-L3-0012, VT-CONF-L3-0012 | planned |
| EN-L3-004 | NET | MUST | NET MUST maintain a reference count per multicast MAC address per LIF and call IF-03 filter_set/filter_clr... | T | BLK, CONF | VT-BLK-L3-0004, VT-CONF-L3-0004 | planned |
| EN-L3-005 | NET | MUST | On IF-03 link_event(DOWN), NET MUST stop transmitting on that LIF and mark all its neighbor entries STALE;... | T | BLK, CONF | VT-BLK-L3-0005, VT-CONF-L3-0005 | planned |
| EN-L3-013 | NET | MUST | NET MUST set TxFrameDesc.flags checksum-offload only for checksums NET or XPT delegates and MUST set... | T | BLK, CONF | VT-BLK-L3-0013, VT-CONF-L3-0013 | planned |
| EN-L3-020 | NET | MUST | NET MUST deliver to XPT on IF-04 rx only TCP (6) and UDP (17) datagrams that passed L3 validation, with... | T | BLK, CONF | VT-BLK-L3-0020, VT-CONF-L3-0020 | planned |
| EN-L3-006 | NET | MUST | An IF-04 tx descriptor for an IPv6 destination, or an IPv4 destination with df set, whose datagram exceeds... | T | BLK, CONF | VT-BLK-L3-0006, VT-CONF-L3-0006 | planned |
| EN-L3-007 | NET | MUST | If neighbor resolution is pending, NET MUST hold the datagram in the neighbor entry's bounded hold queue... | T | BLK, CONF | VT-BLK-L3-0007, VT-CONF-L3-0007 | planned |
| EN-L3-008 | NET | MUST | NET MUST honour the traffic class, ECN, hop limit and flow label supplied by XPT in L4TxDesc (0 = NET... | T | BLK, CONF | VT-BLK-L3-0008, VT-CONF-L3-0008 | planned |
| EN-L3-009 | NET | MUST | NET MUST deliver ICMP errors that quote a TCP or UDP datagram sent by this host as IF-04 icmp_ind,... | T | BLK, CONF | VT-BLK-L3-0009, VT-CONF-L3-0009 | planned |
| EN-L3-021 | NET | MUST | IF-04 route_query MUST return within a bounded latency (ctx any, RTL lookup <= 1 us target, TBD with HW)... | T | BLK, CONF | VT-BLK-L3-0021, VT-CONF-L3-0021 | planned |
| EN-L3-022 | NET | MUST | NET MUST raise IF-04 addr_event for every address state change that affects XPT (ADDED when usable,... | T | BLK, CONF | VT-BLK-L3-0022, VT-CONF-L3-0022 | planned |
| EN-L3-023 | NET | MUST | IF-04 nbr_confirm MUST be accepted at any rate and coalesced by NET (EN-TCP-004 rate-limits on the... | T | BLK, CONF | VT-BLK-L3-0023, VT-CONF-L3-0023 | planned |
| EN-L3-024 | NET | MUST | TX descriptors with ctrl_class (ACK, RST, SYN-ACK from XPT) MUST NOT be blocked by data class backlog. | T | BLK, CONF | VT-BLK-L3-0024, VT-CONF-L3-0024 | planned |
| EN-L3-025 | NET | MUST | IF-05 resolve MUST complete with exactly one response per request (including cancel, which completes the... | T | BLK, CONF | VT-BLK-L3-0025, VT-CONF-L3-0025 | planned |
| EN-L3-026 | NET | MUST | IF-06 addr_change MUST report tentative, preferred, deprecated, dad_failed and lease_lost transitions for... | T | BLK, CONF | VT-BLK-L3-0026, VT-CONF-L3-0026 | planned |
| EN-L3-027 | NET | MUST | NET MUST NOT require more than L3.TMR_MAX concurrently armed IF-17 timers; per-object timers (neighbor... | T | BLK, CONF | VT-BLK-L3-0027, VT-CONF-L3-0027 | planned |
| EN-L3-028 | NET | MUST | NET MUST emit IF-20 trace records for transactions on the interfaces it owns and MUST NOT include payload... | T | BLK, CONF | VT-BLK-L3-0028, VT-CONF-L3-0028 | planned |
| EN-L3-029 | NET | MUST | On IF-21 quiesce_req, NET MUST stop accepting IF-04 tx and IF-05/06 ops (completing outstanding ones with... | T | BLK, CONF | VT-BLK-L3-0029, VT-CONF-L3-0029 | planned |
| EN-L3-050 | NET | MUST | L3 MUST validate version, IHL, header checksum and total length of every IPv4 datagram and silently... | T | BLK, CONF | VT-BLK-L3-0050, VT-CONF-L3-0050 | planned |
| EN-L3-051 | NET | MUST | L3 MUST accept datagrams addressed to: any of its IPv4 unicast addresses on the receiving LIF (strong host... | T | BLK, CONF | VT-BLK-L3-0051, VT-CONF-L3-0051 | planned |
| EN-L3-052 | NET | MUST | Datagrams whose protocol number is unsupported and whose destination is unicast MUST elicit ICMP... | T | BLK, CONF | VT-BLK-L3-0052, VT-CONF-L3-0052 | planned |
| EN-L3-053 | NET | MUST | L3 MUST NOT discard a datagram solely because its TTL is 0 or 1 when it is addressed to this host. | T | BLK, CONF | VT-BLK-L3-0053, VT-CONF-L3-0053 | planned |
| EN-L3-054 | NET | MUST | L3 MUST ignore the TOS field on receive except to pass it (with ECN bits) to transport. | T | BLK, CONF | VT-BLK-L3-0054, VT-CONF-L3-0054 | planned |
| EN-L3-055 | NET | MUST | L3 MUST silently discard datagrams whose source address is 0.0.0.0 (except DHCP/IGMP cases explicitly... | T | BLK, CONF | VT-BLK-L3-0055, VT-CONF-L3-0055 | planned |
| EN-L3-060 | NET | MUST | L3 MUST set IPv4 Version=4, IHL, Total Length, Identification, flags, TTL, Protocol, header checksum, and... | T | BLK, CONF | VT-BLK-L3-0060, VT-CONF-L3-0060 | planned |
| EN-L3-061 | NET | MUST | Default TTL MUST be configurable (L3.IPV4_TTL, default 64) and MUST NOT be 0. | T | BLK, CONF | VT-BLK-L3-0061, VT-CONF-L3-0061 | planned |
| EN-L3-062 | NET | MUST | The Identification field MUST be unique for (src, dst, protocol) within the maximum datagram lifetime for... | T | BLK, CONF | VT-BLK-L3-0062, VT-CONF-L3-0062 | blocked-spec (TF-L3-03) |
| EN-L3-063 | NET | MUST | L3 MUST set DF=1 for all TCP segments (PMTUD, EN-L3-320) and for UDP datagrams whose socket requests DF;... | T | BLK, CONF | VT-BLK-L3-0063, VT-CONF-L3-0063 | planned |
| EN-L3-064 | NET | MUST | The source address of an outgoing datagram MUST be one of the host's addresses on the outgoing LIF (or... | T | BLK, CONF | VT-BLK-L3-0064, VT-CONF-L3-0064 | planned |
| EN-L3-065 | NET | MUST | L3 MUST NOT transmit datagrams with a source of 127/8 on the wire and MUST loop back locally-addressed... | T | BLK, CONF | VT-BLK-L3-0065, VT-CONF-L3-0065 | planned |
| EN-L3-066 | NET | SHOULD | Locally sent broadcast and multicast datagrams SHOULD be looped back to matching local sockets when the... | T | BLK, CONF | VT-BLK-L3-0066, VT-CONF-L3-0066 | planned |
| EN-L3-070 | NET | MUST | L3 MUST parse all IPv4 options on receive, skipping unknown options by their length field, and MUST... | T | BLK, CONF | VT-BLK-L3-0070, VT-CONF-L3-0070 | planned |
| EN-L3-071 | NET | MUST | Unknown options MUST be ignored silently. | T | BLK, CONF | VT-BLK-L3-0071, VT-CONF-L3-0071 | planned |
| EN-L3-072 | NET | MUST | Datagrams carrying Loose or Strict Source Route options addressed to this host MUST be discarded by... | T | BLK, CONF | VT-BLK-L3-0072, VT-CONF-L3-0072 | planned |
| EN-L3-073 | NET | SHOULD | Record Route and Timestamp options SHOULD be accepted and ignored (no processing as a host endpoint). | T | BLK, CONF | VT-BLK-L3-0073, VT-CONF-L3-0073 | planned |
| EN-L3-074 | NET | MUST | Router Alert (option 148) MUST be accepted; L3 sends it only on IGMP messages. | T | BLK, CONF | VT-BLK-L3-0074, VT-CONF-L3-0074 | planned |
| EN-L3-075 | NET | MUST | Except Router Alert on IGMP, L3 MUST NOT originate IPv4 options. The socket API MAY expose setting options... | T | BLK, CONF | VT-BLK-L3-0075, VT-CONF-L3-0075 | planned |
| EN-L3-100 | NET | MUST | L3 MUST support reassembly of datagrams up to at least 576 bytes (IPv4) and 1500 bytes (IPv6); the... | T | BLK, CONF, FI | VT-BLK-L3-0100, VT-CONF-L3-0100, VT-FI-L3-0100 | planned |
| EN-L3-101 | NET | MUST | A reassembly context is keyed by (src, dst, protocol, ID) for IPv4 and (src, dst, ID) for IPv6, plus LIF. | T | BLK, CONF, FI | VT-BLK-L3-0101, VT-CONF-L3-0101, VT-FI-L3-0101 | planned |
| EN-L3-102 | NET | MUST | Any fragment that overlaps a previously received fragment of the same datagram (other than an exact... | T | BLK, CONF, FI | VT-BLK-L3-0102, VT-CONF-L3-0102, VT-FI-L3-0102 | planned |
| EN-L3-103 | NET | MUST | IPv6: if the first fragment does not contain the full IPv6 header chain through the upper-layer header,... | T | BLK, CONF, FI | VT-BLK-L3-0103, VT-CONF-L3-0103, VT-FI-L3-0103 | planned |
| EN-L3-104 | NET | MUST | IPv6 "atomic fragments" (Fragment header with offset 0 and M=0) MUST be processed in isolation without... | T | BLK, CONF, FI | VT-BLK-L3-0104, VT-CONF-L3-0104, VT-FI-L3-0104 | planned |
| EN-L3-105 | NET | MUST | If reassembly is not completed within the timeout, the context MUST be freed; if the first fragment... | T | BLK, CONF, FI | VT-BLK-L3-0105, VT-CONF-L3-0105, VT-FI-L3-0105 | planned |
| EN-L3-106 | NET | MUST | Reassembly resources MUST be bounded by L3.REASM_CTX_MAX concurrent contexts (default 8) and... | T | BLK, CONF, FI | VT-BLK-L3-0106, VT-CONF-L3-0106, VT-FI-L3-0106 | blocked-spec (TF-L3-02) |
| EN-L3-107 | NET | MUST | Fragments with a non-final fragment payload that is not a multiple of 8, or whose offset+length exceeds... | T | BLK, CONF, FI | VT-BLK-L3-0107, VT-CONF-L3-0107, VT-FI-L3-0107 | planned |
| EN-L3-108 | NET | MUST | IPv6 and IPv4 tiny fragments: a fragmented IPv4 datagram whose first fragment does not contain the... | T | BLK, CONF, FI | VT-BLK-L3-0108, VT-CONF-L3-0108, VT-FI-L3-0108 | planned |
| EN-L3-109 | NET | MUST | Source fragmentation (UDP only, when frag_allow) MUST produce fragments no larger than the... | T | BLK, CONF, FI | VT-BLK-L3-0109, VT-CONF-L3-0109, VT-FI-L3-0109 | planned |
| EN-L3-110 | NET | MUST NOT | L3 MUST NOT generate IPv6 atomic fragments in response to a PTB with MTU < 1280; it MUST instead use 1280... | T | BLK, CONF, FI | VT-BLK-L3-0110, VT-CONF-L3-0110, VT-FI-L3-0110 | planned |
| EN-L3-130 | NET | MUST | L3 MUST validate version and payload length and MUST discard IPv6 packets whose Payload Length exceeds the... | T | BLK, CONF | VT-BLK-L3-0130, VT-CONF-L3-0130 | planned |
| EN-L3-131 | NET | MUST | Extension headers MUST be processed strictly in the order they appear. A Hop-by-Hop Options header... | T | BLK, CONF | VT-BLK-L3-0131, VT-CONF-L3-0131 | planned |
| EN-L3-132 | NET | MUST | Options in HBH and Destination Options headers MUST be processed per the two high-order bits of the option... | T | BLK, CONF | VT-BLK-L3-0132, VT-CONF-L3-0132 | planned |
| EN-L3-133 | NET | MUST | Routing header: if Segments Left = 0, ignore it and continue. If Segments Left != 0 and the type is 0 or... | T | BLK, CONF | VT-BLK-L3-0133, VT-CONF-L3-0133 | planned |
| EN-L3-134 | NET | MUST | Unrecognized Next Header values (including ESP/AH while IPsec is unsupported) MUST elicit ICMPv6 Parameter... | T | BLK, CONF | VT-BLK-L3-0134, VT-CONF-L3-0134 | planned |
| EN-L3-135 | NET | MUST | To bound processing, the total extension-header chain length MUST be limited by L3.IPV6_EH_CHAIN_MAX... | T | BLK, CONF | VT-BLK-L3-0135, VT-CONF-L3-0135 | planned |
| EN-L3-136 | NET | MUST | L3 MUST NOT originate extension headers other than Fragment (EN-L3-109) and the HBH Router Alert option on... | T | BLK, CONF | VT-BLK-L3-0136, VT-CONF-L3-0136 | planned |
| EN-L3-140 | NET | MUST | Default Hop Limit is L3.IPV6_HLIM (default 64), overridden by a non-zero Cur Hop Limit from RAs. ND and... | T | BLK, CONF | VT-BLK-L3-0140, VT-CONF-L3-0140 | planned |
| EN-L3-141 | NET | SHOULD | The Flow Label SHOULD be set per transport flow from a keyed hash of (src, dst, proto, ports), non-zero,... | T | BLK, CONF | VT-BLK-L3-0141, VT-CONF-L3-0141 | planned |
| EN-L3-142 | NET | MUST | L3 MUST support the address types of RFC 4291: link-local (fe80::/10, one per LIF, always), global... | T | BLK, CONF | VT-BLK-L3-0142, VT-CONF-L3-0142 | planned |
| EN-L3-143 | NET | MUST | Interface identifiers for SLAAC global and link-local addresses MUST, by default, be generated per RFC... | T | BLK, CONF | VT-BLK-L3-0143, VT-CONF-L3-0143 | planned |
| EN-L3-144 | NET | MAY | Temporary addresses MAY be supported (L3.IPV6_TEMPADDR, default off); when enabled, generation and... | T | BLK, CONF | VT-BLK-L3-0144, VT-CONF-L3-0144 | planned |
| EN-L3-145 | NET | MUST | Link-local destinations without a zone MUST be rejected by IF-04 tx/route_query unless only one LIF exists. | T | BLK, CONF | VT-BLK-L3-0145, VT-CONF-L3-0145 | planned |
| EN-L3-150 | NET | MUST | L3 MUST implement the MLDv2 host side for all groups it joins, including solicited-node groups , and MUST... | T | BLK, CONF | VT-BLK-L3-0150, VT-CONF-L3-0150 | planned |
| EN-L3-151 | NET | MUST | MLD reports MUST be sent from the link-local address with Hop Limit 1 and a Router Alert option; if no... | T | BLK, CONF | VT-BLK-L3-0151, VT-CONF-L3-0151 | planned |
| EN-L3-152 | NET | SHOULD | IGMPv3 host side (with IGMPv2/v1 compatibility) SHOULD be implemented for IPv4 multicast sockets; if IGMP... | T | BLK, CONF | VT-BLK-L3-0152, VT-CONF-L3-0152 | planned |
| EN-L3-153 | NET | MUST | Unsolicited report retransmission: MLDv2/IGMPv3 state-change reports MUST be retransmitted [Robustness... | T | BLK, CONF | VT-BLK-L3-0153, VT-CONF-L3-0153 | planned |
| EN-L3-180 | NET | MUST | L3 MUST keep a neighbor table of at most L3.NBR_MAX entries (proposed default 64, shared by both families... | T | BLK, CONF | VT-BLK-L3-0180, VT-CONF-L3-0180 | planned |
| EN-L3-181 | NET | MUST | When the table is full and a new entry is needed, L3 MUST evict, in order: (1) a STALE non-router entry... | T | BLK, CONF | VT-BLK-L3-0181, VT-CONF-L3-0181 | planned |
| EN-L3-182 | NET | MUST | Static entries MUST be configurable via MGT and never age, never be overwritten by received ARP/ND, and... | T | BLK, CONF | VT-BLK-L3-0182, VT-CONF-L3-0182 | planned |
| EN-L3-183 | NET | MUST | L3 MUST implement the transitions of the state table above for both ND and ARP. | T | BLK, CONF | VT-BLK-L3-0183, VT-CONF-L3-0183 | planned |
| EN-L3-184 | NET | MUST | Transport MUST be able to signal forward-progress reachability confirmation for a next hop (IF-04... | T | BLK, CONF | VT-BLK-L3-0184, VT-CONF-L3-0184 | planned |
| EN-L3-185 | NET | MUST | Solicitations for an entry MUST NOT be sent more often than once per L3.NBR_RETRANS_MS per destination. | T | BLK, CONF | VT-BLK-L3-0185, VT-CONF-L3-0185 | planned |
| EN-L3-186 | NET | MAY | RFC 7048 UNREACHABLE state with exponential-backoff retransmission MAY be implemented (L3.NBR_RFC7048,... | T | BLK, CONF | VT-BLK-L3-0186, VT-CONF-L3-0186 | planned |
| EN-L3-187 | NET | MUST | The per-entry pending queue MUST be bounded (L3.NBR_PENDING_Q_MAX); on overflow the oldest queued datagram... | T | BLK, CONF | VT-BLK-L3-0187, VT-CONF-L3-0187 | planned |
| EN-L3-190 | NET | MUST | L3 MUST implement ARP for Ethernet (hardware type 1, protocol 0x0800, HLEN 6, PLEN 4) and MUST discard ARP... | T | BLK, CONF | VT-BLK-L3-0190, VT-CONF-L3-0190 | planned |
| EN-L3-191 | NET | MUST | ARP receive MUST follow the RFC 826 merge algorithm: if the sender IP is already in the table, update its... | T | BLK, CONF | VT-BLK-L3-0191, VT-CONF-L3-0191 | planned |
| EN-L3-192 | NET | MUST | Requests and replies whose sender MAC equals our own MAC, or whose sender IP is broadcast, multicast, or... | T | BLK, CONF | VT-BLK-L3-0192, VT-CONF-L3-0192 | planned |
| EN-L3-193 | NET | MUST | Any received ARP (request or reply) whose sender IP equals one of our addresses and whose sender MAC is... | T | BLK, CONF | VT-BLK-L3-0193, VT-CONF-L3-0193 | planned |
| EN-L3-194 | NET | MUST | On assigning an IPv4 address, L3 MUST announce it with ANNOUNCE_NUM (2) ARP announcements... | T | BLK, CONF | VT-BLK-L3-0194, VT-CONF-L3-0194 | planned |
| EN-L3-195 | NET | MUST | Multicast and broadcast IPv4 destinations MUST NOT be resolved via ARP; they map to 01:00:5e + low 23 bits... | T | BLK, CONF | VT-BLK-L3-0195, VT-CONF-L3-0195 | planned |
| EN-L3-220 | NET | MUST | L3 MUST implement the host side of ND: Router Solicitation, Router Advertisement processing, Neighbor... | T | BLK, CONF | VT-BLK-L3-0220, VT-CONF-L3-0220 | planned |
| EN-L3-221 | NET | MUST | Every received ND message MUST be validated per RFC 4861 (IP Hop Limit 255, ICMP code 0, ICMP checksum,... | T | BLK, CONF | VT-BLK-L3-0221, VT-CONF-L3-0221 | planned |
| EN-L3-222 | NET | MUST | ND messages that arrive in IPv6 fragments MUST be discarded (except Certification Path messages, which are... | T | BLK, CONF | VT-BLK-L3-0222, VT-CONF-L3-0222 | planned |
| EN-L3-223 | NET | MUST | NS for address resolution MUST be sent to the solicited-node multicast address of the target with a Source... | T | BLK, CONF | VT-BLK-L3-0223, VT-CONF-L3-0223 | planned |
| EN-L3-224 | NET | MUST | L3 MUST answer NS for any of its assigned (non-tentative) unicast or anycast addresses with an NA (S=1... | T | BLK, CONF | VT-BLK-L3-0224, VT-CONF-L3-0224 | planned |
| EN-L3-225 | NET | MUST | Router Solicitations: on LIF enable/link-up, after a random delay in [0, 1 s], send up to... | T | BLK, CONF | VT-BLK-L3-0225, VT-CONF-L3-0225 | planned |
| EN-L3-226 | NET | MUST | RA processing MUST update: default router list (Router Lifetime; 0 removes), Cur Hop Limit, Reachable... | T | BLK, CONF | VT-BLK-L3-0226, VT-CONF-L3-0226 | planned |
| EN-L3-227 | NET | MUST | Redirect messages MUST be accepted only if all RFC 4861 §8.1 checks pass; accepted redirects update the... | T | BLK, CONF | VT-BLK-L3-0227, VT-CONF-L3-0227 | planned |
| EN-L3-228 | NET | MUST | Unknown ND options MUST be skipped silently; options with length 0 MUST cause the whole message to be... | T | BLK, CONF | VT-BLK-L3-0228, VT-CONF-L3-0228 | planned |
| EN-L3-229 | NET | MUST | Per-LIF counts of default routers (L3.DEFRTR_MAX, default 4), prefixes (L3.PREFIX_MAX, default 8), RDNSS... | T | BLK, CONF | VT-BLK-L3-0229, VT-CONF-L3-0229 | planned |
| EN-L3-270 | NET | MUST | On LIF enable, L3 MUST form a link-local address (fe80::/64 + IID per EN-L3-143) and perform DAD on it... | T | BLK, CONF | VT-BLK-L3-0270, VT-CONF-L3-0270 | planned |
| EN-L3-271 | NET | MUST | DAD MUST send L3.DAD_TRANSMITS (default 1) NS from :: to the solicited-node group of the tentative... | T | BLK, CONF | VT-BLK-L3-0271, VT-CONF-L3-0271 | planned |
| EN-L3-272 | NET | SHOULD | L3 SHOULD include a Nonce option in DAD NS and use it to detect looped-back NS. | T | BLK, CONF | VT-BLK-L3-0272, VT-CONF-L3-0272 | planned |
| EN-L3-273 | NET | MUST | Tentative addresses MUST NOT be used as a source (except :: for DAD/MLD) and MUST NOT accept packets other... | T | BLK, CONF | VT-BLK-L3-0273, VT-CONF-L3-0273 | planned |
| EN-L3-274 | NET | MUST | On DAD failure of a link-local address derived from EUI-64, IPv6 on that LIF MUST be disabled and MGT... | T | BLK, CONF | VT-BLK-L3-0274, VT-CONF-L3-0274 | planned |
| EN-L3-275 | NET | MUST | For each PIO with A=1, prefix length 64 (other lengths ignored for SLAAC on Ethernet), and preferred <=... | T | BLK, CONF | VT-BLK-L3-0275, VT-CONF-L3-0275 | planned |
| EN-L3-276 | NET | MUST | Deprecated addresses MUST remain usable for existing transport connections and incoming traffic, but MUST... | T | BLK, CONF | VT-BLK-L3-0276, VT-CONF-L3-0276 | planned |
| EN-L3-277 | NET | MUST | Static IPv6 addresses configured via MGT MUST also undergo DAD. | T | BLK, CONF | VT-BLK-L3-0277, VT-CONF-L3-0277 | planned |
| EN-L3-280 | NET | MUST | Each LIF MUST support at least one statically configured IPv4 address/prefix and default gateway;... | T | BLK, CONF | VT-BLK-L3-0280, VT-CONF-L3-0280 | planned |
| EN-L3-285 | NET | MUST | L3 MUST perform RFC 5227 probing before using any IPv4 address (static or DHCP); L3.ACD_ENABLE default true. | T | BLK, CONF | VT-BLK-L3-0285, VT-CONF-L3-0285 | planned |
| EN-L3-286 | NET | MUST | After MAX_CONFLICTS (10) conflicts, further probe attempts MUST be rate limited to one per... | T | BLK, CONF | VT-BLK-L3-0286, VT-CONF-L3-0286 | planned |
| EN-L3-287 | NET | MUST | Conflict defense in BOUND state MUST follow the table (defend once per DEFEND_INTERVAL, L3.ACD_POLICY =... | T | BLK, CONF | VT-BLK-L3-0287, VT-CONF-L3-0287 | planned |
| EN-L3-340 | NET | MUST | L3 MUST maintain a routing table of at most L3.ROUTE_MAX entries (default 16) per device, populated from... | T | BLK, CONF | VT-BLK-L3-0340, VT-CONF-L3-0340 | planned |
| EN-L3-341 | NET | MUST | Next-hop determination MUST use longest-prefix match, then lowest metric, then (IPv6) router preference... | T | BLK, CONF | VT-BLK-L3-0341, VT-CONF-L3-0341 | planned |
| EN-L3-342 | NET | MUST | L3 MUST implement the strong host model: a datagram is accepted only on the LIF that owns its destination... | T | BLK, CONF | VT-BLK-L3-0342, VT-CONF-L3-0342 | planned |
| EN-L3-343 | NET | MUST | When DHCPv4 option 121 is present, L3 MUST ignore option 3 (Router) and use the option 121 routes... | T | BLK, CONF | VT-BLK-L3-0343, VT-CONF-L3-0343 | planned |
| EN-L3-344 | NET | MUST | IPv6 destinations matching no on-link prefix and with no default router MUST fail with ST_UNREACH (not be... | T | BLK, CONF | VT-BLK-L3-0344, VT-CONF-L3-0344 | planned |
| EN-L3-345 | NET | SHOULD | When multiple IPv6 default routers advertise different prefixes, L3 SHOULD select the next hop whose RA... | T | BLK, CONF | VT-BLK-L3-0345, VT-CONF-L3-0345 | planned |
| EN-L3-350 | NET | MUST | L3 MUST maintain a destination cache (L3.DESTCACHE_MAX, proposed default 128 = 2 x the 64 socket baseline)... | T | BLK, CONF | VT-BLK-L3-0350, VT-CONF-L3-0350 | planned |
| EN-L3-351 | NET | MUST | Destination-cache entries MUST be invalidated on route change, redirect, neighbor deletion of a router,... | T | BLK, CONF | VT-BLK-L3-0351, VT-CONF-L3-0351 | planned |
| EN-L3-352 | NET | MUST | ICMPv4 Redirects (code 0, 1) MUST be accepted only from the current first-hop gateway for that destination... | T | BLK, CONF | VT-BLK-L3-0352, VT-CONF-L3-0352 | planned |
| EN-L3-360 | NET | MUST | For IPv6 (and IPv4 where applicable via the IPv4-mapped policy rows), source selection MUST apply RFC 6724... | T | BLK, CONF | VT-BLK-L3-0360, VT-CONF-L3-0360 | planned |
| EN-L3-361 | NET | MUST | Destination ordering (RFC 6724 §6) MUST be applied by NET to every IF-05 resolve result (including literal... | T | BLK, CONF | VT-BLK-L3-0361, VT-CONF-L3-0361 | planned |
| EN-L3-300 | NET | MUST | L3 MUST implement ICMPv4 Echo Reply in response to Echo Request addressed to its unicast address,... | T | BLK, CONF | VT-BLK-L3-0300, VT-CONF-L3-0300 | planned |
| EN-L3-301 | NET | SHOULD | Echo Requests sent to broadcast or multicast addresses SHOULD be silently discarded (L3.ICMP_ECHO_BCAST... | T | BLK, CONF | VT-BLK-L3-0301, VT-CONF-L3-0301 | planned |
| EN-L3-302 | NET | MUST | L3 MUST generate Destination Unreachable codes 2 (protocol) and 3 (port, on behalf of UDP via transport... | T | BLK, CONF | VT-BLK-L3-0302, VT-CONF-L3-0302 | planned |
| EN-L3-303 | NET | MUST | L3 MUST NOT send an ICMP error in response to: an ICMP error, a datagram to a broadcast or multicast... | T | BLK, CONF | VT-BLK-L3-0303, VT-CONF-L3-0303 | planned |
| EN-L3-304 | NET | MUST | ICMPv4 errors MUST include the IP header and at least the first 8 bytes of the offending datagram, and... | T | BLK, CONF | VT-BLK-L3-0304, VT-CONF-L3-0304 | planned |
| EN-L3-305 | NET | MUST | ICMP error generation (v4 and v6) MUST be rate-limited by a token bucket (L3.ICMP_ERR_RATE, default 100/s... | T | BLK, CONF | VT-BLK-L3-0305, VT-CONF-L3-0305 | planned |
| EN-L3-306 | NET | MUST | Received ICMPv4 errors (Dest Unreachable, Time Exceeded, Parameter Problem) MUST be matched to the... | T | BLK, CONF | VT-BLK-L3-0306, VT-CONF-L3-0306 | planned |
| EN-L3-307 | NET | MAY | RFC 4884 extended ICMP (multi-part) MAY be parsed; the extension MUST NOT affect matching. | T | BLK, CONF | VT-BLK-L3-0307, VT-CONF-L3-0307 | planned |
| EN-L3-310 | NET | MUST | L3 MUST implement all ICMPv6 error and informational messages required of hosts: Destination Unreachable... | T | BLK, CONF | VT-BLK-L3-0310, VT-CONF-L3-0310 | planned |
| EN-L3-311 | NET | MUST | L3 MUST NOT generate ICMPv6 errors in response to: ICMPv6 errors or redirects, packets to multicast... | T | BLK, CONF | VT-BLK-L3-0311, VT-CONF-L3-0311 | planned |
| EN-L3-312 | NET | MUST | ICMPv6 errors MUST include as much of the invoking packet as fits without the error exceeding 1280 bytes. | T | BLK, CONF | VT-BLK-L3-0312, VT-CONF-L3-0312 | planned |
| EN-L3-313 | NET | MUST | Unknown ICMPv6 error types MUST be passed to transport as a generic error; unknown informational types... | T | BLK, CONF | VT-BLK-L3-0313, VT-CONF-L3-0313 | planned |
| EN-L3-314 | NET | MUST | Echo Requests to a unicast address MUST be answered (L3.ICMP6_ECHO_ENABLE default true); to a multicast... | T | BLK, CONF | VT-BLK-L3-0314, VT-CONF-L3-0314 | planned |
| EN-L3-315 | NET | MUST | The ICMPv6 checksum including the pseudo-header MUST be verified on receive and computed on transmit. | T | BLK, CONF | VT-BLK-L3-0315, VT-CONF-L3-0315 | planned |
| EN-L3-320 | NET | MUST | L3 MUST implement classical PMTUD for IPv4 and IPv6: on a valid Packet Too Big / Frag Needed (code 4)... | T | BLK, CONF | VT-BLK-L3-0320, VT-CONF-L3-0320 | planned |
| EN-L3-321 | NET | MUST | An ICMPv4 Frag Needed with Next-Hop MTU = 0 MUST be handled using the RFC 1191 plateau table (next lower... | T | BLK, CONF | VT-BLK-L3-0321, VT-CONF-L3-0321 | planned |
| EN-L3-322 | NET | MUST | PTB messages MUST be validated before use: quoted source is ours, quoted flow matches an existing... | T | BLK, CONF | VT-BLK-L3-0322, VT-CONF-L3-0322 | planned |
| EN-L3-323 | NET | MUST | A reduced PMTU MUST be aged: L3 MUST attempt an increase (reset to link MTU) no sooner than L3.PMTU_AGE_S... | T | BLK, CONF | VT-BLK-L3-0323, VT-CONF-L3-0323 | planned |
| EN-L3-324 | NET | MUST | PMTU changes MUST be signaled to transport for all flows using the destination (IF-04 icmp_ind(PKT_TOO_BIG)). | T | BLK, CONF | VT-BLK-L3-0324, VT-CONF-L3-0324 | planned |
| EN-L3-330 | NET | MUST | L3 MUST map ICMP errors to IcmpInd.kind and set IcmpInd.hard: Dest Unreachable net/host/proto/port (v4... | T | BLK, CONF | VT-BLK-L3-0330, VT-CONF-L3-0330 | planned |
| EN-L3-380 | NET | MUST | The DHCPv4 client MUST implement the RFC 2131 client state machine as above, including INIT-REBOOT for a... | T | BLK, CONF | VT-BLK-L3-0380, VT-CONF-L3-0380 | planned |
| EN-L3-381 | NET | MUST | Retransmission MUST use an initial timeout of 4 s doubling up to 64 s, each randomized by +/-1 s; in... | T | BLK, CONF | VT-BLK-L3-0381, VT-CONF-L3-0381 | planned |
| EN-L3-382 | NET | MUST | xid MUST be generated from the SEC RNG per transaction; responses with mismatched xid or chaddr MUST be... | T | BLK, CONF | VT-BLK-L3-0382, VT-CONF-L3-0382 | planned |
| EN-L3-383 | NET | MUST | T1 defaults to 0.5 x lease and T2 to 0.875 x lease when options 58/59 are absent; if T1 >= T2 or T2 >=... | T | BLK, CONF | VT-BLK-L3-0383, VT-CONF-L3-0383 | planned |
| EN-L3-384 | NET | MUST | The client MUST send a Client Identifier (option 61) of type 255 (IAID + DUID) using the same DUID as... | T | BLK, CONF | VT-BLK-L3-0384, VT-CONF-L3-0384 | planned |
| EN-L3-385 | NET | MUST | The Parameter Request List (option 55) MUST include 1, 3, 6, 15, 26, 28, 51, 54, 58, 59, 119, 121; and 108... | T | BLK, CONF | VT-BLK-L3-0385, VT-CONF-L3-0385 | planned |
| EN-L3-386 | NET | MUST | The broadcast flag MUST be 0 (the device can receive unicast IP before configuration); the device MUST... | T | BLK, CONF | VT-BLK-L3-0386, VT-CONF-L3-0386 | planned |
| EN-L3-387 | NET | MUST | MTU option 26 MUST be applied as the LIF IPv4 MTU only if 576 <= value <= MAC link MTU. | T | BLK, CONF | VT-BLK-L3-0387, VT-CONF-L3-0387 | planned |
| EN-L3-388 | NET | MAY | The anonymity profile MAY be enabled (L3.DHCP_ANON, default off). | T | BLK, CONF | VT-BLK-L3-0388, VT-CONF-L3-0388 | planned |
| EN-L3-389 | NET | MUST | DHCPv4 MUST run over a reserved internal UDP endpoint on port 68 (EN-L3-503) and MUST validate that... | T | BLK, CONF | VT-BLK-L3-0389, VT-CONF-L3-0389 | planned |
| EN-L3-390 | NET | MUST | An ACK MUST be rejected (treated as NAK-less failure, DECLINE not sent) if yiaddr is 0.0.0.0, broadcast,... | T | BLK, CONF | VT-BLK-L3-0390, VT-CONF-L3-0390 | planned |
| EN-L3-420 | NET | MUST | The DHCPv6 client MUST implement Solicit/Advertise/Request/Reply, Renew, Rebind, Confirm, Release, Decline... | T | BLK, CONF | VT-BLK-L3-0420, VT-CONF-L3-0420 | planned |
| EN-L3-421 | NET | MUST | Messages MUST be sent from the link-local address to ff02::1:2 UDP port 547, listening on 546; transaction... | T | BLK, CONF | VT-BLK-L3-0421, VT-CONF-L3-0421 | planned |
| EN-L3-422 | NET | MUST | The client MUST use a DUID stable across reboots: DUID-LL from the factory MAC by default (L3.DUID_TYPE =... | T | BLK, CONF | VT-BLK-L3-0422, VT-CONF-L3-0422 | planned |
| EN-L3-423 | NET | MUST | The client MUST request (Option Request Option) DNS Recursive Name Server (23), Domain Search List (24),... | T | BLK, CONF | VT-BLK-L3-0423, VT-CONF-L3-0423 | planned |
| EN-L3-424 | NET | MUST | Addresses from IA_NA MUST be subject to DAD and installed as /128 (on-link determination from RA PIO only). | T | BLK, CONF | VT-BLK-L3-0424, VT-CONF-L3-0424 | planned |
| EN-L3-425 | NET | MUST | Reconfigure messages MUST be ignored unless Reconfigure Key authentication is supported; baseline does not... | T | BLK, CONF | VT-BLK-L3-0425, VT-CONF-L3-0425 | planned |
| EN-L3-450 | NET | MUST | The resolver MUST construct standard queries (opcode 0, RD=1, one question, class IN) for A and AAAA, and... | T | BLK, CONF | VT-BLK-L3-0450, VT-CONF-L3-0450 | planned |
| EN-L3-451 | NET | MUST | Each query MUST use a random 16-bit ID and a random UDP source port (allocated via the XPT ephemeral-port... | T | BLK, CONF | VT-BLK-L3-0451, VT-CONF-L3-0451 | planned |
| EN-L3-452 | NET | MUST | Responses MUST be accepted only if source address and port, destination port, ID and question section all... | T | BLK, CONF | VT-BLK-L3-0452, VT-CONF-L3-0452 | planned |
| EN-L3-453 | NET | MUST | Truncated (TC=1) responses MUST be retried over TCP; TCP queries use a 2-byte length prefix. | T | BLK, CONF | VT-BLK-L3-0453, VT-CONF-L3-0453 | planned |
| EN-L3-454 | NET | SHOULD | Queries SHOULD carry an EDNS(0) OPT record advertising a UDP payload size of L3.DNS_EDNS_UDP (default... | T | BLK, CONF | VT-BLK-L3-0454, VT-CONF-L3-0454 | planned |
| EN-L3-455 | NET | MUST | Name validation: total length <= 253 characters in text form (255 octets wire), each label 1-63 octets;... | T | BLK, CONF | VT-BLK-L3-0455, VT-CONF-L3-0455 | planned |
| EN-L3-456 | NET | MUST | The resolver MUST cache positive answers for min(TTL, L3.DNS_TTL_MAX default 86400 s) and negative answers... | T | BLK, CONF | VT-BLK-L3-0456, VT-CONF-L3-0456 | planned |
| EN-L3-457 | NET | MUST | "localhost" and names under ".localhost." MUST resolve to 127.0.0.1 / ::1 without network queries;... | T | BLK, CONF | VT-BLK-L3-0457, VT-CONF-L3-0457 | planned |
| EN-L3-458 | NET | MUST | For ANY_ADDR requests, A and AAAA queries MUST be issued in parallel and answered together (or after... | T | BLK, CONF | VT-BLK-L3-0458, VT-CONF-L3-0458 | planned |
| EN-L3-459 | NET | SHOULD | Search list (from DHCPv4 option 119, DHCPv6 option 24, RA DNSSL, or MGT) SHOULD be applied to names with... | T | BLK, CONF | VT-BLK-L3-0459, VT-CONF-L3-0459 | planned |
| EN-L3-460 | NET | MUST | The AD bit in responses MUST NOT be reported to applications as validation (not validating). | T | BLK, CONF | VT-BLK-L3-0460, VT-CONF-L3-0460 | planned |
| EN-L3-461 | NET | MUST | Concurrent outstanding resolver requests MUST be bounded by L3.DNS_INFLIGHT_MAX (default 4); excess... | T | BLK, CONF | VT-BLK-L3-0461, VT-CONF-L3-0461 | planned |
| EN-L3-462 | NET | SHOULD | Identical outstanding questions SHOULD be coalesced into one network query. | T | BLK, CONF | VT-BLK-L3-0462, VT-CONF-L3-0462 | planned |
| EN-L3-500 | NET | MUST | Every L3 table and queue MUST be bounded by a parameter in the table above; no L3 code path may allocate... | A, T | STA, FI | VA-L3-0500, VT-FI-L3-0500 | planned; method A (TF-L3-04) |
| EN-L3-501 | NET | MUST | Each exhaustion event MUST increment a dedicated counter and (rate-limited, at most 1/s per type) raise an... | T | BLK, FI, PERF | VT-BLK-L3-0501, VT-FI-L3-0501, VT-PERF-L3-0501 | planned |
| EN-L3-502 | NET | MUST | Receive-path buffer shortage at L3 MUST result in drop-and-count of the incoming datagram, never in... | T | BLK, FI, PERF | VT-BLK-L3-0502, VT-FI-L3-0502, VT-PERF-L3-0502 | planned |
| EN-L3-503 | NET | MUST | L3-internal clients (DHCPv4, DHCPv6, DNS) MUST use transport endpoints from a reserved pool not counted... | T | BLK, FI, PERF | VT-BLK-L3-0503, VT-FI-L3-0503, VT-PERF-L3-0503 | planned |
| EN-L3-530 | NET | MUST | All random values used by L3 (IPv4 ID seeds, IPv6 fragment IDs, flow-label key, RFC 7217 secret, DHCP... | I, T | STA, BLK, SEC | VI-L3-0530, VT-BLK-L3-0530, VT-SEC-L3-0530 | planned; I + statistics (TF-L3-05) |
| EN-L3-531 | NET | MUST | L3 MUST NOT create neighbor entries from unsolicited NA or gratuitous ARP for unknown addresses (limits... | T | BLK, CONF, SEC | VT-BLK-L3-0531, VT-CONF-L3-0531, VT-SEC-L3-0531 | planned |
| EN-L3-532 | NET | MUST | ND messages MUST be accepted only with Hop Limit 255 (off-link spoofing defense). | T | BLK, CONF, SEC | VT-BLK-L3-0532, VT-CONF-L3-0532, VT-SEC-L3-0532 | planned |
| EN-L3-533 | NET | MUST | All received TLVs (IPv4 options, IPv6 extension headers/options, ND options, DHCP options, DNS records)... | T | BLK, CONF, SEC | VT-BLK-L3-0533, VT-CONF-L3-0533, VT-SEC-L3-0533 | planned |
| EN-L3-534 | NET | MUST | Martian and spoofed-source filtering per EN-L3-055 and EN-L3-130 MUST apply before any state change. | T | BLK, CONF, SEC | VT-BLK-L3-0534, VT-CONF-L3-0534, VT-SEC-L3-0534 | planned |
| EN-L3-535 | NET | SHOULD | Neighbor-entry creation for INCOMPLETE state SHOULD be rate-limited (L3.NBR_NEW_RATE, default 50/s) to... | T | BLK, CONF, SEC | VT-BLK-L3-0535, VT-CONF-L3-0535, VT-SEC-L3-0535 | planned |
| EN-L3-560 | NET | MUST | L3 MUST maintain per-LIF, per-family 64-bit counters modelled on IP-MIB ipSystemStats: InReceives,... | T | DEV, HDRV | VT-DEV-L3-0560, VT-HDRV-L3-0560 | planned |
| EN-L3-561 | NET | MUST | Address, route, lease and DAD/ACD events MUST be reported to MGT as asynchronous events. | T | DEV, HDRV | VT-DEV-L3-0561, VT-HDRV-L3-0561 | planned; TF-L3-06 |

### A.6 TCP (21-transport.md)

| req_id | block | kw | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|
| EN-TCP-001 | XPT | MUST | The TCP implementation MUST conform to RFC 9293 except where this document explicitly states a deviation,... | I, T | STA, CONF | VI-TCP-0001, VT-CONF-TCP-0001 | planned; TF-TCP-01 |
| EN-TCP-002 | XPT | MUST | TCP and UDP MUST operate identically over IPv4 and IPv6 except where a requirement names a family (MSS... | T | BLK, CONF | VT-BLK-TCP-0002, VT-CONF-TCP-0002 | planned |
| EN-TCP-003 | XPT | MUST | Every TCB and connected UDP endpoint MUST hold a route_hint from IF-04 route_query and MUST re-query when... | T | BLK, CONF | VT-BLK-TCP-0003, VT-CONF-TCP-0003 | planned |
| EN-TCP-004 | XPT | MUST | XPT MUST post IF-04 nbr_confirm when an ACK advances SND.UNA (forward progress), at most once per... | T | BLK, CONF | VT-BLK-TCP-0004, VT-CONF-TCP-0004 | planned |
| EN-TCP-014 | XPT | MUST | XPT MUST keep IF-04 rx ready at line rate; segments XPT cannot accept are dropped and counted at the XPT... | T | BLK, CONF | VT-BLK-TCP-0014, VT-CONF-TCP-0014 | planned |
| EN-TCP-015 | XPT | MUST | XPT MUST verify the L4 checksum (TCP, UDP) when L4RxDesc.status.l4_csum_status = not checked, and MUST... | T | BLK, CONF | VT-BLK-TCP-0015, VT-CONF-TCP-0015 | planned |
| EN-TCP-005 | XPT | MUST | IF-07 MUST provide the functional equivalents of RFC 9293 OPEN (active/passive), SEND, RECEIVE, CLOSE,... | T | BLK, CONF | VT-BLK-TCP-0005, VT-CONF-TCP-0005 | planned |
| EN-TCP-006 | XPT | MUST | Data returned by recv MUST be the in-order byte stream with no loss, duplication or reordering;... | T | BLK, CONF | VT-BLK-TCP-0006, VT-CONF-TCP-0006 | planned |
| EN-TCP-007 | XPT | MUST | Receive flow control MUST be credit based: bytes returned by recv remain charged to the connection's... | T | BLK, CONF | VT-BLK-TCP-0007, VT-CONF-TCP-0007 | planned |
| EN-TCP-008 | XPT | MUST | send MUST accept at most the free send-buffer space and return accepted; it never blocks. SEND_SPACE is... | T | BLK, CONF | VT-BLK-TCP-0008, VT-CONF-TCP-0008 | planned |
| EN-TCP-009 | XPT | MUST | Errors MUST be reported with the codes of the error-mapping table. Mapping to host errno is owned by... | T | BLK, CONF | VT-BLK-TCP-0009, VT-CONF-TCP-0009 | planned |
| EN-TCP-010 | XPT | MUST | PUSH/MORE: XPT MUST set PSH on the last segment carrying data of a send without MORE, and treat MORE as a... | T | BLK, CONF | VT-BLK-TCP-0010, VT-CONF-TCP-0010 | planned |
| EN-TCP-017 | XPT | MUST | recv MUST transfer exclusive ownership (reference count 1) of the returned cells so the consumer may... | T | BLK, CONF | VT-BLK-TCP-0017, VT-CONF-TCP-0017 | planned |
| EN-TCP-018 | XPT | MUST | Events MUST be delivered only to the connection's owner (TsiOpenReq.owner); connections accepted from a... | T | BLK, CONF | VT-BLK-TCP-0018, VT-CONF-TCP-0018 | planned |
| EN-TCP-019 | XPT | MUST | Per-connection credits MUST be independent: a consumer that does not recv or recv_done on one connection... | T | BLK, CONF | VT-BLK-TCP-0019, VT-CONF-TCP-0019 | planned |
| EN-TCP-011 | XPT | MUST | XPT MUST NOT inspect or modify payload bytes of TLS-owned connections and MUST provide identical ordering... | T | BLK, CONF | VT-BLK-TCP-0011, VT-CONF-TCP-0011 | planned |
| EN-TCP-012 | XPT | MUST | On RST, timeout or abort of a TLS-owned connection, XPT MUST deliver the RESET/ERROR event to TLS before... | T | BLK, CONF | VT-BLK-TCP-0012, VT-CONF-TCP-0012 | planned |
| EN-TCP-013 | XPT | MUST | A send with PUSH on any connection MUST bypass Nagle and cork delays for the data of that send. | T | BLK, CONF | VT-BLK-TCP-0013, VT-CONF-TCP-0013 | planned |
| EN-TCP-016 | XPT | MUST | For owner = TLS, the effective receive buffer MUST be at least TCP.TLS_MIN_RCVBUF = 16384 + 256 + 5 =... | T | BLK, CONF | VT-BLK-TCP-0016, VT-CONF-TCP-0016 | planned |
| EN-TCP-020 | XPT | MUST | XPT MUST emit IF-20 trace records for IF-07 transactions and segment-level events (state changes,... | T | BLK, CONF | VT-BLK-TCP-0020, VT-CONF-TCP-0020 | planned |
| EN-TCP-021 | XPT | MUST | On IF-21 quiesce_req, XPT MUST stop accepting new IF-07 ops, complete outstanding ops with ST_ABORTED,... | T | BLK, CONF | VT-BLK-TCP-0021, VT-CONF-TCP-0021 | planned |
| EN-TCP-050 | XPT | MUST | The connection table MUST be bounded by the parameters above; values are build-time maxima derived from... | T | BLK, FI | VT-BLK-TCP-0050, VT-FI-TCP-0050 | planned |
| EN-TCP-060 | XPT | MUST | Demultiplexing MUST use the full 4-tuple plus zone; exact matches take precedence over listeners, and... | T | BLK, FI | VT-BLK-TCP-0060, VT-FI-TCP-0060 | planned |
| EN-TCP-061 | XPT | MUST | The hash MUST be keyed with a per-boot secret from SEC so that remote hosts cannot force bucket... | T | BLK, FI | VT-BLK-TCP-0061, VT-FI-TCP-0061 | planned |
| EN-TCP-062 | XPT | MUST | A local (address, port) pair MAY be shared by multiple TCBs only when their 4-tuples differ; binding a... | T | BLK, FI | VT-BLK-TCP-0062, VT-FI-TCP-0062 | planned; wording TF-TCP-02 |
| EN-TCP-070 | XPT | MUST | Passive opens MUST NOT allocate a full TCB on SYN. A SYN to a listener creates a SYN-cache entry {4-tuple,... | T | BLK, FI | VT-BLK-TCP-0070, VT-FI-TCP-0070 | planned |
| EN-TCP-071 | XPT | MUST | When the SYN cache is full (or a per-listener share TCP.SYNCACHE_PER_LISTENER is exceeded) and... | T | BLK, FI | VT-BLK-TCP-0071, VT-FI-TCP-0071 | planned |
| EN-TCP-072 | XPT | MUST | A SYN cookie ISS MUST be computed as: top 5 bits = time counter t (64 s period) mod 32; next 3 bits = MSS... | T | BLK, FI | VT-BLK-TCP-0072, VT-FI-TCP-0072 | planned |
| EN-TCP-073 | XPT | MUST | SYN-ACK retransmission from the SYN cache MUST follow the RTO initial value and backoff (§10.1) up to... | T | BLK, FI | VT-BLK-TCP-0073, VT-FI-TCP-0073 | planned |
| EN-TCP-075 | XPT | MUST | A completed passive connection MUST be placed in its listener's accept queue (bounded by the listener's... | T | BLK, FI | VT-BLK-TCP-0075, VT-FI-TCP-0075 | planned |
| EN-TCP-080 | XPT | MUST | Ephemeral ports for TCP active opens MUST be selected by RFC 6056 Algorithm 4 with secrets from SEC; UDP... | T | BLK, FI | VT-BLK-TCP-0080, VT-FI-TCP-0080 | planned |
| EN-TCP-081 | XPT | MUST | The ephemeral range MUST be configurable; default 49152-65535. (RFC 6056 recommends 1024-65535 for more... | T | BLK, FI | VT-BLK-TCP-0081, VT-FI-TCP-0081 | planned |
| EN-TCP-082 | XPT | MUST | Exhaustion MUST return ST_XPT_ADDR_NOT_AVAIL to the opener and increment a counter; it MUST NOT reuse a... | T | BLK, FI | VT-BLK-TCP-0082, VT-FI-TCP-0082 | planned |
| EN-TCP-100 | XPT | MUST | The TCP engine MUST implement every transition of the table in §5.2, and no others. | T | BLK, CONF | VT-BLK-TCP-0100, VT-CONF-TCP-0100 | planned |
| EN-TCP-101 | XPT | MUST | Simultaneous open (row 13) and simultaneous close (row 32 -> CLOSING) MUST be supported. | T | BLK, CONF | VT-BLK-TCP-0101, VT-CONF-TCP-0101 | planned |
| EN-TCP-102 | XPT | MUST | RSTs generated by the engine MUST be rate-limited (TCP.RST_RATE, default 100/s, burst 20) and MUST NOT be... | T | BLK, CONF | VT-BLK-TCP-0102, VT-CONF-TCP-0102 | planned |
| EN-TCP-103 | XPT | MUST | A user CLOSE in SYN_RCVD (row 21) MUST be deferred until the TCB reaches ESTABLISHED or the queued data is... | T | BLK, CONF | VT-BLK-TCP-0103, VT-CONF-TCP-0103 | planned |
| EN-TCP-110 | XPT | MUST | Segment processing MUST follow the order of RFC 9293 §3.10.7.4 with RFC 5961 and RFC 7323 checks inserted... | T | BLK, CONF | VT-BLK-TCP-0110, VT-CONF-TCP-0110 | planned |
| EN-TCP-111 | XPT | MUST | The segment acceptability test MUST implement the four cases of RFC 9293 (zero/non-zero length x... | T | BLK, CONF | VT-BLK-TCP-0111, VT-CONF-TCP-0111 | planned |
| EN-TCP-112 | XPT | MUST | Segments carrying data beyond the right window edge MUST be trimmed, not dropped wholesale, keeping the... | T | BLK, CONF | VT-BLK-TCP-0112, VT-CONF-TCP-0112 | planned |
| EN-TCP-113 | XPT | MUST | Out-of-order segments MUST be queued (bounded by TCP.OOO_SEGS_MAX, default 32 per connection, and by... | T | BLK, CONF | VT-BLK-TCP-0113, VT-CONF-TCP-0113 | planned |
| EN-TCP-114 | XPT | MUST | Segments to a closed port, and with source/destination address broadcast or multicast, MUST be dropped... | T | BLK, CONF | VT-BLK-TCP-0114, VT-CONF-TCP-0114 | planned |
| EN-TCP-150 | XPT | MUST | ISNs MUST be generated by the RFC 6528 algorithm above. | T | BLK, CONF, SEC | VT-BLK-TCP-0150, VT-CONF-TCP-0150, VT-SEC-TCP-0150 | planned |
| EN-TCP-151 | XPT | MUST | isn_secret MUST be generated from the SEC CSPRNG at boot and MUST NOT be exposed via any interface; it... | T | BLK, CONF, SEC | VT-BLK-TCP-0151, VT-CONF-TCP-0151, VT-SEC-TCP-0151 | planned |
| EN-TCP-152 | XPT | MUST | After a reboot, TCP MUST protect against reuse of old sequence numbers either by observing the RFC 9293... | T | BLK, CONF, SEC | VT-BLK-TCP-0152, VT-CONF-TCP-0152, VT-SEC-TCP-0152 | blocked-spec (TF-TCP-04) |
| EN-TCP-155 | XPT | MUST | TSval MUST be derived from a 1 ms clock (TCP.TS_HZ = 1000) plus a per-connection offset ts_offset =... | T | BLK, CONF, SEC | VT-BLK-TCP-0155, VT-CONF-TCP-0155, VT-SEC-TCP-0155 | planned |
| EN-TCP-160 | XPT | MUST | RST acceptance: in synchronized states, a RST MUST reset the connection only if SEG.SEQ == RCV.NXT; if in... | T | BLK, CONF, SEC | VT-BLK-TCP-0160, VT-CONF-TCP-0160, VT-SEC-TCP-0160 | planned |
| EN-TCP-161 | XPT | MUST | Any SYN received in a synchronized state MUST elicit a challenge ACK and be dropped, regardless of its... | T | BLK, CONF, SEC | VT-BLK-TCP-0161, VT-CONF-TCP-0161, VT-SEC-TCP-0161 | planned |
| EN-TCP-162 | XPT | MUST | ACK acceptance: segments with SEG.ACK outside [SND.UNA - MAX.SND.WND, SND.NXT] MUST be dropped after... | T | BLK, CONF, SEC | VT-BLK-TCP-0162, VT-CONF-TCP-0162, VT-SEC-TCP-0162 | planned |
| EN-TCP-163 | XPT | MUST | Challenge ACKs MUST be rate-limited per connection (TCP.CHALLENGE_ACK_PER_CONN, default 10 per 5 s) and... | T | BLK, CONF, SEC | VT-BLK-TCP-0163, VT-CONF-TCP-0163, VT-SEC-TCP-0163 | planned |
| EN-TCP-180 | XPT | MUST | TCP MUST correctly skip any option it does not recognize using its length byte, MUST handle options in any... | T | BLK, CONF, IOP | VT-BLK-TCP-0180, VT-CONF-TCP-0180, VT-IOP-TCP-0180 | planned |
| EN-TCP-181 | XPT | MUST | MSS: TCP MUST send the MSS option on every SYN and SYN-ACK and MUST NOT send it on other segments; value... | T | BLK, CONF, IOP | VT-BLK-TCP-0181, VT-CONF-TCP-0181, VT-IOP-TCP-0181 | planned |
| EN-TCP-182 | XPT | MUST | Window Scale: TCP MUST offer WS on active SYN (shift rcv_wscale = smallest value such that 65535 << shift... | T | BLK, CONF, IOP | VT-BLK-TCP-0182, VT-CONF-TCP-0182, VT-IOP-TCP-0182 | planned |
| EN-TCP-183 | XPT | MUST | SACK: TCP MUST send SACK-Permitted in SYN (and in SYN-ACK only if received); when enabled, it MUST... | T | BLK, CONF, IOP | VT-BLK-TCP-0183, VT-CONF-TCP-0183, VT-IOP-TCP-0183 | planned |
| EN-TCP-184 | XPT | SHOULD | D-SACK SHOULD be generated for received duplicates and used (on receipt) for RACK reordering window... | T | BLK, CONF, IOP | VT-BLK-TCP-0184, VT-CONF-TCP-0184, VT-IOP-TCP-0184 | planned |
| EN-TCP-185 | XPT | MUST | Timestamps: TCP MUST offer TSopt in SYN, and if both SYNs carry it MUST include TSopt in every non-RST... | T | BLK, CONF, IOP | VT-BLK-TCP-0185, VT-CONF-TCP-0185, VT-IOP-TCP-0185 | planned |
| EN-TCP-186 | XPT | MUST | TS.Recent and TSecr MUST be maintained per RFC 7323 §4.3, and PAWS MUST be applied per §5.3, including the... | T | BLK, CONF, IOP | VT-BLK-TCP-0186, VT-CONF-TCP-0186, VT-IOP-TCP-0186 | planned |
| EN-TCP-187 | XPT | MUST | Option sets MUST be configurable per socket (WS, SACK, TS can each be disabled) for interoperability... | T | BLK, CONF, IOP | VT-BLK-TCP-0187, VT-CONF-TCP-0187, VT-IOP-TCP-0187 | planned |
| EN-TCP-188 | XPT | MAY | ECN MAY be negotiated per RFC 3168 (TCP.ECN = OFF / PASSIVE (default: accept if peer requests) / ON). When... | T | BLK, CONF, IOP | VT-BLK-TCP-0188, VT-CONF-TCP-0188, VT-IOP-TCP-0188 | planned |
| EN-TCP-205 | XPT | MUST | Buffer accounting MUST charge each connection for the PBM cell bytes it holds (cell occupancy, CELL_SIZE... | T | BLK, CONF, IOP | VT-BLK-TCP-0205, VT-CONF-TCP-0205, VT-IOP-TCP-0205 | planned |
| EN-TCP-210 | XPT | MUST | The advertised receive window MUST equal free receive buffer space (rounded down to a multiple of... | T | BLK, CONF, PERF | VT-BLK-TCP-0210, VT-CONF-TCP-0210, VT-PERF-TCP-0210 | planned |
| EN-TCP-211 | XPT | MUST | TCP MUST be robust to a peer that shrinks its window: data already sent beyond the new right edge stays in... | T | BLK, CONF, PERF | VT-BLK-TCP-0211, VT-CONF-TCP-0211, VT-PERF-TCP-0211 | blocked-spec (TF-TCP-03) |
| EN-TCP-212 | XPT | MUST | Receiver SWS avoidance: the right window edge MUST only be advanced when the increase is at least... | T | BLK, CONF, PERF | VT-BLK-TCP-0212, VT-CONF-TCP-0212, VT-PERF-TCP-0212 | planned |
| EN-TCP-213 | XPT | MUST | Sender SWS avoidance: data is sent when a full SMSS can be sent, or when PUSHed (or NODELAY) and all... | T | BLK, CONF, PERF | VT-BLK-TCP-0213, VT-CONF-TCP-0213, VT-PERF-TCP-0213 | planned |
| EN-TCP-214 | XPT | MAY | Receive buffer auto-tuning MAY grow rcvbuf up to TCP.RCVBUF_MAX based on measured delivery rate x RTT,... | T | BLK, CONF, PERF | VT-BLK-TCP-0214, VT-CONF-TCP-0214, VT-PERF-TCP-0214 | planned |
| EN-TCP-220 | XPT | MUST | The Nagle algorithm MUST be implemented and enabled by default: while unacknowledged data is outstanding,... | T | BLK, CONF, PERF | VT-BLK-TCP-0220, VT-CONF-TCP-0220, VT-PERF-TCP-0220 | planned |
| EN-TCP-225 | XPT | MUST | When the peer advertises a zero window and data is queued, TCP MUST arm the persist timer (initial RTO,... | T | BLK, CONF, PERF | VT-BLK-TCP-0225, VT-CONF-TCP-0225, VT-PERF-TCP-0225 | planned |
| EN-TCP-226 | XPT | MAY | Under resource exhaustion (§15.2 pressure state CRITICAL), TCP MAY abort connections that have been in... | T | BLK, CONF, PERF | VT-BLK-TCP-0226, VT-CONF-TCP-0226, VT-PERF-TCP-0226 | planned |
| EN-TCP-230 | XPT | MUST | TCP MUST ACK at least every second full-sized segment received and MUST NOT delay an ACK more than... | T | BLK, CONF, PERF | VT-BLK-TCP-0230, VT-CONF-TCP-0230, VT-PERF-TCP-0230 | planned |
| EN-TCP-231 | XPT | MUST | TCP MUST send an immediate ACK when: an out-of-order segment arrives, a segment fills all or part of a... | T | BLK, CONF, PERF | VT-BLK-TCP-0231, VT-CONF-TCP-0231, VT-PERF-TCP-0231 | planned |
| EN-TCP-232 | XPT | SHOULD | TCP SHOULD send ACKs immediately (quick-ACK) for the first TCP.QUICKACK_SEGS (default 16) segments of a... | T | BLK, CONF, PERF | VT-BLK-TCP-0232, VT-CONF-TCP-0232, VT-PERF-TCP-0232 | planned |
| EN-TCP-233 | XPT | MUST | Window updates (no data) MUST be sent when the right edge advances by >= 2*RMSS or by RCV.BUFF/2 after the... | T | BLK, CONF, PERF | VT-BLK-TCP-0233, VT-CONF-TCP-0233, VT-PERF-TCP-0233 | planned |
| EN-TCP-240 | XPT | MUST | The TX scheduler MUST form segments of at most Eff.snd.MSS (§9) bytes of payload, limited by min(cwnd -... | T | BLK, CONF, PERF | VT-BLK-TCP-0240, VT-CONF-TCP-0240, VT-PERF-TCP-0240 | planned |
| EN-TCP-241 | XPT | SHOULD | TCP SHOULD pace transmissions at rate = k x cwnd / SRTT (k = 2 in slow start, 1.2 in congestion avoidance)... | T | BLK, CONF, PERF | VT-BLK-TCP-0241, VT-CONF-TCP-0241, VT-PERF-TCP-0241 | planned |
| EN-TCP-242 | XPT | MAY | Large-send segmentation (one TSI write split into many segments by hardware) MAY be implemented inside the... | T | BLK, CONF, PERF | VT-BLK-TCP-0242, VT-CONF-TCP-0242, VT-PERF-TCP-0242 | planned |
| EN-TCP-245 | XPT | MUST | TCP MUST accept urgent pointers of any length and MUST interpret SEG.UP as pointing to the octet following... | T | BLK, CONF, PERF | VT-BLK-TCP-0245, VT-CONF-TCP-0245, VT-PERF-TCP-0245 | planned |
| EN-TCP-260 | XPT | MUST | The MSS sent MUST be the LIF MTU minus fixed IP and TCP headers (40 IPv4, 60 IPv6) and MUST NOT include... | T | BLK, CONF | VT-BLK-TCP-0260, VT-CONF-TCP-0260 | planned |
| EN-TCP-261 | XPT | MUST | The effective send MSS MUST be recomputed on every PMTU change (IF-04 icmp_ind(PKT_TOO_BIG) after... | T | BLK, CONF | VT-BLK-TCP-0261, VT-CONF-TCP-0261 | planned |
| EN-TCP-262 | XPT | MUST | All TCP segments MUST be sent with DF (IPv4); TCP MUST NOT request L3 fragmentation. | T | BLK, CONF | VT-BLK-TCP-0262, VT-CONF-TCP-0262 | planned |
| EN-TCP-263 | XPT | SHOULD | TCP SHOULD implement Packetization Layer PMTUD (RFC 4821) as a complement to ICMP-based PMTUD: (a)... | T | BLK, CONF | VT-BLK-TCP-0263, VT-CONF-TCP-0263 | planned |
| EN-TCP-264 | XPT | MUST | IF-07 status (TsiInfo.pmtu, snd_mss) and udp_event(PMTU_CHANGED) MUST expose the current PMTU and Eff.snd.MSS. | T | BLK, CONF | VT-BLK-TCP-0264, VT-CONF-TCP-0264 | planned |

### A.7 TLS (30-tls.md)

| req_id | block | kw | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|
| EN-TLS-001 | TLS | MUST | The engine MUST implement TLS 1.3 as specified in RFC 8446, in both client and server roles. | T | BLK, CONF, IOP | VT-BLK-TLS-0001, VT-CONF-TLS-0001, VT-IOP-TLS-0001 | planned |
| EN-TLS-002 | TLS | MUST | TLS 1.2 (RFC 5246) support is OPTIONAL and is a build-time feature (FEAT_TLS12). When present it MUST be... | T | BLK, CONF, IOP | VT-BLK-TLS-0002, VT-CONF-TLS-0002, VT-IOP-TLS-0002 | planned |
| EN-TLS-003 | TLS | MUST | When TLS 1.2 is enabled, the engine MUST implement Extended Master Secret (RFC 7627) and refuse handshakes... | T | BLK, CONF, IOP | VT-BLK-TLS-0003, VT-CONF-TLS-0003, VT-IOP-TLS-0003 | planned |
| EN-TLS-004 | TLS | MUST NOT | The engine MUST NOT negotiate SSL 3.0, TLS 1.0 or TLS 1.1 (RFC 8996), and MUST reply with a... | T | BLK, CONF, IOP | VT-BLK-TLS-0004, VT-CONF-TLS-0004, VT-IOP-TLS-0004 | planned |
| EN-TLS-005 | TLS | MUST | When TLS 1.2 is supported but 1.3 is negotiable, the engine MUST implement the TLS 1.3... | T | BLK, CONF, IOP | VT-BLK-TLS-0005, VT-CONF-TLS-0005, VT-IOP-TLS-0005 | planned |
| EN-TLS-006 | TLS | MUST | TLS 1.2 key exchange MUST be ECDHE only, with AEAD ciphers only. | T | BLK, CONF, IOP | VT-BLK-TLS-0006, VT-CONF-TLS-0006, VT-IOP-TLS-0006 | planned |
| EN-TLS-010 | TLS | MUST | The engine MUST support TLS_AES_128_GCM_SHA256. | T | BLK, CONF, IOP | VT-BLK-TLS-0010, VT-CONF-TLS-0010, VT-IOP-TLS-0010 | planned |
| EN-TLS-011 | TLS | MUST | The engine MUST support TLS_AES_256_GCM_SHA384. | T | BLK, CONF, IOP | VT-BLK-TLS-0011, VT-CONF-TLS-0011, VT-IOP-TLS-0011 | planned |
| EN-TLS-012 | TLS | MUST | The host MUST be able to restrict and order the suite list per socket (TLS_CIPHERSUITES); the engine MUST... | T | BLK, CONF, IOP | VT-BLK-TLS-0012, VT-CONF-TLS-0012, VT-IOP-TLS-0012 | planned |
| EN-TLS-013 | TLS | MUST | With FEAT_TLS12, the engine MUST support 0xC02B and 0xC02F at minimum. | T | BLK, CONF, IOP | VT-BLK-TLS-0013, VT-CONF-TLS-0013, VT-IOP-TLS-0013 | planned |
| EN-TLS-014 | TLS | MUST | The engine MUST support x25519. | T | BLK, CONF, IOP | VT-BLK-TLS-0014, VT-CONF-TLS-0014, VT-IOP-TLS-0014 | planned |
| EN-TLS-015 | TLS | MUST | The engine MUST support secp256r1. | T | BLK, CONF, IOP | VT-BLK-TLS-0015, VT-CONF-TLS-0015, VT-IOP-TLS-0015 | planned |
| EN-TLS-016 | TLS | MUST | The engine MUST validate every received ECDHE public value (point on curve, not identity; for x25519... | T | BLK, CONF, IOP | VT-BLK-TLS-0016, VT-CONF-TLS-0016, VT-IOP-TLS-0016 | planned |
| EN-TLS-017 | TLS | MUST | As client, the engine MUST send exactly one key_share in the initial ClientHello (the host-preferred... | T | BLK, CONF, IOP | VT-BLK-TLS-0017, VT-CONF-TLS-0017, VT-IOP-TLS-0017 | planned |
| EN-TLS-018 | TLS | MUST | Ephemeral (EC)DHE private keys MUST be generated by the device DRBG inside SEC, MUST be used for exactly... | T | BLK, CONF, IOP | VT-BLK-TLS-0018, VT-CONF-TLS-0018, VT-IOP-TLS-0018 | planned |
| EN-TLS-020 | TLS | MUST | The engine MUST verify ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384 and rsa_pss_rsae_sha256 signatures. | T | BLK, CONF, IOP | VT-BLK-TLS-0020, VT-CONF-TLS-0020, VT-IOP-TLS-0020 | planned |
| EN-TLS-021 | TLS | MUST | The engine MUST sign with ecdsa_secp256r1_sha256 and ecdsa_secp384r1_sha384 using non-exportable keys held... | T | BLK, CONF, IOP | VT-BLK-TLS-0021, VT-CONF-TLS-0021, VT-IOP-TLS-0021 | planned |
| EN-TLS-022 | TLS | MUST | The engine MUST verify RSA keys of 2048 to 4096 bits and MUST reject RSA keys below 2048 bits and EC keys... | T | BLK, CONF, IOP | VT-BLK-TLS-0022, VT-CONF-TLS-0022, VT-IOP-TLS-0022 | planned |
| EN-TLS-024 | TLS | MUST NOT | The engine MUST verify rsa_pkcs1_sha256 signatures on certificates (advertised in... | T | BLK, CONF, IOP | VT-BLK-TLS-0024, VT-CONF-TLS-0024, VT-IOP-TLS-0024 | planned |
| EN-TLS-023 | TLS | MUST NOT | The engine MUST NOT accept SHA-1 or MD5 based signatures in CertificateVerify, ServerKeyExchange, or any... | T | BLK, CONF, IOP | VT-BLK-TLS-0023, VT-CONF-TLS-0023, VT-IOP-TLS-0023 | planned |
| EN-TLS-030 | TLS | MUST | Every TLS session MUST be bound 1:1 to a single TCP connection (TCP connection ID) for its whole lifetime. | T | BLK, CONF, FI | VT-BLK-TLS-0030, VT-CONF-TLS-0030, VT-FI-TLS-0030 | planned |
| EN-TLS-031 | TLS | MUST | The role (client or server) MUST be fixed at socket configuration: client for sockets that connect(),... | T | BLK, CONF, FI | VT-BLK-TLS-0031, VT-CONF-TLS-0031, VT-FI-TLS-0031 | planned |
| EN-TLS-032 | TLS | MUST NOT | A listening socket with TLS enabled MUST pass its TLS configuration (credential set, trust store, ALPN,... | T | BLK, CONF, FI | VT-BLK-TLS-0032, VT-CONF-TLS-0032, VT-FI-TLS-0032 | planned |
| EN-TLS-040 | TLS | MUST | The engine MUST reject records whose length exceeds the limits above with record_overflow. | T | BLK, CONF, FI | VT-BLK-TLS-0040, VT-CONF-TLS-0040, VT-FI-TLS-0040 | planned |
| EN-TLS-041 | TLS | MUST NOT | The engine MUST maintain separate 64-bit read and write sequence numbers per epoch and MUST NOT wrap them;... | T | BLK, CONF, FI | VT-BLK-TLS-0041, VT-CONF-TLS-0041, VT-FI-TLS-0041 | planned |
| EN-TLS-042 | TLS | MUST | The engine MUST enforce AEAD usage limits: for AES-GCM, initiate KeyUpdate after at most 2^24.5 full-size... | T | BLK, CONF, FI | VT-BLK-TLS-0042, VT-CONF-TLS-0042, VT-FI-TLS-0042 | planned |
| EN-TLS-043 | TLS | MUST NOT | On any AEAD authentication failure the engine MUST send bad_record_mac and tear down the session; it MUST... | T | BLK, CONF, FI | VT-BLK-TLS-0043, VT-CONF-TLS-0043, VT-FI-TLS-0043 | planned |
| EN-TLS-044 | TLS | MUST | The engine MUST deliver application plaintext to the host only after the record containing it has been... | T | BLK, CONF, FI | VT-BLK-TLS-0044, VT-CONF-TLS-0044, VT-FI-TLS-0044 | planned |
| EN-TLS-045 | TLS | MUST | The engine MUST support record_size_limit (RFC 8449) and SHOULD support max_fragment_length (RFC 6066) as... | T | BLK, CONF, FI | VT-BLK-TLS-0045, VT-CONF-TLS-0045, VT-FI-TLS-0045 | planned |
| EN-TLS-046 | TLS | MUST | In TLS 1.3, the engine MUST ignore (drop) a single change_cipher_spec record of value 0x01 received... | T | BLK, CONF, FI | VT-BLK-TLS-0046, VT-CONF-TLS-0046, VT-FI-TLS-0046 | planned |
| EN-TLS-047 | TLS | MUST NOT | The engine MUST reject zero-length handshake and alert records and MUST NOT interleave handshake messages... | T | BLK, CONF, FI | VT-BLK-TLS-0047, VT-CONF-TLS-0047, VT-FI-TLS-0047 | planned |
| EN-TLS-048 | TLS | MUST | The engine MUST handle a peer KeyUpdate (update_requested and update_not_requested) and MUST respond to... | T | BLK, CONF, FI | VT-BLK-TLS-0048, VT-CONF-TLS-0048, VT-FI-TLS-0048 | planned |
| EN-TLS-050 | TLS | MUST | The engine MUST implement the client and server state machines in §6.1 and §6.2; any message not permitted... | T | BLK, CONF | VT-BLK-TLS-0050, VT-CONF-TLS-0050 | planned |
| EN-TLS-051 | TLS | MUST | The engine MUST compute the transcript hash over all handshake messages exactly as RFC 8446 §4.4.1,... | T | BLK, CONF | VT-BLK-TLS-0051, VT-CONF-TLS-0051 | planned |
| EN-TLS-052 | TLS | MUST | The engine MUST enforce a handshake timeout (TLS_HS_TIMEOUT_MS, default 10000 ms) from handshake start to... | T | BLK, CONF | VT-BLK-TLS-0052, VT-CONF-TLS-0052 | planned |
| EN-TLS-053 | TLS | MUST | The engine MUST bound the total size of a single handshake message (TLS_MAX_HS_MSG, default 16384, maximum... | T | BLK, CONF | VT-BLK-TLS-0053, VT-CONF-TLS-0053 | planned |
| EN-TLS-054 | TLS | MUST | Finished verification MUST use a constant-time comparison. | T | BLK, CONF | VT-BLK-TLS-0054, VT-CONF-TLS-0054 | planned |
| EN-TLS-055 | TLS | MUST | The engine MUST ignore unknown extensions in ClientHello (server) and MUST abort with... | T | BLK, CONF | VT-BLK-TLS-0055, VT-CONF-TLS-0055 | planned |
| EN-TLS-056 | TLS | MUST | As client the engine MUST include GREASE values (RFC 8701) unless TLS_GREASE is disabled; as server it... | T | BLK, CONF | VT-BLK-TLS-0056, VT-CONF-TLS-0056 | planned |
| EN-TLS-060 | TLS | MUST NOT | All TLS secrets (ECDHE shared secret, early/handshake/master secrets, traffic secrets, traffic keys/IVs,... | T | BLK, CONF, SEC | VT-BLK-TLS-0060, VT-CONF-TLS-0060, VT-SEC-TLS-0060 | planned |
| EN-TLS-061 | TLS | MUST | Each secret MUST be zeroized as soon as the RFC 8446 schedule no longer needs it (e.g., handshake secrets... | T | BLK, CONF, SEC | VT-BLK-TLS-0061, VT-CONF-TLS-0061, VT-SEC-TLS-0061 | planned |
| EN-TLS-062 | TLS | MUST NOT | Key logging (SSLKEYLOGFILE-style) MUST NOT exist in production firmware; it MAY exist only when the device... | T | SEC, PSI | VT-SEC-TLS-0062, VT-PSI-TLS-0062 | planned; TEST lifecycle part needed (OI-VER-21) |
| EN-TLS-063 | TLS | MUST | The engine MUST support resumption via NewSessionTicket in both roles, with psk_dhe_ke as the default and... | T | BLK, CONF, SEC | VT-BLK-TLS-0063, VT-CONF-TLS-0063, VT-SEC-TLS-0063 | planned |
| EN-TLS-064 | TLS | MUST | As server, tickets MUST be self-encrypted with a Session Ticket Encryption Key (STEK) held in KS... | T | BLK, CONF, SEC | VT-BLK-TLS-0064, VT-CONF-TLS-0064, VT-SEC-TLS-0064 | planned |
| EN-TLS-065 | TLS | MUST NOT | Ticket lifetime MUST NOT exceed 7 days (604800 s) and defaults to 7200 s; the engine MUST reject tickets... | T | BLK, CONF, SEC | VT-BLK-TLS-0065, VT-CONF-TLS-0065, VT-SEC-TLS-0065 | planned |
| EN-TLS-066 | TLS | MUST NOT | As client, cached tickets MUST be bound to (SNI, ALPN set, credential set, trust store ID) and MUST NOT be... | T | BLK, CONF, SEC | VT-BLK-TLS-0066, VT-CONF-TLS-0066, VT-SEC-TLS-0066 | planned |
| EN-TLS-067 | TLS | MUST | PSK binders MUST be verified (server) before any use of the PSK, using constant-time comparison. | T | BLK, CONF, SEC | VT-BLK-TLS-0067, VT-CONF-TLS-0067, VT-SEC-TLS-0067 | planned |
| EN-TLS-068 | TLS | MUST | The server MUST re-validate on resumption that the ticket's original peer authentication (client cert, if... | T | BLK, CONF, SEC | VT-BLK-TLS-0068, VT-CONF-TLS-0068, VT-SEC-TLS-0068 | planned |
| EN-TLS-070 | TLS | MUST | 0-RTT MUST be disabled by default in both roles. | T | CONF, SEC | VT-CONF-TLS-0070, VT-SEC-TLS-0070 | planned |
| EN-TLS-071 | TLS | MUST NOT | As client, the engine MUST send early data only if the host set TLS_EARLY_DATA=1 on the socket and... | T | CONF, SEC | VT-CONF-TLS-0071, VT-SEC-TLS-0071 | planned |
| EN-TLS-072 | TLS | MUST | As server, the engine MUST accept early data only if the host enabled TLS_EARLY_DATA on the listening... | T | CONF, SEC | VT-CONF-TLS-0072, VT-SEC-TLS-0072 | planned |
| EN-TLS-073 | TLS | MUST | Early data delivered to a server host MUST be flagged (MSG_TLS_EARLY on recv) so the application can apply... | T | CONF, SEC | VT-CONF-TLS-0073, VT-SEC-TLS-0073 | planned |
| EN-TLS-074 | TLS | MUST NOT | 0-RTT MUST NOT be used with TLS 1.2 and MUST NOT be accepted when the ticket was issued with a different... | T | CONF, SEC | VT-CONF-TLS-0074, VT-SEC-TLS-0074 | planned |
| EN-TLS-080 | TLS | MUST NOT | As client, if the host sets TLS_SNI the engine MUST send it in server_name, and MUST use it (unless... | T | CONF, IOP | VT-CONF-TLS-0080, VT-IOP-TLS-0080 | planned |
| EN-TLS-081 | TLS | MUST | As server, the engine MUST select the credential set whose SNI pattern list matches the received... | T | CONF, IOP | VT-CONF-TLS-0081, VT-IOP-TLS-0081 | planned |
| EN-TLS-082 | TLS | MUST | As client, the engine MUST abort with no_application_protocol-semantics error EN_TLS_ERR_ALPN if the... | T | CONF, IOP | VT-CONF-TLS-0082, VT-IOP-TLS-0082 | planned |
| EN-TLS-083 | TLS | MUST | As server, if the client offers ALPN and the socket has an ALPN list with no overlap, the engine MUST send... | T | CONF, IOP | VT-CONF-TLS-0083, VT-IOP-TLS-0083 | planned |
| EN-TLS-090 | TLS | MUST | The engine MUST validate peer certificate chains per RFC 5280 §6 against the trust store bound to the... | T | BLK, CONF | VT-BLK-TLS-0090, VT-CONF-TLS-0090 | planned |
| EN-TLS-091 | TLS | MUST | The engine MUST reject any certificate with an unrecognized critical extension. | T | BLK, CONF | VT-BLK-TLS-0091, VT-CONF-TLS-0091 | planned |
| EN-TLS-092 | TLS | MUST | Maximum chain depth (excluding trust anchor) MUST be enforced: default 4, configurable 1–8 (TLS_VERIFY_DEPTH). | T | BLK, CONF | VT-BLK-TLS-0092, VT-CONF-TLS-0092 | planned |
| EN-TLS-093 | TLS | MUST | The engine MUST support DER-encoded X.509v3 certificates up to TLS_MAX_CERT_LEN (default 4096 bytes each)... | T | BLK, CONF | VT-BLK-TLS-0093, VT-CONF-TLS-0093 | planned |
| EN-TLS-094 | TLS | MUST NOT | The engine MUST perform server identity checking per RFC 6125 / RFC 9525: match the reference identity... | T | BLK, CONF | VT-BLK-TLS-0094, VT-CONF-TLS-0094 | planned |
| EN-TLS-095 | TLS | MUST | The default verify mode for client sockets MUST be REQUIRED; mode NONE MUST be refused with... | T | BLK, CONF | VT-BLK-TLS-0095, VT-CONF-TLS-0095 | planned |
| EN-TLS-096 | TLS | MUST | Validity checks MUST use the device trusted time (SEC §5.6 / MGT); if trusted time is not available the... | T | BLK, CONF | VT-BLK-TLS-0096, VT-CONF-TLS-0096 | planned |
| EN-TLS-097 | TLS | MUST | As client, when TLS_OCSP_STAPLE=REQUIRE the engine MUST request status_request and MUST fail if no valid... | T | BLK, CONF | VT-BLK-TLS-0097, VT-CONF-TLS-0097 | planned |
| EN-TLS-100 | TLS | MUST | As server, when verify mode is OPTIONAL or REQUIRED the engine MUST send CertificateRequest with... | T | BLK, CONF | VT-BLK-TLS-0100, VT-CONF-TLS-0100 | planned |
| EN-TLS-101 | TLS | MUST | As client, on CertificateRequest the engine MUST select the socket credential set whose key type satisfies... | T | BLK, CONF | VT-BLK-TLS-0101, VT-CONF-TLS-0101 | planned |
| EN-TLS-102 | TLS | MUST NOT | Client-certificate private-key operations (CertificateVerify) MUST be performed inside SEC using a KS key... | T | BLK, CONF | VT-BLK-TLS-0102, VT-CONF-TLS-0102 | planned |
| EN-TLS-103 | TLS | MUST NOT | Post-handshake client authentication (RFC 8446 §4.6.2) MUST NOT be offered or accepted in v1 (the client... | T | BLK, CONF | VT-BLK-TLS-0103, VT-CONF-TLS-0103 | planned |
| EN-TLS-110 | TLS | MUST NOT | The provisioning interface MUST NOT provide any command that returns private-key material, PSK material,... | T | HDRV, CONF | VT-HDRV-TLS-0110, VT-CONF-TLS-0110 | planned |
| EN-TLS-111 | TLS | MUST | CRED_SET_CREATE MUST fail with EN_TLS_ERR_CRED_MISMATCH if the leaf certificate's public key does not... | T | HDRV, CONF | VT-HDRV-TLS-0111, VT-CONF-TLS-0111 | planned |
| EN-TLS-112 | TLS | MUST NOT | Credential and trust-store changes MUST NOT affect sessions already past ServerHello; they apply to new... | T | HDRV, CONF | VT-HDRV-TLS-0112, VT-CONF-TLS-0112 | planned |
| EN-TLS-113 | TLS | MUST | Provisioning commands that modify credentials MUST be authorized per SEC §6.6 (host privilege level... | T | HDRV, CONF | VT-HDRV-TLS-0113, VT-CONF-TLS-0113 | planned |
| EN-TLS-120 | TLS | MUST | All TLS options except TLS_KEY_UPDATE, gets, and TLS_HANDSHAKE MUST be rejected with EN_TLS_ERR_STATE once... | T | HDRV, CONF | VT-HDRV-TLS-0120, VT-CONF-TLS-0120 | planned |
| EN-TLS-121 | TLS | MUST | A peer's close_notify MUST be reported to the host as orderly EOF (recv returns 0); a TCP FIN without... | T | HDRV, CONF | VT-HDRV-TLS-0121, VT-CONF-TLS-0121 | planned |
| EN-TLS-122 | TLS | MUST | Every handshake or record failure MUST be reported to the host with a TLS error code (§13.1) plus, when... | T | HDRV, CONF | VT-HDRV-TLS-0122, VT-CONF-TLS-0122 | planned |
| EN-TLS-130 | TLS | MUST | The engine MUST send the most specific alert in RFC 8446 §6.2 for the detected condition, as mapped in... | T | CONF, FI | VT-CONF-TLS-0130, VT-FI-TLS-0130 | planned |
| EN-TLS-131 | TLS | MUST NOT | Alerts MUST NOT disclose additional information (no free text); for time-source failures and local... | T | CONF, FI | VT-CONF-TLS-0131, VT-FI-TLS-0131 | planned |
| EN-TLS-132 | TLS | MUST | The engine MUST treat any received alert other than close_notify and user_canceled as fatal in TLS 1.3;... | T | CONF, FI | VT-CONF-TLS-0132, VT-FI-TLS-0132 | planned |
| EN-TLS-133 | TLS | MUST | The engine MUST rate-limit warning-level alerts in TLS 1.2 (abort after 4 consecutive warnings without... | T | CONF, FI | VT-CONF-TLS-0133, VT-FI-TLS-0133 | blocked-spec (TF-TLS-04) |
| EN-TLS-140 | TLS | MUST NOT | The engine MUST NOT advertise receive credit to TCP beyond its free TLS receive-buffer space (one max... | T | BLK | VT-BLK-TLS-0140 | planned |
| EN-TLS-141 | TLS | MUST | The engine MUST support ciphertext arriving in arbitrary fragmentation (records split across or coalesced... | T | BLK | VT-BLK-TLS-0141 | planned |
| EN-TLS-142 | TLS | MUST NOT | The engine MUST access all key material only by KS handle through IF-TLS-CE/IF-TLS-KS; it MUST NOT hold... | T | BLK | VT-BLK-TLS-0142 | planned |
| EN-TLS-143 | TLS | MUST | The engine MUST tolerate asynchronous CE completion and MUST process records of one session in order. | T | BLK | VT-BLK-TLS-0143 | planned |
| EN-TLS-150 | TLS | MUST | The engine MUST enforce all limits in this section deterministically and fail new handshakes with... | T | FI, PERF | VT-FI-TLS-0150, VT-PERF-TLS-0150 | blocked-spec (TF-TLS-05) |
| EN-TLS-151 | TLS | MUST | Handshake memory MUST be reclaimed when a session reaches CONNECTED, CLOSED or ERROR. | T | FI, PERF | VT-FI-TLS-0151, VT-PERF-TLS-0151 | planned |
| EN-TLS-152 | TLS | MUST | The engine MUST bound per-peer pre-authentication work: at most TLS_MAX_HANDSHAKES concurrent server... | T | FI, PERF | VT-FI-TLS-0152, VT-PERF-TLS-0152 | planned |
| EN-TLS-160 | TLS | MUST | The implementation MUST pass the BoringSSL BoGo runner TLS 1.3 test suite subset applicable to the... | T | CONF | VT-CONF-TLS-0160 | planned |
| EN-TLS-161 | TLS | MUST | Crypto primitives MUST pass Project Wycheproof vectors for AES-GCM, ChaCha20-Poly1305, ECDSA, ECDH (P-256,... | T | BLK | VT-BLK-TLS-0161 | planned |
| EN-TLS-162 | TLS | MUST | Interoperability MUST be demonstrated in both roles against current OpenSSL, BoringSSL, wolfSSL, mbedTLS,... | T, D | IOP | VT-IOP-TLS-0162 | planned |
| EN-TLS-163 | TLS | MUST | The certificate validator MUST pass a path-validation test corpus (e.g., x509-limbo or NIST PKITS subset)... | T | BLK, CONF | VT-BLK-TLS-0163, VT-CONF-TLS-0163 | planned |
| EN-TLS-164 | TLS | MUST | The record and handshake parsers MUST be fuzzed (coverage-guided, on the firmware model) with no crashes,... | T | FI | VT-FI-TLS-0164 | planned |
| EN-TLS-165 | TLS | MUST | Every requirement ID in this file MUST map to at least one test in VER/50's conformance matrix. | I | STA | VI-TLS-0165 | planned |

### A.8 SEC (31-security.md)

| req_id | block | kw | summary | method | level | test_ids | status |
|---|---|---|---|---|---|---|---|
| EN-SEC-001 | CRY | MUST | All algorithms in this table marked for signing, key agreement, wrapping and DRBG MUST be implemented... | I, T | STA, BLK | VI-SEC-0001, VT-BLK-SEC-0001 | planned |
| EN-SEC-002 | CRY | MUST NOT | The device MUST NOT implement or expose MD5, SHA-1, DES/3DES, RC4, or RSA < 2048 for any security function. | I, T | STA, BLK | VI-SEC-0002, VT-BLK-SEC-0002 | planned |
| EN-SEC-010 | CRY | MUST | CE MUST provide AES-GCM (128/256-bit keys, 96-bit IV, 128-bit tag) and SHA-256/384 with HMAC and... | T | BLK | VT-BLK-SEC-0010 | planned |
| EN-SEC-011 | CRY | MUST | CE MUST sustain line-rate bulk AEAD: ≥ 1 Gb/s full-duplex (2 Gb/s aggregate) AES-128-GCM at 1500-byte... | T | BLK | VT-BLK-SEC-0011 | planned |
| EN-SEC-012 | CRY | MUST | PKA MUST provide ECDSA sign/verify and ECDH on P-256 and P-384, X25519, and RSA public-key verification... | T | BLK | VT-BLK-SEC-0012 | planned |
| EN-SEC-013 | CRY | MUST | CE/PKA MUST accept keys only by KS slot handle over the internal key bus; there MUST be no register or... | T | BLK | VT-BLK-SEC-0013 | planned |
| EN-SEC-014 | CRY | MUST | CE MUST support at least CE_CHANNELS = 8 independent command channels, and each operation MUST be tagged... | T | BLK | VT-BLK-SEC-0014 | planned |
| EN-SEC-015 | CRY | MUST | Each engine MUST run known-answer self-tests (KATs) at power-up before first use and on demand via MGT; on... | T | BLK | VT-BLK-SEC-0015 | planned |
| EN-SEC-016 | CRY | MUST | ECDSA signing MUST use deterministic nonces with additional randomness (RFC 6979 §3.6 hedged) or DRBG... | T | BLK | VT-BLK-SEC-0016 | planned |
| EN-SEC-017 | CRY | MUST | CE MUST enforce the KS policy of every key handle on every operation (usage flags, algorithm binding,... | T | BLK | VT-BLK-SEC-0017 | planned |
| EN-SEC-020 | CRY | MUST | The device MUST include a physical noise source designed and characterized per NIST SP 800-90B, with a... | T, A | BLK, PSI | VT-BLK-SEC-0020, VT-PSI-SEC-0020 | planned |
| EN-SEC-021 | CRY | MUST | TRNG output MUST be conditioned by a vetted conditioning function (SP 800-90B §3.1.5, e.g., AES-CBC-MAC or... | T, A | BLK, PSI | VT-BLK-SEC-0021, VT-PSI-SEC-0021 | planned |
| EN-SEC-022 | CRY | MUST | The TRNG MUST implement continuous Repetition Count Test and Adaptive Proportion Test (SP 800-90B §4.4)... | T, A | BLK, PSI | VT-BLK-SEC-0022, VT-PSI-SEC-0022 | planned |
| EN-SEC-023 | CRY | MUST | On health-test failure the TRNG MUST stop supplying entropy, set TRNG_FAIL, and the DRBG MUST refuse to... | T, A | BLK, PSI | VT-BLK-SEC-0023, VT-PSI-SEC-0023 | planned |
| EN-SEC-024 | CRY | MUST | The DRBG MUST be CTR_DRBG with AES-256 and derivation function (SP 800-90A Rev.1), instantiated with ≥ 384... | T, A | BLK, PSI | VT-BLK-SEC-0024, VT-PSI-SEC-0024 | planned |
| EN-SEC-025 | CRY | MUST | The DRBG MUST reseed from the TRNG at least every 2^20 generate requests and at least every 60 s of... | T, A | BLK, PSI | VT-BLK-SEC-0025, VT-PSI-SEC-0025 | blocked-dft on P-SIL (TF-SEC-05) |
| EN-SEC-026 | CRY | MUST NOT | All key generation (device identity, credential keys, ephemeral ECDHE, STEK, IVs/nonces requiring... | T, A | BLK, PSI | VT-BLK-SEC-0026, VT-PSI-SEC-0026 | planned |
| EN-SEC-027 | CRY | MUST | SEC MUST provide at least 4 monotonic counters that never decrease across power cycles: 2 OTP-backed... | T, A | BLK, PSI | VT-BLK-SEC-0027, VT-PSI-SEC-0027 | planned |
| EN-SEC-028 | CRY | MUST | time_now() MUST report trusted=false until time has been set since boot, and MUST never return a value... | T, A | BLK, PSI | VT-BLK-SEC-0028, VT-PSI-SEC-0028 | planned |
| EN-SEC-030 | KEY | MUST NOT | Keys of any class other than PUBLIC MUST NOT be exportable in plaintext: KS MUST offer no command,... | T | BLK, SEC | VT-BLK-SEC-0030, VT-SEC-SEC-0030 | planned |
| EN-SEC-031 | KEY | MUST NOT | Key attributes (class, algorithm, usage flags, domain binding, persistence, exportable=0) MUST be fixed at... | T | BLK, SEC | VT-BLK-SEC-0031, VT-SEC-SEC-0031 | planned |
| EN-SEC-032 | KEY | MUST | KS MUST support ≥ 16 persistent CREDENTIAL slots, ≥ 4 SERVICE slots, and ≥ (TLS_MAX_SESSIONS × 12)... | T | BLK, SEC | VT-BLK-SEC-0032, VT-SEC-SEC-0032 | planned |
| EN-SEC-033 | KEY | MUST | The HUK MUST be unique per device, generated from an on-die TRNG or PUF (never injected by a tester in a... | T | BLK, SEC | VT-BLK-SEC-0033, VT-SEC-SEC-0033 | planned |
| EN-SEC-034 | KEY | MUST | Derived keys MUST be derived with SP 800-108 KDF (HMAC-SHA-256, counter mode) using distinct labels per... | T | BLK, SEC | VT-BLK-SEC-0034, VT-SEC-SEC-0034 | planned |
| EN-SEC-035 | KEY | MUST | Handles MUST include a generation counter so a stale handle after deletion/reuse is rejected (BAD_HANDLE). | T | BLK, SEC | VT-BLK-SEC-0035, VT-SEC-SEC-0035 | planned |
| EN-SEC-036 | KEY | MUST | Persistent non-PUBLIC keys MUST be stored outside SEC only as blobs wrapped with the Storage KEK using... | T | BLK, SEC | VT-BLK-SEC-0036, VT-SEC-SEC-0036 | planned |
| EN-SEC-037 | KEY | MUST | Persistent credential/trust-store metadata (TLS §12) MUST be integrity-protected (MAC with a KS-derived... | T | BLK, SEC | VT-BLK-SEC-0037, VT-SEC-SEC-0037 | planned |
| EN-SEC-038 | KEY | MUST | KS MUST enforce domain binding: EPHEMERAL keys bound to one TLS session ID; TLS_ONLY keys usable only by... | T | BLK, SEC | VT-BLK-SEC-0038, VT-SEC-SEC-0038 | planned |
| EN-SEC-039 | KEY | MUST | Host commands that create, delete or import keys and credentials MUST require the host privilege... | T | BLK, SEC | VT-BLK-SEC-0039, VT-SEC-SEC-0039 | planned |
| EN-SEC-040 | KEY | MUST | SEC MUST zeroize EPHEMERAL keys on session end, all secure key RAM on reset, on entering SEC_FAULT, on... | T | BLK, SEC | VT-BLK-SEC-0040, VT-SEC-SEC-0040 | planned |
| EN-SEC-041 | KEY | MUST | A host-invoked SEC_ZEROIZE_ALL command (CRED_ADMIN) MUST destroy all CREDENTIAL and SERVICE keys and their... | T | BLK, SEC | VT-BLK-SEC-0041, VT-SEC-SEC-0041 | planned |
| EN-SEC-050 | KEY | MUST | Each device MUST hold a factory DevID (IEEE 802.1AR-style) key pair (ECDSA P-384, IDENTITY class, FACTORY... | T, D | PSI | VT-PSI-SEC-0050 | planned |
| EN-SEC-051 | KEY | MUST NOT | The DevID private key MUST NOT ever exist outside SEC, including during manufacturing. | T, D | PSI | VT-PSI-SEC-0051 | planned |
| EN-SEC-052 | KEY | MUST | The device MUST offer an attestation command (SEC_ATTEST(nonce[32])) returning a signature by the DevID... | T, D | PSI | VT-PSI-SEC-0052 | planned |
| EN-SEC-060 | BOOT | MUST | SROM MUST be immutable mask ROM and MUST be the only code executed out of reset. | T | DEV, SEC | VT-DEV-SEC-0060, VT-SEC-SEC-0060 | planned |
| EN-SEC-061 | BOOT | MUST | SROM MUST verify the BL2 image signature (ECDSA P-384 / SHA-384) against a root public key whose SHA-384... | T | DEV, SEC | VT-DEV-SEC-0061, VT-SEC-SEC-0061 | planned |
| EN-SEC-062 | BOOT | MUST | OTP MUST hold ≥ 4 ROTPK hash slots with per-slot revocation fuses; revocation of slot i MUST be possible... | T | DEV, SEC | VT-DEV-SEC-0062, VT-SEC-SEC-0062 | planned |
| EN-SEC-063 | BOOT | MUST | Each boot stage MUST verify the next stage's signature, image type, hardware compatibility ID and... | T | DEV, SEC | VT-DEV-SEC-0063, VT-SEC-SEC-0063 | planned |
| EN-SEC-064 | BOOT | MUST NOT | On verification failure in SECURED state, the boot stage MUST NOT execute the image and MUST try the... | T | DEV, SEC | VT-DEV-SEC-0064, VT-SEC-SEC-0064 | planned |
| EN-SEC-065 | BOOT | MUST | Boot measurement (SHA-384 of each verified image) MUST be recorded in SEC for attestation (§7). | T | DEV, SEC | VT-DEV-SEC-0065, VT-SEC-SEC-0065 | planned |
| EN-SEC-066 | BOOT | MUST | Before main firmware starts, the bootloader MUST set the one-way boot-complete latch, after which... | T | DEV, SEC | VT-DEV-SEC-0066, VT-SEC-SEC-0066 | planned |
| EN-SEC-067 | BOOT | MUST | Signing private keys MUST be held in an HSM; the spec requires the image tooling to support M-of-N... | T | DEV, SEC | VT-DEV-SEC-0067, VT-SEC-SEC-0067 | planned |
| EN-SEC-068 | BOOT | MUST | Each image header MUST carry a 32-bit security version (SVN); boot MUST refuse any image whose SVN is... | T | DEV, SEC | VT-DEV-SEC-0068, VT-SEC-SEC-0068 | planned |
| EN-SEC-069 | BOOT | MUST | The OTP anti-rollback counter MUST advance (thermometer-coded fuses, ≥ 64 increments per image type for... | T | DEV, SEC | VT-DEV-SEC-0069, VT-SEC-SEC-0069 | planned |
| EN-SEC-070 | BOOT | MUST | Lifecycle state MUST be encoded in OTP such that transitions are one-way (forward only) and any... | T | PSI, SEC | VT-PSI-SEC-0070, VT-SEC-SEC-0070 | planned |
| EN-SEC-071 | BOOT | MUST | Transition SECURED → RMA MUST require an RMA token signed by a manufacturer RMA key bound to the device... | T | PSI, SEC | VT-PSI-SEC-0071, VT-SEC-SEC-0071 | planned |
| EN-SEC-072 | BOOT | MUST NOT | Production firmware MUST refuse to operate network-facing TLS in TEST or RAW state, unless the image is a... | T | PSI, SEC | VT-PSI-SEC-0072, VT-SEC-SEC-0072 | blocked-spec (TF-SEC-09) |
| EN-SEC-080 | BOOT | MUST | The device MUST accept firmware only via the authenticated update path; images MUST be fully verified... | T | DEV, FI, SEC | VT-DEV-SEC-0080, VT-FI-SEC-0080, VT-SEC-SEC-0080 | planned |
| EN-SEC-081 | BOOT | MUST | The device MUST keep two firmware slots (A/B) for main firmware so that the running image is never... | T | DEV, FI, SEC | VT-DEV-SEC-0081, VT-FI-SEC-0081, VT-SEC-SEC-0081 | planned |
| EN-SEC-082 | BOOT | MUST | A newly activated image MUST boot in TRIAL state with a bounded attempt count (default 3) and an armed... | T | DEV, FI, SEC | VT-DEV-SEC-0082, VT-FI-SEC-0082, VT-SEC-SEC-0082 | planned |
| EN-SEC-083 | BOOT | MUST | The AR counter MUST be advanced only after COMMIT (EN-SEC-069), so revert remains possible until then. | T | DEV, FI, SEC | VT-DEV-SEC-0083, VT-FI-SEC-0083, VT-SEC-SEC-0083 | planned |
| EN-SEC-084 | BOOT | MUST | Firmware update commands MUST require host privilege FW_ADMIN [PROPOSED → REG/40] and be logged to MGT... | T | DEV, FI, SEC | VT-DEV-SEC-0084, VT-FI-SEC-0084, VT-SEC-SEC-0084 | planned |
| EN-SEC-085 | BOOT | MUST | Downgrade to a lower firmware version with SVN ≥ AR counter MAY be allowed by policy... | T | DEV, FI, SEC | VT-DEV-SEC-0085, VT-FI-SEC-0085, VT-SEC-SEC-0085 | planned |
| EN-SEC-086 | BOOT | MUST | If no slot verifies, the device MUST enter recovery mode: a minimal signed recovery image (or... | T | DEV, FI, SEC | VT-DEV-SEC-0086, VT-FI-SEC-0086, VT-SEC-SEC-0086 | planned |
| EN-SEC-087 | BOOT | MUST | Recovery images MUST pass the same signature and anti-rollback checks as normal images. | T | DEV, FI, SEC | VT-DEV-SEC-0087, VT-FI-SEC-0087, VT-SEC-SEC-0087 | planned |
| EN-SEC-090 | BOOT | MUST | In SECURED state, JTAG/SWD and any manufacturing test or scan interface MUST be disabled in hardware out... | T | PSI, SEC | VT-PSI-SEC-0090, VT-SEC-SEC-0090 | planned |
| EN-SEC-091 | BOOT | MUST | Authenticated debug unlock in SECURED MUST use a challenge-response: SCTL emits a 32-byte DRBG nonce +... | T | PSI, SEC | VT-PSI-SEC-0091, VT-SEC-SEC-0091 | planned |
| EN-SEC-092 | BOOT | MUST | Any debug unlock in SECURED MUST be recorded (audit monotonic counter + MGT event) and MUST be reflected... | T | PSI, SEC | VT-PSI-SEC-0092, VT-SEC-SEC-0092 | planned |
| EN-SEC-093 | BOOT | MUST | Scan chains MUST exclude or reset key-holding flops when scan mode is entered. | T | PSI, SEC | VT-PSI-SEC-0093, VT-SEC-SEC-0093 | planned |
| EN-SEC-094 | BOOT | MUST NOT | Production firmware MUST NOT expose an interactive shell on UART/console, and no log or telemetry output... | T | PSI, SEC | VT-PSI-SEC-0094, VT-SEC-SEC-0094 | planned |
| EN-SEC-100 | CRY | MUST | All operations on secret data (AES, GHASH, ChaCha/Poly1305, HMAC, ECC scalar multiplication, ECDSA, RSA... | A, T | BLK, SEC, PSI | VT-BLK-SEC-0100, VT-SEC-SEC-0100, VT-PSI-SEC-0100 | blocked-spec (TF-SEC-02) |
| EN-SEC-101 | CRY | MUST | ECC scalar multiplication MUST use a regular ladder/fixed-window algorithm with scalar blinding and... | A, T | BLK, SEC, PSI | VT-BLK-SEC-0101, VT-SEC-SEC-0101, VT-PSI-SEC-0101 | planned |
| EN-SEC-102 | CRY | MUST | AES hardware MUST include first-order DPA countermeasures (masking or equivalent) for keys of IDENTITY,... | A, T | BLK, SEC, PSI | VT-BLK-SEC-0102, VT-SEC-SEC-0102, VT-PSI-SEC-0102 | planned |
| EN-SEC-103 | CRY | MUST | SEC MUST include voltage, clock-glitch and temperature sensors; triggering MUST cause zeroization of... | A, T | BLK, SEC, PSI | VT-BLK-SEC-0103, VT-SEC-SEC-0103, VT-PSI-SEC-0103 | blocked-spec (TF-SEC-03) |
| EN-SEC-104 | CRY | MUST | Security-critical decisions in SROM/BL2 (signature result, lifecycle, debug enable) MUST be... | I, A | STA | VI-SEC-0104 | planned; method I+A (TF-SEC-04) |
| EN-SEC-105 | CRY | MUST | Signature generation MUST be followed by verification (EN-SEC-016) and RSA-CRT results verified, to defeat... | T | BLK, SEC | VT-BLK-SEC-0105, VT-SEC-SEC-0105 | planned |
| EN-SEC-110 | system | MUST NOT | Host DMA MUST be restricted by the host interface to host-designated buffer regions; the device MUST NOT... | T | DEV, SEC | VT-DEV-SEC-0110, VT-SEC-SEC-0110 | planned |
| EN-SEC-111 | system | MUST | All host mailbox commands MUST be length- and range-checked before processing; malformed commands MUST... | T | DEV, SEC | VT-DEV-SEC-0111, VT-SEC-SEC-0111 | planned |
| EN-SEC-112 | system | MUST | Main firmware MUST run with an MPU/MMU configuration enforcing W^X and separating network-parsing tasks... | T | DEV, SEC | VT-DEV-SEC-0112, VT-SEC-SEC-0112 | planned |
| EN-SEC-113 | system | MUST NOT | Plaintext socket data for one connection MUST NOT be readable by another connection's context; buffers... | T | DEV, SEC | VT-DEV-SEC-0113, VT-SEC-SEC-0113 | planned |
| EN-SEC-120 | system | MUST | CE/PKA implementations MUST pass NIST ACVP/CAVP vectors and Wycheproof vectors for every algorithm in §3. | T | BLK, SEC, PSI | VT-BLK-SEC-0120, VT-SEC-SEC-0120, VT-PSI-SEC-0120 | planned |
| EN-SEC-121 | system | MUST | The TRNG MUST be validated with SP 800-90B entropy assessment on raw data from ≥ 3 silicon lots across... | T | BLK, SEC, PSI | VT-BLK-SEC-0121, VT-SEC-SEC-0121, VT-PSI-SEC-0121 | planned; TF-SEC-08 |
| EN-SEC-122 | system | MUST | Secure boot MUST be tested with: bad signature, revoked ROTPK, wrong HW ID, lower SVN, truncated image,... | T | BLK, SEC, PSI | VT-BLK-SEC-0122, VT-SEC-SEC-0122, VT-PSI-SEC-0122 | planned |
| EN-SEC-123 | system | MUST | Key non-exportability MUST be verified by negative tests on every host command, register, DMA window and... | T | BLK, SEC, PSI | VT-BLK-SEC-0123, VT-SEC-SEC-0123, VT-PSI-SEC-0123 | planned; parts per lifecycle (TF-SEC-06) |
| EN-SEC-124 | system | MUST | Constant-time behavior MUST be verified (e.g., dudect-style statistical timing on the CE model and... | T, A | BLK, SEC, PSI | VT-BLK-SEC-0124, VT-SEC-SEC-0124, VT-PSI-SEC-0124 | planned |
| EN-SEC-125 | system | MUST | Every requirement ID in this file MUST map to at least one test in VER/50. | I | STA | VI-SEC-0125 | planned |

---

## 17. Open issues

Each open issue names the module or person whose decision is needed. "Proposal" items are VER's
design-for-test asks (Section 9) and spec-format asks. They become binding only when the owner adopts them.

| ID | Issue | VER assumption in this draft | Needs (owner) |
|----|-------|------------------------------|---------------|
| OI-VER-01 | The conformance matrix must be populated as modules land. At this draft: ARCH, IFC, PHY, L3, TLS, SEC are traced in Appendix A; TCP is traced as far as the partial file allowed; MAC, HIF, MEM, REG, API, MGT are placeholders (Section 12.5). Every MUST in every module must map to >= 1 verification item (EN-VER-050) | Re-trace on every spec change (EN-VER-051) | All module owners (land files); VER (trace) |
| OI-VER-02 | Terminology alignment with ARCH/IFC. This draft adopts the ARCH block names and IFC IF-IDs (OI-ARCH-14 closed from VER's side). The remaining provisional names are in sibling files (L3, TCP, TLS, SEC, PHY) | IFC Section 4.3 mapping is authoritative for traceability | L3, TCP, TLS, SEC, PHY owners (rename); Systems Architect |
| OI-VER-03 | Interface assertion properties: EN-IFC-023 says owners SHOULD define assertion properties. VER proposes MUST, so that each IF-NN has an owner-approved assertion set (EN-VER-017) | VER writes assertion sets from IFC + owner prose; owners review | Systems Architect (IFC); all interface owners |
| OI-VER-04 | DFT-01 loopbacks. PHY has accepted (EN-PHY-220..222). Still needed: MAC internal loopback (MAC 11), HIF DMA loopback (HIF 12), NET/XPT on-device socket loopback (L3/TCP) | Tests requiring them are `blocked-dft` | Hardware Engineer (MAC, HIF); Protocol Stack Engineer |
| OI-VER-05 | DFT-02/DFT-08 counters and drop-reason codes. L3 (EN-L3-560) and PHY have them; IFC EN-IFC-023 has per-channel counters. Still needed: MAC, TCP (Section 17 pending), TLS (counter set in Section 15.4 has no IDs), PBM, HIF, plus a uniform drop-reason enumeration | Oracle O4 uses whatever counters exist | Hardware Engineer; Protocol Stack Engineer; Security Engineer; Host SW Interface Engineer (MGT) |
| OI-VER-06 | DFT-03 error-injection registers. PHY has `PHY_FAULT_INJ`. Needed: PBM ECC injection, HIF DMA error forcing, CRY tag-fail/engine-error/RNG-health forcing, MAC TX FCS corruption, REG mailbox timeout, all gated by test mode | FI at DEV via BFMs only until accepted | Hardware Engineer (MEM, HIF, MAC); Security Engineer (SEC); Host SW Interface Engineer (REG) |
| OI-VER-07 | DFT-04 trace. IF-20 (owner MGT) exists and is lossy by design. VER asks for a test-mode lossless (backpressure) option, a timestamp source shared with IF-19, and per-block source masks | Lossy trace used only for triage, never as an oracle | Host SW Interface Engineer (MGT) |
| OI-VER-08 | Runtime test mode. ARCH EN-ARCH-014 delegates it to SEC, but SEC defines only lifecycle states (where TEST is a factory state). VER needs: an authenticated entry protocol in SECURED parts, zeroization on entry, a sticky taint, attestation reflection, and enabled features (IF-12 deterministic seeded DRBG, ephemeral-key injection for RFC 8448, IF-17 time acceleration, DFT-03 error injection, full IF-20 trace). Also: rename one of "test mode" / lifecycle "TEST" | RFC 8448 byte-exact replay is `blocked-dft` at DEV/P-SIL; done at BLK on the model | Security Engineer (SEC); Systems Architect (ARCH naming) |
| OI-VER-09 | DFT-06 time acceleration on IF-17 `tmr` (IFC already lists it as a VER ask). Need: factor range, which timers it applies to (TCP, NET, TLS, SCE, MGT), how `utc_now` behaves under it, and test-mode gating | Long-timer tests (2 h keepalive, leases, 2MSL) run only on P-SIM/P-EMU with harness time until accepted | Hardware Engineer (PLT/MEM, IF-17 owner) |
| OI-VER-10 | DFT-07 state snapshots. TCP exposes `tsi_info` (good). Needed: PBM per-owner buffer accounting, NET neighbor/DHCP/DNS state, TLS session state (no secrets), SCE socket table, plus REG/MGT opcodes to read them | End-of-test leak check (EN-VER-007 c) only pre-silicon until accepted | Hardware Engineer (PBM); Protocol Stack Engineer; Security Engineer; Host SW Interface Engineer |
| OI-VER-11 | Performance targets. Only EN-ARCH-004 (line rate) and TLS Section 16 (1 Gb/s AES-GCM, >= 50 hs/s, >= 200 resumptions/s) exist. Section 10.3 proposes the full PM-01..PM-13 target set, which needs adoption as requirements with IDs | PERF verdicts are "measured vs proposed" | Scott / Project Lead; Systems Architect |
| OI-VER-12 | SCE ownership and firmware runtime have no module (OI-ARCH-01/02, OI-IFC-02). The SCE block testbench, IF-13/IF-07/IF-08 SCE-side agents, and firmware structural coverage depend on them | TB-SCE planned under API (41) | Project Lead |
| OI-VER-13 | IFC `Status` / TLS error code to host errno mapping (OI-IFC-03, OI-TLS-02). Needed for HDRV oracle O8 | HDRV checks the status class only until the mapping exists | Host Software Interface Engineer (API) |
| OI-VER-14 | Recovery-time bounds for FI oracle O5. ARCH 6.4 defines escalation but no time bounds | Default bounds in Section 13.9 (1 s link-level, 5 s device-level) | Host Software Interface Engineer (MGT); Hardware Engineer (MEM) |
| OI-VER-15 | Threat model maintenance. VER maps T1..T23 to SV-01..SV-23. SEC should add L3 residual risks (OI-L3-07) and test-mode abuse as T-IDs, and keep T-IDs stable | SV-22, SV-23 added without T-IDs | Security Engineer |
| OI-VER-16 | Host software coding/static-analysis rule set (e.g. MISRA-C subset for the MCU library) | Generic static analysis + sanitizers | Host Software Interface Engineer (API) |
| OI-VER-17 | Socket library memory-footprint and host CPU budgets on the reference MCU | PM-11 proposal only | Host Software Interface Engineer (API); Scott |
| OI-VER-18 | Requirement markup differs between files: `**EN-X-NNN** (KEYWORD)` in L3/PHY/TCP; backticked IDs in ARCH/IFC/VER; bold without keyword in TLS/SEC; some files give IDs to SHOULD/MAY. Automated tracing (EN-VER-051) needs one machine-parseable form | The tracer accepts all three forms and infers the keyword from the text | Project Lead (charter amendment) |
| OI-VER-19 | Infrastructure: defect tracker, CI system, compute farm, emulation platform | Tool-neutral plan | Scott / Project Lead |
| OI-VER-20 | Machine-readable register map as the single source for RTL, DEMU, driver, and tests (EN-VER-012) | Assumed | Host Software Interface Engineer (REG) |
| OI-VER-21 | Lab equipment and parts: Windows/macOS licenses, hardware traffic generator, impairment emulator, PCIe exerciser, sacrificial parts in each lifecycle state, OTP emulation mode for pre-silicon (TF-SEC-06) | Listed in Section 7 | Scott (budget); Hardware Engineer and Security Engineer (OTP emulation) |
| OI-VER-22 | Side-channel numeric pass criteria (Section 15.3) and funding for an external first-silicon SCA/FI lab evaluation (EN-SEC-124 SHOULD) | Section 15.3 proposal | Security Engineer; Scott |
| OI-VER-23 | DFT-12 capability register reporting feature tags and parameters. Feature-tag naming must be unified: TLS uses `FEAT_TLS12` and PHY uses `FEAT_EEE`, while ARCH has `TLS12` and no EEE tag | Test selection uses ARCH names; `EEE` treated as a tag | Host Software Interface Engineer (REG/MGT); Systems Architect (ARCH tag list) |
| OI-VER-24 | Firmware structural coverage (Section 11.5) needs the firmware language/toolchain/runtime choice (OI-ARCH-02) | Targets stated tool-neutrally | Project Lead |
| OI-VER-25 | Production test (scan/ATPG/BIST/OTP programming) and board-level hooks (DFT-10/11) have no owning module | VER consumes results only | Hardware Engineer; Project Lead |
| OI-VER-26 | Requirement-ID stability rule (EN-VER-052): IDs never reused for different behavior | Proposed charter rule | Project Lead |
| OI-VER-27 | IF-11 (secret plane) cannot be monitored on production silicon (EN-IFC-025). Its verification is pre-silicon (P-SIM/P-EMU), plus negative tests on silicon (SV-08) | Accepted unless SEC objects | Security Engineer |
| OI-VER-28 | TCP (21) was still being written when this draft finished (sections after 9 absent: counters, UDP, timers, congestion control, resource limits) | Appendix A traces the IDs present; the rest are traced as the file completes | Protocol Stack Engineer |

