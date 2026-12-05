# 12 - Host Interface: PCIe and SPI/QSPI Transports, Queues, DMA, Interrupts (HIF)

| Module | HIF | Version | 0.4 | Status | Draft | Owner | Hardware Engineer | Depends on | ARCH, IFC, REG, SCE, MEM, MAC, SEC, VER |
|---|---|---|---|---|---|---|---|---|---|

| Field | Value |
|---|---|
| File | spec/12-host-interface.md |
| Requirement / OI IDs | `EN-HIF-NNN` / `OI-HIF-NN` |
| Block | HIF (ARCH 00 §3.2) |
| Interfaces owned | IF-13 `hif_sce`, IF-23 `hif_irq` |
| Interfaces consumed | IF-14 `hif_reg` (REG), IF-16 `buf` (PBM), IF-25 `l2pt` (MAC, packet path; activation pending in IFC, OI-HIF-01), IF-17, IF-18, IF-19, IF-20, IF-21, IF-26 |
| Aligned with | ARCH v0.9, IFC v0.9, REG (40) v0.2, SCE (43) v0.2, MEM (13) v0.4, MAC (11) v0.5, VER (50) v0.5 |
| Last updated | 2026-12-04 |

## 0. Conventions

RFC 2119 / RFC 8174 keywords; requirement markup per PROJECT.md. ID blocks: 001-019 general; 020-059 IF-13 and
IF-23; 060-099 transport-independent queue model; 100-139 SPI/QSPI; 140-179 PCIe; 180-199 DMA engine and DMEM;
200-219 interrupts; 220-239 reset and recovery; 240-259 errors, counters, accounting; 260-279 DFT; 280-299
performance; 300-339 L2 packet path. Host-visible layouts, register offsets and opcodes are REG (40)'s; HIF adopts
REG's names (SQ, CQ, SQE, CQE, doorbell, phase; OI-REG-01) and transports SQEs and CQEs opaquely except for the generic
fields named in §5.3. Registers little-endian, network fields big-endian, sizes in bytes, LSB = bit 0. Capacities
are expressed in `N_SOCKETS` (default 8), `N_TLS_SESSIONS` (default 4), `N_HQ` (I/O queue pairs, default 4; PCIe
1-64, SPI/QSPI 1-2) and the packet-path parameters `N_PKT_TXQ` / `N_PKT_RXQ` (§11). Feature tags: `FEAT_PCIE`,
`FEAT_QSPI`, `FEAT_10G`, `FEAT_JUMBO`, `FEAT_ZCOPY` (reserved) from ARCH §2; `FEAT_L2PT` (ARCH: reserved; to be
activated), `FEAT_PKT_SPI`, `FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO` requested (OI-HIF-02). No code.

## 1. Overview and scope

HIF attaches the device to one embedded or PC host through exactly one active transport, selected by the `HOST_SEL`
strap at POR (MEM 13 §10.1): a PCIe endpoint (`FEAT_PCIE`) whose generation and width are the build parameters
`PCIE_GEN` / `PCIE_LANES` (EN-HIF-146; v1 baseline Gen3 x1 at 1G), or an SPI (1-bit) / QSPI (4-bit) target
(`FEAT_QSPI`). Both transports are on the one die (ARCH EN-ARCH-015). Above the transport, HIF implements one queue
engine (REG 40 §7) with identical behaviour for both (EN-IFC-028):

- host register access forwarded to REG over IF-14, with HIF serving doorbells, the MSI-X table/PBA and the
  device-memory window itself (§4);
- SQ fetch, opcode routing to SCE (and to REG for management opcodes), command contexts, host data movement into and
  out of PBM cell chains, CQ writes with phase tags, ordering rules, interrupt moderation;
- an L2 packet path (raw frames for a Linux-style netdev driver) with its own TX/RX descriptor rings, running
  concurrently with the socket queues and sharing the DMA engine (§11);
- reset, recovery and error handling for both transports; DFT hooks (DMA loopback, DMA and SPI-CRC error injection).

Out of scope: register layouts and command semantics (REG 40), socket semantics (SCE 43), host driver (API 41).

- **EN-HIF-001** [MUST] HIF MUST activate exactly one host transport per POR, the one selected by the effective
  `HOST_SEL` (MEM EN-MEM-300), and keep the other transport's pins inactive (inputs ignored, outputs high-impedance).
  *Ref:* ARCH EN-ARCH-015. *Verify:* DEV test for each strap value and build.
- **EN-HIF-002** [MUST] Every behaviour visible to SCE, REG, MAC or the host queue protocol MUST be identical on PCIe
  and SPI/QSPI except the transport parameters listed in §5.1 (queue count, ring location, data mover, interrupt
  signalling). *Ref:* ARCH EN-ARCH-015; IFC EN-IFC-028. *Verify:* VER runs the HDRV suite on both transports.

## 2. Block diagram

```mermaid
flowchart LR
  subgraph TRANS["Transport front ends"]
    PCIE["PCIe endpoint<br/>PCIE_GEN / PCIE_LANES<br/>PHY, DL, TL, config space<br/>(rst_hif_n domain)"]
    SPI["SPI / QSPI target<br/>framing, CRC, wait tokens"]
  end
  DEC["Host access decoder<br/>regs -> IF-14, doorbells,<br/>MSI-X/PBA, WIN"]
  DMEM[("DMEM SRAM<br/>queue + staging regions")]
  subgraph QE["Queue engine (transport independent)"]
    QCTX["Queue contexts<br/>SQ / CQ, packet rings"]
    FETCH["SQ fetch and WRR arbiter"]
    ROUTE["Opcode router<br/>SCE / REG"]
    CCTX["Command contexts<br/>N_CMD_CTX"]
    CQW["CQ writer, phase,<br/>coalescing"]
    PKT["Packet path engine<br/>TX / RX rings"]
  end
  DMA["DMA engine<br/>host side: PCIe TLPs or DMEM<br/>device side: PBM chains"]
  IRQ["Interrupt engine<br/>MSI-X / MSI / INTx / IRQ pin"]
  HOST["Host"] <--> PCIE
  HOST <--> SPI
  PCIE --> DEC
  SPI --> DEC
  DEC -->|IF-14| REG["REG (40)"]
  DEC --> QCTX
  DEC <--> DMEM
  FETCH --> ROUTE
  ROUTE -->|"IF-13 inst 0"| SCE["SCE (43)"]
  ROUTE -->|"IF-13 inst 1 (mgmt)"| REG
  SCE -->|"IF-13 cpl, rx_data"| CQW
  CQW --> DMA
  FETCH --> DMA
  CCTX --> DMA
  PKT <-->|IF-25| MAC["MAC (11)"]
  PKT --> DMA
  DMA <-->|"IF-16 hif_w / hif_r"| PBM["PBM (13)"]
  DMA <--> PCIE
  DMA <--> DMEM
  CQW --> IRQ
  PKT --> IRQ
  IRQ --> PCIE
  IRQ --> SPI
```

## 3. Interfaces

### 3.1 IF-13 `hif_sce` (owner: HIF)

HIF adopts the transaction content SCE assumed (SCE 43 §2.3, OI-SCE-01) as IF-13 v0.2, a minor additive version:

```
interface hif_sce version 0.2 {
  id IF-13; owner HIF; binding HW_STREAM (data steering) + RING (cmd, cpl to SCE firmware); clock clk_core;
  channel cmd    : HIF -> SCE stream HostCmd    { credits per-SQ; }
  channel cpl    : SCE -> HIF post   HostCpl    { credits per-CQ; }
  channel tx_data: HIF -> SCE stream HostTxData { credits per-socket, in bytes, granted by SCE on the credit-return bus; }
  channel rx_data: SCE -> HIF stream HostRxData { credits per-command (output buffer space); }
  channel credit : HIF -> SCE event  HostCredit coalesce;
  event   q_state(u16 qid, QState s);                 // CREATED, DELETED, ERROR, STALLED_CQ_FULL
  type CmdRef     struct { u16 qid; u16 cmd_id; }
  type HostCmd    struct { CmdRef ref; opaque<64> sqe; u16 inline_len; opaque<CAP4.MAX_INLINE> inline_data; }
  type HostCpl    struct { u16 cq_id; CmdRef ref; opaque<32> cqe; }   // HIF fills SQ_HEAD and PHASE
  type HostTxData struct { SockId s; BufChain data; bits<8> flags; Endpoint dst_opt; CmdRef ref; u32 cmd_offset; } // flags bit0 LAST
  type HostRxData struct { SockId s; BufChain data; bits<8> flags; Endpoint src_opt; CmdRef ref; u32 cmd_offset; }
  type HostCredit struct { SockId s; u8 kind; u32 bytes; CmdRef ref; }  // kind 0 TX_GRANT_ACK, 1 RX_WRITTEN, 2 BUF_FREED
}
```

| Rule | Behaviour |
|---|---|
| Instances | Instance 0 connects to SCE (opcodes 0x40-0xBF); instance 1 connects to REG for management, credential, firmware and debug opcodes (0x00-0x3F, 0xC0-0xEF), answering REG OI-REG-08 (OI-HIF-03) |
| Socket TX credit | SCE returns byte credits per socket on `hif_sce_tx_data_cr_valid`, `_cr_sock[15:0]`, `_cr_bytes[23:0]` (MEM HW-CONV §3.1). HIF fetches SEND buffer bytes into PBM only within the credit of that socket; a SEND waiting for credit never blocks the SQ (EN-REG-070) |
| Control input buffers | Input buffers of non-SEND opcodes are fetched at once into CTRL-pool cells and delivered on `tx_data` with `ref`, not counted against socket credit |
| Output data | `rx_data` chunks are written at `cmd_offset` into the command's output buffer (host memory or DMEM); HIF returns `credit(RX_WRITTEN)` when the bytes are visible to the host, then frees the cells |
| Completion | HIF writes a `HostCpl` only after every `rx_data` write for the same `ref` is visible (EN-REG-055), fills `SQ_HEAD` and `PHASE`, and releases the command context |

- **EN-HIF-020** [MUST] HIF MUST implement IF-13 with the types, channels and rules above, identically for both
  transports. *Ref:* IFC IF-13, EN-IFC-028; SCE 43 §2.3. *Verify:* BLK TB-HIF scoreboard with an SCE BFM on both transports.
- **EN-HIF-021** [MUST] HIF MUST NOT deliver more SEND bytes for a socket on `tx_data` than SCE has granted, and a SEND
  blocked for credit MUST NOT delay fetching or delivering later SQEs on the same SQ. *Ref:* ARCH EN-ARCH-010; REG
  EN-REG-070; SCE EN-SCE-023. *Verify:* BLK head-of-line test with one starved socket.
- **EN-HIF-022** [MUST] Each `tx_data` and `rx_data` transfer MUST hand over exactly one reference per cell of its
  chain (IFC EN-IFC-008..011); HIF MUST free `rx_data` cells after the host-side write completes or fails.
  *Verify:* DEV leak check (EN-VER-007), PBM census.
- **EN-HIF-023** [MUST] `q_state` MUST be raised to SCE (and REG) within 1 µs of queue creation, deletion, a queue
  error (EN-REG-047/048) or a CQ-full stall. *Ref:* IFC IF-13. *Verify:* BLK.

### 3.2 IF-23 `hif_irq` (owner: HIF)

```
interface hif_irq version 0.1 {
  id IF-23; owner HIF; binding WIRE + CSR; producers SCE (via cpl), MGT (async events, fatal), REG (mailbox done);
  post notify(u16 vector, u8 cause);       // vector = MSI-X vector or CQ index; cause = REG INT_STATUS bit
}
```

- **EN-HIF-024** [MUST] `notify` MUST be applied to the interrupt engine of §5.8 within 100 ns and MUST NOT be lost;
  an out-of-range vector MUST be reported on IF-19 and mapped to `MISC_VECTOR`. *Ref:* IFC IF-23, EN-IFC-027.
  *Verify:* BLK.

### 3.3 Consumed interfaces

| IF | Use |
|---|---|
| IF-14 `hif_reg` (REG) | Every host register access outside the HIF-served ranges (§4); one outstanding op per host channel; latency 64 `clk_core` cycles (registers) |
| IF-16 `buf` (PBM) | Ports `hif_w` (2) and `hif_r` (3), class 1; prefetch of 8 cells on `hif_w`; pools TX (socket SEND staging, charged to the socket's quota), CTRL (control buffers), PKT_TX / PKT_RX (packet path, requested, OI-HIF-01) |
| IF-25 `l2pt` (MAC) | Packet path frames to and from MAC (§11; MAC 11 §12) |
| IF-17 | `time_ns` for coalescing timers and timestamps |
| IF-18 | CSR window 0x07 (MEM 13 §13.1) |
| IF-19 / IF-20 | Errors, drop records, queue events / transaction trace |
| IF-21 | `clk_pcie`, `clk_spi` (host SCLK), `clk_core`; `rst_hif_n` (transport), `rst_fn_n` (R2), `rst_dev_n`; `quiesce_req/ack` (bound 10 ms); `test_mode_en`; `acct_snap` |
| IF-26 | `IRQ_HIF` (13), `IRQ_HIF_DMA` (14), `IRQ_HIF_RST` (15), `IRQ_HIF_ERR` (16) |

## 4. Host access decoding

| REGWIN range (REG 40 §3.1) | Served by | Notes |
|---|---|---|
| 0x0000-0x0FFF (ID, CTRL, INT, MBOX, AQ, DMEM, HLTH, L2PT, DROP) | REG via IF-14 | INT block state that HIF owns (per-CQ pending, coalescing) is presented to REG on a status bus so REG returns it (OI-HIF-04) |
| 0x1000-0x11FF doorbells (64 qids x 8 B) | HIF queue engine | `SQ_TAIL_DB[q]`, `CQ_HEAD_DB[q]`; reads return device head / tail |
| 0x1200-0x13FF packet-path doorbells (proposed) | HIF packet engine | §11.3; offsets to be allocated by REG (OI-HIF-05) |
| 0x2000-0x3FFF MSI-X table and PBA | HIF interrupt engine | PCIe only; reads 0 on SPI |
| 0x4000-0x7FFF | REG via IF-14 (reserved by REG; packet queue registers proposed at 0x4000-0x4FFF, OI-HIF-05) | |
| 0x8000-0xFFFF WIN | HIF DMEM | `DMW_BASE` latched by HIF from successful IF-14 writes to 0x500 (OI-HIF-04) |

- **EN-HIF-003** [MUST] HIF MUST decode host accesses per the table above, execute each exactly once and in arrival
  order per transport, and keep doorbell, MSI-X and WIN accesses coherent with IF-14 register accesses (a doorbell
  written after a register write is applied after that register write's side effect). *Ref:* REG §3, EN-REG-016.
  *Verify:* BLK ordering test.

## 5. Transport-independent queue and command model

### 5.1 Parameters

| Parameter | Rule | Default (8 / 4) | 64 / 32 point | Transport difference |
|---|---|---|---|---|
| I/O queue pairs `N_HQ` | build parameter (ARCH §7.5) | 4 | 4 | SPI/QSPI reports min(`N_HQ`, 2) in `CAP1` |
| SQs / CQs | `N_HQ` + 1 SQ (admin + I/O); `N_HQ` + 2 CQ (admin, I/O, one dedicated event CQ) | 5 / 6 | 5 / 6 | same |
| Ring depth | 2 .. 2^`CAP1.MAX_QE_LOG2`, `MAX_QE_LOG2` = 12 (PCIe), 6 (SPI/QSPI) | host choice | host choice | ring location: HOST (PCIe) or DEV (both) |
| Command contexts `N_CMD_CTX` | 12 x `N_SOCKETS` + 16 x (`N_HQ` + 1), rounded up to 16 (8 SEND + 4 RECV per socket, plus control) | 176 | 848 | same |
| Socket table in HIF | `N_SOCKETS` entries: TX credit, quota id, pending-SEND list head | 8 | 64 | same |
| Max data per command | 2^`CAP4.MDTS_LOG2`, `MDTS_LOG2` = 16 (64 KiB) | 64 KiB | 64 KiB | same |
| SGL entries | `CAP7.MAX_SGL_ENTRIES` = 16 | 16 | 16 | DEV location only on SPI |
| Inline data | `CAP4.MAX_INLINE` = 448 B (7 slots) | 448 B | 448 B | same |

- **EN-HIF-060** [MUST] HIF MUST implement the queue and context capacities of the table above for the build and report
  them through REG capability fields. *Ref:* REG §7.1, §8.4, §8.5; EN-REG-117. *Verify:* DFT-12 capability check per build.

### 5.2 SQ fetch and arbitration

| Step | Behaviour |
|---|---|
| Doorbell | `SQ_TAIL_DB[q]` write: tail range-checked (EN-REG-047: tail >= size or overflow -> queue error) |
| Arbitration | admin SQ first, then weighted round robin over I/O SQs by priority 0..3 with weights 1:2:4:8 (EN-REG-069) |
| Fetch unit | up to 4 SQEs (256 B) per fetch from one SQ, never beyond the tail (EN-REG-053), in index order |
| Inline | an SQE with INLINE consumes its inline slots in the same fetch unit (EN-REG-074) |
| Stall | an SQ bound to a full CQ, or with no free command context, is skipped (EN-REG-063); other SQs continue |
| Head report | `SQ_HEAD` advanced after the SQE (and inline slots) are copied into a command context (EN-REG-072) |

- **EN-HIF-061** [MUST] SQ fetch MUST follow the table above, including the arbitration bound of EN-REG-069 and the
  CQ-full containment of EN-REG-063. *Ref:* REG §7.3, §7.6, §7.7. *Verify:* BLK arbitration and stall tests.

### 5.3 Command parsing and routing

HIF parses only the generic SQE fields: OPCODE, FLAGS, CMD_ID, HANDLE, BUF_ADDR, BUF_LEN, BUF_AUX (SGL count) and, for
opcodes whose second buffer is in P words, the output-buffer address and length positions given by the route table.
A build-time route table (256 entries, from REG 40 Table 9.3) gives per opcode: destination (SCE, REG, HIF-local
LOOPBACK), input-buffer direction, output-buffer position (none, BUF, P0/P1+P2), credit class (SOCKET for
SEND/SENDTO, CONTROL otherwise) and whether INLINE is permitted.

- **EN-HIF-062** [MUST] HIF MUST validate generic fields before routing: CMD_ID not 0xFFFE/0xFFFF and not a duplicate of
  an outstanding CMD_ID on the SQ (`CMD_ID_CONFLICT`), buffer length <= MDTS, BUF_DEV = 1 on SPI/QSPI, DEV ranges
  inside the staging region, SGL rules (EN-REG-075); a failing SQE MUST complete with the REG status without reaching
  SCE or REG. *Ref:* REG EN-REG-012, EN-REG-066, EN-REG-075, EN-REG-078. *Verify:* BLK negative tests.
- **EN-HIF-063** [MUST] HIF MUST route opcodes 0x40-0xBF to SCE, management/credential/firmware/debug opcodes to REG
  (IF-13 instance 1), LOOPBACK (0xE0) to the HIF-local loopback engine (§10), and reserved opcodes to an immediate
  `INVALID_OPCODE` completion. *Ref:* REG §1.2, OI-REG-08. *Verify:* BLK routing table test.

### 5.4 Command contexts

A context holds: SQ id, CMD_ID, opcode, flags, input and output buffer descriptors (address, length, location, SGL
pointer), bytes moved in each direction, outstanding host writes, and the target CQ. Contexts are released when the
CQE is written.

- **EN-HIF-064** [MUST] When no command context is free, HIF MUST stop fetching (not fail commands) until one is
  released, and MUST count the stall cycles. *Verify:* BLK exhaustion test.

### 5.5 Data movement

| Direction | Flow |
|---|---|
| Host -> device (SEND) | SCE grants socket credit; HIF DMA-reads up to the credit from the host buffer (PCIe) or DMEM (SPI), writes cells allocated in pool TX under the socket's quota (EN-ARCH-017), joins them with `chain_append`, delivers `tx_data` chunks of <= 16 KiB with `ref`, `cmd_offset` and LAST on the final chunk |
| Host -> device (control input) | fetched whole into CTRL cells, delivered on `tx_data` with `ref` |
| Device -> host (`rx_data`) | DMA-writes the chain at `cmd_offset` into the output buffer (SGL-aware), then `credit(RX_WRITTEN)` and `free` |
| Inline | inline bytes are copied from the SQ slots into cells, then treated as input data |

- **EN-HIF-065** [MUST] Data movement MUST follow the table above, MUST accept PBM chains of any length and offset in
  both directions, and MUST NOT write beyond the declared output buffer (excess bytes are discarded and the command
  completes with `BUFFER_TOO_SMALL` unless the opcode permits truncation). *Ref:* ARCH OI-ARCH-19; REG §8.7.
  *Verify:* BLK random chain and SGL tests.

### 5.6 CQ writes and phase

- **EN-HIF-066** [MUST] HIF MUST write each CQE (from `cpl`, or generated locally for HIF-detected errors) to slot `tail`
  of its CQ with `SQ_HEAD` and the current phase filled, only when the slot is free (EN-REG-051), as one 32-byte write
  on PCIe (EN-REG-056) and as one atomic DMEM update on SPI/QSPI (EN-REG-057), with the PHASE byte visible no earlier
  than the other bytes (EN-REG-050), and invert the phase on wrap. *Ref:* REG §7.2, §7.4. *Verify:* BLK; SPI torn-read test.
- **EN-HIF-067** [MUST] Event CQEs from SCE or REG MUST be written only to a CQ created with EVENTS = 1 and MUST respect
  the reservation of REG §12.1; HIF MUST never drop a command completion. *Ref:* REG EN-REG-062, EN-REG-064.
  *Verify:* BLK.

### 5.7 Ordering rules

| Rule | Source |
|---|---|
| SQEs of one SQ are fetched and started in index order | EN-REG-053, EN-REG-065 |
| Data for a command is visible before its CQE | EN-REG-055 |
| CQE phase byte visible last | EN-REG-050 |
| Per socket, per SQ, same-direction data commands execute in SQE order (HIF keeps SEND fetch order per socket) | EN-REG-067 |
| FENCE: start only after all earlier commands of the SQ completed | EN-REG-068 |
| Interrupt message after the CQE it signals | §5.8 |
| No ordering between SQs | REG §7.7 |

- **EN-HIF-068** [MUST] HIF MUST enforce every ordering rule of the table above on both transports. *Verify:* BLK
  ordering checker; HDRV.

### 5.8 Interrupts and moderation

The interrupt engine holds per CQ (and per packet completion ring, §11): pending count, coalescing timer, `COAL_COUNT`,
`COAL_TIME_US`, vector, enable. It signals a CQ when pending >= `COAL_COUNT` or the timer since the first un-signalled
CQE reaches `COAL_TIME_US` (both 0 = every CQE) (EN-REG-058), re-signals on a W1C with CQEs still pending (EN-REG-059).

| Mode | PCIe | SPI/QSPI |
|---|---|---|
| MSI-X | up to 64 vectors (`CAP1.MAX_VECTORS` = `N_HQ` + 2 + `N_PKT_RXQ` + `N_PKT_TXQ`, max 64); CQ vector from creation, other causes on `MISC_VECTOR` (EN-REG-061) | n/a |
| MSI | 1-32 vectors, multi-message; vectors beyond the allocated count fold modulo | n/a |
| INTx / pin | INTA via Assert/Deassert_INTA messages, level per EN-REG-060 | `SPI_IRQ_N` level or pulse per `IRQ_PIN_CTRL` (EN-REG-060) |

- **EN-HIF-200** [MUST] The interrupt engine MUST implement coalescing and re-signalling per EN-REG-058/059, the modes of
  the table above per EN-REG-060/061, and MUST issue an MSI/MSI-X write only after the CQE write it signals (same posted
  stream, no relaxed ordering). *Ref:* REG §7.5. *Verify:* BLK; PCIe exerciser.
- **EN-HIF-201** [MUST] Latency from a CQE becoming visible to the interrupt (with coalescing disabled) MUST be <= 500 ns
  on PCIe and <= 1 µs to the `SPI_IRQ_N` pin edge. *Ref:* REG `IRQ_PIN_CTRL` (1 µs). *Verify:* BLK timing; PSI.

## 6. SPI/QSPI transport (`FEAT_QSPI`)

### 6.1 Modes and signals

| Item | SPI (`HOST_SEL` = 01) | QSPI (`HOST_SEL` = 10) |
|---|---|---|
| Lanes | IO0 = MOSI, IO1 = MISO (full duplex wires, half-duplex protocol) | IO0-IO3 bidirectional, all phases 4-bit (4-4-4) |
| Clock modes | SPI mode 0 and mode 3 (CPOL = CPHA), detected from the SCLK level at CS_N fall | same |
| SCLK | <= 50 MHz | <= 50 MHz |
| Raw bandwidth | 6.25 MB/s | 25 MB/s |
| Bit order | MSB first per byte | high nibble first; IO3 = nibble bit 3 |
| Turnaround (host -> device drive) | none (separate wires) | 2 SCLK cycles with all IOs released |
| Interrupt | `SPI_IRQ_N` (open-drain default; push-pull option), REG `IRQ_PIN_CTRL` | same |
| Transport reset | `SPI_RST_N` pin; RESET command pair | same |

### 6.2 Frame format

A frame is one CS_N-low period. Header fields are MSB first; data words are 32-bit little-endian (byte at the lowest
address first), as REG 40 §3.3 assumes.

| Command | Code | Host sends | Device returns |
|---|---|---|---|
| WRITE | 0x02 | CMD, ADDR[15:0], LEN[15:0] (words - 1, 0..255), HCRC, DATA (4 x (LEN + 1) B), DCRC[15:0] | [TA] STATUS |
| READ | 0x0B | CMD, ADDR, LEN, HCRC | [TA] STATUS, WAIT (0x00) x n, START (0xA5), DATA, DCRC |
| READ_STATUS | 0x05 | CMD, HCRC | [TA] STATUS, SPI_STATUS[31:0] (LE), DCRC |
| READ_ID | 0x9F | CMD, HCRC | [TA] STATUS, ID (8 B: 0x45 0x4E 0x45 0x54, part id u16, revision u8, transport u8), DCRC |
| RESET_ENABLE | 0x66 | CMD, HCRC | [TA] STATUS |
| RESET | 0x99 | CMD, HCRC (only directly after RESET_ENABLE) | [TA] STATUS; then function reset R2 (§9) |

| Field | Definition |
|---|---|
| HCRC | CRC-8, polynomial 0x07, initial 0x00, no reflection, over CMD (and ADDR, LEN when present) |
| DCRC | CRC-16/CCITT-FALSE, polynomial 0x1021, initial 0xFFFF, no reflection, final XOR 0, over ADDR, LEN and DATA (READ_STATUS / READ_ID: over the returned bytes after STATUS) |
| STATUS | bit7 IRQ (an unmasked interrupt cause is pending), bit6 READY (REG out of reset), bit5 HDR_CRC_ERR (this frame), bit4 DATA_CRC_ERR (this write), bit3 ADDR_ERR (burst rule or alignment), bit2 PERM_STICKY (an earlier write was refused by REG with `ST_PERM`/`ST_INVAL`; cleared by READ_STATUS), bit1 BUSY (write buffer full, write discarded), bit0 1 |
| WAIT / START | the device sends 0x00 until data is ready, then 0xA5; the device guarantees START within 32 byte-times for registers and 64 byte-times for WIN at SCLK <= 50 MHz |
| Burst rules | a burst does not cross from one 256-byte block of REGWIN into another except inside WIN (REG 40 §3.3); WIN bursts do not cross a 32 KiB window page |

Write semantics: the device buffers the whole write and applies it only after DCRC passes, so a CRC failure discards it
(REG 40 §3.3); two write frames can be buffered; a further write while both are pending returns BUSY and is discarded.
Writes are applied in order; a READ waits (WAIT tokens) until earlier buffered writes are applied, giving
read-after-write ordering. REG `ST_PERM` / `ST_INVAL` results arrive after the frame and are reported through
PERM_STICKY and `SPI_STATUS.LAST_ERR_ADDR`.

### 6.3 SPI front-end state machine

| State | Event | Next | Action |
|---|---|---|---|
| S_IDLE | CS_N fall | S_CMD | sample clock mode |
| S_CMD | 8 bits | S_HDR / S_HCRC | decode command; unknown -> S_DISCARD |
| S_HDR | ADDR, LEN received | S_HCRC | |
| S_HCRC | HCRC ok | S_WDATA (WRITE) / S_TA (others) | |
| S_HCRC | HCRC bad | S_TA_ERR | STATUS.HDR_CRC_ERR; nothing executed |
| S_WDATA | all words + DCRC | S_TA | check DCRC, burst rules, buffer space |
| S_TA | turnaround done | S_STATUS | |
| S_STATUS | READ | S_WAIT | issue IF-14 / DMEM reads (pipelined) |
| S_STATUS | WRITE ok | S_IDLE (on CS_N rise) | commit write to apply queue |
| S_WAIT | data ready | S_RDATA | send START |
| S_RDATA | all words + DCRC | S_IDLE (on CS_N rise) | |
| any | CS_N rise early | S_IDLE | abort; partial write discarded; `SPI_ABORT_CNT` + 1 |

- **EN-HIF-100** [MUST] The SPI/QSPI target MUST implement the modes, commands, frame format, CRCs, STATUS bits, WAIT /
  START protocol and state machine of §6.1-§6.3. *Ref:* REG 40 §3.3 (OI-REG-03). *Verify:* BLK with an SPI master BFM;
  PSI with a reference host.
- **EN-HIF-101** [MUST] A write frame MUST take effect only if HCRC and DCRC are correct, the burst rules hold and buffer
  space exists; otherwise it MUST have no effect and the STATUS returned in the same frame MUST say why. *Ref:* REG
  EN-REG-012, §3.3. *Verify:* BLK CRC-corruption test (EN-HIF-263).
- **EN-HIF-102** [MUST] Reads MUST have no side effect other than those REG defines, so a host MAY retry a READ after
  a DCRC failure; the device MUST NOT return START later than the WAIT bounds of §6.2. *Ref:* REG §3.5. *Verify:* BLK.
- **EN-HIF-103** [MUST] RESET MUST trigger a function reset (R2) only when it immediately follows RESET_ENABLE in the
  previous frame; `SPI_RST_N` low MUST reset only the SPI front end (frame state, write buffers), not queues.
  *Verify:* BLK.
- **EN-HIF-104** [MUST] READ_ID and READ_STATUS MUST work from 1 ms after POR_N release, before firmware runs, using the
  HIF identity logic (ARCH EN-ARCH-007). *Ref:* REG EN-REG-023. *Verify:* DEV boot test.
- **EN-HIF-105** [MUST] On SPI/QSPI all rings and buffers MUST be in DEV location (DMEM, §8); an SQE or queue creation
  naming HOST location MUST be rejected per REG EN-REG-012. *Verify:* BLK.

### 6.4 SPI/QSPI performance

| Metric | SPI 50 MHz | QSPI 50 MHz |
|---|---|---|
| Raw | 50 Mb/s | 200 Mb/s |
| Frame efficiency, 1 KiB burst (6 B header + TA + STATUS + 2 B CRC) | 99 % | 99 % |
| Socket goodput, 1 KiB SENDs (SQE 64 B + doorbell + CQE 32 B per command) | >= 40 Mb/s | >= 160 Mb/s |
| Register read latency (frame start to last data bit, 1 word) | <= 3 µs | <= 1.2 µs |

- **EN-HIF-106** [MUST] HIF MUST sustain the goodput of the table above in each direction with a host that issues
  back-to-back frames, limited only by the transport. *Ref:* ARCH EN-ARCH-004 (host-attach caveat). *Verify:* PERF on SPI.

## 7. PCIe transport (`FEAT_PCIE`)

### 7.1 Link and configuration space

PCIe generation and width are build parameters, tied to `FEAT_10G`:

| Build | `PCIE_GEN` | `PCIE_LANES` | Line rate | Role |
|---|---|---|---|---|
| v1 baseline (no `FEAT_10G`, 1G) | 3 | 1 | 8 GT/s x1 | required default |
| `FEAT_10G` | 3 | 2 | 8 GT/s x2 | required for a 10G build |
| `FEAT_10G` alternative | 4 | 1 | 16 GT/s x1 | allowed alternative to Gen3 x2 |

A `FEAT_10G` build MUST NOT use Gen3 x1. Lane 1 pins exist only when `PCIE_LANES` = 2 (12 §16.1, MEM 13 §17.1).
The parameters are reported in `HIF_CAP` and `PLT_BUILD_CFG`.

- **EN-HIF-146** [MUST] Every `FEAT_PCIE` build MUST implement the (`PCIE_GEN`, `PCIE_LANES`) pair of the table
  above: Gen3 x1 when `FEAT_10G` is absent; Gen3 x2 when `FEAT_10G` is present, or Gen4 x1 as the allowed
  alternative. The device MUST train and operate at the built generation and width, remaining backward compatible
  to lower generations (and to x1 if built as x2), and MUST report the parameters in `HIF_CAP` and
  `PLT_BUILD_CFG`. *Ref:* Project Lead 2026-12-04 (OI-HIF-07 closed); ARCH EN-ARCH-004. *Verify:* build-configuration
  review; DFT-12 readout; PCIe compliance at the built rate and width.

| Item | Value |
|---|---|
| Link | PCIe Base 4.0 compliant endpoint at the built (`PCIE_GEN`, `PCIE_LANES`); polarity inversion; Gen3 equalization phases 0-3 (and the 16.0 GT/s EQ when `PCIE_GEN` = 4) |
| Reference clock | 100 MHz HCSL, common-clock and SRIS (separate reference with independent spread) supported |
| Functions | 1 physical function, Type 0 header; no SR-IOV, ARI, ATS, PASID |
| IDs | Vendor ID, Device ID, Subsystem Vendor ID and Subsystem ID from OTP (hardware autoload before link training, EN-HIF-147). Class code 0x028000 (other network controller, so generic NIC drivers do not bind), fixed, not taken from OTP. Placeholder values until official assignment (a pre-silicon step): Vendor ID `0xFFFF`, Device ID `0xE001`, Subsystem Vendor ID `0xFFFF`, Subsystem ID `0x0000` |
| BAR0 | 64-bit, non-prefetchable memory, 64 KiB = REGWIN (EN-REG-009) |
| BAR2-5, expansion ROM | not implemented (BAR2/3 reserved for `FEAT_ZCOPY`) |
| Capabilities | PCI Power Management (D0, D3hot; PME from D3hot), MSI (64-bit, per-vector mask, 32 vectors), MSI-X (table and PBA in BAR0 at 0x2000 / 0x3000), PCI Express capability v2 (MPS supported 512 B, extended tags, FLR, ASPM L0s and L1, completion timeout ranges A-C and disable, LTR) |
| Extended capabilities | AER, Device Serial Number (from OTP), LTR, L1 PM Substates (L1.1, L1.2), Secondary PCIe (Gen3); Physical Layer 16.0 GT/s Extended Cap when `PCIE_GEN` = 4 |
| Credits advertised | Posted: 32 header / 256 data units (4 KiB); Non-posted: 8 header / 8 data; Completion: infinite (endpoint) backed by a 16 KiB completion buffer |

### 7.2 Transaction rules

| Rule | Value |
|---|---|
| BAR0 accesses | registers: 1-DW aligned, all byte enables set (else write discarded and counted, read returns 0 with completion OK); doorbells: 1-2 DW; MSI-X/PBA: DW or QW per spec; WIN: any size up to 256 B. Multi-DW accesses to register ranges other than MBOX SQE/CQE are completed as Unsupported Request (EN-REG-010) |
| BAR0 read completion | <= 1 µs (registers), <= 2 µs (WIN) after the request, well inside host completion timeouts (>= 50 µs) |
| DMA reads | Max Read Request = host-programmed MRRS (<= 4096 B; device prefers 512 B); <= 32 outstanding tags; outstanding bytes limited to the 16 KiB completion buffer; never cross a 4 KiB boundary |
| DMA writes | MPS = host-programmed (128-512 B); never cross a 4 KiB boundary; data, then CQE, then MSI/MSI-X in one posted stream with Relaxed Ordering clear; No Snoop clear |
| Read completion reordering | per-tag reorder buffer; data delivered to PBM in request order |
| Addressing | 64-bit host IOVA; 32-bit addresses use 3-DW headers |

### 7.3 PCIe errors (AER)

| Error | Class | Device action |
|---|---|---|
| Receiver error, bad TLP / DLLP, replay timeout, replay rollover | correctable | counted; logged in AER |
| Unsupported Request (BAR access rule, unmapped) | uncorrectable non-fatal (advisory when non-posted) | UR completion; count; IF-19 |
| Completion timeout on DMA read | non-fatal | SQE fetch: queue error (`q_state(ERROR)`, EN-REG-047 handling); data read: command completes `BUFFER_ERROR`, RESULT1 = 1 (EN-REG-079); count `hif.dma_error` |
| Completer Abort / UR completion received | non-fatal | as completion timeout |
| Poisoned TLP received (write to BAR0) | non-fatal | write discarded; count |
| Poisoned completion data | non-fatal | as completion timeout; data never delivered as success |
| Unexpected completion | non-fatal advisory | discarded; count |
| Malformed TLP, DL protocol error, flow-control protocol error, surprise link down | fatal | function reset R2 path (§9); IF-19 FATAL; REG `DEV_STATUS` = FAULT if repeated > 3 times in 1 s |

- **EN-HIF-140** [MUST] The PCIe endpoint MUST implement the link, configuration space, capabilities and credits of
  §7.1 for the built (`PCIE_GEN`, `PCIE_LANES`). *Ref:* PCIe Base 4.0; REG EN-REG-009..011; EN-HIF-146. *Verify:* PCI-SIG compliance (CV tests), PCIe exerciser.
- **EN-HIF-147** [MUST] Hardware MUST autoload Vendor ID, Device ID, Subsystem Vendor ID and Subsystem ID from OTP
  before link training, and MUST advertise class code 0x028000. Until official PCI-SIG assignment (a pre-silicon
  step, not a silicon strap), the OTP image MUST use the placeholders of §7.1: Vendor ID `0xFFFF`, Device ID
  `0xE001`, Subsystem Vendor ID `0xFFFF`, Subsystem ID `0x0000`. *Ref:* Project Lead 2026-12-04 (OI-HIF-06 closed).
  *Verify:* config-space read after PERST#; OTP-autoload test with the placeholder image and with a programmed image.
- **EN-HIF-141** [MUST] HIF MUST follow the transaction rules of §7.2. *Ref:* PCIe Base 4.0 §2; REG EN-REG-010,
  EN-REG-055, EN-REG-056. *Verify:* PCIe exerciser with protocol checker.
- **EN-HIF-142** [MUST] HIF MUST handle PCIe errors as in §7.3 and report each in AER, the HIF counters and IF-19.
  *Ref:* REG EN-REG-079; IFC IF-13 errors. *Verify:* FI with the exerciser (UR, CA, CTO, poison injection).
- **EN-HIF-143** [MUST] The configuration space MUST respond (no CRS) within 100 ms of PERST# deassertion, independent
  of firmware boot, and REG ID registers MUST read their defined values as soon as BAR0 is enabled (identity logic).
  *Ref:* PCIe Base 4.0 §6.6.1; REG EN-REG-023; ARCH EN-ARCH-007. *Verify:* PSI cold boot.
- **EN-HIF-144** [MUST] D3hot MUST map to the device SLEEP state and L1.2 to link idle (MEM 13 §8.2); PME from D3hot MUST
  be signalled on a wake source. *Verify:* PSI power test.

### 7.4 PCIe performance

Approximate payload with MPS 256 B (about 9 % TLP overhead) and DLLP traffic:

| Build | Raw per direction | Payload per direction | 1G host path | 10G host path |
|---|---|---|---|---|
| Gen3 x1 (v1 baseline) | 984.6 MB/s | about 6.9 Gb/s | yes, large margin | no (not a permitted `FEAT_10G` build) |
| Gen3 x2 (`FEAT_10G` required) | 1969 MB/s | about 13.8 Gb/s | yes | yes |
| Gen4 x1 (`FEAT_10G` alternative) | 1969 MB/s | about 14 Gb/s | yes | yes |

- **EN-HIF-145** [MUST] With MPS >= 256 B and MRRS >= 512 B the DMA engine MUST sustain, in each direction
  concurrently, at least 93 % of the payload capacity of the table above for the built link (Gen3 x1: >= 6.4 Gb/s;
  Gen3 x2 or Gen4 x1: >= 12.8 Gb/s), and a `FEAT_10G` build MUST sustain >= 10 Gb/s payload per direction.
  *Ref:* EN-HIF-146. *Verify:* PERF with a PCIe exerciser.

## 8. Device memory (DMEM) and the WIN window

DMEM is an HIF-local SECDED SRAM holding the REG **queue region** (DEV-located rings) and **staging region**
(DEV-located buffers), mapped into the device address space at 0x0000_0000 and reached by the host through WIN
(32 KiB pages selected by `DMW_BASE`, REG 40 §3.4).

| Region | Rule | Default (8 / 4) | 64 / 32 point |
|---|---|---|---|
| Queue region (socket queues) | (1 + min(`N_HQ`, 2)) x (64 SQEs x 64 B + 64 CQEs x 32 B) + one event CQ of 64 x 32 B | 20 KiB | 20 KiB |
| Packet-ring space (`FEAT_PKT_SPI`, §11) | 1 TX + 1 RX ring of 256 x 16 B descriptors + their completion rings | 12 KiB | 12 KiB |
| Staging region | 32 KiB + 2 KiB x `N_SOCKETS` | 48 KiB | 160 KiB |
| **`DMEM_SIZE`** | sum, rounded up to 16 KiB | **80 KiB** | **192 KiB** |

`CAP6.DMEM_WINDOW_KIB` = 32 on both transports (DEV location is also usable on PCIe).

- **EN-HIF-180** [MUST] HIF MUST implement DMEM of `DMEM_SIZE` per the table above, publish the region bases and sizes
  in REG `DMEM_*` registers, serve WIN accesses from it, ignore and count accesses outside the two regions
  (EN-REG-015), and apply `DMW_BASE` changes before the next host access (EN-REG-016). *Ref:* REG §3.4. *Verify:* BLK.
- **EN-HIF-181** [MUST] A CQE written by HIF into DMEM MUST be updated atomically with respect to host WIN reads of that
  32-byte aligned CQE: HIF writes the CQE in one 2-beat locked update and serves host burst reads that touch a CQE from
  a 32-byte snapshot. *Ref:* REG EN-REG-017, EN-REG-057. *Verify:* BLK torn-read stress test.

## 9. Reset and recovery

| Level | Trigger | HIF action | Bound |
|---|---|---|---|
| R1 queue | DELETE_SQ / DELETE_CQ, queue error (EN-REG-047/048) | stop fetching the SQ; abort its contexts (SCE completes `ABORTED`); free cells; `q_state` | 1 ms |
| R2 function | `DEV_CTRL.ENABLE` 1 -> 0, PCIe FLR, SPI RESET pair, PCIe surprise down | stop issuing host writes at once (none after `DEV_STATUS.ENABLED` reads 0, EN-REG-036); drop outstanding read completions; abort all contexts; free all cells; reset queue contexts, interrupt state and packet rings; keep PCIe link and configuration space (FLR resets the function's config registers per spec) | <= 100 ms to READY (MEM EN-MEM-193; PCIe FLR 100 ms) |
| R3 device | MEM warm reset | as R2, then HIF core reset; PCIe core, PHY and configuration space stay in `rst_hif_n` so the link stays up; the identity logic returns `DEV_STATUS` = RESETTING | MEM EN-MEM-193 |
| Transport | PERST# (PCIe), `SPI_RST_N` | reset of the transport front end only | PCIe: config ready <= 100 ms (EN-HIF-143); SPI: ready 10 µs after release |
| Link loss (PCIe DL_Down) | link fails | treated as R2; IF-19 event | as R2 |

- **EN-HIF-220** [MUST] HIF MUST implement each reset level of the table above within its bound, and after R2 or R3
  MUST hold no PBM cell, no command context and no pending host write. *Ref:* REG §5; MEM EN-MEM-190..193; IFC
  EN-IFC-021. *Verify:* FI reset campaign under traffic on both transports.
- **EN-HIF-221** [MUST] After `DEV_STATUS.ENABLED` reads 0, HIF MUST NOT write host memory or DMEM regions visible to the
  host. *Ref:* REG EN-REG-036. *Verify:* PCIe exerciser trace during R2.
- **EN-HIF-222** [MUST] On `quiesce_req` HIF MUST complete or abort all DMA, return all cells and credits and raise
  `quiesce_ack` within 10 ms (MEM EN-MEM-190). *Verify:* FI test.

## 10. DMA engine, arbitration, loopback and DFT hooks

### 10.1 DMA engine

The engine has a host side (PCIe TLP master, or DMEM port on SPI/QSPI) and a device side (PBM `hif_w` / `hif_r` with
cell chaining). Read and write channels serve these clients:

| Client | Direction | Class |
|---|---|---|
| Admin SQ fetch, admin CQE writes, MSI/MSI-X | both | A (strict priority) |
| I/O SQE fetch, I/O CQE writes | both | B |
| Socket data (SEND fetch, `rx_data` writes) | both | C_sock |
| Packet path (descriptor fetch, frame data, completions) | both | C_pkt |
| SGL fetch | read | inherits the requesting client |

Arbitration per direction: A first; then B; then deficit weighted round robin between C_sock and C_pkt with weights
`HIF_DMA_W_SOCK` / `HIF_DMA_W_PKT` (default 1 : 1, quantum 512 B x weight); inside C_pkt, round robin over packet
queues; inside C_sock, round robin over sockets with credit. A client that is not backlogged gives up its share.

- **EN-HIF-182** [MUST] The DMA engine MUST implement the classes and arbitration above; with both C classes backlogged,
  each MUST receive at least weight / (sum of weights) of the remaining bandwidth over any 64 KiB window, and no
  backlogged queue MUST wait longer than one quantum of every other backlogged queue plus one maximum TLP.
  *Verify:* PERF mixed socket and packet traffic.
- **EN-HIF-183** [MUST] The DMA engine MUST split transfers at 4 KiB host boundaries and at MPS/MRRS, gather host SGLs
  into PBM chains and scatter PBM chains into host SGLs and packet RX buffers, with no restriction on cell offsets.
  *Ref:* ARCH OI-ARCH-19. *Verify:* BLK random alignment test.

### 10.2 Loopback (DFT-01 c)

| Mode | Path | Use |
|---|---|---|
| LOOPBACK opcode (REG 0xE0) | input buffer -> PBM cells (`hif_w`) -> output buffer (`hif_r`), no SCE | functional diagnostic of transport, DMA and PBM, every lifecycle |
| Packet-path loopback (`HIF_LPBK.PKT`) | packet TX ring -> PBM -> packet RX ring without MAC (descriptors processed as for MAC traffic, checksum and VLAN offloads applied by an HIF-local model) | DFT-01 (c) "TX ring -> RX ring without the MAC" |

- **EN-HIF-260** [MUST] HIF MUST implement both loopbacks of the table above at full DMA bandwidth, with data passing
  through PBM cell chains. *Ref:* VER DFT-01 (c), OI-VER-04. *Verify:* DEV loopback test, PSI-07.
- **EN-HIF-261** [MUST] Loopbacks MUST be non-security diagnostics available in every lifecycle through MGT / REG (no
  test-mode gate), and packet-path loopback MUST NOT emit frames to MAC while active. *Ref:* ARCH EN-ARCH-021.
  *Verify:* DEV test on a SECURED part.

### 10.3 Error injection (DFT-03n)

| Field | Behaviour | Access |
|---|---|---|
| `HIF_ERR_INJ.DMA_N` [15:0], `.DMA_DIR` | the next N DMA transfers in the chosen direction fail as a completion timeout (PCIe) or DMEM error (SPI) | `MG` |
| `HIF_ERR_INJ.SPI_CRC_N` | the next N received SPI write frames are treated as DCRC failures; `.SPI_RD_CRC` corrupts DCRC of the next read response | `MG` |
| `HIF_ERR_INJ.CQ_STALL` | holds CQE writes for `CQ_STALL_US` | `MG` |
| `HIF_INJ_CNT` | injections performed | RO |

- **EN-HIF-262** [MUST] HIF MUST implement DMA error injection as above with access type `MG` (MEM EN-MEM-030); an
  injected failure MUST follow the same handling path as a real one (BUFFER_ERROR, queue error, counters).
  *Ref:* VER DFT-03n, OI-VER-06; REG OI-REG-19. *Verify:* FI campaign on a SECURED part.
- **EN-HIF-263** [MUST] HIF MUST implement SPI CRC injection as above with access type `MG`. *Ref:* VER DFT-03n.
  *Verify:* FI on SPI.

## 11. L2 packet path (raw frames for a host netdev)

v1 adds a packet interface for a Linux-style netdev driver that runs concurrently with the socket path (Scott,
2026-12-04). MAC steers received frames between the on-device stack and the host (MAC 11 §12); HIF moves host frames
between packet rings and PBM over IF-25. IF-25 is still "reserved" in IFC v0.9; this section states what HIF needs
(OI-HIF-01).

### 11.1 Availability and parameters

| Item | Rule |
|---|---|
| PCIe | packet path MUST be present (`FEAT_L2PT` on in every `FEAT_PCIE` build) |
| SPI/QSPI | MAY, with `FEAT_PKT_SPI` (requested tag): 1 TX + 1 RX ring in DMEM |
| `N_PKT_TXQ` / `N_PKT_RXQ` | build parameters, default 4 / 4 on PCIe (max 16 / 16), 1 / 1 on SPI/QSPI |
| Ring depth | 64 .. 4096 descriptors, power of two, host-chosen (default 512 on PCIe, 256 on SPI) |
| PBM pools | PKT_TX (host TX frames) and PKT_RX (frames steered to the host) - requested pools 6 and 7 (OI-HIF-01, MEM OI-MEM-18) |
| Offloads (MUST) | TX IPv4 header and TCP/UDP checksum insertion; RX checksum status; VLAN insert (TX) and strip (RX, configurable) - performed by MAC (MAC 11 §10, §12.8) |
| Offloads (optional) | `FEAT_TSO` (TCP segmentation in MAC), `FEAT_RSS` (Toeplitz hash and 128-entry indirection to RX queues in MAC), `FEAT_LRO` (TCP receive coalescing in MAC for host queues) - requested tags (OI-HIF-02) |

### 11.2 Descriptor and completion formats (host-visible, little-endian)

TX descriptor (16 B), one per host buffer; a frame spans 1..`MAX_TX_SG` (16; 64 with `FEAT_TSO`) descriptors:

| Off | Size | Field | Meaning |
|---|---|---|---|
| 0x00 | 8 | `ADDR` | host IOVA (PCIe) or DMEM address (SPI) of the buffer |
| 0x08 | 2 | `LEN` | buffer length, 1..16384 |
| 0x0A | 1 | `FLAGS` | bit0 SOP, bit1 EOP, bit2 VLAN_INS, bit3 WANT_TS, bit4 TSO (`FEAT_TSO`), bits[6:5] CSUM (0 none, 1 IPv4 header, 2 IPv4 header + L4, 3 L4 over IPv6), bit7 reserved |
| 0x0B | 1 | `L3_OFF` | L3 header offset from frame start (SOP descriptor only) |
| 0x0C | 2 | `VLAN_TCI` | inserted tag when VLAN_INS (SOP only) |
| 0x0E | 2 | `MSS` | TSO segment size (SOP only, `FEAT_TSO`), else 0 |

TX completion (16 B) in the queue's completion ring: `0x00` u16 `DESC_IDX` (EOP descriptor index), `0x02` u16 `STATUS`
(0 OK, else REG status: `BUFFER_ERROR`, `INVALID_FIELD` (bad descriptor chain), `PERMISSION` (anti-spoof drop, MAC 11
§12.7), `ABORTED` (link down / reset)), `0x04` u32 rsvd, `0x08` u64 `TIMESTAMP` (WANT_TS), with the phase bit at byte
0x0F bit 0.

RX buffer descriptor (16 B): `0x00` u64 `ADDR`, `0x08` u32 `LEN` (>= 2048 B, multiple of 64), `0x0C` u32 rsvd.

RX completion (32 B):

| Off | Size | Field | Meaning |
|---|---|---|---|
| 0x00 | 2 | `DESC_IDX` | first RX buffer used |
| 0x02 | 1 | `NBUF` | buffers used (frame > buffer length, jumbo or LRO) |
| 0x03 | 1 | `STATUS` | bit0 fcs_ok; bit1 vlan_stripped; [3:2] l3_csum (0 none, 1 ok, 2 bad); [5:4] l4_csum; bit6 ip_frag; bit7 from_stack (datagram reassembled and handed over by the stack, MAC 11 §12.5) |
| 0x04 | 2 | `LEN` | frame length (DA to last payload byte, FCS removed) |
| 0x06 | 2 | `VLAN_TCI` | stripped tag |
| 0x08 | 4 | `RSS_HASH` | Toeplitz hash (`FEAT_RSS`), else 0 |
| 0x0C | 1 | `L3_OFF` | |
| 0x0D | 1 | `STEER_RULE` | matching steering entry, 0xFF = default rule / miss |
| 0x0E | 1 | `LRO_SEGS` | segments coalesced (`FEAT_LRO`), else 1 |
| 0x0F | 1 | rsvd | |
| 0x10 | 8 | `TIMESTAMP` | `time_ns` at SFD |
| 0x18 | 7 | rsvd | |
| 0x1F | 1 | `PHASE` | bit 0 phase |

### 11.3 Queue operation

| Item | Behaviour |
|---|---|
| Creation | admin commands (REG opcodes to be allocated, OI-HIF-05): ring base, depth, completion ring base, MSI-X vector, coalescing |
| Doorbells | `PKT_TX_TAIL_DB[q]`, `PKT_RX_TAIL_DB[q]` at the proposed 0x1200 + 8q (TX) and 0x1204 + 8q (RX); completion heads at 0x1300 + 8q / 0x1304 + 8q |
| TX | fetch descriptors up to the tail, gather the frame into PKT_TX cells (charged to the queue) with `chain_append`, send `PktTxDesc` on IF-25 `tx`; write the completion after MAC's `tx_done` (or at once if WANT_TS = 0 and the frame was accepted, configurable) |
| RX | prefetch up to 32 RX buffer descriptors per queue; on IF-25 `rx`, scatter the chain into host buffers, write the completion (data first, completion last, phase last), free cells |
| No RX buffer | frame dropped and freed, counted per queue (`PKT_RX_NO_DESC`); never blocks other queues or the socket path |
| Moderation | per completion ring, same engine as CQs (§5.8): count + time threshold, re-signal on pending |
| Ordering | per queue in order; no ordering between queues or between packet and socket paths |

- **EN-HIF-300** [MUST] On PCIe builds HIF MUST implement the packet path with the parameters of §11.1, the formats of
  §11.2 and the operation of §11.3; on SPI/QSPI it MAY implement it under `FEAT_PKT_SPI` with rings in DMEM.
  *Ref:* Scott scope decision 2026-12-04; OI-HIF-01. *Verify:* HDRV netdev driver suite on PCIe; SPI when built.
- **EN-HIF-301** [MUST] TX and RX descriptor chains MUST map to PBM cell chains with no copy beyond the DMA, for any
  buffer alignment and frames up to the build's maximum (EN-ARCH-025; 64 KiB with `FEAT_TSO`). *Ref:* ARCH OI-ARCH-19.
  *Verify:* BLK random SG test.
- **EN-HIF-302** [MUST] Checksum insertion and VLAN insertion requested in TX descriptors, and RX checksum status and
  VLAN strip, MUST be supported on every packet queue (implemented in MAC, carried by HIF). *Verify:* HDRV, CONF.
- **EN-HIF-303** [MUST] An RX queue without free buffers MUST drop only its own frames, at line rate, and count them;
  it MUST NOT backpressure IF-25 beyond the MAC stall bound or delay the socket path. *Ref:* ARCH EN-ARCH-010.
  *Verify:* BLK starvation test.
- **EN-HIF-304** [MUST] The packet path and the socket path MUST use separate queues, separate PBM pools and separate
  interrupt vectors, and share the DMA engine only through the arbitration of §10.1. *Verify:* PERF mixed traffic.
- **EN-HIF-305** [MAY] With `FEAT_TSO`, `FEAT_RSS` or `FEAT_LRO`, HIF MAY carry the corresponding descriptor fields
  (MSS, RSS hash, LRO segment count) for MAC's implementation (MAC 11 §12). *Verify:* when built.

## 12. Errors, drop reasons and counters

Drop-reason codes use the MEM 13 §16.1 format (block code 0x03).

| Code | Name | Trigger |
|---|---|---|
| 0x0301 | `HIF_DB_INVALID` | doorbell for a non-existent queue (EN-REG-054) |
| 0x0302 | `HIF_WIN_VIOLATION` | WIN access outside DMEM regions (EN-REG-015) |
| 0x0303 | `HIF_SPI_HDR_CRC` | SPI frame discarded, header CRC |
| 0x0304 | `HIF_SPI_DATA_CRC` | SPI write discarded, data CRC |
| 0x0305 | `HIF_SPI_BUSY` | SPI write discarded, buffer full |
| 0x0306 | `HIF_SPI_ABORT` | CS_N rose mid-frame |
| 0x0307 | `HIF_PCIE_UR` | BAR access completed with UR / write discarded |
| 0x0308 | `HIF_DMA_ERROR` | DMA failure (CTO, CA, UR, poison, DMEM ECC) |
| 0x0309 | `HIF_PKT_RX_NO_DESC` | packet RX frame dropped, no host buffer |
| 0x030A | `HIF_PKT_TX_BAD_DESC` | malformed packet TX descriptor chain |
| 0x030B | `HIF_PKT_RX_TOO_LONG` | frame longer than `NBUF` limit of the queue |

- **EN-HIF-240** [MUST] Every HIF discard MUST increment exactly one reason counter above and be reported on IF-19
  rate-limited per MEM EN-MEM-380. *Ref:* ARCH EN-ARCH-018; VER DFT-08, OI-VER-05. *Verify:* FI, oracle O4.
- **EN-HIF-241** [MUST] HIF counters MUST include, per queue: SQEs fetched, CQEs written, interrupts, stall cycles,
  bytes in each direction; per packet queue: frames, bytes, drops; and per transport: PCIe AER counts or SPI frame
  counts by command and error. *Ref:* IFC EN-IFC-023; VER DFT-02. *Verify:* BLK.
- **EN-HIF-242** [MUST] Counters MUST be 32-bit saturating read-clear (64-bit for byte counts) and survive R1 and R2.
  *Ref:* REG EN-REG-121; MEM EN-MEM-381. *Verify:* BLK.
- **EN-HIF-245** [MUST] A snapshot (`HIF_STATS_SNAP` or `acct_snap`) MUST latch all HIF counters in one cycle.
  *Ref:* VER DFT-02. *Verify:* BLK.
- **EN-HIF-246** [MUST] `HIF_BUF_HELD` MUST equal the PBM cell references HIF holds at every cycle and be 0 after
  `quiesce_ack` or R2. *Ref:* ARCH EN-ARCH-012; MEM EN-MEM-028; VER DFT-07, OI-VER-10. *Verify:* DEV accounting check.

## 13. Registers (internal window 0x07)

| Offset | Name | Access | Fields |
|---|---|---|---|
| 0x000 | `HIF_ID` | RO | block ID 0x0012, version |
| 0x004 | `HIF_CAP` | RO | transport present bits, active transport, `PCIE_GEN`, `PCIE_LANES`, `N_HQ`, `N_PKT_TXQ`, `N_PKT_RXQ`, `DMEM_SIZE`, `N_CMD_CTX` |
| 0x008 | `HIF_CTRL` | RW | ENABLE, PKT_EN |
| 0x010 | `HIF_INT_STATUS` / 0x014 `HIF_INT_MASK` | W1C / RW | DB_INVALID, WIN_VIOL, SPI_ERR, AER_COR, AER_UNCOR, DMA_ERR, Q_ERR, PERST, FLR, PKT_DROP |
| 0x020 | `HIF_DMA_W_SOCK` / 0x024 `HIF_DMA_W_PKT` | RW | 1 / 1 (1-15) |
| 0x030 | `HIF_LPBK` | MG | PKT |
| 0x040 | `HIF_ERR_INJ` / 0x044 `HIF_INJ_CNT` | MG / RO | §10.3 |
| 0x050 | `HIF_STATS_SNAP` | SC | |
| 0x054 | `HIF_BUF_HELD` / 0x058 `_SNAP` | RO | EN-HIF-246 |
| 0x060 | `HIF_SOCK_CFG_IDX` / 0x064 `HIF_SOCK_CFG` | RW (FW) | per-socket quota id written by SCE firmware at socket creation |
| 0x100.. | `HIF_ROUTE_TBL[256]` | RO | build-time opcode route table (§5.3) |
| 0x500.. | `HIF_SPI_STATUS`, `HIF_SPI_LAST_ERR_ADDR`, SPI counters | RO / RC | §6 |
| 0x600.. | PCIe status: link speed/width, LTSSM state, AER mirrors, counters | RO / RC | §7 |
| 0x800-0xBFF | counters (§12) | RC | |

## 14. Performance summary

| Metric | PCIe (built link) | QSPI 50 MHz | SPI 50 MHz |
|---|---|---|---|
| Payload per direction | EN-HIF-145 (Gen3 x1 >= 6.4 Gb/s; Gen3 x2 or Gen4 x1 >= 12.8 Gb/s) | >= 160 Mb/s (EN-HIF-106) | >= 40 Mb/s |
| Doorbell to SQE fetch issued | <= 300 ns | n/a (DMEM, <= 100 ns) | same |
| CQE to interrupt | <= 500 ns | <= 1 µs | <= 1 µs |
| Small-command rate (NOP) | >= 1 M commands/s | >= 60 k/s | >= 15 k/s |

- **EN-HIF-280** [MUST] HIF MUST meet the doorbell-to-fetch, CQE-to-interrupt and command-rate targets above.
  *Verify:* PERF.

## 15. Clocks and CDC

- **EN-HIF-281** [MUST] The PCIe core MUST run on `clk_pcie`, the SPI front end on the host SCLK (`clk_spi`, frame state
  reset by CS_N high), the queue engine and DMA on `clk_core`; crossings MUST use async FIFOs (data) and MEM HW-CONV
  synchronizers, and the SPI front end MUST tolerate SCLK stopping at any frame boundary. *Ref:* ARCH EN-ARCH-011;
  MEM §6.3. *Verify:* static CDC check.

## 16. DATASHEET INPUTS

Inputs for 60-datasheet.md (Systems Architect). Pin groups match MEM 13 §17.1. Values are design targets for
characterisation; the Architect owns presentation.

### 16.1 Host interface pins

| Pin | Dir | Type | Supply | Reset state | Function |
|---|---|---|---|---|---|
| PCIE_TX_P/N | out | CML diff, AC-coupled on board (75-265 nF) | VDDA_PCIE | electrical idle | PCIe lane 0 transmit |
| PCIE_RX_P/N | in | CML diff, on-die 50 ohm termination | VDDA_PCIE | high-Z until PERST_N release | PCIe lane 0 receive |
| PCIE_TX1_P/N | out | CML diff, AC-coupled on board (75-265 nF) | VDDA_PCIE | electrical idle | PCIe lane 1 transmit; present only when `PCIE_LANES` = 2 (`FEAT_10G` Gen3 x2); unbonded or absent on Gen3 x1 and Gen4 x1 |
| PCIE_RX1_P/N | in | CML diff, on-die 50 ohm termination | VDDA_PCIE | high-Z until PERST_N release | PCIe lane 1 receive; same presence rule as `PCIE_TX1_P/N` |
| PCIE_REFCLK_P/N | in | HCSL 100 MHz | VDDA_PCIE | - | PCIe reference clock |
| PERST_N | in | CMOS, Schmitt, no pull | VDDIO_HOST | - | PCIe fundamental reset |
| CLKREQ_N | bidir | open-drain | VDDIO_HOST | released | reference-clock request (L1 substates) |
| WAKE_N | out | open-drain | VDDIO_HOST | released | PCIe wake (D3cold not supported; used for PME when main power stays on) |
| SPI_SCLK | in | CMOS, Schmitt, weak pull-down | VDDIO_HOST | - | SPI/QSPI clock, <= 50 MHz |
| SPI_CS_N | in | CMOS, weak pull-up | VDDIO_HOST | - | chip select, active low |
| SPI_IO0 | bidir | CMOS | VDDIO_HOST | input | MOSI (SPI) / IO0 (QSPI) |
| SPI_IO1 | bidir | CMOS | VDDIO_HOST | high-Z | MISO (SPI) / IO1 (QSPI) |
| SPI_IO2, SPI_IO3 | bidir | CMOS, weak pull-up | VDDIO_HOST | input | QSPI IO2/IO3; unused in SPI mode |
| SPI_IRQ_N | out | open-drain (push-pull option, `IRQ_PIN_CTRL`) | VDDIO_HOST | released | interrupt to host |
| SPI_RST_N | in | CMOS, Schmitt, weak pull-up | VDDIO_HOST | - | SPI front-end reset |

Pins of the transport not selected by `HOST_SEL` are held in their reset state; in the SPI-only package option
(MEM 13 §17.2) the PCIe pins are absent and VDDA_PCIE balls are not bonded. Lane-1 pins are bonded only on
`PCIE_LANES` = 2 builds.

### 16.2 DC characteristics (VDDIO_HOST pins)

| Parameter | 1.8 V | 3.3 V |
|---|---|---|
| VIH min / VIL max | 0.65 x VDDIO / 0.35 x VDDIO | 2.0 V / 0.8 V |
| VOH min / VOL max (at drive current) | VDDIO - 0.45 V / 0.45 V at 4 mA | 2.4 V / 0.4 V at 8 mA |
| Weak pull resistance | 30-90 kohm | 30-90 kohm |
| Input capacitance | <= 5 pF | <= 5 pF |
| Open-drain sink (SPI_IRQ_N, WAKE_N, CLKREQ_N) | >= 4 mA at 0.4 V | >= 8 mA at 0.4 V |
| Schmitt hysteresis | >= 0.1 x VDDIO | >= 0.1 x VDDIO |

### 16.3 SPI/QSPI timing (load 15 pF, both voltages)

| Symbol | Parameter | Min | Max | Unit |
|---|---|---|---|---|
| fSCLK | SCLK frequency | - | 50 | MHz |
| tCH / tCL | SCLK high / low time | 9 | - | ns |
| tCSS | CS_N low to first SCLK edge | 5 | - | ns |
| tCSH | last SCLK edge to CS_N high | 5 | - | ns |
| tCSD | CS_N high between frames | 40 | - | ns |
| tSU | data in setup to sampling edge | 2 | - | ns |
| tH | data in hold after sampling edge | 2 | - | ns |
| tV | SCLK launching edge to data out valid | - | 7 | ns |
| tHO | data out hold after launching edge | 1 | - | ns |
| tDIS | CS_N high to output high-Z | - | 8 | ns |
| tRST | SPI_RST_N low pulse | 1 | - | µs |
| tRDY | SPI_RST_N high to first frame | 10 | - | µs |
| tID | POR_N release to READ_ID valid | - | 1 | ms |
| tIRQ | interrupt cause to SPI_IRQ_N assertion | - | 1 | µs |

### 16.4 PCIe timing and electrical

| Parameter | Value |
|---|---|
| Electrical | PCIe Base 4.0 transmitter and receiver specifications at the built `PCIE_GEN` (8.0 GT/s Gen3; 16.0 GT/s Gen4; lower rates per spec) |
| REFCLK | 100 MHz +/- 300 ppm, HCSL; common clock or SRIS with up to 5000 ppm down-spread |
| PERST_N assertion | >= 100 µs after power and REFCLK stable (per CEM) |
| PERST_N release to LTSSM Detect | <= 20 ms |
| PERST_N release to configuration requests accepted (no CRS) | <= 100 ms (EN-HIF-143) |
| FLR completion | <= 100 ms |
| L1 exit latency (reported) | < 8 µs; L0s exit < 1 µs; L1.2 exit < 70 µs (LTR reported) |
| Power (link active) | target <= 150 mW in VDDA_PCIE at Gen3 x1; <= 250 mW at Gen3 x2; <= 220 mW at Gen4 x1 (est., MEM 13 §17.5) |

### 16.5 Host-visible identity and capabilities summary

| Item | Value |
|---|---|
| PCI class code | 0x028000 |
| Vendor / Device / Subsystem ID | from OTP (EN-HIF-147); placeholders 0xFFFF / 0xE001 / 0xFFFF / 0x0000 until official assignment |
| Class code | 0x028000 (fixed) |
| BAR0 | 64 KiB, 64-bit non-prefetchable (REGWIN) |
| Link | `PCIE_GEN` / `PCIE_LANES` (EN-HIF-146): Gen3 x1 baseline; Gen3 x2 required with `FEAT_10G`; Gen4 x1 allowed |
| Interrupts | MSI-X up to 64, MSI 32, INTA; SPI_IRQ_N on SPI/QSPI |
| Queues | `N_HQ` I/O pairs + admin + event CQ; `N_PKT_TXQ` / `N_PKT_RXQ` packet rings (4 / 4 default PCIe) |
| SPI/QSPI | 50 MHz, modes 0 and 3, CRC-protected frames, READ_ID signature "ENET" |
| Throughput | PCIe per EN-HIF-145; QSPI >= 160 Mb/s; SPI >= 40 Mb/s socket goodput |

## 17. Verification hooks

| Hook | Requirement | VER item |
|---|---|---|
| LOOPBACK opcode and packet ring loopback | EN-HIF-260, EN-HIF-261 | DFT-01 (c), OI-VER-04 |
| Counters, snapshot | EN-HIF-241, EN-HIF-242, EN-HIF-245 | DFT-02 |
| DMA error and SPI CRC injection (`MG`) | EN-HIF-262, EN-HIF-263 | DFT-03n, OI-VER-06 |
| `HIF_BUF_HELD` | EN-HIF-246 | DFT-07, OI-VER-10 |
| Drop-reason counters | EN-HIF-240 | DFT-08, OI-VER-05 |
| Capability readout per build | EN-HIF-060 | DFT-12 |
| Ordering checker points (IF-13, PCIe TLP stream, DMEM writes) | EN-HIF-068 | BLK scoreboard |
| PCIe compliance, link build, identity | EN-HIF-140, EN-HIF-141, EN-HIF-146, EN-HIF-147 | PSI; DFT-12 |

## 18. Open issues

| ID | Issue | Owner |
|---|---|---|
| OI-HIF-01 | IF-25 `l2pt` is "reserved" in IFC v0.9; needs activation with the descriptor IDL HIF and MAC use (PktTxDesc, PktRxDesc, tx_done, queue ids, credit), and new PBM pools PKT_TX / PKT_RX in ARCH §7.2 (MEM OI-MEM-18). | Systems Architect |
| OI-HIF-02 | `FEAT_L2PT` must change from reserved to active (on in every `FEAT_PCIE` build); new tags `FEAT_PKT_SPI`, `FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO` requested. | Systems Architect |
| OI-HIF-03 | IF-13 instance 1 (HIF -> REG for management opcodes) needs to be recorded in IFC and matched with REG OI-REG-08. | Systems Architect |
| OI-HIF-04 | INT-block state (per-CQ pending, coalescing) lives in HIF while REG decodes 0x0000-0x0FFF; HIF latches `DMW_BASE` from IF-14 writes. Needs an agreed state bus or a REG-side mirror, and REG §3.5 should say WIN is served by HIF. | Host Software Interface Engineer |
| OI-HIF-05 | Register offsets for packet doorbells (proposed 0x1200-0x13FF), packet queue registers (proposed 0x4000-0x4FFF) and admin opcodes for packet queue create/delete. | Host Software Interface Engineer |
| OI-HIF-06 | Closed (Project Lead 2026-12-04): Vendor, Device and Subsystem IDs are OTP-loaded before link training, with the documented placeholders of §7.1 until official assignment (a pre-silicon step). Class code 0x028000 is fixed (EN-HIF-147). SEC still places the words in the OTP map. | - |
| OI-HIF-07 | Closed (Project Lead 2026-12-04): v1 baseline is PCIe Gen3 x1 at 1G. `FEAT_10G` requires Gen3 x2; Gen4 x1 is an allowed alternative. Build parameters `PCIE_GEN` / `PCIE_LANES` (EN-HIF-146); lane-1 pins are added only for Gen3 x2. | - |
| OI-HIF-08 | `N_HQ` on SPI/QSPI is capped at 2 I/O pairs (DMEM budget); confirm with the host driver team. | Host Software Interface Engineer |
| OI-HIF-09 | Shared-MAC mode hands host-owned reassembled datagrams from NET to the host packet path (RX completion `from_stack`); needs the NET -> IF-25 handover path. | Protocol Stack Engineer |
| OI-HIF-10 | Packet-path verification: netdev driver model, IF-25 BFM and mixed socket/packet performance scenarios need adding to 50-verification.md. | Verification Engineer |
