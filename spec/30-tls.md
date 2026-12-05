# 30 — TLS Engine (TLS)

| Module | TLS | Version | 0.3.3 | Status | Draft | Owner | Security Engineer | Depends on | ARCH, IFC, TCP, SEC, REG, API, SCE, MGT, MEM |
|---|---|---|---|---|---|---|---|---|---|

| Item | Value |
|---|---|
| File | spec/30-tls.md |
| ARCH block | TLS (record layer in RTL, handshake in firmware on the control CPU) |
| Requirement / open-issue IDs | `EN-TLS-NNN` / `OI-TLS-NN` |
| Interfaces | Provides IF-08 `tls_svc` (to SCE). Consumes IF-07, IF-09, IF-10, IF-12, IF-16, IF-17, IF-18, IF-19, IF-20, IF-21. IF-11 (secret plane) and IF-24 (NVM) are used only by KEY and CRY on TLS's behalf (ARCH Section 9 rule 1 and 4); TLS never touches them. |
| Aligned with | PROJECT.md document conventions; ARCH 00 v0.11; IFC 01 v0.11; L3 20 v0.6; TCP 21 v0.6; REG 40 v0.4; API 41 v0.2; MGT 42 v0.2; SCE 43 v0.3; PKT 44 v0.1; VER 50 v0.6; DS 60 v0.2; SEC 31 v0.3.3 |
| Last updated | 2026-12-04 (v0.3.3) |
| Capacity parameters | `N_SOCKETS` (default 8) and `N_TLS_SESSIONS` (default 4) are build-time parameters (Scott's decision relayed by Project Lead, 2026-12-04; ARCH 00 v0.9 uses the same defaults). Every limit, buffer and table size in this file is stated as a function of them (Section 16); no count is hard-coded. |
| Decided by Scott (final) | Post-quantum hybrid X25519MLKEM768 is MUST in TLS 1.3, both roles (EN-TLS-210). |
| Decided by Scott (final, 2026-12-04) | TLS 1.2 is dropped: v1 is TLS 1.3 only (Section 2). Certification: EU CRA compliance plus a FIPS-ready design now, certification later (Section 3.6, SEC Section 17). The FIPS 140-3 boundary is the whole chip, so the TLS 1.3 KDF is a module service (SEC EN-SEC-199). |

Conventions follow PROJECT.md. Requirement markup: `- **EN-TLS-nnn** [MUST|SHOULD|MAY] [FEAT_x if gated] text. *Ref:* ... *Verify:* ...`
(*Ref* and *Verify* are optional and appear where useful). IDs are never reused or renumbered; a withdrawn requirement stays as
`[DELETED]` with its reason. Bytes are 8 bits; registers little-endian; network and wire fields big-endian; sizes in bytes;
LSB = bit 0. No code: tables, pseudocode and IDL-style signatures only. Feature tags are written `FEAT_<NAME>` and map to the
ARCH tag of the same name (`FEAT_TLS12` no longer exists); tags not yet in ARCH 00 are requested from the Systems Architect
(OI-TLS-19).

> **Alignment note (v0.2).** ARCH 00 v0.9, IFC 01 v0.9 and TCP 21 v0.4 have landed. All v0.1 provisional interface names are replaced
> by IF IDs (IFC 01 Section 4.3 mapping): `IF-TLS-TCP` is IF-07 (Section 15.1), `IF-SOCK-TLS` is IF-08 (15.2), `IF-TLS-CE`,
> `IF-TLS-KS`, `IF-TLS-RNG` are IF-09, IF-10, IF-12 (15.3), `IF-TLS-TIME` is IF-17 (10.3, 15.4), `IF-TLS-MGT` is IF-19 and
> IF-18 (15.4). Where an interface still lacks something TLS needs, this file states a **proposal** and records it as an
> open issue (Section 18); it does not edit the owner's file. API 41, SCE 43 and MGT 42 have not landed; REG 40 v0.1 has, and
> Sections 12 and 13 are aligned to it.

---

## 1. Scope and role

The TLS engine (ARCH block `TLS`) terminates TLS on the device so that host software sees a plaintext socket while
ciphertext exists only between the device and the network peer. It sits between XPT (below, IF-07) and SCE (above, IF-08),
and uses CRY (crypto engines, RNG) and KEY (key store, trust anchors, credential objects) for every cryptographic operation
and every secret.

```mermaid
flowchart TB
  HOST[Host app via socket library - API 41] -->|SQ/CQ, mailbox - REG 40, HIF 12| SCE[SCE 43]
  SCE -->|IF-08 tls_svc: plaintext + control| TLS[TLS engine]
  TLS -->|IF-07 xpt_svc: ciphertext, pull RX with recv_done| XPT[XPT - TCP 21]
  TLS -->|IF-09 cry_job: AEAD, hash, HKDF, ECDHE, sign/verify| CRY[CRY]
  TLS -->|IF-10 key_svc: handles only| KEY[KEY]
  KEY -.->|IF-11 secret plane, private| CRY
  TLS -->|IF-12 rng| CRY
  TLS -->|IF-16 buf: TLS_REC, TX, CTRL pools| PBM[(PBM)]
  TLS -->|IF-17 tmr: arm, now, utc_now| PLT[PLT]
  TLS -->|IF-19 evt, IF-18 cfg counters, IF-20 trace| MGT[MGT 42]
```

Credential and trust-store provisioning reaches TLS indirectly: host -> REG (IF-14/IF-15 mailbox, admin SQ) -> MGT -> KEY
(IF-10); TLS only reads the resulting objects through IF-10 (Section 12).

Out of scope: DTLS, QUIC, TLS 1.2 and earlier versions, renegotiation, compression, 0-RTT early data (Section 8), anything below TCP.

### 1.1 Realization (ARCH Section 4)

| Function | Realization | Notes |
|---|---|---|
| Record protect/unprotect (AEAD) of `application_data` in state CONNECTED | RTL record layer + CRY (IF-09 bulk ring) | Fast path; no control-CPU involvement per record |
| Record header parse, length checks, per-session sequence numbers, nonce construction | RTL record layer | Per-session state in the TLS session table |
| Handshake state machines, certificate validation, key schedule, alerts, KeyUpdate, tickets | Firmware (control CPU, task priority below NET/XPT, IFC Section 3.8) | Uses IF-09/IF-10 for every primitive |
| Non-`application_data` records (handshake, alert, change_cipher_spec, KeyUpdate, NewSessionTicket) | Steered by the RTL record layer to firmware (slow path, EN-ARCH-005) | |

- **EN-TLS-170** [MUST] In state CONNECTED the TLS record layer MUST protect and unprotect `application_data` records at the line rates of EN-ARCH-004 without involving the control CPU per record; records of any other content type MUST be steered to the firmware slow path through the same IF-07/IF-08 flow-control rules, never dropped silently. *Ref:* ARCH EN-ARCH-004, EN-ARCH-005. *Verify:* SV-TLS throughput test with CPU-load counter.
- **EN-TLS-171** [MUST] Per session, the RTL record layer MUST stop processing further received records as soon as it hands a non-`application_data` record (or a record that failed authentication) to firmware, and MUST resume only when firmware releases the session after installing any new read key, IV and sequence number (barrier). On transmit, firmware MAY request a barrier so that a key change (KeyUpdate sent) takes effect exactly at a record boundary: records sealed before the barrier use the old key. *Verify:* KeyUpdate injected between pipelined records decrypts every record.
## 2. Protocol versions
- **EN-TLS-001** [MUST] The engine MUST implement TLS 1.3 as specified in RFC 8446, in both client and server roles. TLS 1.3 is the only protocol version of v1 (Scott, final, 2026-12-04).
- **EN-TLS-002** [DELETED] TLS 1.2 support is removed: TLS 1.2 is dropped in v1 (Scott, 2026-12-04); the ID is not reused.
- **EN-TLS-003** [DELETED] TLS 1.2 Extended Master Secret and renegotiation_info are removed with TLS 1.2; the ID is not reused.
- **EN-TLS-004** [MUST] The engine MUST NOT negotiate SSL 3.0, TLS 1.0, TLS 1.1 or TLS 1.2, and MUST reply with a `protocol_version` alert to a peer offering only those. *Ref:* RFC 8996; amended in v0.2 (TLS 1.2 dropped).
- **EN-TLS-005** [DELETED] The TLS 1.2 downgrade-sentinel rule is removed with TLS 1.2; the ID is not reused. Replaced by EN-TLS-216 and EN-TLS-217.
- **EN-TLS-006** [DELETED] The TLS 1.2 key exchange rule is removed with TLS 1.2; the ID is not reused.
- **EN-TLS-216** [MUST] The engine MUST never negotiate a protocol version below TLS 1.3 in either role. As server it MUST abort with a `protocol_version` alert when the ClientHello has no `supported_versions` entry 0x0304 (including a ClientHello that offers only 0x0303 or lower, or no `supported_versions` at all); as client it MUST send `supported_versions` with only 0x0304 and MUST abort with `protocol_version` on a ServerHello that selects a lower version or lacks `supported_versions`. The TLS_MIN_VERSION/MAX_VERSION options accept only 0x0304 (`ST_UNSUPP` otherwise). *Ref:* RFC 8446 §4.2.1; VER TF-TLS-02. *Verify:* T with peers offering 1.2-only and 1.0/1.1-only.
- **EN-TLS-217** [MUST] As client the engine MUST check ServerHello.random for the TLS 1.2 downgrade sentinel `44 4F 57 4E 47 52 44 01` and the TLS 1.1 sentinel `44 4F 57 4E 47 52 44 00` and MUST abort with `illegal_parameter` if either is present, even though a TLS 1.3-only client never offers a lower version. *Ref:* RFC 8446 §4.1.3.

## 3. Cipher suites, groups, signature algorithms

### 3.1 TLS 1.3 cipher suites

| Code | Suite | Status | Notes |
|------|-------|--------|-------|
| 0x1301 | TLS_AES_128_GCM_SHA256 | MUST (EN-TLS-010) | Default first preference |
| 0x1302 | TLS_AES_256_GCM_SHA384 | MUST (EN-TLS-011) | Retained as MUST (Section 3.5, row 2); ARCH OI-ARCH-05 default is SHOULD |
| 0x1303 | TLS_CHACHA20_POLY1305_SHA256 | SHOULD, `FEAT_CHACHA` (EN-TLS-201) | CRY hardware only, no firmware fallback; REG capability bit (Section 3.5, row 3) |
| 0x1304/0x1305 | AES_CCM | not supported | |

- **EN-TLS-010** [MUST] The engine MUST support TLS_AES_128_GCM_SHA256. *Ref:* RFC 8446 §9.1.
- **EN-TLS-011** [MUST] The engine MUST support TLS_AES_256_GCM_SHA384. *Ref:* RFC 8446 §9.1 (SHOULD there; kept MUST here, Section 3.5).
- **EN-TLS-012** [MUST] The host MUST be able to restrict and order the suite list per socket (`TLS_CIPHERSUITES`); the engine MUST reject an empty or entirely-unsupported list with `EN_TLS_ERR_CONFIG`.
- **EN-TLS-201** [SHOULD] [FEAT_CHACHA] The engine SHOULD support TLS_CHACHA20_POLY1305_SHA256 using CRY hardware only. It MUST NOT offer or select 0x1303 when the CRY capability bit `CAP_CHACHA` is 0, and there MUST be no firmware implementation of ChaCha20-Poly1305 on the control CPU. *Ref:* ARCH OI-ARCH-05, EN-ARCH-004.
- **EN-TLS-202** [SHOULD] The default suite preference order SHOULD be 0x1301, 0x1302, 0x1303 (AES-GCM before ChaCha20-Poly1305), because the AEAD lanes are AES-GCM line-rate engines and ChaCha has no line-rate requirement (ARCH OI-ARCH-07).

### 3.2 TLS 1.2 cipher suites: removed

TLS 1.2 is dropped in v1 (Scott, final, 2026-12-04); no TLS 1.2 suite exists and the TLS 1.2 requirement IDs of v0.1 are deprecated (Section 2).

- **EN-TLS-013** [DELETED] TLS 1.2 suite support (0xC02B, 0xC02F) is removed with TLS 1.2 (Scott, 2026-12-04); the ID is not reused.

### 3.3 Key exchange groups (supported_groups)

| Code | Group | Status |
|------|-------|--------|
| 0x11EC | X25519MLKEM768 (hybrid: ML-KEM-768, FIPS 203, plus X25519) | MUST, TLS 1.3 client and server (EN-TLS-210); Scott decision, final |
| 0x001D | x25519 | MUST (EN-TLS-014) |
| 0x0017 | secp256r1 | MUST (EN-TLS-015) |
| 0x0018 | secp384r1 | SHOULD |
| FFDHE*, other ML-KEM sizes, pure ML-KEM | not supported | |

- **EN-TLS-014** [MUST] The engine MUST support x25519.
- **EN-TLS-015** [MUST] The engine MUST support secp256r1.
- **EN-TLS-016** [MUST] The engine MUST validate every received key-exchange value and abort with `illegal_parameter` on failure: for ECDHE, point on curve and not the identity; for x25519, reject an all-zero shared secret; for the ML-KEM component, exact encapsulation-key length 1184 B (client share) or ciphertext length 1088 B (server share) and the FIPS 203 encapsulation-key modulus check. *Ref:* RFC 8446 §4.2.8.2.
- **EN-TLS-017** [MUST] As client, the initial ClientHello MUST carry a key_share for X25519MLKEM768 (the default first preference) and SHOULD also carry a key_share for x25519 that reuses the x25519 component of the hybrid share, so that servers without the hybrid group do not force a HelloRetryRequest; the engine MUST handle HelloRetryRequest for any other enabled group. *Ref:* amended in v0.2 (v0.1: exactly one key_share, default x25519).
- **EN-TLS-018** [MUST] Ephemeral (EC)DHE and ML-KEM private keys MUST be generated by the device DRBG inside CRY, MUST be used for exactly one handshake, and MUST be zeroized immediately after the shared secret is computed. *Ref:* SEC EN-SEC-026.
- **EN-TLS-210** [MUST] In TLS 1.3 both roles MUST implement X25519MLKEM768 (codepoint 0x11EC) as specified by the IETF hybrid-ML-KEM drafts: client key_share = ML-KEM-768 encapsulation key (1184 B) followed by the X25519 public value (32 B); server key_share = ML-KEM-768 ciphertext (1088 B) followed by the X25519 public value (32 B); the (EC)DHE shared secret fed to HKDF-Extract is the ML-KEM shared secret (32 B) followed by the X25519 shared secret (32 B), both validated and combined only inside CRY/KEY (EN-TLS-142). The engine MUST fail the handshake if either component fails; it MUST NOT fall back to a single component after the group is selected. *Ref:* FIPS 203; NIST SP 800-56C Rev. 2 (concatenation hybrid). *Verify:* interop with OpenSSL, BoringSSL, Go; Wycheproof/ACVP ML-KEM vectors.
- **EN-TLS-212** [MAY] The host MAY set `TLS_REQUIRE_PQ`=1 so that a handshake that does not negotiate X25519MLKEM768 fails with `EN_TLS_ERR_NEGOTIATION`; default 0 (hybrid offered first, classical groups remain acceptable so that the device interoperates with servers that do not yet support the hybrid group).
- **EN-TLS-213** [SHOULD] The server SHOULD prefer X25519MLKEM768 whenever the client offers it with a usable key_share; ML-KEM decapsulation failure MUST NOT be distinguishable from a Finished failure on the wire (FIPS 203 implicit rejection is used inside CRY).

### 3.4 Signature algorithms

| Code | Scheme | Verify (peer) | Sign (own key) |
|------|--------|---------------|----------------|
| 0x0403 | ecdsa_secp256r1_sha256 | MUST (EN-TLS-020) | MUST (EN-TLS-021) |
| 0x0503 | ecdsa_secp384r1_sha384 | MUST (EN-TLS-020) | MUST (EN-TLS-200) |
| 0x0804 | rsa_pss_rsae_sha256 | MUST (EN-TLS-020) | MAY, `FEAT_RSA_SIGN` |
| 0x0805 | rsa_pss_rsae_sha384 | SHOULD | MAY, `FEAT_RSA_SIGN` |
| 0x0807 | ed25519 | MAY (IF-09 `verify` takes a digest, OI-TLS-15) | MAY |
| 0x0401 | rsa_pkcs1_sha256 | MUST in certificates only (EN-TLS-024) | prohibited in TLS 1.3 CertificateVerify (EN-TLS-024) |
| 0x0501 | rsa_pkcs1_sha384 | SHOULD in certificates only | prohibited in TLS 1.3 CertificateVerify |
| SHA-512 based, SHA-1, MD5, DSA | not supported or prohibited (EN-TLS-023) | | |

- **EN-TLS-020** [MUST] The engine MUST verify ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384 and rsa_pss_rsae_sha256 signatures. *Ref:* RFC 8446 §9.1 (P-384 is added because public CA chains use P-384 keys and PKA already provides it for boot, SEC EN-SEC-012).
- **EN-TLS-021** [MUST] The engine MUST sign CertificateVerify with ecdsa_secp256r1_sha256 using non-exportable keys held in KEY. *Ref:* amended in v0.2: P-384 signing moved to EN-TLS-200.
- **EN-TLS-200** [MUST] The engine MUST sign CertificateVerify with ecdsa_secp384r1_sha384 using non-exportable keys held in KEY.
- **EN-TLS-022** [MUST] The engine MUST verify RSA keys of 2048 to 4096 bits and MUST reject RSA keys below 2048 bits and EC keys on curves not listed above.
- **EN-TLS-024** [MUST] The engine MUST verify rsa_pkcs1_sha256 signatures on certificates (advertised in signature_algorithms_cert) and MUST NOT accept or produce rsa_pkcs1_* in a TLS 1.3 CertificateVerify.
- **EN-TLS-023** [MUST] The engine MUST NOT accept SHA-1 or MD5 based signatures in CertificateVerify, ServerKeyExchange, or any certificate other than a trust anchor's self-signature (which is not checked).

### 3.5 Profile decisions against ARCH defaults and RFC 8446 §9.1

| # | Item | ARCH 00 default (OI-ARCH-05, -07, -17) | RFC 8446 §9.1/§9.2 | TLS v0.2 decision and rationale |
|---|------|------|------|------|
| 1 | AES-128-GCM-SHA256 | MUST | MUST | **Accept** (EN-TLS-010). |
| 2 | AES-256-GCM-SHA384 | SHOULD | SHOULD | **Keep MUST** (EN-TLS-011). The AES datapath already runs 256-bit keys (key wrap, DRBG, STEK) and SHA-384/HKDF-SHA384 are MUST in CRY for P-384 and boot, so the incremental silicon is nil; it is needed to interoperate with CNSA-style peers that offer only AES-256; ARCH OI-ARCH-07 already sizes the 10G lanes for both. The cost is verification effort only. If the Systems Architect objects it degrades to SHOULD with no hardware change. |
| 3 | ChaCha20-Poly1305 | SHOULD, CRY hardware, no firmware fallback, REG capability bit | SHOULD | **Accept** (EN-TLS-201, `FEAT_CHACHA`). A firmware fallback would put the control CPU on the per-record path (violates EN-ARCH-004) and is hard to make constant-time at useful speed. Interop risk is limited to peers that offer only ChaCha, which is rare because every mainstream stack also offers AES-GCM; with the capability bit 0 the handshake fails with `handshake_failure` and the failure is counted. REG 40 needs a `CAP_CHACHA` bit (OI-TLS-19). |
| 4 | Key exchange | X25519 + secp256r1 MUST | secp256r1 MUST, X25519 SHOULD | **Accept** (EN-TLS-014/015) and **add** the hybrid X25519MLKEM768 as MUST (EN-TLS-210, Scott decision). |
| 5 | ECDSA P-256 sign/verify, RSA-PSS-SHA256 verify, rsa_pkcs1_sha256 certificate verify | MUST | MUST | **Accept** (EN-TLS-020/021/024). |
| 6 | ECDSA P-384 | SHOULD | not required | **Verify MUST, sign MUST** (EN-TLS-020, EN-TLS-200; ARCH v0.9 EN-ARCH-024 agrees). Verification is needed for common public chains and is free (PKA has P-384 for boot); P-384 is also the DevID and firmware-signing curve (SEC Section 3). |
| 7 | RSA signing | MAY | needed only when the endpoint holds an RSA credential | **Accept as MAY** (`FEAT_RSA_SIGN`). Documented deviation from a literal §9.1 reading: a device whose credential is RSA cannot sign without the feature; device-generated credentials are ECDSA. |
| 8 | 0-RTT | "no 0-RTT" in the Architect list, but OI-ARCH-17 text still lets a client use 0-RTT | optional | **Not in v1.** Section 8. v0.1 allowed it off by default; replay protection needs a device-wide strike register that does not survive reboot, and the benefit (one round trip) is small for the device's workload. Reserved tag `FEAT_EARLY_DATA`. ARCH OI-ARCH-17 has no TLS consumer in v1; `TFO` stays an XPT option. |
| 9 | AEAD throughput | AES-GCM only at line rate; `N_AEAD_LANES` = 1 at 1G, 2 at `10G` | n/a | **Accept** (SEC EN-SEC-137). |
| 10 | Mandatory extensions (§9.2) | n/a | supported_versions, cookie, signature_algorithms, signature_algorithms_cert, supported_groups, key_share, server_name; pre_shared_key and psk_key_exchange_modes with PSK | All implemented (Section 6.3). |

### 3.6 Approved mode (FIPS-ready) and secure defaults

Decided by Scott (final, 2026-12-04): the design is EU CRA compliant and FIPS-ready, certification comes later. These requirements are not provisional. The device-level part is SEC Section 17.

- **EN-TLS-215** [MUST] The engine MUST implement an approved-only mode, enabled by the device policy `APPROVED_ONLY` (MGT; SEC EN-SEC-190), default off in the general build and required on in the certified configuration. When active the engine offers and accepts only: suites 0x1301 and 0x1302; groups secp256r1, secp384r1, X25519MLKEM768 and SecP256r1MLKEM768; signature algorithms ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384, rsa_pss_rsae_sha256/384 and rsa_pss_pss_sha256/384. The TLS 1.3 KDF (RFC 8446 §§7.1 and 4.4.1; CMVP IG 2.4.B) and the hybrid combiner (SP 800-227 §4.6.2, FIPS 140-3 IG KEM Scenario 2) run inside the whole-chip module (SEC EN-SEC-199). It MUST NOT offer or accept X25519 alone or ChaCha20-Poly1305, and MUST NOT offer or accept Ed25519 unless the validated module lists EdDSA (FIPS 186-5). ECDH P-256 and P-384 are approved standalone (SP 800-56A Rev. 3, IG D.F). The mode is visible in `get_info` and telemetry. *Ref:* SEC Section 17.1 (answers OI-VER-33). *Verify:* T with a peer that offers only non-approved choices.
- **EN-TLS-218** [MAY] The engine MAY support group SecP256r1MLKEM768 (0x11EB) as an approved-path hybrid, offered after X25519MLKEM768 in the default order.
- **EN-TLS-219** [MUST] The engine MUST use only the RFC 8446 deterministic AEAD nonce construction (EN-TLS-041), HKDF (SP 800-56C Rev. 2 KDF) and the usage limits of EN-TLS-042 for every record key, and MUST route every primitive through CRY (SEC EN-SEC-001), so that the approved path contains no firmware cryptography.
- **EN-TLS-220** [MUST] When SEC reports a self-test or integrity failure (SEC error state `SEC_FAULT`, EN-SEC-193) the engine MUST fail every session creation and handshake with `EN_TLS_ERR_CRYPTO` (`ST_HW_ERR`), abort established sessions without sending protected data, and report IF-19 event 0x0104.
- **EN-TLS-221** [MUST] The default TlsConfig after reset or `CONFIG_DEFAULTS` MUST be secure: TLS 1.3 only, `verify_mode` REQUIRED, `time_policy` STRICT, `ocsp_policy` OFF only because no live OCSP exists, no early data, no key logging; enabling any insecure option (verify NONE or OPTIONAL, time policy IGNORE or BUILD_TIME_FLOOR) MUST raise IF-19 event 0x0101 and be visible in `get_info`. *Ref:* EU CRA Annex I part I (secure by default).

## 4. Roles and connection model

- **EN-TLS-030** [MUST] Every TLS session MUST be bound 1:1 to a single TCP connection (TCP connection ID) for its whole lifetime.
- **EN-TLS-031** [MUST] The role (client or server) MUST be fixed at socket configuration: client for sockets that `connect()`, server for sockets accepted from a listening socket with TLS enabled.
- **EN-TLS-032** [MUST] A listening socket with TLS enabled MUST pass its TLS configuration (credential set, trust store, ALPN, verify mode) to every accepted child; the child MUST NOT be visible to the host as accepted until the handshake has completed successfully, unless the host set `TLS_ACCEPT_EARLY` (see §13).
- Handshake start: a client handshake starts when XPT reports `CONNECTED` (IF-07); a server handshake starts on the first received byte.
- **EN-TLS-172** [MUST] TLS MUST open every XPT connection that carries a TLS session itself, through IF-07 `open` with `owner = TLS` and `owner_ctx` = the TLS session index, using the XPT buffer defaults of EN-TLS-192 (so TLS is the only consumer of that connection's events from creation; IFC OI-IFC-14, TCP EN-TCP-018/022). *Ref:* IFC IF-07, IF-08.
- **EN-TLS-197** [MUST] TLS MUST NOT call IF-07 `accept` on a listener while no free session entry and no TLS_REC reservation (Section 16) is available; the connection then stays in the XPT backlog (which bounds it) and a counter is incremented (TC-14). It MUST NOT accept and then reset a connection merely because capacity is short.
- **EN-TLS-199** [MUST] A listening-socket template (IF-08 `sess_create` with the server template role) MUST consume one session-table entry from a separate pool of `N_TLS_TEMPLATES` entries (build parameter, default min(4, `N_SOCKETS`), at most `N_SOCKETS`) and MUST NOT consume a TLS_REC reservation or count against `N_TLS_SESSIONS`.

## 5. Record layer

### 5.1 Wire format (big-endian)

TLSPlaintext / TLSCiphertext header (5 bytes):

| Offset | Size | Field | Notes |
|--------|------|-------|-------|
| 0 | 1 | content_type | 20 ccs, 21 alert, 22 handshake, 23 application_data |
| 1 | 2 | legacy_record_version | 0x0303 on send (0x0301 permitted for first ClientHello) |
| 3 | 2 | length | ≤ 2^14 plaintext; ≤ 2^14+256 ciphertext |

TLS 1.3 TLSInnerPlaintext = content ‖ content_type(1) ‖ zeros(padding).

AEAD nonce (1.3) = per-direction static IV (12 bytes) XOR (64-bit record sequence number, left-padded to 12 bytes).

### 5.2 Requirements

- **EN-TLS-040** [MUST] The engine MUST reject records whose length exceeds the limits above with `record_overflow`.
- **EN-TLS-041** [MUST] The engine MUST maintain separate 64-bit read and write sequence numbers per epoch and MUST NOT wrap them; it MUST initiate KeyUpdate before reaching 2^64-1 (in practice far earlier, EN-TLS-042).
- **EN-TLS-042** [MUST] The engine MUST enforce AEAD usage limits: for AES-GCM, initiate KeyUpdate after at most 2^24.5 full-size records per key (RFC 8446 §5.5, configurable lower via MGT); for ChaCha20-Poly1305 the same default threshold applies.
- **EN-TLS-043** [MUST] On any AEAD authentication failure the engine MUST send `bad_record_mac` and tear down the session; it MUST NOT deliver any plaintext from the failing record.
- **EN-TLS-044** [MUST] The engine MUST deliver application plaintext to the host only after the record containing it has been fully authenticated.
- **EN-TLS-045** [MUST] The engine MUST support record_size_limit (RFC 8449) and SHOULD support max_fragment_length (RFC 6066) as client, so constrained configurations can bound receive buffers.
- **EN-TLS-046** [MUST] In TLS 1.3, the engine MUST ignore (drop) a single change_cipher_spec record of value 0x01 received between first ClientHello and Finished, and MUST abort with `unexpected_message` on any other CCS.
- **EN-TLS-047** [MUST] The engine MUST reject zero-length handshake and alert records and MUST NOT interleave handshake messages with other content types within a single handshake message split across records.
- **EN-TLS-203** [MAY] The engine MAY pad records (`TLS_PAD_POLICY`: none / to-block-256 / to-max); default none.
- **EN-TLS-048** [MUST] The engine MUST handle a peer KeyUpdate (update_requested and update_not_requested) and MUST respond to update_requested with its own KeyUpdate before sending further application data.
- **EN-TLS-204** [SHOULD] On transmit the engine SHOULD pack host writes into records up to the negotiated maximum, flushing on host `TLS_FLUSH`/`MSG_EOR`/a flush timer armed through IF-17; TLS owns coalescing and its flush timer (TCP 21 Section 3.3, OI-TLS-01 closed).
- **EN-TLS-176** [MUST] Unless the peer has acknowledged a smaller record_size_limit or max_fragment_length, the receive path MUST accept ciphertext records up to 2^14 + 256 bytes (16,645 B with header) and size the RX record buffer for them; a smaller buffer is permitted only when the peer acknowledged the limit, and a record exceeding it MUST cause `record_overflow`. *Ref:* RFC 8449 §4; Section 16.1.

## 6. Handshake state machines

Notation: events are received messages (`rx X`), host actions, or internal completions. Any event not
listed for a state is an `unexpected_message` → `ERROR`.

### 6.1 TLS 1.3 client

| State | Event | Action | Next |
|-------|-------|--------|------|
| C_IDLE | `tsi_event` CONNECTED | build ClientHello (key_share, SNI, ALPN, PSK if cached ticket); send | C_WAIT_SH |
| C_WAIT_SH | rx HelloRetryRequest (first) | validate group/cookie; send ClientHello2 | C_WAIT_SH2 |
| C_WAIT_SH / C_WAIT_SH2 | rx ServerHello | check version, suite, downgrade sentinel; ECDHE; derive handshake secrets | C_WAIT_EE |
| C_WAIT_SH2 | rx HelloRetryRequest | abort `unexpected_message` | ERROR |
| C_WAIT_EE | rx EncryptedExtensions | check ALPN, record_size_limit; early_data present -> `unsupported_extension` (EN-TLS-175) | C_WAIT_CERT_CR (cert mode) / C_WAIT_FINISHED (PSK mode) |
| C_WAIT_CERT_CR | rx CertificateRequest | record requested sig algs/CAs | C_WAIT_CERT |
| C_WAIT_CERT_CR / C_WAIT_CERT | rx Certificate | path validate (§10) | C_WAIT_CV |
| C_WAIT_CV | rx CertificateVerify | verify transcript signature | C_WAIT_FINISHED |
| C_WAIT_FINISHED | rx Finished | verify; send [Certificate, CertificateVerify], Finished; derive app secrets | C_CONNECTED |
| C_CONNECTED | rx NewSessionTicket | store ticket in client cache (§7) | C_CONNECTED |
| C_CONNECTED | rx KeyUpdate | §5 | C_CONNECTED |
| C_CONNECTED | host shutdown(WR) / close | send close_notify | C_CLOSING |
| any | rx fatal alert / local error | zeroize, notify host | ERROR |
| C_CLOSING | rx close_notify or TCP FIN | zeroize keys | CLOSED |

### 6.2 TLS 1.3 server

| State | Event | Action | Next |
|-------|-------|--------|------|
| S_IDLE | rx ClientHello | select version/suite/group/cert (SNI)/ALPN; PSK check; `early_data` present -> `unexpected_message` (EN-TLS-175); if no acceptable key_share → send HRR | S_WAIT_CH2 / S_NEGOTIATED |
| S_WAIT_CH2 | rx ClientHello2 | verify consistent with HRR | S_NEGOTIATED |
| S_NEGOTIATED | internal | send ServerHello, EncryptedExtensions, [CertificateRequest], [Certificate, CertificateVerify], Finished | S_WAIT_FLIGHT2 |
| S_WAIT_FLIGHT2 | rx Certificate (if requested) | validate (§10); empty allowed only if verify mode OPTIONAL | S_WAIT_CV / S_WAIT_FINISHED |
| S_WAIT_CV | rx CertificateVerify | verify | S_WAIT_FINISHED |
| S_WAIT_FINISHED | rx Finished | verify; send NewSessionTicket(s) if enabled | S_CONNECTED |
| S_CONNECTED | as C_CONNECTED except NST is sent, not received | | |

- **EN-TLS-050** [MUST] The engine MUST implement the client and server state machines in §6.1 and §6.2; any message not permitted in the current state MUST cause an `unexpected_message` alert and transition to ERROR.
- **EN-TLS-051** [MUST] The engine MUST compute the transcript hash over all handshake messages exactly as RFC 8446 §4.4.1, including the synthetic message_hash after HRR.
- **EN-TLS-052** [MUST] The engine MUST enforce a handshake timeout (`TLS_HS_TIMEOUT_MS`, default 10000 ms) from handshake start to C/S_CONNECTED, aborting with `EN_TLS_ERR_TIMEOUT`.
- Handshake message size bound: EN-TLS-053 (Section 16.1).
- **EN-TLS-054** [MUST] Finished verification MUST use a constant-time comparison.

### 6.3 Extensions handled

| Extension | Client | Server |
|-----------|--------|--------|
| server_name (0) | send if host set SNI | parse; select credential set |
| max_fragment_length (1) | MAY send | MAY honor |
| status_request (5) | send if `TLS_OCSP_STAPLE` | send stapled response if host provisioned one |
| supported_groups (10), signature_algorithms (13), signature_algorithms_cert (50) | send | parse |
| application_layer_protocol_negotiation (16) | send host list | select |
| record_size_limit (28) | send | honor |
| pre_shared_key (41), psk_key_exchange_modes (45) | per §7 | per §7 |
| early_data (42) | never sent (EN-TLS-070) | rejected (EN-TLS-175) |
| supported_versions (43), cookie (44), key_share (51) | send | parse |
| certificate_authorities (47) | — | MAY send in CertificateRequest |
| extended_master_secret (23), renegotiation_info (0xFF01) | never sent | ignored in ClientHello (EN-TLS-055), unsolicited in server messages (EN-TLS-055) |

- **EN-TLS-055** [MUST] The engine MUST ignore unknown extensions in ClientHello (server) and MUST abort with `unsupported_extension` on unsolicited extensions in server messages (client).
- **EN-TLS-056** [MUST] As client the engine MUST include GREASE values (RFC 8701) unless `TLS_GREASE` is disabled; as server it MUST tolerate them.

## 7. Key schedule and session resumption

### 7.1 Key schedule

The RFC 8446 §7.1 key schedule (HKDF-Extract / Derive-Secret / HKDF-Expand-Label) is executed via
IF-09 (Section 15.3). Every secret is a KEY handle of class `EPHEMERAL_SECRET` (SEC Section 6.1) held in KEY and moved to CRY only over IF-11 (IFC OI-IFC-08 resolved).

```mermaid
flowchart TD
  PSK[PSK or 0] --> ES[Early Secret]
  ES --> BE[binder_key]
  ES -->|Derive-Secret derived| HS[Handshake Secret]
  ECDHE[ECDHE or hybrid shared secret] --> HS
  HS --> CHTS[c_hs_traffic / s_hs_traffic]
  HS -->|derived| MS[Master Secret]
  MS --> CATS[c_ap_traffic / s_ap_traffic]
  MS --> EMS[exporter_master]
  MS --> RMS[resumption_master -> ticket PSK]
```

- **EN-TLS-060** [MUST] All TLS secrets (ECDHE shared secret, early/handshake/master secrets, traffic secrets, traffic keys/IVs, resumption and exporter secrets, PSKs) MUST reside only in KEY ephemeral slots or CRY-internal storage and MUST NOT be readable by the host, the host interface, or any debug/telemetry path.
- **EN-TLS-061** [MUST] Each secret MUST be zeroized as soon as the RFC 8446 schedule no longer needs it (e.g., handshake secrets after both Finished; application traffic secret N after KeyUpdate to N+1), and all session secrets MUST be zeroized on session close or error.
- **EN-TLS-062** [MUST] Key logging (SSLKEYLOGFILE-style) and any other export of TLS secrets MUST NOT exist in production firmware; it MAY exist only in test mode (lifecycle TEST with the runtime test-mode enable active, SEC Section 9.3), MUST be reported in MGT telemetry when active, and MUST be impossible in every other lifecycle state. *Ref:* SEC EN-SEC-140..149, EN-SEC-200; amended in v0.2.
- **EN-TLS-205** [MAY] The engine MAY offer `TLS_EXPORT_KEYING_MATERIAL` (REG `TLS_EXPORTER`) returning derived bytes to the host (RFC 8446 §7.5 / RFC 5705); this is the sole controlled exception to EN-TLS-060 and outputs only exporter-derived values, never secrets themselves.

### 7.2 Resumption (PSK)

- **EN-TLS-063** [MUST] The engine MUST support resumption via NewSessionTicket in both roles, with psk_dhe_ke as the default and only enabled-by-default mode; psk_ke MUST be selectable only by explicit host option `TLS_PSK_MODES`.
- **EN-TLS-064** [MUST] As server, tickets MUST be self-encrypted with a Session Ticket Encryption Key (STEK) held in KEY (non-exportable, AES-256-GCM), and the STEK MUST rotate at least every `TLS_STEK_ROTATE_S` (default 86400 s) with one previous STEK retained for decrypt only.
- **EN-TLS-065** [MUST] Ticket lifetime MUST NOT exceed 7 days (604800 s) and defaults to 7200 s; the engine MUST reject tickets past lifetime or with obfuscated_ticket_age skew > 10 s.
- **EN-TLS-066** [MUST] As client, cached tickets MUST be bound to (SNI, ALPN set, credential set, trust store ID) and MUST NOT be offered to a different server identity; the cache MUST be RAM-only unless the host enables persistence, in which case cached PSKs MUST be wrapped by a KEY key before leaving secure RAM.
- **EN-TLS-067** [MUST] PSK binders MUST be verified (server) before any use of the PSK, using constant-time comparison.
- **EN-TLS-068** [MUST] The server MUST re-validate on resumption that the ticket's original peer authentication (client cert, if any) still satisfies the current socket's verify policy.
- External PSKs (host-provisioned, RFC 8446 §2.2 / RFC 9258 importer) are OPTIONAL; if supported they are provisioned via `CRED_IMPORT_PSK` (§12) into KEY and are non-exportable.
- Client ticket cache: `TLS_TICKET_CACHE_ENTRIES` (Section 16.1; 16 at the default `N_TLS_SESSIONS` = 4); the server sends 1 ticket after a full handshake (`TLS_NUM_TICKETS`, 0–4).

## 8. 0-RTT (early data): not in v1

0-RTT is not part of v1 (ARCH Architect default; Section 3.5 row 8). The feature tag `FEAT_EARLY_DATA` is reserved for a later version, which would add a device-wide anti-replay strike register, a staging buffer for early plaintext, and API flags, under new requirement IDs.

- **EN-TLS-070** [MUST] The engine MUST NOT implement or enable 0-RTT in v1: as client it MUST NOT send an early_data extension or early application data, and as server it MUST NOT include `early_data` in any NewSessionTicket (`max_early_data_size` absent). *Ref:* amended in v0.2 (v0.1: disabled by default, opt-in).
- **EN-TLS-071** [DELETED] 0-RTT client opt-in (`TLS_EARLY_DATA`, `MSG_TLS_EARLY`) is not in v1 (see EN-TLS-070). Original text is preserved in the v0.1 draft in git history.
- **EN-TLS-072** [DELETED] Server-side 0-RTT acceptance and the device-wide anti-replay store are not in v1 (see EN-TLS-070).
- **EN-TLS-073** [DELETED] Flagging early data to the server host and `TLS_MAX_EARLY_DATA` are not in v1 (see EN-TLS-070).
- **EN-TLS-074** [DELETED] The TLS 1.2 and ticket-binding rules for 0-RTT are not needed while 0-RTT is absent (see EN-TLS-070).
- **EN-TLS-175** [MUST] As server, a ClientHello that carries an `early_data` extension MUST cause an `unexpected_message` alert and session termination (no ticket the device issued permits early data), and as client an `early_data` extension in EncryptedExtensions MUST cause an `unsupported_extension` alert. *Ref:* RFC 8446 §4.2.10. *Verify:* BoGo early-data negative cases.
- Consequences: the early-data options (`TLS_EARLY_DATA`, `TLS_EARLY_STATUS`), the `MSG_TLS_EARLY` flag, `flags.EARLY` on IF-08 `data_rx`, the early-data TLV in IF-07 `open` and REG `CAP0.EARLY_DATA` are reserved and read 0 or return `ST_UNSUPP` in v1 (OI-TLS-18).

## 9. SNI and ALPN

- **EN-TLS-080** [MUST] As client, if the host sets `TLS_SNI` the engine MUST send it in server_name, and MUST use it (unless `TLS_VERIFY_NAME` overrides) as the reference identity for certificate name checks. IP literals MUST NOT be sent in SNI (RFC 6066).
- **EN-TLS-081** [MUST] As server, the engine MUST select the credential set whose SNI pattern list matches the received server_name (exact, then single-label left-most wildcard), falling back to the socket's default credential set; if `TLS_SNI_STRICT` is set and nothing matches, it MUST abort with `unrecognized_name`.
- **EN-TLS-082** [MUST] As client, the engine MUST abort with `no_application_protocol`-semantics error `EN_TLS_ERR_ALPN` if the server selects an ALPN value not in the offered list.
- **EN-TLS-083** [MUST] As server, if the client offers ALPN and the socket has an ALPN list with no overlap, the engine MUST send `no_application_protocol`; if the socket has no ALPN list, the extension is ignored.
- Selected ALPN is readable via `TLS_GET_ALPN` after handshake. ALPN list: up to 8 protocols, each 1–255 bytes, total ≤ 256 bytes.
- ECH (Encrypted Client Hello) is not in v1 (OI-TLS-07).

## 10. Certificate validation

### 10.1 Path validation

- **EN-TLS-090** [MUST] The engine MUST validate peer certificate chains per RFC 5280 §6 against the trust store bound to the socket (`TLS_TRUST_ID`), including signature, validity period, basicConstraints (cA, pathLen), keyUsage, extendedKeyUsage (serverAuth for servers, clientAuth for clients when present), and name constraints (permitted/excluded dNSName and iPAddress).
- **EN-TLS-091** [MUST] The engine MUST reject any certificate with an unrecognized critical extension.
- **EN-TLS-092** [MUST] Maximum chain depth (excluding trust anchor) MUST be enforced: default 4, configurable 1–8 (`TLS_VERIFY_DEPTH`).
- **EN-TLS-093** [MUST] The engine MUST support DER-encoded X.509v3 certificates up to `TLS_MAX_CERT_LEN` (default 4096 bytes each) and MUST reject malformed DER (non-minimal lengths, trailing data) rather than attempt to repair it.
- **EN-TLS-094** [MUST] The engine MUST perform server identity checking per RFC 6125 / RFC 9525: match the reference identity against subjectAltName dNSName (left-most label wildcard only) or iPAddress; CN fallback MUST NOT be used.
- Path building: the engine uses the order sent by the peer, then tries the trust store for an issuer match by subject + AKI/SKI. Intermediates are not fetched (no AIA chasing).
- Trust anchors are stored as certificates or as (subject, SPKI) pairs; anchor validity dates are not enforced (OI-TLS-06 asks whether to make this configurable).
- Pinning: optional per-socket SPKI SHA-256 pin set (`TLS_PIN_SPKI`, up to 4 pins); when set, at least one cert in the validated chain must match.

### 10.2 Verify modes

| `TLS_VERIFY_MODE` | Client role | Server role |
|---|---|---|
| 0 NONE | No peer validation (allowed only if MGT policy `ALLOW_INSECURE`=1; telemetry flagged) | Do not request client cert |
| 1 OPTIONAL | — (treated as REQUIRED) | Request; validate if sent; proceed if empty |
| 2 REQUIRED (default client) | Validate; fail on any error | Request; fail if absent or invalid |

- **EN-TLS-095** [MUST] The default verify mode for client sockets MUST be REQUIRED; mode NONE MUST be refused with `EN_TLS_ERR_POLICY` unless device-wide MGT policy `ALLOW_INSECURE` is set.

### 10.3 Time source

Trusted time comes from IF-17 `utc_now` (`utc_s`, `trusted`, `source`). The baseline source is the host through REG `TIME_SET` -> MGT -> IF-17 `utc_set` (Project Lead ruling, ARCH OI-ARCH-15). On-device SNTP and Roughtime are MAY (SEC Section 5.6). The security properties of every source (privilege, monotonic floor, unset behavior) are SEC requirements EN-SEC-150 to EN-SEC-159; TLS depends on them and adds the rules below. Which sources a product enables is a product choice; TLS code does not change with the source.

- **EN-TLS-096** [MUST] Validity checks (certificates, OCSP `thisUpdate`/`nextUpdate`, CRL `nextUpdate`) MUST use `utc_now` with `trusted` = true. If trusted time is not available the engine MUST apply `TLS_TIME_POLICY`: `STRICT` (default: fail with `EN_TLS_ERR_NO_TIME`), `BUILD_TIME_FLOOR` (use now = the floor reported by `utc_now`, which SEC defines as the firmware build time or the last-known-good time, whichever is later; `notBefore` is checked against it, `notAfter` is not checked; telemetry flags every such session), or `IGNORE` (only when `ALLOW_INSECURE` is set). *Ref:* SEC EN-SEC-028, EN-SEC-150..155.
- **EN-TLS-184** [MUST] Ticket age, ticket lifetime, STEK rotation and handshake timeouts MUST be computed from the monotonic IF-17 `now()`, never from UTC, so that a time change cannot extend a ticket's life or shorten a timeout.
- **EN-TLS-185** [MUST] TLS MUST NOT set, step or slew device time from any data supplied by a peer (no use of ServerHello.random time, ticket timestamps, certificate dates, HTTP `Date`), and MUST NOT call `utc_set`.
- **EN-TLS-186** [MUST] A time change MUST NOT affect sessions already past the Certificate check; it applies to new handshakes only.

### 10.4 Revocation

- **EN-TLS-097** [MUST] As client, when `TLS_OCSP_STAPLE`=REQUIRE the engine MUST request status_request and MUST fail if no valid stapled OCSP response (RFC 6960, signed by the issuer or an authorized responder, within thisUpdate/nextUpdate) is received for the leaf.
- Default stapling policy is `PREFER` (request; validate if present; proceed if absent).
- **EN-TLS-206** [MAY] The host MAY load DER CRLs into a trust store (REG `CRED_BEGIN` kind 3); the engine checks leaf and intermediates against loaded CRLs of the same issuer. The device does not fetch CRLs or perform live OCSP queries in v1.
- **EN-TLS-207** [MAY] As server, the host MAY provision a stapled OCSP response per credential set (REG `CRED_BEGIN` kind 4), refreshed by the host.

### 10.5 Peer certificate reporting

- After handshake, the host can read the peer leaf certificate (DER), its SHA-256 fingerprint, the validated chain depth, and a verification-result bitmask (`TLS_GET_PEER_CERT`, `TLS_GET_VERIFY_RESULT`). These are public data and are exportable.

## 11. Client authentication / mutual TLS

- **EN-TLS-100** [MUST] As server, when verify mode is OPTIONAL or REQUIRED the engine MUST send CertificateRequest with signature_algorithms and MAY send certificate_authorities from the trust store.
- **EN-TLS-101** [MUST] As client, on CertificateRequest the engine MUST select the socket credential set whose key type satisfies the requested signature algorithms; if none matches it MUST send an empty Certificate (and the server decides).
- **EN-TLS-102** [MUST] Client-certificate private-key operations (CertificateVerify) MUST be performed inside SEC using a KEY key handle; the private key MUST NOT leave KEY.
- **EN-TLS-103** [MUST] Post-handshake client authentication (RFC 8446 §4.6.2) MUST NOT be offered or accepted in v1 (the client MUST NOT send post_handshake_auth; the server MUST NOT send post-handshake CertificateRequest).

## 12. Credential provisioning (host → device)

Credentials are organized as:

- **Credential set** (`CRED_ID`, 1–N): one private-key handle (KEY) + leaf cert + optional intermediates + optional SNI pattern list + optional OCSP staple.
- **Trust store** (`TRUST_ID`, 1–M): ordered list of trust anchors + optional CRLs.
- **External PSK** (`PSK_ID`): identity + KEY handle.

Command set: REG 40 Section 10.5 defines the host commands and the TLV payload (class `CRED` privilege, admin SQ and mailbox only, `ADMIN_LOCK`); MGT 42 executes them (IFC OI-IFC-04: REG encodes, MGT defines semantics); this section owns the credential **semantics** and the requirements. Objects are stored in KEY (private keys, trust anchors) and in a public-object area of KEY for certificates, CRLs and staples (OI-TLS-14, IF-10 has no object ops yet); TLS only reads them via IF-10.

| Our v0.1 name | REG 40 opcode (v0.1) | Executes via | Notes |
|---------------|----------------------|--------------|-------|
| `CRED_KEY_GENERATE` | `KEY_GENERATE` 0xC0 | IF-10 `key_generate` | key types per REG: 1 P-256, 2 P-384, 3 Ed25519, 4 RSA-2048, 5 RSA-3072; types 3-5 return `NOT_SUPPORTED` unless the feature is built (`FEAT_RSA_SIGN`; Ed25519 per OI-TLS-15). Private key never exported |
| `CRED_KEY_IMPORT_WRAPPED` | `KEY_IMPORT_WRAPPED` 0xC1 | IF-10 `key_import` | Wrapped blob per SEC Section 6.5; plaintext private-key import is not supported in SECURED |
| `CRED_CSR_CREATE` | `CSR_CREATE` 0xC3 | IF-09 `sign` with the key handle | Signed inside CRY |
| `CRED_SET_CREATE`, `CRED_SET_OCSP`, `TRUST_ADD_ANCHOR`, `CRED_IMPORT_CRL`, `CRED_IMPORT_PSK` | `CRED_BEGIN` 0xC4 / `CRED_WRITE` 0xC5 / `CRED_COMMIT` 0xC6 with kind 1 CRED_SET, 2 TRUST_ANCHOR, 3 CRL, 4 OCSP_STAPLE, 5 PSK | IF-10 | Committed atomically; failure leaves the old object |
| `CRED_SET_DELETE`, `TRUST_DELETE` | `CRED_DELETE` 0xC7, `KEY_DELETE` 0xC2 | IF-10 `key_destroy` and object delete | |
| `TRUST_STORE_CREATE` | `TRUST_STORE_CREATE` 0xC8 | IF-10 | |
| `CRED_LIST` | `CRED_LIST` 0xC9, `CRED_INFO` 0xCA | IF-10 | Public metadata only |
| (SEC) | `SEC_ZEROIZE_ALL` 0xCB | IF-10, IF-22 | SEC EN-SEC-041 |

- **EN-TLS-110** [MUST] The provisioning interface MUST NOT provide any command that returns private-key material, PSK material, or TLS secrets in plaintext or in a form unwrappable by the host.
- **EN-TLS-111** [MUST] `CRED_SET_CREATE` MUST fail with `EN_TLS_ERR_CRED_MISMATCH` if the leaf certificate's public key does not match the key handle's public key.
- **EN-TLS-112** [MUST] Credential and trust-store changes MUST NOT affect sessions already past ServerHello; they apply to new handshakes only.
- **EN-TLS-113** [MUST] Provisioning commands that modify credentials MUST be authorized per SEC §6.6 (host privilege level `CRED_ADMIN`) and logged to MGT audit events.
- Persistence: credential sets and trust stores marked persistent are stored in device flash, integrity-protected (and private keys wrapped) per SEC §6.4.
- The factory device identity (DevID, SEC §7) is pre-provisioned as `CRED_ID 0` (read-only; cannot be deleted by the host).

## 13. Host socket API controls and errors

Option names are illustrative. REG 40 carries them through `SOCK_SETOPT`/`SOCK_GETOPT` (0x47/0x48) and the socket-control opcodes `TLS_HANDSHAKE`, `TLS_INFO`, `TLS_SESSION_SAVE`/`TLS_SESSION_DELETE`, `TLS_KEY_UPDATE`, `TLS_PEER_CERT`, `TLS_EXPORTER`; numeric option ids are those of API 41 Section 6.6 (ids 1-28 follow this table; API also defines 29 TLS_GET_INFO, 30 TLS_GET_PEER_CERT, 31 TLS_GET_VERIFY_RESULT, 32 TLS_SESSION, 33 TLS_PSK_ID, 34 TLS_ERROR). `TLS_REQUIRE_PQ` (EN-TLS-212) is not yet in the API table (OI-TLS-26). `TLS_EARLY_DATA` and `TLS_EARLY_STATUS` stay reserved: set returns `ST_UNSUPP` (EN-TLS-070). The host errno mapping is API 41 Section 8.2 (OI-TLS-02 resolved). At `sess_create` the options become the IF-08 `TlsConfig` (Section 15.2).

| Option | Type | Dir | Default | Description |
|--------|------|-----|---------|-------------|
| `TLS_ENABLE` | u8 | set | 0 | Enable TLS on this socket (before connect/listen) |
| `TLS_MIN_VERSION` / `TLS_MAX_VERSION` | u16 | set/get | 0x0304 / 0x0304 | Fixed at TLS 1.3 (EN-TLS-216): other values return `ST_UNSUPP` |
| `TLS_CIPHERSUITES` | u16[] | set/get | 1301,1302,(1303) | Ordered |
| `TLS_GROUPS` | u16[] | set/get | 11EC,001D,0017,(0018) | Ordered; first is the initial key_share (hybrid), x25519 share also sent (EN-TLS-017) |
| `TLS_REQUIRE_PQ` | u8 | set | 0 | Fail unless X25519MLKEM768 is negotiated (EN-TLS-212) |
| `TLS_SIGALGS` | u16[] | set/get | per §3.4 | |
| `TLS_CRED_ID` | u32[] | set | none (server: required) | Up to 4 credential sets; server picks via SNI |
| `TLS_TRUST_ID` | u32 | set | 0 = device default store | |
| `TLS_VERIFY_MODE` | u8 | set | client 2 / server 0 | §10.2 |
| `TLS_VERIFY_DEPTH` | u8 | set | 4 | |
| `TLS_SNI` | string ≤255 | set | none | Client |
| `TLS_VERIFY_NAME` | string ≤255 | set | = SNI | Reference identity override (incl. IP) |
| `TLS_SNI_STRICT` | u8 | set | 0 | Server |
| `TLS_ALPN` | bytes ≤256 (wire format) | set | none | |
| `TLS_GET_ALPN` | bytes | get | | After handshake |
| `TLS_PIN_SPKI` | 32-byte[] ≤4 | set | none | |
| `TLS_OCSP_STAPLE` | u8 | set | 1 PREFER | 0 OFF, 1 PREFER, 2 REQUIRE |
| `TLS_TIME_POLICY` | u8 | set | STRICT | §10.3 |
| `TLS_SESSION_TICKETS` | u8 | set | 1 | Enable resumption |
| `TLS_NUM_TICKETS` | u8 | set | 1 | Server |
| `TLS_PSK_MODES` | u8 | set | psk_dhe_ke | |
| `TLS_EARLY_DATA`, `TLS_EARLY_STATUS` | - | - | - | Reserved, not in v1 (EN-TLS-070): set returns `ST_UNSUPP` |
| `TLS_HS_TIMEOUT_MS` | u32 | set | 10000 | |
| `TLS_RECORD_LIMIT` | u16 | set | 16384 | record_size_limit / MFL |
| `TLS_PAD_POLICY` | u8 | set | 0 | |
| `TLS_ACCEPT_EARLY` | u8 | set | 0 | Server: surface accepted socket before handshake completes |
| `TLS_HANDSHAKE` | — | action | | Explicit handshake start (when `TLS_AUTO_HS`=0) |
| `TLS_AUTO_HS` | u8 | set | 1 | Start handshake automatically |
| `TLS_KEY_UPDATE` | u8 | action | | Request KeyUpdate (1 = request peer update) |
| `TLS_GET_INFO` | struct | get | | version, suite, group, sigalg, resumed, early status, ALPN, peer-cert fingerprint |
| `TLS_GET_PEER_CERT` | bytes | get | | DER, index 0..depth |
| `TLS_GET_VERIFY_RESULT` | u32 bitmask | get | | §13.2 |
| `TLS_EXPORT_KEYING_MATERIAL` | {label, context, len≤64} → bytes | get | | Optional |
| `TLS_SESSION` | EnSession | set/get | none | Resume with a host-held SESSION (API id 32; SCE EN-SCE-035) |
| `TLS_PSK_ID` | u32 | set/get | none | External PSK object (API id 33) |
| `TLS_ERROR` | u32 | get | | `[7:0]` TLS code, `[15:8]` alert (API id 34) |

Send/recv flags: none in v1 (`MSG_TLS_EARLY` reserved, EN-TLS-070).

Socket shutdown semantics: `shutdown(SHUT_WR)` sends close_notify; `close()` sends close_notify then TCP FIN.

- **EN-TLS-120** [MUST] All TLS options except `TLS_KEY_UPDATE`, gets, and `TLS_HANDSHAKE` MUST be rejected with `EN_TLS_ERR_STATE` once the handshake has started.
- **EN-TLS-121** [MUST] A peer's close_notify MUST be reported to the host as orderly EOF (recv returns 0); a TCP FIN without close_notify MUST be reported as `EN_TLS_ERR_TRUNCATED` (not EOF).
- **EN-TLS-122** [MUST] Every handshake or record failure MUST be reported to the host with a TLS error code (§13.1) plus, when applicable, the alert description sent or received.

### 13.1 Error codes

REG 40 Section 11.1 surfaces these codes as 0x0400 + code (0x10 is reported as `CRED_KEY_MISMATCH`, REG OI-REG-15). API 41 Section 8.2 is the single mapping to `EnErr` (`EN_ETLS` plus `EnDetail`; a few codes map to `EN_ETIMEDOUT`, `EN_ENOBUFS`, `EN_EIO` or `EN_EPERM`). IF-08 carries them as owner-range `Status` 128 + code (Section 15.2).

| Code | Name | Meaning | Typical alert | IFC `Status` class |
|------|------|---------|---------------|---|
| 0x00 | EN_TLS_OK | | | ST_OK |
| 0x01 | EN_TLS_ERR_CONFIG | invalid or inconsistent option | (none, local) | ST_INVAL |
| 0x02 | EN_TLS_ERR_STATE | option/operation not valid in state | none | ST_INVAL |
| 0x03 | EN_TLS_ERR_TIMEOUT | handshake timeout | none (TCP RST/close) | ST_TIMEOUT |
| 0x04 | EN_TLS_ERR_PEER_ALERT | fatal alert received (detail = alert) | — | ST_PROTO |
| 0x05 | EN_TLS_ERR_PROTOCOL | decode/state violation | decode_error / unexpected_message / illegal_parameter | ST_PROTO |
| 0x06 | EN_TLS_ERR_NEGOTIATION | no common version/suite/group/sigalg | handshake_failure / protocol_version / insufficient_security | ST_UNSUPP |
| 0x07 | EN_TLS_ERR_CERT_VERIFY | peer chain invalid (detail = verify bitmask) | bad_certificate / unknown_ca / certificate_expired / certificate_revoked / unsupported_certificate | ST_AUTH_FAIL |
| 0x08 | EN_TLS_ERR_NAME_MISMATCH | peer identity mismatch | bad_certificate | ST_AUTH_FAIL |
| 0x09 | EN_TLS_ERR_NO_TIME | no trusted time under STRICT | internal_error (EN-TLS-131) | ST_AUTH_FAIL |
| 0x0A | EN_TLS_ERR_BAD_MAC | record authentication failure | bad_record_mac | ST_INTEGRITY |
| 0x0B | EN_TLS_ERR_ALPN | ALPN mismatch | no_application_protocol | ST_PROTO |
| 0x0C | EN_TLS_ERR_RESOURCE | out of sessions/memory/handshake buffer | internal_error | ST_NO_BUF |
| 0x0D | EN_TLS_ERR_CRYPTO | CRY/KEY failure (e.g., self-test fail, key handle invalid) | internal_error | ST_HW_ERR |
| 0x0E | EN_TLS_ERR_TRUNCATED | TCP closed without close_notify | — | ST_PROTO |
| 0x0F | EN_TLS_ERR_POLICY | operation forbidden by device policy | — | ST_PERM |
| 0x10 | EN_TLS_ERR_CRED_MISMATCH | cert/key mismatch in provisioning | — | ST_INVAL |
| 0x11 | EN_TLS_ERR_NO_CRED | no credential set for role/SNI | unrecognized_name / handshake_failure | ST_AUTH_FAIL |
| 0x12 | EN_TLS_ERR_OCSP | required OCSP staple missing/invalid | bad_certificate_status_response | ST_AUTH_FAIL |

### 13.2 Verify-result bitmask (u32, LSB = bit 0)

| Bit | Meaning |
|-----|---------|
| 0 | signature invalid |
| 1 | not yet valid |
| 2 | expired |
| 3 | unknown issuer / no path to anchor |
| 4 | basicConstraints / pathLen violation |
| 5 | keyUsage / EKU violation |
| 6 | name constraints violation |
| 7 | name mismatch |
| 8 | revoked (CRL or OCSP) |
| 9 | OCSP staple required but missing/invalid |
| 10 | unsupported algorithm / key size |
| 11 | unknown critical extension |
| 12 | depth exceeded |
| 13 | pin mismatch |
| 14 | malformed encoding |
| 15 | no trusted time |
| 16–31 | reserved, 0 |

## 14. Alerts

- **EN-TLS-130** [MUST] The engine MUST send the most specific alert in RFC 8446 §6.2 for the detected condition, as mapped in §13.1, then close the TCP connection; in TLS 1.3 all error alerts are fatal.
- **EN-TLS-131** [MUST] Alerts MUST NOT disclose additional information (no free text); for time-source failures and local resource failures the engine MUST send `internal_error`.
- **EN-TLS-132** [MUST] The engine MUST treat any received alert other than close_notify and user_canceled as fatal in TLS 1.3; user_canceled MUST be followed by close_notify handling.
- **EN-TLS-133** [DELETED] TLS 1.2 warning-alert rate limiting is removed with TLS 1.2 (Scott, 2026-12-04); the ID is not reused. (TLS 1.3 permits only close_notify and user_canceled as warnings, EN-TLS-130.)

## 15. Interfaces to other blocks

TLS provides IF-08 and consumes IF-07, IF-09, IF-10, IF-12, IF-16, IF-17, IF-18, IF-19, IF-20, IF-21. Interface contracts are owned by the IFC (01); TLS states below how it uses them and what it needs added (open issues OI-TLS-12 to OI-TLS-20).

| IF | Name | TLS role | Peer block | Subsection |
|----|------|----------|------------|------------|
| IF-07 | xpt_svc | consumer (`owner = TLS`) | XPT | 15.1 |
| IF-08 | tls_svc | provider | SCE | 15.2 |
| IF-09 | cry_job | consumer | CRY | 15.3 |
| IF-10 | key_svc | consumer | KEY | 15.3 |
| IF-12 | rng | consumer | CRY | 15.3 |
| IF-16 | buf | consumer (pools TLS_REC, TX, CTRL) | PBM | 15.3 |
| IF-17 | tmr | consumer (`arm`, `cancel`, `now`, `utc_now`) | PLT | 10.3, 15.4 |
| IF-18, IF-19, IF-20 | cfg, evt, trace | counters, events, trace taps | MGT | 15.4 |
| IF-21 | crp | reset/quiesce participant | PLT | 15.4 |

### 15.1 IF-07 xpt_svc (TLS as `owner = TLS`)

Pull model on IF-07 and push model on IF-08 are confirmed (IFC OI-IFC-05 RESOLVED; closed on the TLS side as OI-TLS-01). The v0.1 names map as in IFC Section 4.2 (`tcp_tx_data` = `send`, `tcp_rx_data` = `DATA_AVAILABLE` + `recv`, `tcp_rx_credit` = `recv_done`, `tcp_tx_space` = `SEND_SPACE`, `tcp_established`/`tcp_rx_fin`/`tcp_reset` = `CONNECTED`/`PEER_FIN`/`RESET`, `tcp_shutdown_wr` = `shutdown(WR)`, `tcp_abort` = `abort`, `tcp_set_nodelay` = `setopt(NODELAY)`).

**Receive accounting (ARCH 00 Section 7.2, TCP EN-TCP-022).** TLS assembles every ciphertext record in its own TLS_REC RX record buffer (16,645 B, one per session) and posts `recv_done` for bytes as they are moved there (the cells change pool from SOCK to TLS_REC, no copy, OI-TLS-17). The RX record buffer is freed only when the record's plaintext has been accepted by SCE under IF-08 credit. While it is occupied TLS does not call `recv`, the connection's XPT receive buffer fills, and the advertised window reaches zero, so buffering stays within the SOCK cap plus one TLS record (ARCH EN-ARCH-010). A record can always complete because TLS pulls whatever bytes are available (partial pulls) into the record buffer; XPT never needs to hold a whole record.

Record receive state machine (per session, in order):

| State | Event | Action | Next |
|-------|-------|--------|------|
| R_IDLE | `DATA_AVAILABLE` and the RX record buffer is free | `recv(c, up to 5 - held)`; `recv_done` for those bytes; once 5 bytes are held check type, version, length (EN-TLS-040, EN-TLS-174) | R_BODY (header valid) or ERROR |
| R_IDLE | RX record buffer occupied | do not call `recv` | R_IDLE |
| R_BODY | `DATA_AVAILABLE` | `recv(c, min(available, remaining))`, append to the RX record buffer (IF-16 `chain_append`, no copy); `recv_done` for those bytes | R_BODY until `length` bytes are held, then R_OPEN |
| R_BODY | `PEER_FIN` / `FIN_REACHED` | `EN_TLS_ERR_TRUNCATED` (EN-TLS-121) | ERROR |
| R_OPEN | submit IF-09 `aead_open` (in place, EN-SEC-132) | | R_WAIT_CRY |
| R_WAIT_CRY | `ST_OK` | strip inner type and padding | R_DELIVER (application data) or slow path (other types) |
| R_WAIT_CRY | `ST_INTEGRITY` | `bad_record_mac`, abort (EN-TLS-043) | ERROR |
| R_DELIVER | SCE credit at least the plaintext length | IF-08 `data_rx`; free the RX record buffer | R_IDLE |
| R_DELIVER | no credit | hold the RX record buffer (XPT back-pressure follows) | R_DELIVER |

- **EN-TLS-140** [MUST] The engine MUST NOT pull ciphertext from XPT beyond the free space of the session's TLS_REC RX record buffer, MUST post `recv_done` for the bytes it has moved into that buffer, and MUST keep the buffer occupied until the record's plaintext has been accepted by SCE under IF-08 credit (application data) or the record has been fully processed or discarded (other types), so that receive back-pressure reaches the peer's window as zero when the host is not reading. *Ref:* TCP EN-TCP-022; ARCH EN-ARCH-010; amended in v0.2 for the pull model.
- **EN-TLS-141** [MUST] The engine MUST support ciphertext arriving in arbitrary fragmentation (records split across or coalesced within XPT chains); chain boundaries carry no meaning (TCP EN-TCP-006).
- **EN-TLS-174** [MUST] The engine MUST read and validate the 5-byte record header (content type, legacy version, length against EN-TLS-040 limits) as soon as the 5 header bytes are held and before pulling any body byte, so that an invalid length aborts the session without buffering a body.
- **EN-TLS-173** [SHOULD] If IF-07 offers receive and send low-water options (`setopt`), TLS SHOULD set the receive low-water mark to the bytes still missing from the current record and the send low-water mark to the wire length of the next record, so that it is woken once per record. Not available in IF-07 v0.1 (OI-TLS-12).
- **EN-TLS-177** [MUST] The engine MUST NOT seal a record unless XPT has accepted, or has reported free send space of at least, that record's wire length, and MUST hold at most one sealed record ahead of XPT acceptance per session; if `send` accepts only part of a record the engine MUST keep the tail in order and MUST NOT reseal it or reuse its sequence number.
- **EN-TLS-178** [MUST] On `RESET`, `CLOSED`, `ERROR` or an op completed with `ST_ABORTED`, the engine MUST free every BufChain it holds for that connection (pulled-unreleased ciphertext, staged plaintext, unsent records), destroy all session key handles through IF-10, release the TLS_REC reservation only after the XPT connection is gone, and report the cause to SCE with `sess_event`. *Ref:* TCP EN-TCP-012; IFC EN-IFC-021.
- **EN-TLS-179** [MUST] After a fatal local error the engine MUST queue the alert through IF-07 `send` using a CTRL-pool buffer (ARCH EN-ARCH-009), then `shutdown(WR)`; if the alert is not accepted within `TLS_ALERT_TIMEOUT_MS` (default 1000) it MUST `abort` the connection.
- **EN-TLS-180** [SHOULD] The engine SHOULD set PUSH on the last `send` of every handshake flight and of every record that ends a host write (TCP EN-TCP-013); TLS-owned connections default to NODELAY.
- **EN-TLS-181** [MUST] A BufChain received from XPT or CRY with `flags.err` set (poisoned) MUST NOT be delivered to SCE or opened; the session MUST be aborted with `internal_error` and the event reported on IF-19 (IFC EN-IFC-013).
- **EN-TLS-182** [MUST] The engine MUST NOT deliver more plaintext to SCE than the credit granted by IF-08 `rx_credit` (per session, in plaintext bytes) and MUST NOT deliver any plaintext of a record before that record is authenticated (EN-TLS-044).
- **EN-TLS-183** [MUST] The engine MUST handle `ST_AGAIN` and `ST_NO_BUF` from IF-07 and IF-16 as flow control, not as errors, and retry on the corresponding credit event.
- **EN-TLS-187** [MUST] The IF-07 data operations used on the record path (`recv`, `recv_done`, `send`) MUST be bound to the RTL fast path (IFC IF-07 binding: HW_STREAM or RING), not to per-record firmware messages. *Ref:* ARCH EN-ARCH-004. (OI-TLS-16)

### 15.2 IF-08 tls_svc (TLS provides)

IF-08 v0.2 is adopted in IFC 01 v0.11 (`resume_ref`, `psk_id`, `tcp_opts`, `export_keying_material`, `peer_cert`, `sess_event.tls_code`/`alert`, and `abort`; OI-TLS-13 resolved). TLS owns the field layouts of IF-08 (IFC EN-IFC-003). `SessId` is the IFC handle type; the socket-to-session mapping is in SCE.

```
type TlsConfig struct {
  u8   role;             // 0 client, 1 server template (listener)
  u8   flags;            // bit0 AUTO_HS, bit1 ACCEPT_EARLY, bit2 SESSION_TICKETS, bit3 SNI_STRICT, bit4 GREASE,
                         // bit5 REQUIRE_PQ, bits7:6 rsvd = 0   (bit for early data is reserved, EN-TLS-070)
  u16  min_version;      // 0x0304 or 0 (default); any other value is ST_UNSUPP (EN-TLS-216)
  u16  max_version;      // 0x0304 or 0
  u8   n_suites;   u16 suites[8];
  u8   n_groups;   u16 groups[8];
  u8   n_sigalgs;  u16 sigalgs[16];
  u8   verify_mode;      // 0 NONE, 1 OPTIONAL, 2 REQUIRED
  u8   verify_depth;     // 1..8
  u8   ocsp_policy;      // 0 OFF, 1 PREFER, 2 REQUIRE
  u8   time_policy;      // 0 STRICT, 1 BUILD_TIME_FLOOR, 2 IGNORE
  u8   psk_modes;        // bit0 psk_dhe_ke, bit1 psk_ke
  u8   num_tickets;      // 0..4 (server)
  u8   pad_policy;       // 0 none, 1 block-256, 2 max
  u8   rsvd;
  u16  record_limit;     // record_size_limit offered, 64..16385 (0 = 16384)
  u32  hs_timeout_ms;
  u16  trust_id;         // 0 = device default store
  u8   n_cred;     u16 cred_id[4];      // credential sets (object ids, KEY); server picks by SNI
  u8   n_pin;      opaque<32> pin_spki[4];
  u8   sni_len;    opaque<255> sni;
  u8   vname_len;  opaque<255> verify_name;
  u16  alpn_len;   opaque<256> alpn;    // ALPN wire format
  u32  resume_ref;       // 0 none; host SESSION handle / ticket reference (SCE OI-SCE-07)
  u16  psk_id;           // 0 none; external PSK object id (API TLS_PSK_ID)
  opaque tcp_opts;       // TCP option block passed through to IF-07 open (SCE OI-SCE-03); layout owned by XPT
}
type PeerInfo struct {
  u16 version; u16 suite; u16 group; u16 sigalg;
  u8  flags;            // bit0 resumed, bit1 peer_authenticated (mTLS), bit2 pq_hybrid, bits7:3 rsvd
  u8  alpn_len;  opaque<255> alpn;
  u32 verify_result;    // Section 13.2 bitmask
  u8  chain_depth;
  opaque<32> leaf_sha256;
}
type SessInfo struct { PeerInfo p; u64 records_tx; u64 records_rx; u32 keyupdates_tx; u32 keyupdates_rx; }
type SessEvt enum u8 { HANDSHAKE_DONE = 0, ALERT_RX = 1, ALERT_TX = 2, CLOSED = 3, TICKET = 4, KEYUPDATE = 5, ERROR = 6 }
// SessEvt carries u8 tls_code (Section 13.1) and u8 alert (SCE OI-SCE-06). EN-TLS-188.
op export_keying_material(SessId s, opaque<255> label, opaque context, u8 len /*<=64*/) -> (Status, opaque out);  // SCE OI-SCE-04
op peer_cert(SessId s, u8 index) -> (Status, opaque der);
```

Status mapping: IF-08 returns the IFC `Status` classes of Section 13.1 and, in the owner range, `Status` = 128 + `EN_TLS_ERR` code (0x01..0x12 gives 129..146) so that the exact TLS error reaches SCE and REG (REG 40 maps 0x0400 + code).

- **EN-TLS-188** [MUST] Every IF-08 failure MUST carry the owner-range `Status` 128 + `EN_TLS_ERR` code (Section 13.1) and, for alerts, the alert description in `sess_event.alert`.
- **EN-TLS-189** [MUST] IF-08 `sess_create` MUST validate the whole `TlsConfig` (list lengths, version/suite/group/sigalg consistency, ids exist, feature tags built, version fields) before allocating any resource and MUST fail with `ST_INVAL` (`EN_TLS_ERR_CONFIG`) or `ST_UNSUPP` for a feature that is not built (early-data request, a version other than TLS 1.3, ChaCha without `CAP_CHACHA`).

IF-08 gaps that remain (not edited in the IFC file): an `abort` op and ticket-lifetime control; `export_keying_material`, `peer_cert`, `resume_ref`, `tcp_opts` and `sess_event.tls_code`/`alert` are proposed above (OI-TLS-13, answers SCE OI-SCE-03, 04, 06, 07).

### 15.3 IF-09, IF-10, IF-12, IF-16 (TLS consumes)

| TLS function | IF operation | Key objects | Notes |
|--------------|--------------|-------------|-------|
| Record protect | IF-09 `aead_seal` / `aead_open`, bulk ring | traffic key handle (KEY) | nonce = IV XOR sequence built by the record layer (public); AAD = 5-byte header; chained cells, in place, EN-SEC-132/135 |
| Transcript | IF-09 `hash` (`init`/`update`/`clone`/`final`/`abort`) | none | clone for Finished and CertificateVerify |
| Key schedule | IF-09 `hkdf_extract`, `hkdf_expand` -> `KeyHandle` | EPHEMERAL_SECRET handles | derived secrets live in KEY, move to CRY only over IF-11 (IFC OI-IFC-08 resolved) |
| Finished, binders | IF-09 `hmac` -> public digest | finished_key handle (`DERIVE_PUBLIC` policy) | constant-time compare (EN-TLS-054, EN-TLS-067) |
| (EC)DHE | IF-09 `ecdh_keygen`, `ecdh_derive` | ephemeral private handle | x25519, P-256, P-384 |
| Hybrid group | IF-09 `kem_keygen`, `kem_encaps`, `kem_decaps`, `secret_concat` (proposed) | ML-KEM decapsulation key handle (2400 B), shared-secret handles | not in IF-09 v0.1 (OI-TLS-20); sizes exceed `opaque<133>` |
| Sign / verify | IF-09 `sign`, `verify` | credential key handle; peer public key | `verify` takes a digest (Ed25519 gap, OI-TLS-15) |
| Tickets, STEK | IF-09 AEAD with the STEK handle (SERVICE class) | STEK handle | rotation per EN-TLS-064 |
| Credentials, anchors | IF-10 `key_generate`, `key_import`, `key_destroy`, `key_persist`, `trust_set_get`, `trust_anchor_add/remove` | | credential-set objects: OI-TLS-14 |
| Randoms | IF-12 `get` (at most 64 B per request, one outstanding) | none | ClientHello.random, legacy_session_id, ticket nonces, GREASE selection; `ST_AGAIN` -> retry |
| Buffers | IF-16 `alloc` (TLS_REC for record buffers, TX for transient plaintext, CTRL for alerts), `ref`, `free`, `chain_append` | | |

- **EN-TLS-142** [MUST] The engine MUST access all key material only by KEY handle through IF-09/IF-10; it MUST NOT hold plaintext key bytes in general-purpose firmware RAM (none permitted in v1). *Ref:* ARCH EN-ARCH-013.
- **EN-TLS-143** [MUST] The engine MUST tolerate asynchronous IF-09 completion and MUST process records of one session in order.
- **EN-TLS-208** [SHOULD] Record AEAD SHOULD be performed by an inline CRY channel operating on PBM buffers without copies other than the AEAD output (ARCH EN-ARCH-006).

### 15.4 IF-17, IF-18, IF-19, IF-20, IF-21

**Time.** `utc_now` and `now` as in Section 10.3. `arm`/`cancel` for handshake timeout, alert timeout, coalescing flush, STEK rotation.

**Reset.** On IF-21 `quiesce_req` TLS completes outstanding IF-08/IF-07/IF-09 ops with `ST_ABORTED`, destroys all session keys and frees all buffers before `quiesce_ack` (IFC EN-IFC-021).

**Counters** (IF-18, u32, wrap, read-only, no secrets; gauges u16). The DFT-02 counter set for TLS:

| ID | Counter | ID | Counter |
|----|---------|----|---------|
| TC-01 | handshakes ok, client | TC-11 | records sent |
| TC-02 | handshakes ok, server | TC-12 | records received |
| TC-03 | handshakes failed, per `EN_TLS_ERR` code (array) | TC-13 | record authentication failures |
| TC-04 | resumptions | TC-14 | resource rejections (sessions, handshakes, accept deferrals) |
| TC-05 | hybrid (X25519MLKEM768) handshakes | TC-15 | handshake timeouts |
| TC-06 | classical-only handshakes | TC-16 | truncations (FIN without close_notify) |
| TC-07 | alerts sent, per description (array) | TC-17 | sessions active (gauge) |
| TC-08 | alerts received, per description (array) | TC-18 | handshakes active (gauge) |
| TC-09 | KeyUpdates sent | TC-19 | RX stalls (no SCE credit) |
| TC-10 | KeyUpdates received | TC-20 | TX stalls (no XPT space) |

**Events** (IF-19 `EvtRecord`, block = TLS, `code` below, `ctx` = session id):

| Code | Severity | Event |
|------|----------|-------|
| 0x0101 | WARN | insecure mode in use (verify NONE, time policy IGNORE or BUILD_TIME_FLOOR) |
| 0x0102 | WARN | trusted time unavailable for a handshake |
| 0x0103 | INFO | credential or trust-store change (audit; SEC audit log also records it) |
| 0x0104 | ERROR | CRY/KEY failure on a TLS request (`ST_HW_ERR`, `ST_PERM`) |
| 0x0105 | WARN | poisoned buffer received |
| 0x0106 | INFO | STEK rotated |
| 0x0107 | WARN | handshake or session capacity exhausted |
| 0x0108 | ERROR | IF-07/08/09 protocol violation (IFC EN-IFC-014) |

- **EN-TLS-195** [MUST] The engine MUST maintain the counters TC-01..TC-20 and emit the events above with the stated severities, and counters MUST NOT depend on or leak secret values. *Ref:* IFC EN-IFC-023; VER DFT-02, OI-VER-05.
- **EN-TLS-226** [MUST] TLS drop-reason codes on IF-18 / IF-19 MUST use the device-wide `DropCode` values of IFC 01 v0.11 Section 3.12: 0x1201 `TLS_REC_AFTER_FATAL` (a record discarded after a fatal alert), 0x1202 `TLS_REC_CLOSED` (a record for a closed or freed session), and 0x1203 `TLS_EARLY_DATA_REJECTED` (0-RTT data discarded). 0x1203 MUST read 0 in v1 because 0-RTT is not implemented (EN-TLS-070, EN-TLS-175).

### 15.5 Isolation from the L2 host packet path

Scope change (Project Lead, attributed to Scott, 2026-12-04): v1 adds an L2 packet path that lets a host OS use the device as an ordinary NIC alongside the device stack. ARCH 00 v0.11 and IFC 01 v0.11 activate `FEAT_L2PT` and IF-25 (block PSW). The security rules are in SEC Section 13.2.

- **EN-TLS-224** [MUST] TLS sessions and their XPT connections (`owner = TLS`) are device-stack flows: TLS MUST NOT accept ciphertext or any other input from the L2 host path, MUST NOT place plaintext, ciphertext, key handles or session state in any buffer or interface reachable by the L2 host path (TLS_REC, TX, SOCK and CTRL cells are never `PKT_RX` or `PKT_TX` cells, SEC EN-SEC-210), and every TLS-owned connection MUST be entered in the device-stack flow table before its first packet so that the classifier never steers its frames to the host path (SEC EN-SEC-211). *Ref:* SEC EN-SEC-210 to 215. *Verify:* T with the SEC EN-SEC-229 negative tests against live TLS sessions.

### 15.6 TLS snapshot record (answers MGT OI-MGT-03 and VER TF-MGT-03)

MGT 42 Table 5.4 id 8 is `TLS_SESSIONS`; this section is the owner of that record. `SNAPSHOT_GET` with P0 = 8 returns a tightly packed sequence of the following **64-byte** records, one per allocated session slot in increasing slot order (including FREE slots, so the total record count is `N_TLS_SESSIONS`). All multi-byte integer fields are little-endian, consistent with other host-visible MGT records. The record contains no key material, tickets, plaintext or ciphertext (EN-MGT-022, REG EN-REG-127).

| Offset | Size | Type | Field |
|--------|------|------|-------|
| 0 | 2 | u16 | Session slot (0 .. `N_TLS_SESSIONS` - 1) |
| 2 | 1 | u8 | State: 0 FREE, 1 HANDSHAKE, 2 OPEN, 3 CLOSING, 4 ERROR; other values reserved |
| 3 | 1 | u8 | Flags: bit 0 resumed, bit 1 server role, bit 2 peer presented a certificate, bit 3 negotiated a PQ hybrid group, bit 4 approved-mode session, bits 7:5 reserved and 0 |
| 4 | 2 | u16 | Negotiated version: 0x0304, or 0 if state is FREE or the handshake has not finished |
| 6 | 2 | u16 | Cipher suite (IANA), or 0 if none |
| 8 | 2 | u16 | Named group (IANA), or 0 if none |
| 10 | 2 | u16 | Signature algorithm (IANA), or 0 if none |
| 12 | 4 | u32 | Verify-result bitmask (Section 13.2), or 0 if not verified |
| 16 | 4 | u32 | Host socket handle (REG handle bits) or 0 if unattached |
| 20 | 8 | u64 | records_tx (TLS record-layer records sent) |
| 28 | 8 | u64 | records_rx |
| 36 | 2 | u16 | keyupdates_tx |
| 38 | 2 | u16 | keyupdates_rx |
| 40 | 2 | u16 | record_size_limit in effect (bytes), 0 if none negotiated |
| 42 | 1 | u8 | ALPN length in this record (0..16) |
| 43 | 1 | u8 | Reserved, 0 |
| 44 | 16 | bytes | ALPN protocol, zero-padded; truncated if longer than 16 (full value via TLS_GET_ALPN) |
| 60 | 4 | u32 | Reserved, 0 |

- **EN-TLS-225** [MUST] A TLS snapshot record MUST be exactly 64 bytes as in this section, MUST be little-endian, MUST contain only these fields, and MUST NOT include key material, tickets, exporter output, plaintext, ciphertext or peer-certificate bytes. *Ref:* MGT 42 Table 5.4 id 8; answers TF-MGT-03.

## 16. Resource limits and memory

All limits are functions of the build parameters `N_SOCKETS` and `N_TLS_SESSIONS` (PROJECT.md capacity parameters). Defaults per Scott's decision relayed by Project Lead (2026-12-04): `N_SOCKETS` = 8, `N_TLS_SESSIONS` = 4. The second value column shows `N_TLS_SESSIONS` = 32 (the previous default) to show that the formulas scale. ARCH 00 v0.9 uses the same defaults (OI-ARCH-04 resolved) and its Section 7.6 arithmetic (M_tls = 135,168 B) matches this section.

### 16.1 Parameters and derived sizes

| Parameter | Formula or default | N = 4 (default) | N = 32 |
|-----------|--------------------|-----------------|--------|
| `N_TLS_SESSIONS` | build parameter, 0 to `N_SOCKETS` | 4 | 32 |
| `N_TLS_TEMPLATES` | default min(4, `N_SOCKETS`), no record buffers | 4 | 4 |
| `TLS_MAX_HANDSHAKES` (H) | min(8, `N_TLS_SESSIONS`) | 4 | 8 |
| TLS record buffer `L_rec` | 16,384 + 256 + 5 = 16,645 B = 66 cells of 256 B = 16,896 B (ARCH 7.6 A-6) | 16,896 B | 16,896 B |
| TLS_REC pool (PBM) | `N_TLS_SESSIONS` x 2 x 16,896 B (one TX and one RX record buffer per session) | 135,168 B (132 KiB) | 1,081,344 B (1056 KiB) |
| Handshake scratch (control-CPU SRAM) | H x 24,576 B | 98,304 B (96 KiB) | 196,608 B (192 KiB) |
| TLS session table (not PBM) | (`N_TLS_SESSIONS` + `N_TLS_TEMPLATES`) x 512 B | 4,096 B | 18,432 B |
| Client ticket cache (RAM) | `TLS_TICKET_CACHE_ENTRIES` default 4 x `N_TLS_SESSIONS`, 512 B each | 16 entries, 8 KiB | 128 entries, 64 KiB |
| 0-RTT anti-replay store | none in v1 (v0.1: 1024 x 16 B) | 0 | 0 |
| KEY ephemeral slots (secure key RAM) | 12 x `N_TLS_SESSIONS` slots x 64 B (SEC EN-SEC-032) | 48 slots, 3 KiB | 384 slots, 24 KiB |
| KEY large slots for ML-KEM decapsulation keys | H x 2,432 B (SEC EN-SEC-032) | 9,728 B | 19,456 B |
| Credential sets / trust anchors | 16 / 64 defaults, REG `CAP5`, not tied to `N_TLS_SESSIONS` | 16 / 64 | 16 / 64 |

Valid range: 0 <= `N_TLS_SESSIONS` <= `N_SOCKETS` (a larger value is a build error; ARCH Section 7.5). Every row above is a function of `N_TLS_SESSIONS` and is zero at `N_TLS_SESSIONS` = 0, except the credential and trust-anchor stores, which are KEY objects independent of TLS.

- **EN-TLS-222** [MUST] With `N_TLS_SESSIONS` = 0 the TLS block is disabled: no TLS_REC pool, handshake scratch, ticket cache, session table, STEK, KEY ephemeral or ML-KEM slots and no TLS timers (`TMR_TLS` = 0) exist or are allocated; IF-08 `sess_create`, `listen` with TLS and `handshake` complete with `ST_UNSUPP`; the REG TLS capability (`CAP` TLS session count) reads 0 and TLS counters TC-01..TC-20 read 0; SCE rejects TLS socket options with `ST_UNSUPP`; plain TCP and UDP sockets, CRY, KEY, BOOT and time keep working; no IF-07 connection is ever opened with `owner = TLS`. *Verify:* BLK build with `N_TLS_SESSIONS` = 0.
- **EN-TLS-190** [MUST] The engine MUST support exactly `N_TLS_SESSIONS` concurrent sessions (any role, any state from `sess_create` or accepted connection until `sess_free` or close completion); creating session number `N_TLS_SESSIONS` + 1 MUST fail with `EN_TLS_ERR_RESOURCE` (owner-range `Status` 128 + 0x0C, class `ST_NO_BUF`).
- **EN-TLS-191** [MUST] A session MUST reserve its TX and RX record buffers (2 x 16,896 B from the TLS_REC pool) when it is created or accepted, and MUST fail creation with `EN_TLS_ERR_RESOURCE` if the reservation cannot be made; after creation no established session may fail for lack of a record buffer. *Ref:* ARCH Section 7.2, EN-ARCH-016.
- **EN-TLS-192** [MUST] The engine MUST work with the XPT receive buffer of a TLS-owned connection at the XPT default (`TCP.RCVBUF_DEFAULT`) and MUST NOT require a receive buffer above `TCP.RCVBUF_MIN` (TCP EN-TCP-022); a complete record (at most 16,645 B) is assembled in the TLS_REC RX record buffer by partial pulls. When record_size_limit is negotiated and acknowledged by the peer the engine MAY use a smaller RX record buffer extent of limit + 261 B; RFC 8449 does not oblige a peer to support the extension, so the full size stays the default (EN-TLS-176).
- **EN-TLS-193** [MUST] Each handshake scratch area MUST be sized `TLS_MAX_HS_MSG` + 4 + `TLS_HS_AUX` bytes with `TLS_HS_AUX` = 8,188 B, and the build MUST satisfy H x (`TLS_MAX_HS_MSG` + 4 + 8,188) <= the provisioned handshake SRAM (ARCH OI-ARCH-20, 196,608 B). With `TLS_MAX_HS_MSG` = 16,384 each area is exactly 24,576 B; H = 8 fills 192 KiB and the default H = 4 uses 96 KiB. `TLS_MAX_HS_MSG` = 65,536 requires H <= 2 in 192 KiB. A post-handshake message (NewSessionTicket up to `TLS_MAX_TICKET_LEN` = 2,048 B, KeyUpdate) MUST borrow a scratch area from the same H areas and is deferred (the session's RX barrier holds, EN-TLS-171) when none is free; a NewSessionTicket larger than `TLS_MAX_TICKET_LEN` is ignored without error.
- **EN-TLS-053** [MUST] The engine MUST bound the total size of a single handshake message to `TLS_MAX_HS_MSG` (default 16,384, upper bound set by EN-TLS-193) and abort with `EN_TLS_ERR_RESOURCE` and alert `handshake_failure` when exceeded; a certificate chain larger than this bound is rejected.

Informative check of the 24,576 B scratch (default sizes, X25519MLKEM768 hybrid included). The transcript hash contexts, the ML-KEM decapsulation key (2,400 B) and all shared secrets live in CRY and KEY (handles only), not in this scratch; the encapsulation key (1,184 B), ciphertext (1,088 B) and the X25519 share (32 B) are staged in the session's TLS_REC TX buffer on output and in the message buffer on input. Items held in the 8,188 B auxiliary area:

| Item | Bytes at the default chain depth 4 (`TLS_VERIFY_DEPTH`, EN-TLS-092) | Bytes at depth 8 |
|------|------|------|
| Certificate-chain parse table (depth + leaf, 192 B per certificate) | 960 | 1,728 |
| CertificateVerify content (64 spaces + 33 context + 48 hash + 1) | 146 | 146 |
| Signature (RSA-4096 worst case) | 512 | 512 |
| Handshake digest and Finished verify_data | 96 | 96 |
| Peer public key (RSA-4096 worst case) | 1,024 | 1,024 |
| Peer key share copy for the KEM operation (1,184 B ML-KEM-768 key or 1,088 B ciphertext, plus 32 B X25519) | 1,216 | 1,216 |
| ClientHello / ServerHello parse state | 386 | 386 |
| OCSP parse state | 256 | 256 |
| Output staging | 1,024 | 1,024 |
| Miscellaneous | 512 | 512 |
| Total | 6,132 | 6,900 |
| Free of 8,188 | 2,056 | 1,288 |

With the 16,388 B message buffer the 24,576 B area is sufficient with the hybrid group (margin 1,288 B at depth 8, 2,056 B at the default depth 4); no increase is needed. A Certificate message of a depth-8 chain (typically below 8 KB) fits the message buffer. Handshake output (flights) is staged in the session's TLS_REC TX buffer, not in scratch and not in the CTRL pool; the CTRL pool carries only alerts (EN-ARCH-009).

- **EN-TLS-150** [MUST] The engine MUST fail the (N+1)th concurrent request for any limited resource in this section (sessions, handshakes, templates, ticket-cache insertions, scratch areas) with `EN_TLS_ERR_RESOURCE` or, for handshakes, by queueing up to H further requests for at most `TLS_HS_TIMEOUT_MS` and then failing, and established sessions' goodput MUST NOT drop by more than 10% while rejections are occurring. *Ref:* VER TF-TLS-05. *Verify:* PERF test with N+1 session creations under load.
- **EN-TLS-151** [MUST] Handshake memory MUST be reclaimed when a session reaches CONNECTED, CLOSED or ERROR.
- **EN-TLS-152** [MUST] The engine MUST bound per-peer pre-authentication work: at most H concurrent server handshakes, and HRR cookie support SHOULD be enabled when the handshake queue exceeds 75 %.

### 16.2 Performance targets

- **EN-TLS-194** [MUST] The engine MUST sustain at least 50 complete TLS 1.3 handshakes per second in the server role, measured with: group X25519MLKEM768, server certificate ECDSA P-256 with one intermediate, TLS_AES_128_GCM_SHA256, no client authentication, H concurrent handshakes (4 by default, 8 when `N_TLS_SESSIONS` >= 8), zero network delay, and at the same time at least 200 resumptions per second (`psk_dhe_ke` with X25519MLKEM768) when sessions allow; and at least 50 per second with group x25519 only. *Ref:* SEC EN-SEC-012; VER TF-TLS-08, PM-08. *Verify:* PERF.
- **EN-TLS-196** [MUST] The aggregate throughput targets of EN-ARCH-004 (TLS_AES_128_GCM_SHA256 and TLS_AES_256_GCM_SHA384 with 16 KiB records) MUST be met with the session count of the build; ChaCha20-Poly1305 has no line-rate requirement (ARCH OI-ARCH-07).

PKA load check (re-done with ML-KEM): 50 full handshakes/s plus 200 resumptions/s need 50 ECDSA P-256 signatures, 500 X25519 operations (two per handshake or resumption) and 250 ML-KEM-768 operations (one per handshake or resumption on the server; keygen plus decapsulation on a client) per second. With the SEC EN-SEC-138 latency target of at most 250 us per ML-KEM operation, the ML-KEM work is at most 62.5 ms per second of PKA time (6%), so the SEC EN-SEC-012 rates below cover the target.

### 16.3 Memory at the new defaults (ARCH 00 v0.9 aligned)

| Item | ARCH v0.9 provisioning | Needed at N = 4, `N_SOCKETS` = 8 | Difference |
|------|------------------------|------------------------------------|------------|
| TLS_REC pool | 132 KiB (ARCH Section 7.2) | 132 KiB (135,168 B) | none (aligned) |
| Handshake SRAM (OI-ARCH-20) | min(`TLS_MAX_HANDSHAKES`, `N_TLS_SESSIONS`) x 24 KiB = 96 KiB | 96 KiB (H = 4) | none (aligned); 192 KiB from 8 sessions up |
| Packet memory total | 2 MiB default; requirement 1,381,869 B (ARCH Section 7.6, with scaled TX and CTRL pools) | the same formula | 715,283 B headroom; ARCH offers 1.5 MiB as a cost-down |
| Secure key RAM (SEC Section 6.1) | not stated in ARCH | about 14.1 KiB | 31 KiB less than at N = 32 |
| Client ticket cache | n/a | 8 KiB | 56 KiB less than at N = 32 |
| 0-RTT anti-replay store | none (0-RTT not in v1) | 0 | 16 KiB of v0.1 freed |

TLS has no remaining over-provisioning request to ARCH at the defaults; OI-TLS-08 keeps only the two open points: the `N_TLS_SESSIONS` = 0 build and the per-session accounting of OI-TLS-17.

Optional refinement for the Architect: if the 5-byte record header is read into a header register and only the body (at most 16,640 B) is written to PBM, a record fits 65 cells; the TX record (at most 16,406 B) already fits 65 cells; that saves 512 B per session (2 KiB at N = 4) and is not needed at the default.

### 16.4 Timers (IF-17)

ARCH EN-ARCH-023 budgets TLS `TMR_TLS` = 2 x `N_TLS_SESSIONS` + 4. TLS's armed timers are:

| Timer | Count | Notes |
|-------|-------|-------|
| Handshake timeout, `TLS_HS_TIMEOUT_MS` (EN-TLS-052) | 1 per session during the handshake | the same slot is re-armed for the fatal-alert timeout (`TLS_ALERT_TIMEOUT_MS`, EN-TLS-179) and for the close_notify wait |
| Record-flush timer (coalescing, EN-TLS-204) | 1 per session | one slot per session, used only when established |
| STEK rotation (`TLS_STEK_ROTATE_S`, EN-TLS-064) | 1 class timer | device-wide; absent at `N_TLS_SESSIONS` = 0 |
| HRR cookie-secret rotation (EN-TLS-152) | 1 class timer | device-wide |
| Spare | 2 | the former anti-replay rotation timer (0-RTT removed) and a spare |

Not timers: ticket lifetime and client ticket-cache expiry (checked lazily with `utc_now` at use), certificate validity (checked at handshake), KeyUpdate (triggered by record and byte counts, EN-TLS-042, not time), DRBG reseed (60 s limit is a CRY-internal counter, SEC EN-SEC-025, not an IF-17 timer), and the queue of waiting handshakes (each queued session already holds its handshake timer).

- **EN-TLS-223** [MUST] TLS MUST arm at most 2 IF-17 timers per session (one handshake/alert/close slot and one flush slot) and at most 4 class timers, so that its concurrently armed timers never exceed `TMR_TLS` = 2 x `N_TLS_SESSIONS` + 4 (0 when `N_TLS_SESSIONS` = 0, EN-TLS-222); lazy checks MUST NOT be implemented as timers. *Ref:* ARCH EN-ARCH-023; IFC EN-IFC-030; OI-ARCH-26. *Verify:* BLK with the IF-17 monitor during the VER ST-03 workload.

## 17. Conformance and test requirements (inputs to VER/50)

- **EN-TLS-160** [MUST] The implementation MUST pass the BoringSSL BoGo runner TLS 1.3 test suite subset applicable to the supported features (list maintained in VER/50), and tlsfuzzer scripts for TLS 1.3.
- **EN-TLS-161** [MUST] Crypto primitives MUST pass Project Wycheproof vectors for AES-GCM, ChaCha20-Poly1305 (when built), ECDSA, ECDH (P-256, P-384, X25519), RSA-PSS and HKDF, and NIST CAVP/ACVP vectors where the algorithm is FIPS-approved, including ML-KEM-768 (FIPS 203).
- **EN-TLS-162** [MUST] Interoperability MUST be demonstrated in both roles against current OpenSSL, BoringSSL, wolfSSL, mbedTLS, and Go crypto/tls, covering each MUST suite × group (including X25519MLKEM768 and the classical fallback) × sigalg, resumption, HRR, KeyUpdate, mTLS, ALPN, SNI, and early-data rejection (EN-TLS-175).
- **EN-TLS-163** [MUST] The certificate validator MUST pass a path-validation test corpus (e.g., x509-limbo or NIST PKITS subset) with results documented per test.
- **EN-TLS-164** [MUST] The record and handshake parsers MUST be fuzzed (coverage-guided, on the firmware model) with no crashes, hangs or memory-safety violations; a release candidate MUST have run for at least 24 CPU-hours and until branch coverage of the parsers gains less than 0.1% over the last 4 CPU-hours, whichever is later. *Ref:* VER TF-TLS-09.
- **EN-TLS-165** [MUST] Every requirement ID in this file MUST map to at least one test in VER/50's conformance matrix. *Verify:* inspection of the matrix (method I).
- **EN-TLS-214** [MUST] Byte-exact replay of RFC 8448 traces, and any other use of a deterministic DRBG, injected ephemeral keys or exported secrets, MUST be possible only in test mode (lifecycle TEST with the runtime test-mode enable active, SEC Section 9.3): IF-12 `tm_seed`/`tm_reseed` (deterministic `get`) and IF-10 EPHEMERAL `key_import` return `ST_PERM` otherwise, in every lifecycle state (ARCH EN-ARCH-020, IFC EN-IFC-029). TLS keeps no switch of its own: the gate is the SEC `test_mode_en` signal. *Ref:* SEC EN-SEC-026, EN-SEC-140..149; VER TF-TLS-06.
- Negative tests: version downgrade, sentinel tampering, truncated records, oversize records, bad MAC, unexpected messages per state, early_data indication (EN-TLS-175), expired/mismatched tickets, AEAD limit KeyUpdate trigger, close without close_notify.

## 18. Open issues

Status values follow ARCH 00 Section 12: **RESOLVED**, **PROVISIONAL, pending Scott**, **Architect default**, **OPEN**.

| ID | Status | Issue | Position / default | Needs |
|----|--------|-------|--------------------|-------|
| OI-TLS-01 | RESOLVED (Project Lead, 2026-12-04; IFC OI-IFC-05) | TLS-TCP boundary and receive model. | Pull on IF-07 (`recv`, `recv_done`), push on IF-08 (`data_rx`, `rx_credit`); closed on the TLS side, Section 15.1. Residual items are OI-TLS-12 and OI-TLS-17. | none |
| OI-TLS-02 | RESOLVED | Numeric socket option ids, errno mapping and placement. | API 41 v0.1 Section 6.6 assigns ids 1-34; API 41 Section 8.2 is the single REG-to-EnErr mapping (0x0400 + code, 0x10 as CRED_KEY_MISMATCH). Residual option nits are OI-TLS-26. | none |
| OI-TLS-03 | RESOLVED (ARCH OI-ARCH-05) | ChaCha20-Poly1305 hardware or firmware. | Hardware only, SHOULD, `FEAT_CHACHA`, no firmware fallback (EN-TLS-201). | none |
| OI-TLS-04 | RESOLVED (Scott, final, 2026-12-04) | Post-quantum hybrid key exchange. | MUST in v1, both roles: X25519MLKEM768 (EN-TLS-210); ML-KEM-768 in CRY (OI-TLS-20). | none |
| OI-TLS-05 | RESOLVED (Project Lead, 2026-12-04; ARCH OI-ARCH-15, IFC OI-IFC-10) | Trusted time source. | Host-set via MGT is the baseline; SNTP and Roughtime are MAY; monotonic floor from the firmware build time; requirements in SEC Section 5.6 and Section 10.3 here. REG `TIME_SET` has privilege class CFG (SEC OI-SEC-15). | none |
| OI-TLS-06 | OPEN | Enforce trust-anchor validity dates (configurable)? Default: not enforced. | Default stands. | Project Lead |
| OI-TLS-07 | OPEN | ECH and certificate compression (RFC 8879) deferred to v2? The hybrid key share adds about 1.2 KB to ClientHello and 1.1 KB to ServerHello, which raises the value of compression. | Deferred. | Project Lead |
| OI-TLS-08 | RESOLVED (aligned with ARCH 00 v0.9), residual items listed | Memory budget at the new defaults `N_SOCKETS` = 8, `N_TLS_SESSIONS` = 4. | Section 16: TLS_REC 132 KiB, handshake SRAM 96 KiB, packet memory 2 MiB against a 1,381,869 B requirement (ARCH Section 7.6); the `N_TLS_SESSIONS` = 0 behavior is EN-TLS-222; the timer term is confirmed (EN-TLS-223). Residual: per-session accounting, OI-TLS-17. | none |
| OI-TLS-09 | RESOLVED (Scott, final, 2026-12-04) | TLS 1.2 in v1. | Dropped: TLS 1.3 only. `FEAT_TLS12` is removed; the 1.2-specific IDs are deprecated (Section 2). ARCH (tag list, `CAP0` bit 4 `TLS12`) and VER (CS-TLS12, TF-TLS-02) still reference it. | Systems Architect, Host SW Interface Engineer, Verification Engineer |
| OI-TLS-10 | RESOLVED | ARCH/IFC not published. | Landed (ARCH/IFC v0.9); names re-keyed to IF IDs (VER TF-TLS-03). | none |
| OI-TLS-11 | RESOLVED | Host-side "TLS bypass" (host terminates TLS over a raw device TCP socket). | SCE 43 Section 7.2: open a plain TCP socket; no device change. | none |
| OI-TLS-12 | OPEN | IF-07 asks to XPT: (a) receive and send low-water-mark `setopt`s so TLS is woken once per record (EN-TLS-173); (b) `send` partial-acceptance ownership semantics (EN-TLS-177); (c) `recv` header-first pull of 5 bytes. | Proposed. | Protocol Stack Engineer |
| OI-TLS-13 | RESOLVED | IF-08 v0.2 is adopted in IFC 01 v0.11: `abort`, `export_keying_material`, `peer_cert`, `TlsConfig.resume_ref`, `psk_id`, `tcp_opts`, and `sess_event.tls_code`/`alert`. | none | none |
| OI-TLS-14 | RESOLVED | IF-10 v0.2 (IFC 01 v0.11) adds `obj_put`/`obj_get`/`obj_delete`/`obj_list`; integrity is EN-SEC-037 (SEC OI-SEC-14 resolved). TLS does not read NVM. | none | none |
| OI-TLS-15 | OPEN | IF-09 gaps for TLS: `verify` takes a digest so Ed25519 (PureEdDSA over the message) is not expressible (Ed25519 is MAY); no requester domain or session tag; no in-place flag; no `hash` abort; no session flush; scatter-gather over 256 B cells (OI-ARCH-19) is stated in SEC EN-SEC-135. | Proposed IF-09 v0.2. | Systems Architect |
| OI-TLS-16 | OPEN | The record-path IF-07 ops must be bound to the RTL fast path (EN-TLS-187); IF-07 v0.1 allows HW_STREAM or RING but ops are described as FW messages. | Confirm. | Protocol Stack Engineer, Hardware Engineer |
| OI-TLS-17 | OPEN | PBM accounting. Receive: ARCH 7.2 and TCP EN-TCP-022 have TLS move ciphertext into its TLS_REC RX buffer and post `recv_done` at that point; this needs the moved cells to change pool (SOCK to TLS_REC) without a copy. Transmit: a sealed record handed to XPT stays in the retransmit queue until ACKed; if its cells stay charged to the session's TLS_REC TX buffer a session moves one record per round trip (16,645 B x 8 / 2 ms = 66.6 Mb/s). ARCH EN-ARCH-017 (truesize accounting) vs payload-byte caps in TCP also needs one statement. | Proposed: `recv` and `send` move cell ownership between SOCK and TLS_REC (no copy); TLS_REC TX is staging only. | Systems Architect, Hardware Engineer (PBM), Protocol Stack Engineer |
| OI-TLS-18 | RESOLVED (residuals: ARCH OI-ARCH-17 and DS 60) | TCP 21 v0.6 EN-TCP-411 (and OI-TCP-13) uncouples TFO from TLS early data: TLS-owned connections MUST NOT use TFO SYN data or `early_data` (`ST_UNSUPP`); TFO remains an XPT option for non-TLS owners. That closes this issue for TCP. API 41 v0.2, SCE 43 v0.3, REG 40 v0.4 (`CAP0.EARLY_DATA` reads 0; SEND `TLS_EARLY` is `INVALID_FIELD`) and VER 50 v0.7 (EN-VER-113, SV-05) already match EN-TLS-070. | Residual: ARCH v0.10 still describes `FEAT_TFO` as "Needed for TLS 1.3 0-RTT data with SYN" (OI-ARCH-17); DS 60 v0.2 still says 0-RTT is "supported but disabled" and lists `FEAT_TLS12`. | Systems Architect |
| OI-TLS-19 | OPEN | Feature tags and capability bits. ARCH v0.9 now has `FEAT_CHACHA` and `FEAT_SNTP`. Still requested: remove `FEAT_TLS12` (Section 2, glossary, REG `CAP0` bit 4); `FEAT_RSA_SIGN`, `FEAT_EARLY_DATA` (reserved), `FEAT_NTS`, `FEAT_ROUGHTIME`, `FEAT_PQ_SIG` (SEC). REG needs a CRY capability word (`CAP_CHACHA`, `CAP_MLKEM`, ...) and an approved-mode indicator. | Requested. | Systems Architect, Host SW Interface Engineer |
| OI-TLS-20 | OPEN | IF-09 has no ML-KEM operations; hybrid shares exceed `opaque<133>`. Proposed ops: `kem_keygen`, `kem_encaps`, `kem_decaps`, `secret_concat`; KEY large slots for 2,400 B decapsulation keys (SEC EN-SEC-032). | Proposed IF-09 v0.2, SEC EN-SEC-138. | Systems Architect, Hardware Engineer |
| OI-TLS-21 | RESOLVED (ARCH 00 v0.9 EN-ARCH-024) | AES-256-GCM MUST vs the earlier Architect SHOULD. | ARCH raised TLS_AES_256_GCM_SHA384 to MUST. | none |
| OI-TLS-23 | OPEN | ARCH EN-ARCH-024 has no post-quantum entry: X25519MLKEM768 (MUST, Scott, final) and ML-KEM-768 in CRY/PKA are missing, secp384r1 key exchange is SHOULD in both files, and ARCH still lists `FEAT_TLS12` and "TLS 1.2" in Section 1. | Requested ARCH change. | Systems Architect |
| OI-TLS-22 | OPEN | The hybrid codepoint 0x11EC and key-share layout follow the IETF hybrid ML-KEM drafts; the specification is pinned to them until the RFC is published. | Track the draft. | Security Engineer |
| OI-TLS-24 | OPEN | The L2 host packet path is in PROJECT.md, REG 40 v0.3 Section 4.6 and MGT 42 Section 4.10, but not yet in ARCH 00 v0.9 or DS 60 (both still say raw L2 is out of v1 / the host never sees frames). TLS needs the isolation of EN-TLS-224 and the classifier to include TLS-owned flows before their first packet. | Requirements in SEC Section 13.2 and EN-TLS-224. See also OI-SEC-29, 31. | Systems Architect, Hardware Engineer, Protocol Stack Engineer |
| OI-TLS-25 | OPEN | Datasheet 60 v0.2 (source TLS 0.1 / SEC 0.1) is stale: TLS 1.2 still listed as a `FEAT_TLS12` option (cites DELETED EN-TLS-002, 013); 0-RTT "supported but disabled by default" (cites DELETED EN-TLS-071..074); X25519MLKEM768 listed as MAY; ML-KEM missing from the crypto table; P-384 sign already MUST (EN-TLS-200); handshake and key-RAM figures already restated as functions of `N_TLS_SESSIONS` in v0.2 (OI-DS-02 is resolved from this side; TMR_TLS = 2N+4 confirmed, EN-TLS-223 / ARCH OI-ARCH-26). | Please regenerate DS Section 6 from TLS 30 v0.2.1 and SEC 31 v0.2.1. | Systems Architect |
| OI-TLS-26 | RESOLVED | API 41 v0.2, MGT 42 v0.2 and SCE 43 v0.3 landed the TLS 1.3-only and no-0-RTT contract: `tls.min_version` / version options fixed at 0x0304; `TLS_EARLY_DATA`, `TLS_EARLY_STATUS`, `EN_MSG_TLS_EARLY`, `EN_RI_TLS_EARLY` and SCE `TLS_EARLY_DATA` reserved; option 35 `TLS_REQUIRE_PQ` / MGT `tls.require_pq`; `tls.groups` / `TLS_GROUPS` order 0x11EC first, 0x11EB optional, then 0x001D/0x0017/0x0018. Matches EN-TLS-210, 212, 216. | none | none |

## 19. Change log

| Version | Change |
|---------|--------|
| 0.3.3 | ARCH/IFC v0.11: IF-08 v0.2 adopted (OI-TLS-13 resolved); IF-10 credential objects adopted (OI-TLS-14 resolved); new EN-TLS-226 (DropCode 0x1201-0x1203; 0x1203 stays 0 in v1). EN-TLS-224 pool name `PKT_RX`/`PKT_TX`. No v0.1 IDs reused. |
| 0.3.2 | TCP 21 v0.6 EN-TCP-411 accepted: TFO uncoupled from TLS 0-RTT. OI-TLS-18 resolved for TCP (residual ARCH OI-ARCH-17 and DS 60). No new IDs. |
| 0.3.1 | Cross-check against API 41 v0.2, MGT 42 v0.2 and SCE 43 v0.3: OI-TLS-26 resolved (`TLS_REQUIRE_PQ` option 35, 0-RTT reserved, `tls.min_version` 0x0304, group order 0x11EC first). No new IDs. |
| 0.3 | Scott's final FIPS decision: EN-TLS-215 aligned to the whole-chip FIPS 140-3 boundary (SEC EN-SEC-199) and the approved-algorithm table. Section 15.6 fully specifies the 64-byte little-endian TLS_SESSIONS snapshot (MGT id 8, EN-TLS-225; answers VER TF-MGT-03). IDs through EN-TLS-225. No v0.1 IDs reused. |
| 0.2.1 | Cross-check against MGT 42 v0.1, SCE 43 v0.2, API 41 v0.1, REG 40 v0.3, DS 60 v0.2, VER 50 v0.5 and TCP 21 v0.5. Section 13 adopts API option ids; OI-TLS-02 and OI-TLS-11 resolved. IF-08 gains `resume_ref`, `tcp_opts`, `export_keying_material`, `peer_cert` and `sess_event.tls_code` (answers SCE OI-SCE-03, 04, 06, 07). New: EN-TLS-225 (TLS snapshot record, answers MGT OI-MGT-03). New OIs: OI-TLS-25 (DS stale TLS claims), OI-TLS-26 (API/MGT/SCE TLS 1.2 and 0-RTT leftovers, missing `TLS_REQUIRE_PQ`). OI-TLS-18 expanded. No v0.1 IDs reused. |
| 0.2 | TLS 1.2 dropped (Scott): EN-TLS-002, 003, 005, 006, 013, 133 are [DELETED]; EN-TLS-216/217 added; EN-TLS-004 and 041 amended; EN-TLS-200 (P-384 signing) raised to MUST to match ARCH v0.9; `FEAT_TLS12` removed. FIPS-ready approved mode and secure defaults are non-provisional (EN-TLS-215, 218..221). Document conventions applied (header, single requirement markup, `[DELETED]`). v0.1 IDs unchanged; amended in place: 016, 017, 018 (hybrid), 021 (split, P-384 sign moved to EN-TLS-200), 045, 053 (moved to Section 16), 062, 096, 133, 140 (pull model), 150, 161, 162, 164. Deleted: EN-TLS-071..074 (0-RTT not in v1). New: EN-TLS-170..224 (EN-TLS-222 N=0, 223 timers, 224 L2-path isolation). Interfaces re-keyed to IF-07/08/09/10/12/16/17/18/19/20/21; capacity as `N_TLS_SESSIONS` (default 4) and `N_SOCKETS` (default 8); X25519MLKEM768 MUST (Scott); trusted-time rules moved to SEC; counters and events assigned IDs; credential commands mapped to REG 40. |
| 0.1 | First draft. |
