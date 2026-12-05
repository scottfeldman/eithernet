# 10 - PHY / SerDes / MDIO, Link (PHY)

| Module | PHY | Version | 0.4 | Status | Draft | Owner | Hardware Engineer | Depends on | ARCH, IFC, MAC, MEM, REG, MGT, VER |
|---|---|---|---|---|---|---|---|---|---|

| Field | Value |
|---|---|
| File | spec/10-phy.md |
| Requirement / OI IDs | `EN-PHY-NNN` / `OI-PHY-NN` |
| Aligned with | ARCH (00) v0.9, IFC (01) v0.9, MAC (11) v0.5, MEM (13) v0.4, REG (40) v0.2, VER (50) v0.5 |
| Consumed by | MAC (11), MGT (42), VER (50), DS (60) |
| Interfaces owned | IF-01 `phy_mac`, IF-02 `phy_mgmt` (IFC catalog). Consumed: IF-18 `cfg`, IF-19 `evt`, IF-20 `trace`, IF-21 `crp`, IF-26 `cpu_irq`; SFP management by MGT over IF-27 `i2c` |
| Feature tags | `FEAT_10G` (= build `PHY_CFG=10G`), `FEAT_EEE`, `FEAT_FEC` (requires `FEAT_10G`), `FEAT_JUMBO` (frame size only) |
| Last updated | 2026-12-04 |

## 0. Conventions used in this document

- RFC 2119 / RFC 8174 keywords. Every MUST / SHOULD / MAY statement carries an ID. Format per PROJECT.md:
  `- **EN-PHY-NNN** [MUST|SHOULD|MAY] text. *Ref:* source. *Verify:* method.`
- ID blocks: 001-029 general/build options; 030-059 IF-01 phy_mac; 060-099 PCS/SerDes; 100-129 autonegotiation;
  130-159 link state machine; 160-199 MDIO/management; 200-219 interrupts; 220-239 loopback/test;
  240-259 EEE; 260-279 timing/electrical; 280-299 error handling; 300-319 DFT and datasheet-facing items.
- Units and bit order per charter: bytes, LSB = bit 0, registers little-endian. On the wire, Ethernet transmits
  each octet LSB first; lane 0 of a multi-byte data bus is the octet transmitted first.
- Common hardware conventions (valid/ready handshake, clock/reset domain names, CSR access types `RW/RO/W1C/RC/SC`,
  reset values) are defined once in spec/13-platform.md §3 ("HW-CONV") and apply here.
- Interface IDs and names follow spec/01-interfaces.md (IFC v0.9); RTL signal names follow IFC §3.1
  (`<ifname>_<channel>_<signal>`, e.g. `phy_mac_rx_data`). Provisional names used by VER (50) map per IFC §4.3:
  `IF-PHY-MAC` = IF-01, `IF-PHY-MDIO` = IF-02. Clock names follow ARCH §8.1 (`clk_tx`, `clk_rx`, `clk_core`).
- No code: register tables, state tables, signal tables and pseudocode only.

## 1. Overview and scope

The PHY block is everything between the MAC's media-independent interface and the device pins that face the
network: the reconciliation/adaptation logic, PCS, PMA/SerDes (when integrated), the MDIO station-management
master used to drive an external PHY, the link state machine that decides "link up" for the rest of the device,
and the PHY-level test features (loopback, PRBS).

Product build options (selected by build parameter `PHY_CFG`, then by strap/OTP and CSR at run time):

| Build option | Line interface | Integrated logic | External part | Status |
|---|---|---|---|---|
| `PHY_CFG=1G_RGMII` (baseline A) | RGMII v2.0 to external 10/100/1000BASE-T PHY | RGMII adapter, MDIO master | 1000BASE-T PHY (e.g. any clause 22 RGMII PHY) | MUST |
| `PHY_CFG=1G_SGMII` (baseline B) | SGMII / 1000BASE-X over integrated 1.25 Gbaud SerDes | 8b/10b PCS (802.3 cl.36), cl.37 / SGMII AN, MDIO master | SGMII copper PHY or 1000BASE-X SFP | MUST |
| `PHY_CFG=10G` (option) | 10GBASE-R (SFI to SFP+) or USXGMII to external multi-rate PHY, over 10.3125 Gbaud SerDes; SGMII/1000BASE-X on the same lane | 64b/66b PCS (cl.49), USXGMII (Cisco ENG-46158) rate adaptation, cl.36 PCS, MDIO master | SFP+ module or USXGMII PHY | SHOULD (option) |
| Integrated 1000BASE-T PHY | twisted pair | n/a | n/a | Not in v1 (OI-PHY-01) |

Rationale for baseline: an external RGMII PHY is the lowest-risk, lowest-cost attach for embedded boards and
keeps the analog BASE-T front end out of the device; SGMII gives the same function with 4 pins and is required
for SFP and for the 10G build anyway (the SerDes exists there). Integrating BASE-T analog is a large-area
decision deferred to Scott (OI-PHY-01).

Mode selection at reset. PLT latches the `IF_MODE[2:0]` strap (with OTP override) at POR (MEM 13 §10.1) and hands
the effective value to the PHY, which loads `PHY_CTRL.IF_MODE` from it; firmware MAY change the mode later.

| Effective `IF_MODE` strap (MEM 13 §10.1) | Build option | `PHY_CTRL.IF_MODE` reset value | Run-time alternatives (firmware) |
|---|---|---|---|
| 000 | `1G_RGMII` | 0 RGMII | none |
| 001 | `1G_SGMII` | 1 SGMII | 2 1000BASE-X |
| 010 | `10G` (`FEAT_10G`) | 3 10GBASE-R | 1 SGMII, 2 1000BASE-X, 4 USXGMII |
| other, or a mode the build lacks | fallback | 0 RGMII if present, else 1 SGMII (`PLT_STRAP_STATUS.IF_FALLBACK` = 1) | - |

- **EN-PHY-007** [MUST] The PHY MUST load `PHY_CTRL.IF_MODE` from the effective `IF_MODE` strap per the table above,
  before `rst_link_n` is released, and MUST fall back as shown when the strap names an absent mode. *Ref:* MEM 13
  §10.1 (EN-MEM-300); ARCH OI-ARCH-18. *Verify:* BLK strap tests; DFT-12 readout.
- **EN-PHY-008** [MUST] `FEAT_FEC` MUST only be built together with `FEAT_10G`, and `PHY_ID` MUST report which of
  `FEAT_10G`, `FEAT_EEE` and `FEAT_FEC` are present. *Ref:* ARCH §2. *Verify:* build-configuration review; DFT-12.
- **EN-PHY-009** [MUST] The PHY MUST NOT implement 10GBASE-KR (IEEE 802.3 Clause 72 link training or Clause 73
  backplane autonegotiation) in v1; a `FEAT_10G` build MUST attach as 10GBASE-R over SFP+/SFI or as USXGMII only.
  *Ref:* Project Lead 2026-12-04 (OI-PHY-07 closed). *Verify:* build-configuration review; no cl.72/73 logic in the
  RTL inventory.

Out of scope: half-duplex and CSMA/CD (full duplex only, EN-PHY-005); BASE-T DSP; 2.5G/5GBASE-T (USXGMII carries
them if the external PHY supports them, but v1 only validates 10M/100M/1G/10G); 25G+; PTP timestamping (hook only,
OI-PHY-06, with Scott via Project Lead); 10GBASE-KR Clause 72 training and Clause 73 backplane autonegotiation
(EN-PHY-009; the 10G attach is SFP+/SFI or USXGMII only).

- **EN-PHY-001** [MUST] Every build MUST support 1000 Mb/s full-duplex operation. *Ref:* Project Lead working assumption "1GbE baseline". *Verify:* build-configuration review; CONF.
- **EN-PHY-002** [MUST] The `1G_RGMII` and `1G_SGMII` builds MUST also support 100 Mb/s and 10 Mb/s full-duplex
  operation through the external PHY (RGMII 25 MHz / 2.5 MHz clocking; SGMII 10x / 100x symbol replication). *Ref:* design; RGMII v2.0; SGMII spec 1.8. *Verify:* build-configuration review; CONF.
- **EN-PHY-003** [MUST] The `10G` build MUST support 10GBASE-R (802.3 cl.49) at 10.3125 Gbaud and MUST also support
  SGMII/1000BASE-X on the same SerDes lane, selected at run time. *Ref:* Project Lead working assumption "10GbE option". *Verify:* build-configuration review; CONF.
- **EN-PHY-004** [SHOULD] The `10G` build SHOULD support USXGMII single-port (10G/5G/2.5G/1G/100M) to an external
  multi-rate PHY. *Verify:* build-configuration review; CONF.
- **EN-PHY-005** [MUST] Only full-duplex operation is supported. The PHY MUST advertise full-duplex abilities only
  and, if autonegotiation resolves to half duplex or to no common ability, MUST keep the link down and raise
  `PHY_INT_STATUS.AN_FAIL`. *Ref:* Project Lead 2026-12-04 (OI-PHY-02 resolved, pending Scott objection); MAC 11 §1
  (full duplex only). *Verify:* build-configuration review; CONF; BLK AN of a half-duplex partner.
- **EN-PHY-006** [MUST] One network port per device in v1. All PHY state, registers and interfaces are per port and
  are written with a port index `p = 0` so that a multi-port build is an instantiation, not a redesign. *Ref:* design; L3 LIF model (20 EN-L3-003). *Verify:* build-configuration review; CONF.

## 2. Block diagram

```mermaid
flowchart LR
  subgraph PHYBLK["PHY block (this document)"]
    direction LR
    RS["Reconciliation /<br/>XGMII-semantic adapter<br/>(lane align, /S/ /T/ /E/, LF/RF)"]
    RGA["RGMII adapter<br/>(DDR I/O, 10/100/1000,<br/>in-band status)"]
    P36["1000BASE-X / SGMII PCS<br/>8b/10b, cl.36 sync, cl.37 AN,<br/>SGMII rate replication"]
    P49["10GBASE-R PCS<br/>64b/66b, scrambler, block sync,<br/>BER monitor, rate match"]
    USX["USXGMII adapter<br/>(rate replication, AN word)"]
    PMA["SerDes / PMA<br/>1.25 / 10.3125 Gbaud,<br/>CDR, PRBS gen/chk"]
    LSM["Link state machine<br/>(LSM) + pause resolution"]
    MDIO["MDIO master<br/>cl.22 / cl.45, auto-poll"]
    CSR["PHY CSRs<br/>(IF-18 cfg target)"]
  end
  MAC["MAC (11)"] <-->|"IF-01 phy_mac<br/>64b XGMII-semantic + link sideband"| RS
  RS <--> RGA
  RS <--> P36
  RS <--> P49
  RS <--> USX
  USX <--> P49
  P36 <--> PMA
  P49 <--> PMA
  RGA <-->|"RGMII pins"| EXTPHY["External PHY"]
  PMA <-->|"SD_TX/RX p/n"| OPT["SFP/SFP+ or SGMII/USXGMII PHY"]
  MDIO <-->|"MDC/MDIO"| EXTPHY
  EXTPHY -->|"PHY_INT_N"| LSM
  P36 --> LSM
  P49 --> LSM
  MDIO --> LSM
  LSM -->|"link sideband"| RS
  MGT["MGT (42) / firmware"] -->|"IF-02 phy_mgmt"| CSR
  CSR --- MDIO
  CSR --- LSM
  PLT["PLT (13)"] -->|"IF-21 crp: clocks, resets, power"| PHYBLK
  LSM -->|"phy_irq (level)"| CPUIRQ["IF-26 cpu_irq (PLT) -> MGT firmware"]
  MGTI2C["MGT via IF-27 i2c (PLT)"] -.->|"SFP EEPROM / DDM"| OPT
```

## 3. Interfaces

All interfaces are defined in IDL-style notation. Direction is from the point of view of the named producer.
Handshake semantics for any `stream<>` follow IFC §3.3 HW_STREAM and HW-CONV (13 §3.1): a beat transfers on a rising clock edge where
both `valid` and `ready` are 1; `valid` MUST NOT depend combinationally on `ready`.

### 3.1 IF-01 `phy_mac` (owner: PHY)

A single XGMII-semantic, 64-bit, 8-lane internal bus is used for all speeds so the MAC has exactly one datapath.
The PHY's reconciliation adapter converts to/from GMII/RGMII/SGMII/USXGMII framing.

Physical-form note: IFC lists GMII/RGMII/SGMII/XGMII/USXGMII as the physical forms of IF-01. Those forms exist at the
device pins (X-01, §3.4). Inside the device this implementation uses one internal form for every mode: W = 64 bits
(IFC `XferBeat` with W = 64) at the line clock with a clock enable. This is conformant: IFC leaves W to the owner.

| Signal | Width | Dir | Clock | Description |
|---|---|---|---|---|
| `clk_tx` | 1 | PLT -> PHY, MAC | - | TX line clock: 156.25 MHz (`10G` build) or 125 MHz (1G builds). ARCH §8.1 `clk_tx`. |
| `phy_mac_tx_data` | 64 | MAC -> PHY | clk_tx | Lane *i* = bits [8i+7:8i]; lane 0 transmitted first. |
| `phy_mac_tx_ctrl` | 8 | MAC -> PHY | clk_tx | `ctrl[i]=1`: lane *i* is a control character (XGMII encoding: /I/ 0x07, /S/ 0xFB, /T/ 0xFD, /E/ 0xFE, /LI/ LPI 0x06, sequence 0x9C). |
| `phy_mac_tx_sop`, `phy_mac_tx_eop`, `phy_mac_tx_err` | 1 each | MAC -> PHY | clk_tx | IFC `XferBeat` framing flags: beat holds /S/, beat holds /T/, MAC requests error propagation (PHY sends /E/; IFC `tx_er`). Redundant with `ctrl` coding; PHY checks consistency (§12). |
| `phy_mac_tx_ce` | 1 | PHY -> MAC | clk_tx | Clock enable. MAC advances the TX beat only in cycles where `tx_ce=1`. Rate = line_rate / 64 bits. IFC: "credits none (MAC paces at line rate)". |
| `clk_rx` | 1 | PHY -> MAC | - | RX line clock, same nominal frequency as `clk_tx`; in SerDes builds the PHY re-times received data from the recovered clock to the local reference before IF-01 (rate-match FIFO), so `clk_rx` is a copy of the reference-derived clock (ARCH §8.1 `clk_rx`). |
| `phy_mac_rx_data` | 64 | PHY -> MAC | clk_rx | As TX. |
| `phy_mac_rx_ctrl` | 8 | PHY -> MAC | clk_rx | As TX. Errors are delivered as /E/ in the affected lane. |
| `phy_mac_rx_sop`, `phy_mac_rx_eop`, `phy_mac_rx_err` | 1 each | PHY -> MAC | clk_rx | Framing flags; `err` = IFC `rx_er` (any /E/ in the beat, or a detected line error inside the frame). |
| `phy_mac_rx_ce` | 1 | PHY -> MAC | clk_rx | Clock enable (beat valid). IFC: "ready_never_deasserted": the MAC has no `ready`; it MUST accept every beat. |
| `phy_mac_link_up` | 1 | PHY -> MAC | clk_rx (level) | LSM state = `LS_UP` or `LS_LPBK`. |
| `phy_mac_speed` | 3 | PHY -> MAC | clk_rx (level) | 0=10M, 1=100M, 2=1G, 3=2.5G, 4=5G, 5=10G, 6-7 reserved. Valid while `link_up=1`. IFC `speed[2:0]`. |
| `phy_mac_duplex` | 1 | PHY -> MAC | level | Always 1 (full duplex, EN-PHY-005); present for IFC conformance. |
| `phy_mac_pause_tx_en` | 1 | PHY -> MAC | level | Resolved 802.3x: MAC MAY transmit PAUSE (802.3 Table 28B-3), or forced by CSR. |
| `phy_mac_pause_rx_en` | 1 | PHY -> MAC | level | Resolved 802.3x: MAC honours received PAUSE. |
| `phy_mac_eee_en` | 1 | PHY -> MAC | level | EEE resolved by AN and enabled by CSR; MAC MAY request LPI. |
| `phy_mac_rx_lpi` | 1 | PHY -> MAC | clk_rx | Link partner is signalling LPI. |
| `phy_mac_tx_lpi` | 1 | PHY -> MAC | clk_tx | PHY TX is in LPI (quiet/refresh), echo of MAC request after PHY acceptance. |
| `phy_mac_link_epoch` | 4 | PHY -> MAC | level | Increments on every transition into `LS_UP`; lets MAC/NET detect a down-up glitch shorter than their sampling interval. |

```
interface phy_mac version 0.1 {
  id IF-01; owner PHY; binding HW_STREAM, WIRE; clock clk_tx (tx), clk_rx (rx);
  channel rx : PHY -> MAC stream XferBeat { credits ready_never_deasserted; error err per beat; }
  channel tx : MAC -> PHY stream XferBeat { credits none (paced by tx_ce); error err per beat; }
  signal link_up, speed[2:0], duplex, pause_tx_en, pause_rx_en, eee_en, rx_lpi, tx_lpi, link_epoch[3:0];
  type XferBeat struct { bits<64> data; bits<8> ctrl; bool sop; bool eop; bool err; }   // W = 64 in all modes
}
```

Clock-enable cadence (`phy_mac_tx_ce`, `phy_mac_rx_ce`): 10G at 156.25 MHz = every cycle; 1G at 125 MHz = 1 of 8 cycles;
100M = 1 of 80; 10M = 1 of 800; in the `10G` build at 156.25 MHz, 1G = 8 of 80 cycles (pattern generated by a
fractional accumulator; jitter of the enable pattern is absorbed by the adapter FIFO, §4.1).

- **EN-PHY-030** [MUST] The PHY MUST present received data to the MAC with a frame start /S/ only in lane 0 or lane 4,
  and MUST accept /S/ from the MAC in lane 0 or lane 4 (XGMII 64-bit alignment). *Ref:* 802.3 cl.46.3.1.2, cl.49.2.4. *Verify:* BLK with IF-01 BFMs.
- **EN-PHY-031** [MUST] The PHY MUST translate a GMII/RGMII/SGMII receive frame (preamble octets 0x55 then SFD 0xD5)
  into the XGMII-semantic form "/S/ 0x55 x6 0xD5 data... /T/", replacing the first preamble octet by /S/, and MUST
  perform the inverse translation on transmit. *Ref:* 802.3 cl.35, cl.46. *Verify:* BLK with IF-01 BFMs.
- **EN-PHY-032** [MUST] A GMII `RX_ER` during a frame, an 8b/10b code-group or disparity error, or a 64b/66b invalid
  block MUST be delivered to the MAC as /E/ in the affected lane(s) of the frame; outside a frame such events MUST be
  counted (§10) and MUST NOT create a frame. *Ref:* 802.3 cl.36.2.5.2, cl.49.2.13. *Verify:* BLK with IF-01 BFMs.
- **EN-PHY-033** [MUST] In 10GBASE-R and USXGMII modes the PHY MUST pass Local Fault / Remote Fault sequence ordered
  sets to the MAC unchanged in lane 0 (or 4) and MUST generate Local Fault toward the MAC while the PCS is not in block
  lock. In 1G modes the adapter MUST generate Local Fault toward the MAC while `link_up=0`, so the MAC sees one fault
  model for all speeds. *Ref:* 802.3 cl.46.3.4. *Verify:* BLK with IF-01 BFMs.
- **EN-PHY-034** [MUST] The sideband signals MUST change only while the datapath is idle or in fault, and
  `speed`/`pause_*_en`/`eee_en` MUST be stable at least 16 `clk_rx` cycles before `link_up` rises and until
  after it falls. *Ref:* design - lets MAC sample sideband with a 2-flop synchronizer (13 §6.3). *Verify:* BLK with IF-01 BFMs.
- **EN-PHY-035** [MUST] The PHY MUST deassert `tx_ce` (hold the MAC) for no more than 1 cycle in 8 more than the line
  rate requires, i.e. the enable pattern MUST deliver exactly line_rate bits per second averaged over any 1 µs window
  within +/-100 ppm of the reference. *Ref:* design - bounds MAC TX FIFO sizing (11 §9). *Verify:* BLK with IF-01 BFMs.

### 3.2 IF-02 `phy_mgmt` (owner: PHY)

Consumer: MGT firmware (42) on the device control processor; host access is indirect through MGT commands
(REG/MGT own the host encoding). Transport: the internal CSR bus IF-18 `cfg` (owned by PLT, 13 §4.3), plus the
interrupt line.

IFC IF-02 ops and their CSR realization (IFC: "A CSR-mapped realization is conformant"):

```
interface phy_mgmt version 0.1 {
  id IF-02; owner PHY; binding CSR (IF-18), WIRE (phy_irq on IF-26); clock clk_core;
  op mdio_read (in u8 port, in u8 dev, in u16 reg, in u8 clause) -> (Status st, out u16 val) ctx task;
  op mdio_write(in u8 port, in u8 dev, in u16 reg, in u16 val, in u8 clause) -> (Status st) ctx task;
  op an_config (in AnAdvert adv) -> (Status st);
  op link_ctl  (in LinkCmd cmd) -> (Status st);
  event link_change(LinkState s) coalesce;
  type AnAdvert  bits<16>;   // = AN_ADV register layout (§8)
  type LinkCmd   struct { u8 if_mode; bool an_en; u8 force_speed; bool pwrdn; u8 loopback; bool an_restart; }
  type LinkState struct { bool up; u8 speed; bool duplex; bool pause_tx; bool pause_rx; bool eee; u8 lsm_state; u8 epoch; }
}
```

| IFC op / event | CSR realization (§8) | Max latency (EN-IFC-017) | Status mapping |
|---|---|---|---|
| `mdio_read` / `mdio_write` | `MDIO_DATA` (write data or C45 address), then `MDIO_CMD` with START; poll `MDIO_STATUS.DONE` or take `MDIO_DONE` cause. A cl.45 read is issued as ADDR then READ (2 frames); `port` selects the PHY instance (v1: 0 only); `dev` = PHYAD (cl.22) or {PRTAD from `PHY_MDIO_PRTAD`, DEVAD} (cl.45) | 3 frames x 64 MDC + auto-poll wait = 128 µs at 2.5 MHz | `NO_ACK` -> `ST_TIMEOUT`; `BUSY_ERR` -> `ST_BUSY`; FIFO/CSR error -> `ST_HW_ERR` |
| `an_config` | write `AN_ADV`, then `PHY_CTRL.AN_RESTART` | 1 µs (register); AN completes per §5 | invalid ability combination (no FD bit set) -> `ST_INVAL` (`PHY_INT_STATUS.AN_FAIL` and no restart) |
| `link_ctl` | write `PHY_CTRL` fields | 1 µs | unsupported mode for build -> `ST_UNSUPP` (field reads back the old value) |
| `link_change` | `phy_irq` (IF-26) with cause `LINK_CHG`; state read from `PHY_STATUS`; coalescing = sticky W1C cause bit | <= 10 µs after `phy_mac_link_up` changes | - |

Firmware wraps the CSR sequence in a `ctx task` function; there is exactly one outstanding MDIO op per port (IFC).

- **EN-PHY-036** [MUST] All PHY configuration, status, MDIO and test functions MUST be reachable through block CSRs
  (§8) so that MGT firmware and, for debug, the host (through REG-defined indirection) need no side channel. *Ref:* IFC IF-02. *Verify:* BLK with IF-01 BFMs.

### 3.3 Other interfaces used (not owned)

| Interface | Owner | Use by PHY |
|---|---|---|
| IF-18 `cfg` | PLT (13 §4.3) | CSR target port, 4 KiB window, base address assigned by REG (40). |
| IF-21 `crp` | PLT (13 §4.4) | `clk_ref_phy` (125 / 156.25 MHz SerDes reference), `clk_tx`, `clk_core`; resets `rst_link_n` (PHY+MAC line side, ARCH 8.2 "link reset") and `rst_dev_n` (CSRs); `quiesce_req/ack`; power request/ack for power domain `PD_PHY` (ARCH 8.3 "PHY"). |
| IF-26 `cpu_irq` | PLT (13 §4.6) | PHY raises level request `phy_irq` (source `IRQ_PHY0`, 13 §9.4) to the PLT interrupt controller; MGT firmware services it and decides on host notification via IF-15/IF-23 (IFC EN-IFC-027). Resolves IFC OI-IFC-12. |
| IF-19 `evt` | MGT (42) | PHY reports link changes, AN failures, hi_ber and FIFO errors as `EvtRecord` (block = PHY, codes in §12). |
| IF-27 `i2c` | PLT (13 §4.7) | Not used by PHY. MGT reads SFP EEPROM/DDM (0xA0/0xA2) over IF-27 bus 0; PHY only exposes the SFP sideband pins (§3.4). |
| IF-20 `trace` | MGT (42) | Optional: LSM state changes and AN pages as trace events. |

### 3.4 Device pins (owner: PHY)

| Pin group | Pins | Build | Notes |
|---|---|---|---|
| RGMII | `RGMII_TXC`, `RGMII_TXD[3:0]`, `RGMII_TX_CTL`, `RGMII_RXC`, `RGMII_RXD[3:0]`, `RGMII_RX_CTL` | 1G_RGMII | 1.8 / 2.5 / 3.3 V IO bank (VDDIO_ETH) |
| SerDes | `SD_TX_P/N`, `SD_RX_P/N`, `SD_REFCLK_P/N` | SGMII, 10G | CML, AC-coupled |
| MDIO | `MDC` (out), `MDIO` (bidir, open-drain capable, external 1.5 kohm pull-up) | all | |
| PHY control | `PHY_RST_N` (out), `PHY_INT_N` (in, active-low, open-drain, internal pull-up) | all | |
| SFP sideband | `SFP_MOD_ABS` (in), `SFP_LOS` (in), `SFP_TX_FAULT` (in), `SFP_TX_DISABLE` (out), `SFP_RS0/RS1` (out) | SGMII, 10G | SFP EEPROM/DDM over IF-27 `i2c` bus 0 (PLT), policy in MGT (OI-PHY-05 closed) |

## 4. Functional requirements

### 4.1 Reconciliation and RGMII adapter

```mermaid
flowchart LR
  MACTX["IF-01 tx (64b, tx_ce)"] --> GBX["64->8/4 bit gearbox<br/>+ preamble restore"] --> TXF["TX adapter FIFO<br/>16 x 64b"] --> DDR["DDR output<br/>TXD[3:0] + TX_CTL"]
  RXP["RXD[3:0] + RX_CTL<br/>(RGMII_RXC domain)"] --> DDRI["DDR capture"] --> IBS["in-band status<br/>decode"] --> RXF["RX async FIFO<br/>32 x 10b"] --> GBXR["8->64 gearbox<br/>/S/ alignment lane 0/4"] --> MACRX["IF-01 rx"]
```

- **EN-PHY-060** [MUST] The RGMII adapter MUST implement RGMII v2.0 timing at 125 MHz (1G, DDR 4-bit), 25 MHz
  (100M, SDR nibbles on both edges repeated) and 2.5 MHz (10M), with TX_CTL/RX_CTL encoding TX_EN/TX_ER and
  RX_DV/RX_ER as XOR on the falling edge. *Ref:* RGMII v2.0 §3. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-061** [MUST] The adapter MUST provide a programmable internal TX clock delay (`PHY_CTRL.RGMII_TXID`,
  0 or 2.0 ns nominal, +/-0.5 ns) and RX clock delay (`PHY_CTRL.RGMII_RXID`), so the device works with PHYs and
  boards with or without "RGMII-ID" delays. Reset default: TXID=1, RXID=1. *Ref:* RGMII v2.0 §3.3. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-062** [SHOULD] The adapter SHOULD decode RGMII in-band status (link, speed, duplex sent during
  inter-frame) and expose it in `PHY_STATUS.IBS_*` as a second link source besides MDIO auto-poll. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-063** [MUST] The RX path MUST cross from `RGMII_RXC` (or recovered clock) into `clk_rx` through an
  asynchronous FIFO of at least 32 entries with Gray-coded pointers, and MUST handle +/-100 ppm per side
  (200 ppm total) by inserting or deleting idle octets only in the inter-frame gap, never inside a frame. *Ref:* 13 §6.3 CDC rules; 802.3 cl.35 / cl.46 clock tolerance. *Verify:* BLK with line-side BFM; CONF.

FIFO sizing rationale (EN-PHY-063): the largest frame is 9022 B tagged with `FEAT_JUMBO` (EN-ARCH-025); the FIFOs
are dimensioned for 9600 B as labeled design margin. A 9600-byte frame at 200 ppm accumulates 9600 x 200e-6 = 1.92 octets
of drift; with a 4-octet minimum gap preserved, 32 entries of one octet plus control give > 8x margin for the
synchronizer latency (3 cycles each side) and the 8-octet lane-alignment shift.

### 4.2 1000BASE-X / SGMII PCS (cl.36/37)

- **EN-PHY-064** [MUST] The PCS MUST implement 802.3 cl.36 8b/10b encode/decode, running disparity, comma
  detection and the cl.36 synchronization state machine (loss of sync after 4 invalid code-groups without
  intervening good pairs). *Ref:* 802.3 cl.36.2.5.2.6. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-065** [MUST] In SGMII mode at 100M/10M the PCS MUST replicate each octet 10x/100x on transmit and
  decimate on receive, and MUST present the decimated stream at the IF-01 `rx_ce` cadence. *Ref:* SGMII spec 1.8 §2. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-066** [MUST] The PCS MUST perform clock-rate compensation by inserting/deleting /I2/ ordered sets in the
  receive elastic buffer (depth >= 32 code-groups, centre-start). *Ref:* 802.3 cl.36.2.4.12. *Verify:* BLK with line-side BFM; CONF.

### 4.3 10GBASE-R PCS (cl.49) and USXGMII (`10G` build)

- **EN-PHY-067** [MUST] The 10GBASE-R PCS MUST implement 64b/66b encoding of all cl.49 block types, the
  self-synchronizing scrambler x^58 + x^39 + 1, the block-lock state machine (lock after 64 consecutive valid sync
  headers; loss after 16 invalid in 64), and the BER monitor (`hi_ber` when >= 16 invalid sync headers in 125 µs). *Ref:* 802.3 cl.49.2.6, 49.2.9, 49.2.13.2.2. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-068** [MUST] The PCS MUST include a 66:64 gearbox between the 161.13 MHz x 64-bit PMA interface and the
  156.25 MHz IF-01 domain, and a rate-match FIFO that deletes/inserts idles only in /I/ control blocks. *Ref:* 802.3 cl.49.2.4, 49.2.12. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-069** [MUST] The PCS MUST count errored blocks (`PCS_ERRBLK_CNT`) and BER events (`PCS_BER_CNT`) per
  802.3 cl.45 registers 3.33 semantics, saturating at all-ones. *Ref:* 802.3 cl.45.2.3.15. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-070** [SHOULD] USXGMII mode SHOULD support 10G/5G/2.5G/1G/100M by symbol replication (1x/2x/4x/10x/100x)
  over 10GBASE-R coding, with the USXGMII autonegotiation control word carrying link/speed/duplex from the external PHY. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-071** [MAY] With `FEAT_FEC` (requires `FEAT_10G`) the 10GBASE-R PCS MAY implement IEEE 802.3 Clause 74
  BASE-R FEC (2112,2080) shortened cyclic code, with FEC ability and request exchanged by the link partner's
  configuration (no cl.73 AN in v1), enabled by `PHY_CTRL2.FEC_EN` (reset 0 = off), corrected / uncorrected block
  counters `FEC_CORR_CNT` / `FEC_UNCORR_CNT`, and error indication toward the PCS when `PHY_CTRL2.FEC_ERR_IND` = 1. When
  FEC is off or absent the datapath and latency are unchanged. *Ref:* IEEE 802.3 cl.74; ARCH §2 `FEAT_FEC`.
  *Verify:* BLK with a cl.74 reference model; IOP with an FEC-capable SFP+ partner.

### 4.4 SerDes / PMA

- **EN-PHY-072** [MUST] The SerDes MUST support 1.25 Gbaud (SGMII/1000BASE-X) and, in the `10G` build,
  10.3125 Gbaud, from one reference clock: 125 MHz (1G builds) or 156.25 MHz (`10G` build), +/-100 ppm. *Ref:* 802.3 cl.36, cl.49; SFF-8431. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-073** [MUST] TX and RX polarity inversion MUST be independently programmable (`SERDES_CTRL.TX_POL`,
  `RX_POL`) to absorb board P/N swaps. *Ref:* design. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-074** [MUST] The SerDes MUST report CDR lock and signal-detect in `PHY_STATUS` and MUST hold the PCS in
  reset (forcing Local Fault toward MAC per EN-PHY-033) while CDR is unlocked. *Ref:* design. *Verify:* BLK with line-side BFM; CONF.
- **EN-PHY-075** [MUST] The SerDes MUST provide at least 4 TX presets (`SERDES_CTRL.TX_PRESET`) and MUST be
  configurable to meet the required ranges and compliance points of §15.5: IEEE 802.3 Clause 36 PMA at the 1G
  SFP or SGMII connector, and SFF-8431 SFI host at the SFP+ connector for `FEAT_10G`. Analog bias codes, the
  preset-to-voltage map, and CTLE/DFE ranges are [IP-DEPENDENT] and are filled at implementation; they MUST NOT
  relax those ranges or points. *Ref:* IEEE 802.3 cl.36, cl.49; SFF-8431; Project Lead 2026-12-04 (OI-PHY-04,
  OI-PHY-14 closed). *Verify:* characterisation against the cited compliance points; CONF.
- **EN-PHY-076** [MUST] This specification is SerDes-IP-agnostic. Any selected SerDes IP MUST meet EN-PHY-072..075
  and the required ranges and compliance points of §15.5. Values marked [IP-DEPENDENT] are implementation fill-ins
  and are not requirements of this specification; they MUST NOT be used to weaken a required range or point.
  *Ref:* Project Lead 2026-12-04 (OI-PHY-04, OI-PHY-14 closed). *Verify:* design review at IP selection.

## 5. Autonegotiation

| Mode | AN protocol | Link timer | Abilities exchanged | Result source |
|---|---|---|---|---|
| RGMII + external BASE-T PHY | cl.28 / cl.40 inside the PHY | n/a (PHY) | Programmed into PHY regs 4 / 9 by MGT via MDIO | MDIO auto-poll of BMSR (reg 1) + vendor status reg, or IBS |
| 1000BASE-X | cl.37 | 10 ms | FD, pause (sym/asym), remote fault | `AN_LP` register |
| SGMII | SGMII AN (cl.37 variant), PHY side reports | 1.6 ms | link, speed, duplex from PHY; device acks | `AN_LP` register |
| 10GBASE-R (SFP+) | none | n/a | fixed 10G FD; pause per CSR force | `PHY_CTRL.FORCE_PAUSE` |
| USXGMII | USXGMII AN word | 1.6 ms | link, speed, duplex, EEE | `AN_LP` register |

- **EN-PHY-100** [MUST] When `PHY_CTRL.AN_EN=1`, the PHY MUST run the AN protocol of the active mode as in the table
  above and MUST set `PHY_STATUS.AN_DONE` and raise `AN_DONE` interrupt cause on completion. *Ref:* 802.3 cl.37.3.1. *Verify:* BLK with AN partner model; IOP.
- **EN-PHY-101** [MUST] The PHY MUST resolve pause per 802.3 Table 28B-3 from local `AN_ADV.PAUSE/ASM_DIR` and the
  partner's abilities and MUST drive `pause_tx_en`/`pause_rx_en` accordingly, unless `PHY_CTRL.FORCE_PAUSE=1`, in
  which case the CSR values `PHY_CTRL.PAUSE_TX/RX` are used. *Ref:* 802.3 Annex 28B.3. *Verify:* BLK with AN partner model; IOP.
- **EN-PHY-102** [MUST] If AN does not complete within `LINK_TIMER.AN_TIMEOUT_MS` (default 3000 ms), the PHY MUST
  raise `AN_FAIL`, remain in `LS_AN`, and restart AN; it MUST NOT fall back to a forced speed unless
  `PHY_CTRL.AN_FALLBACK=1` (then: 1000BASE-X forced 1G FD). *Ref:* design. *Verify:* BLK with AN partner model; IOP.
- **EN-PHY-103** [MUST] Writing `PHY_CTRL.AN_RESTART=1` (self-clearing) MUST restart AN and force the LSM to `LS_AN`
  within 1 µs. *Ref:* 802.3 cl.22.2.4.1.7 analogue. *Verify:* BLK with AN partner model; IOP.
- **EN-PHY-104** [MUST] For an external BASE-T PHY, the PHY block MUST NOT write PHY registers on its own except the
  auto-poll reads (EN-PHY-163); advertisement programming is MGT's job through `mdio_c22/c45`. *Ref:* design - single writer. *Verify:* BLK with AN partner model; IOP.

## 6. Link state machine (LSM)

The LSM is the single authority for `link_up`. Inputs: PCS sync/block-lock, `hi_ber`, AN complete, auto-poll link
bit (external PHY), IBS link bit, `PHY_INT_N`, SFP `RX_LOS`/`MOD_ABS`, CSR controls.

```mermaid
stateDiagram-v2
  [*] --> LS_RESET
  LS_RESET --> LS_PWRDN: PHY_CTRL.PWRDN=1
  LS_RESET --> LS_DOWN: reset released and clocks stable
  LS_PWRDN --> LS_RESET: PWRDN=0
  LS_DOWN --> LS_AN: media_ok and AN_EN=1
  LS_DOWN --> LS_CHECK: media_ok and AN_EN=0
  LS_AN --> LS_CHECK: an_complete and resolve_ok
  LS_AN --> LS_AN: an_timeout (restart, AN_FAIL)
  LS_CHECK --> LS_UP: link_ok stable for LINK_TIMER.UP_DEBOUNCE_MS
  LS_CHECK --> LS_DOWN: not link_ok
  LS_UP --> LS_DOWN: not link_ok (no debounce)
  LS_UP --> LS_FAULT: remote_fault or hi_ber (10G)
  LS_FAULT --> LS_UP: fault cleared for 10 ms
  LS_FAULT --> LS_DOWN: not link_ok
  LS_DOWN --> LS_LPBK: LOOPBACK != NONE
  LS_UP --> LS_LPBK: LOOPBACK != NONE
  LS_LPBK --> LS_DOWN: LOOPBACK = NONE
```

| State | Code | `link_up` | Entry actions | Exit conditions |
|---|---|---|---|---|
| `LS_RESET` | 0 | 0 | PCS/SerDes in reset; `PHY_RST_N` sequencing (EN-PHY-131) | reset released and PLL/CDR ref stable |
| `LS_PWRDN` | 1 | 0 | SerDes powered down via IF-21 `pwr_req`; MDIO still operational | `PWRDN=0` |
| `LS_DOWN` | 2 | 0 | Local Fault to MAC; increment `LINK_DOWN_CNT` if came from UP/FAULT | `media_ok`: SFP present & no LOS, or CDR lock, or external-PHY link bit |
| `LS_AN` | 3 | 0 | (re)start AN; start AN timer | AN complete & resolution OK -> CHECK; timeout -> restart |
| `LS_CHECK` | 4 | 0 | start debounce timer | `link_ok` continuously for `UP_DEBOUNCE_MS` (default 10 ms; 0 allowed) |
| `LS_UP` | 5 | 1 | latch speed/pause/EEE; `link_epoch++`; `LINK_CHG` irq | `link_ok` lost -> DOWN immediately |
| `LS_FAULT` | 6 | 0 | 10G only: Remote Fault received or `hi_ber`; `FAULT` irq | fault clear 10 ms -> UP; link lost -> DOWN |
| `LS_LPBK` | 7 | 1 | loopback path selected (§9); speed = configured | `LOOPBACK=NONE` |

`link_ok` per mode: RGMII = auto-poll link bit AND (IBS link OR IBS disabled); SGMII = cl.36 sync AND SGMII AN
link bit; 1000BASE-X = sync AND AN complete (or AN disabled); 10GBASE-R = block lock AND NOT hi_ber; USXGMII =
block lock AND AN word link bit.

- **EN-PHY-130** [MUST] The LSM MUST implement the states, codes, entry actions and transitions of the table above
  and MUST expose the current state in `PHY_STATUS.LSM_STATE`. *Ref:* design. *Verify:* BLK LSM tests.
- **EN-PHY-131** [MUST] On leaving reset the PHY MUST assert `PHY_RST_N` low for `PHY_RST_CFG.ASSERT_MS`
  (default 10 ms, range 1-255) and then wait `PHY_RST_CFG.RELEASE_MS` (default 5 ms) before the first MDIO access. *Ref:* typical external-PHY datasheet reset timing; design. *Verify:* BLK LSM tests.
- **EN-PHY-132** [MUST] Link loss MUST be signalled to the MAC (`link_up` falling) within 1 µs of `link_ok` going
  false for PCS-detected loss, and within one auto-poll interval + 1 µs for MDIO-detected loss, or within 10 µs of
  `PHY_INT_N` assertion when the PHY interrupt is enabled and the link bit read confirms loss. *Ref:* design. *Verify:* BLK LSM tests.
- **EN-PHY-133** [MUST] `link_up` MUST NOT rise until `link_ok` has been continuously true for
  `LINK_TIMER.UP_DEBOUNCE_MS`. *Ref:* design - suppresses flapping toward NET (20 EN-L3-005 restarts DAD/DHCP on every UP). *Verify:* BLK LSM tests.
- **EN-PHY-134** [MUST] The PHY MUST count link-down transitions (`LINK_DOWN_CNT`, saturating 32-bit) and expose
  `link_epoch`. *Ref:* design; MGT telemetry. *Verify:* BLK LSM tests.
- **EN-PHY-135** [SHOULD] The PHY SHOULD provide link-flap damping: if more than `FLAP_CFG.MAX` UP->DOWN transitions
  occur in `FLAP_CFG.WINDOW_S`, hold in `LS_DOWN` for `FLAP_CFG.HOLD_S` and raise `FLAP` interrupt cause (default off). *Verify:* BLK LSM tests.

## 7. MDIO station management

MDC is generated as a divided clock-enable in `clk_core`; it is not a separate clock domain.

| Frame (MSB first on wire) | PRE | ST | OP | PHYAD/PRTAD | REGAD/DEVAD | TA | DATA |
|---|---|---|---|---|---|---|---|
| cl.22 read | 32x1 | 01 | 10 | 5 | 5 | Z0 | 16 (PHY drives) |
| cl.22 write | 32x1 | 01 | 01 | 5 | 5 | 10 | 16 |
| cl.45 address | 32x1 | 00 | 00 | 5 | 5 (DEVAD) | 10 | 16 (register address) |
| cl.45 write | 32x1 | 00 | 01 | 5 | 5 | 10 | 16 |
| cl.45 read | 32x1 | 00 | 11 | 5 | 5 | Z0 | 16 (PHY drives) |
| cl.45 read-increment | 32x1 | 00 | 10 | 5 | 5 | Z0 | 16 (PHY drives) |

MDIO operation state machine (one operation at a time; auto-poll interleaves between host/firmware operations):

| State | Action | Next |
|---|---|---|
| `MD_IDLE` | wait `MDIO_CMD.START` or auto-poll tick | `MD_PRE` (or `MD_ST` if PREAMBLE_SUPPRESS) |
| `MD_PRE` | drive 32 x '1' | `MD_ST` |
| `MD_ST`, `MD_OP`, `MD_ADDR` | drive ST, OP, PHYAD, REGAD | `MD_TA` |
| `MD_TA` | write: drive '10'; read: release, sample 2nd TA bit | read & sampled '1' -> set `NO_ACK`, `MD_DONE`; else `MD_DATA` |
| `MD_DATA` | write: drive 16 bits; read: sample 16 bits at MDC rising edge + `RD_SAMPLE_DLY` | `MD_DONE` |
| `MD_DONE` | release MDIO, set DONE, irq `MDIO_DONE` (or `MDIO_ERR`), clear BUSY | `MD_IDLE` |

- **EN-PHY-160** [MUST] The MDIO master MUST generate cl.22 and cl.45 frames exactly as tabulated, MSB first, with
  MDIO changing on MDC falling edge and sampled by the PHY on the rising edge. *Ref:* 802.3 cl.22.2.4.5, cl.45.3. *Verify:* BLK with MDIO responder BFM.
- **EN-PHY-161** [MUST] MDC frequency MUST be `f_core / (2 x (MDIO_CFG.MDC_DIV + 1))`; reset default MUST give
  <= 2.5 MHz (MDC_DIV=49 at 250 MHz core). Values producing > 12.5 MHz MUST be clamped to 12.5 MHz. *Ref:* 802.3 cl.22.2.2.13 (400 ns min period); common PHYs support up to 12.5 MHz. *Verify:* BLK with MDIO responder BFM.
- **EN-PHY-162** [MUST] A read whose second turnaround bit is sampled '1' (no PHY drove '0') MUST complete with
  `MDIO_STATUS.NO_ACK=1` and `MDIO_DATA=0xFFFF`; an operation that cannot start because the engine is busy MUST be
  rejected by leaving `MDIO_CMD.START` unchanged and setting `MDIO_STATUS.BUSY_ERR` (W1C). *Ref:* design. *Verify:* BLK with MDIO responder BFM.
- **EN-PHY-163** [MUST] The auto-poll engine, when `MDIO_CFG.AUTOPOLL_EN=1`, MUST read up to two configured
  registers of PHY `AUTOPOLL_CFG.PHYAD` every `AUTOPOLL_CFG.INTERVAL_MS` (default 10 ms, range 1-1000), latch the
  results in `AUTOPOLL_STATUS`, extract link/speed/duplex using the mask/shift fields of `AUTOPOLL_CFG`, and feed
  the LSM. Defaults: reg 0x01 (BMSR, link bit 2, latched-low so read twice when it is 0) and reg 0x11 (vendor PHY
  status, speed/duplex fields programmed by firmware). *Ref:* 802.3 cl.22.2.4.2.13 latching low link status. *Verify:* BLK with MDIO responder BFM.
- **EN-PHY-164** [MUST] A firmware-initiated MDIO operation MUST wait for an in-progress auto-poll frame to finish
  and MUST then take priority over the next auto-poll frame; worst-case latency for a firmware operation MUST be
  <= 2 frame times (2 x 64 MDC cycles = 51.2 µs at 2.5 MHz). *Ref:* design. *Verify:* BLK with MDIO responder BFM.
- **EN-PHY-165** [MUST] When `PHY_INT_N` is asserted and `PHY_INT_MASK.EXT_INT=1`, the PHY MUST raise cause
  `EXT_INT` and, if auto-poll is enabled, MUST schedule an immediate auto-poll read (ahead of the timer). *Ref:* design - PHY interrupt shortens link-loss detection (EN-PHY-132). *Verify:* BLK with MDIO responder BFM.
- **EN-PHY-166** [MAY] Preamble suppression (`MDIO_CFG.PREAMBLE_SUPPRESS`) MAY be enabled for PHYs that support it. *Verify:* BLK with MDIO responder BFM.

## 8. Block-level registers (CSRs)

Base address: assigned by REG (40) in the global map; this table gives offsets in the PHY 4 KiB window. Access
types per HW-CONV §3.5. All registers 32-bit, little-endian, naturally aligned; undefined bits read 0, writes ignored.
Reset domain: `rst_dev_n` (CSR state survives a `rst_link_n` datapath reset) unless noted.

| Offset | Name | Field [bits] | Access | Reset | Description |
|---|---|---|---|---|---|
| 0x000 | `PHY_ID` | VERSION[15:0], BUILD[19:16] (0=1G_RGMII,1=1G_SGMII,2=10G), PORT[23:20] | RO | build | Block identification |
| 0x004 | `PHY_CTRL` | IF_MODE[2:0] (0 RGMII,1 SGMII,2 1000BASE-X,3 10GBASE-R,4 USXGMII); AN_EN[3]; AN_RESTART[4] SC; FORCE_SPEED[7:5] (link_speed code); PWRDN[8]; SOFT_RST[9] SC; RGMII_TXID[10]; RGMII_RXID[11]; LOOPBACK[14:12] (0 none,1 PCS_NEAR,2 PMA_NEAR,3 PCS_FAR,4 EXT_PHY); FORCE_PAUSE[15]; PAUSE_TX[16]; PAUSE_RX[17]; AN_FALLBACK[18]; EEE_EN[19]; IBS_EN[20] | RW | strap: IF_MODE; AN_EN=1; TXID=RXID=1; others 0 | Mode and control |
| 0x008 | `PHY_STATUS` | LINK_UP[0]; SPEED[3:1]; AN_DONE[4]; LSM_STATE[7:5]; SYNC[8]; BLOCK_LOCK[9]; HI_BER[10]; LOCAL_FAULT[11]; REMOTE_FAULT[12]; CDR_LOCK[13]; SIG_DET[14]; PAUSE_TX_EN[15]; PAUSE_RX_EN[16]; EEE_ACTIVE[17]; IBS_LINK[18]; IBS_SPEED[20:19]; SFP_PRESENT[21]; SFP_LOS[22]; SFP_TX_FAULT[23]; LINK_EPOCH[27:24] | RO | 0 | Live status |
| 0x00C | `PHY_INT_STATUS` | LINK_CHG[0]; AN_DONE[1]; AN_FAIL[2]; HI_BER[3]; FAULT[4]; MDIO_DONE[5]; MDIO_ERR[6]; EXT_INT[7]; PRBS_ERR[8]; EEE_CHG[9]; SFP_CHG[10]; FLAP[11]; FIFO_ERR[12] | W1C | 0 | Interrupt causes (sticky) |
| 0x010 | `PHY_INT_MASK` | same bit positions; 1 = enabled | RW | 0 | `phy_irq` = OR(STATUS & MASK) |
| 0x014 | `AN_ADV` | FD_1000[0]; FD_100[1]; FD_10[2]; PAUSE[3]; ASM_DIR[4]; EEE_1000[5]; EEE_100[6]; EEE_10G[7]; RF[9:8] | RW | 0x1F | Local abilities (cl.37 / SGMII ack / USXGMII) |
| 0x018 | `AN_LP` | same layout + LINK[16], SPEED[19:17], DUPLEX[20] (SGMII/USXGMII) | RO | 0 | Partner abilities |
| 0x01C | `LINK_TIMER` | UP_DEBOUNCE_MS[15:0]; AN_TIMEOUT_MS[31:16] | RW | 10 / 3000 | |
| 0x020 | `PHY_RST_CFG` | ASSERT_MS[7:0]; RELEASE_MS[15:8]; PHY_RST_FORCE[16] (1 = drive PHY_RST_N low) | RW | 10 / 5 / 0 | External PHY reset |
| 0x024 | `FLAP_CFG` | MAX[7:0]; WINDOW_S[15:8]; HOLD_S[23:16]; EN[24] | RW | 5/10/30/0 | Flap damping |
| 0x030 | `MDIO_CFG` | MDC_DIV[7:0]; PREAMBLE_SUPPRESS[8]; AUTOPOLL_EN[9]; RD_SAMPLE_DLY[13:10] (core cycles) | RW | 49 / 0 / 0 / 4 | |
| 0x034 | `MDIO_CMD` | OP[1:0]; CLAUSE45[2]; PHYAD[7:3]; REGAD_DEVAD[12:8]; START_BUSY[31] (write 1 = start; reads 1 while busy) | RW | 0 | See §7 |
| 0x038 | `MDIO_DATA` | DATA[15:0] | RW | 0 | Write data / C45 address / read result |
| 0x03C | `MDIO_STATUS` | DONE[0] W1C; NO_ACK[1] W1C; BUSY_ERR[2] W1C; BUSY[3] RO | mixed | 0 | |
| 0x040 | `AUTOPOLL_CFG` | PHYAD[4:0]; REG0[9:5]; REG1[14:10]; INTERVAL_MS[25:16]; | RW | 0/1/17/10 | |
| 0x044 | `AUTOPOLL_MAP` | LINK_BIT[3:0] (in REG0); SPEED_SHIFT[7:4], SPEED_MAP[15:8] (2-bit field to link_speed), DUPLEX_BIT[19:16] (in REG1) | RW | 2/14/0x24/13 | |
| 0x048 | `AUTOPOLL_STATUS` | REG0_VAL[15:0]; REG1_VAL[31:16] | RO | 0 | Last values |
| 0x050 | `PCS_ERRBLK_CNT` | [31:0] | RC | 0 | 10GBASE-R errored blocks |
| 0x054 | `PCS_BER_CNT` | [31:0] | RC | 0 | BER (invalid sync header) count |
| 0x058 | `PCS_CODE_ERR_CNT` | [31:0] | RC | 0 | 8b/10b code violations + disparity errors |
| 0x05C | `RX_ER_CNT` | [31:0] | RC | 0 | /E/ delivered or RX_ER outside frame |
| 0x060 | `LINK_DOWN_CNT` | [31:0] | RO (cleared by `STATS_CLR`) | 0 | |
| 0x064 | `FIFO_ERR_CNT` | OVF[15:0]; UNF[31:16] | RC | 0 | Adapter/elastic FIFO over/underflow (MUST be 0 in spec operation) |
| 0x070 | `PRBS_CTRL` | PATTERN[2:0] (0 PRBS7,1 PRBS9,2 PRBS15,3 PRBS23,4 PRBS31,5 SQUARE8, 6 cl.49 test-pattern scrambled-idle); GEN_EN[3]; CHK_EN[4]; INJECT_ERR[5] SC | RW | 0 | |
| 0x074 | `PRBS_ERR_CNT` | [31:0] | RC | 0 | Bit errors since checker locked |
| 0x078 | `PRBS_STATUS` | LOCK[0]; | RO | 0 | |
| 0x080 | `EEE_CTRL` | TX_LPI_EN[0]; TW_SYS_US[15:4] (wake time); | RW | 0 / 17 | 1G Tw_sys default 16.5 µs rounded up; 10G 4.48 µs (firmware sets) |
| 0x084 | `EEE_STATUS` | TX_LPI[0]; RX_LPI[1]; LPI_ENTRY_CNT[31:16] | RO | 0 | |
| 0x090 | `SERDES_CTRL` | TX_POL[0]; RX_POL[1]; TX_PRESET[5:2]; TX_DISABLE[6] (also drives SFP_TX_DISABLE); RS[8:7] (SFP RS0/RS1) | RW | 0 / 0 / 0 / 1 / 0 | TX starts disabled until firmware enables |
| 0x098 | `PHY_CTRL2` | FEC_EN[0]; FEC_ERR_IND[1] (`FEAT_FEC` only, else RO 0) | RW | 0 | Clause 74 FEC control (EN-PHY-071) |
| 0x09C | `FEC_CORR_CNT` / 0x0A4 `FEC_UNCORR_CNT` | [31:0] | RC | 0 | `FEAT_FEC` only |
| 0x0A0 | `PHY_FAULT_INJ` | FORCE_LINK_DOWN[0]; FORCE_RX_ER[1] SC (one /E/ in next frame); FORCE_HI_BER[2]; FORCE_RF[3]; FORCE_NO_ACK[4] SC | MG | 0 | Class-MGT non-secret diagnostic (VER DFT-03n); writable only by the FW master (MGT) in every lifecycle, no `DBG_EN` or test-mode gate (MEM 13 §15.1) |
| 0x0A8 | `PHY_INJ_CNT` | [31:0] | RO | 0 | injections performed through `PHY_FAULT_INJ` |
| 0x0B0-0x0CC | `PHY_DROP_CNT[0..7]` | [31:0] | RC | 0 | per-reason drop counters, codes 0x0101-0x0108 (§12.1) |
| 0x0F0 | `PHY_STATS_CLR` | CLR[0] SC | WO | 0 | Clears RO counters |
| 0x0FC | `PHY_SCRATCH` | [31:0] | RW | 0 | CSR path test |

- **EN-PHY-180** [MUST] The PHY MUST implement the registers above with the stated offsets, fields, access types and
  reset values; the global base address and any host-visible aliasing are owned by REG (OI-PHY-03). *Ref:* charter - REG owns the map. *Verify:* BLK with MDIO responder BFM.
- **EN-PHY-181** [MUST] `PHY_INT_STATUS` causes MUST be set on the event edge regardless of mask, and `phy_irq` MUST be
  the OR of unmasked causes, held until cleared by W1C. *Ref:* HW-CONV §3.5. *Verify:* BLK with MDIO responder BFM.
- **EN-PHY-182** [MUST] `PHY_FAULT_INJ` MUST be access type `MG`: writes MUST take effect only when issued by the
  firmware master (MGT) on IF-18, in every lifecycle state, with no `DBG_EN` or test-mode gate, and host or other
  masters' writes MUST be ignored and counted; each injection MUST follow the same detection and reporting path as
  the real fault and increment `PHY_INJ_CNT`. *Ref:* VER DFT-03n, TF-PHY-03, OI-VER-06; ARCH EN-ARCH-021; MEM 13 §15.1
  (EN-MEM-030). *Verify:* FI on a SECURED part; BLK access test.

## 9. Loopback and test modes

```mermaid
flowchart LR
  MAC -->|tx| RS --> PCS --> PMA -->|serial| LINE((line))
  LINE --> PMA2[PMA rx] --> PCS2[PCS rx] --> RS2[RS rx] --> MAC
  PCS -. "1 PCS_NEAR" .-> PCS2
  PMA -. "2 PMA_NEAR (serial)" .-> PMA2
  PCS2 -. "3 PCS_FAR (remote)" .-> PCS
```

| Mode | Code | Path | TX to line | Builds | Notes |
|---|---|---|---|---|---|
| none | 0 | normal | yes | all | |
| `PCS_NEAR` | 1 | PCS TX output -> PCS RX input (parallel) | idles/LF (SFP_TX_DISABLE honoured) | SGMII, 10G; RGMII: adapter-level 8-bit loop | Tests MAC+RS+PCS |
| `PMA_NEAR` | 2 | serializer -> deserializer inside SerDes | configurable (`SERDES_CTRL.TX_DISABLE`) | SGMII, 10G | Tests CDR and analog front end |
| `PCS_FAR` | 3 | received code-groups/blocks retransmitted | yes (echo) | SGMII, 10G | Remote loopback for link-partner BER test; MAC RX still receives |
| `EXT_PHY` | 4 | MGT sets BMCR.14 in external PHY via MDIO; PHY block forces link up at configured speed | n/a | RGMII, SGMII | PHY block only overrides `link_ok` |
| MAC loopback | - | owned by MAC (11 §11) | - | all | Not a PHY mode |

- **EN-PHY-220** [MUST] The PHY MUST implement loopback modes 1-3 in builds with a SerDes and mode 1 (adapter-level)
  in the RGMII build, selected by `PHY_CTRL.LOOPBACK`, and MUST report `link_up=1` at the configured speed while in
  loopback (`LS_LPBK`). *Ref:* 802.3 cl.22.2.4.1.2, cl.45.2.3.1.2 loopback semantics. *Verify:* DEV loopback test; PSI.
- **EN-PHY-221** [MUST] The PRBS generator and checker MUST support PRBS7, PRBS9, PRBS15, PRBS23, PRBS31 and the
  cl.49 scrambled-idle test pattern at the PMA parallel interface, with a 32-bit saturating error counter and an
  error-injection control. *Ref:* 802.3 cl.49.2.8; ITU-T O.150. *Verify:* DEV loopback test; PSI.
- **EN-PHY-222** [MUST] Changing loopback mode MUST drive the LSM through `LS_DOWN` (link drop visible to MAC) so that
  no frame is split across a path change. *Ref:* design. *Verify:* DEV loopback test; PSI.

## 10. Energy-Efficient Ethernet (optional, `FEAT_EEE`)

- **EN-PHY-240** [MAY] The PHY MAY support 802.3az LPI for 1000BASE-X/SGMII (via external PHY), and 10GBASE-R (cl.49
  LPI). Behaviour without `FEAT_EEE` is fixed by EN-PHY-241. *Verify:* BLK; CONF with an EEE peer.
- **EN-PHY-241** [MUST] When `FEAT_EEE` is absent or `PHY_CTRL.EEE_EN=0`, the PHY MUST drive `eee_en=0` and MUST
  translate any received LPI into /I/ toward the MAC. *Ref:* 802.3 cl.78.1. *Verify:* BLK; CONF with an EEE peer.
- **EN-PHY-242** [MUST] When EEE is active, the PHY MUST honour MAC LPI assert/deassert on IF-01 (XGMII /LI/
  encoding) and MUST guarantee that the line is ready to carry data no later than `EEE_CTRL.TW_SYS_US` after the MAC
  deasserts LPI; the MAC waits that long before the next /S/ (11 EN-MAC-245). *Ref:* 802.3 cl.78.5 Table 78-4. *Verify:* BLK; CONF with an EEE peer.

## 11. Timing, electrical and performance summary (RTL-relevant)

| Item | Value | Source / note |
|---|---|---|
| RGMII TXC/RXC | 125 MHz +/-50 ppm (1G), 25 MHz, 2.5 MHz; duty 45-55 % | RGMII v2.0 |
| RGMII data setup/hold at receiver (clock delayed) | >= 1.0 ns / >= 1.0 ns; skew at transmitter +/-0.5 ns (no ID) | RGMII v2.0 Table 1 |
| RGMII internal delay (ID) | 2.0 ns nominal (1.5-2.5 ns over PVT) | EN-PHY-061 |
| SGMII / 1000BASE-X line rate | 1.25 Gbaud +/-100 ppm, 8b/10b | 802.3 cl.36 |
| 10GBASE-R line rate | 10.3125 Gbaud +/-100 ppm, 64b/66b; PMA parallel 64b @ 161.13 MHz | 802.3 cl.49 |
| SerDes reference | 125 MHz (1G) / 156.25 MHz (10G), HCSL/LVDS, <= 1 ps RMS jitter 12 kHz-20 MHz | SFF-8431 host |
| MDC | default 2.5 MHz (period 400 ns), max 12.5 MHz; MDIO setup/hold to MDC rising (output) >= 10 ns; PHY read data valid <= 300 ns after MDC rising | 802.3 cl.22.2.2.13 |
| MDIO IO | VDDIO_ETH (1.8/2.5/3.3 V); cl.45 1.2 V PHYs need external level shifter | OI-PHY-08 |
| IF-01 clock | 156.25 MHz (`10G`) / 125 MHz (1G); 64-bit; throughput 10 Gb/s or 8 Gb/s raw | §3.1 |
| PHY latency TX (IF-01 /S/ to first bit on wire) | RGMII <= 64 ns; SGMII <= 120 ns; 10GBASE-R <= 150 ns | target, excludes external PHY |
| PHY latency RX (last bit on wire to IF-01 /T/) | RGMII <= 80 ns; SGMII <= 150 ns; 10GBASE-R <= 200 ns | target |
| Link-up debounce | 10 ms default (CSR) | EN-PHY-133 |
| Link-down detection | <= 1 µs (PCS), <= poll interval + 1 µs (MDIO), <= 10 µs (PHY_INT_N) | EN-PHY-132 |
| External PHY reset | assert >= 10 ms, wait 5 ms before MDIO | EN-PHY-131 |

- **EN-PHY-260** [MUST] The PHY datapath MUST sustain 100 % line rate in both directions simultaneously at every
  supported speed for any frame size from 64 B up to the build's maximum frame size per EN-ARCH-025 (1518 B, 1522 B
  tagged; 9018 B / 9022 B with `FEAT_JUMBO`) with minimum IFG, without FIFO under/overflow; FIFOs MAY be dimensioned
  for 9600 B as labeled design margin. *Ref:* Project Lead "performance targets (line rate)"; ARCH EN-ARCH-025; VER TF-PHY-02. *Verify:* BLK timing monitor; PERF; STA.
- **EN-PHY-261** [SHOULD] The PHY SHOULD meet the latency targets of the table above, measured for 64 B and 1518 B
  frames on an idle link, TX from the /S/ beat at IF-01 to the first serial bit (or RGMII data edge) at the pins, RX
  from the last bit at the pins to the /T/ beat at IF-01. *Ref:* VER TF-PHY-06. *Verify:* BLK timing monitor; PERF; STA.
- **EN-PHY-262** [MUST] All PHY-internal clock-domain crossings MUST follow the CDC rules of 13 §6.3 and MUST be listed
  in the PHY CDC table delivered with the RTL (VER static CDC check). *Ref:* 13 EN-MEM-162. *Verify:* BLK timing monitor; PERF; STA.

## 12. Error handling

| Error | Detection | Action | Report |
|---|---|---|---|
| Code-group / invalid block in frame | PCS decoder | /E/ to MAC (MAC counts FCS/err frame) | `PCS_CODE_ERR_CNT` / `PCS_ERRBLK_CNT` |
| Error outside frame | PCS / adapter | dropped | `RX_ER_CNT` |
| Loss of sync / block lock | PCS SM | LSM -> DOWN; LF to MAC | `LINK_CHG` |
| hi_ber | BER monitor | LSM -> FAULT | `HI_BER`, `FAULT` |
| Remote fault received | RS | LSM -> FAULT; MAC stops TX data, sends idle (11 §6.7) | `FAULT` |
| AN timeout / no common ability / half duplex | AN | stay in AN, retry | `AN_FAIL` |
| MDIO no-ack | MDIO SM | `NO_ACK`, data 0xFFFF | `MDIO_ERR` |
| Adapter FIFO over/underflow | FIFO flags | frame in progress gets /E/; FIFO re-centred | `FIFO_ERR_CNT`, `FIFO_ERR` (design bug indicator) |
| SFP removed / TX_FAULT | sideband pins | LSM -> DOWN; TX_DISABLE asserted on TX_FAULT | `SFP_CHG` |
| CSR access to undefined offset | cfg target | read 0, write ignored, `cfg` error response = OK (benign) | none |

- **EN-PHY-280** [MUST] The PHY MUST never deliver a frame to the MAC that contained a detected line error without
  an /E/ marking in that frame. *Ref:* 802.3 cl.36/49 error propagation. *Verify:* FI; BLK.
- **EN-PHY-281** [MUST] On `SFP_TX_FAULT` assertion the PHY MUST assert `SFP_TX_DISABLE` within 10 µs and keep it
  asserted until firmware clears `SERDES_CTRL.TX_DISABLE` after the fault clears. *Ref:* SFF-8431 §2.7 / INF-8074. *Verify:* FI; BLK.
- **EN-PHY-282** [MUST] A `rst_link_n` assertion MUST return the datapath, PCS and LSM to `LS_RESET` within 1 µs and MUST
  NOT reset CSR configuration (only counters marked RC/RO are cleared by `PHY_STATS_CLR`). *Ref:* 13 §7 reset domains. *Verify:* FI; BLK.

### 12.1 Drop and error reason codes (block 0x01, MEM 13 §16.1 format)

| Code | Name | Trigger | Counter |
|---|---|---|---|
| 0x0101 | `PHY_RX_CODE_ERR` | code-group / invalid block inside a frame; frame marked /E/ (MAC drops it as an error frame) | `PHY_DROP_CNT[0]` (also `PCS_*`) |
| 0x0102 | `PHY_RX_ER_IDLE` | error outside a frame, discarded | `PHY_DROP_CNT[1]` |
| 0x0103 | `PHY_RX_FIFO_OVF` | RX adapter / elastic FIFO overflow; frame marked /E/ | `PHY_DROP_CNT[2]` |
| 0x0104 | `PHY_TX_FIFO_UNF` | TX adapter FIFO underflow; frame truncated with /E/ | `PHY_DROP_CNT[3]` |
| 0x0105 | `PHY_RX_LINK_LOSS` | frame in progress when sync / block lock was lost; marked /E/ | `PHY_DROP_CNT[4]` |
| 0x0106 | `PHY_TX_LINK_DOWN` | TX data received from the MAC while the LSM is not `LS_UP` / `LS_LPBK`; discarded | `PHY_DROP_CNT[5]` |
| 0x0107 | `PHY_FEC_UNCORR` | `FEAT_FEC` uncorrectable block with error indication on | `PHY_DROP_CNT[6]` |
| 0x0108 | `PHY_INJ` | frame corrupted by `PHY_FAULT_INJ.FORCE_RX_ER` | `PHY_DROP_CNT[7]` |

- **EN-PHY-283** [MUST] Every PHY discard or /E/ marking MUST increment exactly one reason counter of the table above
  and be reported on IF-19 rate-limited to once per 100 ms per code. *Ref:* ARCH EN-ARCH-018; MEM EN-MEM-380; VER
  DFT-08, OI-VER-05. *Verify:* BLK; FI oracle O4.

## 13. Verification hooks

| Hook | What VER can do | Requirements covered |
|---|---|---|
| IF-01 BFMs both sides (VER `IF-PHY-MAC`) | Drive XGMII-semantic frames, check translation and /E/ marking | EN-PHY-030..035, 280 |
| Line-side BFM (RGMII DDR model, 8b/10b and 64b/66b symbol BFM) | Inject code errors, drift +/-100 ppm, LF/RF | EN-PHY-032, 033, 060-069, 260 |
| MDIO responder BFM (VER `IF-PHY-MDIO`) | cl.22/45 register file with no-ack mode, PHY_INT_N driver | EN-PHY-104, 160-166 |
| `PHY_STATUS.LSM_STATE` + `link_epoch` | Observe LSM; force transitions via `PHY_FAULT_INJ` | EN-PHY-130-135 |
| Loopback modes + PRBS with `INJECT_ERR` | Self-test without a link partner; BER count check | EN-PHY-220-222, 221 |
| `PHY_FAULT_INJ` (`MG`, Class-MGT, every lifecycle) | Force link down, /E/, hi_ber, RF, MDIO no-ack | EN-PHY-132, 182, 280 |
| Counters (`PCS_*`, `RX_ER_CNT`, `FIFO_ERR_CNT`) | Checkers; `FIFO_ERR_CNT` MUST read 0 after every line-rate test | EN-PHY-063, 069, 260 |
| AN partner model (cl.37 / SGMII / USXGMII) | Ability combos, Table 28B-3 pause resolution table walk | EN-PHY-100-103 |
| CDC report | Static CDC lint | EN-PHY-262 |
| Drop-reason counters | Check one count per discard | EN-PHY-283 |
| SerDes production test | PRBS31 PMA loopback, eye margin, at ATE | EN-PHY-300, EN-PHY-301 |
| Assertions (to be written by VER from prose) | `link_up` only rises from CHECK after debounce; sideband stable 16 cycles around `link_up` edges; /S/ only in lanes 0/4 | EN-PHY-030, 034, 133 |

### 13.1 DFT and VER item map

| VER item | PHY requirement(s) | Notes |
|---|---|---|
| DFT-01 loopbacks (OI-VER-04) | EN-PHY-220, EN-PHY-221, EN-PHY-222 | non-security diagnostic, every lifecycle (ARCH EN-ARCH-021) |
| DFT-02 counters (OI-VER-05) | EN-PHY-069, EN-PHY-134, EN-PHY-283 | `PCS_*`, `LINK_DOWN_CNT`, `PHY_DROP_CNT` |
| DFT-03n non-secret injection (OI-VER-06, TF-PHY-03) | EN-PHY-182 | `PHY_FAULT_INJ` is `MG` |
| DFT-08 drop reasons (OI-VER-05) | EN-PHY-283 | block code 0x01 |
| DFT-10 / DFT-11 production test (OI-VER-25) | EN-PHY-300, EN-PHY-301 | §14 |
| TF-PHY-02 frame sizes | EN-PHY-260 | EN-ARCH-025 sizes; 9600 B margin only |
| TF-PHY-06 latency conditions | EN-PHY-261 | conditions added |

## 14. Production test and board hooks

| Hook | Use | Access |
|---|---|---|
| PMA near-end loopback + PRBS31 generator / checker | ATE SerDes test at 1.25 and 10.3125 Gbaud, BER < 1e-12 over 10 s (10G) | JTAG / IF-18 DBG master under `scan_allowed`, or MGT in the field |
| Eye-margin scan (`SERDES_CTRL` RX sampling-phase and offset sweep, readout through `PRBS_ERR_CNT`) | characterisation, ATE margin screen | same |
| RGMII adapter loopback at 125 MHz | ATE I/O timing screen with an external loop-back fixture | same |
| Boundary scan on all PHY digital pins (RGMII, MDIO, PHY_RST_N, PHY_INT_N, SFP sideband) | board continuity | JTAG (MEM 13 §15.7) |

- **EN-PHY-300** [MUST] The PHY MUST provide the production-test hooks of the table above, reachable through JTAG and
  the IF-18 DBG master when `scan_allowed` holds, and through MGT in every lifecycle for the loopback and PRBS functions.
  *Ref:* VER DFT-10, DFT-11, OI-VER-25; MEM 13 §15.7 (EN-MEM-429). *Verify:* ATE program review; PSI.
- **EN-PHY-301** [MUST] Every PHY digital pin MUST be on the boundary-scan chain (IEEE 1149.1; SerDes pins per IEEE
  1149.6 if the SerDes IP supports it). *Ref:* IEEE 1149.1, 1149.6; VER DFT-11. *Verify:* BSDL check; ATE.

## 15. DATASHEET INPUTS

Inputs for 60-datasheet.md (Systems Architect). PHY does not edit DS. Pin groups match MEM 13 §17.1. Required
ranges and compliance points in this section are normative. Values marked [IP-DEPENDENT] are filled when the SerDes
IP is chosen and do not change those requirements. Values marked "est." are engineering estimates for datasheet use.

### 15.1 Pins

| Pin | Dir | Type | Supply | Reset state | Build | Function |
|---|---|---|---|---|---|---|
| RGMII_TXC | out | CMOS, 8 mA | VDDIO_ETH | low | 1G_RGMII | TX clock 125 / 25 / 2.5 MHz |
| RGMII_TX_CTL, RGMII_TXD[3:0] | out | CMOS, 8 mA | VDDIO_ETH | low | 1G_RGMII | TX control / data, DDR |
| RGMII_RXC | in | CMOS | VDDIO_ETH | - | 1G_RGMII | RX clock |
| RGMII_RX_CTL, RGMII_RXD[3:0] | in | CMOS, weak pull-down | VDDIO_ETH | - | 1G_RGMII | RX control / data, DDR |
| SD_TX_P/N | out | CML diff, 100 ohm, AC-coupled on board (100 nF) | VDDA_SD | electrical idle | SGMII, 10G | SerDes transmit |
| SD_RX_P/N | in | CML diff, on-die 100 ohm differential termination | VDDA_SD | terminated | SGMII, 10G | SerDes receive |
| SD_REFCLK_P/N | in | HCSL or LVDS, 125 / 156.25 MHz | VDDA_SD | - | SGMII, 10G | SerDes reference |
| MDC | out | CMOS, 4 mA | VDDIO_ETH | low | all | MDIO clock, 2.5 MHz default, <= 12.5 MHz |
| MDIO | bidir | CMOS / open-drain capable; external 1.5 kohm pull-up | VDDIO_ETH | input | all | MDIO data |
| PHY_RST_N | out | CMOS, 4 mA | VDDIO_ETH | low (asserted) | all | external PHY reset |
| PHY_INT_N | in | open-drain input, internal 50 kohm pull-up | VDDIO_ETH | - | all | external PHY interrupt |
| SFP_MOD_ABS, SFP_LOS, SFP_TX_FAULT | in | CMOS, internal 50 kohm pull-up (module pulls up per SFF-8431 on board) | VDDIO_ETH | - | SGMII, 10G | SFP status |
| SFP_TX_DISABLE | out | CMOS, 4 mA | VDDIO_ETH | high (disabled) | SGMII, 10G | SFP transmitter disable |
| SFP_RS0, SFP_RS1 | out | CMOS, 4 mA | VDDIO_ETH | low | SGMII, 10G | SFP rate select |

In the SPI-only package option (MEM 13 §17.2) SerDes balls are absent, so only the `1G_RGMII` mode is available.

### 15.2 DC characteristics (VDDIO_ETH pins)

| Parameter | 1.8 V | 2.5 V | 3.3 V |
|---|---|---|---|
| VIH min / VIL max | 0.65 x VDDIO / 0.35 x VDDIO | 1.7 V / 0.7 V | 2.0 V / 0.8 V |
| VOH min / VOL max | VDDIO - 0.45 V / 0.45 V | 2.0 V / 0.4 V | 2.4 V / 0.4 V |
| Input capacitance | <= 5 pF | <= 5 pF | <= 5 pF |
| Output impedance (RGMII drivers) | 50 ohm +/- 20 % | 50 ohm +/- 20 % | 50 ohm +/- 20 % |

### 15.3 RGMII timing (RGMII v2.0; load 5 pF; at the device pins)

| Symbol | Parameter | Min | Typ | Max | Unit |
|---|---|---|---|---|---|
| tCYC | TXC / RXC period, 1G | 7.2 | 8.0 | 8.8 | ns |
| tDUTY | TXC duty cycle | 45 | 50 | 55 | % |
| tSKEWT | TX data to TXC skew, TXID = 0 | -0.5 | 0 | 0.5 | ns |
| tDLY_ID | internal TX / RX clock delay when TXID / RXID = 1 | 1.5 | 2.0 | 2.5 | ns |
| tVW_R | RX data valid before and after the internally delayed RXC, RXID = 1 (RXC edge-aligned at the pins, skew <= +/-0.5 ns) | 1.0 / 1.0 | - | - | ns |
| tSETUP_R / tHOLD_R | RX data setup / hold to RXC, RXID = 0 (clock delayed on board or by the PHY) | 1.0 / 1.0 | - | - | ns |
| tr / tf | rise / fall time (20-80 %) | - | - | 0.75 | ns |

### 15.4 MDIO timing (IEEE 802.3 cl.22.2.2.13)

| Symbol | Parameter | Min | Max | Unit |
|---|---|---|---|---|
| fMDC | MDC frequency | - | 12.5 (default 2.5) | MHz |
| tMDC_H / tMDC_L | MDC high / low | 40 | - | ns |
| tSU_O / tH_O | MDIO output setup / hold to MDC rising | 10 / 10 | - | ns |
| tVAL_I | PHY read data valid after MDC rising (sampled with `RD_SAMPLE_DLY`) | - | 300 | ns |
| tRST | PHY_RST_N low pulse (`PHY_RST_CFG.ASSERT_MS`) | 10 (default) | - | ms |

### 15.5 SerDes electrical

Required ranges and compliance points are normative (EN-PHY-075, EN-PHY-076). Analog codes, the preset-to-voltage
map and equalizer ranges are [IP-DEPENDENT].

| Item | SGMII / 1000BASE-X | 10GBASE-R (SFI, `FEAT_10G`) |
|---|---|---|
| Line rate | 1.25 Gbaud +/- 100 ppm | 10.3125 Gbaud +/- 100 ppm |
| Compliance point | IEEE 802.3 cl.36 PMA, at the SFP or SGMII connector | SFF-8431 SFI host, at the SFP+ connector; IEEE 802.3 cl.49 |
| TX differential swing | 400-800 mVppd at the device pads, met by at least 4 presets | SFF-8431 host transmitter output mask at the compliance point |
| RX sensitivity | MUST acquire lock and operate at BER <= 1e-12 with a differential input of 200 mVppd | MUST operate with a SFF-8431-compliant host input at the compliance point, BER <= 1e-12 (or the cl.74 residual with `FEAT_FEC`) |
| Reference clock | 125 MHz +/- 100 ppm, <= 1 ps RMS jitter (12 kHz-20 MHz) | 156.25 MHz, same jitter |
| TX emphasis, CTLE/DFE, analog bias, preset-to-voltage map | [IP-DEPENDENT]; MUST be sufficient to meet the rows above | same |
| Standards | IEEE 802.3 cl.36, cl.37; Cisco SGMII 1.8 | IEEE 802.3 cl.49, cl.74 (`FEAT_FEC`); SFF-8431; USXGMII (Cisco ENG-46158) |

### 15.6 Power and latency (est., typical, 25 °C)

Latency targets are normative under EN-PHY-261. SerDes macro power is [IP-DEPENDENT]; the figures below are
estimates for datasheet use.

| Mode | PHY block power | TX / RX latency (EN-PHY-261) |
|---|---|---|
| 1G_RGMII, link up, line rate | 20 mW digital + RGMII I/O 35 mW at 2.5 V (est.) | <= 64 ns / <= 80 ns |
| 1G_SGMII, link up | 15 mW digital + SerDes [IP-DEPENDENT] (est. 30 mW, 45 mW total) | <= 120 ns / <= 150 ns |
| 10GBASE-R, link up | 40 mW digital + SerDes [IP-DEPENDENT] (est. 140 mW, 180 mW total; +15 mW with FEC) | <= 150 ns / <= 200 ns (+ about 300 ns with FEC, [IP-DEPENDENT] if the IP adds latency) |
| `PD_PHY` off (SLEEP) | < 0.1 mW leakage | - |

These are the PHY share of MEM 13 §17.5.

## 16. Open issues

| ID | Issue | Needs |
|---|---|---|
| OI-PHY-01 | Integrated 1000BASE-T PHY (analog + DSP) vs external PHY only. v1 assumes external (RGMII/SGMII). Integration cuts BOM but costs significant area/risk. | with Scott via Project Lead |
| OI-PHY-02 | Resolved (pending Scott objection), Project Lead 2026-12-04: full duplex only is accepted. EN-PHY-005 is normative; half-duplex CSMA/CD is out of scope. | Scott (objection window); Project Lead |
| OI-PHY-03 | PHY CSR block (§8) needs a base address and host-visibility policy (host direct vs MGT mailbox only) in the global map. | Host Software Interface Engineer (REG) |
| OI-PHY-04 | Closed (Project Lead 2026-12-04, for spec purposes): the PHY remains SerDes-IP-agnostic. Required ranges and compliance points are in §4.4 and §15.5 (EN-PHY-075, EN-PHY-076); IP-specific analog values are marked [IP-DEPENDENT]. IP selection is an implementation decision. | - |
| OI-PHY-05 | CLOSED (IFC v0.5): SFP management uses IF-27 `i2c` (PLT generic I2C master, 13 §12.2); MGT owns SFP policy. | - |
| OI-PHY-06 | PTP / IEEE 1588 timestamping is out of scope for v1 (ARCH OI-ARCH-10 agrees); MAC keeps descriptor timestamps at MAC-level accuracy (11 §4). Keep open only to confirm that no 1588 product requirement exists. | with Scott via Project Lead |
| OI-PHY-07 | Closed (Project Lead 2026-12-04): no 10GBASE-KR in v1. Clause 72 training and Clause 73 backplane AN are out of scope (EN-PHY-009). The 10G attach is SFP+/SFI or USXGMII only. | - |
| OI-PHY-08 | MDIO voltage: cl.45 PHYs at 1.2 V need level shifting; decide whether to offer a 1.2 V MDIO IO option. | with Scott via Project Lead |
| OI-PHY-09 | CLOSED (IFC v0.5): CSR-mapped IF-02 accepted; `phy_irq` moved to IF-26 `cpu_irq` (IFC OI-IFC-12). | - |
| OI-PHY-10 | `IF_MODE[2:0]` strap and its OTP override (ARCH OI-ARCH-18): PLT latches it at POR (13 §10.1) and the PHY maps it per §1 (EN-PHY-007). The Security Engineer must allocate the OTP override field and say whether it is lifecycle-locked. | Security Engineer |
| OI-PHY-11 | VER (50) v0.5 still uses provisional names IF-PHY-MAC / IF-PHY-MDIO; IFC §4.3 maps them to IF-01 / IF-02. VER to rename in its next revision. | Verification Engineer |
| OI-PHY-12 | IF-01 internal width fixed at W = 64 with clock enable for all speeds (§3.1); IFC skeleton lists W = 8/32/64 per mode. Request IFC to record "W owner-defined, 64 in v1". | Systems Architect |
| OI-PHY-13 | PHY interrupt causes are forwarded to the host only by MGT policy (IF-15 `async_event`); REG/MGT to define the host-visible link event and whether link state is mirrored in a REG status register for fast polling by the host driver. | Host Software Interface Engineer |
| OI-PHY-14 | Closed (Project Lead 2026-12-04, for spec purposes): same resolution as OI-PHY-04. Power and electrical figures that depend on the SerDes IP are marked [IP-DEPENDENT] in §15.5-§15.6. | - |
| OI-PHY-15 | VER TF-PHY-02 proposes "9600 with `FEAT_JUMBO`"; this file follows EN-ARCH-025 (9018 / 9022 B) and keeps 9600 B only as FIFO margin. VER to update TF-PHY-02 and EN-PHY-260 trace text. | Verification Engineer |
