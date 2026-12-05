# 40 - Register Map and Command/Completion Protocol (REG)

| Module | REG | Version | 0.6.1 | Status | Draft | Owner | Host Software Interface Engineer | Depends on | ARCH, IFC, SCE, API, MGT, HIF, MEM, L3, TCP, TLS, SEC |

File spec/40-register-map.md. Requirement IDs `EN-REG-NNN`, open issues `OI-REG-NN`. Reports to Project Lead.
Aligned with ARCH (00) v0.12, IFC (01) v0.12, HIF (12) v0.4, MAC (11) v0.5, SEC (31) v0.3.3, TLS (30) v0.3.3 and VER (50) v0.8 (ARCH v0.11 renames the packet-switch block PSW; PKT stays the module ID of 44). Consumed by API (41), MGT (42), SCE (43), HIF (12), VER (50), the host
driver, the device emulator (DEMU) and the RTL register block. Last updated 2026-12-04.

Change log: v0.2 (2026-12-04) adopts the binding document conventions (header, `[MUST]` requirement markup, no ID reuse),
the capacity defaults `N_SOCKETS` = 8 and `N_TLS_SESSIONS` = 4 (Scott via Project Lead), canonical `FEAT_*` tags,
IFC v0.8 (latency classes, ungated IF-20 trace, test-mode gating), the strict machine-readable table grammar (Section 4.1),
the build-configuration registers `CAP_FEAT` / `CAP_BUILD`, drop-reason counters and test-mode error-injection registers
(Section 4.5), SNAPSHOT_GET and the TRACE_CONFIG lossless option. EN-REG-109 is deleted (superseded by EN-REG-126).
v0.3 (2026-12-04): ARCH/IFC v0.9 tags (`FEAT_FEC`, `FEAT_PFC`, `FEAT_DHCP6`, `FEAT_SNTP`, `FEAT_CHACHA`, `FEAT_CUBIC` in
`CAP_FEAT`; `CAP0.SNTP`/`CAP0.DHCPV6` mirror their tags); the L2 packet path added to v1 by Scott (Section 4.6: L2 control,
steering, offloads, packet rings, ring doorbells, `INT_STATUS.L2`; driver contract in PKT 44). EN-REG-116 is deleted
(superseded by EN-REG-131).
v0.4 (2026-12-04): Project Lead decisions applied with SEC 31 v0.2 and TLS 30 v0.2: TLS 1.3 only (`CAP_FEAT` bit 3
reads 0), hybrid post-quantum groups and CRY capabilities in the new `CAP_CRY`; SEC ownership and test-mode opcodes
0x30-0x33 with `SEC_STATUS.OWNER_STATE`/`TM_ENTRIES`; L2 path split into privileged `L2_ADMIN` commands (0x90-0x98,
`ADMIN_LOCK.L2_LOCK`) and driver registers (SEC OI-SEC-31); the v0.3 steering registers are withdrawn (0x0740-0x075F
reserved). EN-REG-133 and EN-REG-135 are deleted (superseded by EN-REG-138 and EN-REG-139). Firmware images are
signed, not encrypted: no FWUP command carries a decryption key or IV (unchanged; confirmed against SEC 31 Section 10).
v0.4 update (SEC/TLS v0.2.1 feedback): 0-RTT not in v1 (`CAP0.EARLY_DATA`, SEND/RECV `TLS_EARLY` bits and the
SOCK_ZC_RX `TLS_EARLY` bit reserved); TIME_SET source codes 2-4 and 0xFF (SEC OI-SEC-15); OI-REG-07 and OI-REG-09 closed.
v0.5 (2026-12-04): reconciliation with HIF 12 v0.4 Section 11 and ARCH/IFC v0.10/v0.11 (Project Lead rulings 2026-12-04:
HIF 12 owns descriptor and ring formats, REG owns register layout and command protocol; PKT 44 is the complete driver
contract). The L2 ring registers (0x0A00) are withdrawn and replaced by the per-queue register blocks at 0x4000 (up to 16 TX +
16 RX queues, completion rings), doorbells at 0x1200/0x1204 and completion-head doorbells at 0x1300/0x1304, RX buffer >= 2048 B;
`L2_INT_*` split per queue direction; per-link records (`CAP_LINK`, `LINK*` at 0x0C00, EN-ARCH-037); SEPARATE and SHARED
steering modes (ARCH 5.6) with new L2_ADMIN parameters 11-19, the 48-byte rule record and the EtherType policy list;
offload capability and enable bits for `FEAT_TSO`/`FEAT_RSS`/`FEAT_LRO` (Table 4.13, OI-VER-31); `CAP_FEAT` bits 15-22
(`FEAT_PKT_SPI`, `FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO`, `FEAT_WIFI`, `FEAT_NTS`, `FEAT_ROUGHTIME`, `FEAT_PQ_SIG`); `FEAT_TLS12` is
deleted in ARCH (bit 3 stays 0); drop reasons 52-62 for the host path; read side effects stated per register (TF-REG-05).
EN-REG-146 to EN-REG-154 are new; every requirement now carries a `*Verify:*` line (VER 50 Section 16.2).
v0.6.1 (2026-12-04): Section 10.9 `LinkRecord` gains `max_mtu`, `n_ucast_addr` and `mcast_filter`; `LINK_SET` gains operations 6 UCAST_LIST and 7 MCAST_FILTER and the `SET_MTU` range (MGT 42 Section 4.11, EN-MGT-039); the record is 64 bytes again (the field list summed to 60).
v0.6 (2026-12-04): upstream batch folded in. ARCH/IFC v0.11 and v0.12: `CAP_FEAT` bits 0-25 recorded (bit 23 `FEAT_EXT_PSK` on, bit 24
`FEAT_PTP` reserved 0, bit 25 `FEAT_SHARED_MAC` off by default), `CAP0.PSK` mirrors `FEAT_EXT_PSK`; drop summary rows 6, 26, 39 and 51-55
per IFC Section 3.12 (the v0.5 rows 52-62 are replaced); IF-13 v0.2 two-instance routing by opcode range (Section 1.2, closes OI-REG-08);
READY sub-states accepted (OI-REG-04 closed); per-link records extended with the external-PHY identifier and status registers (PDL-10) and the
link-independent opcodes 0x34-0x37 (`LINK_GET`, `LINK_SET`, `PHY_MDIO`, `PHY_CTRL`); pool names `PKT_RX`/`PKT_TX`. SEC v0.3.3: SHARED mode is
available only with `FEAT_SHARED_MAC`, link-down changes, unmatched traffic DROP, sticky `ADMIN_LOCK.SHARED_MAC_OFF` (EN-SEC-238, 240, 243); egress
drops complete with the single status class `PERMISSION` (EN-SEC-232, closes OI-PKT-05 from the REG side); ownership opcode gates and hybrid
token lengths (EN-SEC-230, 231: OI-REG-25 and OI-REG-26 closed, `KEEP_DATA` reserved, CLAIM only in `OWNER_STATE` = UNLOCKED, `SEC_TM_ENTER`
also needs lifecycle TEST, `SEC_TM_EXIT` unprivileged and never blocked). Consistency report CR-35 to CR-37, CR-40, CR-43 closed (MISS_ACT fixed DROP, SHARED gated on `FEAT_SHARED_MAC` with the sticky lock, `CAP_FEAT` bits 23-25, drop rows 51-55 with 0x1018 in row 52, refreshed OIs, no normative words outside requirements), requirement markup per PROJECT.md (feature tags such as `[FEAT_L2PT]`). EN-REG-155 to EN-REG-167 are new (Protocol Stack handoff OI-L3-25: one SHARED_MAC parameter, SHARED_IP, SHARED_ADDR_MASTER, SHARED_ECHO as L2_ADMIN parameters 21-23, `L2_PORT_RESERVE` opcode 0x99, `NUM_RULES` = `N_STEER` >= 32, `ALLOW_DEV_TO_HOST` reserved); OI-REG-04, 08, 17, 20, 25, 26 and 27 closed.

This document is **specification only**; it contains no source code. MUST, MUST NOT, SHOULD, SHOULD NOT and MAY
are used as in RFC 2119 / RFC 8174. Every MUST carries an ID `EN-REG-NNN`. Byte = 8 bits; **registers and all
command/completion/descriptor fields are little-endian** (they are host-interface structures, not network fields)
except fields explicitly marked **BE**, which carry network-order values (IP addresses, ports) and are big-endian;
sizes are in bytes unless stated; bit numbering LSB = bit 0. `[a:b]` denotes bits a down to b inclusive.

---

## 1. Scope

REG defines everything a host driver, a device emulator (DEMU) or an RTL register block needs to talk to the device
at the register and command level, identically over PCIe and SPI/QSPI:

1. The host-visible **address space** (one 64 KiB window) and how it maps onto a PCIe BAR and onto SPI/QSPI register
   transactions (Section 3).
2. The **register map**: every register's offset, width, access type, reset value, side effects and bit fields
   (Section 4). Section 4.2 and 4.3 are the machine-readable source of truth (EN-VER-012).
3. The **bootstrap mailbox** protocol (Section 6), a single-slot register-resident command channel usable before queues
   exist and during recovery.
4. The **submission/completion queue protocol** (Section 7): queue memory layout, doorbells, phase tags, ordering,
   flow control, interrupts and the per-command state machine.
5. The **command descriptor (SQE)** and **completion entry (CQE)** layouts byte by byte, common structures, the shared
   **opcode table**, per-opcode parameter layouts, the shared **status code table** and the shared **event code table**
   (Sections 8-12). API (41) and MGT (42) reference these tables and do not redefine them.
6. The **device state machine** as seen through registers (Section 5).

Out of scope here: PCIe link/TLP behaviour, SPI frame format, CRC and pin timing (HIF 12); the semantics of socket
operations (API 41); configuration keys, counter definitions, log formats and recovery procedures (MGT 42);
cryptographic content of credentials and firmware images (TLS 30, SEC 31).

### 1.1 Naming coordination with HIF and ARCH

ARCH assigns the queue manager, DMA and doorbell hardware to HIF (IF-13 `hif_sce`) and the register file and mailbox to
REG (IF-14 `hif_reg`); X-02 says command formats are REG's. This draft therefore uses these names, which HIF is asked to
adopt (OI-REG-01):

| Term | Meaning |
|---|---|
| SQ | Submission queue: host-to-device ring of 64-byte SQEs. SQ 0 is the admin SQ (ASQ). |
| CQ | Completion queue: device-to-host ring of 32-byte CQEs. CQ 0 is the admin CQ (ACQ). |
| SQE | Submission queue entry (command descriptor), Section 8.1. |
| CQE | Completion queue entry (command completion or unsolicited event), Section 8.2. |
| Queue pair | One I/O SQ plus the CQ it completes to. ARCH parameter `N_HQ` counts I/O queue pairs. |
| Event CQ | A CQ created with `EVENTS=1`; receives unsolicited event CQEs (Section 11). |
| Mailbox | The register-resident single-slot command channel (Section 6). |
| Doorbell | A register write that publishes a new SQ tail or CQ head (Section 4.4). |
| HOST location | Ring or buffer resides in host memory and is accessed by device DMA (PCIe only). |
| DEV location | Ring or buffer resides in device memory and is accessed by the host through the device-memory window (both variants; mandatory for SPI/QSPI). |

ARCH's "socket data rings" (5.2/5.3) are realized in this draft as SEND/RECV commands on I/O SQs with data buffers
referenced by the SQE (Section 10.4). This keeps one command model for PCIe and SPI (ARCH D-08). OI-REG-02 asks HIF to
confirm or to propose dedicated per-socket data rings.

### 1.2 Command routing inside the device

IFC IF-13 `hif_sce` v0.2 has two instances (EN-REG-161): instance 0 connects HIF to SCE (socket I/O queues and the socket and
data-path opcodes of the admin queue), instance 1 connects HIF to REG and MGT (management, credential, firmware, debug,
link and L2 command opcodes of the admin queue, with completions and async events returning to host CQs). HIF steers each fetched SQE by opcode range
(Table 9.3): 0x40-0x8F and 0xA0-0xBF to instance 0; 0x00-0x3F, 0x90-0x9F and 0xC0-0xFF to instance 1. REG dispatches instance-1
commands to MGT over IF-15 exactly as for the mailbox (which always goes to REG and MGT) and returns the completion through HIF. Management events (Section 12)
reach the host the same way: MGT raises IF-15 `async_event`, REG formats the event CQE and HIF posts it to the selected event CQ.
The L2 packet queues are not IF-13; they are HIF queues described in Section 4.6.4 that reach the packet switch over IF-25.

Capacity parameters used throughout REG, API, MGT and SCE: `N_SOCKETS` (host-visible socket handles, default 8) and
`N_TLS_SESSIONS` (concurrent TLS sessions, default 4). Both are build-time parameters (charter Document conventions,
Scott via Project Lead 2026-12-04) and are reported to the host in `CAP2` and IDENTIFY page 1; no host or test may assume
the defaults (Section 4.5). ARCH 2 / 7.5 still list 64 / 32 (OI-REG-21); TLS 30 Section 16 assumes 64 sessions (OI-REG-09).

---

## 2. Conventions

### 2.1 Access types

| Code | Meaning |
|---|---|
| RO | Read-only. Writes are ignored and have no side effect. |
| RW | Read/write. Reads return the last value written (subject to field reset). |
| WO | Write-only. Reads return 0 unless the register entry states otherwise. |
| W1C | Write 1 to clear. Writing 0 has no effect. Reads return the current state. |
| W1S | Write 1 to set. Writing 0 has no effect. |
| DB | Doorbell. A write publishes a queue index and triggers device processing; a read returns the device-side index defined in the register entry and has no side effect. |
| RSVD | Reserved. Reads return 0; host writes 0 (Section 2.1 requirements). |
| -S suffix | Sticky: the field keeps its value across function reset (R2) and device warm reset (R3); cleared only by POR or an explicit clear. Example: `RO-S`. |

Reset value codes: a hex value; `IMPL` (implementation constant, documented in the device datasheet and reported by
IDENTIFY); `STRAP` (latched from pins at POR); `FW` (written by firmware during BOOT; 0 until then); `X` (undefined).

- **EN-REG-001** [MUST] The host MUST write 0 to every RSVD bit and to every reserved byte of an SQE, and the device MUST return 0 on reads of every RSVD bit. *Verify:* T at DEMU/HDRV: write non-zero RSVD bits through a fuzzing driver; reads of every RSVD bit return 0; the reference driver sets reserved SQE bytes to 0 (checked by I of driver source).
- **EN-REG-002** [MUST] The device MUST ignore (not act on) the value written to RSVD bits of a register, and MUST reject an SQE whose reserved bytes or reserved flag bits are non-zero with status `INVALID_FIELD`. *Verify:* T at HDRV: write ones to every RSVD register bit, state unchanged; submit SQEs with each reserved byte or flag bit set, each completes with `INVALID_FIELD` and no side effect.
- **EN-REG-003** [MUST] All registers MUST be 32 bits wide and 32-bit aligned. A 64-bit quantity MUST be split into `_LO` (bits 31:0) at offset N and `_HI` (bits 63:32) at offset N+4. *Verify:* I of Tables 4.2 and 4.3 (width 32, offset mod 4 = 0, `_LO`/`_HI` pairs) and T at DEMU: read every register at its offset and across the pair.
- **EN-REG-004** [MUST] `UPTIME_LO` (latching its upper half into `UPTIME_HI`, Section 4.3) is the only register whose read has a side effect; every other register read, including W1C status and cause registers, `DROP_CNT[r]`, `L2_xXQ_HEAD`/`CPL`, the L2 doorbell read-back and the mailbox and CQ memory, MUST leave all device state unchanged, and clearing happens only on a write. Rationale: an SPI host needs to be able to retry a read after a transport CRC error. *Verify:* T at HDRV/DEMU: read every register of Table 4.2 twice with a state dump between; only the `UPTIME_HI` latch differs.
- **EN-REG-005** [MUST] The device MUST complete a 32-bit register access as a single atomic operation: a host read MUST NOT observe a partially updated register, and a write MUST take effect for all bits at once. *Verify:* T at HDRV/FI: a host write loop of alternating patterns against a concurrent read loop for each register type; no read returns a mix of old and new bits.
- **EN-REG-006** [MUST] A read of an unimplemented offset inside the 64 KiB window MUST return 0 and a write to it MUST be ignored without error; neither MUST disturb device state. *Verify:* T at HDRV/DEMU: read and write every unimplemented offset of the 64 KiB window; reads return 0, writes are ignored, a before/after register dump is identical.

### 2.2 Requirement testability

Every requirement in this file names an observable at the register, SQE/CQE or interrupt level so that DEMU and TB-REG
can check it (VER 50 Section 5.4). Timing bounds are expressed as capability fields (CAP3, CAP4) so the harness reads
them from the device instead of hard-coding them.

---

## 3. Address space

### 3.1 Layout

The device exposes one 64 KiB host address window (`REGWIN`).

| Range | Size | Block | Contents | Variant |
|---|---|---|---|---|
| 0x0000-0x00FF | 256 | ID | Identification, version, capabilities | Both |
| 0x0100-0x01FF | 256 | CTRL | Global control, status, reset, heartbeat, watchdog, scratch, uptime | Both |
| 0x0200-0x02FF | 256 | INT | Interrupt status, mask, mode, per-CQ status | Both |
| 0x0300-0x03FF | 256 | MBOX | Bootstrap mailbox | Both |
| 0x0400-0x04FF | 256 | AQ | Admin queue configuration | Both |
| 0x0500-0x05FF | 256 | DMEM | Device-memory window control and region descriptors | Both |
| 0x0600-0x06FF | 256 | HLTH | Firmware status, fatal error capture, health | Both |
| 0x0700-0x07FF | 256 | L2 | L2 packet path driver registers: control, status, offloads, interrupts, limits, multicast hash (Section 4.6); privileged configuration is by `L2_ADMIN` commands; `CAP_LINK` is at 0x07C in the ID block | `FEAT_L2PT` |
| 0x0800-0x08FF | 256 | DROP | Drop-reason counters (Section 4.5) | Both |
| 0x0900-0x09FF | 256 | DIAG | Drop-counter control and test-mode error injection (Section 4.5) | Both |
| 0x0A00-0x0BFF | 512 | - | Reserved (v0.4 L2 ring registers, withdrawn in v0.5; not reused) | - |
| 0x0C00-0x0CFF | 256 | LINK | Per-link records, link n at 0xC00 + 32n, up to 4 links (Section 4.6, EN-REG-152) | Both |
| 0x0D00-0x0FFF | 768 | - | Reserved | - |
| 0x1000-0x11FF | 512 | DB | Doorbells, 64 queue ids x 8 bytes | Both |
| 0x1200-0x127F | 128 | DB-L2 | L2 descriptor ring doorbells, 16 TX (0x1200 + 8q) and 16 RX (0x1204 + 8q) queues (part of the doorbell page) | `FEAT_L2PT` |
| 0x1280-0x12FF | 128 | - | Reserved | - |
| 0x1300-0x137F | 128 | DB-L2C | L2 completion-head doorbells, 16 TX (0x1300 + 8q) and 16 RX (0x1304 + 8q) queues | `FEAT_L2PT` |
| 0x1380-0x1FFF | 3200 | - | Reserved | - |
| 0x2000-0x2FFF | 4096 | MSIX | MSI-X table (PCI Local Bus / PCIe Base spec format) | `FEAT_PCIE` |
| 0x3000-0x3FFF | 4096 | PBA | MSI-X pending bit array | `FEAT_PCIE` |
| 0x4000-0x47FF | 2048 | L2Q | L2 queue registers: TX queue q at 0x4000 + 64q, RX queue q at 0x4400 + 64q (Section 4.6.4) | `FEAT_L2PT` |
| 0x4800-0x4FFF | 2048 | L2RSS | RSS indirection table (0x4800) and key (0x4880) | `FEAT_L2PT` |
| 0x5000-0x7FFF | 12288 | - | Reserved | - |
| 0x8000-0xFFFF | 32768 | WIN | Device-memory window (pages device memory selected by `DMW_BASE`) | Both (size per CAP6) |

- **EN-REG-007** [MUST] The register window MUST occupy exactly 64 KiB with the layout above on every host-interface variant; register offsets MUST be identical on PCIe and SPI/QSPI. *Verify:* I of the RTL address decode and T at HDRV/DEMU: the register map test passes with identical offsets on PCIe and SPI/QSPI builds.
- **EN-REG-008** [MUST] The doorbell block MUST start on a 4 KiB boundary (0x1000) and contain no register other than doorbells, so that a PCIe host can map it separately (for example write-combining off, user-space mapping). *Verify:* I of the address map (0x1000 boundary, only DB rows in 0x1000-0x1FFF) and T at DEMU: map the page separately and exercise every doorbell.

### 3.2 PCIe mapping (`FEAT_PCIE`)

- **EN-REG-009** [MUST] On PCIe the register window MUST be exposed as BAR0, a 64-bit non-prefetchable memory BAR of 64 KiB; offset 0 of BAR0 is offset 0x0000 of `REGWIN`. *Verify:* T at HDRV (PCIe): configuration-space read shows BAR0 as 64-bit non-prefetchable memory of 64 KiB; `DEV_MAGIC` reads at BAR0 offset 0.
- **EN-REG-010** [MUST] On PCIe the device MUST accept 32-bit aligned 4-byte memory reads and writes to all registers. It MUST accept larger aligned reads and writes only within the MBOX SQE/CQE ranges, the doorbell block and the WIN range; behaviour of other access sizes is defined by HIF (12) (OI-REG-03). *Verify:* T at HDRV (PCIe): 1, 2, 3 and 8 byte accesses to registers (only 4 byte aligned accepted) and larger aligned bursts to MBOX, doorbells and WIN as listed.
- **EN-REG-011** [MUST] The MSI-X table and PBA MUST follow the PCIe Base Specification layout, with at least `CAP1.MAX_VECTORS` entries. *Verify:* T at HDRV (PCIe): MSI-X table and PBA read back layout and entry count >= `CAP1.MAX_VECTORS`; I of the PCIe capability list.
- On PCIe, rings and data buffers are normally in host memory (HOST location); DEV location can be used on PCIe if CAP6.DMEM_WINDOW_KIB is non-zero.

### 3.3 SPI/QSPI mapping (`FEAT_QSPI`)

SPI/QSPI framing (command byte, address phase, dummy cycles, CRC, chip-select rules, IRQ pin electricals) is owned by
HIF (12). REG assumes the following minimum transport contract (A-REG-01, OI-REG-03):

| Assumed SPI transport property | Value |
|---|---|
| Address phase | 16-bit byte offset into `REGWIN` (bits 15:0) |
| Data unit | 32-bit words, little-endian byte order on the wire (byte at offset N first) |
| Bursts | Auto-incrementing burst reads and writes of N words, N >= 1; a burst does not cross from one 256-byte block of Section 3.1 into another except inside WIN |
| Integrity | Every frame CRC-protected; a CRC failure on a write means the write is discarded by the device; on a read the host retries |
| Interrupt | One IRQ output pin, polarity/mode per `IRQ_PIN_CTRL` |

- **EN-REG-012** [MUST] On SPI/QSPI all rings and all data buffers referenced by SQEs MUST be in DEV location; the device MUST reject an SQE or queue-creation request that specifies HOST location with status `BUFFER_ERROR` (SQE) or `QUEUE_ADDR_INVALID` (queue creation). *Verify:* T at HDRV (SPI/QSPI): create a queue and submit an SQE with HOST location; `QUEUE_ADDR_INVALID` and `BUFFER_ERROR` respectively; same for an L2 queue.
- **EN-REG-013** [MUST] On SPI/QSPI the device MUST implement the WIN range with at least 16 KiB (CAP6.DMEM_WINDOW_KIB >= 16). *Verify:* T at HDRV (SPI/QSPI): read `CAP6.DMEM_WINDOW_KIB` >= 16 and write/read back 16 KiB through WIN.
- **EN-REG-014** [MUST] The host MUST verify `ENDIAN_PATTERN` reads as 0x12345678 before any other access is trusted; any other value means a transport or byte-order fault (MGT 42 Section 3). *Verify:* T at HDRV: read `ENDIAN_PATTERN` on each transport (and with an injected byte-swap) and check the driver refuses to continue on any other value.

### 3.4 Device memory window

`WIN` (0x8000 + o) aliases device memory address `DMW_BASE + o` for 0 <= o < CAP6.DMEM_WINDOW_KIB x 1024. Device
memory regions that the host may touch are described by the DMEM block (Section 4.3): a **queue region** for DEV-located
rings and a **staging region** for DEV-located buffers. The host allocates within these regions; the device never
allocates from them (A-REG-02).

- **EN-REG-015** [MUST] Host accesses through WIN outside the queue region and staging region MUST be ignored on write and return 0 on read, and the device MUST count each such access (MGT counter `hif.win_violation`). *Verify:* T at HDRV/FI: access WIN outside the queue and staging regions; writes ignored, reads 0, `hif.win_violation` increments once per access.
- **EN-REG-016** [MUST] `DMW_BASE` writes MUST take effect before the device accepts the next host access, so that a host write to `DMW_BASE` followed by a WIN access always hits the new page. *Verify:* T at HDRV/DEMU: back-to-back `DMW_BASE` write and WIN read with different page contents; the read always hits the new page.
- **EN-REG-017** [MUST] The device MUST guarantee that a host burst read of one 32-byte aligned CQE through WIN returns a consistent snapshot (no mix of old and new bytes) of that CQE (see Section 7.4). *Verify:* T at HDRV/FI: burst-read one CQE through WIN while the device rewrites it; every read is wholly old or wholly new.

### 3.5 IF-14 `hif_reg` - host register access (owned by REG)

IF-14 is the device-internal interface through which HIF forwards every host register transaction (PCIe BAR0 TLP
or SPI/QSPI register frame) to REG. REG owns it (IFC 01 Section 4.2).

```
interface hif_reg version 0.1 {
  id      IF-14;
  owner   REG;
  binding HW_STREAM;
  clock   clk_pcie | clk_spi -> clk_core;          // CDC inside HIF, before IF-14 (HIF owns the synchronizer)

  op reg_read (in u32 addr, in bits<4> be) -> (Status st, out u32 data) ctx hw;
  op reg_write(in u32 addr, in bits<4> be, in u32 data) -> (Status st) ctx hw;

  type RegAddr bits<16>;   // byte offset into REGWIN; addr[31:16] = 0 and addr[1:0] = 0, else ST_INVAL
}
```

| Item | Definition |
|---|---|
| Address | `addr[15:0]` = REGWIN byte offset (Section 3.1); `addr[1:0]` = 0. WIN-range accesses (0x8000-0xFFFF) are forwarded by REG to PBM/device memory via IF-16 `read`/`write` at `DMW_BASE + (addr - 0x8000)`. |
| Byte enables | `be[i]` enables byte i of the 32-bit word. Registers (0x0000-0x7FFF) require `be` = 0xF; WIN accepts any `be`. |
| Flow control | One outstanding op per host channel (credits = 1). HIF issues a new op only after the previous response. |
| Latency | `reg_read` and `reg_write` respond within 64 `clk_core` cycles (256 ns at 250 MHz) for 0x0000-0x7FFF and within 250 cycles (1 us) for WIN. This is latency class `HW_FAST` (IFC EN-IFC-017), tightened for registers, and stays well inside the PCIe completion timeout and the SPI dummy-cycle budget (OI-REG-03). |
| Status | `ST_OK`; `ST_INVAL` for `addr[1:0]` != 0, `addr[31:16]` != 0, or `be` != 0xF on a register; `ST_PERM` for a write blocked by `ADMIN_LOCK` or SEC lifecycle policy. Unimplemented offsets return `ST_OK` with data 0 (Section 2.1). HIF maps `ST_INVAL`/`ST_PERM` to PCIe UR or an SPI error status (HIF 12). |
| Side effects | Exactly those in Table 4.2, executed once per accepted `reg_write`; `reg_read` has no side effect except `UPTIME_LO`. |
| Ordering | Ops are executed in arrival order; a `reg_write` response is returned only after its side effect is visible to a subsequent `reg_read` (read-after-write coherence). |
| Reset | On R2/R3 HIF completes any outstanding op with `ST_ABORTED` (EN-IFC-021); registers in the ID block remain readable throughout (Section 4.4). |
| Observability | REG exposes counters `reg.reads`, `reg.writes`, `reg.inval`, `reg.perm` through IF-18 (EN-IFC-023). |

- **EN-REG-018** [MUST] REG MUST respond to every IF-14 op exactly once with the Status defined above, within the stated latency bound, including during BOOT and FAULT. *Verify:* T at BLK/HDRV: issue each IF-14 op in BOOT, READY, RUN and FAULT; exactly one response each, within the latency bound of IFC.
- **EN-REG-019** [MUST] A `reg_write` that is rejected with `ST_INVAL` or `ST_PERM` MUST have no side effect, and REG MUST report it on IF-19 `evt` (block REG, severity WARN, `if_id` 14) and increment the matching counter (EN-IFC-014). *Verify:* T at BLK: rejected `reg_write` (`ST_INVAL`, `ST_PERM`); registers unchanged, IF-19 WARN event with `if_id` 14 and the counter incremented.
- **EN-REG-020** [MUST] REG MUST present the HW_STREAM interface versions it implements in `HWIF_VER[n]` (Section 4.2), as required by EN-IFC-024. *Verify:* T at HDRV: read `HWIF_VER[n]` and compare with the IFC interface versions in the build manifest (EN-IFC-024).

---

## 4. Register map

### 4.1 Table schema (machine-readable)

Tables 4.2 and 4.3 are the single normative source for the register map (VER EN-VER-012, OI-VER-20). They are written
in a strict grammar so that a generator (RTL register block, DEMU model, driver header, test generator) can parse this
Markdown file directly; no separate data file exists.

Locating the tables: each table is the first Markdown table after an HTML comment marker line, exactly
`<!-- regmap:registers v1 -->` (Table 4.2) or `<!-- regmap:fields v1 -->` (Table 4.3). The table ends at the first line
that does not start with `|`. Its first line is the header (exact column names and order below), the second is the
`|---|` separator, every further line is one row. Cells are trimmed of spaces and backticks; no cell contains `|`.

Table 4.2 columns (exact order): `Offset | Name | Count | Stride | Width | Access | Reset | Variant | Feat | Side effects | Description`

| Column | Grammar | Meaning |
|---|---|---|
| Offset | `0x[0-9A-F]{3,4}` | Byte offset of instance 0 in `REGWIN`. |
| Name | `[A-Z][A-Z0-9_]*` | Register name, unique in the table. |
| Count | decimal >= 1 | Number of instances. |
| Stride | decimal | Byte distance between instances; `0` when Count = 1. Instance n is at Offset + n x Stride. |
| Width | `32` | Register width in bits (EN-REG-003). |
| Access | `RO`, `RW`, `WO`, `W1C`, `W1S`, `DB`, `RO-S`, `fields`, `EXT` | Section 2.1. `fields`: per field from Table 4.3. `EXT`: defined by an external standard named in Description (MSI-X). |
| Reset | `0x[0-9A-F]{8}`, `IMPL`, `STRAP`, `FW`, `X`, `EXT` | Reset value codes of Section 2.1. |
| Variant | `ALL`, `HOST_PCIE`, `HOST_SPI` | Active host interface for which the register exists: always; only when `HOSTIF.ACTIVE` = 0; only when `HOSTIF.ACTIVE` = 1 or 2. Elsewhere it reads 0 and ignores writes. |
| Feat | `-` or a canonical ARCH Section 2 tag | Feature tag that has to be built for the register to exist (absent: reads 0, writes ignored). |
| Side effects | free text; `None` if none | Effects of writes (and of the one side-effecting read, `UPTIME_LO`). |
| Description | free text | Purpose. |

Table 4.3 columns (exact order): `Register | Bits | Field | Access | Reset | Description`

| Column | Grammar | Meaning |
|---|---|---|
| Register | `[A-Z][A-Z0-9_]*` optionally followed by `[n]` or `[q]` | Register name from Table 4.2; the suffix means the row applies to every instance. |
| Bits | `\d+` or `\d+:\d+` (high:low) | Bit position(s), LSB = bit 0; ranges never overlap within a register. |
| Field | `[A-Z][A-Z0-9_]*` | Field name, unique within the register. |
| Access | `RO`, `RW`, `WO`, `W1C`, `W1S`, `DB`, `RO-S` | Section 2.1. |
| Reset | decimal, `0x[0-9A-F]+`, `IMPL`, `STRAP`, `FW`, `X` | Field reset value. |
| Description | free text | Encoding and meaning. |

Bits of a listed register that have no Table 4.3 row are RSVD. Rows of Table 4.2 whose Access is not `fields` and that
have no Table 4.3 row form a single field spanning bits 31:0 with the register's access and reset.

- **EN-REG-021** [MUST] The RTL register block, DEMU register model and host driver register definitions MUST be generated from or checked field-by-field against Tables 4.2 and 4.3 (offset, width, access, reset value, side effects). *Verify:* I (A) of the generation or comparison script run in CI for RTL, DEMU and driver headers; T: a deliberately wrong field is reported.
- **EN-REG-022** [MUST] Every field not listed in Table 4.3 for a listed register MUST be RSVD. *Verify:* I of Table 4.3 against every register and T at HDRV: write ones, read zeros in unlisted fields.
- **EN-REG-130** [MUST] Every row of Tables 4.2 and 4.3 MUST conform to the grammar of this section, so that a parser applying it to this file accepts both tables without error or manual edits. *Verify:* STA parse of this file on every change (VER EN-VER-012).

### 4.2 Register summary

<!-- regmap:registers v1 -->

| Offset | Name | Count | Stride | Width | Access | Reset | Variant | Feat | Side effects | Description |
|---|---|---|---|---|---|---|---|---|---|---|
| 0x000 | DEV_MAGIC | 1 | 0 | 32 | RO | 0x45485445 | ALL | - | None | Bytes "ETHE" in address order. Host probe signature. |
| 0x004 | DEV_ID | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Vendor and device identifiers. |
| 0x008 | HW_REV | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Silicon revision. |
| 0x00C | SPEC_VER | 1 | 0 | 32 | RO | 0x00000002 | ALL | - | None | Version of this REG specification implemented (major 0, minor 2). |
| 0x010 | FW_VER | 1 | 0 | 32 | RO | FW | ALL | - | None | Running firmware version; 0 until STATE >= READY. |
| 0x014 | FW_BUILD_ID | 1 | 0 | 32 | RO | FW | ALL | - | None | Firmware build identifier (opaque). |
| 0x018 | SERIAL_LO | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Device serial number bits 31:0. |
| 0x01C | SERIAL_HI | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Device serial number bits 63:32. |
| 0x020 | MAC_ADDR_LO | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Factory MAC address octets 0-3. |
| 0x024 | MAC_ADDR_HI | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Factory MAC address octets 4-5. |
| 0x028 | HOSTIF | 1 | 0 | 32 | RO | STRAP | ALL | - | None | Active host interface and build presence. |
| 0x030 | ENDIAN_PATTERN | 1 | 0 | 32 | RO | 0x12345678 | ALL | - | None | Byte-order and transport sanity pattern. |
| 0x040 | CAP0 | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Protocol and implementation capability bits (feature tags are in CAP_FEAT). |
| 0x044 | CAP1 | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Queue and interrupt limits. |
| 0x048 | CAP2 | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Socket and TLS session build parameters. |
| 0x04C | CAP3 | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Command and boot timing bounds. |
| 0x050 | CAP4 | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Transfer limits and reset timing bound. |
| 0x054 | CAP5 | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Credential object limits. |
| 0x058 | CAP6 | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Memory sizes. |
| 0x05C | CAP7 | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Miscellaneous limits. |
| 0x060 | HWIF_VER | 4 | 4 | 32 | RO | IMPL | ALL | - | None | HW_STREAM interface versions (EN-IFC-024); entry n at 0x060 + 4n; unused entries read 0. |
| 0x070 | CAP_FEAT | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Built feature tags, one bit per canonical ARCH Section 2 tag (Section 4.5). |
| 0x074 | CAP_BUILD | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Numeric build parameters other than those in CAP2 and CAP6 (Section 4.5). |
| 0x078 | CAP_CRY | 1 | 0 | 32 | RO | IMPL | ALL | - | None | Cryptographic and TLS key-exchange capabilities (SEC 31 EN-SEC-139, TLS 30 Section 3.3). |
| 0x07C | CAP_LINK | 1 | 0 | 32 | fields | IMPL | ALL | - | None | Number and types of link instances (ARCH EN-ARCH-028, EN-ARCH-037). |
| 0x100 | DEV_CTRL | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | ENABLE 0->1 starts queue enable; ENABLE 1->0 performs a function reset (R2) | Global control. |
| 0x104 | DEV_STATUS | 1 | 0 | 32 | RO | 0x00000000 | ALL | - | None (changes of STATE set INT_STATUS.STATE_CHANGE) | Global status and device state. |
| 0x108 | RESET_CTRL | 1 | 0 | 32 | WO | 0x00000000 | ALL | - | Write with valid KEY and LEVEL triggers the reset level; read returns 0 | Host-initiated reset. |
| 0x10C | RESET_STATUS | 1 | 0 | 32 | fields | 0x00000000 | ALL | - | RESET_DONE set at end of any reset sets INT_STATUS.RESET_DONE | Last reset level, cause, completion. Sticky except as noted. |
| 0x110 | HOST_HEARTBEAT | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | Any write restarts the host watchdog timer | Host liveness heartbeat. |
| 0x114 | DEV_HEARTBEAT | 1 | 0 | 32 | RO | 0x00000000 | ALL | - | None | Firmware liveness counter. |
| 0x118 | HOST_WDT_CTRL | 1 | 0 | 32 | fields | 0x00000000 | ALL | - | Writing TIMEOUT restarts the host watchdog; expiry performs ACTION | Host watchdog control. |
| 0x11C | SCRATCH0 | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | None | Host scratch; no device meaning. |
| 0x120 | SCRATCH1 | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | None | Host scratch; no device meaning. |
| 0x124 | UPTIME_LO | 1 | 0 | 32 | RO | 0x00000000 | ALL | - | Read latches the current UPTIME bits 63:32 into UPTIME_HI | Milliseconds since last R3/POR, bits 31:0. |
| 0x128 | UPTIME_HI | 1 | 0 | 32 | RO | 0x00000000 | ALL | - | None (returns value latched by last UPTIME_LO read) | Milliseconds since last R3/POR, bits 63:32. |
| 0x12C | IRQ_PIN_CTRL | 1 | 0 | 32 | RW | 0x00000000 | HOST_SPI | FEAT_QSPI | Takes effect on the IRQ pin within 1 us | IRQ pin polarity and mode. |
| 0x200 | INT_STATUS | 1 | 0 | 32 | fields | 0x00000000 | ALL | - | W1C bits clear the latched cause; IRQ deasserts when no unmasked cause remains | Interrupt cause (latched). |
| 0x204 | INT_MASK | 1 | 0 | 32 | RW | 0x000003FF | ALL | - | Unmasking a pending cause asserts the interrupt | Interrupt mask (1 = masked). |
| 0x208 | INT_MASK_SET | 1 | 0 | 32 | W1S | 0x00000000 | ALL | - | Sets INT_MASK bits; read returns INT_MASK | Atomic mask set. |
| 0x20C | INT_MASK_CLR | 1 | 0 | 32 | W1C | 0x00000000 | ALL | - | Clears INT_MASK bits; read returns INT_MASK | Atomic mask clear (enable). |
| 0x210 | INT_RAW | 1 | 0 | 32 | RO | 0x00000000 | ALL | - | None | INT_STATUS before masking (same bits). |
| 0x214 | INT_TEST | 1 | 0 | 32 | WO | 0x00000000 | ALL | - | Writing 1 to a bit sets the same INT_STATUS bit (except bit 1) | Interrupt self-test for harness and driver probe; a class-CTRL diagnostic that works in every lifecycle state and is independent of the ARCH test mode (TF-REG-06). |
| 0x218 | INT_MODE | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | Writable only while DEV_CTRL.ENABLE = 0 | Interrupt delivery mode, misc vector. |
| 0x220 | CQ_INT_STATUS0 | 1 | 0 | 32 | W1C | 0x00000000 | ALL | - | W1C re-sets the bit at once if the CQ still holds unconsumed entries | Per-CQ interrupt pending, CQ 0-31. |
| 0x224 | CQ_INT_STATUS1 | 1 | 0 | 32 | W1C | 0x00000000 | ALL | - | As CQ_INT_STATUS0 | Per-CQ interrupt pending, CQ 32-63. |
| 0x228 | CQ_INT_MASK0 | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | None | Per-CQ interrupt mask, CQ 0-31 (1 = masked). |
| 0x22C | CQ_INT_MASK1 | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | None | Per-CQ interrupt mask, CQ 32-63. |
| 0x300 | MBOX_SQE | 16 | 4 | 32 | RW | 0x00000000 | ALL | - | Writes ignored while MBOX_CTRL.BUSY = 1 (sets MBOX_CTRL.ERR) | Mailbox command, 64 bytes; word n at 0x300 + 4n; SQE layout Section 8.1. |
| 0x340 | MBOX_CQE | 8 | 4 | 32 | RO | 0x00000000 | ALL | - | None | Mailbox completion, 32 bytes; word n at 0x340 + 4n; CQE layout Section 8.2. |
| 0x360 | MBOX_CTRL | 1 | 0 | 32 | fields | 0x00000000 | ALL | - | GO write starts command execution (doorbell); DONE/ERR are W1C | Mailbox control and status. |
| 0x364 | MBOX_BUF_ADDR | 1 | 0 | 32 | RO | FW | ALL | - | None | Device address of the mailbox staging buffer (in the staging region). |
| 0x368 | MBOX_BUF_SIZE | 1 | 0 | 32 | RO | FW | ALL | - | None | Size of the mailbox staging buffer, >= 4096. |
| 0x400 | ASQ_BASE_LO | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | Writes ignored while DEV_CTRL.ENABLE = 1 | Admin SQ base address bits 31:0 (64-byte aligned). |
| 0x404 | ASQ_BASE_HI | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | As ASQ_BASE_LO | Admin SQ base address bits 63:32 (0 for DEV location). |
| 0x408 | ACQ_BASE_LO | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | As ASQ_BASE_LO | Admin CQ base address bits 31:0 (64-byte aligned). |
| 0x40C | ACQ_BASE_HI | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | As ASQ_BASE_LO | Admin CQ base address bits 63:32. |
| 0x410 | AQ_ATTR | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | As ASQ_BASE_LO | Admin queue sizes, locations, interrupt enable. |
| 0x414 | AQ_VECTOR | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | As ASQ_BASE_LO | Admin CQ interrupt vector and coalescing. |
| 0x500 | DMW_BASE | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | Write re-maps the WIN range before the next host access | Device-memory window base. |
| 0x504 | DMEM_Q_BASE | 1 | 0 | 32 | RO | FW | ALL | - | None | Device address of the queue region (64-byte aligned). |
| 0x508 | DMEM_Q_SIZE | 1 | 0 | 32 | RO | FW | ALL | - | None | Size of the queue region in bytes. |
| 0x50C | DMEM_STAGE_BASE | 1 | 0 | 32 | RO | FW | ALL | - | None | Device address of the staging region (64-byte aligned). |
| 0x510 | DMEM_STAGE_SIZE | 1 | 0 | 32 | RO | FW | ALL | - | None | Size of the staging region in bytes. |
| 0x600 | FW_STATUS | 1 | 0 | 32 | RO | 0x00000000 | ALL | - | None | Boot stage, firmware slots, boot error. |
| 0x604 | FATAL_CODE | 1 | 0 | 32 | RO-S | 0x00000000 | ALL | - | None | First fatal error code since last clear. |
| 0x608 | FATAL_INFO0 | 1 | 0 | 32 | RO-S | 0x00000000 | ALL | - | None | Fatal error argument 0 (code-specific). |
| 0x60C | FATAL_INFO1 | 1 | 0 | 32 | RO-S | 0x00000000 | ALL | - | None | Fatal error argument 1 (code-specific). |
| 0x610 | FATAL_CLEAR | 1 | 0 | 32 | WO | 0x00000000 | ALL | - | Write of KEY 0x0000C1EA clears FATAL_CODE/INFO0/INFO1; other values ignored | Fatal capture clear. |
| 0x614 | CRASHDUMP_STATUS | 1 | 0 | 32 | RO-S | 0x00000000 | ALL | - | None (cleared by CRASHDUMP_CLEAR command) | Firmware crash dump availability. |
| 0x618 | HEALTH_STATUS | 1 | 0 | 32 | RO | 0x00000000 | ALL | - | Rising edge of any bit sets INT_STATUS.HEALTH | Live health conditions. |
| 0x61C | TEMPERATURE | 1 | 0 | 32 | RO | 0x00000000 | ALL | - | None | Die temperature. |
| 0x620 | SEC_STATUS | 1 | 0 | 32 | RO | FW | ALL | - | None | SEC lifecycle state and lock status (SEC 31 Section 9, EN-ARCH-014). |
| 0x624 | ADMIN_LOCK | 1 | 0 | 32 | W1S | FW | ALL | - | Setting a bit is irreversible until R3 or POR, except SHARED_MAC_OFF, which is persistent (EN-REG-155); locked privilege classes are rejected with PERMISSION | Host privilege locks (SEC 31 EN-SEC-039, EN-SEC-084, EN-SEC-243). |
| 0x700 | L2_CTRL | 1 | 0 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | RX_EN / TX_EN 0->1 start the enabled queues, 1->0 stop them; writes ignored while L2_STATUS.AVAILABLE = 0 | Driver control of the host path: enables and all-multicast (Section 4.6). |
| 0x704 | L2_STATUS | 1 | 0 | 32 | fields | 0x00000040 | ALL | FEAT_L2PT | CFG_CHANGED is W1C | Host path status, including the privileged-state visibility bits of SEC EN-SEC-218 and the steering mode. |
| 0x708 | L2_MAC_LO | 1 | 0 | 32 | RO | FW | ALL | FEAT_L2PT | None | Host-path source MAC octets 0-3 (octet 0 in bits 7:0): `MAC_host` in SEPARATE mode, `MAC_dev` in SHARED mode. |
| 0x70C | L2_MAC_HI | 1 | 0 | 32 | RO | FW | ALL | FEAT_L2PT | None | Host-path source MAC octets 4-5 in bits 15:0. |
| 0x710 | L2_MTU | 1 | 0 | 32 | fields | FW | ALL | FEAT_L2PT | None | L2 path MTU and maximum frame size (L2_ADMIN parameter 10; MGT key l2.mtu). |
| 0x714 | L2_OFFLOAD_CAP | 1 | 0 | 32 | fields | IMPL | ALL | FEAT_L2PT | None | Offloads the build implements for the host path (Table 4.13). |
| 0x718 | L2_OFFLOAD_EN | 1 | 0 | 32 | fields | 0x00000400 | ALL | FEAT_L2PT | RX-side bits (0, 1, 6, 7, 9) writable only while L2_CTRL.RX_EN = 0; TX-side bits apply to frames posted after the write | Offloads the driver has enabled (Table 4.13); bits whose capability is 0 read 0. |
| 0x71C | L2_RING_CAP | 1 | 0 | 32 | fields | IMPL | ALL | FEAT_L2PT | None | Queue, ring and rule limits. |
| 0x720 | L2_INT_TXQ | 1 | 0 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | W1C bits clear the cause; a bit re-sets at once while completions remain unserviced and moderation allows | TX queue completion causes, bit q = TX queue q (moderated by L2_TXQ_ITR[q]). |
| 0x724 | L2_INT_RXQ | 1 | 0 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | W1C bits clear the cause; a bit re-sets at once while completions remain unserviced and moderation allows | RX queue completion causes, bit q = RX queue q (moderated by L2_RXQ_ITR[q]). |
| 0x728 | L2_INT_MISC | 1 | 0 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | W1C bits clear the cause | Queue error, link change and configuration-change causes. |
| 0x72C | L2_INT_MASK_TXQ | 1 | 0 | 32 | RW | 0x0000FFFF | ALL | FEAT_L2PT | Unmasking a pending cause asserts the L2 interrupt | TX queue cause mask (1 = masked), bits as L2_INT_TXQ. |
| 0x730 | L2_INT_MASK_RXQ | 1 | 0 | 32 | RW | 0x0000FFFF | ALL | FEAT_L2PT | Unmasking a pending cause asserts the L2 interrupt | RX queue cause mask (1 = masked), bits as L2_INT_RXQ. |
| 0x734 | L2_INT_MASK_MISC | 1 | 0 | 32 | RW | 0x00000007 | ALL | FEAT_L2PT | Unmasking a pending cause asserts the L2 interrupt | Miscellaneous cause mask (1 = masked), bits as L2_INT_MISC. |
| 0x738 | L2_LIMITS | 1 | 0 | 32 | fields | IMPL | ALL | FEAT_L2PT | None | Descriptor and buffer limits of the host path (HIF 12 Section 11). |
| 0x73C | L2_EPH_SHARED | 1 | 0 | 32 | fields | FW | ALL | FEAT_L2PT | None | Device ephemeral port range `XPT.EPH_SHARED_LO..HI` that the host OS excludes from its own ephemeral range whenever `SHARED_IP` or `SHARED_MAC` is 1 (ARCH EN-ARCH-033, EN-REG-154); 0 / 0 otherwise. |
| 0x760 | L2_MC_HASH | 8 | 4 | 32 | RW | 0x00000000 | ALL | FEAT_L2PT | Takes effect for frames received after the write | 256-bit host-path multicast membership hash (bit = hash of the destination MAC, MAC 11 Section 12.4); reset 0 = no group received; the all-multicast bit L2_CTRL.ALLMULTI overrides it. |
| 0x4000 | L2_TXQ_CTRL | 16 | 64 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | ENABLE 0->1 is accepted only in state CONFIGURED and resets the queue head, completion index and phase; 1->0 stops DMA within 100 us (EN-REG-139) | TX queue n at 0x4000 + 64n. Queue control. |
| 0x4004 | L2_TXQ_STATUS | 16 | 64 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | ERROR is W1C | TX queue n at 0x4004 + 64n. Queue state and error. |
| 0x4008 | L2_TXQ_HEAD | 16 | 64 | 32 | RO | 0x00000000 | ALL | FEAT_L2PT | None | TX queue n at 0x4008 + 64n. Device index of the descriptor ring: next descriptor the device will process (TX) and, for RX, next buffer it will fill; free-running 16-bit counter (HIF 12 Section 11.3). |
| 0x400C | L2_TXQ_CPL | 16 | 64 | 32 | RO | 0x00000000 | ALL | FEAT_L2PT | None | TX queue n at 0x400C + 64n. Completion ring producer index (free-running 16-bit counter): completions the device has written (HIF 12 Section 11.3). |
| 0x4010 | L2_TXQ_INFO | 16 | 64 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | Set by L2_RING_SETUP; cleared by L2_RING_TEARDOWN, R2 and R3 | TX queue n at 0x4010 + 64n. Size, location and buffer parameters from L2_RING_SETUP. |
| 0x4014 | L2_TXQ_ITR | 16 | 64 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | Takes effect at the next interrupt decision | TX queue n at 0x4014 + 64n. Interrupt moderation of the completion ring. |
| 0x4018 | L2_TXQ_VECTOR | 16 | 64 | 32 | RO | 0x000000FF | ALL | FEAT_L2PT | Set by L2_RING_SETUP | TX queue n at 0x4018 + 64n. MSI-X vector of the completion ring (bits 7:0; 0xFF = none, interrupts only through INT_STATUS.L2). |
| 0x4400 | L2_RXQ_CTRL | 16 | 64 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | ENABLE 0->1 is accepted only in state CONFIGURED and resets the queue head, completion index and phase; 1->0 stops DMA within 100 us (EN-REG-139) | RX queue n at 0x4400 + 64n. Queue control. |
| 0x4404 | L2_RXQ_STATUS | 16 | 64 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | ERROR is W1C | RX queue n at 0x4404 + 64n. Queue state and error. |
| 0x4408 | L2_RXQ_HEAD | 16 | 64 | 32 | RO | 0x00000000 | ALL | FEAT_L2PT | None | RX queue n at 0x4408 + 64n. Device index of the descriptor ring: next descriptor the device will process (RX) and, for RX, next buffer it will fill; free-running 16-bit counter (HIF 12 Section 11.3). |
| 0x440C | L2_RXQ_CPL | 16 | 64 | 32 | RO | 0x00000000 | ALL | FEAT_L2PT | None | RX queue n at 0x440C + 64n. Completion ring producer index (free-running 16-bit counter): completions the device has written (HIF 12 Section 11.3). |
| 0x4410 | L2_RXQ_INFO | 16 | 64 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | Set by L2_RING_SETUP; cleared by L2_RING_TEARDOWN, R2 and R3 | RX queue n at 0x4410 + 64n. Size, location and buffer parameters from L2_RING_SETUP. |
| 0x4414 | L2_RXQ_ITR | 16 | 64 | 32 | fields | 0x00000000 | ALL | FEAT_L2PT | Takes effect at the next interrupt decision | RX queue n at 0x4414 + 64n. Interrupt moderation of the completion ring. |
| 0x4418 | L2_RXQ_VECTOR | 16 | 64 | 32 | RO | 0x000000FF | ALL | FEAT_L2PT | Set by L2_RING_SETUP | RX queue n at 0x4418 + 64n. MSI-X vector of the completion ring (bits 7:0; 0xFF = none, interrupts only through INT_STATUS.L2). |
| 0x4800 | L2_RSS_IND | 32 | 4 | 32 | RW | 0x00000000 | ALL | FEAT_L2PT | Takes effect for frames received after the write | RSS indirection table: 128 entries of 8 bits (entry i in word i/4, bits 8*(i mod 4)+7 : 8*(i mod 4)); each entry is an RX queue index. Used only when L2_OFFLOAD_EN.RSS = 1. |
| 0x4880 | L2_RSS_KEY | 10 | 4 | 32 | RW | 0x00000000 | ALL | FEAT_L2PT | Takes effect for frames received after the write | RSS Toeplitz key, 40 bytes (byte 0 in word 0 bits 7:0). Used only when L2_OFFLOAD_EN.RSS = 1. |
| 0xC00 | LINK_INFO | 4 | 32 | 32 | fields | FW | ALL | - | None | Link n at 0xC00 + 32n (n < CAP_LINK.N_LINKS; others read 0). Type and state. |
| 0xC04 | LINK_CAPS | 4 | 32 | 32 | RO | IMPL | ALL | - | None | Link n at 0xC04 + 32n. Capability word, a copy of IF-29 `link_caps` (bit meanings are owned by ARCH/MAC and mirrored unchanged). |
| 0xC08 | LINK_SPEED | 4 | 32 | 32 | RO | FW | ALL | - | None | Link n at 0xC08 + 32n. Current speed in Mb/s (0 while the link is down). |
| 0xC0C | LINK_MTU | 4 | 32 | 32 | RO | FW | ALL | - | None | Link n at 0xC0C + 32n. Largest L3 payload the link carries, bytes. |
| 0xC10 | LINK_MAC_LO | 4 | 32 | 32 | RO | FW | ALL | - | None | Link n at 0xC10 + 32n. Station address `MAC_dev` octets 0-3. |
| 0xC14 | LINK_MAC_HI | 4 | 32 | 32 | RO | FW | ALL | - | None | Link n at 0xC14 + 32n. Station address octets 4-5 in bits 15:0. |
| 0xC18 | LINK_PHY_ID | 4 | 32 | 32 | RO | 0x00000000 | ALL | - | None | Link n at 0xC18 + 32n. External PHY identifier read after `PHY_RST_N` release (IEEE 802.3 clause 22 registers 2-3, or the clause 45 equivalent); 0 until `ID_VALID` (PDL-10, IFC IF-02 `phy_id`). |
| 0xC1C | LINK_PHY_STATUS | 4 | 32 | 32 | fields | 0x00000000 | ALL | - | PHY_IRQ and MDIO_TIMEOUT are W1C | Link n at 0xC1C + 32n. External PHY and MDIO state. |
| 0x1200 | L2_TX_DB | 16 | 8 | 32 | DB | 0x00000000 | ALL | FEAT_L2PT | Write publishes the new TX descriptor ring tail (frames posted); read returns L2_TXQ_HEAD | TX queue n at 0x1200 + 8n. |
| 0x1204 | L2_RX_DB | 16 | 8 | 32 | DB | 0x00000000 | ALL | FEAT_L2PT | Write publishes the new RX descriptor ring tail (empty buffers posted); read returns L2_RXQ_HEAD | RX queue n at 0x1204 + 8n. |
| 0x1300 | L2_TXC_DB | 16 | 8 | 32 | DB | 0x00000000 | ALL | FEAT_L2PT | Write publishes the new TX completion ring head (completions consumed); read returns the last value written | TX queue n at 0x1300 + 8n. |
| 0x1304 | L2_RXC_DB | 16 | 8 | 32 | DB | 0x00000000 | ALL | FEAT_L2PT | Write publishes the new RX completion ring head (completions consumed); read returns the last value written | RX queue n at 0x1304 + 8n. |
| 0x800 | DROP_CNT | 64 | 4 | 32 | RO | 0x00000000 | ALL | - | None | Drop counter for drop reason r at 0x800 + 4r, r = 0..63 (Table 4.7); saturating; frozen copy while DROP_CTRL.FREEZE = 1. |
| 0x900 | DROP_CTRL | 1 | 0 | 32 | fields | 0x00000000 | ALL | - | FREEZE 0->1 latches all DROP_CNT values; CLEAR zeroes all drop counters | Drop-counter freeze and clear. |
| 0x910 | ERRINJ_CTRL | 1 | 0 | 32 | fields | 0x00000000 | ALL | - | ARM arms the selected fault only while DEV_STATUS.TEST_MODE = 1, else rejected; DISARM cancels | Test-mode error-injection control (Section 4.5). |
| 0x914 | ERRINJ_PARAM0 | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | None (sampled at ARM) | Fault parameter 0 (MGT 42 Table 7.6). |
| 0x918 | ERRINJ_PARAM1 | 1 | 0 | 32 | RW | 0x00000000 | ALL | - | None (sampled at ARM) | Fault parameter 1 (MGT 42 Table 7.6). |
| 0x91C | ERRINJ_STATUS | 1 | 0 | 32 | fields | 0x00000000 | ALL | - | REJECTED is W1C | Error-injection state and firing count. |
| 0x1000 | SQ_TAIL_DB | 64 | 8 | 32 | DB | 0x00000000 | ALL | - | Write publishes new SQ tail for queue q and triggers fetch; read returns device SQ head | Queue q at 0x1000 + 8q, q = 0..63; queues >= CAP1.MAX_SQ / MAX_CQ read 0 and ignore writes. |
| 0x1004 | CQ_HEAD_DB | 64 | 8 | 32 | DB | 0x00000000 | ALL | - | Write publishes new CQ head (frees entries) for queue q; read returns device CQ tail | Queue q at 0x1004 + 8q, q = 0..63; queues >= CAP1.MAX_SQ / MAX_CQ read 0 and ignore writes. |
| 0x2000 | MSIX_TABLE | 256 | 4 | 32 | EXT | EXT | HOST_PCIE | FEAT_PCIE | Per PCIe Base Specification | MSI-X table, 16 bytes (4 words) per vector, 64 vectors maximum; entries beyond CAP1.MAX_VECTORS read 0. |
| 0x3000 | MSIX_PBA | 2 | 4 | 32 | EXT | EXT | HOST_PCIE | FEAT_PCIE | Per PCIe Base Specification | MSI-X pending bit array, 1 bit per vector. |
| 0x8000 | WIN | 8192 | 4 | 32 | RW | X | ALL | - | Accesses device memory at DMW_BASE + (offset - 0x8000) | Device-memory window; implemented size per CAP6.DMEM_WINDOW_KIB, words beyond it read 0. |

### 4.3 Field map

<!-- regmap:fields v1 -->

| Register | Bits | Field | Access | Reset | Description |
|---|---|---|---|---|---|
| DEV_ID | 15:0 | VENDOR_ID | RO | IMPL | PCI vendor ID (also reported in PCI config space on `FEAT_PCIE`). |
| DEV_ID | 31:16 | DEVICE_ID | RO | IMPL | Device ID. |
| HW_REV | 7:0 | STEPPING | RO | IMPL | Silicon stepping. |
| HW_REV | 15:8 | MINOR | RO | IMPL | Hardware minor revision. |
| HW_REV | 23:16 | MAJOR | RO | IMPL | Hardware major revision. |
| SPEC_VER | 15:0 | MINOR | RO | 0x0002 | REG spec minor version; additions only. |
| SPEC_VER | 31:16 | MAJOR | RO | 0x0000 | REG spec major version; incompatible changes. |
| FW_VER | 7:0 | PATCH | RO | FW | Firmware patch number. |
| FW_VER | 15:8 | MINOR | RO | FW | Firmware minor version. |
| FW_VER | 23:16 | MAJOR | RO | FW | Firmware major version. |
| FW_VER | 24 | DEBUG_BUILD | RO | FW | 1 = firmware built with debug features. |
| FW_VER | 25 | RECOVERY_IMAGE | RO | FW | 1 = running the recovery image (MGT 42 Section 9). |
| MAC_ADDR_LO | 7:0 | OCTET0 | RO | IMPL | First (most significant, transmitted first) MAC octet. |
| MAC_ADDR_LO | 15:8 | OCTET1 | RO | IMPL | MAC octet 1. |
| MAC_ADDR_LO | 23:16 | OCTET2 | RO | IMPL | MAC octet 2. |
| MAC_ADDR_LO | 31:24 | OCTET3 | RO | IMPL | MAC octet 3. |
| MAC_ADDR_HI | 7:0 | OCTET4 | RO | IMPL | MAC octet 4. |
| MAC_ADDR_HI | 15:8 | OCTET5 | RO | IMPL | MAC octet 5. |
| HOSTIF | 1:0 | ACTIVE | RO | STRAP | Active host interface: 0 PCIe, 1 SPI (1 lane), 2 QSPI (4 lanes), 3 reserved. Same encoding as ARCH `HOST_SEL[1:0]` (OI-ARCH-18). |
| HOSTIF | 6:4 | PHY_IF_MODE | RO | STRAP | PHY interface mode latched at POR (`IF_MODE[2:0]`, PHY 10 enumeration). |
| HOSTIF | 8 | PCIE_PRESENT | RO | IMPL | PCIe endpoint present in this build; equals CAP_FEAT.FEAT_PCIE. |
| HOSTIF | 9 | QSPI_PRESENT | RO | IMPL | SPI/QSPI target present in this build; equals CAP_FEAT.FEAT_QSPI. |
| HOSTIF | 10 | OTP_OVERRIDE | RO | STRAP | 1 = ACTIVE and PHY_IF_MODE come from the SEC OTP strap-override field, not the pins (OI-ARCH-18). |
| CAP0 | 2 | IPV6 | RO | IMPL | IPv6 supported (baseline: 1). |
| CAP0 | 3 | TLS13 | RO | 1 | TLS 1.3 supported (always 1). |
| CAP0 | 9 | INLINE | RO | IMPL | Inline SQE data (Section 8.4). |
| CAP0 | 10 | SGL | RO | IMPL | Scatter-gather buffer lists (Section 8.5). |
| CAP0 | 11 | MSIX | RO | IMPL | MSI-X supported (PCIe). |
| CAP0 | 12 | DUAL_BANK_FW | RO | IMPL | A/B firmware slots (MGT 42 Section 10). |
| CAP0 | 13 | CRASHDUMP | RO | IMPL | Crash dump capture supported. |
| CAP0 | 14 | PSK | RO | IMPL | Mirrors `CAP_FEAT.FEAT_EXT_PSK` (external PSK credentials). |
| CAP0 | 15 | EARLY_DATA | RO | 0 | Reserved: TLS 0-RTT is not in v1 (TLS 30 EN-TLS-070); reads 0. |
| CAP0 | 16 | DHCPV6 | RO | IMPL | Mirrors `CAP_FEAT.FEAT_DHCP6` (DHCPv6 client; on in v1, EN-ARCH-026). |
| CAP0 | 17 | SNTP | RO | IMPL | Mirrors `CAP_FEAT.FEAT_SNTP` (on-device SNTP client; off in v1). |
| CAP0 | 18 | PERSIST_CFG | RO | IMPL | Persistent configuration store present. |
| CAP0 | 19 | TEST_MODE_CAP | RO | IMPL | SEC-gated test mode implemented (ARCH 9.2). |
| CAP1 | 7:0 | MAX_SQ | RO | IMPL | Number of SQ ids supported including the admin SQ (>= 2, <= 64); I/O SQs = `N_HQ` (ARCH 7.5). |
| CAP1 | 15:8 | MAX_CQ | RO | IMPL | Number of CQ ids supported including the admin CQ (>= 2, <= 64). |
| CAP1 | 19:16 | MAX_QE_LOG2 | RO | IMPL | Maximum entries per queue = 2^MAX_QE_LOG2 (>= 6, <= 12). |
| CAP1 | 31:24 | MAX_VECTORS | RO | IMPL | Interrupt vectors (MSI-X entries; 1 for SPI/QSPI pin or INTx). |
| CAP2 | 15:0 | MAX_SOCKETS | RO | IMPL | `N_SOCKETS` as built: concurrent host-visible socket handles (default 8). |
| CAP2 | 31:16 | MAX_TLS_SESSIONS | RO | IMPL | `N_TLS_SESSIONS` as built: concurrent TLS sessions (default 4), 0..`N_SOCKETS`. |
| CAP3 | 15:0 | CMD_TIMEOUT_MS | RO | IMPL | Upper bound for class I commands (Section 9.1). Baseline 100. |
| CAP3 | 23:16 | EXT_CMD_TIMEOUT_S | RO | IMPL | Upper bound for class X commands, seconds. Baseline 30. |
| CAP3 | 31:24 | READY_TIMEOUT | RO | IMPL | Bound from reset deassertion to STATE = READY, units of 100 ms. Baseline 20 (2 s). Readable as soon as the bus responds. |
| CAP4 | 15:0 | MAX_INLINE | RO | IMPL | Maximum inline data bytes per SQE chain (0 if CAP0.INLINE = 0). |
| CAP4 | 20:16 | MDTS_LOG2 | RO | IMPL | Maximum data transfer per command = 2^MDTS_LOG2 bytes (>= 12). |
| CAP4 | 31:24 | RESET_TIMEOUT | RO | IMPL | Bound for R1/R2 completion, units of 100 ms. R3 uses READY_TIMEOUT. |
| CAP5 | 7:0 | MAX_CRED_SETS | RO | IMPL | Credential sets (TLS 30 Section 12), excluding CRED_ID 0. |
| CAP5 | 15:8 | MAX_TRUST_STORES | RO | IMPL | Trust stores, excluding TRUST_ID 0. |
| CAP5 | 23:16 | MAX_KEYS | RO | IMPL | Host-manageable key slots. |
| CAP5 | 31:24 | MAX_PSK | RO | IMPL | External PSK slots (0 if CAP0.PSK = 0). |
| CAP6 | 15:0 | DMEM_WINDOW_KIB | RO | IMPL | WIN size in KiB (0, or 16 or 32). |
| CAP6 | 31:16 | PKT_MEM_KIB | RO | IMPL | `PKT_MEM_SIZE` in KiB (informational). |
| CAP7 | 7:0 | MAX_SGL_ENTRIES | RO | IMPL | Maximum SGL entries per command (0 if CAP0.SGL = 0). |
| CAP7 | 15:8 | DNS_MAX_ADDRS | RO | IMPL | `L3.DNS_MAX_ADDRS`: maximum addresses returned by DNS_RESOLVE. |
| CAP7 | 23:16 | MAX_RECV_POSTED | RO | IMPL | Maximum outstanding RECV/RECVFROM commands per socket (>= 4). |
| CAP7 | 31:24 | MAX_LISTEN_BACKLOG | RO | IMPL | Maximum listen backlog. |
| HWIF_VER[n] | 7:0 | IF_ID | RO | IMPL | IFC interface number (e.g. 14 for IF-14); 0 = unused entry. |
| HWIF_VER[n] | 15:8 | MAJOR | RO | IMPL | Interface major version. |
| HWIF_VER[n] | 23:16 | MINOR | RO | IMPL | Interface minor version. |
| CAP_FEAT | 0 | FEAT_10G | RO | IMPL | `FEAT_10G` built. |
| CAP_FEAT | 1 | FEAT_PCIE | RO | IMPL | `FEAT_PCIE` built. |
| CAP_FEAT | 2 | FEAT_QSPI | RO | IMPL | `FEAT_QSPI` built. |
| CAP_FEAT | 3 | FEAT_TLS12 | RO | 0 | Retired: TLS 1.3 only in v1; ARCH v0.10 deleted the tag. The bit is permanently 0 and never reused. |
| CAP_FEAT | 4 | FEAT_TFO | RO | IMPL | `FEAT_TFO` built. |
| CAP_FEAT | 5 | FEAT_JUMBO | RO | IMPL | `FEAT_JUMBO` built. |
| CAP_FEAT | 6 | FEAT_EEE | RO | IMPL | `FEAT_EEE` built. |
| CAP_FEAT | 7 | FEAT_L2PT | RO | IMPL | `FEAT_L2PT` built: L2 packet path (Section 4.6, PKT 44); on in every build with `FEAT_PCIE`. |
| CAP_FEAT | 8 | FEAT_ZCOPY | RO | 0 | `FEAT_ZCOPY` (reserved, not in v1; reads 0). |
| CAP_FEAT | 9 | FEAT_FEC | RO | IMPL | `FEAT_FEC` built. |
| CAP_FEAT | 10 | FEAT_PFC | RO | IMPL | `FEAT_PFC` built. |
| CAP_FEAT | 11 | FEAT_DHCP6 | RO | IMPL | `FEAT_DHCP6` built (on in v1, EN-ARCH-026). |
| CAP_FEAT | 12 | FEAT_SNTP | RO | IMPL | `FEAT_SNTP` built (off in v1). |
| CAP_FEAT | 13 | FEAT_CHACHA | RO | IMPL | `FEAT_CHACHA` built. |
| CAP_FEAT | 14 | FEAT_CUBIC | RO | IMPL | `FEAT_CUBIC` built. |
| CAP_FEAT | 15 | FEAT_PKT_SPI | RO | IMPL | `FEAT_PKT_SPI` built: L2 packet path on SPI/QSPI (1 + 1 queues, DEV location). |
| CAP_FEAT | 16 | FEAT_TSO | RO | IMPL | `FEAT_TSO` built (on in v1). |
| CAP_FEAT | 17 | FEAT_RSS | RO | IMPL | `FEAT_RSS` built (on in v1). |
| CAP_FEAT | 18 | FEAT_LRO | RO | IMPL | `FEAT_LRO` built (off in v1 at run time: `L2_RXQ_CTRL.LRO_EN` resets to 0). |
| CAP_FEAT | 19 | FEAT_WIFI | RO | IMPL | `FEAT_WIFI` (reserved in v1; reads 0). |
| CAP_FEAT | 20 | FEAT_NTS | RO | IMPL | `FEAT_NTS` built. |
| CAP_FEAT | 21 | FEAT_ROUGHTIME | RO | IMPL | `FEAT_ROUGHTIME` built. |
| CAP_FEAT | 22 | FEAT_PQ_SIG | RO | IMPL | `FEAT_PQ_SIG` built. |
| CAP_FEAT | 23 | FEAT_EXT_PSK | RO | IMPL | `FEAT_EXT_PSK` built (on in v1); `CAP0.PSK` mirrors it. |
| CAP_FEAT | 24 | FEAT_PTP | RO | 0 | `FEAT_PTP` (IEEE 1588 / 802.1AS): reserved, not in v1; reads 0 (timestamp hooks exist without the tag). |
| CAP_FEAT | 25 | FEAT_SHARED_MAC | RO | IMPL | `FEAT_SHARED_MAC` built (off by default): L2_ADMIN parameter SHARED_MAC may be set to 1 (SHARED, `L2_STATUS.MODE` 2) (Section 4.6). |
| CAP_BUILD | 7:0 | N_INT_CONN | RO | IMPL | `N_INT_CONN`: internal connections for DHCP/DNS (ARCH 7.5). |
| CAP_BUILD | 15:8 | N_HQ | RO | IMPL | `N_HQ`: I/O queue pairs for the active host interface (ARCH 7.5). |
| CAP_BUILD | 19:16 | CELL_SIZE_LOG2 | RO | IMPL | `CELL_SIZE` = 2^CELL_SIZE_LOG2 bytes. |
| CAP_BUILD | 23:20 | N_AEAD_LANES | RO | IMPL | `N_AEAD_LANES` (ARCH 7.5). |
| CAP_BUILD | 31:24 | MAX_HANDSHAKES | RO | IMPL | Concurrent TLS handshakes (TLS 30 Section 16 `TLS_MAX_HANDSHAKES`). |
| CAP_CRY | 0 | CHACHA | RO | IMPL | ChaCha20-Poly1305 in CRY (`CAP_CHACHA`; equals `CAP_FEAT.FEAT_CHACHA`). |
| CAP_CRY | 1 | ED25519 | RO | IMPL | Ed25519 in CRY (`CAP_ED25519`). |
| CAP_CRY | 2 | MLKEM | RO | 1 | ML-KEM-768, FIPS 203 (`CAP_MLKEM`); always 1 in v1. |
| CAP_CRY | 3 | MLDSA | RO | IMPL | ML-DSA-65 verification (`CAP_MLDSA`). |
| CAP_CRY | 4 | LMS | RO | IMPL | LMS verification in SROM (`CAP_LMS`). |
| CAP_CRY | 5 | APPROVED_MODE_CAP | RO | IMPL | Approved-only mode implemented (`CAP_APPROVED_MODE`, SEC EN-SEC-190). |
| CAP_CRY | 6 | APPROVED_ACTIVE | RO | FW | Approved-only policy currently active (TLS EN-TLS-215). |
| CAP_CRY | 16 | GRP_X25519MLKEM768 | RO | 1 | TLS group 0x11EC X25519MLKEM768 (hybrid, mandatory, TLS EN-TLS-210); always 1. |
| CAP_CRY | 17 | GRP_SECP256R1MLKEM768 | RO | IMPL | TLS group 0x11EB SecP256r1MLKEM768 (optional, TLS EN-TLS-218). |
| CAP_CRY | 18 | GRP_X25519 | RO | 1 | TLS group 0x001D x25519 (mandatory). |
| CAP_CRY | 19 | GRP_SECP256R1 | RO | 1 | TLS group 0x0017 secp256r1 (mandatory). |
| CAP_CRY | 20 | GRP_SECP384R1 | RO | IMPL | TLS group 0x0018 secp384r1 (recommended). |
| DEV_CTRL | 0 | ENABLE | RW | 0 | 1 = enable admin queue and queue processing. See Section 5. |
| DEV_CTRL | 1 | SHUTDOWN_REQ | RW | 0 | 1 = request graceful shutdown: device stops accepting new connections, closes sockets gracefully, then sets DEV_STATUS.SHUTDOWN_DONE. |
| DEV_CTRL | 8 | GLOBAL_INT_EN | RW | 0 | 0 = no interrupt is signalled regardless of masks (status still latches). |
| DEV_STATUS | 3:0 | STATE | RO | 0 | Device state, Section 5.1 encoding. |
| DEV_STATUS | 4 | ENABLED | RO | 0 | Queues operational (STATE = RUN). |
| DEV_STATUS | 5 | FATAL | RO | 0 | Device in FAULT (STATE = FAULT). |
| DEV_STATUS | 6 | LINK_UP | RO | 0 | Ethernet link up. |
| DEV_STATUS | 7 | IP4_READY | RO | 0 | At least one IPv4 address is assigned and usable. |
| DEV_STATUS | 8 | IP6_READY | RO | 0 | At least one non-tentative global or ULA IPv6 address is assigned. |
| DEV_STATUS | 9 | FW_ACTIVATE_PENDING | RO | 0 | A committed image will be booted at next R3. |
| DEV_STATUS | 10 | RECOVERY_MODE | RO | 0 | Running recovery image; only mailbox opcodes marked R in Table 9.3 are accepted. |
| DEV_STATUS | 11 | TEST_MODE | RO | 0 | SEC test mode active (EN-ARCH-014). |
| DEV_STATUS | 12 | TIME_VALID | RO | 0 | Device has trusted wall-clock time (MGT 42 Section 4.8). |
| DEV_STATUS | 13 | CFG_DIRTY | RO | 0 | Running configuration differs from persisted configuration. |
| DEV_STATUS | 14 | SHUTDOWN_DONE | RO | 0 | Graceful shutdown requested by SHUTDOWN_REQ has completed. |
| RESET_CTRL | 2:0 | LEVEL | WO | 0 | 1 = R1 link reset, 2 = R2 function reset, 3 = R3 device warm reset; other values ignored. Levels defined in MGT 42 Section 8. |
| RESET_CTRL | 15:8 | KEY | WO | 0 | Has to be 0x5A for the write to take effect. |
| RESET_STATUS | 2:0 | LAST_LEVEL | RO-S | 0 | Level of the most recent reset (0 = POR). |
| RESET_STATUS | 7:4 | LAST_CAUSE | RO-S | 0 | Cause code, Table 4.5. |
| RESET_STATUS | 8 | RESET_DONE | W1C | 0 | Set when the most recent reset finished; cleared by host. |
| RESET_STATUS | 9 | IN_PROGRESS | RO | 0 | A reset is in progress. |
| HOST_HEARTBEAT | 31:0 | VALUE | RW | 0 | Free-running value written by host; device echoes it in health telemetry. |
| DEV_HEARTBEAT | 31:0 | COUNT | RO | 0 | Increments by 1 every 100 ms (+/- 10 %) while firmware is scheduling normally; wraps modulo 2^32. |
| HOST_WDT_CTRL | 15:0 | TIMEOUT | RW | 0 | Host watchdog timeout, units of 100 ms; 0 = disabled. |
| HOST_WDT_CTRL | 17:16 | ACTION | RW | 0 | On expiry: 0 = event only, 1 = R2 function reset, 2 = R3 device warm reset, 3 = reserved. |
| HOST_WDT_CTRL | 31 | EXPIRED | W1C | 0 | Set on watchdog expiry (also INT_STATUS.HOST_WDT). |
| IRQ_PIN_CTRL | 0 | POLARITY | RW | 0 | 0 = active low, 1 = active high. |
| IRQ_PIN_CTRL | 1 | PULSE | RW | 0 | 0 = level (asserted while any unmasked cause), 1 = pulse per new cause. |
| IRQ_PIN_CTRL | 7:4 | PULSE_US | RW | 0 | Pulse width in microseconds minus 1 (PULSE = 1 only). |
| INT_STATUS | 0 | MBOX_DONE | W1C | 0 | Mailbox command completed. |
| INT_STATUS | 1 | CQ | RO | 0 | Summary: 1 when (CQ_INT_STATUS0/1 AND NOT CQ_INT_MASK0/1) is non-zero. Clear via CQ_INT_STATUSn. |
| INT_STATUS | 2 | STATE_CHANGE | W1C | 0 | DEV_STATUS.STATE changed. |
| INT_STATUS | 3 | FATAL | W1C | 0 | Device entered FAULT. |
| INT_STATUS | 4 | HEALTH | W1C | 0 | A HEALTH_STATUS bit rose. |
| INT_STATUS | 5 | RESET_DONE | W1C | 0 | A reset finished. |
| INT_STATUS | 6 | HOST_WDT | W1C | 0 | Host watchdog expired. |
| INT_STATUS | 7 | FW | W1C | 0 | Firmware update/activation state changed (FW_STATUS). |
| INT_STATUS | 8 | TEST | W1C | 0 | Set only via INT_TEST. |
| INT_STATUS | 9 | L2 | RO | 0 | Summary: 1 when any of (L2_INT_TXQ AND NOT L2_INT_MASK_TXQ), (L2_INT_RXQ AND NOT L2_INT_MASK_RXQ), (L2_INT_MISC AND NOT L2_INT_MASK_MISC) is non-zero; clear via those registers. Always 0 without `FEAT_L2PT`. |
| INT_MASK | 9:0 | MASK | RW | 0x3FF | Bit n masks INT_STATUS bit n. |
| INT_MODE | 1:0 | MODE | RW | 0 | 0 = pin (SPI/QSPI) or legacy INTx (PCIe), 1 = MSI, 2 = MSI-X, 3 = reserved. |
| INT_MODE | 15:8 | MISC_VECTOR | RW | 0 | MSI/MSI-X vector used for INT_STATUS causes other than CQ. |
| MBOX_CTRL | 0 | GO | W1S | 0 | Write 1 to execute MBOX_SQE. Self-clears; reads 0. Ignored (and ERR set) if BUSY = 1. |
| MBOX_CTRL | 1 | BUSY | RO | 0 | Device owns the mailbox. |
| MBOX_CTRL | 2 | DONE | W1C | 0 | MBOX_CQE holds a new completion. |
| MBOX_CTRL | 3 | ERR | W1C | 0 | Protocol violation: GO or MBOX_SQE write while BUSY = 1. |
| MBOX_CTRL | 31:16 | SEQ | RO | 0 | Count of mailbox completions modulo 2^16. |
| AQ_ATTR | 11:0 | ASQ_SIZE | RW | 0 | Admin SQ entries minus 1 (1..2^MAX_QE_LOG2 - 1). |
| AQ_ATTR | 27:16 | ACQ_SIZE | RW | 0 | Admin CQ entries minus 1. |
| AQ_ATTR | 28 | ASQ_DEV | RW | 0 | 1 = admin SQ in DEV location. |
| AQ_ATTR | 29 | ACQ_DEV | RW | 0 | 1 = admin CQ in DEV location. |
| AQ_ATTR | 30 | ACQ_INT_EN | RW | 0 | 1 = admin CQ raises interrupts. |
| AQ_ATTR | 31 | ACQ_EVENTS | RW | 0 | 1 = admin CQ is an event CQ (receives events until EVENT_CONFIG selects another). |
| AQ_VECTOR | 7:0 | VECTOR | RW | 0 | Interrupt vector for admin CQ. |
| AQ_VECTOR | 15:8 | COAL_COUNT | RW | 0 | Coalescing: interrupt after this many CQEs (0 = every CQE). |
| AQ_VECTOR | 31:16 | COAL_TIME_US | RW | 0 | Coalescing: interrupt no later than this many microseconds after the first un-signalled CQE (0 = immediate). |
| DMW_BASE | 31:15 | PAGE | RW | 0 | Device address bits 31:15 of the WIN mapping. |
| FW_STATUS | 3:0 | BOOT_STAGE | RO | 0 | 0 ROM, 1 second-stage loader, 2 firmware init, 3 firmware running, 15 boot failed. |
| FW_STATUS | 5:4 | ACTIVE_SLOT | RO | 0 | 0 slot A, 1 slot B, 2 recovery image. |
| FW_STATUS | 7:6 | PENDING_SLOT | RO | 0 | Slot that boots next if DEV_STATUS.FW_ACTIVATE_PENDING = 1. |
| FW_STATUS | 8 | IMAGE_CONFIRMED | RO | 0 | Running image has been confirmed (FW_CONFIRM). |
| FW_STATUS | 9 | ROLLBACK_OCCURRED | RO-S | 0 | Boot fell back to the previous image (unconfirmed image or boot failure). |
| FW_STATUS | 23:16 | BOOT_ERROR | RO | 0 | Boot error code (SEC 31; OI-REG-07). 0 = none. |
| FATAL_CODE | 15:0 | CODE | RO-S | 0 | Fatal code, MGT 42 Table 7.4. 0 = none. |
| FATAL_CODE | 23:16 | SOURCE | RO-S | 0 | Source block id, MGT 42 Table 6.2. |
| FATAL_INFO0 | 31:0 | INFO | RO-S | 0 | Code-specific. |
| FATAL_INFO1 | 31:0 | INFO | RO-S | 0 | Code-specific. |
| FATAL_CLEAR | 31:0 | KEY | WO | 0 | 0x0000C1EA clears the fatal capture registers. |
| CRASHDUMP_STATUS | 0 | VALID | RO-S | 0 | A crash dump is stored and readable with CRASHDUMP_READ. |
| CRASHDUMP_STATUS | 1 | TRUNCATED | RO-S | 0 | Dump exceeded storage and was truncated. |
| CRASHDUMP_STATUS | 31:16 | SIZE64 | RO-S | 0 | Dump size in 64-byte units. |
| HEALTH_STATUS | 0 | TEMP_WARN | RO | 0 | Temperature above warning threshold (MGT key `sys.temp_warn`). |
| HEALTH_STATUS | 1 | TEMP_CRIT | RO | 0 | Temperature above critical threshold. |
| HEALTH_STATUS | 2 | ECC_CORR | RO | 0 | Correctable ECC errors observed in the last telemetry interval. |
| HEALTH_STATUS | 3 | ECC_UNCORR | RO | 0 | Uncorrectable ECC error contained in the last interval (ARCH 6.4). |
| HEALTH_STATUS | 4 | POOL_LOW | RO | 0 | A PBM pool is below its low-water mark. |
| HEALTH_STATUS | 5 | CLK_FAULT | RO | 0 | Reference clock fault. |
| HEALTH_STATUS | 6 | PHY_FAULT | RO | 0 | PHY fault or MDIO failure. |
| HEALTH_STATUS | 7 | SELFTEST_FAIL | RO | 0 | A power-on or commanded self-test failed. |
| HEALTH_STATUS | 8 | CRYPTO_FAULT | RO | 0 | Crypto engine or RNG health-test failure (SEC 31). |
| HEALTH_STATUS | 9 | NVM_FAULT | RO | 0 | Flash access failure. |
| HEALTH_STATUS | 10 | TIME_NOT_SET | RO | 0 | TLS needs trusted time and none is set. |
| TEMPERATURE | 15:0 | TEMP | RO | 0 | Signed two's complement, units of 1/16 degree C. |
| TEMPERATURE | 31 | VALID | RO | 0 | TEMP is valid. |
| SEC_STATUS | 2:0 | LIFECYCLE | RO | FW | 0 RAW, 1 TEST, 2 PROVISIONING, 3 SECURED, 4 RMA, 5 DECOMMISSIONED (SEC 31 Section 9). |
| SEC_STATUS | 8 | DEBUG_UNLOCKED | RO | FW | Authenticated debug unlock active (SEC 31 Section 11). |
| SEC_STATUS | 9 | TRACE_ENABLED | RO | 0 | IF-20 trace export enabled by TRACE_CONFIG. Not gated by lifecycle or test mode (IFC EN-IFC-026, ARCH EN-ARCH-021). |
| SEC_STATUS | 10 | TRACE_LOSSLESS | RO | 0 | IF-20 trace is in lossless (backpressure) mode; possible only while DEV_STATUS.TEST_MODE = 1 (MGT 42 Section 6.5). |
| SEC_STATUS | 12:11 | OWNER_STATE | RO | FW | 0 OWNED, 1 UNLOCKED (transfer window open, BL2 ownership mode), 2-3 reserved (SEC 31 Section 8.5, EN-SEC-165). |
| SEC_STATUS | 19:13 | TM_ENTRIES | RO | FW | Test-mode entries ever made (OTP thermometer, 0..64; SEC EN-SEC-145, EN-SEC-146). |
| SEC_STATUS | 20 | HARD_OWNED | RO | FW | Hard ownership in effect (SEC EN-SEC-167). |
| ADMIN_LOCK | 0 | CRED_LOCK | W1S | 0 | 1 = CRED_ADMIN opcodes (column P = C in Table 9.3) rejected until R3. |
| ADMIN_LOCK | 1 | FW_LOCK | W1S | 0 | 1 = FW_ADMIN opcodes (column P = F in Table 9.3) rejected until R3. |
| ADMIN_LOCK | 2 | CFG_LOCK | W1S | 0 | 1 = CONFIG_SET, CONFIG_SAVE, CONFIG_DEFAULTS rejected until R3. |
| ADMIN_LOCK | 3 | L2_LOCK | W1S | 0 | 1 = L2_ADMIN opcodes (column P = L2 in Table 9.3) rejected until R3 (SEC EN-SEC-217). |
| ADMIN_LOCK | 4 | SHARED_MAC_OFF | W1S | FW | 1 = SHARED steering mode is forced off and cannot be enabled (L2_ADMIN parameter SHARED_MAC = 1 is rejected with `PERMISSION`, RESULT1 = 2). Persistent: it survives R1, R2, R3, POR and clearing of the other bits, and is cleared only by a successful `SEC_OWNER_UNLOCK` or `SEC_OWNER_CLAIM` (SEC EN-SEC-243). Reads 0 in a build without `FEAT_SHARED_MAC`. |
| CAP_LINK | 3:0 | N_LINKS | RO | IMPL | Number of link instances (1..4; default 1). |
| CAP_LINK | 15:8 | LINK_TYPES | RO | IMPL | Bit t = at least one link of type t is present (0 Ethernet, 1 IEEE 802.11). |
| LINK_INFO[n] | 7:0 | TYPE | RO | FW | Link type: 0 Ethernet, 1 IEEE 802.11, others reserved. |
| LINK_INFO[n] | 8 | LINK_UP | RO | 0 | Link is up (Ethernet: carrier; 802.11: associated). |
| LINK_INFO[n] | 9 | ENABLED | RO | 0 | Link is administratively enabled (MGT link enable). |
| LINK_INFO[n] | 10 | PWR_SAVE | RO | 0 | Link power-save is active. |
| LINK_PHY_STATUS[n] | 0 | PHY_PRESENT | RO | 0 | A PHY answered on the MDIO bus after reset release. |
| LINK_PHY_STATUS[n] | 1 | ID_VALID | RO | 0 | `LINK_PHY_ID` holds a valid identifier. |
| LINK_PHY_STATUS[n] | 2 | MDIO_TIMEOUT | W1C | 0 | An MDIO operation or the identifier read timed out (`ST_TIMEOUT`). |
| LINK_PHY_STATUS[n] | 3 | PHY_IRQ | W1C | 0 | `PHY_INT_N` asserted since the last clear (latched; the link-management service also reports link changes through `LINK_INFO` and an event). |
| LINK_PHY_STATUS[n] | 4 | PHY_RESET | RO | 0 | `PHY_RST_N` is currently asserted. |
| LINK_PHY_STATUS[n] | 15:8 | IF_MODE | RO | 0 | Attach mode code latched from the straps or OTP override (PHY 10 `IF_MODE` enumeration; ARCH OI-ARCH-18). |
| LINK_PHY_STATUS[n] | 23:16 | MDIO_ADDR | RO | 0 | MDIO port address of the PHY. |
| L2_CTRL | 0 | RX_EN | RW | 0 | Enable reception on the host path. |
| L2_CTRL | 1 | TX_EN | RW | 0 | Enable transmission from the host path. |
| L2_CTRL | 2 | ALLMULTI | RW | 0 | 1 = every multicast frame the classifier assigns to the host path is delivered; 0 = only groups in L2_MC_HASH. |
| L2_STATUS | 0 | AVAILABLE | RO | 0 | 1 = `FEAT_L2PT` built and the path enabled (L2_ADMIN parameter 2 ENABLE = 1). |
| L2_STATUS | 1 | PROMISC | RO | 0 | Promiscuous mode of the host path is on (L2_ADMIN parameter 3; SEC EN-SEC-218). |
| L2_STATUS | 2 | LINK_UP | RO | 0 | Link state of link 0 (same as DEV_STATUS.LINK_UP). |
| L2_STATUS | 3 | RX_ACTIVE | RO | 0 | Reception running. |
| L2_STATUS | 4 | TX_ACTIVE | RO | 0 | Transmission running. |
| L2_STATUS | 5 | CFG_CHANGED | W1C | 0 | An L2_ADMIN command or MGT changed the mode, `MAC_host`, L2_MTU, AVAILABLE, PROMISC or the rule/list tables since the last clear. |
| L2_STATUS | 6 | SAFE_DEFAULT | RO | 1 | Classifier and egress filter are in the safe default of SEC EN-SEC-217 (no admin rules, list entries or ALLOW flags). |
| L2_STATUS | 7 | L2_LOCKED | RO | 0 | Mirrors ADMIN_LOCK.L2_LOCK. |
| L2_STATUS | 8 | ALLOW_ANY | RO | 0 | One of ALLOW_DEV_MAC, ALLOW_DEV_IP, ALLOW_HOST_TO_DEV is set or a SPOOF_ENABLE bit is cleared (L2_ADMIN parameters 4-6, 17). |
| L2_STATUS | 10:9 | MODE | RO | 0 | Steering mode: 0 OFF (path disabled), 1 SEPARATE, 2 SHARED (L2_ADMIN parameter 11). |
| L2_STATUS | 12:11 | BCAST_POLICY | RO | 0 | Other-broadcast policy: 0 BOTH, 1 DEV_ONLY, 2 HOST_ONLY (L2_ADMIN parameter 12). |
| L2_MTU | 15:0 | MTU | RO | FW | L2 MTU (maximum L3 payload) in bytes. |
| L2_MTU | 31:16 | MAX_FRAME | RO | FW | Maximum frame on the rings: MTU + 14 + 4 (one VLAN tag), FCS excluded. |
| L2_OFFLOAD_CAP | 0 | RX_CSUM_IPV4 | RO | IMPL | IPv4 header checksum verification on receive (mandatory). |
| L2_OFFLOAD_CAP | 1 | RX_CSUM_L4 | RO | IMPL | TCP/UDP checksum verification on receive, IPv4 and IPv6 (mandatory). |
| L2_OFFLOAD_CAP | 2 | TX_CSUM_IPV4 | RO | IMPL | IPv4 header checksum insertion (mandatory). |
| L2_OFFLOAD_CAP | 3 | TX_CSUM_L4 | RO | IMPL | TCP/UDP checksum insertion, IPv4 and IPv6 (mandatory). |
| L2_OFFLOAD_CAP | 4 | TSO_IPV4 | RO | IMPL | TCP segmentation offload, IPv4 (`FEAT_TSO`). |
| L2_OFFLOAD_CAP | 5 | TSO_IPV6 | RO | IMPL | TCP segmentation offload, IPv6 (`FEAT_TSO`). |
| L2_OFFLOAD_CAP | 6 | LRO | RO | IMPL | Receive coalescing of in-order TCP segments (`FEAT_LRO`). |
| L2_OFFLOAD_CAP | 7 | VLAN_STRIP | RO | IMPL | Strip one VLAN tag into the RX completion (mandatory). |
| L2_OFFLOAD_CAP | 8 | VLAN_INSERT | RO | IMPL | Insert one VLAN tag from the TX descriptor (mandatory). |
| L2_OFFLOAD_CAP | 9 | RSS | RO | IMPL | Receive-side hash distribution over RX queues (`FEAT_RSS`). |
| L2_OFFLOAD_CAP | 10 | SG | RO | IMPL | A frame can span several descriptors or buffers (mandatory). |
| L2_OFFLOAD_CAP | 11 | USO | RO | IMPL | UDP segmentation offload (optional within `FEAT_TSO`; OI-REG-31). |
| L2_OFFLOAD_CAP | 31:16 | TSO_MAX_KB | RO | IMPL | Largest TSO payload in KiB (0 if no TSO; 64 expected). |
| L2_OFFLOAD_EN | 11:0 | EN | RW | 0x400 | Bit n enables offload bit n of L2_OFFLOAD_CAP (Table 4.13); bits whose capability is 0 read 0 and ignore writes; only SG (bit 10) is on by default. |
| L2_RING_CAP | 7:0 | NUM_TXQ | RO | IMPL | Host TX queues (1..16). |
| L2_RING_CAP | 15:8 | NUM_RXQ | RO | IMPL | Host RX queues (1..16). |
| L2_RING_CAP | 19:16 | MAX_ENTRIES_LOG2 | RO | IMPL | Maximum ring entries = 2^MAX_ENTRIES_LOG2 (6..12; HIF 12: 64..4096). |
| L2_RING_CAP | 31:24 | NUM_RULES | RO | IMPL | `N_STEER`: total steering entries in the packet switch, shared by the device stack and the host rules (floor 32 in v1; 64 recommended with more than one LIF or link; MAC EN-MAC-285, L3 20 Section 17.2). |
| L2_LIMITS | 7:0 | MAX_TX_SG | RO | IMPL | Maximum descriptors per TX frame: 16, or 64 with `FEAT_TSO` (HIF 12 Section 11.2). |
| L2_LIMITS | 15:8 | MIN_RX_BUF_64 | RO | IMPL | Minimum RX buffer size in units of 64 bytes (32 = 2048 bytes, HIF 12 Section 11.2). |
| L2_LIMITS | 23:16 | RSS_IND_SIZE | RO | IMPL | RSS indirection entries (128 with `FEAT_RSS`, else 0). |
| L2_LIMITS | 31:24 | HOST_RES_MAX | RO | IMPL | Host port reservations kept (`L3.HOST_RES_MAX`, default 64). |
| L2_EPH_SHARED | 15:0 | LO | RO | FW | First port of the device ephemeral range (shared-IP or SHARED_MAC). |
| L2_EPH_SHARED | 31:16 | HI | RO | FW | Last port of the device ephemeral range (shared-IP or SHARED_MAC). |
| L2_INT_TXQ | 15:0 | TXQ | W1C | 0 | Bit q: TX queue q completions pending (moderated). |
| L2_INT_RXQ | 15:0 | RXQ | W1C | 0 | Bit q: RX queue q completions pending (moderated). |
| L2_INT_MISC | 0 | QUEUE_ERROR | W1C | 0 | A queue entered ERROR (L2_xXQ_STATUS). |
| L2_INT_MISC | 1 | LINK_CHANGE | W1C | 0 | Link state of any link changed. |
| L2_INT_MISC | 2 | CFG_CHANGED | W1C | 0 | L2_STATUS.CFG_CHANGED rose. |
| L2_TXQ_CTRL[n] | 0 | ENABLE | RW | 0 | Queue enabled. |
| L2_TXQ_STATUS[n] | 0 | ERROR | W1C | 0 | Queue stopped on an error; clearing it does not restart the queue (toggle ENABLE after reading ERR_CODE). |
| L2_TXQ_STATUS[n] | 7:4 | ERR_CODE | RO | 0 | Error code of Table 4.12 (valid while ERROR = 1 or until the next ENABLE). |
| L2_TXQ_STATUS[n] | 8 | RUNNING | RO | 0 | Queue is enabled and not in ERROR. |
| L2_TXQ_INFO[n] | 3:0 | ENTRIES_LOG2 | RO | 0 | Entries of the descriptor ring and the completion ring = 2^ENTRIES_LOG2 (6..L2_RING_CAP.MAX_ENTRIES_LOG2). |
| L2_TXQ_INFO[n] | 8 | LOCATION | RO | 0 | 0 HOST, 1 DEV (DEV mandatory on SPI/QSPI, EN-REG-012). |
| L2_TXQ_INFO[n] | 15:12 | N_REGIONS | RO | 0 | Buffer regions registered for this queue (0..8). |
| L2_TXQ_ITR[n] | 15:0 | USECS | RW | 0 | Minimum interval between interrupts of this completion ring, microseconds (0 = none). |
| L2_TXQ_ITR[n] | 23:16 | FRAMES | RW | 0 | Interrupt after this many completions even if USECS has not elapsed (0 = no count threshold). |
| L2_RXQ_CTRL[n] | 0 | ENABLE | RW | 0 | Queue enabled. |
| L2_RXQ_CTRL[n] | 1 | LRO_EN | RW | 0 | Coalesce in-order TCP segments on this queue; effective only if L2_OFFLOAD_EN.LRO = 1 (`FEAT_LRO`; default off). |
| L2_RXQ_STATUS[n] | 0 | ERROR | W1C | 0 | Queue stopped on an error; clearing it does not restart the queue (toggle ENABLE after reading ERR_CODE). |
| L2_RXQ_STATUS[n] | 7:4 | ERR_CODE | RO | 0 | Error code of Table 4.12 (valid while ERROR = 1 or until the next ENABLE). |
| L2_RXQ_STATUS[n] | 8 | RUNNING | RO | 0 | Queue is enabled and not in ERROR. |
| L2_RXQ_INFO[n] | 3:0 | ENTRIES_LOG2 | RO | 0 | Entries of the descriptor ring and the completion ring = 2^ENTRIES_LOG2 (6..L2_RING_CAP.MAX_ENTRIES_LOG2). |
| L2_RXQ_INFO[n] | 8 | LOCATION | RO | 0 | 0 HOST, 1 DEV (DEV mandatory on SPI/QSPI, EN-REG-012). |
| L2_RXQ_INFO[n] | 15:12 | N_REGIONS | RO | 0 | Buffer regions registered for this queue (0..8). |
| L2_RXQ_INFO[n] | 31:16 | BUF_SIZE | RO | 0 | Size of every RX buffer posted to this queue, bytes (multiple of 64, >= 2048). |
| L2_RXQ_ITR[n] | 15:0 | USECS | RW | 0 | Minimum interval between interrupts of this completion ring, microseconds (0 = none). |
| L2_RXQ_ITR[n] | 23:16 | FRAMES | RW | 0 | Interrupt after this many completions even if USECS has not elapsed (0 = no count threshold). |
| L2_TX_DB[n] | 15:0 | TAIL | DB | 0 | Write: new TX descriptor ring tail. Read: L2_TXQ_HEAD. |
| L2_RX_DB[n] | 15:0 | TAIL | DB | 0 | Write: new RX descriptor ring tail. Read: L2_RXQ_HEAD. |
| L2_TXC_DB[n] | 15:0 | HEAD | DB | 0 | Write: new TX completion ring head (consumer index). |
| L2_RXC_DB[n] | 15:0 | HEAD | DB | 0 | Write: new RX completion ring head (consumer index). |
| DROP_CTRL | 0 | FREEZE | RW | 0 | 1 = DROP_CNT reads return the values latched on the 0 -> 1 write; counting continues internally. |
| DROP_CTRL | 1 | CLEAR | W1S | 0 | Writing 1 zeroes every drop counter (live and latched); reads 0. |
| ERRINJ_CTRL | 15:0 | FAULT_ID | RW | 0 | Fault id (MGT 42 Table 7.6). |
| ERRINJ_CTRL | 23:16 | COUNT | RW | 0 | Number of firings before auto-disarm; 0 = until DISARM. |
| ERRINJ_CTRL | 24 | ARM | W1S | 0 | Arm FAULT_ID with ERRINJ_PARAM0/1; rejected unless DEV_STATUS.TEST_MODE = 1; reads 0. |
| ERRINJ_CTRL | 25 | DISARM | W1S | 0 | Disarm; reads 0. |
| ERRINJ_STATUS | 0 | ARMED | RO | 0 | An injection is armed. |
| ERRINJ_STATUS | 1 | REJECTED | W1C | 0 | The last ARM was rejected. |
| ERRINJ_STATUS | 3:2 | REJECT_REASON | RO | 0 | 0 none, 1 test mode not active, 2 unknown or not register-injectable fault id, 3 another injection armed. |
| ERRINJ_STATUS | 31:16 | FIRED | RO | 0 | Firings since the last ARM (saturating). |
| SQ_TAIL_DB[q] | 15:0 | TAIL | DB | 0 | Write: new SQ tail index. Read: device SQ head index. |
| CQ_HEAD_DB[q] | 15:0 | HEAD | DB | 0 | Write: new CQ head index. Read: device CQ tail index (next slot the device will write). |

Table 4.5 - Reset cause codes (`RESET_STATUS.LAST_CAUSE`)

| Code | Cause | Code | Cause |
|---|---|---|---|
| 0 | Power-on reset | 6 | Fatal-error policy (MGT 42 Section 8) |
| 1 | Brown-out | 7 | Firmware activation |
| 2 | Host RESET_CTRL write | 8 | PCIe FLR |
| 3 | Host RESET command | 9 | PCIe hot reset / PERST# |
| 4 | Device (firmware) watchdog | 10 | SPI/QSPI reset sequence (HIF 12) |
| 5 | Host watchdog | 11 | DEV_CTRL.ENABLE 1 -> 0 |
| 12 | Ownership transfer (SEC_OWNER_UNLOCK / SEC_OWNER_CLAIM, Section 10.7) | 13-15 | Reserved |

### 4.4 Register behaviour requirements

- **EN-REG-023** [MUST] `DEV_MAGIC`, `ENDIAN_PATTERN`, `SPEC_VER`, `HOSTIF`, `CAP0`-`CAP7`, `DEV_STATUS`, `RESET_STATUS`, `FW_STATUS`, `FATAL_*` and `CRASHDUMP_STATUS` MUST be readable with their defined values from the moment the host bus responds after any reset, including during BOOT and FAULT (EN-ARCH-007). *Verify:* T at HDRV: read each listed register in BOOT, FAULT and after each reset level (R1/R2/R3, POR); values defined and correct.
- **EN-REG-024** [MUST] Every RO-S field MUST retain its value across R1, R2 and R3 and MUST be cleared only by POR or its defined clear mechanism. *Verify:* T at HDRV: set each RO-S field, apply R1, R2, R3; value retained until POR or its clear mechanism.
- **EN-REG-025** [MUST] Writes to `ASQ_BASE_*`, `ACQ_BASE_*`, `AQ_ATTR`, `AQ_VECTOR` and `INT_MODE` while `DEV_CTRL.ENABLE` = 1 MUST be ignored. *Verify:* T at HDRV: write each listed register with ENABLE = 1; value unchanged and no state change.
- **EN-REG-026** [MUST] A write to `RESET_CTRL` with KEY != 0x5A or LEVEL not in {1,2,3} MUST be ignored and MUST NOT change any state. *Verify:* T at HDRV: `RESET_CTRL` writes with wrong KEY or LEVEL 0 and 4-255; no reset occurs.
- **EN-REG-027** [MUST] `INT_STATUS.STATE_CHANGE` MUST be set every time `DEV_STATUS.STATE` changes value, including transitions caused by resets. *Verify:* T at HDRV: drive every `DEV_STATUS.STATE` transition including reset-caused ones; `STATE_CHANGE` sets each time.
- **EN-REG-028** [MUST] `INT_TEST` MUST set the written INT_STATUS bits (except bit 1) exactly as if the cause had occurred, including interrupt signalling, with no other effect. *Verify:* T at HDRV: write each `INT_TEST` bit; matching `INT_STATUS` bit and interrupt signal appear, bit 1 is ignored, nothing else changes.
- **EN-REG-029** [MUST] `DEV_HEARTBEAT` MUST stop incrementing within 1 s when the firmware scheduler stops making progress, so a host observing no change for 2 s MAY conclude the firmware is hung (MGT 42 Section 7). *Verify:* T at FI: stall the firmware scheduler; `DEV_HEARTBEAT` stops incrementing within 1 s.
- **EN-REG-030** [MUST] When the host watchdog is enabled (TIMEOUT != 0), the device MUST perform ACTION if no write to `HOST_HEARTBEAT` or `HOST_WDT_CTRL` occurs for TIMEOUT x 100 ms (tolerance +10 %, -0 %). *Verify:* T at HDRV: enable the watchdog with TIMEOUT 5 and stop heartbeats; ACTION occurs at 500 ms +10 % / -0 %, a write before expiry re-arms it.
- **EN-REG-031** [MUST] The device MUST capture only the **first** fatal error in `FATAL_CODE`/`FATAL_INFO*` until the host clears them; later fatal errors MUST be logged (MGT 42 Section 6) but MUST NOT overwrite the capture. *Verify:* T at FI: inject two fatal errors; `FATAL_CODE`/`FATAL_INFO*` hold the first until cleared, the second appears in the log only.

- **EN-REG-032** [MUST] Once an `ADMIN_LOCK` bit other than `SHARED_MAC_OFF` is set it MUST stay set until R3 or POR, and every command in the locked privilege class (Table 9.3 column P) MUST complete with `PERMISSION` from any submission source, without side effect. *Verify:* T at HDRV (SEC): set each `ADMIN_LOCK` bit; clear attempts fail, every command of the locked class completes with `PERMISSION` from mailbox and SQ, held until R3.
- **EN-REG-033** [MUST] `SEC_STATUS.LIFECYCLE` MUST reflect the SEC lifecycle state from STATE = BOOT onward and MUST be readable in FAULT. *Verify:* T at HDRV: read `SEC_STATUS.LIFECYCLE` in BOOT, READY and FAULT while the lifecycle changes.

### 4.5 Build configuration, drop counters and error injection

**Build configuration (VER DFT-12, OI-VER-23).** A build configuration is the set of enabled `FEAT_*` tags plus the
numeric build parameters (ARCH EN-ARCH-001). The device reports all of it in registers readable from the moment the bus
responds: tags in `CAP_FEAT` (bit n = tag n in the order of the ARCH Section 2 table; future tags are appended, OI-REG-20),
`N_SOCKETS` and `N_TLS_SESSIONS` in `CAP2`, `N_INT_CONN`, `N_HQ`, `CELL_SIZE`, `N_AEAD_LANES` and the handshake limit in
`CAP_BUILD`, `PKT_MEM_SIZE` in `CAP6`, and versions in `SPEC_VER`, `FW_VER` and `HWIF_VER[n]`. IDENTIFY page 1 repeats
`N_SOCKETS`, `N_TLS_SESSIONS`, `N_HQ`, the handshake limit and `CELL_SIZE` as u32s (EN-REG-091). Protocol and implementation capabilities that are not product feature tags stay in `CAP0`.

- **EN-REG-116** [DELETED] Superseded by EN-REG-131 (Scott added the L2 packet path, `FEAT_L2PT`, to v1).
- **EN-REG-131** [MUST] `CAP_FEAT` bit n MUST read 1 if and only if the feature tag assigned to bit n is built into the device; the bit of a tag reserved for a later version (`FEAT_ZCOPY`, `FEAT_WIFI`, `FEAT_PTP` in v1), the retired `FEAT_TLS12` bit 3 and unassigned bits MUST read 0, and `CAP0.SNTP`, `CAP0.DHCPV6` and `CAP0.PSK` MUST equal `CAP_FEAT.FEAT_SNTP`, `CAP_FEAT.FEAT_DHCP6` and `CAP_FEAT.FEAT_EXT_PSK`. *Verify:* compare with the build manifest (VER EN-VER-060).
- **EN-REG-117** [MUST] `CAP2.MAX_SOCKETS`, `CAP2.MAX_TLS_SESSIONS`, every `CAP_BUILD` field and `CAP6.PKT_MEM_KIB` MUST equal the build-time values of `N_SOCKETS`, `N_TLS_SESSIONS`, `N_INT_CONN`, `N_HQ`, `CELL_SIZE`, `N_AEAD_LANES`, `TLS_MAX_HANDSHAKES` and `PKT_MEM_SIZE` of the running build, and the device MUST enforce exactly those limits (for example the (`N_SOCKETS` + 1)th concurrent SOCK_OPEN fails with `SOCKET_LIMIT`). *Verify:* DEMU and P-SIL limit tests parameterized from the registers.
- **EN-REG-118** [MUST] `CAP_FEAT` and `CAP_BUILD` MUST be readable with their defined values from the moment the host bus responds after any reset, including during BOOT and FAULT. *Verify:* T at HDRV: read `CAP_FEAT` and `CAP_BUILD` after POR, R1, R2, R3, in BOOT and in FAULT; values equal the build manifest.

**Drop counters (VER DFT-02 / DFT-08, OI-VER-05).** ARCH EN-ARCH-018 requires a counter per drop point with a reason
code, readable through IF-18. REG exposes one uniform set of host-readable counters indexed by the drop-reason code of
Table 4.7, so a test reads every drop reason with plain register reads in any lifecycle state (EN-ARCH-021). REG
obtains each value from the owning block's IF-18 counters (IFC Section 3.12 maps every DropCode to one row); the per-block counters and the mapping to these codes are
owned by those blocks (OI-REG-18). MGT 42 counter group DROP returns the same values over a command.

Table 4.7 - Drop reason codes (`DROP_CNT[r]`)

| r | Name | Drop point (ARCH 7.4) | Owner block |
|---|---|---|---|
| 0 | ALL | Sum of all reasons 1..63 | REG |
| 1 | MAC_FCS | MAC RX: FCS error | MAC |
| 2 | MAC_LEN | MAC RX: runt, oversize or length error | MAC |
| 3 | MAC_FILTER | MAC RX: destination address or VLAN filter miss | MAC |
| 4 | MAC_NOBUF | MAC RX: RX_INGRESS pool exhausted | MAC |
| 5 | MAC_PHY_ERR | MAC RX: frame with PHY receive error | MAC |
| 6 | MAC_TX | MAC TX: frame dropped before the wire (DropCodes 0x0281-0x0286, 0x0104) | MAC |
| 16 | NET_HDR | NET RX: invalid IPv4/IPv6 header (version, length, options) | NET |
| 17 | NET_CSUM | NET RX: IPv4 header checksum error | NET |
| 18 | NET_NOT_LOCAL | NET RX: destination is not a local or joined multicast address | NET |
| 19 | NET_PROTO | NET RX: unsupported protocol or next header | NET |
| 20 | NET_REASM_TIMEOUT | NET RX: reassembly timeout | NET |
| 21 | NET_REASM_LIMIT | NET RX: reassembly memory or fragment-count limit | NET |
| 22 | NET_NO_ROUTE | NET: no route (including for an ICMP reply) | NET |
| 23 | NET_NEIGH_HOLDQ | NET: neighbor hold-queue overflow | NET |
| 24 | NET_ICMP_RATELIMIT | NET TX: ICMP error suppressed by rate limit | NET |
| 25 | NET_POLICY | NET RX: policy drop (martian source, overlapping fragment, RA guard) | NET |
| 26 | NET_NOBUF | NET: no packet buffer available (DropCodes 0x1013, 0x1014) | NET |
| 32 | XPT_OOW | XPT RX: TCP segment outside the window (RFC 9293) | XPT |
| 33 | XPT_CSUM | XPT RX: TCP or UDP checksum error | XPT |
| 34 | XPT_NO_CONN | XPT RX: TCP segment for no connection or listener | XPT |
| 35 | XPT_SYN_BACKLOG | XPT RX: SYN dropped, listen backlog full | XPT |
| 36 | XPT_BAD_SEG | XPT RX: malformed TCP header or options | XPT |
| 37 | XPT_UDP_NO_SOCKET | XPT RX: UDP datagram for an unbound port | XPT |
| 38 | XPT_UDP_NO_CREDIT | XPT RX: UDP datagram dropped, socket receive queue full | XPT |
| 39 | XPT_NOBUF | XPT: no packet buffer available (DropCodes 0x110D, 0x110E) | XPT |
| 44 | TLS_DISCARD | TLS RX: record discarded after a fatal alert or for a closed session | TLS |
| 48 | HIF_DMA | HIF: data discarded after a host DMA error | HIF |
| 49 | PBM_POISON | Any consumer: poisoned buffer discarded (IFC EN-IFC-013) | PBM |
| 50 | SCE_EVENT | SCE: host event dropped on event-CQ overflow (Section 12.1) | SCE |
| 51 | HIF_HOST_ERR | HIF: host-bus or transport error discards (DropCodes 0x0301-0x0307) | HIF |
| 52 | PKT_RX_DROP | Host path RX: classifier DROP, no posted buffer, pool exhausted, frame too long (DropCodes 0x0601-0x0604, 0x0309, 0x030B, and 0x1018 `HOSTFWD_FAIL`: a host-path cause, the host copy of fragments could not be forwarded) | PSW, HIF |
| 53 | PKT_TX_SPOOF | Host path TX: egress filter drop for any reason SA, VLAN, EtherType, ARP, IP, ND, source port (DropCodes 0x06A1-0x06A7) | PSW |
| 54 | PKT_TX_BAD | Host path TX: malformed, oversize or disabled-offload descriptor (DropCodes 0x06A8, 0x06A9, 0x030A) | PSW, HIF |
| 55 | PBM_PLT | Packet buffer and platform discards (DropCodes 0x0403, 0x0404, 0x0501) | PBM, PLT |

Codes not listed are reserved; their counters read 0.

- **EN-REG-119** [MUST] `DROP_CNT[r]` MUST count every drop with reason r since the last clear, saturating at 0xFFFFFFFF, and `DROP_CNT[0]` MUST equal the saturating sum of `DROP_CNT[1..63]` as of the same read. *Ref:* ARCH EN-ARCH-018. *Verify:* inject each drop cause (VER Section 8) and check the matching counter increments by the injected count.
- **EN-REG-120** [MUST] While `DROP_CTRL.FREEZE` = 1, reads of `DROP_CNT[r]` MUST return the values latched by the FREEZE 0 -> 1 write, all latched in one instant, and drops occurring meanwhile MUST still be counted in the live counters. *Verify:* T at HDRV/FI: FREEZE a counter set while drops continue; frozen reads constant, live counts advance, unfreezing shows the sum.
- **EN-REG-121** [MUST] Drop counters MUST be cleared only by `DROP_CTRL.CLEAR`, STATS_CLEAR of counter group DROP (MGT 42), R3 or POR; they MUST keep counting across R1 and R2. *Verify:* T at HDRV: count drops, then apply R1/R2 (retained), `DROP_CTRL.CLEAR`, STATS_CLEAR DROP, R3 and POR (cleared).
- **EN-REG-122** [MUST] Drop counters and `DROP_CTRL` MUST be available in every lifecycle state and MUST NOT be gated by test mode or lifecycle `TEST`. *Ref:* ARCH EN-ARCH-021. *Verify:* T at HDRV/DEMU: read and clear drop counters in each lifecycle state including SECURED and TEST with test mode off.

**Error injection (VER DFT-03, OI-VER-06).** The DIAG block gives the harness one register-level injector. Every
register-armed injection is gated by ARCH test mode (which implies lifecycle `TEST`; ARCH EN-ARCH-014). The fault ids and
their parameters are in MGT 42 Table 7.6; each id is class N (non-secret) or class S (could expose secrets, VER DFT-03s).
Class N faults are also available outside test mode through the privileged TEST_INJECT command (Section 10.6,
VER DFT-03n). REG drives the hook in the owning block through IF-18; the hooks are owned by those blocks (OI-REG-19).

- **EN-REG-123** [MUST] A write of `ERRINJ_CTRL.ARM` = 1 MUST arm the fault only if `DEV_STATUS.TEST_MODE` = 1, the fault id is defined as register-injectable in MGT 42 Table 7.6, and no injection is armed; otherwise it MUST have no effect other than setting `ERRINJ_STATUS.REJECTED` = 1 and the matching `REJECT_REASON`. *Ref:* ARCH EN-ARCH-014, VER EN-VER-040. *Verify:* attempt ARM in every lifecycle state with test mode off and observe REJECTED with reason 1 and no fault.
- **EN-REG-124** [MUST] When test mode becomes inactive, and on every reset (R1, R2, R3, POR), the device MUST disarm any armed injection and clear `ERRINJ_CTRL`, `ERRINJ_PARAM0/1` and `ERRINJ_STATUS.ARMED` before the next host access completes. *Verify:* T at HDRV/FI: arm injections, then leave test mode and apply each reset; `ERRINJ_*` cleared before the next host access completes.
- **EN-REG-125** [MUST] Every firing of an armed injection MUST increment `ERRINJ_STATUS.FIRED` and MUST be reported on IF-19 (block REG, code 0x4001, severity INFO, `ctx` = fault id) and in the MGT log, so that an FI test can correlate the injected fault with the detection it expects (VER oracle O1). *Verify:* T at FI: fire an armed injection; `FIRED` increments, IF-19 event 0x4001 INFO with `ctx` = fault id and the MGT log entry exist.

### 4.6 L2 packet path

Scott added an L2 packet interface to v1 (2026-12-04, via Project Lead) so that a host OS with its own stack can use
the device as a NIC concurrently with the socket API (ARCH v0.11 Sections 5.5 and 5.6; `FEAT_L2PT`, on in every build
with `FEAT_PCIE`; SPI/QSPI only with `FEAT_PKT_SPI`). Everything in this section exists only when `CAP_FEAT.FEAT_L2PT`
= 1. Ownership of formats: HIF 12 v0.4 Section 11.2 defines the descriptor and completion layouts and the ring
mechanics (Project Lead ruling 2026-12-04), MAC 11 Section 12 defines the classifier, arbiter and offload datapath,
and the security requirements are SEC 31 Section 13.2 (EN-SEC-210 to 229). REG defines the register layout, the queue
register block, the doorbells and the `L2_ADMIN` command protocol that configure them. The driver contract is PKT 44.
Terms follow SEC and ARCH: `MAC_dev` = device-stack station address (`link.mac`), `MAC_host` = host-path address,
classifier destinations DEVICE_STACK (TO_DEVICE), HOST_L2 (TO_HOST), DUP_BOTH, DROP.

#### 4.6.1 Privileged versus driver split

Table 4.8 - L2 privilege classes (this table is the privilege column for the L2 registers; opcode privileges are
Table 9.3 column `Priv`)

| Class | Used by | Mechanism | Objects |
|---|---|---|---|
| `L2_ADMIN` (privileged) | Device-owner software: the holder of the mailbox and admin SQ (PKT 44 Section 3) | Opcodes 0x90, 0x92, 0x94, 0x96, 0x98, 0x99 (Priv `L2`), blocked by `ADMIN_LOCK.L2_LOCK` | Path enable and mode, `MAC_host`, MTU, promiscuous mode, ARP/ND owner, broadcast policy, `ALLOW_*` flags, spoof-check enables, classifier rules, host port reservations (`L2_PORT_RESERVE`), shared-IP and shared-address policy, source-MAC, VLAN and EtherType lists, TX weights and token-bucket cap, `L2_SLOWPATH_PPS`, `L2_IRQ_MAX_HZ`, queue setup (ring bases, size, location, vector, buffer size, buffer regions), persistence |
| Read-only reflection | Anyone with register access | Registers `L2_STATUS`, `L2_MAC_LO/HI`, `L2_MTU`, `L2_OFFLOAD_CAP`, `L2_RING_CAP`, `L2_LIMITS`, `L2_EPH_SHARED`, `L2_xXQ_INFO/VECTOR/HEAD/CPL`, `LINK*` | Values set by `L2_ADMIN` commands or the device |
| Driver | Packet driver (PKT 44) | Registers `L2_CTRL`, `L2_OFFLOAD_EN`, `L2_INT_*`, `L2_MC_HASH`, `L2_RSS_IND`, `L2_RSS_KEY`, `L2_xXQ_CTRL/STATUS/ITR`, doorbells `L2_TX_DB`, `L2_RX_DB`, `L2_TXC_DB`, `L2_RXC_DB` | Start/stop of queues that `L2_ADMIN` set up, doorbells, interrupts and moderation, offload enables, host-path multicast membership and all-multicast, RSS tables, per-queue LRO |

Driver-class controls can only narrow what the host path receives, select among host queues, or stop it; they can never
widen delivery to include device-stack frames, register memory for DMA, or relax the egress filter.

#### 4.6.2 Modes, classification and egress filtering

ARCH v0.11 Section 5.6 is the authority for steering behaviour; this section states what the host path observes. The
mode is `L2_ADMIN` parameter SHARED_MAC (Table 4.9; 0 SEPARATE, 1 SHARED), reflected in `L2_STATUS.MODE` (1 SEPARATE, 2 SHARED). "Interface down" in this section means that no logical interface is up (`NET_DOWN` with LIF 0xFF has completed, or `NET_UP` has not completed since the last reset); `CFG_REQUIRES_NET_DOWN` is returned otherwise. Shared-IP (parameter SHARED_IP) is an independent option that applies to either MAC mode (L3 20 Section 17.2).

Table 4.8a - What the host path receives and may send, by mode (ARCH 5.6, MAC 11 Section 12.3, SEC EN-SEC-211)

| Item | SEPARATE (default) | SHARED (one MAC address) |
|---|---|---|
| Host-path source MAC (`L2_MAC_LO/HI`) | `MAC_host` (differs from `MAC_dev`) | `MAC_dev` (station address) |
| Unicast to the host path | Destination `MAC_host`; other destinations dropped unless promiscuous; rules (host actions TO_HOST, DROP) apply after device-stack identity | Only frames that match a host rule (a host-claimed port, ARP/ND for host addresses, DHCP of the host): steering is by ownership, not by destination MAC, and unmatched unicast is DROP, not miss-to-host (SEC EN-SEC-240) |
| Device-stack frames (device IPs, flows, internal connections, DHCP of the device) | Never to the host path | Never to the host path: TO_DEVICE entries installed by NET and XPT always outrank host rules (priority 0-15 versus 16-255) |
| ARP request / NS | Target is a device-stack address: device only; any other target: host only | To the side named by `SHARED_ADDR_MASTER` for the shared address; targets that are host-only addresses: host only |
| ARP reply, NA, RA, redirect, gratuitous ARP | Unicast by destination; broadcast or multicast to both (host copy) | Same |
| Other broadcast | Per `BCAST_POLICY` (default BOTH) | Same; a TO_DEVICE entry (for example DHCP of the device) wins |
| DHCP | A reply that belongs to a device-stack client is DEVICE_STACK only; other broadcast UDP/68 and 546 may go to the host (SEC EN-SEC-237; classifier match by client identity or firmware slow path, fail-closed) | The device client's port 68 is a TO_DEVICE entry; master per `SHARED_ADDR_MASTER` |
| Multicast | Host-path membership (`L2_MC_HASH`, `L2_CTRL.ALLMULTI`) independent of the device stack's membership; a frame goes to every path whose membership matches | Same |
| IP fragments | By destination MAC (host fragments are reassembled by the host) | All fragments to the device (NET reassembles); datagrams for host-owned ports return through the stack with `from_stack` = 1 and a rebuilt L2 header (HIF 12 Section 11.2) |
| TX source IP | Not a device-stack address (unless `ALLOW_DEV_IP`) | Any shared address; the source port is a host-owned port (`SPOOF_ENABLE` bit 6, EN-REG-138) |

Shared-IP under separate MACs (`SHARED_IP` = 1, `SHARED_MAC` = 0; L3 20 Section 17.4) is a third combination: unicast classification stays by destination
MAC as in the SEPARATE column, both stacks use the same IP address(es), and NET additionally programs the TO_DEVICE entries of L3 Section 17.8 (fragments, ICMP
echo per `SHARED_ECHO`, other ICMP, device-owned and ephemeral ports) and TO_HOST entries for host reservations (`L2_PORT_RESERVE`). On
transmit the shared address is an allowed source IP, and the source port has to be a host-owned port (`SPOOF_ENABLE` bit 6) exactly as in SHARED; `ALLOW_DEV_IP` does not waive that check.
In both shared-IP combinations `SHARED_ADDR_MASTER` selects the only side that configures and defends the shared address (EN-REG-153).
| Path to path | No internal delivery unless `ALLOW_HOST_TO_DEV` or `ALLOW_DEV_TO_HOST` | Same |
| Promiscuous | Delivers frames not addressed to `MAC_host`, never a DEVICE_STACK frame or a frame to `MAC_dev` (SEC EN-SEC-218) | Same |

SHARED exists only in builds with `CAP_FEAT.FEAT_SHARED_MAC` = 1 (off by default; Project Lead ruling 2026-12-04 19:59 PT; ARCH 5.6, SEC EN-SEC-238 to 244). Host-owned ports (SHARED): the host owns every port that no TO_DEVICE entry claims (and that a TO_HOST host rule claims). The DO claims the ports the host OS binds with `L2_PORT_RESERVE` (Section 10.8; NET programs the TO_HOST steering entries, IF-31, EN-L3-628) so that the source-port check
(`SPOOF_ENABLE` bit 6) passes for them; the device ephemeral range `XPT.EPH_SHARED_LO..HI` (`L2_EPH_SHARED`) is reserved
for device connections and the host OS is required to exclude it from its own ephemeral range (EN-REG-154; PKT 44 Section 3.2; API 41
Section 9.9). Host classifier rules (`L2_RULE_SET`) are for other host classification (for example a VLAN or MAC match). Host rules use priority 16-255 and actions TO_HOST or DROP only; TO_DEVICE and DUP_BOTH entries belong to
the device stack and cannot be installed by `L2_RULE_SET`.

Egress filter (host TX): every frame passes the checks of MAC 11 Section 12.7, enabled by `SPOOF_ENABLE` (bit 0
source MAC, 1 VLAN, 2 EtherType, 3 ARP impersonation, 4 IP source, 5 ND impersonation, 6 L4 source port) and the lists of
Table 4.10; a failing frame is dropped, counted under its drop reason (Table 4.7, `DROP_CNT[53]`), completed with a
permission status and reported on IF-19. The MAC transmit scheduler (MAC 11 Section 12.6) keeps device-stack control
frames at strict priority within a token bucket, shares the rest by the weights `TX_W_STACK` : `TX_W_HOST` and the
per-queue weights, and applies `TX_RATE_CAP_MBPS`.

#### 4.6.3 L2_ADMIN parameters, lists and rules

Table 4.9 - L2_ADMIN parameters (L2_ADMIN_SET / L2_ADMIN_GET P0[15:0])

| Id | Name | Value | Default | Notes |
|---|---|---|---|---|
| 1 | MAC_HOST | MAC (P2 = octets 0-3, P3[15:0] = octets 4-5) | factory MAC + 1 | Used in SEPARATE; differs from `MAC_dev` and is not zero, broadcast or multicast (else `L2_MAC_INVALID`, EN-REG-167) |
| 2 | ENABLE | 0/1 | 0 | Enables the host path; sets `L2_STATUS.AVAILABLE`. 1 -> 0 tears down all queues |
| 3 | PROMISC | 0/1 | 0 | Visible in `L2_STATUS.PROMISC`, audited, IF-19 event |
| 4 | ALLOW_DEV_MAC | 0/1 | 0 | `MAC_dev` may be placed in the TX source-MAC list (SEPARATE) |
| 5 | ALLOW_DEV_IP | 0/1 | 0 | Egress filter passes device-stack source IPs (SEPARATE) |
| 6 | ALLOW_HOST_TO_DEV | 0/1 | 0 | Host frames for the device stack enter NET as wire ingress (SEC EN-SEC-219) |
| 7 | TX_RATE_CAP_MBPS | u32 Mb/s | 0 = link rate | Host-path token-bucket cap (SEC EN-SEC-220 b) |
| 8 | SLOWPATH_PPS | u32 frames/s | 10000 | `L2_SLOWPATH_PPS` (SEC EN-SEC-220 c) |
| 9 | IRQ_MAX_HZ | u32 /s | 1000 | `L2_IRQ_MAX_HZ`, interrupts toward the control CPU (SEC EN-SEC-220 d) |
| 10 | MTU | u32 bytes | 1500 | 576..1500, or ..9000 with `FEAT_JUMBO`; only while every queue is disabled (`L2_RING_BUSY`); reflected in `L2_MTU` |
| 11 | SHARED_MAC | 0 SEPARATE, 1 SHARED (`L2_STATUS.MODE` 2) | 0 | The single steering-mode parameter (one parameter, not two). 1 only with `CAP_FEAT.FEAT_SHARED_MAC` = 1 (else `NOT_SUPPORTED`, the L3 `ST_UNSUPP`), `ADMIN_LOCK.SHARED_MAC_OFF` = 0 (else `PERMISSION`, RESULT1 = 2) and `L2_LOCK` = 0 (else `PERMISSION`, RESULT1 = 1); changes only while the interface is down (Section 4.6.2) (else `CFG_REQUIRES_NET_DOWN`) and every queue is disabled (`L2_RING_BUSY`); changes `L2_MAC_LO/HI` and raises `CFG_CHANGED` (class N, EN-L3-644) |
| 12 | BCAST_POLICY | 0 BOTH, 1 DEV_ONLY, 2 HOST_ONLY | 0 | Other-broadcast steering (ARCH 5.6) |
| 13 | (reserved) | - | 0 | Formerly ARP_OWNER (ARCH 5.6). Replaced by SHARED_ADDR_MASTER (parameter 22, opposite polarity: ARP_OWNER 0 = device stack = SHARED_ADDR_MASTER 1 DEVICE) so that one parameter selects the single side that answers ARP/NS, runs DAD/ACD and DHCP/SLAAC and takes the address configuration; the id is not reused; reads 0, writes are ignored with `NOT_SUPPORTED` (OI-REG-37) |
| 14 | MISS_ACT | 3 DROP (fixed) | 3 | Unmatched SHARED unicast frames are dropped (SEC EN-SEC-240); a write of 0 or 1 completes with `L2_RULE_CONFLICT`; ARCH 5.6 and MAC 12.3 still say TO_HOST (OI-REG-29) |
| 15 | TX_W_STACK | 1-15 | 1 | MAC TX weight of the device stack (MAC 11 `MAC_TX_W_STACK`) |
| 16 | TX_W_HOST | 1-15 | 1 | MAC TX weight of the host class; a pair giving the device stack less than 25 % (TX_W_HOST > 3 x TX_W_STACK) is refused with `INVALID_FIELD` (RESULT1 = 4; ARCH EN-ARCH-034) |
| 17 | SPOOF_ENABLE | bit mask (Section 4.6.2) | 0x7F | Clearing a bit sets `L2_STATUS.ALLOW_ANY`; audited |
| 18 | UNTAG_OK | 0/1 | 1 | Untagged host frames pass the VLAN check (MAC `MAC_PKT_CFG.UNTAG_OK`) |
| 19 | ALLOW_DEV_TO_HOST | 0 (fixed in v1) | 0 | Reserved in v1: no device-to-host hairpin (L3 20 Section 17.1; ARCH 5.6 lists the flag, OI-REG-30); a write of 1 completes with `NOT_SUPPORTED`; reads 0 |
| 0x100 + q | TXQ_WEIGHT[q] | 1-15 | 1 | DWRR weight of host TX queue q (`MAC_PKT_TXQ_W[q]`) |
| 20 | SHARED_MAC_LOCK | write 1 | 0 | Sets `ADMIN_LOCK.SHARED_MAC_OFF` (the sticky lock, not a second enable), forces SHARED_MAC to 0 if it was 1, and completes only with the interface down (Section 4.6.2) (else `CFG_REQUIRES_NET_DOWN`); a write of 0 completes with `PERMISSION` (the lock is cleared only by `SEC_OWNER_UNLOCK` / `SEC_OWNER_CLAIM`; EN-REG-155) |
| 21 | SHARED_IP | 0 / 1 | 0 | Shared-IP: both paths use the same IP address(es) (under separate MACs, or under SHARED_MAC). Changes only while the interface is down (Section 4.6.2) (else `CFG_REQUIRES_NET_DOWN`), blocked by `L2_LOCK` (`PERMISSION`, RESULT1 = 1); class N; NET rebuilds the coexistence state at the next link up (EN-L3-600; SEC EN-SEC-239). `ALLOW_DEV_IP` does not waive the shared-IP source-port check |
| 22 | SHARED_ADDR_MASTER | 0 HOST, 1 DEVICE | 0 | Who configures and defends a shared address (address, prefix, routers, DNS, DAD/ACD, DHCP/SLAAC); class N, `L2_LOCK`, link down (EN-L3-613). Exactly one side does (EN-PKT-033); in SHARED mode this is the ARP/ND owner of parameter 13 (a write to either keeps the other equal) |
| 23 | SHARED_ECHO | 0 HOST, 1 DEVICE | 0 | Who answers ICMP/ICMPv6 echo for a shared address; class N (EN-L3-617) |

Table 4.10 - L2 lists (L2_LIST_SET / L2_LIST_GET P0[7:0]); a SET replaces the whole list

| Id | List | Entry | Capacity | Default |
|---|---|---|---|---|
| 1 | TX source-MAC allow list (`MAC_PKT_SA_ALLOW`) | 8 bytes: MAC octets 0-5, 2 bytes 0 | 4 | { host-path MAC } |
| 2 | VLAN allow list (RX rules and TX filter, `MAC_PKT_VID_ALLOW`) | u16 VLAN id (1..4094) | 8 | empty (untagged only, per `UNTAG_OK`) |
| 3 | TX EtherType policy (`MAC_PKT_ETYPE`) | 4 bytes: u16 EtherType, u8 action (0 deny, 1 allow), u8 0 | 8 | { 0x8808 deny, 0x8809 deny }; others allowed |

Table 4.11 - Classifier rule record (48 bytes, little-endian; L2_RULE_SET In BUF / INLINE; L2_RULE_GET Out BUF returns
64 bytes: this record, then `u32 hits`, `u64 octets`, 4 bytes 0 = counters of EN-MAC-287)

| Offset | Size | Field | Values |
|---|---|---|---|
| 0 | 2 | VALID | Bit n marks the match field n as used: 0 DST_MAC, 1 VID, 2 ETHERTYPE, 3 IP_VER, 4 IP_PROTO, 5 DST_IP, 6 PORT, 7 ICMP_TYPE; unused fields are 0 and match anything |
| 2 | 1 | ACTION | 1 TO_HOST, 3 DROP (0 and 2 are rejected with `L2_RULE_CONFLICT`) |
| 3 | 1 | QUEUE | RX queue for TO_HOST, 0 .. `NUM_RXQ` - 1, or 0xFF = RSS (if `FEAT_RSS`; else default queue 0) |
| 4 | 1 | PRIORITY | 16..255; lower value wins, ties by lower index; 0-15 are reserved for device-stack entries |
| 5 | 1 | ENABLE | 0 / 1 |
| 6 | 2 | VID | VLAN id (untagged frames match VID 0 when VALID bit 1 is set) |
| 8 | 2 | ETHERTYPE | EtherType |
| 10 | 1 | IP_VER | 4 or 6 |
| 11 | 1 | IP_PROTO | IP protocol (IPv6: final next header after at most two extension headers) |
| 12 | 1 | PREFIX_LEN | 0-32 (IPv4) or 0-128 (IPv6) |
| 13 | 1 | ICMP_TYPE | ICMP / ICMPv6 type |
| 14 | 2 | PORT_LO | Destination port, lower bound |
| 16 | 2 | PORT_HI | Destination port, upper bound (equal to PORT_LO for an exact port) |
| 18 | 6 | DST_MAC | Destination MAC |
| 24 | 16 | DST_IP | Destination IP, network order (IPv4 in the first 4 bytes) |
| 40 | 8 | - | 0 |

`L2_RING_CAP.NUM_RULES` is `N_STEER` (at least 32), shared with the device stack; host rules and port reservations draw on the entries left after the device-stack set (L3 20 Section 17.8: reservations never fail because of `N_STEER`, a host rule fails with `NO_RESOURCES` RESULT1 = capacity left). The firmware maps a host rule to a MAC steering entry (IF-31, writer MGT) and swaps
the bank atomically (EN-MAC-286). A rule never applies to a DEVICE_STACK frame. The MAC classifier TYPE 4 match (protocol, destination IP, destination port) is the combination VALID bits 3-6 (`IP_VER`, `IP_PROTO`, `DST_IP` with `PREFIX_LEN` 32 or 128, `PORT_LO..PORT_HI`): the destination IP is part of the record (offset 24), so the shared-IP port rules of L3 20 Section 17.8 (B11-B13) need no other field. The same record serves device-stack entries that the firmware programs through IF-31.

#### 4.6.4 Queues, doorbells and completion (formats in HIF 12)

The descriptor ring, completion ring, descriptor and completion formats, the phase bit and the DMA mechanics are HIF 12
Section 11 (Project Lead ruling: HIF owns the formats). REG adds the following, adopting HIF's proposals (OI-HIF-05,
OI-REG-23):

- **Queues.** `NUM_TXQ` TX queues and `NUM_RXQ` RX queues (1-16 each; default 4 + 4 on PCIe, 1 + 1 on SPI/QSPI with
  `FEAT_PKT_SPI`), each with a descriptor ring and a completion ring of the same depth (HIF 12 Section 11.3). Queue q
  of each direction has a 64-byte register block: TX at 0x4000 + 64 q, RX at 0x4400 + 64 q (Table 4.2 rows `L2_TXQ_*`,
  `L2_RXQ_*`). Setup is by L2_RING_SETUP; the host never writes ring addresses into registers.
- **Doorbells** (the doorbell page, EN-REG-008): `L2_TX_DB[q]` at 0x1200 + 8 q and `L2_RX_DB[q]` at 0x1204 + 8 q publish
  the descriptor ring tail (TX: frames posted; RX: empty buffers posted); `L2_TXC_DB[q]` at 0x1300 + 8 q and
  `L2_RXC_DB[q]` at 0x1304 + 8 q publish the completion ring head (the host consumer index of completions). Tails and
  heads are free-running 16-bit counters (HIF 12 Section 11.3).
- **Interrupts.** Each queue's completion ring has a cause bit in `L2_INT_TXQ` / `L2_INT_RXQ`, moderated by its `ITR`
  (USECS, FRAMES) and signalled on its MSI-X vector (`L2_xXQ_VECTOR`, chosen by L2_RING_SETUP) on PCIe; without MSI-X
  (MSI, INTx, SPI/QSPI pin) all causes are summarised in `INT_STATUS.L2` and the driver reads `L2_INT_*`.
- **Vectors.** `CAP1.MAX_VECTORS` = `N_HQ` + 2 + `NUM_RXQ` + `NUM_TXQ` (HIF 12), at most 64.

Queue states (PKT 44 Section 5.2): UNSET (reset), CONFIGURED (after L2_RING_SETUP, `L2_xXQ_INFO` valid), RUNNING
(`ENABLE` = 1), ERROR (`STATUS.ERROR` = 1, ring stopped). Reaching UNSET again needs L2_RING_TEARDOWN, R2 or R3.

Table 4.12 - Queue `STATUS.ERR_CODE`

| Code | Meaning | Queue |
|---|---|---|
| 0 | none | both |
| 1 | descriptor malformed (reserved bits, bad chain, flags without the offload enabled) | both |
| 2 | DMA error (bus error, completion abort) | both |
| 3 | doorbell index beyond the ring | both |
| 4 | frame longer than `L2_MTU.MAX_FRAME` | TX |
| 5 | offload requested but not enabled in `L2_OFFLOAD_EN` | TX |
| 6 | buffer too small and the frame cannot span buffers | RX |
| 7 | queue not set up | both |
| 8 | doorbell moved backwards or more than the ring size forward (SEC EN-SEC-226) | both |
| 9 | buffer outside the registered regions | both |
| 10 | completion head moved backwards or beyond the completions produced | both |

#### 4.6.5 Offloads (OI-VER-31)

`L2_OFFLOAD_CAP` is what the build implements; `L2_OFFLOAD_EN` is what the driver turned on. Bits marked tag are 1 only
if the feature tag of ARCH Section 2 is built (EN-REG-148); the bits marked "always" in Table 4.13 are 1 in every build with `FEAT_L2PT`
(EN-ARCH-031).

Table 4.13 - Offload bits (`L2_OFFLOAD_CAP` bit n = `L2_OFFLOAD_EN` bit n)

| Bit | Name | Tag | Default `EN` | Effect when enabled (formats HIF 12 Section 11.2; datapath MAC 11 Section 12.8) |
|---|---|---|---|---|
| 0 | RX_CSUM_IPV4 | always | 0 | RX completion reports the IPv4 header checksum result (not checked / good / bad) |
| 1 | RX_CSUM_L4 | always | 0 | RX completion reports TCP/UDP checksum results over IPv4 and IPv6 |
| 2 | TX_CSUM_IPV4 | always | 0 | TX descriptor CSUM mode 1 or 2 inserts the IPv4 header checksum |
| 3 | TX_CSUM_L4 | always | 0 | TX descriptor CSUM mode 2 or 3 inserts the TCP/UDP checksum (IPv4, IPv6) |
| 4 | TSO_IPV4 | `FEAT_TSO` | 0 | TX descriptor TSO with an IPv4 frame is segmented by `MSS` |
| 5 | TSO_IPV6 | `FEAT_TSO` | 0 | As bit 4 for IPv6 |
| 6 | LRO | `FEAT_LRO` | 0 | Per-queue `L2_RXQ_CTRL.LRO_EN` may coalesce in-order TCP segments (disabled at run time by default, ARCH EN-ARCH-031) |
| 7 | VLAN_STRIP | always | 0 | One 802.1Q tag is removed into the RX completion `VLAN_TCI`; off: the tag stays in the frame |
| 8 | VLAN_INSERT | always | 0 | TX descriptor `VLAN_INS` inserts a tag (subject to the VLAN allow list) |
| 9 | RSS | `FEAT_RSS` | 0 | Rules with `QUEUE` = 0xFF and the default steering use the Toeplitz hash, `L2_RSS_KEY` and `L2_RSS_IND` to choose the RX queue; hash in the completion |
| 10 | SG | always | 1 | A frame may span up to `L2_LIMITS.MAX_TX_SG` TX descriptors; RX frames may span buffers (completion `NBUF`) |
| 11 | USO | `FEAT_TSO` (optional) | 0 | UDP segmentation; reads 0 unless HW 12 / MAC 11 implement it (OI-REG-31) |

Constraints: RX-side bits (0, 1, 6, 7, 9) change only while `L2_CTRL.RX_EN` = 0 and TX-side bits (2-5, 8, 11) apply to
frames posted after the write; a write that sets a bit whose `CAP` bit is 0 is ignored (the bit reads 0); a TX
descriptor that requests a disabled offload stops the queue with `ERR_CODE` 5.

#### 4.6.6 Requirements

- **EN-REG-132** [MUST] [FEAT_L2PT] When `CAP_FEAT.FEAT_L2PT` = 0 every L2 register (Section 4.6) MUST read 0 and ignore writes, and every L2 opcode MUST complete with `NOT_SUPPORTED`; when `L2_STATUS.AVAILABLE` = 0 writes to `L2_CTRL`, the queue registers and the L2 doorbells MUST be ignored. *Verify:* T at DEMU/HDRV: build with and without the tag; read-back is 0 and no side effects.
- **EN-REG-133** [DELETED] Superseded by EN-REG-138: steering configuration moved from registers to `L2_ADMIN` commands (SEC EN-SEC-217).
- **EN-REG-134** [MUST] [FEAT_L2PT] A doorbell write whose tail is beyond the ring (see EN-REG-140) or `L2_xXC_DB` write whose head is beyond the completions produced MUST stop that queue with the `ERR_CODE` of Table 4.12, set `L2_INT_MISC.QUEUE_ERROR` and be counted (`hif.db_invalid`); other queues and the socket queues MUST be unaffected. *Verify:* T at HDRV/FI: write invalid doorbells on one queue while socket traffic runs; only that queue stops, socket flows continue.
- **EN-REG-135** [DELETED] Superseded by EN-REG-139 (ring teardown timing and safe-default restoration, SEC EN-SEC-225).
- **EN-REG-136** [MUST] [FEAT_L2PT] L2 path traffic MUST NOT consume socket handles, socket buffers or TLS sessions, and frames queued for one path MUST NOT block the other path (separate RX buffering and TX queues per path). *Ref:* ARCH EN-ARCH-010. *Verify:* T at PERF/DEV: saturate the host path and check socket goodput and handle availability per SEC EN-SEC-220.
- **EN-REG-137** [MUST] [FEAT_L2PT] Every object in the `L2_ADMIN` row of Table 4.8 MUST be changeable only by an opcode with Priv `L2` submitted on the mailbox or admin SQ; I/O SQs, L2 queues and driver-class registers MUST NOT be able to change it, and while `ADMIN_LOCK.L2_LOCK` = 1 those opcodes MUST complete with `PERMISSION` (RESULT1 = 1). *Ref:* SEC EN-SEC-217, EN-SEC-227. *Verify:* T at HDRV (SEC): attempt each object from an I/O SQ, a driver register and a locked admin SQ; all fail with no effect.
- **EN-REG-138** [MUST] [FEAT_L2PT] The device MUST classify each received frame exactly once as in Section 4.6.2, and an L2_RULE_SET, L2_LIST_SET or L2_ADMIN_SET that would deliver a DEVICE_STACK frame or a frame for `MAC_dev` to the host path (except as `MODE` SHARED defines), or let the host path transmit with `MAC_dev` or a device-stack address without the matching ALLOW flag, MUST complete with `L2_RULE_CONFLICT` and change nothing. *Ref:* SEC EN-SEC-211, EN-SEC-214. *Verify:* T at DEV/CONF: scripted frames per row of Table 4.8a in both modes; rejected configurations leave the tables unchanged.
- **EN-REG-139** [MUST] [FEAT_L2PT] On queue disable (`ENABLE` 1 -> 0 or L2_RING_TEARDOWN), FLR, R2, R3, a queue error or loss of the host bus the device MUST stop DMA on the affected queues within 100 us, discard in-flight descriptors, return their buffers to the packet pools, reset HEAD and the doorbell indexes, ignore doorbells until the queue is set up and enabled again and post no further completions; R2 and R3 MUST also clear every queue setup and return the classifier and egress filter to the safe default (`L2_STATUS.SAFE_DEFAULT` = 1) unless a configuration saved by L2_ADMIN_SAVE is reloaded, with no frame delivered to the host path in between. *Ref:* SEC EN-SEC-225; MGT EN-MGT-029. *Verify:* T at FI/DEMU: trigger each event under traffic; measure DMA stop time <= 100 us, no completion after the event, SAFE_DEFAULT = 1.
- **EN-REG-140** [MUST] [FEAT_L2PT] A doorbell value that moves the tail backwards past HEAD or more than the ring size forward MUST stop that queue with `ERR_CODE` = 8 and cause no DMA. *Ref:* SEC EN-SEC-226. *Verify:* T at HDRV (SEC): write tails at ring size + 1 ahead and behind; queue stops, no bus access outside the ring.
- **EN-REG-141** [MUST] [FEAT_L2PT] The device MUST copy each descriptor into internal storage before use, validate it (buffer wholly inside a region registered by L2_RING_SETUP, length <= `L2_MTU.MAX_FRAME`, reserved bits 0), perform no DMA for an invalid descriptor, complete it with an error status, stop the queue (`ERR_CODE` 1 or 9), count it and raise an IF-19 event; it MUST NOT use ATS or PRI. *Ref:* SEC EN-SEC-222, EN-SEC-223. *Verify:* T at HDRV (SEC): fuzz descriptors including TOCTOU modification after fetch; bus monitor shows no access outside registered regions.
- **EN-REG-142** [MUST] [FEAT_L2PT] No L2 register, descriptor, completion, status, error code or trace record MAY contain a device-internal address (PBM cell, SRAM or bus address); DEV-located queues and buffers MUST be identified by buffer handles or offsets into the host-visible device-memory window (Section 3), never raw device addresses, and on SPI/QSPI the window MUST expose only the L2 rings, their buffer slots and the doorbells. *Ref:* SEC EN-SEC-224; HIF 12 conflict logged as OI-REG-23. *Verify:* I and T: review every host-visible L2 structure; scan the window for internal address values.
- **EN-REG-143** [MUST] [FEAT_L2PT] Every successful state-changing L2_ADMIN opcode, every PROMISC change and every queue ERROR MUST create an MGT audit entry (MGT 42 Section 6) and an IF-19 event, and `L2_STATUS.PROMISC`, `SAFE_DEFAULT`, `ALLOW_ANY` and `L2_LOCKED` MUST reflect the current state at all times. *Ref:* SEC EN-SEC-218, EN-SEC-228. *Verify:* T at HDRV: perform each change and compare audit log, event and status bits.
- **EN-REG-146** [MUST] [FEAT_L2PT] SEPARATE mode MUST always be implemented; SHARED mode (Table 4.9 SHARED_MAC = 1) MUST be implemented if and only if `CAP_FEAT.FEAT_SHARED_MAC` = 1, and a request to enter it MUST be refused when the tag is off, when `ADMIN_LOCK.L2_LOCK` or `SHARED_MAC_OFF` is set, or while the link is administratively enabled; a MODE or ENABLE change MUST NOT reset, delay beyond one frame time, or drop frames of the device path (ARCH EN-ARCH-030); in SHARED, unmatched unicast MUST be dropped and host rules MUST use priority 16-255 and actions TO_HOST or DROP so that device-stack TO_DEVICE entries always outrank them. *Ref:* ARCH EN-ARCH-030, EN-ARCH-032, EN-ARCH-033; SEC EN-SEC-238, EN-SEC-240; MAC EN-MAC-280. *Verify:* T at DEV (TOPO-9): a build with the tag off refuses MODE 2 (`NOT_SUPPORTED`); with the tag on, enter SHARED with the link up (refused), down (accepted) and under `SHARED_MAC_OFF` (refused); switch modes under TLS traffic; unmatched unicast never reaches a host queue; a rule with priority < 16 or ACTION 0/2 is rejected.
- **EN-REG-147** [MUST] [FEAT_L2PT] The queue register blocks, doorbells and completion-head doorbells MUST be at the offsets of Section 4.6.4 and Table 4.2, a queue MUST accept `ENABLE` = 1 only in state CONFIGURED, and `ENABLE` 0 -> 1 MUST reset the queue's HEAD, completion index and phase to their initial values. *Ref:* HIF 12 Section 11.3. *Verify:* T at HDRV/DEMU: register offset test per queue index 0..15; enable from UNSET fails with `ERR_CODE` 7.
- **EN-REG-148** [MUST] [FEAT_L2PT] `L2_OFFLOAD_CAP` bits 4, 5 and 11 MUST read 1 only if `CAP_FEAT.FEAT_TSO` = 1, bit 9 only if `FEAT_RSS` = 1 and bit 6 only if `FEAT_LRO` = 1; bits 0-3, 7, 8 and 10 MUST read 1 in every build with `FEAT_L2PT`; and `L2_OFFLOAD_EN` MUST reset to the value in Table 4.13 and ignore writes to bits whose `CAP` bit is 0. *Ref:* ARCH EN-ARCH-031. *Verify:* T at HDRV/DEMU: builds with each tag on and off; read CAP and EN, write all ones to EN, read back.
- **EN-REG-149** [MUST] [FEAT_RSS] With `RSS` enabled the device MUST select the RX queue as `L2_RSS_IND[hash mod 128]` (low 8 bits, then taken modulo `NUM_RXQ`) for frames whose action `QUEUE` is 0xFF or that follow the default steering, using the 40-byte `L2_RSS_KEY` as the Toeplitz key over the fields of MAC 11 Section 12.8; with `RSS` disabled all such frames MUST go to RX queue 0. *Ref:* MAC EN-MAC-300. *Verify:* T at DEV/HDRV: compare queue choice with a software Toeplitz reference for IPv4/IPv6 TCP/UDP vectors including the Microsoft test vectors.
- **EN-REG-150** [MUST] [FEAT_LRO] `L2_RXQ_CTRL.LRO_EN` MUST reset to 0 and have effect only when `L2_OFFLOAD_EN.LRO` = 1; the device MUST NOT coalesce across a sequence gap, a checksum failure or a flag change, and each coalesced completion MUST report the segment count. *Ref:* MAC EN-MAC-301; ARCH EN-ARCH-031. *Verify:* T at DEV/HDRV: in-order, gapped and bad-checksum TCP streams with LRO on and off; coalescing only for the in-order stream.
- **EN-REG-151** [MUST] [FEAT_L2PT] L2_ADMIN_SET of TX_W_STACK / TX_W_HOST giving the device stack less than 25 % of the contended link rate (TX_W_HOST > 3 x TX_W_STACK) MUST fail with `INVALID_FIELD` (RESULT1 = 4) and change nothing. *Ref:* ARCH EN-ARCH-034; SEC EN-SEC-220. *Verify:* T at HDRV: set 1:3 (accepted) and 1:4 (rejected); PERF with both paths saturated shows the device share >= 25 %.
- **EN-REG-152** [MUST] [FEAT_L2PT] REG MUST expose, for each link instance 0 .. `CAP_LINK.N_LINKS` - 1, the `LINK_INFO`, `LINK_CAPS`, `LINK_SPEED`, `LINK_MTU` and `LINK_MAC_*` registers (type code 0 Ethernet, 1 IEEE 802.11, others reserved), mirroring IF-29 `link_caps` and link events, and a host driver that uses only these registers and the link-independent commands MUST work unchanged on any link type. *Ref:* ARCH EN-ARCH-037, EN-ARCH-028. *Verify:* T at HDRV: read the records on an Ethernet build and on a build with a stub link type.
- **EN-REG-153** [MUST] [FEAT_L2PT] In every mode in which the host path and the device stack share an IP address (SHARED_IP = 1 or SHARED_MAC = 1) L2_ADMIN_SET SHARED_ADDR_MASTER MUST select exactly one side to answer ARP/NS, run DAD/ACD and run DHCP for the shared address, and the device MUST NOT let the other side do so (the non-owner's ARP/ND replies and DHCP messages are dropped by the egress filter and counted). *Ref:* ARCH EN-ARCH-033. *Verify:* T at CONF (TOPO-9): ARP/ND/DHCP traces for each owner; one responder per address, no duplicate replies.
- **EN-REG-154** [MUST] [FEAT_L2PT] When `L2_ADMIN` `SHARED_IP` = 1 or `SHARED_MAC` = 1, `L2_EPH_SHARED` MUST hold `XPT.EPH_SHARED_LO` and `XPT.EPH_SHARED_HI` (the device range `tcp.ephemeral_low`/`high`) from the moment the setting takes effect and before any host queue is enabled, and 0 / 0 otherwise; the packet driver MUST exclude that range from the host OS ephemeral port range before it enables a queue (PKT 44 EN-PKT-032). *Ref:* ARCH EN-ARCH-033; L3 20 EN-L3-600. *Verify:* T at DEV (TOPO-9): read `L2_EPH_SHARED` in each combination; a host connect from a port inside the range is refused by the driver and, if forced, dropped by the egress source-port check (DropCode 0x06A7).
- **EN-REG-155** [MUST] [FEAT_SHARED_MAC] `ADMIN_LOCK.SHARED_MAC_OFF` MUST be stored persistently by firmware, MUST survive R1, R2, R3, POR and clearing of other `ADMIN_LOCK` bits, MUST force SHARED mode off at the moment it is set and MUST be cleared only by a successful `SEC_OWNER_UNLOCK` or `SEC_OWNER_CLAIM` (an authenticated `SecToken`, Section 10.7); L2_ADMIN parameter 20 MUST set it and MUST refuse to clear it. *Ref:* SEC EN-SEC-243; ARCH EN-ARCH-032. *Verify:* T at HDRV (SEC): set the lock in SHARED mode (mode returns to SEPARATE), apply R1/R2/R3 and a power cycle (still set), attempt clears by every other path (refused), clear with a valid UNLOCK token.
- **EN-REG-156** [MUST] [FEAT_L2PT] A host-path frame dropped by the egress filter or the token bucket MUST complete (HIF 12 TX completion `STATUS`) with the single status class `PERMISSION`, MUST be counted in `DROP_CNT[53]` and the per-reason counters, and MUST NOT carry a rule index, allow-list or deny-list content or any other filter state in the completion, an event or a register other than the aggregate counters; it MUST NOT complete as success. *Ref:* SEC EN-SEC-232 (answers PKT OI-PKT-05). *Verify:* T at HDRV (SEC): send a frame for each egress-filter reason; every completion is `PERMISSION`, identical in all other bits, counters increment.
- **EN-REG-157** [MUST] `SEC_OWNER_UNLOCK`, `SEC_OWNER_CLAIM` and `SEC_TM_ENTER` MUST have privilege class FW (blocked by `ADMIN_LOCK.FW_LOCK`); `SEC_TM_EXIT` MUST have no privilege class and MUST NEVER be blocked by any `ADMIN_LOCK` bit; `SEC_OWNER_CLAIM` MUST be mailbox-only and accepted only while `SEC_STATUS.OWNER_STATE` = UNLOCKED (`DEV_STATUS.RECOVERY_MODE` = 1 alone is not sufficient; a firmware-recovery boot with `OWNER_STATE` = OWNED completes it with `SEC_WRONG_STATE`); `SEC_TM_ENTER` MUST also require `SEC_STATUS.LIFECYCLE` = TEST (`SEC_WRONG_STATE` otherwise, no change). *Ref:* SEC EN-SEC-230 (answers OI-REG-25). *Verify:* T at HDRV (SEC): each opcode with `FW_LOCK` set and clear, in OWNED, UNLOCKED and recovery-boot states and in each lifecycle; TM_EXIT always succeeds.
- **EN-REG-158** [MUST] Every `SecToken` MUST carry both an ECDSA P-384 signature (`sig_classic_len` = 96) and an ML-DSA-65 signature (`sig_pq_len` = 3,309); a token with either length 0 or any other value MUST complete with `SEC_AUTH_FAILED`; the `SecChallenge` is 72 bytes, the `SecToken` header 56 bytes, `device_id` is the 16-byte OTP unique id in bytes 0-15 with bytes 16-31 zero; UNLOCK `flags` bit 0 (formerly `KEEP_DATA`) is reserved, MUST be 0 and MUST be ignored, and an ownership transfer MUST always wipe (SEC EN-SEC-231, OI-SEC-34). *Ref:* SEC EN-SEC-231 (answers OI-REG-26). *Verify:* T at HDRV (SEC): tokens with each length combination (0/3309, 96/0, wrong sizes) fail with `SEC_AUTH_FAILED`; a valid token succeeds; UNLOCK with bit 0 set behaves as with bit 0 clear and always wipes.
- **EN-REG-159** [MUST] For each link n < `CAP_LINK.N_LINKS` with an external PHY, `LINK_PHY_ID` and `LINK_PHY_STATUS` MUST reflect the identifier discovery that the link-management service performs after every `PHY_RST_N` release (before other management, IFC IF-02), `LINK_PHY_ID` MUST read 0 and `ID_VALID` 0 until it succeeds, a missing or silent PHY MUST set `MDIO_TIMEOUT` within the PHY 10 timeout and MUST NOT hang any other register access, and `LINK_CAPS` MUST be filled from the PHY abilities (speeds, EEE, FEC, pause). *Ref:* ARCH EN-ARCH-044; IFC EN-IFC-038. *Verify:* T at DEV/HDRV: PHY BFM with and without an identifier, silent PHY, PHY reset during traffic; register contents follow the BFM and `MDIO_TIMEOUT` is set for the silent PHY.
- **EN-REG-160** [MUST] The link-independent opcodes `LINK_GET` (0x34), `LINK_SET` (0x35), `PHY_MDIO` (0x36) and `PHY_CTRL` (0x37) MUST behave as in Section 10.9, MUST be available in every lifecycle state, MUST NOT be gated by test mode (ARCH EN-ARCH-021, IFC IF-02), MUST use privilege CFG for every operation that changes state or writes to the PHY, and MUST complete with `NOT_SUPPORTED` for an operation the link type does not offer; link-specific commands MUST use only 0x9C-0x9F. *Ref:* ARCH EN-ARCH-037; IFC IF-02. *Verify:* T at HDRV/DEV: each operation on an Ethernet link and on a stub link type; privilege failures with `CFG_LOCK`; operation list unchanged between lifecycle states.
- **EN-REG-161** [MUST] HIF MUST route each fetched SQE and each mailbox command by opcode range (Table 9.3): 0x40-0x8F and 0xA0-0xBF to the socket engine (IF-13 instance 0), and 0x00-0x3F, 0x90-0x9F and 0xC0-0xFF to REG and MGT (IF-13 instance 1, then IF-15), with completions and events returning through HIF to the selected CQ; the packet queues (Section 4.6.4) MUST NOT use IF-13. *Ref:* IFC IF-13 v0.2, EN-IFC-037; HIF OI-HIF-03 (answers OI-REG-08). *Verify:* T at BLK/HDRV: submit one opcode from each range on the admin SQ and an I/O SQ; the IF-13 monitor shows instance 0 or 1 as stated and no packet queue traffic on IF-13.
- **EN-REG-162** [MUST] Pool names in every REG register, status and counter description MUST be the IFC pool names `PKT_RX` and `PKT_TX` (frames to and from the host path); L2 queue setup failure for lack of pool quota MUST complete with `NO_MEMORY`. *Ref:* ARCH OI-ARCH-31; MEM 13. *Verify:* I of Tables 4.2, 4.3 and 11.1 for pool names; T at HDRV: set up queues until the `PKT_RX`/`PKT_TX` quota is exhausted; `NO_MEMORY`.
- **EN-REG-163** [MUST] [FEAT_L2PT] `L2_LIMITS`, `L2_RING_CAP` and `L2_OFFLOAD_CAP` MUST report per build, not per link, and the per-link records (`LINK*`) MUST report per link; for `N_LINKS` > 1 the host-path queues are shared by all links (the `link_id` is in the descriptors, HIF 12 and IF-25). *Ref:* ARCH EN-ARCH-037; IFC IF-25. *Verify:* T at DEV (stub second link): queue registers unchanged, `LINK*` per link, frames carry the link id.
- **EN-REG-164** [MUST] [FEAT_L2PT] `L2_STATUS.MODE`, `BCAST_POLICY`, `SHARED_ADDR_MASTER` and the `L2_ADMIN` steering parameters MUST apply per link instance (`P0[27:24]` link id) and `L2_STATUS` MUST reflect link 0 (the others through `L2_ADMIN_GET`). *Ref:* ARCH Section 5.6 (mode per link instance). *Verify:* T at DEV (stub second link): set SHARED_MAC and SHARED_ADDR_MASTER per link; `L2_ADMIN_GET` returns per-link values.
- **EN-REG-165** [MUST] [FEAT_L2PT] `L2_PORT_RESERVE` MUST keep up to `L2_LIMITS.HOST_RES_MAX` (default 64) reservations per link, volatile (cleared by interface down (`NET_DOWN`), by R2 and by R3), reject an overlap with a device-owned port or the device ephemeral range with `CFG_CONFLICT` and a full table with `NO_RESOURCES`, accept it only on the mailbox or admin SQ and while `L2_LOCK` = 0, and make NET program the matching TO_HOST steering entries before completing RESERVE (publish before first packet) and remove them on RELEASE; a reservation MUST NOT fail because the steering table is full. *Ref:* L3 20 EN-L3-628, EN-L3-629, EN-L3-631; SEC EN-SEC-234. *Verify:* T at DEV (TOPO-9): reserve, release, overlap, full, `NET_DOWN` and R2 cases return the stated statuses; rule-set readback shows the entries; a frame for a reserved port reaches the host only after RESERVE completes.
- **EN-REG-166** [MUST] [FEAT_L2PT] The L2_ADMIN parameters SHARED_MAC (11), SHARED_IP (21), SHARED_ADDR_MASTER (22) and SHARED_ECHO (23) MUST default to 0, MUST be accepted only while the interface is down (Section 4.6.2) (`CFG_REQUIRES_NET_DOWN` otherwise), MUST be refused with `PERMISSION` while `L2_LOCK` = 1 (SHARED_ECHO excepted: class N only), MUST take effect at the next link up with NET rebuilding its coexistence state, and the withdrawn `l2.*` keys (0x0B01-0x0B07) MUST NOT exist. *Ref:* L3 20 EN-L3-600, EN-L3-613, EN-L3-617, EN-L3-644; SEC EN-SEC-238, EN-SEC-239. *Verify:* T at DEV (TOPO-9): set each parameter with the link up (refused), down (accepted, applied at next up) and under `L2_LOCK`; CONFIG_GET of 0x0B01-0x0B07 returns `CFG_UNKNOWN_KEY`.
- **EN-REG-167** [MUST] [FEAT_L2PT] `L2_ADMIN_SET` MUST refuse any combination in which `MAC_host` equals `MAC_dev` unless SHARED_MAC = 1 (`L2_MAC_INVALID`), and with SHARED_MAC = 1 the `MAC_HOST` parameter MUST be ignored for the host-path source address (`L2_MAC_LO/HI` reads `MAC_dev`). *Ref:* L3 20 EN-L3-600; SEC EN-SEC-217, EN-SEC-238. *Verify:* T at DEV: set `MAC_HOST` equal to `MAC_dev` in both modes; refused in SEPARATE, address register reads `MAC_dev` in SHARED.

## 5. Device state machine

### 5.1 States

`DEV_STATUS.STATE` encoding. ARCH 8.3 device states map as shown; READY, ENABLING, RUN and DISABLING are REG
sub-states of ARCH `READY` (OI-REG-04 asks the Systems Architect to adopt this refinement).

| Code | State | ARCH state | Host may use | Meaning |
|---|---|---|---|---|
| 0 | OFF | OFF | ID block only (if the bus responds) | Reset asserted or power-up in progress. |
| 1 | BOOT | BOOT | ID, CTRL (read), HLTH | BOOT authenticating/starting firmware. |
| 2 | READY | READY | All registers, mailbox | Firmware running; queues disabled; persisted configuration applied. |
| 3 | ENABLING | READY | All registers, mailbox | Admin queue being brought up after ENABLE 0->1. |
| 4 | RUN | READY | Everything | Admin and I/O queues operational. |
| 5 | DISABLING | READY | Registers, mailbox (NOP, IDENTIFY only) | ENABLE 1->0 or R2 in progress: aborting commands, releasing sockets. |
| 6 | IDLE | IDLE | Everything (first access may add wake latency) | Clock-gated, wake on packet or doorbell (MEM 13). |
| 7 | SLEEP | SLEEP | ID, CTRL; any doorbell or DEV_CTRL write wakes | Low power; sockets retained per MEM 13 (OI-REG-05). |
| 8 | FW_ACTIVATE | BOOT | ID, CTRL (read), HLTH | Rebooting into a newly committed image. |
| 9 | RESETTING | (transitional) | ID, CTRL (read), HLTH | R1/R2/R3 in progress (RESET_STATUS.IN_PROGRESS = 1). |
| 15 | FAULT | FAULT | ID, CTRL, INT, HLTH, mailbox opcodes marked F in Table 9.3 | Fatal error captured; awaiting host reset. |

### 5.2 Transitions

```mermaid
stateDiagram-v2
  [*] --> OFF
  OFF --> BOOT: reset deasserted
  BOOT --> READY: firmware authenticated and started
  BOOT --> FAULT: boot failure (FW_STATUS.BOOT_STAGE = 15)
  READY --> ENABLING: DEV_CTRL.ENABLE 0->1 (admin queue registers valid)
  ENABLING --> RUN: admin queue live
  ENABLING --> READY: invalid admin queue config (ENABLE forced to 0, event logged)
  RUN --> DISABLING: DEV_CTRL.ENABLE 1->0, or R2
  DISABLING --> READY: all commands completed or aborted, sockets released
  RUN --> IDLE: idle policy (MEM 13)
  IDLE --> RUN: packet, doorbell, register write
  RUN --> SLEEP: SLEEP request (MGT 42 Section 11)
  SLEEP --> RUN: wake
  READY --> FW_ACTIVATE: FW_ACTIVATE immediate
  RUN --> FW_ACTIVATE: FW_ACTIVATE immediate
  FW_ACTIVATE --> BOOT
  RUN --> RESETTING: R1 or R3
  READY --> RESETTING: R1, R2 or R3
  RESETTING --> RUN: R1 complete (queues kept)
  RESETTING --> READY: R2 complete
  RESETTING --> BOOT: R3
  RUN --> FAULT: fatal error
  READY --> FAULT: fatal error
  FAULT --> RESETTING: R3 (RESET_CTRL or mailbox RESET)
```

- **EN-REG-034** [MUST] The device MUST reach STATE = READY within `CAP3.READY_TIMEOUT` x 100 ms after reset deassertion (POR, R3, FW_ACTIVATE), or enter FAULT with a FATAL_CODE, or report FW_STATUS.BOOT_STAGE = 15. *Verify:* T at HDRV/PERF: measure time to READY after POR, R3 and FW_ACTIVATE <= `CAP3.READY_TIMEOUT` x 100 ms; boot failure ends in FAULT or BOOT_STAGE 15.
- **EN-REG-035** [MUST] On `DEV_CTRL.ENABLE` 0->1 the device MUST validate the admin queue registers (alignment, sizes within CAP1, DEV location inside the queue region, HOST location only on PCIe); if valid it MUST reach RUN within `CAP3.CMD_TIMEOUT_MS`, otherwise it MUST clear ENABLE, return to READY and log event `QUEUE_ERROR` with status `QUEUE_ADDR_INVALID` or `INVALID_QUEUE_SIZE` to the log (MGT 42 Section 6). *Verify:* T at HDRV: enable with each invalid admin queue parameter and with valid ones; invalid clears ENABLE and logs `QUEUE_ERROR`; valid reaches RUN within `CAP3.CMD_TIMEOUT_MS`.
- **EN-REG-036** [MUST] On `DEV_CTRL.ENABLE` 1->0 the device MUST perform an R2 function reset (MGT 42 Section 8) and return to READY within `CAP4.RESET_TIMEOUT` x 100 ms; it MUST NOT write to any host-memory queue or buffer after DEV_STATUS.ENABLED reads 0. *Verify:* T at HDRV/FI: clear ENABLE under traffic; READY within `CAP4.RESET_TIMEOUT` x 100 ms; a bus monitor shows no host-memory write after `ENABLED` reads 0.
- **EN-REG-037** [MUST] In FAULT the device MUST NOT perform DMA to host memory, MUST NOT fetch SQEs, and MUST keep the ID, CTRL, INT, HLTH register blocks and the mailbox (opcodes marked F) operational if the fault allows; if it cannot, `DEV_STATUS` MUST still read STATE = FAULT. *Verify:* T at FI: force FAULT; bus monitor shows no DMA and no SQE fetch, ID/CTRL/INT/HLTH and the F-marked mailbox opcodes answer, `DEV_STATUS` reads FAULT.
- **EN-REG-038** [MUST] The device MUST accept a doorbell or register access in IDLE or SLEEP and act on it as in RUN; the only permitted difference is added latency, bounded in MEM 13. *Verify:* T at HDRV: put the device in IDLE and SLEEP; doorbell and register accesses act as in RUN with latency within the MEM 13 bound.

---

## 6. Bootstrap mailbox protocol

The mailbox is a single-slot command channel in registers. It exists so a driver can identify, configure, update
or recover the device without any queue memory, and so an SPI host with very little RAM can run management
commands. It carries the same SQE/CQE formats as the queues.

### 6.1 Sequence

```mermaid
sequenceDiagram
  participant H as Host driver
  participant R as REG mailbox
  participant M as MGT/SCE firmware
  H->>R: read MBOX_CTRL, expect BUSY=0
  H->>R: write MBOX_SQE[0..15]
  H->>R: write MBOX_CTRL.GO=1
  R->>R: latch SQE, BUSY=1
  R->>M: mgt_cmd (IF-15)
  M-->>R: completion
  R->>R: write MBOX_CQE[0..7], BUSY=0, DONE=1, SEQ++
  R-->>H: INT_STATUS.MBOX_DONE (if unmasked)
  H->>R: read MBOX_CQE[0..7]
  H->>R: write MBOX_CTRL.DONE=1 (W1C)
```

### 6.2 Rules

- **EN-REG-039** [MUST] The host MUST NOT write `MBOX_SQE` or `MBOX_CTRL.GO` while `MBOX_CTRL.BUSY` = 1; if it does, the device MUST ignore the write, MUST set `MBOX_CTRL.ERR`, and MUST continue the command in progress unchanged. *Verify:* T at HDRV: write `MBOX_SQE`/`MBOX_CTRL.GO` while BUSY; ignored, ERR set, running command completes unchanged.
- **EN-REG-040** [MUST] On GO the device MUST latch all 64 SQE bytes atomically before setting BUSY, so later host writes cannot alter the executing command. *Verify:* T at HDRV/FI: change `MBOX_SQE` bytes immediately after GO; the executed command equals the SQE latched at GO.
- **EN-REG-041** [MUST] The device MUST write all of `MBOX_CQE` before it clears BUSY and sets DONE; a host that observes DONE = 1 MUST read a complete CQE. *Verify:* T at HDRV/FI: poll `MBOX_CTRL` while the device finishes; every DONE = 1 observation reads a complete CQE (compare to a golden CQE).
- **EN-REG-042** [MUST] The mailbox MUST produce exactly one CQE per GO, including for invalid opcodes (status `INVALID_OPCODE`) and opcodes not permitted on the mailbox (status `PERMISSION`). In the mailbox CQE, `SQ_ID` MUST be 0xFFFE and `SQ_HEAD` MUST be 0. *Verify:* T at HDRV: GO with a valid, an invalid and a non-mailbox opcode; exactly one CQE each, `INVALID_OPCODE` / `PERMISSION`, `SQ_ID` 0xFFFE, `SQ_HEAD` 0.
- **EN-REG-043** [MUST] The mailbox MUST accept only opcodes marked M in Table 9.3, and in FAULT or RECOVERY_MODE only those also marked F or R respectively. *Verify:* T at HDRV: submit every Table 9.3 opcode on the mailbox in RUN, FAULT and RECOVERY_MODE; accepted only where M (and F or R) is marked.
- **EN-REG-044** [MUST] A mailbox command MUST complete within the bound of its class (Section 9.1); class L opcodes are not permitted on the mailbox. *Verify:* T at HDRV/PERF: time each mailbox opcode against its class bound; class L opcodes are rejected.
- **EN-REG-045** [MUST] Buffers referenced by a mailbox SQE on SPI/QSPI MUST lie in the staging region; the mailbox staging buffer at `MBOX_BUF_ADDR` is reserved for mailbox use and the device MUST NOT use it for anything else. *Verify:* T at HDRV (SPI/QSPI): a mailbox SQE with a buffer outside staging fails; I of firmware: staging buffer unused by anything else (trace shows no other writer).
- The mailbox and the queues are independent submission sources. There is no ordering between a mailbox command and any SQ command. The host library serializes its own mailbox use (normative in API 41 Section 9).
- `MBOX_CTRL.DONE` remains set until cleared; a new GO while DONE = 1 and BUSY = 0 is legal and clears DONE when the new command starts.

---

## 7. Submission and completion queue protocol

### 7.1 Queue model

- Queue ids 0..63. SQ 0 / CQ 0 are the admin queue pair, configured by registers (Section 4.3, AQ block). I/O queues
  are created with `CREATE_CQ` and `CREATE_SQ` (Section 10.1).
- Every SQ completes to exactly one CQ (bound at creation). Several SQs can share one CQ.
- An SQ is a ring of `size` 64-byte SQEs; a CQ is a ring of `size` 32-byte CQEs. `2 <= size <= 2^CAP1.MAX_QE_LOG2`.
- Indices run 0..size-1 and wrap to 0. The **producer** owns the tail, the **consumer** owns the head.
  - SQ: host produces (writes SQEs, advances tail, rings `SQ_TAIL_DB[q]`); device consumes (advances head, reports
    head in every CQE `SQ_HEAD` and on `SQ_TAIL_DB[q]` read).
  - CQ: device produces (writes CQEs with phase tag); host consumes (advances head, rings `CQ_HEAD_DB[q]`).
- A ring is **full** when `(tail + 1) mod size == head` and **empty** when `tail == head`. One slot is always unused.

- **EN-REG-046** [MUST] Queue base addresses MUST be 64-byte aligned and the ring MUST be contiguous (physically contiguous in IOVA space on PCIe); the device MUST reject misaligned bases with `QUEUE_ADDR_INVALID`. *Verify:* T at HDRV: create queues with misaligned and non-contiguous bases; `QUEUE_ADDR_INVALID`.
- **EN-REG-047** [MUST] The host MUST NOT write an SQ tail that would make the SQ overflow (tail == head after the write) and MUST NOT write a value >= size. The device MUST treat either as a queue error: it MUST stop fetching from that SQ, post event `QUEUE_ERROR` (status `INVALID_FIELD`, RESULT1 = qid) and accept only `DELETE_SQ` for that id until it is deleted. *Verify:* T at HDRV/FI: write an SQ tail that overflows or is >= size; fetching stops, `QUEUE_ERROR` event with qid, only `DELETE_SQ` accepted.
- **EN-REG-048** [MUST] The host MUST NOT write a CQ head that passes the device tail or a value >= size; the device MUST treat it as a queue error for that CQ as above (event posted to another event CQ if one exists, otherwise to the log). *Verify:* T at HDRV/FI: write a CQ head past the device tail or >= size; queue error is reported to another event CQ or the log.

### 7.2 Phase tag

- After creation, every CQ slot is considered to hold phase 0. The device writes CQEs with `PHASE.P = 1` on the first
  pass and inverts P each time its tail wraps to slot 0.
- The host keeps an expected phase, initially 1, and consumes slot `head` while `CQE.PHASE.P == expected`; it inverts
  expected when its head wraps to 0.

- **EN-REG-049** [MUST] The host MUST zero the entire CQ ring memory before creating the CQ (or before setting `DEV_CTRL.ENABLE` for the admin CQ). *Verify:* I of driver source and T at HDRV: a CQ created over non-zero memory is detected by the harness as a driver defect (phase aliasing test).
- **EN-REG-050** [MUST] The device MUST write the PHASE byte (offset 0x1F) such that it becomes visible to the host no earlier than every other byte of the same CQE (Section 7.4). *Verify:* T at DEMU/HDRV: memory-order monitor shows the PHASE byte write after every other CQE byte.
- **EN-REG-051** [MUST] The device MUST NOT write a CQE into a slot that the host has not freed by a CQ head doorbell (no CQ overrun under any condition). *Verify:* T at FI/HDRV: fill the CQ and keep submitting; bus monitor shows no CQE written into an unfreed slot.

### 7.3 Doorbells

- **EN-REG-052** [MUST] The host MUST make all SQE bytes up to the new tail visible to the device before writing `SQ_TAIL_DB[q]` (PCIe: write barrier before the posted doorbell write; SPI: SQE writes complete before the doorbell frame). *Verify:* I of driver source (barrier before doorbell) and T at HDRV with reordering fault injection: the device never fetches stale SQE bytes.
- **EN-REG-053** [MUST] The device MUST NOT fetch an SQE beyond the most recently written tail, and MUST fetch every SQE up to it in index order. *Verify:* T at DEMU/HDRV: write SQEs and tail in steps; the device fetches only up to the tail, in index order.
- **EN-REG-054** [MUST] A doorbell write for a queue id that does not exist MUST be ignored and counted (MGT counter `hif.db_invalid`). *Verify:* T at HDRV: ring doorbells for queue ids that do not exist; ignored, `hif.db_invalid` increments.
- The host can batch several SQEs per doorbell and can defer CQ head doorbells, but has to ring the CQ head doorbell
  before the CQ can fill (Section 7.6).

### 7.4 Memory ordering and visibility

- **EN-REG-055** [MUST] The device MUST make all data it writes to a host or DEV buffer for a command visible before the CQE for that command is visible (PCIe: data writes and CQE write in the same posted-write stream, CQE last; SPI: same order in device memory). *Verify:* T at HDRV with a bus analyzer: data writes precede the CQE write in the posted stream for each command type.
- **EN-REG-056** [MUST] On PCIe, the device MUST write each CQE as one 32-byte aligned memory write that does not cross a 32-byte boundary. *Verify:* T at HDRV (PCIe): bus trace shows each CQE as one 32-byte aligned memory write.
- **EN-REG-057** [MUST] On SPI/QSPI the device MUST serialize its internal CQE writes against host WIN burst reads at 32-byte CQE granularity, so a host burst read of a CQE never observes a torn entry (A-REG-03, OI-REG-03). *Verify:* T at HDRV/FI (SPI/QSPI): continuous WIN burst reads of a CQE against concurrent CQE writes; no torn entry.
- The host reads the PHASE byte first (or reads the whole CQE in one burst on SPI), checks it, then (PCIe) issues a
  read barrier before using the other fields.

### 7.5 Interrupts

- A CQ created with interrupts enabled signals its vector (MSI/MSI-X) or the summary pin/INTx through
  `CQ_INT_STATUSn` and `INT_STATUS.CQ`, subject to coalescing (`COAL_COUNT`, `COAL_TIME_US`).
- **EN-REG-058** [MUST] The device MUST set `CQ_INT_STATUSn` bit c and signal the CQ's vector when CQ c has CQEs that have not yet been signalled and either COAL_COUNT CQEs are pending or COAL_TIME_US has elapsed since the first un-signalled CQE (both 0 = signal every CQE). *Verify:* T at HDRV: configure COAL_COUNT and COAL_TIME_US combinations including 0/0; the signal count and timing match the rule.
- **EN-REG-059** [MUST] When the host clears `CQ_INT_STATUSn` bit c (W1C) while CQ c still contains CQEs beyond the last CQ head doorbell value, the device MUST set the bit again immediately and re-signal (no lost wake-up). *Verify:* T at HDRV: clear `CQ_INT_STATUSn` with CQEs outstanding; the bit sets again at once and the vector re-signals.
- **EN-REG-060** [MUST] The pin (SPI/QSPI) or INTx (PCIe) MUST be asserted (level mode) exactly while `DEV_CTRL.GLOBAL_INT_EN` = 1 and `(INT_STATUS AND NOT INT_MASK) != 0`. *Verify:* T at HDRV: sweep `GLOBAL_INT_EN`, `INT_STATUS`, `INT_MASK`; the pin or INTx level equals the formula at all times.
- **EN-REG-061** [MUST] In MSI-X mode the device MUST signal CQ interrupts on the vector given at CQ creation and non-CQ causes on `INT_MODE.MISC_VECTOR`; it MUST still update `INT_STATUS` and `CQ_INT_STATUSn` identically in all modes. *Verify:* T at HDRV (PCIe): MSI-X vectors for CQ and misc causes; status registers identical in MSI-X, MSI and INTx modes.
- Recommended host ISR: read INT_STATUS (and CQ_INT_STATUSn), drain the CQs, ring CQ head doorbells, W1C the status
  bits, then re-check the CQs once. API 41 Section 9 makes this normative for the reference library.

### 7.6 Flow control and CQ reservation

- **EN-REG-062** [MUST] The host MUST ensure that the number of outstanding commands that complete to CQ c, plus `EVT_RESERVE(c)`, never exceeds `size(c) - 1`. `EVT_RESERVE(c)` = 0 for a CQ with EVENTS = 0; for an event CQ it is defined in Section 12.1. *Verify:* I of driver credit accounting and T at HDRV: fill to size - 1 with `EVT_RESERVE`; no overrun and no stall unrelated to the credit.
- **EN-REG-063** [MUST] If a CQ is full, the device MUST stall (not drop) completions to it and MUST stop fetching from every SQ bound to it until space is freed; stalled work on other CQs MUST NOT be affected (VER 50 Section 8.3 O3 containment). *Verify:* T at HDRV/FI: stall one CQ; its SQs stop fetching, other CQs complete normally, nothing dropped.
- **EN-REG-064** [MUST] The device MUST NOT drop a command completion. Event CQEs MAY be coalesced or dropped only as defined in Section 12.1, and a drop MUST be reported by the OVERFLOW flag and the `EVENT_OVERFLOW` event. *Verify:* T at HDRV/FI: overflow an event CQ; the `OVERFLOW` flag and `EVENT_OVERFLOW` event appear and no command completion is lost.

### 7.7 Arbitration, ordering and concurrency

- **EN-REG-065** [MUST] The device MUST fetch and start commands from one SQ in submission (index) order. It MAY complete them out of order; the host matches completions by (`SQ_ID`, `CMD_ID`). *Verify:* T at HDRV: submit mixed-latency commands on one SQ; start order equals index order, completions matched by id.
- **EN-REG-066** [MUST] The host MUST NOT reuse a `CMD_ID` on an SQ while a command with that id is outstanding on that SQ; the device MUST complete a duplicate with `CMD_ID_CONFLICT` if it detects one, without affecting the original. *Verify:* T at HDRV: reuse an outstanding `CMD_ID`; `CMD_ID_CONFLICT` and the original command unaffected.
- **EN-REG-067** [MUST] For one socket handle and one SQ, the device MUST execute data-path commands of the same direction in submission order: SEND/SENDTO bytes enter the stream (or datagrams are sent) in SQE order, and RECV/RECVFROM buffers are filled in SQE order. *Verify:* T at HDRV: pipelined SEND/RECV commands on one socket and SQ; stream bytes and buffers follow SQE order (loopback peer check).
- **EN-REG-068** [MUST] The FENCE flag MUST cause the device to start that command only after every earlier command from the same SQ has completed; later commands from that SQ MUST NOT start before the fenced command has started. *Verify:* T at HDRV: FENCE test with blocking commands before and after; start order holds.
- There is no ordering between different SQs or between the mailbox and SQs. A socket's data-path commands are best
  all submitted on one SQ; the reference library does so (API 41 Section 9).
- **EN-REG-069** [MUST] Arbitration among SQs MUST be weighted round-robin by SQ priority (0 lowest .. 3 highest, weights 1:2:4:8) with the admin SQ always served first when it has work; no SQ with work MUST wait more than `sum(weights)` arbitration rounds. *Verify:* T at PERF/HDRV: saturate four SQs with priorities 0-3 and the admin SQ; service ratio 1:2:4:8 within 10 %, admin first, no wait beyond `sum(weights)` rounds.
- **EN-REG-070** [MUST] A command that is blocked waiting for the network (class L, Section 9.1) MUST NOT block later commands on the same SQ that do not depend on it (no head-of-line blocking), except as required by the per-socket ordering rule and FENCE above. *Verify:* T at HDRV: a blocked class L command followed by independent commands on the same SQ; the independent ones complete first.

### 7.8 Per-command lifecycle

```mermaid
stateDiagram-v2
  [*] --> FREE
  FREE --> WRITTEN: host writes SQE at tail
  WRITTEN --> SUBMITTED: host rings SQ_TAIL_DB
  SUBMITTED --> FETCHED: device advances SQ head
  FETCHED --> EXECUTING: validation passed
  FETCHED --> COMPLETED: validation failed (error status)
  EXECUTING --> PENDING: class L waits on network/peer
  PENDING --> EXECUTING: condition met
  EXECUTING --> COMPLETED: CQE posted
  PENDING --> COMPLETED: ABORT, TIMEOUT_MS, socket close, R2/R3 (status ABORTED*/TIMEOUT)
  COMPLETED --> FREE: host consumes CQE, rings CQ_HEAD_DB
```

- **EN-REG-071** [MUST] Every fetched SQE MUST produce exactly one completion CQE, unless the SQE carried SUPPRESS_CPL, the command succeeded, and the opcode permits suppression (Table 9.3 column S). A failed command MUST always complete. *Verify:* T at HDRV: SUPPRESS_CPL on permitted and non-permitted opcodes, success and failure; completions exactly as the rule states.
- **EN-REG-072** [MUST] The SQ slot of an SQE MUST be reusable by the host as soon as the device has reported an `SQ_HEAD` beyond it (the device copies what it needs at fetch); buffers referenced by the SQE MUST remain owned by the device until the command's CQE (or, for ZC sends, as defined in Section 10.4). *Verify:* T at HDRV: reuse an SQ slot right after `SQ_HEAD` passes it; the executing command is unchanged.

---

## 8. Descriptor and completion layouts

### 8.1 Submission queue entry (SQE), 64 bytes

| Offset | Size | Field | Description |
|---|---|---|---|
| 0x00 | 1 | OPCODE | Table 9.3. |
| 0x01 | 1 | FLAGS | Bit 0 FENCE (Section 7.7). Bit 1 SUPPRESS_CPL: no CQE on success (only opcodes with S in Table 9.3). Bit 2 INLINE: data follows in the next SQE slots (Section 8.4). Bit 3 BUF_DEV: BUF_ADDR is a device address (DEV location); Always 1 on SPI/QSPI (Section 3.3). Bit 4 DONTWAIT: complete immediately with `WOULD_BLOCK` / `IN_PROGRESS` instead of waiting (class L opcodes only). Bit 5 SGL: BUF_ADDR points to an SGL (Section 8.5). Bits 7:6 RSVD. |
| 0x02 | 2 | CMD_ID | Host tag, unique among outstanding commands on this SQ. Values 0xFFFE and 0xFFFF are reserved (rejected with `INVALID_FIELD`). |
| 0x04 | 4 | HANDLE | Object handle (Section 8.6) the command acts on; 0xFFFFFFFF = none. |
| 0x08 | 4 | TIMEOUT_MS | Device-side deadline for class L commands, ms from fetch; 0 = no deadline. Non-zero on a class I/X opcode is rejected with `INVALID_FIELD`. |
| 0x0C | 4 | RSVD0 | 0. |
| 0x10 | 8 | BUF_ADDR | Data buffer: host IOVA (HOST) or device address (BUF_DEV = 1, upper 32 bits 0), or SGL address (SGL = 1). 0 if no buffer. |
| 0x18 | 4 | BUF_LEN | Data buffer length in bytes (SGL: total bytes described). 0 if no buffer. |
| 0x1C | 4 | BUF_AUX | Opcode-specific (Section 10); 0 if unused. |
| 0x20 | 4 | P0 | Opcode-specific parameter 0. |
| 0x24 | 4 | P1 | Opcode-specific parameter 1. |
| 0x28 | 4 | P2 | Opcode-specific parameter 2. |
| 0x2C | 4 | P3 | Opcode-specific parameter 3. |
| 0x30 | 4 | P4 | Opcode-specific parameter 4. |
| 0x34 | 4 | P5 | Opcode-specific parameter 5. |
| 0x38 | 4 | P6 | Opcode-specific parameter 6. |
| 0x3C | 4 | P7 | Opcode-specific parameter 7. |

Where Section 10 places a 24-byte `EN_ADDR` "at P0" it occupies P0..P5 (offsets 0x20-0x37) in the byte layout of
Section 8.3. Unused P words are reserved (Section 2.1).

### 8.2 Completion queue entry (CQE), 32 bytes

| Offset | Size | Field | Description |
|---|---|---|---|
| 0x00 | 4 | RESULT0 | Opcode- or event-specific result (Section 10 / Section 12). |
| 0x04 | 4 | RESULT1 | Opcode- or event-specific; for failed commands, the status detail (Section 11.2). |
| 0x08 | 4 | RESULT2 | Opcode- or event-specific. |
| 0x0C | 4 | RESULT3 | Opcode- or event-specific. |
| 0x10 | 4 | HANDLE | Handle the completion/event refers to (for SOCK_OPEN/ACCEPT/CRED/... the new handle); 0xFFFFFFFF = none. |
| 0x14 | 2 | CMD_ID | Copied from the SQE; 0xFFFF for events. |
| 0x16 | 2 | SQ_ID | SQ the command came from; 0xFFFE mailbox; 0xFFFF events. |
| 0x18 | 2 | SQ_HEAD | Device SQ head for SQ_ID at the time the CQE was written (0 for mailbox/events). |
| 0x1A | 2 | STATUS | Status code, Table 11.1 (0 = SUCCESS). For events: 0. |
| 0x1C | 1 | TYPE | 0 = command completion, 1 = event (Section 12). Others reserved. |
| 0x1D | 1 | CFLAGS | Bit 0 MORE: more CQEs follow for this CMD_ID (multi-part results; only where Section 10 says so). Bit 1 PARTIAL: operation completed partially (RESULT0 says how much). Bit 2 OVERFLOW: events were lost before this one (Section 12.1). Bits 7:3 RSVD. |
| 0x1E | 1 | RSVD | 0. |
| 0x1F | 1 | PHASE | Bit 0 P (Section 7.2). Bits 7:1 RSVD (0). |

### 8.3 Common structures

**EN_ADDR (24 bytes)** - socket address.

| Offset | Size | Field | Description |
|---|---|---|---|
| 0 | 1 | FAMILY | 0 = unspecified, 4 = IPv4, 6 = IPv6. |
| 1 | 1 | RSVD | 0. |
| 2 | 2 | PORT | **BE**. Port number in network byte order. 0 = any (bind) / none. |
| 4 | 4 | SCOPE_ID | IPv6 zone index (LIF index, L3 20); 0 for IPv4 or global scope. Little-endian. |
| 8 | 16 | ADDR | **BE**. IPv6 address (16 bytes), or IPv4 address in bytes 8..11 with bytes 12..23 zero. All-zero = wildcard. |

**EN_STRING** - length-prefixed byte string carried in a buffer: `u16 LEN` (little-endian) followed by LEN bytes,
no terminator. Hostnames are ASCII (A-labels for IDNs), LEN <= 253.

**EN_TLV** - configuration and option element: `u16 KEY`, `u16 LEN`, `LEN` value bytes, then 0-3 zero pad bytes to
the next 4-byte boundary. Value byte order: little-endian for integers, **BE** for fields documented as network fields.

- **EN-REG-073** [MUST] The device MUST reject an EN_ADDR with FAMILY not in {0,4,6}, with non-zero RSVD, or (FAMILY = 4) with non-zero bytes 12..23, with status `INVALID_FIELD`. *Verify:* T at HDRV: EN_ADDR with FAMILY 1, 5, RSVD set, bytes 12..23 set for IPv4; each `INVALID_FIELD`.

### 8.4 Inline data (CAP0.INLINE)

When FLAGS.INLINE = 1, the data (BUF_LEN bytes, <= CAP4.MAX_INLINE) occupies the next `ceil(BUF_LEN / 64)` SQ slots
after the SQE, wrapping at the ring end; BUF_ADDR is 0. The device consumes those slots with the SQE, so
`SQ_HEAD` advances past them. Inline data is permitted only for SEND, SENDTO, CRED_WRITE, CONFIG_SET, SOCK_SETOPT,
DNS_RESOLVE (name) and LOOPBACK.

- **EN-REG-074** [MUST] The host MUST ring the SQ doorbell only after the SQE and all its inline slots are written; the device MUST treat the SQE and inline slots as one unit and MUST reject INLINE with BUF_LEN > CAP4.MAX_INLINE or on a non-permitted opcode with `INVALID_FIELD` (consuming the slots indicated). *Verify:* T at HDRV: INLINE with BUF_LEN above `MAX_INLINE`, on a forbidden opcode and with the slots not yet written; `INVALID_FIELD` and slots consumed.

### 8.5 Scatter-gather list (CAP0.SGL)

An SGL is an array of 16-byte entries `{u64 ADDR, u32 LEN, u32 RSVD}` in the same location (HOST/DEV) as indicated by
BUF_DEV. BUF_AUX bits 7:0 carry the entry count when SGL = 1. The sum of LEN equals BUF_LEN.

- **EN-REG-075** [MUST] The device MUST reject an SGL with more than CAP7.MAX_SGL_ENTRIES entries, a zero-length entry, or a LEN sum different from BUF_LEN, with `BUFFER_ERROR`. *Verify:* T at HDRV: SGL with too many entries, a zero-length entry and a bad LEN sum; `BUFFER_ERROR` each.

### 8.6 Object handles

All device objects visible to the host are named by a 32-bit handle:

| Bits | Field | Description |
|---|---|---|
| 31:28 | CLASS | 1 socket, 2 credential set, 3 trust store, 4 key, 5 PSK, 6 TLS session (resumption), 7 RX buffer pool, 0 and 8-15 reserved. |
| 27:24 | RSVD | 0. |
| 23:16 | GEN | Generation (u8), incremented each time the index is reused (device-assigned objects); 0 for host-chosen ids. Matches the IFC `SockId` u16 index + u8 generation (IFC 01 Section 3.5). |
| 15:0 | INDEX | Index within the class. |

Sockets, keys, TLS sessions and pools are **device-assigned** (returned in CQE.HANDLE). Credential sets, trust stores
and PSKs use **host-chosen ids** per TLS 30 Section 12 (`CRED_ID`, `TRUST_ID`, `PSK_ID`) so they stay stable across
reboots when persisted: the handle has CLASS in bits 31:28, the id in bits 15:0 and GEN = 0. `CRED_ID 0` (device identity) and `TRUST_ID 0`
(device default trust store) are pre-provisioned and read-only.

- **EN-REG-076** [MUST] The device MUST reject a handle whose CLASS does not match the opcode's expected class, whose INDEX is out of range, or whose GEN does not match the live object, with status `INVALID_HANDLE`; it MUST NOT act on a stale handle. *Verify:* T at HDRV: handles with wrong CLASS, INDEX out of range, stale GEN; `INVALID_HANDLE`, no action.
- **EN-REG-077** [MUST] Device-assigned GEN values MUST NOT repeat for the same INDEX until 254 further reuses of that INDEX: GEN cycles through 1..255 and is never 0 for a device-assigned handle, so a handle read from zeroed memory is always stale. *Verify:* T at DEMU: create and delete one INDEX 600 times; GEN never 0 and no repeat within 254 reuses; zeroed memory handle rejected.

### 8.7 Buffer rules

- **EN-REG-078** [MUST] The device MUST validate every buffer before use: BUF_LEN <= 2^CAP4.MDTS_LOG2 (except where Section 10 states otherwise), and for BUF_DEV = 1 the range MUST lie entirely inside the staging region (or the queue region for ring creation). Violations complete with `BUFFER_ERROR` without accessing memory. *Verify:* T at HDRV: BUF_LEN above MDTS, BUF_DEV ranges outside staging and queue regions; `BUFFER_ERROR`, no bus access.
- **EN-REG-079** [MUST] If a DMA access to a host buffer fails (PCIe completer abort, UR, completion timeout, IOMMU fault), the device MUST complete the command with `BUFFER_ERROR` and RESULT1 = 1 (DMA fault), MUST NOT deliver partial data as success, and MUST count the fault (MGT counter `hif.dma_error`). *Verify:* T at FI: inject completer abort, UR, completion timeout and IOMMU fault on a host buffer; `BUFFER_ERROR` RESULT1 = 1, no partial success, `hif.dma_error` counts.
- Output buffers that are too small complete with `BUFFER_TOO_SMALL` and RESULT0 = required length, unless the opcode
  defines truncation (RECV/RECVFROM datagrams, LOG_READ).

---

## 9. Opcodes

### 9.1 Command classes

| Class | Completion bound | Notes |
|---|---|---|
| I (immediate) | <= `CAP3.CMD_TIMEOUT_MS` after fetch | Local work only. |
| X (extended) | <= `CAP3.EXT_CMD_TIMEOUT_S` after fetch | Flash writes, signature checks, key generation, self-test. |
| L (long-running) | Unbounded (network- or peer-dependent) | Bounded by SQE `TIMEOUT_MS` if non-zero, cancelled by ABORT, completed by socket close and resets. With FLAGS.DONTWAIT = 1 the command becomes class I. |

- **EN-REG-080** [MUST] The device MUST complete every class I command within `CAP3.CMD_TIMEOUT_MS` and every class X command within `CAP3.EXT_CMD_TIMEOUT_S` of fetching it, with SUCCESS or an error status; `BUSY` is a permitted error. *Verify:* T at HDRV/PERF: time class I and X commands including failing ones against `CMD_TIMEOUT_MS` and `EXT_CMD_TIMEOUT_S`.
- **EN-REG-081** [MUST] A class L command with non-zero `TIMEOUT_MS` MUST complete with status `TIMEOUT` no later than `TIMEOUT_MS` + `CAP3.CMD_TIMEOUT_MS` after fetch if it has not otherwise completed; the operation MUST then have had no effect except as stated per opcode (e.g. partial SEND reports RESULT0 bytes accepted with CFLAGS.PARTIAL). *Verify:* T at HDRV: class L commands with `TIMEOUT_MS` that expire; `TIMEOUT` within `TIMEOUT_MS` + `CMD_TIMEOUT_MS`; partial SEND reports bytes with PARTIAL.
- **EN-REG-082** [MUST] A host that sees no completion for a class I or X command within its bound plus 100 ms MUST treat the device as unresponsive and follow MGT 42 Section 8 (escalating reset); it MUST NOT reuse the CMD_ID until the queue is deleted or the device reset. *Verify:* I of driver source and T at HDRV/FI: hang a command; the driver escalates per MGT 42 Section 8 after bound + 100 ms and does not reuse the CMD_ID.
- **EN-REG-083** [MUST] The device MUST reject `FLAGS.DONTWAIT` = 1 on class I and X opcodes with `INVALID_FIELD`. *Verify:* T at HDRV: DONTWAIT on a sample of class I and X opcodes; `INVALID_FIELD`.

### 9.2 Submission source and privilege

Column `Src`: M = mailbox, A = admin SQ, IO = I/O SQ. Column `Supp`: S = SUPPRESS_CPL permitted. Column `Flt`: Y =
accepted in FAULT (mailbox only). Column `Rec`: Y = accepted in RECOVERY_MODE (mailbox only). Column `Priv`: privilege
class checked against `ADMIN_LOCK` and SEC policy (`CRED` = CRED_ADMIN, `FW` = FW_ADMIN, `L2` = L2_ADMIN, `CFG` = configuration
write, `-` = none). Admin-SQ and mailbox commands carry the host's administrative privilege; I/O SQs never do
(A-REG-05: I/O SQs may be mapped to unprivileged software; SEC OI-SEC-03).

- **EN-REG-084** [MUST] The device MUST complete a command submitted from a source not listed in `Src` with status `PERMISSION`, and a command not accepted in the current device state (Section 5.1, columns `Flt`/`Rec`) with `INVALID_STATE` (or `DEVICE_FATAL` in FAULT). *Verify:* T at HDRV: every opcode from every non-listed Src and in each device state; `PERMISSION`, `INVALID_STATE` or `DEVICE_FATAL` as stated.
- **EN-REG-085** [MUST] Every command whose `Priv` is CRED or FW MUST be logged by MGT as an audit event (MGT 42 Section 6) with opcode, status and, for FW, old/new version and SVN (SEC EN-SEC-084, TLS EN-TLS-113). *Verify:* T at HDRV: run each CRED and FW opcode; MGT audit log contains opcode, status and FW version/SVN; no entry for other classes.

### 9.3 Opcode table (shared; API 41 and MGT 42 reference it)

| Opcode | Mnemonic | Class | Src | Supp | Flt | Rec | Priv | Handle | Semantics |
|---|---|---|---|---|---|---|---|---|---|
| 0x00 | NOP | I | M A IO | S | Y | Y | - | none | REG 9.4 |
| 0x01 | IDENTIFY | I | M A | - | Y | Y | - | none | REG 10.1, MGT 42 Section 3 |
| 0x02 | CONFIG_GET | I | M A | - | - | Y | - | none | MGT 42 Section 4 |
| 0x03 | CONFIG_SET | I | M A | - | - | - | CFG | none | MGT 42 Section 4 |
| 0x04 | CONFIG_SAVE | X | M A | - | - | - | CFG | none | MGT 42 Section 4 |
| 0x05 | CONFIG_DEFAULTS | X | M A | - | - | Y | CFG | none | MGT 42 Section 4 |
| 0x06 | NET_UP | I | M A | - | - | - | CFG | none | MGT 42 Section 4 |
| 0x07 | NET_DOWN | I | M A | - | - | - | CFG | none | MGT 42 Section 4 |
| 0x08 | CREATE_CQ | I | A | - | - | - | - | none | REG 10.1 |
| 0x09 | DELETE_CQ | I | A | - | - | - | - | none | REG 10.1 |
| 0x0A | CREATE_SQ | I | A | - | - | - | - | none | REG 10.1 |
| 0x0B | DELETE_SQ | I | A | - | - | - | - | none | REG 10.1 |
| 0x0C | ABORT | I | A IO | - | - | - | - | none | REG 10.1 |
| 0x0D | EVENT_CONFIG | I | A | - | - | - | - | none | REG 10.1, Section 12 |
| 0x0E | BUF_POOL_CREATE | I | A | - | - | - | - | pool (out) | REG 10.4.4 |
| 0x0F | BUF_POOL_DELETE | I | A | - | - | - | - | pool | REG 10.4.4 |
| 0x10 | STATS_GET | I | M A IO | - | Y | - | - | none / socket | MGT 42 Section 5 |
| 0x11 | STATS_CLEAR | I | M A | - | - | - | CFG | none | MGT 42 Section 5 |
| 0x12 | LOG_READ | I | M A | - | Y | Y | - | none | MGT 42 Section 6 |
| 0x13 | LOG_CONFIG | I | M A | - | - | - | CFG | none | MGT 42 Section 6 |
| 0x14 | HEALTH_GET | I | M A IO | - | Y | Y | - | none | MGT 42 Section 7 |
| 0x15 | TIME_SET | I | M A | - | - | - | CFG | none | MGT 42 Section 4.8 |
| 0x16 | SELF_TEST | X | M A | - | - | Y | - | none | MGT 42 Section 7 |
| 0x17 | NET_STATUS | I | M A IO | - | - | - | - | none | MGT 42 Section 4 |
| 0x18 | DHCP_CONTROL | I | M A | - | - | - | CFG | none | MGT 42 Section 4 |
| 0x19 | POWER_CTRL | I | M A | - | - | - | CFG | none | MGT 42 Section 11 |
| 0x1A | MODULE_EEPROM_READ | I | M A | - | - | - | - | none | MGT 42 Section 11 (IF-27) |
| 0x1B | TRACE_CONFIG | I | M A | - | - | - | CFG | none | MGT 42 Section 6.5 (IF-20) |
| 0x1C | SNAPSHOT_GET | X | M A | - | Y | Y | - | none | MGT 42 Section 5.4 |
| 0x1D-0x1F | reserved (management) | | | | | | | | |
| 0x20 | RESET | I | M A | - | Y | Y | - | none | MGT 42 Section 8 |
| 0x21 | CRASHDUMP_READ | I | M A | - | Y | Y | - | none | MGT 42 Section 9 |
| 0x22 | CRASHDUMP_CLEAR | I | M A | - | Y | Y | - | none | MGT 42 Section 9 |
| 0x23-0x27 | reserved | | | | | | | | |
| 0x28 | FWUP_STATUS | I | M A | - | Y | Y | - | none | MGT 42 Section 10 |
| 0x29 | FWUP_BEGIN | X | M A | - | - | Y | FW | none | MGT 42 Section 10 |
| 0x2A | FWUP_DATA | X | M A | - | - | Y | FW | none | MGT 42 Section 10 |
| 0x2B | FWUP_END | X | M A | - | - | Y | FW | none | MGT 42 Section 10 |
| 0x2C | FWUP_ABORT | I | M A | - | - | Y | FW | none | MGT 42 Section 10 |
| 0x2D | FWUP_ACTIVATE | I | M A | - | Y | Y | FW | none | MGT 42 Section 10 |
| 0x2E | FWUP_CONFIRM | I | M A | - | - | - | FW | none | MGT 42 Section 10 |
| 0x2F | SEC_ATTEST | X | M A | - | - | Y | - | none | MGT 42 Section 10.5 |
| 0x30 | SEC_OWNER_UNLOCK | X | M A | - | - | - | FW | none | SEC 31 Section 8.5; REG 10.7 |
| 0x31 | SEC_OWNER_CLAIM | X | M | - | - | Y | FW | none | SEC 31 Section 8.5; REG 10.7; accepted only while `OWNER_STATE` = UNLOCKED (EN-REG-157) |
| 0x32 | SEC_TM_ENTER | X | M A | - | - | - | FW | none | SEC 31 Section 9.3; REG 10.7; also requires lifecycle TEST (EN-REG-157) |
| 0x33 | SEC_TM_EXIT | X | M A | - | Y | Y | - | none | SEC 31 Section 9.3; REG 10.7; unprivileged, never blocked by `ADMIN_LOCK` (EN-REG-157) |
| 0x34 | LINK_GET | I | M A | - | - | Y | - | none | REG 10.9, MGT 42 Section 4.11 |
| 0x35 | LINK_SET | I | M A | - | - | - | CFG | none | REG 10.9, MGT 42 Section 4.11 |
| 0x36 | PHY_MDIO | I | M A | - | - | - | CFG | none | REG 10.9; reads need no privilege, writes use CFG; IFC IF-02 |
| 0x37 | PHY_CTRL | I | M A | - | - | - | CFG | none | REG 10.9; IFC IF-02 |
| 0x38-0x3F | reserved (management) | | | | | | | | |
| 0x40 | SOCK_OPEN | I | A IO | - | - | - | - | socket (out) | SCE 43, API 41 |
| 0x41 | SOCK_BIND | I | A IO | - | - | - | - | socket | SCE 43 |
| 0x42 | SOCK_LISTEN | I | A IO | - | - | - | - | socket | SCE 43 |
| 0x43 | SOCK_ACCEPT | L | A IO | - | - | - | - | socket | SCE 43 |
| 0x44 | SOCK_CONNECT | L | A IO | - | - | - | - | socket | SCE 43 |
| 0x45 | SOCK_SHUTDOWN | I | A IO | S | - | - | - | socket | SCE 43 |
| 0x46 | SOCK_CLOSE | L | A IO | - | - | - | - | socket | SCE 43 |
| 0x47 | SOCK_SETOPT | I | A IO | S | - | - | - | socket | SCE 43, API 41 Section 6 |
| 0x48 | SOCK_GETOPT | I | A IO | - | - | - | - | socket | SCE 43, API 41 Section 6 |
| 0x49 | SOCK_GETNAME | I | A IO | - | - | - | - | socket | SCE 43 |
| 0x4A | SOCK_STATUS | I | A IO | - | - | - | - | socket / none | SCE 43 |
| 0x4B | SOCK_ARM | I | A IO | S | - | - | - | socket | SCE 43, Section 12.1 |
| 0x4C-0x4F | reserved (socket) | | | | | | | | |
| 0x50 | DNS_RESOLVE | L | A IO | - | - | - | - | none | SCE 43 (IF-05) |
| 0x51-0x57 | reserved | | | | | | | | |
| 0x58 | TLS_HANDSHAKE | L | A IO | - | - | - | - | socket | SCE 43 (IF-08) |
| 0x59 | TLS_INFO | I | A IO | - | - | - | - | socket | SCE 43 |
| 0x5A | TLS_SESSION_SAVE | I | A IO | - | - | - | - | socket | SCE 43 |
| 0x5B | TLS_SESSION_DELETE | I | A IO | S | - | - | - | session | SCE 43 |
| 0x5C | TLS_KEY_UPDATE | I | A IO | S | - | - | - | socket | SCE 43 |
| 0x5D | TLS_PEER_CERT | I | A IO | - | - | - | - | socket | SCE 43 |
| 0x5E | TLS_EXPORTER | I | A IO | - | - | - | - | socket | SCE 43 |
| 0x5F-0x7F | reserved (socket control) | | | | | | | | |
| 0x80 | SEND | L | A IO | S | - | - | - | socket | SCE 43 |
| 0x81 | SENDTO | L | A IO | S | - | - | - | socket | SCE 43 |
| 0x82 | RECV | L | A IO | - | - | - | - | socket | SCE 43 |
| 0x83 | RECVFROM | L | A IO | - | - | - | - | socket | SCE 43 |
| 0x84 | ZC_RELEASE | I | A IO | S | - | - | - | pool | REG 10.4.4 |
| 0x85-0x8F | reserved (data path) | | | | | | | | |
| 0x90 | L2_ADMIN_SET | I | M A | - | - | - | L2 | none | REG 4.6, 10.8; SEC 31 EN-SEC-217 |
| 0x91 | L2_ADMIN_GET | I | M A | - | - | - | - | none | REG 4.6, 10.8 |
| 0x92 | L2_RULE_SET | I | M A | - | - | - | L2 | none | REG 4.6, 10.8 |
| 0x93 | L2_RULE_GET | I | M A | - | - | - | - | none | REG 4.6, 10.8 |
| 0x94 | L2_LIST_SET | I | M A | - | - | - | L2 | none | REG 4.6, 10.8 |
| 0x95 | L2_LIST_GET | I | M A | - | - | - | - | none | REG 4.6, 10.8 |
| 0x96 | L2_RING_SETUP | I | M A | - | - | - | L2 | none | REG 4.6, 10.8; PKT 44; HIF 12 Section 11.3 |
| 0x97 | L2_RING_TEARDOWN | I | M A | - | - | - | - | none | REG 4.6, 10.8; PKT 44 |
| 0x98 | L2_ADMIN_SAVE | X | M A | - | - | - | L2 | none | REG 4.6, 10.8 |
| 0x99 | L2_PORT_RESERVE | I | M A | - | - | - | L2 | none | REG 4.6, 10.8; L3 20 EN-L3-628 |
| 0x9A-0x9B | reserved (L2 path) | | | | | | | | |
| 0x9C-0x9F | reserved (link-specific commands) | | | | | | | | Gated per link type by `LINK_CAPS` (for example 802.11 scan and associate, ARCH EN-ARCH-037); a link type that defines none completes them with `INVALID_OPCODE`; link-independent commands are 0x90-0x98 and MGT 42 Section 4.11 |
| 0xA0-0xBF | reserved (data path) | | | | | | | | |
| 0xC0 | KEY_GENERATE | X | M A | - | - | - | CRED | key (out) | REG 10.5, TLS 30 Section 12 |
| 0xC1 | KEY_IMPORT_WRAPPED | X | M A | - | - | - | CRED | key (out) | REG 10.5 |
| 0xC2 | KEY_DELETE | I | M A | - | - | - | CRED | key | REG 10.5 |
| 0xC3 | CSR_CREATE | X | M A | - | - | - | CRED | key | REG 10.5 |
| 0xC4 | CRED_BEGIN | I | M A | - | - | - | CRED | none | REG 10.5 |
| 0xC5 | CRED_WRITE | I | M A | - | - | - | CRED | none | REG 10.5 |
| 0xC6 | CRED_COMMIT | X | M A | - | - | - | CRED | none | REG 10.5 |
| 0xC7 | CRED_DELETE | I | M A | - | - | - | CRED | cred / trust / psk | REG 10.5 |
| 0xC8 | TRUST_STORE_CREATE | I | M A | - | - | - | CRED | trust | REG 10.5 |
| 0xC9 | CRED_LIST | I | M A | - | - | - | - | none | REG 10.5 |
| 0xCA | CRED_INFO | I | M A | - | - | - | - | cred / trust / key / psk | REG 10.5 |
| 0xCB | SEC_ZEROIZE_ALL | X | M A | - | - | - | CRED | none | REG 10.5, SEC 31 EN-SEC-041 |
| 0xCC-0xDF | reserved (credentials) | | | | | | | | |
| 0xE0 | LOOPBACK | I | M A IO | - | Y | Y | - | none | REG 10.6 |
| 0xE1 | TEST_INJECT | I | M A | - | - | - | CFG | none | REG 10.6 (class S fault ids need TEST_MODE) |
| 0xE2-0xEF | reserved (debug) | | | | | | | | |
| 0xF0-0xFF | vendor-specific | | | | | | | | Implementation-defined; listed by IDENTIFY page 3 |

- **EN-REG-086** [MUST] The device MUST complete any reserved or unimplemented opcode with `INVALID_OPCODE`, and an opcode whose capability bit is 0 (e.g. BUF_POOL_CREATE with CAP_FEAT.FEAT_ZCOPY = 0) with `NOT_SUPPORTED`. *Verify:* T at HDRV: all reserved opcodes give `INVALID_OPCODE`; BUF_POOL_CREATE with the tag off gives `NOT_SUPPORTED`.
- **EN-REG-087** [MUST] A vendor-specific opcode (0xF0-0xFF) implemented by a device MUST be listed in IDENTIFY page 3; unlisted vendor opcodes MUST complete with `INVALID_OPCODE`. *Verify:* T at HDRV: IDENTIFY page 3 against the set of working vendor opcodes; an unlisted one gives `INVALID_OPCODE`.

### 9.4 NOP

NOP has no parameters and completes with SUCCESS, RESULT0..3 = 0. It is used for liveness probes, queue tests and
fence points.

---

## 10. Per-opcode layouts

Notation: fields not mentioned are 0 in the SQE and 0 in the CQE. `addr(Pn,Pn+1)` is a 64-bit address with Pn = bits
31:0 and Pn+1 = bits 63:32, in the same location (HOST/DEV) as FLAGS.BUF_DEV says. "Out BUF" means the device writes
the buffer; "In BUF" means the device reads it. Semantics are defined in the module named in Table 9.3; this section
is the single source for the encoding (IFC OI-IFC-04: REG encodes, MGT/SCE define semantics).

### 10.1 Identification, queues and events

| Opcode | SQE fields | CQE fields | Errors (besides generic) |
|---|---|---|---|
| IDENTIFY | P0 = page: 0 DEVICE, 1 LIMITS, 2 INTERFACES, 3 VENDOR_OPCODES. Out BUF, BUF_LEN >= 4096. | RESULT0 = bytes written (4096). | `INVALID_FIELD` (page) |
| CREATE_CQ | P0[15:0] = cq_id (1..MAX_CQ-1). P1 = entries (2..2^MAX_QE_LOG2). P2[15:0] = vector, P2[16] = INT_EN, P2[17] = EVENTS. P3[15:0] = COAL_COUNT, P3[31:16] = COAL_TIME_US. BUF_ADDR = ring base, BUF_LEN = entries x 32, BUF_DEV = location. | - | `INVALID_QUEUE_ID`, `QUEUE_EXISTS`, `INVALID_QUEUE_SIZE`, `QUEUE_ADDR_INVALID`, `INVALID_VECTOR` |
| DELETE_CQ | P0[15:0] = cq_id. | - | `INVALID_QUEUE_ID`, `CQ_IN_USE` (an SQ, socket or EVENT_CONFIG still targets it) |
| CREATE_SQ | P0[15:0] = sq_id (1..MAX_SQ-1). P1 = entries. P2[15:0] = cq_id. P3[1:0] = priority (0..3). BUF_ADDR = ring base, BUF_LEN = entries x 64, BUF_DEV = location. | - | `INVALID_QUEUE_ID`, `QUEUE_EXISTS`, `INVALID_QUEUE_SIZE`, `QUEUE_ADDR_INVALID`, `INVALID_CQ` |
| DELETE_SQ | P0[15:0] = sq_id. | - | `INVALID_QUEUE_ID` |
| ABORT | P0[15:0] = target sq_id (0xFFFE not allowed), P1[15:0] = target cmd_id. | RESULT0: 0 = aborted, 1 = not found or already completed, 2 = not abortable (already past its point of no return). | - |
| EVENT_CONFIG | P0 = event class enable mask (Table 12.2). P1[15:0] = default event CQ id. P2[1:0] = minimum severity of LOG events pushed (0 INFO .. 3 FATAL). | RESULT0 = previous mask. | `INVALID_CQ` (not an event CQ) |

- **EN-REG-088** [MUST] DELETE_SQ MUST complete every outstanding command fetched from that SQ (status `ABORTED_SQ_DELETED`, posted to the SQ's CQ) before DELETE_SQ itself completes; sockets used through that SQ MUST NOT be affected. *Verify:* T at HDRV: DELETE_SQ with commands outstanding; their `ABORTED_SQ_DELETED` CQEs precede the DELETE_SQ CQE and sockets stay up.
- **EN-REG-089** [MUST] When ABORT returns RESULT0 = 0, the device MUST post the target's CQE (status `ABORTED`) before the ABORT CQE becomes visible, where both go to the same CQ; otherwise before posting the ABORT CQE. *Verify:* T at HDRV: ABORT a running command (RESULT0 = 0 and nonzero cases); CQE order as stated for same and different CQs.
- **EN-REG-090** [MUST] IDENTIFY page 0 MUST contain, little-endian: offset 0 `DEV_MAGIC`, 4 `DEV_ID`, 8 `HW_REV`, 12 `FW_VER`, 16 `FW_BUILD_ID`, 20 `SPEC_VER`, 24 serial (u64), 32 factory MAC (6 bytes, transmission order) + 2 zero bytes, 40 model name (32 bytes ASCII, NUL-padded), 72 firmware version string (32 bytes ASCII, NUL-padded), 104 `HOSTIF`, 108 `SEC_STATUS`, 128 `CAP0`..`CAP7` (32 bytes), remaining bytes 0. *Verify:* T at HDRV: parse IDENTIFY page 0 field by field against the build manifest and Table 4.2 registers.
- **EN-REG-091** [MUST] IDENTIFY page 1 MUST contain u32 values in this order from offset 0: `N_SOCKETS`, `N_TLS_SESSIONS`, `N_HQ`, MAX_HANDSHAKES, default and maximum TCP send buffer, default and maximum TCP receive buffer, maximum UDP datagram payload, `N_DNS_OUTSTANDING` (IFC IF-05), log ring entries, maximum configuration TLV bytes per CONFIG_SET, maximum credential object bytes, `CELL_SIZE`; remaining bytes 0. *Verify:* T at HDRV: parse IDENTIFY page 1 and compare with `CAP2`, `CAP_BUILD` and `CAP4`/`CAP7` limits.
- **EN-REG-092** [MUST] IDENTIFY page 2 MUST list every IFC interface version the firmware implements as 4-byte entries `{u8 if_id, u8 major, u8 minor, u8 rsvd}` terminated by an all-zero entry; page 3 MUST list implemented vendor opcodes as 4-byte entries `{u8 opcode, u8 class, u16 rsvd}` terminated by an all-zero entry. *Verify:* T at HDRV: pages 2 and 3 end with an all-zero entry and match the IFC version list and the implemented vendor opcodes.

### 10.2 Management

Record and key layouts referenced here (configuration TLV keys, counter groups, log entry, health record, NET_STATUS
record, firmware slot table) are defined in MGT (42) and are part of the host contract.

| Opcode | SQE fields | CQE fields | Errors (besides generic) |
|---|---|---|---|
| CONFIG_GET | P0[15:0] = first key, P1[15:0] = last key (inclusive range). P2 bit 0 = read persisted store instead of running. P3[7:0] = LIF index (per-LIF keys). Out BUF: EN_TLV list. | RESULT0 = bytes written, RESULT1 = TLV count. | `BUFFER_TOO_SMALL` |
| CONFIG_SET | In BUF (or INLINE): EN_TLV list. P0 bit 0 PERSIST (also write persisted store), bit 1 VALIDATE_ONLY. P3[7:0] = LIF index. | On error: RESULT0 = index of first failing TLV, RESULT1 = detail (MGT 42 Section 4), RESULT2 = its key. | `CFG_*` |
| CONFIG_SAVE | - | - | `CFG_PERSIST_FAILED` |
| CONFIG_DEFAULTS | P0 bit 0 = reset running config, bit 1 = erase persisted config. | - | `CFG_PERSIST_FAILED` |
| NET_UP / NET_DOWN | P0[7:0] = LIF index, 0xFF = all. | - | `INVALID_FIELD` |
| STATS_GET | P0[15:0] = counter group (MGT 42 Table 5.2). P1 bit 0 = clear after read (atomic). HANDLE = socket for the per-socket group, else 0xFFFFFFFF. Out BUF. | RESULT0 = bytes written, RESULT1 = counters returned, RESULT2/RESULT3 = snapshot uptime ms bits 31:0 / 63:32. | `BUFFER_TOO_SMALL`, `NOT_FOUND` (group) |
| STATS_CLEAR | P0[15:0] = group, 0xFFFF = all. | - | `NOT_FOUND` |
| LOG_READ | P0 = first sequence number (0xFFFFFFFF = oldest retained). P1 = max entries. Out BUF (32 bytes per entry). | RESULT0 = entries returned, RESULT1 = next sequence number, RESULT2 = entries lost between P0 and the first returned. | - |
| LOG_CONFIG | P0[1:0] = ring minimum severity. P1 = source-block enable mask (MGT 42 Table 6.2). | - | - |
| HEALTH_GET | Out BUF (MGT 42 health record, 64 bytes). | RESULT0 = `HEALTH_STATUS`, RESULT1 = `TEMPERATURE`, RESULT2 = `DEV_HEARTBEAT`. | - |
| TIME_SET | P0 = UTC seconds bits 31:0, P1 = bits 63:32, P2 = milliseconds (0..999), P3[7:0] = source: 0 HOST, 1 HOST_NTS_VERIFIED (the only host-settable codes); 2 SNTP, 3 NTS, 4 ROUGHTIME and 0xFF none are device-internal sources (SEC 31 Section 5 time-source table, IF-17 `source`) and complete with `INVALID_FIELD` (RESULT1 = 2) when submitted. | RESULT0 = previous `TIME_VALID`, RESULT1[7:0] = source of the time in force before the command (0-4, 0xFF none). | `INVALID_FIELD` (RESULT1 = 1: below SEC last-known-good floor; 2: source not host-settable; 3: above floor + `TIME_HORIZON_S`, SEC EN-SEC-152) |
| SELF_TEST | P0 = test mask (MGT 42 Section 7). | RESULT0 = failed-test mask. | - |
| NET_STATUS | P3[7:0] = LIF index. Out BUF (MGT 42 NET_STATUS record). | RESULT0 = bytes written. | - |
| DHCP_CONTROL | P0 = action: 1 RENEW4, 2 RELEASE4, 3 RESTART4, 4 RENEW6, 5 RELEASE6, 6 RESTART6. P3[7:0] = LIF. | - | `INVALID_STATE` (DHCP disabled) |
| POWER_CTRL | P0 = request (MGT 42 Section 11). | RESULT0 = resulting STATE. | `INVALID_STATE` |
| MODULE_EEPROM_READ | P0[7:0] = 7-bit I2C address (0x50 or 0x51 for SFP), P1 = offset (0..255), P2 = length (1..256). Out BUF. | RESULT0 = bytes read. | `NOT_FOUND` (no module), `TIMEOUT` |
| TRACE_CONFIG | P0 bit 0 = enable, bit 1 = LOSSLESS (backpressure instead of drop; only while `DEV_STATUS.TEST_MODE` = 1). P1 = source-block mask (bit n = block id n, MGT 42 Table 6.2). P2 = sink: 0 on-chip buffer, 1 X-07 trace port, 2 host ring at BUF (BUF_ADDR/BUF_LEN). | RESULT0 = records lost since the previous TRACE_CONFIG. | `PERMISSION` with RESULT1 = 3 (LOSSLESS without test mode) |
| SNAPSHOT_GET | P0[7:0] = snapshot id (MGT 42 Table 5.4). P1 = first record index. P2 = maximum records. HANDLE = socket for per-socket snapshots, else 0xFFFFFFFF. Out BUF (the mailbox staging buffer when sent on the mailbox). | RESULT0 = bytes written, RESULT1 = records returned, RESULT2 = total records, RESULT3 = snapshot uptime ms bits 31:0. | `BUFFER_TOO_SMALL`, `NOT_FOUND` (snapshot id) |
| RESET | P0 = level: 1 R1, 2 R2, 3 R3 (MGT 42 Section 8). | - (CQE posted before the reset starts) | `INVALID_FIELD` |
| CRASHDUMP_READ | P0 = byte offset (multiple of 64). Out BUF. | RESULT0 = bytes written, RESULT1 = total dump size. | `NOT_FOUND` (no dump) |
| CRASHDUMP_CLEAR | - | - | - |
| FWUP_STATUS | Out BUF (MGT 42 firmware slot table). | RESULT0 = update session state (0 IDLE, 1 RECEIVING, 2 VERIFIED, 3 ACTIVATE_PENDING). | - |
| FWUP_BEGIN | P0 = total image size. P1[7:0] = image type (SEC 31 Section 10.2). P2 bit 0 = request downgrade (policy `FWUP_ALLOW_DOWNGRADE`). | RESULT0 = maximum FWUP_DATA chunk, RESULT1[1:0] = target slot. | `FW_SIZE_INVALID`, `FW_UPDATE_IN_PROGRESS` |
| FWUP_DATA | P0 = byte offset (= sum of previous chunks). In BUF = chunk. | - | `FW_SEQUENCE_ERROR`, `FW_FLASH_ERROR` |
| FWUP_END | - | RESULT0 = new firmware version (SEC header format), RESULT1 = new SVN. On error RESULT1 = SEC detail code. | `FW_IMAGE_INVALID`, `FW_SIGNATURE_INVALID`, `FW_ROLLBACK_REJECTED`, `FW_SEQUENCE_ERROR` |
| FWUP_ABORT | - | - | - |
| FWUP_ACTIVATE | P0 = mode: 0 at next R3, 1 immediately (device posts CQE, then performs R3 with cause 7). | - | `INVALID_STATE` (nothing verified) |
| FWUP_CONFIRM | - | - | `INVALID_STATE` (image not in TRIAL) |
| SEC_ATTEST | P0..P7 = 32-byte host nonce. Out BUF = attestation report (format SEC 31). | RESULT0 = bytes written. | `BUFFER_TOO_SMALL` |

- **EN-REG-093** [MUST] CONFIG_SET MUST be atomic: either every TLV in the command is applied (or validated, with VALIDATE_ONLY) or none is. *Verify:* T at HDRV: CONFIG_SET with one invalid TLV among valid ones; nothing applied; VALIDATE_ONLY applies nothing.
- **EN-REG-094** [MUST] For RESET with level 2 or 3 and for FWUP_ACTIVATE with mode 1, the device MUST post the CQE (SUCCESS) before beginning the reset, and MUST NOT post any further CQE to host memory until the host re-initializes queues. *Verify:* T at HDRV/FI: RESET level 2/3 and FWUP_ACTIVATE mode 1; the CQE is posted first and no later CQE appears until queues are re-created.
- **EN-REG-127** [MUST] SNAPSHOT_GET MUST be accepted on the mailbox and on the admin SQ in every lifecycle state and device state READY, RUN and FAULT, without test mode, and MUST NOT return secret key material or TLS plaintext; each returned record MUST be internally consistent (taken atomically per record). *Ref:* ARCH EN-ARCH-021, VER DFT-07. *Verify:* VER EN-VER-072 secret scan.
- **EN-REG-128** [MUST] TRACE_CONFIG with LOSSLESS = 1 MUST complete with `PERMISSION` (RESULT1 = 3) and no effect unless `DEV_STATUS.TEST_MODE` = 1; TRACE_CONFIG with LOSSLESS = 0 MUST be accepted in every lifecycle state (IFC EN-IFC-026, ARCH EN-ARCH-021); when test mode becomes inactive the device MUST switch an active lossless trace to lossy mode. *Verify:* T at HDRV (SEC): TRACE_CONFIG LOSSLESS = 1 with test mode off gives `PERMISSION` RESULT1 = 3; LOSSLESS = 0 works in every lifecycle state; exiting test mode forces lossy.

### 10.3 Socket control

Readiness mask (`RMASK`, u32) used by SOCK_STATUS, SOCK_ARM and socket events: bit 0 READABLE, 1 WRITABLE, 2 ACCEPTABLE,
3 CONNECTED, 4 PEER_FIN, 5 ERROR, 6 HUP, 7 TLS_READY, 8 CONNECT_PENDING, 31 INVALID (handle not live); others 0.
Precise conditions are in SCE (43).

| Opcode | SQE fields | CQE fields | Errors (besides generic) |
|---|---|---|---|
| SOCK_OPEN | P0 = family (4, 6). P1 = type (1 STREAM, 2 DGRAM). P2 = protocol (0 default, 6 TCP, 17 UDP). P3 flags: bit 0 TLS (same as option TLS_ENABLE = 1), bit 1 ZC_RX (P4 = pool handle). P4 = pool handle or 0xFFFFFFFF. P5[15:0] = event CQ id, 0xFFFF = default. | HANDLE = RESULT0 = new socket handle. | `AF_NOT_SUPPORTED`, `PROTO_NOT_SUPPORTED`, `SOCKET_LIMIT`, `TLS_RESOURCE` |
| SOCK_BIND | HANDLE. P0..P5 = EN_ADDR local. | - | `ADDR_IN_USE`, `ADDR_NOT_AVAIL` |
| SOCK_LISTEN | HANDLE. P0 = backlog (0 = default, max CAP7.MAX_LISTEN_BACKLOG). | - | `INVALID_STATE` |
| SOCK_ACCEPT | HANDLE = listening socket. Optional out BUF of 24 bytes for the peer EN_ADDR. P0[15:0] = event CQ for the new socket, 0xFFFF = inherit. | HANDLE = RESULT0 = new socket. | `NOT_LISTENING`, `SOCKET_LIMIT`, `WOULD_BLOCK` |
| SOCK_CONNECT | HANDLE. P0..P5 = EN_ADDR remote. | On TLS failure: RESULT1 = TLS alert (sent or received) or 0, RESULT2 = verify-result bitmask (TLS 30 Section 13.2). | `CONN_REFUSED`, `CONN_TIMEOUT`, `HOST_UNREACH`, `NET_UNREACH`, `IN_PROGRESS`, `ALREADY`, `IS_CONNECTED`, `TLS_*` |
| SOCK_SHUTDOWN | HANDLE. P0 = how: 0 RD, 1 WR, 2 RDWR. | - | `NOT_CONNECTED` |
| SOCK_CLOSE | HANDLE. P0 bit 0 = ABORT (send RST, discard unsent data). | RESULT0 = unsent bytes discarded. | - |
| SOCK_SETOPT | HANDLE. P0 = level, P1 = option (API 41 Section 6). P2 = value length. Value in P3..P7 if length <= 20, else In BUF (or INLINE). | - | `OPT_NOT_SUPPORTED`, `INVALID_FIELD`, `TLS_STATE` |
| SOCK_GETOPT | HANDLE. P0 = level, P1 = option, P2 = index (array-valued options), else 0. Optional out BUF. | RESULT0 = value length; if <= 12 the value is in RESULT1..RESULT3, else in BUF. | `OPT_NOT_SUPPORTED`, `BUFFER_TOO_SMALL` |
| SOCK_GETNAME | HANDLE. P0 = 0 local, 1 peer. Out BUF of 24 bytes (EN_ADDR). | - | `NOT_CONNECTED` |
| SOCK_STATUS | Single: HANDLE = socket. Batch: HANDLE = 0xFFFFFFFF, P0 = count, BUF in/out = array of 16-byte entries `{u32 handle, u32 rmask, u32 rx_avail, u32 tx_space}` (device fills the last three). | Single: RESULT0 = RMASK, RESULT1 = bytes readable, RESULT2 = send space, RESULT3[15:0] = pending socket error (status code), RESULT3[23:16] = socket state (SCE 43). Batch: RESULT0 = entries with any bit set. | - |
| SOCK_ARM | HANDLE. P0 = RMASK bits 0-8 to arm (one-shot). | - | - |
| DNS_RESOLVE | In BUF (or INLINE) = host name bytes (1..253, no terminator). addr(P0,P1) = output buffer, P2 = its length. P3[15:0] = qtype: 1 A, 28 AAAA, 0xFFFF ANY_ADDR. P4 bit 0 = bypass cache. TIMEOUT_MS = resolver timeout (0 = L3 default). Output: RESULT0 x EN_ADDR (PORT = 0), then canonical name as EN_STRING. | RESULT0 = address count, RESULT1 = minimum TTL seconds, RESULT2 = bytes written. | `DNS_*`, `BUSY` (more than `N_DNS_OUTSTANDING`) |
| TLS_HANDSHAKE | HANDLE (connected TCP socket with TLS enabled, `TLS_AUTO_HS` = 0). P0 = role: 0 client, 1 server. | As SOCK_CONNECT (RESULT1, RESULT2). | `TLS_*`, `INVALID_STATE` |
| TLS_INFO | HANDLE. Out BUF (TLS_INFO record, SCE 43). | RESULT0 = bytes written. | `TLS_STATE` |
| TLS_SESSION_SAVE | HANDLE (established TLS client socket). | HANDLE = RESULT0 = session handle, RESULT1 = ticket lifetime seconds. | `NOT_FOUND` (no ticket received), `TLS_RESOURCE` |
| TLS_SESSION_DELETE | HANDLE = session. | - | - |
| TLS_KEY_UPDATE | HANDLE. P0 bit 0 = request peer update. | - | `TLS_STATE` |
| TLS_PEER_CERT | HANDLE. P0 = chain index (0 = leaf). Out BUF = certificate DER. | RESULT0 = DER length, RESULT1 = chain depth. | `NOT_FOUND`, `BUFFER_TOO_SMALL` |
| TLS_EXPORTER | HANDLE. In/out BUF: in = label EN_STRING then context EN_STRING; out = keying material overwriting BUF from offset 0. P0 = output length (1..64). | RESULT0 = bytes written. | `NOT_SUPPORTED`, `TLS_STATE` |

### 10.4 Data path

| Opcode | SQE fields | CQE fields | Errors (besides generic) |
|---|---|---|---|
| SEND | HANDLE. In BUF / INLINE / SGL = data. P0 flags: bit 0 MORE (more data follows; coalesce), bit 1 PUSH, bit 2 reserved (was TLS_EARLY; 0-RTT not in v1: a SEND with bit 2 = 1 completes with `INVALID_FIELD`). | RESULT0 = bytes accepted. CFLAGS.PARTIAL if RESULT0 < BUF_LEN. | `WOULD_BLOCK`, `PIPE`, `NOT_CONNECTED`, `CONN_RESET`, `MSG_SIZE` (DGRAM), `TLS_*` |
| SENDTO | As SEND, plus P1..P6 = EN_ADDR destination (P0 = flags). | As SEND. | As SEND, `HOST_UNREACH` |
| RECV | HANDLE. Out BUF / SGL. P0 flags: bit 0 PEEK, bit 1 WAITALL. | RESULT0 = bytes written. RESULT1 flags: bit 0 EOF, bit 1 TRUNC (datagram longer than buffer), bit 2 reserved (0). RESULT2 = datagram original length (DGRAM). | `WOULD_BLOCK`, `CONN_RESET`, `NOT_CONNECTED`, `TLS_TRUNCATED`, `TLS_*` |
| RECVFROM | As RECV, plus addr(P1,P2) = 24-byte buffer for source EN_ADDR (0 = not wanted). | As RECV. | As RECV |
| ZC_RELEASE | HANDLE = pool. P0 = count. If P0 bit 31 = 1, count = P0[7:0] (<= 6) and ids are in P1..P6; else In BUF = array of u32 buffer ids. | RESULT0 = buffers released. | `INVALID_FIELD` (id not loaned) |

#### 10.4.1 Send rules

- **EN-REG-095** [MUST] Without DONTWAIT, SEND/SENDTO on a stream socket MUST complete only when all BUF_LEN bytes are accepted into device buffers, or on error (then CFLAGS.PARTIAL with RESULT0 = bytes accepted before the error), or on TIMEOUT_MS expiry (status `TIMEOUT`, PARTIAL as applicable). *Verify:* T at HDRV: blocking SEND larger than the buffer with a slow peer, an error mid-send and a timeout; completion and PARTIAL as stated.
- **EN-REG-096** [MUST] With DONTWAIT, SEND MUST accept as many bytes as fit at once and complete; if none fit it MUST complete with `WOULD_BLOCK` and RESULT0 = 0. *Verify:* T at HDRV: DONTWAIT SEND with room, partial room and none; `WOULD_BLOCK` RESULT0 = 0 when none.
- **EN-REG-097** [MUST] On a datagram socket each SEND/SENDTO MUST send exactly one datagram of BUF_LEN bytes or fail as a whole (`MSG_SIZE` if larger than the maximum UDP payload in IDENTIFY page 1); it MUST never complete with PARTIAL. *Verify:* T at HDRV: UDP SEND of exactly maximum, maximum + 1 and 0 bytes; one datagram or `MSG_SIZE`, never PARTIAL.
- **EN-REG-098** [MUST] The device MUST have finished reading the host buffer when it posts the SEND CQE; the host MAY reuse the buffer immediately after (copy semantics, ARCH D-09). *Verify:* T at HDRV: modify the host buffer right after the SEND CQE; the peer receives the original bytes.

#### 10.4.2 Receive rules

- **EN-REG-099** [MUST] RECV on a stream socket MUST complete as soon as at least 1 byte is available (or, with WAITALL, BUF_LEN bytes, EOF or error), with RESULT0 = bytes written; RECV MUST complete with RESULT0 = 0 and RESULT1.EOF = 1 only after the peer's orderly close (FIN, or close_notify on TLS sockets) has been reached. *Verify:* T at HDRV: RECV with data, WAITALL, peer FIN and TLS close_notify; EOF reported only after orderly close.
- **EN-REG-100** [MUST] On a datagram socket each RECV/RECVFROM MUST consume exactly one datagram; excess bytes beyond BUF_LEN MUST be discarded with RESULT1.TRUNC = 1 and RESULT2 = original length (unless PEEK). *Verify:* T at HDRV: UDP datagram longer than the RECV buffer, with and without PEEK; `TRUNC` and RESULT2 as stated.
- **EN-REG-101** [MUST] The device MUST NOT accept more than CAP7.MAX_RECV_POSTED outstanding RECV/RECVFROM commands per socket; excess complete with `NO_RESOURCES`. *Verify:* T at HDRV: post `MAX_RECV_POSTED` + 1 RECV commands on one socket; the excess gets `NO_RESOURCES`.
- **EN-REG-102** [MUST] With DONTWAIT, RECV MUST complete immediately with available data or `WOULD_BLOCK`. *Verify:* T at HDRV: DONTWAIT RECV with and without data; immediate completion.

#### 10.4.3 Data-path errors

- **EN-REG-103** [MUST] When a socket enters an error state (RST received, TCP user timeout, TLS fatal alert), every outstanding SEND/RECV on that socket MUST complete with the socket's error status, and later data-path commands MUST complete with the same status until the error is read once (SO_ERROR semantics, SCE 43) and thereafter with `NOT_CONNECTED`. *Verify:* T at HDRV/FI: RST, user timeout and TLS fatal alert with outstanding SEND/RECV; error status, repeated until read once, then `NOT_CONNECTED`.

#### 10.4.4 Zero-copy RX buffer pools (`FEAT_ZCOPY`, `FEAT_PCIE`; reserved, not in v1)

ARCH OI-ARCH-08 keeps v1 copy-only and reserves tag `FEAT_ZCOPY`. The encoding below is fixed now so the option can be
added in a minor version without changing the command model; a v1 device reports CAP_FEAT.FEAT_ZCOPY = 0 and completes
these opcodes with `NOT_SUPPORTED`. Requirements in this subsection apply only under `FEAT_ZCOPY`.

| Opcode | SQE fields | CQE fields | Errors |
|---|---|---|---|
| BUF_POOL_CREATE | In BUF = array of u64 host buffer addresses (BUF_LEN = 8 x count). P0 = buffer size (power of two, 2048..65536). P1 = count (1..4096). | HANDLE = RESULT0 = pool handle. | `NOT_SUPPORTED`, `INVALID_FIELD`, `NO_RESOURCES` |
| BUF_POOL_DELETE | HANDLE = pool. | - | `INVALID_STATE` (sockets bound or buffers loaned) |

Buffer id = index into the address array. A socket opened with SOCK_OPEN P3.ZC_RX receives data only through
`SOCK_ZC_RX` events (Section 12): the device writes received bytes into a free pool buffer and posts an event naming the
buffer; the buffer is **loaned** to the host until ZC_RELEASE returns it.

- **EN-REG-104** [MUST] RECV/RECVFROM on a ZC_RX socket MUST complete with `INVALID_STATE`. *Verify:* T at HDRV: RECV on a ZC_RX socket; `INVALID_STATE`.
- **EN-REG-105** [MUST] The device MUST NOT write into a pool buffer while it is loaned, and MUST post exactly one `SOCK_ZC_RX` event per loan; when the pool has no free buffer the device MUST stop delivering (applying back-pressure to the connection as for a slow reader, ARCH EN-ARCH-010) rather than drop stream data. *Verify:* T at DEMU: exhaust the ZC pool while loans are held; no pool buffer written while loaned, one `SOCK_ZC_RX` per loan, no stream data lost (feature reserved in v1).

### 10.5 Credentials and keys (TLS 30 Section 12, SEC 31 Section 6)

| Opcode | SQE fields | CQE fields | Errors (besides generic) |
|---|---|---|---|
| KEY_GENERATE | P0 = key type: 1 P-256, 2 P-384, 3 Ed25519, 4 RSA-2048, 5 RSA-3072. P1[15:0] = usage flags (SEC 31 Section 6.1). P2 bit 0 = persist. Out BUF = public key (SPKI DER). | HANDLE = new key, RESULT0 = SPKI length. | `NOT_SUPPORTED`, `CRED_STORE_FULL` |
| KEY_IMPORT_WRAPPED | P0 = wrapping key id. P2 bit 0 = persist. In BUF = wrapped blob (SEC 31 Section 6.5). | HANDLE = new key. | `CRED_PARSE_ERROR`, `SECURITY_POLICY` |
| KEY_DELETE | HANDLE = key. | - | `CRED_IN_USE` |
| CSR_CREATE | HANDLE = key. In BUF = EN_TLV list (0x0010 SUBJECT_DN_DER, 0x0011 SAN_DER). addr(P0,P1) = output buffer, P2 = its length. | RESULT0 = CSR (PKCS#10 DER) length. | `BUFFER_TOO_SMALL`, `CRED_PARSE_ERROR` |
| CRED_BEGIN | P0 = kind: 1 CRED_SET, 2 TRUST_ANCHOR, 3 CRL, 4 OCSP_STAPLE, 5 PSK. P1[15:0] = target id (CRED_ID / TRUST_ID / PSK_ID). P2 = total payload bytes. P3 bit 0 = persist, bit 1 = replace existing. | RESULT0 = upload context id. | `CRED_STORE_FULL`, `BUSY` (no free context), `PERMISSION` (id 0) |
| CRED_WRITE | P0 = context id. P1 = payload offset (sequential). In BUF / INLINE = chunk. | - | `INVALID_FIELD` (offset), `NOT_FOUND` (context) |
| CRED_COMMIT | P0 = context id. | On error: RESULT1 = TLS 30 Section 13.1 code, RESULT2 = byte offset of first parse error. | `CRED_PARSE_ERROR`, `CRED_KEY_MISMATCH`, `CRED_TYPE_MISMATCH` |
| CRED_DELETE | HANDLE = credential set, trust store or PSK. P0 bit 0 = also delete the referenced key (credential set). P1 = anchor index to delete only that anchor (trust store), 0xFFFFFFFF = whole object. | - | `PERMISSION` (id 0), `CRED_IN_USE` |
| TRUST_STORE_CREATE | HANDLE = trust store handle (host-chosen TRUST_ID). P0 bit 0 = persist. | - | `CRED_STORE_FULL`, `ALREADY` (id exists) |
| CRED_LIST | P0 = class filter (handle CLASS value, 0 = all). Out BUF = array of 64-byte CRED_ENTRY. | RESULT0 = entries. | `BUFFER_TOO_SMALL` |
| CRED_INFO | HANDLE. Out BUF = one CRED_ENTRY. | RESULT0 = 64. | `NOT_FOUND` |
| SEC_ZEROIZE_ALL | P0 bit 0 = include identity (if lifecycle permits). | - | `SECURITY_POLICY` |

Credential payload (CRED_WRITE stream) is an EN_TLV list:

| Key | Name | Value | Kinds |
|---|---|---|---|
| 0x0001 | KEY_HANDLE | u32 key handle | CRED_SET (exactly 1) |
| 0x0002 | CERT_DER | X.509 DER | CRED_SET leaf (exactly 1); TRUST_ANCHOR (or 0x0005 + 0x0006) |
| 0x0003 | INTERMEDIATE_DER | X.509 DER, leaf-to-root order, repeatable | CRED_SET (0..8) |
| 0x0004 | SNI_PATTERN | ASCII host name or `*.` wildcard, repeatable | CRED_SET (0..8) |
| 0x0005 | ANCHOR_SUBJECT_DER | Name DER | TRUST_ANCHOR |
| 0x0006 | ANCHOR_SPKI_DER | SubjectPublicKeyInfo DER | TRUST_ANCHOR |
| 0x0007 | CRL_DER | CRL DER | CRL (exactly 1) |
| 0x0008 | OCSP_DER | OCSPResponse DER | OCSP_STAPLE (exactly 1; target = CRED_ID) |
| 0x0009 | PSK_IDENTITY | 1..255 bytes | PSK (exactly 1) |
| 0x000A | PSK_WRAPPED | SEC 31 Section 6.5 blob | PSK (exactly 1) |
| 0x000B | PSK_HASH | u16: 1 SHA-256, 2 SHA-384 | PSK (exactly 1) |

CRED_ENTRY (64 bytes): 0 handle (u32), 4 class (u8), 5 flags (u8: bit 0 persistent, bit 1 read-only, bit 2 in use),
6 key type (u8), 7 rsvd, 8 not_before (u64 UTC s), 16 not_after (u64 UTC s), 24 SHA-256 fingerprint of leaf/anchor
(32 bytes), 56 anchor or chain count (u16), 58 rsvd (6 bytes). Times are 0 when not applicable.

- **EN-REG-106** [MUST] Credential opcodes MUST NOT return private-key, PSK or session-secret material, in plaintext or in a form the host can unwrap (TLS EN-TLS-110, ARCH EN-ARCH-013); only public keys, certificates, CSRs and metadata are returned. *Verify:* I of the opcode layouts and T at HDRV (SEC): run every credential opcode; no response contains private key, PSK or session secret material (scan for known values).
- **EN-REG-107** [MUST] CRED_COMMIT of a CRED_SET MUST fail with `CRED_KEY_MISMATCH` (RESULT1 = 0x10, `EN_TLS_ERR_CRED_MISMATCH`) if the leaf certificate public key does not match KEY_HANDLE (TLS EN-TLS-111), leaving any existing object with that id unchanged. *Verify:* T at HDRV: CRED_COMMIT with a mismatching certificate and key; `CRED_KEY_MISMATCH` RESULT1 = 0x10 and the earlier object unchanged.
- **EN-REG-108** [MUST] An upload context not committed within 60 s of its last CRED_WRITE MUST be discarded by the device, and its CRED_COMMIT MUST then fail with `NOT_FOUND`. *Verify:* T at HDRV: leave an upload uncommitted for 60 s; the context is discarded and CRED_COMMIT gives `NOT_FOUND`.

### 10.6 Debug and test

| Opcode | SQE fields | CQE fields | Errors |
|---|---|---|---|
| LOOPBACK | In BUF / INLINE = pattern. addr(P0,P1) = output buffer, P2 = its length. Device copies input to output unchanged. | RESULT0 = bytes copied. | `BUFFER_TOO_SMALL` |
| TEST_INJECT | P0 = fault id (MGT 42 Table 7.6). P1..P3 = fault parameters. | RESULT0 = injection token. | `PERMISSION` (RESULT1 = 3) for a class S fault unless `DEV_STATUS.TEST_MODE` = 1; `NOT_FOUND` (unknown fault id); `BUSY` (another injection armed) |

- **EN-REG-109** [DELETED] Superseded by EN-REG-126: class N (non-secret) faults are privileged MGT diagnostics available in every lifecycle state (VER DFT-03n); only class S faults need test mode.
- **EN-REG-126** [MUST] TEST_INJECT MUST accept a class N fault id (MGT 42 Table 7.6) from an authorized submission source (privilege CFG) in every lifecycle state, and MUST complete a class S fault id with `PERMISSION` (RESULT1 = 3) and no effect unless `DEV_STATUS.TEST_MODE` = 1. *Ref:* ARCH EN-ARCH-014, EN-ARCH-021; VER DFT-03n / DFT-03s, EN-VER-040. *Verify:* T at HDRV (SEC): TEST_INJECT with class N ids in each lifecycle state and class S ids with test mode off (`PERMISSION` RESULT1 = 3).

### 10.7 Ownership and test mode (SEC 31 Sections 8.5 and 9.3)

The three authenticated operations are two-step challenge-response commands with the same SQE shape: P0[7:0] =
SUBOP (0 CHALLENGE, 1 SUBMIT). CHALLENGE returns a `SecChallenge` in Out BUF; SUBMIT carries a `SecToken` in In BUF.
SEC 31 defines the signed messages, keys, counters and detail codes; REG defines only the encoding below (accepted by SEC EN-SEC-231).

`SecChallenge` (72 bytes): `{u8 nonce[32]; u8 device_id[32]; u32 owner_epoch; u8 lifecycle; u8 owner_state;
u8 tm_entries; u8 rsvd}`; `nonce` is a fresh DRBG value, the other fields mirror `SEC_STATUS` and the OTP epoch.

`SecToken` (56-byte header plus variable parts, little-endian): `{u32 magic = 0x4B544E45 ("ENTK"); u16 version = 1;
u16 type (1 UNLOCK, 2 CLAIM, 3 TM_ENTER); u32 flags; u32 epoch; u8 nonce[32]; u32 content_len; u16 sig_classic_len;
u16 sig_pq_len}` followed by `content[content_len]`, the classical signature (ECDSA P-384, r || s, 96 bytes) and the
post-quantum signature (ML-DSA-65, 3,309 bytes, always present: EN-REG-158). Flags: UNLOCK bit 0
reserved (0, ignored; formerly `KEEP_DATA`: a transfer always wipes), bit 1 `ALLOW_HARD`; CLAIM bit 0 `HARD_OWNERSHIP`; TM_ENTER none. Content: UNLOCK empty; CLAIM the new
owner control block content (SEC EN-SEC-162); TM_ENTER `{u32 feature_mask; u32 key_id}`.

| Opcode | SQE fields | CQE fields | Errors (besides generic) |
|---|---|---|---|
| SEC_OWNER_UNLOCK | SUBOP 0: Out BUF >= 72 B. SUBOP 1: In BUF = `SecToken` type 1, epoch = current `OWNER_EPOCH`. | SUBOP 0: RESULT0 = 72. SUBOP 1: RESULT0 = `OWNER_WINDOW_S`. On success the device posts the CQE, sets `OWNER_STATE` = UNLOCKED and performs R3 (cause 12) into BL2 ownership mode (`DEV_STATUS.RECOVERY_MODE` = 1). | `SEC_AUTH_FAILED`, `SEC_NONCE_INVALID`, `SEC_WRONG_STATE` (already UNLOCKED), `SEC_RATE_LIMITED` |
| SEC_OWNER_CLAIM | As UNLOCK, type 2, epoch = `OWNER_EPOCH` + 1; mailbox only, accepted only while `OWNER_STATE` = UNLOCKED (BL2 ownership mode presents `RECOVERY_MODE` = 1, which alone is not sufficient). | SUBOP 1: RESULT0 = new `OWNER_EPOCH`. On success the device posts the CQE, then performs R3 (cause 12) into the new owner's firmware. | `SEC_AUTH_FAILED`, `SEC_NONCE_INVALID`, `SEC_WRONG_STATE` (`OWNER_STATE` not UNLOCKED, including a recovery boot of an OWNED device, or a CLAIM already accepted in this window), `SEC_LIMIT_REACHED` (hard-ownership slots or owner SVN) |
| SEC_TM_ENTER | As UNLOCK, type 3. | SUBOP 1: RESULT0 = `TM_ENTRIES` after entry; the CQE is posted only after the zeroization of SEC EN-SEC-142; then `DEV_STATUS.TEST_MODE` = 1. | `SEC_WRONG_STATE` (lifecycle not TEST), `SEC_AUTH_FAILED`, `SEC_NONCE_INVALID`, `SEC_RATE_LIMITED` (RESULT1 = retry-after ms), `SEC_LIMIT_REACHED` (64 entries) |
| SEC_TM_EXIT | - | RESULT0 = 0; the CQE is posted only after the exit actions of SEC EN-SEC-144; SUCCESS also when test mode was not active. | - |

- **EN-REG-144** [MUST] A SUBMIT MUST be checked against the outstanding challenge of the same opcode, which the device keeps until it is consumed by one SUBMIT (pass or fail), replaced by a new CHALLENGE, 60 s elapse, or any reset; without a matching challenge the command MUST complete with `SEC_NONCE_INVALID`. *Verify:* T at HDRV (SEC): SUBMIT with no challenge, a consumed challenge, a replaced one and one older than 60 s; each `SEC_NONCE_INVALID`; reset discards the challenge.
- **EN-REG-145** [MUST] The device MUST complete all signature, epoch, nonce, lifecycle and counter checks before changing any state; a failing SUBMIT MUST change nothing except the failure back-off counter, and every SUBMIT (pass or fail) and every SEC_TM_EXIT MUST create an MGT audit entry and an IF-19 event. *Ref:* SEC EN-SEC-141, EN-SEC-145, EN-SEC-165. *Verify:* T at HDRV/FI (SEC): failing SUBMITs (signature, epoch, nonce, lifecycle, counter) leave state unchanged except the back-off counter; audit entry and IF-19 event for every SUBMIT and SEC_TM_EXIT.

### 10.8 L2 path (`FEAT_L2PT`; semantics Section 4.6)

All opcodes complete with `NOT_SUPPORTED` when `CAP_FEAT.FEAT_L2PT` = 0. Queues: P0[3:0] = queue q, P0[4] = direction
(0 TX, 1 RX). Link-dependent parameters and tables use P0[27:24] = link id (0 when `CAP_LINK.N_LINKS` = 1; a link id at or
above `N_LINKS` is `INVALID_FIELD`). Descriptor and completion formats are HIF 12 Section 11.2; REG does not restate them.

| Opcode | SQE fields | CQE fields | Errors (besides generic) |
|---|---|---|---|
| L2_ADMIN_SET | P0[15:0] = parameter id (Table 4.9). P1 = value, or P2/P3 = MAC for MAC_HOST. P0 bit 31 = validate only. | RESULT0 = previous value (bits 31:0). | `INVALID_FIELD` (unknown id or range, TX weight pair below 25 % stack share with RESULT1 = 4), `L2_MAC_INVALID`, `L2_RULE_CONFLICT`, `L2_RING_BUSY` (MTU or SHARED_MAC while a queue is enabled), `CFG_REQUIRES_NET_DOWN` (SHARED_MAC, SHARED_IP, SHARED_ADDR_MASTER or SHARED_MAC_LOCK while the link is enabled), `NOT_SUPPORTED` (SHARED_MAC = 1 without the tag; ALLOW_DEV_TO_HOST = 1) |
| L2_ADMIN_GET | P0[15:0] = parameter id. | RESULT0 = value bits 31:0, RESULT1 = bits 47:32 (MAC). | `INVALID_FIELD` |
| L2_RULE_SET | P0[7:0] = rule index. In BUF / INLINE = rule record (48 B, Table 4.11); an all-zero VALID with ENABLE = 0 clears the slot. | - | `INVALID_FIELD` (index >= NUM_RULES, reserved bits, priority below 16, QUEUE >= NUM_RXQ and not 0xFF), `NO_RESOURCES`, `L2_RULE_CONFLICT` |
| L2_RULE_GET | P0[7:0] = rule index. Out BUF >= 64 B. | RESULT0 = 64 (record and counters). | `INVALID_FIELD`, `BUFFER_TOO_SMALL` |
| L2_LIST_SET | P0[7:0] = list id (Table 4.10), P0[15:8] = entry count. In BUF = entries. | - | `INVALID_FIELD`, `NO_RESOURCES` (RESULT1 = capacity), `L2_RULE_CONFLICT` |
| L2_LIST_GET | P0[7:0] = list id. Out BUF. | RESULT0 = entry count, RESULT1 = capacity. | `BUFFER_TOO_SMALL` |
| L2_RING_SETUP | P0[3:0] queue q, P0[4] direction, P0[11:8] ENTRIES_LOG2 (descriptor ring and completion ring have this depth; 6..`MAX_ENTRIES_LOG2`), P0[12] LOCATION (0 HOST, 1 DEV), P0[23:16] completion vector (0xFF = none; MSI-X index, below `CAP1.MAX_VECTORS`). addr(P1,P2) = descriptor ring base, addr(P3,P4) = completion ring base (HOST: 64-byte aligned; both 0 for DEV). P5[15:0] = RX buffer size (RX only; multiple of 64, >= 2048; 0 for TX). In BUF = up to 8 buffer regions `{u64 base; u64 length}` (HOST: 4 KiB aligned, no overlap, no wrap; empty for DEV). | RESULT0 = DEV descriptor ring offset, RESULT1 = DEV completion ring offset, RESULT2 = DEV buffer-slot area offset, each an offset into the host-visible device-memory window (0 for HOST; never a raw device address, EN-REG-142). `L2_xXQ_INFO` and `L2_xXQ_VECTOR` then reflect the setup and the queue is CONFIGURED. | `L2_RING_BUSY`, `L2_REGION_INVALID` (RESULT1 = region index), `INVALID_FIELD` (queue >= NUM_xXQ, depth, buffer size, vector), `NO_MEMORY` (`PKT_RX` or `PKT_TX` pool quota), `QUEUE_ADDR_INVALID` (HOST location on SPI/QSPI, EN-REG-012) |
| L2_RING_TEARDOWN | P0[3:0] queue, P0[4] direction; P0 bit 31 = all queues. | - | `INVALID_FIELD` |
| L2_PORT_RESERVE | P0[3:0] op: 0 RESERVE, 1 RELEASE, 2 CLEAR_ALL; P0[27:24] = link id. P1[7:0] = protocol (6 TCP, 17 UDP), P1[15:8] = IP version (0 any, 4, 6), P1 bit 16 = DST_IP_VALID. P2[15:0] = port low, P2[31:16] = port high (equal for one port). P3-P6 = destination IP, network order (IPv4 in P3), used only with DST_IP_VALID. | RESULT0 = entries in use, RESULT1 = `HOST_RES_MAX`. | `CFG_CONFLICT` (overlaps a device-owned port or the device ephemeral range; RESULT1 = first conflicting port), `NO_RESOURCES` (table full: the L3 `ST_LIMIT`; RESULT1 = `HOST_RES_MAX`), `NOT_FOUND` (RELEASE of an unknown entry), `INVALID_FIELD`, `PERMISSION` (`L2_LOCK`) |
| L2_ADMIN_SAVE | P0[0] = 0 save parameters, rules and lists (not queues) for reload after R2/R3, 1 erase the saved set. | - | `CFG_PERSIST_FAILED` |

---

### 10.9 Links and external PHY (link-independent; ARCH EN-ARCH-037, EN-ARCH-044)

All four opcodes address a link instance by P0[3:0] = link id (below `CAP_LINK.N_LINKS`, else `INVALID_FIELD`), are available in
every lifecycle state and are not gated by test mode. A link type or build that lacks an operation completes it with `NOT_SUPPORTED`.

`LinkRecord` (64 bytes, little-endian; `LINK_GET` Out BUF): `{u8 type; u8 flags (bit 0 link up, 1 enabled, 2 power-save, 3 EEE active, 4 FEC active);
u16 mtu; u32 speed_mbps; u32 caps (IF-29 `link_caps`); u8 mac[6]; u16 rsvd; u32 phy_id; u8 mdio_addr; u8 if_mode; u16 phy_status;
u32 abilities (speed bits as in `link_caps`); u32 link_down_events; u32 link_up_events; u16 max_mtu (IF-29 `link_caps`); u8 n_ucast_addr (entries the link filter holds, entry 0 is the link MAC); u8 mcast_filter (0 none, 1 list, 2 all); u8 rsvd[20]}`.

| Opcode | SQE fields | CQE fields | Errors (besides generic) |
|---|---|---|---|
| LINK_GET | P0[3:0] link. Out BUF >= 64 B. | RESULT0 = 64 (`LinkRecord`). | `INVALID_FIELD`, `BUFFER_TOO_SMALL` |
| LINK_SET | P0[3:0] link; P0[11:8] op: 0 ENABLE, 1 DISABLE (the link only; the interface-down state that `L2_ADMIN` changes need is `NET_DOWN`), 2 SET_MTU (P1 = bytes), 3 POWER_SAVE (P1 = 0/1), 4 EEE (P1 = 0/1, `FEAT_EEE`), 5 FEC (P1 = 0 off, 1 auto, 2 clause 74; `FEAT_FEC`), 6 UCAST_LIST (P1 = n additional unicast addresses, at most `n_ucast_addr` - 1; In BUF = n x 6-byte MAC; replaces the list), 7 MCAST_FILTER (P1 = 0 none, 1 list, 2 all; for 1: P2 = n and In BUF = n x 6-byte group addresses; replaces the list). Operations 6 and 7 program the link-level receive filters (IF-29 `link_cfg`) and do not change the L2 steering rules. | RESULT0 = previous value of the item (0 for ENABLE/DISABLE and the list operations). | `INVALID_FIELD` (SET_MTU outside 68 to `max_mtu`; RESULT1 = `max_mtu`), `NO_RESOURCES` (a list that does not fit), `NOT_SUPPORTED`, `PERMISSION` (`CFG_LOCK`), `BUSY` (link change in progress) |
| PHY_MDIO | P0[3:0] link; P0[4] write; P0[5] clause (0 clause 22, 1 clause 45); P0[12:8] device (clause 45; 0 for clause 22); P0[23:16] MDIO port address (0xFF = the PHY of `LINK_PHY_STATUS.MDIO_ADDR`); P1[15:0] register; P2[15:0] value (write). | RESULT0 = value read (read) or written (write). | `TIMEOUT` (no MDIO response), `PERMISSION` (a write without privilege CFG), `INVALID_FIELD` |
| PHY_CTRL | P0[3:0] link; P0[11:8] op: 0 RESET (pulse `PHY_RST_N`, then rediscover the identifier), 1 RESTART_AN, 2 LOOPBACK (P1 = 0 off, 1 PHY loopback, 2 MAC loopback), 3-15 reserved. | RESULT0 = 0. | `INVALID_FIELD`, `NOT_SUPPORTED`, `TIMEOUT`, `BUSY` |

Link up/down, speed and PHY interrupt changes are reported as events `LINK_UP` and `LINK_DOWN` (Section 12.3) and in `LINK_INFO` and `LINK_PHY_STATUS`; the PHY CSR window itself is not host-visible
(OI-REG-34).

---

## 11. Status codes (shared)

### 11.1 Table

`STATUS` is u16: bits 15:8 = class, bits 7:0 = code. This is the only host-visible status space (IFC EN-IFC-015). The
`IFC origin` column shows the IFC 01 Section 3.5 internal `Status` that typically produces the code (for traceability;
SCE 43 and MGT 42 define the exact mapping). The host error mapping is API 41 Section 8.

| Code | Name | Meaning | IFC origin | RESULT1 detail |
|---|---|---|---|---|
| 0x0000 | SUCCESS | Completed successfully. | ST_OK | - |
| 0x0001 | INVALID_OPCODE | Reserved, unknown or unlisted vendor opcode. | ST_UNSUPP | - |
| 0x0002 | INVALID_FIELD | Reserved bits set, parameter out of range, bad flag combination. | ST_INVAL | Byte offset of the offending SQE field, or opcode-specific |
| 0x0003 | INVALID_HANDLE | Handle class/index/generation invalid or stale. | ST_NOT_FOUND | - |
| 0x0004 | INVALID_STATE | Command not valid in the object's or device's current state. | ST_INVAL | Object state |
| 0x0005 | CMD_ID_CONFLICT | CMD_ID already outstanding on this SQ. | - | - |
| 0x0006 | BUFFER_ERROR | Buffer out of range, misaligned, wrong location, or DMA fault. | ST_HW_ERR | 0 range/location, 1 DMA fault, 2 SGL malformed |
| 0x0007 | BUFFER_TOO_SMALL | Output buffer too small; nothing written. | - | - (RESULT0 = bytes needed) |
| 0x0008 | ABORTED | Cancelled by ABORT or by socket close. | ST_ABORTED | - |
| 0x0009 | ABORTED_SQ_DELETED | SQ deleted while the command was outstanding. | ST_ABORTED | - |
| 0x000A | ABORTED_RESET | R1/R2 reset while outstanding (posted only if the CQ survives). | ST_ABORTED | Reset level |
| 0x000B | TIMEOUT | SQE TIMEOUT_MS expired. | ST_TIMEOUT | - |
| 0x000C | NOT_SUPPORTED | Feature not built or not enabled (capability bit 0). | ST_UNSUPP | - |
| 0x000D | PERMISSION | Wrong submission source, privilege locked, lifecycle or test-mode gate. | ST_PERM | 0 source, 1 ADMIN_LOCK, 2 lifecycle, 3 test mode |
| 0x000E | BUSY | Temporarily unable; retry later. | ST_BUSY | - |
| 0x000F | INTERNAL_ERROR | Unexpected device error; logged. | ST_HW_ERR | Log sequence number |
| 0x0010 | WOULD_BLOCK | DONTWAIT and the operation would block. | ST_AGAIN | - |
| 0x0011 | NO_RESOURCES | A table or per-object limit is full. | ST_LIMIT | Limit id |
| 0x0012 | NO_MEMORY | Device buffer memory exhausted. | ST_NO_BUF | PBM pool id |
| 0x0013 | IN_PROGRESS | DONTWAIT connect/handshake started; completion by event. | ST_AGAIN | - |
| 0x0014 | ALREADY | Operation already in progress or object already exists. | - | - |
| 0x0015 | NOT_FOUND | Named object/record (group, dump, ticket, context) does not exist. | ST_NOT_FOUND | - |
| 0x0016 | DATA_POISONED | Uncorrectable memory error in this command's data; the connection was aborted. | ST_POISON | - |
| 0x0101 | INVALID_QUEUE_ID | Queue id out of range or reserved. | - | - |
| 0x0102 | INVALID_QUEUE_SIZE | Entries out of range. | - | - |
| 0x0103 | QUEUE_EXISTS | Queue id in use. | - | - |
| 0x0104 | CQ_IN_USE | CQ still referenced. | - | - |
| 0x0105 | INVALID_VECTOR | Vector >= CAP1.MAX_VECTORS. | - | - |
| 0x0106 | QUEUE_ADDR_INVALID | Base misaligned, wrong location, outside queue region. | - | - |
| 0x0107 | INVALID_CQ | Referenced CQ does not exist or lacks EVENTS. | - | - |
| 0x0201 | ADDR_IN_USE | Local address/port in use. | ST_ADDR_IN_USE | - |
| 0x0202 | ADDR_NOT_AVAIL | Local address not assigned to the device. | XPT owner range | - |
| 0x0203 | CONN_REFUSED | Peer refused (RST to SYN, ICMP port unreachable). | ST_CONN_REFUSED | - |
| 0x0204 | CONN_RESET | Connection reset by peer. | ST_CONN_RESET | - |
| 0x0205 | CONN_ABORTED | Connection aborted locally (resource, TLS failure on accepted socket). | ST_ABORTED | - |
| 0x0206 | NOT_CONNECTED | Socket not connected. | ST_NOT_CONN | - |
| 0x0207 | IS_CONNECTED | Socket already connected. | ST_INVAL | - |
| 0x0208 | HOST_UNREACH | No route or neighbor resolution failed. | ST_UNREACH | ICMP type/code if any |
| 0x0209 | NET_UNREACH | Network unreachable. | ST_UNREACH | ICMP type/code if any |
| 0x020A | NET_DOWN | Link down or interface administratively down. | - | - |
| 0x020B | PIPE | Send after local SHUT_WR or peer close. | ST_CLOSED | - |
| 0x020C | MSG_SIZE | Datagram too large. | ST_INVAL | Maximum payload |
| 0x020D | AF_NOT_SUPPORTED | Address family not supported. | ST_UNSUPP | - |
| 0x020E | PROTO_NOT_SUPPORTED | Type/protocol combination not supported. | ST_UNSUPP | - |
| 0x020F | OPT_NOT_SUPPORTED | Unknown level/option or wrong direction. | ST_UNSUPP | - |
| 0x0210 | CONN_TIMEOUT | Connect timeout, retransmission or user timeout. | ST_TIMEOUT | - |
| 0x0211 | NOT_LISTENING | ACCEPT on a non-listening socket. | ST_INVAL | - |
| 0x0212 | SOCKET_LIMIT | `N_SOCKETS` handles in use. | ST_LIMIT | - |
| 0x0301 | DNS_NXDOMAIN | Name does not exist. | ST_NOT_FOUND | - |
| 0x0302 | DNS_NO_DATA | Name exists, no address of the requested type. | ST_NOT_FOUND | - |
| 0x0303 | DNS_SERVFAIL | Server failure / bad response. | ST_PROTO | DNS RCODE |
| 0x0304 | DNS_TIMEOUT | No response within the timeout. | ST_TIMEOUT | - |
| 0x0305 | DNS_NO_SERVER | No DNS server configured or reachable. | ST_UNREACH | - |
| 0x0306 | DNS_BAD_NAME | Malformed name. | ST_INVAL | - |
| 0x0400 + c | TLS_* | TLS error, c = TLS 30 Section 13.1 code (0x01..0x12): 0x0401 TLS_CONFIG, 0x0402 TLS_STATE, 0x0403 TLS_TIMEOUT, 0x0404 TLS_PEER_ALERT, 0x0405 TLS_PROTOCOL, 0x0406 TLS_NEGOTIATION, 0x0407 TLS_CERT_VERIFY, 0x0408 TLS_NAME_MISMATCH, 0x0409 TLS_NO_TIME, 0x040A TLS_BAD_MAC, 0x040B TLS_ALPN, 0x040C TLS_RESOURCE, 0x040D TLS_CRYPTO, 0x040E TLS_TRUNCATED, 0x040F TLS_POLICY, 0x0410 reserved (provisioning mismatch is reported as CRED_KEY_MISMATCH), 0x0411 TLS_NO_CRED, 0x0412 TLS_OCSP. | ST_AUTH_FAIL / ST_INTEGRITY / ST_PROTO / ST_UNSUPP | Alert description sent or received (0 if none); RESULT2 = verify bitmask for 0x0407/0x0408 |
| 0x0501 | CRED_PARSE_ERROR | Credential payload malformed. | ST_INVAL | TLS code; RESULT2 = byte offset |
| 0x0502 | CRED_TYPE_MISMATCH | TLV not allowed for this kind, or wrong key type. | ST_INVAL | TLV key |
| 0x0503 | CRED_IN_USE | Object referenced by a socket, profile or credential set. | ST_BUSY | - |
| 0x0504 | CRED_STORE_FULL | No free slot. | ST_LIMIT | - |
| 0x0505 | CRED_KEY_MISMATCH | Leaf certificate does not match the key. | ST_INVAL | 0x10 |
| 0x0506 | SECURITY_POLICY | Forbidden by SEC policy or lifecycle. | ST_PERM | SEC detail |
| 0x0601 | FW_IMAGE_INVALID | Header/format/HW ID/type invalid. | ST_INVAL | SEC detail |
| 0x0602 | FW_SIGNATURE_INVALID | Signature verification failed. | ST_AUTH_FAIL | SEC detail |
| 0x0603 | FW_ROLLBACK_REJECTED | SVN below anti-rollback counter or downgrade not allowed. | ST_PERM | Current SVN |
| 0x0604 | FW_SLOT_INVALID | No usable target slot. | ST_INVAL | - |
| 0x0605 | FW_SEQUENCE_ERROR | Out-of-order FWUP command or offset. | ST_INVAL | Expected offset |
| 0x0606 | FW_FLASH_ERROR | Flash write/erase failure. | ST_HW_ERR | - |
| 0x0607 | FW_SIZE_INVALID | Image size out of range. | ST_INVAL | Maximum size |
| 0x0608 | FW_UPDATE_IN_PROGRESS | Another update session is active. | ST_BUSY | - |
| 0x0701 | CFG_UNKNOWN_KEY | Unknown configuration key. | ST_NOT_FOUND | - |
| 0x0702 | CFG_INVALID_VALUE | Value out of range or wrong length. | ST_INVAL | - |
| 0x0703 | CFG_READ_ONLY | Key is read-only. | ST_PERM | - |
| 0x0704 | CFG_REQUIRES_NET_DOWN | Key can change only while the LIF is down. | ST_BUSY | - |
| 0x0705 | CFG_PERSIST_FAILED | Persistent store write failed. | ST_HW_ERR | - |
| 0x0706 | CFG_CONFLICT | Value conflicts with another key in the same command or running config. | ST_INVAL | Conflicting key |
| 0x0801 | SEC_AUTH_FAILED | Token or response signature invalid, wrong key, wrong device id or epoch. | ST_AUTH_FAIL | SEC detail |
| 0x0802 | SEC_NONCE_INVALID | No outstanding challenge, nonce mismatch, or challenge older than 60 s. | ST_INVAL | - |
| 0x0803 | SEC_RATE_LIMITED | Attempt refused by the failure back-off (SEC EN-SEC-141). | ST_BUSY | Retry-after, ms |
| 0x0804 | SEC_LIMIT_REACHED | A one-way counter is exhausted (`TM_ENTRIES`, hard-ownership slots, owner SVN). | ST_PERM | Counter id |
| 0x0805 | SEC_WRONG_STATE | Owner state or lifecycle does not allow the operation (e.g. CLAIM while OWNED, TM_ENTER outside TEST). | ST_PERM | `SEC_STATUS` bits 20:0 |
| 0x0901 | L2_RULE_CONFLICT | Rule, list entry or flag would let the host path receive a device-stack frame or send as the device stack (SEC EN-SEC-211, 214). | ST_PERM | Offending field index |
| 0x0902 | L2_MAC_INVALID | `MAC_host` equals `MAC_dev`, or is multicast/broadcast/zero (SEC EN-SEC-217). | ST_INVAL | - |
| 0x0903 | L2_RING_BUSY | Ring is enabled; disable it first. | ST_BUSY | Ring id |
| 0x0904 | L2_REGION_INVALID | Buffer region misaligned, overlapping, wrapping, too many, or outside a DEV aperture. | ST_INVAL | Region index |
| 0x0F01 | DEVICE_NOT_READY | Device not in a state that accepts this command. | - | STATE |
| 0x0F02 | DEVICE_FATAL | Device in FAULT. | - | FATAL_CODE |

- **EN-REG-110** [MUST] The device MUST NOT return a status code that is not in Table 11.1; new codes are added only by a REG minor version (SPEC_VER.MINOR). *Verify:* I of Table 11.1 against all completions seen in the whole HDRV suite (status monitor): no value outside the table.
- **EN-REG-111** [MUST] For every TLS_* status the device MUST set RESULT1 to the TLS alert description sent or received (0 if none) and, for 0x0407 and 0x0408, RESULT2 to the TLS 30 Section 13.2 verify-result bitmask (TLS EN-TLS-122). *Verify:* T at HDRV: provoke each TLS status with an injected alert; RESULT1 equals the alert and RESULT2 the verify bitmask for 0x0407/0x0408.

---

## 12. Events (shared)

An event is a CQE with TYPE = 1, CMD_ID = 0xFFFF, SQ_ID = 0xFFFF, STATUS = 0. RESULT0[15:0] = event code,
RESULT0[31:16] = event qualifier (per code), HANDLE = object (socket, credential) or 0xFFFFFFFF.

### 12.1 Delivery rules

- Socket events go to the socket's event CQ (SOCK_OPEN P5 / SOCK_ACCEPT P0), else to the default event CQ
  (EVENT_CONFIG P1; before any EVENT_CONFIG, the admin CQ if `AQ_ATTR.ACQ_EVENTS` = 1). Other events go to the
  default event CQ.
- **Readiness events** (READABLE, WRITABLE, ACCEPTABLE, PEER_FIN, HUP, TLS_READY) are **armed, one-shot** by SOCK_ARM:
  at most one event per arm. **Completion events** (SOCK_CONNECTED for DONTWAIT connects, SOCK_ERROR, SOCK_ZC_RX,
  SOCK_TLS_TICKET) are always delivered. **Management events** are coalesced per event code: at most one unconsumed
  event per code per CQ; a coalesced event carries the latest data.
- Reservation for event CQ c (used by Section 7.6): `EVT_RESERVE(c) = 2 x (sockets whose events target c) +
  (buffers of ZC pools used by those sockets) + 32`.

- **EN-REG-112** [MUST] The device MUST post at most one readiness event per SOCK_ARM, and MUST post it immediately if any armed condition is already true when SOCK_ARM executes. *Verify:* T at HDRV: SOCK_ARM with a condition already true and not yet true; one event each, immediate in the first case.
- **EN-REG-113** [MUST] The device MUST NOT have more than one unconsumed SOCK_ERROR event and one unconsumed completion event of each other code per socket, nor more than one unconsumed management event per code per CQ. *Verify:* T at HDRV: repeat events without consuming; no more than one unconsumed event per code and socket.
- **EN-REG-114** [MUST] If the device must drop an event (CQ full despite reservation), it MUST set CFLAGS.OVERFLOW on the next event it posts to that CQ and post `EVENT_OVERFLOW` with RESULT1 = number lost; it MUST NOT drop command completions or SOCK_ZC_RX events (it stalls instead). *Verify:* T at HDRV/FI: overflow an event CQ; `OVERFLOW` on the next event and `EVENT_OVERFLOW` with RESULT1 = count; completions and ZC events never dropped.
- **EN-REG-115** [MUST] Events of a class disabled in EVENT_CONFIG P0 MUST NOT be posted, except QUEUE_ERROR and EVENT_OVERFLOW, which are always posted. *Verify:* T at HDRV: disable each event class; only `QUEUE_ERROR` and `EVENT_OVERFLOW` still appear.

### 12.2 Event classes (EVENT_CONFIG P0)

| Bit | Class | Default after ENABLE |
|---|---|---|
| 0 | SOCKET | 1 |
| 1 | NET | 1 |
| 2 | LOG | 0 |
| 3 | HEALTH | 1 |
| 4 | QUEUE (always on) | 1 |
| 5 | FW | 1 |
| 6 | CRED | 1 |
| 7 | TIME | 1 |

### 12.3 Event codes

| Code | Name | Class | HANDLE | RESULT0[31:16] | RESULT1 | RESULT2 | RESULT3 |
|---|---|---|---|---|---|---|---|
| 0x0101 | SOCK_READABLE | SOCKET | socket | 0 | Bytes readable | - | - |
| 0x0102 | SOCK_WRITABLE | SOCKET | socket | 0 | Send space bytes | - | - |
| 0x0103 | SOCK_ACCEPTABLE | SOCKET | listener | 0 | Pending connections | - | - |
| 0x0104 | SOCK_CONNECTED | SOCKET | socket | 1 if TLS handshake included | - | - | - |
| 0x0105 | SOCK_PEER_FIN | SOCKET | socket | 0 | - | - | - |
| 0x0106 | SOCK_HUP | SOCKET | socket | 0 | - | - | - |
| 0x0107 | SOCK_ERROR | SOCKET | socket | 0 | Status code | TLS alert | Verify bitmask |
| 0x0108 | SOCK_TLS_READY | SOCKET | socket | 0 | Negotiated version | Cipher suite | - |
| 0x0109 | SOCK_ZC_RX | SOCKET | socket | Pool INDEX | Buffer id | Length | [15:0] offset, bit 16 EOF, bit 17 reserved (0) |
| 0x010A | SOCK_TLS_TICKET | SOCKET | socket | 0 | Ticket lifetime s | - | - |
| 0x0201 | LINK_UP | NET | none | LIF | Speed Mb/s | bit 0 full duplex, bit 1 pause RX, bit 2 pause TX | - |
| 0x0202 | LINK_DOWN | NET | none | LIF | - | - | - |
| 0x0203 | ADDR_CHANGE | NET | none | LIF | Family (4/6) | State (0 tentative, 1 preferred, 2 deprecated, 3 removed, 4 DAD failed) | - |
| 0x0204 | DHCP_LEASE | NET | none | LIF | 0 acquired, 1 renewed, 2 lost, 3 NAK | Lease seconds | - |
| 0x0205 | DNS_SERVERS_CHANGED | NET | none | LIF | Server count | - | - |
| 0x0206 | ADDR_CONFLICT | NET | none | LIF | Family | - | - |
| 0x0207 | MODULE_CHANGE | NET | none | 0 | 0 removed, 1 inserted | - | - |
| 0x0301 | LOG | LOG | none | 0 | Log sequence | [7:0] severity, [15:8] block, [31:16] code | Argument 0 |
| 0x0302 | HEALTH | HEALTH | none | 0 | HEALTH_STATUS | Changed bits | Temperature |
| 0x0303 | QUEUE_ERROR | QUEUE | none | 0 = SQ, 1 = CQ | Queue id | Status code | - |
| 0x0304 | EVENT_OVERFLOW | QUEUE | none | 0 | Events lost | - | - |
| 0x0305 | TIME_REQUIRED | TIME | none | 0 | - | - | - |
| 0x0306 | CRED_EXPIRING | CRED | credential | 0 | Days to not_after (0 = expired) | - | - |
| 0x0307 | FW_STATE | FW | none | 0 | FWUP session state | FW_STATUS | - |
| 0x0308 | RESOURCE_LOW | HEALTH | none | 0 | PBM pool id | Percent free | - |

---

## 13. Open issues

Assumptions are labelled `A-REG-NN` in the text and tracked here.

| ID | Issue | Assumption in this draft | Needs |
|---|---|---|---|
| OI-REG-01 | HIF 12 v0.4 now exists; its queue, doorbell and phase-tag terminology and the Section 8 layouts are used as written in HIF (Project Lead ruling 2026-12-04: HIF owns the L2 formats). | Residual alignment items for the L2 path are in OI-REG-23; the admin and socket SQ/CQ names are unchanged. | Hardware Engineer |
| OI-REG-02 | ARCH 5.2/5.3 mention "socket data rings"; REG realizes data transfer as SEND/RECV commands on I/O SQs referencing buffers (one command model for PCIe and SPI). | No separate per-socket data rings. HIF may propose them for `FEAT_10G` performance. | Hardware Engineer |
| OI-REG-03 | SPI/QSPI transport contract (A-REG-01): 16-bit address, word bursts, CRC, burst boundaries, PCIe access sizes, IF-14 latency bound (64/250 `clk_core` cycles), and torn-CQE protection on SPI (A-REG-03). | As stated in Sections 3.3, 3.5, 7.4. | Hardware Engineer |
| OI-REG-04 | RESOLVED (ARCH OI-ARCH-36, v0.11) | READY, ENABLING, RUN and DISABLING are accepted as sub-states of ARCH `READY`; FW_ACTIVATE is a `BOOT` sub-state; RESETTING is transitional. | none | none |
| OI-REG-05 | Socket and queue retention in IDLE/SLEEP and wake latency bound. | Sockets and queues retained; latency per MEM 13. | Hardware Engineer |
| OI-REG-06 | Host privilege model (SEC EN-SEC-039/084, OI-SEC-03): REG treats mailbox + admin SQ as privileged (CRED_ADMIN, FW_ADMIN) and I/O SQs as unprivileged (A-REG-05), plus `ADMIN_LOCK`. PCIe has one function, so isolation relies on the host OS mapping only the doorbell page / I/O queues to unprivileged software. | As stated. A PCIe SR-IOV or second-BAR split is not in baseline. | Security Engineer, Hardware Engineer |
| OI-REG-07 | `FW_STATUS.BOOT_ERROR` codes, SEC detail codes in FWUP CQEs, attestation report format (SEC_ATTEST), key usage flag encoding (KEY_GENERATE P1). | Resolved: SEC 31 v0.2.1 Section 10.6 (detail codes), Section 6.1 (usage flags u16) and EN-SEC-052 (attestation report); REG carries them opaquely. | none |
| OI-REG-08 | RESOLVED (IFC v0.11, OI-IFC-29) | IF-13 v0.2 has two instances (0 SCE, 1 REG/MGT) steered by opcode range (Section 1.2, EN-REG-161). | none | none |
| OI-REG-09 | TLS 30 Section 16 assumed 64 concurrent sessions. | Resolved: TLS 30 / SEC 31 v0.2.1 size everything as functions of `N_TLS_SESSIONS` (SEC OI-SEC-22). | none |
| OI-REG-10 | Machine-readable register map (VER EN-VER-012, OI-VER-20). | Proposed resolution: the strict table grammar and markers of Section 4.1 (EN-REG-130) make Tables 4.2/4.3 parseable as-is; no separate IP-XACT/YAML file. VER to confirm the column set is sufficient. | Verification Engineer, Project Lead |
| OI-REG-11 | IFC IF-05 maps both NXDOMAIN and NODATA to `ST_NOT_FOUND` and SERVFAIL to `ST_PROTO`; the host API needs the distinct L3 results (Table 11.1 class 0x03). | IF-05 returns L3's `dns_answer.s` detail alongside `Status`. | Protocol Stack Engineer, Systems Architect |
| OI-REG-12 | Copy vs zero-copy (ARCH OI-ARCH-08). | Agree with ARCH: v1 is copy-only on both host interfaces (SEND completes when bytes are in device memory; RECV copies into the posted host buffer). REG reserves the `FEAT_ZCOPY` encoding (CAP_FEAT bit 8, BUF_POOL_*, ZC_RELEASE, SOCK_ZC_RX) for a later PCIe-only option. | Project Lead confirm reservation |
| OI-REG-13 | Raw L2 pass-through: Scott added the L2 packet path to v1 (2026-12-04), superseding ARCH OI-ARCH-09 "out of v1". | Registers in Section 4.6 (0x0700-0x07FF, per-queue blocks 0x4000-0x4FFF, doorbells 0x1200-0x137F, links 0x0C00) and opcodes 0x90-0x98 (SEC OI-SEC-31 ranges adopted). v0.5: adapted to ARCH v0.10/v0.11 (modes, PSW, links) and HIF 12 v0.4. | Systems Architect (informative) |
| OI-REG-14 | Fixed doorbell stride (8 bytes, all doorbells in one 4 KiB page) prevents per-queue page isolation for user-space queue mapping. | Acceptable for embedded hosts; a `DB_STRIDE` capability can be added in a minor version. | Hardware Engineer |
| OI-REG-15 | TLS 30 code 0x10 `EN_TLS_ERR_CRED_MISMATCH` is surfaced on the host interface as `CRED_KEY_MISMATCH` (0x0505) with RESULT1 = 0x10, not as 0x0410. | As stated. | Security Engineer |
| OI-REG-16 | Who assigns the IFC `HostCmd` qid field for mailbox commands, and whether IF-15 `MBX_MAX` equals one SQE plus `MBOX_BUF_SIZE`. | `MBX_MAX` = 64 + `MBOX_BUF_SIZE`; mailbox uses qid 0xFFFE. | Systems Architect |
| OI-REG-17 | RESOLVED (ARCH OI-ARCH-37) | `FEAT_EXT_PSK` (bit 23) added and mirrored by `CAP0.PSK`; persistent configuration, A/B slots, crash dump, INLINE, SGL and MSIX stay untagged implementation capabilities. | none | none |
| OI-REG-18 | Drop-reason codes (Table 4.7) need per-block counters and a confirmed mapping from each owner (EN-ARCH-018); TLS 30 Section 15.4 counters have no IDs. | Each owner exposes its drop counters on IF-18 with the Table 4.7 code; REG aggregates. | Hardware Engineer (MAC, HIF, PBM), Protocol Stack Engineer (NET, XPT), Security Engineer (TLS) |
| OI-REG-19 | Error-injection hooks behind `ERRINJ_*` and TEST_INJECT (MGT 42 Table 7.6): PBM ECC, HIF DMA error, MAC TX FCS corruption, CRY tag-fail / engine error / RNG health, KEY RAM ECC, REG mailbox timeout. | Each block provides an IF-18 hook; Security Engineer confirms the class N / class S split. | Hardware Engineer, Security Engineer |
| OI-REG-20 | RESOLVED (ARCH OI-ARCH-37) | `CAP_FEAT` bits follow the ARCH tag-table bit column (bits 0-25); bits never move; a deleted tag's bit reads 0. | none | none |
| OI-REG-21 | Capacity defaults. | Resolved by ARCH v0.9 (8 sockets, 4 TLS sessions, 2 MiB packet memory). | none |
| OI-REG-22 | The ARCH v0.12 tag table records bit numbers 15-25 (matching REG); IF-25 `l2pt` v0.2 and the PSW block are active. | Closed from the REG side; IF-25 detail remains with the Systems Architect and Hardware Engineer (MAC 11 Section 12.2 text, `link_id`). | Systems Architect |
| OI-REG-23 | HIF 12 v0.4 Section 11 reconciliation (v0.5): adopted completion rings, completion-head doorbells at 0x1300 + 8q / 0x1304 + 8q, doorbells 0x1200 + 8q / 0x1204 + 8q, up to 16 + 16 queues, RX buffer >= 2048 B, packet queue registers in 0x4000-0x4FFF (answers OI-HIF-05), MSI-X vector count `N_HQ` + 2 + `NUM_RXQ` + `NUM_TXQ`. Open for HIF: (a) the SPI/QSPI descriptor `ADDR` is a DMEM address, which conflicts with EN-SEC-224 (SEC OI-SEC-36); REG requires buffer handles or offsets into the host-visible window (EN-REG-142) and keeps this open until HIF 12 changes; (b) HIF TX completion `STATUS` is to use the REG status codes (anti-spoof = `PERMISSION`, Section 11) and the RX completion `STATUS` bits are to carry checksum, VLAN-stripped, `from_stack`, RSS-valid and LRO fields as in Table 4.13; (c) HIF names of per-queue registers (`HQ_*`) vs REG `L2_xXQ_*`. | HIF 12 owns formats; REG owns offsets and command protocol (Project Lead ruling 2026-12-04). | Hardware Engineer |
| OI-REG-24 | Steering rule capacity, CAM vs sequential match and wire-rate classification cost; MAC `N_STEER` (>= 16, default 32) is shared by device-stack entries (NET, XPT in SHARED mode: `N_SOCKETS` + `N_INT_CONN` + 16 proposed) and `NUM_RULES` host rules. | `NUM_RULES` >= 8, first-match semantics by priority; implementation per MAC 11. | Hardware Engineer |
| OI-REG-25 | RESOLVED (SEC EN-SEC-230) | `SEC_OWNER_UNLOCK`, `SEC_OWNER_CLAIM` and `SEC_TM_ENTER` use FW; `SEC_TM_EXIT` is unprivileged and never blocked; CLAIM only in `OWNER_STATE` = UNLOCKED; TM_ENTER also needs lifecycle TEST (EN-REG-157). | none | none |
| OI-REG-26 | RESOLVED (SEC EN-SEC-231) | Token envelope accepted; both signatures mandatory (96 and 3,309 bytes); `KEEP_DATA` reserved (EN-REG-158). | none | none |
| OI-REG-27 | RESOLVED (ARCH v0.10 to v0.12) | `FEAT_TLS12` is deleted; bit 3 reads 0 and is not reused. | none | none |
| OI-REG-28 | L2 path hardware behind Section 4.6: classifier and egress filter tables sized for `NUM_RULES`, list sizes (4 / 8 / 8), token bucket, 100 us queue stop, DEV-aperture layout on SPI (SEC OI-SEC-30). | Values in Tables 4.9 to 4.11 are minima. | Hardware Engineer |
| OI-REG-29 | SHARED mode: ARCH v0.12 and SEC v0.3.3 agree that SHARED is an optional `FEAT_SHARED_MAC` mode (default SEPARATE, link-down changes, sticky `SHARED_MAC_OFF`); unmatched unicast is DROP (SEC EN-SEC-240, L3 EN-L3-660) while ARCH 5.6 and MAC 12.3 still say `MISS_ACT` TO_HOST. REG follows SEC and L3 (parameter 14 fixed DROP). Shared-IP (parameter 21) is implemented as the Protocol Stack Engineer requested (OI-L3-25); SEC EN-SEC-239 makes it optional. | MAC to drop the TO_HOST miss action; SEC to confirm shared-IP controls. | Systems Architect, Hardware Engineer, Security Engineer |
| OI-REG-30 | `ALLOW_DEV_TO_HOST` appears in ARCH 5.6 but SEC and L3 have no device-to-host hairpin in v1: parameter 19 is reserved (reads 0). MAC 12 fixed rules duplicate all broadcast ARP/ND to both paths, which conflicts with ARCH 5.6 and SEC EN-SEC-233 (target-aware) and EN-SEC-237 (DHCP); MAC states that EtherType 0x8808 is always denied while SEC EN-SEC-216 makes it administrator-removable. | ARCH to drop or confirm the flag; Hardware to align the MAC fixed rules. | Systems Architect, Hardware Engineer |
| OI-REG-31 | UDP segmentation offload (`L2_OFFLOAD_CAP.USO`, optional within `FEAT_TSO`) has no descriptor flag in HIF 12 or datapath in MAC 12.8; the bit reads 0 until both define it. Also missing in HIF 12: a TSO descriptor rule for IPv6 extension headers, `L3_OFF`/`L4_OFF` for TSO (only `L3_OFF` exists), and the RX completion field that reports the LRO segment count when LRO is off. | REG reserves the bit and the capability reporting. | Hardware Engineer |
| OI-REG-32 | In SHARED mode and with shared-IP the egress source-port check (`PORT_CHK`) must exclude ports matched by TO_DEVICE entries and include host reservations; N_STEER >= 32 is thin for the shared cases (about 29 entries per link and LIF, L3 Section 17.8): 64 is recommended. SCE needs read access to host reservations for `ADDR_IN_USE`. | Proposed as stated. | Hardware Engineer, Protocol Stack Engineer |
| OI-REG-33 | `LINK_CAPS` bit meanings and 802.11 link-specific commands (0x9C-0x9F) are owned by ARCH/MAC (IF-29 `link_caps`); REG mirrors them and defines nothing for them in v1. | As stated. | Systems Architect, Hardware Engineer |
| OI-REG-34 | External PHY registers (answers PHY OI-PHY-03 and OI-PHY-13): REG exposes the PHY identifier, status, MDIO address and `IF_MODE` per link in `LINK_PHY_ID`/`LINK_PHY_STATUS`, and MDIO and PHY control through `PHY_MDIO` and `PHY_CTRL` (MGT performs them); the PHY CSR window itself is not host-visible. `HOST_SEL` strap and OTP-override visibility (ARCH OI-ARCH-18) is not yet in a REG register. | As stated; `HOST_SEL` to be added to `HOSTIF` when PLT confirms the encoding. | Hardware Engineer |
| OI-REG-35 | HIF 12 TX descriptor `ADDR` on SPI/QSPI is a DMEM address (SEC OI-SEC-36, EN-SEC-224): REG and PKT require a host-relative offset within a registered window (EN-REG-142, EN-PKT-053); the `L2_RING_SETUP` results already return offsets. | Open until HIF 12 changes. | Hardware Engineer |
| OI-REG-36 | `LINK_CAPS` bit layout is IF-29 `link_caps` (OI-IFC-27); REG mirrors it and cannot define the host-visible bit names until ARCH publishes them. | Mirror as a 32-bit word; the names go into Table 4.3 when published. | Systems Architect |
| OI-REG-37 | ARCH 5.6 names the parameter `ARP_OWNER` (default device stack); the Protocol Stack Engineer's `L3.SHARED_ADDR_MASTER` (default HOST) covers the same decision and more (address configuration, DHCP/SLAAC). REG keeps only SHARED_ADDR_MASTER (parameter 22, default HOST) and reserves parameter 13; the default flips relative to ARCH. | ARCH to rename `ARP_OWNER` to `SHARED_ADDR_MASTER` and confirm the default. | Systems Architect |
