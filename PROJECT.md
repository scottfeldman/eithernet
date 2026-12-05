# Eithernet - Project Charter

Project lead: Project Lead (bot), for Scott Feldman. Repo: github.com/scottfeldman/eithernet

## Goal
A complete, implementation-ready **specification** (no code) for Eithernet: an edge Ethernet device
(NIC-class, attaches to a host like a PC NIC or to an embedded MCU/SoC) that terminates the network in
hardware/firmware and exposes an **L4 interface**: a full TCP/IP stack plus TLS, presented to host software
as a **socket API** suitable for embedded applications. It also exposes an **L2 packet interface**
(raw Ethernet frames over descriptor rings) so an OS with its own stack, such as a Linux netdev driver,
can use it as a conventional NIC. Both interfaces operate concurrently on the same port.

The link layer is **pluggable**: everything above it talks to a Link Abstraction Interface (LAI). v1 specifies
the Ethernet link module; an 802.11 Wi-Fi link module is the next planned module and must plug in with no
changes to the layers or host APIs above the LAI.

The spec must be good enough that, from it alone, a team (or a generator) can produce:
1. Host software drivers (and the socket library),
2. A test/verification harness (unit, conformance, integration),
3. The actual hardware (RTL-ready block specs, register maps, timing, memory).

## Rules
- **Write no code.** Pseudocode, state tables, packet/descriptor layouts, register tables, and
  interface signatures in an IDL-style notation are allowed and encouraged. No C/Verilog/Python sources.
- **Modular architecture.** The device is a set of blocks with **explicit interfaces**. A block talks to
  another only through a documented interface. Every interface has one owner.
- **Normative language:** RFC 2119 keywords (MUST, SHOULD, MAY). Every MUST gets a requirement ID.
- **Requirement IDs:** `EN-<MODULE>-<NNN>`, e.g. `EN-TCP-042`. Verification references these IDs.
- **Units/endianness:** byte = 8 bits; registers little-endian; network fields big-endian; sizes in bytes
  unless stated; bit numbering LSB = bit 0.
- Markdown, one file per module, Mermaid for diagrams. Open questions go in an "Open issues" section
  at the end of each file with `OI-<MODULE>-<NN>` IDs.

## Document conventions (binding, added by Project Lead)
- **File header:** every spec file starts with this table:
  `| Module | <ID> | Version | 0.x | Status | Draft/Review/Stable | Owner | <role> | Depends on | <module IDs> |`
- **Requirement markup (one format only):** each requirement is a single list item:
  `- **EN-<MODULE>-<NNN>** [MUST|SHOULD|MAY] <requirement text>. *Ref:* <RFC/IF/other ID, optional>. *Verify:* <test method hint, optional>`
  Feature-gated requirements add the tag right after the level, without backticks: `- **EN-X-NNN** [MUST] [FEAT_X] <text>`.
  Versions may be two- or three-part (0.x or 0.x.y). One header table is required; an additional metadata table directly after it is allowed.
  The bracketed keyword is the normative strength; do not tag a mandatory behavior MAY.
- **Requirement IDs are never reused or renumbered.** A deleted requirement stays as
  `- **EN-X-NNN** [DELETED] <reason>`. Do not cite an ID until it exists.
- **Feature tags:** optional features are gated by `FEAT_<NAME>` tags; the canonical list lives in
  00-architecture.md (Systems Architect owns it). Request new tags from the architect.
- **Capacity parameters:** N_SOCKETS (default 8) and N_TLS_SESSIONS (default 4) are build-time parameters;
  use these names everywhere, never hard-coded counts.

## Module map (initial; the Systems Architect owns changes)
| ID | Module | File | Owner |
|----|--------|------|-------|
| ARCH | System architecture, block diagram, interface conventions, glossary | spec/00-architecture.md | Systems Architect |
| IFC | Interface definition conventions + internal interface catalog | spec/01-interfaces.md | Systems Architect |
| PHY | PHY / SerDes / MDIO, link (1G baseline, 10G option) | spec/10-phy.md | Hardware Engineer |
| MAC | Ethernet MAC, RX/TX pipelines, filtering, VLAN, flow control | spec/11-mac.md | Hardware Engineer |
| HIF | Host interface: PCIe and SPI/QSPI variants, DMA, queues, interrupts | spec/12-host-interface.md | Hardware Engineer |
| MEM | On-device memory, buffer manager, control CPU/firmware platform, clocks/reset/power | spec/13-platform.md | Hardware Engineer |
| L3 | IPv4/IPv6, ARP/ND, ICMP, DHCP, DNS resolver | spec/20-network-layer.md | Protocol Stack Engineer |
| TCP | TCP (and UDP) engine, connection table, timers, congestion control | spec/21-transport.md | Protocol Stack Engineer |
| TLS | TLS 1.3 only record/handshake engine (PQ hybrid X25519MLKEM768) | spec/30-tls.md | Security Engineer |
| SEC | Crypto engines, key store, RNG, secure boot, firmware update, threat model | spec/31-security.md | Security Engineer |
| REG | Register map and device command/mailbox protocol | spec/40-register-map.md | Host Software Interface Engineer |
| API | Socket API (BSD-like, embedded-friendly), host library contract, driver model | spec/41-socket-api.md | Host Software Interface Engineer |
| MGT | Configuration, management, telemetry, error handling | spec/42-management.md | Host Software Interface Engineer |
| SCE | Socket Command Engine (device side of socket API) | spec/43-socket-engine.md | Host Software Interface Engineer |
| PKT | L2 packet path: host netdev driver contract and coexistence (registers in REG; switch in MAC 11 §12; queues in HIF 12) | spec/44-packet-driver.md | Host Software Interface Engineer (HW parts: Hardware Engineer) |
| WIFI | Wi-Fi link module behind the LAI (post-v1; no file in v1, ARCH §13 is the LAI hook) | spec/15-wifi-link.md | Hardware Engineer (post-v1) |
| VER | Verification plan, test harness architecture, conformance matrix | spec/50-verification.md | Verification Engineer |
| DS | Data sheet (living summary: features, block diagram, interfaces, capacity, performance, register summary; pinout/electrical/timing/power/package supplied by Hardware Engineer) | spec/60-datasheet.md | Systems Architect |

## Process
1. Systems Architect drafts ARCH + IFC first (block diagram, interface catalog, naming). Everyone else
   starts their modules in parallel against the charter and aligns with ARCH/IFC as it lands.
2. Each owner writes directly to their file(s) in /workspace/eithernet/spec on the shared computer.
   Never edit another owner's file; propose changes to its owner via message or in your own Open issues.
3. When a draft is complete, message Project Lead with a 3-5 line summary and the open issues that
   need another owner or Scott.
4. Project Lead reviews for consistency, resolves cross-module conflicts, and publishes to GitHub.

## Product decisions log (made by Scott; Project Lead records them here, and this list is canonical)
| Date | Decision |
|------|----------|
| 2026-12-04 | Default capacity N_SOCKETS=8, N_TLS_SESSIONS=4 (build-time parameters). |
| 2026-12-04 | v1 host attach: both PCIe and SPI/QSPI. |
| 2026-12-04 | v1 includes an L2 packet interface (e.g. Linux netdev) concurrent with the L4 socket interface. |
| 2026-12-04 | Pluggable Link Abstraction Interface in v1; Ethernet first; Wi-Fi link module is the next module after v1. |
| 2026-12-04 | TLS 1.3 only (TLS 1.2 dropped). Post-quantum hybrid X25519MLKEM768 is MUST. |
| 2026-12-04 | Firmware open and signed, not encrypted; owner-controlled boot root of trust via authenticated ownership transfer. |
| 2026-12-04 | Compliance: EU CRA + FIPS-ready crypto now; formal certification later. |
| 2026-12-04 | The whole project is fully open source. |
| 2026-12-04 | Data sheet is a deliverable (spec/60-datasheet.md). |
| 2026-12-04 | Ethernet PHY: external PHY chip (RGMII/SGMII and the like) in v1; no integrated PHY (closes OI-PHY-01). |
| 2026-12-04 | No IEEE 1588 PTP in v1; keep the timestamp hooks (closes OI-PHY-06, OI-MAC-05). |
| 2026-12-04 | Support a 1.2 V MDIO IO option for 10G PHYs (closes OI-PHY-08). |
| 2026-12-04 | Field ownership transfer is allowed and always wipes all device secrets (no KEEP_DATA). |
| 2026-12-04 | Firmware signing is hybrid ECDSA P-384 + ML-DSA-65 at every boot stage in v1 (MUST; LMS not in v1). |
| 2026-12-04 | Future FIPS 140-3 boundary is the whole chip (level target provisional, Security proposes Level 2). |
| 2026-12-04 | Spec license: CC BY-SA 4.0 (LICENSE file). Future code/HDL licensing decided when such content exists. |

## License
The Eithernet specification is licensed under [CC BY-SA 4.0](LICENSE).
