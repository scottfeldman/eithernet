# 01 - Interface Conventions and Internal Interface Catalog (IFC)

| Module | IFC | Version | 0.13.1 | Status | Draft | Owner | Systems Architect | Depends on | ARCH |

Companion: spec/00-architecture.md (ARCH). Feature tags follow the canonical `FEAT_*` list in ARCH Section 2
(`FEAT_L2PT`, `FEAT_EEE`, and the rest; `FEAT_TLS12` is deleted). The living data sheet DS (spec/60-datasheet.md), also owned by the
Systems Architect, summarizes this catalog; DS is not normative over IFC. Reports to Project Lead.
Last updated 2026-12-04 20:28 PT (America/Los_Angeles). Sibling state matches ARCH v0.13.

v0.13 (2026-12-04): Adopt REG 40 v0.6 Table 4.7 indices r=6, 26, 39, 51-55 (no longer requested). HOSTFWD_FAIL 0x1018 also covers a full host ring and exhausted IF-30 `to_host` credits (`MAC_TOHOST_MAX`); mapping to a host-path summary counter is OI-IFC-36. Common types: `BufRef`, `LaiTxDone`/`TxDone` (64-bit timestamp), `want_ts` on `LaiTx`, `LinkEvt`, `LinkCfg`, `FilterEntry`, `SteerEntry`, `SteerPolicy`, `SteerAction`. IF-16 IDL version 0.2. PSW and the link module named in Section 1. EN-IFC-033 folds `policy_set` SHARED statuses and SHARED miss-action DROP. Feature-gated requirements use `- **EN-X-NNN** [LEVEL] [FEAT_X] text` (CR-48). No ID reused.

v0.12.2 (2026-12-04 20:12 PT): NET range 0x1001-0x1019; assigned 0x1017 `FRAG_ORPHAN`, 0x1018 `HOSTFWD_FAIL`, 0x1019 `L2_MISROUTE`. IF-30 `to_host` carries physical copies of original fragments, not reassembled datagrams.

v0.12.1 (2026-12-04 20:07 PT): SHARED miss action is DROP; 0x1203 reserved for rejected early data and stays 0 in v1.

v0.9 (2026-12-04): IF-07 v0.2 (adopts TCP 21 v0.4 additions: `owner_ctx`, `early_data`, flag bits, owner-range codes, REUSEADDR and
urgent-data rulings); IF-04 v0.2 and IF-05 v0.2 (adopt L3 20 v0.4 detail); IF-17 capacity rule EN-IFC-030 (derived `TMR_CAP`,
ARCH EN-ARCH-023); IF-25 and OI-IFC-07 no longer provisional (decided by Scott, 2026-12-04 19:14 PT).

v0.12 (2026-12-04): External Ethernet PHY (PDL-10): IF-01 and IF-02 describe the on-die xMII adapter and MDIO master to an
external chip (EN-IFC-038, 1.2 V MDIO option, PDL-12). Timestamp fields on IF-25, IF-29 and IF-30 are confirmed as PTP
hooks (PDL-11, EN-ARCH-045). New EN-IFC-038. IF-31 SHARED-mode entries and ARP/ND rules are conditional on `FEAT_SHARED_MAC`. No ID reused.

v0.11 (2026-12-04): device-wide drop-reason enum `DropCode` (Section 3.12, EN-IFC-036); IF-13 v0.2 (command references,
second instance for management queues); IF-05 v0.3 (DNS outcome codes: NXDOMAIN vs NODATA); IF-07 v0.3 (UDP multicast
membership); IF-08 v0.2 (adopts TLS 30 v0.2.1 proposal: `resume_ref`, `psk_id`, `tcp_opts`, exporter, peer certificate,
`tls_code`, plus `abort`); packet-switch block renamed PSW (was PKT; PKT is spec/44). New EN-IFC-036, EN-IFC-037. No ID reused.

v0.10 (2026-12-04): Link Abstraction Interface IF-29 `lai` and the L2 packet path (Scott, PROJECT.md Product decisions log rows 3
and 4, cited PDL-3, PDL-4). IF-03 retired and replaced by IF-29 + IF-30 `pkt_net`; IF-25 `l2pt` activated (PSW <-> HIF, adopting
MAC 11 Section 12.2); new IF-28 `sec_ctl` (SEC), IF-31 `steer`, IF-32 `key_lnk` (reserved, `FEAT_WIFI`). IF-09 and IF-10 v0.2
(SEC 31 v0.2: ML-KEM, secret_concat, credential store), IF-16 pools PKT_RX/PKT_TX and `recharge`, IF-17 time-source codes,
IF-22 lifecycle enum, IF-23 packet-queue vectors, EN-IFC-017 ML-KEM latency. TLS 1.3 only (PDL-5). New EN-IFC-031..035.

This document is **specification only**; it contains no source code. The IDL below is a specification notation,
not a programming language. Keywords per RFC 2119 / RFC 8174; every MUST carries an ID `EN-IFC-NNN`.

---

## 1. Scope

IFC defines (a) the conventions every internal interface MUST follow and (b) the catalog of **every** internal
block-to-block interface, with owner, endpoints, direction, transaction types, flow control and error signalling.
Block names (PHY, MAC, HIF, PBM, PLT, NET, XPT, TLS, CRY, KEY, BOOT, SCE, REG, MGT, PSW) are defined in ARCH Section 3.2.
The link module (MAC + on-die xMII adapter + external PHY) sits behind IF-29 and owns IF-01 and IF-02 together with PHY.
External interfaces (X-01..X-08) are listed in ARCH Section 3.3 and are not repeated here.

- **EN-IFC-001** [MUST] A block MUST NOT exchange information with another block except through an interface in Section 4.
Shared memory (PBM buffers, IPC mailboxes) is permitted only as the payload carrier of a catalogued interface.

---

## 2. Interface model

Every interface is a set of **channels**. Each channel carries one transaction kind:

| Kind | IDL keyword | Semantics | Typical binding |
|---|---|---|---|
| Stream | `stream` | Ordered, credit-flow-controlled sequence of descriptors from producer to consumer; no response | HW_STREAM, RING |
| Request/response | `op` | Requester sends a request with a `tag`; responder returns exactly one response with the same `tag` and a `Status`. Responses MAY be out of order across tags unless the channel is declared `ordered` | RING, FW_MSG |
| Post | `post` | One-way command; no response; credit-flow-controlled | RING, FW_MSG |
| Event | `event` | Asynchronous notification from producer; coalescible if declared `coalesce` | HW_STREAM, FW_MSG |
| Register | `reg` | Synchronous read/write of a CSR address via IF-18 | CSR |
| Signal | `signal` | Level/pulse wire (reset, clock enable, interrupt, pressure) | WIRE |

---

## 3. Conventions

### 3.1 Naming

| Item | Rule | Example |
|---|---|---|
| Interface ID | `IF-NN` (two digits, never reused) | `IF-07` |
| Interface name | lower_snake, `<owner>_<peer or service>` | `xpt_svc` |
| Channel | lower_snake verb/noun | `stream_tx` |
| Types | UpperCamel | `FrameDesc` |
| Fields | lower_snake | `l4_offset` |
| Constants/enums | UPPER_SNAKE | `ST_NO_BUF` |
| RTL signals | `<ifname>_<channel>_<signal>` | `mac_net_rx_valid` |
| Block IDs | 3-4 uppercase letters, as in ARCH 3.2 | `XPT` |
| Requirement IDs in a module about an interface | `EN-<MODULE>-NNN` of the owning module, with the interface ID cited | `EN-MAC-NNN (IF-30)` |

### 3.2 Ownership

- **EN-IFC-002** [MUST] Every interface MUST have exactly one owner block (and thus one owner role). The owner is assigned by
rule (ARCH D-05):

1. **Vertical data-path interfaces:** the lower-layer block (the service provider) owns the interface, for both
   directions.
2. **Request/response and post services:** the responder (server) owns it.
3. **Event-only interfaces:** the producer owns it.
4. **Platform services** (buffers, timers, CSR bus, clocks/reset, NVM, RNG, interrupts): the providing block owns it.

- **EN-IFC-003** [MUST] The owner MUST specify the interface in detail in its module file (field encodings, widths, timing,
limits, error codes beyond the common set) under a heading that cites the IF ID. That detail MUST conform to the
contract skeleton in Section 4. Changes to a Section 4 entry are requested from the Systems Architect (Section 3.11).
Consumers MUST NOT redefine an interface; they record disagreements in their own Open issues.

### 3.3 Bindings

An interface's IDL is binding-independent. Each catalog entry names one or more bindings:

| Binding | Use | Contract |
|---|---|---|
| HW_STREAM | RTL to RTL | valid/ready handshake per channel; a transfer occurs on a clock edge with valid and ready both high; producer MUST NOT drop valid or change data until accepted; `valid` MUST NOT depend combinationally on `ready`; detailed RTL conventions (HW-CONV) in MEM (13) Section 3.1 MUST be consistent with this row; multi-beat descriptors framed by `sop`/`eop`; credits implicit in ready |
| RING | RTL <-> firmware, or RTL <-> host memory | Descriptor ring in memory (PBM or CPU SRAM) with producer index, consumer index and doorbell; explicit credits = free ring slots; interrupt or event on consumer side, moderation per owner |
| FW_MSG | Firmware to firmware on the control CPU | Message queues between firmware tasks; transport and runtime specified in MEM (13) (OI-ARCH-02 resolved); bounded depth = credits; same IDL messages |
| CSR | Register access | Via IF-18 `cfg`; 32-bit registers, little-endian, byte-addressed, naturally aligned |
| WIRE | Signals | Synchronous to the declared clock unless declared async; async signals MUST be synchronized by the receiver |

- **EN-IFC-004** [MUST] A binding that crosses clock domains MUST declare the crossing (source and destination clock) in the
catalog entry and the owner's module file; the owner provides the synchronizer or async FIFO.

- **EN-IFC-005** [MUST] The same transaction-level IDL MUST be used for all bindings of an interface, so that VER monitors and
BFMs are binding-independent apart from the signal adapter (EN-VER-003).

### 3.4 IDL notation

```
interface <name> version <major>.<minor> {
  id      IF-NN;
  owner   <BLOCK>;                       // owner block per Section 3.2
  binding <BINDING>[, <BINDING>...];
  clock   <domain>[ -> <domain>];        // CDC if arrow

  channel <name> : <PRODUCER> -> <CONSUMER>  <kind> <Type> [ordered] [coalesce] {
    credits <N | "ring depth" | "ready">;
    error   <how errors are signalled>;
  }

  op   <name>(in <Type> <arg>, ...) -> (Status st, out <Type> <res>, ...) [ctx <context>];
  post <name>(in <Type> <arg>, ...);
  event <name>(<Type> <arg>, ...);
}

type <Name> struct { <Type> <field>; ... }   // field order = layout order when serialized
type <Name> enum <width> { NAME = value, ... }
type <Name> bits<N>                         // N-bit field, LSB = bit 0
```

Primitive types: `u8 u16 u32 u64`, `i32`, `bool`, `bits<N>`, `be16 be32` (network byte order, only for fields that
are copies of wire headers), `seq<T, MAX>` (bounded list), `opaque<MAX>` (bounded bytes), `handle<Kind>`.

- **EN-IFC-006** [MUST] When an IDL struct is serialized to memory (RING, FW_MSG, host-visible) it MUST be packed in field order,
little-endian, naturally aligned, with explicit `rsvd` fields for padding; reserved fields MUST be written as zero and
ignored on read.

### 3.5 Common types

```
type Status enum u8 {
  ST_OK = 0, ST_AGAIN = 1, ST_NO_BUF = 2, ST_INVAL = 3, ST_NOT_FOUND = 4, ST_BUSY = 5,
  ST_UNSUPP = 6, ST_PERM = 7, ST_NOT_CONN = 8, ST_CONN_RESET = 9, ST_CONN_REFUSED = 10,
  ST_TIMEOUT = 11, ST_CLOSED = 12, ST_ADDR_IN_USE = 13, ST_UNREACH = 14, ST_PROTO = 15,
  ST_AUTH_FAIL = 16, ST_INTEGRITY = 17, ST_HW_ERR = 18, ST_ABORTED = 19, ST_LIMIT = 20,
  ST_POISON = 21, ST_VERSION = 22
  // 23..127 reserved for IFC; 128..255 interface-specific, defined by the owner
}

type BufHandle  handle<buf>   // u32: [23:0] cell index, [31:24] generation
type ConnId     handle<conn>  // u16 index + u8 generation
type SessId     handle<sess>  // u16 index + u8 generation
type SockId     handle<sock>  // u16 index + u8 generation (host-visible, REG/API encode)
type KeyHandle  handle<key>   // u32, opaque, never contains key material
type JobTag     u16           // request/response correlation
type TimerId    u32

type BufChain struct {
  BufHandle head;   // first cell; cells linked inside PBM
  u32       len;    // total valid bytes
  u16       offset; // first valid byte in head cell
  bits<8>   flags;  // bit0 err (poisoned), bit1 last_in_message, others rsvd
}

type IpAddr struct { u8 family; u8 rsvd[3]; opaque<16> addr; }   // family 4 or 6
type Endpoint struct { IpAddr ip; u16 port; u16 scope_id; }

// Buffer reference used on the packet path (MAC 11 Section 12; 12 B). Distinct from BufChain (device stack).
type BufRef struct {
  BufHandle head;   // first cell
  u16       len;    // valid bytes (DA to last payload byte unless a channel comment says otherwise)
  u8        offset; // first valid byte in head cell
  bits<8>   flags;
}

type SteerAction enum u2 { TO_DEVICE = 0, TO_HOST = 1, DUP_BOTH = 2, DROP = 3 }

type FilterEntry struct { u8 lif; u8 kind /*0 UC, 1 MC, 2 BCAST_EN, 3 ALLMULTI*/; u8 mac[6]; }  // MAC 11 / IF-01, IF-30

type SteerEntry struct {   // MAC 11 Section 12.3; N_STEER default 32, minimum 16
  u8  dst_mac[6]; bits<1> dst_mac_v;
  bits<12> vid; bits<1> vid_v;          // untagged frames match vid = 0 when valid
  u16 ethertype; bits<1> ethertype_v;
  bits<1> ip_ver; bits<1> ip_ver_v;     // 0 = IPv4, 1 = IPv6
  u8  ip_proto; bits<1> ip_proto_v;
  opaque<16> dst_ip; bits<1> dst_ip_v; u8 prefix_len;  // IPv4 uses bits [31:0]
  u16 dst_port_lo; u16 dst_port_hi; bits<1> port_v;    // exact when lo = hi
  u8  icmp_type; bits<1> icmp_type_v;
  u8  priority;                         // lower value wins; ties broken by lower index
  SteerAction action;
  u8  queue;                            // host RX queue for TO_HOST / DUP_BOTH; 0xFF = RSS when FEAT_RSS, else default
  bits<1> enable;
}

type SteerPolicy struct {
  u8  mode;            // 0 SEPARATE, 1 SHARED
  u8  mac_host[6];
  bits<8> allowances;  // ALLOW_HOST_TO_DEV, ALLOW_DEV_TO_HOST, ALLOW_DEV_IP, ...
  u16 ethertype_deny_default; // programmed deny list; default includes 0x8808 and 0x8809
  bool promiscuous;
  u8  w_stack; u8 w_host;   // 1-15 (EN-SEC-220)
  u8  bcast_policy;         // BOTH, DEV_ONLY, HOST_ONLY
  SteerAction miss_act;     // SHARED: only DROP is accepted (EN-SEC-240, EN-IFC-033)
}

type LinkEvt enum u8 {
  UP = 0, DOWN = 1, SPEED_DUPLEX = 2, MTU_CHANGE = 3,
  ASSOCIATED = 4, DISASSOCIATED = 5, ROAM_START = 6, ROAM_DONE = 7, SIGNAL = 8
}

type LinkCfg struct {
  bool enable;
  u16  mtu;
  bits<8> flags; // bit0 promiscuous; unicast address list and multicast filter are carried with the op as owner-defined payload
}

// Completion events. timestamp is the 64-bit xMII-boundary capture from IF-17 when the request set want_ts (else 0) (EN-ARCH-045).
type TxDone    struct { u32 cookie; u8 status; u8 txq; u16 rsvd; u64 timestamp; }          // IF-30
type LaiTxDone struct { u32 cookie; u8 status; u8 link_id; u16 rsvd; u64 timestamp; }      // IF-29
```

- **EN-IFC-007** [MUST] Handles MUST carry a generation field; a block receiving a handle whose generation does not match the
current generation of that index MUST return `ST_NOT_FOUND` (or drop and count, on a stream) and MUST NOT act on it.

### 3.6 Buffer ownership semantics

- **EN-IFC-008** [MUST] A `BufChain` has exactly one owner at a time. Passing a `BufChain` in a stream/post/op argument transfers
ownership to the consumer at the moment the transfer is accepted (HW_STREAM: valid & ready; RING: consumer index
advance; FW_MSG: enqueue). The producer MUST NOT read, write or free it afterwards.

- **EN-IFC-009** [MUST] A block that must keep data after passing it (e.g. XPT retransmit queue, MAC TX until transmitted) MUST
take an additional reference via IF-16 `ref` before passing; each reference holder MUST release it via `free`. A cell
returns to its pool when its reference count reaches zero.

- **EN-IFC-010** [MUST] Shared (refcount > 1) buffers are read-only. A block that must modify shared data MUST copy first and the
copy point MUST be listed in its module file (ARCH EN-ARCH-006).

- **EN-IFC-011** [MUST] When a request fails, ownership of any `BufChain` passed in the request returns to the requester with the
response, unless the response is `ST_POISON` or the entry states otherwise; responders MUST NOT leak buffers.

Headroom: RX cells reserve none; TX producers SHOULD allocate the first cell with `TX_HEADROOM` (baseline 128 B, within the
256 B default `CELL_SIZE`) so lower layers prepend headers without chaining. Buffers are chains of cells (ARCH 7.2); every data
port and engine MUST accept chained `BufChain`s.

### 3.7 Error model

| Layer | Mechanism | Rule |
|---|---|---|
| Transaction | `Status` in the `op` response | EN-IFC-012 |
| Stream element | `flags.err` / per-descriptor `status` field | EN-IFC-013 |
| Connection/session | `event` on the owning interface (e.g. `tsi_event`, `sess_event`) | Delivered to the attached consumer only. |
| Block | IF-19 `evt` with severity INFO/WARN/ERROR/FATAL | EN-IFC-014 |
| Fatal | IF-19 FATAL + `signal` to PLT | Device enters FAULT (ARCH 6.4). |

- **EN-IFC-012** [MUST] Every `op` MUST complete with exactly one response, including on abort or reset (`ST_ABORTED`).
- **EN-IFC-013** [MUST] A consumer receiving a poisoned element MUST NOT deliver its data to the host or the network and MUST report it via IF-19.
- **EN-IFC-014** [MUST] Every interface protocol violation detected by a block (bad handle, credit overrun, malformed descriptor) MUST be reported on IF-19 with the interface ID.

- **EN-IFC-015** [MUST] Status codes MUST be mapped to host-visible errors only by SCE/REG/API; internal codes MUST NOT appear
raw at X-02 unless REG defines them as such.

### 3.8 Execution context (firmware) and timing (RTL)

- Context attributes on `op`/`post`/`event`: `ctx any` (callable from any firmware context including ISR, non-blocking),
  `ctx task` (task context only, MAY block for bounded time stated by the owner), `ctx hw` (RTL only).
- **EN-IFC-016** [MUST] Interface operations callable in ISR context (`ctx any`) MUST NOT block or allocate unboundedly. Events
  to firmware MUST be delivered in the consumer's task context and MUST NOT be delivered by calling the consumer from
  the producer's ISR. *Ref:* VER TF-ARCH / RFC 2119 prohibition wording.
- **EN-IFC-017** [MUST] Every `op` MUST state a maximum response latency by naming one of the latency classes in the table
  below, or a tighter bound in the owning module file. Requesters MUST NOT assume a faster response. Owners MAY
  tighten a class bound in their module file and MUST NOT loosen it without an open issue and an IFC update.
  The numbers are Architect defaults; basis is in the last column. No class is left TBD: protocol operations that
  already carry a timeout (connect, handshake, DNS, firmware update) use class `BOUNDED_TO`.

  | Class | Typical ops | Max response | Basis |
  |---|---|---|---|
  | `HW_FAST` | IF-14 and IF-18 register access; IF-16 `alloc`/`ref`/`free`; IF-23 notify | 1 µs | 250 cycles at `clk_core` = 250 MHz, including CSR-bus contention |
  | `FW_FAST` | IF-12 `get` when not `ST_AGAIN`; IF-17 `arm`/`cancel`/`now`; IF-07 `send`/`recv`/`recv_done`, `udp_sendto`/`udp_recvfrom`; IF-08 `data_*` | 10 µs | RTL path or a short ISR-to-task handoff, not a scheduling wait |
  | `FW_TASK` | IF-06; IF-07 `open`/`accept`/`shutdown`/`close`/`abort`/`status`/`setopt` and `udp_open`/`udp_connect`/`udp_join`/`udp_leave`/`udp_close`; IF-08 `sess_create`; IF-10 in-RAM key ops; IF-02 non-MDIO config | 1 ms | One task wakeup plus bounded work, no NVM or MDIO |
  | `EXT_IO` | IF-02 `mdio_*`; IF-24; IF-27 | MDIO 10 ms; NVM read 1 ms, write 10 ms, erase 200 ms; I2C 20 ms | Bus time at typical MDC / flash / I2C clocks, with margin |
  | `CRYPTO_BULK` | IF-09 `aead_*` and hash of at most 16 KiB | 20 µs | 16 KiB at 32 Gb/s = 4.1 µs, plus 16 µs of queueing |
  | `CRYPTO_PKA` | IF-09 `ecdh_*`, `kem_*`, `sign`, `verify` | 1 ms for each ML-KEM-768 operation (keygen, encaps, decaps: <= 250 us of PKA time, SEC EN-SEC-138, plus queueing behind one operation); 5 ms for P-256, X25519, ECDSA, RSA verify and ML-DSA-65 verify; 20 ms for RSA sign | Typical PKA at 200-250 MHz; ML-KEM figures from SEC 31 v0.2 |
  | `BOUNDED_TO` | IF-05 `resolve`; IF-07 `connect`; IF-08 `handshake`/`connect`; IF-15 long commands; IF-22 `image_*` | The timeout supplied in the request, else the module default: DNS `timeout_ms`, TCP user timeout, `TLS_HS_TIMEOUT_MS` (10 s), firmware-update 30 s | The protocol or management operation already defines a timer |
- Firmware runtime: the control CPU, RTOS, task model, IPC and FW_MSG transport are specified in MEM (13) by the Hardware
  Engineer (OI-IFC-02 resolved, 2026-12-04). IFC requires only: one execution context per firmware block, a bounded
  message queue per FW_MSG channel (depth = credits), and delivery to the consumer's task context (EN-IFC-016).
  Architect's recommended task priorities, for 13 to adopt or replace: NET/XPT > TLS > SCE > MGT.

### 3.9 Flow control, ordering, idle and reset

- **EN-IFC-018** [MUST] Every `stream`, `post` and `op` request channel MUST be credit-flow-controlled. A producer MUST NOT
  send without a credit; a consumer MUST return credits only when it has freed the corresponding resource. Credit
  counts and initial values are defined by the owner.
- **EN-IFC-019** [MUST] Channels are FIFO. Per-`ConnId`/`SessId`/`SockId` ordering MUST be preserved across all interfaces on
  the data path. No ordering is implied between different connections or different channels unless declared.
- **EN-IFC-020** [MUST] Backpressure on one connection MUST NOT block other connections sharing a channel (no head-of-line
  blocking): shared channels MUST either carry per-connection credits or be non-blocking with per-connection queues
  on the consumer side.
- Idle state: no valid, all credits returned, no outstanding ops.
- **EN-IFC-021** [MUST] On reset of either endpoint, the surviving endpoint MUST complete outstanding ops with
  `ST_ABORTED`, reclaim credits to initial values on re-handshake, and free (not leak) any `BufChain`s it holds for
  the reset peer.
- **EN-IFC-022** [MUST] Every interface MUST have a link-up handshake (`hello` with version, or reset-release for HW_STREAM)
  before the first transaction.

### 3.10 Observability

- **EN-IFC-023** [MUST] Every interface MUST be observable at the transaction level by a passive monitor (VER) without changing
behavior, and every channel MUST expose counters for transactions, credit stalls, and errors through IF-18.
The owner of every interface MUST define assertion properties for handshake, credit and ordering (and any
interface-specific rule) in its module file, or MUST review and approve a set drafted by VER; the approved set
is normative for EN-VER-017. *Ref:* VER OI-VER-03, TF-IFC-03.

### 3.11 Versioning and change process

- Interfaces carry `major.minor`. Minor: additive (new optional fields in `rsvd` space, new ops/events a consumer
  may ignore, new status codes in the owner range). Major: anything else.
- **EN-IFC-024** [MUST] FW_MSG and RING interfaces MUST exchange versions in `hello`; on major mismatch both sides MUST
  refuse to operate and report `ST_VERSION` on IF-19. HW_STREAM versions are fixed at design time and recorded in a
  REG capability register.
- Change process: owner (or consumer) proposes -> Systems Architect updates Section 4 and the version -> Project Lead
  approves -> owner updates its module file. Disputes between owners are arbitrated by the Systems Architect.

---

### 3.12 Device-wide drop-reason codes (`DropCode`)

Owner: Systems Architect (this file). Every drop point (ARCH Section 7.4, EN-ARCH-018) attributes each discarded frame,
datagram, segment, record or event to exactly one `DropCode`. The format is the MEM (13) Section 16.1 proposal, adopted:
`DropCode` = u16 `[15:8]` block code, `[7:0]` reason. Owners keep their reason lists in their own files, but a new
value becomes valid only when it is added to the table below (EN-IFC-036). Reason 0x00 is never used, and 0x80-0xFF within a
block is TX or host-direction by convention.

| Block code | Block (file) | Range | Status |
|---|---|---|---|
| 0x01 | PHY (10 Section 12.1) | 0x0101-0x01FF | 0x0101-0x0108 assigned |
| 0x02 | MAC / Ethernet link module (11 Section 14) | 0x0201-0x02FF | 0x0201-0x020B RX, 0x0281-0x0286 TX assigned |
| 0x03 | HIF (12 Section 12) | 0x0301-0x03FF | 0x0301-0x030B assigned |
| 0x04 | PBM (13 Section 16.1) | 0x0401-0x04FF | 0x0401-0x0404 assigned |
| 0x05 | PLT (13 Section 16.1) | 0x0501-0x05FF | 0x0501 assigned |
| 0x06 | PSW packet switch (11 Section 12) | 0x0601-0x06FF | 0x0601-0x0604 RX, 0x06A1-0x06A9 TX assigned (moved from 0x022x / 0x02Ax) |
| 0x07 | Wi-Fi link module (`FEAT_WIFI`) | 0x0701-0x07FF | reserved |
| 0x08-0x0F | future hardware blocks | - | reserved |
| 0x10 | NET (20 Section 16.1) | 0x1001-0x10FF | 0x1001-0x1019 assigned (NET-local 0x01-0x19 + 0x1000) |
| 0x11 | XPT (21 Section 17.1) | 0x1101-0x11FF | 0x1101-0x1114 assigned (XPT-local 0x01-0x14 + 0x1100) |
| 0x12 | TLS (30) | 0x1201-0x12FF | 0x1201-0x1203 assigned below |
| 0x13 | SCE (43) | 0x1301-0x13FF | 0x1301 assigned |
| 0x14 | REG / MGT (40, 42) | 0x1401-0x14FF | none yet |
| 0x15 | CRY / KEY / BOOT (31) | 0x1501-0x15FF | none yet (jobs fail with `Status`, they do not drop traffic) |
| 0x16-0x1F | future blocks | - | reserved |

Assigned values not already tabled in their owner files: 0x1201 `TLS_REC_AFTER_FATAL` (record discarded after a fatal alert),
0x1202 `TLS_REC_CLOSED` (record for a closed or freed session), 0x1203 `TLS_EARLY_DATA_REJECTED` (reserved; always 0 in
v1 because 0-RTT is not implemented, TLS EN-TLS-070/226); 0x1301 `SCE_EVENT` (host event dropped on event-CQ overflow, SCE EN-SCE-048); 0x1017 `FRAG_ORPHAN` (fragment held for a
reassembly that never completed or whose flow could not be decided), 0x1018 `HOSTFWD_FAIL` (host copy of fragments could not be
queued on IF-30 `to_host`; also a full host ring, or exhausted IF-30 `to_host` credits `MAC_TOHOST_MAX` — Protocol Stack Engineer, 2026-12-04 20:15 PT), 0x1019 `L2_MISROUTE` (frame reached NET that steering should have sent elsewhere) (L3 20 v0.7,
added in IFC v0.12.2).

**Mapping of existing local codes.** Hardware codes keep their values (they already use this format), except the MAC 11
packet-path codes, which move from block 0x02 to block 0x06 with the same low byte: 0x0221-0x0224 become 0x0601-0x0604 and
0x02A1-0x02A9 become 0x06A1-0x06A9 (`PKT_RX_*`, `PKT_TX_*` names kept). NET local code `n` becomes 0x1000 + `n` (for example
`REASM_EVICT` 0x0B becomes 0x100B); XPT local code `n` becomes 0x1100 + `n` (for example `NOBUF` 0x0E becomes 0x110E).

**REG summary counters.** REG (40) v0.6 Table 4.7 `DROP_CNT[r]` is the host-visible summary. Each `r` is the sum of the
`DropCode`s below; per-code counters stay in each block's CSR window (MEM EN-MEM-380). REG v0.6 assigned r=6, 26, 39 and 51-55
(the rows IFC previously marked as requested). Those asterisks are withdrawn. REG v0.6 lists NET_NOBUF (r=26) as 0x1013 and
0x1014 only, so 0x1018 `HOSTFWD_FAIL` is not yet in any summary row; OI-IFC-36 proposes a host-path counter for it.

| REG `r` | Name | `DropCode`s summed |
|---|---|---|
| 1 | MAC_FCS | 0x0201 |
| 2 | MAC_LEN | 0x0202, 0x0203 |
| 3 | MAC_FILTER | 0x0205, 0x0206, 0x020B |
| 4 | MAC_NOBUF | 0x0207, 0x0208, 0x0209 |
| 5 | MAC_PHY_ERR | 0x0204, 0x020A, 0x0102, 0x0106 |
| 6 | MAC_TX | 0x0281-0x0286, 0x0104 |
| 16 | NET_HDR | 0x1001, 0x1006, 0x1007, 0x1015 |
| 17 | NET_CSUM | 0x1002 |
| 18 | NET_NOT_LOCAL | 0x1003 |
| 19 | NET_PROTO | 0x1005 |
| 20 | NET_REASM_TIMEOUT | 0x100A |
| 21 | NET_REASM_LIMIT | 0x1009, 0x100B, 0x100C, 0x1017 |
| 22 | NET_NO_ROUTE | 0x1010 |
| 23 | NET_NEIGH_HOLDQ | 0x100E, 0x100F |
| 24 | NET_ICMP_RATELIMIT | 0x1011 |
| 25 | NET_POLICY | 0x1004, 0x1008, 0x100D, 0x1012, 0x1016, 0x1019 |
| 26 | NET_NOBUF | 0x1013, 0x1014 (0x1018 is not in this row in REG v0.6; OI-IFC-36) |
| 32 | XPT_OOW | 0x1103-0x1108, 0x1114 |
| 33 | XPT_CSUM | 0x1101 |
| 34 | XPT_NO_CONN | 0x1102, 0x1113 |
| 35 | XPT_SYN_BACKLOG | 0x110A, 0x110B, 0x110C |
| 36 | XPT_BAD_SEG | 0x1109, 0x110F, 0x1112 |
| 37 | XPT_UDP_NO_SOCKET | 0x1110 |
| 38 | XPT_UDP_NO_CREDIT | 0x1111 |
| 39 | XPT_NOBUF | 0x110D, 0x110E |
| 44 | TLS_DISCARD | 0x1201, 0x1202, 0x1203 |
| 48 | HIF_DMA | 0x0308 |
| 49 | PBM_POISON | 0x0402, 0x0283 |
| 50 | SCE_EVENT | 0x1301 |
| 51 | HIF_HOST_ERR | 0x0301-0x0307 |
| 52 | PKT_RX_DROP | 0x0601-0x0604, 0x0309, 0x030B (0x1018 proposed, OI-IFC-36) |
| 53 | PKT_TX_SPOOF | 0x06A1-0x06A7 |
| 54 | PKT_TX_BAD | 0x06A8, 0x06A9, 0x030A |
| 55 | PBM_PLT | 0x0403, 0x0404, 0x0501 |

PHY codes 0x0101, 0x0103, 0x0105, 0x0107 and 0x0108 mark a frame with /E/; the MAC then drops it as 0x0204, so in the summary
they are sub-causes and are not counted again. 0x0401 `PBM_NO_BUF` is an allocation refusal, not a drop: the caller counts its own drop (for example 0x0207, 0x1013, 0x110E).

**On IF-19.** A drop report is an `EvtRecord` with `code` = the `DropCode`, `severity` INFO (WARN for exhaustion codes:
0x0207, 0x0601, 0x1013, 0x1014, 0x110E), `if_id` = the interface where the drop happened (0 if none), `ctx` = the count since the
last report for that code. Reports are rate-limited to one per code per 100 ms (MEM EN-MEM-380). The IF-19 `code` field is
split: 0x0001-0x1FFF are `DropCode`s (this section), and 0x2000-0xFFFF are event codes, whose space MGT (42) owns (NET 0x20xx,
XPT 0x21xx, REG 0x40xx, as already used).

- **EN-IFC-036** [MUST] Every drop point MUST count each drop under exactly one `DropCode` from the table above and report it
  on IF-19 as specified. A block MUST NOT use a value outside its range or a value not assigned in this section. Owners request
  new values through an IFC change. *Ref:* ARCH EN-ARCH-018; MEM EN-MEM-380; VER DFT-08, OI-VER-05. *Verify:* FI/CONF oracle O4 (each injected drop cause shows the expected `DropCode` and REG summary counter).

---

## 4. Interface catalog

### 4.1 Summary

| IF | Name | Owner block | Owner role | Producer(s) -> Consumer(s) | Kinds | Binding | Ver |
|---|---|---|---|---|---|---|---|
| IF-01 | phy_mac | PHY (on-die xMII adapter) | Hardware Eng. | adapter <-> MAC (external PHY is on X-01) | stream, signal | HW_STREAM, WIRE | 0.2 |
| IF-02 | phy_mgmt | PHY (on-die MDIO master) | Hardware Eng. | MGT -> adapter (ops), adapter -> MGT (events); MDIO/MDC, PHY_RST_N, PHY_INT_N to the external PHY | op, event, signal | CSR, FW_MSG, WIRE | 0.2 |
| IF-03 | (retired) mac_net | - | - | Retired in v0.10; replaced by IF-29 `lai` + IF-30 `pkt_net`. ID not reused | - | - | - |
| IF-04 | net_xpt | NET | Protocol Stack Eng. | NET <-> XPT | stream, event | HW_STREAM, RING | 0.2 |
| IF-05 | net_dns | NET | Protocol Stack Eng. | SCE -> NET | op | FW_MSG | 0.3 |
| IF-06 | net_cfg | NET | Protocol Stack Eng. | MGT -> NET (ops), NET -> MGT (events) | op, event | FW_MSG | 0.1 |
| IF-07 | xpt_svc | XPT | Protocol Stack Eng. | SCE, TLS, NET -> XPT (ops, tx); XPT -> SCE, TLS, NET (rx, events) | op, stream, event | HW_STREAM, RING, FW_MSG | 0.3 |
| IF-08 | tls_svc | TLS | Security Eng. | SCE -> TLS (ops, tx); TLS -> SCE (rx, events) | op, stream, event | HW_STREAM, FW_MSG | 0.2 |
| IF-09 | cry_job | CRY | Security Eng. | TLS, KEY, BOOT, MGT -> CRY | op | RING | 0.2 |
| IF-10 | key_svc | KEY | Security Eng. | TLS, BOOT, MGT -> KEY | op | FW_MSG, CSR | 0.2 |
| IF-11 | key_cry | KEY | Security Eng. | KEY -> CRY | stream (secret plane) | HW_STREAM (private) | 0.1 |
| IF-12 | rng | CRY | Security Eng. | NET, XPT, TLS, KEY, BOOT -> CRY | op | HW_STREAM, FW_MSG | 0.1 |
| IF-13 | hif_sce | HIF | Hardware Eng. | HIF <-> SCE (instance 0, socket queues); HIF <-> REG/MGT (instance 1, admin-queue management opcodes) | stream, post, event | HW_STREAM, RING | 0.2 |
| IF-14 | hif_reg | REG | Host SW Interface Eng. | HIF -> REG | op (reg access) | HW_STREAM | 0.1 |
| IF-15 | mgt_cmd | MGT | Host SW Interface Eng. | REG -> MGT (cmds), MGT -> REG (resp, events) | op, event | RING | 0.1 |
| IF-16 | buf | PBM | Hardware Eng. | MAC, PSW, HIF, NET, XPT, TLS, CRY, SCE, MGT -> PBM | op, signal | HW_STREAM, CSR | 0.2 |
| IF-17 | tmr | PLT | Hardware Eng. | NET, XPT, TLS, SCE, MGT, link module -> PLT | op, event | HW_STREAM, FW_MSG | 0.2 |
| IF-18 | cfg | PLT | Hardware Eng. | REG, MGT (masters) -> all blocks | reg | CSR | 0.1 |
| IF-19 | evt | MGT | Host SW Interface Eng. | all blocks -> MGT | event | HW_STREAM, FW_MSG | 0.1 |
| IF-20 | trace | MGT | Host SW Interface Eng. | all blocks -> MGT -> X-07 / VER | stream | HW_STREAM | 0.1 |
| IF-21 | crp | PLT | Hardware Eng. | PLT -> all blocks; blocks -> PLT (acks) | signal | WIRE | 0.1 |
| IF-22 | boot | BOOT | Security Eng. | PLT, MGT -> BOOT; BOOT -> PLT | op, signal | WIRE, FW_MSG | 0.2 |
| IF-23 | hif_irq | HIF | Hardware Eng. | SCE, MGT, REG, HIF packet queues -> HIF | post, signal | HW_STREAM, WIRE | 0.2 |
| IF-24 | nvm | PLT | Hardware Eng. | BOOT, KEY, MGT -> PLT | op | FW_MSG, CSR | 0.1 |
| IF-26 | cpu_irq | PLT | Hardware Eng. | any RTL block -> PLT interrupt controller -> control CPU (firmware consumers) | signal | WIRE | 0.1 |
| IF-27 | i2c | PLT | Hardware Eng. | MGT -> PLT (generic I2C master: SFP EEPROM/DDM, board sensors) | op | CSR | 0.1 |
| IF-25 | l2pt | PSW | Hardware Eng. | PSW <-> HIF host packet path (`FEAT_L2PT`) | stream, event | HW_STREAM | 0.2 |
| IF-28 | sec_ctl | BOOT (SCTL) | Security Eng. | SCTL -> CRY, KEY, BOOT, PLT, MGT, HIF (+ status to PSW); zeroize ack back | signal | WIRE | 0.1 |
| IF-29 | lai | Link module (v1 MAC) | Hardware Eng. | Link module <-> PSW (frames, events); MGT -> link module (control) | stream, op, event | HW_STREAM, CSR, FW_MSG | 0.1 |
| IF-30 | pkt_net | PSW | Hardware Eng. | PSW <-> NET (device-stack frames; replaces IF-03) | stream, op, event | HW_STREAM, RING | 0.1 |
| IF-31 | steer | PSW | Hardware Eng. | NET, XPT, MGT -> PSW (steering, identity, policy) | op | CSR, FW_MSG | 0.1 |
| IF-32 | (reserved) key_lnk | KEY | Security Eng. | KEY -> link module secret plane, `FEAT_WIFI` only | stream (secret plane) | HW_STREAM (private) | - |

### 4.2 Entries

Each entry gives the contract skeleton. Field-level layouts, widths, limits and owner-specific status codes are
in the owner's module file (EN-IFC-003).

#### IF-01 phy_mac - MAC to external PHY (via the on-die xMII adapter)
- Owner: PHY, meaning the on-die xMII adapter (Hardware Engineer, spec/10-phy.md). Consumer: MAC (Hardware Engineer,
  spec/11-mac.md). The Ethernet PHY is an external chip or SFP (PDL-10, ARCH EN-ARCH-044). IF-01 is the internal data
  and status interface between the adapter and the MAC; the pin-level attach is X-01.
- Binding: internal HW_STREAM per direction + WIRE status; clocks `clk_rx`/`clk_tx` (line: RGMII_RXC, recovered SerDes
  clock, or a reference). Physical form at the pins, selected by build and `IF_MODE` strap:

  | Line rate | Variant | Strength | Notes |
  |---|---|---|---|
  | 10/100/1000 Mb/s | RGMII v2.0 (12 pins) | MUST | External 10/100/1000BASE-T PHY; in-band status MAY |
  | 10/100/1000 Mb/s | SGMII (SerDes) | MUST | External SGMII copper PHY |
  | 1000 Mb/s | 1000BASE-X on the SGMII SerDes | MAY | SFP |
  | 10 Gb/s (`FEAT_10G`) | USXGMII to an external multi-rate PHY | at least one of USXGMII or XFI/SFI is MUST | OI-ARCH-40 |
  | 10 Gb/s (`FEAT_10G`) | XFI/SFI (10GBASE-R) to an SFP+ or a 10G PHY | at least one of USXGMII or XFI/SFI is MUST | OI-ARCH-40 |
  | any | Parallel GMII or XGMII pins | not required in v1 | |

  `rx_lpi` / `tx_lpi` are used when `FEAT_EEE` is on and the attached PHY advertises EEE.
```
interface phy_mac version 0.2 {
  channel rx : PHY -> MAC stream XferBeat { credits ready_never_deasserted; error rx_er per beat; }
  channel tx : MAC -> PHY stream XferBeat { credits none (MAC paces at line rate); error tx_er; }
  signal link_up, speed[2:0], duplex, rx_lpi, tx_lpi;   // from the adapter / discovered PHY
  type XferBeat struct { bits<W> data; bits<W/8> ctrl; bool sop; bool eop; bool err; u64 time_ns; }
      // W owner-defined; 64 in v1 for all speeds, with clock enable (PHY 10 Section 3.1, OI-PHY-12)
      // time_ns is the IF-17 timestamp at the first SFD beat (EN-ARCH-045); 0 if the adapter did not stamp
}
```
- Flow control: none at this level (line rate); MAC MUST accept every beat. Pause is handled in MAC.
- Errors: `err`/`rx_er` per beat -> MAC marks the frame bad and counts; link loss via `link_up` deassert -> MAC flushes
  partial frames.
- Timestamp: MAC uses `time_ns` if non-zero, otherwise stamps from IF-17 at the internal IF-01 boundary, which is the
  xMII boundary for this attach (EN-ARCH-045).

#### IF-02 phy_mgmt - MDIO master and external-PHY management
- Owner: PHY (the on-die MDIO master and reset/IRQ pins; Hardware Engineer, spec/10-phy.md). Consumer: the Ethernet
  link-management service (inside the Ethernet link module; firmware run by MGT, spec/42-management.md). IF-01 and IF-02
  stay inside the Ethernet link module: blocks above the link use IF-29. Host-visible PHY management registers and
  commands are specified by REG (40) and MGT (42).
- Binding: CSR (PHY CSR window over IF-18 `cfg`) + `phy_irq` level interrupt to the control CPU via IF-26 `cpu_irq`
  with a W1C cause register, driven from `PHY_INT_N` and from local adapter events. A CSR-mapped realization is
  conformant (answers OI-PHY-09). Pins: `MDC`, `MDIO`, `PHY_RST_N` (out), `PHY_INT_N` (in). PHY (10) Section 3.2 and
  Section 7 are the detailed definition.
```
interface phy_mgmt version 0.2 {
  op mdio_read (in u8 port, in u8 dev, in u16 reg, in u8 clause /*22 or 45*/) -> (Status st, out u16 val) ctx task;
  op mdio_write(in u8 port, in u8 dev, in u16 reg, in u16 val, in u8 clause) -> (Status st) ctx task;
  op an_config (in AnAdvert adv) -> (Status st);
  op link_ctl  (in LinkCmd cmd) -> (Status st);          // up, down, loopback, reset; not test mode (EN-ARCH-021)
  op phy_id    () -> (Status st, out u32 id);            // clause 22 regs 2-3 or clause 45 equivalent, after reset release
  event link_change(LinkState s) coalesce;               // up/down, speed, duplex, pause, EEE, FEC
  signal phy_rst_n;                                      // to the external PHY
  signal phy_int_n;                                      // from the external PHY
}
```
- Flow control: one outstanding MDIO op per port. Errors: `ST_TIMEOUT` (no MDIO response or no PHY identifier after
  reset), `ST_HW_ERR`.
- Electrical: IEEE 802.3 clause 22 and clause 45 frame formats, both MUST. MDC default 2.5 MHz, not more than 12.5 MHz.
  The MDIO/MDC IO bank MUST offer a 1.2 V option (PDL-12) so that a clause 45 10G PHY can attach without an external
  level shifter. Whether 1.8 V, 2.5 V and 3.3 V remain required, and on which bank, is OI-ARCH-41.
- After `PHY_RST_N` is released (hold and release times as in PHY 10), the consumer MUST call `phy_id` (or the equivalent
  `mdio_read` sequence) before other management, then read the PHY's advertised abilities and fill LAI `link_caps`
  (speeds, EEE, FEC, pause).
- Diagnostics: `link_ctl` loopback and the PHY (10) PRBS/loopback commands reached through this interface are
  non-security diagnostics. They MUST be available in every lifecycle state through MGT and MUST NOT be gated by
  test mode (EN-ARCH-021).
- **EN-IFC-038** [MUST] The on-die MDIO master MUST implement IEEE 802.3 clause 22 and clause 45, MUST provide a 1.2 V
  MDIO/MDC IO option (PDL-12), MUST drive `PHY_RST_N` and sample `PHY_INT_N`, and MUST make PHY identifier and ability
  discovery available to the link-management service as specified above. *Ref:* PDL-10, PDL-12; ARCH EN-ARCH-044. *Verify:* BLK (clause 22 and clause 45 responder BFMs, including a 1.2 V timing case) + T (no-PHY timeout).

#### IF-03 mac_net - RETIRED (v0.10)
- Retired: replaced by IF-29 `lai` (link module <-> PSW) and IF-30 `pkt_net` (PSW <-> NET), which keeps the IF-03 descriptor
  shape and adds `link_id` and `to_host`. The ID IF-03 MUST NOT be reused. Sibling references to IF-03 (L3 20, MAC 11, VER 50)
  read as IF-30 for NET-facing behavior and IF-29 for link-facing behavior (Section 4.3, OI-IFC-22).

#### IF-04 net_xpt - L4 segment/datagram service
- Owner: NET. Consumer: XPT (Protocol Stack Engineer, spec/21-transport.md). Detailed by the owner in spec/20-network-layer.md Section 3.2.
- Binding: HW_STREAM (fast path), RING (slow-path exception channel).
```
interface net_xpt version 0.2 {
  channel rx      : NET -> XPT stream L4RxDesc { credits ready; error L4RxDesc.status; }
  channel tx      : XPT -> NET stream L4TxDesc { credits per-class (data, ctrl); error tx_status; }
  channel tx_status : NET -> XPT event TxStatus coalesce;     // neighbor unresolved/failed, no route
  channel icmp_ind  : NET -> XPT event IcmpInd;               // dest unreachable, PMTU (PTB / frag needed), time exceeded,
                                                              // param problem; quoted ports + TCP seq (EN-L3-009)
  op route_query(in IpAddr dst, in IpAddr src_or_any) -> (Status st, out RouteInfo r) ctx any;
                                                              // RouteInfo { u32 route_hint; IpAddr src; u16 pmtu; u8 lif; u16 adv_mss_hint; }
  event addr_event(IpAddr a, u8 e);                           // ADDED | DEPRECATED | REMOVED | DUPLICATE
  post nbr_confirm(in u32 route_hint);                        // XPT forward-progress hint (TCP EN-TCP-004, RFC 4861 7.3.1)
  type L4RxDesc struct { BufChain data; IpAddr src; IpAddr dst; u8 proto; u8 l4_offset; bits<8> status;
                         u8 tclass; u8 ecn; u8 hop_limit; u8 lif; u32 flow_label; u64 timestamp; }
                         // status: [1:0] l4_csum_status (0 not checked, 1 ok, 2 bad), [2] reassembled, [3] lif_mcast, [7:4] rsvd
  type L4TxDesc struct { BufChain data; IpAddr src_opt; IpAddr dst; u8 proto; u8 tclass; u8 ecn; bits<8> flags;
                         u8 hop_limit; u32 flow_label; u32 route_hint; ConnId ctx; }
                         // flags: [0] df, [1] frag_allow, [3:2] csum_offload (0 none, 1 full L4), [4] ctrl_class, [7:5] rsvd
  type NetStatus enum u8 { ST_NET_MSG_TOO_BIG = 128,          // datagram > PMTU and DF / IPv6 / !frag_allow; TxStatus.pmtu carries PMTU
                           ST_NET_NO_SRC_ADDR = 129,          // no usable source address for dst
                           ST_NET_NEIGH_PENDING = 130,        // informational: queued on an INCOMPLETE neighbor
                           ST_NET_ROUTE_STALE = 131 }         // route_hint invalidated; XPT re-issues route_query
  type TxStatus struct { u32 ctx; Status st; u16 pmtu; u16 rsvd; }            // keyed by L4TxDesc.ctx (ConnId)
  type IcmpInd  struct { u8 kind; u8 family; u8 icmp_type; u8 icmp_code; bool hard; u8 proto; u16 mtu;
                         Endpoint local; Endpoint remote; u32 quoted_seq; u32 pointer; }
                         // kind: DEST_UNREACH | PKT_TOO_BIG | TIME_EXCEEDED | PARAM_PROBLEM | SRC_ADDR_GONE; field detail in L3 20 Section 3.2
}
```
- Flow control: credits per class (data and ctrl); TX `ctrl` class (ACK/RST, `ctrl_class` flag) never blocked by `data`. Neighbor-miss
  packets are held by NET in a bounded hold queue; overflow -> `TxStatus{ST_UNREACH|ST_LIMIT}`.
- Errors: `TxStatus` with `ST_UNREACH` (no route / neighbor failed), `ST_NO_BUF`, `ST_LIMIT` and the owner-range codes of `NetStatus`
  above; `IcmpInd` per RFC 1122/4443. Owner-range codes (128..255) are scoped to the interface: the same number may mean
  different things on different interfaces, so a decoder keys on the interface ID (EN-IFC-015).
- Alignment: matches L3 (20) Section 3.2 and TCP (21) Section 3.1. L3 models `l3_send` as a synchronous status return; on the
  HW_STREAM binding the status arrives on `tx_status` keyed by `ctx`. Both are the same transaction (EN-IFC-005).
  v0.2 reflects the L3 v0.4 definitions of `NetStatus`, `TxStatus`, `IcmpInd`, `ctrl_class` and `lif_mcast` (OI-L3-02 (a) accepted).

#### IF-05 net_dns - name resolution
- Owner: NET. Consumer: SCE (and NET-internal clients).
- Binding: FW_MSG.
```
interface net_dns version 0.3 {
  op resolve(in JobTag tag, in opaque<253> name, in u16 qtype /*A=1|AAAA=28|ANY_ADDR=0xFF00*/, in u8 flags /*bit0 NO_SEARCH, bit1 NO_CACHE*/,
             in u32 timeout_ms)
     -> (Status st, out DnsOutcome o, out seq<IpAddr, DNS_MAX_ADDRS> addrs, out u32 ttl_s, out opaque<253> canonical_name) ctx task;
  type DnsOutcome enum u8 { OK = 0, NXDOMAIN = 1, NODATA = 2 /*name exists, no address of the requested type*/, SERVFAIL = 3,
                            REFUSED = 4, TIMEOUT = 5, NO_SERVER = 6, BAD_NAME = 7, CANCELLED = 8 };   // = L3 dns_answer.s
     // `name` may be a domain name or an IPv4/IPv6 literal (returned as is, no query); `addrs` are returned already ordered by
     // RFC 6724 Section 6 destination selection (L3 EN-L3-361). The response carries the requester's `tag`.
  op cancel(in JobTag tag) -> (Status st);          // the cancelled resolve still completes exactly once (L3 EN-L3-025)
}
```
- Flow control: max `N_DNS_OUTSTANDING` (= `L3.DNS_QUEUE_MAX`, baseline 8) accepted requests, of which `L3.DNS_INFLIGHT_MAX` (4) are on the network;
  excess -> `ST_BUSY`.
- Errors: `ST_NOT_FOUND` (NXDOMAIN or NODATA; `o` tells which, so the host can report "no such name" vs "no address of that
  type"), `ST_TIMEOUT`, `ST_UNREACH` (no server configured or reachable), `ST_INVAL` (bad name),
  `ST_PROTO` (SERVFAIL/REFUSED from all servers), `ST_BUSY`. Matches L3 (20) Section 3.3 (OI-L3-02 (b) and (e) accepted: literals and RFC 6724
  ordering are part of `resolve`; the requester supplies the `JobTag`, so `cancel(tag)` has something to name).

#### IF-06 net_cfg - network configuration and state
- Owner: NET. Consumer: MGT.
- Binding: FW_MSG.
```
interface net_cfg version 0.1 {
  op addr_add / addr_del (in IfAddr a) -> (Status st);          // static addresses
  op dhcp_ctl (in DhcpCmd c) -> (Status st);                    // v4 enable/release/renew; v6 SLAAC/DHCPv6 mode
  op route_add / route_del (in Route r) -> (Status st);
  op dns_servers_set (in seq<IpAddr, 4> s) -> (Status st);
  op neigh_dump / addr_dump (in u16 cursor) -> (Status st, out seq<..>, out u16 next);
  event addr_change(IfAddr a, u8 state);                        // tentative, preferred, deprecated, dad_failed, lease_lost
  event net_stats_tick(...) coalesce;                            // optional, else counters via IF-18
}
```
- Errors: `ST_INVAL`, `ST_ADDR_IN_USE` (DAD), `ST_LIMIT`.

#### IF-07 xpt_svc - transport service (TSI + UDI)
- Owner: XPT (Protocol Stack Engineer, spec/21-transport.md, where it is detailed as TSI Section 3.2 and UDI
  Section 3.4). Consumers: SCE (plain sockets and all socket control), TLS (connections opened with
  `owner = TLS`), NET (internal DHCP, DNS and SNTP clients over UDP/TCP, from the `N_INT_CONN` reserved internal
  entries so host sockets cannot starve them; L3 EN-L3-503, ARCH EN-ARCH-022).
- Binding: control ops FW_MSG; data ops (`send`, `recv`, `recv_done`) HW_STREAM or RING on the fast path.
```
interface xpt_svc version 0.3 {
  // TCP stream service (TSI) - RFC 9293 3.9.1 user commands
  op open    (in TsiOpenReq r) -> (Status st, out ConnId c);   // fields below
  op accept  (in ConnId listener) -> (Status st, out ConnId c, out Endpoint remote);   // ST_AGAIN if queue empty
  op send    (in ConnId c, in BufChain data, in u8 flags) -> (Status st, out u32 accepted);   // flags: bit0 PUSH, bit1 MORE
  op recv    (in ConnId c, in u32 max) -> (Status st, out BufChain data, out u8 flags);       // flags: bit0 FIN_REACHED, bit1 URG_MARK
  post recv_done(in ConnId c, in u32 bytes);                    // consumer released bytes -> window credit
  op shutdown(in ConnId c, in u8 how) -> (Status st);
  op close   (in ConnId c) -> (Status st);
  op abort   (in ConnId c) -> (Status st);                      // RST, free
  op status  (in ConnId c) -> (Status st, out TsiInfo i);       // state, mss, cwnd, srtt, pmtu, in-flight, urg_offset ...
  op setopt  (in ConnId c, in u16 opt, in opaque<16> v) -> (Status st);  // NODELAY, KEEPALIVE, CORK, sizes, SNDLOWAT/RCVLOWAT ...
  op mcast   (in ConnId c, in IpAddr group, in u8 lif, in IpAddr source_opt, in u8 action /*JOIN|LEAVE|BLOCK_SRC|UNBLOCK_SRC*/) -> (Status st);
             // UDP only: XPT refcounts per (lif, group) and calls NET IF-04 lif_mcast on first join / last leave (IGMPv3/MLDv2 in NET);
             // ST_INVAL on TCP, ST_LIMIT above L3.MCAST_GROUPS_MAX
  event tsi_event(ConnId c, u32 owner_ctx, TsiEv e, Status reason);
     // CONNECTED | INCOMING | DATA_AVAILABLE(bytes) | SEND_SPACE(bytes) | PEER_FIN | CLOSED | RESET |
     // ERROR(code) | MSS_CHANGED(mss) | SOFT_ERROR(icmp); owner_ctx is the value given at `open` (inherited on accept)
  type TsiOpenReq struct { TsiMode mode /*ACTIVE|PASSIVE*/; ConnOwner owner /*SCE|TLS|NET*/; CcAlgo cc_algo; Endpoint local; Endpoint remote;
                           u16 backlog; u32 sndbuf; u32 rcvbuf; bits<32> flags; u32 user_timeout_ms;
                           u32 owner_ctx;            // opaque, echoed in every tsi_event
                           BufChain early_data; }    // FEAT_TFO only, ACTIVE only: sent with the SYN; empty otherwise
  type XptStatus enum u8 { ST_XPT_ADDR_NOT_AVAIL = 128, ST_XPT_MSG_TOO_BIG = 129, ST_XPT_CLOSING = 130 }   // owner range, scoped to IF-07
  // open flags: bit0 NODELAY, bit1 KEEPALIVE, bit2 REUSEADDR, bit3 ECN, bit4 LINGER0, bit5 NO_SACK, bit6 NO_TS, bit7 NO_WS, bit8 TFO (FEAT_TFO)
  // UDP datagram service (UDI)
  op udp_open    (in Endpoint local, in u32 flags, in ConnOwner owner, in u32 owner_ctx) -> (Status st, out ConnId ep);   // flags: bit2 REUSEADDR as for TCP
  op udp_connect (in ConnId ep, in Endpoint remote) -> (Status st);
  op udp_sendto  (in ConnId ep, in Endpoint dst, in BufChain d, in u8 tos, in u8 ttl, in u8 df) -> (Status st);
  op udp_recvfrom(in ConnId ep) -> (Status st, out Endpoint src, out IpAddr dst_local, out u8 tos_ecn, out u8 lif,
                                    out BufChain d, out bool truncated);
  op udp_join / udp_leave(in ConnId ep, in IpAddr group, in u8 lif, in SrcFilter f) -> (Status st);
  op udp_close   (in ConnId ep) -> (Status st);
  event udp_event(ConnId ep, u32 owner_ctx, UdpEv e);           // DATA_AVAILABLE | ICMP_ERROR(type, code) | PMTU_CHANGED(mtu)
}
```
- Flow control: TX - `send` accepts at most free send-buffer space and returns `accepted`; `SEND_SPACE` returns
  credit (TCP EN-TCP-008). RX - event-driven pull: on `DATA_AVAILABLE` the consumer calls `recv` (TCP) or `udp_recvfrom` (UDP);
  ownership of the returned `BufChain` passes to the consumer; the TCP advertised window opens only on `recv_done` (TCP EN-TCP-007),
  which satisfies TLS EN-TLS-140 (TLS releases bytes only as its record buffer frees). Per-connection credits, no
  head-of-line blocking (EN-IFC-020). UDP datagrams that cannot be queued are dropped and counted (ARCH Section 7.4).
- Errors: op `Status` and `tsi_event` reasons, at least `ST_CONN_REFUSED`, `ST_CONN_RESET`, `ST_TIMEOUT`,
  `ST_UNREACH`, `ST_ADDR_IN_USE`, `ST_NO_BUF`, `ST_LIMIT`, `ST_INVAL`, `ST_NOT_CONN`, `ST_ABORTED`, plus the owner-range codes
  `ST_XPT_ADDR_NOT_AVAIL` (ephemeral ports exhausted or local address not ours or removed), `ST_XPT_MSG_TOO_BIG` (UDP datagram larger than the PMTU with DF,
  or than `UDP.MAX_DGRAM`) and `ST_XPT_CLOSING` (send after `shutdown(WR)` or `close`). The error mapping table is TCP 21 Section 3.2.
  On RST, timeout or abort of a TLS-owned connection XPT signals TLS before freeing the TCB (EN-TCP-012).
- Rulings in v0.2 (answers TCP OI-TCP-02): (1) `owner_ctx` and `early_data` are adopted as above; `early_data` with `FEAT_TFO` off, on a
  PASSIVE open or with a non-empty chain and no `bit8 TFO` flag is rejected with `ST_UNSUPP`, and on any failed `open` the chain is
  returned to the requester (EN-IFC-011). (2) The flag bit assignments above are adopted; reserved bits MUST be zero; `cc_algo` = `CC_CUBIC` needs `FEAT_CUBIC` (else `ST_UNSUPP`). `NO_SACK`, `NO_TS`
  and `NO_WS` are protocol-conformance options, not test-mode operations: they are available in every lifecycle state (EN-ARCH-021).
  (3) REUSEADDR is an `open`/`udp_open` flag (bit2) with BSD semantics, enforced by XPT, which is the authority (TCP EN-TCP-062):
  a bind of an in-use (address, port) fails with `ST_ADDR_IN_USE` unless every conflicting entry is in TIME-WAIT, or all conflicting entries
  and the new one are non-listening with bit2 set. SCE maps `SO_REUSEADDR` to the flag and MAY pre-check at bind (SCE EN-SCE-015) but
  MUST NOT be more permissive than XPT. (4) Urgent data is always delivered inline (RFC 6093); the receive flag `URG_MARK` and `TsiInfo.urg_offset`
  report the mark; XPT does not send urgent data in v1 (no `send` flag for it), so `MSG_OOB` send is `ST_UNSUPP` at the API. (5) `udp_open`
  and `udp_event` carry `owner` and `owner_ctx` like TCP, because NET's internal DNS/DHCP/SNTP endpoints are IF-07 consumers. (6) Latency: `send`, `recv`, `recv_done`,
  `udp_sendto` and `udp_recvfrom` are class `FW_FAST` (10 us); `open` ACTIVE, `accept`, `close`, `setopt`, `status`, `shutdown` and `abort` are `FW_TASK` (1 ms);
  connection establishment is `BOUNDED_TO`. TCP's tighter "TBD, target < 2 us / < 100 us" figures are allowed as owner tightening (EN-IFC-017) once TCP states them as requirement IDs.
- Alignment / arbitration: TLS (30) Section 15.1 IF-TLS-TCP proposed a push model (`tcp_rx_data`). XPT owns this
  interface, so its TSI pull model is adopted; mapping: `tcp_tx_data`=`send`, `tcp_rx_data`=`DATA_AVAILABLE` + `recv`,
  `tcp_rx_credit`=`recv_done`, `tcp_tx_space`=`SEND_SPACE`, `tcp_established/rx_fin/reset`=`CONNECTED/PEER_FIN/RESET`,
  `tcp_shutdown_wr`=`shutdown(WR)`, `tcp_abort`=`abort`, `tcp_set_nodelay`=`setopt(NODELAY)`; TLS association is the
  `owner = TLS` field at `open` (before establishment, as TLS requested). Pull on IF-07, push on IF-08: RESOLVED by Project Lead, 2026-12-04 (OI-IFC-05).

#### IF-08 tls_svc - TLS session service
- Owner: TLS (Security Engineer, spec/30-tls.md). Consumer: SCE.
- Binding: control FW_MSG; data HW_STREAM/RING (same pattern as IF-07).
```
interface tls_svc version 0.2 {
  op sess_create(in TlsConfig cfg) -> (Status st, out SessId s);  // role, versions, suites, groups, SNI, ALPN,
                                                                   // trust_set id, cert chain ref, KeyHandle priv, verify mode
  op connect   (in SessId s, in Endpoint remote, in Endpoint local_opt) -> (Status st, out PeerInfo p);
                                     // TLS opens IF-07 (ACTIVE, owner=TLS); completes after the handshake or on failure
  op listen    (in SessId tmpl, in Endpoint local, in u16 backlog) -> (Status st);  // passive IF-07 open, owner=TLS
  op accept    (in SessId tmpl) -> (Status st, out SessId s, out Endpoint remote, out PeerInfo p); // post-handshake (default)
  op handshake (in SessId s) -> (Status st, out PeerInfo p);       // explicit (re)drive, e.g. deferred-handshake option
  op shutdown  (in SessId s) -> (Status st);                       // close_notify
  op sess_free (in SessId s) -> (Status st);
  op key_update(in SessId s, in bool request_peer) -> (Status st);
  op get_info  (in SessId s) -> (Status st, out SessInfo i);       // version, suite, group (incl. X25519MLKEM768), ALPN, resumption
  op abort     (in SessId s) -> (Status st);                       // no close_notify; TLS aborts the IF-07 connection (RST)
  op export_keying_material(in SessId s, in opaque<255> label, in BufChain context, in u8 len /*<=64*/) -> (Status st, out opaque<64> out);
                                                                   // RFC 8446 Section 7.5; only exporter output, never a secret (EN-TLS-205)
  op peer_cert (in SessId s, in u8 index) -> (Status st, out BufChain der);   // index 0 = leaf
  // TlsConfig (TLS 30 Section 15.2 owns the layout) gains: u32 resume_ref (host SESSION/ticket reference), u16 psk_id
  // (external PSK object, FEAT_EXT_PSK), opaque tcp_opts (passed to IF-07 open; layout owned by XPT), u32 ticket_lifetime_s.
  channel data_tx : SCE -> TLS stream TlsTx { credits per-session bytes; }
  channel tx_space : TLS -> SCE event TxSpace coalesce;
  channel data_rx : TLS -> SCE stream TlsRx { credits per-session bytes via rx_credit; }   // plaintext; flags.EARLY reserved, 0 in v1 (no 0-RTT, EN-TLS-070)
  post rx_credit(in SessId s, in u32 bytes);
  event sess_event(SessId s, SessEvt e, u8 tls_code, u8 alert, Status reason); // HANDSHAKE_DONE, ALERT_RX, ALERT_TX, CLOSED, TICKET, KEYUPDATE, ERROR
                                                                   // tls_code = EN_TLS_ERR code (TLS 30 Section 13.1); Status 128 + tls_code (EN-TLS-188)
}
```
- Flow control: as IF-07; TLS grants XPT credit only for free TLS receive-buffer space (EN-TLS-140), which in turn
  depends on SCE credits.
- Alignment: TLS (30) Section 15.2 IF-SOCK-TLS (`sock_tx`/`sock_rx`/`sock_event`/`sock_setopt`) maps to `data_tx`/
  `data_rx`/`sess_event`/`sess_create` config + `get_info`. TLS uses `SessId`; the socket handle mapping is in SCE.
- Errors: `ST_AUTH_FAIL` (certificate/peer auth), `ST_INTEGRITY` (record MAC), `ST_PROTO` (alert, with alert code),
  `ST_UNSUPP` (negotiation failure, or a feature that is not built), owner range 128 + `EN_TLS_ERR` code (TLS EN-TLS-188).
  TLS 1.3 only: a version other than TLS 1.3 in `TlsConfig` fails with `ST_UNSUPP` (TLS EN-TLS-189).

#### IF-09 cry_job - crypto job service
- Owner: CRY (Security Engineer, spec/31-security.md; SEC sub-blocks CE + PKA). Consumers: TLS, KEY, BOOT, MGT.
- Binding: RING (job descriptors; rings 0 bulk record, 1 handshake, 2 boot, 3 management).
```
interface cry_job version 0.2 {
  // SEC 31 Section 4.2 owns the 64-byte job descriptor and 16-byte completion encoding. Common fields: op, domain_id,
  // ring (0 bulk, 1 handshake, 2 boot, 3 mgmt), flags (IN_PLACE, ...), key handles, BufChain in/out/aux.
  op aead_seal / aead_open(in Alg a, in KeyHandle k, in opaque<12> nonce, in BufChain aad, in BufChain in, in BufChain out)
     -> (Status st, out u32 len);                  // ST_INTEGRITY on tag failure; output zeroized
  op hash(in Alg a, in u32 hctx, in BufChain msg, in u8 ctx_op /*init|update|final|clone|abort|oneshot*/) -> (Status st, out u32 hctx_new, out opaque<64> digest);
  op hmac(in KeyHandle k, in BufChain msg) -> (Status st, out opaque<64> mac);
  op hkdf_extract(in KeyHandle salt_or_null, in KeyHandle ikm) -> (Status st, out KeyHandle prk);
  op hkdf_expand_label(in KeyHandle secret, in BufChain label_ctx, in u16 len, in u8 out_kind /*KEY|DERIVE_PUBLIC*/) -> (Status st, out KeyHandle k | out BufChain pub);
  op secret_concat(in KeyHandle a, in KeyHandle b) -> (Status st, out KeyHandle ab);   // hybrid: ML-KEM ss || X25519 ss (TLS EN-TLS-210)
  op ecdh_keygen(in Group g) -> (Status st, out KeyHandle priv, out BufChain pub);
  op ecdh_derive(in KeyHandle priv, in BufChain peer_pub) -> (Status st, out KeyHandle shared);
  op kem_keygen(in KemAlg a /*ML-KEM-768*/) -> (Status st, out KeyHandle dk, out BufChain ek /*1,184 B*/);
  op kem_encaps(in KemAlg a, in BufChain ek) -> (Status st, out BufChain ct /*1,088 B*/, out KeyHandle ss /*32 B*/);
  op kem_decaps(in KemAlg a, in KeyHandle dk, in BufChain ct) -> (Status st, out KeyHandle ss);   // implicit rejection per FIPS 203
  op sign  (in Alg a, in KeyHandle k, in BufChain digest_or_msg) -> (Status st, out BufChain sig);
  op verify(in Alg a /*ECDSA, RSA-PSS, RSA-PKCS1, Ed25519, ML-DSA-65, LMS*/, in BufChain pubkey, in BufChain digest_or_msg, in BufChain sig) -> (Status st);
  op wrap / unwrap(in KeyHandle kek, in KeyHandle k | in BufChain blob) -> (Status st, out BufChain blob | out KeyHandle k);
  op rng_get(in u16 nbytes) -> (Status st, out BufChain r);
  op selftest(in u8 which) -> (Status st);
  op caps() -> (bits<32> c);   // CAP_CHACHA, CAP_ED25519, CAP_MLKEM, CAP_MLDSA, CAP_LMS, CAP_APPROVED_MODE
}
```
- Sizes: variable-length public values use BufChain (replacing the v0.1 `opaque<133>`, `opaque<1024>`, `opaque<512>` limits):
  ML-KEM-768 ek 1,184 B, ct 1,088 B; ML-DSA-65 public key 1,952 B and signature 3,309 B; RSA up to 4096-bit. Secrets (ML-KEM
  dk 2,400 B, shared secrets, PRKs) exist only as KEY handles (EN-ARCH-013).
- Flow control: ring depth per priority; bulk ring MUST NOT starve handshake ring.
- Errors: `ST_INTEGRITY`, `ST_INVAL`, `ST_PERM` (key policy forbids usage), `ST_HW_ERR` (fault detected, output zeroized).
- Alignment: SEC (31) Section 4.2 IF-CE command descriptor and TLS (30) Section 15.3 IF-TLS-CE are this interface;
  SEC owns the descriptor encoding (EN-IFC-003).

#### IF-10 key_svc - key store service
- Owner: KEY (SEC sub-blocks KS + OTP). Consumers: TLS, BOOT, MGT. SEC (31) Section 6 IF-KS = this interface.
- Binding: FW_MSG (+ CSR for lifecycle status).
```
interface key_svc version 0.2 {
  op key_import (in KeyType t, in KeyPolicy p, in BufChain wrapped_or_public) -> (Status st, out KeyHandle k);
  op key_generate(in KeyType t, in KeyPolicy p) -> (Status st, out KeyHandle k, out BufChain pub);
  op key_destroy(in KeyHandle k) -> (Status st);
  op key_persist(in KeyHandle k, in u16 slot) -> (Status st);     // sealed to NVM via IF-24
  op trust_set_get(in u16 set_id) -> (Status st, out seq<CertRef, N>);
  op trust_anchor_add / remove (in u16 set_id, in BufChain cert) -> (Status st);  // MGT, authorized only
  op counter_read / counter_inc (in u8 id) -> (Status st, out u32 v);              // anti-rollback (BOOT)
  // Credential object store (SEC OI-SEC-14): certificates and chains, SNI sets, OCSP staples, CRLs; integrity per EN-SEC-037
  op obj_put   (in u8 kind, in u16 id, in BufChain data, in KeyPolicy p) -> (Status st);
  op obj_get   (in u8 kind, in u16 id) -> (Status st, out BufChain data);
  op obj_delete(in u8 kind, in u16 id) -> (Status st);
  op obj_list  (in u8 kind) -> (Status st, out seq<u16, N> ids);
}
```
- Slot classes: standard slots (symmetric and EC keys) and large slots of 2,432 B for ML-KEM-768 decapsulation keys, at least
  min(8, `N_TLS_SESSIONS`) + 1 large slots (one per concurrent handshake plus one spare; ARCH Section 7.6).
- Errors: `ST_PERM` (policy/lifecycle), `ST_LIMIT` (no slots), `ST_NOT_FOUND`.

#### IF-11 key_cry - secret plane
- Owner: KEY. Consumer: CRY. Binding: private HW_STREAM, not on the CSR bus, not visible to the control CPU or trace.
```
interface key_cry version 0.1 {
  op key_fetch(in KeyHandle k, in Usage u) -> (Status st, out SecretBeat material);  // into CRY key registers only
  post key_store(in SecretBeat material, in KeyPolicy p) -> KeyHandle;               // CRY-derived secrets into KEY
}
```
- **EN-IFC-025** [MUST] IF-11 MUST NOT be connected to IF-20 `trace` or any debug path except while test mode is
  active (which implies that the lifecycle state is `TEST`; ARCH EN-ARCH-014, EN-ARCH-020). In every later lifecycle
  state that connection MUST remain unavailable. This is not a non-security diagnostic (EN-ARCH-021).
- Errors: `ST_PERM` (usage not allowed), `ST_NOT_FOUND`.

#### IF-12 rng - random numbers
- Owner: CRY (SEC sub-blocks TRNG + DRBG). Consumers: NET (DHCP xid, DNS id/port, IPv6 IIDs), XPT (ISN, ephemeral
  ports), TLS (randoms), KEY, BOOT. SEC (31) Section 5.4 IF-RNG = this interface (OI-SEC-10: proposed MUST for
  ISN/ports/DNS IDs; ARCH agrees).
```
interface rng version 0.1 {
  op get(in u16 nbytes /*<=64*/) -> (Status st, out opaque<64> r) ctx any;   // class FW_FAST; ST_AGAIN if reseeding
                                                                            //   or, in test mode, if tm_seed has not been called
  // Test-mode operations. Require test mode active, which implies lifecycle TEST (EN-ARCH-014/020, EN-IFC-029).
  // Otherwise ST_PERM. Not ordinary diagnostics (EN-ARCH-021).
  op tm_seed  (in opaque<48> seed, in opaque<32> personalization) -> (Status st);  // instantiate DRBG; subsequent get() is deterministic
  op tm_reseed(in opaque<48> addin) -> (Status st);
  op tm_status() -> (Status st, out bool active, out bool tainted, out u32 generate_ctr);
}
```
- Flow control: one outstanding request per consumer; `ST_AGAIN` if entropy pool reseeding, or in test mode before `tm_seed`.
- Errors: `ST_HW_ERR` on health-test failure (also IF-19 FATAL); `ST_PERM` on any `tm_*` op, or on a use of a
  deterministic path, when test mode is not active.
- **EN-IFC-029** [MUST] IF-12 and IF-17 test-mode operations (`tm_seed`, `tm_reseed`, `tm_status`, `tm_scale`,
  `tm_warp`, `tm_freeze`), and IF-10 EPHEMERAL `key_import` for RFC 8448 replay, MUST succeed only while test mode
  is active, which implies that the lifecycle state is `TEST` (ARCH EN-ARCH-014, EN-ARCH-020). They MUST return
  `ST_PERM` otherwise, including in every lifecycle state after `TEST`. They MUST be present in every build
  (gating is not compile-time removal). They are not non-security diagnostics (EN-ARCH-021). Entry and exit of
  test mode follow the procedure defined in SEC (31); this file does not define that procedure. *Ref:* OI-ARCH-21
  resolved 2026-12-04 19:10 PT.

#### IF-13 hif_sce - host queue service
- Owner: HIF (spec/12-host-interface.md). Consumer: SCE.
- Binding: HW_STREAM (data steering), RING (command SQ entries to SCE firmware). CDC: `clk_pcie`/`clk_spi` ->
  `clk_core` inside HIF.
```
interface hif_sce version 0.2 {
  channel cmd    : HIF -> SCE stream HostCmd   { credits per-SQ; }           // socket commands from host SQs
  channel cpl    : SCE -> HIF post HostCpl     { credits per-CQ; }           // completions/events to host CQs
  channel tx_data: HIF -> SCE stream HostTxData{ credits per-socket; }       // host send data and command input buffers landed in PBM
  channel rx_data: SCE -> HIF stream HostRxData{ credits per-socket (host-posted RX buffers / SPI read window); }  // data and command outputs
  channel credit : HIF -> SCE event HostCredit coalesce;                     // TX grant ack, RX_WRITTEN, buffer freed
  event   q_state(u16 qid, QState s);                                        // created, destroyed, error (from REG config)
  type CmdRef     struct { u16 qid; u16 cmd_id; }                            // SQ id + CMD_ID of the SQE
  type HostCmd    struct { CmdRef ref; opaque<64> sqe; opaque<MAX_INLINE> inline_data; }
  type HostCpl    struct { u16 cq_id; opaque<32> cqe; }                      // consumer fills every CQE field except PHASE and SQ_HEAD
  type HostTxData struct { SockId s; BufChain data; bits<8> flags /*bit0 LAST*/; Endpoint dst_opt; CmdRef ref; u32 cmd_offset; }
  type HostRxData struct { SockId s; BufChain data; bits<8> flags; Endpoint src_opt; CmdRef ref; u32 cmd_offset; }
  type HostCredit struct { SockId s; u8 kind /*TX_GRANT_ACK|RX_WRITTEN|BUF_FREED*/; u32 bytes; CmdRef ref; }
}
```
- Instances: instance 0 HIF <-> SCE (socket I/O queues and socket opcodes of the admin queue); instance 1 HIF <-> REG/MGT
  (management opcode ranges of the admin queue, with completions and async events to host CQs). HIF steers each SQE by opcode
  range (REG 40 owns the ranges). Same channel set and types; `SockId` is unused on instance 1. Answers REG OI-REG-08, HIF
  OI-HIF-03 and SCE OI-SCE-01 (fields as SCE 43 Section 2.3, adopted).
- The L2 packet queues are not IF-13: they are separate HIF queues whose descriptors are laid out in REG (40) and PKT (44), and
  reach PSW over IF-25. A host packet queue and a socket queue never share an SQ/CQ.
- **EN-IFC-037** [MUST] HIF MUST post data for a command (`rx_data`) and report `credit(RX_WRITTEN)` before the consumer posts
  that command's CQE, and the consumer MUST NOT post the CQE earlier (REG data-before-CQE rule; SCE EN-SCE-001). *Ref:* REG 40; SCE 43. *Verify:* BLK (ordering assertion on IF-13).
- **EN-IFC-028** [MUST] IF-13 behavior toward SCE MUST be identical for the PCIe and SPI/QSPI transports (ARCH EN-ARCH-015): same
  channels, credits, ordering and `q_state` semantics. Transport-specific limits (queue count, ring depth, completion
  moderation) are parameters in HIF (12) and REG (40), not different interface versions.
- Command/completion formats are defined in REG (40) as host-visible layouts; HIF transports them opaquely
  (`HostCmd` = REG-defined entry + qid).
- Errors: host-bus errors (PCIe UR/CA/poisoned TLP, SPI CRC) -> HIF reports on IF-19 and aborts the affected
  queue with `q_state(error)`; malformed commands -> SCE completes with `ST_INVAL`.

#### IF-14 hif_reg - host register access
- Owner: REG (spec/40-register-map.md). Consumer: HIF (forwards host BAR/SPI register transactions).
```
interface hif_reg version 0.1 {
  op reg_read (in u32 addr, in bits<4> be) -> (Status st, out u32 data) ctx hw;
  op reg_write(in u32 addr, in bits<4> be, in u32 data) -> (Status st) ctx hw;
}
```
- Flow control: one outstanding access per host channel; max latency defined by REG (PCIe completion timeout bound).
- Errors: `ST_PERM` (locked/privileged), `ST_INVAL` (unmapped) -> HIF maps to UR / SPI error status.

#### IF-15 mgt_cmd - management commands
- Owner: MGT. Consumer: REG (mailbox).
```
interface mgt_cmd version 0.1 {
  op command(in u16 opcode, in opaque<MBX_MAX> payload) -> (Status st, out opaque<MBX_MAX> resp) ctx task;
  event async_event(u16 code, opaque<64> data);    // to REG event queue -> host IRQ via IF-23
}
```
- Opcode space and payloads are defined jointly: REG (40) owns encoding; MGT (42) owns semantics (OI-IFC-04).
- Flow control: one outstanding command per mailbox (REG defines mailbox count). Errors: `Status` + MGT range.

#### IF-16 buf - packet buffer service
- Owner: PBM (spec/13-platform.md). Consumers: MAC, PSW, HIF, NET, XPT, TLS, CRY, SCE, MGT.
```
interface buf version 0.2 {
  op alloc(in Pool p, in u32 len) -> (Status st, out BufChain b) ctx any;     // Pool: CTRL=0|RX_INGRESS=1|TX=2|SOCK=3|TLS_REC=4|REASM=5|PKT_RX=6|PKT_TX=7 (ARCH 7.2)
                                                                               // ST_NO_BUF if pool below reserve
  op ref  (in BufHandle h) -> (Status st) ctx any;
  op free (in BufChain b) -> (Status st) ctx any;
  op read / write(in BufHandle h, in u32 off, in u16 len, ...) ctx hw|any;    // data port (DMA, CPU window)
  op chain_append / split(in BufChain a, ...) -> (Status st, out BufChain r);
  op recharge(in BufChain b, in Pool from, in Pool to) -> (Status st) ctx any;  // move the charge, no copy (SOCK<->TLS_REC; OI-IFC-24)
  signal pressure[pool] : PBM -> MAC, HIF, XPT;                               // low-watermark (pause, window clamp)
}
```
- Flow control: per-port arbitration with guaranteed bandwidth for MAC RX and TX; pools with reserves (ARCH 7.2).
- Observability: per-owner and per-pool occupancy counters and buffer snapshots via IF-18 (ARCH EN-ARCH-012); SOCK
  reservations per socket (ARCH EN-ARCH-019) are requested by XPT with an `alloc`-time quota handle. Those counters
  and snapshots are non-security diagnostics: they are available in every lifecycle state through MGT and are not
  gated by test mode, provided they do not expose key material or TLS plaintext (EN-ARCH-021).
- Errors: `ST_NO_BUF`, `ST_NOT_FOUND` (stale handle), `ST_POISON` (uncorrectable ECC; buffer marked err), `ST_PERM` (pool
  access-control violation; also reported on IF-19).
- **EN-IFC-034** [MUST] PBM MUST enforce a per-requester pool access list in hardware: host-path requesters (HIF packet-queue
  DMA and the host side of PSW) MAY allocate, read and write only PKT_RX and PKT_TX, and no device-path requester MAY read
  PKT_RX or PKT_TX cells, except PSW reading PKT_TX for transmission. `recharge` MUST NOT move cells into or out of PKT_RX or
  PKT_TX. *Ref:* ARCH EN-ARCH-036; SEC EN-SEC-210, EN-SEC-212. *Verify:* BLK (IF-16 access monitor; illegal-access injection).

#### IF-17 tmr - timer service
- Owner: PLT. Consumers: NET, XPT, TLS, SCE, MGT, link module (`TMR_LNK`). The monotonic `now()` / `time_ns` value is also the source for the RX/TX timestamp hooks (EN-ARCH-045).
```
interface tmr version 0.2 {
  op arm   (in u32 expiry_us, in u32 cookie) -> (Status st, out TimerId t) ctx any;      // class FW_FAST
  op cancel(in TimerId t) -> (Status st) ctx any;                 // ST_NOT_FOUND if already fired
  channel expire : PLT -> consumer event Expire { TimerId t; u32 cookie; } ;
  op now() -> (u64 us) ctx any;                                  // monotonic
  op utc_now() -> (Status st, out u64 utc_s, out bool trusted, out u8 source) ctx any;   // wall clock (TLS cert validity)
  op utc_set(in u64 utc_s, in u8 source) -> (Status st);         // MGT (host-set, default); CFG privilege. Clients of FEAT_SNTP/NTS/ROUGHTIME only if built and enabled
  // source: 0 HOST, 1 HOST_NTS_VERIFIED, 2 SNTP (FEAT_SNTP), 3 NTS (FEAT_NTS), 4 ROUGHTIME (FEAT_ROUGHTIME), 0xFF NONE
  // Test-mode operations. Require test mode active (implies lifecycle TEST). Otherwise ST_PERM (EN-IFC-029).
  op tm_scale (in u16 num, in u16 den) -> (Status st);           // now() and timer expiry run at num/den of real time; 1/1 = real
                                                                 // num,den >= 1; num/den MUST be in [1/1000, 1000/1]
  op tm_warp  (in u64 advance_us) -> (Status st);                // advance monotonic time by advance_us; due timers expire now
  op tm_freeze(in bool frozen) -> (Status st);                   // freeze or unfreeze monotonic time (expire queue held while frozen)
}
```
- Resolution is owner-defined (baseline 10 us granularity for TCP). Capacity is the derived `TMR_CAP` (EN-IFC-030), the sum of per-consumer budgets
  published in ARCH Section 7.5 (EN-ARCH-023): XPT `3 x (N_SOCKETS + N_INT_CONN) + 4` (TCP EN-TCP-420), NET `L3.TMR_MAX` = `16 + 4 x L3.LIF_MAX` (L3 EN-L3-027),
  TLS `2 x N_TLS_SESSIONS + 4` (0 when `N_TLS_SESSIONS` = 0), SCE 4, MGT 8, LNK `2 x N_LINKS`, plus 4 slack. At the defaults (8/4) this is 102 timers; at 64/32 it is 326;
  at 1024/256 it is 3,654 and at the range maximum 1024/1024 (`N_TLS_SESSIONS` = `N_SOCKETS`) it is 5,190. PLT implements the value rounded up to 16 (112 at 8/4, 336 at 64/32; MEM 13), which meets the >= requirement. Consumers multiplex per-object deadlines onto their budget (an expiry-ordered list behind one timer is the
  intended technique); `expiry_us` is `u32`, so deadlines beyond about 71.6 minutes re-arm.
- Scale bound 1000x: a 60 s TIME-WAIT becomes 60 ms of wall-clock, which is enough for soak-style protocol tests without
  an unbounded time base (Architect default). `utc_now` is not warped unless MGT also advances wall clock; certificate
  tests that need wall-clock control use `utc_set`.
- Errors: `ST_LIMIT` (no timers); `ST_PERM` on `tm_*` when test mode is not active; `ST_INVAL` if `tm_scale` is out of
  range; `utc_now` returns `trusted=false` until set. Covers TLS (30) IF-TLS-TIME and SEC (31) IF-TIME; trusted time is
  host-set via MGT; on-device SNTP, NTS and Roughtime are MAY (OI-IFC-10 resolved, 2026-12-04).
- **EN-IFC-035** [MUST] `utc_now` MUST return `trusted=false` and source 0xFF until a valid `utc_set`. `utc_set` MUST fail with
  `ST_INVAL` for a time below the time floor `T_floor` (never below the firmware build time) or above `T_floor` + `TIME_HORIZON_S`
  (20 years), and with `ST_PERM` for a source not enabled in `TIME_SOURCES` (default 0x03: HOST and HOST_NTS_VERIFIED) or a
  caller without CFG privilege. *Ref:* SEC EN-SEC-028, EN-SEC-150..158 (OI-SEC-15). *Verify:* T (per-source and floor tests).
- **EN-IFC-030** [MUST] PLT MUST provide at least `TMR_CAP` concurrently armed IF-17 timers, where `TMR_CAP` is computed for the build as defined in
  ARCH EN-ARCH-023 (`TMR_XPT` + `TMR_NET` + `TMR_TLS` + `TMR_SCE` + `TMR_MGT` + `TMR_LNK` + `TMR_SPARE`); PLT MAY round the capacity up. `arm` beyond the
  capacity MUST return `ST_LIMIT` and PLT MUST report it on IF-19. Each consumer MUST NOT hold more armed timers than its budget, so `ST_LIMIT` is a
  defect, not a runtime condition, and the IF-17 monitor MUST record the per-consumer maximum. A fixed timer count MUST NOT be used as a requirement.
  *Ref:* ARCH EN-ARCH-023; TCP EN-TCP-420; L3 EN-L3-027; OI-IFC-21. *Verify:* BLK: IF-17 monitor during VER ST-03 stress at the default and at the largest supported build; per-consumer maximum <= budget, total <= `TMR_CAP`, no `ST_LIMIT`.

#### IF-18 cfg - internal CSR bus
- Owner: PLT. Masters: REG (host path), MGT (firmware). Slaves: every block.
- Binding: CSR; 32-bit, little-endian; each block gets a CSR window; addresses and fields defined in REG (40).
- Errors: slave error response (unmapped/locked) -> `ST_INVAL`/`ST_PERM`; bus timeout -> `ST_HW_ERR` + IF-19.

#### IF-19 evt - error and event reporting
- Owner: MGT. Producers: every block, including PSW (egress-filter and steering drops, rate-limited) and the link module.
```
interface evt version 0.1 {
  channel report : <any block> -> MGT event EvtRecord coalesce-by(code);
  signal fatal   : <any block> -> MGT, PLT;
  type EvtRecord struct { u8 block; u8 severity /*INFO,WARN,ERROR,FATAL*/; u16 code; u16 if_id; u16 rsvd;
                          u32 ctx /*conn/sess/sock id*/; u64 timestamp; }
}
```
- Flow control: bounded per-block queue; on overflow the block increments a dropped-events counter (CSR) and
  MUST still assert `fatal` for FATAL events.

#### IF-20 trace - debug and transaction trace
- Owner: MGT. Producers: every block (transaction taps). Consumers: on-chip trace buffer, X-07 trace port, VER.
- Stream of `TraceRecord {block, if_id, channel, kind, handle, len, timestamp}`; lossy by design (counts losses).
- **EN-IFC-026** [MUST] IF-20 transaction trace MUST NOT carry payload bytes of TLS plaintext or keys, in any
  lifecycle state. Subject to that constraint, IF-20 is a non-security diagnostic: it MUST be available in every
  lifecycle state through MGT and MUST NOT be gated by test mode (EN-ARCH-021). IF-11 remains excluded except
  while test mode is active (EN-IFC-025).

#### IF-21 crp - clocks, reset, power
- Owner: PLT. Consumers: all blocks.
- WIRE: per-domain clocks, `rst_n` per reset domain (ARCH 8.2), `clk_en`/power requests, and `quiesce_req`/`quiesce_ack`
  handshake used before reset/power-down so blocks reach the idle state (EN-IFC-021).

#### IF-22 boot - boot and firmware update
- Owner: BOOT. Consumers: PLT (boot sequencing), MGT (update orchestration).
```
interface boot version 0.2 {
  signal fw_release : BOOT -> PLT;                       // CPU may run authenticated firmware
  op image_stage   (in u8 slot, in u32 off, in BufChain data) -> (Status st);     // MGT
  op image_commit  (in u8 slot) -> (Status st);          // verify + set next boot
  op measurement   () -> (Status st, out opaque<64> m);
  op lifecycle     () -> (Status st, out u8 state);      // 0 RAW, 1 TEST, 2 PROVISIONING, 3 SECURED, 4 RMA, 5 DECOMMISSIONED (REG SEC_STATUS.LIFECYCLE; IF-28)
}
```
- Errors: `ST_AUTH_FAIL` (signature), `ST_PERM` (rollback), `ST_HW_ERR`.

#### IF-23 hif_irq - host notification
- Owner: HIF. Producers: SCE (CQ events), MGT (async events, fatal, link events), REG (mailbox done), HIF packet queues
  (per-queue RX/TX completion vectors with moderation by time and frame count, `FEAT_L2PT`; ARCH EN-ARCH-031).
- `post notify(u16 vector, u8 cause)`; HIF applies moderation and maps to MSI-X (PCIe) or the IRQ pin + cause
  register (SPI). Errors: none returned; vector out of range -> IF-19.

#### IF-26 cpu_irq - internal interrupts to the control CPU
- Owner: PLT. Producers: any RTL block whose firmware consumer needs notification (PHY `phy_irq`, MAC, HIF, PBM
  pressure, CRY/KEY completion, RING doorbells toward firmware). Consumer: firmware on the control CPU.
- WIRE level-sensitive request per source, a per-block W1C cause register in the block's CSR window, and a PLT
  interrupt controller with mask/priority.
- **EN-IFC-027** [MUST] Internal device events destined for firmware MUST use IF-26, not IF-23; IF-23 is reserved for
  notifications to the host. MGT decides whether an internal event is forwarded to the host (via IF-15 `async_event` /
  IF-23).

#### IF-27 i2c - generic I2C master
- Owner: PLT. Consumer: MGT (SFP/SFP+ EEPROM 0xA0/0xA2 and DDM, board sensors). `op xfer(in u8 bus, in u8 addr7,
  in opaque<64> wr, in u8 rd_len) -> (Status st, out opaque<64> rd)`. Errors: `ST_TIMEOUT` (NACK/stuck bus),
  `ST_BUSY`. Resolves PHY OI-PHY-05 as proposed by PHY (PLT generic I2C, MGT owns SFP policy).

#### IF-24 nvm - non-volatile storage
- Owner: PLT. Consumers: BOOT, KEY, MGT.
- `op read/write/erase(in u8 partition, in u32 off, in u32 len, ...) -> Status`; partition access control enforced
  by PLT per consumer (KEY sealed area, BOOT images, MGT config). Errors: `ST_PERM`, `ST_HW_ERR`, `ST_BUSY`.

#### IF-25 l2pt - host packet path (PSW <-> HIF)
- Owner: PSW (Hardware Engineer; detailed in spec/11-mac.md Section 12.2, adopted here). Consumer: HIF (Hardware Engineer,
  spec/12-host-interface.md). Present with `FEAT_L2PT` (PCIe; SPI/QSPI with `FEAT_PKT_SPI`).
- Binding: HW_STREAM (rx, tx, tx_done); clock `clk_core`. Host rings and host-visible descriptors are HIF-internal and laid out
  in REG (40); IF-25 carries only internal descriptors that HIF has copied in and validated (SEC EN-SEC-222..226).
```
interface l2pt version 0.2 {
  channel rx      : PSW -> HIF stream PktRxDesc { credits ready; }                 // frames steered to the host, and host copies
  channel tx      : HIF -> PSW stream PktTxDesc { credits per-queue (N_PKT_TXQ); error PktTxDone.status; }
  channel tx_done : PSW -> HIF event PktTxDone;                                    // exactly one per accepted PktTxDesc, in order per queue
  type PktRxDesc struct { BufRef data /*PKT_RX cells*/; u8 queue; u8 steer_rule; u16 vlan_tci; bits<8> status; u8 l3_offset;
                          u8 lro_segs; u8 link_id; u32 rss_hash; u64 timestamp /*xMII-boundary hook, EN-ARCH-045*/; }   // 40 B, MAC 11 Section 12.2
  type PktTxDesc struct { BufRef data /*PKT_TX cells*/; u8 queue; bits<8> flags /*vlan_ins, want_ts, csum_offload[2], tso*/;
                          u8 l3_offset; u8 pcp; u16 vlan_tci; u16 mss; u32 cookie; u8 link_id; }  // 32 B
  type PktTxDone struct { u32 cookie; u8 status; u8 queue; u16 drop_code; u64 timestamp /*xMII-boundary hook, EN-ARCH-045*/; }
}
```
- Changes from the MAC 11 draft: the owner block is PSW (the MAC 11 Section 12 sub-block above IF-29); `link_id` uses a
  reserved byte of each descriptor (0 while `N_LINKS` = 1); host copies of frames for both paths are separate PKT_RX cells
  (ARCH D-15), so `from_stack` = 1 marks only frames returned by NET (IF-30 `to_host`).
- Flow control: RX - when HIF has no posted host buffer or PKT_RX is exhausted, PSW drops and counts (ARCH 7.4); it never
  back-pressures the link or the device path, and never pauses unless `MAC_FC_CFG.PKT_PAUSE` = 1. TX - per-queue credits.
- Errors: `PktTxDone.status` and `drop_code` (egress filter and descriptor reasons, MAC 11 Section 12.7); RX status bits.
- **EN-IFC-031** [MUST] [FEAT_PKT_SPI] IF-25 MUST behave identically over PCIe and SPI/QSPI (`FEAT_PKT_SPI`) apart from queue counts and
  moderation parameters, as EN-IFC-028 requires for IF-13. *Ref:* ARCH EN-ARCH-015, EN-ARCH-030. *Verify:* BLK (same IF-25 sequences on both HIF front-ends).

#### IF-28 sec_ctl - security control signals
- Owner: SEC/BOOT (SCTL; Security Engineer, spec/31-security.md Section 1.2, EN-SEC-130). Consumers: CRY, KEY, BOOT, PLT, MGT,
  HIF; PSW and HIF host-path logic read status only.
- Binding: WIRE, sticky after reset release, glitch-protected as SEC defines.
```
interface sec_ctl version 0.1 {
  signal lifecycle[2:0];          // same encoding as IF-22 lifecycle() and REG SEC_STATUS.LIFECYCLE
  signal test_mode_en, debug_en, boot_complete, owner_state[1:0], tamper_alarm, sec_fault;
  signal zeroize_req : SCTL -> CRY, KEY;   signal zeroize_ack : CRY, KEY -> SCTL;
}
```
- Errors: none on the interface; inconsistent or glitched values are SEC faults (`sec_fault`, IF-19 FATAL).

#### IF-29 lai - Link Abstraction Interface
- Owner: link module (v1: the Ethernet link module, MAC core + PHY; Hardware Engineer, spec/11-mac.md). Consumers: PSW (data
  plane, events), MGT (control ops, events). NET receives link events and capabilities forwarded by PSW on IF-30.
- Binding: HW_STREAM (frames), CSR + FW_MSG (control ops, events). One instance per `link_id` (ARCH EN-ARCH-028).
```
interface lai version 0.1 {
  channel rx      : LINK -> PSW stream LaiRx { credits ready; error LaiRx.status; }
  channel tx      : PSW -> LINK stream LaiTx { credits per-class (ctrl, data); error lai_tx_done.status; }
  channel lai_tx_done : LINK -> PSW event LaiTxDone coalesce;
  event link_event(u8 link_id, LinkEvt e);      // UP, DOWN, SPEED_DUPLEX, MTU_CHANGE, ASSOCIATED, DISASSOCIATED, ROAM_START, ROAM_DONE, SIGNAL
  event ps_state(u8 link_id, u8 state);         // AWAKE, DOZE, LPI; frames held while dozing
  op link_caps(in u8 link_id) -> (Status st, out LinkCaps c);
  op link_cfg (in u8 link_id, in LinkCfg cfg) -> (Status st);                     // enable, MTU, ucast address list, mcast filter, promisc
  op ps_hint  (in u8 link_id, in u8 hint) -> (Status st);                         // TRAFFIC_PENDING, IDLE
  op sec_bind (in u8 link_id, in KeyHandle k, in u8 role) -> (Status st);          // FEAT_WIFI only; key bytes via IF-32, never here
  type LaiRx struct { u8 link_id; BufChain frame /*Ethernet II from DA, no FCS*/; u16 vlan_tci; u8 dst_class; bits<8> status /*fcs_ok, vlan_present, l3_csum[2], l4_csum[2]*/; u8 l3_offset; u64 timestamp /*xMII-boundary hook, EN-ARCH-045*/; }
  type LaiTx struct { u8 link_id; BufChain frame; u16 vlan_tci; bits<8> flags /*bit0 vlan_ins, bit1 want_done, [3:2] csum_offload, bit4 want_ts (EN-ARCH-045)*/; u8 class; u32 cookie; }
  type LinkCaps struct { u8 link_type /*0 Ethernet, 1 IEEE 802.11*/; u32 speeds; u16 max_mtu; u8 n_ucast_addr; u16 mcast_filter;
                         bits<32> flags /*vlan, rx_csum, tx_csum, eee, pfc, ps modes, assoc*/; bits<32> sec_suites; }
}
```
- Flow control: RX - PSW keeps `ready` at line rate; otherwise the link module drops at its RX drop point and counts. TX -
  credits per class; the `ctrl` class is never starved by `data`.
- Errors: RX status; `LaiTxDone.status` (link down, underrun, `ST_HW_ERR`); `ST_UNSUPP` for a capability the link lacks.
- **EN-IFC-032** [MUST] IF-29 MUST carry only Ethernet II frames (DA, SA, EtherType, payload; no FCS; at most one 802.1Q tag,
  as `vlan_tci`) and link-type-independent metadata. A consumer MUST NOT depend on a capability that `link_caps` does not
  report: when RX checksum status is absent it computes, and when `n_ucast_addr` < 2 the packet path is usable only if `FEAT_SHARED_MAC` is built and SHARED mode is enabled (otherwise the device stack alone uses the link). No secret
  key byte MUST cross IF-29. *Ref:* ARCH EN-ARCH-027, EN-ARCH-029. *Verify:* BLK (LAI BFM with a reduced-capability link).

#### IF-30 pkt_net - device-stack frame service (replaces IF-03)
- Owner: PSW (Hardware Engineer, spec/11-mac.md). Consumer: NET (Protocol Stack Engineer, spec/20-network-layer.md).
- Binding: HW_STREAM (fast path); RING for NET slow-path control ops; both `clk_core`.
```
interface pkt_net version 0.1 {
  channel rx : PSW -> NET stream RxFrameDesc { credits ready; error RxFrameDesc.status; }
  channel tx : NET -> PSW stream TxFrameDesc { credits per-queue (N_TXQ, baseline 2: data, ctrl); error tx_done.status; }
  channel tx_done : PSW -> NET event TxDone coalesce;          // only if TxFrameDesc.want_done
  channel to_host : NET -> PSW stream HostDeliverDesc;         // FEAT_SHARED_MAC only: physical copies of the original fragments of datagrams for host ports, never reassembled data (EN-MAC-290, SEC; MAC 11 Section 12.5)
  event link_event(u8 link_id, LinkEvt e);                     // forwarded from IF-29 (NET restarts DAD/RS/DHCP, EN-L3-005)
  op filter_set(in FilterEntry e) -> (Status st);              // device-path unicast/multicast membership; NET refcounts (EN-L3-004)
  op filter_clr(in FilterEntry e) -> (Status st);
  op link_info (in u8 link_id) -> (Status st, out LinkCaps c, out u16 mtu);
  type RxFrameDesc struct { BufChain data; u16 len; u16 vlan_tci; u8 link_id; u8 lif; u16 ethertype; u8 dst_class; // UNICAST_OURS|BCAST|MCAST|OTHER
                            u8 src_mac[6]; bits<8> status; u8 l3_offset; u64 timestamp /*xMII-boundary hook, EN-ARCH-045*/; }
  type TxFrameDesc struct { BufChain data; u16 len; u8 link_id; u8 lif; u8 dst_mac[6]; u16 ethertype; u8 pcp;
                            bits<8> flags /*bit0 vlan_ins, bit1 want_done, bit4 want_ts (EN-ARCH-045)*/; u8 txq; u32 cookie; }
  type HostDeliverDesc struct { BufRef data; u8 link_id; u8 lif; u16 vlan_tci; u8 src_mac[6]; u8 dst_mac[6]; u16 ethertype; u8 queue_hint; }
}
```
- Same semantics as the retired IF-03 (flow control, errors, OI-IFC-09 checksum split, alignment with L3 20 Section 3.1-3.2),
  plus `link_id` and `to_host`. `to_host` is bounded to `MAC_TOHOST_MAX` (4) outstanding descriptors.

#### IF-31 steer - steering, identity and arbitration configuration
- Owner: PSW (Hardware Engineer, MAC 11 Section 12; OI-ARCH-29 resolved). Writers: NET (device addresses, multicast, internal-client flows), XPT (device endpoint
  flows in SHARED mode, only when `FEAT_SHARED_MAC` is built and enabled), MGT (policy, `L2_ADMIN` only: mode, `MAC_host`, allowance flags, ethertype deny list, promiscuous,
  weights, host port bindings from the host driver). `policy_set` SHARED and miss-action statuses are EN-IFC-033.
- Binding: CSR (MAC 11 `MAC_STEER_*`, `MAC_PKT_*`, `MAC_DEV_IP4/IP6`) + FW_MSG.
```
interface steer version 0.1 {
  op entry_set (in u8 link_id, in SteerEntry e, in u8 writer) -> (Status st, out u16 idx);   // MAC 11 Section 12.3 entry format
  op entry_clr (in u16 idx, in u8 writer) -> (Status st);
  op dev_addr_set(in u8 link_id, in IpAddr a, in bool add) -> (Status st);                   // anti-spoof and ARP/ND target classification
  op policy_set(in u8 link_id, in SteerPolicy p) -> (Status st);                            // MGT, L2_ADMIN only
  op commit    (in u8 link_id) -> (Status st);                                              // atomic bank swap (EN-MAC-286)
}
```
- Errors: `ST_PERM` (writer outside its entries, or not `L2_ADMIN` for `policy_set`, or `L2_LOCK` set), `ST_LIMIT` (`N_STEER`
  full), `ST_INVAL` (weights giving the device stack < 25%, EN-SEC-220).
- **EN-IFC-033** [MUST] PSW MUST tag each IF-31 entry with its writer and MUST refuse a write or clear of another writer's
  entry, and `policy_set` from any writer except MGT acting for an `L2_ADMIN` command. A `policy_set` that selects SHARED MUST return `ST_UNSUPP` if `FEAT_SHARED_MAC` is off, `ST_PERM` if `L2_LOCK` is set, and `ST_BUSY` if the link is up. SHARED-mode flow entries and the SHARED
  ARP/ND and identity rules of EN-ARCH-033 MUST be accepted only when `FEAT_SHARED_MAC` is built and SHARED mode is enabled;
  otherwise those operations return `ST_UNSUPP`. In SHARED mode the miss action MUST be DROP; a request that sets TO_HOST (or any action other than DROP) as the miss action MUST be refused with `ST_INVAL`. *Ref:* SEC EN-SEC-217, EN-SEC-240; ARCH EN-ARCH-032, EN-ARCH-033; Project Lead, 2026-12-04 19:59 PT. *Verify:* T (negative tests, SEC EN-SEC-229; tag-off refusal; miss-action rejection).

#### IF-32 key_lnk - link secret plane (reserved)
- Reserved for `FEAT_WIFI` (ARCH Section 13). Owner: KEY (Security Engineer). Consumer: a link module. Private HW_STREAM with the
  rules of IF-11 (EN-IFC-025 applies). Not implemented in v1.

### 4.3 Mapping of provisional interface names in sibling drafts

Sibling drafts written before IFC landed used provisional names. Owners SHOULD rename to the IF IDs below in their
next revision; until then this table is authoritative for traceability (VER OI-VER-01/02, L3 OI-L3-02,
TLS OI-TLS-10, SEC OI-SEC-09).

| Provisional name (file) | IFC ID(s) |
|---|---|
| `mac_rx`, `mac_tx`, `mac_filter_add/del`, `mac_link_event` (L3 20 §3.1-3.2); IF-MAC-L3 (VER); IF-03 (retired) | IF-30 (NET side); IF-29 (link side) |
| PktRxDesc / PktTxDesc / `l2pt` (MAC 11 §12.2, HIF 12) | IF-25 |
| IF-03 `to_host`, `HostDeliverDesc` (MAC 11 §12.2) | IF-30 `to_host` |
| `MAC_STEER_*`, `MAC_PKT_*` programming (MAC 11 §12.3) | IF-31 |
| SCTL signals (SEC 31 §1.2) | IF-28 |
| `l3_send`, `l3_route_query`, `l3_deliver`, `l3_ctl_notify`, `l3_addr_event` (L3 §3.3); IF-L3-L4 (VER) | IF-04 |
| `dns_query`, `dns_cancel`, `dns_result` (L3 §3.4); IF-L3-RES (VER) | IF-05 |
| L3 configuration objects to MGT (L3 §3.4) | IF-06 (functional), IF-18 (counters) |
| IF-TLS-TCP (TLS 30 §15.1); TSI `tsi_*` and UDI `udp_*` (TCP 21 §3.2-3.4); IF-TCP-TLS (VER) | IF-07 |
| IF-SOCK-TLS (TLS §15.2) | IF-08 |
| IF-FW-STACK (VER) | IF-07 + IF-08 (SCE-facing), IF-13 |
| PHY `phy_irq` to "IF-23 hif_irq / MGT" (PHY 10 §2-3.3) | IF-26 `cpu_irq` (IF-23 is host-only, EN-IFC-027) |
| IF-TLS-CE (TLS §15.3), IF-CE (SEC 31 §4.2); IF-TLS-SEC (VER) | IF-09 (+ IF-10, IF-12) |
| IF-TLS-KS (TLS), IF-KS (SEC §6); IF-SEC-KS (VER) | IF-10; KS->CE/PKA key bus (SEC §1) = IF-11 |
| IF-TLS-RNG (TLS), IF-RNG (SEC §5.4) | IF-12 |
| IF-TLS-TIME (TLS §15.4), IF-TIME (SEC §5.6) | IF-17 (`utc_now`/`utc_set`) |
| IF-TLS-MGT (TLS §15.4); IF-MGT-TEL (VER) | IF-19 (events), IF-18 (counters) |
| IF-PHY-MAC (VER) | IF-01 |
| IF-PHY-MDIO (VER) | IF-02 |
| IF-MAC-BM, IF-HIF-BM, IF-TCP-BM, IF-TCP/TLS-BM (VER) | IF-16 |
| IF-HIF-HOST (VER) | X-02 (external; ARCH 3.3) |
| IF-HIF-Q (VER) | IF-13 |
| IF-REG-FW (VER) | IF-14 (host register path) + IF-15 (mailbox to MGT) |
| IF-CLK-RST (VER) | IF-21 |
| IF-DBG (VER) | IF-20 (+ X-07) |

---

## 5. Interfaces by owner role

| Role | Provides (owns) | Consumes |
|---|---|---|
| Hardware Engineer (PHY, MAC/link module, PSW, HIF, PBM, PLT) | IF-01, IF-02, IF-13, IF-16, IF-17, IF-18, IF-21, IF-23, IF-24, IF-25, IF-26, IF-27, IF-29, IF-30, IF-31 | IF-01 (MAC), IF-02 (link-management service), IF-25 (HIF), IF-28, IF-29 (PSW), IF-14 (HIF requests REG), IF-16 (MAC, HIF), IF-18, IF-19 (report), IF-20 (taps), IF-21, IF-22 (PLT) |
| Protocol Stack Engineer (NET, XPT) | IF-04, IF-05, IF-06, IF-07 | IF-30, IF-31 (writer), IF-04 (XPT side), IF-07 (NET's DHCP/DNS clients), IF-12, IF-16, IF-17, IF-18, IF-19, IF-20, IF-21 |
| Security Engineer (TLS, CRY, KEY, BOOT) | IF-08, IF-09, IF-10, IF-11, IF-12, IF-22, IF-28, (IF-32 reserved) | IF-07, IF-09, IF-10, IF-11, IF-12, IF-16, IF-17, IF-18, IF-19, IF-20, IF-21, IF-24 |
| Host SW Interface Engineer (SCE, REG, MGT) | IF-14, IF-15, IF-19, IF-20 | IF-02, IF-05, IF-06, IF-07, IF-08, IF-09 (MGT), IF-10, IF-13, IF-16, IF-17, IF-18, IF-21, IF-22, IF-23, IF-24, IF-26, IF-27, IF-28, IF-29 (MGT control), IF-31 (MGT policy) |
| Verification Engineer | none | All, passively (EN-IFC-023); IF-20 trace; test-mode controls on IF-12 and IF-17 |
| Systems Architect | Catalog and conventions (this file); no runtime interface | - |

---

## 6. Open issues

Status values: **RESOLVED** (ruled by Project Lead or Scott, dated), **Architect default** (decision delegated to the Systems Architect by the Project Lead, 2026-12-04), **OPEN**.

| ID | Status | Issue | Ruling / default and rationale | Needs |
|---|---|---|---|---|
| OI-IFC-01 | Architect default | The lower-layer-owns rule (Section 3.2) makes MAC own both directions of IF-03 (now IF-29 and IF-30) and HIF own IF-13. | Keep the rule (ARCH D-05). Rationale: one deterministic owner per interface, and the lower layer is the service provider whose limits define the contract. | Module owners object via their Open issues |
| OI-IFC-02 | RESOLVED (Project Lead, 2026-12-04) | Firmware runtime has no owning module. | Control CPU and firmware platform, including runtime, task model and FW_MSG transport, are in MEM (13), Hardware Engineer. Section 3.8 states interface-level requirements only. | Hardware Engineer |
| OI-IFC-03 | Architect default | Status codes (Section 3.5) vs host errno. | API (41) / SCE (43) define the mapping; the IFC set is the internal set and is reserved 0-127 (EN-IFC-015). Rationale: the host-visible error surface belongs to the socket API owner. | Host SW Interface Engineer |
| OI-IFC-04 | Architect default | IF-15 command encoding (REG) vs semantics (MGT) in one role. | REG owns encoding, MGT owns semantics. Rationale: both are the same role, which avoids a cross-role dependency. | Host SW Interface Engineer |
| OI-IFC-05 | RESOLVED (Project Lead, 2026-12-04; accepted by Protocol Stack and Security Engineers, TCP 21 v0.4 and TLS 30 v0.2) | RX model at the TCP/TLS boundary. | Pull on IF-07 (event, `recv`, `recv_done`), push on IF-08 (`data_rx` with `rx_credit`). Residuals are OI-IFC-23 (LOWAT, partial send) and OI-IFC-24 (PBM re-charge). | none |
| OI-IFC-06 | Architect default | Numeric limits (credits, `N_TXQ`, timer granularity, `N_DNS_OUTSTANDING`, `TX_HEADROOM`) are placeholders. | Values as stated in each entry; owning modules replace them in their files. Timers: capacity is the derived `TMR_CAP` (EN-IFC-030, ARCH EN-ARCH-023), not a fixed multiple of `N_SOCKETS`. `TX_HEADROOM` 128 B inside a 256 B cell. | Owning modules |
| OI-IFC-07 | RESOLVED (Scott, PDL-3; overturns the 19:14 PT out-of-v1 ruling) | IF-25 raw L2 pass-through. | In v1: IF-25 `l2pt` active (PSW <-> HIF), with IF-29..IF-31 (ARCH OI-ARCH-09). | none |
| OI-IFC-08 | Architect default | CRY or KEY owns derived TLS traffic keys. | Derived keys live in KEY and move to CRY via IF-11 `key_store`; IF-09 `hkdf` returns a `KeyHandle`. Rationale: keeps all secrets under one policy and one zeroization path. | Security Engineer |
| OI-IFC-09 | Architect default | MAC RX buffer start and checksum offload split (L3 OI-L3-04). | RX buffer starts at the L2 header as received (VLAN tag stripped into `vlan_tci`, FCS removed); `l3_offset` gives the L3 start. MAC reports IPv4 header and TCP/UDP checksum status (`l3_csum_status`, `l4_csum_status`: none/ok/bad) for unfragmented frames; NET MUST compute when status is `none`. On TX, MAC inserts the IPv4 header and L4 checksum when `csum_offload` is set. Rationale: MAC sees the whole frame, NET stays correct without offload. | Hardware Engineer, Protocol Stack Engineer |
| OI-IFC-10 | RESOLVED (Project Lead, 2026-12-04) | Trusted wall-clock time. | Host-set via MGT (IF-17 `utc_set`); on-device SNTP is a MAY, default disabled. Same as OI-ARCH-15. | none |
| OI-IFC-11 | RESOLVED (Security Engineer confirmed, SEC 31 v0.2) | SEC (31) finer sub-blocks. | CRY = CE + PKA + TRNG + DRBG, KEY = KS + OTP, BOOT = SROM + SCTL; interfaces among sub-blocks are SEC-internal except IF-11 and IF-28. | none |
| OI-IFC-12 | Architect default | PHY (10) routes `phy_irq` through IF-23. | IF-26 `cpu_irq` carries internal events to firmware; IF-23 is host-only (EN-IFC-027). Rationale: keeps the host notification path free of internal sources. | Hardware Engineer to re-point `phy_irq` |
| OI-IFC-13 | OPEN | Common RTL conventions (HW-CONV) placed in MEM (13) Section 3.1 by the Hardware Engineer. | IFC states the HW_STREAM contract (Section 3.3); MEM 13 gives RTL detail and MUST NOT contradict it. | Hardware Engineer |
| OI-IFC-14 | Architect default | IF-08 `connect`/`listen`/`accept` ops: TLS opens the XPT connection itself. | TLS opens it with `owner = TLS` (TCP 21 Section 3.3), rather than SCE opening it and attaching TLS. Rationale: one consumer per connection from creation, no event race. | Security Engineer, Host SW Interface Engineer |
| OI-IFC-15 | Architect default | Whether IF-13 differs per transport (new, from ARCH EN-ARCH-015). | No: one IF-13 for PCIe and SPI/QSPI (EN-IFC-028). | Hardware Engineer |
| OI-IFC-16 | Architect default | Default `op` latencies were placeholders (VER asked for numbers or a TBD+OI). | The seven classes and numbers in EN-IFC-017 (v0.7). Basis is in that table. Owners may tighten, not loosen, without an IFC change. | Owning modules |
| OI-IFC-17 | Architect default (answers VER OI-VER-03 / TF-IFC-02) | EN-IFC-023 said owners SHOULD define assertion properties. | Changed to MUST in v0.7: the owner defines them or reviews and approves a VER-drafted set; the approved set is normative. | Interface owners; Verification Engineer |
| OI-IFC-18 | Architect default, gating updated to match OI-ARCH-21 (Project Lead, 2026-12-04 19:10 PT) | IF-12 / IF-17 test-mode operations. | IDL unchanged: IF-12 `tm_seed` / `tm_reseed` / `tm_status`; IF-17 `tm_scale` / `tm_warp` / `tm_freeze`. Gating is EN-IFC-029 as rewritten in v0.8: they require test mode active, which implies lifecycle `TEST`; `ST_PERM` otherwise; permanently unavailable after `TEST`. Entry/exit procedure is in SEC (31). Non-security diagnostics are not these ops (EN-ARCH-021). | Security Engineer |
| OI-IFC-19 | Architect default (answers TCP OI-TCP-02) | IF-07 v0.2 additions: `owner_ctx`, `early_data`, flag bits, owner-range codes, REUSEADDR, urgent data. | All adopted as written in the IF-07 entry (rulings 1-6). Owner-range codes are scoped per interface. | Protocol Stack Engineer (restate TCP 21 Section 3.2 as "adopted in IFC v0.2"; state the tighter latency targets as IDs); Host SW Interface Engineer (SCE/API: REUSEADDR mapping, no `MSG_OOB` send) |
| OI-IFC-20 | Architect default (answers L3 OI-L3-02) | Residual IF-04/IF-05/IF-06 mismatches. | (a) IF-04 `NetStatus` 128-131, `TxStatus`, `IcmpInd`, `ctrl_class`, `lif_mcast` adopted (IF-04 v0.2); (b) and (e) IF-05 literals, RFC 6724 order and requester-supplied `JobTag` adopted (IF-05 v0.2); (c) IF-06 stays functional and `L3.*` parameters are IF-18 CSRs (no generic get/set op); (d) UDP naming fixed in ARCH Section 5.4. | Protocol Stack Engineer |
| OI-IFC-21 | Architect default (answers TCP OI-TCP-04, L3 OI-L3-16; TLS term confirmed) | IF-17 capacity. | EN-IFC-030 and ARCH EN-ARCH-023: derived `TMR_CAP`, 102 at 8/4 (v0.10 adds `TMR_LNK`). XPT and NET terms as the owners wrote them; the `2 x N_TLS_SESSIONS + 4` TLS term is confirmed by the Security Engineer (TLS 30 v0.2); SCE (4) and MGT (8) are Architect defaults. PLT implements; `u32` `expiry_us` is kept (re-arm). | Hardware Engineer (PLT); Security Engineer; Host SW Interface Engineer |
| OI-IFC-22 | Architect default | Migration from retired IF-03. | NET-facing IF-03 behavior is IF-30 (same descriptors plus `link_id`, `to_host`); link-facing behavior is IF-29. MAC 11, L3 20 and VER 50 rename in their next revision; Section 4.3 is authoritative until then. | Hardware, Protocol Stack, Verification Engineers |
| OI-IFC-23 | Architect default (residual of OI-IFC-05) | LOWAT setopts and partial-send semantics on IF-07/IF-08. | `SO_SNDLOWAT` / `SO_RCVLOWAT` are IF-08 / IF-07 setopts (default 1 byte; `SEND_SPACE` and readable events fire at the low-water mark). `send` MAY accept fewer bytes than offered and returns the accepted count; the consumer resubmits the remainder after `SEND_SPACE`. Non-blocking host sockets see a short write; blocking sockets are completed by SCE. | Protocol Stack, Security, Host SW Interface Engineers |
| OI-IFC-24 | Architect default (answers TLS OI-TLS-17) | PBM charge of cells moving between SOCK and TLS_REC. | IF-16 `recharge` moves the charge without a copy: ciphertext taken by TLS with IF-07 `recv` is re-charged SOCK -> TLS_REC; a sealed record accepted by XPT `send` is re-charged TLS_REC -> SOCK (TLS_REC TX is staging only; retransmission data is SOCK's). This removes the copy behind TLS's 66.6 Mb/s concern. | Hardware Engineer (PBM), Security, Protocol Stack Engineers |
| OI-IFC-25 | Architect default (answers MAC OI-MAC-07, HIF OI-HIF-01) | IF-25 IDL and owner. | MAC 11 Section 12.2 adopted as IF-25 v0.2, owner block PSW (the MAC 11 Section 12 sub-block above IF-29; same Hardware Engineer); `link_id` added in reserved bytes; host copies use separate PKT_RX cells (ARCH D-15). Pools PKT_RX = 6, PKT_TX = 7 in the IF-16 enum (OI-MEM-18 adopted). | Hardware Engineer |
| OI-IFC-26 | Architect default (answers MAC OI-MAC-06, MEM OI-MEM-04, L3 OI-L3-05, TCP OI-TCP-18, REG OI-REG-18, VER OI-VER-05 / TF-MAC-03) | Device-wide drop-reason enumeration. | Defined in v0.11: Section 3.12 `DropCode` (MEM 13 format, block ranges, mapping of all local codes and of REG Table 4.7), EN-IFC-036; IF-19 `code` 0x0001-0x1FFF = drops, 0x2000+ = MGT event codes. PSW codes move from 0x02xx to 0x06xx. | MAC (move PSW codes), NET/XPT (adopt 0x10xx/0x11xx), TLS/SCE (adopt), REG (new summary rows 6, 26, 39, 51-55) |
| OI-IFC-27 | Architect default | LAI capability set and link-type codes. | `LinkCaps` as in IF-29; link type 0 Ethernet, 1 IEEE 802.11; REG mirrors it per link (ARCH EN-ARCH-037). Wi-Fi-specific fields are added by the Wi-Fi spec within reserved bits. | Hardware Engineer, Host SW Interface Engineer |
| OI-IFC-28 | Architect default (answers MAC OI-MAC-01) | PFC receive-only. | Accepted: v1 PFC honours received PFC frames per class and does not generate PFC (one RX pool); `FEAT_PFC` scope is RX-only. | Hardware Engineer, Verification Engineer |
| OI-IFC-29 | Architect default (answers REG OI-REG-08, SCE OI-SCE-01, HIF OI-HIF-03) | IF-13 consumers and command references. | IF-13 v0.2: SCE 43 Section 2.3 fields adopted; instance 1 to REG/MGT for management opcodes, steered by opcode range in HIF; packet queues are not IF-13 (they use IF-25); EN-IFC-037. Alternative `hif_mgt` interface rejected: same channels, so one interface with two instances. | Hardware Engineer (HIF 12), Host SW Interface Engineer |
| OI-IFC-30 | Architect default (answers SCE OI-SCE-11, REG OI-REG-11) | IF-05 NXDOMAIN vs NODATA. | IF-05 v0.3 returns `DnsOutcome` with `ST_NOT_FOUND`; values equal L3 `dns_answer.s`. | Protocol Stack Engineer (align L3 Section 3.3 names), Host SW Interface Engineer (API error mapping) |
| OI-IFC-31 | Architect default (answers TLS OI-TLS-13; SCE OI-SCE-03 TCP options, 04, 06, 07) | IF-08 additions. | IF-08 v0.2 adopts `resume_ref`, `psk_id`, `tcp_opts`, `export_keying_material`, `peer_cert`, `sess_event.tls_code`/`alert`, and adds `abort` and `ticket_lifetime_s`, which closes the TLS gaps listed. | Security Engineer (TLS 30 marks adopted), Host SW Interface Engineer |
| OI-IFC-32 | Architect default (answers SCE OI-SCE-03, multicast part) | UDP multicast membership. | IF-07 v0.3 `mcast` op (join, leave, source filter); XPT refcounts and drives NET through IF-04 `lif_mcast`; PSW device-path multicast membership follows through IF-30 `filter_set`. | Protocol Stack Engineer (TCP 21 / L3 20), Host SW Interface Engineer (API socket options) |
| OI-IFC-33 | Architect default | Block rename PKT -> PSW (ARCH OI-ARCH-38). | IF-25, IF-30, IF-31 owner block PSW; PKT refers only to spec/44 (packet driver contract). | Hardware Engineer, Verification Engineer |
| OI-IFC-34 | Architect default (answers the v0.12 PHY rewrite) | IF-01 / IF-02 for an external PHY. | IF-01 v0.2 is the internal adapter-to-MAC stream (W = 64, `time_ns` hook); pin variants and strengths are in the entry and EN-ARCH-044. IF-02 v0.2 adds `phy_id`, `phy_rst_n`, `phy_int_n`, clause 22/45 and the 1.2 V MDIO option (EN-IFC-038). | Hardware Engineer (PHY 10), Host SW Interface Engineer (REG/MGT PHY management), Verification Engineer (xMII and MDIO BFMs, 1.2 V case) |
| OI-IFC-35 | Architect default | IF-31 SHARED-mode operations under `FEAT_SHARED_MAC`. | SHARED flow entries, SHARED ARP/ND rules and IF-30 `to_host` exist only when the tag is on and the mode is enabled (EN-IFC-033). Security's controls are EN-SEC-238..244 (SEC 31 v0.3.3); in SHARED mode the steering miss action is DROP (EN-SEC-240), and EN-IFC-033 refuses TO_HOST as the SHARED miss action. | Security Engineer, Hardware Engineer, Protocol Stack Engineer |
| OI-IFC-36 | Architect default (for Host SW Interface Engineer) | REG summary row for 0x1018 `HOSTFWD_FAIL`. | REG 40 v0.6 Table 4.7 already assigned r=6 `MAC_TX`, r=26 `NET_NOBUF` (0x1013, 0x1014), r=39 `XPT_NOBUF`, r=51 `HIF_HOST_ERR`, r=52-55 packet-path and PBM_PLT. IFC withdraws its earlier requests for those rows. 0x1018 is not in any v0.6 summary row. It covers not only a failed host copy of fragments on IF-30 `to_host` but also a full host ring and exhausted IF-30 `to_host` credits (`MAC_TOHOST_MAX`) (Protocol Stack Engineer, 2026-12-04 20:15 PT), so it belongs with a host-path counter if REG splits them: either r=52 `PKT_RX_DROP` or a new free index (7-15, 27-31, 40-43, 45-47, 56-63). | Host SW Interface Engineer (REG 40) |
