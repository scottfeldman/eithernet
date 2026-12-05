# 13 - Platform: Packet Memory and Buffer Manager (PBM), Platform (PLT), Control CPU and Firmware Platform (MEM)

| Module | MEM | Version | 0.4 | Status | Draft | Owner | Hardware Engineer | Depends on | ARCH, IFC, SEC, REG, MGT, SCE, TCP, TLS, VER |
|---|---|---|---|---|---|---|---|---|---|

| Field | Value |
|---|---|
| File | spec/13-platform.md |
| Requirement / OI IDs | `EN-MEM-NNN` / `OI-MEM-NN` |
| Blocks specified | PBM (packet buffer manager and packet memory); PLT (clocks, reset, power, CSR fabric, timer service, NVM, I2C, firmware interrupt controller, straps, control CPU subsystem and firmware runtime, DFT) - ARCH 00 §3.2 |
| Interfaces owned | IF-16 `buf` (PBM); IF-17 `tmr`, IF-18 `cfg`, IF-21 `crp`, IF-24 `nvm`, IF-26 `cpu_irq`, IF-27 `i2c` (PLT) |
| Interfaces consumed | IF-19 `evt`, IF-20 `trace`, IF-22 `boot` |
| Aligned with | ARCH v0.9, IFC v0.9, REG (40) draft, SEC (31) draft, SCE (43) v0.2, VER (50) v0.5 |
| Last updated | 2026-12-04 |

## 0. Conventions used in this document

- RFC 2119 / RFC 8174 keywords. Requirement markup per PROJECT.md "Document conventions": one list item per
  requirement, `- **EN-MEM-NNN** [MUST|SHOULD|MAY] text. *Ref:* ... *Verify:* ...`. IDs are never reused; a removed
  requirement stays as `[DELETED]`.
- ID blocks: 001-019 general; 020-059 HW-CONV; 060-129 PBM; 130-159 IF-17 timers; 160-189 clocks and CDC;
  190-219 resets; 220-249 power; 250-299 control CPU, interrupts, IPC, firmware runtime; 300-329 boot bring-up and
  straps; 330-359 NVM and I2C; 360-379 IF-18 CSR fabric; 380-399 error handling and drop accounting; 400-419
  performance; 420-469 DFT and test mode.
- Units and bit order per charter: bytes, LSB = bit 0, registers little-endian. KiB = 1024 B, MiB = 1048576 B.
- Capacity parameters: `N_SOCKETS` (default 8) and `N_TLS_SESSIONS` (default 4), build-time (Project Lead
  decision 2026-12-04, superseding 64 / 32). Tables give the 8 / 4 default first and the former 64 / 32 point for
  comparison. Other build parameters (ARCH §7.5): `PKT_MEM_SIZE` (default 2 MiB per ARCH §7.6 v0.9; supported 2, 4, 8, 16, 32 MiB), `CELL_SIZE` (default 256 B), `N_HQ` (default 4),
  `N_INT_CONN` (derived, EN-ARCH-022; 8 by default) and `TMR_CAP` (derived, EN-ARCH-023; 100 at 8 / 4, 324 at
  64 / 32); MEM adds `N_POOLS` and `N_QUOTA`.
- Feature tags are written `FEAT_<NAME>` (PROJECT.md); the canonical list is ARCH §2 (v0.9: `FEAT_10G`, `FEAT_PCIE`,
  `FEAT_QSPI`, `FEAT_TLS12`, `FEAT_TFO`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_L2PT`, `FEAT_ZCOPY`, `FEAT_FEC`, `FEAT_PFC`,
  `FEAT_DHCP6`, `FEAT_SNTP`, `FEAT_CHACHA`, `FEAT_CUBIC`). The one tag this file needs that ARCH does not list,
  `FEAT_EXTMEM`, is marked "requested" (OI-MEM-03).
- "Test mode" follows ARCH v0.8 §9 (OI-ARCH-21 closed): a runtime enable that exists only inside the SEC lifecycle
  state `TEST`, entered and left only by the SEC (31) procedure. Non-security diagnostics (loopbacks, counters,
  snapshots, non-secret error injection, trace without keys or plaintext) are ordinary MGT functions available in every
  lifecycle state (EN-ARCH-021, VER DFT-03n). PLT signals: §15.1.
- No code: tables, state machines, IDL and pseudocode only.

## 1. Overview and scope

This file specifies the two platform blocks of the Hardware Engineer:

1. **PBM**: the shared packet memory and the hardware buffer manager every data-path block uses for frames, socket
   data and TLS records: 256-byte cells, pools with reservations, handles with generations, reference counts,
   chaining, ECC, pressure signals, per-owner accounting.
2. **PLT**: clock generation and the clock-domain rules; reset domains and sequence; power domains and device power
   states; the internal CSR fabric (IF-18); the timer wheel and device time (IF-17); the QSPI flash controller (IF-24);
   the generic I2C masters (IF-27); the firmware interrupt controller (IF-26); strap latching; the **control CPU
   subsystem and firmware runtime** (CPU, ITCM/DTCM, IPC rings, RTOS conventions, FW_MSG transport, watchdog, crash
   record, debug), including the boot hand-off from the Security Engineer's ROM -> BL2 -> FW chain (SEC 31 §8); and
   the **DFT hooks** for the SEC lifecycle TEST state (VER DFT-01..12).

Section 3 holds the common RTL conventions (HW-CONV) cited by PHY (10), MAC (11) and HIF (12). HW-CONV is RTL detail
of the IFC §3.3 bindings and does not change them (IFC OI-IFC-13). Section 17 collects the datasheet inputs for DS (60).

Out of scope: key-store SRAM and OTP contents (KEY), boot ROM code and lifecycle policy (BOOT), register addresses in
the host map (REG 40), semantics of firmware blocks (their owners).

- **EN-MEM-001** [MUST] PBM and PLT capacities MUST be derived from the build parameters `N_SOCKETS`,
  `N_TLS_SESSIONS`, `PKT_MEM_SIZE`, `CELL_SIZE`, `N_HQ`, `N_INT_CONN` and `TMR_CAP` with the rules of ARCH §7.5-§7.6
  and §5, §9.3 and §11 of this file, never from hard-coded counts. *Ref:* PROJECT.md; ARCH EN-ARCH-001. *Verify:* build-configuration review.
- **EN-MEM-002** [MUST] Every optional feature in this file MUST be gated by a `FEAT_` tag from ARCH §2 or by a tag
  requested in OI-MEM-03. *Ref:* ARCH EN-ARCH-001. *Verify:* inspection.

## 2. Block diagram

```mermaid
flowchart TB
  subgraph PBMB["PBM - packet buffer manager"]
    ARB["Port arbiter and crossbar<br/>10 ports x 128 bit"]
    CMR[("Cell metadata RAM<br/>next, link offset, gen,<br/>refcnt, pool, poison")]
    FL["Free list, pool and<br/>reservation accounting"]
    PKT[("Packet SRAM<br/>PKT_MEM_SIZE in 8 banks<br/>128 + 9 ECC bits")]
    EXT["DRAM controller<br/>(requested FEAT_EXTMEM)"]
    SCR["Scrubber, ECC log,<br/>census walker"]
    ARB --> CMR
    ARB --> FL
    ARB --> PKT
    ARB --> EXT
    SCR --> PKT
    SCR --> CMR
  end
  subgraph PLTB["PLT - platform"]
    CRP["AO domain: POR, straps,<br/>reset sequencer, power ctrl,<br/>RTC, crash record"]
    CLK["PLLs and clock gates"]
    CSRF["CSR fabric IF-18"]
    TMR["Timer wheel and<br/>device time IF-17"]
    NVM["QSPI flash ctrl IF-24"]
    I2C["I2C masters x2 IF-27"]
    DFT["DFT: TAP, scan ctrl,<br/>MBIST ctrl, test gating"]
    subgraph CPUSS["Control CPU subsystem"]
      CPU["Control CPU<br/>RV32IMAC class, M/U, PMP"]
      ITCM[("ITCM 512 KiB")]
      DTCM[("DTCM_SIZE<br/>(384 KiB at 8/4)")]
      IPC[("IPC SRAM 64 KiB<br/>and ring engine")]
      INTC["Interrupt controller<br/>IF-26"]
      WDT["Watchdog"]
    end
  end
  MAC["MAC (11)"] -->|IF-16| ARB
  HIF["HIF (12)"] -->|IF-16| ARB
  ENG["NET, XPT, TLS, CRY, SCE RTL ports"] -->|IF-16| ARB
  CPU -->|"IF-16 cpu port"| ARB
  CPU --> CSRF
  REGB["REG (40), host path"] --> CSRF
  CSRF -->|IF-18| BLKS["all block CSR windows"]
  TMR -->|"IF-17 expire (HW_STREAM)"| ENG
  TMR -->|"IF-17 expire (ring)"| IPC
  BLKS -->|"IF-26 request lines"| INTC
  INTC --> CPU
  NVM -->|"X-05"| FLASH[("QSPI NOR flash")]
  I2C -->|"bus 0"| SFP["SFP / SFP+"]
  I2C -->|"bus 1"| SENS["board sensors"]
  BOOT["BOOT (31)"] <-->|IF-22| CRP
  CRP -->|"IF-21 resets, power, quiesce, test_mode_en"| ALLB["all blocks"]
  CLK -->|"IF-21 clocks"| ALLB
  DFT --- CRP
```

## 3. Common hardware conventions (HW-CONV)

HW-CONV binds PHY, MAC, HIF, PBM and PLT RTL and is offered to all other RTL blocks. Where it and IFC §3 differ, IFC
governs and this section is in error (OI-MEM-01).

### 3.1 HW_STREAM handshake (IFC §3.3)

| Rule | Detail |
|---|---|
| Transfer | A beat transfers on a rising edge of the channel clock where `valid` = 1 and `ready` = 1. |
| Producer stability | Once `valid` = 1 the producer holds `valid` and the payload stable until the transfer (IFC: "MUST NOT drop valid or change data until accepted"). |
| No combinational path | `valid` does not depend combinationally on `ready`; `ready` MAY depend on `valid`. |
| Multi-beat elements | Framed by `sop` / `eop`; a single-beat element sets both. Unused bytes of the last beat are given by `empty` (count of unused bytes; lane 0 = lowest byte address). |
| Credits | Implicit in `ready` (IFC). A channel that IFC declares with explicit per-queue credits also carries a credit-return bus `<if>_<ch>_cr_valid`, `_cr_qid`, `_cr_count`. |
| Errors | Per-element `err` bit or `status` field, as the interface owner declares. |
| Reset | During reset and in the first cycle after reset release, producers drive `valid` = 0. The first transfer after reset release is the HW_STREAM link-up handshake (IFC EN-IFC-022). |
| Width | Core-domain data channels are 128 bits at `clk_core` (ARCH §8.1). IF-01 is 64 bits at the line clock. |

- **EN-MEM-020** [MUST] Every HW_STREAM channel of PHY, MAC, HIF, PBM and PLT MUST follow the rules of the table
  above. *Ref:* IFC §3.3. *Verify:* VER interface assertion set (OI-VER-03).
- **EN-MEM-021** [MUST] A consumer of a channel that IFC credits as "ready" at line rate (IF-03 `rx`, IF-16 MAC
  ports) MUST NOT hold `ready` = 0 for longer than the maximum stall its owner states. *Ref:* IFC IF-03, IF-16.
  *Verify:* assertion; BLK random backpressure (EN-VER-014).

### 3.2 Naming

| Item | Rule | Example |
|---|---|---|
| Interface signals | `<ifname>_<channel>_<signal>` (IFC §3.1) | `mac_net_rx_valid` |
| Per-port instance of a shared service | `<ifname>_<port>_<channel>_<signal>` | `buf_hif_w_cmd_valid` |
| Clocks | `clk_<domain>` (§6.1) | `clk_core` |
| Resets | `rst_<domain>_n`, active low (§7.1) | `rst_link_n` |
| CSRs | `<BLOCK>_<NAME>`, fields UPPER_SNAKE | `PBM_POOL_CFG.MIN_CELLS` |
| Interrupt causes | `<BLOCK>_INT_STATUS` (W1C) and `<BLOCK>_INT_MASK` (1 = enabled) | `PHY_INT_STATUS` |

### 3.3 Clock and reset usage

- **EN-MEM-022** [MUST] Every flop MUST belong to exactly one clock domain of §6.1 and one reset domain of §7.1,
  recorded in the block's CDC/RDC table. *Ref:* ARCH EN-ARCH-011. *Verify:* static CDC/RDC check.
- **EN-MEM-023** [MUST] Resets MUST be asserted asynchronously and released synchronously to the destination clock
  through a 2-flop reset synchronizer provided by PLT per domain per block. *Ref:* industry RDC practice.
  *Verify:* static RDC check.
- **EN-MEM-024** [MUST] Clock gating MUST use integrated clock-gating cells controlled by IF-21 `clk_en` or by
  block-local idle detection; no other logic MAY drive a clock net. *Verify:* lint.

### 3.4 Quasi-static and asynchronous signals

- **EN-MEM-025** [MUST] A single-bit level crossing clock domains MUST pass through a synchronizer of at least
  2 flops (3 flops when the destination clock exceeds 500 MHz). *Ref:* §6.3. *Verify:* static CDC check.
- **EN-MEM-026** [MUST] A multi-bit quasi-static bus crossing domains (e.g. IF-01 `speed`) MUST be sampled only
  after a synchronized qualifier that the producer changes at least 16 destination cycles after the bus is stable.
  *Ref:* §6.3; PHY EN-PHY-034. *Verify:* static CDC check plus assertion.

### 3.5 CSR conventions (IFC §3.3 CSR binding)

Access codes match REG (40) §2.1 where they overlap.

| Access | Meaning |
|---|---|
| `RW` | Read/write. |
| `RO` | Read-only; writes ignored. |
| `W1C` | Writing 1 clears the bit; writing 0 has no effect. |
| `W1S` | Writing 1 sets the bit. |
| `RC` | Read clears (counters). For a 64-bit counter, reading the low word latches the high word into a shadow returned by the next high-word read. |
| `SC` | Self-clearing action bit: write 1 starts the action; reads 1 until it completes. |
| `WO` | Write-only; reads 0. |
| `TM` | Class-TM: writable only while `test_mode_en` = 1 (§15.1); writes at other times are ignored and counted in `PLT_TM_VIOL_CNT`; reads always return the value. |
| `MG` | Class-MGT diagnostic: writable only by the IF-18 FW master (MGT firmware, driven by privileged host commands through MGT); host-master writes complete with PERM; available in every lifecycle state (ARCH EN-ARCH-021). |

- **EN-MEM-027** [MUST] All CSRs MUST be 32-bit, little-endian, naturally aligned and byte-addressed; reserved bits
  read 0 and ignore writes; reads of unmapped offsets inside a block window return 0 with an OK response; accesses
  outside every window return a slave error (§4.3). *Ref:* IFC §3.3. *Verify:* CSR bit-bash test.
- **EN-MEM-028** [MUST] Every block window MUST contain an ID/version register at offset 0x000, `*_INT_STATUS` and
  `*_INT_MASK` if the block raises IF-26, transaction / credit-stall / error counters for each interface it owns, and
  a `*_BUF_HELD` register (cells currently referenced) if the block holds PBM buffers (§5.10). *Ref:* IFC EN-IFC-023;
  ARCH EN-ARCH-012. *Verify:* register-map review.
- **EN-MEM-029** [MUST] Interrupt cause bits MUST set on the event edge regardless of mask; the IF-26 request line
  MUST equal OR(status AND mask) and stay asserted until software clears the cause. *Ref:* IFC IF-26.
  *Verify:* BLK test.
- **EN-MEM-030** [MUST] Every CSR field that scales or warps time, injects a fault that could expose key material or
  plaintext (CPU memory ECC injection, VER DFT-03s), or enables lossless trace MUST have access type `TM`; every other
  fault-injection or forcing field (VER DFT-03n) MUST have access type `MG`. *Ref:* ARCH EN-ARCH-014, EN-ARCH-020,
  EN-ARCH-021; VER EN-VER-040. *Verify:* SV-23 on a SECURED part; DEV test that `MG` fields work in SECURED.

## 4. Interfaces owned

IDL follows IFC §3.4; serialized layouts follow EN-IFC-006. Each heading cites the IF ID (EN-IFC-003).

### 4.1 IF-16 `buf` - packet buffer service (owner: PBM)

```
interface buf version 0.2 {
  id IF-16; owner PBM; binding HW_STREAM (RTL ports), CSR (cpu port); clock clk_core;
  op alloc        (in Pool p, in u32 len, in QuotaId q) -> (Status st, out BufChain b) ctx any;  // all-or-nothing
  op reserve      (in Pool p, in u32 min_cells, in u32 cap_cells) -> (Status st, out QuotaId q) ctx any;
  op unreserve    (in QuotaId q) -> (Status st) ctx any;
  op quota_info   (in QuotaId q) -> (Status st, out u32 used_cells, out u32 min_cells, out u32 cap_cells) ctx any;
  op ref          (in BufHandle h) -> (Status st) ctx any;
  op ref_chain    (in BufChain b) -> (Status st) ctx any;
  op free         (in BufChain b) -> (Status st) ctx any;
  op read         (in BufChain b) -> (Status st, out stream<Beat128> data) ctx hw|any;
  op write        (in BufHandle h, in u32 off, in stream<Beat128> data) -> (Status st) ctx hw|any;
  op chain_append (in BufChain a, in BufChain b) -> (Status st, out BufChain r);
  op split        (in BufChain a, in u32 at) -> (Status st, out BufChain head, out BufChain tail);
  signal pressure[N_POOLS][1:0] : PBM -> MAC, HIF, NET, XPT, TLS, SCE;     // 0 OK, 1 WARN, 2 XOFF, 3 CRIT
  type Pool    enum u8 { CTRL = 0, RX_INGRESS = 1, TX = 2, SOCK = 3, TLS_REC = 4, REASM = 5, PKT_RX = 6, PKT_TX = 7 };   // 6, 7 proposed for FEAT_L2PT (OI-MEM-18)
  type QuotaId u16;      // [7:0] index (0xFF = none), [15:8] generation
  type Beat128 struct { bits<128> data; u8 empty; bool sop; bool eop; bool err; }
}
```

Version 0.2 adds `reserve`, `unreserve`, `quota_info` and `ref_chain` to the IFC v0.1 skeleton (minor, additive;
IFC §3.11). They realize the IFC note "SOCK reservations per socket are requested by XPT with an alloc-time quota
handle" and ARCH EN-ARCH-017 / EN-ARCH-019 (OI-MEM-06).

| Op | Semantics | Errors |
|---|---|---|
| `reserve(p, min, cap)` | Creates a quota account in pool `p` holding `min` cells reserved (not usable by others) and a per-account ceiling `cap` (>= `min`). Used by XPT per socket (`S_snd` + `S_rcv`, EN-ARCH-019), by TLS per session (2 x `L_rec`), by NET for REASM and internal connections. | `ST_NO_BUF` (pool cannot reserve `min`), `ST_LIMIT` (no free account), `ST_INVAL` (`cap` < `min`) |
| `unreserve(q)` | Releases the reservation. Cells still held under `q` stay accounted to `q` until freed; the account is recycled (generation + 1) when its used count reaches 0. | `ST_NOT_FOUND` |
| `alloc(p, len, q)` | Allocates `n` = ceil((len + h) / `CELL_SIZE`) cells, `h` = `TX_HEADROOM` (128 B) if `p` = TX else 0; links them; refcount 1; returns `{head, len, offset = h, flags = 0}`. With `q` != none, cells come from the reservation while `q.used < q.min`, then from the pool's elastic part while `q.used < q.cap`. With `q` = none, cells come from the pool's elastic part only. `len` = 0 allocates one cell. | `ST_NO_BUF` (nothing allocated), `ST_INVAL` (`len` > `ALLOC_MAX` = 64 KiB, or `q` belongs to another pool), `ST_NOT_FOUND` (stale `q`) |
| `ref(h)`, `ref_chain(b)` | +1 on the cell / on every cell overlapped by [offset, offset + len) along the chain. | `ST_NOT_FOUND`, `ST_LIMIT` (refcount would exceed 15) |
| `free(b)` | -1 on every cell overlapped by [offset, offset + len). A cell reaching 0 returns to the free list, its generation increments, and the pool and quota counts decrement. | `ST_NOT_FOUND` |
| `read(b)` | Streams `len` bytes from `offset` of `head`, following links (and link offsets, §5.5). Byte 0 of the read is lane 0 of the first beat. | `ST_NOT_FOUND`; beats holding an uncorrectable word carry `err` and the response is `ST_POISON` |
| `write(h, off, data)` | Writes at byte `off` of the chain starting at `h`, crossing cells along existing links. Rejected for any cell with refcount > 1 (IFC EN-IFC-010). | `ST_NOT_FOUND`, `ST_PERM` (shared cell), `ST_INVAL` (beyond chain end) |
| `chain_append(a, b)` | Links the last cell overlapped by `a` to `b.head` and records `b.offset` as the link offset, so the bytes before `b.offset` in that cell are skipped by every later traversal. Result `{a.head, a.len + b.len, a.offset}`. The last cell of `a` MUST have refcount 1. No data moves (EN-ARCH-006). | `ST_PERM` (last cell of `a` shared, or already linked to a different successor that is still referenced), `ST_NOT_FOUND` |
| `split(a, at)` | Returns `head = {a.head, at, a.offset}` and `tail = {cell holding byte at, a.len - at, offset in that cell}`; +1 on the boundary cell when `at` is not cell-aligned. No data moves. | `ST_INVAL` (`at` > len), `ST_NOT_FOUND` |

`chain_append` with a link offset is how a private header cell is joined to payload that starts mid-cell in a shared
send-buffer chain (XPT retransmit, TLS record), without copying. A cell has one successor link; a shared cell's link is
read-only, so a sub-range of a shared chain is always addressed by (head, offset, len) and terminated by `len`.

PBM hardware ports (fixed at build time):

| Port | ID | Client | Ops | Bandwidth guarantee | Max `ready` stall |
|---|---|---|---|---|---|
| `mac_rx` | 0 | MAC RX | alloc (prefetch), write, chain_append, free | 1.25 x line rate, priority class 0 | 64 `clk_core` cycles |
| `mac_tx` | 1 | MAC TX | read, free | 1.25 x line rate, priority class 0 | 64 cycles to first beat |
| `hif_w` | 2 | HIF host -> device data | alloc (prefetch), write, chain_append, free | 8 Gb/s (`FEAT_PCIE`), 0.4 Gb/s (`FEAT_QSPI`), class 1 | 256 cycles |
| `hif_r` | 3 | HIF device -> host data | read, free | 8 Gb/s / 0.4 Gb/s, class 1 | 256 cycles |
| `cry` | 4 | CRY inline AEAD (scatter-gather over chains) | read, write, alloc, free | 2 x line rate, class 1 | 256 cycles |
| `net` | 5 | NET fast path | all | best effort, class 2 | - |
| `xpt` | 6 | XPT fast path | all | best effort, class 2 | - |
| `tls` | 7 | TLS record layer | all | best effort, class 2 | - |
| `sce` | 8 | SCE data steering | all | best effort, class 2 | - |
| `cpu` | 9 | Control CPU (firmware of NET, XPT, TLS, SCE, MGT) | all, through CSR registers and the CPU data window (§5.9) | class 3 | - |

Per-port channels (RTL prefix `buf_<port>_`); widths for `CELL_IDX_W` = 24:

| Channel | Dir | Fields | Notes |
|---|---|---|---|
| `cmd` | client -> PBM | `op[3:0]` (1 ALLOC, 2 FREE, 3 REF, 4 REF_CHAIN, 5 CHAIN_APPEND, 6 SPLIT, 7 RESERVE, 8 UNRESERVE, 9 QUOTA_INFO), `tag[7:0]`, `pool[2:0]`, `quota[15:0]`, `len[31:0]`, `a_head[31:0]`, `a_off[15:0]`, `a_len[31:0]`, `b_head`, `b_off`, `b_len` (or `at[31:0]`, `min[31:0]`, `cap[31:0]`) | one beat |
| `rsp` | PBM -> client | `tag`, `status[7:0]`, `r0_head`, `r0_off`, `r0_len`, `r1_*`, `quota[15:0]`, `used[31:0]` | in request order per port |
| `wr` | client -> PBM | header beat (`sop`): `tag`, `handle[31:0]`, `off[31:0]`, `len[15:0]`, `want_ack`; data beats: `data[127:0]`, `empty[7:0]`, `eop` | posted unless `want_ack` |
| `wrsp` | PBM -> client | `tag`, `status` | only with `want_ack` or on error |
| `rdreq` | client -> PBM | `tag`, `head[31:0]`, `off[15:0]`, `len[31:0]` | <= 4 outstanding per port |
| `rd` | PBM -> client | `tag`, `data[127:0]`, `empty[7:0]`, `sop`, `eop`, `err` | in request order per port |
| `pfh` | PBM -> client | `handle[31:0]`, `pool[2:0]` | `mac_rx`, `hif_w`: FIFO of 8 pre-allocated single cells per pool used (§5.6): `mac_rx` RX_INGRESS (+ PKT_RX), `hif_w` TX (+ PKT_TX) with `FEAT_L2PT` |

- **EN-MEM-060** [MUST] PBM MUST implement the IF-16 operations, semantics and error codes of the tables above for
  every port, including chained buffers on every data port. *Ref:* IFC IF-16, §3.6; ARCH OI-ARCH-19. *Verify:* TB-MEM
  reference model (free-list/ownership model).
- **EN-MEM-061** [MUST] PBM MUST check the generation of every `BufHandle` and `QuotaId` in every op and MUST reject a
  mismatch with `ST_NOT_FOUND` and no side effect, reporting `PBM_EVT_STALE_HANDLE` with the port ID on IF-19.
  *Ref:* IFC EN-IFC-007, EN-IFC-014. *Verify:* BLK negative test.
- **EN-MEM-062** [MUST] Responses on `rsp`, `wrsp` and `rd` MUST return in request order per port. On one port a read
  after a write to the same bytes MUST return the written data. A posted write MUST be visible to every port before
  PBM accepts the next `cmd` beat from the writing port. *Ref:* IFC EN-IFC-019. *Verify:* BLK ordering checker.
- **EN-MEM-063** [MUST] `pressure[p]` MUST be recomputed from the thresholds of §5.4 within 4 cycles of any occupancy
  change of pool `p`. *Ref:* IFC IF-16. *Verify:* assertion.
- **EN-MEM-064** [MUST] `alloc` MUST never grant cells from another account's reservation, and a successful `reserve`
  MUST guarantee that the reserved cells can be allocated under that account at any later time. *Ref:* ARCH
  EN-ARCH-009, EN-ARCH-019. *Verify:* BLK exhaustion test with randomized competing allocators.

### 4.2 IF-17 `tmr` - timer service and device time (owner: PLT)

```
interface tmr version 0.2 {
  id IF-17; owner PLT; binding HW_STREAM (RTL consumers), CSR + RING (firmware consumers); clock clk_core;
  op arm     (in u32 expiry_us, in u32 cookie) -> (Status st, out TimerId t) ctx any;
  op cancel  (in TimerId t) -> (Status st) ctx any;                    // ST_NOT_FOUND if already fired
  channel expire : PLT -> consumer event Expire { TimerId t; u32 cookie; } { credits ring depth / ready; }
  op now     () -> (u64 us) ctx any;                                   // monotonic, scaled in test mode (§11.3)
  op utc_now () -> (Status st, out u64 utc_s, out bool trusted, out u8 source) ctx any;
  op utc_set (in u64 utc_s, in u8 source) -> (Status st);              // MGT (host-set); NET SNTP only if MGT enables
  signal time_ns[63:0] : PLT -> MAC, HIF, all;                         // unscaled device timebase (minor add, OI-MEM-07)
  type TimerId u32;   // [15:0] index, [31:16] generation
}
```

Detailed behaviour is in §11. `TimerId` carries a generation so a stale `cancel` is harmless (EN-IFC-007). The
consumer of an expiry is the port (RTL) or firmware task (ring) that armed the timer.

- **EN-MEM-130** [MUST] PLT MUST provide at least `TMR_CAP` concurrently armed timers (ARCH EN-ARCH-023: sum of the
  per-consumer budgets; 100 at 8 / 4, 324 at 64 / 32, 3,652 at the 1024 / 256 range maximum), implemented as a timer RAM
  of `TMR_CAP` rounded up to a multiple of 16 entries (112 at 8 / 4, 336 at 64 / 32), with 10 µs granularity, and MUST
  record per consumer the maximum number of timers armed concurrently (`PLT_TMR_MAX[c]`). *Ref:* IFC EN-IFC-030; ARCH
  EN-ARCH-023. *Verify:* BLK capacity test; IF-17 monitor during VER ST-03.
- **EN-MEM-131** [MUST] An armed timer MUST fire no earlier than `expiry_us` after `arm` and no later than
  `expiry_us` + 20 µs + 4 ns x (number of timers expiring in the same 10 µs slot), and MUST NOT fire after a
  successful `cancel`. *Ref:* IFC IF-17. *Verify:* BLK timing checker, PERF.
- **EN-MEM-132** [MUST] `arm` MUST return `ST_LIMIT` and report it on IF-19 when no timer entry is free (a consumer
  budget defect, EN-IFC-030), `cancel` MUST return `ST_NOT_FOUND`
  for a fired, cancelled or stale `TimerId`, and both MUST respond within 8 `clk_core` cycles on RTL ports and within
  2 µs on the CPU port. *Ref:* IFC EN-IFC-017. *Verify:* BLK test.
- **EN-MEM-133** [MUST] `now()` MUST be monotonic non-decreasing across all power states except POR and MUST derive
  from `time_ns`; `time_ns` MUST advance at 1 ns per ns +/- 50 ppm (reference accuracy) and never be scaled.
  *Ref:* TCP EN-TCP-155 (1 ms TS clock), L3 timestamps. *Verify:* PSI frequency measurement.
- **EN-MEM-134** [MUST] `utc_now` MUST return `trusted = false` until `utc_set` is called with a trusted source after
  the last POR, and whenever time scaling (§11.3) is not 1x. *Ref:* IFC OI-IFC-10; VER DFT-06. *Verify:* BLK test.

### 4.3 IF-18 `cfg` - internal CSR bus (owner: PLT)

```
interface cfg version 0.2 {
  id IF-18; owner PLT; binding CSR; clock clk_core;
  op reg_read (in u32 addr, in u8 master) -> (Status st, out u32 data) ctx hw;
  op reg_write(in u32 addr, in bits<4> be, in u32 data, in u8 master) -> (Status st) ctx hw;
  type master enum u8 { HOST = 0 /*via REG*/, FW = 1 /*control CPU*/, DBG = 2 /*JTAG, test mode only*/ };
}
```

| Item | Value |
|---|---|
| Address space | 24-bit CSR address; block window = 64 KiB (`addr[23:16]` = window index, assigned in §13.1; REG (40) maps the host-visible subset into its 64 KiB host window) |
| Signals | `cfg_req_valid/ready`, `cfg_req_addr[23:0]`, `cfg_req_write`, `cfg_req_wdata[31:0]`, `cfg_req_be[3:0]`, `cfg_req_master[1:0]`; `cfg_rsp_valid`, `cfg_rsp_rdata[31:0]`, `cfg_rsp_status[1:0]` (0 OK, 1 SLVERR -> `ST_INVAL`, 2 PERM -> `ST_PERM`, 3 TIMEOUT -> `ST_HW_ERR`) |
| Masters | REG (host path), control CPU (firmware incl. MGT), JTAG DBG master (test mode only) |
| Arbitration | Round robin between masters; one outstanding access per master; in-order per master |
| Access control | Per-window `HOST_EN`, `FW_EN`, `DBG_EN` bits in `PLT_CFG_ACL[w]` (written by BOOT/firmware at boot, then lockable by `PLT_CFG_ACL_LOCK`) |
| Timeout | A slave that does not respond within 256 `clk_core` cycles completes with TIMEOUT and an IF-19 `evt` (ERROR, `if_id` 18) |

- **EN-MEM-360** [MUST] The CSR fabric MUST implement the item table above, complete every access exactly once with
  the status shown, and keep accesses from one master in order. *Ref:* IFC IF-18. *Verify:* BLK test with a hung slave.
- **EN-MEM-361** [MUST] A HOST-master access to a window whose `HOST_EN` = 0, or a DBG-master access while
  `test_mode_en` = 0, MUST complete with PERM and no side effect. *Ref:* ARCH EN-ARCH-013; SEC debug lockout.
  *Verify:* SV test.
- **EN-MEM-362** [MUST] Uncontended CSR read latency from master request to response MUST be <= 16 `clk_core` cycles
  for PLT, PBM, PHY, MAC and HIF windows, so REG meets its IF-14 bound of 64 cycles. *Ref:* REG §3.5.
  *Verify:* BLK latency check.

### 4.4 IF-21 `crp` - clocks, reset, power (owner: PLT)

Per-block WIRE bundle (signal prefix `crp_<blk>_`):

| Signal | Dir | Description |
|---|---|---|
| `clk_<d>` | PLT -> blk | Clocks of the domains the block uses (§6.1). |
| `clk_en_<d>` | PLT -> blk | Clock-gate enable request for domain `d` (block gates internally). |
| `rst_<r>_n` | PLT -> blk | Reset per reset domain the block belongs to (§7.1), synchronized per EN-MEM-023. |
| `quiesce_req` / `quiesce_ack` | PLT -> blk / blk -> PLT | Before reset or power-down: on `quiesce_req` the block stops accepting new work, completes or aborts outstanding ops (`ST_ABORTED`), frees every buffer it holds, returns credits and raises `quiesce_ack` (IFC EN-IFC-021). |
| `pwr_req[1:0]` / `pwr_ack` | PLT -> blk / blk -> PLT | Target power mode of the block's domain: 0 ON, 1 CLOCK_GATED, 2 RETENTION, 3 OFF (§8). |
| `wake_req` | blk -> PLT | Wake source (async to PLT AO; synchronized by PLT). |
| `test_mode_en` | PLT -> blk | 1 while test mode is active inside lifecycle `TEST` (§15.1); gates every `TM` CSR field. |
| `scan_mode`, `scan_en`, `mbist_*` | PLT DFT -> blk | DFT controls (§15). Inactive (0) in functional mode. |
| `acct_snap` | PLT -> blk | One-cycle pulse: latch `*_BUF_HELD` and channel counters into snapshot registers (§5.10). |
| `fatal` | blk -> PLT | Mirrors the block's IF-19 `fatal`; PLT freezes the crash record (§9.7). |

- **EN-MEM-190** [MUST] Every block that holds state across transactions MUST implement `quiesce_req` /
  `quiesce_ack` and MUST raise `quiesce_ack` within its stated bound (default 1 ms, MAC 100 µs, HIF 10 ms). *Ref:* IFC
  EN-IFC-021; ARCH EN-ARCH-012. *Verify:* BLK and DEV reset tests with traffic in flight.
- **EN-MEM-191** [MUST] PLT MUST NOT assert a block's reset or remove its power before `quiesce_ack`, except on POR,
  on watchdog expiry, or when `quiesce_ack` is late by more than 2x its bound (then PLT forces the reset, logs
  `PLT_EVT_QUIESCE_TIMEOUT` with the block ID, and PBM reclaims the block's buffers by census, §5.10).
  *Ref:* ARCH EN-ARCH-012. *Verify:* FI test with a non-acking block.

### 4.5 IF-24 `nvm` - flash access (owner: PLT)

```
interface nvm version 0.1 {
  id IF-24; owner PLT; binding FW_MSG (firmware consumers), CSR (BOOT early boot); clock clk_core;
  op read  (in u8 part, in u32 off, in u32 len, out BufChain dst) -> (Status st) ctx task;  // len <= 64 KiB
  op write (in u8 part, in u32 off, in BufChain src) -> (Status st) ctx task;               // page program, 256 B pages
  op erase (in u8 part, in u32 off, in u32 len) -> (Status st) ctx task;                    // 4 KiB sector multiples
  op info  (in u8 part) -> (Status st, out u32 size, out u32 erase_unit, out bits<8> acl) ctx any;
}
```

Consumers: BOOT (image slots, boot config), KEY (sealed blobs), MGT (configuration, logs). Partition table in §12.1.

- **EN-MEM-330** [MUST] PLT MUST enforce a per-partition access-control list (consumer x {read, write, erase}) on every
  IF-24 op and return `ST_PERM` with no flash access on violation; the ACL is written by BOOT and locked by
  `PLT_NVM_ACL_LOCK` before `fw_release`. *Ref:* IFC IF-24; SEC S4. *Verify:* SV negative test.
- **EN-MEM-331** [MUST] `write` and `erase` MUST return `ST_INVAL` for ranges not aligned to the page / erase unit or
  beyond the partition, `ST_TIMEOUT` when the flash busy flag does not clear within the device's datasheet maximum
  plus 50 %, and `ST_HW_ERR` after a verify-after-write mismatch. *Verify:* BLK test with flash model faults.

### 4.6 IF-26 `cpu_irq` - firmware interrupt requests (owner: PLT)

```
interface cpu_irq version 0.1 {
  id IF-26; owner PLT; binding WIRE (level request per source) + CSR (cause registers in the source block);
  signal irq_req[N_IRQ_SRC] : blocks -> PLT INTC;      // level, active high, asserted while (status AND mask) != 0
  // INTC per source: enable, priority 0..7 (0 = never); claim / complete per CPU context; threshold
}
```

- **EN-MEM-250** [MUST] The interrupt controller MUST support at least 64 level-sensitive sources (source numbers in
  §9.4), 8 priority levels, a priority threshold, and a claim/complete protocol in which a claimed source is not
  re-presented until completed. *Ref:* IFC IF-26, EN-IFC-027. *Verify:* BLK test.
- **EN-MEM-251** [MUST] Interrupt latency from `irq_req` assertion to the first instruction of the handler MUST be
  <= 100 `clk_cpu` cycles when the CPU is not in a higher-priority handler. *Ref:* IFC §3.8 (FW_FAST class).
  *Verify:* BLK latency test.

### 4.7 IF-27 `i2c` - generic I2C master (owner: PLT)

```
interface i2c version 0.1 {
  id IF-27; owner PLT; binding FW_MSG; clock clk_core;
  op xfer (in u8 bus, in u8 addr7, in opaque<64> wr, in u8 rd_len /*<=64*/) -> (Status st, out opaque<64> rd) ctx task;
}
```

Consumers: PHY firmware support (SFP/SFP+ module EEPROM and diagnostics, PHY 10 §3.3), MGT (board sensors).

- **EN-MEM-332** [MUST] PLT MUST provide 2 I2C master buses (bus 0 = SFP, bus 1 = board) at 100 kHz and 400 kHz,
  serialize `xfer` per bus, and return `ST_TIMEOUT` (no ACK within 9 clocks, or clock stretching > 25 ms) or
  `ST_BUSY` (arbitration lost or bus stuck; PLT then issues 9 recovery clocks and a STOP). *Ref:* IFC IF-27; I2C-bus
  specification UM10204. *Verify:* BLK test with a stuck-bus model.

### 4.8 Interfaces consumed

| IF | Owner | Use by MEM |
|---|---|---|
| IF-19 `evt` | MGT | PBM and PLT report errors, protocol violations, rate-limited drop records (§16) and the crash-record pointer. |
| IF-20 `trace` | MGT | PBM op trace, PLT reset/power/state transitions; disabled in production lifecycle unless SEC enables it (EN-IFC-026). |
| IF-22 `boot` | BOOT | `fw_release` (BOOT -> PLT); `lifecycle()`; PLT also takes `lc_state[2:0]`, `test_mode_active` and `dbg_unlock` as WIRE status from BOOT/SCTL (requested addition, OI-MEM-08). |

## 5. Packet buffer manager (PBM)

### 5.1 Organization

PBM supports every `PKT_MEM_SIZE` that ARCH §7.6 names: 2 MiB (default), 4, 8, 16 and 32 MiB, plus the optional 1.5 MiB
three-macro cost-down (OI-ARCH-28). All address widths and the cell metadata RAM (CMR) are derived from
`N_CELLS` = `PKT_MEM_SIZE` / `CELL_SIZE`; the `BufHandle` format stays 24-bit index + 8-bit generation (IFC §3.5).

| `PKT_MEM_SIZE` | Typical build (ARCH §7.6) | `N_CELLS` | Cell index width `CIW` | Bank size (8 banks) | CMR entry (bits, incl. 7 ECC) | CMR size |
|---|---|---|---|---|---|---|
| 1.5 MiB (option) | 8 / 4 cost-down | 6144 | 13 | 192 KiB | 56 | 42 KiB |
| **2 MiB (default)** | **8 / 4, 1 GbE** | **8192** | **13** | **256 KiB** | **56** | **56 KiB** |
| 4 MiB | 64 / 32 | 16384 | 14 | 512 KiB | 57 | 114 KiB |
| 8 MiB | 64 / 64, 128 / 64 | 32768 | 15 | 1 MiB | 58 | 232 KiB |
| 16 MiB | 256 / 128; smallest `FEAT_10G` build (9.56 MiB needed) | 65536 | 16 | 2 MiB | 59 | 472 KiB |
| 32 MiB | 512 / 128, 1024 / 256 | 131072 | 17 | 4 MiB | 60 | 960 KiB |

| Parameter | Rule | Default (2 MiB, 8 / 4) |
|---|---|---|
| Packet SRAM | 8 banks, word-interleaved, 128 data + 9 ECC bits per word | 8 x 256 KiB |
| Words per cell | `CELL_SIZE` / 16 | 16 |
| Bank of beat `i` of cell `c` | (16 c + i) mod 8 | - |
| Raw bandwidth | 8 banks x 16 B x `clk_core` | 32 GB/s at 250 MHz |
| CMR | `N_CELLS` x (`CIW` + 36 + 7 ECC) bits | 56 KiB |
| Quota accounts `N_QUOTA` | `N_SOCKETS` + `N_TLS_SESSIONS` + `N_INT_CONN` + 8, rounded up to a power of two, <= 255 | 32 (128 at 64 / 32) |

- **EN-MEM-080** [MUST] PBM MUST be parameterized by `PKT_MEM_SIZE` and support at least the sizes of the table above,
  with cell index width `CIW` = log2(`N_CELLS`) (rounded up) used for every stored link and free-list field, and MUST
  return `ST_NOT_FOUND` for a handle whose index is >= `N_CELLS`. *Ref:* ARCH §7.6 supported-size table, EN-ARCH-016.
  *Verify:* BLK regression on the 2 MiB and 32 MiB configurations; build review for the others.

Word interleaving spreads every cell across all banks twice, so any stream of 2 or more beats rotates banks and the
crossbar sustains one beat per cycle per active port without bank-conflict stalls for streaming ports.

### 5.2 Cell metadata (CMR entry, `CIW` + 36 bits + 7 ECC)

| Field | Bits | Meaning |
|---|---|---|
| `NEXT` | `CIW` | Next cell index in the chain or free list; all-ones = none |
| `LINK_OFF` | 8 | Byte offset in `NEXT` at which the chain continues (`CELL_SIZE` <= 256; 512..2048 B builds use 11 bits) |
| `GEN` | 8 | Generation; incremented on every free-to-list |
| `REFCNT` | 4 | 0 = free, 1..15 |
| `POOL` | 3 | Pool ID (§4.1) |
| `POISON` | 1 | An uncorrectable error was detected in this cell's data |
| `QUOTA` | 8 | Quota account index charged for this cell; 0xFF = pool elastic part without account |
| `APORT` | 4 | Port that allocated the cell (debug census) |

ARCH §7.6 estimates the bookkeeping RAM at about 5 B per cell (40 KiB at 2 MiB). The CMR is 7 B per cell at 2 MiB (56 KiB)
because it also holds the generation, link offset, quota and allocating-port fields needed by EN-ARCH-017, EN-ARCH-019
and DFT-07, plus ECC. It is outside `PKT_MEM_SIZE` and does not change the ARCH §7.6 result (EN-ARCH-016 deviation
note, OI-MEM-05).

- **EN-MEM-065** [MUST] The CMR MUST be a separate SECDED-protected SRAM of `N_CELLS` entries with the layout above,
  readable by firmware through `PBM_CMR_RD` (debug) and never writable except by PBM hardware.
  *Ref:* ARCH §7.6. *Verify:* BLK test; ECC injection (EN-MEM-425).
- **EN-MEM-066** [MUST] After reset release PBM MUST zero the packet SRAM, initialize the CMR (all cells free, `GEN`
  = 0, free list in index order) and only then raise `PBM_STATUS.READY`; it MUST accept no port command before READY
  and MUST reach READY within `N_CELLS` x 10 ns + 20 µs at `clk_core` = 250 MHz (`N_CELLS` x 16 words / 8 banks, plus
  margin; about 102 µs at 8192 cells). *Ref:* IFC
  EN-IFC-021; SEC data remanence. *Verify:* BLK and DEV boot test.

### 5.3 Sizing (ARCH §7.6 governs)

MEM adopts `PKT_MEM_SIZE` and the pool rules of ARCH §7.2 / §7.6 and does not restate the formula. ARCH v0.9 default
build: 1 GbE, `N_SOCKETS` 8, `N_TLS_SESSIONS` 4, `N_INT_CONN` 8, `RTT_d` 2 ms; requirement 1.32 MiB; `PKT_MEM_SIZE` =
**2 MiB** (34 % headroom). The smallest `FEAT_10G` build needs 9.56 MiB and uses 16 MiB (on-chip or DRAM, §5.11).

Pool quotas loaded at reset (rules: ARCH §7.2; `R` = line rate in bytes/s, `R1G` = 125,000,000 B/s):

| Pool | Rule (ARCH §7.2) | Default build (2 MiB, 8 / 4) | Reference (4 MiB, 64 / 32) | Runtime retune (MGT) |
|---|---|---|---|---|
| RX_INGRESS | 128 KiB x `R` / `R1G` | 128 KiB (512 cells) | 128 KiB | yes |
| REASM | 32 KiB fixed | 32 KiB (128) | 32 KiB | no |
| TX | 64 KiB x `R` / `R1G` + 1 KiB x `N_SOCKETS` | 72 KiB (288) | 128 KiB | yes |
| CTRL | max(32 KiB, 16 KiB + 0.75 KiB x `N_SOCKETS`) + 4 KiB x `N_INT_CONN` | 64 KiB (256) | 96 KiB | no |
| TLS_REC | `N_TLS_SESSIONS` x 2 x 16,896 B | 132 KiB (528) | 1056 KiB | no |
| PKT_RX (`FEAT_L2PT`, proposed) | 64 KiB x `R` / `R1G` + 8 KiB x `N_PKT_RXQ` | 96 KiB (384) | 96 KiB | yes |
| PKT_TX (`FEAT_L2PT`, proposed) | 64 KiB x `R` / `R1G` + 8 KiB x `N_PKT_TXQ` | 96 KiB (384) | 96 KiB | yes |
| SOCK | `PKT_MEM_SIZE` minus all other pools | 1620 KiB (6480); 1428 KiB (5712) with `FEAT_L2PT` | 2656 KiB; 2464 KiB with `FEAT_L2PT` | yes |

The build tool computes these quotas from the build parameters; PBM loads them into `PBM_POOL_CFG[p]` at reset.

Packet-path pools (`FEAT_L2PT`, HIF 12 §11, MAC 11 §12): ARCH v0.9 has no pools for host frames, so MEM proposes
PKT_RX and PKT_TX above (OI-MEM-18; `N_PKT_RXQ` / `N_PKT_TXQ` default 4 / 4 on PCIe). They take 192 KiB from SOCK in
the default 2 MiB build: the ARCH §7.6 requirement becomes about 1.51 MiB (25 % headroom remains) and SOCK keeps about
3.5 ms of RTT coverage at 1 GbE instead of 4.0 ms. A build that needs the full SOCK budget with the packet path uses
`PKT_MEM_SIZE` = 4 MiB.

- **EN-MEM-067** [MUST] The provisioned `PKT_MEM_SIZE` of every build configuration MUST be >= the ARCH §7.6 result
  for that configuration, and MEM MUST publish it in `PLT_BUILD_MEM`, `PBM_CAP` (§13) and the build report. *Ref:* ARCH EN-ARCH-016.
  *Verify:* build-configuration review; DFT-12 capability read.
- **EN-MEM-068** [MUST] Pool quotas MUST be set at reset from the build-time formulas above; MGT MAY change the
  RX_INGRESS, TX, PKT_RX, PKT_TX and SOCK quotas at runtime only by moving cells between those pools, never below the cells
  currently reserved or held. *Ref:* ARCH §7.2. *Verify:* BLK retune test under load.

### 5.4 Pools, reservations and pressure

Each pool has: `QUOTA` (cells), `RESERVED` (sum of account minima), `USED`, `HWM`, and four thresholds on the elastic
part `E = QUOTA - RESERVED`, measured as elastic cells in use `U_e`:

| Level | Condition (default) | Intended reaction (by the consumer's owner) |
|---|---|---|
| 0 OK | `U_e` < 75 % of `E` | none |
| 1 WARN | 75 % <= `U_e` < 87.5 % | XPT shrinks advertised windows / clamps send caps (ARCH OI-ARCH-22) |
| 2 XOFF | 87.5 % <= `U_e` < 97 % | MAC sends PAUSE if enabled (RX_INGRESS); HIF stops fetching send data (TX/SOCK) |
| 3 CRIT | `U_e` >= 97 % | new elastic allocations fail with `ST_NO_BUF`; reservations still succeed |

Thresholds are per pool in `PBM_POOL_THR[p]` with 1/16 % resolution and a hysteresis of 1/32 of `E` on the way down.

- **EN-MEM-069** [MUST] Allocation from the CTRL pool MUST succeed while any CTRL cell is free, regardless of the
  pressure of other pools, and no other pool MAY borrow CTRL cells. *Ref:* ARCH EN-ARCH-009. *Verify:* flood test.
- **EN-MEM-070** [MUST] A cell freed back to a pool MUST be credited first to the account it was charged to, then to the
  pool's elastic part; `USED`, `RESERVED` and per-account counts MUST be exact at all times (no drift after any
  sequence of ops). *Ref:* ARCH EN-ARCH-017. *Verify:* reference-model scoreboard.

### 5.5 Chaining

Traversal rule for read, ref_chain, free and write: start at (`head`, `offset`); consume bytes to the cell end or until
`len` is exhausted; continue at (`NEXT`, `LINK_OFF`) of the current cell. A `NEXT` of none before `len` is exhausted is
a chain error (`ST_INVAL`, IF-19 `PBM_EVT_CHAIN_SHORT`).

- **EN-MEM-071** [MUST] Every PBM data port MUST accept chains of any length up to `ALLOC_MAX` / `CELL_SIZE` + 1
  cells with arbitrary first-cell offset and arbitrary link offsets, at full port bandwidth. *Ref:* ARCH OI-ARCH-19.
  *Verify:* BLK random-chain test at line rate.

### 5.6 Allocation prefetch for line-rate ports

`mac_rx` and `hif_w` each have a FIFO of 8 pre-allocated single cells from their default pool (RX_INGRESS, TX). PBM
refills a slot within 16 cycles of consumption. Unused prefetched cells are held by PBM, counted as `USED` with
`APORT` = the port, and returned on `quiesce_req`.

- **EN-MEM-072** [MUST] The prefetch FIFOs MUST let MAC RX write a minimum-size frame every 64 B-time at line rate with
  no alloc wait, and an empty FIFO with the pool at CRIT MUST be signalled on `pfh` as `ST_NO_BUF` within 4 cycles so
  MAC counts the drop (MAC drop reason `RX_NO_BUF`). *Verify:* BLK small-frame flood.

### 5.7 ECC, scrubbing and poison

- **EN-MEM-073** [MUST] Packet SRAM words MUST be SECDED protected (128 + 9); single-bit errors MUST be corrected on read
  and written back; double-bit errors MUST set `POISON` on the cell, return `err` on the beat and `ST_POISON` on the
  op, increment `PBM_ECC_UE_CNT` and raise `PBM_INT_STATUS.ECC_UE`. *Ref:* IFC status `ST_POISON`. *Verify:* ECC injection.
- **EN-MEM-074** [MUST] A patrol scrubber MUST read every packet SRAM and CMR word at least once per 24 h (default
  period: one word every 4096 `clk_core` cycles; a full pass takes (`PKT_MEM_SIZE` / 16 + `N_CELLS`) x 16.4 µs, about
  2.3 s at 2 MiB, 36 s at 32 MiB) at lowest arbitration priority. *Verify:* BLK.
- **EN-MEM-075** [MUST] A poisoned cell MUST NOT return to the free list; on its last free it moves to the quarantine
  list (counted in `PBM_QUAR_CNT`), and firmware MAY release it after a write-and-verify test. *Verify:* FI test.

### 5.8 Arbitration

Strict priority by class (0 > 1 > 2 > 3), round robin inside a class, with bandwidth guarantees enforced by a
token bucket per class-0/1 port: a port may win at strict priority only while it has tokens (rate = guarantee of §4.1);
beyond its guarantee it competes in class 3. The scrubber has its own lowest class.

- **EN-MEM-076** [MUST] Each class-0 and class-1 port MUST receive its §4.1 bandwidth guarantee, and the §4.1 maximum
  `ready` stall, under any load on the other ports. *Ref:* ARCH EN-ARCH-004. *Verify:* PERF all-ports saturation test.

### 5.9 CPU data window

The CPU reaches cell data through a 4 KiB window `PBM_CPU_WIN` mapped in its address space: firmware writes
`PBM_CPU_WIN_BASE` (handle and byte offset) and accesses the window with 32-bit loads and stores; PBM translates along
the chain (latency <= 40 `clk_core` cycles per word miss, 16-B line buffer). Shared-cell writes are refused (bus error,
`PBM_INT_STATUS.CPU_PERM`).

### 5.10 Per-owner accounting and census (EN-ARCH-012, DFT-07)

Three mechanisms:

1. **Account counters**: the `QUOTA` field gives exact per-socket / per-session cells held (EN-ARCH-017); readable via
   `quota_info` and `PBM_ACCT_RD`.
2. **Block holdings**: every block that holds buffers keeps `*_BUF_HELD` = cell references it holds (EN-MEM-028). On
   `acct_snap`, all blocks latch it simultaneously into `*_BUF_HELD_SNAP`, and PBM latches `PBM_REF_TOTAL` (sum of all
   `REFCNT`) and per-pool `USED`. Invariant at quiescent points: sum of `*_BUF_HELD_SNAP` over blocks = `PBM_REF_TOTAL_SNAP`.
3. **Census walk**: on `PBM_CENSUS.START` PBM walks the CMR (one entry per cycle, `N_CELLS` x 4 ns) and counts
   allocated cells by `POOL`, by `APORT` and poisoned, into `PBM_CENSUS_*` registers; a census also returns orphaned
   cells of a block that was force-reset (EN-MEM-191) when firmware supplies that block's port ID with `RECLAIM` = 1.

- **EN-MEM-077** [MUST] PBM MUST provide the account counters, the `acct_snap` snapshot and the census walk above, all
  readable through IF-18 in every lifecycle state (no secrets involved). *Ref:* ARCH EN-ARCH-012; VER DFT-07,
  OI-VER-10. *Verify:* DEV end-of-test leak check (EN-VER-007).
- **EN-MEM-078** [MUST] After a block reset that followed a successful quiesce, the census MUST show zero cells held by
  that block; after a forced reset, a `RECLAIM` census MUST return the block's cells to their pools within 1 ms.
  *Ref:* ARCH EN-ARCH-012; IFC EN-IFC-021. *Verify:* FI forced-reset test.

### 5.11 External memory option (requested `FEAT_EXTMEM`)

For builds whose ARCH §7.6 result exceeds the chosen on-chip size (`FEAT_10G`: 9.56 MiB at 8 / 4; `N_SOCKETS` >= 256), PBM MAY place SOCK
and TLS_REC cells in external LPDDR4X (x32, >= 3200 MT/s, 12.8 GB/s raw; 10G full duplex with TLS needs about 6 GB/s
including the encrypt read/write passes). RX_INGRESS, TX, REASM, CTRL and the CMR stay on-chip. Not in the 1G default
build; the tag is requested in OI-MEM-03.

### 5.12 PBM state machine

| State | Entry | Behavior | Exit |
|---|---|---|---|
| P_RESET | `rst_core_n` asserted | all ports `ready` = 0 | reset release -> P_INIT |
| P_INIT | | zero SRAM, init CMR and free list, load pool quotas | done -> P_READY |
| P_READY | | normal operation | `quiesce_req` -> P_DRAIN; uncorrectable CMR error -> P_FAULT |
| P_DRAIN | | completes in-flight ops, returns prefetched cells, refuses new commands with `ST_ABORTED` | idle -> `quiesce_ack`, waits for reset |
| P_FAULT | CMR UE | ports refuse with `ST_HW_ERR`; IF-19 FATAL | device reset only |

- **EN-MEM-079** [MUST] An uncorrectable CMR error MUST put PBM in P_FAULT and raise IF-19 FATAL with
  `PBM_EVT_CMR_UE`, because free-list integrity can no longer be guaranteed. *Verify:* ECC injection on CMR.

## 6. Clocks and clock-domain crossing

### 6.1 Clock domains (final values; ARCH §8.1 was indicative, OI-ARCH-13)

| Clock | Frequency | Source | Users | Gated in |
|---|---|---|---|---|
| `clk_ref` | 25 MHz crystal or external, +/- 50 ppm | XTAL_IN/XTAL_OUT | PLL reference, PHY reference (1G) | never (OFF only) |
| `clk_ao` | 32.768 kHz crystal, or `clk_ref` / 763 when no crystal fitted | XTAL32 / divider | AO domain: power controller, RTC, wake logic | never |
| `clk_core` | 250 MHz (1G builds MAY run 125 MHz, `PLT_CLK_CFG.CORE_DIV`) | PLL0 | MAC core side, NET, XPT, TLS record, CRY, PBM, SCE, REG, HIF core side, PLT fabric | IDLE (per block), SLEEP |
| `clk_cpu` | 400 MHz (200 MHz in low-power profile) | PLL0 / 1.25 or PLL1 | control CPU, ITCM, DTCM, IPC SRAM, INTC | SLEEP (WFI gating any time) |
| `clk_rx` / `clk_tx` | 125 MHz (1G), 156.25 MHz (`FEAT_10G`) | PHY recovered / PLL2 (SerDes reference 125 / 156.25 MHz) | PHY, MAC line side | link down + PD_PHY off |
| `clk_spi` | host SCLK, <= 50 MHz SPI single, <= 50 MHz QSPI quad (§HIF 12) | pin | HIF SPI front end | not a device clock |
| `clk_pcie` | 125 MHz (Gen1/2) / 250 MHz (Gen3) PIPE clock from the PCIe PHY | PCIe REFCLK 100 MHz | HIF PCIe core (pending Project Lead confirmation, HIF 12) | HOST_SEL != PCIe: off |
| `clk_nvm` | 100 MHz (flash SCK <= 50 MHz SDR) | PLL0 / 2.5 | QSPI flash controller | idle |
| `clk_jtag` | TCK <= 25 MHz | pin | TAP | not a device clock |

- **EN-MEM-160** [MUST] PLT MUST generate the clocks of the table above with the stated frequencies and sources, and
  MUST hold every derived clock gated until its PLL reports lock for 10 µs. *Ref:* ARCH §8.1. *Verify:* PSI clock
  observation (DFT-11).
- **EN-MEM-161** [MUST] PLL lock loss MUST gate the affected clocks within 1 µs, raise `PLT_INT_STATUS.PLL_UNLOCK`,
  and trigger a device warm reset if lock is not regained within 1 ms. *Verify:* FI test.

### 6.2 Clock gating

Per-block `clk_en` from `PLT_CLK_GATE` (firmware) and automatic idle gating after 64 idle cycles inside each block.
A block re-enables its own clock combinationally from its input `valid` (synchronized wake), adding at most 2 cycles.

### 6.3 CDC rules

| Crossing type | Mechanism |
|---|---|
| Data streams | Asynchronous FIFO, Gray-coded pointers, 2-flop synchronizers, depth >= 2 x round-trip + burst (owner sizes it) |
| Single-bit levels | 2-flop synchronizer (3-flop if destination > 500 MHz) |
| Pulses | Toggle synchronizer with acknowledge; minimum spacing 4 destination cycles |
| Quasi-static buses | Qualifier handshake (EN-MEM-026) |
| Resets | Asynchronous assert, synchronous release (EN-MEM-023) |

- **EN-MEM-162** [MUST] Every crossing MUST use one of the mechanisms above and be listed in the owning block's CDC
  table; CDC sign-off MUST report zero unwaived violations. *Ref:* ARCH EN-ARCH-011. *Verify:* STA-level CDC tool.

## 7. Resets

### 7.1 Reset domains and sources

| Reset | Signal | Scope | Sources | Clears |
|---|---|---|---|---|
| POR | `rst_por_n` | everything incl. AO | supply monitor on VDD_AO/VDD_CORE (BOR), `POR_N` pin | all state incl. crash record, sticky taint, straps relatched |
| Device warm (R3) | `rst_dev_n` | all except AO, crash record and the DTCM crash area | watchdog, `PLT_RST_CTRL.DEV`, REG R3 request, BOOT on image activation, fatal escalation | all non-AO state; firmware reboots through SROM |
| Function (R2) | `rst_fn_n` | HIF queues, SCE, REG queue state, socket state (via MGT) | PCIe FLR, SPI function reset command, `DEV_CTRL.ENABLE` 1 -> 0 (REG R2) | host-visible queue state; NET link config retained |
| Link | `rst_link_n` | PHY, MAC line side | MGT, link-fault escalation, IF_MODE change | PHY/MAC line state and counters (counters optionally preserved, `MAC_CTRL.KEEP_CNT`) |
| Block soft | `rst_<blk>_n` | one block | `PLT_RST_BLK[blk]` (FW only) | that block |
| Host transport | `rst_hif_n` | HIF transport front end | PERST# (PCIe), `SPI_RST_N` pin | transport only |

R1 (REG queue-level reset) needs no PLT reset; HIF handles it (HIF 12).

### 7.2 Reset sequence (POR and warm)

| Step | POR | Warm (R3) | Bound |
|---|---|---|---|
| 1 | Supplies above BOR thresholds, AO out of reset | quiesce all blocks (EN-MEM-191), assert `rst_dev_n` | warm: <= 10 ms |
| 2 | Latch straps (§10.1), start crystal, PLL0 lock | hold 16 `clk_ref` cycles | 100 µs |
| 3 | Release BOOT, PLT, CRY, KEY, HIF identity logic only (EN-ARCH-007); PBM init (EN-MEM-066) | same | 300 µs |
| 4 | SROM runs, loads and verifies BL2, BL2 loads and verifies FW (SEC 31) | same | <= 250 ms (flash read 1 MiB at 50 MB/s = 21 ms, ECDSA P-384 verify x 2) |
| 5 | `fw_release`: PLT releases all remaining blocks (§10.2) | same | 1 ms |
| 6 | FW init, REG `DEV_STATUS` = READY | same | <= 50 ms |

- **EN-MEM-192** [MUST] Before `fw_release`, PLT MUST hold every block except BOOT, PLT, CRY, KEY, PBM (init only,
  no port enabled) and the HIF identity/status logic in reset. *Ref:* ARCH EN-ARCH-007. *Verify:* DEV test probing
  each block's reset state before `fw_release`.
- **EN-MEM-193** [MUST] Device-level recovery bounds MUST be: POR to READY <= 350 ms; warm reset request to READY
  <= 400 ms; function reset (R2) to queues re-enabled <= 100 ms; link reset to link-up attempt <= 10 ms (the link
  itself then follows PHY 10 timing). These bound FI oracle O5 below the VER defaults (1 s link-level, 5 s device-level).
  *Ref:* VER OI-VER-14. *Verify:* FI reset campaign, PERF timing.
- **EN-MEM-194** [MUST] The reason for the last reset (POR, BOR, pin, watchdog, firmware, host R2/R3, fatal) MUST be
  recorded in the AO register `PLT_RST_CAUSE` and survive warm reset. *Verify:* DEV test per cause.

## 8. Power

### 8.1 Power domains

| Domain | Contents | Supply | Modes |
|---|---|---|---|
| PD_AO | POR, straps latch, power controller, RTC, wake logic, crash record, `PLT_RST_CAUSE`, OTP shadow status | VDD_AO 0.8 V | always on |
| PD_CORE | all core logic, CPU subsystem, PBM, CMR | VDD_CORE 0.8 V | ON, CLOCK_GATED, RETENTION, OFF |
| PD_PHY | PHY PCS/SerDes, MAC line side | VDD_CORE + VDDA_SERDES 0.9 V / 1.8 V | ON, LPI (`FEAT_EEE`), OFF |
| PD_HOSTIF | PCIe PHY and controller; SPI front end | VDDA_PCIE 0.9 V / 1.8 V (PCIe), VDDIO_HOST | ON, OFF; PCIe part OFF whenever `HOST_SEL` != PCIe or the build omits `FEAT_PCIE` |

### 8.2 Device power states (REG 40 states mapped)

| REG state | PD_CORE | PD_PHY | PD_HOSTIF | Retained | Wake sources | Wake latency to RUN |
|---|---|---|---|---|---|---|
| RUN / READY | ON | ON | ON | all | - | - |
| IDLE | CLOCK_GATED per block, CPU in WFI | ON (or LPI) | ON | all | any interrupt, host access, frame RX | <= 10 µs |
| SLEEP | RETENTION (SRAMs retained, logic off, PLLs off) | OFF or link-maintaining low power (MGT policy) | SPI: front end on; PCIe: L1.2 / D3hot | sockets, queues, PBM contents, firmware state | host access / IRQ line, WAKE pin, magic packet if PD_PHY kept on, RTC | <= 2 ms (PLL lock 100 µs, SRAM wake 50 µs, firmware resume 1 ms); +PHY link time if PD_PHY was off |
| OFF | OFF | OFF | OFF | AO only | `POR_N` / supply | full boot (EN-MEM-193) |

Sockets survive SLEEP as device state, but remote peers may time out while the device does not answer; MGT owns that
policy. This answers REG OI-REG-05.

- **EN-MEM-220** [MUST] PLT MUST implement the power states, retention scope and wake latencies of §8.2, and MUST enter
  SLEEP only after every block in PD_CORE has acknowledged `pwr_req` = RETENTION. *Ref:* REG OI-REG-05.
  *Verify:* PSI power-state test, DEV wake timing.
- **EN-MEM-221** [MUST] PD_HOSTIF PCIe logic MUST be powered off when `HOST_SEL` selects SPI or QSPI, and the device
  MUST be fully functional in that configuration (SPI-only operation). *Ref:* ARCH EN-ARCH-015. *Verify:* DEV test
  with each `HOST_SEL` value.

## 9. Control CPU subsystem and firmware platform

### 9.1 CPU core

| Item | Choice | Rationale |
|---|---|---|
| ISA | RV32IMAC + Zicsr + Zifencei, machine and user modes | open ISA, compact code, mature toolchains; no FPU needed for protocol work |
| Clock | `clk_cpu` 400 MHz | TLS handshakes in firmware with PKA in CRY; NET/XPT slow path |
| Pipeline | in-order, single-issue, static branch prediction | determinism for interrupt latency (EN-MEM-251) |
| Memory protection | PMP, >= 16 regions | isolate firmware tasks and lock ITCM |
| Debug | RISC-V debug spec 0.13 module via JTAG DTM, gated by `DBG_EN` (§15.1) | EN-SEC-090/091 |
| Interrupts | external via INTC (§4.6); timer and software interrupts locally | |

### 9.2 CPU memory map

| Base | Size | Region | Access |
|---|---|---|---|
| 0x0000_0000 | 64 KiB | SROM (SEC; mask ROM) | X in M-mode only before `fw_release`; then unmapped (EN-MEM-301) |
| 0x1000_0000 | 512 KiB | ITCM | RWX until `fw_release`, then RX (write lock) |
| 0x2000_0000 | `DTCM_SIZE` (§9.3) | DTCM | RW, never X (PMP) |
| 0x3000_0000 | 64 KiB | IPC SRAM (rings, mailboxes; BL2 execution area before `fw_release`) | RW |
| 0x4000_0000 | 16 MiB | CSR space (IF-18, FW master) | RW, uncached, strongly ordered |
| 0x5000_0000 | 4 KiB | PBM CPU window (§5.9) | RW |
| 0x6000_0000 | 16 MiB | XIP flash window (read-only, BOOT only; disabled after `fw_release`) | R |

### 9.3 DTCM budget (includes TLS handshake scratch, OI-ARCH-20)

| Use | Formula | 8 / 4 default | 64 / 32 point |
|---|---|---|---|
| TLS handshake scratch | `TLS_MAX_HANDSHAKES` x 24 KiB, `TLS_MAX_HANDSHAKES` = min(8, `N_TLS_SESSIONS`) | 96 KiB | 192 KiB |
| TLS session/ticket metadata (no keys) | `N_TLS_SESSIONS` x 512 B | 2 KiB | 16 KiB |
| NET tables (neighbor, routes, DNS cache, DHCP) | 32 KiB fixed | 32 KiB | 32 KiB |
| XPT slow-path state | `N_SOCKETS` x 256 B + 8 KiB | 10 KiB | 24 KiB |
| SCE / MGT state, config, log ring | 48 KiB fixed | 48 KiB | 48 KiB |
| RTOS, task stacks (8 tasks x 8 KiB), ISR stack | 80 KiB fixed | 80 KiB | 80 KiB |
| Heap (certificate parsing, X.509 chain) | 64 KiB fixed | 64 KiB | 64 KiB |
| Crash record area (not cleared by warm reset) | 4 KiB | 4 KiB | 4 KiB |
| Total | | 336 KiB | 460 KiB |
| `DTCM_SIZE` | next 64 KiB step with >= 10 % margin | **384 KiB** | **512 KiB** |

- **EN-MEM-252** [MUST] `DTCM_SIZE` MUST be at least the §9.3 total for the build plus 10 %, and the budget MUST include
  `TLS_MAX_HANDSHAKES` x 24 KiB of handshake scratch. *Ref:* ARCH OI-ARCH-20. *Verify:* build review; firmware
  linker-map check in CI.
- **EN-MEM-253** [MUST] ITCM, DTCM and IPC SRAM MUST be SECDED protected; a correctable error is corrected and
  counted, an uncorrectable error raises a precise bus error to the CPU and IF-19 FATAL. *Verify:* ECC injection.

### 9.4 Interrupt source table (IF-26)

| Src | Name | Block | Src | Name | Block |
|---|---|---|---|---|---|
| 0 | reserved (never) | - | 16 | IRQ_HIF_ERR | HIF |
| 1 | IRQ_PLT_WDT_WARN | PLT | 17 | IRQ_REG | REG |
| 2 | IRQ_PLT | PLT (PLL, quiesce timeout, TM violation) | 18-21 | IRQ_IPC0..3 | IPC ring engine |
| 3 | IRQ_TMR | PLT timer ring | 22 | IRQ_SCE | SCE |
| 4 | IRQ_NVM | PLT | 23 | IRQ_NET | NET |
| 5 | IRQ_I2C0 | PLT | 24 | IRQ_XPT | XPT |
| 6 | IRQ_I2C1 | PLT | 25 | IRQ_TLS | TLS |
| 7 | IRQ_PBM | PBM | 26 | IRQ_CRY | CRY |
| 8 | IRQ_PBM_PRESS | PBM pressure change | 27 | IRQ_KEY | KEY |
| 9 | IRQ_PHY0 | PHY (link, AN, fault) | 28 | IRQ_BOOT | BOOT |
| 10 | IRQ_PHY_EXT | external PHY / SFP pin | 29 | IRQ_MGT_EVT | IF-19 event FIFO |
| 11 | IRQ_MAC | MAC | 30 | IRQ_TRACE | IF-20 buffer |
| 12 | IRQ_MAC_STAT | MAC counter half-full | 31 | IRQ_GPIO | PLT GPIO |
| 13 | IRQ_HIF | HIF queue/transport | 32-63 | reserved | - |
| 14 | IRQ_HIF_DMA | HIF DMA | | | |
| 15 | IRQ_HIF_RST | HIF host reset (PERST#, FLR, SPI reset) | | | |

### 9.5 IPC rings (FW_MSG and RING bindings)

The IPC ring engine connects RTL blocks to firmware (RING binding, IFC §3.2) and firmware tasks to each other
(FW_MSG). A ring is an array of 32-byte slots in IPC SRAM or DTCM with producer and consumer indices in ring-engine
registers; the engine raises the consumer's IPC interrupt when a ring goes non-empty (coalescing: count and 10 µs
timer per ring).

| Item | Value |
|---|---|
| Rings | 32 (16 RTL -> FW, 16 FW -> RTL); FW <-> FW queues are RTOS queues in DTCM using the same slot format |
| Slot | 32 B: `if_id` u8, `channel` u8, `flags` u8, `len` u8 (payload bytes 0..28), payload (IDL struct, packed LE per EN-IFC-006); longer messages carry a `BufChain` |
| Credits | Ring depth = credits (EN-IFC-018); producer refuses with `ST_AGAIN` when full |
| Hello | first slot after reset on every ring: interface version (EN-IFC-024) |

- **EN-MEM-254** [MUST] The IPC ring engine MUST implement the ring and slot format above, preserve order per ring,
  and never overwrite an unconsumed slot. *Ref:* IFC EN-IFC-018, EN-IFC-019, EN-IFC-024. *Verify:* BLK test.

### 9.6 Firmware runtime (OI-ARCH-02)

| Item | Rule |
|---|---|
| Kernel | Preemptive fixed-priority RTOS with static allocation (no heap allocation after init except the bounded heap of §9.3); product choice OI-MEM-10 |
| Tasks | One task per firmware block: MGT, NET, XPT, TLS (handshake workers = `TLS_MAX_HANDSHAKES`), SCE, BOOT services; plus idle/health task |
| Priorities | ISR > timer-expiry dispatch > NET/XPT slow path > SCE > TLS handshake > MGT > health/idle |
| ISRs | Acknowledge cause, post an event to the owning task, return; no blocking and no allocation (EN-IFC-016) |
| FW_MSG | Bounded queues; `post` fails with `ST_AGAIN` when full; per-queue high-water mark counter |
| Privilege | RTOS in M-mode; tasks MAY run in U-mode with PMP regions per task (SHOULD for TLS and NET parsers, SEC S1) |
| Timing | context switch <= 2 µs; FW_FAST ops <= 10 µs; FW_TASK ops <= 1 ms (IFC latency classes) |

- **EN-MEM-255** [MUST] The firmware runtime MUST meet the rules of the table above; every FW_MSG queue and ring MUST
  be statically sized and expose its high-water mark through MGT. *Ref:* IFC §3.8, EN-IFC-016, EN-IFC-017.
  *Verify:* firmware static analysis; DEV stress test.
- **EN-MEM-256** [SHOULD] Firmware tasks that parse network input (NET, TLS handshake, X.509) SHOULD run in U-mode with
  PMP restricting them to their own data. *Ref:* SEC S1. *Verify:* review.

### 9.7 Watchdog and crash record (DFT-09)

| Item | Value |
|---|---|
| Watchdog | `clk_ao`-clocked; timeout `PLT_WDT_TIMEOUT` (default 2 s); warning interrupt at 50 %; expiry -> crash record freeze + device warm reset |
| Kick rule | health task kicks only when every registered task has posted a heartbeat within its deadline |
| Crash record | 256 B in PD_AO registers + 4 KiB DTCM area: magic, reset cause, `mcause`, `mepc`, `mtval`, `ra`, `sp`, task ID, block ID of the last IF-19 FATAL, firmware version, uptime, last 32 IF-19 events, last 64 trace entries |
| Survival | warm reset (not POR); cleared by MGT after host read |

- **EN-MEM-257** [MUST] Watchdog expiry or any IF-19 FATAL MUST freeze the crash record before reset, and the record MUST
  be readable by MGT after the next boot; it MUST NOT contain key material or TLS plaintext. *Ref:* VER DFT-09;
  ARCH EN-ARCH-013. *Verify:* FI test (forced watchdog, forced fatal).
- **EN-MEM-258** [MUST] The watchdog MUST NOT be disabled by firmware after `fw_release` except while `DBG_EN` = 1 and
  the CPU is halted by the debugger. *Verify:* SV test.

## 10. Boot bring-up, straps and firmware hand-off

### 10.1 Straps and OTP override (OI-ARCH-18)

| Strap pin(s) | Field | Encoding | Sampled |
|---|---|---|---|
| `HOST_SEL[1:0]` | host transport | 00 PCIe, 01 SPI, 10 QSPI, 11 reserved | at POR release, 16 `clk_ref` cycles after the supply is good; weak internal pull-down (default PCIe) |
| `IF_MODE[2:0]` | PHY interface mode | PHY 10 §1 enumeration (000 1G_RGMII, 001 1G_SGMII, 010 10G (`FEAT_10G`), others reserved) | same |
| `BOOT_SRC` | boot source | 0 QSPI flash, 1 host-load (RAW/TEST only) | same |

Resolution, done by PLT in hardware at POR and readable in `PLT_STRAP_STATUS` (pins, OTP value, effective value,
source):

1. If the OTP strap-override field (SEC map) is programmed and the lifecycle is PROVISIONING or later, the OTP value
   is effective and the pins are ignored.
2. Otherwise the pin value is effective.
3. If the effective `HOST_SEL` names a transport whose logic is absent from the build (no `FEAT_PCIE` or no
   `FEAT_QSPI`) or is 11, PLT selects the first present transport in the order SPI, QSPI, PCIe and sets
   `PLT_STRAP_STATUS.HOST_FALLBACK`. A build with SPI/QSPI only therefore boots correctly with any strap setting.
4. Effective `IF_MODE` values that are reserved or need an absent feature select 1G_RGMII with `IF_FALLBACK` set.

- **EN-MEM-300** [MUST] PLT MUST latch and resolve the straps per §10.1 at every POR (not at warm reset), expose pins,
  OTP value and effective value in `PLT_STRAP_STATUS`, and forward the effective values to REG for its host-visible
  status register. *Ref:* ARCH OI-ARCH-18, EN-ARCH-015. *Verify:* DEV test of every strap / OTP / build combination.
- **EN-MEM-301** [MUST] `BOOT_SRC` = host-load MUST be ignored unless the lifecycle state is RAW or TEST. *Ref:* SEC
  31 §8. *Verify:* SV test on a SECURED part.

### 10.2 Hand-off sequence (SROM -> BL2 -> FW, SEC 31 §8)

| Step | Actor | Action | PLT hardware support |
|---|---|---|---|
| 1 | PLT | POR sequence steps 1-3 (§7.2); CPU reset vector = SROM base | only BOOT/PLT/CRY/KEY/PBM-init/HIF-identity out of reset |
| 2 | SROM | Reads BL2 from flash partition `BL2_A/B` into IPC SRAM through IF-24 (CSR binding), verifies ECDSA P-384 with CRY, executes it from IPC SRAM (EN-SEC-063: execute the verified copy) | SROM region executable; XIP window disabled for execution (read-only data path) |
| 3 | BL2 | Loads FW slot A/B into ITCM and DTCM init image, verifies, writes the boot-complete latch, programs `PLT_CFG_ACL`, `PLT_NVM_ACL` and their locks | ITCM writable only before `fw_release` |
| 4 | BL2 | Asserts IF-22 `fw_release` (through BOOT) and jumps to the FW entry in ITCM | on `fw_release` PLT: write-locks ITCM, unmaps SROM and XIP, zeroizes IPC SRAM (16 K cycles), releases the remaining block resets in dependency order PBM ports, MAC, NET, XPT, TLS, SCE, REG queue logic, HIF queues, PHY |
| 5 | FW | Initializes blocks, exchanges `hello` on every ring, sets REG `DEV_STATUS` = READY | - |

- **EN-MEM-302** [MUST] On `fw_release` PLT MUST, in this order and before releasing any further reset: set the ITCM
  write lock, unmap the SROM and XIP windows, and zeroize IPC SRAM; none of these MAY be undone except by a device
  warm reset or POR. *Ref:* SEC EN-SEC-063; ARCH EN-ARCH-007. *Verify:* SV test attempting ITCM writes and SROM reads
  after hand-off.
- **EN-MEM-303** [MUST] PLT MUST ignore `fw_release` unless the boot-complete latch is set, and MUST record in
  `PLT_BOOT_STATUS` the time from POR to `fw_release` and the selected firmware slot reported by BOOT.
  *Ref:* SEC 31 §8. *Verify:* DEV boot test.

## 11. Timer service internals (IF-17)

### 11.1 Timer wheel

Hierarchical wheel of 3 levels x 256 slots at a 10 µs tick: level 0 spans 2.56 ms, level 1 655 ms, level 2 167.8 s;
longer expiries are parked in level 2 and re-armed on wrap (expiry field 32 bits of µs, max about 71 min per `arm`;
longer protocol timers re-arm). Timer RAM entry: index, generation, consumer port, cookie, expiry; capacity
`N_TIMERS` (EN-MEM-130). Expiry processing cascades one level-1 slot per 256 ticks and drains a slot at 1 entry per
`clk_core` cycle.

### 11.2 Consumers

RTL consumers (XPT, NET fast path, TLS record, SCE) each have an IF-17 HW_STREAM port; firmware tasks use one ring
per task class through the IPC engine (IRQ_TMR).

### 11.3 Test-mode time operations (IFC v0.7 `tm_scale`, `tm_warp`, `tm_freeze`; VER DFT-06)

| Op | Behavior |
|---|---|
| `tm_scale(num, den)` | Virtual time advances at num/den of real time, num/den in [1/1000, 1000/1]; applies to `now()` and to every IF-17 expiry of every consumer (NET, XPT, TLS, SCE, MGT); does not apply to `time_ns`, PHY/MAC timers, the watchdog or PCIe/SPI timeouts |
| `tm_warp(us)` | Virtual time jumps forward; every timer whose expiry is passed fires now, in expiry order |
| `tm_freeze(b)` | Virtual time stops; expiries are held |
| Visibility | Current scale, frozen flag and total warp in `PLT_TMR_TM_STATUS` (readable in every state) and an IF-19 event on every change |

- **EN-MEM-135** [MUST] `tm_scale`, `tm_warp` and `tm_freeze` MUST return `ST_PERM` with no effect unless
  `test_mode_en` = 1 (§15.1), and MUST be present in every build. *Ref:* IFC EN-IFC-029; ARCH EN-ARCH-020; VER DFT-06,
  OI-VER-09. *Verify:* SV-23; EN-VER-040 test.
- **EN-MEM-136** [MUST] When `test_mode_en` falls, PLT MUST restore scale 1/1 and unfreeze, keep virtual time
  monotonic (no backward step), and keep `utc_now` untrusted until the next trusted `utc_set`. *Ref:* EN-MEM-134.
  *Verify:* BLK test.

## 12. NVM and I2C

### 12.1 QSPI flash controller and partitions

| Item | Value |
|---|---|
| Device | QSPI NOR, 3.3 V or 1.8 V, 16 MiB default (`NVM_SIZE`, 8-64 MiB), JEDEC SFDP discovery, 4-byte addressing above 16 MiB |
| Bus | SCK <= 50 MHz SDR, 1-1-4 / 1-4-4 read, 1-1-1 program/erase; 50 MB/s read |
| Partitions (default 16 MiB) | `BL2_A` 128 KiB, `BL2_B` 128 KiB, `FW_A` 4 MiB, `FW_B` 4 MiB, `CFG` 256 KiB (two copies), `KEYBLOB` 128 KiB, `LOG` 1 MiB, `CRASH` 64 KiB, spare remainder |
| Locking | Flash write-protect pin and status-register block protect for `BL2_*` set by BL2; partition ACL per EN-MEM-330 |
| Errors | busy timeout, verify mismatch, SFDP absent -> `PLT_INT_STATUS.NVM_ERR` and IF-19 |

- **EN-MEM-333** [MUST] The flash controller MUST support the device class, bus modes and partition table above and MUST
  assert the flash `WP#` pin from BL2 lock until the next reset. *Ref:* SEC S4. *Verify:* PSI test.

### 12.2 I2C

Two open-drain masters (EN-MEM-332): bus 0 SFP/SFP+ module (A0h/A2h pages, PHY 10), bus 1 board (temperature, power
monitor, optional EEPROM). 7-bit addressing, repeated start, clock stretching; no multi-master.

## 13. Registers

### 13.1 CSR window map (IF-18 address space, `addr[23:16]`)

| Window | Block | Window | Block |
|---|---|---|---|
| 0x00 | PLT (clocks, reset, power, straps, boot status, ACLs, DFT status) | 0x08 | REG internal |
| 0x01 | PLT timers | 0x09 | SCE |
| 0x02 | PLT NVM, I2C, GPIO | 0x0A | NET |
| 0x03 | PLT INTC, IPC ring engine, watchdog, crash record | 0x0B | XPT |
| 0x04 | PBM | 0x0C | TLS |
| 0x05 | PHY (10 §8) | 0x0D | CRY / KEY (SEC) |
| 0x06 | MAC (11) | 0x0E | BOOT (SEC) |
| 0x07 | HIF (12) | 0x0F | MGT event / trace buffers |

### 13.2 PLT registers (window 0x00..0x03)

| Offset | Name | Access | Fields |
|---|---|---|---|
| 0x00_000 | `PLT_ID` | RO | [15:0] block ID 0x0013, [23:16] minor, [31:24] major |
| 0x00_004 | `PLT_BUILD_CFG` | RO | feature tag bits: 0 `FEAT_10G`, 1 `FEAT_PCIE`, 2 `FEAT_QSPI`, 3 `FEAT_TLS12`, 4 `FEAT_TFO`, 5 `FEAT_JUMBO`, 6 `FEAT_EEE`, 7 `FEAT_L2PT`, 8 `FEAT_ZCOPY`, 9 `FEAT_EXTMEM` (requested); [18:16] `PCIE_GEN` (0 none, else the generation number 3 or 4), [20:19] `PCIE_LANES` (0 none, 1 or 2) per EN-HIF-146; feeds REG capability registers (DFT-12) |
| 0x00_008 | `PLT_BUILD_SIZES` | RO | [15:0] `N_SOCKETS`, [31:16] `N_TLS_SESSIONS` |
| 0x00_03C | `PLT_BUILD_SIZES2` | RO | [7:0] `N_HQ`, [15:8] `N_INT_CONN`, [31:16] `N_TIMERS` |
| 0x00_00C | `PLT_BUILD_MEM` | RO | [15:0] `PKT_MEM_SIZE` in 64 KiB units, [19:16] log2(`CELL_SIZE`), [31:20] `DTCM_SIZE` in KiB / 16 |
| 0x00_010 | `PLT_STRAP_STATUS` | RO | [1:0] HOST_SEL pins, [3:2] OTP, [5:4] effective, 6 HOST_FALLBACK, [10:8] IF_MODE pins, [13:11] OTP, [16:14] effective, 17 IF_FALLBACK, 18 OTP override active, 19 BOOT_SRC |
| 0x00_014 | `PLT_LC_STATUS` | RO | [2:0] lifecycle (BOOT), 3 `test_mode_en`, 4 `DBG_EN`, 5 taint (SEC), 6 OTP emulation active (§15.6) |
| 0x00_018 | `PLT_RST_CAUSE` | RO (AO) | cause bits per EN-MEM-194 |
| 0x00_01C | `PLT_RST_CTRL` | SC | 0 DEV (warm reset), 1 LINK, 2 FN |
| 0x00_020 | `PLT_RST_BLK` | RW | one bit per block, 1 = held in reset (after quiesce) |
| 0x00_024 | `PLT_CLK_CFG` | RW | [1:0] CORE_DIV, [3:2] CPU profile, 4 CLK_OBS_EN, [9:5] CLK_OBS_SEL (effective only with `scan_allowed`) |
| 0x00_028 | `PLT_CLK_GATE` | RW | per-block clock enable |
| 0x00_02C | `PLT_PWR_CTRL` | RW | [1:0] target state (IDLE/SLEEP), wake source enables |
| 0x00_030 | `PLT_PWR_STATUS` | RO | current state, per-domain status, last wake source |
| 0x00_034 | `PLT_BOOT_STATUS` | RO | boot-complete latch, slot, POR-to-release time (µs) |
| 0x00_040 | `PLT_INT_STATUS` / 0x044 `PLT_INT_MASK` | W1C / RW | PLL_UNLOCK, QUIESCE_TO, TM_VIOL, NVM_ERR, WDT_WARN, I2C0, I2C1 |
| 0x00_048 | `PLT_TM_VIOL_CNT` | RC | refused writes to `TM` fields (test mode off) and to `MG` fields (non-FW master), all blocks |
| 0x00_050 | `PLT_ACCT_SNAP` | SC | issue `acct_snap` |
| 0x00_100.. | `PLT_CFG_ACL[w]`, `PLT_CFG_ACL_LOCK` | RW until lock | per window HOST_EN, FW_EN, DBG_EN |
| 0x00_200.. | `PLT_DFT_*` | RO / TM | MBIST control and result, scan status, OTP-emulation control (§15) |
| 0x01_000.. | `PLT_TMR_*` | RW / RO / TM | timer CPU port (arm, cancel), `now` 64-bit, `utc` regs, `PLT_TMR_TM_STATUS`, `PLT_TMR_TM_CTRL` (TM) |
| 0x02_000.. | `PLT_NVM_*`, `PLT_I2C*_*`, `PLT_GPIO_*`, `PLT_NVM_ACL[p]`, `PLT_NVM_ACL_LOCK` | RW | |
| 0x03_000.. | `PLT_INTC_*`, `PLT_IPC_*`, `PLT_WDT_*`, `PLT_CRASH[64]` | RW / RO | per §9 |

### 13.3 PBM registers (window 0x04)

| Offset | Name | Access | Fields |
|---|---|---|---|
| 0x000 | `PBM_ID` | RO | block ID 0x0004, version |
| 0x004 | `PBM_CAP` | RO | `N_CELLS`, `CELL_SIZE`, `N_QUOTA`, ports, EXTMEM present |
| 0x008 | `PBM_STATUS` | RO | READY, state (§5.12) |
| 0x010 | `PBM_INT_STATUS` / 0x014 `PBM_INT_MASK` | W1C / RW | ECC_CE, ECC_UE, CMR_UE, STALE_HANDLE, CHAIN_SHORT, CPU_PERM, POOL_CRIT, CENSUS_DONE |
| 0x100 + 0x20 p | `PBM_POOL_CFG[p]` | RW (retune rules EN-MEM-068) | quota cells |
| 0x104 + 0x20 p | `PBM_POOL_THR[p]` | RW | WARN, XOFF, CRIT thresholds |
| 0x108 + 0x20 p | `PBM_POOL_USED[p]` / `_RES` / `_HWM` | RO / RO / RC | cells used, reserved, high-water mark |
| 0x114 + 0x20 p | `PBM_POOL_NOBUF_CNT[p]` | RC | `ST_NO_BUF` returns (drop reason PBM `NO_BUF`) |
| 0x200 | `PBM_ACCT_SEL` / 0x204 `PBM_ACCT_RD` | RW / RO | quota account readout (used, min, cap) |
| 0x210 | `PBM_REF_TOTAL` / 0x214 `_SNAP` | RO | sum of REFCNT |
| 0x220.. | `PBM_CENSUS_CTRL`, `PBM_CENSUS_POOL[8]`, `PBM_CENSUS_PORT[16]`, `PBM_QUAR_CNT` | SC / RO | §5.10 |
| 0x300.. | per-port counters `PBM_PORT_OPS[10]`, `PBM_PORT_STALL[10]`, `PBM_PORT_ERR[10]` | RC | EN-IFC-023 |
| 0x380 | `PBM_ECC_CE_CNT`, `PBM_ECC_UE_CNT`, `PBM_ECC_LAST_ADDR` | RC / RO | |
| 0x390 | `PBM_ERR_INJ` | MG | §15.3 |
| 0x394 | `PBM_ALLOC_FAIL_INJ` | MG | §15.3 |
| 0x3A0 | `PBM_CMR_RD_IDX` / `PBM_CMR_RD` | RW / RO | debug CMR read |

## 14. Performance and timing targets

| Item | Target | Requirement |
|---|---|---|
| PBM throughput | one 128-bit beat per cycle per active port up to 8 concurrent streaming ports; aggregate >= 4 x line rate full duplex plus CRY passes | EN-MEM-400 |
| PBM alloc / free latency | alloc 8 cycles, free 4 cycles per cell (free of an n-cell chain n x 4) | EN-MEM-401 |
| PBM read first-beat latency | <= 24 cycles uncontended | EN-MEM-401 |
| CSR read latency | <= 16 cycles (EN-MEM-362) | |
| Timer accuracy | EN-MEM-131 | |
| Interrupt latency | <= 100 `clk_cpu` cycles (EN-MEM-251) | |
| Boot and recovery | EN-MEM-193 | |
| Wake latency | §8.2 | EN-MEM-220 |

- **EN-MEM-400** [MUST] PBM MUST sustain one beat per cycle per active port for up to 8 concurrent streaming ports
  at `clk_core` = 250 MHz, enough for 1 GbE and `FEAT_10G` full duplex with TLS. *Ref:* ARCH EN-ARCH-004.
  *Verify:* PERF saturation test.
- **EN-MEM-401** [MUST] Uncontended PBM latencies MUST be <= 8 cycles for alloc, 4 cycles per cell for free and
  24 cycles to the first read beat. *Verify:* BLK latency measurement.

## 15. Design for test (DFT-01..12) and test-mode gating

### 15.1 Test mode, DBG_EN and scan gating

ARCH v0.8 §9 (Project Lead ruling closing OI-ARCH-21): test mode exists only inside lifecycle `TEST`, entered and left
only through the SEC (31) procedure; leaving `TEST` forces it off. Non-security diagnostics are not test mode and are
available in every lifecycle state through MGT (EN-ARCH-021; VER DFT-03n). PLT turns this into four hardware signals:

| Signal | Definition (PLT hardware) | Gates |
|---|---|---|
| `test_mode_en` | `test_mode_active` (SEC/BOOT WIRE, set only by SEC's entry procedure) AND lifecycle = `TEST` | Class-TM fields (`TM`): IF-17 `tm_*`, CPU-memory ECC injection (DFT-03s), lossless trace (DFT-04), OTP emulation (§15.6) |
| `DBG_EN` | lifecycle in {RAW, TEST} OR `dbg_unlock` (SEC EN-SEC-091 authenticated unlock, main CPU only) | JTAG access to the CPU debug module and the IF-18 DBG master. Independent of test mode; gates no `TM` and no `MG` field |
| `scan_allowed` | lifecycle in {RAW, TEST}; never in PROVISIONING or later, even with `dbg_unlock` | TAP scan, MBIST-manual, boundary-scan EXTEST, OTP programming instructions, `CLK_OBS` output |
| (none) | Class-MGT diagnostics (`MG`): FW-master writes only | PHY `PHY_FAULT_INJ`, MAC FCS / TX error / RX no-buffer injection, HIF DMA and SPI CRC injection, PBM packet-buffer ECC and allocation-failure injection, loopbacks, snapshots |

- **EN-MEM-420** [MUST] PLT MUST derive `test_mode_en`, `DBG_EN` and `scan_allowed` exactly as in the table above, in
  hardware; firmware MUST NOT be able to set any of them, and `test_mode_en` MUST fall within 1 µs of the lifecycle
  leaving `TEST` or of `test_mode_active` falling. *Ref:* ARCH EN-ARCH-014, EN-ARCH-020; SEC EN-SEC-090, EN-SEC-091.
  *Verify:* SV-23; EN-VER-040 tests on SECURED parts.
- **EN-MEM-421** [MUST] `test_mode_en`, `DBG_EN`, taint and the effective lifecycle MUST be readable in
  `PLT_LC_STATUS` and forwarded to REG for its host-visible status. *Ref:* ARCH EN-ARCH-014. *Verify:* DEV test.
- **EN-MEM-422** [MUST] When `test_mode_en` falls (lifecycle exit, SEC exit procedure or POR), every block MUST return all `TM` fields to
  their reset values within 1 µs and abandon pending injections. *Ref:* VER EN-VER-040. *Verify:* BLK test per block.
- **EN-MEM-423** [MUST] Entering scan mode MUST assert the KEY/CRY zeroize request and reset key-holding flops before
  the first shift, and scan MUST be impossible unless `scan_allowed` = 1. *Ref:* SEC EN-SEC-090, EN-SEC-093.
  *Verify:* SV test; DFT review.

### 15.2 DFT item map (per-block hooks)

| DFT | Item | Hook and requirement IDs | Gate |
|---|---|---|---|
| DFT-01 | Loopbacks | PHY EN-PHY-220..222; MAC internal loopback EN-MAC-220, EN-MAC-221; HIF DMA loopback EN-HIF-260, EN-HIF-261; boot self-test sequencing EN-MEM-427 | non-security diagnostic, every lifecycle (EN-ARCH-021) |
| DFT-02 | Counters | PHY §13; MAC EN-MAC-180..183; HIF EN-HIF-245; PBM EN-MEM-077, §13.3; PLT EN-MEM-028 | production |
| DFT-03 | Error injection | DFT-03n (`MG`): PHY EN-PHY-182; MAC EN-MAC-222; HIF DMA error EN-HIF-262, SPI CRC EN-HIF-263; PBM packet-buffer ECC and allocation failure EN-MEM-424, EN-MEM-425. DFT-03s (`TM`): CPU memory and timer-RAM ECC EN-MEM-435 | `MG` / `TM` |
| DFT-04 | Trace | on-chip trace buffer and X-07 pins EN-MEM-426 (MGT owns IF-20 semantics) | trace without keys or plaintext: every lifecycle (EN-ARCH-021, EN-IFC-026); lossless: `TM` |
| DFT-05 | Deterministic RNG / key injection | none in MEM (CRY/KEY, SEC); PLT supplies `test_mode_en` | `TM` |
| DFT-06 | Time acceleration | EN-MEM-135, EN-MEM-136, EN-MEM-134 | `TM` |
| DFT-07 | Buffer accounting snapshot | EN-MEM-077, EN-MEM-078, EN-MEM-028; MAC EN-MAC-184; HIF EN-HIF-246 | production |
| DFT-08 | Drop reasons | §16.1 enumeration EN-MEM-380, EN-MEM-381; MAC EN-MAC-200..202; HIF EN-HIF-240..242 | production |
| DFT-09 | Crash record | EN-MEM-257, EN-MEM-194 | production |
| DFT-10 | BIST | EN-MEM-427, EN-MEM-428 | production (KATs: SEC) |
| DFT-11 | JTAG, boundary scan, scan, clock observation, test points | EN-MEM-429..432 | RAW/TEST (`scan_allowed`, `DBG_EN`) |
| DFT-12 | Capability register | `PLT_BUILD_CFG`, `PLT_BUILD_SIZES`, `PLT_BUILD_MEM` (§13.2), EN-MEM-433 | production |

### 15.3 Error injection (DFT-03)

| Hook | Register | Behavior |
|---|---|---|
| PBM packet SRAM ECC | `PBM_ERR_INJ` (MG): [1:0] 1 single-bit, 2 double-bit; [2] target CMR; [3] one-shot / sticky; [23:8] word index | flips bit(s) in the stored ECC word of the next write to the target address (or the next write at all) |
| CPU memories ECC (DFT-03s) | `PLT_DFT_ECC_INJ` (TM): memory select (ITCM, DTCM, IPC, timer RAM), single/double | same mechanism; Class-TM because DTCM holds handshake secrets and faults during signing could leak keys |
| PBM allocation failure | `PBM_ALLOC_FAIL_INJ` (MG): [2:0] pool, [3] any pool, [15:8] port mask, [31:16] count N | the next N matching `alloc` (and prefetch refills) return `ST_NO_BUF` |
| Other blocks | MAC, HIF, PHY registers | per their files |

- **EN-MEM-424** [MUST] PBM MUST implement `PBM_ALLOC_FAIL_INJ` as above with access type `MG`; injected failures MUST
  be indistinguishable from real exhaustion to the consumer and counted separately in `PBM_POOL_NOBUF_CNT` and
  `PBM_INJ_CNT`. *Ref:* VER DFT-03n, OI-VER-06; ARCH EN-ARCH-021. *Verify:* FI campaign on a SECURED part.
- **EN-MEM-425** [MUST] The packet SRAM and the CMR MUST support single- and double-bit error injection through
  `PBM_ERR_INJ` with access type `MG`. *Ref:* VER DFT-03n, OI-VER-06. *Verify:* FI campaign on a SECURED part.
- **EN-MEM-435** [MUST] ITCM, DTCM, IPC SRAM and the timer RAM MUST support single- and double-bit error injection
  through `PLT_DFT_ECC_INJ` with access type `TM`. *Ref:* VER DFT-03s; ARCH EN-ARCH-020. *Verify:* FI in lifecycle
  `TEST`; EN-VER-040 refusal test on SECURED.

### 15.4 Trace buffer (DFT-04)

- **EN-MEM-426** [MUST] PLT MUST provide a 16 KiB on-chip trace buffer for IF-20 records with the IF-19 timestamp base
  (`time_ns`), per-block source masks, a host-readable ring and an optional 4-bit X-07 trace port at `clk_core` / 4;
  trace that carries no key material or TLS plaintext MUST be available in every lifecycle through MGT, and the lossless
  (backpressure) mode MUST be a `TM` field. *Ref:* VER DFT-04; IFC EN-IFC-026. *Verify:* DEV trace test.

### 15.5 Built-in self-test (DFT-10)

- **EN-MEM-427** [MUST] At every POR and warm reset, before `fw_release`, PLT MUST run MBIST (March C-, plus
  retention test in production test) on every SRAM it owns and report pass/fail per instance in `PLT_DFT_MBIST`; a
  failure in packet SRAM, CMR, ITCM or DTCM MUST hold the device in FAULT with the result readable through REG.
  Firmware MUST offer a loopback self-test (HIF DMA -> MAC internal -> PHY PCS near-end) through MGT. *Ref:* VER
  DFT-10, DFT-01. *Verify:* PSI-03, PSI-07.
- **EN-MEM-428** [MUST] Boot MBIST MUST complete within 20 ms (all instances in parallel per bank group). *Ref:*
  EN-MEM-193. *Verify:* PSI timing.

### 15.6 OTP emulation (OI-VER-21)

Pre-silicon (P-SIM, P-EMU, FPGA): the OTP macro is replaced by a model with a backdoor image file; every OTP field SEC
defines is emulated. On silicon, a Class-TM OTP emulation shadow exists only for non-secret OTP fields (lifecycle progression
fields, strap override, feature disables, anti-rollback counters).

- **EN-MEM-434** [MUST] On silicon the OTP emulation shadow MUST be usable only while the fused lifecycle is `TEST` and
  `test_mode_en` = 1; while active it MUST set the SEC taint, MUST NOT emulate secret fields, and MUST NOT
  change which keys are derivable (keys keep the fused-lifecycle KDF context, SEC EN-SEC-034). *Ref:* VER OI-VER-21;
  SEC EN-SEC-034. *Verify:* SV test; Security Engineer review (OI-MEM-13).

### 15.7 Scan, JTAG, boundary scan, clock observation (DFT-11) and production test

| Item | Specification |
|---|---|
| TAP | IEEE 1149.1 TAP (TCK, TMS, TDI, TDO, TRST_N), IDCODE always readable; instructions BYPASS, IDCODE, SAMPLE/PRELOAD, EXTEST, HIGHZ, CLAMP, plus private DBG (RISC-V DTM), SCAN_CFG, MBIST_CFG, OTP_PROG (SEC procedure) |
| Boundary scan | all digital I/O; IEEE 1149.6 AC-EXTEST on PCIe and SerDes differential pairs; BSDL delivered with the datasheet |
| Scan | full scan, compressed (>= 50x), ATPG targets: stuck-at >= 98 %, transition >= 90 %; key-holding flops excluded or reset (EN-MEM-423) |
| Clock observation | `CLK_OBS` pin, mux of `clk_core`/8, `clk_cpu`/8, `clk_rx`/8, `clk_tx`/8, `clk_pcie`/8, `clk_ao`; output only with `scan_allowed` (EN-MEM-431) |
| Test points | eval board: PCIe TX/RX coupling caps, SPI signals, each supply rail sense, `CLK_OBS`, X-07 trace header |
| Production test | ATE flow: continuity/boundary scan -> scan ATPG -> MBIST (with repair if the memory compiler offers it) -> PHY/SerDes analog (PRBS31 loopback, eye margin) -> PCIe PHY loopback -> OTP programming hardware path (procedure owned by SEC) -> functional loopback self-test |

- **EN-MEM-429** [MUST] The device MUST implement the TAP and boundary scan of the table above; TAP debug, scan,
  MBIST-manual and OTP programming instructions MUST be refused unless `scan_allowed` or `DBG_EN` permit them (IDCODE
  and BYPASS always work). *Ref:* SEC EN-SEC-090; VER DFT-11. *Verify:* PSI-02; SV test.
- **EN-MEM-430** [MUST] Scan insertion MUST meet the stated ATPG coverage targets. *Ref:* VER OI-VER-25 (closed:
  Hardware Engineer owns production test). *Verify:* DFT sign-off report.
- **EN-MEM-431** [MUST] `CLK_OBS` MUST output only while `scan_allowed` = 1 and `PLT_CLK_CFG.CLK_OBS_EN` = 1, and MUST
  drive low otherwise. *Ref:* SEC S5.
  *Verify:* SV test.
- **EN-MEM-432** [MUST] The production test flow of the table above MUST be supported by on-die hooks without
  firmware, except the final functional self-test. *Ref:* VER §14.4. *Verify:* ATE program review.
- **EN-MEM-433** [MUST] `PLT_BUILD_CFG`, `PLT_BUILD_SIZES`, `PLT_BUILD_SIZES2` and `PLT_BUILD_MEM` MUST reflect the
  build configuration exactly and be readable in every lifecycle state; REG maps them into its capability registers.
  *Ref:* VER DFT-12, OI-VER-23. *Verify:* EN-VER-060 test selection on every build.

## 16. Error handling and drop accounting

### 16.1 Uniform drop-reason code (EN-ARCH-018, DFT-08)

A drop-reason code is 16 bits: `[15:8]` block code, `[7:0]` reason within the block. Every drop point keeps a 32-bit
saturating RC counter per reason and reports a rate-limited IF-19 record {code, port/queue, count since last record}
at most once per 100 ms per code. MEM proposes this format device-wide (OI-MEM-04).

| Block code | Block | Block code | Block |
|---|---|---|---|
| 0x01 | PHY | 0x10 | NET |
| 0x02 | MAC (11 §14) | 0x11 | XPT |
| 0x03 | HIF (12 §12) | 0x12 | TLS |
| 0x04 | PBM | 0x13 | SCE |
| 0x05 | PLT | 0x14 | REG / MGT |

PBM / PLT reasons (PBM does not drop frames itself; it refuses allocations, which the caller counts as its own drop):

| Code | Name | Counted where |
|---|---|---|
| 0x0401 | `PBM_NO_BUF` | `PBM_POOL_NOBUF_CNT[p]` (refusal, attributed by the caller to its own drop reason) |
| 0x0402 | `PBM_POISON` | data returned poisoned; consumer drops |
| 0x0403 | `PBM_STALE_HANDLE` | `PBM_PORT_ERR[port]` |
| 0x0404 | `PBM_RECLAIM` | cells reclaimed by census after a forced reset |
| 0x0501 | `PLT_IPC_FULL` | FW_MSG / ring post refused (`ST_AGAIN`) |

- **EN-MEM-380** [MUST] Every drop point in PBM, PLT, PHY, MAC and HIF MUST count drops per reason with the 16-bit code
  format above, readable via IF-18, and report rate-limited records on IF-19. *Ref:* ARCH EN-ARCH-018; VER DFT-08,
  OI-VER-05. *Verify:* CONF/FI oracle O4.
- **EN-MEM-381** [MUST] Drop counters MUST be 32-bit, saturating, read-clear, and never reset by link reset; they reset
  on POR, warm reset and explicit MGT clear. *Ref:* VER DFT-02. *Verify:* BLK test.

### 16.2 Error table

| Error | Detection | Action | Report |
|---|---|---|---|
| PBM SRAM single-bit | ECC | correct, write back | `PBM_ECC_CE_CNT` |
| PBM SRAM double-bit | ECC | poison cell, `ST_POISON` | IF-19 ERROR, IRQ_PBM |
| CMR double-bit | ECC | P_FAULT | IF-19 FATAL, crash record, warm reset by MGT |
| Stale handle / quota | generation check | `ST_NOT_FOUND`, no side effect | IF-19 protocol violation (EN-IFC-014) |
| Chain short | traversal | `ST_INVAL` | IF-19 |
| CSR slave timeout | IF-18 timer | TIMEOUT -> `ST_HW_ERR` | IF-19 |
| Quiesce timeout | PLT timer | forced reset + census reclaim | IF-19, `PLT_INT_STATUS` |
| PLL unlock | lock detector | gate clocks, warm reset after 1 ms | `PLT_RST_CAUSE` |
| Watchdog | WDT | crash record, warm reset | `PLT_RST_CAUSE` |
| CPU memory UE | ECC | precise bus error, FATAL | crash record |
| `TM` write outside test mode | access check | ignore | `PLT_TM_VIOL_CNT` |
| Flash error | NVM controller | status to caller | IF-19 |

- **EN-MEM-382** [MUST] Each error in the table MUST produce the stated action and report, and every report MUST name
  the block and, where applicable, the port, pool or address. *Ref:* ARCH EN-ARCH-008. *Verify:* FI campaign.

## 17. Datasheet inputs (for DS 60, owned by the Systems Architect)

> **DATASHEET INPUTS.** This section is input for spec/60-datasheet.md. MEM does not edit DS. Values marked "est."
> are engineering estimates to be replaced after synthesis and process selection (OI-MEM-15). PHY (10 §15) and HIF
> (12 §16) give the detailed pin and timing tables of their interfaces.

### 17.1 Pinout (signal groups)

| Group | Pins | Count | Direction / type | Detail in |
|---|---|---|---|---|
| Reference clocks | XTAL_IN, XTAL_OUT (25 MHz); XTAL32_IN, XTAL32_OUT (32.768 kHz, optional) | 4 | analog | §6.1 |
| Reset, power | POR_N (input, Schmitt), WAKE_IN | 2 | in | §7, §8 |
| Straps | HOST_SEL[1:0], IF_MODE[2:0], BOOT_SRC | 6 | in, weak pull-down, sampled at POR | §10.1 |
| Host: PCIe | PCIE_REFCLK_P/N, PCIE_TX_P/N, PCIE_RX_P/N, PERST_N, CLKREQ_N, WAKE_N; plus PCIE_TX1_P/N, PCIE_RX1_P/N when `PCIE_LANES` = 2 (`FEAT_10G` Gen3 x2) | 9 (x1) / 13 (x2) | diff / OD | HIF 12 §16.1 |
| Host: SPI/QSPI | SPI_SCLK, SPI_CS_N, SPI_IO[3:0], SPI_IRQ_N, SPI_RST_N | 8 | in / bidir / OD | HIF 12 |
| Ethernet RGMII | TXC, TX_CTL, TXD[3:0], RXC, RX_CTL, RXD[3:0] | 12 | out / in | PHY 10 |
| Ethernet SerDes | SD_TX_P/N, SD_RX_P/N, SD_REFCLK_P/N | 6 | diff | PHY 10 |
| PHY management | MDC, MDIO, PHY_RST_N, PHY_INT_N | 4 | out / bidir / out / in | PHY 10 |
| SFP sideband | SFP_TX_DISABLE, SFP_TX_FAULT, SFP_LOS, SFP_MOD_ABS, SFP_RS0, SFP_RS1 | 6 | out / in | PHY 10 |
| I2C | I2C0_SCL/SDA (SFP), I2C1_SCL/SDA (board) | 4 | OD | §12.2 |
| Flash | FL_SCK, FL_CS_N, FL_IO[3:0] (IO2 = WP_N in 1-1-1 mode) | 6 | out / bidir | §12.1 |
| JTAG | TCK, TMS, TDI, TDO, TRST_N | 5 | in / out | §15.7 |
| Debug | UART_TX, UART_RX, TRACE_CLK, TRACE_D[3:0], CLK_OBS | 8 | out / in | §15.4, §15.7 |
| GPIO | GPIO[3:0] (LEDs: link, activity default) | 4 | bidir | §13.2 |
| **Total signals** | | **84** (Gen3 x1 / Gen4 x1); **88** with `PCIE_LANES` = 2 | | |

### 17.2 Package (proposal)

196-ball FCBGA, 0.8 mm pitch, 12 x 12 mm. The Gen3 x1 / Gen4 x1 baseline uses 84 signals + 112 power/ground/analog
supply balls; a `PCIE_LANES` = 2 (`FEAT_10G` Gen3 x2) build uses 88 signals + 108 of those power/ground balls in the
same outline. Differential pairs (PCIe, SerDes) on the outer two rows. Alternative for SPI-only products: same die
in a 144-ball 0.65 mm 9 x 9 mm package bonding out SPI/QSPI only (PCIe and SerDes balls absent; strap fallback
EN-MEM-300 handles HOST_SEL).

### 17.3 Supplies and electrical

| Rail | Nominal | Tolerance | Feeds |
|---|---|---|---|
| VDD_CORE | 0.80 V | +/- 5 % | PD_CORE, PD_PHY digital |
| VDD_AO | 0.80 V | +/- 5 % | PD_AO (may tie to VDD_CORE if SLEEP is not used) |
| VDDA_SD_L / VDDA_SD_H | 0.90 V / 1.80 V | +/- 3 % | SerDes (PHY) |
| VDDA_PCIE_L / VDDA_PCIE_H | 0.90 V / 1.80 V | +/- 3 % | PCIe PHY |
| VDDIO_HOST | 1.8 V or 3.3 V | +/- 10 % | SPI/QSPI, PERST_N, CLKREQ_N, WAKE_N |
| VDDIO_ETH | 1.8 V, 2.5 V or 3.3 V | +/- 5 % | RGMII (2.5 V typical), MDIO, PHY_RST_N, PHY_INT_N, SFP sideband |
| VDDIO_FLASH | 1.8 V or 3.3 V | +/- 10 % | flash |
| VDDIO_MISC | 1.8 V or 3.3 V | +/- 10 % | JTAG, UART, I2C, GPIO, straps, trace, POR_N |
| VDD_OTP | 1.80 V | +/- 5 % | OTP program supply (SEC) |

Power sequencing: any order permitted; POR_N must stay low until all rails are within tolerance plus 1 ms. I/O are
fail-safe (no back-powering) when their VDDIO is off.

### 17.4 Timing (device level)

| Parameter | Min | Typ | Max | Unit |
|---|---|---|---|---|
| POR_N low pulse width | 10 | | | µs |
| Strap setup before POR_N rising | 1 | | | µs |
| Strap hold after POR_N rising | 100 | | | µs |
| XTAL frequency / accuracy | | 25.000 | +/- 50 ppm | MHz |
| POR_N rising to READY (EN-MEM-193) | | 200 | 350 | ms |
| Warm reset to READY | | 250 | 400 | ms |
| Wake from IDLE / SLEEP (§8.2) | | | 0.01 / 2 | ms |
| TCK frequency | | | 25 | MHz |
| Flash SCK | | | 50 | MHz |
| I2C SCL | | 100 / 400 | 400 | kHz |

### 17.5 Power (est., 22 nm-class LP process, 25 °C, typical silicon)

| State / build | 8 / 4 default, 1G RGMII, QSPI host | 1G SGMII, PCIe Gen3 x1 | `FEAT_10G`, PCIe Gen3 x2 (or Gen4 x1) |
|---|---|---|---|
| RUN, line rate, TLS on all traffic | 0.55 W | 0.85 W | 2.4 W |
| READY, link up, idle traffic | 0.30 W | 0.55 W | 1.4 W |
| IDLE | 0.12 W | 0.30 W | 0.9 W |
| SLEEP (retention, PHY off) | 4 mW + 1.5 mW per MiB retained SRAM | same + PCIe L1.2 | same |
| Thermal | Tj -40 to +105 °C (industrial); theta-JA est. 25 °C/W on JEDEC 2s2p | | |

### 17.6 On-chip memories (default build: 1 GbE, 8 / 4, 2 MiB)

| Memory | Size | Rule | Owner |
|---|---|---|---|
| Packet SRAM | 2 MiB (+ ECC) | `PKT_MEM_SIZE`, ARCH §7.6 | PBM |
| Cell metadata RAM | 56 KiB | §5.1 | PBM |
| ITCM | 512 KiB | §9.3 | PLT |
| DTCM | 384 KiB | §9.3 (includes 96 KiB TLS handshake scratch) | PLT |
| IPC SRAM | 64 KiB | §9.2 | PLT |
| Timer RAM | 112 entries x 12 B = 1.3 KiB | `TMR_CAP` rounded to 16 | PLT |
| Trace buffer | 16 KiB | §15.4 | PLT |
| HIF DMEM (queue, packet-ring and staging regions) | 80 KiB | HIF 12 §8 | HIF |
| MAC FIFOs | 4 + 4 + 1 KiB (1G) | MAC 11 §9 | MAC |
| **Total CPU SRAM (ITCM + DTCM + IPC)** | **960 KiB** | | |

## 18. Verification hooks

| Hook | Requirements | VER level / item |
|---|---|---|
| IF-16 reference model, ownership scoreboard, randomized backpressure | EN-MEM-060..064, EN-MEM-070, EN-MEM-071 | BLK (TB-MEM), EN-VER-014 |
| Pool exhaustion and reservation tests | EN-MEM-064, EN-MEM-068, EN-MEM-069 | BLK, FI |
| ECC and alloc-failure injection | EN-MEM-073, EN-MEM-075, EN-MEM-079, EN-MEM-253, EN-MEM-424, EN-MEM-425, EN-MEM-435 | FI, DFT-03 |
| Accounting snapshot and census | EN-MEM-077, EN-MEM-078, EN-MEM-028 | DEV leak check EN-VER-007, DFT-07 |
| Timer accuracy, capacity, time scaling | EN-MEM-130..136 | BLK, DFT-06, SV-23 |
| CSR fabric | EN-MEM-027, EN-MEM-360..362 | BLK, SV |
| Reset, quiesce and recovery bounds | EN-MEM-190..194 | FI oracle O5 (OI-VER-14) |
| Power states and wake | EN-MEM-220, EN-MEM-221 | PSI, DEV |
| Boot hand-off | EN-MEM-192, EN-MEM-300..303 | DEV, SV |
| CPU subsystem, IPC, runtime | EN-MEM-250..258 | BLK, firmware static analysis, FI |
| Test-mode gating | EN-MEM-030, EN-MEM-135, EN-MEM-420..423, EN-MEM-429, EN-MEM-431, EN-MEM-434, EN-MEM-435 | EN-VER-040, EN-VER-041, SV-23 |
| BIST, scan, JTAG, production test | EN-MEM-427..433 | PSI-02, PSI-03, PSI-07, ATE |
| Drop accounting | EN-MEM-380..382 | oracle O4, DFT-08 |
| Performance | EN-MEM-076, EN-MEM-400, EN-MEM-401 | PERF |

## 19. Open issues

| ID | Issue | Proposed default (used in this file) | Needs |
|---|---|---|---|
| OI-MEM-01 | HW-CONV (§3) restates IFC §3.3 RTL bindings in more detail. | IFC governs on conflict; Architect to confirm no conflict. | Systems Architect |
| OI-MEM-02 | Control CPU ISA and core. | RV32IMAC, M/U, PMP 16, 400 MHz. | Project Lead, Scott |
| OI-MEM-03 | Feature tag not in ARCH §2: `FEAT_EXTMEM` (external DRAM for SOCK/TLS_REC, §5.11; needed for 16 / 32 MiB builds that do not fit on-chip, including `FEAT_10G`). `FEAT_PFC`, `FEAT_FEC` and `FEAT_EEE` are canonical in ARCH v0.9. | Use `FEAT_EXTMEM`, marked "requested". | Systems Architect |
| OI-MEM-04 | Device-wide uniform drop-reason code format (VER OI-VER-05). | 16-bit {block code, reason}, block codes in §16.1; each owner fills its reason list. | Systems Architect, Protocol Stack Engineer, Security Engineer, Host Software Interface Engineer, Verification Engineer |
| OI-MEM-05 | CMR is (`CIW` + 43) bits per cell: 56 KiB at the 2 MiB default (ARCH §7.6 estimates 40 KiB) up to 960 KiB at 32 MiB (§5.1). Outside `PKT_MEM_SIZE`; no change to the §7.6 result. | As §5.1-§5.2. | Systems Architect (note in ARCH §7.6) |
| OI-MEM-06 | IF-16 v0.2 adds `reserve`, `unreserve`, `quota_info`, `ref_chain` and the link-offset semantics of `chain_append`. | As §4.1; XPT uses one quota per socket, TLS one per session, NET for REASM and `N_INT_CONN`. | Systems Architect (IFC), Protocol Stack Engineer, Security Engineer |
| OI-MEM-07 | IF-17 adds the unscaled `time_ns` signal for MAC timestamps and trace. | As §4.2. | Systems Architect |
| OI-MEM-08 | IF-22 needs WIRE status `lc_state`, `test_mode_active`, `dbg_unlock`; IF-22 `lifecycle()` enum (dev, test, production, rma) differs from SEC 31 states (RAW, TEST, PROVISIONING, SECURED, RMA, DECOMMISSIONED). | MEM uses SEC names. | Systems Architect, Security Engineer |
| OI-MEM-09 | Boot hand-off details: SROM loads BL2 into IPC SRAM; BL2 programs CSR/NVM ACLs and locks; on `fw_release` PLT locks ITCM, unmaps SROM/XIP, zeroizes IPC SRAM (§10.2). | As §10.2. | Security Engineer |
| OI-MEM-10 | RTOS product, firmware language and coding standard. | Preemptive static RTOS; selection open. | Project Lead, Scott |
| OI-MEM-11 | CLOSED: ARCH v0.9 §7.6 sets the default `PKT_MEM_SIZE` = 2 MiB (1.32 MiB required) and the pool rules; adopted in §5.1 and §5.3. Open sub-item: confirm the 1.5 MiB cost-down option (OI-ARCH-28). | 2 MiB. | Systems Architect, Scott |
| OI-MEM-12 | CLOSED by ARCH v0.8 §9 (OI-ARCH-21): test mode only inside lifecycle `TEST`; non-security diagnostics in every lifecycle. MEM conforms: `test_mode_en` = `test_mode_active` AND lifecycle `TEST`; `TM` / `MG` access classes (§3.5, §15.1). Remaining: SEC to define `test_mode_active` entry/exit (VER TF-SEC-07) and confirm the `MG` set cannot disclose secrets. | As §15.1. | Security Engineer |
| OI-MEM-13 | OTP emulation on silicon (VER OI-VER-21). | Non-secret fields only, RAW/TEST only, sets taint, keys keep fused-lifecycle KDF context (EN-MEM-434). | Security Engineer, Verification Engineer; Scott for lab parts |
| OI-MEM-14 | `*_BUF_HELD` counters and `acct_snap` latching are needed in NET, XPT, TLS, CRY and SCE for the accounting invariant (§5.10). | Requested of each owner. | Protocol Stack Engineer, Security Engineer, Host Software Interface Engineer |
| OI-MEM-15 | Power, package and electrical values are estimates pending process node and package selection. | 22 nm-class LP, 196-ball FCBGA. | Project Lead, Scott |
| OI-MEM-16 | Sockets survive SLEEP but peers may time out; policy for entering SLEEP with open TCP connections. | MGT policy; answers REG OI-REG-05 for hardware retention and wake latency. | Host Software Interface Engineer |
| OI-MEM-17 | MBIST failure policy: FAULT (default) vs degraded operation with repair. | FAULT unless the memory compiler provides repair. | Project Lead |
| OI-MEM-18 | Packet-path pools PKT_RX (6) and PKT_TX (7) for `FEAT_L2PT` (rules and default 96 + 96 KiB in §5.3) are not in ARCH §7.2 / §7.6 or the IFC `Pool` enum; SOCK shrinks by 192 KiB in the default build. | Adopt §5.3 rules; 2 MiB stays the default. | Systems Architect |
