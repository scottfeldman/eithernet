# 31 — Device Security (SEC)

| Module | SEC | Version | 0.3.3 | Status | Draft | Owner | Security Engineer | Depends on | ARCH, IFC, MEM, REG, API, MGT, VER |
|---|---|---|---|---|---|---|---|---|---|

| Item | Value |
|---|---|
| File | spec/31-security.md |
| ARCH blocks | CRY (CE, PKA, TRNG, DRBG), KEY (KS, OTP), BOOT (SROM, SCTL); the TLS engine is in 30-tls.md |
| Requirement / open-issue IDs | `EN-SEC-NNN` / `OI-SEC-NN` |
| Interfaces owned (IFC 01 Section 4) | IF-09 `cry_job` v0.2, IF-10 `key_svc` v0.2, IF-11 `key_cry`, IF-12 `rng`, IF-22 `boot`, IF-28 `sec_ctl` (Section 1.2); IF-32 `key_lnk` (reserved, `FEAT_WIFI`, Section 13.2). Consumed: IF-16, IF-17, IF-18, IF-19, IF-20, IF-21, IF-24 |
| Aligned with | PROJECT.md document conventions; ARCH 00 v0.11; IFC 01 v0.11; L3 20 v0.6; TCP 21 v0.6; REG 40 v0.4; API 41 v0.2; MGT 42 v0.2; SCE 43 v0.3; PKT 44 v0.1; HIF 12 v0.4; VER 50 v0.6; DS 60 v0.2; TLS 30 v0.3.3; MEM 13 v0.3 |
| Last updated | 2026-12-04 (v0.3.3) |
| Capacity parameters | `N_SOCKETS` (default 8) and `N_TLS_SESSIONS` (default 4). Every key-store, CRY-channel and handshake-resource figure here is a function of `N_TLS_SESSIONS` (and `TLS_MAX_HANDSHAKES` = H = min(8, `N_TLS_SESSIONS`), TLS 30 Section 16), with N = 4 and N = 32 worked in Section 6.1. ARCH 00 v0.11 uses the same defaults (8 and 4). |
| Decided by Scott (final, 2026-12-04) | (1) Post-quantum is in v1: hybrid X25519MLKEM768 is MUST in TLS 1.3 and ML-KEM-768 (FIPS 203) is in CRY. (2) The project is completely open: firmware is signed, not encrypted, and the signing tools and image format are open (Section 8.3, 10.2). (3) The root of trust is owner-controlled through an authenticated ownership transfer (Section 8.5); field transfer is allowed and always wipes (no `KEEP_DATA`). (4) Time: host-set via MGT is the baseline, SNTP and Roughtime are MAY (Section 5.6). (5) TLS 1.2 is dropped (TLS 30). (6) Certification: EU CRA compliance and a FIPS-ready design now, certification later (Section 17). IEC 62443-4-2 is informative only. (7) Firmware signing in v1 is hybrid ECDSA P-384 + ML-DSA-65; both signatures MUST verify (Section 8.6). (8) The future FIPS 140-3 boundary is the whole chip (Section 17.1). |

Conventions follow PROJECT.md. Requirement markup: `- **EN-SEC-nnn** [MUST|SHOULD|MAY] [FEAT_x if gated] text. *Ref:* ... *Verify:* ...` (*Ref* and *Verify* optional). IDs are never reused or renumbered; a withdrawn requirement stays as `[DELETED]` with its reason. Registers little-endian; wire and signed-image fields big-endian except the image header (little-endian, Section 10.2); LSB = bit 0; no code. Feature tags are written `FEAT_<NAME>`; tags not yet in ARCH 00 are requested from the Systems Architect (OI-SEC-13; `FEAT_SHARED_MAC` is requested in OI-SEC-37).

> **Alignment note (v0.3.3).** ARCH 00 / IFC 01 v0.11 have landed (packet-switch block renamed PSW; IF-08/09/10 v0.2 adopted; IF-28 `sec_ctl` and IF-32 `key_lnk` assigned; `DropCode` 0x1201-0x1203). Pool name `L2_HOST` is renamed to the existing `PKT_RX`/`PKT_TX` pair (OI-ARCH-31). Project Lead ruling on OI-SEC-37: shared-MAC stays in v1 as optional `FEAT_SHARED_MAC` (off by default, admin-enabled, lockable until an ownership-authenticated change); EN-SEC-235 is [DELETED] and restated as EN-SEC-238..244 and EN-SEC-239 (shared-IP under separate MACs still stands). Residuals: OI-SEC-34, OI-SEC-36; DS 60 still stale (OI-SEC-35). Block names are the ARCH blocks CRY, KEY and BOOT. Where an interface lacks something SEC needs, this file states a proposal and records an open issue (Section 18); it does not edit the owner's file. Lowercase "must" is not used for requirements.

---

## 1. Scope and blocks

SEC defines the device's security subsystem and the security properties of boot, update, debug, ownership and lifecycle.

### 1.1 Block mapping (confirms OI-ARCH-16, OI-IFC-11)

| ARCH block | SEC sub-blocks | Function | Interfaces |
|------------|----------------|----------|------------|
| CRY | `CE` (symmetric: AES-GCM, ChaCha20-Poly1305; SHA-2, HMAC, HKDF), `PKA` (ECC P-256/P-384, X25519, Ed25519 verify, RSA, ML-KEM-768, ML-DSA verify), `TRNG`, `DRBG` | All cryptographic computation, random numbers | IF-09, IF-12 (provider); IF-11 (consumer of secret material) |
| KEY | `KS` (key store, secure key RAM, policy), `OTP` (fuses) | Every secret, key policy, trust anchors, counters | IF-10 (provider), IF-11 (provider), IF-24 (NVM consumer) |
| BOOT | `SROM`, `SCTL` (lifecycle FSM, test-mode gate, debug gate, tamper and fault sensors, zeroization) | Secure boot, update verification, lifecycle, ownership | IF-22 (provider), IF-28 `sec_ctl` (Section 1.2) |

Items that do not fit the ARCH block split cleanly:
- `SCTL` is a sideband controller that gates CRY and KEY by hardware signals on IF-28 `sec_ctl` (Section 1.2; adopted in IFC 01 v0.11).
- `OTP` is shared: KEY owns the secrets (HUK, keys), BOOT/SCTL own lifecycle, ROTPK and counters. The OTP controller is one hardware block with per-region access rules (EN-SEC-166).
- TLS validates certificate chains in firmware on the TLS side (TLS 30 Section 10); KEY stores trust anchors and returns them as PUBLIC objects, it does not validate chains.
- IF-22 `lifecycle()` has four states (dev, test, production, rma) against six here (OI-SEC-28).

```mermaid
flowchart LR
  subgraph SEC[Security domain - isolated]
    SCTL[SCTL lifecycle, test-mode gate, debug, tamper]
    OTP[(OTP fuses)]
    TRNG --> DRBG
    KS[KEY: key store and secure key RAM]
    CE[CRY: CE AES-GCM ChaCha SHA2 HMAC HKDF]
    PKA[CRY: PKA ECC RSA ML-KEM ML-DSA]
    SROM[Boot ROM]
    OTP --> KS
    OTP --> SCTL
    KS -. IF-11 secret plane, no CPU read .-> CE
    KS -. IF-11 .-> PKA
    DRBG --> KS
  end
  FW[Control CPU firmware: TLS, TCP, MGT] -->|IF-09 ring, IF-10, IF-12, IF-22| SEC
  HOSTIF[Host interface] -->|REG mailbox| FW
  SROM --> FW
  DBG[JTAG / SWD] --> SCTL
```

### 1.2 Sideband IF-28 `sec_ctl` (adopted in IFC 01 v0.10/v0.11; OI-SEC-13 closed for this interface)

Hardware WIRE signals from SCTL: `lifecycle[2:0]` (decoded from OTP in hardware), `test_mode_en` (Section 9.3, derived in hardware from `lifecycle == TEST` AND the entry latch), `debug_en`, `boot_complete`, `owner_state[1:0]`, `tamper_alarm`, `zeroize_req`/`zeroize_ack` (to CRY and KEY), `sec_fault`. Consumers: CRY, KEY, BOOT, PLT, MGT (status), HIF (REG status). All gates in this file are hardware signals, not firmware flags.

- **EN-SEC-130** [MUST] `test_mode_en`, `debug_en` and the lifecycle encoding MUST be hardware signals distributed to CRY, KEY and PLT by IF-28 (or an equivalent hardwired path), and every gated operation in Sections 4, 5, 6 and 9 MUST be enforced by the receiving block's logic from those signals, not by a firmware-writable register.

## 2. Security objectives and trust assumptions

| # | Objective |
|---|-----------|
| O1 | Private keys and TLS secrets are never disclosed, even to the host or to device firmware outside SEC. |
| O2 | Only firmware signed by the current owner (or the creator for the first stage) runs; older vulnerable firmware cannot be reinstalled. |
| O3 | Each device has a unique, attestable cryptographic identity. |
| O4 | Network peers cannot compromise the device or the host through the device. |
| O5 | A failed update never bricks the device. |
| O6 | Production devices cannot be debugged without authorized, secret-destroying unlock. |
| O7 | The device owner controls the root of trust; a change of owner is authenticated, visible, and can wipe the previous owner's data (v0.2). |
| O8 | Test and diagnostic facilities cannot be used to obtain key material or plaintext outside lifecycle TEST (v0.2). |
| O9 | Confidentiality of recorded traffic holds against a future quantum adversary (hybrid key exchange, v0.2). |
| O10 | The design meets EU CRA essential requirements and is ready for FIPS 140-3 validation (v0.2). |

Trust assumptions:
- The host is trusted to configure the device (it owns the sockets) but not to read secrets. A compromised host can misuse keys (for example by signing through TLS) but cannot extract them.
- SROM and OTP are immutable and trusted. Flash is untrusted (read, write and replay by the attacker).
- Main firmware is trusted only after verification; SEC enforces key policy even against main firmware, so a parsing bug in TLS or TCP cannot yield private-key bytes.
- The network is fully hostile. Quantum computers able to break ECC may exist during the device's life; recorded traffic must stay confidential, so key exchange is hybrid (EN-TLS-210).
- The project is open: algorithms, formats, tools and firmware source are public. Security rests on keys and OTP state only.

## 3. Algorithms

| Purpose | Algorithm | Strength | Approved path (Section 17.1) |
|---------|-----------|----------|------------------------------|
| Bulk AEAD | AES-128/256-GCM (MUST); ChaCha20-Poly1305 (SHOULD, `FEAT_CHACHA`, hardware only, no firmware fallback) | 128/256 | AES-GCM only |
| Hash, MAC, KDF | SHA-256, SHA-384, HMAC, HKDF (RFC 5869), SP 800-108 KDF in counter mode (HMAC-SHA-256) | | all |
| Key agreement | X25519, ECDH P-256, P-384 | 128/192 | ECDH P-256 and P-384 only; X25519 alone is non-approved (Section 17.1) |
| Key encapsulation | ML-KEM-768 (FIPS 203): keygen, encaps, decaps; hybrid X25519MLKEM768 (MUST) and optional SecP256r1MLKEM768 | 192-bit class | ML-KEM-768 and the predefined hybrids (Section 17.1) |
| Signatures | ECDSA P-256/P-384 (sign and verify), Ed25519 (verify MAY, sign MAY), RSA-PSS and PKCS#1 v1.5 verify 2048-4096 (RSA sign MAY) | | ECDSA, RSA-PSS; Ed25519 only if validated |
| Post-quantum signatures | ML-DSA-65 (FIPS 204) sign and verify (MUST for firmware, Section 8.6); LMS (SP 800-208) verify is not in v1 (EN-SEC-169) | | ML-DSA-65 |
| Key wrap | AES-256-GCM (wrapped blob, Section 6.5); AES-KW (RFC 3394) MAY | 256 | all |
| Firmware signing | Hybrid ECDSA P-384 with SHA-384 and ML-DSA-65; both MUST verify (Section 8.6) | 192 | both |
| DRBG | CTR_DRBG AES-256 with derivation function (SP 800-90A Rev. 1) | 256 | all |

- **EN-SEC-001** [MUST] All algorithms in this table marked for signing, key agreement, key encapsulation, wrapping and DRBG MUST be implemented inside SEC (CRY, KEY), not in general firmware.
- **EN-SEC-002** [MUST] The device MUST NOT implement or expose MD5, SHA-1, DES/3DES, RC4, or RSA below 2048 bits for any security function.

## 4. Cryptographic engines (CRY: CE and PKA)

### 4.1 Functional requirements

- **EN-SEC-010** [MUST] CRY MUST provide AES-GCM (128/256-bit keys, 96-bit IV, 128-bit tag) and SHA-256/384 with HMAC and HKDF-Extract/Expand(-Label).
- **EN-SEC-011** [MUST] CRY MUST sustain AES-GCM line rate across all active sessions: at least 1 Gb/s full duplex (2 Gb/s aggregate) AES-128-GCM and AES-256-GCM at 16 KiB TLS records for the 1G baseline, and at least 10 Gb/s full duplex for the 10G option, as ARCH EN-ARCH-004 states, with `N_AEAD_LANES` lanes (1 at 1G, 2 at 10G, ARCH OI-ARCH-07). Throughput is independent of `N_TLS_SESSIONS` (the lanes are shared).
- **EN-SEC-012** [MUST] PKA MUST provide ECDSA sign and verify and ECDH on P-256 and P-384, X25519, RSA public-key verification (2048-4096) and ML-KEM-768, and MUST sustain concurrently at least 50 ECDSA P-256 signatures per second, 500 X25519 or ECDH operations per second and 250 ML-KEM-768 operations per second (keygen, encaps or decaps mix). These rates support 50 full handshakes per second plus 200 resumptions per second with the hybrid group (TLS 30 EN-TLS-194) at the default H = min(8, `N_TLS_SESSIONS`) concurrent handshakes. *Verify:* PERF with the TLS handshake workload.
- **EN-SEC-013** [MUST] CRY MUST accept keys only by KEY handle over the secret plane IF-11; there MUST be no register or memory path from which CRY key registers can be read back.
- **EN-SEC-014** [MUST] CRY MUST support at least `CRY_CHANNELS` = 8 independent job channels, and each job MUST carry a requester domain (TLS session id, BOOT or MGT) so results route only to the requester. The default 8 covers H concurrent handshakes (4 at the default `N_TLS_SESSIONS`, 8 at 32) plus the bulk, boot and management rings; a build with H above 6 needs `CRY_CHANNELS` at least H + 2.
- **EN-SEC-015** [MUST] Each engine MUST run known-answer self-tests at power-up before first use and on demand via MGT; on a failure SEC MUST enter the error state `SEC_FAULT` (EN-SEC-193) and refuse all cryptographic operations, reported to MGT. The test set is EN-SEC-192.
- **EN-SEC-016** [MUST] ECDSA signing MUST use deterministic nonces with additional randomness (RFC 6979 hedged) or DRBG nonces, and MUST verify each signature it produces before release (fault countermeasure, Section 12).
- **EN-SEC-017** [MUST] CRY MUST enforce the KEY policy of every key handle on every operation (usage flags, algorithm binding, domain binding) and return `ST_PERM` on violation.

### 4.2 IF-09 job descriptor (SEC owns the encoding, IFC EN-IFC-003)

The descriptor is on-chip, little-endian, 64 bytes (v0.1 was 32 bytes with single-buffer references; v0.2 uses BufChain references for 256 B cells, ARCH OI-ARCH-19). `*_chain` fields are IF-16 chain references (head cell); the `*_off` fields give the byte offset of the first byte inside the head cell (the aux data starts at byte 0 of its head cell); lengths are in bytes.

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 1 | opcode | table below |
| 1 | 1 | flags | bit0 LAST, bit1 IN_PLACE (out chain = in chain), bit2 OUT_TO_KEY (result is a key, new handle), bit3 TAG_IN_CHAIN (tag is the last 16 bytes of the input chain on open, appended to the output chain on seal), bits7:4 = 0 |
| 2 | 2 | alg | IFC `Alg` code |
| 4 | 2 | domain_id | requester |
| 6 | 1 | ring | 0 bulk record, 1 handshake, 2 boot, 3 management |
| 7 | 1 | in_off | byte offset of the first input byte inside its head cell (0..255) |
| 8 | 4 | key_handle | KEY handle (0 = none) |
| 12 | 4 | key_handle2 | second handle (salt key, KEM secret, concat input), 0 = none |
| 16 | 12 | nonce | AEAD nonce (public) |
| 28 | 4 | job_tag | IFC `JobTag`, echoed in the completion |
| 32 | 4 | aad_chain | AAD chain (0 = none) |
| 36 | 2 | aad_len | AAD length (5 for a TLS 1.3 record) |
| 38 | 1 | aad_off | offset of the first AAD byte in its head cell |
| 39 | 1 | out_off | offset of the first output byte in its head cell |
| 40 | 4 | in_chain | input chain |
| 44 | 4 | in_len | input length (ciphertext includes the tag when TAG_IN_CHAIN) |
| 48 | 4 | out_chain | output chain |
| 52 | 4 | out_len | output capacity |
| 56 | 4 | aux_chain | label, public key, signature, KEM ciphertext |
| 60 | 2 | aux_len | |
| 62 | 2 | policy_id | KEY policy template when OUT_TO_KEY |

Completion (16 bytes): job_tag (4), status (2), reserved (2), out_len (4), new_handle (4).

| Opcode | Operation | Key handle | Output |
|--------|-----------|-----------|--------|
| 0x01 / 0x02 | AEAD_SEAL / AEAD_OPEN | traffic key | ciphertext and tag / plaintext, or `ST_INTEGRITY` |
| 0x10-0x13, 0x14 | HASH_INIT, UPDATE, FINAL, CLONE, ABORT (context in CRY) | none | digest |
| 0x18 | HMAC | MAC key | MAC (public) |
| 0x20 | HKDF_EXTRACT | IKM handle (or 0), salt handle | new handle |
| 0x21 | HKDF_EXPAND_LABEL | PRK | new handle, or public output when the key policy has `DERIVE_PUBLIC` (Finished verify_data, exporter) |
| 0x22 | SECRET_CONCAT (proposed) | handles 1 and 2 | new handle holding their concatenation (hybrid shared secret, ML-KEM secret first or per codepoint) |
| 0x30 / 0x31 | ECDH_KEYGEN / ECDH_DERIVE | none / ephemeral private | ephemeral private handle and public key / shared-secret handle |
| 0x32 | KEM_KEYGEN (ML-KEM-768, proposed) | none | decapsulation-key handle (2,400 B, secure key RAM) and 1,184 B encapsulation key |
| 0x33 | KEM_ENCAPS (proposed) | none (encapsulation key in aux) | 1,088 B ciphertext and shared-secret handle (32 B) |
| 0x34 | KEM_DECAPS (proposed) | decapsulation-key handle | shared-secret handle (32 B); implicit rejection on invalid ciphertext |
| 0x38 / 0x39 | SIGN / VERIFY | private key / none (public key in aux) | signature / OK or fail; `alg` selects ECDSA, RSA-PSS, Ed25519, ML-DSA-65 |
| 0x40 / 0x41 | WRAP / UNWRAP | KEK | wrapped blob / new handle |
| 0x50 | RNG_GET | none | random bytes (public; also served by IF-12) |
| 0xF0 | SELFTEST | none | status |

Status codes map to IFC `Status`: 0 `ST_OK`; 1 AUTH_FAIL for AEAD open = `ST_INTEGRITY` (signature verify failure = `ST_AUTH_FAIL`); 2 BAD_HANDLE = `ST_NOT_FOUND`; 3 POLICY_DENIED = `ST_PERM`; 4 BAD_PARAM = `ST_INVAL`; 5 BUSY = `ST_BUSY`; 6 SEC_FAULT = `ST_HW_ERR`; 7 RNG_FAIL = `ST_HW_ERR`.

- **EN-SEC-131** [MUST] Every IF-09 job MUST complete with exactly one completion carrying its `job_tag`; on failure every output buffer written by the job MUST be zeroized before completion (`pt_out` zeroized on `ST_INTEGRITY`, IFC IF-09).
- **EN-SEC-132** [MUST] AEAD jobs MUST support in-place operation (output chain equal to input chain, TLS 30 EN-TLS-142, ARCH EN-ARCH-006), with plaintext released to the output chain only after the tag has been verified or, if CRY streams the output, only into buffers that stay unreadable by any consumer until completion.
- **EN-SEC-133** [MUST] CRY MUST provide ML-KEM-768 key generation, encapsulation and decapsulation (FIPS 203) with decapsulation-key and shared-secret material held only in KEY (IF-11), the decapsulation key never leaving secure key RAM, and MUST implement the FIPS 203 input checks (encapsulation-key modulus check on encaps; ciphertext length check on decaps) and implicit rejection with constant-time behavior.
- **EN-SEC-134** [MUST] The IF-09 data sizes for the KEM operations (public key 1,184 B, ciphertext 1,088 B, shared secret 32 B, decapsulation key 2,400 B in secure key RAM) MUST be supported; IFC IF-09 v0.1 fields `opaque<133>` and `opaque<1024>` are too small for them (OI-SEC-17).
- **EN-SEC-135** [MUST] AEAD, hash and HMAC jobs MUST operate on chained 256 B cells (`CELL_SIZE`, ARCH OI-ARCH-19) without copying: the AAD, the input and the output MAY each start at any byte offset of a cell and MAY span any number of cells (a TLS record is up to 66 cells); the 16-byte authentication tag MAY straddle two cells at any offset (including 241 to 255 of the first cell) on seal (written) and on open (read); GHASH and Poly1305 blocks MAY straddle cell boundaries; a zero-length payload with only AAD MUST work; and no cell-size or alignment assumption beyond the chain structure is allowed. *Ref:* ARCH OI-ARCH-19 (CRY scatter-gather); IFC EN-IFC-013. *Verify:* T exhaustive over AAD, payload and tag offsets and chain splits (VER conformance matrix item, CS-CRY scatter-gather).
- **EN-SEC-136** [MUST] CRY MUST build with `N_AEAD_LANES` independent AES-GCM lanes (default 1 at 1G, 2 with `FEAT_10G`), dispatch jobs to lanes by ring priority without letting the bulk ring starve the handshake ring, and keep per-session job order.
- **EN-SEC-137** [MUST] The aggregate AEAD throughput of EN-SEC-011 MUST hold for any mix of sessions up to `N_TLS_SESSIONS`, including a single session (one session MUST be able to use the full line rate; records of one session are issued in order, pipelined across lanes only when the nonce order is preserved).
- **EN-SEC-138** [MUST] Each ML-KEM-768 operation MUST complete in at most 250 microseconds on the PKA at its operating clock (assumption for the Hardware Engineer to confirm; OI-SEC-23), and a PKA busy with a long operation MUST allow the handshake ring to preempt between operations, not during one.
- **EN-SEC-139** [MUST] CRY MUST report its optional capabilities in a read-only capability word (`CAP_CHACHA`, `CAP_ED25519`, `CAP_MLKEM`, `CAP_MLDSA`, `CAP_LMS`, `CAP_APPROVED_MODE`) visible through REG `CAP` and IF-09 `caps()`, and MUST fail an operation for an absent capability with `ST_UNSUPP` without side effects; ChaCha20-Poly1305 has no firmware fallback.

## 5. Random number generation and time services

### 5.1 Entropy source (TRNG)

- **EN-SEC-020** [MUST] The device MUST include a physical noise source designed and characterized per NIST SP 800-90B, with a documented min-entropy estimate per raw sample (target at least 0.5 bit per bit before conditioning).
- **EN-SEC-021** [MUST] TRNG output MUST be conditioned by a vetted conditioning function (SP 800-90B Section 3.1.5, for example AES-CBC-MAC or SHA-256) before seeding the DRBG.

### 5.2 Health tests

- **EN-SEC-022** [MUST] The TRNG MUST implement continuous Repetition Count Test and Adaptive Proportion Test (SP 800-90B Section 4.4) with cut-offs derived for false-positive rate alpha = 2^-30 (alpha = 2^-40 for the adaptive test in hardware is acceptable), plus start-up tests over at least 1024 samples.
- **EN-SEC-023** [MUST] On health-test failure the TRNG MUST stop supplying entropy, set `TRNG_FAIL`, and the DRBG MUST refuse to generate until a successful reseed; persistent failure (3 consecutive) MUST place SEC in `SEC_FAULT` (EN-SEC-193).
- Raw-sample access for characterization is a test-mode feature (EN-SEC-143) and exists in no other state.

### 5.3 DRBG

- **EN-SEC-024** [MUST] The DRBG MUST be CTR_DRBG with AES-256 and derivation function (SP 800-90A Rev. 1), instantiated with at least 384 bits of conditioned entropy plus a nonce and a personalization string containing the device unique ID.
- **EN-SEC-025** [MUST] The DRBG MUST reseed from the TRNG at least every 2^20 generate requests and at least every 60 s of operation, MUST support prediction-resistance requests for long-term key generation, and MUST keep read-only 32-bit counters (visible through IF-18, no secret content): `generate_ctr` (requests since the last reseed), `reseed_ctr` (reseeds since power-up), `pred_res_ctr` (prediction-resistance reseeds), `health_fail_ctr` (health-test failures), and `max_gap_s` (longest observed time between reseeds, saturating); a reseed that would exceed either limit MUST be forced before the next generate.
- **EN-SEC-026** [MUST] All key generation (device identity, credential keys, ephemeral ECDHE and ML-KEM keys, STEK, IVs and nonces requiring unpredictability) MUST use the DRBG; firmware MUST NOT implement its own PRNG for security purposes. A deterministic DRBG (IF-12 `tm_seed`, `tm_reseed`) MUST exist only in test mode (lifecycle TEST with the runtime test-mode enable active, Section 9.3) and MUST return `ST_PERM` in every other state, including in every state after TEST. *Ref:* ARCH EN-ARCH-020, IFC EN-IFC-029; TLS 30 EN-TLS-062; VER EN-VER-029, TF-TLS-06.
- **EN-SEC-029** [MUST] Every consumer of unpredictable values (TCP initial sequence numbers and ephemeral ports, DNS transaction ids and source ports, DHCP xids, IPv6 interface identifiers, TLS randoms) MUST draw them from IF-12 `get`. *Ref:* IFC IF-12; answers OI-SEC-10 (closed).
- `RNG_GET` serves public randoms to firmware.

### 5.4 Interface IF-12 `rng`

IF-12 `get(nbytes <= 64) -> bytes` (class FW_FAST; `ST_AGAIN` while reseeding) replaces the v0.1 limit of 256 bytes per request; one request outstanding per consumer. `rng_status` is a read-only counter set (EN-SEC-025). `tm_seed`, `tm_reseed`, `tm_status` are test-mode only (EN-SEC-026). Failures are reported to MGT (IF-19 FATAL on a health-test failure).

### 5.5 Monotonic counters

- **EN-SEC-027** [MUST] SEC MUST provide monotonic counters that never decrease across power cycles: the OTP anti-rollback counters of Section 8.4 and at least 2 flash-backed counters (last-known-good time floor, audit sequence) authenticated by a KEY-derived MAC and anchored as in Section 6.4 (replay limits recorded as OI-SEC-26).

### 5.6 Trusted time

SEC exposes time to TLS through IF-17 `utc_now` -> (`utc_s`, `trusted`, `source`) and accepts it through `utc_set(utc_s, source)` (IFC IF-17; the MGT owns the host-facing command REG `TIME_SET`). Time sources, in order of how they are trusted:

| `source` | Name | Class | Status | Trust rule |
|----------|------|-------|--------|-----------|
| 0 | HOST | host-set | baseline, always built | trusted as far as the host is trusted (EN-SEC-152) |
| 1 | HOST_NTS_VERIFIED | host-set, host vouches that it verified an NTS or similar source | baseline | same as HOST (the device cannot check the host's claim) |
| 2 | SNTP | unauthenticated network | MAY, `FEAT_SNTP`, default disabled | bounded trust only (EN-SEC-155) |
| 3 | NTS | authenticated network (RFC 8915) | MAY, `FEAT_NTS` | authenticated (EN-SEC-156) |
| 4 | ROUGHTIME | authenticated network, pinned keys | MAY, `FEAT_ROUGHTIME` | authenticated with bounded error (EN-SEC-157) |
| 0xFF | none | | | `trusted` = false |

The product decides which sources are built and enabled; which to enable is a product question, the security rules below hold for each.

- **EN-SEC-028** [MUST] `utc_now` MUST report `trusted = false` (and `source` = 0xFF) until time has been set since boot, and MUST never return a value below the floor of EN-SEC-151. *Ref:* amended in v0.2.
- **EN-SEC-150** [MUST] The baseline time source is the host: REG `TIME_SET` through MGT to IF-17 `utc_set`. Every other source is optional (MAY) and, when built, is disabled by default and enabled only by an explicit MGT policy (`TIME_SOURCES` bitmask, default 0x03 = host sources only). *Ref:* Project Lead and Scott, 2026-12-04; ARCH OI-ARCH-15.
- **EN-SEC-151** [MUST] SEC MUST keep a monotonic floor `T_floor` = the larger of (a) the build time of the verified firmware (image header `build_timestamp`, Section 10.2; the maximum over all verified images of the boot chain) and (b) the persisted last-known-good time (EN-SEC-154); `utc_now` MUST never return a value below `T_floor`, and `utc_set` of a value below `T_floor` MUST fail (REG `INVALID_FIELD`, RESULT1 = 1). The floor is never lowered by any source, command, reset, update, ownership transfer, wipe or lifecycle change (EN-SEC-158).
- **EN-SEC-152** [MUST] A host `utc_set` MUST require the CFG privilege class (REG `TIME_SET` privilege column CFG; blocked when `ADMIN_LOCK.CFG_LOCK` is set) and MUST reject a value above `T_floor` + `TIME_HORIZON_S` (default 20 years = 631,152,000 s) so that one bad host write cannot ratchet the floor into the far future; the accepted value, the source, and the previous value MUST be logged to the audit chain (EN-SEC-154). *Ref:* OI-SEC-15 (privilege class and `TIME_SET` source codes).
- **EN-SEC-153** [MUST] While `trusted` is false the device MUST NOT treat any time as valid for certificate validity or ticket age decisions except where TLS policy explicitly allows the floor (`BUILD_TIME_FLOOR`, TLS 30 Section 10.3); no module may substitute the floor for trusted time silently.
- **EN-SEC-154** [MUST] SEC MUST persist `T_floor` as a flash counter (authenticated, EN-SEC-027) updated at most once per hour and only when the new value exceeds the persisted value by at least 24 hours (flash-wear and tamper-evidence), set to the accepted trusted time minus 1 hour, and MUST log to the audit chain every accepted `utc_set` (source, old, new) and every rejected one.
- **EN-SEC-155** [MAY] [FEAT_SNTP] An on-device SNTP client MAY be built. Because SNTP is unauthenticated it has bounded trust only: it MUST be disabled by default; MUST use at least 3 independently configured servers and accept a result only when at least 2 agree within 1 s; MUST NOT set time to a value below `T_floor` or above `T_floor` + `TIME_HORIZON_S`; once time is trusted MUST NOT step it by more than `SNTP_MAX_STEP_S` (default 3600 s) in either direction; MUST report `source` = 2; and a TLS policy of STRICT MUST NOT treat time from source 2 as trusted unless the host has set `ALLOW_UNAUTH_TIME` (default 0). The client itself lives in NET (L3 20, `FEAT_SNTP`, ARCH Section 2; it uses a spare internal connection and IF-12 for the originate-timestamp nonce) and calls IF-17 `utc_set`; this requirement states the rules SEC enforces on it.
- **EN-SEC-156** [MAY] [FEAT_NTS] An on-device NTS client (RFC 8915) MAY be built. NTS-KE is a TLS 1.3 client session using the device trust store; because time is not yet known, that one handshake MAY use time policy `BUILD_TIME_FLOOR` and MUST NOT otherwise relax certificate validation; NTP packets MUST carry valid NTS authenticators; the other bounds of EN-SEC-155 apply except that agreement of two servers is not required; `source` = 3.
- **EN-SEC-157** [MAY] [FEAT_ROUGHTIME] An on-device Roughtime client MAY be built. It MUST authenticate responses with at least 2 server public keys pinned through MGT (never learned from the network), verify every signature in the delegation chain, accept a result only if the reported radius is at most `ROUGHTIME_MAX_RADIUS_S` (default 10 s), the intervals of at least 2 servers overlap, and the midpoint is within [`T_floor`, `T_floor` + `TIME_HORIZON_S`], MUST keep the request-response chain for malfeasance detection, MUST report `source` = 4, and requires `CAP_ED25519` (Ed25519 verify; not an approved-mode algorithm unless validated, Section 17.1).
- **EN-SEC-158** [MUST] `T_floor` MUST survive ownership transfer with wipe, `SEC_ZEROIZE_ALL`, RMA and firmware update (the floor is stored with a MAC key that does not depend on `OWNER_EPOCH`); after any of them the floor MUST be at least the build time of the running image.
- **EN-SEC-159** [MUST] In test mode the IF-17 operations `tm_scale`, `tm_warp`, `tm_freeze` and any `utc_set` MUST NOT change or persist `T_floor`, and on leaving test mode the runtime time MUST return to `trusted = false` (Section 9.3).

## 6. Key store (KEY: KS and OTP) and key hierarchy

### 6.1 Key classes and attributes

| Class | Examples | Lifetime | Exportable |
|-------|----------|----------|-----------|
| ROOT | HUK (hardware unique key), from OTP or PUF | permanent | never |
| DERIVED_KEK | Storage KEK, identity-derivation key, debug-auth binding, audit MAC key | per boot (re-derived) | never |
| IDENTITY | DevID private key (factory) | device life | never |
| CREDENTIAL | host-generated TLS keys, external PSKs | until deleted | never |
| SERVICE | STEK, audit MAC key | rotated | never |
| EPHEMERAL_SECRET | ECDHE and ML-KEM private keys, KEM and TLS secrets, traffic keys | single session | never (public outputs only via `DERIVE_PUBLIC`) |
| PUBLIC | trust anchors, public keys, owner keys | | yes |

- **EN-SEC-030** [MUST] Keys of any class other than PUBLIC MUST NOT be exportable in plaintext: KEY MUST offer no command, register, DMA path, debug path, trace path or telemetry path that reveals non-PUBLIC key bytes outside SEC, in any lifecycle state other than TEST and, in TEST, only through the test-mode features of EN-SEC-143. *Ref:* EN-SEC-200.
- **EN-SEC-031** [MUST] Key attributes (class, algorithm, usage flags, domain binding, persistence, exportable = 0) MUST be fixed at key creation and MUST NOT be relaxable afterwards; only restriction (for example disable) is permitted.
- **EN-SEC-032** [MUST] KEY MUST provide in secure key RAM, not addressable by the main CPU: at least 16 persistent CREDENTIAL slots, at least 4 SERVICE slots, at least 12 x `N_TLS_SESSIONS` EPHEMERAL slots of 64 bytes, and at least H = `TLS_MAX_HANDSHAKES` (= min(8, `N_TLS_SESSIONS`)) large slots of 2,432 bytes for ML-KEM-768 decapsulation keys (2,400 B key plus metadata). *Ref:* TLS 30 Section 16.1.

| Item | Formula | N = 4 (default) | N = 32 |
|------|---------|-----------------|--------|
| EPHEMERAL slots | 12 x `N_TLS_SESSIONS` x 64 B | 48 slots, 3,072 B | 384 slots, 24,576 B |
| ML-KEM large slots | H x 2,432 B | 4 slots, 9,728 B | 8 slots, 19,456 B |
| CREDENTIAL (16), SERVICE (4), ROOT and derived (about 6) | 26 x 64 B | 1,664 B | 1,664 B |
| Total secure key RAM (excluding RSA private keys, which use large slots if enabled) | | 14,464 B (14.1 KiB) | 45,696 B (44.6 KiB) |

v0.1 assumed 768 ephemeral slots (48 KiB) for 64 sessions; the new defaults need about 14 KiB. The key-RAM figure is informative for the Hardware Engineer (OI-SEC-22).

Usage flags (u16, LSB = bit 0): 0 ENCRYPT, 1 DECRYPT, 2 SIGN, 3 VERIFY, 4 DERIVE, 5 DERIVE_PUBLIC, 6 KEY_AGREE, 7 WRAP, 8 UNWRAP, 9 MAC, 10 TLS_ONLY (usable only by the TLS domain), 11 BOOT_ONLY, 12 KEM (encapsulate and decapsulate), 13-15 reserved = 0. (REG `KEY_GENERATE` P1 carries this encoding opaquely, REG OI-REG-07.)

### 6.2 Hierarchy

```mermaid
flowchart TD
  HUK[HUK 256-bit - OTP/PUF, SEC-only] -->|SP800-108 KDF 'EN-STORAGE' + OWNER_EPOCH| SKEK[Storage KEK]
  HUK -->|KDF 'EN-IDENTITY'| IDS[Identity seed]
  HUK -->|KDF 'EN-DEBUG'| DBGK[Debug-auth verifier binding]
  HUK -->|KDF 'EN-AUDIT'| AUK[Audit MAC key]
  IDS -->|DRBG-seeded keygen at manufacture| DEVID[DevID key P-384]
  SKEK -->|AES-256-GCM wrap| BLOBS[Persisted wrapped keys in flash: DevID, credentials, PSKs, STEK]
  OTPROT[OTP: creator ROTPK hashes, owner ROTPK slots] --> BOOT[Secure boot verify]
```

- **EN-SEC-033** [MUST] The HUK MUST be unique per device, generated from an on-die TRNG or PUF (never injected by a tester in a way that leaves a copy outside the device), and readable only by the KEY KDF hardware.
- **EN-SEC-034** [MUST] Derived keys MUST be derived with the SP 800-108 KDF (HMAC-SHA-256, counter mode) using distinct labels per purpose and including the lifecycle state in the context, so keys derived in TEST or RMA differ from those in SECURED. The Storage KEK context MUST also include `KEK_EPOCH` (the OTP-anchored epoch of Section 8.5) so that an ownership transfer with wipe makes every old blob unreadable.

### 6.3 Key slot descriptor (internal, little-endian, 16 bytes metadata)

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | handle (bits 31:24 generation, 23:0 index) |
| 4 | 1 | class |
| 5 | 1 | algorithm (1 AES-128, 2 AES-256, 3 ChaCha20, 4 HMAC-SHA256, 5 HMAC-SHA384, 0x10 P-256, 0x11 P-384, 0x12 X25519, 0x13 Ed25519, 0x14 ML-KEM-768 decapsulation key, 0x15 KEM/ECDH shared secret (32 B), 0x20 RSA-2048, 0x21 RSA-3072, 0x22 RSA-4096) |
| 6 | 2 | usage flags |
| 8 | 2 | domain_id (0 = any permitted domain of class) |
| 10 | 1 | flags: bit0 PERSISTENT, bit1 DISABLED, bit2 FACTORY (host cannot delete) |
| 11 | 1 | reserved = 0 |
| 12 | 4 | material pointer (secure key RAM, not CPU-addressable) |

- **EN-SEC-035** [MUST] Handles MUST include a generation counter so a stale handle after deletion or reuse is rejected (`ST_NOT_FOUND`).

### 6.4 Persistence

- **EN-SEC-036** [MUST] Persistent non-PUBLIC keys MUST be stored outside SEC only as blobs wrapped with the Storage KEK using AES-256-GCM, with the key attributes as authenticated data; tampered blobs MUST fail to load.
- **EN-SEC-037** [MUST] Persistent credential and trust-store metadata (TLS 30 Section 12) and the credential objects of OI-SEC-14 MUST be integrity-protected (MAC with a KEY-derived key) and bound to the audit monotonic counter to detect rollback of deletions.

### 6.5 Wrapped key blob format (big-endian, for import and export between SEC and storage or factory)

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | magic `"ENKB"` |
| 4 | 1 | version = 1 |
| 5 | 1 | wrap_alg (1 = AES-256-GCM) |
| 6 | 2 | wrapping key ID (0 = device Storage KEK, 1 = factory transport key (ECDH-derived), others reserved) |
| 8 | 16 | attributes (Section 6.3 bytes 4-11 plus 8 reserved) |
| 24 | 12 | IV |
| 36 | 2 | ciphertext length N |
| 38 | N | ciphertext of key material |
| 38+N | 16 | GCM tag (AAD = bytes 0..37) |

Factory and fleet import use wrapping key ID 1: an ephemeral ECDH (P-384) between a provisioning HSM and the device's DevID or a dedicated provisioning key, so plaintext keys never cross the host interface. The factory transport key for post-quantum protection of fleet import remains an open residual of OI-SEC-20.

- **EN-SEC-044** [MUST] KEY MUST accept a credential or PSK secret as a wrapped blob (Section 6.5, REG `KEY_IMPORT_WRAPPED` / `CRED_COMMIT` kind 5 with a wrapped payload) in every case required below, and MUST complete a forbidden plaintext import with `SECURITY_POLICY` and no retained copy. Private keys are never imported in plaintext in any state (TLS 30 Section 12). A plaintext PSK MAY be accepted only on the privileged path (API `en_psk_put`, answers OI-API-06 and TF-API-07) and only when all of: lifecycle is TEST or PROVISIONING, approved-only mode is off (EN-SEC-190), and the caller has `CRED_ADMIN`. KEY MUST then wrap it immediately under SKEK, MUST zeroize the plaintext copy, and MUST thereafter treat the object as a wrapped CREDENTIAL. In approved-only mode, and in lifecycle SECURED and every later state, plaintext CSP entry is forbidden: this meets the FIPS 140-3 / ISO/IEC 19790 encrypted-CSP-entry rule used at Level 3 and is stricter than the Level 2 rule (which would still allow authenticated plaintext entry). The approved entry path is a wrapped blob under an approved AES-256-GCM wrap (EN-SEC-195).

### 6.6 Access control

- **EN-SEC-038** [MUST] KEY MUST enforce domain binding: EPHEMERAL keys bound to one TLS session id; TLS_ONLY keys usable only by the TLS domain; BOOT_ONLY keys usable only before the boot-complete latch is set.
- **EN-SEC-039** [MUST] Host commands that create, delete or import keys and credentials MUST require the host privilege `CRED_ADMIN`; REG 40 realizes this as the privileged mailbox and admin queue (column P = C) plus `ADMIN_LOCK.CRED_LOCK` (OI-SEC-03: PCIe has one function, so isolation relies on the host operating system).

### 6.7 Zeroization

- **EN-SEC-040** [MUST] SEC MUST zeroize EPHEMERAL keys on session end, all secure key RAM on reset, on entering `SEC_FAULT`, on tamper detection, on entry to and exit from test mode (EN-SEC-142, EN-SEC-144), and on lifecycle transition to RMA or DECOMMISSIONED; zeroization MUST complete before the triggering event is acknowledged.
- **EN-SEC-041** [MUST] A host-invoked `SEC_ZEROIZE_ALL` command (CRED_ADMIN, REG opcode 0xCB) MUST destroy all CREDENTIAL and SERVICE keys and their persisted blobs (the FACTORY identity is retained unless `include_identity` = 1 and the lifecycle permits).

### 6.8 Audit chain

- **EN-SEC-042** [MUST] SEC MUST keep an append-only audit log in flash of security-relevant events (debug unlock, test-mode entry and exit, ownership state changes, firmware update and revert, key and credential administration, time set, zeroization, self-test failures, tamper events), each entry carrying a sequence number, UTC time and `trusted` flag, event code, actor class (host, owner, factory, device), and a MAC chained over the previous entry using the audit MAC key (derived from the HUK, label `EN-AUDIT`); the head of the chain MUST be anchored to an authenticated flash counter (EN-SEC-027) so that truncation is detectable.
- **EN-SEC-043** [MUST] The audit log MUST be readable by the host through MGT as raw entries plus a chain-verify status computed on the device, MUST NOT contain key material or plaintext, and entries MUST NOT be removable except by a wipe-on-transfer or RMA zeroization, which MUST write a final entry stating the wipe before the log is cleared. Tamper-evident means detectable by the chain; an attacker with flash write access can still delete the whole log and the anchor mismatch is then reported at next boot (EN-SEC-042).

## 7. Device identity and certificate provisioning

- **EN-SEC-050** [MUST] Each device MUST hold a factory DevID (IEEE 802.1AR style) key pair (ECDSA P-384, IDENTITY class, FACTORY flag) generated on-device during manufacturing, and a DevID certificate issued by the manufacturer CA via an on-device CSR. The DevID survives an ownership transfer (EN-SEC-163): it is a factory identity of the physical module, generated on the device, never exported, and is not an owner secret. It lets a verifier bind a post-transfer attestation to the same chip. The report always carries the current owner key hash and `OWNER_EPOCH` (EN-SEC-052), so a previous owner is no longer represented as the authority.
- **EN-SEC-051** [MUST] The DevID private key MUST NOT ever exist outside SEC, including during manufacturing.
- **EN-SEC-052** [MUST] The device MUST offer an attestation command (`SEC_ATTEST`, REG opcode 0x2F, with a 32-byte host nonce) returning the report below, signed by the DevID (ECDSA P-384 with SHA-384, r then s, 96 bytes, big-endian) over bytes 0..377. The report reports the owner key and the firmware measurements. *Ref:* REG OI-REG-07 (SEC defines the format).
- **EN-SEC-053** [MUST] The attestation report MUST be generated only from values held by SEC (OTP, SCTL, boot measurement registers), never from host-supplied data except the nonce, and MUST be produced in every lifecycle state except DECOMMISSIONED, with the lifecycle field telling the verifier how much to trust it (in RAW and TEST the DevID may not yet exist and the report is unsigned with signature length 0).

Attestation report (big-endian):

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | magic `"ENAT"` |
| 4 | 1 | version = 1 |
| 5 | 1 | lifecycle (0 RAW, 1 TEST, 2 PROVISIONING, 3 SECURED, 4 RMA, 5 DECOMMISSIONED) |
| 6 | 1 | owner state (0 OWNED, 1 UNLOCKED) |
| 7 | 1 | flags: bit0 debug unlocked, bit1 test mode active, bit2 approved mode active, bit3 SEC_FAULT history since boot, bit4 PQ firmware signature required (OTP), bits7:5 = 0 |
| 8 | 32 | host nonce |
| 40 | 16 | device unique id |
| 56 | 4 | creator SVN (OTP counter value) |
| 60 | 4 | owner SVN (OTP counter value) |
| 64 | 4 | `OWNER_EPOCH` |
| 68 | 2 | `TM_ENTRIES`: number of test-mode entries recorded in OTP |
| 70 | 2 | reserved = 0 |
| 72 | 1 | time source (0xFF none) |
| 73 | 1 | time trusted (0 or 1) |
| 74 | 2 | reserved = 0 |
| 76 | 4 | running firmware version (header format, Section 10.2) |
| 80 | 48 | SBOM hash of the running firmware (header field, EN-SEC-181) |
| 128 | 48 | BL2 measurement (SHA-384) |
| 176 | 48 | main firmware measurement (SHA-384) |
| 224 | 48 | owner key hash (SHA-384 of the active owner authority: the ECDSA P-384 public key concatenated with the ML-DSA-65 public key, each in the SPKI encoding of the key manifest) |
| 272 | 48 | creator ROTPK hash in use |
| 320 | 48 | OTP configuration digest (SHA-384 over the non-secret OTP fields) |
| 368 | 8 | support end date (UTC seconds, 0 = not stated) |
| 376 | 2 | signature length (96, or 0 when unsigned) |
| 378 | 96 | signature |

- Operational (LDevID and application) credentials are created by the host per TLS 30 Section 12 (`KEY_GENERATE` plus `CRED_CSR_CREATE`), optionally using a DevID-signed attestation to prove to the issuing CA that the key is device-resident.
- Manufacturing flow (the device leaves TEST with test mode already exited, Section 9.3): in PROVISIONING (1) HUK generation, (2) DRBG self-test and re-instantiation from the TRNG, (3) DevID keygen, (4) CSR out, (5) DevID certificate in, (6) creator ROTPK hashes, owner authority and lifecycle burned, (7) transition to SECURED.
- **EN-SEC-054** [MUST] No DevID, credential or ROOT key may be generated while the test-mode taint of EN-SEC-146 is set; key generation MUST start from a DRBG instantiated from the TRNG after the last test-mode exit.

## 8. Secure boot and ownership

### 8.1 Chain of trust

```mermaid
sequenceDiagram
  participant ROM as SROM (immutable)
  participant OTP
  participant BL as BL2 (flash, creator-signed)
  participant OCB as Owner control block (flash, sealed)
  participant FW as Main firmware (slot A/B, owner-signed)
  ROM->>OTP: read ROTPK hashes, revocation bits, lifecycle, counters, epochs
  ROM->>BL: load, verify header and both signatures (ECDSA P-384 and ML-DSA-65) with a non-revoked ROTPK, check creator SVN
  ROM->>BL: jump (BL2 measurement recorded)
  BL->>OCB: unseal, check MAC and OWNER_EPOCH, read owner authority and owner state
  BL->>FW: select slot (A/B state), verify header, key manifest and signature under the owner authority, check owner SVN
  BL->>FW: lock BOOT_ONLY keys, set boot-complete latch, jump
```

- **EN-SEC-060** [MUST] SROM MUST be immutable mask ROM and MUST be the only code executed out of reset.
- **EN-SEC-061** [MUST] SROM MUST verify both signatures of the BL2 image (ECDSA P-384 with SHA-384 and ML-DSA-65, Section 8.6) against a root authority whose SHA-384 hash (over the concatenated ECDSA P-384 and ML-DSA-65 public keys) matches a non-revoked ROTPK slot in OTP before executing any BL2 instruction. Both signatures MUST verify; a missing or invalid ML-DSA-65 signature is a verification failure. ML-DSA-65 verification used at this step MUST be provided by CRY/PKA hardware (or CRY mask ROM) that is available out of reset, not by flash-loaded microcode (EN-SEC-203).
- **EN-SEC-062** [MUST] OTP MUST hold at least 4 ROTPK hash slots with per-slot revocation fuses; slot 0 holds the creator root, slots 1 to 3 start unprogrammed and are used only by hard ownership (EN-SEC-167); revocation of slot i MUST be possible only by a signed command from firmware verified under a non-revoked slot.
- **EN-SEC-063** [MUST] Each boot stage MUST verify the next stage's signature, image type, hardware compatibility ID and the anti-rollback version of its domain (Section 8.4) before transferring control; verification MUST cover the full image including header, and code MUST execute from the same copy that was verified (no re-read from flash after verification). Images are not encrypted (EN-SEC-170); there is no decryption step.
- **EN-SEC-064** [MUST] On verification failure in SECURED state, the boot stage MUST NOT execute the image and MUST try the alternate slot, then enter recovery mode (Section 10.5); it MUST NOT fall back to unsigned code.
- **EN-SEC-065** [MUST] Boot measurement (SHA-384 of each verified image) MUST be recorded in SEC for attestation (Section 7).
- **EN-SEC-066** [MUST] Before main firmware starts, the bootloader MUST set the one-way boot-complete latch, after which BOOT_ONLY keys and OTP-write paths are inaccessible until reset.
- In lifecycle RAW and TEST, signature failures MAY be bypassed only under the TEST rules (Section 9.3); in no other state.

### 8.2 Image signing keys

- Two-level signing: a root (creator ROTPK in OTP, or the owner authority in the owner control block) signs a **key manifest** that authorizes image-signing keys (key usage, validity version range); image-signing keys sign images. This allows rotation without burning OTP.
- **EN-SEC-067** [MUST] Signing private keys MUST be held in an HSM or equivalent hardware token; the signing tools MUST support M-of-N authorization for root-key use (a process requirement for VER and Project Lead).

### 8.3 Open firmware: signed, not encrypted

Scott's decision (final): the project is completely open. Confidentiality of firmware is not a goal; authenticity and rollback protection are.

- **EN-SEC-170** [MUST] Firmware images MUST NOT be encrypted. The header flag `ENCRYPTED` is reserved: it MUST be zero, an image with it set MUST be rejected (`FW_IMAGE_INVALID`), and the device has no firmware-decryption key or path. This closes the firmware-encryption question (OI-SEC-04). *Ref:* amended; v0.1 Section 8.3 withdrawn.
- **EN-SEC-171** [MUST] The image format (header, signature block, key manifest, ownership blocks) and the signing and packaging tools MUST be published as open specification and open-source software under an open license, with test vectors, so that any owner can build and sign their own images. The format is Section 10.2 of this file; the tool behavior is defined by it, and the tool source is part of the open release.
- **EN-SEC-172** [SHOULD] Released firmware SHOULD be built reproducibly (bit-identical output from the published source and toolchain description) so an owner can check that a signed image matches its source.
- **EN-SEC-173** [MUST] No secret value (key, token, password, manufacturing seed) MAY be present in published source, binaries, tools, test vectors or build logs; the only secrets are keys in OTP, in KEY and in HSMs. The published SROM image hash is part of the release record.

### 8.4 Anti-rollback (two domains)

Two counters in OTP: the **creator SVN** (BL2, recovery image and creator-signed stages, at least 64 increments) and the **owner SVN** (main firmware and CRY microcode, at least 128 increments, shared across owners over the life of the device). The counters are not reset by an ownership transfer, so a transfer can never lower either one.

- **EN-SEC-068** [MUST] Each image header MUST carry a 32-bit security version (SVN); boot MUST refuse any image whose SVN is lower than the OTP counter of its domain (creator domain for image types 1 and 4, owner domain for types 2 and 3).
- **EN-SEC-069** [MUST] An OTP anti-rollback counter MUST advance (thermometer-coded fuses) only after the new image has booted successfully and been committed (Section 10.4), and only when the image header requests it (SVN greater than the counter).

### 8.5 Owner-controlled root of trust and ownership transfer

The creator (manufacturer) controls the first stage only (SROM and BL2). The owner controls everything above BL2: the owner authority keys (ECDSA P-384 and ML-DSA-65, and the optional unlock keys) are stored in a sealed **owner control block** (OCB) in flash, and BL2 verifies main firmware only under them. Hard ownership (EN-SEC-167) lets an owner also take over the ROM-level root. The mechanism follows the OpenTitan ownership-transfer model. After provisioning the owner is the factory-provisioned vendor authority. Scott's decision (final, 2026-12-04): field ownership transfer is allowed, and a transfer always wipes all device and owner-derived secrets except the factory DevID; there is no optional-wipe mode (OI-SEC-19 resolved).

| Owner state | Meaning | Main firmware runs? |
|-------------|---------|---------------------|
| OWNED | an owner authority is installed; transfer is locked | yes, if owner-signed |
| UNLOCKED | the current owner has opened a transfer window; BL2 accepts one CLAIM | no (BL2 ownership mode only) |

- **EN-SEC-160** [MUST] BL2 MUST verify main firmware, the CRY microcode and the key manifests only under the owner authority recorded in the OCB (and, for a hard-ownership device, ROM-level roots under EN-SEC-167); the creator MUST NOT be able to sign owner-domain images after a transfer, and a transfer MUST NOT change what SROM verifies.
- **EN-SEC-161** [MUST] A transfer window MUST open only by `SEC_OWNER_UNLOCK` (REG 40 v0.4 opcode 0x30, privilege FW, EN-SEC-230) carrying both an ECDSA P-384 signature and an ML-DSA-65 signature by the current owner's unlock keys over the signed message of EN-SEC-231 type 1 (REG 40 Section 10.7 `SecToken`; the `KEEP_DATA` flag is reserved, MUST be 0, and MUST be ignored if set). This is a strict claim: authorization is the current owner's token only; physical presence is not required for a normal transfer. The state becomes UNLOCKED, the device reboots into BL2 ownership mode, and a window that is not claimed within `OWNER_WINDOW_S` (default 600 s) or by the next power cycle closes without change (the old owner remains the owner; no wipe has occurred yet).
- **EN-SEC-162** [MUST] `SEC_OWNER_CLAIM` (REG 40 v0.4 opcode 0x31, privilege FW, mailbox only) is accepted only while `SEC_STATUS.OWNER_STATE` is UNLOCKED (EN-SEC-230). It MUST carry the new OCB content {new owner authority public keys (ECDSA P-384 and ML-DSA-65), new unlock keys, starting owner SVN (at least the current counter), flags (`HARD_OWNERSHIP`)} and proof-of-possession signatures by the new owner authority (both algorithms) over the signed message of EN-SEC-231 type 2. BL2 MUST verify both signatures, perform the wipe of EN-SEC-163, write the new OCB (sealed with a MAC key derived from the HUK and the new `OWNER_EPOCH`), advance the OTP `OWNER_EPOCH`, set state OWNED, write an audit entry, and reboot. At most one CLAIM is accepted per window. Subsequent attestation (EN-SEC-052) MUST report the new owner key hash and the new `OWNER_EPOCH`.
- **EN-SEC-163** [MUST] Wipe-on-transfer is mandatory: a successful `SEC_OWNER_CLAIM` (and an owner-reset strap event, EN-SEC-174) MUST zeroize every owner-derived and device secret except the factory DevID. The wipe includes: all CREDENTIAL and SERVICE keys and their wrapped blobs, trust stores, tickets and STEK, session and ephemeral key RAM, DRBG running state (then re-instantiate from the TRNG), stored configuration, and the audit log after a final "wipe for transfer" entry; and it MUST advance `KEK_EPOCH` in OTP so that every old blob is cryptographically unreadable. The factory DevID (IDENTITY, FACTORY) is kept, as justified in EN-SEC-050. The time floor `T_floor` is kept (it is not a secret, EN-SEC-158). The HUK itself is OTP and cannot be erased; advancing `KEK_EPOCH` is the cryptographic equivalent of discarding every HUK-derived wrapping key. There is no `KEEP_DATA` path. A new owner cannot obtain the previous owner's private keys.
- **EN-SEC-164** [MUST] Anti-rollback and transfer: the creator and owner SVN counters (Section 8.4) are never decreased or reset by a transfer; a new owner MUST sign images with an SVN at least equal to the current owner counter; images signed by the previous owner fail verification under the new authority regardless of SVN. The OCB carries `OWNER_EPOCH` so an old OCB (older owner) replayed from a flash backup fails the OTP epoch check.
- **EN-SEC-165** [MUST] Every ownership state change MUST be visible: REG `SEC_STATUS.OWNER_STATE` (REG 40 v0.4), an IF-19 event (code OWNER_UNLOCKED, OWNER_CLAIMED, OWNER_WIPED, severity WARN), an audit entry, and the attestation fields `owner state`, `OWNER_EPOCH` and `owner key hash`; a board MAY also drive an `owner_unlocked` indicator pin. After a CLAIM the DevID attestation (EN-SEC-052) MUST report the new owner's key hash and epoch, so a verifier can tell who owns the device and what runs on it.
- **EN-SEC-166** [MUST] The OTP controller MUST enforce per-region access rules in hardware: HUK region readable only by the KEY KDF; ROTPK, counter, epoch and lifecycle regions writable only by BOOT/SCTL hardware sequences before the boot-complete latch; no region writable by the CPU after the latch.
- **EN-SEC-167** [SHOULD] Hard ownership is allowed in v1 but is not required: a CLAIM with `HARD_OWNERSHIP` set MAY burn the owner's root hash (hybrid authority, EN-SEC-061) into one of the unprogrammed ROTPK slots 1 to 3 and MAY revoke slot 0, moving the ROM-level root to the owner; it is irreversible, allowed at most 3 times in a device's life, requires the UNLOCK token to carry `ALLOW_HARD`, and MUST be visible as in EN-SEC-165.

- **EN-SEC-174** [MAY] A board MAY implement an owner-reset strap (sampled once at reset, with debounce) that recovers from a lost owner key. The strap MUST be disabled unless the OTP bit `OWNER_RESET_EN` is programmed (default off). When the strap fires it MUST perform the wipe of EN-SEC-163 first, then open an UNLOCKED window as in EN-SEC-161 (no previous-owner token), decrement a 16-step OTP `OWNER_RESET_CTR` (refuse with `SEC_LIMIT_REACHED` when exhausted), and accept one CLAIM. A strap that does not wipe is forbidden. The strap is physical presence for lost-key recovery only; it is not required for a normal authenticated transfer.
- **EN-SEC-230** [MUST] Privilege and state gates for the REG 40 v0.4 ownership and test-mode opcodes (answers OI-REG-25): `SEC_OWNER_UNLOCK`, `SEC_OWNER_CLAIM` and `SEC_TM_ENTER` MUST use privilege class FW (blocked by `ADMIN_LOCK.FW_LOCK`); their signatures remain the real authorization. `SEC_TM_EXIT` MUST have no privilege class and MUST NEVER be blocked by `ADMIN_LOCK` or `FW_LOCK` (fail-safe: leaving test mode is the safe direction). `SEC_OWNER_CLAIM` is mailbox-only and is accepted only while `OWNER_STATE` is UNLOCKED; BL2 ownership mode MAY present as `DEV_STATUS.RECOVERY_MODE` = 1, but a firmware-recovery boot with `OWNER_STATE` = OWNED MUST refuse CLAIM with `SEC_WRONG_STATE`. The gate is `OWNER_STATE`, not `RECOVERY_MODE` alone. `SEC_TM_ENTER` MUST also require lifecycle TEST and MUST complete with `SEC_WRONG_STATE` and change nothing otherwise (EN-SEC-140, EN-SEC-141).
- **EN-SEC-231** [MUST] Ownership and test-mode tokens MUST be hybrid, consistent with the boot chain (EN-SEC-061, 198): every `SecToken` carries both an ECDSA P-384 signature (`sig_classic_len` = 96) and an ML-DSA-65 signature (`sig_pq_len` = 3,309); a token with either length 0, or with `sig_pq_len` optional, is `SEC_AUTH_FAILED` (answers OI-REG-26). The REG 40 Section 10.7 envelope is accepted: a 72-byte `SecChallenge` `{nonce[32], device_id[32], owner_epoch, lifecycle, owner_state, tm_entries, rsvd}` and a 56-byte `SecToken` header `{magic = 0x4B544E45, version = 1, type, flags, epoch, nonce[32], content_len, sig_classic_len, sig_pq_len}` followed by `content`, the classical signature and the PQ signature. `device_id` is the 16-byte OTP unique id (attestation field, EN-SEC-052) in bytes [0:15], bytes [16:31] zero. Challenge lifetime and single-use are EN-REG-144 (60 s or next CHALLENGE or any reset); the transfer window lifetime is `OWNER_WINDOW_S` (EN-SEC-161); no separate expiry field is required in the header. Scope is the `type` (1 UNLOCK, 2 CLAIM, 3 TM_ENTER). The signed message, owned here, is: type 1 `{ "EN-UNLOCK", type, device unique id, nonce, lifecycle, owner_state, OWNER_EPOCH }`; type 2 `{ "EN-CLAIM", type, device unique id, nonce, lifecycle, owner_state, OWNER_EPOCH + 1, hash of content }` (content includes the starting owner SVN); type 3 `{ "EN-TM-ENTER", type, device unique id, nonce, lifecycle, owner_state, feature_mask }`. Both signatures MUST verify over that message, and every field of the outstanding challenge except `tm_entries` (informational) MUST match, before any state change (EN-REG-145). `KEEP_DATA` (UNLOCK flag bit 0) is reserved, MUST be 0, and MUST be ignored if set.

OTP budget for ownership (OI-SEC-19 resolved): `OWNER_EPOCH` 32 fuses, `KEK_EPOCH` 16 fuses, `TM_ENTRIES` 64 fuses (Section 9.3), owner SVN 128 fuses (shared over the device life; a transfer never resets it; a new owner signs with an SVN at least the current counter, EN-SEC-164), creator SVN 64 fuses, `OWNER_RESET_EN` 1 fuse plus `OWNER_RESET_CTR` 16 fuses, ROTPK slots 4 x 384 bits plus revocation 4 (Section 15).

### 8.6 Post-quantum signatures for boot and firmware (MUST, `FEAT_PQ_SIG`)

Scott's decision (final, 2026-12-04): firmware signing in v1 is hybrid ECDSA P-384 + ML-DSA-65 (FIPS 204); both signatures MUST verify. OI-SEC-20 is resolved for the chain, the header, tooling and LMS.

- **EN-SEC-168** [MUST] [FEAT_PQ_SIG] Every boot and firmware image (BL2, main firmware, CRY microcode, recovery) MUST carry a hybrid signature over the same header and payload hash: ECDSA P-384 with SHA-384 (r then s, 96 bytes, big-endian integers) and ML-DSA-65 (FIPS 204; public key 1,952 bytes, signature 3,309 bytes). Both signatures MUST verify before the image is executed or marked PENDING (EN-SEC-061, EN-SEC-080). The signature block of Section 10.2 carries both. Verification is in CRY (`CAP_MLDSA`). The OTP bit `PQ_SIG_REQUIRED` MUST be programmed at manufacturing and is one-way (never cleared); v1 firmware treats a cleared bit as a manufacturing fault and refuses to boot in SECURED. A downgrade to a classical-only image MUST NOT be possible.
- **EN-SEC-169** [MAY] LMS (SP 800-208) in SROM is not used in v1: hybrid ML-DSA-65 is required at every stage, including SROM, so a second post-quantum scheme would add a stateful HSM signing process and ROM complexity without a security need. An LMS path in SROM remains a reserved option only if ML-DSA-65 cannot be made available in CRY out of reset (EN-SEC-203, OI-SEC-33); it is not a v1 requirement.
- **EN-SEC-203** [MUST] ML-DSA-65 signature verification MUST be implemented in the CRY/PKA hardware (or in a CRY mask ROM) and MUST be available out of reset, without flash-loaded microcode, so that SROM can verify BL2 (EN-SEC-061). Flash-loaded CRY microcode MAY accelerate later stages but MUST NOT be required for the SROM-to-BL2 verify. Provisional budget, for the Hardware Engineer to confirm (OI-SEC-33, MEM 13 Section 7 currently budgets 250 ms with two ECDSA P-384 verifies and 64 KiB of SROM): ML-DSA-65 verify in CRY at most 5 ms, SROM glue at most 4 KiB, no increase of the 64 KiB SROM allocation.

The open signing tools (EN-SEC-171) MUST produce the hybrid signature block and the key manifest of Section 10.2, with published test vectors for both algorithms. Image-signing and root keys stay in an HSM (EN-SEC-067); ML-DSA-65 is stateless, so no LMS state is required in the HSM. A PQ DevID and PQ protection of the factory transport key remain open (OI-SEC-20 residual).

## 9. Lifecycle states, test mode and diagnostics

### 9.1 Lifecycle states

| State | Debug | Secure boot | Keys | Test mode | Entry |
|-------|-------|-------------|------|-----------|-------|
| RAW | open | not enforced | none | not available | wafer |
| TEST | open (full) | not enforced; test images allowed in test mode | test-derived only (different KDF context) | available through the entry procedure (Section 9.3) | RAW to TEST by tester |
| PROVISIONING | restricted (no CPU halt in SEC) | enforced | HUK, DevID generation | forced off, unavailable | TEST to PROVISIONING (fuse), only with test mode exited |
| SECURED | locked; authenticated unlock only for non-secret debug (Section 11) | enforced | all | unavailable | PROVISIONING to SECURED (fuse) |
| RMA | open after secrets destroyed | enforced for ROM to BL2 | all CREDENTIAL, IDENTITY, SERVICE destroyed; HUK-derived keys differ | unavailable | SECURED to RMA by signed RMA token plus local command |
| DECOMMISSIONED | locked | none | all destroyed; crypto services disabled | unavailable | any to DECOMMISSIONED |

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

### 9.2 Lifecycle requirements

- **EN-SEC-070** [MUST] Lifecycle state MUST be encoded in OTP such that transitions are one-way (forward only) and any single-fuse fault resolves to the more restrictive state.
- **EN-SEC-071** [MUST] Transition SECURED to RMA MUST require an RMA token signed by a manufacturer RMA key bound to the device unique ID, and MUST zeroize and render unrecoverable all IDENTITY, CREDENTIAL and SERVICE keys before debug is opened.
- **EN-SEC-072** [MUST] Production firmware MUST refuse to operate network-facing TLS in TEST or RAW state unless the image is a signed test image carrying the header flag `TEST_IMAGE` (Section 10.2); a `TEST_IMAGE` image MUST be accepted only in lifecycle TEST with test mode active and MUST be rejected in every other state (a `TEST_IMAGE` flag in SECURED, PROVISIONING, RMA is `FW_IMAGE_INVALID`). The marker is part of the signed header, is included in the boot measurement, and is reported in attestation flag bit 1. *Ref:* amended in v0.2.
- Lifecycle state is readable by the host (REG `SEC_STATUS.LIFECYCLE`, REG EN-REG-033) and included in attestation.
- **EN-SEC-175** [MUST] The transition TEST to PROVISIONING MUST be refused by SCTL unless test mode has exited (latch clear, zeroization complete, DRBG re-instantiated from the TRNG, Section 9.3), and leaving TEST MUST force test mode off.

### 9.3 Test mode: entry and exit procedure

Two nested layers (ARCH EN-ARCH-014, OI-ARCH-21 resolved by Project Lead): lifecycle TEST, owned here, is the gate; ARCH "test mode" is a runtime enable inside the gate, entered only through the procedure below. Test mode is not available in any other lifecycle state and is not available in production after an authenticated entry; there is no authenticated production path.

- **EN-SEC-140** [MUST] The hardware signal `test_mode_en` MUST equal (lifecycle decoded from OTP is TEST) AND (the volatile test-mode latch is set). The latch MUST be cleared by every reset and power cycle, MUST be settable only by the entry procedure of EN-SEC-141 and only while the lifecycle is TEST, and MUST NOT be settable by firmware writes, REG writes or any debug access in any state; after the lifecycle leaves TEST (OTP forward-only, EN-SEC-070) `test_mode_en` is permanently 0 by hardware. Test mode state MUST be visible in REG `DEV_STATUS.TEST_MODE` and in attestation. *Ref:* ARCH EN-ARCH-014.
- **EN-SEC-141** [MUST] Entry authentication: `SEC_TM_ENTER` (REG 40 v0.4 opcode 0x32, privilege FW, EN-SEC-230) is a challenge-response and is accepted only while the lifecycle is TEST (`SEC_WRONG_STATE` and no state change otherwise). SCTL returns a 32-byte DRBG nonce, the device unique id and the lifecycle in the `SecChallenge` of EN-SEC-231; the tester answers with both an ECDSA P-384 signature and an ML-DSA-65 signature by the TEST authorization keys (the SHA-384 hash of the hybrid public keys is programmed in OTP at RAW to TEST) over the signed message of EN-SEC-231 type 3. Failed attempts MUST be limited to 5 per power cycle with a doubling delay (starting at 1 s), and an entry beyond the 64th (the `TM_ENTRIES` OTP thermometer) MUST be refused.
- **EN-SEC-142** [MUST] Zeroization on entry: before the latch is set SEC MUST (a) zeroize all secure key RAM, (b) zeroize the DRBG state and require `tm_seed` before the first IF-12 `get`, (c) destroy all TLS session keys and abort all TLS sessions (the TLS block receives `quiesce`), (d) set runtime time to untrusted and suspend persistence of `T_floor`, and (e) burn the next `TM_ENTRIES` fuse; the entry is acknowledged only after all five have completed. Persisted wrapped blobs are untouched and unreadable in TEST because the KDF context differs (EN-SEC-034).
- **EN-SEC-143** [MUST] The test-mode features, and the only ones, are: the deterministic DRBG (IF-12 `tm_seed`, `tm_reseed`, `tm_status`); EPHEMERAL `key_import` for RFC 8448 replay (IF-10); raw TRNG sample access; acceptance of `TEST_IMAGE` images; secret-exposing error injection (forced tag failure, forced RNG health failure, ECC injection into KEY or secure key RAM); the connection of IF-11 to trace or debug paths (IFC EN-IFC-025); lossless IF-20 trace used as a test oracle (still never carrying keys or TLS plaintext, EN-IFC-026); the IF-17 operations `tm_scale`, `tm_warp`, `tm_freeze`; TLS key logging (TLS 30 EN-TLS-062); and the secret-exposing class of REG `TEST_INJECT`. Each of them MUST be gated in the owning block's hardware or logic by `test_mode_en` and MUST return `ST_PERM` (REG `PERMISSION`, detail 3) when it is 0, in every build. *Ref:* ARCH EN-ARCH-020; IFC EN-IFC-029.
- **EN-SEC-144** [MUST] Exit: test mode ends on `SEC_TM_EXIT` (REG 40 v0.4 opcode 0x33), on any reset or power cycle, on tamper or `SEC_FAULT`, and on any lifecycle transition out of TEST. `SEC_TM_EXIT` has no privilege class and MUST NEVER be blocked by `ADMIN_LOCK` or `FW_LOCK` (EN-SEC-230; fail-safe). On exit SEC MUST clear the latch in hardware, zeroize all secure key RAM including every imported test key, uninstantiate the DRBG and re-instantiate it from the TRNG before any key generation, abort all TLS sessions, set runtime time to untrusted, and acknowledge only after completion (the CQE is posted only after those actions; SUCCESS also when test mode was not active). Exit MUST NOT skip zeroization or reveal secrets. Test mode MUST be unavailable in every later state with no override.
- **EN-SEC-145** [MUST] Audit logging of test mode: each entry and exit MUST record (what) event, requested feature mask, authorizing key id, nonce, `TM_ENTRIES` value, UTC time and `trusted` flag; (where) in three places: the audit chain of Section 6.8 under the TEST-context audit key (tamper-evident while in TEST; not verifiable after leaving TEST because the key context differs), the OTP `TM_ENTRIES` thermometer (permanent and tamper-evident, never erasable), and an IF-19 event (not tamper-evident); and test-mode state and `TM_ENTRIES` MUST appear in `SEC_STATUS` and in attestation.
- **EN-SEC-146** [MUST] Sticky taint: from the first entry the device is tainted; `tm_status.tainted` reports it until the lifecycle leaves TEST. A tainted device MUST NOT generate DevID, IDENTITY, CREDENTIAL or ROOT keys (EN-SEC-054), and every later attestation carries `TM_ENTRIES` so a verifier can see whether test mode was ever entered; a value of 0 means never.
- **EN-SEC-147** [MUST] Non-security diagnostics are not test mode (ARCH EN-ARCH-021): they MUST work in every lifecycle state through MGT without any test-mode or lifecycle gate, and MUST NOT expose key material, TLS secrets or plaintext (EN-SEC-200).
- **EN-SEC-148** [MUST] SEC MUST keep the interface between the two layers explicit: no block may implement its own test-mode switch; every test-mode gate MUST use `test_mode_en` (IF-28), and a block with a gate MUST be exercised by the negative test of EN-SEC-123 in every lifecycle state.
- **EN-SEC-149** [SHOULD] Test-mode sessions SHOULD be time-limited by hardware (`TM_MAX_S`, default 3600 s) after which the latch clears as in EN-SEC-144.

### 9.4 Non-security diagnostics and the catch-all

- **EN-SEC-200** [MUST] No test or diagnostic operation, in any lifecycle state other than TEST with test mode active, MAY reveal key material, TLS secrets (including traffic secrets, exporter secrets, ticket keys, PSKs, ML-KEM keys and shared secrets) or plaintext application data, directly or through any interface (REG, MGT, IF-18 counters, IF-19 events, IF-20 trace, snapshots, error codes, timing counters, assertion records, loopbacks, BIST output, crash records, telemetry). In test mode only the features of EN-SEC-143 may expose anything, and key material and TLS plaintext are never exposed even then except as EN-SEC-143 states for RFC 8448 replay and key logging. *Ref:* ARCH EN-ARCH-021, EN-IFC-026. *Verify:* negative test over every diagnostic opcode, register and trace tap in every lifecycle state (EN-SEC-123).

### 9.5 Cross-reference to the DFT hooks (VER 50 Section 9.1)

| DFT | Hook | Class | SEC position |
|-----|------|-------|--------------|
| DFT-01 | loopbacks | non-security diagnostic | every state via MGT; on-device socket loopback must not bypass TLS key policy |
| DFT-02 | counters | non-security | every state; TLS counters TC-01..TC-20 and DRBG counters hold no secrets |
| DFT-03n | non-secret error injection | non-security | every operational state; SEC confirms none can disclose secrets (EN-SEC-200) |
| DFT-03s | secret-exposing error injection | test mode | EN-SEC-143 |
| DFT-04n | secret-free IF-20 trace | non-security | every state (EN-IFC-026) |
| DFT-04s | lossless IF-20 trace as oracle | test mode | EN-SEC-143; never carries keys or plaintext |
| DFT-05 | deterministic RNG, ephemeral key injection | test mode | EN-SEC-026, EN-SEC-143 |
| DFT-06 | time warp | test mode | EN-SEC-143, EN-SEC-159 (floor untouched) |
| DFT-07 | secret-free snapshots (including TLS session state) | non-security | every state; session state excludes keys and plaintext (sequence numbers and counts allowed) |
| DFT-08 | drop-reason codes | non-security | every state |
| DFT-09 | assertion and fatal-error record | non-security | every state; no secrets (EN-SEC-200) |
| DFT-10 | BIST and KATs | non-security | KATs at every boot (EN-SEC-192); memory BIST at manufacturing |
| DFT-11 | JTAG, boundary scan, scan | SEC lockout | open in RAW and TEST, locked in SECURED (EN-SEC-090 to 093), independent of test mode; boundary-scan on assembled boards: OI-SEC-18 |
| DFT-12 | capability register | non-security | every state |

REG 40 v0.3 EN-REG-126 and MGT 42 Table 7.6 have landed the class N / class S split of `TEST_INJECT`: class N (non-secret) is a privileged CFG diagnostic in every lifecycle state; class S is a test-mode feature under EN-SEC-143. SEC accepts that split (answers MGT OI-MGT-04 and REG OI-REG-19). Remaining conflicts are in OI-SEC-18: no `SEC_TM_ENTER`/`SEC_TM_EXIT` opcodes; IF-22 `lifecycle()` has four states; VER DFT-11 expects boundary-scan visibility on production boards. VER OI-VER-27 is answered in Section 15.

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
  FW->>FW: verify header, signatures, SVN >= OTP counter of the domain, HW ID; mark B PENDING
  H->>FW: FWUP_ACTIVATE (reset)
  BL->>BL: boot B as TRIAL (attempts=3), watchdog armed
  FW->>BL: (new fw self-test OK + host FWUP_CONFIRM or auto-confirm timer) -> COMMIT B, advance counter if requested
  Note over BL: on watchdog or 3 failed attempts -> revert to A
```

### 10.2 Image header (little-endian, 256 bytes, followed by payload and signature block)

Header version 2 is required in v1 (hybrid signatures). A version-1 header, or a version-2 header with `HYBRID_PQ` clear, is rejected (`FW_IMAGE_INVALID`).

| Offset | Size | Field |
|--------|------|-------|
| 0 | 4 | magic `0x4E455745` ("EWEN") |
| 4 | 2 | header version = 2 |
| 6 | 2 | image type (1 BL2, 2 main FW, 3 CRY microcode, 4 recovery) |
| 8 | 4 | hardware compatibility ID |
| 12 | 4 | security version (SVN); domain by image type (Section 8.4) |
| 16 | 4 | firmware version (major.minor.patch.build, 8 bits each) |
| 20 | 4 | payload length |
| 24 | 4 | load address |
| 28 | 4 | entry offset |
| 32 | 4 | flags: bit0 ENCRYPTED (reserved, MUST be 0, EN-SEC-170), bit1 ADVANCE_AR, bit2 TEST_IMAGE (EN-SEC-072), bit3 HYBRID_PQ (MUST be 1, EN-SEC-168), bits31:4 reserved = 0 |
| 36 | 2 | classical signing key ID (index in key manifest, ECDSA P-384) |
| 38 | 2 | ML-DSA-65 signing key ID (index in key manifest) |
| 40 | 48 | SHA-384 of payload |
| 88 | 12 | reserved = 0 (was the encryption IV) |
| 100 | 8 | build timestamp (UTC seconds): floor for `T_floor` (EN-SEC-151) |
| 108 | 48 | SBOM hash: SHA-384 of the SBOM document that ships with the image (EN-SEC-181) |
| 156 | 8 | support end date (UTC seconds, 0 = not stated, EN-SEC-184) |
| 164 | 92 | reserved = 0 |

Signature block (after payload), big-endian for cryptographic fields:

1. Key manifest, variable length, little-endian framing: magic `0x4D4B4E45` ("ENKM"), version 2, `u16` key count, then per key: `u16` key ID, `u16` algorithm (1 ECDSA P-384, 2 ML-DSA-65), `u16` usage, `u32` min SVN, `u32` max SVN, `u16` public-key length, public key (SPKI DER; 1,952 bytes raw or SPKI for ML-DSA-65, P-384 SPKI for ECDSA), SHA-384 of the public key. The manifest is itself signed by the creator ROTPK or the owner authority with the same hybrid scheme (ECDSA 96 bytes then ML-DSA-65 3,309 bytes) over SHA-384 of the manifest body.
2. Image signatures over SHA-384(header || payload): ECDSA P-384 (r then s, 96 bytes) then ML-DSA-65 (3,309 bytes). Total signature material after the manifest: 3,405 bytes.

The signing tools of EN-SEC-171 MUST emit this layout and MUST reject an image that omits either signature.

### 10.3 Requirements

- **EN-SEC-080** [MUST] The device MUST accept firmware only via the authenticated update path; images MUST be fully verified (both signatures, HW ID, image type, header version 2, `HYBRID_PQ` set, SVN not below the counter of its domain, reserved fields zero, `ENCRYPTED` clear) before being marked PENDING.
- **EN-SEC-081** [MUST] The device MUST keep two firmware slots (A/B) for main firmware so that the running image is never overwritten during update.
- **EN-SEC-082** [MUST] A newly activated image MUST boot in TRIAL state with a bounded attempt count (default 3) and an armed hardware watchdog; if it does not reach COMMIT, the bootloader MUST revert to the previous committed slot.
- **EN-SEC-083** [MUST] The anti-rollback counter MUST be advanced only after COMMIT (EN-SEC-069), so revert remains possible until then.
- **EN-SEC-084** [MUST] Firmware update commands MUST require host privilege `FW_ADMIN` (REG opcodes 0x29 to 0x2E, privilege class F, blocked by `ADMIN_LOCK.FW_LOCK`) and be logged to the audit chain and MGT with old and new version and SVN.
- **EN-SEC-085** [MAY] Downgrade to a lower firmware version with SVN not below the counter MAY be allowed by policy (`FWUP_ALLOW_DOWNGRADE`, default 0); downgrade below the counter MUST be impossible.
- Slot state record (in flash, MAC-protected): per slot {state in EMPTY, PENDING, TRIAL, COMMITTED, INVALID; attempts; version; SVN}.

### 10.4 Commit

COMMIT occurs when the new firmware passes its power-on self-tests (CRY CASTs, DRBG instantiate, network bring-up) and the host issues `FWUP_CONFIRM`. `FWUP_AUTOCONFIRM_S` (default 0) remains off: the device MUST NOT auto-COMMIT. The TRIAL rollback deadline is MGT key `fw.confirm_timeout` (0x0807, default 600 s, MGT EN-MGT-033). This answers OI-MGT-05 and VER TF-MGT-05: SEC confirms the 600 s default as the rollback deadline, not as an auto-commit timer. If `FWUP_CONFIRM` has not been received within that time of reaching READY, the next R3 (and an automatic R3 if `sys.fatal_policy` or an equivalent policy so directs) MUST revert to the previous COMMITTED image and MUST write an audit entry.

### 10.5 Recovery

- **EN-SEC-086** [MUST] If no slot verifies, the device MUST enter recovery mode: a minimal signed recovery image (creator domain) or SROM-resident loader exposing only the host-interface firmware-download command set; networking and TLS MUST be disabled in recovery mode.
- **EN-SEC-087** [MUST] Recovery images MUST pass the same signature and anti-rollback checks as normal images.

### 10.6 Detail codes carried to REG (answers REG OI-REG-07)

`FWUP_END` RESULT1 on error and `FW_STATUS.BOOT_ERROR` carry these SEC detail codes: 0x01 bad magic or header version; 0x02 hardware ID mismatch; 0x03 image type not allowed in this slot or state; 0x04 reserved field nonzero or `ENCRYPTED` set; 0x05 payload hash mismatch; 0x06 classical signature invalid; 0x07 post-quantum signature missing or invalid; 0x08 key manifest invalid or key outside its validity range; 0x09 SVN below the counter; 0x0A root not in OTP, revoked or owner authority mismatch; 0x0B `TEST_IMAGE` outside test mode; 0x0C truncated image; 0x0D slot state error; 0x0E ownership state does not allow the update.

## 11. Debug lockdown

- **EN-SEC-090** [MUST] In SECURED state, JTAG/SWD and any manufacturing test or scan interface MUST be disabled in hardware out of reset (fail-closed), with no software-only enable path.
- **EN-SEC-091** [MUST] Authenticated debug unlock in SECURED MUST use a challenge-response: SCTL emits a 32-byte DRBG nonce plus device ID; unlock requires an ECDSA P-384 signature by a debug-authorization key whose public key hash is in OTP; the unlock MUST be scoped (main CPU only) and MUST never grant access to SEC internals, secure key RAM, OTP secrets or the HUK; unlock persists only until reset. Debug unlock is not test mode and never enables any EN-SEC-143 feature.
- **EN-SEC-092** [MUST] Any debug unlock in SECURED MUST be recorded (audit chain and MGT event) and MUST be reflected in attestation and in `SEC_STATUS.DEBUG_UNLOCKED`.
- **EN-SEC-093** [MUST] Scan chains MUST exclude or reset key-holding flops when scan mode is entered.
- **EN-SEC-094** [MUST] Production firmware MUST NOT expose an interactive shell on UART or console, and no log or telemetry output MUST contain secret material (EN-SEC-200; TLS 30 EN-TLS-062).

## 12. Side-channel and fault-injection considerations

- **EN-SEC-100** [MUST] All operations on secret data (AES, GHASH, ChaCha and Poly1305, HMAC, ECC scalar multiplication, ECDSA, RSA private operations, ML-KEM keygen, encaps and decaps, ML-DSA verify of secret-dependent paths, MAC, tag, Finished and binder comparisons, secret-dependent record parsing) MUST be constant-time with respect to secrets: no secret-dependent branches, memory addresses or variable-latency instructions. *Verify:* leakage assessment by fixed-versus-random TVLA (Welch t-test) with |t| below 4.5 at every sample point over at least 1,000,000 traces per primitive on the RTL or gate-level power model (first order), and for any firmware code on secrets a dudect-style timing test with |t| below 4.5 over at least 10,000,000 measurements.
- **EN-SEC-101** [MUST] ECC scalar multiplication MUST use a regular ladder or fixed-window algorithm with scalar blinding and projective coordinate randomization; RSA private operations (if implemented) MUST use exponent and base blinding; ML-KEM decapsulation MUST use constant-time arithmetic and implicit rejection (EN-SEC-133).
- **EN-SEC-102** [MUST] AES hardware MUST include first-order DPA countermeasures (masking or equivalent) for keys of IDENTITY, CREDENTIAL and SERVICE class; TLS traffic keys SHOULD use the same engine.
- **EN-SEC-103** [MUST] SEC MUST include voltage, clock-glitch and temperature sensors; triggering MUST cause zeroization of secure key RAM and reset (configurable alarm versus reset only for temperature). The trip points are PROVISIONAL, pending characterization by the Hardware Engineer: undervoltage below 90 percent and overvoltage above 110 percent of nominal core voltage; a clock period shorter than 75 percent of nominal for one cycle, or a frequency outside nominal plus or minus 20 percent; junction temperature below minus 45 degrees C or above 135 degrees C; minimum detectable glitch width 5 ns. Response time: zeroization of secure key RAM starts within 1 microsecond and completes within 10 microseconds of a trip, reset is asserted within 20 microseconds, and no key bit is readable by the CPU after a trip. *Verify:* T on silicon by injected supply and clock excursions; the trip points are parameters in OTP trim and MUST be re-confirmed after characterization (OI-SEC-23).
- **EN-SEC-104** [MUST] Security-critical decisions in SROM and BL2 (signature result, lifecycle, debug enable, owner state) MUST be fault-hardened: redundant checks with non-trivial encodings (32-bit constants with Hamming distance at least 16 between the true and false values) and control-flow integrity counters. Fault model: one fault per attack attempt, being (a) the skip of one instruction, (b) the corruption of one register or memory word to an arbitrary value, (c) a flip of any single bit of a value read from OTP or flash, or (d) one glitch at any clock edge. Requirement: no single fault of this model may cause acceptance of an invalid signature, a less restrictive lifecycle, debug or owner state, or omission of the boot-complete latch. *Verify:* I and A: inspection of every decision in the boot path against the model, plus a simulation campaign with exhaustive single-instruction-skip and single-bit-flip injection over the SROM and BL2 decision code with zero successful bypasses.
- **EN-SEC-105** [MUST] Signature generation MUST be followed by verification (EN-SEC-016) and RSA-CRT results verified, to defeat fault attacks that leak keys; ML-KEM encapsulation and decapsulation MUST be protected against fault attacks that skip the implicit-rejection or re-encryption check (redundant execution or an equivalent check).
- **EN-SEC-106** [MUST] The latency of an AEAD open, HMAC or comparison job MUST depend only on the job length and not on whether the tag or MAC is valid, so a network peer cannot distinguish a bad MAC from a good one by timing (AEAD only: there is no CBC padding oracle). *Verify:* RTL simulation shows identical completion cycles for valid and invalid tags at every tested length.
- Shared-resource channels (informative, no requirement): CRY scheduling between sessions can leak the length of one session's records to another only to the extent TCP already reveals it.

## 13. Host isolation and memory protection

### 13.1 Host command path

- **EN-SEC-110** [MUST] Host DMA MUST be restricted by the host interface to host-designated buffer regions; the device MUST NOT allow host-initiated reads of device internal memory except explicitly shared queues and buffers (details for packet rings: EN-SEC-222 to 226).
- **EN-SEC-111** [MUST] All host mailbox commands MUST be length- and range-checked before processing; malformed commands MUST fail without side effects.
- **EN-SEC-112** [MUST] Main firmware MUST run with an MPU or MMU configuration enforcing W^X and separating network-parsing tasks (TCP, TLS, L3) from management and credential handling. *Ref:* ARCH Section 3.
- **EN-SEC-113** [MUST] Plaintext socket data for one connection MUST NOT be readable by another connection's context; buffers MUST be cleared on release when they held plaintext or handshake data.

### 13.2 L2 host packet path (new in v0.2, scope change)

Scope change (Project Lead, attributed to Scott, 2026-12-04): v1 adds an L2 packet path that lets a host operating system use the device as an ordinary NIC at the same time as the on-device TCP/IP and TLS stack. ARCH 00 v0.11 and IFC 01 v0.11 activate `FEAT_L2PT` and IF-25 (packet-switch block: PSW). REG 40 v0.4, MGT 42 v0.2, PKT 44 v0.1 and L3 20 / TCP 21 v0.6 specify the path. The requirements below are the security contract on that path. Terms: **device stack** = NET, XPT, TLS, SCE and their buffers; **host path** = the L2 rings between the host and PSW/MAC through HIF; `MAC_dev` = the device stack's MAC address; `MAC_host` = the MAC address the host OS uses. The default is separate MACs with `MAC_host` != `MAC_dev` and separate IP addresses. Shared-IP under separate MACs is an optional privileged mode (EN-SEC-239). Shared-MAC is an optional v1 mode `FEAT_SHARED_MAC`, off by default (Project Lead ruling on OI-SEC-37; EN-SEC-238..244).

Trust model: the host OS is trusted to configure the device (privileged admin), but its packet path is untrusted data: a host process with access to the rings is treated as X3 and must not be able to reach TLS plaintext, keys, or device-stack state, and must not be able to impersonate the device stack. Frames from the network on the host path are untrusted by the host (the device is not a firewall for the host).

**Isolation: buffers, steering, memory protection**

- **EN-SEC-210** [MUST] Buffer ownership: host-path frames MUST live only in cells of the dedicated PBM pools `PKT_RX` and `PKT_TX` (IF-16 enums 6 and 7; this pair was previously called `L2_HOST` in this file, OI-ARCH-31), with a fixed quota that is never lent to another pool. PBM MUST enforce by hardware an access list on IF-16: the requester ids of the host path (PSW host-path RX writer, HIF L2 DMA engine, PSW/MAC TX reader for host frames) may `alloc`, `ref`, read, write and `free` only cells whose pool is `PKT_RX` or `PKT_TX`; any access to a cell of another pool (RX_INGRESS after steering, REASM, TX, SOCK, TLS_REC, CTRL) MUST fail without effect and raise an IF-19 event. A frame steered to the host path, including a host copy of a frame also delivered to the device stack, moves into `PKT_RX` ownership without sharing cells with the device stack, and cells leaving `PKT_RX` or `PKT_TX` return to their own free list only, zeroized if they had held anything other than a frame body of at most its valid length.
- **EN-SEC-211** [MUST] Classifier and steering: the PSW/MAC classifier MUST assign every received frame exactly one destination in {DEVICE_STACK, HOST_L2, DROP} by default-deny rules applied in hardware before any buffer is shared (unmatched traffic, including unmatched unicast, is DROP; REG 40 v0.4 withdrew `l2.default_policy`, EN-SEC-233 (d)). A frame classified DEVICE_STACK MUST NEVER be delivered to the host path as a shared cell or as the same buffer. Frames needed by both paths (only as EN-SEC-233 and EN-SEC-237 allow, or as EN-SEC-240 allows when `FEAT_SHARED_MAC` is on) go to the host as a copy in `PKT_RX` cells, never as cells shared with the device path (EN-SEC-210; OI-ARCH-31). A frame is DEVICE_STACK only, and is never itself the host copy, when it matches any device-stack identity or flow: destination MAC `MAC_dev` (in separate-MAC mode); ARP or NDP whose target address is an address of the device stack (EN-SEC-233); a frame to an IP address of the device stack (v4, v6, link-local, DHCP-assigned; a shared address is handled under EN-SEC-234 and 239); DHCPv4 or DHCPv6 messages for a transaction id or client identity of the device's own clients (EN-SEC-237); any frame of a TCP or UDP 5-tuple in the XPT or NET tables, including the `N_INT_CONN` internal connections and every TLS-owned connection (a port-ownership match is acceptable under EN-SEC-234; when `FEAT_SHARED_MAC` is on, steering is EN-SEC-240). A frame is HOST_L2 only when it matches a rule installed by a privileged admin (EN-SEC-217), and, in separate-MAC mode, the default rule is destination MAC `MAC_host`, plus broadcast and multicast frames that do not match a device-stack rule. The device-stack match tables MUST be updated by NET and XPT before a connection can receive its first packet and removed only after its last (EN-SEC-242; EN-L3-629 and EN-TCP-581 with an atomic bank swap, EN-L3-630, satisfy this). Frames that match neither set and no rule are DROP.
- **EN-SEC-212** [MUST] Memory protection: the HIF L2 DMA engine and the host-path datapath MUST have no bus or interface access to CRY, KEY, OTP, SCTL, MGT or REG state, test-mode controls, CPU TCM or SRAM, or PBM pools other than `PKT_RX` and `PKT_TX`; this MUST be enforced by a hardware bus firewall or interconnect access list (not by firmware), and the control-CPU MPU MUST keep L2 buffer regions out of any task that handles keys, credentials or TLS state. The host-path datapath uses only these interfaces: IF-16 (`PKT_RX`/`PKT_TX`), IF-25 `l2pt`, IF-31 `steer` (identity and policy into PSW, not a host DMA path), IF-19 (events out), IF-18 (read-only counters), IF-20 (trace; never secrets or TLS plaintext, EN-IFC-026), and IF-21 (CRP).
- **EN-SEC-213** [MUST] Plaintext and secrets: no host-path descriptor, completion, register or status MAY refer to, carry or derive from TLS plaintext, TLS or key material, TLS_REC or SOCK or device TX or CTRL cells; the only TLS data visible on the host path is the ciphertext of frames that are not device-stack flows (none by EN-SEC-211). L2 rings are data-only queues: a frame placed on a ring is never interpreted as a REG, MGT, IF-15 or SEC command (EN-SEC-227).

**Anti-spoofing on transmit (egress filter) and steering on receive**

- **EN-SEC-214** [MUST] Egress source validation: every frame the host path hands to PSW/MAC for transmit MUST pass a hardware egress filter that drops it (counted per reason, DFT-08) unless: in separate-MAC mode, the Ethernet source address is in the host allowed list (default only `MAC_host`; `MAC_dev` is never allowed unless the admin sets `ALLOW_DEV_MAC`); for IPv4 or IPv6 frames the source address is not a device-only address of the device stack (unless `ALLOW_DEV_IP`); for ARP the sender hardware and protocol addresses are not `MAC_dev` (separate-MAC mode) and not a device-only IP; for IPv6 neighbor discovery neither a Neighbor Advertisement nor a Neighbor Solicitation source or target may carry a device-only address or, in separate-MAC mode, `MAC_dev` as source link-layer option; for DHCP the client hardware address is not the device's and the transaction id is not one in use by the device's own clients; the VLAN tag is within the allowed VLAN list of the host path; and the EtherType deny list of EN-SEC-216 is not bypassed. When shared-IP mode is enabled under separate MACs (EN-SEC-239), a host frame whose source address is a shared address is not dropped for that reason alone: it MUST still be dropped if it is TCP or UDP and the source port is device-owned (listening, connected, TIME-WAIT, or in the device ephemeral range), and the host MUST NEVER forge TCP or UDP on a device-owned port; ARP/ND announcing or defending a device-mastered shared address from `MAC_host` is dropped (EN-L3-638). When `FEAT_SHARED_MAC` is on, the additional and overriding checks of EN-SEC-241 apply (the shared station address is a valid host source MAC; isolation is by source IP and source-port ownership, not by source MAC). The device stack MUST publish its identities (MAC, IP addresses, device-owned ports and ephemeral range, internal DHCP transaction ids) to the filter by the same update rule as EN-SEC-211 (EN-SEC-242, EN-L3-636).
- **EN-SEC-215** [MUST] Injection into device-stack flows: host-path frames MUST NOT be able to reach, impersonate or disturb a device-stack TCP or UDP flow. A host frame whose source IP is a device-only address is dropped by EN-SEC-214, and in shared-IP mode a host frame from a shared address on a device-owned source port is also dropped (EN-SEC-234), so a forged RST, SYN, FIN, ACK or data segment from the device's transport identity is dropped; the host path never receives device-stack flow frames (EN-SEC-211), so it cannot learn sequence numbers, ports or timestamps of device flows; host frames to the device's own MAC or a device-only IP are not looped to the device stack (EN-SEC-219). The device stack MUST NOT accept in-window segments from an interface source other than the wire.
- **EN-SEC-216** [MUST] Control frames: the egress filter MUST drop host-path frames with ethertype 0x8808 (MAC control: PAUSE and PFC), 0x8809 (slow protocols) and any other ethertype in `L2_TX_ETHERTYPE_DENY` (default {0x8808, 0x8809}) unless a privileged admin removes it from the list, because link-level flow control and slow protocols act on the whole port and would let the host starve or reconfigure the link used by the device stack; MAC controls the port-level pause for both paths.
- **EN-SEC-217** [MUST] Privileged configuration: classifier rules, `MAC_host`, host allowed MAC and VLAN lists, `ALLOW_*` flags, promiscuous mode, the ethertype deny list, shared-IP enable (EN-SEC-239) and `FEAT_SHARED_MAC` enable (EN-SEC-238) MUST be changeable only through REG commands in privilege class `L2_ADMIN` on the privileged admin queue, blockable by `ADMIN_LOCK.L2_LOCK` (and, for `FEAT_SHARED_MAC`, by the sticky lock of EN-SEC-243), never by host data-path queues. In the default (separate-MAC) mode, `MAC_host` MUST differ from `MAC_dev`, MUST NOT be broadcast or multicast, and the device MUST refuse a configuration that violates this. When `FEAT_SHARED_MAC` is on, both paths use the station address and the `MAC_host` != `MAC_dev` check is waived only for that mode (EN-SEC-238). The default configuration (no admin action) MUST be the safe one: separate MACs, separate IPs, `FEAT_SHARED_MAC` off, host path receives only frames for `MAC_host` plus non-device broadcast and multicast, unmatched unicast is DROP; transmit passes only the filter above. The v0.3.2 clause of this ID that forbade shared-MAC in v1 is superseded by the Project Lead ruling recorded in EN-SEC-238.
- **EN-SEC-218** [MUST] Promiscuous and mirroring restrictions: promiscuous mode of the host path (delivery of frames not addressed to `MAC_host`) MUST NOT deliver any DEVICE_STACK frame nor any frame with destination `MAC_dev`, MUST need `L2_ADMIN`, and MUST be visible (REG status bit, IF-19 event, audit entry). The device MUST NOT provide mirroring of device-stack traffic, TX or RX, to the host path or to any host-visible queue in v1; diagnostics see headers only through IF-20, which carries no payload (EN-IFC-026). Any later mirroring is a new requirement and, if it exposes device-flow frames, is test-mode only.
- **EN-SEC-219** [MUST] No hairpin by default: a host-path frame whose destination MAC is `MAC_dev` or whose destination IP is a device-stack address MUST NOT be delivered to the device stack by an internal path; the host reaches the device stack only through the wire or through the socket interface (IF-13). If the admin sets `ALLOW_HOST_TO_DEV`, such frames enter NET as ordinary ingress frames from the wire under the same checks as any received frame, never with host trust.

**Fair sharing**

- **EN-SEC-220** [MUST] The host path MUST NOT be able to starve or deny service to the device stack: (a) the `PKT_RX` and `PKT_TX` pool quotas are separate and exhaustion of them affects only the host path (EN-ARCH-009 CTRL guarantee unchanged); (b) the MAC transmit scheduler MUST give the device stack strict priority for ACK, RST, ARP/ND, ICMP, handshake and alert frames and a guaranteed share of at least 25 percent of line rate to device-stack data under contention, with a host-path token-bucket cap configurable by `L2_ADMIN` (default line rate); (c) host doorbell and descriptor processing MUST NOT consume control-CPU time: classification and egress filtering are hardware, and any slow path that involves firmware is limited to `L2_SLOWPATH_PPS` (default 10,000 per second) with excess dropped and counted; (d) host-path interrupts toward the control CPU (IF-26) are moderated to at most `L2_IRQ_MAX_HZ` (default 1,000 per second). *Verify:* PERF: device-stack TLS goodput and handshake rate with the host path flooding RX and TX at line rate drop by no more than 10 percent. (Share and rate figures are PROVISIONAL, pending the Hardware Engineer.)
- **EN-SEC-221** [MUST] A fault, overflow, reset or bus error on the host path MUST remain confined to its rings and pool: it MUST NOT abort or delay TLS sessions, MUST NOT change device-stack identity or classifier state, and MUST raise IF-19 events only.

**DMA isolation for the packet rings**

- **EN-SEC-222** [MUST] Descriptor validation: before any DMA the HIF MUST copy the descriptor into device-internal storage (no re-read from host memory afterwards) and validate the copy in hardware: buffer address and length lie wholly inside a host buffer region registered at ring setup (no overflow or wraparound of address plus length), length does not exceed the maximum frame size for the build (1518 or 1522 B, or 9018 or 9022 B with `FEAT_JUMBO`, ARCH EN-ARCH-025), alignment rules hold, flags and reserved bits are zero, and the ring index is within the ring size. An invalid descriptor MUST complete with an error status, perform no DMA, put that ring into an ERROR state (stopped until the admin or driver resets it), count the error, and raise an IF-19 event.
- **EN-SEC-223** [MUST] Bus-master window and IOMMU assumptions: on PCIe the device issues DMA only to addresses inside the ring and buffer regions the host registered, enforced inside the device even when no IOMMU is present; the specification assumes the host OS enables DMA remapping (IOMMU) for the device and maps only those regions (assumption A-SEC-IOMMU, stated to the host driver contract as PKT EN-PKT-009), but device safety MUST NOT depend on it; the device MUST NOT use ATS, PRI or request translated addresses; and no host-visible window maps device-internal memory. On SPI and QSPI the device is never bus master. The host address space maps the ring and doorbell registers and, if `FEAT_PKT_SPI`, a staging window of bound size registered at ring setup for frame buffers; it MUST NOT map other internal memory.
- **EN-SEC-224** [MUST] No device-internal addresses are exposed: descriptors, completions, doorbells, status and error codes carry only ring indexes, lengths, flags, status codes, timestamps and, on SPI/QSPI, host-relative offsets or slot indexes within a window registered at ring setup; the device translates each offset to an internal address and bounds-checks it against that window (no overflow or wraparound of offset plus length). PBM cell pointers, SRAM addresses, DMEM addresses and device bus addresses MUST NEVER appear in any host-visible structure, register or trace (HIF 12 v0.4 SPI descriptor `ADDR` as a DMEM address is a conflict: OI-SEC-36, OI-PKT-02).
- **EN-SEC-225** [MUST] Ring reset and teardown: on ring disable, function-level reset, REG reset levels R2/R3, bus error, host crash, link loss of the host bus and `L2_LOCK`-driven reconfiguration the HIF MUST stop DMA on the affected rings within 100 microseconds, abort or drain outstanding transfers, discard in-flight descriptors, return their cells to the `PKT_RX` or `PKT_TX` free list, reset head and tail pointers and ignore doorbells until the ring is re-enabled; a reset MUST return the classifier and egress filter to the safe default of EN-SEC-217 unless a persisted privileged configuration is reloaded, and no frame may be delivered to the host path in between.
- **EN-SEC-226** [MUST] Host-supplied ring metadata (producer and consumer indexes, doorbell values, descriptor counts) is untrusted: it MUST be range-checked on every use, an index that moves backwards or more than the ring size forward is an error as in EN-SEC-222, and an inconsistent value MUST NOT cause a read or write outside the ring.
- **EN-SEC-227** [MUST] Frames on L2 rings MUST never be parsed as commands or reach REG, MGT, IF-15, SEC or test-mode controls; the command channel (REG mailbox, admin queue) is a different hardware path from the data rings and a ring cannot be reconfigured to become one.
- **EN-SEC-228** [MUST] Audit and visibility: every change of host-path configuration (EN-SEC-217), every ring ERROR and every promiscuous-mode change MUST be recorded in the audit chain and raise an IF-19 event.
- **EN-SEC-232** [MUST] A frame dropped by the egress filter (EN-SEC-214) or the token bucket MUST complete to the host as an error of a single status class (REG/HIF `PERMISSION`, or an equivalent "dropped by egress filter" code) and MUST be counted; it MUST NOT complete as success. The completion MUST NOT carry the matching rule index, the allow-list or deny-list contents, or any other filter-table state (answers OI-PKT-05: reporting the drop is required so the packet driver can account for it; the privileged configurator already knows the filter, and a single status class is not a useful oracle beyond what probing the wire would show). Silent success is forbidden.

**Coexistence rulings (answers OI-L3-24; L3 20 / TCP 21 v0.6, REG 40 v0.4, MGT 42 v0.2, ARCH 00 v0.11)**

L3 20 v0.6 §17 was written against withdrawn MGT keys (`l2.mac_mode`, `l2.default_policy`, EN-MGT-018). REG 40 v0.4 and MGT 42 v0.2 withdrew `l2.default_policy` (unmatched unicast is always DROP), require `MAC_HOST` != `MAC_dev` in the default mode, and do not replicate device-stack ARP/ND to the host. They also withdrew shared-MAC as a general mode; the Project Lead has since ruled (OI-SEC-37, 2026-12-04) that shared-MAC stays in v1 as optional `FEAT_SHARED_MAC` (EN-SEC-238..244). The OI-L3-24 (c) text that forbade shared-MAC is superseded by that ruling; the shared-IP-under-separate-MACs constraints stand as EN-SEC-239 (EN-SEC-235 is [DELETED] and not reused). EN-L3-629, EN-L3-630 and EN-TCP-581 (publish before first packet, atomic bank swap) and EN-L3-638/639 (single responder, no cross-path cache learning) are accepted.

- **EN-SEC-233** [MUST] ARP/NDP (OI-L3-24 (a)): a request or reply whose target (ARP target protocol address, ND target address, or source link-layer option announcing that address) is a device-stack address, including a device-mastered shared address, MUST be DEVICE_STACK only and MUST NEVER be delivered to the host path. Broadcast or multicast ARP/ND requests whose target is not a device-stack address MAY be replicated to both paths so the host can answer for its own addresses; the device MUST NOT answer them and MUST NOT learn from them except as EN-L3-638 and EN-L3-639 already require (exactly one responder per target; no cross-path neighbor-cache update from a foreign-target or unsolicited frame, and NET-originated ARP/ND goes to the wire only). Device identities MUST NOT leak to the host path in ARP or ND payloads. EN-L3-603, 604, 638 and 639 are accepted under this rule; unconditional DUP_BOTH of all broadcast ARP (EN-L3-607 (a), EN-L3-635) is not.
- **EN-SEC-234** [MUST] Port ownership as a 5-tuple match (OI-L3-24 (b)): a classifier match on (IP protocol, destination IP, destination L4 port) against the device-owned port set is an acceptable implementation of the EN-SEC-211 5-tuple rule if and only if: (1) it is used for a shared address in shared-IP mode, or is in addition to (not instead of) the destination-IP / destination-MAC rule in separate-IP mode; (2) the match includes the destination IP, not port alone; (3) TCP and UDP are independent namespaces; (4) the device-owned set includes every listening, bound, connected, SYN-cache and TIME-WAIT port, every TLS-owned and `N_INT_CONN` port, and the whole device ephemeral range, published before first packet and held until the last (EN-L3-629, EN-TCP-581, 582); (5) a host reservation cannot overlap a device-owned port. Under those conditions the port-ownership match is a safe superset of the device 5-tuples (every device 5-tuple has a device-owned local port on that IP).
- **EN-SEC-235** [DELETED] Superseded by the Project Lead ruling on OI-SEC-37 (2026-12-04). The v0.3.2 prohibition of shared-MAC in v1 is replaced by optional `FEAT_SHARED_MAC` (EN-SEC-238..244). The shared-IP-under-separate-MACs constraints of this ID are restated without change of substance in EN-SEC-239. The ID is not reused.
- **EN-SEC-238** [MUST] [`FEAT_SHARED_MAC`] Shared-MAC mode is optional in v1 under the tag `FEAT_SHARED_MAC` (requested of ARCH, OI-SEC-37). The mode is off by default: both paths use distinct unicast addresses `MAC_dev` and `MAC_host`. Enabling it is an `L2_ADMIN` operation, allowed only with the LIF down, blocked by `ADMIN_LOCK.L2_LOCK` and by the sticky lock of EN-SEC-243. When the mode is on, both paths use the single station address (the 802.11 association and a port-security switch port also carry one MAC; this is the Project Lead's rationale, including the planned Wi-Fi link module on IF-32). The mandatory isolation controls of EN-SEC-240..244 apply whenever the mode is on. Separate MACs remain the default. *Ref:* Project Lead ruling on OI-SEC-37, 2026-12-04.
- **EN-SEC-239** [MUST] Shared-IP mode under separate MACs (the two stacks using the same IP address or addresses, still with `MAC_host` != `MAC_dev`) MAY be provided in v1 as an `L2_ADMIN` option, default OFF, changeable only with the LIF down and blockable by `L2_LOCK`. The default is separate IPs. When shared-IP is off, the EN-SEC-214 drop on a device-stack source IP stands without a port exception. When it is on, the egress check of EN-SEC-214 uses IP plus port ownership: the host may send from a shared address only with a source port that is not device-owned, and MUST NEVER forge TCP or UDP on a device-owned port. `ALLOW_DEV_IP` does not waive the port check. These constraints stand independently of `FEAT_SHARED_MAC` (the surviving part of OI-L3-24 (c) and of deleted EN-SEC-235).
- **EN-SEC-240** [MUST] [`FEAT_SHARED_MAC`] Whenever `FEAT_SHARED_MAC` is enabled, the classifier MUST steer by ownership, not by destination MAC: a frame is DEVICE_STACK when it matches (IP protocol, destination IP, destination L4 port) in the device-owned set (EN-SEC-234), or an ARP/ND target that is a device-stack address (EN-SEC-233), or a DHCP client identity of the device (EN-SEC-237). Unmatched traffic, including unmatched unicast, MUST be DROP (not a miss-to-host action). Frames needed by both paths go to the host as a copy in `PKT_RX` cells, never as shared cells (EN-SEC-211). Fragments, ICMP errors (routed by the ownership of the embedded inner header) and IPv6 ND follow EN-SEC-233..237 and EN-SEC-236.
- **EN-SEC-241** [MUST] [`FEAT_SHARED_MAC`] Whenever `FEAT_SHARED_MAC` is enabled, the host egress filter MUST treat the shared station address as a permitted source MAC and MUST still drop a host frame unless all of the following hold: the source IP plus, for TCP or UDP, the source port is host-owned and not device-owned (listening, connected, TIME-WAIT, or in the device ephemeral range); the frame does not forge TCP or UDP on a device-owned port; the frame is not an ARP or ND reply or advertisement for a device-stack address, and does not announce or defend such an address; the frame is not DHCP using the device's client identity (`xid`, `chaddr`, DUID or equivalent); and the EtherType deny list of EN-SEC-216 is not bypassed. `ALLOW_DEV_MAC` and `ALLOW_DEV_IP` do not waive the port, ARP/ND or DHCP checks.
- **EN-SEC-242** [MUST] The ownership map (MACs, addresses, device-owned ports and ephemeral range, DHCP client identities) MUST be published to the classifier and the egress filter before the corresponding traffic can exist, applied by an atomic bank swap, and fail-closed: a claim or identity is not in force, and no frame of that identity is forwarded, until the swap is acknowledged; a failed swap leaves the previous map active and rolls back the claim (EN-L3-629, EN-L3-630, EN-TCP-581). This applies in every coexistence mode, including `FEAT_SHARED_MAC` and shared-IP.
- **EN-SEC-243** [MUST] [`FEAT_SHARED_MAC`] `FEAT_SHARED_MAC` MUST be lockable off: an `ADMIN_LOCK` bit (proposed `SHARED_MAC_OFF`, REG to encode) that, once set, forces the mode off, rejects any enable, and MUST survive reset, R3, power cycle and `ADMIN_LOCK` clear of other bits, until it is cleared by an ownership-authenticated change (`SEC_OWNER_UNLOCK` or `SEC_OWNER_CLAIM` with a valid `SecToken` of EN-SEC-231). Setting the lock is an `L2_ADMIN` (or Crypto-Officer) operation. The lock does not by itself wipe or transfer ownership.
- **EN-SEC-244** [MUST] Link-layer key isolation for the reserved Wi-Fi path: IF-32 `key_lnk` (owner: KEY; `FEAT_WIFI` only) MAY carry PTK, GTK and related 802.11 keys from KEY to the link module on the secret plane. Those keys MUST live only in KEY (and in the link module's protected key registers reached by IF-32) and MUST NEVER appear on the host path, in `PKT_RX`/`PKT_TX` cells, in descriptors, traces, or host-visible registers. IF-32 is a Security-owned interface, reserved in v1.
- **EN-SEC-236** [MUST] Shared-IP fragments (OI-L3-24 (e)): because the classifier cannot see ports in a non-first fragment, all fragments of a datagram to a shared address MAY be delivered to NET for attribution by the first fragment (EN-L3-623, 624). The 8 KiB / 4-context orphan quota of EN-L3-626 is acceptable only as a partition **in addition to** the device-stack REASM budget: host-owned and orphan fragments MUST NOT reduce `L3.REASM_BYTES_MAX` or `L3.REASM_CTX_MAX` available to device-owned datagrams below the values used when shared-IP is off (defaults 32 KiB and 8 contexts). Carving the orphan contexts out of the device context count is not acceptable. Host-owned fragments are forwarded to the host path as the original fragments in `PKT_RX` cells (EN-L3-624); this is not a general device-stack-to-host channel, and it MUST NOT share cells with the device path (EN-SEC-210). In separate-IP mode fragments follow the destination MAC or IP and MUST NOT all be forced through device REASM.
- **EN-SEC-237** [MUST] DHCP (OI-L3-24 (f)): the host path MUST NEVER be delivered a DHCPv4 or DHCPv6 message of a device-stack client (matching the device's `xid`, `chaddr`, DUID or other client identity). Unicast replies to `MAC_dev` are DEVICE_STACK only. Broadcast UDP/68 (and DHCPv6 UDP/546) MUST be classified by client identity: a device-stack reply is DEVICE_STACK only; any other such broadcast may go to HOST_L2. Unconditional replication of UDP/68 to both paths (EN-L3-607 (b)) is not acceptable, even if NET later discards foreign replies, because the host would still see the device's offered addresses and client identity. If the hardware classifier cannot match `xid`, this classification is a firmware slow-path exception for those UDP ports only, fail-closed (a frame is not delivered to HOST_L2 until it is known not to be the device's). With separate MACs and the device client's broadcast flag 0 (EN-L3-386) the usual unicast reply is already device-only; the rule covers the broadcast-reply case. NET MUST still discard, counting `DHCP_FOREIGN`, any DHCP message delivered to it that is not its own (EN-L3-607).
- **EN-SEC-229** [MUST] Negative tests (VER): from the host path, attempts to read or write each of CRY, KEY, OTP, SCTL, REG, MGT, test-mode controls, PBM pools other than `PKT_RX` and `PKT_TX`, TLS_REC and SOCK cells, using out-of-region, overflowing, misaligned, over-length, replayed and TOCTOU-modified descriptors, forged source MAC and IP, ARP and NDP spoofing, forged RST and SYN into live device flows including TLS-owned flows, promiscuous mode, and pool exhaustion, MUST all fail without effect on the device stack, in every lifecycle state that has the path. *Verify:* T, with the IF-16 and bus-firewall monitors.

## 14. Threat model

Threat IDs T1 to T23 are stable from v0.1 (T5 is retained with changed text: 0-RTT is absent). T24 to T29 are new in v0.2. T30 to T39 are new in v0.2 for the L2 host packet path. T40 is new in v0.3.2. T41 is new in v0.3.3. IDs are never reused.

### 14.1 Assets

| ID | Asset | Property |
|----|-------|----------|
| A1 | HUK, Storage KEK, derived keys | C, I |
| A2 | DevID private key, credential private keys, PSKs, STEK, ML-KEM private keys | C, I |
| A3 | TLS session secrets and traffic keys | C |
| A4 | Plaintext application data (both directions) | C, I |
| A5 | Firmware images and boot chain | I, authenticity |
| A6 | OTP config: ROTPK hashes, lifecycle, counters, epochs, `TM_ENTRIES` | I |
| A7 | Trust stores, credential metadata, time and `T_floor`, owner control block | I |
| A8 | Device availability / host availability | A |
| A9 | Host memory (reachable via DMA) | C, I |
| A10 | Host-path frames and the host OS's own NIC service (new, L2 path) | C, I, A |
| A11 | Device-stack identity: MAC, IP addresses, ARP and ND state, DHCP state (new, L2 path) | I |
| A12 | Device-stack flow state: TCP sequence numbers, ports, timestamps (new, L2 path) | C, I |
| A13 | L2 ring, classifier and egress-filter configuration (new, L2 path) | I |

### 14.2 Adversaries

| ID | Adversary | Capability |
|----|-----------|-----------|
| X1 | Remote network attacker | Full MITM on Ethernet; arbitrary packets; off-path flooding |
| X2 | Malicious TLS peer | Valid TLS endpoint sending adversarial handshakes, certificates, records |
| X3 | Compromised or malicious host software | Arbitrary mailbox commands and DMA within its HIF rights; includes a host process with access to the L2 rings |
| X4 | Physical attacker (low cost) | Flash read/write and replay, debug port probing, bus sniffing, power cycling |
| X5 | Physical attacker (lab) | Glitching, power and EM side channels, decapsulation |
| X6 | Supply chain / insider | Factory access, signing-infrastructure compromise |
| X7 | Malicious update source | Supplies crafted or old images through the host |
| X8 | Previous owner or prospective owner (new) | Holds an owner key; tries to transfer, retain or recover data |
| X9 | Future quantum adversary with recorded traffic (new) | Records traffic now, breaks classical key exchange later |

### 14.3 Attack surfaces

S1 Ethernet ingress (L2 to L4 parsers, TLS record, handshake, X.509, ASN.1 parsers); S2 host mailbox and DMA; S3 firmware update path; S4 external flash; S5 debug, test and scan ports, UART; S6 power and clock pins, package; S7 manufacturing and provisioning interface; S8 time source; S9 test-mode entry and diagnostics interfaces (new); S10 ownership transfer interface (new); S11 L2 receive steering and classifier (new, L2 path); S12 L2 transmit egress from the host (new, L2 path); S13 L2 DMA rings and descriptors on the host bus (new, L2 path); S14 L2 configuration (new, L2 path).

### 14.4 Threats and mitigations

| ID | Threat (STRIDE) | Adv / Surface | Assets | Mitigations (requirement IDs) |
|----|-----------------|---------------|--------|------------------------------|
| T1 | MITM impersonates server (S) | X1/S1 | A4 | EN-TLS-090..097, EN-TLS-094, EN-TLS-095, EN-TLS-216 |
| T2 | Protocol downgrade to weak version or suite (T) | X1/S1 | A3, A4 | EN-TLS-004, 010..015, 023, 216, 217 |
| T3 | Memory-corruption RCE via malformed records, certificates, ASN.1 (E) | X2/S1 | all | EN-TLS-040, 047, 053, 093, 164; EN-SEC-112, 113 |
| T4 | Handshake and PKA exhaustion DoS (D) | X1/S1 | A8 | EN-TLS-052, 150, 152, 194; EN-SEC-012 |
| T5 | 0-RTT replay causes duplicated non-idempotent action (T). Not applicable in v1: 0-RTT is absent | X1/S1 | A4 | EN-TLS-070, 175 |
| T6 | Truncation attack (premature close) (T) | X1/S1 | A4 | EN-TLS-121 |
| T7 | Timing side channel on MAC, Finished, ECC, ML-KEM (I) | X1, X2/S1 | A2, A3 | EN-TLS-054, 067; EN-SEC-100, 101, 106 |
| T8 | Host extracts private keys or TLS secrets (I) | X3/S2 | A1..A3 | EN-SEC-013, 030, 031, 036, 038, 200; EN-TLS-060, 110, 142 |
| T9 | Host uses device as signing oracle for unrelated data (E) | X3/S2 | A2 | EN-SEC-017, 031 (TLS_ONLY usage flag), 039; residual risk accepted (Section 14.5) |
| T10 | Host DMA reads device internals or device DMA corrupts host (I/T) | X3/S2 | A9, A1 | EN-SEC-110, 111, 222..226 |
| T11 | Malicious or old firmware installed (T/E) | X7/S3, X4/S4 | A5 | EN-SEC-061..064, 068, 069, 080, 084, 085, 087, 160, 164, 170 |
| T12 | Bricking via interrupted or bad update (D) | X7/S3 | A8 | EN-SEC-081, 082, 083, 086 |
| T13 | Flash tampering with stored keys, credentials, trust stores (T) | X4/S4 | A2, A7 | EN-SEC-036, 037, 027, 042 |
| T14 | Debug port or console used to read secrets (I/E) | X4/S5 | A1..A3 | EN-SEC-090..094, 071 |
| T15 | Fault injection skips signature check or leaks key (E/I) | X5/S6 | A1, A2, A5 | EN-SEC-016, 103, 104, 105 |
| T16 | DPA/EMA on AES, ECC, ML-KEM keys (I) | X5/S6 | A1, A2 | EN-SEC-100, 101, 102 |
| T17 | Weak or failed RNG yields predictable keys (I) | X5/S6, design | A2, A3 | EN-SEC-020..026, 015, 029, 194 |
| T18 | Factory key copying or cloned devices (S) | X6/S7 | A2 | EN-SEC-033, 050, 051, 052 |
| T19 | Signing key compromise (E) | X6 | A5 | EN-SEC-062, 067, 168; Section 8.2 key manifest rotation |
| T20 | Time manipulation to accept expired or revoked certificates (T) | X3/S8, X1 (SNTP) | A7 | EN-TLS-096, 184..186; EN-SEC-028, 150..159 |
| T21 | Stolen ticket or STEK allows decryption of resumed sessions (I) | X3/X4 | A3 | EN-TLS-063 (psk_dhe_ke default), 064, 065 |
| T22 | Cross-session data leakage on device (I) | X2/S1 | A4 | EN-SEC-113, 038 |
| T23 | RMA path abused to extract keys (I) | X4, X6/S5 | A1, A2 | EN-SEC-071, 034 |
| T24 | Test-mode abuse: entering or keeping test mode on a production device, using deterministic DRBG or key injection to weaken keys (E/I). New | X3, X4/S9 | A1..A3 | EN-SEC-140..146, 148, 175, 026, 054; EN-TLS-062, 214 |
| T25 | Level-3 residual risks: invasive attacks (microprobing, decapsulation, laser fault injection, FIB) defeat the countermeasures. Accepted, see Section 14.5. New | X5/S6 | A1, A2 | EN-SEC-100..105 (partial); residual R4 |
| T26 | Diagnostic or test leak: a non-security diagnostic, trace, counter, snapshot, crash record or error code reveals key material or plaintext (I). New | X3, X4/S9 | A1..A4 | EN-SEC-200, 147, 094, 143; ARCH EN-ARCH-021 |
| T27 | Ownership-transfer abuse: unauthorized claim, replay of an old owner control block, data theft across a transfer, creator or old owner regaining control (E/I). New | X8, X3/S10 | A2, A5, A7 | EN-SEC-160..167, 163, 164, 042 |
| T28 | Audit tampering: deleting or rewriting the audit log or its anchor to hide test-mode, debug, ownership or time events (R). New | X4/S4 | A7 | EN-SEC-042, 043, 145, 027 |
| T29 | Post-quantum downgrade: stripping the ML-KEM share or the post-quantum signature to force classical-only protection (T). New | X1, X7/S1, S3 | A3, A5 | EN-TLS-210, 212; EN-SEC-168, 169 |
| T30 | Host injects ARP or NDP replies or DHCP messages using the device stack's MAC or IP to redirect traffic (S/T). New for the L2 path | X3/S12 | A11 | EN-SEC-214, 217, 233, 237 |
| T31 | Host injects TCP RST, SYN or data into a device-stack flow (including a TLS-owned flow) using the device's address (T/D). New for the L2 path | X3/S12 | A3, A4, A12 | EN-SEC-214, 215, 219, 234, 235 |
| T32 | Host path receives device-stack frames and learns sequence numbers or ports, or mirrors device traffic (I). New for the L2 path | X3/S11 | A12, A4 | EN-SEC-211, 215, 218, 233, 237 |
| T33 | L2 path reaches TLS plaintext, key material, device-stack buffers, CRY or KEY through ring, descriptor or classifier abuse (I/E). New for the L2 path | X3/S11, S13 | A1..A4 | EN-SEC-210, 212, 213, 224, 227 |
| T34 | Malicious descriptor or ring index: out-of-region DMA, overflow, TOCTOU, ring-index abuse reads or writes host or device memory (T/E/I). New for the L2 path | X3/S13 | A9, A1, A8 | EN-SEC-222, 223, 224, 226 |
| T35 | Host-path flood or pool exhaustion starves the device stack or the control CPU (D). New for the L2 path | X3/S11, S12 | A8 | EN-SEC-220, 221 |
| T36 | Promiscuous mode, filter changes or mirroring misuse to eavesdrop on device-stack traffic (I). New for the L2 path | X3/S14 | A12, A4 | EN-SEC-217, 218, 228 |
| T37 | L2 rings or crafted frames used to reach MGT, REG, test-mode or CRY and KEY controls (E). New for the L2 path | X3/S13, S14 | A1, A6 | EN-SEC-212, 227; EN-SEC-148 |
| T38 | Stale data leaks across ring teardown, reset or pool transfer (I). New for the L2 path | X3/S13 | A4, A3 | EN-SEC-210, 225 |
| T39 | Host sends PAUSE, PFC or slow-protocol frames to stall or reconfigure the link used by the device stack (D). New for the L2 path | X3/S12 | A8 | EN-SEC-216, 220 |
| T40 | Shared-IP or DHCP/ARP coexistence abuse: host forges TCP/UDP from a shared address on a device-owned port; a fragment flood fills device REASM; a broadcast DHCP reply or device-targeted ARP/ND is delivered to the host path and leaks device identity (I/T/D). New in v0.3.2 | X3/S11, S12 | A11, A12, A8 | EN-SEC-214, 215, 233, 234, 236, 237, 239 |
| T41 | Shared-MAC mode: an L2 observer cannot distinguish host from device traffic; the host mounts same-MAC L2 attacks (ARP/ND races for its own or contended addresses); 802.1X or port-security attribution is shared; the host exhausts the shared association (D); mis-steering if the ownership map is stale (I/T/D). New in v0.3.3 | X3/S11, S12 | A11, A12, A8 | EN-SEC-238, 240..244, 211, 214, 242 |

### 14.5 Residual risks / accepted

- R1: A compromised host (X3) can open TLS sessions with device credentials and read and write their plaintext; the device cannot distinguish legitimate from malicious host use. Mitigation is out of device scope (host OS security); `ADMIN_LOCK` limits credential and L2 configuration changes after boot.
- R2: Host-set time is trusted as far as the host is (Section 5.6); a compromised host can set time within [`T_floor`, `T_floor` + `TIME_HORIZON_S`] and push the floor forward by that amount.
- R3: Flash-backed counters (time floor, audit anchor) can be replayed by restoring an older flash image within the same OTP epoch (OI-SEC-26); OTP-backed counters (SVNs, epochs) are not affected.
- R4: Lab-grade invasive attacks (X5 with decapsulation and microprobing) are out of scope beyond Section 12 measures (T25); the formal certification of resistance is a later activity (Section 17).
- R5: The host OS can use the L2 path to send arbitrary traffic as `MAC_host`; it is not filtered beyond Section 13.2 because it is the host's own network identity.
- R6: Closed in v0.3: there is no `KEEP_DATA` path (EN-SEC-163). A previous residual (old-owner credentials remaining usable after transfer) no longer applies. The factory DevID that survives a transfer is intentional (EN-SEC-050) and is not an owner secret.
- R7: When an administrator enables shared-IP mode (EN-SEC-239), the two stacks share an IP address and isolation is by port ownership and the egress port check (EN-SEC-234, 214). That is weaker than separate IPs (a missed publish or a classifier miss on a non-first fragment relies on NET attribution). The default remains separate IPs; the option is `L2_LOCK`able. Accepted if the admin enables it.
- R8: When an administrator enables `FEAT_SHARED_MAC` (EN-SEC-238), an L2 observer cannot distinguish host from device frames; the host can still mount same-MAC L2 attacks (ARP/ND races for addresses it is allowed to defend); 802.1X and switch port-security attribution is shared between host and device; the host can deny service by exhausting the shared association; and a stale ownership map can mis-steer frames until the fail-closed swap of EN-SEC-242 completes. The default is separate MACs; the mode can be locked off until an ownership-authenticated change (EN-SEC-243). Accepted if the admin enables it, with the mandatory controls of EN-SEC-240..244.

## 15. Interfaces and dependencies summary

| IF | Name | SEC role | Peer | Status in this file |
|----|------|----------|------|---------------------|
| IF-09 | `cry_job` v0.2 | provider (CRY), encoding owner | TLS, KEY, BOOT, MGT | Section 4.2 (descriptor, ML-KEM, ML-DSA-65, scatter-gather); residual OI-SEC-17 |
| IF-10 | `key_svc` v0.2 | provider (KEY) | TLS, BOOT, MGT | Section 6; 2,432 B large slots (EN-SEC-032); credential object store `obj_*` adopted (OI-SEC-14 resolved) |
| IF-11 | `key_cry` | provider (KEY) to CRY | CRY | secret plane; never connected to trace or debug outside test mode (EN-IFC-025, EN-SEC-143) |
| IF-12 | `rng` | provider (CRY) | NET, XPT, TLS, KEY, BOOT | Section 5.4 (at most 64 B per request, EN-SEC-029) |
| IF-22 | `boot` | provider (BOOT) | PLT, MGT | Sections 8, 10; `lifecycle()` enum conflict (OI-SEC-28) |
| IF-28 | `sec_ctl` | provider (SCTL) | CRY, KEY, BOOT, PLT, MGT, HIF, status to PSW | Section 1.2; adopted in IFC 01 v0.11 (OI-SEC-13 closed for this interface) |
| IF-32 | `key_lnk` (reserved, `FEAT_WIFI`) | provider (KEY) | link module secret plane | EN-SEC-244; reserved in v1 |
| IF-31 | `steer` | consumed (identity/policy) | PSW | Section 13.2; host-path list of EN-SEC-212 |
| IF-17 | `tmr` | consumer (`utc_now`, `utc_set`) | PLT | Section 5.6 |
| IF-24 | `nvm` | consumer (KEY, BOOT) | PLT | flash layout (A/B, OCB, audit, blobs): OI-SEC-21 |
| IF-25 | `l2pt` | security constraints (EN-SEC-210..229, 238..244) | PSW, HIF | Section 13.2; activated in IFC 01 v0.11 |
| REG | privilege classes `CRED_ADMIN`, `FW_ADMIN`, `CFG`, proposed `L2_ADMIN`; `ADMIN_LOCK`; opcodes `FWUP_*`, `SEC_ATTEST`, `SEC_ZEROIZE_ALL`, `TIME_SET`; proposed `SEC_TM_ENTER`, `SEC_TM_EXIT`, `SEC_OWNER_UNLOCK`, `SEC_OWNER_CLAIM`, L2 configuration | semantics | REG, MGT | OI-SEC-15, OI-SEC-16, OI-SEC-31 |

Answer to VER OI-VER-27: IF-11 carries secret key material and MUST NOT be observable on production silicon in lifecycle SECURED or any state after TEST. Its verification is pre-silicon (simulation and emulation monitors with the monitor not instantiated in production configurations) plus, at most, observation on TEST-lifecycle samples in test mode with the zeroization and taint rules of Section 9.3; on silicon in SECURED only the negative tests of EN-SEC-123 apply. SEC accepts VER's position on those terms (the monitor tap itself is a test-mode feature under EN-SEC-143).

Proposed OTP map (bits; Hardware Engineer, MEM 13 to confirm): HUK 256 (or PUF helper data elsewhere); creator ROTPK hashes 4 x 384 and 4 revocation fuses (slots 1 to 3 double as hard-ownership slots); debug-authorization key hash 384; RMA key hash 384; TEST authorization key hash 384; lifecycle 16 (redundant encoding); creator SVN 64 and owner SVN 128 thermometer; `OWNER_EPOCH` 32; `KEK_EPOCH` 16; `TM_ENTRIES` 64; `PQ_SIG_REQUIRED` 1 (redundantly encoded, programmed at manufacturing); `OWNER_RESET_EN` 1 and `OWNER_RESET_CTR` 16; device unique ID 128; configuration and feature bits 32 (ChaCha, 10G, and similar). Total 3,446 bits (about 3.4 kbit) plus ECC and redundancy.

## 16. Conformance and verification (inputs to VER 50)

- **EN-SEC-120** [MUST] CRY implementations MUST pass NIST ACVP and CAVP vectors and Wycheproof vectors for every approved algorithm in Section 17.1, including ML-KEM-768 (FIPS 203), ML-DSA-65 (FIPS 204), ECDH P-256 and P-384, the TLS 1.3 KDF, and the X25519MLKEM768 hybrid combiner (answers OI-VER-33). X25519 standalone is not ACVP-tested as an approved algorithm.
- **EN-SEC-121** [MUST] The TRNG MUST be validated with an SP 800-90B entropy assessment on raw data taken through the test-mode raw-sample path (EN-SEC-143) from at least 3 silicon lots at the voltage and temperature corners (minimum and maximum supply, minimum and maximum temperature, nominal): at least 1,000,000 consecutive raw samples per corner and the restart test of 1,000 restarts of 1,000 samples; health tests MUST be verified by fault-injected stuck-at and biased sources (bias of at least 0.6 and 0.75). The raw-sample path exists only in test mode, so this evidence is produced on TEST-lifecycle parts.
- **EN-SEC-122** [MUST] Secure boot MUST be tested with: bad signature, bad post-quantum signature, revoked ROTPK, wrong HW ID, lower SVN in each domain, truncated image, modified header byte, `ENCRYPTED` flag set, `TEST_IMAGE` flag outside test mode, flash swap after verify (TOCTOU), owner control block replay (old `OWNER_EPOCH`), and power loss at each update and ownership step; each must result in non-execution or safe revert.
- **EN-SEC-123** [MUST] Key non-exportability and the test-mode and diagnostic gates MUST be verified by negative tests on every host command, register, DMA window, trace tap and debug path in every lifecycle state (RAW, TEST, PROVISIONING, SECURED, RMA, DECOMMISSIONED). Plan: pre-silicon, an OTP emulation mode (an OTP model preloadable with the fuse image of any lifecycle state, with single-fuse fault injection for EN-SEC-070); on silicon, sacrificial parts: at least 2 parts per lifecycle state per silicon lot (at least 3 for SECURED), each taken one way through the irreversible transitions in a fixed order, joint with MEM and VER (VER OI-VER-21).
- **EN-SEC-124** [MUST] Constant-time behavior MUST be verified with the thresholds of EN-SEC-100 (TVLA |t| below 4.5 over at least 1,000,000 traces per primitive on the RTL or gate-level model, dudect-style |t| below 4.5 over at least 10,000,000 measurements for any firmware on secrets), and an independent side-channel and fault-injection evaluation SHOULD be run on first silicon.
- **EN-SEC-125** [MUST] Every requirement ID in this file MUST map to at least one test in VER 50.
- **EN-SEC-126** [MUST] The test-mode entry and exit procedure, the ownership transfer (unlock, claim, mandatory wipe, rejected `KEEP_DATA`, replay), the time rules (floor never lowered, source bounds), the PQ downgrade case and the approved-mode and self-test-failure behavior MUST each have a conformance test in VER 50 (VER Sections 9 and 15).

## 17. Certification readiness: FIPS-ready, CRA, IEC 62443

Decided by Scott (final, 2026-12-04): design for EU CRA compliance and FIPS-ready cryptography now, certify later. These requirements are not provisional. IEC 62443-4-2 is informative only. The future FIPS 140-3 cryptographic module boundary is the whole chip (OI-SEC-25 resolved). The overall security level and lab are still provisional (EN-SEC-202).

### 17.1 FIPS-ready cryptographic module

This subsection is the declaration requested by VER OI-VER-33.

- **EN-SEC-199** [MUST] The FIPS 140-3 cryptographic module is the entire Eithernet device (the whole chip, single-chip embodiment): every on-die block (PHY, MAC, PSW, HIF, PBM, NET, XPT, TLS, SCE, REG, MGT, CRY, KEY, BOOT, PLT) and the on-die memories, including TLS 1.3 handshake and record-layer firmware and the boot ROM. Host DRAM, host software, the host CPU and any off-package flash that holds only signed images (verified before use, EN-SEC-063) are outside the boundary; image bytes become CSPs or executable code only after they have been verified inside the module. Ports at the boundary are the Ethernet media, the host attach (PCIe or SPI/QSPI), and any debug or strap pins. Because TLS lives inside the boundary, the TLS 1.3 key schedule is a module service (EN-SEC-191).

- **EN-SEC-190** [MUST] SEC MUST implement an approved-only mode, enabled by the device policy `APPROVED_ONLY` (MGT, privilege CFG; default off in the general build, required on in the certified configuration). In approved mode the module MUST offer only the approved services of the table below and MUST fail any other algorithm or independent X25519 operation with `ST_UNSUPP` and no CSP leakage; changing the mode MUST tear down all sessions and zeroize ephemeral keys, and the mode MUST be visible in REG `CAP_CRY.APPROVED_MODE_CAP` / `APPROVED_ACTIVE` (REG 40 v0.4), in `SEC_STATUS`, in attestation flag bit 2, and in TLS `get_info`. *Ref:* TLS 30 EN-TLS-215.

Approved-algorithm and approved-service table (answers OI-VER-33). "Approved mode" means `APPROVED_ONLY` is on and self-tests have passed.

| Algorithm or scheme | Approved-mode status | How it is handled | Citations (as of 2026-12-04) |
|---|---|---|---|
| AES-128-GCM, AES-256-GCM (RFC 8446 deterministic IV) | Approved | Allowed; TLS usage limits of EN-TLS-042 | FIPS 197; SP 800-38D; FIPS 140-3 IG C.H |
| SHA-256, SHA-384, SHA-512 | Approved | Allowed | FIPS 180-4 |
| HMAC-SHA-256/384/512 | Approved | Allowed | FIPS 198-1 |
| HKDF and SP 800-108 counter-mode KDF | Approved | Allowed; used for key schedule and wrapping-key derivation | SP 800-56C Rev. 2; SP 800-108 Rev. 1 |
| TLS 1.3 KDF (HKDF-Extract/Expand over SHA-256 or SHA-384, RFC 8446 §§7.1 and 4.4.1) | Approved (CVL) | Allowed as a module service because TLS is inside the boundary | CMVP IG 2.4.B; CMVP programmatic-transition table "TLS 1.3 KDF" / RFC 8446; ACVTS since 2021-01-22; documented on validated modules as "TLS v1.3 KDF" often under the SP 800-135 family (Rev. 1 in force; Rev. 2 decided 2024-08-20, not yet the governing standard) |
| CTR_DRBG AES-256 | Approved | Allowed | SP 800-90A Rev. 1 |
| SP 800-90B entropy source | Approved | Allowed; health tests EN-SEC-022 | SP 800-90B |
| ECDSA P-256 and P-384 (sign and verify) | Approved | Allowed | FIPS 186-5; SP 800-186; SP 800-140C §6.2.3.1 |
| RSA-PSS and RSA PKCS#1 v1.5 verify, 2048-4096 | Approved | Allowed when built; sign remains MAY and, if built, approved | FIPS 186-5 |
| ECDH P-256 and P-384 | Approved | Allowed as a standalone approved key-agreement service and as a hybrid component | SP 800-56A Rev. 3; FIPS 140-3 IG D.F Scenario 2 |
| ML-KEM-768 (keygen, encaps, decaps) | Approved | Allowed | FIPS 203; SP 800-227; FIPS 140-3 IG approved-KEM Scenario 1 |
| X25519MLKEM768 (and optional SecP256r1MLKEM768) | Approved service (KEM-Hybrid) | Allowed only as a module-enforced, pre-defined hybrid: ML-KEM-768 plus the traditional component, shared secrets concatenated in the group-specified order, then an approved SP 800-56C / HKDF combiner, all inside CRY (no host-visible intermediate secret). X25519 in this construction is "non-approved but allowed, no security claimed" and MUST NOT be offered as an independent approved service | SP 800-227 §4.6.2 (approved key combiners; DOI 10.6028/NIST.SP.800-227, published 2025); FIPS 140-3 IG approved-KEM Scenario 2 ("KEM-Hybrid" / "KEM-Hybrid-Full" in the SFI table; the five Scenario 2 conditions); IG 2.4.A for the no-security-claimed classification; IG D.F when the traditional component is approved ECDH |
| X25519 (standalone key agreement) | Non-approved | Excluded from approved mode (`ST_UNSUPP`). Available only in non-approved mode. SP 800-186 specifies Curve25519 as a curve but does not approve the X25519 scheme in SP 800-56A; NIST's July 2025 announcement on updating SP 800-56A / revising SP 800-56C declined to approve X25519 or X448 as standalone key-establishment schemes | SP 800-186; SP 800-56A Rev. 3 (no X25519); NIST CSRC news 2025-07 "NIST Proposes to Update SP 800-56A and Revise SP 800-56C"; FIPS 140-3 IG C.K (FIPS 186-5 / SP 800-186 transition; X25519 is not an approved signature or standalone KAS scheme) |
| ML-DSA-65 (sign and verify) | Approved | Allowed; required for firmware and ownership tokens | FIPS 204; SP 800-140C §6.2.3.1 |
| Ed25519 (EdDSA) | Approved if the validated module lists it | MAY in the product; in approved mode only if CASTs of IG 10.3.A run and the security policy lists EdDSA on Edwards25519 with SHA-512. Otherwise excluded from approved mode | FIPS 186-5; SP 800-186; SP 800-140C §6.2.3.1; IG 10.3.A; IG C.K |
| ChaCha20-Poly1305 | Non-approved | Excluded from approved mode (`ST_UNSUPP`). Available in non-approved mode when `FEAT_CHACHA` is on | Not in the CMVP SP 800-140C approved-function list |
| LMS (SP 800-208) | Approved if built | Not in the v1 module (EN-SEC-169) | SP 800-208; SP 800-140C |

- **EN-SEC-191** [MUST] In approved mode the module MUST implement exactly the approved and hybrid services of the table (including the TLS 1.3 KDF and the predefined hybrids with a module-enforced combiner) and MUST enforce the five FIPS 140-3 IG KEM Scenario 2 conditions: approved ML-KEM-768, a traditional component, an approved key combiner, a pre-defined set of hybrids only, and module-controlled shared-secret ordering. AES-GCM in TLS MUST use the RFC 8446 deterministic IV construction (IG C.H).

- **EN-SEC-201** [MUST] FIPS roles map onto REG privilege classes (ISO/IEC 19790 roles; identity-based authentication is used where a signature token exists): **User** = unprivileged I/O-SQ socket and data-path commands (no CSP entry, no firmware load, no ownership or test-mode commands); **Crypto Officer** = mailbox and admin SQ with `CRED_ADMIN`, `FW_ADMIN`, `CFG` and `L2_ADMIN`, each independently lockable by `ADMIN_LOCK` (REG EN-REG-032). Ownership transfer, test-mode entry and firmware activation additionally require identity-based authentication by the relevant authority key (hybrid signatures, EN-SEC-161, EN-SEC-141, EN-SEC-080). The module does not have a FIPS Maintenance role.

- **EN-SEC-202** [SHOULD] The provisional overall FIPS 140-3 target is **Level 2** (single-chip embodiment), with a Level 3-ready CSP-entry and authentication design (EN-SEC-044, EN-SEC-201). Justification: a NIC-class production IC in a standard package can meet Level 2 physical security (opaque, tamper-evident coating or equivalent production passivation, ISO/IEC 19790:2012 / FIPS 140-3 Section 7.7) without a tamper-respondent enclosure; Level 3 physical security (hard opaque coating such that removal has a high probability of seriously damaging the module, plus identity-based authentication and encrypted CSP entry) is a recommended package option but is not assumed for v1 certification. The level and lab remain provisional pending Scott and the lab.

- **EN-SEC-192** [MUST] Cryptographic algorithm self-tests (CASTs) per FIPS 140-3 IG 10.3.A MUST complete before the first cryptographic output after every reset: AES-128 and AES-256 GCM encrypt and decrypt; SHA-256 and SHA-384 (and SHA-512 if used); HMAC-SHA-256 and HMAC-SHA-384; HKDF and the SP 800-108 KDF; the TLS 1.3 KDF; ECDSA P-256 and P-384 sign and verify; ECDH P-256 and P-384; ML-KEM-768 keygen, encaps and decaps (decaps covering both the implicit-rejection and non-rejection paths, at least the ML-KEM-768 parameter set); ML-DSA-65 keygen (if the module generates ML-DSA keys), sign (if it signs) and verify; EdDSA CASTs if Ed25519 is in the approved list; RSA verify when built; CTR_DRBG instantiate, generate and reseed (SP 800-90A Section 11.3); and the TRNG start-up health tests. Firmware integrity is tested by the boot signature verification (EN-SEC-063, both signatures). CAST paths use internal fixed inputs inside CRY, are not host-usable and are not a deterministic-RNG exposure; the set is rerun on demand via MGT (EN-SEC-015). *Ref:* IG 10.3.A (last modified 2026-11-20; 2026-08-19 edition and later admin update).

- **EN-SEC-193** [MUST] Error state: on any self-test failure, conditional-test failure, TRNG persistent health failure or integrity failure SEC MUST enter the error state `SEC_FAULT`: refuse every cryptographic and key operation (`ST_HW_ERR`), inhibit all data output through the crypto interfaces, zeroize secure key RAM, report the failure code in REG `SEC_STATUS` (readable in FAULT, REG EN-REG-033) and in an IF-19 FATAL event, and leave only by a power cycle that repeats the tests; there is no bypass or override in any state. TLS reacts per TLS 30 EN-TLS-220.

- **EN-SEC-194** [MUST] Conditional tests: a pairwise consistency test (PCT) before first export or first operational use of every generated ECDSA, ECDH, ML-KEM and (if generated) ML-DSA key pair (for ML-KEM, an encaps and decaps round trip); reconstituting a key pair from a seed already PCT-tested does not require a new PCT (IG 10.3.A Additional Comment 1, 2026-08-19); the continuous TRNG health tests (EN-SEC-022); the DRBG health tests at instantiate and reseed; a tag and key-attribute check on every wrapped-key load (EN-SEC-036); and the firmware signature check on every update (EN-SEC-080). A failed PCT discards the key and enters the error state of EN-SEC-193.

- **EN-SEC-195** [MUST] Sensitive security parameter management: SSPs MUST be generated by the approved DRBG, enter and leave the module only wrapped or by an approved key-establishment protocol (EN-SEC-044: no plaintext CSP entry in approved mode), be zeroized as in EN-SEC-040, EN-SEC-041 and EN-SEC-163 (verified by read-back showing zero), and never be output in plaintext (EN-SEC-030).

- **EN-SEC-196** [MUST] Module status: SEC MUST indicate approved mode, self-test status (running, passed, failed) and version (REG `SEC_STATUS`, `CAP_CRY`, IDENTIFY), and MUST NOT produce data output while self-tests are running or in the error state.

- **EN-SEC-197** [MUST] The entropy source and DRBG of EN-SEC-020 to EN-SEC-025 MUST be documented to the level an SP 800-90B entropy source validation requires (noise source description, conditioning, health tests, min-entropy claim).

- **EN-SEC-198** [SHOULD] The project SHOULD maintain, alongside the specification, the artifacts a later validation needs (security policy draft, finite-state model of the module, the whole-chip boundary of EN-SEC-199, the algorithm list of this section, the CAST list of EN-SEC-192).

### 17.2 EU Cyber Resilience Act (CRA)

- **EN-SEC-180** [MUST] Secure by default: the delivered default configuration MUST have debug locked (SECURED), no default password, shared key or default credential on any device (every device-unique key is generated on the device), no network service except those the host configures, only verified signed images, the TLS defaults of TLS 30 EN-TLS-221, and every attack-surface-increasing option (on-device SNTP, NTS, Roughtime, `APPROVED_ONLY` off, promiscuous L2 mode, `ALLOW_*` L2 flags, hard ownership, `FWUP_ALLOW_DOWNGRADE`) off by default. *Ref:* CRA Annex I Part I(2)(b).
- **EN-SEC-181** [MUST] SBOM: every firmware release MUST ship a machine-readable software bill of materials (SPDX or CycloneDX) listing every component with name, version, license and hash, including the boot ROM source identifier and the signing tools; its SHA-384 MUST be in the signed image header (Section 10.2, offset 108), reported in attestation and available to the host, and the SBOM MUST be published with the release. *Ref:* CRA Annex I Part II(1).
- **EN-SEC-182** [MUST] Vulnerability-handling hooks: the device MUST report to the host (REG `IDENTIFY` and `FW_STATUS`) and in attestation its firmware version, creator SVN, owner SVN, SBOM hash and support end date, so that an asset owner can match advisories to the running image, and the update path (Section 10) MUST be able to deliver a security fix alone, advancing the SVN of its domain. *Ref:* CRA Annex I Part II.
- **EN-SEC-183** [SHOULD] The project SHOULD publish a coordinated vulnerability disclosure policy and a security contact with the source release and keep an advisory process for the support period (a process requirement for Project Lead; not a device function). *Ref:* CRA Annex I Part II(5)(6).
- **EN-SEC-184** [MUST] Support period: the project MUST document a security-support period of at least five years from first placing on the market (or the expected product lifetime if shorter, with justification), the end date MUST be stored in the signed image header (Section 10.2, offset 156) and reported by EN-SEC-182, security updates MUST be provided as signed images for the whole period, and the device MUST keep working and verifying images after the period ends (no remote disable). *Ref:* CRA Art. 13(8).
- **EN-SEC-185** [MUST] Security logging and data erasure: the audit chain of Section 6.8 provides security-event records, and the user MUST be able to erase stored data (`SEC_ZEROIZE_ALL`, wipe-on-transfer). *Ref:* CRA Annex I Part I(2)(j)(m).
- **EN-SEC-186** [MUST] Attack-surface minimization: no debug, test or scan access in SECURED (EN-SEC-090 to 093), no network in recovery (EN-SEC-086), W^X and task separation (EN-SEC-112), fuzzed parsers (TLS 30 EN-TLS-164), and no interactive console (EN-SEC-094). *Ref:* CRA Annex I Part I(2)(j)(k).
- **EN-SEC-187** [MUST] Confidentiality and integrity of stored and transmitted data: wrapped keys and integrity-protected stores (EN-SEC-036, EN-SEC-037), TLS 1.3 only with hybrid post-quantum key exchange (TLS 30 EN-TLS-216, EN-TLS-210). *Ref:* CRA Annex I Part I(2)(e)(f).
- **EN-SEC-188** [SHOULD] Security updates SHOULD be easy to apply: the host-driven update flow (Section 10; v1 transport is host-only, OI-SEC-11) with a host notification path for available updates left to the host software.

CRA Annex I Part I mapping (informative): (a) no known exploitable vulnerabilities at release: fuzzing and VER; (b) secure by default: EN-SEC-180; (c) security updates: Section 10, EN-SEC-182, 188; (d) protection against unauthorized access: EN-SEC-039, 090 to 094, 141, 161, 162; (e) confidentiality: EN-SEC-030, 036, 187; (f) integrity: EN-SEC-063, 080, 187; (g) data minimization: no personal data stored by SEC; (h) availability: EN-SEC-081, 082, 086, 220; (i) minimize impact on other services: EN-SEC-220, 221; (j) limit attack surface: EN-SEC-186; (k) exploitation mitigation: EN-SEC-112; (l) logging: EN-SEC-042, 185; (m) data erasure: EN-SEC-185. Part II (vulnerability handling): EN-SEC-181 to 184.

### 17.3 IEC 62443-4-2 (informative only)

No requirement here is a requirement because of this table. Foundational requirements and where the device already supplies them: FR1 identification and authentication control: EN-SEC-039, 091, 141, 161; FR2 use control: EN-SEC-017, 038, 084, 217; FR3 system integrity: EN-SEC-060 to 066, 080, 104; FR4 data confidentiality: EN-SEC-013, 030, 036; FR5 restricted data flow: EN-SEC-110, 211, 212; FR6 timely response to events: EN-SEC-042, 092, 193; FR7 resource availability: EN-SEC-081, 086, 220. Gaps and any formal 62443 claim are a later task; the FIPS boundary is EN-SEC-199.

## 18. Open issues

Status values follow ARCH 00 Section 12.

| ID | Status | Issue | Position / default | Needs |
|----|--------|-------|--------------------|-------|
| OI-SEC-01 | RESOLVED (ARCH OI-ARCH-05) | ChaCha20-Poly1305 hardware or firmware. | Hardware only, SHOULD, `FEAT_CHACHA` (ARCH v0.9), no firmware fallback (TLS EN-TLS-201, EN-SEC-139). | none |
| OI-SEC-02 | OPEN | HUK source: OTP programmed from the on-die TRNG vs SRAM or ring-oscillator PUF. Cost, process availability. | OTP from TRNG is the baseline. | Hardware Engineer |
| OI-SEC-03 | OPEN | Host privilege model: REG realizes `CRED_ADMIN` and `FW_ADMIN` as the privileged mailbox and admin queue plus `ADMIN_LOCK` (REG OI-REG-06); PCIe has one function, so isolation relies on the host OS. | Accepted as REG states it. | Hardware Engineer, Host SW Interface Engineer |
| OI-SEC-04 | RESOLVED (Scott, final, 2026-12-04) | Firmware encryption. | None: signed, not encrypted; open tools and format (EN-SEC-170 to 173). | none |
| OI-SEC-05 | RESOLVED (Scott, final, 2026-12-04) | Certification target. | Design for EU CRA plus FIPS-ready crypto now, certify later; IEC 62443-4-2 informative only (Section 17). The boundary and level are OI-SEC-25. | none |
| OI-SEC-06 | RESOLVED for key exchange (Scott); OPEN for signatures | Post-quantum. | ML-KEM-768 in CRY and hybrid X25519MLKEM768 MUST in TLS are decided. ML-DSA-65 hybrid signing for boot and firmware is SHOULD and LMS in ROM is MAY (EN-SEC-168, 169); tracked as OI-SEC-20. | none |
| OI-SEC-07 | RESOLVED (Project Lead, 2026-12-04) | Trusted time source. | Host-set baseline; SNTP, NTS and Roughtime are MAY with the security rules of EN-SEC-150 to 159; floor never lowered. | none |
| OI-SEC-08 | OPEN | Secure key RAM and CRY channel budget. Section 6.1: 14.1 KiB at `N_TLS_SESSIONS` = 4 (v0.1 assumed 48 KiB for 64 sessions); `CRY_CHANNELS` = 8. | Formulas valid for any `N_TLS_SESSIONS`. | Hardware Engineer |
| OI-SEC-09 | RESOLVED | ARCH and IFC not published at v0.1. | Landed; names re-keyed (Section 1.1). Residual items are OI-SEC-13 onward. | none |
| OI-SEC-10 | RESOLVED | Should TCP ISNs, ephemeral ports and DNS transaction ids come from IF-12? | Yes, MUST (EN-SEC-029); ARCH agrees. | none |
| OI-SEC-11 | OPEN | Update transport: host-only (mailbox) vs also network. | v1 is host-only. | Project Lead |
| OI-SEC-12 | RESOLVED | Who owns the image-signing tool spec and key-manifest format. | The format is Section 10.2 and EN-SEC-171 (open); tool source is part of the open release. | none |
| OI-SEC-13 | RESOLVED (residuals: `FEAT_NTS`, `FEAT_ROUGHTIME`, `FEAT_SHARED_MAC`) | IF-28 `sec_ctl` and `FEAT_PQ_SIG` are in IFC/ARCH v0.11. `FEAT_SNTP` already existed. | Please add `FEAT_NTS` and `FEAT_ROUGHTIME` if still missing, and `FEAT_SHARED_MAC` (OI-SEC-37). | Systems Architect |
| OI-SEC-14 | RESOLVED | IF-10 v0.2 (IFC 01 v0.11) adds `obj_put`/`obj_get`/`obj_delete`/`obj_list` for certificates, chains, SNI sets, OCSP staples and CRLs, with integrity per EN-SEC-037. Large slots are 2,432 B for ML-KEM-768 (EN-SEC-032). | none | none |
| OI-SEC-15 | RESOLVED (residual: IF-17 in IFC) | REG 40 v0.4 landed `TIME_SET` source codes 2 SNTP, 3 NTS, 4 ROUGHTIME and 0xFF none as device-internal: a host `TIME_SET` with those sources completes with `INVALID_FIELD` (RESULT1 = 2). Sources 0 and 1 remain the only host-settable codes, privilege CFG, floor and horizon enforced. This matches EN-SEC-150 to 152. | Residual: IFC 01 v0.9 IF-17 should name the same source codes when v0.10 lands. | Systems Architect |
| OI-SEC-16 | RESOLVED (answers OI-REG-25; residuals in OI-SEC-34) | REG 40 v0.4 privilege choice is accepted and recorded as EN-SEC-230: `SEC_OWNER_UNLOCK`, `SEC_OWNER_CLAIM` and `SEC_TM_ENTER` use FW (blocked by `FW_LOCK`; they change what code may run or enable test features); `SEC_TM_EXIT` is unprivileged and never blocked (fail-safe). CLAIM in recovery mode cannot be abused: it is accepted only while `OWNER_STATE` is UNLOCKED, not merely because `RECOVERY_MODE` is 1. `SEC_TM_ENTER` also requires lifecycle TEST (`SEC_WRONG_STATE` otherwise). Signatures remain the real authorization. | Residual token encoding: OI-SEC-34. | none |
| OI-SEC-17 | OPEN | IF-09 gaps: KEM and ML-DSA operations, `secret_concat`, size fields (`opaque<133>`, `<1024>` too small), Ed25519 over a message, requester domain and ring, in-place flag, hash abort, capability query, scatter-gather statement (TLS OI-TLS-15, OI-TLS-20). | Proposed IF-09 v0.2 per Section 4.2. | Systems Architect |
| OI-SEC-18 | OPEN | Residuals after REG 40 v0.3 / MGT 42 Table 7.6 landed the class N / class S split of `TEST_INJECT` (accepted, EN-REG-126, answers OI-MGT-04 and OI-REG-19): no REG `SEC_TM_ENTER`/`SEC_TM_EXIT`; IF-22 lifecycle enum (four vs six, OI-SEC-28); DFT-11 boundary-scan on assembled boards vs the SECURED JTAG lockout (SEC proposal: a hardware-limited IEEE 1149.1 BYPASS and EXTEST path with no access to internals MAY stay enabled). | Position in Section 9.5. | Host SW Interface Engineer, Hardware Engineer, Verification Engineer |
| OI-SEC-19 | RESOLVED (Scott, final, 2026-12-04) | Field ownership transfer is allowed and always wipes (no `KEEP_DATA`). | (a) Strict claim: current-owner token only; physical presence is not required for a normal transfer (EN-SEC-161). (b) Owner-reset strap MAY exist as a board option and only if it forces the wipe first (EN-SEC-174). (c) Hard ownership is SHOULD and allowed in v1 (EN-SEC-167). (d) Owner SVN budget stays 128 steps, never reset by a transfer (EN-SEC-164). Factory DevID survives (EN-SEC-050, 163). | none |
| OI-SEC-20 | RESOLVED for firmware signing (Scott, final, 2026-12-04); residual OPEN | Firmware signing in v1 is hybrid ECDSA P-384 + ML-DSA-65; both MUST verify at every stage including SROM (EN-SEC-168, 061, 080, 203). LMS is not in v1 (EN-SEC-169). Open signing tools emit the v2 header and hybrid block (EN-SEC-171, Section 10.2). | Residual: a PQ DevID and PQ protection of the factory transport key are not decided. | Project Lead, Scott (residual) |
| OI-SEC-21 | OPEN | OTP map and flash layout (A/B slots, OCB, audit log, counters, wrapped blobs); OTP emulation for pre-silicon (VER OI-VER-21, TF-SEC-06). | Proposed map in Section 15. | Hardware Engineer, Verification Engineer |
| OI-SEC-22 | RESOLVED (informative remains for Hardware) | Resource consequences of the 8/4 defaults. TLS 16 and EN-SEC-032 are functions of `N_TLS_SESSIONS` (OI-DS-02 and OI-REG-09 were written against v0.1 text and are resolved from this side). | Key RAM 14.1 KiB at N = 4 (OI-SEC-08). | Hardware Engineer (informative) |
| OI-SEC-23 | OPEN | Provisional numbers for the Hardware Engineer to confirm: sensor trip points and response times (EN-SEC-103), ML-KEM latency of 250 microseconds and area (EN-SEC-138), PKA rates (EN-SEC-012). | Provisional. | Hardware Engineer |
| OI-SEC-24 | OPEN | CRA process items outside the device: disclosure policy and contact, SBOM publication, support-period statement, reproducible-build infrastructure. | EN-SEC-181, 183, 184, 172. | Project Lead |
| OI-SEC-25 | RESOLVED (Scott, final, 2026-12-04) | FIPS 140-3 boundary is the whole chip. | EN-SEC-199 (boundary), Section 17.1 table (approved list, including ECDH approved and X25519-alone excluded), EN-SEC-201 (roles), EN-SEC-202 (provisional Level 2). Lab and the final level remain provisional. | none |
| OI-SEC-26 | OPEN | Flash-backed counters (time floor, audit anchor) can be replayed within an OTP epoch; a small on-die non-volatile counter would close it. | Residual risk R3. | Hardware Engineer |
| OI-SEC-27 | RESOLVED | VER OI-VER-27 (IF-11 observability). | Pre-silicon and TEST samples only; never on silicon in SECURED (Section 15). | none |
| OI-SEC-28 | OPEN | IF-22 `lifecycle()` returns four states (dev, test, production, rma); SEC and REG use six. | Align IF-22 to the REG encoding (0 to 5). | Systems Architect |
| OI-SEC-29 | RESOLVED (residual: DS) | ARCH/IFC v0.11 landed `FEAT_L2PT`, IF-25, PSW and the `PKT_RX`/`PKT_TX` pools; this file now uses those pool names (OI-ARCH-31). | DS 60 v0.2 is still stale (OI-SEC-35). `FEAT_SHARED_MAC` is OI-SEC-37. | none |
| OI-SEC-30 | OPEN | L2 path hardware: classifier and egress filter in RTL, PBM requester access list, bus firewall for the HIF DMA master, descriptor copy-and-validate, ring teardown in 100 microseconds, TX scheduler shares, IOMMU and ATS assumptions on PCIe, SPI window rules. | EN-SEC-210, 212, 220, 222 to 226. | Hardware Engineer |
| OI-SEC-31 | RESOLVED | REG 40 v0.4, MGT 42 v0.2 and PKT 44 v0.1 accepted the Section 13.2 rules, including unmatched unicast DROP (OI-L3-24 (d)). Shared-MAC was withdrawn there and is restored in v0.3.3 as optional `FEAT_SHARED_MAC` per the Project Lead (EN-SEC-238..244, OI-SEC-37). Residual: HIF SPI `ADDR` (OI-SEC-36). | none | none |
| OI-SEC-32 | RESOLVED (answers the Protocol Stack half) | L3 20 v0.6 EN-L3-629 / EN-L3-630 and TCP 21 v0.6 EN-TCP-581 / 582 satisfy EN-SEC-211, 214 and 242. EN-L3-638/639 and EN-L3-621 are accepted. OI-L3-24 is ruled in EN-SEC-233..237 and 239; (c) shared-MAC is superseded by the Project Lead ruling (EN-SEC-238..244). | Please align L3 §17 with REG 40 v0.4 / MGT 42 v0.2, with EN-SEC-239 (shared-IP under separate MACs), and with optional `FEAT_SHARED_MAC` (EN-SEC-238..244). Do not cite withdrawn `l2.mac_mode` / `l2.default_policy`. | none |
| OI-SEC-33 | OPEN | ML-DSA-65 verify must be in CRY/PKA (or CRY mask ROM) and available out of reset, with no flash microcode dependency (EN-SEC-203). MEM 13 v0.3 budgets a 250 ms boot and 64 KiB SROM assuming two ECDSA P-384 verifies only (MEM §7, §10.2). Provisional: ≤ 5 ms verify, ≤ 4 KiB SROM glue. | Numbers provisional. | Hardware Engineer |
| OI-SEC-34 | OPEN | REG 40 v0.4 `SecToken` still defines UNLOCK flag bit 0 as `KEEP_DATA` and allows `sig_pq_len` = 0 when `PQ_SIG_REQUIRED` is not set. EN-SEC-231 requires both signatures on every token (`sig_classic_len` = 96, `sig_pq_len` = 3,309) and forbids `KEEP_DATA` (reserved, must be 0 and ignored). MGT 42 v0.2 Section 10.6 still says the host "re-provisions credentials unless `KEEP_DATA`". An owner-reset strap indication is also undefined in REG. The 72-byte challenge and 56-byte header sizes, and the field list of EN-SEC-231, are otherwise accepted (answers OI-REG-26). | Please reserve the flag, require `sig_pq_len` = 3,309, drop the MGT `KEEP_DATA` clause, and add any strap status bit. | Host SW Interface Engineer |
| OI-SEC-35 | OPEN | ARCH 00 v0.11 and IFC 01 v0.11 have landed. Datasheet 60 v0.2 is still stale on hybrid firmware signatures, the whole-chip FIPS boundary, mandatory wipe-on-transfer, TLS (0-RTT still "supported but disabled"; `FEAT_TLS12` still listed; `FEAT_TFO` still "enables TLS 1.3 0-RTT"), PSW, and `FEAT_SHARED_MAC`. | Please regenerate DS §§6, 10 and 11 from SEC 31 v0.3.3, TLS 30 v0.3.3 and ARCH v0.11; see also OI-TLS-18 and OI-SEC-37. | Systems Architect |
| OI-SEC-36 | OPEN | HIF 12 v0.4 Section 11.2 SPI/QSPI descriptor `ADDR` is a DMEM address, which conflicts with EN-SEC-224 (Host SW raised this as OI-PKT-02 (d)). Required resolution: `ADDR` is a host-relative offset or a slot index within a staging window registered at ring setup; the device translates the offset to an internal address and bounds-checks offset plus length against that window; a raw DMEM, SRAM or device-bus address MUST NOT appear in the descriptor, a completion, a doorbell or a register. PCIe `ADDR` remains a host IOVA inside a registered buffer region (EN-SEC-222, 223). | Please change the SPI `ADDR` definition in HIF 12. | Hardware Engineer |
| OI-SEC-37 | RESOLVED (residuals: tag, default, miss action, REG encoding) | Project Lead ruling, 2026-12-04: shared-MAC stays in v1 as optional `FEAT_SHARED_MAC`, off by default, admin-enabled, lockable off until an ownership-authenticated change (EN-SEC-238, 243). Separate MACs remain the default. Mandatory isolation controls are EN-SEC-240..244; shared-IP under separate MACs remains EN-SEC-239. Unmatched traffic is DROP, not miss-to-host. Host copies use `PKT_RX`, never shared cells. | Please add the `FEAT_SHARED_MAC` tag; keep SEPARATE as the default; change SHARED miss action from TO_HOST to DROP; encode the sticky `ADMIN_LOCK` bit of EN-SEC-243 in REG; apply EN-SEC-240..244 in MAC 11 / PSW. | Systems Architect, Hardware Engineer, Host SW Interface Engineer |

## 19. Change log

| Version | Change |
|---------|--------|
| 0.3.3 | ARCH/IFC v0.11 alignment: `L2_HOST` renamed to `PKT_RX`/`PKT_TX` (OI-ARCH-31); EN-SEC-211 reworded (exactly one destination; host copies, not shared cells); host-path interface list adds IF-31, IF-20, IF-21; IF-28 and IF-32 recorded as Security-owned; IF-09/10 v0.2 adopted (2,432 B slots, ML-DSA, credential store; OI-SEC-13/14 closed with residuals). Project Lead ruling on OI-SEC-37: EN-SEC-235 [DELETED] (not reused); new EN-SEC-238..244 (`FEAT_SHARED_MAC` optional, lock-off, steering, egress, publish-before-use, IF-32 key isolation) and EN-SEC-239 (shared-IP under separate MACs). EN-SEC-210, 211, 212, 214, 217, 220, 225, 229, 236 amended. T41, residual R8. OI-SEC-37 resolved with residuals. No v0.1 IDs reused. |
| 0.3.2 | Cross-check against L3 20 v0.6, TCP 21 v0.6 and ARCH/IFC v0.10. New: EN-SEC-233..237 (definitive rulings on OI-L3-24 (a)-(f)); T40; residual R7. EN-SEC-211, 214, 215, 217 amended. OI-SEC-32 resolved for the Protocol Stack (EN-L3-629 / EN-TCP-581 accepted); OI-SEC-29 resolved with residuals; new OI-SEC-37 (ARCH/MAC SHARED_MAC). OI-SEC-35 updated now that ARCH v0.10 has landed. No v0.1 IDs reused. |
| 0.3.1 | Cross-check against REG 40 v0.4, API 41 v0.2, MGT 42 v0.2, SCE 43 v0.3, PKT 44 v0.1 and HIF 12 v0.4. New: EN-SEC-230 (answers OI-REG-25: FW privilege for UNLOCK/CLAIM/TM_ENTER; unprivileged never-blocked TM_EXIT; CLAIM gated on OWNER_STATE not RECOVERY_MODE alone; TM_ENTER requires lifecycle TEST), EN-SEC-231 (answers OI-REG-26: hybrid token envelope MUST; 72-byte challenge and 56-byte header accepted with device-id padding and signed-message fields), EN-SEC-232 (answers OI-PKT-05: report egress-filter drops as a single status class, no filter-table leak). EN-SEC-141, 144, 161, 162, 223, 224 amended. OI-SEC-15 and 31 resolved (15 residual IF-17; 31 residual ARCH/HIF). OI-SEC-16 expanded; OI-SEC-29, 32, 34 updated; new OI-SEC-36 (HIF SPI ADDR). No v0.1 IDs reused. |
| 0.3 | Scott's final decisions applied: always-wipe field ownership transfer (no `KEEP_DATA`; EN-SEC-161..165, 174; residual risk R6 closed); hybrid ECDSA P-384 + ML-DSA-65 firmware signing at every stage including SROM (EN-SEC-061, 080, 198, 201..203; header version 2); whole-chip FIPS 140-3 boundary (EN-SEC-199) and approved-algorithm table in §17.1. EN-SEC-044, 050 amended. OI-SEC-16, 19, 20, 22, 25 resolved (20 residual: PQ DevID / fleet transport). New: OI-SEC-33 (HW ML-DSA out of reset), 34 (REG `KEEP_DATA` / `sig_pq_len`), 35 (DS/ARCH v0.10). |
| 0.2.1 | Cross-check against MGT 42 v0.1, SCE 43 v0.2, API 41 v0.1, REG 40 v0.3, DS 60 v0.2, VER 50 v0.5 and TCP 21 v0.5. New: EN-SEC-044 (no plaintext PSK or private-key import in SECURED; answers OI-API-06). Section 10.4 accepts MGT `fw.confirm_timeout` default 600 s as the TRIAL rollback deadline, not an auto-commit (answers OI-MGT-05). Class N/S split of TEST_INJECT accepted (OI-SEC-18 narrowed). OI-SEC-15, 16, 29, 31 updated against landed REG/MGT; OI-SEC-22 resolved from this side (OI-DS-02 / OI-REG-09). No v0.1 IDs reused. |
| 0.2 | Document conventions applied (header, single requirement markup). v0.1 IDs unchanged and amended in place where listed: EN-SEC-011, 012, 014, 015, 025, 026, 028, 032, 034, 037, 040, 050, 052, 063, 072, 080, 084, 094, 100, 101, 103, 104, 105, 121, 122, 123, 124. Block names re-keyed to CRY, KEY, BOOT and IF IDs; interface IF-09 descriptor rewritten for chained 256 B cells with ML-KEM operations. New: EN-SEC-029; 042, 043 (audit chain); 053, 054; 106; 126; 130 to 139 (CRY); 140 to 149 and 175 (test mode, replaces the v0.1 rule that raw access is allowed in TEST); 150 to 159 (time); 160 to 169 (ownership, PQ signatures); 170 to 173 (open firmware); 180 to 188 (CRA); 190 to 198 (FIPS-ready); 200 (catch-all); 210 to 229 (L2 host packet path). Threat model: T1 to T23 stable; T24 to T39 new. Open issues restated (OI-SEC-01 to 32). Decisions of Scott applied: PQ, open firmware and owner-controlled root of trust, time sources, TLS 1.2 dropped, certification target (CRA plus FIPS-ready), `N_SOCKETS` 8 and `N_TLS_SESSIONS` 4. |
| 0.1 | First draft. |
