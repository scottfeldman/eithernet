# 42 - Configuration, Management, Telemetry and Error Handling (MGT)

| Module | MGT | Version | 0.2 | Status | Draft | Owner | Host Software Interface Engineer | Depends on | ARCH, IFC, REG, API, SCE, PHY, MAC, HIF, MEM, L3, TCP, TLS, SEC |

File spec/42-management.md. Requirement IDs `EN-MGT-NNN`, open issues `OI-MGT-NN`. Reports to Project Lead. Aligned with
ARCH (00) v0.9 and IFC (01) v0.9. Consumed by REG (40), API (41), SCE (43), every block that reports events (IF-19) or
trace (IF-20), VER (50) and host management software. Capacity parameters `N_SOCKETS` (default 8) and `N_TLS_SESSIONS`
(default 4) are build-time values (REG `CAP2`). Last updated 2026-12-04.

Change log: v0.2 (2026-12-04): Project Lead decisions and SEC 31 / TLS 30 v0.2.1 feedback: TLS 1.3 only
(`tls.min_version` fixed), hybrid PQ group defaults (`tls.groups`, `tls.require_pq`); L2 path configuration moved to
privileged `L2_ADMIN` commands (REG 40 Section 4.6; `l2.*` keys 0x0B02-0x0B07 withdrawn, shared-MAC mode removed,
EN-MGT-018 deleted); TIME_SET source codes; ownership transfer and test-mode sequencing (Section 10.6);
`fw.confirm_timeout` is the TRIAL rollback deadline, never an auto-commit; OI-MGT-03 and OI-MGT-05 closed.

This document is **specification only**; it contains no source code. MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are
used as in RFC 2119 / RFC 8174. Every MUST carries an ID `EN-MGT-NNN`. Byte = 8 bits; host-visible records are
little-endian except fields marked **BE**; LSB = bit 0. Opcode encodings, status codes and event codes are REG 40's;
this file defines their semantics and the records they carry.

---

## 1. Scope

MGT is the device's management block (ARCH 3.2). It owns:

1. IF-15 `mgt_cmd` (management commands from REG), IF-19 `evt` (event reporting from all blocks) and IF-20 `trace`
   (transaction trace) (Section 2).
2. The power-on-to-ready **bring-up** contract seen by the host (Section 3).
3. **Configuration**: the TLV key space, persistence, time setting and credential-store hooks (Section 4).
4. **Telemetry**: counter groups, drop counters and state snapshots (Section 5).
5. **Events, logs and trace** (Section 6).
6. **Health, watchdogs, fatal errors and error injection** (Section 7).
7. **Reset levels and recovery**, with recovery-time bounds (Section 8); crash dump and recovery mode (Section 9).
8. The host-side **firmware update** flow and attestation (Section 10); power states and module EEPROM (Section 11).

Out of scope: register and command encodings (REG 40); socket semantics (SCE 43, API 41); cryptographic and image
format rules (SEC 31, TLS 30); protocol behaviour of the parameters configured here (L3 20, TCP 21, TLS 30).

---

## 2. Interfaces

### 2.1 Interfaces provided

#### IF-15 `mgt_cmd` (REG -> MGT)

```
interface mgt_cmd version 0.1 {
  id IF-15; owner MGT; binding RING;
  op command(in u16 opcode, in opaque<MBX_MAX> payload) -> (Status st, out opaque<MBX_MAX> resp) ctx task;
  event async_event(u16 code, opaque<64> data);    // to REG -> event CQE (REG 40 Section 12) -> IF-23
}
```

| Item | Definition |
|---|---|
| Payload | The 64-byte SQE followed by the command's input buffer bytes (`MBX_MAX` = 64 + `MBOX_BUF_SIZE`, REG OI-REG-16). |
| Response | 32-byte CQE image (REG fills SQ_ID, SQ_HEAD, PHASE) followed by output buffer bytes. `Status` = ST_OK when the CQE carries the result, including non-SUCCESS REG statuses; a non-OK `Status` means REG must complete the command with `INTERNAL_ERROR`. |
| Opcodes | REG 40 Table 9.3 management, firmware, credential and debug ranges (0x00-0x3F, 0xC0-0xEF). |
| Flow control | One outstanding command per source: mailbox and admin SQ are separate sources (credits = 1 each). |
| Latency | Class I commands within `CAP3.CMD_TIMEOUT_MS`; class X within `CAP3.EXT_CMD_TIMEOUT_S`; class L `BOUNDED_TO` (IFC EN-IFC-017). |
| Events | `async_event.code` = REG 40 Table 12.3 code (NET and system classes); `data` = the event RESULT0..3 words (16 bytes) + 48 reserved bytes. |
| Reset | On R2/R3 the outstanding command completes with `ST_ABORTED` (EN-IFC-021). |

- **EN-MGT-001** [MUST] MGT MUST return exactly one response per IF-15 `command`, within the bound of the command's class, including on abort and reset. *Ref:* EN-IFC-012, EN-IFC-017.
- **EN-MGT-002** [MUST] MGT MUST execute commands from the mailbox and from the admin SQ independently (one outstanding each), so that a long admin command does not block mailbox recovery commands.

#### IF-19 `evt` (all blocks -> MGT)

```
interface evt version 0.1 {
  id IF-19; owner MGT; binding HW_STREAM | FW_MSG;
  channel report : <any block> -> MGT event EvtRecord coalesce-by(code);
  signal  fatal  : <any block> -> MGT, PLT;
  type EvtRecord struct { u8 block; u8 severity; u16 code; u16 if_id; u16 rsvd; u32 ctx; u64 timestamp; }   // 20 bytes + 4 pad
}
```

| Field | Definition |
|---|---|
| block | Block id, Table 6.2 |
| severity | 0 INFO, 1 WARN, 2 ERROR, 3 FATAL |
| code | Per-block namespace, chosen by the block owner; (block, code) identifies the event |
| if_id | IFC interface number for interface violations, else 0 |
| ctx | ConnId / SessId / SockId / queue id, or 0 |
| timestamp | IF-17 `now()` in microseconds: the single device timestamp base shared with IF-20 and the log |

Flow control: each producer has a queue of at least 8 records toward MGT; on overflow it increments its dropped-events
counter (IF-18) and coalesces by code (count of suppressed repeats is delivered with the next record of that code).

- **EN-MGT-003** [MUST] MGT MUST accept IF-19 records from every block in task context and MUST write every record of severity >= `log.min_severity` to the log ring (Section 6.1) within 10 ms of receipt.
- **EN-MGT-004** [MUST] On `fatal` MGT MUST capture the first fatal cause in REG `FATAL_CODE`/`FATAL_INFO*` (REG EN-REG-031), log it, and apply the fatal policy of Section 7.3 within 100 ms.
- **EN-MGT-005** [MUST] IF-19 `timestamp`, IF-20 `timestamp` and log entry timestamps MUST all be taken from IF-17 `now()` (microseconds since the last R3/POR) so that records from the three sources can be ordered on one time axis. *Ref:* VER OI-VER-07.

#### IF-20 `trace` (all blocks -> MGT -> sinks)

```
interface trace version 0.1 {
  id IF-20; owner MGT; binding HW_STREAM;
  channel rec : <any block> -> MGT stream TraceRecord;
  type TraceRecord struct { u8 block; u8 kind; u16 if_id; u16 channel; u16 len; u32 handle; u32 seq; u64 timestamp; }  // 24 bytes
}
```

| Field | Definition |
|---|---|
| kind | 0 request, 1 response, 2 post, 3 event, 4 stream element, 5 credit, 6 error |
| channel | Channel index within the interface, in IDL declaration order |
| len | Payload length of the transaction in bytes (saturating at 0xFFFF); never the payload itself |
| handle | ConnId / SessId / SockId / BufHandle / tag, as applicable |
| seq | Per-sink sequence number assigned by MGT; a gap = records lost |
| timestamp | IF-17 `now()` (same base as IF-19) |

Modes (set by REG TRACE_CONFIG): **lossy** (default; on sink full the newest record is dropped and counted) and
**lossless** (producers are backpressured instead; only while ARCH test mode is active). Sinks: on-chip buffer, X-07
trace port, host ring. A per-block source mask selects producers.

- **EN-MGT-006** [MUST] IF-20 records MUST NOT carry payload bytes, key material or TLS plaintext in any mode or lifecycle state. *Ref:* EN-IFC-026.
- **EN-MGT-007** [MUST] Lossy trace MUST be available in every lifecycle state without test mode; lossless mode MUST be enabled only while ARCH test mode is active and MUST revert to lossy within 1 ms of test mode becoming inactive. *Ref:* EN-ARCH-021, EN-ARCH-014, REG EN-REG-128.
- **EN-MGT-008** [MUST] In lossless mode no trace record of an enabled source MUST be lost: the `seq` sequence at the sink MUST be gap-free. *Verify:* VER DFT-04s.
- **EN-MGT-009** [MUST] In lossy mode MGT MUST count every dropped record and report the count in the TRACE_CONFIG completion and counter `mgt.trace_lost`.

### 2.2 Interfaces consumed

| IF | Use by MGT |
|---|---|
| IF-02 phy_mgmt | Link configuration, loopback, `PHY_FAULT_INJ`, PHY events |
| IF-06 net_cfg | Network configuration (addresses, DHCP, DNS servers), NET events |
| IF-09 cry_job | Image hash for update/attestation where BOOT delegates |
| IF-10 key_svc | Credential and key operations (CRED_* / KEY_* opcodes) |
| IF-16 buf | Buffer accounting snapshots, pool tuning |
| IF-17 tmr | Timers (budget Section 12), `utc_set` (Section 4.8) |
| IF-18 cfg | Counters, drop counters, error-injection hooks of all blocks |
| IF-21 crp | Resets, quiesce, power states |
| IF-22 boot | `image_stage`, `image_commit`, `measurement`, `lifecycle` |
| IF-23 hif_irq | Async events and fatal notification to the host |
| IF-24 nvm | Persistent configuration, log persistence, crash dump |
| IF-26 cpu_irq | Internal interrupts |
| IF-27 i2c | SFP module EEPROM / DDM, board sensors |

---

## 3. Bring-up (power-on to ready)

Host sequence (API `en_dev_open` implements it):

| Step | Host action | Expected | Timeout / failure |
|---|---|---|---|
| 1 | Wait for the bus (PCIe link / SPI ready) and read `DEV_MAGIC` | 0x45485445 | Retry for `CAP3.READY_TIMEOUT` (default 2 s if CAP3 unreadable) |
| 2 | Read `ENDIAN_PATTERN` | 0x12345678 | Transport or byte-order fault: stop |
| 3 | Read `SPEC_VER`, `HOSTIF`, `CAP*`, `CAP_FEAT`, `CAP_BUILD` | Major version supported | Unsupported major: stop (`EN_EVERSION`) |
| 4 | Poll `DEV_STATUS.STATE` | READY (2) | FAULT: go to Section 9; not READY within `CAP3.READY_TIMEOUT`: R3 once, then fail |
| 5 | Check `FW_STATUS`, `RECOVERY_MODE`, `FATAL_CODE`, `CRASHDUMP_STATUS` | No fatal, normal image | Recovery mode: Section 9.2; crash dump present: collect (Section 9.1) |
| 6 | Mailbox IDENTIFY pages 0-3 | Device identity, limits | |
| 7 | Program admin queue registers, `INT_MODE`, set `DEV_CTRL.ENABLE` | STATE = RUN | Not RUN within `CAP4.RESET_TIMEOUT`: fail |
| 8 | Create I/O queues and event CQ; EVENT_CONFIG | | |
| 9 | Optional: TIME_SET, CONFIG_SET, credential uploads | | |
| 10 | NET_UP (if `sys.auto_net_up` = 0) | LINK_UP, ADDR events | Network readiness is asynchronous, not part of bring-up |

Device side: from reset deassertion BOOT runs secure boot (SEC 31), firmware initializes blocks, applies the persisted
configuration (Section 4.2), sets `DEV_STATUS.STATE` = READY. If `sys.auto_net_up` = 1 (default) NET brings the
interfaces up without a host command.

- **EN-MGT-010** [MUST] The device MUST reach STATE = READY within `CAP3.READY_TIMEOUT` x 100 ms of reset deassertion when boot succeeds, and otherwise MUST enter FAULT (with `FATAL_CODE` = BOOT_FAIL) or recovery mode within the same bound. *Verify:* PSI power cycling, VER Section 14.
- **EN-MGT-011** [MUST] The device MUST apply the persisted configuration before entering READY, and MUST fall back to factory defaults (and log `CFG_PERSIST_INVALID`, Section 6) if the persisted store fails its integrity check.

---

## 4. Configuration

### 4.1 Model

Configuration is a flat space of keys (u16) carried as `EN_TLV` entries (REG 40 Section 8.3) by CONFIG_GET / CONFIG_SET.
There are two copies: **running** (in effect) and **persisted** (NVM, applied at boot). CONFIG_SET is atomic (REG
EN-REG-093). Keys marked `N` need the affected LIF down (NET_DOWN) and otherwise fail with `CFG_REQUIRES_NET_DOWN`;
keys marked `R` take effect after the next R3. Per-LIF keys take the LIF index from the command (v1 has one LIF, 0).

Types: `b` bool (u8 0/1), `u8/u16/u32`, `ip4` (4 bytes **BE**), `ip6` (16 bytes), `pfx4` (ip4 + u8 length), `pfx6`,
`str` (UTF-8, length from TLV), `mac` (6 bytes).

### 4.2 Keys

| Key | Name | Type | Default | Flags | Meaning |
|---|---|---|---|---|---|
| 0x0101 | link.autoneg | b | 1 | | Auto-negotiation (IF-02) |
| 0x0102 | link.speed | u16 Mb/s | 1000 | N | Forced speed when autoneg = 0 (10000 needs `FEAT_10G`) |
| 0x0103 | link.duplex | u8 | 1 full | N | |
| 0x0104 | link.flow_control | u8 | 3 (rx+tx pause) | | 802.3x pause |
| 0x0105 | link.eee | b | 0 | | `FEAT_EEE` only |
| 0x0106 | link.mtu | u16 | 1500 | N | IP MTU of the on-device stack path; 9000 max with `FEAT_JUMBO` (EN-ARCH-025) |
| 0x0107 | link.mac | mac | factory | N, R | Station MAC of the on-device stack |
| 0x0108 | link.vlan_id | u16 | 0 (untagged) | N | VLAN of the on-device stack |
| 0x0201 | ipv4.enable | b | 1 | N | |
| 0x0202 | ipv4.method | u8 | 1 DHCP | N | 0 static, 1 DHCPv4 |
| 0x0203 | ipv4.address | pfx4 | 0 | N | Static address/prefix |
| 0x0204 | ipv4.gateway | ip4 | 0 | | |
| 0x0301 | ipv6.enable | b | 1 | N | |
| 0x0302 | ipv6.slaac | b | 1 | | |
| 0x0303 | ipv6.dhcp6 | u8 | 1 (stateless+stateful) | | `FEAT_DHCP6` only (EN-ARCH-026) |
| 0x0304 | ipv6.static_address | pfx6 | none | N | Up to 4 entries (repeat TLV) |
| 0x0305 | ipv6.privacy | b | 0 | | RFC 8981 temporary addresses |
| 0x0401 | dns.servers | ip4 / ip6 list | from DHCP/RA | | Static servers override learned ones |
| 0x0402 | dns.search | str list | none | | |
| 0x0403 | dns.timeout_ms | u32 | L3 default | | L3 resolver timeout |
| 0x0501 | dhcp.hostname | str | model + serial | | DHCP option 12 / FQDN |
| 0x0502 | dhcp.client_id | opaque | MAC-based | | |
| 0x0601 | tcp.default_sndbuf / 0x0602 tcp.default_rcvbuf | u32 | TCP 21 | | Defaults for new sockets |
| 0x0603 | tcp.keepalive_idle_s | u32 | 7200 | | Defaults for SO_KEEPALIVE |
| 0x0604 | tcp.cc_algo | u8 | 0 NewReno | | 1 CUBIC needs `FEAT_CUBIC` |
| 0x0605 | tcp.ephemeral_low / 0x0606 tcp.ephemeral_high | u16 | 49152 / 65535 | N | Device stack ephemeral range (Section 4.10) |
| 0x0701 | tls.allow_insecure | b | 0 | | TLS EN-TLS-095 / SCE EN-SCE-032 |
| 0x0702 | tls.min_version | u16 | 0x0304 | | Fixed at 0x0304: TLS 1.3 only in v1 (TLS 30 EN-TLS-216); any other value `CFG_INVALID_VALUE` |
| 0x0703 | tls.session_cache | u16 | TLS 30 | | Client ticket cache entries |
| 0x0704 | tls.groups | u16[] <= 8 | 0x11EC, 0x001D, 0x0017, (0x0018 if built) | | Device default `TLS_GROUPS` order (TLS 30 Section 3.3): X25519MLKEM768 first; 0x11EB SecP256r1MLKEM768 allowed only if `CAP_CRY.GRP_SECP256R1MLKEM768`; a list without 0x11EC is `CFG_INVALID_VALUE` (hybrid PQ is MUST, TLS EN-TLS-210) |
| 0x0705 | tls.require_pq | b | 0 | | Device default for `TLS_REQUIRE_PQ` (TLS EN-TLS-212) |
| 0x0801 | sys.auto_net_up | b | 1 | | Bring network up at boot |
| 0x0802 | sys.temp_warn | u16 1/16 C | 85 C | | Sets HEALTH_STATUS.TEMP_WARN |
| 0x0803 | sys.temp_crit | u16 1/16 C | 105 C | | Fatal policy threshold |
| 0x0804 | sys.fatal_policy | u8 | 0 | | 0 wait for host, 1 auto R3 after crash capture |
| 0x0805 | sys.host_wdt_default | u16 100 ms | 0 off | | Initial HOST_WDT_CTRL.TIMEOUT |
| 0x0806 | sys.telemetry_interval_ms | u32 | 1000 | | HEALTH sampling and RESOURCE_LOW evaluation |
| 0x0807 | fw.confirm_timeout | u32 s | 600 | | TRIAL rollback deadline: without FWUP_CONFIRM in this time the TRIAL image is rolled back, never committed automatically (Section 10.1; SEC 31 Section 10.4) |
| 0x0901 | time.sntp_enable | b | 0 | | `FEAT_SNTP` only (off in v1) |
| 0x0902 | time.sntp_servers | ip4 / ip6 list | none | | `FEAT_SNTP` only |
| 0x0A01 | log.min_severity | u8 | 1 WARN | | Ring capture threshold |
| 0x0A02 | log.host_min_severity | u8 | 2 ERROR | | Threshold for LOG events to the host |
| 0x0A03 | log.persist | b | 1 | | Keep ERROR/FATAL entries across R3 in NVM |
| 0x0B01 | l2.enable | - | - | - | Withdrawn in v0.2 (id not reused): now `L2_ADMIN` parameter 2 ENABLE (REG 40 Table 4.9); CONFIG_SET/GET return `CFG_UNKNOWN_KEY` |
| 0x0B02 | l2.mac_mode | - | - | - | Withdrawn in v0.2 (id not reused): none: shared-MAC mode removed (SEC EN-SEC-217) (REG 40 Section 4.6); CONFIG_SET/GET return `CFG_UNKNOWN_KEY` |
| 0x0B03 | l2.mac | - | - | - | Withdrawn in v0.2 (id not reused): parameter 1 MAC_HOST (REG 40 Section 4.6); CONFIG_SET/GET return `CFG_UNKNOWN_KEY` |
| 0x0B04 | l2.mtu | - | - | - | Withdrawn in v0.2 (id not reused): parameter 10 MTU (REG 40 Section 4.6); CONFIG_SET/GET return `CFG_UNKNOWN_KEY` |
| 0x0B05 | l2.default_policy | - | - | - | Withdrawn in v0.2 (id not reused): none: unmatched unicast is always DROP (SEC EN-SEC-211) (REG 40 Section 4.6); CONFIG_SET/GET return `CFG_UNKNOWN_KEY` |
| 0x0B06 | l2.promisc | - | - | - | Withdrawn in v0.2 (id not reused): parameter 3 PROMISC (REG 40 Section 4.6); CONFIG_SET/GET return `CFG_UNKNOWN_KEY` |
| 0x0B07 | l2.allmulti | - | - | - | Withdrawn in v0.2 (id not reused): driver register `L2_CTRL.MC_FILTER_EN` (REG 40 Section 4.6); CONFIG_SET/GET return `CFG_UNKNOWN_KEY` |

L2 path configuration is not in the key table: privileged settings (enable, `MAC_host`, MTU, promiscuous mode,
classifier rules, allow/deny lists, rate limits, ring setup) are `L2_ADMIN` commands (REG 40 Sections 4.6 and 10.8,
blocked by `ADMIN_LOCK.L2_LOCK`); offloads, interrupts and multicast/broadcast narrowing are driver registers (PKT 44).

- **EN-MGT-012** [MUST] CONFIG_SET MUST reject an unknown key with `CFG_UNKNOWN_KEY`, a malformed or out-of-range value with `CFG_INVALID_VALUE`, a key that requires a tag that is not built with `NOT_SUPPORTED`, and an `N` key while its LIF is up with `CFG_REQUIRES_NET_DOWN`, each with RESULT0 = index of the failing TLV and no key applied. *Ref:* REG EN-REG-093.
- **EN-MGT-013** [MUST] CONFIG_GET MUST return the effective running value of every key in the requested range that exists in the build, in ascending key order.
- **EN-MGT-014** [MUST] CONFIG_SAVE MUST write the running configuration to NVM atomically (old copy intact until the new copy verifies) and MUST clear `DEV_STATUS.CFG_DIRTY` on success.

Sections 4.3-4.7 are reserved (numbering kept stable for REG references).

### 4.8 Time

Trusted wall-clock time is set by the host (ARCH OI-ARCH-15, IFC OI-IFC-10): TIME_SET calls IF-17 `utc_set` with source
HOST or HOST_NTS_VERIFIED. On-device SNTP exists only with `FEAT_SNTP` (off in v1) and only when `time.sntp_enable` = 1.
Source codes (SEC 31 time-source table, IF-17 `source`): 0 HOST, 1 HOST_NTS_VERIFIED (host-settable), 2 SNTP, 3 NTS, 4 ROUGHTIME (device-internal, with `FEAT_SNTP` / `FEAT_NTS` / `FEAT_ROUGHTIME`; the latter two are requested tags, TLS OI-TLS-19), 0xFF none. TIME_SET with 2-4 or 0xFF fails with `INVALID_FIELD` (RESULT1 = 2); the source in force is reported in TIME_SET RESULT1 and in NET_STATUS.

- **EN-MGT-015** [MUST] TIME_SET MUST reject a time earlier than the SEC last-known-good floor with `INVALID_FIELD` (RESULT1 = 1) and otherwise MUST set IF-17 UTC time, set `DEV_STATUS.TIME_VALID` = 1 and clear `HEALTH_STATUS.TIME_NOT_SET` within 10 ms. *Ref:* TLS EN-TLS-096, SEC 31.
- **EN-MGT-016** [MUST] When a TLS operation needs trusted time and none is set, MGT MUST post event TIME_REQUIRED (REG 0x0305) at most once per R3 cycle until TIME_SET succeeds.

### 4.9 Credential and trust-store hooks

Credential opcodes (REG 40 Section 10.5) are executed by MGT through IF-10 (`key_svc`); objects and semantics are TLS 30
Section 12 and SEC 31. MGT adds: privilege checks (REG EN-REG-032, `ADMIN_LOCK`), persistence of committed objects when
requested, audit logging (Section 6.4), and the CRED_EXPIRING event (REG 0x0306) 30 days and 1 day before a credential
or trust anchor expires, evaluated daily while TIME_VALID = 1.

- **EN-MGT-017** [MUST] MGT MUST log an audit entry (Section 6.4) for every credential, trust store, key and PSK create, commit, delete and zeroize, carrying the object kind and id and never key bytes.

### 4.10 Address partitioning between the two paths

When the L2 path is enabled (PKT 44) the host OS stack and the on-device stack share one link. SEC 31 EN-SEC-211 and
EN-SEC-217 fix the partition, so v1 has one mode:

| Item | Device stack | Host path |
|---|---|---|
| MAC | `link.mac` (`MAC_dev`) | `MAC_host` (`L2_ADMIN` MAC_HOST), always different from `MAC_dev` |
| IP addresses | Its own (static, DHCP, link-local) | Distinct addresses owned by the OS; frames to a device-stack address never reach the host path |
| ARP / ND | Answered by the device for its own addresses; not replicated to the host path | The OS answers for its own addresses through the rings; broadcast/multicast ARP/ND that match no device-stack identity are delivered to the host path |
| Unmatched unicast | - | DROP (no default to the device stack); promiscuous mode only widens host delivery, never to device-stack frames |
| Transmit source | - | Egress filter: source MAC in the TX source-MAC list, no device-stack IP unless `ALLOW_DEV_IP` (SEC EN-SEC-214) |

Shared-MAC operation and the v0.1 port split are withdrawn (they conflict with SEC EN-SEC-211 and EN-SEC-217).

- **EN-MGT-018** [DELETED] Superseded by EN-MGT-036 (shared-MAC mode and port split removed per SEC EN-SEC-217).
- **EN-MGT-036** [MUST] With the L2 path enabled, CONFIG_SET of `link.mac` to a value equal to the current `MAC_host` MUST fail with `CFG_CONFLICT` (RESULT1 = key) and change nothing. *Ref:* SEC EN-SEC-217; REG EN-REG-138.

---

## 5. Telemetry

### 5.1 Counter model

Counters are 64-bit unsigned, wrap modulo 2^64, are never decremented, and are cleared only by STATS_CLEAR (or
STATS_GET with clear-after-read), R3 or POR. STATS_GET returns a record list: per counter `{u16 id; u16 flags; u32 rsvd;
u64 value}` (16 bytes), where `id` is the index in the group's counter list (owner module's counter table order) and
flags bit 0 = saturated (for counters that saturate, such as drop counters).

### 5.2 Counter groups

Table 5.2 - Counter groups (STATS_GET P0)

| Group | Name | Counters defined in | Notes |
|---|---|---|---|
| 1 | DEVICE | This section: uptime_s, resets_r1, resets_r2, resets_r3, fatal_events, fw_activations | |
| 2 | HOSTIF | HIF 12 and REG 40: hif.db_invalid, hif.dma_error, hif.win_violation, reg.reads, reg.writes, reg.inval, reg.perm, mbox_cmds | |
| 3 | MAC | MAC 11 (RMON-class) | Totals for the link |
| 4 | IPV4 | L3 20 (MIB-style) | Device stack only |
| 5 | IPV6 | L3 20 | Device stack only |
| 6 | ICMP | L3 20 | Device stack only |
| 7 | UDP | TCP 21 | |
| 8 | TCP | TCP 21 | |
| 9 | TLS | TLS 30 Section 15.4 | OI-REG-18 asks TLS for IDs |
| 10 | SCE | SCE 43 Section 9.3 | |
| 11 | SOCKET | SCE 43 Section 9.3 per-socket list | HANDLE = socket |
| 12 | PBM | MEM 13 (per pool: in use, high water, alloc failures) | |
| 13 | DROP | REG 40 Table 4.7, one counter per drop reason (id = reason code) | Same values as `DROP_CNT[r]`, path ALL |
| 14 | MGT | mgt.cmds, mgt.cmd_errors, mgt.events_rx, mgt.events_dropped, mgt.log_lost, mgt.trace_lost | |
| 15 | SEC | SEC 31 / CRY | |
| 16 | PHY | PHY 10 | |
| 17 | PATH | Section 5.3 | Per-path traffic split |
| 18 | DROP_STACK | REG 40 Table 4.7 reasons, frames that were steered to the device stack | |
| 19 | DROP_L2 | REG 40 Table 4.7 reasons, frames that were steered to the L2 path | |
| 20 | L2 | PKT 44 Section 9 (ring counters) | |

- **EN-MGT-019** [MUST] STATS_GET with clear-after-read MUST read and clear the group atomically, so that no event is lost or counted twice between the read and the clear.
- **EN-MGT-020** [MUST] Counter group DROP MUST return, for each reason r, the same value a `DROP_CNT[r]` register read would return at that instant (unfrozen). *Ref:* REG EN-REG-119.

### 5.3 Per-path counters

With the L2 path enabled each received frame is classified by steering (REG 40 Section 4.6) before any drop decision
that depends on the path. Group PATH counts: `rx_frames_stack`, `rx_bytes_stack`, `rx_frames_l2`, `rx_bytes_l2`,
`rx_frames_both` (replicated broadcast/multicast), `rx_frames_steer_drop`, `tx_frames_stack`, `tx_bytes_stack`,
`tx_frames_l2`, `tx_bytes_l2`, `tx_arb_stall_stack`, `tx_arb_stall_l2`.

- **EN-MGT-021** [MUST] Every drop counted in DROP must also be counted in exactly one of DROP_STACK or DROP_L2 when the drop happens after steering, and in neither when it happens before steering (MAC_FCS, MAC_LEN, MAC_NOBUF, MAC_PHY_ERR), so that DROP = DROP_STACK + DROP_L2 + pre-steering drops for every reason.

### 5.4 Snapshots

Table 5.4 - Snapshot ids (REG SNAPSHOT_GET P0)

| Id | Name | Record | Owner of record layout |
|---|---|---|---|
| 1 | PBM_POOLS | `{u8 pool; u8 rsvd[3]; u32 quota_cells; u32 in_use; u32 high_water; u32 reserve; u32 alloc_fail}` 24 B | MGT (this table), values from IF-16 |
| 2 | PBM_OWNERS | `{u8 block; u8 pool; u16 rsvd; u32 cells_held}` 8 B, one per (block, pool) with cells_held > 0 | MGT, values from IF-16 owner counters |
| 3 | SCE_SOCKETS | 64 B per open socket | SCE 43 Section 9.5 |
| 4 | XPT_CONNS | TCP 21 `TsiInfo` serialized per EN-IFC-006, one per connection including internal ones | TCP 21 (OI-MGT-03) |
| 5 | NET_NEIGH | Neighbor cache entries | L3 20 (OI-MGT-03) |
| 6 | NET_DHCP | DHCPv4/v6 lease state | L3 20 (OI-MGT-03) |
| 7 | NET_DNS | Resolver cache and in-flight queries | L3 20 (OI-MGT-03) |
| 8 | TLS_SESSIONS | TLS 30 Section 15.6 TLS snapshot record (no secrets) | TLS 30 (OI-MGT-03 answered for this row) |
| 9 | HOST_QUEUES | `{u16 qid; u8 type; u8 state; u16 head; u16 tail; u16 size; u16 cq; u32 cmds; u32 errors}` 20 B per SQ/CQ | MGT |
| 10 | L2_RINGS | PKT 44 Section 9 ring state | PKT 44 |

- **EN-MGT-022** [MUST] Snapshots MUST contain no key material, TLS plaintext or payload bytes, MUST be available in every lifecycle state without test mode, and the sum of `cells_held` over PBM_OWNERS for a pool MUST equal `in_use` of that pool in PBM_POOLS when both are read in one quiescent interval. *Ref:* ARCH EN-ARCH-012, EN-ARCH-021, REG EN-REG-127. *Verify:* VER end-of-test leak check.

---

## 6. Events, logs and trace

### 6.1 Log ring

MGT keeps a RAM log ring of at least 256 entries (IDENTIFY page 1 reports the size). LOG_READ returns 32-byte entries:

| Offset | Size | Field |
|---|---|---|
| 0 | 4 | Sequence number (increments by 1 per entry from 1 after POR; never reused within a power cycle) |
| 4 | 8 | Timestamp, IF-17 `now()` microseconds |
| 12 | 1 | Block id (Table 6.2) |
| 13 | 1 | Severity (0 INFO, 1 WARN, 2 ERROR, 3 FATAL) |
| 14 | 2 | Code (per-block namespace, IF-19) |
| 16 | 2 | Interface id (IF-19 `if_id`) |
| 18 | 2 | Flags: bit 0 AUDIT, bit 1 COALESCED (arg1 = repeat count), bit 2 PERSISTED |
| 20 | 4 | Context (IF-19 `ctx`) |
| 24 | 4 | Argument 0 |
| 28 | 4 | Argument 1 |

- **EN-MGT-023** [MUST] When the ring is full the oldest entry MUST be overwritten and LOG_READ MUST report the number of entries lost between the requested and the first returned sequence number (REG LOG_READ RESULT2).
- **EN-MGT-024** [MUST] With `log.persist` = 1, ERROR and FATAL entries MUST survive R3 (at least the last 32 such entries) and be readable after the reset with flag PERSISTED.
- **EN-MGT-025** [MUST] Log entries and LOG events MUST NOT contain key material, TLS plaintext or payload bytes.

### 6.2 Block ids

Table 6.2 - Block ids (IF-19 `block`, log, LOG_CONFIG and TRACE_CONFIG masks: bit n = block id n)

| Id | Block | Id | Block | Id | Block |
|---|---|---|---|---|---|
| 0 | PHY | 5 | NET | 10 | BOOT |
| 1 | MAC | 6 | XPT | 11 | SCE |
| 2 | HIF | 7 | TLS | 12 | REG |
| 3 | PBM | 8 | CRY | 13 | MGT |
| 4 | PLT | 9 | KEY | 14 | PKT path (L2 steering and rings, PKT 44) |

Ids 15-31 are reserved for new ARCH blocks.

### 6.3 Host notification

MGT forwards a log entry to the host as event LOG (REG 0x0301) when its severity >= `log.host_min_severity` and the
event class LOG is enabled; HEALTH, FW_STATE, CRED_EXPIRING, TIME_REQUIRED and RESOURCE_LOW are posted per REG 40
Section 12.

### 6.4 Audit events

Audit entries (flag AUDIT, severity INFO, block MGT) are written for: credential and key operations (Section 4.9),
FWUP_BEGIN/END/ACTIVATE/CONFIRM/ABORT and automatic rollback, ADMIN_LOCK changes, CONFIG_SAVE/CONFIG_DEFAULTS,
TIME_SET, lifecycle changes reported by IF-22, test-mode entry/exit (SEC_TM_ENTER/EXIT, pass or fail), ownership
UNLOCK/CLAIM (pass or fail), error-injection arm and fire, SEC_ZEROIZE_ALL, every state-changing `L2_ADMIN` command, PROMISC changes and L2 ring errors (REG EN-REG-143, SEC EN-SEC-228).

- **EN-MGT-026** [MUST] Every event listed in Section 6.4 MUST produce exactly one audit entry with the opcode or cause in argument 0 and the object id or result in argument 1, and audit entries MUST be persisted regardless of `log.min_severity`.

### 6.5 Trace control

TRACE_CONFIG (REG 40 Section 10.2) selects sources (Table 6.2 mask), sink and mode (Section 2.1, IF-20). The host ring
sink writes 24-byte TraceRecords into the buffer given in the command as a circular buffer with the `seq` field as
the validity marker; the host detects loss by sequence gaps.

---

## 7. Health, watchdogs and errors

### 7.1 Health

MGT samples temperature, ECC counters, pool levels, clocks, PHY, crypto self-test state and NVM every
`sys.telemetry_interval_ms` and updates REG `HEALTH_STATUS` and the 64-byte health record returned by HEALTH_GET:
`{u32 health_status; i16 temp; i16 temp_max; u32 ecc_corr; u32 ecc_uncorr; u8 pool_min_pct[8]; u32 uptime_s; u32
dev_heartbeat; u32 last_fatal_code; u32 resets; u8 rsvd[16]}`.

### 7.2 Watchdogs

- Firmware watchdog (device internal, MEM 13): expiry is fatal code FW_WATCHDOG.
- `DEV_HEARTBEAT` (REG): incremented every 100 ms by the firmware scheduler; stops within 1 s if it stalls (REG EN-REG-029).
- Host watchdog (REG `HOST_WDT_CTRL`): the device performs ACTION (0 none / event only, 1 R2, 2 R3) when the host stops
  writing `HOST_HEARTBEAT` (REG EN-REG-030).

### 7.3 Fatal policy

On a fatal cause MGT: captures the cause (REG EN-REG-031), quiesces host DMA, writes a crash dump if supported
(Section 9.1), sets `DEV_STATUS.FATAL`, STATE = FAULT, raises INT_STATUS.FATAL. Then with `sys.fatal_policy` = 0 it
waits for a host reset; with 1 it performs R3 itself after the dump.

Table 7.4 - Fatal codes (`FATAL_CODE`)

| Code | Name | INFO0 / INFO1 |
|---|---|---|
| 0x0001 | FW_WATCHDOG | Task id / program counter |
| 0x0002 | FW_ASSERT | File/line hash / argument |
| 0x0003 | FW_EXCEPTION | Exception type / address |
| 0x0004 | INTERCONNECT_HANG | IF-18 address / initiator |
| 0x0005 | BOOT_FAIL | SEC boot error code / stage |
| 0x0006 | ECC_UNCORR_CRITICAL | Memory id / address (code or control memory, not packet buffers) |
| 0x0007 | CRYPTO_SELFTEST_FAIL | Test id / 0 |
| 0x0008 | THERMAL_SHUTDOWN | Temperature / threshold |
| 0x0009 | CLOCK_LOSS | Clock id / 0 |
| 0x000A | NVM_FATAL | Partition / operation |
| 0x000B | SEC_TAMPER | SEC detail / 0 |
| 0x000C | INJECTED | Fault id / 0 (error injection of a fatal fault) |
| 0x0100-0x011F | BLOCK_FATAL | Low 5 bits = block id (Table 6.2); INFO0 = block code, INFO1 = ctx |

### 7.5 Self-test

SELF_TEST P0 bits: 0 memory BIST (non-destructive), 1 crypto KAT, 2 MAC internal loopback, 3 PHY PCS loopback, 4 HIF
DMA loopback (PCIe), 5 NVM read check. Loopback tests drop the link while running (EN-PHY-222). Self-test is a
non-security diagnostic available in every lifecycle state.

### 7.6 Error injection

Table 7.6 - Fault ids (REG `ERRINJ_CTRL.FAULT_ID`, TEST_INJECT P0). Class N: non-secret, available through TEST_INJECT
with privilege CFG in every lifecycle state (VER DFT-03n). Class S: could expose secrets, test mode only (DFT-03s).
All ids are register-injectable while test mode is active (REG EN-REG-123). Hooks are owned by the listed block
(REG OI-REG-19).

| Id | Name | Class | Block | PARAM0 / PARAM1 | Expected detection |
|---|---|---|---|---|---|
| 0x0001 | PHY_LINK_DOWN | N | PHY | duration ms / 0 | LINK_DOWN event, link counters |
| 0x0002 | PHY_SYMBOL_ERR | N | PHY | count / 0 | MAC_PHY_ERR drops |
| 0x0003 | PHY_HI_BER | N | PHY | duration ms / 0 | Link down/up |
| 0x0004 | MDIO_NOACK | N | PHY | count / 0 | PHY_FAULT health bit |
| 0x0010 | MAC_TX_FCS_CORRUPT | N | MAC | count / 0 | Peer drops; MAC TX counter |
| 0x0011 | MAC_RX_FCS_FORCE | N | MAC | count / 0 | MAC_FCS drops |
| 0x0020 | PBM_ECC_SINGLE | N | PBM | pool / count | ECC_CORR health, counter |
| 0x0021 | PBM_ECC_DOUBLE | N | PBM | pool / count | Poison, PBM_POISON drop, affected connection aborted |
| 0x0022 | PBM_ALLOC_FAIL | N | PBM | pool / count | NO_MEMORY / MAC_NOBUF |
| 0x0030 | HIF_DMA_ERROR | N | HIF | qid / count | Queue error event, BUFFER_ERROR |
| 0x0040 | REG_MBOX_TIMEOUT | N | REG | delay ms / 0 | Host mailbox timeout handling |
| 0x0041 | REG_CQE_DELAY | N | REG | qid / delay ms | Host timeout handling |
| 0x0050 | XPT_RX_SEG_DROP | N | XPT | probability 1/65536 / count | Retransmissions |
| 0x0060 | FW_WATCHDOG | N | MGT | 0 / 0 | FAULT with FW_WATCHDOG, crash dump |
| 0x0061 | FW_ASSERT | N | MGT | 0 / 0 | FAULT with FW_ASSERT |
| 0x0070 | NVM_WRITE_FAIL | N | PLT | partition / count | CFG_PERSIST_FAILED, FW_FLASH_ERROR |
| 0x0080 | CRY_TAG_FAIL | S | CRY | count / 0 | TLS BAD_MAC, connection aborted |
| 0x0081 | CRY_ENGINE_ERR | S | CRY | count / 0 | TLS CRYPTO error |
| 0x0082 | RNG_HEALTH_FAIL | S | CRY | 0 / 0 | CRYPTO_FAULT health, fatal per SEC |
| 0x0083 | KEY_RAM_ECC | S | KEY | slot / 0 | Key unusable, SEC policy |
| 0x0090 | L2_RING_DMA_ERROR | N | HIF | ring / count | PKT 44 ring error handling |

- **EN-MGT-027** [MUST] Each fault id MUST produce the detection in its row (or the error the owning module specifies) and an audit entry (Section 6.4), and MUST have no effect outside the targeted block and the connections or queues that the fault necessarily affects. *Verify:* VER FI oracles O1-O7.

---

## 8. Reset levels and recovery

| Level | Trigger | Scope | Preserved |
|---|---|---|---|
| R1 link | RESET 1, RESET_CTRL LEVEL 1, MGT policy | PHY + MAC line side | Sockets, queues, configuration; TCP retransmits across it |
| R2 function | DEV_CTRL.ENABLE 1 -> 0, RESET 2, RESET_CTRL LEVEL 2, host watchdog ACTION 1, PCIe FLR, SPI reset sequence | HIF queues, SCE sockets and sessions, L2 rings, outstanding commands | Configuration, credentials, link, log, counters except per-socket |
| R3 device warm | RESET 3, RESET_CTRL LEVEL 3, host watchdog ACTION 2, fatal policy 1, FW activation | All except AO domain and sticky registers | Persisted configuration and credentials, sticky fatal capture, persisted log |
| POR | Power-on, brown-out | Everything | NVM contents |

Recovery-time bounds (VER OI-VER-14; measured from the trigger to the stated observable):

| Event | Observable | Bound |
|---|---|---|
| R1 | `RESET_STATUS.RESET_DONE` | <= `CAP4.RESET_TIMEOUT` x 100 ms, at most 500 ms |
| R1 | `DEV_STATUS.LINK_UP` again, partner ready | <= 1 s after RESET_DONE for SGMII/1000BASE-X/10GBASE-R; plus auto-negotiation time of an external copper PHY (<= 3 s) |
| R2 | RESET_DONE; queues may be re-created | <= `CAP4.RESET_TIMEOUT` x 100 ms, at most 500 ms |
| R2 | STATE = RUN after the host sets ENABLE | <= 100 ms |
| R3 / POR | STATE = READY | <= `CAP3.READY_TIMEOUT` x 100 ms, at most 2 s |
| FAULT + host R3 | STATE = READY, crash dump retained | <= 3 s |
| FW activation (immediate) | STATE = READY on the new image | <= 5 s |
| Network after READY | `IP4_READY` / `IP6_READY` with static configuration | <= 1 s after LINK_UP (DHCP and DAD durations excluded, per L3 20) |

- **EN-MGT-028** [MUST] The device MUST meet every bound of the recovery-time table; a bound expressed through a CAP field MUST hold for the value the device reports in that field. *Verify:* VER FI oracle O5 with the per-row observable.
- **EN-MGT-029** [MUST] R2 MUST abort all sockets and L2 rings and release all their buffers without affecting the link, configuration or credentials, and MUST NOT post CQEs to host memory after the reset begins. *Ref:* SCE EN-SCE-042, REG EN-REG-094.

---

## 9. Crash dump and recovery mode

### 9.1 Crash dump

On a fatal error (Section 7.3) the device writes a crash dump (registers, firmware task states, last 64 log entries,
IF-19 queues; no key material or plaintext) to a reserved NVM or RAM area; `CRASHDUMP_STATUS` reports it. The host
reads it with CRASHDUMP_READ in 64-byte multiples and clears it with CRASHDUMP_CLEAR.

- **EN-MGT-030** [MUST] A crash dump MUST survive R3 (and POR when stored in NVM) until CRASHDUMP_CLEAR and MUST contain no key material or TLS plaintext. *Ref:* EN-ARCH-013.

### 9.2 Recovery mode

If the active and alternate firmware images both fail verification, or the host requests it (strap or SEC procedure),
BOOT starts the recovery image: `FW_VER.RECOVERY_IMAGE` = 1, `DEV_STATUS.RECOVERY_MODE` = 1. Only the mailbox works and
only opcodes with Rec = Y in REG Table 9.3 are accepted (IDENTIFY, FWUP_*, CRASHDUMP_*, LOG_READ, HEALTH_GET, RESET,
SEC_ATTEST).

- **EN-MGT-031** [MUST] In recovery mode the device MUST accept a complete firmware update over the mailbox (Section 10) and MUST complete every opcode with Rec != Y with `INVALID_STATE`.

---

## 10. Firmware update (host-side flow)

### 10.1 Flow

```mermaid
sequenceDiagram
  participant H as Host (en_fw_update)
  participant D as Device (MGT + BOOT)
  H->>D: FWUP_STATUS (slots, versions)
  H->>D: FWUP_BEGIN(size, type)
  D-->>H: max chunk, target slot
  loop chunks in order
    H->>D: FWUP_DATA(offset, chunk)
  end
  H->>D: FWUP_END
  D-->>H: version, SVN (signature and rollback checked by BOOT, SEC 31)
  H->>D: FWUP_ACTIVATE(mode)
  Note over D: R3, boots new image in TRIAL
  H->>D: (bring-up, self-checks)
  H->>D: FWUP_CONFIRM
  Note over D: image COMMITTED
```

States (FWUP_STATUS RESULT0): 0 IDLE, 1 RECEIVING, 2 VERIFIED, 3 ACTIVATE_PENDING. Slot states per SEC 31: VALID,
TRIAL, COMMITTED, INVALID.

- **EN-MGT-032** [MUST] FWUP_DATA MUST be accepted only at offset = bytes received so far (else `FW_SEQUENCE_ERROR` with RESULT1 = expected offset) and only while RECEIVING; FWUP_END MUST verify the complete image through IF-22 before reporting SUCCESS. *Ref:* SEC 31 Section 10.
- **EN-MGT-033** [MUST] A new image booted in TRIAL MUST be rolled back to the previous COMMITTED image at the next R3 if FWUP_CONFIRM has not been received within `fw.confirm_timeout` (key 0x0807, default 600 s) of reaching READY; the rollback MUST be logged as an audit entry and reported with event FW_STATE.
- **EN-MGT-034** [MUST] An interrupted update (FWUP_ABORT, reset or power loss before FWUP_END succeeds) MUST leave the running and the COMMITTED images unchanged and bootable.

### 10.5 Attestation

SEC_ATTEST returns the SEC 31 attestation report over the host nonce, including the IF-22 `measurement` of the running
image and the lifecycle state. Format: SEC 31 (REG OI-REG-07).

### 10.6 Ownership transfer and test mode (host sequencing)

SEC 31 Sections 8.5 and 9.3 own the semantics; REG 40 Section 10.7 the encoding. Host sequence for an ownership
transfer: (1) current owner: SEC_OWNER_UNLOCK SUBOP 0, sign offline, SUBOP 1; (2) the device posts the CQE and performs
R3 (cause 12) into BL2 ownership mode: `DEV_STATUS.RECOVERY_MODE` = 1, `SEC_STATUS.OWNER_STATE` = UNLOCKED, mailbox
only; (3) new owner: SEC_OWNER_CLAIM SUBOP 0, sign, SUBOP 1 within `OWNER_WINDOW_S`; (4) R3 into the new owner's
firmware, `OWNER_STATE` = OWNED, new `OWNER_EPOCH`; (5) the host re-provisions credentials unless `KEEP_DATA`. Test
mode: SEC_TM_ENTER SUBOP 0 / 1 (lifecycle TEST only) sets `DEV_STATUS.TEST_MODE` = 1 after zeroization; SEC_TM_EXIT or
any reset ends it. Firmware images are signed, not encrypted (SEC 31 Section 10.2); no step of Section 10.1 decrypts.

- **EN-MGT-037** [MUST] MGT MUST post event STATE_CHANGE (REG Section 12) and an IF-19 event (OWNER_UNLOCKED, OWNER_CLAIMED, TM_ENTERED, TM_EXITED, severity WARN) for every ownership and test-mode change, and the host management library MUST treat `OWNER_STATE` = UNLOCKED with `RECOVERY_MODE` = 1 as "ownership window open", not as a failure. *Ref:* SEC EN-SEC-165, EN-SEC-145.

---

## 11. Power and module EEPROM

POWER_CTRL P0: 1 allow IDLE, 2 enter SLEEP (wake on host access or WoL), 3 wake, 4 disallow IDLE. Socket and queue
retention in IDLE/SLEEP: REG OI-REG-05. MODULE_EEPROM_READ reads SFP EEPROM pages 0xA0/0xA2 through IF-27 (64-byte
transfers); event MODULE_CHANGE (REG 0x0207) reports insertion and removal.

---

## 12. IF-17 timer budget

ARCH EN-ARCH-023 assigns MGT 8 IF-17 timers. MGT multiplexes all its deadlines onto them:

| Timer | Use |
|---|---|
| 1 | Housekeeping tick, 100 ms: DEV_HEARTBEAT, host watchdog accounting, telemetry sampling (multiple of the tick) |
| 2 | Command deadline list: earliest TIMEOUT_MS / class-X bound of outstanding IF-15 commands (mailbox and admin) |
| 3 | Firmware update: session idle timeout and TRIAL confirm timeout (one active at a time) |
| 4 | Daily tasks: credential expiry check (Section 4.9) |
| 5 | NVM write-behind: log persistence and CONFIG_SAVE retries |
| 6 | Reset / quiesce supervision (IF-21 quiesce timeout) |
| 7 | Module and sensor polling (SFP presence, DDM) |
| 8 | Spare (error-injection durations; trace flush) |

- **EN-MGT-035** [MUST] MGT MUST NOT have more than 8 IF-17 timers armed at any time, keeping additional deadlines on sorted lists served by the timers above. *Ref:* EN-ARCH-023.

---

## 13. Open issues

| ID | Issue | Assumption in this draft | Needs |
|---|---|---|---|
| OI-MGT-01 | Recovery-time bounds (Section 8) depend on MEM 13 boot timing and PHY auto-negotiation. | Numbers as stated; within VER defaults (1 s link, 5 s device). | Hardware Engineer, Verification Engineer |
| OI-MGT-02 | `FEAT_SNTP` (off in v1) behaviour when enabled: server selection, NTS. | Keys 0x0901/0x0902 reserved; no behaviour in v1. | Protocol Stack Engineer |
| OI-MGT-03 | Record layouts for snapshots 4-7 (XPT, NET) are owned by those modules and not yet defined as host-visible records; snapshot 8 TLS_SESSIONS is answered by TLS 30 Section 15.6. | Serialized owner info structs per EN-IFC-006. | Protocol Stack Engineer |
| OI-MGT-04 | Fault-id hooks and class N/S split (Table 7.6). | As listed; same as REG OI-REG-19. | Hardware Engineer, Security Engineer |
| OI-MGT-05 | `fw.confirm_timeout` default 600 s. | Resolved: SEC 31 v0.2.1 Section 10.4 accepts 600 s as the TRIAL rollback deadline (no auto-commit). | none |
| OI-MGT-06 | L2 path shared-MAC mode with a shared IP address relied on the OS honouring a port split. | Withdrawn: shared-MAC mode removed (SEC EN-SEC-217, Section 4.10). | none |
| OI-MGT-07 | Log persistence size (32 entries) and NVM wear. | As stated. | Hardware Engineer |
