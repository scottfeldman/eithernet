# 41 - Socket API, Host Library Contract and Driver Model (API)

| Module | API | Version | 0.3 | Status | Draft | Owner | Host Software Interface Engineer | Depends on | ARCH, IFC, REG, SCE, MGT, PKT, TLS, TCP, L3, SEC, HIF |

File spec/41-socket-api.md. Requirement IDs `EN-API-NNN`, open issues `OI-API-NN`. Reports to Project Lead. Aligned with
ARCH (00) v0.12.2, IFC (01) v0.12.2, REG (40) v0.6.1, MGT (42) v0.3, SCE (43) v0.4, PKT (44) v0.2, SEC (31) v0.3.3, TLS (30) v0.3.3, TCP (21) v0.7 and L3 (20) v0.7. Consumed by host library and driver implementers, application developers and VER (50)
(HDRV level, DEMU, oracle O8). Capacity parameters `N_SOCKETS` (default 8) and `N_TLS_SESSIONS` (default 4) are
build-time values that the library reads from REG `CAP2` at run time; no count is hard-coded here. Last updated 2026-12-04.

This document is **specification only**; it contains no source code. MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are
used as in RFC 2119 / RFC 8174. Every MUST carries an ID `EN-API-NNN`. Byte = 8 bits; structures passed to the device
follow REG 40 (little-endian, **BE** fields in network order); LSB = bit 0.

Change log: v0.2 (2026-12-04): TLS 1.3 only (version options fixed at 0x0304); 0-RTT not in v1 (`TLS_EARLY_DATA`,
`TLS_EARLY_STATUS`, `EN_MSG_TLS_EARLY`, `EN_RI_TLS_EARLY` reserved); new option 35 `TLS_REQUIRE_PQ` and the hybrid PQ
group list (TLS 30 OI-TLS-26, OI-TLS-18); ownership, test-mode and L2_ADMIN wrappers (REG 40 Sections 10.7, 10.8);
coexistence with a packet driver (Section 9.9, PKT 44); plaintext PSK import rule (SEC EN-SEC-044, OI-API-06 closed).
TLS 30 confirmed the option ids and the Section 8.2 error map (OI-TLS-02) and the host TLS bypass over a plain TCP
socket (OI-TLS-11).

v0.3 (2026-12-04): upstream batch folded in (VER TF-API-01 to TF-API-04, Project Lead rulings, ARCH/IFC v0.12.2, REG v0.6.1, SEC v0.3.3, PKT v0.2). Header rebased (TF-API-01); every requirement carries a `*Verify:*` line (TF-API-02);
EN-API-007 split, the lower-strength part is the new EN-API-047 (TF-API-03); EN-API-004 reworded (TF-API-04); TF-API-05 (budgets) and OI-API-01, OI-API-02, OI-API-05 closed by the Project Lead rulings of 2026-12-04 (EN-API-053, EN-API-054,
Section 9.6); TF-API-08 and OI-API-04 closed (`IPV6_V6ONLY` rules in Section 6.4); multicast socket options bound to IF-07 v0.3 `mcast` and SCE EN-SCE-053 (Section 6.3, 6.4, EN-API-051); `DnsOutcome` mapping confirmed in Sections 5.4 and
8.2 (SCE EN-SCE-054); rows for the REG statuses 0x0801-0x0805 and 0x0901-0x0904 added to Section 8.2; link-independent link wrappers (REG 40 Section 10.9, MGT 42 Section 4.11, EN-API-048); `en_l2_admin` covers opcode 0x99
(`L2_PORT_RESERVE`); the device-owner duties for the shared modes under `FEAT_SHARED_MAC` and the ephemeral port range (Section 9.9, EN-API-049, EN-API-050) follow PKT 44 and SEC EN-SEC-238 to EN-SEC-244.

Scope split: this file is the **host side** (application API, host library, driver, transport abstraction).
Device behaviour behind each call is in SCE (43); encodings are in REG (40); management semantics are in MGT (42).

---

## 1. Scope

API defines, precisely enough to implement and to test against DEMU (VER 50 Section 5.4):

1. A BSD-like, embedded-friendly **socket API** in language-neutral IDL (Section 5), including DNS, poll and event
   models, and TLS with **credential handles** and session handles.
2. Three **completion models**: blocking, non-blocking and asynchronous (Section 4).
3. **Socket options** with numeric levels and ids (Section 6), the single source for SOCK_SETOPT/SOCK_GETOPT values.
4. **Data transfer modes**: copy (v1 baseline) and the reserved zero-copy option (Section 7).
5. **Error codes** and the mapping from REG status codes (Section 8).
6. The **host library and driver contract**: layering, transport abstraction over PCIe and SPI/QSPI, OS abstraction,
   threading and reentrancy, interrupt handling, resource limits, reset handling (Sections 3 and 9).
7. The **per-call mapping** to REG opcodes and queues (Section 10).

---

## 2. Conventions

### 2.1 IDL

The IDL extends IFC 01 Section 3.4 for host functions:

```
op <name>(in <Type> <arg>, ..., out <Type> <res>, ...) -> EnErr [blocking | nonblocking | async] [ctx <context>];
callback <Name>(<Type> <arg>, ...);
```

- `-> EnErr` is the function result: 0 on success or a negative error (Section 8). Out parameters are valid only when
  the result is 0 unless stated.
- `blocking` = can wait (honours timeouts), `nonblocking` = never waits on the device beyond the class I bound
  (REG 40 Section 9.1), `async` = returns after submission; completion via callback.
- `ctx task` = callable only from a thread/task (not from an ISR or a callback); `ctx any` = callable also from
  completion callbacks; nothing is callable from ISR context except `en_isr` (Section 9.4).

### 2.2 Types

```
type EnErr      i32                 // 0 = EN_OK, < 0 = error (Section 8)
type EnDevice   handle<device>      // library device instance
type EnSocket   u32                 // device socket handle, REG 40 Section 8.6 (CLASS 1); EN_INVALID = 0xFFFFFFFF
type EnCred     u32                 // credential set handle (CLASS 2, host-chosen CRED_ID)
type EnTrust    u32                 // trust store handle (CLASS 3, host-chosen TRUST_ID)
type EnKey      u32                 // key handle (CLASS 4, device-assigned)
type EnPsk      u32                 // external PSK handle (CLASS 5, host-chosen PSK_ID)
type EnSession  u32                 // TLS resumption session handle (CLASS 6)
type EnOp       u32                 // library async operation id; 0 = none
type EnEvq      handle<evq>         // event queue (one device event CQ)
type EnAddr     struct { u8 family; u8 rsvd; be16 port; u32 scope_id; opaque<16> addr; }  // = REG EN_ADDR
type ConstBytes struct { u8* ptr; u32 len; }       // read-only view of caller memory
type MutBytes   struct { u8* ptr; u32 len; }       // writable view of caller memory
type Duration   i32                 // milliseconds; -1 = infinite; 0 = do not wait
type EnFamily   enum u8 { EN_AF_INET = 4, EN_AF_INET6 = 6 }
type EnType     enum u8 { EN_SOCK_STREAM = 1, EN_SOCK_DGRAM = 2 }
type EnProto    enum u16 { EN_PROTO_DEFAULT = 0, EN_PROTO_TCP = 6, EN_PROTO_UDP = 17 }
type SockFlags  bits<32>            // bit0 EN_SOCK_TLS, bit1 EN_SOCK_NONBLOCK, bit2 EN_SOCK_ZC_RX (`FEAT_ZCOPY`, reserved)
type SendFlags  bits<32>            // bit0 EN_MSG_MORE, bit1 EN_MSG_PUSH, bit2 reserved (0-RTT not in v1; EN_EINVAL), bit8 EN_MSG_DONTWAIT
type RecvFlags  bits<32>            // bit0 EN_MSG_PEEK, bit1 EN_MSG_WAITALL, bit8 EN_MSG_DONTWAIT
type RecvInfo   bits<32>            // bit0 EN_RI_EOF, bit1 EN_RI_TRUNC, bit2 reserved (0)
type EnDetail   struct { u16 dev_status; u16 rsvd; u32 result1; u32 result2; }   // REG CQE STATUS/RESULT1/RESULT2
```

Flag bits not listed are reserved: callers pass 0.

- **EN-API-001** [MUST] The library MUST reject any call whose reserved flag bits are non-zero with `EN_EINVAL` before submitting anything to the device. *Verify:* T at HDRV (DEMU): call every flag-bearing function with each reserved bit set: `EN_EINVAL` and no command reaches the DEMU transport log (VT-HDRV-API-0001).
- **EN-API-002** [MUST] Every function that can fail because of a device status MUST make the `EnDetail` of that failure retrievable: through the completion info for async calls, and through `en_last_detail(dev, sock)` for the most recent failed call on that socket (or on the device, `sock` = EN_INVALID) for synchronous calls. *Verify:* T at HDRV (DEMU status injection): fail an async call and a synchronous call with each status family: `EnDetail` is available from the completion info and from `en_last_detail` for the socket and for `EN_INVALID` (VT-HDRV-API-0002).

---

## 3. Layering and driver model

### 3.1 Layers

```mermaid
flowchart TB
  APP[Application] --> API["Socket API (Section 5)"]
  API --> CORE["Library core: handle and op tracking, blocking/async engine, poll/event dispatcher, TLS/cred helpers"]
  CORE --> DRV["Device driver core: queue manager (SQ/CQ), mailbox client, CQE dispatcher, staging allocator, interrupt and reset handling"]
  DRV --> TRA["Transport abstraction EnTransport (Section 3.2)"]
  TRA --> PCIE["PCIe transport: BAR0 MMIO, DMA memory, MSI-X/INTx"]
  TRA --> SPI["SPI/QSPI transport: framed register and window access, IRQ GPIO"]
  CORE --> OSAL["OS abstraction EnOsal (Section 3.3)"]
  DRV --> OSAL
  PCIE --> HW[(Eithernet device)]
  SPI --> HW
```

| Layer | Responsibility | Variant-specific? |
|---|---|---|
| Socket API | Public functions of Section 5, argument checking, flag handling | No |
| Library core | Maps calls to commands, tracks outstanding ops, implements blocking via waits, async callbacks, poll/evq, per-socket bookkeeping (non-blocking flag, timeouts, last detail) | No |
| Driver core | Device bring-up (MGT 42 Section 3), admin/I/O queue creation, SQE build, doorbells, CQ draining with phase tags, mailbox, event routing, buffer placement (HOST vs DEV), reset recovery | Only buffer placement policy |
| Transport | Register access, window/burst access, DMA memory, interrupts, barriers | Yes |
| OSAL | Locks, semaphores, time, optional threads | Per OS |

- **EN-API-003** [MUST] The library core and driver core MUST use the device only through `EnTransport` and the system only through `EnOsal`, so that the same core runs unchanged over PCIe and SPI/QSPI and on an RTOS, a general-purpose OS or bare metal. *Verify:* I of the library and driver core build (link map and source scan) plus T at HDRV: the same core binary logic runs over the PCIe, SPI and QSPI `EnTransport` models and over two `EnOsal` implementations; no direct register, DMA or OS call outside the two interfaces (VT-HDRV-API-0003).
- **EN-API-004** [MUST] The socket API semantics (results, errors, ordering) MUST be identical on all transports; only performance and the availability of `FEAT_ZCOPY` features (reserved, not in v1) are permitted to differ (ARCH D-08, EN-ARCH-015). *Verify:* T at HDRV (O8 oracle): run one scripted socket scenario over each transport model: identical results, errors and ordering; only timing differs (VT-HDRV-API-0004).

### 3.2 Transport abstraction

```
interface EnTransport version 0.1 {
  op caps() -> (EnTransportCaps c);
  op reg_read32 (in u16 off, out u32 val) -> EnErr  ctx any_but_isr;
  op reg_write32(in u16 off, in u32 val)  -> EnErr  ctx any_but_isr;
  op win_read   (in u16 off, in u32 len, out MutBytes dst)  -> EnErr;   // REGWIN offset, 4-byte aligned, burst
  op win_write  (in u16 off, in ConstBytes src)             -> EnErr;   // REGWIN offset, 4-byte aligned, burst
  op dma_alloc  (in u32 len, in u32 align, out EnDmaBuf b)  -> EnErr;   // PCIe only; coherent or with sync ops
  op dma_free   (in EnDmaBuf b) -> EnErr;
  op dma_map    (in ConstBytes app, in u8 dir, out u64 iova) -> EnErr;  // optional direct-buffer path
  op dma_unmap  (in u64 iova, in u32 len, in u8 dir) -> EnErr;
  op dma_sync   (in EnDmaBuf b, in u32 off, in u32 len, in u8 dir) -> EnErr;   // no-op if coherent
  op barrier    (in u8 kind /*WMB=1, RMB=2, MB=3*/);
  op irq_attach (in EnIsr isr, in opaque ctx) -> EnErr;
  op irq_enable (in bool on);
  op hw_reset   (in bool assert) -> EnErr;                  // optional PERST#/RESET pin; EN_EOPNOTSUPP if absent
}
type EnTransportCaps struct {
  u8  kind;           // 0 PCIE, 1 SPI, 2 QSPI (= REG HOSTIF.ACTIVE)
  bool dma;           // device can master host memory (PCIe)
  bool coherent;      // DMA memory is cache-coherent
  bool direct_map;    // dma_map supported for application buffers
  u32 max_burst;      // bytes per win_read/win_write
  u8  irq_kind;       // 0 none (polling), 1 level pin, 2 INTx, 3 MSI, 4 MSI-X
  u16 irq_vectors;
}
type EnDmaBuf struct { u8* host_ptr; u64 iova; u32 len; }
callback EnIsr(opaque ctx);
```

- **EN-API-005** [MUST] A transport MUST implement every op of `EnTransport` except `dma_*` (required only when `caps.dma` = 1), `dma_map`/`dma_unmap` (only when `direct_map` = 1) and `hw_reset` (optional), and MUST return `EN_EIO` for a bus-level failure (PCIe master abort/UR, SPI CRC failure after the transport's own retries). *Verify:* I of each transport against the op list and T at HDRV: a missing optional op (`dma_*` when `caps.dma` = 0, `dma_map`, `hw_reset`) is tolerated; PCIe master abort and SPI CRC failure after retries return `EN_EIO` (VT-HDRV-API-0005).
- **EN-API-006** [MUST] The SPI/QSPI transport MUST retry a register read that fails its CRC at least twice before returning `EN_EIO`, and MUST NOT retry writes whose outcome is unknown unless the register is idempotent (REG 40 Section 2.1 guarantees reads have no side effects except UPTIME_LO). *Verify:* T at HDRV (SPI model with CRC fault knob): a read fails twice then succeeds (two retries seen); a third failure returns `EN_EIO`; a write of unknown outcome is not repeated (VT-HDRV-API-0006).
- **EN-API-007** [MUST] The driver core MUST place all rings and buffers in DEV location when `caps.dma` = 0 (SPI/QSPI). *Ref:* REG 40 Section 3.3. *Verify:* T at HDRV: with `caps.dma` = 0 every ring and buffer address allocated by the driver core lies in DEV location (transport log); VT-HDRV-API-0007.
- **EN-API-047** [SHOULD] The driver core SHOULD place all rings and buffers in HOST location when `caps.dma` = 1. *Ref:* REG 40 Section 3.3; split from EN-API-007 (VER TF-API-03). *Verify:* T at HDRV (PCIe model): with `caps.dma` = 1 the default placement is HOST location; VT-HDRV-API-0047.

### 3.3 OS abstraction

```
interface EnOsal version 0.1 {
  op mutex_create(out EnMutex m) -> EnErr;     op mutex_lock(in EnMutex m);   op mutex_unlock(in EnMutex m);
  op sem_create(out EnSem s) -> EnErr;
  op sem_give(in EnSem s) ctx isr_safe;        // the only OSAL op called from en_isr
  op sem_take(in EnSem s, in Duration t) -> EnErr;     // EN_ETIMEDOUT on timeout
  op now_ms() -> u64;                          // monotonic
  op thread_create(in EnThreadFn f, in opaque arg, in u32 stack, in u8 prio) -> EnErr;   // optional
  op alloc(in u32 len) -> u8*;   op free(in u8* p);   // used only at en_open / en_close (Section 9.6)
}
```

In bare-metal builds `mutex_*` are no-ops, `sem_take` polls `en_dispatch` until the semaphore is given or the timeout
passes, and `thread_create` returns `EN_EOPNOTSUPP`.

---

## 4. Completion models

Each socket operation exists in up to three forms. The device command is the same; only the library's waiting differs.

| Model | How selected | Library behaviour | Device command |
|---|---|---|---|
| Blocking | Socket without `EN_SOCK_NONBLOCK`, no `EN_MSG_DONTWAIT` | Submit, then wait for the CQE up to the socket timeout (SO_RCVTIMEO / SO_SNDTIMEO / connect timeout) | FLAGS.DONTWAIT = 0, `TIMEOUT_MS` = socket timeout (0 = infinite) |
| Non-blocking | `EN_SOCK_NONBLOCK` on the socket, or `EN_MSG_DONTWAIT` per call | Submit and wait only for the immediate CQE (class I bound); return `EN_EAGAIN` / `EN_EINPROGRESS` | FLAGS.DONTWAIT = 1 |
| Async | `*_async` function variant | Submit and return an `EnOp`; callback invoked on completion from `en_dispatch` or the dispatcher thread | FLAGS.DONTWAIT = 0, `TIMEOUT_MS` from the call |

```
callback EnCompletion(EnOp op, EnErr err, u32 result, RecvInfo info, EnDetail detail, opaque user_ctx);
op en_op_cancel(in EnDevice d, in EnOp op) -> EnErr  nonblocking ctx any;    // REG ABORT
```

- **EN-API-008** [MUST] A blocking call MUST return no later than its timeout plus the device's class I bound plus 100 ms of library overhead, with `EN_ETIMEDOUT` if the device reported `TIMEOUT`; the operation MUST then have had no effect beyond what the error defines (e.g. partial send reports the bytes sent). *Verify:* T at HDRV (DEMU delay knob): a blocking call under a stalled device returns within timeout + class I bound + 100 ms with `EN_ETIMEDOUT` and a partial send reports its byte count (VT-HDRV-API-0008).
- **EN-API-009** [MUST] A non-blocking call MUST NOT wait for network events; it MAY wait for the device's class I completion of its own command (bounded by `CAP3.CMD_TIMEOUT_MS`). *Verify:* T at HDRV: a non-blocking call with a stalled network returns at once; with a slow class I completion it returns within `CAP3.CMD_TIMEOUT_MS` (VT-HDRV-API-0009).
- **EN-API-010** [MUST] For every successfully submitted async operation the library MUST invoke the callback exactly once, including on cancellation (`EN_ECANCELED`), socket close (`EN_EBADF`) and device reset (`EN_EDEVRESET`). *Verify:* T at HDRV: submit async operations then cancel, close and reset: exactly one callback per operation with `EN_ECANCELED`, `EN_EBADF` and `EN_EDEVRESET` respectively (VT-HDRV-API-0010).
- **EN-API-011** [MUST] Completion callbacks MUST be invoked only from `en_dispatch` (called by the application) or from the library's dispatcher thread, never from interrupt context and never from inside the API call that submitted the operation. *Verify:* T at HDRV with callback-context instrumentation: callbacks run only on the `en_dispatch` caller or dispatcher thread, never in the ISR context or inside the submitting call (VT-HDRV-API-0011).
- **EN-API-012** [MUST] `en_op_cancel` MUST return `EN_EALREADY` if the operation already completed (the callback has run or is scheduled) and otherwise MUST result in the callback being invoked with either the operation's real result (if it completed first) or `EN_ECANCELED`. *Verify:* T at HDRV: cancel before completion, after completion and at the race point: `EN_EALREADY` or exactly one callback with the real result or `EN_ECANCELED` (VT-HDRV-API-0012).
- **EN-API-056** [MAY] The library MAY satisfy a non-blocking `en_recv`/`en_send` locally with `EN_EAGAIN` when its cached readiness (from events or SOCK_STATUS) proves the call would block, saving a bus round trip on SPI hosts. *Verify:* T at HDRV: with cached not-ready state the call returns `EN_EAGAIN` with or without a device command, and never when the condition holds (EN-API-022); VT-HDRV-API-0056.

---

## 5. API reference

Notation: every function takes the device or a socket handle first. "Maps to" names the REG opcode(s) (full table in
Section 10). Errors listed are the call-specific ones; any call can also return the generic errors of Section 8.3
(`EN_EBADF`, `EN_EINVAL`, `EN_EIO`, `EN_EDEVRESET`, `EN_EDEVFATAL`, `EN_ENOTREADY`).

### 5.1 Device lifecycle

```
type EnThreadMode enum u8 { EN_THREAD_SINGLE = 0, EN_THREAD_RTOS = 1 }
type EnConfig struct {
  EnThreadMode mode;          // SINGLE: one context, no locks; RTOS: thread-safe (Section 9.3)
  bool  dispatcher_thread;    // RTOS only: library creates a thread that runs en_dispatch
  u8    io_queues;            // I/O queue pairs to create, 1..CAP_BUILD.N_HQ (0 = all)
  u16   queue_depth;          // entries per I/O SQ/CQ, power of 2, <= 2^CAP1.MAX_QE_LOG2 (0 = library default 64)
  u16   event_queue_depth;    // entries of the library's default event CQ (0 = EVT_RESERVE formula, REG 40 Section 12.1)
  bool  auto_recover;         // re-run bring-up after a device reset or fatal error (Section 9.7)
  u8*   arena; u32 arena_len; // optional static memory for all library state (Section 9.6); NULL = use EnOsal.alloc once
  EnDeviceEventCb dev_cb; opaque dev_ctx;
}
type EnDeviceInfo struct {
  u32 spec_ver; u32 fw_ver; u32 hw_rev; opaque<6> mac;
  u32 cap_feat;               // REG CAP_FEAT (FEAT_* tags)
  u16 n_sockets; u16 n_tls_sessions;   // REG CAP2 (build values)
  u8  n_hq; u8 max_handshakes; u8 host_if;   // CAP_BUILD, HOSTIF.ACTIVE
  u32 mdts; u32 max_inline;   // CAP4
}
callback EnDeviceEventCb(EnDevice d, u16 code, u32 r0, u32 r1, opaque ctx);   // REG 40 Table 12.3 NET/system codes,
                                                                             // plus library codes 0xF001 RESET, 0xF002 FATAL, 0xF003 RECOVERED
op en_dev_open (in EnTransport* t, in EnOsal* o, in EnConfig cfg, out EnDevice d) -> EnErr blocking ctx task;
op en_dev_close(in EnDevice d) -> EnErr blocking ctx task;
op en_dev_info (in EnDevice d, out EnDeviceInfo info) -> EnErr nonblocking ctx any;
op en_dispatch (in EnDevice d, in Duration max_wait, out u32 processed) -> EnErr blocking ctx task;
op en_isr      (in EnDevice d) ctx isr;
op en_last_detail(in EnDevice d, in EnSocket s, out EnDetail det) -> EnErr nonblocking ctx any;
```

- `en_dev_open` performs the host side of bring-up exactly as MGT 42 Section 3 (probe `DEV_MAGIC`/`ENDIAN_PATTERN`,
  wait for READY within `CAP3.READY_TIMEOUT`, read CAP registers, IDENTIFY, create admin and I/O queues, configure
  events, set DEV_CTRL.ENABLE) and returns once the device is in RUN. It does not wait for link or IP readiness; those
  arrive as device events.
- `en_dev_close` aborts every open socket (SOCK_CLOSE with linger 0), deletes queues and clears DEV_CTRL.ENABLE (R2).
- `en_dispatch` drains all CQs, completes operations and runs callbacks; it returns after `max_wait` or as soon as at
  least one CQE was processed.

- **EN-API-013** [MUST] `en_dev_open` MUST fail with `EN_EVERSION` if `SPEC_VER.MAJOR` differs from the major version the library implements, with `EN_EIO` if `ENDIAN_PATTERN` is not 0x12345678 after the transport's retries, and with `EN_ETIMEDOUT` if READY is not reached within `CAP3.READY_TIMEOUT`. *Ref:* REG EN-REG-014. *Verify:* T at HDRV (DEMU): DEMU fault knobs; VT-HDRV-API-0013.
- **EN-API-014** [MUST] The library MUST take every capacity limit (`N_SOCKETS`, `N_TLS_SESSIONS`, `N_HQ`, queue sizes, `CAP4.MDTS_LOG2`, `CAP7` limits) from the device registers at `en_dev_open` and MUST NOT assume default values. *Ref:* REG EN-REG-117. *Verify:* T at HDRV (DEMU with N = 4, 8, 16 and different queue sizes): the library uses the register values and fails an operation that would exceed them; no default is used when a register differs (VT-HDRV-API-0014).
- **EN-API-015** [MUST] On SPI/QSPI `en_isr` MUST NOT perform any transport operation; on PCIe it MUST perform at most two register accesses (`INT_STATUS` read, `INT_MASK_SET` write). In both cases it MUST leave all remaining work to `en_dispatch`, signalled by `EnOsal.sem_give`. Rationale: SPI buses are usually not usable from ISR context. *Verify:* T at HDRV (transport log): `en_isr` makes no transport op on SPI/QSPI and at most two register accesses on PCIe; the remaining work runs from `en_dispatch` after `sem_give` (VT-HDRV-API-0015).

### 5.2 Sockets

```
op en_socket     (in EnDevice d, in EnFamily f, in EnType t, in EnProto p, in SockFlags fl, out EnSocket s) -> EnErr nonblocking;
op en_bind       (in EnSocket s, in EnAddr local) -> EnErr nonblocking;
op en_listen     (in EnSocket s, in u32 backlog) -> EnErr nonblocking;
op en_accept     (in EnSocket s, out EnSocket ns, out EnAddr peer) -> EnErr blocking | nonblocking;
op en_connect    (in EnSocket s, in EnAddr peer) -> EnErr blocking | nonblocking;
op en_shutdown   (in EnSocket s, in u8 how /*1 RD, 2 WR, 3 RDWR*/) -> EnErr nonblocking;
op en_sock_close (in EnSocket s) -> EnErr blocking;
op en_send       (in EnSocket s, in ConstBytes data, in SendFlags f, out u32 sent) -> EnErr blocking | nonblocking;
op en_sendto     (in EnSocket s, in ConstBytes data, in SendFlags f, in EnAddr dst, out u32 sent) -> EnErr blocking | nonblocking;
op en_recv       (in EnSocket s, in MutBytes buf, in RecvFlags f, out u32 got, out RecvInfo ri) -> EnErr blocking | nonblocking;
op en_recvfrom   (in EnSocket s, in MutBytes buf, in RecvFlags f, out u32 got, out RecvInfo ri, out EnAddr src) -> EnErr blocking | nonblocking;
op en_setsockopt (in EnSocket s, in u16 level, in u16 name, in ConstBytes val) -> EnErr nonblocking;
op en_getsockopt (in EnSocket s, in u16 level, in u16 name, in MutBytes val, out u32 len) -> EnErr nonblocking;
op en_getsockname(in EnSocket s, out EnAddr a) -> EnErr nonblocking;
op en_getpeername(in EnSocket s, out EnAddr a) -> EnErr nonblocking;
op en_sock_status(in EnSocket s, out u32 rmask, out EnErr so_error) -> EnErr nonblocking;    // REG RMASK bits
// async variants: same arguments minus out parameters, plus (in Duration timeout, in EnCompletion cb, in opaque ctx, out EnOp op)
op en_accept_async, en_connect_async, en_send_async, en_sendto_async, en_recv_async, en_recvfrom_async, en_sock_close_async;
```

Semantics (device behaviour per SCE 43 Section 4; only host-visible results are restated):

| Call | Success result | Blocking behaviour | Non-blocking behaviour |
|---|---|---|---|
| en_socket | New handle; options at defaults (Section 6) | - | - |
| en_bind | Local address set; port 0 = ephemeral | - | - |
| en_listen | Socket listening; backlog clamped to `CAP7.MAX_LISTEN_BACKLOG` | - | - |
| en_accept | New connected socket inheriting listener options; for TLS listeners the handshake has completed (TLS 30 `TLS_ACCEPT_EARLY` = 0) | Waits up to SO_RCVTIMEO | `EN_EAGAIN` if no connection |
| en_connect | Connected; on TLS sockets with `TLS_AUTO_HS` = 1 also handshake complete | Waits up to the connect timeout (`EN_SO_CONNTIMEO`, Section 6) | `EN_EINPROGRESS`; completion via POLLOUT/`SOCK_CONNECTED` and SO_ERROR |
| en_shutdown | Half-close; WR sends FIN (TLS: close_notify then FIN) | - | - |
| en_sock_close | Handle invalid; outstanding ops on the socket complete with `EN_EBADF` | Waits for the device CQE (linger per SO_LINGER) | async variant |
| en_send | Stream: `sent` = bytes accepted into device memory (copy semantics). Dgram: one datagram, `sent` = its length | Stream: until all bytes accepted, error, or SO_SNDTIMEO; partial progress then timeout returns `EN_OK` with `sent` < len | Accepts what fits; `EN_EAGAIN` if nothing fits |
| en_recv | Stream: 1..len bytes (len with `EN_MSG_WAITALL` unless EOF/error); `got` = 0 and `ri.EOF` = 1 at orderly EOF. Dgram: one datagram, `ri.TRUNC` if larger than buf | Until data, EOF, error or SO_RCVTIMEO | `EN_EAGAIN` if no data |
| en_getsockopt | `len` = bytes written | - | - |

- **EN-API-016** [MUST] On a stream socket the library MUST deliver the bytes of successive `en_send` calls to the device in call order and MUST split a send larger than `2^CAP4.MDTS_LOG2` into several SEND commands submitted on the same SQ in order, so that the byte stream on the wire equals the concatenation of the calls. *Ref:* SCE EN-SCE-022. *Verify:* T at HDRV: send a buffer larger than `2^CAP4.MDTS_LOG2` and interleaved calls: the SEND SQEs are on one SQ in order and the stream equals the concatenation (VT-HDRV-API-0016).
- **EN-API-017** [MUST] When two threads call `en_send` (or `en_recv`) on the same stream socket concurrently, the library MUST serialize the calls so that the bytes of one call are never interleaved with those of another. *Verify:* T at HDRV with two threads sending patterns on one stream socket: no interleaving within a call (VT-HDRV-API-0017).
- **EN-API-018** [MUST] A blocking `en_send` that has transferred some bytes and then hits SO_SNDTIMEO or a later error MUST return `EN_OK` with `sent` = bytes transferred; the error, if persistent, is returned by the next call. A call that transferred nothing MUST return the error. *Verify:* T at HDRV: a blocking send interrupted by SO_SNDTIMEO or an error after partial transfer returns `EN_OK` with the byte count, the error comes with the next call; with nothing sent the error is returned (VT-HDRV-API-0018).
- **EN-API-019** [MUST] `en_recv` MUST return `EN_OK`, `got` = 0 and `ri.EOF` = 1 for an orderly end of stream (TCP FIN, or TLS close_notify), and MUST return `EN_ETLS` with TLS detail `TRUNCATED` (Section 8) for a TLS connection closed without close_notify. *Ref:* TLS EN-TLS-121. *Verify:* T at HDRV: orderly FIN and close_notify give `got` = 0 and `ri.EOF` = 1; a TLS close without close_notify gives `EN_ETLS` with `TRUNCATED` (VT-HDRV-API-0019).
- **EN-API-020** [MUST] Any call made with a handle whose generation is stale (closed socket, or any handle after a device reset) MUST return `EN_EBADF` without contacting the device when the library can detect it, and otherwise MUST map the device's `INVALID_HANDLE` to `EN_EBADF`. *Verify:* T at HDRV: use a closed handle and any handle after a reset: `EN_EBADF`, with no device command when the library can detect it, else the device `INVALID_HANDLE` maps to `EN_EBADF` (VT-HDRV-API-0020).
- **EN-API-021** [MUST] `en_sock_close` MUST release the library's per-socket state only after the device's SOCK_CLOSE completion, and MUST complete every outstanding async operation of that socket with `EN_EBADF` before returning (blocking) or before its own callback (async). *Verify:* T at HDRV: close with outstanding async operations: they complete with `EN_EBADF` before the close returns or calls back, and per-socket state is released only after the device completion (VT-HDRV-API-0021).

### 5.3 Readiness: poll and event queues

```
type EnPollItem struct { EnSocket s; u16 events; u16 revents; }
// events/revents bits: EN_POLLIN 0x0001, EN_POLLOUT 0x0004, EN_POLLERR 0x0008, EN_POLLHUP 0x0010, EN_POLLRDHUP 0x2000
type EnEvent struct { EnSocket s; u16 code; u16 rsvd; u32 r0; u32 r1; }    // code = REG 40 Table 12.3 socket event code
op en_poll     (in EnDevice d, inout seq<EnPollItem, N_SOCKETS> items, in Duration timeout, out u32 nready) -> EnErr blocking ctx task;
op en_evq_create(in EnDevice d, in u16 depth, out EnEvq q) -> EnErr blocking ctx task;
op en_evq_add  (in EnEvq q, in EnSocket s, in u32 interest, in bool oneshot) -> EnErr nonblocking;
op en_evq_del  (in EnEvq q, in EnSocket s) -> EnErr nonblocking;
op en_evq_wait (in EnEvq q, out seq<EnEvent, 64> ev, in Duration timeout, out u32 n) -> EnErr blocking ctx task;
op en_evq_destroy(in EnEvq q) -> EnErr blocking ctx task;
```

| Poll bit | REG RMASK condition (SCE 43 Section 5.1) |
|---|---|
| EN_POLLIN | READABLE or ACCEPTABLE, or EOF pending |
| EN_POLLOUT | WRITABLE, or connect completed |
| EN_POLLERR | `so_error` != 0 (always reported, need not be requested) |
| EN_POLLHUP | HUP (both directions closed or reset) (always reported) |
| EN_POLLRDHUP | PEER_FIN |

- `en_poll` first queries all items with one batched SOCK_STATUS; if none is ready and `timeout` != 0 it arms
  (SOCK_ARM) the requested conditions and waits for events, then re-queries the sockets that signalled.
- Event queues map to one event CQ each (REG CREATE_CQ with EVENTS = 1); `en_evq_add` points the socket's events at
  that CQ and arms `interest`. Without `oneshot` the library re-arms after delivering each event (level-triggered
  emulation); with `oneshot` the caller re-arms by calling `en_evq_add` again.

- **EN-API-022** [MUST] `en_poll` MUST NOT report a socket ready for a condition that does not hold according to a SOCK_STATUS or event received after the call began, and MUST NOT miss a condition that held when the call began. *Verify:* T at HDRV (DEMU): race tests: concurrent completions and status events against `en_poll`, no false or missed readiness; VT-HDRV-API-0022.
- **EN-API-023** [MUST] The library MUST size every event CQ it creates by the REG 40 Section 12.1 `EVT_RESERVE` formula for the sockets attached to it, and MUST report `EN_ENOBUFS` from `en_evq_add` rather than attach a socket that would make overflow possible. *Verify:* T at HDRV: attach sockets to an event CQ until the `EVT_RESERVE` formula would be violated: `en_evq_add` returns `EN_ENOBUFS` and no event is ever dropped (VT-HDRV-API-0023).

### 5.4 DNS

```
op en_resolve(in EnDevice d, in opaque<255> name, in u8 family /*0 any, 4, 6*/, out seq<EnAddr, DNS_MAX_ADDRS> addrs,
              out u32 ttl_s) -> EnErr blocking;
op en_resolve_async(in EnDevice d, in opaque<255> name, in u8 family, in Duration timeout, in EnCompletion cb, in opaque ctx, out EnOp op) -> EnErr async;
```

Maps to DNS_RESOLVE. At most `N_DNS_OUTSTANDING` (IFC IF-05) queries run at once; the library queues further calls
locally. Results are in the order L3 returns them (RFC 6724 preference). Errors: `EN_EAI_NONAME` (NXDOMAIN),
`EN_EAI_NODATA`, `EN_EAI_FAIL` (SERVFAIL), `EN_EAI_AGAIN` (timeout), `EN_EAI_NOSERVER`, `EN_EINVAL` (bad name).

### 5.5 TLS credentials and handles

Credentials are device objects named by **handles**; key bytes never cross the API except a PSK or a wrapped key being
imported (SEC 31 policy). The host chooses `EnCred`, `EnTrust` and `EnPsk` ids (TLS 30 Section 12); id 0 of credential
sets and trust stores is the read-only factory/default object. These calls go to the privileged path (admin SQ or
mailbox, Section 9.2) and fail with `EN_EPERM` when the matching `ADMIN_LOCK` bit is set.

```
op en_key_generate  (in EnDevice d, in u8 alg /*1 P-256, 2 P-384, 3 Ed25519, 4 RSA-2048*/, in u32 usage, out EnKey k) -> EnErr blocking;
op en_key_import_wrapped(in EnDevice d, in ConstBytes wrapped, out EnKey k) -> EnErr blocking;
op en_key_delete    (in EnDevice d, in EnKey k) -> EnErr blocking;
op en_csr_create    (in EnDevice d, in EnKey k, in opaque<255> subject_dn, in MutBytes csr_der, out u32 len) -> EnErr blocking;
op en_cred_set_put  (in EnDevice d, in EnCred id, in EnKey k, in ConstBytes chain_der, in bool persist) -> EnErr blocking;
op en_trust_store_create(in EnDevice d, in EnTrust id, in bool persist) -> EnErr blocking;
op en_trust_anchor_add  (in EnDevice d, in EnTrust id, in ConstBytes cert_der) -> EnErr blocking;
op en_crl_add       (in EnDevice d, in EnTrust id, in ConstBytes crl_der) -> EnErr blocking;
op en_ocsp_staple_put(in EnDevice d, in EnCred id, in ConstBytes ocsp_der) -> EnErr blocking;
op en_psk_put       (in EnDevice d, in EnPsk id, in ConstBytes identity, in ConstBytes key_or_wrapped, in u8 hash, in bool persist) -> EnErr blocking;
op en_cred_delete   (in EnDevice d, in u8 kind /*1 CRED, 2 TRUST, 4 KEY, 5 PSK*/, in u32 id) -> EnErr blocking;
op en_cred_list     (in EnDevice d, in u8 kind, out seq<u32, 255> ids) -> EnErr blocking;
op en_cred_info     (in EnDevice d, in u8 kind, in u32 id, out EnCredInfo info) -> EnErr blocking;   // REG CRED_ENTRY, 64 B
op en_zeroize_all   (in EnDevice d, in u32 confirm /*0x5A45524F*/) -> EnErr blocking;
```

Per-socket TLS use: set `EN_SOCK_TLS` at `en_socket`, then SOL_TLS options (Section 6.6) such as TLS_CRED_ID,
TLS_TRUST_ID, TLS_SNI, TLS_ALPN, TLS_VERIFY_MODE. Session-level calls:

```
op en_tls_handshake (in EnSocket s) -> EnErr blocking | nonblocking;     // only when TLS_AUTO_HS = 0
op en_tls_info      (in EnSocket s, out EnTlsInfo info) -> EnErr nonblocking;   // SCE 43 Section 7.3 record, 128 B
op en_tls_session_save  (in EnSocket s, out EnSession sess) -> EnErr nonblocking;
op en_tls_session_delete(in EnDevice d, in EnSession sess) -> EnErr nonblocking;
op en_tls_key_update(in EnSocket s, in bool request_peer) -> EnErr nonblocking;
op en_tls_peer_cert (in EnSocket s, in u8 index, in MutBytes der, out u32 len) -> EnErr nonblocking;
op en_tls_exporter  (in EnSocket s, in opaque<255> label, in ConstBytes context, in MutBytes out) -> EnErr nonblocking;
```

Resumption: `en_setsockopt(SOL_TLS, TLS_SESSION, sess)` before connect. A missing or expired session silently falls back
to a full handshake (SCE EN-SCE-035); `en_tls_info` reports whether resumption happened.

- **EN-API-024** [MUST] `en_cred_set_put`, `en_trust_anchor_add`, `en_crl_add`, `en_ocsp_staple_put` and `en_psk_put` MUST each be executed as one CRED_BEGIN, one or more CRED_WRITE and one CRED_COMMIT on the privileged path, MUST NOT interleave with another credential upload of the same device (the library serializes them), and on any failure MUST issue CRED_DELETE of the partial object (or rely on the device discarding an uncommitted object) so that no partial object remains visible. *Ref:* REG 40 Section 10.5. *Verify:* T at HDRV (privileged-path trace): each credential call issues CRED_BEGIN, one or more CRED_WRITE and CRED_COMMIT; two concurrent uploads serialize; a failure issues CRED_ABORT (VT-HDRV-API-0024).
- **EN-API-025** [MUST] The library MUST NOT keep a copy of PSK or key bytes passed to `en_psk_put` / `en_key_import_wrapped` after the call returns: it MUST overwrite any staging copy it made, including staging buffers in device memory it controls. *Verify:* T at HDRV with a memory scan: after `en_psk_put` or `en_key_import_wrapped` returns, no copy of the bytes remains in library staging or device-memory staging (VT-HDRV-API-0025).

### 5.6 Management

Thin wrappers over MGT commands; semantics, record layouts and keys are in MGT 42, opcode encodings in REG 40.

```
op en_mgmt_identify (in EnDevice d, in u8 page, in MutBytes out) -> EnErr blocking;
op en_config_get    (in EnDevice d, in u16 first_key, in u16 last_key, in u8 lif, in bool persisted, in MutBytes tlvs, out u32 len) -> EnErr blocking;
op en_config_set    (in EnDevice d, in ConstBytes tlvs, in u8 lif, in bool persist, in bool validate_only, out EnDetail det) -> EnErr blocking;
op en_net_up / en_net_down (in EnDevice d, in u8 lif) -> EnErr blocking;
op en_net_status    (in EnDevice d, in u8 lif, out EnNetStatus st) -> EnErr blocking;
op en_time_set      (in EnDevice d, in u64 utc_s, in u16 ms, in u8 source) -> EnErr blocking;
op en_stats_get     (in EnDevice d, in u16 group, in EnSocket s, in bool clear, in MutBytes out, out u32 len) -> EnErr blocking;
op en_snapshot_get  (in EnDevice d, in u8 id, in u32 first, in MutBytes out, out u32 records, out u32 total) -> EnErr blocking;
op en_log_read      (in EnDevice d, in u32 seq, in MutBytes out, out u32 entries, out u32 next_seq, out u32 lost) -> EnErr blocking;
op en_health_get    (in EnDevice d, out EnHealth h) -> EnErr blocking;
op en_reset         (in EnDevice d, in u8 level) -> EnErr blocking;
op en_fw_update     (in EnDevice d, in EnImageReader rd, in u32 size, in u8 type, in EnProgressCb cb, in opaque ctx) -> EnErr blocking;
op en_fw_activate   (in EnDevice d, in bool immediate) -> EnErr blocking;
op en_fw_confirm    (in EnDevice d) -> EnErr blocking;
op en_attest        (in EnDevice d, in opaque<32> nonce, in MutBytes report, out u32 len) -> EnErr blocking;
op en_sec_challenge (in EnDevice d, in u8 kind /*1 UNLOCK, 2 CLAIM, 3 TM_ENTER*/, out opaque<72> challenge) -> EnErr blocking;   // SUBOP 0
op en_sec_submit    (in EnDevice d, in u8 kind, in ConstBytes sec_token) -> EnErr blocking;   // SUBOP 1; UNLOCK/CLAIM end with R3 (EN_EDEVRESET on pending ops)
op en_tm_exit       (in EnDevice d) -> EnErr blocking;
op en_link_get      (in EnDevice d, in u8 link, in MutBytes record /*64-byte LinkRecord*/, out u32 len) -> EnErr blocking;
op en_link_set      (in EnDevice d, in u8 link, in u8 op /*REG 40 Section 10.9*/, in u32 p1, in u32 p2, in ConstBytes in, out u32 previous) -> EnErr blocking;
op en_phy_mdio      (in EnDevice d, in u8 link, in bool write, in u8 clause, in u8 devad, in u8 port, in u16 reg, in u16 value, out u16 result) -> EnErr blocking;
op en_phy_ctrl      (in EnDevice d, in u8 link, in u8 op /*0 RESET, 1 RESTART_AN, 2 LOOPBACK*/, in u32 p1) -> EnErr blocking;
op en_l2_admin      (in EnDevice d, in u8 opcode /*0x90-0x99*/, in u32 p0, in u32 p1, in u32 p2, in u32 p3, in ConstBytes in, in MutBytes out, out u32 r0, out u32 r1) -> EnErr blocking;
callback EnImageReader(u32 offset, MutBytes dst, out u32 got, opaque ctx) -> EnErr;
callback EnProgressCb(u32 done, u32 total, opaque ctx);
```

- **EN-API-026** [MUST] `en_fw_update` MUST implement the host flow of MGT 42 Section 10 (FWUP_BEGIN, FWUP_DATA chunks no larger than the size returned by FWUP_BEGIN at strictly increasing offsets, FWUP_END) and MUST issue FWUP_ABORT on any reader or device error, leaving the running firmware unchanged. *Verify:* T at HDRV (DEMU flow trace): a full update follows FWUP_BEGIN, chunked FWUP_DATA at increasing offsets, FWUP_END; a reader or device error issues FWUP_ABORT and the running image is unchanged (VT-HDRV-API-0026).
- **EN-API-048** [MUST] `en_link_get`, `en_link_set`, `en_phy_mdio` and `en_phy_ctrl` MUST pass the operation to the device unchanged as LINK_GET, LINK_SET, PHY_MDIO and PHY_CTRL for the link id given (default link 0), MUST NOT interpret `LinkRecord` fields beyond range checks (EN-API-044), MUST work on every link type with the Table 4.11 operations of MGT 42 and MUST return `EN_EOPNOTSUPP` for a device `NOT_SUPPORTED`; a caller that uses only these wrappers MUST need no link-type-specific code. *Ref:* ARCH EN-ARCH-037; REG EN-REG-160; MGT 42 EN-MGT-039. *Verify:* T at HDRV (DEMU Ethernet and stub link types): each wrapper's SQE fields on the wire; `NOT_SUPPORTED` maps to `EN_EOPNOTSUPP`; privilege failure maps to `EN_EPERM`; VT-HDRV-API-0048.
---

## 6. Socket options

This section is the single numeric source for SOCK_SETOPT / SOCK_GETOPT (REG 40 Section 10.3; SCE 43 Section 6).
`Where` = D (device option, sent to the device) or L (library-local, never sent). Access: S set, G get. Integer values
are little-endian on the API and in commands. Options not listed return `EN_ENOPROTOOPT`.

### 6.1 Levels

| Level | Value |
|---|---|
| EN_SOL_SOCKET | 1 |
| EN_IPPROTO_IP | 2 |
| EN_IPPROTO_IPV6 | 3 |
| EN_IPPROTO_TCP | 4 |
| EN_SOL_TLS | 6 |

### 6.2 EN_SOL_SOCKET

| Id | Name | Type | Access | Default | Where | Notes |
|---|---|---|---|---|---|---|
| 1 | SO_REUSEADDR | u32 bool | S G | 0 | D | Bind-time conflict rule, SCE EN-SCE-015 |
| 2 | SO_KEEPALIVE | u32 bool | S G | 0 | D | TCP keepalive |
| 3 | SO_LINGER | {u16 on; u16 seconds} | S G | {0,0} | D | on with 0 s = abortive close (RST) |
| 4 | SO_SNDBUF | u32 bytes | S G | TCP 21 default | D | Clamped to device limits; get returns effective value |
| 5 | SO_RCVBUF | u32 bytes | S G | TCP 21 default | D | As SO_SNDBUF |
| 6 | SO_RCVLOWAT | u32 bytes | S G | 1 | D | READABLE threshold |
| 7 | SO_SNDLOWAT | u32 bytes | S G | 1 MSS | D | WRITABLE threshold |
| 8 | SO_ERROR | u32 (EnErr) | G | 0 | D | Read clears the pending error (SCE EN-SCE-040); returned as EnErr per Section 8.2 |
| 9 | SO_TYPE | u32 | G | - | L | EnType |
| 10 | SO_BROADCAST | u32 bool | S G | 0 | D | DGRAM IPv4 |
| 11 | SO_BINDTODEVICE | u32 LIF index | S G | any | D | |
| 12 | SO_ACCEPTCONN | u32 bool | G | - | D | |
| 13 | SO_DOMAIN | u32 | G | - | L | EnFamily |
| 0x100 | EN_SO_RCVTIMEO | u32 ms (0 = infinite) | S G | 0 | L | Blocking recv/accept timeout |
| 0x101 | EN_SO_SNDTIMEO | u32 ms (0 = infinite) | S G | 0 | L | Blocking send timeout |
| 0x102 | EN_SO_NONBLOCK | u32 bool | S G | from `EN_SOCK_NONBLOCK` | L | Selects the non-blocking model (Section 4) |
| 0x103 | EN_SO_CONNTIMEO | u32 ms (0 = device TCP default) | S G | 0 | L | Blocking connect timeout, sent as SQE `TIMEOUT_MS` |

### 6.3 EN_IPPROTO_IP

| Id | Name | Type | Access | Default | Where |
|---|---|---|---|---|---|
| 1 | IP_TTL | u32 1..255 | S G | L3 default (64) | D |
| 2 | IP_TOS | u32 0..255 | S G | 0 | D |
| 3 | IP_MTU_DISCOVER | u32 0 don't, 1 want, 2 do | S G | 2 (TCP) / 0 (UDP) | D |
| 4 | IP_MULTICAST_TTL | u32 | S G | 1 | D |
| 5 | IP_ADD_MEMBERSHIP | {be32 group; be32 iface_addr} | S | - | D |
| 6 | IP_DROP_MEMBERSHIP | as 5 | S | - | D |
| 7 | IP_MULTICAST_LOOP | u32 bool | S G | 1 | D |

The membership options 5 and 6 apply to DGRAM sockets only (a STREAM socket returns `EN_ENOPROTOOPT`); `iface_addr` = 0 selects the default interface, any other value has to be an address of an interface, else `EN_EADDRNOTAVAIL`; a non-multicast group gives `EN_EINVAL`; more groups than the device allows (`L3.MCAST_GROUPS_MAX` per interface) give `EN_ENOBUFS`. Memberships end when the socket closes and at a device reset (EN-API-051).

### 6.4 EN_IPPROTO_IPV6

| Id | Name | Type | Access | Default | Where |
|---|---|---|---|---|---|
| 1 | IPV6_UNICAST_HOPS | u32 | S G | L3 default (64) | D |
| 2 | IPV6_TCLASS | u32 | S G | 0 | D |
| 3 | IPV6_V6ONLY | u32 bool | S G | 1 (SCE OI-SCE-08) | D |
| 4 | IPV6_JOIN_GROUP | {opaque<16> group; u32 ifindex} | S | - | D |
| 5 | IPV6_LEAVE_GROUP | as 4 | S | - | D |
| 6 | IPV6_MULTICAST_HOPS | u32 | S G | 1 | D |

The options 4 and 5 follow the rules given for 5 and 6 of Section 6.3 with `ifindex` = 0 for the default interface, otherwise the interface index of `SO_BINDTODEVICE`. `IPV6_V6ONLY` defaults to 1 and can be changed to 0 only before bind; a set after bind returns `EN_EINVAL` (TCP 21 EN-TCP-591; VER TF-API-08).

- **EN-API-051** [MUST] The library MUST pass IP_ADD_MEMBERSHIP, IP_DROP_MEMBERSHIP, IPV6_JOIN_GROUP and IPV6_LEAVE_GROUP to the device as D options unchanged, MUST NOT track memberships itself, and MUST report the device result per Section 8.2 (SCE EN-SCE-053: `OPT_NOT_SUPPORTED` on a stream socket, `INVALID_FIELD` for a non-multicast group, `ADDR_NOT_AVAIL` for an unknown interface, `NO_RESOURCES` above the limit). *Ref:* SCE EN-SCE-053; IFC IF-07 v0.3 `mcast`. *Verify:* T at HDRV (DEMU with the SCE statuses): each option and each status maps as stated and the join and leave SQEs carry the group and interface unchanged; VT-HDRV-API-0051.

### 6.5 EN_IPPROTO_TCP

| Id | Name | Type | Access | Default | Where |
|---|---|---|---|---|---|
| 1 | TCP_NODELAY | u32 bool | S G | 0 | D |
| 2 | TCP_KEEPIDLE | u32 s | S G | TCP 21 default | D |
| 3 | TCP_KEEPINTVL | u32 s | S G | TCP 21 default | D |
| 4 | TCP_KEEPCNT | u32 | S G | TCP 21 default | D |
| 5 | TCP_MAXSEG | u32 | S G | path-derived | D |
| 6 | TCP_USER_TIMEOUT | u32 ms | S G | TCP 21 default | D |
| 7 | TCP_CORK | u32 bool | S G | 0 | D |
| 8 | TCP_INFO | TCP 21 `tsi_info` record | G | - | D |
| 9 | TCP_OPT_WSCALE | u32 bool | S G | 1 | D |
| 10 | TCP_OPT_SACK | u32 bool | S G | 1 | D |
| 11 | TCP_OPT_TS | u32 bool | S G | 1 | D |
| 12 | TCP_CONGESTION | u32 algorithm id (TCP 21) | S G | TCP 21 default | D |
| 13 | TCP_FASTOPEN | u32 bool | S G | 0 | D, `FEAT_TFO` only |

### 6.6 EN_SOL_TLS

Ids 1-28 follow the order of TLS 30 Section 13; types, defaults and semantics are TLS 30's. Set options are rejected
with `EN_ETLS` (detail STATE) once the handshake has started (TLS EN-TLS-120).

| Id | Name | Access | Id | Name | Access |
|---|---|---|---|---|---|
| 1 | TLS_ENABLE | S G | 18 | TLS_TIME_POLICY | S G |
| 2 | TLS_MIN_VERSION | S G | 19 | TLS_SESSION_TICKETS | S G |
| 3 | TLS_MAX_VERSION | S G | 20 | TLS_NUM_TICKETS | S G |
| 4 | TLS_CIPHERSUITES | S G | 21 | TLS_PSK_MODES | S G |
| 5 | TLS_GROUPS | S G | 22 | reserved (was TLS_EARLY_DATA; `EN_EOPNOTSUPP`) | - |
| 6 | TLS_SIGALGS | S G | 23 | reserved (was TLS_EARLY_STATUS; `EN_EOPNOTSUPP`) | - |
| 7 | TLS_CRED_ID (u32[] <= 4) | S G | 24 | TLS_HS_TIMEOUT_MS | S G |
| 8 | TLS_TRUST_ID | S G | 25 | TLS_RECORD_LIMIT | S G |
| 9 | TLS_VERIFY_MODE | S G | 26 | TLS_PAD_POLICY | S G |
| 10 | TLS_VERIFY_DEPTH | S G | 27 | TLS_ACCEPT_EARLY | S G |
| 11 | TLS_SNI | S G | 28 | TLS_AUTO_HS | S G |
| 12 | TLS_VERIFY_NAME | S G | 29 | TLS_GET_INFO (SCE 43 Section 7.3) | G |
| 13 | TLS_SNI_STRICT | S G | 30 | TLS_GET_PEER_CERT (in: u8 index) | G |
| 14 | TLS_ALPN | S G | 31 | TLS_GET_VERIFY_RESULT (TLS 30 Section 13.2) | G |
| 15 | TLS_GET_ALPN | G | 32 | TLS_SESSION (EnSession, resumption) | S G |
| 16 | TLS_PIN_SPKI | S G | 33 | TLS_PSK_ID (EnPsk) | S G |
| 17 | TLS_OCSP_STAPLE | S G | 34 | TLS_ERROR (u32: [7:0] TLS code, [15:8] alert) | G |
| - | - | - | 35 | TLS_REQUIRE_PQ (u8; default MGT `tls.require_pq`; TLS EN-TLS-212) | S G |

`TLS_MIN_VERSION`/`TLS_MAX_VERSION` accept only 0x0304 (TLS 1.3 only, TLS EN-TLS-216); any other value fails with `EN_EOPNOTSUPP`. TLS actions
(handshake, key update, exporter) are functions (Section 5.5), not options.

`TLS_GROUPS` values (u16[], ordered, TLS 30 Section 3.3): 0x11EC X25519MLKEM768 (hybrid post-quantum, always
supported, mandatory per TLS EN-TLS-210), 0x11EB SecP256r1MLKEM768 (only if `CAP_CRY.GRP_SECP256R1MLKEM768`), 0x001D x25519, 0x0017 secp256r1,
0x0018 secp384r1 (if `CAP_CRY.GRP_SECP384R1`). Default = MGT `tls.groups` = {0x11EC, 0x001D, 0x0017, 0x0018 if built};
the first entry gets the initial key_share. A list naming an unsupported group fails with `EN_EOPNOTSUPP`; with
`TLS_REQUIRE_PQ` = 1 a handshake that does not negotiate a hybrid group fails with `EN_ETLS`.

- **EN-API-027** [MUST] The library MUST handle every option marked L locally without a device command, MUST pass every option marked D to the device unchanged in level, id and value, and MUST return the device's effective value for D options on get. *Ref:* SCE EN-SCE-031. *Verify:* T at HDRV: set and get each L option (never in the transport log) and each D option (unchanged level, id and value on the wire; effective value on get) (VT-HDRV-API-0027).

---

## 7. Data transfer modes

v1 is **copy-only** (ARCH D-09, OI-ARCH-08): a send completes when the bytes are in device memory; a receive copies
into the caller's buffer. How the bytes travel is a library choice per transport:

| Transport | Send path | Receive path |
|---|---|---|
| PCIe, `caps.direct_map` = 1 | Device DMA directly from the caller's buffer (`dma_map`) | Device DMA directly into the caller's buffer |
| PCIe, no direct map | Library copies into a DMA bounce buffer (`dma_alloc`), SQE references it | Device writes the bounce buffer; library copies out |
| SPI/QSPI | Library writes the data into the device staging region through WIN; SQE uses BUF_DEV | Device writes into a staging buffer; library reads it through WIN |

Buffer lifetime rules:

- Blocking and non-blocking calls: the caller's buffer is free for reuse when the call returns.
- Async calls: the buffer belongs to the library and device from submission until the callback; the caller does not
  modify (send) or read (receive) it in between; doing so gives undefined data.

`FEAT_ZCOPY` (PCIe-only zero-copy, reserved, not in v1) reserves the names `EN_SOCK_ZC_RX`, `en_zc_pool_create`,
`en_zc_recv` and `en_zc_release`; in v1 they are not defined and the flag is rejected.

- **EN-API-028** [MUST] A send completion (return of a blocking or non-blocking `en_send`, or its async callback) MUST occur only after the device's SEND completion, so that the caller can reuse or free the buffer at once; data accepted is then delivered or the connection fails with an error, never silently lost. *Ref:* REG 40 Section 10.4.1. *Verify:* T at HDRV: a send returns only after the device SEND completion; the buffer is poisoned on return and the delivered bytes are unaffected (VT-HDRV-API-0028).
- **EN-API-029** [MUST] On SPI/QSPI the library MUST hold the window lock for the whole sequence "write `DMW_BASE`, access WIN" so that no other thread re-pages the window in between. *Ref:* REG EN-REG-016. *Verify:* T at HDRV with two threads (SPI model): `DMW_BASE` write and `WIN` access of one thread are never separated by another thread's re-page (VT-HDRV-API-0029).
- **EN-API-030** [MUST] In v1 `en_socket` with `EN_SOCK_ZC_RX` MUST fail with `EN_EOPNOTSUPP` unless `CAP_FEAT.FEAT_ZCOPY` = 1 (which a v1 device never reports). *Verify:* T at HDRV: `en_socket` with `EN_SOCK_ZC_RX` returns `EN_EOPNOTSUPP` on a device with `FEAT_ZCOPY` = 0 (VT-HDRV-API-0030).

---

## 8. Error model

### 8.1 Error values

`EnErr` is a signed 32-bit value. Names follow POSIX; the values are this API's own and are identical on every host OS.
A POSIX compatibility layer maps them 1:1 to the native `errno` of the same name.

| Value | Name | Meaning | Value | Name | Meaning |
|---|---|---|---|---|---|
| 0 | EN_OK | Success | -98 | EN_EADDRINUSE | Address in use |
| -1 | EN_EPERM | Not permitted (privilege, lock, lifecycle, test mode) | -99 | EN_EADDRNOTAVAIL | Address not available |
| -2 | EN_ENOENT | Object not found | -100 | EN_ENETDOWN | Network (LIF) down |
| -5 | EN_EIO | Transport or device I/O error | -101 | EN_ENETUNREACH | Network unreachable |
| -9 | EN_EBADF | Bad or stale handle | -103 | EN_ECONNABORTED | Connection aborted locally |
| -11 | EN_EAGAIN | Would block | -104 | EN_ECONNRESET | Connection reset by peer |
| -12 | EN_ENOMEM | Device memory pool exhausted | -105 | EN_ENOBUFS | Resource limit reached |
| -16 | EN_EBUSY | Busy | -106 | EN_EISCONN | Already connected |
| -22 | EN_EINVAL | Invalid argument or state | -107 | EN_ENOTCONN | Not connected |
| -24 | EN_EMFILE | No free socket (`N_SOCKETS` in use) | -110 | EN_ETIMEDOUT | Timed out |
| -28 | EN_ENOSPC | Output buffer too small (`EnDetail.result1` = bytes needed) | -111 | EN_ECONNREFUSED | Connection refused |
| -32 | EN_EPIPE | Send after shutdown or peer close | -113 | EN_EHOSTUNREACH | Host unreachable |
| -35 | EN_EDEADLK | Blocking call from a completion callback | -114 | EN_EALREADY | Already in progress / already done |
| -71 | EN_EPROTO | Protocol or queue protocol error | -115 | EN_EINPROGRESS | Operation in progress |
| -90 | EN_EMSGSIZE | Datagram too large | -125 | EN_ECANCELED | Operation cancelled |
| -92 | EN_ENOPROTOOPT | Unknown option | -1001 | EN_EAI_NONAME | DNS: name does not exist |
| -93 | EN_EPROTONOSUPPORT | Protocol not supported | -1002 | EN_EAI_NODATA | DNS: no record of the requested family |
| -95 | EN_EOPNOTSUPP | Operation or feature not supported | -1003 | EN_EAI_FAIL | DNS: server failure |
| -97 | EN_EAFNOSUPPORT | Address family not supported | -1004 | EN_EAI_AGAIN | DNS: timeout |
| -1005 | EN_EAI_NOSERVER | DNS: no server configured | -1010 | EN_ETLS | TLS failure; detail = TLS 30 Section 13.1 code |
| -1020 | EN_EDEVRESET | Device was reset; handle invalid | -1021 | EN_EDEVFATAL | Device in FAULT |
| -1022 | EN_ENOTREADY | Device not ready | -1023 | EN_EVERSION | Incompatible device version |
| -1030 | EN_ECRED | Credential object error (detail = REG status) | -1031 | EN_EFW | Firmware update error (detail = REG status) |
| -1032 | EN_ECFG | Configuration error (detail = REG status) | | | |

### 8.2 Device status to EnErr: the single mapping

This table is the **only** mapping from REG 40 status codes (Table 11.1) to host errors (VER OI-VER-13, oracle O8;
IFC OI-IFC-03; TLS OI-TLS-02). SCE 43 Section 8.1 maps internal IFC `Status` to REG status; this table takes it from
there. Every failing call also records the raw `EnDetail` (status, RESULT1, RESULT2).

| REG status | Name | EnErr | Notes |
|---|---|---|---|
| 0x0000 | SUCCESS | EN_OK | |
| 0x0001 | INVALID_OPCODE | EN_EOPNOTSUPP | Library/device version skew |
| 0x0002 | INVALID_FIELD | EN_EINVAL | |
| 0x0003 | INVALID_HANDLE | EN_EBADF | |
| 0x0004 | INVALID_STATE | EN_EINVAL | |
| 0x0005 | CMD_ID_CONFLICT | EN_EPROTO | Library defect; also logged |
| 0x0006 | BUFFER_ERROR | EN_EIO | |
| 0x0007 | BUFFER_TOO_SMALL | EN_ENOSPC | `result1` = bytes needed (CQE RESULT0) |
| 0x0008 | ABORTED | EN_ECANCELED | Becomes EN_EBADF when caused by `en_sock_close` (Section 5.2) |
| 0x0009 | ABORTED_SQ_DELETED | EN_ECANCELED | |
| 0x000A | ABORTED_RESET | EN_EDEVRESET | |
| 0x000B | TIMEOUT | EN_ETIMEDOUT | |
| 0x000C | NOT_SUPPORTED | EN_EOPNOTSUPP | |
| 0x000D | PERMISSION | EN_EPERM | |
| 0x000E | BUSY | EN_EBUSY | |
| 0x000F | INTERNAL_ERROR | EN_EIO | |
| 0x0010 | WOULD_BLOCK | EN_EAGAIN | |
| 0x0011 | NO_RESOURCES | EN_ENOBUFS | |
| 0x0012 | NO_MEMORY | EN_ENOMEM | |
| 0x0013 | IN_PROGRESS | EN_EINPROGRESS | |
| 0x0014 | ALREADY | EN_EALREADY | |
| 0x0015 | NOT_FOUND | EN_ENOENT | |
| 0x0016 | DATA_POISONED | EN_EIO | Connection is also aborted (SO_ERROR) |
| 0x0101-0x0107 | Queue errors | EN_EPROTO | Raised only by driver-internal queue commands; never returned by socket calls |
| 0x0201 | ADDR_IN_USE | EN_EADDRINUSE | |
| 0x0202 | ADDR_NOT_AVAIL | EN_EADDRNOTAVAIL | |
| 0x0203 | CONN_REFUSED | EN_ECONNREFUSED | |
| 0x0204 | CONN_RESET | EN_ECONNRESET | |
| 0x0205 | CONN_ABORTED | EN_ECONNABORTED | |
| 0x0206 | NOT_CONNECTED | EN_ENOTCONN | |
| 0x0207 | IS_CONNECTED | EN_EISCONN | |
| 0x0208 | HOST_UNREACH | EN_EHOSTUNREACH | |
| 0x0209 | NET_UNREACH | EN_ENETUNREACH | |
| 0x020A | NET_DOWN | EN_ENETDOWN | |
| 0x020B | PIPE | EN_EPIPE | |
| 0x020C | MSG_SIZE | EN_EMSGSIZE | |
| 0x020D | AF_NOT_SUPPORTED | EN_EAFNOSUPPORT | |
| 0x020E | PROTO_NOT_SUPPORTED | EN_EPROTONOSUPPORT | |
| 0x020F | OPT_NOT_SUPPORTED | EN_ENOPROTOOPT | |
| 0x0210 | CONN_TIMEOUT | EN_ETIMEDOUT | |
| 0x0211 | NOT_LISTENING | EN_EINVAL | |
| 0x0212 | SOCKET_LIMIT | EN_EMFILE | |
| 0x0301 | DNS_NXDOMAIN | EN_EAI_NONAME | |
| 0x0302 | DNS_NO_DATA | EN_EAI_NODATA | |
| 0x0303 | DNS_SERVFAIL | EN_EAI_FAIL | |
| 0x0304 | DNS_TIMEOUT | EN_EAI_AGAIN | |
| 0x0305 | DNS_NO_SERVER | EN_EAI_NOSERVER | |
| 0x0306 | DNS_BAD_NAME | EN_EINVAL | |
| 0x0401 | TLS CONFIG | EN_ETLS | Detail code 0x01 |
| 0x0402 | TLS STATE | EN_ETLS | 0x02 |
| 0x0403 | TLS TIMEOUT | EN_ETIMEDOUT | 0x03; TLS detail still recorded |
| 0x0404 | TLS PEER_ALERT | EN_ETLS | 0x04; `result1` = alert |
| 0x0405 | TLS PROTOCOL | EN_ETLS | 0x05 |
| 0x0406 | TLS NEGOTIATION | EN_ETLS | 0x06 |
| 0x0407 | TLS CERT_VERIFY | EN_ETLS | 0x07; `result2` = verify bitmask |
| 0x0408 | TLS NAME_MISMATCH | EN_ETLS | 0x08 |
| 0x0409 | TLS NO_TIME | EN_ETLS | 0x09 |
| 0x040A | TLS BAD_MAC | EN_ETLS | 0x0A |
| 0x040B | TLS ALPN | EN_ETLS | 0x0B |
| 0x040C | TLS RESOURCE | EN_ENOBUFS | 0x0C |
| 0x040D | TLS CRYPTO | EN_EIO | 0x0D |
| 0x040E | TLS TRUNCATED | EN_ETLS | 0x0E (EN-TLS-121: not EOF) |
| 0x040F | TLS POLICY | EN_EPERM | 0x0F |
| 0x0411 | TLS NO_CRED | EN_ETLS | 0x11 |
| 0x0412 | TLS OCSP | EN_ETLS | 0x12 |
| 0x0413-0x04FF | TLS (future codes) | EN_ETLS | Detail = low byte |
| 0x0501 | CRED_PARSE_ERROR | EN_ECRED | |
| 0x0502 | CRED_TYPE_MISMATCH | EN_ECRED | |
| 0x0503 | CRED_IN_USE | EN_EBUSY | |
| 0x0504 | CRED_STORE_FULL | EN_ENOBUFS | |
| 0x0505 | CRED_KEY_MISMATCH | EN_ECRED | TLS code 0x10 (REG OI-REG-15) |
| 0x0506 | SECURITY_POLICY | EN_EPERM | |
| 0x0601-0x0608 | FW_* | EN_EFW | Detail = REG status |
| 0x0701 | CFG_UNKNOWN_KEY | EN_ENOENT | |
| 0x0702 | CFG_INVALID_VALUE | EN_EINVAL | |
| 0x0703 | CFG_READ_ONLY | EN_EPERM | |
| 0x0704-0x0706 | CFG_REQUIRES_NET_DOWN, CFG_PERSIST_FAILED, CFG_CONFLICT | EN_ECFG | Detail = REG status |
| 0x0801 | SEC_AUTH_FAILED | EN_EPERM | Detail = REG status, RESULT1 = SEC detail |
| 0x0802 | SEC_NONCE_INVALID | EN_EINVAL | |
| 0x0803 | SEC_RATE_LIMITED | EN_EBUSY | RESULT1 = retry-after in ms |
| 0x0804 | SEC_LIMIT_REACHED | EN_EPERM | RESULT1 = counter id |
| 0x0805 | SEC_WRONG_STATE | EN_EPERM | |
| 0x0901 | L2_RULE_CONFLICT | EN_EPERM | RESULT1 = offending field index |
| 0x0902 | L2_MAC_INVALID | EN_EINVAL | |
| 0x0903 | L2_RING_BUSY | EN_EBUSY | RESULT1 = ring id |
| 0x0904 | L2_REGION_INVALID | EN_EINVAL | RESULT1 = region index |
| 0x0F01 | DEVICE_NOT_READY | EN_ENOTREADY | |
| 0x0F02 | DEVICE_FATAL | EN_EDEVFATAL | |
| any other | (reserved) | EN_EIO | Logged by the library as a protocol anomaly |

Errors raised by the library without a device status: `EN_EINVAL` (argument check), `EN_EBADF` (stale handle),
`EN_EDEADLK`, `EN_EIO` (transport failure), `EN_EDEVRESET` / `EN_EDEVFATAL` (Section 9.7), `EN_ETIMEDOUT` (library
wait expired, Section 4).

- **EN-API-031** [MUST] The library MUST translate every REG status to `EnErr` exactly as in the table of this section, and every other module, test oracle and language binding MUST reference this table instead of defining another mapping. *Ref:* VER OI-VER-13, oracle O8. *Verify:* T at HDRV (DEMU): DEMU returns each status code; check the EnErr and EnDetail; VT-HDRV-API-0031.
- **EN-API-032** [MUST] For `EN_ETLS`, `EN_ECRED`, `EN_EFW` and `EN_ECFG` the library MUST make the device status and RESULT1/RESULT2 available through `EnDetail` (Section 2.2), and for TLS sockets also through option TLS_ERROR, until the next failing call on the same socket. *Verify:* T at HDRV: inject `EN_ETLS`, `EN_ECRED`, `EN_EFW`, `EN_ECFG` statuses with RESULT1 and RESULT2: `EnDetail` and TLS_ERROR carry them until the next failing call on the socket (VT-HDRV-API-0032).

### 8.3 Generic errors

Any call can return `EN_EINVAL` (bad argument), `EN_EBADF` (bad handle), `EN_EIO` (transport failure),
`EN_EDEVRESET` (device reset since the handle was created), `EN_EDEVFATAL` (device in FAULT) or `EN_ENOTREADY`
(device not in RUN, for example during firmware activation).
---

## 9. Host library and driver contract

### 9.1 Queue usage

| Queue | Use |
|---|---|
| Mailbox | Bring-up before the admin queue exists, recovery mode, and as fallback when the admin queue is in error (REG 40 Section 6) |
| Admin SQ/CQ (qid 0) | All privileged and management commands: credentials, firmware, configuration, queue creation, events config, SNAPSHOT_GET |
| I/O SQ/CQ pairs (qid 1..`N_HQ`) | Socket control and data path. Socket with index i uses I/O pair 1 + (i mod io_queues) for its whole life |
| Event CQs | One default event CQ created at open, plus one per `en_evq_create` |

- **EN-API-053** [MUST] The library MUST map each EnErr value to the native error of the same name 1:1 in any POSIX compatibility layer it provides, MUST NOT merge, split or renumber EnErr values (including the EN_EAI_* and device-specific values, which have no native counterpart and are passed through), and MUST keep Section 8.1 the only definition of EnErr values. *Ref:* Project Lead ruling 2026-12-04 (OI-API-01). *Verify:* I of the shim mapping table against Section 8.1 and T at HDRV: every value converts to the native name and back; no two values share a native value; VT-HDRV-API-0053.
- **EN-API-054** [MUST] A socket with index i MUST use I/O pair 1 + (i mod `io_queues`) for its whole life, where `io_queues` is the number of I/O pairs the library created at `en_dev_open` (at most `N_HQ`), and no API call MUST change that binding. Explicit queue binding is a possible future extension and is not part of v1 (non-normative). *Ref:* Project Lead ruling 2026-12-04 (OI-API-05); EN-API-033. *Verify:* T at HDRV (DEMU SQ log): open 2 x `io_queues` sockets: each socket's commands use pair 1 + (i mod `io_queues`); VT-HDRV-API-0054.
- **EN-API-033** [MUST] The library MUST submit every command for a given socket on the same SQ for the life of the socket, so that the device's per-SQ ordering gives per-socket ordering. *Ref:* REG 40 Section 7.7, SCE EN-SCE-012. *Verify:* T at HDRV (DEMU SQ log): all commands of one socket use the SQ of the socket's index rule for its whole life (VT-HDRV-API-0033).
- **EN-API-034** [MUST] The library MUST keep at most one mailbox command outstanding, protected by a lock in RTOS mode, and MUST NOT use the mailbox for socket or data-path opcodes. *Verify:* T at HDRV: concurrent mailbox users: at most one command outstanding and no socket or data opcode on the mailbox (VT-HDRV-API-0034).
- **EN-API-035** [MUST] The library MUST NOT submit to an SQ more commands than leave room in its CQ for their completions plus the event reservation of REG 40 Section 7.6. *Verify:* T at HDRV with small CQs: the library never submits more commands than the CQ can complete plus the event reservation (VT-HDRV-API-0035).

### 9.2 Privileged path

Credential, firmware and configuration-write calls require the admin SQ or mailbox (REG 40 Section 9.2). On a general-
purpose OS the driver owns those; unprivileged processes get only I/O queues (REG OI-REG-06). The library returns
`EN_EPERM` for a privileged call made from a context that has no access to the admin path.

### 9.3 Threading and reentrancy

| Mode | Rules |
|---|---|
| EN_THREAD_SINGLE (bare metal) | All API calls, `en_dispatch` and callbacks run in one context. Blocking calls run `en_dispatch` internally while waiting. No locks. |
| EN_THREAD_RTOS | Any task can call any `ctx task` function concurrently. Internal state is protected by OSAL mutexes; waits use OSAL semaphores. Callbacks run in the dispatcher thread or in the task calling `en_dispatch`. |

- **EN-API-036** [MUST] In RTOS mode every API function MUST be safe to call concurrently from different tasks, including concurrent calls on the same socket (serialized as in Section 5.2) and `en_sock_close` racing other calls on the socket (those calls return `EN_EBADF` or complete normally). *Verify:* T at HDRV with multi-task stress and a close race: no data race (sanitizer), racing calls return `EN_EBADF` or complete normally (VT-HDRV-API-0036).
- **EN-API-037** [MUST] A blocking function called from a completion callback MUST return `EN_EDEADLK` immediately without submitting anything. *Verify:* T at HDRV: a blocking call from a callback returns `EN_EDEADLK` at once with nothing submitted (VT-HDRV-API-0037).
- **EN-API-038** [MUST] The library MUST NOT hold an internal lock while invoking an application callback. *Verify:* T at HDRV with lock instrumentation: no internal lock is held during any callback (VT-HDRV-API-0038).

### 9.4 Interrupt and completion processing

1. `en_isr` (PCIe): read `INT_STATUS`, write `INT_MASK_SET` with the causes seen, `sem_give`. (SPI: `sem_give` only.)
2. `en_dispatch`: read `INT_STATUS` (SPI: here), handle FATAL / STATE_CHANGE / RESET_DONE first (Section 9.7).
3. For each CQ with `CQ_INT_STATUS` set: consume CQEs while the phase bit matches the expected phase, flipping the
   expected phase on wrap; for each, match SQ_ID + CMD_ID to the outstanding op; update the SQ head from SQ_HEAD.
4. Write `CQ_HEAD_DB` once per CQ batch, then W1C `CQ_INT_STATUS` (the device re-sets it if entries remain).
5. W1C handled `INT_STATUS` bits and `INT_MASK_CLR` the causes masked in step 1.
6. Run callbacks, outside internal locks.

Polling mode (no IRQ): the application calls `en_dispatch` periodically; steps 2-6 apply.

- **EN-API-039** [MUST] The driver MUST read a CQE's PHASE byte before any other byte of the CQE and MUST treat the CQE as valid only if the phase matches; on SPI it MUST read the whole 32-byte CQE in one burst. *Ref:* REG 40 Sections 7.2 and 7.4, EN-REG-017. *Verify:* T at HDRV (DEMU CQE with stale phase and partial writes): the PHASE byte is read first, a mismatched phase is ignored, and on SPI the CQE is read in one 32-byte burst (VT-HDRV-API-0039).
- **EN-API-040** [MUST] The driver MUST complete an outstanding operation only from its matching CQE (SQ_ID and CMD_ID), and MUST log and ignore a CQE whose CMD_ID matches no outstanding command. *Verify:* T at HDRV: inject a CQE with an unknown CMD_ID: it is logged and ignored and no outstanding operation completes (VT-HDRV-API-0040).

### 9.5 Buffer placement

PCIe: rings and bounce buffers in `dma_alloc` memory (HOST location); `dma_sync` around device access when not
coherent. SPI/QSPI: rings in the DMEM queue region and buffers in the staging region (DEV location, REG EN-REG-012); the
library runs a first-fit allocator over the staging region, sized at open from `DMEM_STAGE_SIZE`.

### 9.6 Memory and CPU budget (VER OI-VER-17)

v1 targets on the reference MCU (Cortex-M4 class, SPI host), adopted by the Project Lead ruling of 2026-12-04 (OI-API-02, VER TF-API-05); the numbers are revisable:

| Item | Budget |
|---|---|
| Code (all of Section 5 except management and credential calls) | <= 24 KiB |
| Code, full API | <= 40 KiB |
| Static RAM, fixed | <= 2 KiB |
| Static RAM per socket | <= 64 B x `N_SOCKETS` |
| Static RAM per outstanding operation | <= 32 B x (queue depth x I/O queues) |
| Stack per API call | <= 512 B |
| Host CPU at PM-04 goodput | VER PM-11 targets |

- **EN-API-041** [MUST] After `en_dev_open` returns, the library MUST NOT allocate memory (all state comes from the arena or the single allocation made at open), so that memory use is bounded and known at open. *Verify:* T at HDRV with an allocator that fails after open: every API call still succeeds; VT-HDRV-API-0041.
- **EN-API-055** [MUST] The library build for the reference MCU MUST stay within the budgets of this table (code, static RAM, per-socket and per-operation RAM, stack per call); a build that exceeds a budget is a defect against this specification until the Project Lead revises the number. *Ref:* Project Lead ruling 2026-12-04 (OI-API-02); VER PM-11. *Verify:* A at HDRV footprint test (map file and stack-depth analysis) on the reference MCU build; VT-HDRV-API-0055.

### 9.7 Device reset and fault handling

| Device event seen | Library action |
|---|---|
| `DEV_STATUS.FATAL` / INT FATAL | Complete all ops `EN_EDEVFATAL`; mark all handles stale; `dev_cb(0xF002, FATAL_CODE)`; if `auto_recover`, read crash info (MGT 42 Section 9), issue R3, redo bring-up, `dev_cb(0xF003)` |
| RESET_DONE not requested by the library (R2/R3 by watchdog, FLR) | Complete all ops `EN_EDEVRESET`; mark handles stale; `dev_cb(0xF001, level)`; redo bring-up if `auto_recover` |
| R1 (link reset) | No handle change; NET events report link state |
| Firmware activation (`FW_ACTIVATE` state) | Calls return `EN_ENOTREADY` until RUN; then as R3 |

- **EN-API-042** [MUST] After a device reset or fault the library MUST complete every outstanding operation exactly once with `EN_EDEVRESET` or `EN_EDEVFATAL`, and every later call on a handle created before the event MUST return `EN_EBADF`. *Ref:* SCE EN-SCE-043. *Verify:* T at HDRV: R2, R3 and a fault with operations outstanding: each completes once with `EN_EDEVRESET` or `EN_EDEVFATAL` and later calls on old handles give `EN_EBADF` (VT-HDRV-API-0042).
- **EN-API-043** [MUST] When the host watchdog is enabled (MGT 42 Section 7), the library MUST write `HOST_HEARTBEAT` at least every TIMEOUT/2 from `en_dispatch` or the dispatcher thread. *Verify:* T at HDRV with the watchdog enabled: `HOST_HEARTBEAT` is written at least every TIMEOUT/2, including while the application is blocked elsewhere (VT-HDRV-API-0043).

### 9.8 Coding rules for library implementations (VER OI-VER-16)

Language-neutral constraints, so that a C implementation can meet MISRA C:2012 and an implementation in another
language has the same bounded behaviour: no recursion; no dynamic allocation after open (EN-API rule above); every loop
bounded by a register value, queue depth or timeout; no blocking in ISR; all device-supplied lengths and indices
range-checked before use. The specific rule set (MISRA C:2012 with Amendment 4, required + mandatory rules, documented
deviations) is proposed in OI-API-03.

- **EN-API-044** [MUST] The library MUST range-check every length, index and handle read from the device (CQE fields, IDENTIFY data, records) before using it to access host memory, and MUST treat an out-of-range value as `EN_EPROTO` without memory access outside the caller's or its own buffers. *Verify:* T at HDRV (DEMU): fuzzed CQEs from DEMU; VT-HDRV-API-0044.

### 9.9 Coexistence with a packet driver (`FEAT_L2PT`)

When the host also runs an OS network stack over the L2 path, the host software instance that runs this library on
the admin path is the device owner (DO) of PKT 44 Section 3: it owns bring-up, resets, firmware update, interrupt
mode and vector allocation and every `L2_ADMIN` command, and offers the PKT 44 Section 3.3 services to the packet
driver. The socket path and the L2 path never share queues, vectors or handles.

- **EN-API-045** [MUST] A library acting as DO MUST notify the packet driver (QUIESCE) and wait for its acknowledgement, bounded by 100 ms, before it issues a host-initiated R2, R3 or FWUP_ACTIVATE, and MUST send RESUME after re-applying the L2 configuration. *Ref:* PKT 44 Section 10. *Verify:* T at HDRV (TOPO-9): a library acting as DO sends QUIESCE, waits for the acknowledgement within 100 ms and sends RESUME after re-applying the L2 configuration; a PD that does not answer is passed after the bound (VT-HDRV-API-0045).
- **EN-API-049** [MUST] [FEAT_SHARED_MAC] A library acting as DO MUST send `L2_ADMIN_SET` for SHARED_MAC (parameter 11) or MGT key 0x0B10 only when `CAP_FEAT.FEAT_SHARED_MAC` = 1 (else return `EN_EOPNOTSUPP` without a device command), MUST set it only while the interface is down, MUST return `EN_EPERM` and not retry when the device refuses it because of `ADMIN_LOCK.L2_LOCK` or `SHARED_MAC_OFF`, and MUST NOT clear `SHARED_MAC_OFF` by any call other than an authenticated ownership operation. *Ref:* SEC EN-SEC-238, EN-SEC-243; REG EN-REG-146, EN-REG-155; MGT 42 EN-MGT-038. *Verify:* T at HDRV (DEMU with and without the tag): the enable is blocked in an untagged build, in an up interface and under each lock; `EN_EOPNOTSUPP` or `EN_EPERM` is returned as stated and nothing is retried; VT-HDRV-API-0049.
- **EN-API-050** [MUST] [FEAT_L2PT] A library acting as DO MUST reject a change of the device ephemeral range (`tcp.ephemeral_low`, `tcp.ephemeral_high`) with `EN_EBUSY` while a packet driver is attached and `SHARED_IP` or `SHARED_MAC` is on, MUST make the current range available to the packet driver (`L2_EPH_SHARED`, PKT 44 EN-PKT-032) and MUST execute the host port reservations that the packet driver requests (`L2_PORT_RESERVE`, PKT 44 EN-PKT-034) through `en_l2_admin`, returning the device status to it unchanged. *Ref:* PKT 44 EN-PKT-032, EN-PKT-034; MGT 42 EN-MGT-044. *Verify:* T at HDRV (TOPO-9): range change attempts with the packet driver attached in each mode; a reservation request is forwarded and its `CFG_CONFLICT` or `NO_RESOURCES` returned; VT-HDRV-API-0050.
- **EN-API-046** [MUST] `en_psk_put` MUST pass a plaintext PSK to the device unchanged on the privileged path and return the device result; in lifecycle SECURED and later the device rejects it (`SECURITY_POLICY` -> `EN_EPERM`) and the library MUST NOT retry, wrap or store the key itself. *Ref:* SEC EN-SEC-044. *Verify:* T at HDRV/SEC: `en_psk_put` in TEST or PROVISIONING passes the key unchanged; in SECURED the device returns `SECURITY_POLICY` and the library returns `EN_EPERM` without retry or local copy (VT-SEC-API-0046).

---

## 10. Per-call mapping

| API call | REG opcode(s) | Queue | Notes |
|---|---|---|---|
| en_dev_open | (registers), IDENTIFY, CREATE_CQ, CREATE_SQ, EVENT_CONFIG | Mailbox, admin | MGT 42 Section 3 |
| en_dev_close | SOCK_CLOSE (each), DELETE_SQ, DELETE_CQ, DEV_CTRL | I/O, admin | |
| en_socket | SOCK_OPEN 0x40 | I/O | |
| en_bind | SOCK_BIND 0x41 | I/O | |
| en_listen | SOCK_LISTEN 0x42 | I/O | |
| en_accept(_async) | SOCK_ACCEPT 0x43 | I/O | |
| en_connect(_async) | SOCK_CONNECT 0x44 (+ TLS_HANDSHAKE 0x58 when AUTO_HS = 0 and caller asks) | I/O | |
| en_shutdown | SOCK_SHUTDOWN 0x45 | I/O | |
| en_sock_close(_async) | SOCK_CLOSE 0x46 | I/O | |
| en_setsockopt / en_getsockopt | SOCK_SETOPT 0x47 / SOCK_GETOPT 0x48 (D options only) | I/O | |
| en_getsockname / en_getpeername | SOCK_GETNAME 0x49 | I/O | |
| en_sock_status, en_poll | SOCK_STATUS 0x4A, SOCK_ARM 0x4B | I/O | |
| en_evq_create / destroy | CREATE_CQ (EVENTS = 1) / DELETE_CQ | Admin | |
| en_evq_add | SOCK_SETOPT (event CQ), SOCK_ARM | I/O | |
| en_resolve(_async) | DNS_RESOLVE 0x50 | I/O | |
| en_send / en_sendto | SEND 0x80 / SENDTO 0x81 | I/O | Split by MDTS |
| en_recv / en_recvfrom | RECV 0x82 / RECVFROM 0x83 | I/O | |
| en_tls_handshake | TLS_HANDSHAKE 0x58 | I/O | |
| en_tls_info | TLS_INFO 0x59 | I/O | |
| en_tls_session_save / delete | TLS_SESSION_SAVE 0x5A / TLS_SESSION_DELETE 0x5B | I/O | |
| en_tls_key_update | TLS_KEY_UPDATE 0x5C | I/O | |
| en_tls_peer_cert | TLS_PEER_CERT 0x5D | I/O | |
| en_tls_exporter | TLS_EXPORTER 0x5E | I/O | |
| en_key_generate / import / delete | KEY_GENERATE 0xC0 / KEY_IMPORT_WRAPPED 0xC1 / KEY_DELETE 0xC2 | Admin | Privilege CRED |
| en_csr_create | CSR_CREATE 0xC3 | Admin | |
| en_cred_set_put, en_trust_anchor_add, en_crl_add, en_ocsp_staple_put, en_psk_put | CRED_BEGIN 0xC4, CRED_WRITE 0xC5, CRED_COMMIT 0xC6 | Admin | Kinds 1, 2, 3, 4, 5 |
| en_trust_store_create | TRUST_STORE_CREATE 0xC8 | Admin | |
| en_cred_delete / list / info | CRED_DELETE 0xC7 / CRED_LIST 0xC9 / CRED_INFO 0xCA | Admin | |
| en_zeroize_all | SEC_ZEROIZE_ALL 0xCB | Admin | |
| en_mgmt_identify | IDENTIFY 0x01 | Admin | |
| en_config_get / set | CONFIG_GET 0x02 / CONFIG_SET 0x03 | Admin | |
| en_net_up / down / status | NET_UP 0x06 / NET_DOWN 0x07 / NET_STATUS 0x17 | Admin | |
| en_time_set | TIME_SET 0x15 | Admin | |
| en_stats_get | STATS_GET 0x10 | Admin | |
| en_snapshot_get | SNAPSHOT_GET 0x1C | Admin or mailbox | |
| en_log_read | LOG_READ 0x12 | Admin | |
| en_health_get | HEALTH_GET 0x14 | Admin | |
| en_reset | RESET 0x20 or RESET_CTRL | Admin / register | |
| en_fw_update / activate / confirm | FWUP_BEGIN 0x29, FWUP_DATA 0x2A, FWUP_END 0x2B, FWUP_ABORT 0x2C / FWUP_ACTIVATE 0x2D / FWUP_CONFIRM 0x2E | Admin | |
| en_attest | SEC_ATTEST 0x2F | Admin | |
| en_sec_challenge / en_sec_submit | SEC_OWNER_UNLOCK 0x30, SEC_OWNER_CLAIM 0x31, SEC_TM_ENTER 0x32 (SUBOP 0 / 1) | Admin or mailbox (CLAIM: mailbox, RECOVERY_MODE) | Privilege FW |
| en_tm_exit | SEC_TM_EXIT 0x33 | Admin or mailbox | |
| en_link_get / en_link_set | LINK_GET 0x34 / LINK_SET 0x35 | Admin or mailbox | Privilege CFG for LINK_SET |
| en_phy_mdio / en_phy_ctrl | PHY_MDIO 0x36 / PHY_CTRL 0x37 | Admin or mailbox | Writes and PHY_CTRL need privilege CFG |
| en_l2_admin | L2_ADMIN_SET 0x90 .. L2_PORT_RESERVE 0x99 | Admin | Privilege L2 for 0x90, 0x92, 0x94, 0x96, 0x98, 0x99 |
| en_op_cancel | ABORT 0x0C | Admin | |

---

## 11. Verification notes

- Every EN-API requirement is checkable at HDRV level against DEMU (VER 50 Section 5.4); DEMU fault knobs cover
  transport CRC errors, stale CQEs, status injection (each code of Section 8.2) and device resets.
- Oracle O8 uses Section 8.2 only.
- Section 9.6 budgets are v1 targets (Project Lead ruling 2026-12-04, revisable) and are measured per VER PM-11.

---

## 12. Open issues

| ID | Issue | Assumption in this draft | Needs |
|---|---|---|---|
| OI-API-01 | EnErr values are API-defined, not the host OS errno values. | Closed by Project Lead ruling 2026-12-04: API-defined, with a 1:1 POSIX shim mapping stated normatively (EN-API-053). | none |
| OI-API-02 | Library memory and CPU budgets (Section 9.6; VER OI-VER-17). | Closed by Project Lead ruling 2026-12-04: the Section 9.6 numbers are v1 targets, marked revisable (EN-API-055). | none |
| OI-API-03 | Coding rule set for the MCU library (VER OI-VER-16). | MISRA C:2012 + Amendment 4, required and mandatory rules, documented deviations, for C implementations; language-neutral rules of Section 9.8 for others. | Project Lead, Verification Engineer |
| OI-API-04 | `IPV6_V6ONLY` default 1 (SCE OI-SCE-08). | Closed: default 1, change to 0 only before bind, a later set fails (TCP 21 EN-TCP-591; Section 6.4). | none |
| OI-API-05 | Socket-to-I/O-queue assignment by index modulo is fixed; a host can want per-thread queues. | Closed by Project Lead ruling 2026-12-04: fixed modulo rule in v1 (EN-API-054); explicit queue binding is a possible future extension (non-normative). | none |
| OI-API-06 | PSK bytes cross the host bus in `en_psk_put` unless wrapped. | Resolved by SEC 31 v0.2.1 EN-SEC-044: plaintext only in TEST and PROVISIONING (wrapped immediately by KEY); wrapped only in SECURED (EN-API-046). | none |
| OI-API-07 | `en_l2_admin` is a raw wrapper for opcodes 0x90-0x99; typed wrappers for the shared-address parameters and host port reservations are not defined. | Raw wrapper only; PKT 44 and EN-API-049, EN-API-050 describe the calls. | Host Software Interface Engineer (self), Project Lead |
| OI-API-08 | The ephemeral-range exclusion for the host OS is a duty of the packet driver (PKT 44 EN-PKT-032); the library can only refuse its own range changes (EN-API-050). | As stated; PKT 44 OI-PKT-10 holds the informative default split. | Project Lead |
