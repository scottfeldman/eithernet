# 30 — TLS Engine (TLS)

| Field | Value |
|-------|-------|
| Module ID | TLS |
| File | spec/30-tls.md |
| Owner | Security Engineer |
| Status | DRAFT v0.1 (2026-12-04) — not yet reviewed by Project Lead |
| Depends on | ARCH (00), IFC (01), TCP (21), SEC (31), REG (40), API (41), MGT (42), MEM (13) |
| Requirement prefix | `EN-TLS-NNN` |
| Open-issue prefix | `OI-TLS-NN` |

> **Alignment note.** At the time of writing, `spec/` contained no other module files (ARCH, IFC, TCP,
> REG, API, MEM had not landed). Every interface this module needs from another owner is therefore
> stated here as a **proposal**, marked **[ASSUMPTION]** or **[PROPOSED → owner]**, and tracked in
> §18 Open issues. When the owning spec lands, the owning spec wins; this file will be updated to
> reference it.

Conventions follow PROJECT.md: RFC 2119 keywords; every MUST carries a requirement ID; bytes are 8 bits;
registers little-endian; network/wire fields big-endian; sizes in bytes; LSB = bit 0. No code; tables,
pseudocode and IDL-style signatures only.

---

## 1. Scope and role

The TLS engine (block name `TLS`) terminates TLS on the device so that host software sees a plaintext
socket while ciphertext exists only between the device and the network peer. It sits between the
TCP engine (below) and the host socket interface (above), and uses the security subsystem (SEC:
crypto engines `CE`, key store `KS`, DRBG) for all cryptographic operations and secrets.

```mermaid
flowchart TB
  HOST[Host app via socket library - API/41] -->|plaintext stream, TLS sockopts, cred cmds| HIF[Host interface / mailbox - HIF/12, REG/40]
  HIF --> SOCK[Socket dispatcher - ASSUMPTION ARCH/00]
  SOCK -->|IF-SOCK-TLS: plaintext + control| TLS[TLS engine]
  TLS -->|IF-TLS-TCP: ciphertext byte stream| TCP[TCP engine - TCP/21]
  TLS -->|IF-TLS-CE: AEAD, hash, HKDF, ECDHE, sign/verify| CE[Crypto engines - SEC/31]
  TLS -->|IF-TLS-KS: key handles only| KS[Key store - SEC/31]
  TLS -->|IF-TLS-RNG| DRBG[DRBG - SEC/31]
  TLS -->|IF-TLS-TIME| TIME[Trusted time - MGT/42 ASSUMPTION]
  TLS -->|events, counters| MGT[Management/telemetry - MGT/42]
```

Out of scope: DTLS, QUIC, TLS renegotiation (1.2), compression, anything below TCP.

## 2. Protocol versions

- **EN-TLS-001** The engine MUST implement TLS 1.3 as specified in RFC 8446, in both client and server roles.
- **EN-TLS-002** TLS 1.2 (RFC 5246) support is OPTIONAL and is a build-time feature (`FEAT_TLS12`). When present it MUST be disabled per socket unless the host explicitly sets `TLS_MIN_VERSION` to 1.2.
- **EN-TLS-003** When TLS 1.2 is enabled, the engine MUST implement Extended Master Secret (RFC 7627) and refuse handshakes without it, MUST implement the renegotiation_info extension (RFC 5746) and MUST refuse all renegotiation.
- **EN-TLS-004** The engine MUST NOT negotiate SSL 3.0, TLS 1.0 or TLS 1.1 (RFC 8996), and MUST reply with a `protocol_version` alert to a peer offering only those.
- **EN-TLS-005** When TLS 1.2 is supported but 1.3 is negotiable, the engine MUST implement the TLS 1.3 downgrade-protection sentinel in ServerHello.random (RFC 8446 §4.1.3) as server and check it as client.
- TLS 1.2 compression, RC4, CBC-mode suites, static-RSA and static-DH key exchange, export and NULL suites are not implemented.
- **EN-TLS-006** TLS 1.2 key exchange MUST be ECDHE only, with AEAD ciphers only.

## 3. Cipher suites, groups, signature algorithms

### 3.1 TLS 1.3 cipher suites

| Code | Suite | Status | Notes |
|------|-------|--------|-------|
| 0x1301 | TLS_AES_128_GCM_SHA256 | MUST (EN-TLS-010) | Default first preference |
| 0x1302 | TLS_AES_256_GCM_SHA384 | MUST (EN-TLS-011) | |
| 0x1303 | TLS_CHACHA20_POLY1305_SHA256 | SHOULD | Requires CE ChaCha20/Poly1305 (SEC) — see OI-TLS-03 |
| 0x1304/0x1305 | AES_CCM | not supported | |

- **EN-TLS-010** The engine MUST support TLS_AES_128_GCM_SHA256.
- **EN-TLS-011** The engine MUST support TLS_AES_256_GCM_SHA384.
- **EN-TLS-012** The host MUST be able to restrict and order the suite list per socket (`TLS_CIPHERSUITES`); the engine MUST reject an empty or entirely-unsupported list with `EN_TLS_ERR_CONFIG`.

### 3.2 TLS 1.2 cipher suites (only with FEAT_TLS12)

| Code | Suite |
|------|-------|
| 0xC02B | TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256 |
| 0xC02C | TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384 |
| 0xC02F | TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256 |
| 0xC030 | TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384 |
| 0xCCA9 / 0xCCA8 | ECDHE_ECDSA/RSA_WITH_CHACHA20_POLY1305_SHA256 (if CE supports ChaCha20) |

- **EN-TLS-013** With FEAT_TLS12, the engine MUST support 0xC02B and 0xC02F at minimum.

### 3.3 Key exchange groups (supported_groups)

| Code | Group | Status |
|------|-------|--------|
| 0x001D | x25519 | MUST (EN-TLS-014) — default key_share |
| 0x0017 | secp256r1 | MUST (EN-TLS-015) |
| 0x0018 | secp384r1 | SHOULD |
| 0x11EC | X25519MLKEM768 (hybrid PQ) | MAY — see OI-TLS-04 |
| FFDHE* | not supported | |

- **EN-TLS-014** The engine MUST support x25519.
- **EN-TLS-015** The engine MUST support secp256r1.
- **EN-TLS-016** The engine MUST validate every received ECDHE public value (point on curve, not identity; for x25519 reject an all-zero shared secret) and abort with `illegal_parameter` on failure.
- **EN-TLS-017** As client, the engine MUST send exactly one key_share in the initial ClientHello (the host-preferred group, default x25519) and MUST handle HelloRetryRequest for any other enabled group.
- **EN-TLS-018** Ephemeral (EC)DHE private keys MUST be generated by the device DRBG inside SEC, MUST be used for exactly one handshake, and MUST be zeroized immediately after the shared secret is computed.

### 3.4 Signature algorithms

| Code | Scheme | Verify (peer) | Sign (own key) |
|------|--------|---------------|----------------|
| 0x0403 | ecdsa_secp256r1_sha256 | required (EN-TLS-020) | required (EN-TLS-021) |
| 0x0503 | ecdsa_secp384r1_sha384 | required (EN-TLS-020) | required (EN-TLS-021) |
| 0x0804 | rsa_pss_rsae_sha256 | required (EN-TLS-020) | MAY (if CE RSA private-op supported) |
| 0x0805 | rsa_pss_rsae_sha384 | SHOULD | MAY |
| 0x0807 | ed25519 | SHOULD | MAY |
| 0x0401 | rsa_pkcs1_sha256 | required in certificates only (EN-TLS-024); TLS 1.2 handshake if FEAT_TLS12 | prohibited in TLS 1.3 CertificateVerify (EN-TLS-024) |
| SHA-1 based, DSA | — | prohibited (EN-TLS-023) | prohibited (EN-TLS-023) |

- **EN-TLS-020** The engine MUST verify ecdsa_secp256r1_sha256, ecdsa_secp384r1_sha384 and rsa_pss_rsae_sha256 signatures.
- **EN-TLS-021** The engine MUST sign with ecdsa_secp256r1_sha256 and ecdsa_secp384r1_sha384 using non-exportable keys held in KS.
- **EN-TLS-022** The engine MUST verify RSA keys of 2048 to 4096 bits and MUST reject RSA keys below 2048 bits and EC keys on curves not listed above.
- **EN-TLS-024** The engine MUST verify rsa_pkcs1_sha256 signatures on certificates (advertised in signature_algorithms_cert) and MUST NOT accept or produce rsa_pkcs1_* in a TLS 1.3 CertificateVerify.
- **EN-TLS-023** The engine MUST NOT accept SHA-1 or MD5 based signatures in CertificateVerify, ServerKeyExchange, or any certificate other than a trust anchor's self-signature (which is not checked).

## 4. Roles and connection model

- **EN-TLS-030** Every TLS session MUST be bound 1:1 to a single TCP connection (TCP connection ID) for its whole lifetime.
- **EN-TLS-031** The role (client or server) MUST be fixed at socket configuration: client for sockets that `connect()`, server for sockets accepted from a listening socket with TLS enabled.
- **EN-TLS-032** A listening socket with TLS enabled MUST pass its TLS configuration (credential set, trust store, ALPN, verify mode) to every accepted child; the child MUST NOT be visible to the host as accepted until the handshake has completed successfully, unless the host set `TLS_ACCEPT_EARLY` (see §13).
- Handshake start: a client handshake starts when TCP reports ESTABLISHED (or immediately if 0-RTT is configured, see §8); server handshake starts on first received byte.

## 5. Record layer

### 5.1 Wire format (big-endian)

TLSPlaintext / TLSCiphertext header (5 bytes):

| Offset | Size | Field | Notes |
|--------|------|-------|-------|
| 0 | 1 | content_type | 20 ccs, 21 alert, 22 handshake, 23 application_data |
| 1 | 2 | legacy_record_version | 0x0303 on send (0x0301 permitted for first ClientHello) |
| 3 | 2 | length | ≤ 2^14 plaintext; ≤ 2^14+256 ciphertext (1.3); ≤ 2^14+2048 (1.2) |

TLS 1.3 TLSInnerPlaintext = content ‖ content_type(1) ‖ zeros(padding).

AEAD nonce (1.3) = per-direction static IV (12 bytes) XOR (64-bit record sequence number, left-padded to 12 bytes).

### 5.2 Requirements

- **EN-TLS-040** The engine MUST reject records whose length exceeds the limits above with `record_overflow`.
- **EN-TLS-041** The engine MUST maintain separate 64-bit read and write sequence numbers per epoch and MUST NOT wrap them; it MUST initiate KeyUpdate (1.3) or close (1.2) before reaching 2^64−1.
- **EN-TLS-042** The engine MUST enforce AEAD usage limits: for AES-GCM, initiate KeyUpdate after at most 2^24.5 full-size records per key (RFC 8446 §5.5, configurable lower via MGT); for ChaCha20-Poly1305 the same default threshold applies.
- **EN-TLS-043** On any AEAD authentication failure the engine MUST send `bad_record_mac` and tear down the session; it MUST NOT deliver any plaintext from the failing record.
- **EN-TLS-044** The engine MUST deliver application plaintext to the host only after the record containing it has been fully authenticated.
- **EN-TLS-045** The engine MUST support record_size_limit (RFC 8449) and SHOULD support max_fragment_length (RFC 6066) as client, so constrained configurations can bound receive buffers.
- **EN-TLS-046** In TLS 1.3, the engine MUST ignore (drop) a single change_cipher_spec record of value 0x01 received between first ClientHello and Finished, and MUST abort with `unexpected_message` on any other CCS.
- **EN-TLS-047** The engine MUST reject zero-length handshake and alert records and MUST NOT interleave handshake messages with other content types within a single handshake message split across records.
- Padding: the engine MAY pad records (`TLS_PAD_POLICY`: none / to-block-256 / to-max); default none.
- **EN-TLS-048** The engine MUST handle a peer KeyUpdate (update_requested and update_not_requested) and MUST respond to update_requested with its own KeyUpdate before sending further application data.
- Record coalescing: on transmit, the engine SHOULD pack host writes into records up to the negotiated maximum, flushing on host `TLS_FLUSH`/`MSG_EOR`/Nagle-equivalent timer (assumed shared with TCP, OI-TLS-01).

## 6. Handshake state machines

Notation: events are received messages (`rx X`), host actions, or internal completions. Any event not
listed for a state is an `unexpected_message` → `ERROR`.

### 6.1 TLS 1.3 client

| State | Event | Action | Next |
|-------|-------|--------|------|
| C_IDLE | TCP established (or 0-RTT start) | build ClientHello (key_share, SNI, ALPN, PSK if cached ticket); send | C_WAIT_SH |
| C_WAIT_SH | rx HelloRetryRequest (first) | validate group/cookie; send ClientHello2 | C_WAIT_SH2 |
| C_WAIT_SH / C_WAIT_SH2 | rx ServerHello | check version, suite, downgrade sentinel; ECDHE; derive handshake secrets | C_WAIT_EE |
| C_WAIT_SH2 | rx HelloRetryRequest | abort `unexpected_message` | ERROR |
| C_WAIT_EE | rx EncryptedExtensions | check ALPN, early_data accepted, record_size_limit | C_WAIT_CERT_CR (cert mode) / C_WAIT_FINISHED (PSK mode) |
| C_WAIT_CERT_CR | rx CertificateRequest | record requested sig algs/CAs | C_WAIT_CERT |
| C_WAIT_CERT_CR / C_WAIT_CERT | rx Certificate | path validate (§10) | C_WAIT_CV |
| C_WAIT_CV | rx CertificateVerify | verify transcript signature | C_WAIT_FINISHED |
| C_WAIT_FINISHED | rx Finished | verify; send EndOfEarlyData (if 0-RTT accepted), [Certificate, CertificateVerify], Finished; derive app secrets | C_CONNECTED |
| C_CONNECTED | rx NewSessionTicket | store ticket in client cache (§7) | C_CONNECTED |
| C_CONNECTED | rx KeyUpdate | §5 | C_CONNECTED |
| C_CONNECTED | host shutdown(WR) / close | send close_notify | C_CLOSING |
| any | rx fatal alert / local error | zeroize, notify host | ERROR |
| C_CLOSING | rx close_notify or TCP FIN | zeroize keys | CLOSED |

### 6.2 TLS 1.3 server

| State | Event | Action | Next |
|-------|-------|--------|------|
| S_IDLE | rx ClientHello | select version/suite/group/cert (SNI)/ALPN; PSK check; if no acceptable key_share → send HRR | S_WAIT_CH2 / S_NEGOTIATED |
| S_WAIT_CH2 | rx ClientHello2 | verify consistent with HRR | S_NEGOTIATED |
| S_NEGOTIATED | internal | send ServerHello, EncryptedExtensions, [CertificateRequest], [Certificate, CertificateVerify], Finished | S_WAIT_EOED (0-RTT accepted) / S_WAIT_FLIGHT2 |
| S_WAIT_EOED | rx early application_data | deliver to host as early data (flagged) | S_WAIT_EOED |
| S_WAIT_EOED | rx EndOfEarlyData | switch to handshake read key | S_WAIT_FLIGHT2 |
| S_WAIT_FLIGHT2 | rx Certificate (if requested) | validate (§10); empty allowed only if verify mode OPTIONAL | S_WAIT_CV / S_WAIT_FINISHED |
| S_WAIT_CV | rx CertificateVerify | verify | S_WAIT_FINISHED |
| S_WAIT_FINISHED | rx Finished | verify; send NewSessionTicket(s) if enabled | S_CONNECTED |
| S_CONNECTED | as C_CONNECTED except NST is sent, not received | | |

- **EN-TLS-050** The engine MUST implement the client and server state machines in §6.1 and §6.2; any message not permitted in the current state MUST cause an `unexpected_message` alert and transition to ERROR.
- **EN-TLS-051** The engine MUST compute the transcript hash over all handshake messages exactly as RFC 8446 §4.4.1, including the synthetic message_hash after HRR.
- **EN-TLS-052** The engine MUST enforce a handshake timeout (`TLS_HS_TIMEOUT_MS`, default 10000 ms) from handshake start to C/S_CONNECTED, aborting with `EN_TLS_ERR_TIMEOUT`.
- **EN-TLS-053** The engine MUST bound the total size of a single handshake message (`TLS_MAX_HS_MSG`, default 16384, maximum 65536 for large certificate chains) and abort with `EN_TLS_ERR_RESOURCE` and alert `handshake_failure` when exceeded.
- **EN-TLS-054** Finished verification MUST use a constant-time comparison.
- TLS 1.2 state machine (FEAT_TLS12): the RFC 5246 full handshake with ECDHE only, abbreviated handshake via session tickets (RFC 5077) only — no session-ID cache. Detailed table deferred to v0.2 (OI-TLS-09).

### 6.3 Extensions handled

| Extension | Client | Server |
|-----------|--------|--------|
| server_name (0) | send if host set SNI | parse; select credential set |
| max_fragment_length (1) | MAY send | MAY honor |
| status_request (5) | send if `TLS_OCSP_STAPLE` | send stapled response if host provisioned one |
| supported_groups (10), signature_algorithms (13), signature_algorithms_cert (50) | send | parse |
| application_layer_protocol_negotiation (16) | send host list | select |
| record_size_limit (28) | send | honor |
| pre_shared_key (41), psk_key_exchange_modes (45), early_data (42) | per §7–8 | per §7–8 |
| supported_versions (43), cookie (44), key_share (51) | send | parse |
| certificate_authorities (47) | — | MAY send in CertificateRequest |
| extended_master_secret (23), renegotiation_info (0xFF01) | TLS 1.2 only | TLS 1.2 only |

- **EN-TLS-055** The engine MUST ignore unknown extensions in ClientHello (server) and MUST abort with `unsupported_extension` on unsolicited extensions in server messages (client).
- **EN-TLS-056** As client the engine MUST include GREASE values (RFC 8701) unless `TLS_GREASE` is disabled; as server it MUST tolerate them.

## 7. Key schedule and session resumption

### 7.1 Key schedule

The RFC 8446 §7.1 key schedule (HKDF-Extract / Derive-Secret / HKDF-Expand-Label) is executed via
IF-TLS-CE (§14). Secrets are referenced by KS handles of class `EPHEMERAL_SECRET` (SEC §6).

```mermaid
flowchart TD
  PSK[PSK or 0] --> ES[Early Secret]
  ES --> BE[binder_key, c_e_traffic, e_exp_master]
  ES -->|Derive-Secret derived| HS[Handshake Secret]
  ECDHE[ECDHE shared secret] --> HS
  HS --> CHTS[c_hs_traffic / s_hs_traffic]
  HS -->|derived| MS[Master Secret]
  MS --> CATS[c_ap_traffic / s_ap_traffic]
  MS --> EMS[exporter_master]
  MS --> RMS[resumption_master -> ticket PSK]
```

- **EN-TLS-060** All TLS secrets (ECDHE shared secret, early/handshake/master secrets, traffic secrets, traffic keys/IVs, resumption and exporter secrets, PSKs) MUST reside only in KS ephemeral slots or CE-internal storage and MUST NOT be readable by the host, the host interface, or any debug/telemetry path.
- **EN-TLS-061** Each secret MUST be zeroized as soon as the RFC 8446 schedule no longer needs it (e.g., handshake secrets after both Finished; application traffic secret N after KeyUpdate to N+1), and all session secrets MUST be zeroized on session close or error.
- **EN-TLS-062** Key logging (SSLKEYLOGFILE-style) MUST NOT exist in production firmware; it MAY exist only when the device lifecycle state is `TEST` (SEC §9) and MUST be reported in MGT telemetry when active.
- Exporters (RFC 8446 §7.5 / RFC 5705): the engine MAY offer `TLS_EXPORT_KEYING_MATERIAL` returning derived bytes to the host; this is the sole controlled exception to EN-TLS-060 and outputs only exporter-derived values, never secrets themselves.

### 7.2 Resumption (PSK)

- **EN-TLS-063** The engine MUST support resumption via NewSessionTicket in both roles, with psk_dhe_ke as the default and only enabled-by-default mode; psk_ke MUST be selectable only by explicit host option `TLS_PSK_MODES`.
- **EN-TLS-064** As server, tickets MUST be self-encrypted with a Session Ticket Encryption Key (STEK) held in KS (non-exportable, AES-256-GCM), and the STEK MUST rotate at least every `TLS_STEK_ROTATE_S` (default 86400 s) with one previous STEK retained for decrypt only.
- **EN-TLS-065** Ticket lifetime MUST NOT exceed 7 days (604800 s) and defaults to 7200 s; the engine MUST reject tickets past lifetime or with obfuscated_ticket_age skew > 10 s.
- **EN-TLS-066** As client, cached tickets MUST be bound to (SNI, ALPN set, credential set, trust store ID) and MUST NOT be offered to a different server identity; the cache MUST be RAM-only unless the host enables persistence, in which case cached PSKs MUST be wrapped by a KS key before leaving secure RAM.
- **EN-TLS-067** PSK binders MUST be verified (server) before any use of the PSK, using constant-time comparison.
- **EN-TLS-068** The server MUST re-validate on resumption that the ticket's original peer authentication (client cert, if any) still satisfies the current socket's verify policy.
- External PSKs (host-provisioned, RFC 8446 §2.2 / RFC 9258 importer) are OPTIONAL; if supported they are provisioned via `CRED_IMPORT_PSK` (§12) into KS and are non-exportable.
- Client ticket cache default size: 16 entries (MGT-configurable); server sends 1 ticket after full handshake (`TLS_NUM_TICKETS`, 0–4).

## 8. 0-RTT (early data) policy

- **EN-TLS-070** 0-RTT MUST be disabled by default in both roles.
- **EN-TLS-071** As client, the engine MUST send early data only if the host set `TLS_EARLY_DATA=1` on the socket and supplied the early data via `send()` with the `MSG_TLS_EARLY` flag before connect completes; the engine MUST report to the host whether early data was accepted, and if rejected MUST NOT retransmit it automatically (the host decides).
- **EN-TLS-072** As server, the engine MUST accept early data only if the host enabled `TLS_EARLY_DATA` on the listening socket, and MUST enforce single-use tickets for 0-RTT using a device-wide anti-replay store (ticket identifier strike register) sized by `TLS_0RTT_REPLAY_ENTRIES` (default 1024); when the store is full or the device has rebooted since ticket issue, early data MUST be rejected (handshake continues 1-RTT).
- **EN-TLS-073** Early data delivered to a server host MUST be flagged (`MSG_TLS_EARLY` on `recv`) so the application can apply idempotency rules; `max_early_data_size` MUST be ≤ `TLS_MAX_EARLY_DATA` (default 16384).
- **EN-TLS-074** 0-RTT MUST NOT be used with TLS 1.2 and MUST NOT be accepted when the ticket was issued with a different ALPN, SNI or cipher suite.

## 9. SNI and ALPN

- **EN-TLS-080** As client, if the host sets `TLS_SNI` the engine MUST send it in server_name, and MUST use it (unless `TLS_VERIFY_NAME` overrides) as the reference identity for certificate name checks. IP literals MUST NOT be sent in SNI (RFC 6066).
- **EN-TLS-081** As server, the engine MUST select the credential set whose SNI pattern list matches the received server_name (exact, then single-label left-most wildcard), falling back to the socket's default credential set; if `TLS_SNI_STRICT` is set and nothing matches, it MUST abort with `unrecognized_name`.
- **EN-TLS-082** As client, the engine MUST abort with `no_application_protocol`-semantics error `EN_TLS_ERR_ALPN` if the server selects an ALPN value not in the offered list.
- **EN-TLS-083** As server, if the client offers ALPN and the socket has an ALPN list with no overlap, the engine MUST send `no_application_protocol`; if the socket has no ALPN list, the extension is ignored.
- Selected ALPN is readable via `TLS_GET_ALPN` after handshake. ALPN list: up to 8 protocols, each 1–255 bytes, total ≤ 256 bytes.
- ECH (Encrypted Client Hello) is not in v1 (OI-TLS-07).

## 10. Certificate validation

### 10.1 Path validation

- **EN-TLS-090** The engine MUST validate peer certificate chains per RFC 5280 §6 against the trust store bound to the socket (`TLS_TRUST_ID`), including signature, validity period, basicConstraints (cA, pathLen), keyUsage, extendedKeyUsage (serverAuth for servers, clientAuth for clients when present), and name constraints (permitted/excluded dNSName and iPAddress).
- **EN-TLS-091** The engine MUST reject any certificate with an unrecognized critical extension.
- **EN-TLS-092** Maximum chain depth (excluding trust anchor) MUST be enforced: default 4, configurable 1–8 (`TLS_VERIFY_DEPTH`).
- **EN-TLS-093** The engine MUST support DER-encoded X.509v3 certificates up to `TLS_MAX_CERT_LEN` (default 4096 bytes each) and MUST reject malformed DER (non-minimal lengths, trailing data) rather than attempt to repair it.
- **EN-TLS-094** The engine MUST perform server identity checking per RFC 6125 / RFC 9525: match the reference identity against subjectAltName dNSName (left-most label wildcard only) or iPAddress; CN fallback MUST NOT be used.
- Path building: the engine uses the order sent by the peer, then tries the trust store for an issuer match by subject + AKI/SKI. Intermediates are not fetched (no AIA chasing).
- Trust anchors are stored as certificates or as (subject, SPKI) pairs; anchor validity dates are not enforced (OI-TLS-06 asks whether to make this configurable).
- Pinning: optional per-socket SPKI SHA-256 pin set (`TLS_PIN_SPKI`, up to 4 pins); when set, at least one cert in the validated chain must match.

### 10.2 Verify modes

| `TLS_VERIFY_MODE` | Client role | Server role |
|---|---|---|
| 0 NONE | No peer validation (allowed only if MGT policy `ALLOW_INSECURE`=1; telemetry flagged) | Do not request client cert |
| 1 OPTIONAL | — (treated as REQUIRED) | Request; validate if sent; proceed if empty |
| 2 REQUIRED (default client) | Validate; fail on any error | Request; fail if absent or invalid |

- **EN-TLS-095** The default verify mode for client sockets MUST be REQUIRED; mode NONE MUST be refused with `EN_TLS_ERR_POLICY` unless device-wide MGT policy `ALLOW_INSECURE` is set.

### 10.3 Time source

- **EN-TLS-096** Validity checks MUST use the device trusted time (SEC §5.6 / MGT); if trusted time is not available the engine MUST apply `TLS_TIME_POLICY`: `STRICT` (default: fail with `EN_TLS_ERR_NO_TIME`), `BUILD_TIME_FLOOR` (treat "now" as max(firmware build time, last-known-good time stored in monotonic storage) and skip notAfter checks only), or `IGNORE` (only when `ALLOW_INSECURE`).
- [ASSUMPTION] Time is provided by the host via a management command (`MGT_SET_TIME`) and/or an on-device SNTP client (owned by L3/MGT). The engine treats host-set time as trusted (host is in the TCB for configuration — see SEC threat model). See OI-TLS-05.

### 10.4 Revocation

- **EN-TLS-097** As client, when `TLS_OCSP_STAPLE`=REQUIRE the engine MUST request status_request and MUST fail if no valid stapled OCSP response (RFC 6960, signed by the issuer or an authorized responder, within thisUpdate/nextUpdate) is received for the leaf.
- Default stapling policy is `PREFER` (request; validate if present; proceed if absent).
- Host-provisioned CRLs: the host MAY load DER CRLs into a trust store (`CRED_IMPORT_CRL`); the engine checks leaf and intermediates against loaded CRLs of the same issuer. The device does not fetch CRLs or perform live OCSP queries in v1.
- As server, the host MAY provision a stapled OCSP response per credential set (`CRED_SET_OCSP`), refreshed by the host.

### 10.5 Peer certificate reporting

- After handshake, the host can read the peer leaf certificate (DER), its SHA-256 fingerprint, the validated chain depth, and a verification-result bitmask (`TLS_GET_PEER_CERT`, `TLS_GET_VERIFY_RESULT`). These are public data and are exportable.

## 11. Client authentication / mutual TLS

- **EN-TLS-100** As server, when verify mode is OPTIONAL or REQUIRED the engine MUST send CertificateRequest with signature_algorithms and MAY send certificate_authorities from the trust store.
- **EN-TLS-101** As client, on CertificateRequest the engine MUST select the socket credential set whose key type satisfies the requested signature algorithms; if none matches it MUST send an empty Certificate (and the server decides).
- **EN-TLS-102** Client-certificate private-key operations (CertificateVerify) MUST be performed inside SEC using a KS key handle; the private key MUST NOT leave KS.
- **EN-TLS-103** Post-handshake client authentication (RFC 8446 §4.6.2) MUST NOT be offered or accepted in v1 (the client MUST NOT send post_handshake_auth; the server MUST NOT send post-handshake CertificateRequest).

## 12. Credential provisioning (host → device)

Credentials are organized as:

- **Credential set** (`CRED_ID`, 1–N): one private-key handle (KS) + leaf cert + optional intermediates + optional SNI pattern list + optional OCSP staple.
- **Trust store** (`TRUST_ID`, 1–M): ordered list of trust anchors + optional CRLs.
- **External PSK** (`PSK_ID`): identity + KS handle.

Proposed mailbox commands — **[PROPOSED → Host Software Interface Engineer, REG/40 + API/41]**. Layout of
the command envelope is owned by REG; only payloads are proposed here.

| Command | Payload in | Result | Notes |
|---------|-----------|--------|-------|
| `CRED_KEY_GENERATE` | key_type (u8: 1=P-256, 2=P-384, 3=Ed25519, 4=RSA-2048, 5=RSA-3072), usage flags (u16), persist (u8) | key_handle (u32), public key (SPKI DER) | Private key generated in SEC; never exported |
| `CRED_KEY_IMPORT_WRAPPED` | wrapping key ID, wrapped blob (SEC §6.5 format) | key_handle | Only for manufacturing/fleet import; plaintext private-key import is NOT supported in SECURED state |
| `CRED_CSR_CREATE` | key_handle, subject DN (DER), SAN list (DER) | PKCS#10 CSR (DER) | Signed inside SEC |
| `CRED_SET_CREATE` | cred_id, key_handle, leaf cert DER, intermediates DER[], SNI patterns[] | status | Engine checks that cert SPKI matches key_handle |
| `CRED_SET_OCSP` | cred_id, OCSP response DER | status | |
| `CRED_SET_DELETE` | cred_id | status | Optional delete of key (flag) |
| `TRUST_STORE_CREATE` / `TRUST_ADD_ANCHOR` / `TRUST_DELETE` | trust_id, cert or (subject, SPKI) DER | status | |
| `CRED_IMPORT_CRL` | trust_id, CRL DER | status | |
| `CRED_IMPORT_PSK` | psk_id, identity (≤255), wrapped PSK, hash (SHA-256/384) | status | Optional |
| `CRED_LIST` | — | list of IDs, key types, cert fingerprints, expiry | Public metadata only |

- **EN-TLS-110** The provisioning interface MUST NOT provide any command that returns private-key material, PSK material, or TLS secrets in plaintext or in a form unwrappable by the host.
- **EN-TLS-111** `CRED_SET_CREATE` MUST fail with `EN_TLS_ERR_CRED_MISMATCH` if the leaf certificate's public key does not match the key handle's public key.
- **EN-TLS-112** Credential and trust-store changes MUST NOT affect sessions already past ServerHello; they apply to new handshakes only.
- **EN-TLS-113** Provisioning commands that modify credentials MUST be authorized per SEC §6.6 (host privilege level `CRED_ADMIN`) and logged to MGT audit events.
- Persistence: credential sets and trust stores marked persistent are stored in device flash, integrity-protected (and private keys wrapped) per SEC §6.4.
- The factory device identity (DevID, SEC §7) is pre-provisioned as `CRED_ID 0` (read-only; cannot be deleted by the host).

## 13. Host socket API controls and errors

**[PROPOSED → Host Software Interface Engineer, API/41]** — option level `SOL_TLS`. Names are illustrative; numeric values to be assigned by API/41.

| Option | Type | Dir | Default | Description |
|--------|------|-----|---------|-------------|
| `TLS_ENABLE` | u8 | set | 0 | Enable TLS on this socket (before connect/listen) |
| `TLS_MIN_VERSION` / `TLS_MAX_VERSION` | u16 | set/get | 0x0304 / 0x0304 | 0x0303 allowed only with FEAT_TLS12 |
| `TLS_CIPHERSUITES` | u16[] | set/get | 1301,1302,(1303) | Ordered |
| `TLS_GROUPS` | u16[] | set/get | 001D,0017,(0018) | Ordered; first is initial key_share |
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
| `TLS_EARLY_DATA` | u8 | set | 0 | §8 |
| `TLS_EARLY_STATUS` | u8 | get | | 0 not sent, 1 accepted, 2 rejected |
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

Send/recv flags: `MSG_TLS_EARLY` (send early data / received data was early).

Socket shutdown semantics: `shutdown(SHUT_WR)` sends close_notify; `close()` sends close_notify then TCP FIN.

- **EN-TLS-120** All TLS options except `TLS_KEY_UPDATE`, gets, and `TLS_HANDSHAKE` MUST be rejected with `EN_TLS_ERR_STATE` once the handshake has started.
- **EN-TLS-121** A peer's close_notify MUST be reported to the host as orderly EOF (recv returns 0); a TCP FIN without close_notify MUST be reported as `EN_TLS_ERR_TRUNCATED` (not EOF).
- **EN-TLS-122** Every handshake or record failure MUST be reported to the host with a TLS error code (§13.1) plus, when applicable, the alert description sent or received.

### 13.1 Error codes

[PROPOSED → API/41] Mapping to API's errno space is owned by API/41 (suggest `errno = ECONNABORTED/ECONNRESET/EPROTO` + `SO_TLS_ERROR` detail).

| Code | Name | Meaning | Typical alert |
|------|------|---------|---------------|
| 0x00 | EN_TLS_OK | | |
| 0x01 | EN_TLS_ERR_CONFIG | invalid or inconsistent option | (none, local) |
| 0x02 | EN_TLS_ERR_STATE | option/operation not valid in state | none |
| 0x03 | EN_TLS_ERR_TIMEOUT | handshake timeout | none (TCP RST/close) |
| 0x04 | EN_TLS_ERR_PEER_ALERT | fatal alert received (detail = alert) | — |
| 0x05 | EN_TLS_ERR_PROTOCOL | decode/state violation | decode_error / unexpected_message / illegal_parameter |
| 0x06 | EN_TLS_ERR_NEGOTIATION | no common version/suite/group/sigalg | handshake_failure / protocol_version / insufficient_security |
| 0x07 | EN_TLS_ERR_CERT_VERIFY | peer chain invalid (detail = verify bitmask) | bad_certificate / unknown_ca / certificate_expired / certificate_revoked / unsupported_certificate |
| 0x08 | EN_TLS_ERR_NAME_MISMATCH | peer identity mismatch | bad_certificate |
| 0x09 | EN_TLS_ERR_NO_TIME | no trusted time under STRICT | internal_error (EN-TLS-131) |
| 0x0A | EN_TLS_ERR_BAD_MAC | record authentication failure | bad_record_mac |
| 0x0B | EN_TLS_ERR_ALPN | ALPN mismatch | no_application_protocol |
| 0x0C | EN_TLS_ERR_RESOURCE | out of sessions/memory/handshake buffer | internal_error |
| 0x0D | EN_TLS_ERR_CRYPTO | CE/KS failure (e.g., self-test fail, key handle invalid) | internal_error |
| 0x0E | EN_TLS_ERR_TRUNCATED | TCP closed without close_notify | — |
| 0x0F | EN_TLS_ERR_POLICY | operation forbidden by device policy | — |
| 0x10 | EN_TLS_ERR_CRED_MISMATCH | cert/key mismatch in provisioning | — |
| 0x11 | EN_TLS_ERR_NO_CRED | no credential set for role/SNI | unrecognized_name / handshake_failure |
| 0x12 | EN_TLS_ERR_OCSP | required OCSP staple missing/invalid | bad_certificate_status_response |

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

- **EN-TLS-130** The engine MUST send the most specific alert in RFC 8446 §6.2 for the detected condition, as mapped in §13.1, then close the TCP connection; in TLS 1.3 all error alerts are fatal.
- **EN-TLS-131** Alerts MUST NOT disclose additional information (no free text); for time-source failures and local resource failures the engine MUST send `internal_error`.
- **EN-TLS-132** The engine MUST treat any received alert other than close_notify and user_canceled as fatal in TLS 1.3; user_canceled MUST be followed by close_notify handling.
- **EN-TLS-133** The engine MUST rate-limit warning-level alerts in TLS 1.2 (abort after 4 consecutive warnings without progress) to prevent alert-flood DoS.

## 15. Interfaces to other blocks

Interface naming and descriptor conventions are owned by IFC/01 (not yet available — **[ASSUMPTION]**: interfaces are named `IF-<A>-<B>`, request/response message passing over on-chip queues, each message tagged with a session ID).

### 15.1 IF-TLS-TCP — TLS ↔ TCP boundary **[PROPOSED → Protocol Stack Engineer, TCP/21] — COORDINATION ITEM**

TLS is a byte-stream transform layered over the TCP engine's reliable stream; TCP is unaware of record boundaries.

```
interface IF-TLS-TCP {
  // TCP -> TLS (upcalls)
  event  tcp_established(conn_id: u32, role: enum{ACTIVE, PASSIVE});
  event  tcp_rx_data(conn_id: u32, buf: BufRef, len: u32);   // in-order ciphertext; ownership passes to TLS
  event  tcp_rx_fin(conn_id: u32);
  event  tcp_reset(conn_id: u32, reason: u8);
  event  tcp_tx_space(conn_id: u32, bytes_free: u32);        // send-buffer credit
  // TLS -> TCP (downcalls)
  cmd    tcp_tx_data(conn_id: u32, buf: BufRef, len: u32, flags: {PUSH}) -> status; // ciphertext
  cmd    tcp_rx_credit(conn_id: u32, bytes: u32);            // TLS consumed bytes; opens TCP rcv window
  cmd    tcp_shutdown_wr(conn_id: u32);                      // after close_notify sent
  cmd    tcp_abort(conn_id: u32);                            // RST after fatal alert
  cmd    tcp_set_nodelay(conn_id: u32, on: bool);
}
```

Required properties (proposed for TCP/21 to adopt):

- **EN-TLS-140** The engine MUST NOT advertise receive credit to TCP beyond its free TLS receive-buffer space (one max record + 5-byte header + AEAD expansion minimum), so the TCP receive window reflects TLS back-pressure.
- **EN-TLS-141** The engine MUST support ciphertext arriving in arbitrary fragmentation (records split across or coalesced within `tcp_rx_data` events).
- TCP-side expectations (to be confirmed by TCP/21): in-order exactly-once delivery; `BufRef` from the buffer manager (MEM/13) so TLS decrypts in place where the CE supports it; a connection's TLS association is created on `connect()/listen()` with `TLS_ENABLE` set, before `tcp_established`; TCP keeps a per-connection `tls_ctx` index; 0-RTT client requires TCP to permit queuing data with SYN (TFO, if TCP/21 supports it) or immediately after ESTABLISHED.

### 15.2 IF-SOCK-TLS — socket dispatcher ↔ TLS **[ASSUMPTION ARCH/00, API/41]**

Plaintext stream to/from host: `sock_tx(conn_id, BufRef, len, flags)`, `sock_rx(conn_id, BufRef, len, flags{EARLY})`, `sock_event(conn_id, {HS_DONE, EOF, ERROR(code, alert)})`, `sock_setopt/getopt(conn_id, opt, value)`. Socket dispatcher maps socket handles to conn_id.

### 15.3 IF-TLS-CE — crypto offload (owned by SEC/31 §4; summarized)

TLS uses CE operations: `AEAD_SEAL/AEAD_OPEN` (key handle, nonce, AAD=record header, in/out BufRef), `HASH_INIT/UPDATE/FINAL/CLONE` (transcript; clone needed for Finished and CertificateVerify), `HKDF_EXTRACT`, `HKDF_EXPAND_LABEL` (output to a new KS handle, or to a public buffer only for exporter / Finished verify_data), `ECDH_KEYGEN`, `ECDH_DERIVE` (output to KS handle), `SIGN` (KS private key handle, digest), `VERIFY` (public key, digest, sig), `RNG_GET`.

- **EN-TLS-142** The engine MUST access all key material only by KS handle through IF-TLS-CE/IF-TLS-KS; it MUST NOT hold plaintext key bytes in general-purpose firmware RAM except where SEC §4 explicitly permits (none in v1).
- **EN-TLS-143** The engine MUST tolerate asynchronous CE completion and MUST process records of one session in order.
- Bulk-path note: for line rate, record AEAD SHOULD be performed by an inline CE channel operating on MEM buffers (no copies). Throughput target in §16.

### 15.4 IF-TLS-TIME, IF-TLS-MGT

`time_now() -> {utc_seconds: u64, trusted: bool, source: enum}`; MGT receives counters (handshakes ok/fail by reason, resumptions, 0-RTT accepted/rejected, alerts sent/received by type, KeyUpdates) and audit events (credential changes, insecure-mode use).

## 16. Resource limits and memory **[ASSUMPTION — MEM/13 budget not yet defined]**

| Parameter | Baseline (1G) | Notes |
|-----------|---------------|-------|
| Max concurrent TLS sessions (`TLS_MAX_SESSIONS`) | 64 | ≤ TCP connection table size |
| Max concurrent handshakes (`TLS_MAX_HANDSHAKES`) | 8 | Bounded by PKA throughput; excess queued, then `EN_TLS_ERR_RESOURCE` |
| Per-session steady-state state | ≤ 512 B control + KS handles | excludes buffers |
| Per-session RX buffer | 1 record (16 KiB + 261 B), or record_size_limit-derived |
| Per-session TX buffer | 1 record (16 KiB + 261 B), shared pool allowed |
| Handshake scratch (per active handshake) | ≤ 24 KiB (cert chain parse, transcript) | |
| Client ticket cache | 16 × ≤ 512 B | |
| 0-RTT anti-replay store | 1024 × 16 B | |
| Credential sets / trust anchors | 16 / 64 | |
| Throughput target | 1 Gb/s aggregate AES-GCM bulk, full duplex | 10G option: 10 Gb/s (CE requirement in SEC) |
| Handshake rate target | ≥ 50 full ECDHE-P256+ECDSA handshakes/s; ≥ 200 resumptions/s | depends on PKA |

- **EN-TLS-150** The engine MUST enforce all limits in this section deterministically and fail new handshakes with `EN_TLS_ERR_RESOURCE` (never by corrupting or stalling established sessions).
- **EN-TLS-151** Handshake memory MUST be reclaimed when a session reaches CONNECTED, CLOSED or ERROR.
- **EN-TLS-152** The engine MUST bound per-peer pre-authentication work: at most `TLS_MAX_HANDSHAKES` concurrent server handshakes, and HRR cookie support SHOULD be enabled when the handshake queue exceeds 75 %.

## 17. Conformance and test requirements (inputs to VER/50)

- **EN-TLS-160** The implementation MUST pass the BoringSSL BoGo runner TLS 1.3 test suite subset applicable to the supported features (list maintained in VER/50), and tlsfuzzer scripts for TLS 1.3 (and 1.2 if FEAT_TLS12).
- **EN-TLS-161** Crypto primitives MUST pass Project Wycheproof vectors for AES-GCM, ChaCha20-Poly1305, ECDSA, ECDH (P-256, P-384, X25519), RSA-PSS and HKDF, and NIST CAVP/ACVP vectors where the algorithm is FIPS-approved.
- **EN-TLS-162** Interoperability MUST be demonstrated in both roles against current OpenSSL, BoringSSL, wolfSSL, mbedTLS, and Go crypto/tls, covering each MUST suite × group × sigalg, resumption, HRR, KeyUpdate, mTLS, ALPN, SNI, and 0-RTT (enabled and rejected).
- **EN-TLS-163** The certificate validator MUST pass a path-validation test corpus (e.g., x509-limbo or NIST PKITS subset) with results documented per test.
- **EN-TLS-164** The record and handshake parsers MUST be fuzzed (coverage-guided, on the firmware model) with no crashes, hangs or memory-safety violations in ≥ 24 CPU-hours per release.
- **EN-TLS-165** Every requirement ID in this file MUST map to at least one test in VER/50's conformance matrix.
- Negative tests: version downgrade, sentinel tampering, truncated records, oversize records, bad MAC, unexpected messages per state, replayed 0-RTT, expired/mismatched tickets, AEAD limit KeyUpdate trigger, close without close_notify.

## 18. Open issues

| ID | Issue | Needs |
|----|-------|-------|
| OI-TLS-01 | TLS↔TCP boundary (§15.1 IF-TLS-TCP) is a proposal; need TCP/21 to accept or counter-propose: buffer ownership, credit/window coupling, TFO support for 0-RTT, Nagle/coalescing ownership. | Protocol Stack Engineer |
| OI-TLS-02 | Socket options (§13), error codes (§13.1) and credential-provisioning commands (§12) need numeric assignment, errno mapping, and placement in API/41 / REG/40 / MGT/42. Who owns the `CRED_*` mailbox commands: REG (transport) + TLS (semantics) is proposed. | Host Software Interface Engineer |
| OI-TLS-03 | ChaCha20-Poly1305: SHOULD in software or require CE hardware? Affects gate count vs. throughput. | Hardware Engineer, Project Lead |
| OI-TLS-04 | Post-quantum hybrid X25519MLKEM768: include as MAY in v1 (adds ~2.4 KB ClientHello key_share, ML-KEM engine) or defer to v2? | Project Lead / Scott |
| OI-TLS-05 | Trusted time source: host-set via MGT vs on-device SNTP vs both; is the host trusted for time? | Host SW Interface Engineer, Protocol Stack Engineer, Scott |
| OI-TLS-06 | Enforce trust anchor expiry (configurable)? | Project Lead |
| OI-TLS-07 | ECH (IETF TLS Encrypted Client Hello) and certificate compression (RFC 8879) deferred to v2? Compression would cut handshake buffer needs. | Project Lead |
| OI-TLS-08 | Memory budget in §16 is assumed; needs MEM/13 confirmation, especially 64 sessions × ~33 KiB buffers ≈ 2.1 MiB. | Hardware Engineer |
| OI-TLS-09 | TLS 1.2 detailed state table deferred to v0.2; confirm TLS 1.2 is wanted at all for v1. | Project Lead / Scott |
| OI-TLS-10 | Block decomposition and interface notation (ARCH/IFC) not yet published; IF names and IDL style here are assumptions. | Systems Architect |
| OI-TLS-11 | Is a host-side "TLS bypass" (host terminates TLS itself over a raw device TCP socket) supported? If yes, no requirement here changes, but API/41 should document it. | Host SW Interface Engineer |
