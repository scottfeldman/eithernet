# 31 — Device Security (SEC)

| Field | Value |
|-------|-------|
| Module ID | SEC |
| File | spec/31-security.md |
| Owner | Security Engineer |
| Status | DRAFT v0.1 (2026-12-04) — not yet reviewed by Project Lead |
| Depends on | ARCH (00), IFC (01), HIF (12), MEM (13), REG (40), API (41), MGT (42), VER (50) |
| Consumers | TLS (30), MGT (42), HIF (12), boot/platform (13) |
| Requirement prefix | `EN-SEC-NNN` |
| Open-issue prefix | `OI-SEC-NN` |

> **Alignment note.** When this draft was written, `spec/` held no ARCH, IFC, HIF, MEM or REG files.
> Hardware blocks, register offsets, OTP sizes, and interface notation below are **[ASSUMPTION]**
> or **[PROPOSED → owner]** and are tracked in §17. The owning spec wins once it lands.

Conventions per PROJECT.md: RFC 2119; every MUST has an ID; registers little-endian; wire and signed
image fields big-endian **except where stated** (image header fields are little-endian to match the
register/memory convention — see §10.2); LSB = bit 0; no code.

---

## 1. Scope and blocks

SEC defines the device's security subsystem and the security properties of boot, update, debug and
lifecycle. Blocks (names proposed to ARCH):

| Block | Function |
|-------|----------|
| `CE` | Crypto engines: symmetric (AES-GCM, ChaCha20-Poly1305), hash/HMAC/HKDF (SHA-256/384), public-key accelerator `PKA` (ECC P-256/P-384, X25519, Ed25519, RSA) |
| `TRNG` | Physical entropy source + health tests |
| `DRBG` | NIST SP 800-90A CTR_DRBG (AES-256) |
| `KS` | Key store: secure key RAM, key slots, wrapping, policy enforcement |
| `OTP` | One-time-programmable fuses: root-of-trust hashes, HUK, lifecycle, anti-rollback counters |
| `SROM` | Immutable boot ROM (first-stage verifier) |
| `SCTL` | Security controller: lifecycle FSM, debug gate, tamper/fault sensors, zeroization |

```mermaid
flowchart LR
  subgraph SEC[Security subsystem - isolated domain]
    SCTL[SCTL lifecycle/debug/tamper]
    OTP[(OTP / eFuse)]
    TRNG --> DRBG
    KS[Key store + secure key RAM]
    CE[CE: AES-GCM, ChaCha, SHA2/HMAC/HKDF]
    PKA[PKA: ECC/RSA]
    SROM[Boot ROM]
    OTP --> KS
    OTP --> SCTL
    KS -. key bus, no CPU read .-> CE
    KS -. key bus .-> PKA
    DRBG --> KS
  end
  FW[Main firmware CPU: TLS, TCP, MGT] -->|IF-CE / IF-KS / IF-RNG cmd queues| SEC
  HOSTIF[Host interface - HIF/12] -->|mailbox, DMA| FW
  SROM --> FW
  DBG[JTAG/SWD] --> SCTL
```

## 2. Security objectives and trust assumptions

| # | Objective |
|---|-----------|
| O1 | Private keys and TLS secrets are never disclosed, even to the host or to device firmware outside SEC. |
| O2 | Only firmware signed by an authorized key runs; older vulnerable firmware cannot be reinstalled. |
| O3 | Each device has a unique, attestable cryptographic identity. |
| O4 | Network peers cannot compromise the device or the host through the device. |
| O5 | A failed update never bricks the device. |
| O6 | Production devices cannot be debugged without authorized, secret-destroying unlock. |

Trust assumptions:

- The **host** is trusted to *configure* the device (it owns the sockets) but not to *read secrets*. A compromised host can misuse keys (e.g., sign with them via TLS) but cannot extract them.
- **SROM and OTP** are immutable and trusted.
- Main firmware is trusted only after verification; SEC enforces key policy even against main firmware (defense in depth: a firmware bug in TLS/TCP parsing must not yield private-key bytes).
- The network is fully hostile.

## 3. Algorithms

| Purpose | Algorithm | Strength |
|---------|-----------|----------|
| Bulk AEAD | AES-128/256-GCM; ChaCha20-Poly1305 (OI-SEC-01) | 128/256 |
| Hash / MAC / KDF | SHA-256, SHA-384, HMAC, HKDF (RFC 5869), SP 800-108 KDF in counter mode (HMAC-SHA-256) | |
| Key agreement | X25519, ECDH P-256, P-384 | 128/192 |
| Signatures | ECDSA P-256/P-384 (sign+verify), Ed25519 (verify; sign MAY), RSA-PSS / PKCS#1 v1.5 verify 2048–4096; RSA sign MAY | |
| Key wrap | AES-256-GCM (wrapped blob §6.5); AES-KW (RFC 3394) MAY | 256 |
| Firmware signing | ECDSA P-384 with SHA-384 | 192 |
| DRBG | CTR_DRBG AES-256 with derivation function | 256 |

- **EN-SEC-001** All algorithms in this table marked for signing, key agreement, wrapping and DRBG MUST be implemented inside SEC (CE/PKA/DRBG), not in general firmware.
- **EN-SEC-002** The device MUST NOT implement or expose MD5, SHA-1, DES/3DES, RC4, or RSA < 2048 for any security function.

## 4. Crypto engines (CE, PKA)

### 4.1 Functional requirements

- **EN-SEC-010** CE MUST provide AES-GCM (128/256-bit keys, 96-bit IV, 128-bit tag) and SHA-256/384 with HMAC and HKDF-Extract/Expand(-Label).
- **EN-SEC-011** CE MUST sustain line-rate bulk AEAD: ≥ 1 Gb/s full-duplex (2 Gb/s aggregate) AES-128-GCM at 1500-byte MTU-sized TLS records for the 1G baseline, and ≥ 10 Gb/s full-duplex for the 10G option.
- **EN-SEC-012** PKA MUST provide ECDSA sign/verify and ECDH on P-256 and P-384, X25519, and RSA public-key verification (2048–4096); it MUST achieve ≥ 50 P-256 ECDSA signs/s plus ≥ 100 ECDHE/s concurrently (supports EN-TLS handshake-rate target, TLS §16).
- **EN-SEC-013** CE/PKA MUST accept keys only by KS slot handle over the internal key bus; there MUST be no register or memory path from which CE/PKA key registers can be read back.
- **EN-SEC-014** CE MUST support at least `CE_CHANNELS` = 8 independent command channels, and each operation MUST be tagged with a requester domain (TLS session ID / BOOT / MGT) so results route only to the requester.
- **EN-SEC-015** Each engine MUST run known-answer self-tests (KATs) at power-up before first use and on demand via MGT; on KAT failure, SEC MUST enter `SEC_FAULT` and refuse all crypto operations, reported to MGT.
- **EN-SEC-016** ECDSA signing MUST use deterministic nonces with additional randomness (RFC 6979 §3.6 hedged) or DRBG nonces, and MUST verify each signature it produces before release (fault countermeasure, §12).

### 4.2 Command descriptor (IF-CE) **[PROPOSED; queue transport per IFC/01]**

32-byte command descriptor, little-endian (internal on-chip structure):

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 1 | opcode | see table below |
| 1 | 1 | flags | bit0 LAST (final chunk), bit1 IN_PLACE, bit2 OUT_TO_KS (result is a key → new slot), bits7:3 reserved=0 |
| 2 | 2 | domain_id | requester (session/BOOT/MGT) |
| 4 | 4 | key_handle | KS handle (0 = none) |
| 8 | 4 | in_buf | buffer reference (MEM BufRef) |
| 12 | 4 | in_len | |
| 16 | 4 | out_buf | BufRef or 0 |
| 20 | 4 | aux_buf | AAD / IV / label / public key / signature |
| 24 | 2 | aux_len | |
| 26 | 2 | out_len_or_policy | output length, or KS policy template ID when OUT_TO_KS |
| 28 | 4 | tag | opaque, echoed in completion |

Completion (16 bytes): tag(4), status(2), out_len(4), new_key_handle(4), reserved(2).

| Opcode | Operation | Key handle | Output |
|--------|-----------|-----------|--------|
| 0x01/0x02 | AEAD_SEAL / AEAD_OPEN (alg from key attrs) | traffic key | ciphertext+tag / plaintext or AUTH_FAIL |
| 0x10–0x13 | HASH_INIT/UPDATE/FINAL/CLONE (ctx in SEC) | — | digest |
| 0x18 | HMAC | MAC key | MAC (public) |
| 0x20 | HKDF_EXTRACT | IKM key (or 0) + salt key | new KS handle |
| 0x21 | HKDF_EXPAND_LABEL | PRK | new KS handle, or public output only if key policy has `DERIVE_PUBLIC` (Finished verify_data, exporter) |
| 0x30 | ECDH_KEYGEN | — | new ephemeral private handle + public key |
| 0x31 | ECDH_DERIVE | ephemeral private | new shared-secret handle |
| 0x38 | SIGN | private key | signature |
| 0x39 | VERIFY | — (public key in aux) | OK / FAIL |
| 0x40 | WRAP / 0x41 UNWRAP | KEK | wrapped blob / new handle |
| 0x50 | RNG_GET | — | random bytes |
| 0xF0 | SELFTEST | — | status |

Status codes: 0 OK, 1 AUTH_FAIL, 2 BAD_HANDLE, 3 POLICY_DENIED, 4 BAD_PARAM, 5 BUSY, 6 SEC_FAULT, 7 RNG_FAIL.

- **EN-SEC-017** CE MUST enforce the KS policy of every key handle on every operation (usage flags, algorithm binding, domain binding) and return POLICY_DENIED on violation.

## 5. Random number generation and time services

### 5.1 Entropy source (TRNG)

- **EN-SEC-020** The device MUST include a physical noise source designed and characterized per NIST SP 800-90B, with a documented min-entropy estimate per raw sample (target ≥ 0.5 bit/bit before conditioning).
- **EN-SEC-021** TRNG output MUST be conditioned by a vetted conditioning function (SP 800-90B §3.1.5, e.g., AES-CBC-MAC or SHA-256) before seeding the DRBG.

### 5.2 Health tests

- **EN-SEC-022** The TRNG MUST implement continuous Repetition Count Test and Adaptive Proportion Test (SP 800-90B §4.4) with cut-offs derived for false-positive rate α = 2^-30 (α = 2^-40 for the adaptive test in hardware is acceptable), plus start-up tests over ≥ 1024 samples.
- **EN-SEC-023** On health-test failure the TRNG MUST stop supplying entropy, set `TRNG_FAIL`, and the DRBG MUST refuse to generate until a successful reseed; persistent failure (3 consecutive) MUST place SEC in `SEC_FAULT`.
- Raw-sample access for characterization: allowed only in lifecycle `TEST` (§9).

### 5.3 DRBG

- **EN-SEC-024** The DRBG MUST be CTR_DRBG with AES-256 and derivation function (SP 800-90A Rev.1), instantiated with ≥ 384 bits of conditioned entropy plus a nonce and a personalization string containing the device unique ID.
- **EN-SEC-025** The DRBG MUST reseed from the TRNG at least every 2^20 generate requests and at least every 60 s of operation, and MUST support prediction-resistance requests for long-term key generation.
- **EN-SEC-026** All key generation (device identity, credential keys, ephemeral ECDHE, STEK, IVs/nonces requiring unpredictability) MUST use the DRBG; firmware MUST NOT implement its own PRNG for security purposes.
- `RNG_GET` serves public randoms (e.g., ClientHello.random) to firmware; max 256 bytes per request.

### 5.4 Interface IF-RNG

`rng_get(len ≤ 256) -> bytes | RNG_FAIL`; `rng_status() -> {healthy, reseed_count, last_fail}`; failures reported to MGT.

### 5.5 Monotonic counters

- **EN-SEC-027** SEC MUST provide at least 4 monotonic counters that never decrease across power cycles: 2 OTP-backed anti-rollback counters (§8.4) and ≥ 2 flash-backed (authenticated by KS-derived MAC, rollback-protected by an OTP-anchored epoch) for last-known-good time and audit sequence.

### 5.6 Trusted time **[ASSUMPTION; owner MGT/42 or L3/20 for SNTP]**

SEC exposes `time_now()` used by TLS §10.3: time is set by the host via an authenticated management command or by an on-device SNTP/NTS client (TBD, OI-SEC-07); SEC stores the last-known-good time in a monotonic counter so time never goes backwards across reboots below that floor.

- **EN-SEC-028** `time_now()` MUST report `trusted=false` until time has been set since boot, and MUST never return a value below the stored last-known-good floor.

## 6. Key store (KS) and key hierarchy

### 6.1 Key classes and attributes

| Class | Examples | Lifetime | Exportable |
|-------|----------|----------|-----------|
| ROOT | HUK (hardware unique key), from OTP or PUF | permanent | never |
| DERIVED_KEK | Storage KEK, Identity-derivation key, Debug-auth key | per boot (re-derived) | never |
| IDENTITY | DevID private key (factory) | device life | never |
| CREDENTIAL | host-generated TLS keys, external PSKs | until deleted | never |
| SERVICE | STEK, audit MAC key | rotated | never |
| EPHEMERAL_SECRET | ECDHE privs, TLS secrets, traffic keys | single session | never (public outputs only via DERIVE_PUBLIC) |
| PUBLIC | trust anchors, public keys | — | yes |

- **EN-SEC-030** Keys of any class other than PUBLIC MUST NOT be exportable in plaintext: KS MUST offer no command, register, DMA path, debug path or telemetry path that reveals non-PUBLIC key bytes outside SEC.
- **EN-SEC-031** Key attributes (class, algorithm, usage flags, domain binding, persistence, exportable=0) MUST be fixed at key creation and MUST NOT be relaxable afterwards; only restriction (e.g., disable) is permitted.
- **EN-SEC-032** KS MUST support ≥ 16 persistent CREDENTIAL slots, ≥ 4 SERVICE slots, and ≥ (`TLS_MAX_SESSIONS` × 12) EPHEMERAL slots (assumed 768 for 64 sessions) in secure key RAM not addressable by the main CPU.

Usage flags (u16, LSB = bit 0): 0 ENCRYPT, 1 DECRYPT, 2 SIGN, 3 VERIFY, 4 DERIVE, 5 DERIVE_PUBLIC, 6 KEY_AGREE, 7 WRAP, 8 UNWRAP, 9 MAC, 10 TLS_ONLY (usable only by TLS domain), 11 BOOT_ONLY, 12–15 reserved.

### 6.2 Hierarchy

```mermaid
flowchart TD
  HUK[HUK 256-bit - OTP/PUF, SEC-only] -->|SP800-108 KDF 'EN-STORAGE'| SKEK[Storage KEK]
  HUK -->|KDF 'EN-IDENTITY'| IDS[Identity seed]
  HUK -->|KDF 'EN-DEBUG'| DBGK[Debug-auth verifier binding]
  IDS -->|DRBG-seeded keygen at manufacture| DEVID[DevID key P-384]
  SKEK -->|AES-256-GCM wrap| BLOBS[Persisted wrapped keys in flash: DevID, credentials, PSKs, STEK]
  OTPROT[OTP: ROTPK hashes x4, revocation bits] --> BOOT[Secure boot verify]
```

- **EN-SEC-033** The HUK MUST be unique per device, generated from an on-die TRNG or PUF (never injected by a tester in a way that leaves a copy outside the device), and readable only by the KS KDF hardware.
- **EN-SEC-034** Derived keys MUST be derived with SP 800-108 KDF (HMAC-SHA-256, counter mode) using distinct labels per purpose and including the lifecycle state in the context, so keys derived in TEST/RMA differ from those in SECURED.

### 6.3 Key slot descriptor (internal, little-endian, 16 bytes metadata)

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | handle (bits 31:24 generation, 23:0 index) |
| 4 | 1 | class |
| 5 | 1 | algorithm (1 AES-128, 2 AES-256, 3 ChaCha20, 4 HMAC-SHA256, 5 HMAC-SHA384, 0x10 P-256, 0x11 P-384, 0x12 X25519, 0x13 Ed25519, 0x20 RSA-2048, 0x21 RSA-3072, 0x22 RSA-4096) |
| 6 | 2 | usage flags |
| 8 | 2 | domain_id (0 = any permitted domain of class) |
| 10 | 1 | flags: bit0 PERSISTENT, bit1 DISABLED, bit2 FACTORY (host cannot delete) |
| 11 | 1 | reserved = 0 |
| 12 | 4 | material pointer (secure key RAM, not CPU-addressable) |

- **EN-SEC-035** Handles MUST include a generation counter so a stale handle after deletion/reuse is rejected (BAD_HANDLE).

### 6.4 Persistence

- **EN-SEC-036** Persistent non-PUBLIC keys MUST be stored outside SEC only as blobs wrapped with the Storage KEK using AES-256-GCM, with the key attributes as authenticated data; tampered blobs MUST fail to load.
- **EN-SEC-037** Persistent credential/trust-store metadata (TLS §12) MUST be integrity-protected (MAC with a KS-derived key) and bound to the audit monotonic counter to detect rollback of deletions.

### 6.5 Wrapped key blob format (big-endian, for import/export between SEC and storage or factory)

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | magic `"ENKB"` |
| 4 | 1 | version = 1 |
| 5 | 1 | wrap_alg (1 = AES-256-GCM) |
| 6 | 2 | wrapping key ID (0 = device Storage KEK, 1 = factory transport key (ECDH-derived), others reserved) |
| 8 | 16 | attributes (§6.3 bytes 4–11 + 8 reserved) |
| 24 | 12 | IV |
| 36 | 2 | ciphertext length N |
| 38 | N | ciphertext of key material |
| 38+N | 16 | GCM tag (AAD = bytes 0..37) |

Factory/fleet import uses wrapping key ID 1: an ephemeral ECDH (P-384) between a provisioning HSM and the device's DevID or a dedicated provisioning key, so plaintext keys never cross the host interface.

### 6.6 Access control

- **EN-SEC-038** KS MUST enforce domain binding: EPHEMERAL keys bound to one TLS session ID; TLS_ONLY keys usable only by the TLS domain; BOOT_ONLY keys usable only before the boot-complete latch is set.
- **EN-SEC-039** Host commands that create, delete or import keys and credentials MUST require the host privilege `CRED_ADMIN`. **[PROPOSED → HIF/12 + REG/40]**: the host interface carries a privilege level per mailbox/queue (e.g., a separate admin mailbox that the host OS can restrict to privileged software, optionally locked after boot via `ADMIN_LOCK` register until reset).

### 6.7 Zeroization

- **EN-SEC-040** SEC MUST zeroize EPHEMERAL keys on session end, all secure key RAM on reset, on entering `SEC_FAULT`, on tamper detection, and on lifecycle transition to RMA or DECOMMISSIONED; zeroization MUST complete before the triggering event is acknowledged.
- **EN-SEC-041** A host-invoked `SEC_ZEROIZE_ALL` command (CRED_ADMIN) MUST destroy all CREDENTIAL and SERVICE keys and their persisted blobs (FACTORY identity is retained unless `include_identity=1` and lifecycle permits).

## 7. Device identity and certificate provisioning

- **EN-SEC-050** Each device MUST hold a factory DevID (IEEE 802.1AR-style) key pair (ECDSA P-384, IDENTITY class, FACTORY flag) generated on-device during manufacturing, and a DevID certificate issued by the manufacturer CA via an on-device CSR.
- **EN-SEC-051** The DevID private key MUST NOT ever exist outside SEC, including during manufacturing.
- **EN-SEC-052** The device MUST offer an attestation command (`SEC_ATTEST(nonce[32])`) returning a signature by the DevID over {nonce, lifecycle state, firmware version and measurement (SHA-384 of verified images), anti-rollback counters, OTP config digest}.
- Operational (LDevID / application) credentials are created by the host per TLS §12 (`CRED_KEY_GENERATE` + `CRED_CSR_CREATE`), optionally using DevID-signed attestation to prove to the issuing CA that the key is device-resident.
- Manufacturing flow (state PROVISIONING): (1) HUK generation → (2) DRBG self-test → (3) DevID keygen → (4) CSR out → (5) DevID cert in → (6) ROTPK hashes and lifecycle burned → (7) transition to SECURED.

## 8. Secure boot

### 8.1 Chain of trust

```mermaid
sequenceDiagram
  participant ROM as SROM (immutable)
  participant OTP
  participant BL as BL2 bootloader (flash, signed)
  participant FW as Main firmware (slot A/B, signed)
  ROM->>OTP: read ROTPK hash[i], revocation bits, lifecycle, AR counters
  ROM->>BL: load, verify header + ECDSA-P384 sig with ROTPK, check AR
  ROM->>BL: jump (BL measurement recorded)
  BL->>FW: select slot (A/B state), verify sig + AR, decrypt if encrypted
  BL->>FW: lock BOOT_ONLY keys, set boot-complete latch, jump
```

- **EN-SEC-060** SROM MUST be immutable mask ROM and MUST be the only code executed out of reset.
- **EN-SEC-061** SROM MUST verify the BL2 image signature (ECDSA P-384 / SHA-384) against a root public key whose SHA-384 hash matches a non-revoked ROTPK slot in OTP before executing any BL2 instruction.
- **EN-SEC-062** OTP MUST hold ≥ 4 ROTPK hash slots with per-slot revocation fuses; revocation of slot i MUST be possible only by a signed command from firmware verified under a non-revoked slot.
- **EN-SEC-063** Each boot stage MUST verify the next stage's signature, image type, hardware compatibility ID and anti-rollback version before transferring control; verification MUST cover the full image including header, and code MUST execute from the same copy that was verified (no TOCTOU re-read from flash).
- **EN-SEC-064** On verification failure in SECURED state, the boot stage MUST NOT execute the image and MUST try the alternate slot, then enter recovery mode (§10.5); it MUST NOT fall back to unsigned code.
- **EN-SEC-065** Boot measurement (SHA-384 of each verified image) MUST be recorded in SEC for attestation (§7).
- **EN-SEC-066** Before main firmware starts, the bootloader MUST set the one-way boot-complete latch, after which BOOT_ONLY keys and OTP-write paths are inaccessible until reset.
- In lifecycle RAW/TEST, signature failures MAY be bypassed only via the TEST state rules (§9).

### 8.2 Image signing keys

- Two-level signing: ROTPK (offline HSM) signs a **key manifest** that authorizes image-signing keys (with key-usage and validity version range); image-signing keys sign images. This allows rotation without burning OTP.
- **EN-SEC-067** Signing private keys MUST be held in an HSM; the spec requires the image tooling to support M-of-N authorization for ROTPK use (process requirement for VER/Project Lead).

### 8.3 Optional firmware confidentiality

Images MAY be encrypted (AES-256-GCM) under a key derived from HUK ('EN-FWENC') or a fleet key wrapped to the device; signature is over the plaintext and header (sign-then-encrypt) — OI-SEC-04.

### 8.4 Anti-rollback

- **EN-SEC-068** Each image header MUST carry a 32-bit security version (SVN); boot MUST refuse any image whose SVN is lower than the OTP anti-rollback counter for its image type.
- **EN-SEC-069** The OTP anti-rollback counter MUST advance (thermometer-coded fuses, ≥ 64 increments per image type for BL2 and main firmware) only after the new image has booted successfully and been committed (§10.4), and only when the image header requests it (SVN > counter).

## 9. Lifecycle states

| State | Debug | Secure boot | Keys | Entry |
|-------|-------|-------------|------|-------|
| RAW | open | not enforced | none | wafer |
| TEST | open (full) | not enforced; test images allowed | test-derived only (different KDF context) | RAW → TEST by tester |
| PROVISIONING | restricted (no CPU halt in SEC) | enforced | HUK, DevID generation | TEST → PROVISIONING (fuse) |
| SECURED | locked; authenticated unlock only for non-secret debug (§11) | enforced | all | PROVISIONING → SECURED (fuse) |
| RMA | open after secrets destroyed | enforced for ROM→BL2 | all CREDENTIAL/IDENTITY/SERVICE destroyed; HUK-derived keys differ | SECURED → RMA by signed RMA token + local command |
| DECOMMISSIONED | locked | — | all destroyed; crypto services disabled | any → DECOMMISSIONED |

```mermaid
stateDiagram-v2
  [*] --> RAW
  RAW --> TEST
  TEST --> PROVISIONING
  PROVISIONING --> SECURED
  SECURED --> RMA: signed RMA token
  RMA --> DECOMMISSIONED
  SECURED --> DECOMMISSIONED
  PROVISIONING --> DECOMMISSIONED
```

- **EN-SEC-070** Lifecycle state MUST be encoded in OTP such that transitions are one-way (forward only) and any single-fuse fault resolves to the more restrictive state.
- **EN-SEC-071** Transition SECURED → RMA MUST require an RMA token signed by a manufacturer RMA key bound to the device unique ID, and MUST zeroize and render unrecoverable all IDENTITY, CREDENTIAL and SERVICE keys before debug is opened.
- **EN-SEC-072** Production firmware MUST refuse to operate network-facing TLS in TEST or RAW state, unless the image is a signed test image (debug features, key logging) — and such images MUST NOT boot in SECURED.
- Lifecycle state is readable by the host (REG status register, **[PROPOSED → REG/40]**) and included in attestation.

## 10. Firmware update

### 10.1 Flow

```mermaid
sequenceDiagram
  participant H as Host driver
  participant FW as Running firmware (slot A)
  participant BL as Bootloader
  H->>FW: FWUP_BEGIN(size, type)
  H->>FW: FWUP_DATA(offset, chunk) ... (writes slot B)
  H->>FW: FWUP_END
  FW->>FW: verify header, sig, SVN >= OTP AR, HW ID; mark B PENDING
  H->>FW: FWUP_ACTIVATE (reset)
  BL->>BL: boot B as TRIAL (attempts=3), watchdog armed
  FW->>BL: (new fw self-test OK + host FWUP_CONFIRM or auto-confirm timer) -> COMMIT B, advance AR if requested
  Note over BL: on watchdog/3 failed attempts -> revert to A
```

### 10.2 Image header (little-endian, 256 bytes, followed by payload and signature block)

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | magic `0x4E455745` ("EWEN") |
| 4 | 2 | header version = 1 |
| 6 | 2 | image type (1 BL2, 2 main FW, 3 CE microcode, 4 recovery) |
| 8 | 4 | hardware compatibility ID |
| 12 | 4 | security version (SVN) |
| 16 | 4 | firmware version (major.minor.patch.build, 8 bits each) |
| 20 | 4 | payload length |
| 24 | 4 | load address |
| 28 | 4 | entry offset |
| 32 | 4 | flags: bit0 ENCRYPTED, bit1 ADVANCE_AR, bit2 TEST_IMAGE, bits31:3 reserved = 0 |
| 36 | 4 | signing key ID (index in key manifest) |
| 40 | 48 | SHA-384 of payload |
| 88 | 12 | encryption IV (if ENCRYPTED) |
| 100 | 8 | build timestamp (UTC seconds) — floor for TLS BUILD_TIME_FLOOR |
| 108 | 148 | reserved = 0 |

Signature block (after payload): key manifest (variable, signed by ROTPK) ‖ signature over header ‖ payload-hash (ECDSA P-384, r‖s 96 bytes, big-endian integers).

### 10.3 Requirements

- **EN-SEC-080** The device MUST accept firmware only via the authenticated update path; images MUST be fully verified (signature, HW ID, image type, SVN ≥ AR counter, reserved fields zero) before being marked PENDING.
- **EN-SEC-081** The device MUST keep two firmware slots (A/B) for main firmware so that the running image is never overwritten during update.
- **EN-SEC-082** A newly activated image MUST boot in TRIAL state with a bounded attempt count (default 3) and an armed hardware watchdog; if it does not reach COMMIT, the bootloader MUST revert to the previous committed slot.
- **EN-SEC-083** The AR counter MUST be advanced only after COMMIT (EN-SEC-069), so revert remains possible until then.
- **EN-SEC-084** Firmware update commands MUST require host privilege `FW_ADMIN` **[PROPOSED → REG/40]** and be logged to MGT with old/new version and SVN.
- **EN-SEC-085** Downgrade to a lower firmware version with SVN ≥ AR counter MAY be allowed by policy (`FWUP_ALLOW_DOWNGRADE`, default 0); downgrade below the AR counter MUST be impossible.
- Slot state record (in flash, MAC-protected): per slot {state ∈ EMPTY, PENDING, TRIAL, COMMITTED, INVALID; attempts; version; SVN}.

### 10.4 Commit

COMMIT occurs when the new firmware passes its power-on self-tests (CE KATs, DRBG instantiate, network bring-up) and either the host issues `FWUP_CONFIRM` or `FWUP_AUTOCONFIRM_S` (default 0 = host confirm required) elapses.

### 10.5 Recovery

- **EN-SEC-086** If no slot verifies, the device MUST enter recovery mode: a minimal signed recovery image (or SROM-resident loader) exposing only the host-interface firmware-download command set; networking and TLS MUST be disabled in recovery mode.
- **EN-SEC-087** Recovery images MUST pass the same signature and anti-rollback checks as normal images.

## 11. Debug lockdown

- **EN-SEC-090** In SECURED state, JTAG/SWD and any manufacturing test or scan interface MUST be disabled in hardware out of reset (fail-closed), with no software-only enable path.
- **EN-SEC-091** Authenticated debug unlock in SECURED MUST use a challenge-response: SCTL emits a 32-byte DRBG nonce + device ID; unlock requires an ECDSA P-384 signature by a debug-authorization key whose public key hash is in OTP; the unlock MUST be scoped (main CPU only) and MUST never grant access to SEC internals, secure key RAM, OTP secrets or the HUK; unlock persists only until reset.
- **EN-SEC-092** Any debug unlock in SECURED MUST be recorded (audit monotonic counter + MGT event) and MUST be reflected in attestation.
- **EN-SEC-093** Scan chains MUST exclude or reset key-holding flops when scan mode is entered.
- **EN-SEC-094** Production firmware MUST NOT expose an interactive shell on UART/console, and no log or telemetry output MUST contain secret material (see also EN-TLS-062 for key logging).

## 12. Side-channel and fault-injection considerations

- **EN-SEC-100** All operations on secret data (AES, GHASH, ChaCha/Poly1305, HMAC, ECC scalar multiplication, ECDSA, RSA private ops, MAC/tag/Finished/binder comparisons, padding/record parsing where secret-dependent) MUST be constant-time with respect to secrets: no secret-dependent branches, memory addresses, or variable-latency instructions.
- **EN-SEC-101** ECC scalar multiplication MUST use a regular ladder/fixed-window algorithm with scalar blinding and projective coordinate randomization; RSA private operations (if implemented) MUST use exponent and base blinding.
- **EN-SEC-102** AES hardware MUST include first-order DPA countermeasures (masking or equivalent) for keys of IDENTITY, CREDENTIAL and SERVICE class; TLS traffic keys SHOULD use the same engine.
- **EN-SEC-103** SEC MUST include voltage, clock-glitch and temperature sensors; triggering MUST cause zeroization of secure key RAM and reset (configurable alarm vs reset only for temperature).
- **EN-SEC-104** Security-critical decisions in SROM/BL2 (signature result, lifecycle, debug enable) MUST be fault-hardened: redundant checks with non-trivial encodings (e.g., 32-bit Hamming-distant constants for true/false), and control-flow integrity counters.
- **EN-SEC-105** Signature generation MUST be followed by verification (EN-SEC-016) and RSA-CRT results verified, to defeat fault attacks that leak keys.
- Timing side channel via network: TLS processing time for invalid vs valid records (bad MAC, bad padding in 1.2 — AEAD only, so no CBC padding oracle) must not differ observably; covered by EN-SEC-100.
- Shared-resource channels: CE scheduling between sessions should not leak one session's data lengths beyond what TCP already reveals (informative; no extra requirement).

## 13. Host isolation and memory protection

- **EN-SEC-110** Host DMA MUST be restricted by the host interface to host-designated buffer regions; the device MUST NOT allow host-initiated reads of device internal memory except explicitly shared queues/buffers **[PROPOSED → HIF/12, MEM/13]**.
- **EN-SEC-111** All host mailbox commands MUST be length- and range-checked before processing; malformed commands MUST fail without side effects.
- **EN-SEC-112** Main firmware MUST run with an MPU/MMU configuration enforcing W^X and separating network-parsing tasks (TCP/TLS/L3) from management and credential handling **[ASSUMPTION ARCH/00]**.
- **EN-SEC-113** Plaintext socket data for one connection MUST NOT be readable by another connection's context; buffers MUST be cleared on release when they held plaintext or handshake data.

## 14. Threat model

### 14.1 Assets

| ID | Asset | Property |
|----|-------|----------|
| A1 | HUK, Storage KEK, derived keys | C, I |
| A2 | DevID private key, credential private keys, PSKs, STEK | C, I |
| A3 | TLS session secrets and traffic keys | C |
| A4 | Plaintext application data (both directions) | C, I |
| A5 | Firmware images and boot chain | I, authenticity |
| A6 | OTP config: ROTPK hashes, lifecycle, AR counters | I |
| A7 | Trust stores, credential metadata, time | I |
| A8 | Device availability / host availability | A |
| A9 | Host memory (reachable via DMA) | C, I |

### 14.2 Adversaries

| ID | Adversary | Capability |
|----|-----------|-----------|
| X1 | Remote network attacker | Full MITM on Ethernet; arbitrary packets; off-path flooding |
| X2 | Malicious TLS peer | Valid TLS endpoint sending adversarial handshakes/certs/records |
| X3 | Compromised or malicious host software | Arbitrary mailbox commands and DMA within its HIF rights |
| X4 | Physical attacker (low-cost) | Flash read/write, debug port probing, bus sniffing, power cycling |
| X5 | Physical attacker (lab) | Glitching, power/EM side channels, decapsulation |
| X6 | Supply chain / insider | Factory access, signing-infrastructure compromise |
| X7 | Malicious update source | Supplies crafted or old images through host |

### 14.3 Attack surfaces

S1 Ethernet ingress (L2–L4 parsers, TLS record/handshake/X.509/ASN.1 parsers); S2 host mailbox and DMA; S3 firmware update path; S4 external flash; S5 debug/test/scan ports, UART; S6 power/clock pins, package; S7 manufacturing/provisioning interface; S8 time source.

### 14.4 Threats and mitigations

| ID | Threat (STRIDE) | Adv / Surface | Assets | Mitigations (requirement IDs) |
|----|-----------------|---------------|--------|------------------------------|
| T1 | MITM impersonates server (S) | X1/S1 | A4 | EN-TLS-090..097, EN-TLS-094, EN-TLS-095, EN-TLS-005 |
| T2 | Protocol downgrade to weak version/suite (T) | X1/S1 | A3, A4 | EN-TLS-004, 005, 006, 010–015, 023 |
| T3 | Memory-corruption RCE via malformed records, certificates, ASN.1 (E) | X2/S1 | all | EN-TLS-040, 047, 053, 093, 164; EN-SEC-112, 113 |
| T4 | Handshake/PKA exhaustion DoS (D) | X1/S1 | A8 | EN-TLS-052, 150, 152 |
| T5 | 0-RTT replay causes duplicated non-idempotent action (T) | X1/S1 | A4 | EN-TLS-070..074 |
| T6 | Truncation attack (premature close) (T) | X1/S1 | A4 | EN-TLS-121 |
| T7 | Timing side channel on MAC/Finished/ECC (I) | X1, X2/S1 | A2, A3 | EN-TLS-054, 067; EN-SEC-100, 101 |
| T8 | Host extracts private keys or TLS secrets (I) | X3/S2 | A1–A3 | EN-SEC-013, 030, 031, 036, 038; EN-TLS-060, 110, 142 |
| T9 | Host uses device as signing oracle for unrelated data (E) | X3/S2 | A2 | EN-SEC-017, 031 (TLS_ONLY usage flag), 039; residual risk accepted (see §14.5) |
| T10 | Host DMA reads device internals / device DMA corrupts host (I/T) | X3/S2 | A9, A1 | EN-SEC-110, 111 |
| T11 | Malicious or old firmware installed (T/E) | X7/S3, X4/S4 | A5 | EN-SEC-061..064, 068, 069, 080, 084, 085, 087 |
| T12 | Bricking via interrupted/bad update (D) | X7/S3 | A8 | EN-SEC-081, 082, 083, 086 |
| T13 | Flash tampering with stored keys/credentials/trust stores (T) | X4/S4 | A2, A7 | EN-SEC-036, 037, 027 |
| T14 | Debug port / console used to read secrets (I/E) | X4/S5 | A1–A3 | EN-SEC-090..094, 071 |
| T15 | Fault injection skips signature check or leaks key (E/I) | X5/S6 | A1, A2, A5 | EN-SEC-016, 103, 104, 105 |
| T16 | DPA/EMA on AES/ECC keys (I) | X5/S6 | A1, A2 | EN-SEC-101, 102 |
| T17 | Weak/failed RNG yields predictable keys (I) | X5/S6, design | A2, A3 | EN-SEC-020..026, 015 |
| T18 | Factory key copying / cloned devices (S) | X6/S7 | A2 | EN-SEC-033, 050, 051, 052 |
| T19 | Signing key compromise (E) | X6 | A5 | EN-SEC-062, 067, §8.2 key manifest rotation |
| T20 | Time manipulation to accept expired/revoked certs (T) | X3/S8, X1 (SNTP) | A7 | EN-TLS-096, EN-SEC-028, OI-SEC-07 |
| T21 | Stolen ticket/STEK allows decryption of resumed sessions (I) | X3/X4 | A3 | EN-TLS-063 (psk_dhe_ke default), 064, 065 |
| T22 | Cross-session data leakage on device (I) | X2/S1 | A4 | EN-SEC-113, 038 |
| T23 | RMA path abused to extract keys (I) | X4, X6/S5 | A1, A2 | EN-SEC-071, 034 |

### 14.5 Residual risks / accepted

- A compromised host (X3) can open TLS sessions with device credentials and read/write their plaintext; the device cannot distinguish legitimate from malicious host use. Mitigation is out of device scope (host OS security); `ADMIN_LOCK` limits credential changes after boot.
- Host-set time is trusted (OI-SEC-07).
- Lab-grade invasive attacks (X5 with decapsulation and microprobing) are out of scope beyond §12 measures; no certification level (e.g., FIPS 140-3 L3, SESIP 3) is committed yet (OI-SEC-05).

## 15. Interfaces and dependencies summary

| Interface | Provider | Consumer | Status |
|-----------|----------|----------|--------|
| IF-CE (incl. IF-TLS-CE) | SEC | TLS, MGT, boot | Defined here §4.2 (transport per IFC/01, pending) |
| IF-KS | SEC | TLS, MGT | Defined here §6 |
| IF-RNG | SEC | TLS, TCP (ISN/ports), L3 (DNS IDs) | §5.4 — **TCP/L3 should use IF-RNG for ISNs/ephemeral ports/DNS IDs [PROPOSED → Protocol Stack Engineer]** |
| IF-TIME | SEC/MGT | TLS | §5.6, owner TBD |
| Secure mailbox privilege levels (CRED_ADMIN, FW_ADMIN), ADMIN_LOCK | HIF/REG | SEC | **[PROPOSED → Hardware Engineer, Host SW Interface Engineer]** |
| FWUP_* commands, SEC_ATTEST, SEC_ZEROIZE_ALL, lifecycle status register | REG/MGT | SEC semantics | **[PROPOSED → Host SW Interface Engineer]** |
| OTP map, secure key RAM, sensors, watchdog, flash layout (A/B, recovery, key blobs) | MEM/13 | SEC | **[PROPOSED → Hardware Engineer]** |

Proposed OTP map **[PROPOSED → Hardware Engineer, MEM/13]** (bits): HUK 256 (or PUF helper data elsewhere); ROTPK hashes 4×384; ROTPK revocation 4; debug-auth key hash 384; RMA key hash 384; lifecycle 16 (redundant encoding); AR counters 2×64 thermometer; device unique ID 128; config/feature bits 32 (FEAT_TLS12, ChaCha, 10G); ECC/redundancy as required. Total ≈ 3.2 kbit + ECC.

## 16. Conformance and verification (inputs to VER/50)

- **EN-SEC-120** CE/PKA implementations MUST pass NIST ACVP/CAVP vectors and Wycheproof vectors for every algorithm in §3.
- **EN-SEC-121** The TRNG MUST be validated with SP 800-90B entropy assessment on raw data from ≥ 3 silicon lots across voltage/temperature corners, and health tests MUST be verified by fault-injected stuck-at and biased sources.
- **EN-SEC-122** Secure boot MUST be tested with: bad signature, revoked ROTPK, wrong HW ID, lower SVN, truncated image, modified header byte, flash swap after verify (TOCTOU), and power loss at each update step — each must result in non-execution or safe revert.
- **EN-SEC-123** Key non-exportability MUST be verified by negative tests on every host command, register, DMA window and debug path in every lifecycle state.
- **EN-SEC-124** Constant-time behavior MUST be verified (e.g., dudect-style statistical timing on the CE model and gate-level/RTL leakage simulation for AES/ECC), and an independent side-channel and fault-injection evaluation SHOULD be run on first silicon.
- **EN-SEC-125** Every requirement ID in this file MUST map to at least one test in VER/50.

## 17. Open issues

| ID | Issue | Needs |
|----|-------|-------|
| OI-SEC-01 | ChaCha20-Poly1305 in CE hardware or firmware-only? (ties to OI-TLS-03) | Hardware Engineer, Project Lead |
| OI-SEC-02 | HUK source: OTP-programmed from on-die TRNG vs SRAM/ring-oscillator PUF. Cost, process availability. | Hardware Engineer |
| OI-SEC-03 | Host privilege model (admin mailbox, ADMIN_LOCK) — does HIF support distinct privileged queues on PCIe (e.g., separate BAR/function) and SPI (separate command class)? | Hardware Engineer, Host SW Interface Engineer |
| OI-SEC-04 | Firmware encryption in v1 (needed for IP protection?) | Scott / Project Lead |
| OI-SEC-05 | Target certification (FIPS 140-3 level, SESIP, IEC 62443-4-2, PSA Certified) — drives KAT, zeroization and RNG documentation detail. | Scott / Project Lead |
| OI-SEC-06 | Post-quantum: ML-DSA/LMS for firmware signing (stateful hash-based LMS/XMSS for boot is attractive) and ML-KEM in CE (ties to OI-TLS-04). | Project Lead |
| OI-SEC-07 | Trusted time: host-set vs authenticated NTS on device; is host trusted for time? (ties to OI-TLS-05) | Host SW Interface Engineer, Protocol Stack Engineer |
| OI-SEC-08 | Memory/area budget for secure key RAM (768 ephemeral slots × up to 64 B ≈ 48 KiB) and CE channel count. | Hardware Engineer |
| OI-SEC-09 | ARCH/IFC not yet published: block names (CE, PKA, KS, TRNG, DRBG, OTP, SROM, SCTL), isolation domain, and queue IDL are assumptions. | Systems Architect |
| OI-SEC-10 | Should TCP ISNs, ephemeral ports and DNS transaction IDs be required to come from IF-RNG? (proposed yes) | Protocol Stack Engineer |
| OI-SEC-11 | Update transport: host-only (mailbox) vs also network (device-initiated over TLS). v1 assumes host-only. | Project Lead |
| OI-SEC-12 | Who owns the image-signing tool spec and the key-manifest format details (here vs VER/50 tooling)? | Project Lead |
