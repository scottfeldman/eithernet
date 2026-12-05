# 50 - Verification Plan, Test Harness Architecture, and Conformance Matrix (VER)

| Field | Value |
|-------|-------|
| Module ID | VER |
| File | spec/50-verification.md |
| Owner | Verification Engineer |
| Reports to | Project Lead |
| Status | Draft 1 (first complete draft) |
| Depends on | ARCH (00), IFC (01), PHY (10), MAC (11), HIF (12), MEM (13), L3 (20), TCP (21), TLS (30), SEC (31), REG (40), API (41), MGT (42) |
| Sibling state at drafting | `spec/` contained no sibling files when this draft was started or finished. All cross-module traces use ID-prefix placeholders and are tracked by OI-VER-01. |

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

### 1.3 Device under test (DUT) summary, for orientation only

Eithernet is a NIC-class edge Ethernet device. It terminates TCP/IP and TLS on the device and exposes an
L4 socket API to an embedded or PC host over PCIe or SPI/QSPI. The verification-relevant decomposition
(per the module map; ARCH is authoritative and supersedes this) is:

```mermaid
flowchart LR
  subgraph Host
    APP[Host application] --> LIB[Socket library - API]
    LIB --> DRV[Host driver]
  end
  DRV <-- PCIe or SPI/QSPI --> HIF
  subgraph Eithernet device
    HIF[HIF: DMA, queues, IRQ] <--> REGB[REG: registers, mailbox]
    HIF <--> BM[MEM: buffer manager]
    REGB <--> FW[Firmware / control plane]
    FW <--> MGT[MGT: config, telemetry]
    BM <--> MAC
    MAC <--> PHY[PHY/SerDes/MDIO]
    MAC <--> L3[L3: IPv4/v6, ARP/ND, ICMP, DHCP, DNS]
    L3 <--> TCP[TCP/UDP engine]
    TCP <--> TLS[TLS record/handshake]
    TLS <--> SEC[SEC: crypto, key store, RNG]
    TCP <--> BM
    TLS <--> BM
  end
  PHY <-- Ethernet --> NET[(Network)]
```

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

ARCH (00) owns the project glossary. Until it lands, VER uses the terms below. Each term will be
re-aligned to ARCH/IFC naming when those files exist (OI-VER-02).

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
| Formal property checking | FIFOs, arbiters, descriptor ring pointer logic (HIF), buffer manager free-list (MEM), TCP sequence-space comparators, key-store access control (SEC), register access permissions (REG) | Listed properties proven, or bounded to the depth in Section 4.5 |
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

The IFC catalog (01-interfaces.md) was **not present** when this draft was written. The interface list
below is derived from the charter module map and the data/control paths implied by it. Each row uses a
provisional interface ID `IF-<A>-<B>`. When IFC lands, every row MUST be re-keyed to the IFC interface ID,
and any IFC interface missing here MUST be added (`EN-VER-016`, OI-VER-03).

`EN-VER-017` For every interface in the IFC catalog, the harness MUST provide one BFM agent that can be
instantiated in active-initiator, active-responder, and passive-monitor modes, plus an assertion set that
checks the interface's protocol rules as written in IFC. Each assertion MUST trace to an IFC or module
requirement ID.

| Prov. IF ID | Interface | Owner (IFC row owner; provisional) | Driver role(s) | Monitor role | Transactions | Protocol checks (minimum) |
|-------------|-----------|-------------------------------------|----------------|--------------|--------------|---------------------------|
| IF-PHY-MAC | PHY/PCS <-> MAC data path (GMII/XGMII-class, or internal) | PHY | MAC-side driver (TX frames into PHY), PHY-side driver (RX frames into MAC with error/carrier events) | Frame and control-symbol reconstruction both directions | `PhyFrameTxn{data, preamble_ok, err_beats[], ifg_ns}`, `PhyEventTxn{link_up/down, speed, lpi}` | Preamble/SFD framing; minimum IFG; no data while link down; error propagation marks the frame bad; lane alignment (10G); LPI entry/exit rules if EEE is supported |
| IF-PHY-MDIO | MDIO/MDC management (Clause 22/45) | PHY | Station-management master driver; PHY register-file responder | MDIO frame decode | `MdioTxn{st, op, prtad, devad/regad, data}` | Preamble 32x1; turnaround; MDC frequency limit; Clause 45 address-before-data sequencing |
| IF-MAC-BM | MAC RX/TX <-> buffer manager (frame buffers, descriptors) | MEM | MAC-side RX writer driver; BM-side allocator responder with exhaustion modes | Buffer alloc/free/write/read tracking | `BufAllocTxn{size, pool} -> {handle or EXHAUSTED}`, `BufWriteTxn{handle, offset, data}`, `BufFreeTxn{handle}` | No use-after-free; no double free; length <= allocated; every allocated handle freed or handed off by test end; ordering of commit vs notify |
| IF-MAC-L3 | MAC <-> L3 ingress/egress (frames with metadata: VLAN, checksum status, filter result) | MAC | Ingress driver (frames to L3); egress driver (frames from L3 to MAC) | Frame + metadata | `PacketTxn` + `{ethertype, vlan, l3_csum_ok, l4_csum_ok, filter_hit, rss/flow hash}` | Metadata consistent with frame contents; no frames delivered after the filter drops them; ordering per flow preserved; length/padding rules |
| IF-L3-L4 | L3 <-> TCP/UDP engine (IP datagrams up; segments down with addressing) | L3 | L3-side driver (validated datagrams up); L4-side driver (segments with tuple/route hint down) | Datagram + tuple | `L4DgramTxn{af, src, dst, proto, ttl/hlim, ecn, payload, csum_status}`, `L4SendTxn{tuple, payload, df, tos/tc}` | Only valid, reassembled datagrams go up; ICMP errors relayed to L4 with the quoted tuple; PMTU updates delivered; per-tuple ordering |
| IF-L3-RES | L3 control services: ARP/ND cache, DHCP lease, DNS resolver API to firmware/TCP | L3 | Request driver (resolve, lease ops); cache responder | Request/response pairs | `ResolveTxn{name/af} -> {addrs[], ttl, status}`, `NeighTxn{ip} -> {mac or PENDING/FAILED}` | Every request completes or times out within its spec bound; cache-entry state machine legal |
| IF-TCP-TLS | TCP <-> TLS (byte stream per connection both directions, plus connection events) | TCP | TCP-side driver (ciphertext stream + events); TLS-side driver (ciphertext out, flow control) | Per-connection stream reassembly | `StreamTxn{conn_id, seq_off, bytes, push, fin}`, `ConnEventTxn{conn_id, event=ESTABLISHED/RST/CLOSED/...}` | Stream contiguity (no gaps, no overlap with differing content); flow-control credits never negative; no data after FIN/close; conn_id lifecycle legal |
| IF-TLS-SEC | TLS <-> crypto engines and key store (AEAD, hash, HKDF, ECDHE, signature, RNG requests by key handle) | SEC | TLS-side request driver; SEC-side responder with error/latency modes | Request/response, key-handle usage | `CryptoReqTxn{op, key_handle, iv/nonce, aad, in} -> {out, tag, status}`, `KeyOpTxn{op=derive/import/destroy, handle, policy}` | No plaintext key material crosses the interface (only handles), unless the IFC says otherwise; nonce never reused per key; every request answered; status codes in the defined set |
| IF-SEC-KS | Crypto engine <-> key store (internal to SEC) | SEC | Engine-side key fetch driver; key-store responder | Key access log | `KeyFetchTxn{handle, requester_id, purpose} -> {granted/denied}` | Access-control policy enforced per handle/purpose; destroyed handles never granted |
| IF-HIF-BM | HIF DMA engines/queues <-> buffer manager | HIF | DMA-side driver (read/write host-bound buffers); BM responder | DMA transfer log | `DmaTxn{dir, host_addr, dev_handle, len, tag} -> {status}` | Lengths and alignments legal; no DMA to freed buffers; completion after data is visible; error status propagated |
| IF-HIF-HOST | HIF external: PCIe (TLP level) or SPI/QSPI (transaction level) | HIF | Host-model driver (root complex or SPI master); device-side monitor | TLP or SPI frame decode | `PcieTlpTxn{type, addr, len, tag, data, cpl_status}`, `SpiTxn{cmd, addr, dummy, data, lanes}` | PCIe ordering rules for the TLP types used; completion timeout; MPS/MRRS respected; SPI mode/CPOL/CPHA, chip-select framing, max clock |
| IF-HIF-Q | HIF queue/doorbell/interrupt model (rings, doorbells, completions, MSI-X/IRQ line) | HIF | Host-side ring producer/consumer driver | Ring-state shadow model | `DescTxn`, `DoorbellTxn{ring, idx}`, `IrqTxn{vector, cause}` | Producer/consumer index wrap; no device read of descriptors beyond the doorbell; interrupt moderation bounds; no lost or spurious completion |
| IF-REG-FW | REG register block / mailbox <-> firmware (command processor) | REG | Host-side CSR/mailbox driver; firmware-side responder stub (at BLK) | Command/response pairing | `CsrTxn`, `MsgTxn{opcode, tag, payload, status}` | Access types honored (RO/RW/W1C/...); reserved bits read as defined; mailbox ownership handshake; one response per command; unknown opcode -> defined error |
| IF-FW-STACK | Firmware control plane <-> protocol engines (socket create/bind/connect/listen/close, option set, TLS config) | ARCH (to be assigned) | Firmware-side command driver; engine-side responder | Command/event log | `SockCmdTxn{op, sock_id, args} -> {status}`, `SockEventTxn{sock_id, event}` | Socket state machine legality; every command answered; event ordering per socket |
| IF-MGT-TEL | MGT configuration/telemetry <-> all blocks (counter read, config apply, error/event reporting) | MGT | MGT-side poll/config driver; block-side counter responder | Counter snapshot log | `CounterReadTxn{block, counter_id} -> {value}`, `ConfigTxn{key, value} -> {status}`, `ErrEventTxn{block, code, severity}` | Counters monotonic (or defined wrap/clear semantics); config apply atomic as specified; error events delivered with source attribution |
| IF-CLK-RST | MEM clock/reset/power control <-> all blocks | MEM | Reset/power sequencer driver | Reset/power-state monitor | `ResetTxn{domain, type=cold/warm/soft}`, `PwrTxn{domain, state}` | Reset sequencing order; outputs quiescent/defined during reset; no transactions in flight across a power-down without the defined drain |
| IF-DBG | Debug/trace port (proposed, Section 9) | ARCH | Trace-sink BFM | Trace record decode | `TraceTxn{source, timestamp, event, args}` | Trace ordering per source; no trace output when test mode is locked (if so specified) |

#### 5.2.4 Block testbench inventory

| Block TB | DUT | Agents (active A / passive P / responder R) | Reference model | Key golden sources |
|----------|-----|---------------------------------------------|-----------------|--------------------|
| TB-PHY | PCS/PMA, auto-negotiation, MDIO register file | IF-PHY-MAC (A,R), IF-PHY-MDIO (A), line-side serial/symbol BFM (A), IF-CLK-RST (A) | 802.3 PCS encode/decode model, AN arbitration state machine model | 802.3 Clause 36/49 code tables, AN state diagrams |
| TB-MAC | MAC RX/TX, filtering, VLAN, PAUSE/PFC, statistics | IF-PHY-MAC (A,R), IF-MAC-BM (R), IF-MAC-L3 (A,R), IF-MGT-TEL (A) | Frame-level MAC model: FCS, filter tables, VLAN insert/strip, PAUSE timing, counters | 802.3 FCS vectors, Annex 31B PAUSE timing |
| TB-HIF | DMA, rings, doorbells, interrupts, PCIe/SPI endpoint | IF-HIF-HOST (A), IF-HIF-Q (A), IF-HIF-BM (R), IF-REG-FW (P) | Ring-state model, host-memory model with access checker, TLP ordering model | PCIe ordering table; REG/HIF descriptor layouts |
| TB-MEM | Buffer manager, pools, clock/reset/power controller | IF-MAC-BM (A), IF-HIF-BM (A), IF-TCP/TLS-BM (A), IF-CLK-RST (A) | Free-list/ownership model with per-handle state | n/a (spec-derived) |
| TB-L3 | IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS | IF-MAC-L3 (A,R), IF-L3-L4 (A,R), IF-L3-RES (A), IF-MGT-TEL (A) | Host-requirements IP model (RFC 1122/8200), ND/ARP cache state machines, DHCP client state machine, DNS resolver model | RFC examples; captured conformance vectors (Section 13.4) |
| TB-TCP | TCP/UDP engine, connection table, timers, CC | IF-L3-L4 (A,R), IF-TCP-TLS (A,R), IF-FW-STACK (A), IF-TCP-BM (R), IF-MGT-TEL (A) | RFC 9293 state machine + data-transfer model, RTO (RFC 6298), CC model (NewReno/CUBIC as specified), SACK scoreboard | RFC 9293 event-processing text; packetdrill-style scripted scenarios (described as tables, Section 13.4) |
| TB-TLS | Record layer, handshake engine | IF-TCP-TLS (A,R), IF-TLS-SEC (R or real SEC), IF-FW-STACK (A) | TLS 1.3 state machine + key schedule model; record protection model | RFC 8448 traces; Wycheproof; tlsfuzzer scenarios |
| TB-SEC | AEAD/hash/ECC/RNG engines, key store, secure boot, FW update | IF-TLS-SEC (A), IF-SEC-KS (A,P), IF-REG-FW (A), IF-CLK-RST (A) | Bit-exact crypto reference (independent implementation, Section 13.3), key-policy model | NIST CAVP/ACVP, Wycheproof, RFC 8439/7748/8032 vectors, SP 800-90A DRBG vectors |
| TB-REG | Register block, mailbox | IF-REG-FW (A,R), IF-HIF-HOST (A) | Register model generated from the machine-readable map | REG (40) |
| TB-FW-* | Firmware components on an instruction-set simulator or host build, with hardware abstracted by BFMs | IF-REG-FW (A), IF-FW-STACK (A,R), IF-MGT-TEL (A) | Command-protocol model | REG/API/MGT |

`EN-VER-018` A block testbench MUST exist for every block that ARCH defines as having at least one IFC
interface. A block with no testbench MUST be listed in the sign-off record with the reason and with the
higher level that covers it.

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
  HBUS <-->|IF-HIF-HOST| DUT[Eithernet device: RTL + firmware]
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

On P-SIM and P-EMU, firmware execution is observed through an instruction-trace monitor and the IF-DBG trace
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
- **Key schedule.** HKDF-Expand-Label outputs are checked at the IF-TLS-SEC boundary (BLK) against the
  reference key schedule.
- **Negative.** Wycheproof AEAD/ECDH/ECDSA/EdDSA vectors at TB-SEC; tlsfuzzer and TLS-Anvil scenarios at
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

See Section 15. It reuses the FI harness, the fuzzers, TB-SEC, and the CONF TLS suites, and adds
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
| DFT-01 | **Loopback modes**: (a) PHY near-end PCS loopback, (b) PHY far-end (line) loopback, (c) MAC internal loopback (TX->RX before PHY), (d) host-interface DMA loopback (TX ring -> RX ring without the MAC), (e) L3/L4 local loopback (socket-to-socket on device) | PHY, MAC, HIF, L3 | Isolate faults by layer at DEV and PSI; bring-up without a peer; BIST at boot | Not security-sensitive, but MUST NOT be enabled while the device is passing production traffic unless explicitly commanded | OI-VER-04 |
| DFT-02 | **Counters**: per-port MAC RMON-class counters (802.3 Clause 30 / RFC 2819 set), per-protocol L3/L4 MIB-style counters (RFC 4293 IP-MIB, RFC 4022 TCP-MIB subsets), per-connection TCP stats (retransmits, RTT, cwnd, dup ACKs, SACK blocks), TLS counters (handshakes ok/failed per alert, records in/out, decrypt failures), BM pool high-water marks, DMA error counters, ECC corrected/uncorrected counters; all with defined width, wrap, and clear-on-read semantics | MAC, L3, TCP, TLS, MEM, HIF, MGT | Oracle O4; PERF diagnostics; correlation of pre/post silicon | Counters must not leak secret-dependent timing beyond the threat model | OI-VER-05 |
| DFT-03 | **Error-injection registers**: single/double-bit ECC injection per memory instance; forced DMA error on the next N transfers; forced crypto-engine error/tag-fail; forced RNG health-test failure; forced buffer-allocation failure; forced FCS error on the next TX frame; forced mailbox timeout | MEM, HIF, SEC, MAC, REG | FI at DEV/PSI, where BFM error modes are unavailable | Writable only in test mode (Section 9.2); readable status always | OI-VER-06 |
| DFT-04 | **Debug/trace port** (IF-DBG): timestamped event trace of block-level events (state transitions, drops with reason codes, timer expiries, firmware log), with a selectable source mask, exported via the host interface (trace ring) and an optional dedicated pin interface | ARCH (owner of the cross-cutting mechanism), all blocks emit | Post-silicon visibility of internal interfaces (EN-VER-019); triage | Trace content must never include key material or plaintext; trace enable gated by MGT privilege; full trace only in test mode | OI-VER-07 |
| DFT-05 | **Deterministic RNG / known-answer mode**: in test mode, the DRBG can be instantiated with a host-supplied seed and ephemeral (EC)DHE private keys can be injected, for RFC 8448 replay and reproducibility | SEC | RFC 8448 byte-exact tests (EN-VER-029); reproducible TLS failures | Only in test mode; entering test mode zeroizes the key store and marks the device as "test" until a full reset; attestation/identity keys unusable in test mode | OI-VER-08 |
| DFT-06 | **Time/timer acceleration**: a test-mode time scale factor (e.g. 1x..1000x) applied to protocol timers (TCP RTO/persist/keepalive/TIME-WAIT, ARP/ND aging, DHCP lease timers, DNS TTL, reassembly timeouts), or a host-steppable virtual clock | TCP, L3, MEM | Long-timer conformance (2 h keepalive, 1-day leases, 2MSL) within CI budgets | Test mode only; time scale reported in telemetry | OI-VER-09 |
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

No sibling spec defined performance numbers at the time of drafting. The targets below are **VER
proposals**, chosen as plausible for a 1G-baseline NIC-class device with an optional 10G variant, a
reference PC host on PCIe, and a reference MCU host (about 200 MHz Cortex-M7 class) on QSPI. They become
binding only when ARCH (or Scott) adopts them as requirements (OI-VER-11). Until then, PERF verdicts are
reported as "measured vs proposed".

| Metric | 1G / PCIe host | 10G / PCIe host (`10G`) | 1G / QSPI MCU host | Notes |
|--------|----------------|------------------------|---------------------|-------|
| PM-01 L2 throughput, 64 B | 100% line rate (1.488 Mfps) | >= 95% line rate | n/a (host-bound) | MAC loopback path |
| PM-01 L2 throughput, 1518 B | 100% | 100% | n/a | |
| PM-03 latency wire-to-host p99 (1518 B, 10% load) | <= 20 us | <= 10 us | <= 200 us | Excludes host OS scheduling |
| PM-04 single TCP connection goodput | >= 940 Mb/s each direction | >= 9.0 Gb/s | >= 50 Mb/s (bus-limited; QSPI at 100 MHz ~ 400 Mb/s raw) | IMP-LAN |
| PM-05 aggregate TCP goodput, 64 connections | >= 940 Mb/s | >= 9.3 Gb/s | >= 50 Mb/s | |
| PM-06 TLS 1.3 AES-128-GCM goodput | >= 900 Mb/s | >= 8.0 Gb/s | >= 45 Mb/s | Hardware AEAD assumed |
| PM-07 TCP connection rate | >= 10,000 conn/s | >= 20,000 conn/s | >= 1,000 conn/s | |
| PM-08 TLS 1.3 full handshakes (X25519 + ECDSA P-256 server cert) | >= 500 hs/s | >= 1,000 hs/s | >= 100 hs/s | Depends on SEC ECC engine |
| PM-09 concurrent TCP connections | >= 1,024 | >= 4,096 | >= 64 | Must equal the connection-table size in TCP spec |
| PM-09 concurrent TLS sessions | >= 256 | >= 1,024 | >= 16 | Key-store/session-memory bound |
| PM-10 small-message RTT device<->host | <= 10 us | <= 10 us | <= 100 us | |
| PM-11 host CPU at PM-04 | <= 10% of one core | <= 30% of one core | <= 50% MCU | The offload's raison d'etre |
| PM-13 cold boot to DHCP lease | <= 3 s (excl. server delay) | same | same | |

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

**CG-PHY-01: link and auto-negotiation** (sample: IF-PHY-MAC link events, MDIO monitor)

| Coverpoint | Bins |
|------------|------|
| speed | 10M (if supported), 100M (if supported), 1G, 10G (`10G`) |
| duplex | full, half (if supported) |
| an_result | success, parallel_detect, fail_timeout, disabled_forced |
| link_event | up, down, flap_short (<100 ms), flap_long |
| cross | speed x an_result; link_event x (traffic_active yes/no) |

**CG-MAC-01: frame characteristics** (sample: IF-MAC-L3 and IF-PHY-MAC monitors, both directions)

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

**CG-L3-01: IPv4 header and fragmentation** (sample: IF-MAC-L3 ingress)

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

**CG-HIF-01: queues and descriptors** (sample: IF-HIF-Q monitor)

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

**CG-MEM-01: buffer manager** - pool occupancy (0, low, high-water, exhausted, recovery), alloc size classes,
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
| EN-PHY-* | PHY | All PHY/PCS/MDIO/AN requirements | T, A (jitter/BER), I | STA, BLK, DEV, CONF (CS-ETH), PSI | VT-BLK-PHY-*, VT-CONF-PHY-*, VT-PSI-PHY-* | untraced (file absent) |
| EN-MAC-* | MAC | Framing, FCS, filtering, VLAN, PAUSE/PFC, counters | T, I | STA, BLK, DEV, CONF (CS-ETH), IOP (switch) | VT-BLK-MAC-*, VT-CONF-MAC-* | untraced (file absent) |
| EN-HIF-* | HIF | PCIe/SPI/QSPI, DMA, queues, doorbells, IRQ | T, A (ordering), I | STA (formal ring), BLK, DEV, HDRV, FI, PSI | VT-BLK-HIF-*, VT-HDRV-HIF-* | untraced (file absent) |
| EN-MEM-* | MEM | PBM, PLT: clocks/reset/power, timers, CSR bus, NVM, CPU subsystem | T, A (CDC), I | STA, BLK, DEV, FI, PSI | VT-BLK-MEM-*, VT-FI-MEM-* | untraced (file absent) |
| EN-TCP-* | TCP | XPT: TCP/UDP engine, connection table, timers, CC | T, A | BLK, DEV, CONF (CS-TCP/UDP), IOP, FI, PERF | VT-BLK-TCP-*, VT-CONF-TCP-* | untraced (file absent) |
| EN-REG-* | REG | Register map, mailbox protocol | T, I | STA (map consistency), BLK, HDRV, DEV | VT-BLK-REG-*, VT-HDRV-REG-* | untraced (file absent) |
| EN-API-* | API | Socket API, host library contract, driver model, SCE (per OI-ARCH-01) | T, I | HDRV, DEV, IOP | VT-HDRV-API-* | untraced (file absent) |
| EN-MGT-* | MGT | Config, telemetry, errors, trace (IF-19/IF-20) | T, I | BLK, DEV, HDRV, FI | VT-DEV-MGT-*, VT-HDRV-MGT-* | untraced (file absent) |
| EN-IFC-* | IFC | Interface conventions and per-interface contracts | T (assertions), I | STA, BLK, DEV | VT-BLK-IFC-* (assertion sets per IF) | untraced (no IDs yet in IFC v0.1) |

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

The tags come from ARCH Section 2: `10G`, `PCIE`, `QSPI`, `TLS12`, `TFO`, `JUMBO`, `L2PT`. VER additionally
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

