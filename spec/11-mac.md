# 11 - Ethernet MAC (MAC)

| Module | MAC | Version | 0.5 | Status | Draft | Owner | Hardware Engineer | Depends on | ARCH, IFC, PHY, MEM, L3, REG, MGT, VER |
|---|---|---|---|---|---|---|---|---|---|

| Field | Value |
|---|---|
| File | spec/11-mac.md |
| Requirement / OI IDs | `EN-MAC-NNN` / `OI-MAC-NN` |
| Block | MAC (ARCH 00 §3.2) |
| Interfaces owned | IF-03 `mac_net`, IF-25 `l2pt` (packet path, §12) |
| Interfaces consumed | IF-25 peer: HIF (12); IF-01 `phy_mac` (PHY 10), IF-16 `buf` (PBM, MEM 13), IF-17 `tmr` `time_ns` (PLT), IF-18 `cfg`, IF-19 `evt`, IF-20 `trace`, IF-21 `crp`, IF-26 `cpu_irq` |
| Aligned with | ARCH v0.9, IFC v0.9, PHY (10) v0.4, MEM (13) v0.4, HIF (12) v0.4, L3 (20) draft, VER (50) v0.5 |
| Last updated | 2026-12-04 |

## 0. Conventions

RFC 2119 / RFC 8174 keywords. Requirement markup per PROJECT.md. ID blocks: 001-019 general; 020-059 IF-03;
060-099 TX; 100-139 RX and filtering; 140-159 VLAN and flow control; 160-169 checksum offload; 170-179 FIFOs;
180-199 statistics and accounting; 200-219 errors and drop reasons; 220-239 DFT; 240-259 timing, EEE and
performance; 260-279 clocks, CDC and reset; 280-339 L2 packet path (§12). Registers little-endian; on-wire fields big-endian; sizes in bytes; LSB =
bit 0. HW-CONV (MEM 13 §3) applies. Capacity values are expressed in `N_SOCKETS` (default 8) and `N_TLS_SESSIONS`
(default 4) where they matter; the MAC has no per-socket state. Feature tags (ARCH §2): `FEAT_10G`, `FEAT_JUMBO`, `FEAT_EEE`,
`FEAT_PFC`, `FEAT_L2PT` (packet path), `FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO` (requested, OI-MAC-07). No code.

## 1. Overview and scope

The MAC frames and deframes Ethernet II frames between the PHY (IF-01) and the network layer NET (IF-03), with frames
stored in PBM cells (IF-16). It provides: preamble/SFD, FCS generation and check, padding, inter-frame gap with deficit
idle count at 10G, frame-size policing, destination-address filtering per logical interface (LIF), VLAN tag strip and
insert with a VID-to-LIF map, IEEE 802.3x PAUSE and (with `FEAT_PFC`) 802.1Qbb PFC, IPv4/TCP/UDP checksum offload
(OI-IFC-09), RX/TX timestamps from the device timebase, RMON-class counters, per-reason drop counters, and DFT hooks
(internal loopback, FCS-corruption injection). With `FEAT_L2PT` it also steers frames between the device stack
and a host netdev (IF-25), replicates ARP/ND and multicast, shares TX between both, and polices host frames (§12).

Out of scope: half-duplex and CSMA/CD (full duplex only, EN-MAC-001, PHY EN-PHY-005; OI-PHY-02 resolved pending Scott objection); IEEE 1588 / 802.1AS (ARCH OI-ARCH-10; the
64-bit timestamp is kept); IEEE 802.3 length-field / LLC frames (counted and dropped); Q-in-Q; MACsec.

- **EN-MAC-001** [MUST] The MAC MUST operate full duplex only at the rates selected by `IF_MODE` (1 Gb/s; 10 Gb/s with
  `FEAT_10G`), as reported by IF-01 `speed`. *Ref:* ARCH §2; PHY 10 §1; EN-PHY-005; Project Lead 2026-12-04
  (OI-PHY-02 resolved, pending Scott objection). *Verify:* BLK, CONF (CS-ETH).
- **EN-MAC-002** [MUST] The MAC MUST transmit and accept Ethernet II frames per IEEE 802.3 Clause 3 (preamble of 7 x
  0x55, SFD 0xD5, DA, SA, optional 802.1Q tag, EtherType >= 0x0600, payload, FCS). *Ref:* IEEE 802.3 cl.3, cl.4.
  *Verify:* BLK, CONF.

## 2. Block diagram

```mermaid
flowchart LR
  subgraph LINE["Line clock domain (clk_rx / clk_tx)"]
    RXD["RX deframer<br/>SFD, FCS check,<br/>size policing, timestamp"]
    TXF["TX framer<br/>preamble, pad, FCS,<br/>IFG / DIC, pause gen"]
    LPBK["Internal loopback mux"]
  end
  subgraph CORE["Core clock domain (clk_core)"]
    RXA["RX async FIFO<br/>4 KiB (1G) / 8 KiB (10G)"]
    PARSE["RX parser<br/>VLAN, L3/L4 checksum,<br/>DA filter, LIF map"]
    CW["Cell writer<br/>PBM mac_rx port"]
    RXQ["RX descriptor FIFO<br/>32 entries"]
    TXS["TX scheduler<br/>ctrl > data, PAUSE / PFC"]
    TXR["Cell reader<br/>PBM mac_tx port"]
    SAF["TX store-and-forward FIFO<br/>4 KiB / 20 KiB (FEAT_JUMBO)<br/>checksum patch"]
    TXA["TX async FIFO 1 KiB"]
    STAT["Counters, drop reasons,<br/>CSR window"]
  end
  PHY["PHY (10)"] -->|"IF-01 rx"| LPBK
  LPBK --> RXD
  RXD --> RXA --> PARSE --> CW --> RXQ
  RXQ -->|"IF-03 rx"| NET["NET (20)"]
  NET -->|"IF-03 tx"| TXS --> TXR --> SAF --> TXA --> TXF --> LPBK
  LPBK -->|"IF-01 tx"| PHY
  TXS -->|"IF-03 tx_done"| NET
  CW <-->|"IF-16 mac_rx"| PBM["PBM (13)"]
  TXR <-->|"IF-16 mac_tx"| PBM
  PBM -->|"pressure RX_INGRESS"| TXS
  STAT -->|"IF-26 IRQ_MAC"| PLT["PLT INTC (13)"]
  STEER["Steering classifier<br/>N_STEER rules, replication"]
  PARSE --> STEER --> CW
  CW -->|"IF-25 rx"| HIF["HIF (12)"]
  HIF -->|"IF-25 tx"| SPOOF["Anti-spoof checks"] --> TXS
```

## 3. Interfaces

### 3.1 IF-03 `mac_net` (owner: MAC)

```
interface mac_net version 0.2 {
  id IF-03; owner MAC; binding HW_STREAM (rx, tx, tx_done), CSR via firmware (filter ops, link_event); clock clk_core;
  channel rx      : MAC -> NET stream RxFrameDesc { credits ready; error RxFrameDesc.status; }
  channel tx      : NET -> MAC stream TxFrameDesc { credits per-queue (N_TXQ = 2: 0 data, 1 ctrl); error TxDone.status; }
  channel tx_done : MAC -> NET event TxDone coalesce;                 // when TxFrameDesc.flags.want_done, or on error
  event   link_event(u8 lif, LinkState s);
  op filter_set(in FilterEntry e) -> (Status st) ctx any;             // FW_FAST
  op filter_clr(in FilterEntry e) -> (Status st) ctx any;
  type LinkState   struct { bool up; u8 speed /*1 = 1G, 3 = 10G*/; bool pause_tx; bool pause_rx; bool eee; u8 epoch; }
  type FilterEntry struct { u8 lif; u8 kind /*0 UC, 1 MC, 2 BCAST_EN, 3 ALLMULTI*/; u8 mac[6]; }
  type TxDone      struct { u32 cookie; u8 status; u8 txq; u16 rsvd; u64 timestamp; }
}
```

Version 0.2 (minor, additive; v0.3 adds the `to_host` channel of §12.2, OI-MAC-08): defines `TxDone`, `LinkState`, `FilterEntry`, the status bit assignments and the
`flags` bit assignments below; no field of v0.1 changes (OI-MAC-02).

`RxFrameDesc` packed layout (36 B, EN-IFC-006; one beat on `mac_net_rx_desc[287:0]`):

| Off | Size | Field | Meaning |
|---|---|---|---|
| 0 | 4 | `data.head` | `BufHandle` of the first cell |
| 4 | 4 | `data.len` | bytes from DA to the last payload byte, VLAN tag removed, FCS removed (= `len`) |
| 8 | 2 | `data.offset` | 0 (frame starts at cell byte 0) |
| 10 | 1 | `data.flags` | bit0 err (never set on delivered frames), bit1 last |
| 11 | 1 | `lif` | logical interface from the VID map (§7.3) |
| 12 | 2 | `len` | frame length as delivered (14 .. `MAX_FRAME` - 8) |
| 14 | 2 | `vlan_tci` | stripped 802.1Q TCI (PCP, DEI, VID), 0 if untagged |
| 16 | 2 | `ethertype` | EtherType after the tag, host order in the descriptor |
| 18 | 1 | `dst_class` | 0 UNICAST_OURS, 1 BCAST, 2 MCAST, 3 OTHER (only in ALLMULTI / debug) |
| 19 | 1 | `status` | bit0 `fcs_ok`; bit1 `vlan_present`; [3:2] `l3_csum_status`; [5:4] `l4_csum_status` (0 none, 1 ok, 2 bad, 3 reserved); bit6 `ip_frag` (IPv4 MF or offset != 0, or IPv6 Fragment header); bit7 reserved |
| 20 | 6 | `src_mac` | SA as received (network order) |
| 26 | 1 | `l3_offset` | byte offset of the L3 header in the buffer (14 for Ethernet II after tag removal) |
| 27 | 1 | rsvd | 0 |
| 28 | 8 | `timestamp` | `time_ns` at the first SFD byte at the IF-01 RX boundary |

`TxFrameDesc` packed layout (32 B; one beat on `mac_net_tx_desc[255:0]`):

| Off | Size | Field | Meaning |
|---|---|---|---|
| 0 | 4 | `data.head` | first cell of the L3 packet (or of an ARP payload); may be a chain of private header cells joined to shared payload by IF-16 `chain_append` |
| 4 | 4 | `data.len` | bytes of L3 packet (excludes L2 header, pad and FCS) |
| 8 | 2 | `data.offset` | byte offset of the packet in the first cell (any value; TX cells normally carry `TX_HEADROOM`) |
| 10 | 1 | `data.flags` | bit1 last |
| 11 | 1 | `lif` | selects SA, VID and the counters |
| 12 | 2 | `len` | = `data.len` |
| 14 | 6 | `dst_mac` | DA (network order) |
| 20 | 2 | `ethertype` | |
| 22 | 1 | `pcp` | 802.1p priority when a tag is inserted; PFC class |
| 23 | 1 | `flags` | bit0 `insert_vlan`; bit1 `want_done`; [3:2] `csum_offload` (0 none, 1 IPv4 header, 2 IPv4 header + L4, 3 L4 only (IPv6)); bit4 `want_ts`; [7:5] reserved |
| 24 | 1 | `txq` | 0 data, 1 ctrl |
| 25 | 3 | rsvd | 0 |
| 28 | 4 | `cookie` | opaque, returned in `TxDone` |

The MAC builds the L2 header (DA from `dst_mac`, SA from the LIF table, optional tag, EtherType) in front of the
packet; no header bytes are written into PBM, so shared cells are never modified (IFC EN-IFC-010).

- **EN-MAC-020** [MUST] The MAC MUST implement IF-03 with the layouts, field meanings and bit assignments above, and
  MUST deliver an `RxFrameDesc` only after the frame's last byte and FCS have been checked. *Ref:* IFC IF-03,
  OI-IFC-09. *Verify:* BLK scoreboard against the TB-MAC reference model.
- **EN-MAC-021** [MUST] Each delivered RX frame MUST transfer exactly one reference to every cell of its chain to NET;
  each accepted `TxFrameDesc` MUST transfer one reference to every cell overlapped by (`head`, `offset`, `len`) to the
  MAC, which MUST free it (IF-16 `free`) after the last byte is read or the frame is dropped. *Ref:* IFC EN-IFC-008..011.
  *Verify:* DEV leak check (EN-VER-007), PBM census (MEM EN-MEM-077).
- **EN-MAC-022** [MUST] The MAC MUST accept TX chains of any length and offsets, including mid-cell link offsets, at
  line rate. *Ref:* ARCH OI-ARCH-19; MEM EN-MEM-071. *Verify:* BLK random-chain test.
- **EN-MAC-023** [MUST] `tx_done` MUST be produced for every frame with `want_done` = 1 and for every frame that ends
  with a status other than `ST_OK`, in transmission order per `txq`, with `timestamp` = `time_ns` at the first SFD byte
  at the IF-01 TX boundary when `want_ts` = 1 (else 0). *Ref:* IFC IF-03. *Verify:* BLK test.
- **EN-MAC-024** [MUST] `link_event` MUST be raised to NET for each LIF within 10 µs of a change of IF-01 `link_up`,
  `speed`, `pause_*` or `eee_en`, carrying IF-01 `link_epoch`. *Ref:* L3 EN-L3-005. *Verify:* BLK test.
- **EN-MAC-025** [MUST] `filter_set` / `filter_clr` MUST complete within 2 µs and return `ST_LIMIT` when no exact
  entry is free for a UC entry, `ST_NOT_FOUND` for a clear of an absent entry, and `ST_INVAL` for an invalid LIF; MC
  entries that do not fit the exact table fall back to the hash filter (§7.2) and return `ST_OK`. *Ref:* IFC IF-03.
  *Verify:* BLK test.
- **EN-MAC-026** [MUST] The `ctrl` TX queue MUST be served before the `data` queue at every frame boundary, so a
  backlog on `data` never delays `ctrl` by more than one maximum frame time. *Ref:* ARCH EN-ARCH-009; IFC IF-03.
  *Verify:* BLK starvation test.

### 3.2 Consumed interfaces

| IF | Use |
|---|---|
| IF-01 `phy_mac` (PHY 10 §3.1) | 64-bit XGMII-semantic data with clock enable in all modes; sideband `link_up`, `speed`, `pause_tx_en`, `pause_rx_en`, `eee_en`, `rx_lpi`, `tx_lpi`, `link_epoch` |
| IF-16 `buf` (MEM 13 §4.1) | ports `mac_rx` (0) and `mac_tx` (1), class 0, guarantee 1.25 x line rate, prefetch FIFO of 8 cells on `mac_rx` per RX pool (RX_INGRESS; PKT_RX with `FEAT_L2PT`) |
| IF-17 `time_ns` (MEM 13 §4.2) | timestamp source; unscaled |
| IF-18 `cfg` | CSR window 0x06 (MEM 13 §13.1) |
| IF-19 `evt` / IF-20 `trace` | errors, rate-limited drop records, link events, frame trace |
| IF-21 `crp` | `clk_rx`, `clk_tx`, `clk_core`; `rst_link_n` (line side), `rst_dev_n`; `quiesce_req/ack` (bound 100 µs); `test_mode_en`; `acct_snap` |
| IF-26 `cpu_irq` | sources `IRQ_MAC` (11), `IRQ_MAC_STAT` (12) |

## 4. Frame sizes and timestamps

| Parameter | Default | With `FEAT_JUMBO` | CSR |
|---|---|---|---|
| Minimum frame (DA..FCS) | 64 B | 64 B | fixed |
| Maximum untagged frame | 1518 B | 9018 B (MTU 9000, ARCH OI-ARCH-12) | `MAC_MAX_FRAME` (<= build maximum) |
| Maximum tagged frame | 1522 B | 9022 B | `MAC_MAX_FRAME` + 4 |
| Jabber (RX truncation) | 2048 B | 10240 B | fixed |
| TX pad | to 60 B before FCS | same | `MAC_TX_CFG.PAD_EN` (default 1) |

Timestamps: RX `time_ns` is sampled in the line domain at the SFD and carried with the frame; TX `time_ns` is sampled
when the SFD is presented to IF-01. Accuracy +/- 1 line clock plus synchronizer uncertainty (<= 16 ns at 1G,
<= 13 ns at 10G); not IEEE 1588 grade (ARCH OI-ARCH-10).

- **EN-MAC-100** [MUST] RX frames shorter than 64 B (runts, after a valid SFD), longer than `MAC_MAX_FRAME` (+4 per
  tag) or exceeding the jabber limit MUST be dropped and counted with reasons `RX_RUNT`, `RX_OVERSIZE`; frames received
  with IF-01 `err` or an /E/ control MUST be dropped with `RX_PHY_ERR`. *Ref:* ARCH EN-ARCH-025; IEEE 802.3 cl.4.2.4.2.2; RFC 2819.
  *Verify:* BLK, CONF.
- **EN-MAC-101** [MUST] `MAC_MAX_FRAME` MUST NOT be settable above 1518 B unless the build has `FEAT_JUMBO`, and then
  not above 9018 B (9022 B tagged); the MAC MUST NOT transmit a longer frame. *Ref:* ARCH EN-ARCH-025, OI-ARCH-12. *Verify:* CSR test per build.
- **EN-MAC-102** [MUST] RX and TX timestamps MUST be taken from IF-17 `time_ns` with the accuracy stated above.
  *Ref:* ARCH OI-ARCH-10. *Verify:* BLK timing check.

## 5. RX pipeline

| Stage | Domain | Function |
|---|---|---|
| R1 deframer | line | detect /S/ + preamble + SFD (tolerates a shrunk preamble), timestamp, strip preamble/SFD, CRC-32 over DA..FCS, size policing, end with FCS result |
| R2 async FIFO | line -> core | 4 KiB (1G) / 8 KiB (`FEAT_10G`), 64-bit in, 128-bit out, Gray pointers; overflow drops the frame in progress (`RX_FIFO_OVF`) |
| R3 parser | core | DA filter (§7), VLAN strip and LIF map (§7.3), EtherType classification, IPv4/IPv6 and TCP/UDP checksum (§10), MAC control frame capture (§8) |
| R4 cell writer | core | writes the frame (without tag and FCS) into prefetched cells from RX_INGRESS, chains with `chain_append` per 256 B; frame filtered or failed -> `free` |
| R5 descriptor FIFO | core | 32 descriptors; when full, new frames are dropped at R4 (`RX_NET_STALL`) |

RX frame state machine (per frame, R1 to R5):

| State | Event | Next | Action |
|---|---|---|---|
| RX_IDLE | /S/ + SFD | RX_HDR | timestamp, start CRC |
| RX_HDR | 14 or 18 B received | RX_FILTER | DA, tag and EtherType known |
| RX_FILTER | accept | RX_BODY | allocate first cell |
| RX_FILTER | reject | RX_DISCARD | count `RX_FILTER_DA` / `RX_VLAN_UNKNOWN` / `RX_LLC` |
| RX_BODY | cell full | RX_BODY | next prefetched cell; on empty prefetch -> RX_DISCARD (`RX_NO_BUF`) |
| RX_BODY | /T/ | RX_CHECK | |
| RX_BODY | length > limit, IF-01 err, FIFO overflow, link down | RX_DISCARD | count reason; free cells |
| RX_CHECK | FCS ok, size ok | RX_DELIVER | build descriptor |
| RX_CHECK | FCS bad / runt | RX_DISCARD | `RX_FCS` / `RX_RUNT`; free cells |
| RX_DELIVER | descriptor FIFO not full | RX_IDLE | push descriptor |
| RX_DELIVER | descriptor FIFO full | RX_DISCARD | `RX_NET_STALL` |
| RX_DISCARD | frame end | RX_IDLE | |

- **EN-MAC-103** [MUST] The RX pipeline MUST implement the stages and state machine above, and MUST free every cell of
  a dropped frame before accepting the next frame's first cell. *Ref:* ARCH EN-ARCH-012. *Verify:* BLK leak check.
- **EN-MAC-104** [MUST] The RX path MUST accept back-to-back frames with a 5-byte minimum IPG (1G: 8 B shrunk preamble
  + IPG tolerance per 802.3 cl.35.2.3.7; 10G: 5 B per cl.46) at 64 B and maximum frame sizes without loss when NET and
  PBM meet their stated stall bounds. *Ref:* IEEE 802.3. *Verify:* BLK, PERF.

## 6. TX pipeline

| Stage | Function |
|---|---|
| T1 scheduler | selects the next `TxFrameDesc`: honor PAUSE / PFC state, then `ctrl` before `data` (EN-MAC-026) |
| T2 validation | `lif` valid, `len` <= `MAC_MAX_FRAME` - 18 (- 22 with tag), `txq` valid; else drop with `TX_BAD_DESC` / `TX_OVERSIZE` |
| T3 cell reader | IF-16 `read` of the chain into the store-and-forward FIFO behind a generated L2 header; then IF-16 `free` |
| T4 store-and-forward FIFO | 4 KiB (20 KiB with `FEAT_JUMBO`), holds the complete frame so checksums can be patched (§10) |
| T5 async FIFO | 1 KiB, core -> line |
| T6 framer | preamble/SFD, data, pad, FCS, IFG with DIC at 10G, PAUSE frame injection, LPI (§11.2) |

TX frame state machine:

| State | Event | Next | Action |
|---|---|---|---|
| TX_IDLE | descriptor selected | TX_FETCH | validate (T2) |
| TX_FETCH | frame fully in FIFO, checksums patched | TX_READY | `free` the chain |
| TX_FETCH | `ST_POISON` or read error | TX_DROP | `TX_POISON` |
| TX_READY | IFG elapsed and not paused | TX_SEND | timestamp at SFD |
| TX_SEND | last byte + FCS sent | TX_IDLE | `tx_done` if requested; counters |
| any | link down or `quiesce_req` | TX_FLUSH | drop queued frames with `TX_LINK_DOWN` / `TX_FLUSH`, `tx_done` status `ST_ABORTED` |
| TX_FLUSH | queues empty | TX_IDLE | |

### 6.7 Link fault handling

On IF-01 `link_up` = 0, or a local / remote fault indication (10G sequence ordered sets, reported by PHY), the MAC stops
sending frames, lets the PHY RS send idle or remote-fault per 802.3 cl.46.3.4, flushes TX within 10 µs (EN-MAC-061),
and drops the RX frame in progress (`RX_LINK_DOWN`).

- **EN-MAC-060** [MUST] The TX pipeline MUST implement the stages and state machine above; transmission of a frame MUST
  start only when the complete frame is in the store-and-forward FIFO, so no underrun can occur. *Ref:* IEEE 802.3
  cl.4. *Verify:* BLK test with PBM backpressure.
- **EN-MAC-061** [MUST] On link down, link fault or `quiesce_req`, the MAC MUST stop TX at a frame boundary (or truncate
  with IF-01 `err` if the link is already down), flush all queued descriptors within 10 µs with `tx_done` status
  `ST_ABORTED`, free their buffers, and count each with its reason. *Ref:* IFC EN-IFC-021. *Verify:* BLK, FI.
- **EN-MAC-062** [MUST] TX MUST insert at least 12 B of IPG between frames at 1G, and at 10G an average IPG of 12 B
  using the deficit idle count of 802.3 cl.46.3.1.4 (minimum 9 B, maximum 15 B). *Ref:* IEEE 802.3. *Verify:* BLK,
  CONF.
- **EN-MAC-063** [MUST] The MAC MUST pad frames shorter than 60 B (before FCS) with zero bytes and append the CRC-32
  FCS. *Ref:* IEEE 802.3 cl.3.2.9. *Verify:* BLK.

## 7. Filtering and VLAN

### 7.1 Unicast and broadcast

Per LIF (`L3.LIF_MAX`, default 1, max 4): one station address (`MAC_LIF_SA[l]`), optional 1 additional UC exact entry,
broadcast enable (default 1). Total UC exact entries: 8. With `FEAT_L2PT` in SEPARATE_MAC mode the host address `MAC_HOST_SA`
is also accepted (§12.1); in SHARED_MAC mode host and device share the station address.

### 7.2 Multicast

32 exact MC entries (shared across LIFs, each tagged with a LIF) plus a 256-bin hash per LIF indexed by CRC-32(DA)
bits [31:24], with a 4-bit reference count per bin managed by the MAC on `filter_set` / `filter_clr`. 32 entries cover
`L3.MCAST_GROUPS_MAX` = 16 per LIF for 2 LIFs exactly. ALLMULTI per LIF accepts every group address.

### 7.3 VLAN and LIF map

| Item | Behavior |
|---|---|
| RX tag | one 802.1Q tag (TPID 0x8100) stripped into `vlan_tci`; priority-tagged (VID 0) frames map to the untagged LIF |
| VID map | `MAC_VID_MAP[l]`: VID per LIF (`L3.LIF_MAX` entries) plus `UNTAGGED_LIF` (default LIF 0) |
| Unknown VID | dropped, `RX_VLAN_UNKNOWN` |
| TPID 0x88A8 or a second tag | dropped, `RX_VLAN_UNKNOWN` (Q-in-Q out of scope) |
| TX insert | `insert_vlan` = 1 inserts TPID 0x8100 + {`pcp`, DEI 0, VID of `lif`} |

- **EN-MAC-105** [MUST] The MAC MUST accept a frame only if its DA matches the station or UC entry of the frame's LIF,
  `MAC_HOST_SA` in SEPARATE_MAC mode, the broadcast address with broadcast enabled, an exact MC entry of that LIF, a set hash bin of that LIF, or any group
  address with ALLMULTI; others MUST be dropped with `RX_FILTER_DA` before any cell is allocated. *Ref:* IFC IF-03;
  L3 EN-L3-004. *Verify:* BLK, CONF.
- **EN-MAC-106** [MUST] MAC control frames (EtherType 0x8808) MUST be consumed by the MAC and never delivered to NET;
  frames with EtherType < 0x0600 MUST be dropped with `RX_LLC`. *Ref:* IEEE 802.3 cl.31. *Verify:* BLK.
- **EN-MAC-140** [MUST] VLAN strip, LIF mapping and insert MUST follow the table above; no event or frame on one LIF MAY
  change filter state of another LIF. *Ref:* L3 OI-L3-18. *Verify:* BLK with `L3.LIF_MAX` >= 2.

## 8. Flow control

| Function | Behavior | Enable |
|---|---|---|
| PAUSE RX (802.3 cl.31 Annex 31B) | on a valid PAUSE to 01-80-C2-00-00-01 or the station address, stop T1 after the current frame for quanta x 512 bit times; quanta 0 resumes | IF-01 `pause_rx_en` AND `MAC_FC_CFG.RX_EN` |
| PAUSE TX | when PBM `pressure[RX_INGRESS]` >= XOFF: send PAUSE quanta `MAC_FC_QUANTA` (default 0xFFFF), refresh every `MAC_FC_REFRESH` (default 0x7FFF quanta); when pressure <= WARN: send quanta 0 | IF-01 `pause_tx_en` AND `MAC_FC_CFG.TX_EN` |
| PFC (802.1Qbb, `FEAT_PFC`) | 8 classes; RX PFC frame pauses the TX queue mapped from each class by `MAC_PFC_MAP` (PCP -> `txq`); TX PFC from per-class RX pressure is not supported (one RX pool) and sends all classes together | `FEAT_PFC` and `MAC_FC_CFG.PFC_EN`; PAUSE and PFC are mutually exclusive |

- **EN-MAC-141** [MUST] PAUSE reception and generation MUST behave as in the table above; a received PAUSE MUST take
  effect within 512 bit times of its last byte (1G) / 1024 bit times (10G), and the `ctrl` queue is paused like `data`.
  *Ref:* IEEE 802.3 Annex 31B.3.7. *Verify:* BLK, CONF.
- **EN-MAC-142** [MUST] PAUSE frames MUST be generated even when the TX queues are paused by the partner, and MUST be
  inserted at the next frame boundary (<= one maximum frame time). *Ref:* IEEE 802.3 Annex 31B. *Verify:* BLK.
- **EN-MAC-143** [MAY] With `FEAT_PFC`, the MAC MAY implement PFC reception as in the table above. *Ref:* IEEE
  802.1Qbb. *Verify:* BLK when built.

## 9. FIFO sizing (rationale)

| FIFO | Size | Rationale |
|---|---|---|
| RX async (line -> core) | 4 KiB (1G), 8 KiB (`FEAT_10G`) | absorbs PBM `mac_rx` worst stall (64 `clk_core` cycles = 256 ns, 320 B at 10G), the per-frame descriptor and alloc overhead, and clock-tolerance drift (+/- 100 ppm over 9022 B = 2 B); the remaining space (> 3.5 KiB) holds 2 maximum non-jumbo frames when a cell allocation is late. Cut-through into PBM means jumbo frames need no full-frame FIFO on RX |
| RX descriptor | 32 entries | 32 x 64 B frames = 21 µs at 1G, 2 µs at 10G of NET stall before `RX_NET_STALL` drops; NET guarantees steady-state `ready` (IFC IF-03) |
| TX store-and-forward | 4 KiB; 20 KiB with `FEAT_JUMBO` | 2 maximum frames (2 x 1522 = 3044 B; 2 x 9022 + 2 headers = 18.1 KiB): one frame transmitting while the next is fetched and checksum-patched, sustaining line rate |
| TX async (core -> line) | 1 KiB | rate adaptation and CDC; more than 2 x the 128-bit/64-bit width conversion burst |
| PBM `mac_rx` prefetch | 8 cells | MEM EN-MEM-072: covers 8 x 64 B frames back to back while refill latency (16 cycles) elapses |

- **EN-MAC-170** [MUST] The MAC FIFOs MUST have at least the sizes above for the build. *Verify:* design review; PERF.

## 10. Checksum offload (OI-IFC-09)

RX: the parser computes, for unfragmented frames only, the IPv4 header checksum (IHL >= 5, total length consistent with
the frame) and the TCP/UDP checksum including the pseudo-header for IPv4 and for IPv6 when the next header is TCP or UDP
directly or after at most two extension headers of types Hop-by-Hop, Destination Options or Routing. Anything else
reports `none`. UDP over IPv4 with checksum 0 reports `none`. IPv6 UDP with checksum 0 reports `bad`.

TX (`csum_offload`): 1 = insert the IPv4 header checksum; 2 = IPv4 header + TCP/UDP checksum; 3 = TCP/UDP over IPv6.
The MAC locates headers by parsing the packet in the store-and-forward FIFO, computes the pseudo-header from the IP
header, writes the result (UDP result 0x0000 is sent as 0xFFFF) into the FIFO copy, never into PBM.

- **EN-MAC-160** [MUST] RX checksum status MUST be reported as specified above; a status of `ok` or `bad` MUST be
  correct for every frame for which it is reported. *Ref:* IFC OI-IFC-09; RFC 791, RFC 793, RFC 768, RFC 8200 §8.1.
  *Verify:* BLK with random and corrupted packets; CONF.
- **EN-MAC-161** [MUST] TX checksum insertion MUST produce the checksum required by the cited RFCs for kinds 1-3; a
  frame whose headers cannot be parsed for the requested kind MUST be dropped with `TX_CSUM_UNPARSEABLE` and reported
  in `tx_done` with `ST_INVAL`. *Ref:* IFC OI-IFC-09. *Verify:* BLK; IOP.

## 11. Loopback, EEE and DFT hooks

### 11.1 Internal loopback (DFT-01 b)

`MAC_LPBK.MODE`: 0 off; 1 internal - the TX framer output feeds the RX deframer in the line domain, the PHY TX sees idle,
IF-01 RX is ignored, the MAC reports link up at `MAC_LPBK.SPEED` to NET with a new epoch. Loopback is a non-security
diagnostic controlled by MGT, available in every lifecycle state (ARCH EN-ARCH-021) and used for field self-test (MEM
EN-MEM-427).

### 11.2 EEE (`FEAT_EEE`)

When IF-01 `eee_en` = 1 and `MAC_EEE_CFG.EN` = 1, the MAC asserts IF-01 `tx_lpi` after the TX path has been idle for
`MAC_EEE_IDLE_US` (default 100 µs). On a new frame it deasserts `tx_lpi` and waits `MAC_EEE_TW_US`, which firmware programs equal to
PHY `EEE_CTRL.TW_SYS_US` (PHY 10 EN-PHY-242; reset value 17 µs, covering 1000BASE-T Tw_sys_tx of 16.5 µs, 802.3
Table 78-4), before the next /S/ (EN-MAC-245). RX LPI (`rx_lpi`) only gates counters and the RX clock-enable.

### 11.3 Error injection (DFT-03)

| Register | Behavior | Access |
|---|---|---|
| `MAC_ERR_INJ.FCS_N` [15:0] | corrupt the FCS (invert bit 0) of the next N transmitted frames | `MG` |
| `MAC_ERR_INJ.TX_ERR` | assert IF-01 `err` in the middle of the next frame | `MG` |
| `MAC_ERR_INJ.RX_NOBUF_N` | treat the next N RX frames as `RX_NO_BUF` | `MG` |
| `MAC_INJ_CNT` | injections performed | RO |

- **EN-MAC-220** [MUST] The MAC MUST implement internal loopback per §11.1 with frames passing through every TX and RX
  stage except IF-01, at line rate. *Ref:* VER DFT-01 (b), OI-VER-04. *Verify:* DEV loopback test, PSI-07.
- **EN-MAC-221** [MUST] While internal loopback is active, the MAC MUST NOT transmit any frame to the PHY and MUST count
  looped frames in the normal counters plus `MAC_LPBK_CNT`. *Ref:* VER DFT-01. *Verify:* DEV test with a wire monitor.
- **EN-MAC-222** [MUST] The MAC MUST implement the error-injection fields of §11.3 with access type `MG` (MEM EN-MEM-030):
  writable only by MGT firmware, available in every lifecycle state, never directly by the host. *Ref:* VER DFT-03n,
  OI-VER-06; ARCH EN-ARCH-021; MEM §15.1. *Verify:* FI campaign on a SECURED part.

## 12. L2 packet path (host netdev) and IF-25

v1 adds raw-frame exchange between the network and a host netdev driver, running at the same time as the on-device
stack (Scott, 2026-12-04). The MAC decides per received frame whether it goes to the device stack (NET, IF-03), to the
host (HIF, IF-25) or to both, and arbitrates host frames against stack frames on transmit. IF-25 is "reserved, owner
MAC" in IFC v0.9; §12.2 defines it and OI-MAC-07 asks the Systems Architect to activate it.

### 12.1 Modes

| Mode (`MAC_PKT_CFG.MODE`) | Host identity | RX decision basis | Default |
|---|---|---|---|
| 0 OFF | none | everything to the device path (v0.3 behaviour) | builds without `FEAT_L2PT` |
| 1 SEPARATE_MAC | second unicast address `MAC_HOST_SA` (own IPs, own ARP/ND) | dst MAC first: host address -> host, station address -> device; steering table can override | **default with `FEAT_L2PT`** |
| 2 SHARED_MAC | the LIF station address and its IP addresses; the host owns a set of L4 ports | steering table (L3/L4 flow rules); miss -> `MAC_PKT_CFG.MISS_ACT` (default TO_HOST) | optional |

In SHARED_MAC mode firmware programs a TO_HOST entry for each port the host driver binds and a TO_DEVICE entry for
each port the device stack owns (DHCP client port 68 included); host-owned ports are reported by HIF/REG to firmware.

- **EN-MAC-280** [MUST] With `FEAT_L2PT` the MAC MUST implement the three modes of the table above; mode changes MUST
  take effect at a frame boundary with no frame delivered to both or neither path by mistake. *Ref:* Scott scope
  decision 2026-12-04; ARCH §2 `FEAT_L2PT` (OI-MAC-07). *Verify:* BLK mode-switch test under traffic.

### 12.2 IF-25 `l2pt` (owner: MAC)

```
interface l2pt version 0.1 {
  id IF-25; owner MAC; binding HW_STREAM (rx, tx, tx_done); clock clk_core;
  channel rx      : MAC -> HIF stream PktRxDesc { credits ready; }               // frames steered TO_HOST / DUP_BOTH
  channel tx      : HIF -> MAC stream PktTxDesc { credits per-queue (N_PKT_TXQ); error PktTxDone.status; }
  channel tx_done : MAC -> HIF event PktTxDone;                                  // one per PktTxDesc
  type PktTxDone struct { u32 cookie; u8 status; u8 queue; u16 drop_code; u64 timestamp; }
}
```

`PktRxDesc` (40 B, one beat on `l2pt_rx_desc[319:0]`):

| Off | Size | Field | Meaning |
|---|---|---|---|
| 0 | 12 | `data` | `BufRef` {head, len (DA to last payload byte, FCS removed, tag removed if stripped), offset 0, flags} |
| 12 | 1 | `queue` | host RX queue (from the steering action, RSS or the default queue) |
| 13 | 1 | `steer_rule` | matching entry index, 0xFE fixed rule, 0xFF miss / mode default |
| 14 | 2 | `vlan_tci` | stripped tag, 0 if none or not stripped |
| 16 | 1 | `status` | bit0 fcs_ok; bit1 vlan_stripped; [3:2] l3_csum; [5:4] l4_csum (as IF-03); bit6 ip_frag; bit7 from_stack |
| 17 | 1 | `l3_offset` | |
| 18 | 1 | `lro_segs` | `FEAT_LRO` segments coalesced, else 1 |
| 19 | 1 | rsvd | 0 |
| 20 | 4 | `rss_hash` | `FEAT_RSS` Toeplitz hash, else 0 |
| 24 | 8 | `timestamp` | `time_ns` at SFD (0 for from_stack frames) |
| 32 | 8 | rsvd | 0 |

`PktTxDesc` (32 B):

| Off | Size | Field | Meaning |
|---|---|---|---|
| 0 | 12 | `data` | `BufRef` of the complete L2 frame from DA (host builds DA, SA, EtherType; no FCS), cells in pool PKT_TX |
| 12 | 1 | `queue` | host TX queue 0 .. `N_PKT_TXQ` - 1 |
| 13 | 1 | `flags` | bit0 vlan_ins; bit1 want_ts; [3:2] csum_offload (encoding as IF-03); bit4 tso (`FEAT_TSO`); [7:5] rsvd |
| 14 | 1 | `l3_offset` | |
| 15 | 1 | `pcp` | priority for PFC / tag when vlan_ins |
| 16 | 2 | `vlan_tci` | tag to insert |
| 18 | 2 | `mss` | TSO segment size |
| 20 | 4 | `cookie` | returned in `PktTxDone` |
| 24 | 8 | rsvd | 0 |

Host-delivery from NET (SHARED_MAC fragments, §12.5): IF-03 gains channel `to_host` (NET -> MAC stream
`HostDeliverDesc` {`BufRef data` (reassembled L3 datagram), `lif`, `vlan_tci`, `src_mac[6]`, `dst_mac[6]`, `ethertype`,
`queue_hint`}); the MAC allocates one private PKT_RX header cell, writes the rebuilt L2 header into it, joins the
datagram with `chain_append` and delivers it on IF-25 `rx` with `from_stack` = 1 (OI-MAC-08).

- **EN-MAC-281** [MUST] The MAC MUST implement IF-25 with the layouts above, deliver a `PktRxDesc` only after FCS check,
  and return exactly one `PktTxDone` per accepted `PktTxDesc` in order per queue. *Ref:* IFC IF-25 (reserved,
  OI-MAC-07). *Verify:* BLK scoreboard with an IF-25 BFM.
- **EN-MAC-282** [MUST] IF-25 buffer ownership MUST follow IF-03 rules (EN-MAC-021): one reference per cell transferred
  per delivered frame; the MAC MUST free every PKT_TX cell after transmission or drop. *Ref:* IFC EN-IFC-008..011.
  *Verify:* DEV leak check.
- **EN-MAC-283** [MUST] The MAC MUST accept `HostDeliverDesc` on IF-03 `to_host` and deliver it on IF-25 as described,
  bounded to `MAC_TOHOST_MAX` (4) outstanding descriptors. *Ref:* OI-MAC-08. *Verify:* BLK.

### 12.3 Steering classifier

Entry format (`N_STEER` entries, default 32, minimum 16; build parameter):

| Field | Width | Valid/mask |
|---|---|---|
| `dst_mac` | 48 | valid bit |
| `vid` | 12 | valid bit (untagged frames match `vid` = 0 when valid) |
| `ethertype` | 16 | valid bit |
| `ip_ver` | 1 (4 / 6) | valid bit |
| `ip_proto` | 8 | valid bit (IPv6: final next header after at most two extension headers, as §10) |
| `dst_ip` | 128 (IPv4 uses bits [31:0]) | valid bit + prefix length 0-32 / 0-128 |
| `dst_port_lo` / `dst_port_hi` | 16 / 16 | valid bit; exact when lo = hi, else inclusive range |
| `icmp_type` | 8 | valid bit (ICMP for IPv4, ICMPv6 for IPv6) |
| `priority` | 8 | lower value wins; ties broken by lower index |
| `action` | 2 | 0 TO_DEVICE, 1 TO_HOST, 2 DUP_BOTH, 3 DROP |
| `queue` | 8 | host RX queue for TO_HOST / DUP_BOTH; 0xFF = RSS (`FEAT_RSS`) else default queue |
| `enable` | 1 | |

Every entry has a 32-bit saturating hit counter (frames) and a 64-bit octet counter.

Decision order for an accepted frame:

| Step | Rule | Result |
|---|---|---|
| 1 | FCS / size / LLC / MAC control checks (§5, §8) | as today |
| 2 | Fixed: broadcast ARP (EtherType 0x0806, DA ff:ff:ff:ff:ff:ff) | DUP_BOTH |
| 3 | Fixed: IPv6 ND (ICMPv6 133-137) to all-nodes or a solicited-node multicast address | DUP_BOTH |
| 4 | Fixed (SHARED_MAC only): any IPv4 or IPv6 fragment | TO_DEVICE (NET reassembles, §12.5) |
| 5 | Steering table, first match by priority | entry action |
| 6 | Other broadcast | TO_HOST (default queue); a table entry (for example DHCP to the device) wins in step 5 |
| 7 | Multicast | per-path membership (§12.4) |
| 8 | Unicast, SEPARATE_MAC | DA = `MAC_HOST_SA` -> TO_HOST; station address -> TO_DEVICE |
| 9 | Unicast, SHARED_MAC | `MISS_ACT` (default TO_HOST) |

L4 fields (`dst_port`, `icmp_type`) never match a non-first fragment, which is classified by its L2/L3 fields only; the
MAC does no reassembly.

Updates: software writes a shadow bank through `MAC_STEER_IDX` / `MAC_STEER_DATA[0..11]`; a write of
`MAC_STEER_COMMIT` = 1 swaps shadow and active at the next frame boundary (COMMIT reads 1 until done; then the new
shadow is a copy of the new active). `MAC_STEER_WR1` = 1 writes the staged entry directly into the active bank as one
atomic update between two frames.

- **EN-MAC-284** [MUST] The classifier MUST implement the entry fields, masks, prefix and range semantics and the
  decision order of the tables above for every frame at line rate, including 64 B frames with all `N_STEER` entries
  enabled. *Ref:* Scott decisions 2026-12-04. *Verify:* BLK against a reference classifier; PERF.
- **EN-MAC-285** [MUST] `N_STEER` MUST be >= 16 (default 32) and be reported in `MAC_CAP`. *Verify:* DFT-12 readout.
- **EN-MAC-286** [MUST] A bank swap and a single-entry write MUST each be atomic: every frame MUST be classified wholly
  by the old or wholly by the new table. *Verify:* BLK update-under-traffic test.
- **EN-MAC-287** [MUST] Per-entry hit and octet counters MUST count every frame decided by that entry, including DROP.
  *Verify:* BLK.
- **EN-MAC-288** [MUST] The MAC MUST NOT reassemble; in SHARED_MAC mode all IP fragments MUST go TO_DEVICE, and in all
  modes L4 match fields MUST NOT match non-first fragments. *Ref:* OI-MAC-08 (NET handover). *Verify:* BLK fragment
  tests; CONF.
- **EN-MAC-289** [MUST] The decision MUST be made before the first cell is allocated: the RX path holds the first
  192 B (or the whole frame if shorter) until classified, then allocates from PKT_RX (TO_HOST) or RX_INGRESS
  (TO_DEVICE, DUP_BOTH). A frame with headers beyond 192 B is classified on the fields available (absent fields do not
  match). *Ref:* MEM 13 §5.3 (pools PKT_RX / PKT_TX, OI-MEM-18). *Verify:* BLK.

### 12.4 Replication and multicast membership

DUP_BOTH frames are written once; the MAC takes one extra reference to each cell (IF-16 `ref`) and delivers the same
chain on IF-03 and IF-25. Cells delivered to both paths are read-only for both consumers (IFC EN-IFC-010).

Multicast membership per path: each MC exact entry gains a path bitmap {DEV, HOST}; each LIF has two 256-bin hash
bitmaps (device, host) and per-path ALLMULTI. A group frame goes to every path that has membership: one path -> that
path; both -> DUP_BOTH; none -> dropped `RX_FILTER_DA`. The host path's memberships are set by firmware from host
driver requests (via REG).

- **EN-MAC-290** [MUST] DUP_BOTH MUST deliver one frame copy by reference to each path with no data copy, and the
  frame MUST count once in RX totals and once in each path's counters. *Ref:* ARCH EN-ARCH-012. *Verify:* BLK,
  PBM census.
- **EN-MAC-291** [MUST] Multicast delivery MUST follow per-path membership as above; host memberships MUST NOT change
  device-path delivery and vice versa. *Verify:* BLK; IOP (IPv6 ND with the host and device on one link).
- **EN-MAC-292** [MUST] A full PKT_RX pool or a stalled IF-25 MUST drop only host-path frames (DUP_BOTH frames are then
  delivered to the device only) and MUST NOT trigger PAUSE unless `MAC_FC_CFG.PKT_PAUSE` = 1 (default 0); with
  `PKT_PAUSE` = 1, PKT_RX pressure >= XOFF also generates PAUSE. *Ref:* ARCH EN-ARCH-010. *Verify:* BLK starvation test.

### 12.5 Shared-MAC fragments

In SHARED_MAC mode NET reassembles all fragments in REASM, demultiplexes by port ownership and returns datagrams for
host-owned ports through IF-03 `to_host` (§12.2). The host sees `from_stack` = 1, a rebuilt L2 header and no FCS or
timestamp (OI-MAC-08, Protocol Stack Engineer).

### 12.6 TX arbitration

| Level | Sources | Rule |
|---|---|---|
| 0 | stack `ctrl` (IF-03 txq 1) | strict priority over stack `data` always (EN-MAC-026); over host frames while its token bucket (`MAC_CTRL_RATE`, default 20 % of line rate, burst 16 KiB) has tokens, else it joins level 1 at stack weight |
| 1 | stack `data` (txq 0) vs host class | deficit weighted round robin, quantum = weight x `MAC_TX_QUANTUM` (2048 B; 9216 B with `FEAT_JUMBO`); weights `MAC_TX_W_STACK` / `MAC_TX_W_HOST` 1-15, default 1 / 1 |
| 2 | host queues 0 .. `N_PKT_TXQ` - 1 | DWRR, weights `MAC_PKT_TXQ_W[q]` 1-15 (default 1) |

A source is eligible when it has a frame whose PFC class is not paused; ineligible sources keep but do not grow their
deficit. A received PAUSE stops all sources; with `FEAT_PFC` a paused class blocks only the queues whose head frame
uses it (host class from `pcp` / tag, stack per `MAC_PFC_MAP`). PAUSE / PFC frames the MAC generates bypass all
levels (EN-MAC-142).

- **EN-MAC-293** [MUST] The MAC MUST arbitrate TX as in the table above at every frame boundary. *Verify:* BLK with a
  reference scheduler.
- **EN-MAC-294** [MUST] With both level-1 sources backlogged and no pause, each MUST receive at least its weight share of
  the line rate minus the ctrl bucket rate, measured over any 1 ms window, and no eligible source MUST wait longer than
  (sum of the other sources' quanta + one maximum frame) of transmission time. *Verify:* PERF mixed traffic; BLK.
- **EN-MAC-295** [MUST] Pause interaction MUST follow the paragraph above: no deficit grows while paused, and no host
  queue whose head is in an unpaused class waits for a paused queue. *Ref:* IEEE 802.3 Annex 31B; 802.1Qbb.
  *Verify:* BLK.
- **EN-MAC-304** [MUST] Reset defaults MUST be `MAC_TX_W_STACK` : `MAC_TX_W_HOST` = 1 : 1 and `MAC_CTRL_RATE` = 20 %
  of line rate with a 16 KiB burst; MGT MAY change the weights in the range 1-15 and the ctrl bucket rate and burst
  at runtime through `MAC_TX_W` and `MAC_CTRL_RATE`. *Ref:* Project Lead 2026-12-04 (OI-MAC-10 closed). *Verify:* BLK
  reset-value and MGT-write tests; PERF at the defaults and at the ends of the range.

### 12.7 Host TX anti-spoof

| Check | Rule | Drop reason |
|---|---|---|
| Source MAC | SA equals `MAC_HOST_SA` (SEPARATE) or the LIF station address (SHARED), or one of 4 `MAC_PKT_SA_ALLOW` entries | `PKT_TX_SPOOF_SA` (0x02A1) |
| VLAN | tagged or `vlan_ins` frames: VID in the 8-entry `MAC_PKT_VID_ALLOW` list; untagged allowed when `MAC_PKT_CFG.UNTAG_OK` = 1 (default) | `PKT_TX_SPOOF_VLAN` (0x02A2) |
| EtherType policy | 8-entry `MAC_PKT_ETYPE` table {ethertype, allow/deny} then default (allow); 0x8808 always denied, 0x88A8 denied | `PKT_TX_ETYPE` (0x02A3) |
| ARP impersonation | ARP whose sender MAC is the station address or whose sender IPv4 is in `MAC_DEV_IP4[0..3]` (SEPARATE); any ARP reply or gratuitous ARP for a device IPv4 (SHARED) | `PKT_TX_SPOOF_ARP` (0x02A4) |
| IP source (SEPARATE) | IPv4 source in `MAC_DEV_IP4[]` or IPv6 source in `MAC_DEV_IP6[0..7]` | `PKT_TX_SPOOF_IP` (0x02A5) |
| ND impersonation | ICMPv6 NA (136) whose target is in `MAC_DEV_IP6[]`, or NS/RS/RA with SLLA = station address (SEPARATE); NA for a device address (SHARED) | `PKT_TX_SPOOF_ND` (0x02A6) |
| L4 source port (SHARED, `MAC_PKT_SPOOF.PORT_CHK` = 1, default) | TCP/UDP source port of an unfragmented frame from a shared IP must fall in an enabled TO_HOST steering entry's port range | `PKT_TX_SPOOF_PORT` (0x02A7) |
| Descriptor / size | queue valid, length 14 .. `MAC_MAX_FRAME` - 4 (or TSO limits) | `PKT_TX_BAD_DESC` (0x02A8), `PKT_TX_OVERSIZE` (0x02A9) |

`MAC_DEV_IP4` / `MAC_DEV_IP6` are written by firmware (NET) whenever device addresses change. Checks run in the TX
store-and-forward FIFO before transmission; each check has an enable bit in `MAC_PKT_SPOOF` (all on by default; the
register is `MG`, so the host cannot turn them off).

- **EN-MAC-296** [MUST] Every host frame MUST pass the enabled checks of the table above before any byte reaches IF-01;
  a failing frame MUST be dropped, counted under its reason, reported on IF-19 (rate-limited) and completed with
  `PktTxDone.status` = `ST_PERM` and `drop_code`. *Ref:* ARCH EN-ARCH-018. *Verify:* BLK spoof test set; FI.
- **EN-MAC-297** [MUST] The host path MUST NOT be able to emit a frame that impersonates the device stack's MAC or IP
  addresses with all checks enabled, and the check enables MUST be writable only by firmware (`MG`). *Ref:* SEC 31
  (host isolation, OI-MAC-09). *Verify:* BLK; security review.

### 12.8 Host-path offloads

| Offload | Rule | Requirement |
|---|---|---|
| TX checksum | `csum_offload` 1-3 as §10, applied to host frames | MUST |
| RX checksum status | as §10, reported in `PktRxDesc.status` | MUST |
| VLAN insert | `vlan_ins` inserts TPID 0x8100 + `vlan_tci` (subject to VID allow) | MUST |
| VLAN strip | `MAC_PKT_CFG.VLAN_STRIP` (default 1) strips one tag into `vlan_tci`; when 0 the tag stays in the frame | MUST |
| TSO (`FEAT_TSO`) | frames up to 64 KiB with `tso`: the TX reader fetches the headers once and segments the payload by `mss`, updating IPv4 total length / ID / header checksum, IPv6 payload length, TCP sequence, flags (FIN/PSH last only, CWR first only) and checksum | MAY |
| RSS (`FEAT_RSS`) | Toeplitz hash with 40-byte `MAC_RSS_KEY` over {IPv4/IPv6 src, dst, TCP/UDP ports}; 128-entry `MAC_RSS_IND` -> queue for actions with `queue` = 0xFF | MAY |
| LRO (`FEAT_LRO`) | per host queue with LRO on: coalesce in-order TCP segments of up to 8 flows (same 5-tuple, no flags other than ACK/PSH, no options other than timestamps) up to 64 KiB or 20 µs into one chain | MAY |

- **EN-MAC-298** [MUST] The MAC MUST implement the MUST offloads of the table above on the host path. *Ref:* RFC 791,
  793, 768, 8200. *Verify:* BLK; HDRV.
- **EN-MAC-299** [MAY] With `FEAT_TSO` the MAC MAY implement TSO as above; segments MUST then be indistinguishable on the
  wire from host-built frames. *Ref:* RFC 9293. *Verify:* BLK when built.
- **EN-MAC-300** [MAY] With `FEAT_RSS` the MAC MAY implement RSS as above, matching the Microsoft RSS hash definition.
  *Verify:* BLK when built.
- **EN-MAC-301** [MAY] With `FEAT_LRO` the MAC MAY implement LRO as above; it MUST NOT coalesce across a sequence gap, a
  checksum failure or flag change. *Verify:* BLK when built.

### 12.9 Counters and performance

Added counters: per path (DEV, HOST) RX frames / octets and TX frames / octets; per host queue RX and TX frames,
octets and drops; DUP_BOTH count; per steering entry (§12.3); per anti-spoof reason (§14); `to_host` deliveries.

- **EN-MAC-302** [MUST] The MAC MUST implement the added counters with §13 semantics and include them in the snapshot.
  *Ref:* VER DFT-02. *Verify:* BLK.
- **EN-MAC-303** [MUST] With the packet path enabled, the MAC MUST sustain the EN-MAC-240 throughput with any mix of
  device and host traffic, add <= 200 ns RX latency for classification at 1G (<= 100 ns at 10G), and keep the RX
  descriptor FIFO for IF-25 at 32 entries (`PKT_RX_HIF_STALL` drops beyond it). *Ref:* ARCH EN-ARCH-004.
  *Verify:* PERF; BLK.

## 13. Statistics and buffer accounting

Counters live in a core-domain counter SRAM, updated from line-domain event pulses; 64-bit counters are read low word
first (RC with high-word shadow, MEM §3.5). `MAC_STATS_SNAP` (SC) or PLT `acct_snap` latches all counters at once.

| Group | Counters (per LIF where marked L) | Width |
|---|---|---|
| RX totals | octets good, octets all, frames good, unicast (L), multicast (L), broadcast (L) | 64 |
| RX size bins (RFC 2819) | 64, 65-127, 128-255, 256-511, 512-1023, 1024-1518, 1519-`MAC_MAX_FRAME` | 32 |
| RX errors (RFC 2819 / 802.3 cl.30) | undersize, oversize, fragments (runt with bad FCS), jabbers, FCS errors, PHY symbol errors | 32 |
| RX control | PAUSE frames, PFC frames per class, unknown MAC control opcodes | 32 |
| RX checksum | l3 bad, l4 bad, l3/l4 none | 32 |
| TX totals | octets, frames, unicast (L), multicast (L), broadcast (L), size bins as RX | 64 / 32 |
| TX control | PAUSE sent, PFC sent, time paused (µs) | 32 |
| TX done | `tx_done` errors per status | 32 |
| LPI | TX LPI entries, TX LPI time (µs), RX LPI entries, RX LPI time | 32 |
| Drops | one counter per drop reason (§14) | 32 |
| Channel counters (EN-IFC-023) | IF-03 rx/tx/tx_done transactions, credit stalls (`ready` low cycles), errors; IF-16 port stalls | 32 |
| Buffers | `MAC_BUF_HELD`, `MAC_BUF_HELD_SNAP` (cells referenced: RX chain in progress + TX frames between accept and free) | 32 |

- **EN-MAC-180** [MUST] The MAC MUST implement the counters above with the stated widths; 32-bit counters saturate,
  64-bit counters wrap, and all are read-clear. *Ref:* RFC 2819; IEEE 802.3 cl.30; VER DFT-02, OI-VER-05.
  *Verify:* BLK counter checker.
- **EN-MAC-181** [MUST] Counters MUST survive link reset unless `MAC_CTRL.KEEP_CNT` = 0, and MUST reset on device warm
  reset and POR. *Ref:* MEM EN-MEM-381. *Verify:* BLK test.
- **EN-MAC-182** [MUST] `IRQ_MAC_STAT` MUST assert when any 32-bit counter reaches half scale, so firmware can
  accumulate before saturation. *Verify:* BLK test.
- **EN-MAC-183** [MUST] A snapshot (`MAC_STATS_SNAP` or `acct_snap`) MUST latch every counter in the same `clk_core`
  cycle. *Ref:* VER DFT-02. *Verify:* BLK test.
- **EN-MAC-184** [MUST] `MAC_BUF_HELD` MUST equal the number of PBM cell references the MAC holds at every cycle, and be
  0 after `quiesce_ack`. *Ref:* ARCH EN-ARCH-012; MEM EN-MEM-028, §5.10; VER DFT-07, OI-VER-10. *Verify:* DEV
  accounting invariant check.

## 14. Errors and drop reasons

Drop-reason codes use the MEM 13 §16.1 format (block code 0x02).

| Code | Name | Drop point | Trigger |
|---|---|---|---|
| 0x0201 | `RX_FCS` | R1/R4 | FCS mismatch |
| 0x0202 | `RX_RUNT` | R1 | < 64 B |
| 0x0203 | `RX_OVERSIZE` | R1 | > `MAC_MAX_FRAME` (+ tags) or jabber |
| 0x0204 | `RX_PHY_ERR` | R1 | IF-01 `err` / /E/ |
| 0x0205 | `RX_FILTER_DA` | R3 | DA filter miss |
| 0x0206 | `RX_VLAN_UNKNOWN` | R3 | unknown VID, 0x88A8, second tag |
| 0x0207 | `RX_NO_BUF` | R4 | prefetch empty, RX_INGRESS at CRIT (EN-ARCH-018 "RX_INGRESS exhausted") |
| 0x0208 | `RX_FIFO_OVF` | R2 | RX async FIFO overflow |
| 0x0209 | `RX_NET_STALL` | R5 | descriptor FIFO full |
| 0x020A | `RX_LINK_DOWN` | R1 | frame truncated by link loss |
| 0x020B | `RX_LLC` | R3 | EtherType < 0x0600 |
| 0x0281 | `TX_LINK_DOWN` | T1 | flushed by link down / fault |
| 0x0282 | `TX_OVERSIZE` | T2 | length over limit |
| 0x0283 | `TX_POISON` | T3 | PBM `ST_POISON` |
| 0x0284 | `TX_BAD_DESC` | T2 | stale handle, bad LIF or `txq` |
| 0x0285 | `TX_FLUSH` | T1 | flushed by `quiesce_req` |
| 0x0286 | `TX_CSUM_UNPARSEABLE` | T4 | offload requested, headers not parseable |
| 0x0221 | `PKT_RX_NO_BUF` | R4 | host-path frame, PKT_RX at CRIT or prefetch empty |
| 0x0222 | `PKT_RX_STEER_DROP` | R3 | steering action DROP |
| 0x0223 | `PKT_RX_HIF_STALL` | R5 | IF-25 descriptor FIFO full |
| 0x0224 | `PKT_RX_NO_MEMBER` | R3 | reserved (group frames without membership count as `RX_FILTER_DA`) |
| 0x02A1-0x02A9 | `PKT_TX_*` | T2/T4 | host TX anti-spoof and descriptor checks (§12.7) |

- **EN-MAC-200** [MUST] Every MAC drop MUST increment exactly one reason counter of the table above and be reported on
  IF-19 at most once per 100 ms per code with the count since the last report. *Ref:* ARCH EN-ARCH-018; MEM
  EN-MEM-380; VER DFT-08, OI-VER-05. *Verify:* BLK, oracle O4.
- **EN-MAC-201** [MUST] TX drops MUST also produce `tx_done` (`PktTxDone` for host frames) with `ST_ABORTED` (flush, link down), `ST_INVAL` (bad
  descriptor, oversize, checksum unparseable) or `ST_POISON`. *Ref:* IFC IF-03. *Verify:* BLK.
- **EN-MAC-202** [MUST] Protocol violations on IF-03 or IF-16 (stale handle, credit overrun, `valid` dropped before
  accept) MUST be reported on IF-19 with the interface ID and counted. *Ref:* IFC EN-IFC-014. *Verify:* BLK assertion.

## 15. Registers (window 0x06)

| Offset | Name | Access | Fields / reset |
|---|---|---|---|
| 0x000 | `MAC_ID` | RO | block ID 0x0011, version |
| 0x004 | `MAC_CAP` | RO | `FEAT_10G`, `FEAT_JUMBO`, `FEAT_EEE`, `FEAT_PFC`, UC entries 8, MC exact 32, hash bins 256, `L3.LIF_MAX` |
| 0x008 | `MAC_CTRL` | RW | RX_EN, TX_EN, KEEP_CNT (1), PROMISC_DIAG (MG) |
| 0x00C | `MAC_MAX_FRAME` | RW | 1518 (EN-MAC-101) |
| 0x010 | `MAC_TX_CFG` | RW | PAD_EN (1), IPG_BYTES (12, range 12-15) |
| 0x014 | `MAC_FC_CFG` | RW | RX_EN (1), TX_EN (1), PFC_EN (0) |
| 0x018 | `MAC_FC_QUANTA` / 0x01C `MAC_FC_REFRESH` | RW | 0xFFFF / 0x7FFF |
| 0x020 | `MAC_PFC_MAP` | RW | 8 x 1-bit PCP -> `txq` |
| 0x024 | `MAC_EEE_CFG` | RW | EN (0), IDLE_US (100), TW_US (17) |
| 0x028 | `MAC_LPBK` | RW | MODE (0), SPEED |
| 0x030 | `MAC_INT_STATUS` / 0x034 `MAC_INT_MASK` | W1C / RW | LINK_CHG, PAUSE_ON, RX_DROP, TX_DROP, PROTO_VIOL, STAT_HALF |
| 0x040 | `MAC_STATUS` | RO | link, speed, pause state, LPI state, FIFO levels |
| 0x050 | `MAC_STATS_SNAP` | SC | latch all counters |
| 0x060 | `MAC_ERR_INJ` / 0x064 `MAC_INJ_CNT` | MG / RO | §11.3 |
| 0x070 | `MAC_BUF_HELD` / 0x074 `_SNAP` | RO | EN-MAC-184 |
| 0x080 | `MAC_FLT_CMD` / 0x084 `MAC_FLT_DATA0` / 0x088 `MAC_FLT_DATA1` / 0x08C `MAC_FLT_STATUS` | RW / RW / RW / RO | `filter_set` / `filter_clr` realization (FilterEntry, Status) |
| 0x100 + 8 l | `MAC_LIF_SA_LO[l]` / `_HI[l]` | RW | station address of LIF l |
| 0x140 + 4 l | `MAC_VID_MAP[l]` | RW | VID [11:0], VALID [31] |
| 0x150 | `MAC_UNTAGGED_LIF` | RW | 0 |
| 0x200 | `MAC_UC_TBL[8]`, `MAC_MC_TBL[32]` | RO | readback of exact entries |
| 0x400 | `MAC_MC_HASH[l][8]` | RO | hash bin bitmap per LIF |
| 0x0C0 | `MAC_PKT_CFG` | RW (FW) | MODE (0), MISS_ACT (1 TO_HOST), VLAN_STRIP (1), UNTAG_OK (1), DEFAULT_RXQ (0) |
| 0x0C4 / 0x0C8 | `MAC_HOST_SA_LO` / `_HI` | RW (FW) | host unicast address (SEPARATE_MAC) |
| 0x0CC | `MAC_PKT_SPOOF` | MG | per-check enables (all 1), PORT_CHK (1) |
| 0x0D0 | `MAC_TX_W` | RW (FW) | W_STACK [3:0] (1), W_HOST [7:4] (1), QUANTUM; `MAC_CTRL_RATE` at 0x0D4 |
| 0x0D8 | `MAC_STEER_IDX` / 0x0DC `MAC_STEER_COMMIT` / 0x0E0 `MAC_STEER_WR1` | RW / SC / SC | §12.3 |
| 0x0E4-0x0EC | `MAC_FC_CFG2` (PKT_PAUSE), `MAC_TOHOST_MAX`, `MAC_STEER_STATUS` | RW / RW / RO | |
| 0x0F0 + 4 i | `MAC_STEER_DATA[0..11]` | RW | staged entry (§12.3) |
| 0x0C00-0x0DFF | `MAC_PKT_SA_ALLOW[4]`, `MAC_PKT_VID_ALLOW[8]`, `MAC_PKT_ETYPE[8]`, `MAC_DEV_IP4[4]`, `MAC_DEV_IP6[8]`, `MAC_PKT_TXQ_W[16]`, `MAC_RSS_KEY[10]`, `MAC_RSS_IND[128]` (packed) | RW (FW; spoof tables MG) | §12 |
| 0x0E00-0x0FFF | steering hit / octet counters, per-path and per-queue counters | RC | §12.9 |
| 0x800-0xBFF | counters (§13), drop reason counters at 0xA00 + 4 x (reason & 0x7F) + 0x100 x (reason >= 0x80) | RC | |

## 16. Clocks, CDC and reset

- **EN-MAC-260** [MUST] The MAC line side MUST run on `clk_rx` / `clk_tx` and reset with `rst_link_n`; the core side
  MUST run on `clk_core` and reset with `rst_dev_n`; the only crossings are the RX and TX async FIFOs, the sideband
  synchronizers (MEM EN-MEM-025/026) and the counter event pulses (toggle synchronizers). *Ref:* ARCH EN-ARCH-011;
  MEM §6.3. *Verify:* static CDC check.
- **EN-MAC-261** [MUST] On `quiesce_req` the MAC MUST stop RX at a frame boundary, flush TX (EN-MAC-061), free all held
  cells including the RX prefetch use, and raise `quiesce_ack` within 100 µs. *Ref:* MEM EN-MEM-190; IFC EN-IFC-021.
  *Verify:* FI reset test with traffic.
- **EN-MAC-262** [MUST] After `rst_link_n` release the MAC MUST wait for IF-01 `link_up` and a stable `speed` before
  enabling RX/TX, and MUST raise `link_event` with the new epoch. *Ref:* PHY 10 §3.1. *Verify:* BLK.

## 17. Timing and performance

| Item | 1G | `FEAT_10G` |
|---|---|---|
| RX/TX throughput | 1 Gb/s full duplex, 1.488 Mpps at 64 B | 10 Gb/s full duplex, 14.88 Mpps at 64 B |
| RX latency: last FCS byte at IF-01 to `RxFrameDesc` valid | <= 1 µs | <= 0.5 µs |
| TX latency: `TxFrameDesc` accept to SFD at IF-01 (1518 B frame, idle link, PBM uncontended) | <= 2 µs (includes the PBM fetch of the whole frame, about 0.4 µs) | <= 1.5 µs |
| PAUSE reaction | 512 bit times | 1024 bit times |
| Link event to NET | <= 10 µs | <= 10 µs |

- **EN-MAC-240** [MUST] The MAC MUST sustain the throughput of the table above in both directions simultaneously for
  every frame size from 64 B to the build's `MAC_MAX_FRAME` (+ tags) with minimum IPG, with no drop while NET and PBM
  meet their stall bounds. *Ref:* ARCH EN-ARCH-004. *Verify:* PERF (TOPO-6), BLK.
- **EN-MAC-241** [MUST] RX and TX latencies MUST meet the table above under the stated conditions (idle link, frame
  sizes 64 B and 1518 B, measured at the IF-01 and IF-03 boundaries). *Ref:* VER §10. *Verify:* BLK timing monitor.
- **EN-MAC-245** [MUST] When EEE is active, after deasserting `tx_lpi` the MAC MUST NOT start a frame (/S/) earlier
  than `MAC_EEE_CFG.TW_US` later. *Ref:* IEEE 802.3 cl.78.5; PHY 10 EN-PHY-242. *Verify:* BLK; CONF with an EEE peer.

## 18. Datasheet inputs

> **DATASHEET INPUTS** for DS (60). The MAC has no package pins (its line side is reached through PHY 10 pins).

| Item | Value |
|---|---|
| Standards | IEEE 802.3 (full duplex), 802.1Q (single tag), 802.3x PAUSE, 802.3az EEE (`FEAT_EEE`), 802.1Qbb PFC RX (`FEAT_PFC`) |
| Frame size | 64-1518 B (1522 tagged); 9018 B (9022 tagged) with `FEAT_JUMBO` |
| Filters | 8 UC exact, 32 MC exact, 256-bin MC hash per LIF, up to 4 LIFs (VLANs) |
| Offloads | IPv4 header checksum, TCP/UDP checksum (IPv4/IPv6) RX check and TX insert; VLAN strip/insert |
| Host packet path (`FEAT_L2PT`) | separate-MAC (default) or shared-MAC mode; `N_STEER` flow-steering rules (default 32) on dst MAC, VLAN, EtherType, IP version/protocol, dst IP prefix, dst port range, ICMP type; actions to device / to host queue / both / drop; ARP and ND replication; DWRR TX sharing; anti-spoof (SA, VLAN, EtherType, ARP/IP/ND impersonation, port); optional TSO, RSS, LRO |
| Counters | RFC 2819 etherStats, 802.3 cl.30 MAC counters, per-reason drop counters |
| Performance | §17 table |
| Power (MAC share, est.) | 25 mW at 1G line rate, 140 mW at 10G (included in MEM 13 §17.5) |

## 19. Verification hooks

| Hook | Requirements | VER |
|---|---|---|
| IF-03 scoreboard, buffer ownership | EN-MAC-020..026 | BLK TB-MAC, DEV leak check |
| Frame size, IPG, FCS, pad | EN-MAC-002, EN-MAC-060, EN-MAC-062, EN-MAC-063, EN-MAC-100, EN-MAC-101, EN-MAC-104 | BLK, CONF (CS-ETH) |
| Filtering, VLAN, LIF isolation | EN-MAC-105, EN-MAC-106, EN-MAC-140 | BLK, CONF |
| Flow control | EN-MAC-141..143 | BLK, IOP (switch) |
| Checksum offload | EN-MAC-160, EN-MAC-161 | BLK, CONF |
| Loopback and injection | EN-MAC-220..222 | DEV, PSI-07, FI on SECURED parts |
| Counters, drop reasons, accounting | EN-MAC-180..184, EN-MAC-200..202 | oracle O4, DFT-02/07/08 |
| Reset and quiesce | EN-MAC-061, EN-MAC-260..262 | FI, STA (CDC) |
| Performance, latency, EEE | EN-MAC-240, EN-MAC-241, EN-MAC-245 | PERF, BLK |
| Packet path: modes, IF-25, classifier, replication | EN-MAC-280..292 | BLK reference classifier, IF-25 BFM, HDRV |
| TX arbitration and pause | EN-MAC-293..295, EN-MAC-304 | BLK, PERF mixed traffic |
| Anti-spoof | EN-MAC-296, EN-MAC-297 | BLK spoof set, FI, security review |
| Host offloads, counters, performance | EN-MAC-298..303 | BLK, HDRV, PERF |

## 20. Open issues

| ID | Issue | Proposed default | Needs |
|---|---|---|---|
| OI-MAC-01 | CLOSED: `FEAT_PFC` is canonical in ARCH v0.9 (OI-ARCH-25). Open sub-item: PFC is RX-only (one RX pool), §8. | RX-only PFC. | Systems Architect (confirm RX-only is acceptable) |
| OI-MAC-02 | IF-03 v0.2 minor additions: `TxDone`, `LinkState`, `FilterEntry` types, `status` bit 6 `ip_frag`, `flags` bit 4 `want_ts`, `csum_offload` encoding. | As §3.1. | Systems Architect (IFC), Protocol Stack Engineer (NET) |
| OI-MAC-03 | NET RX stall bound: the 32-entry descriptor FIFO gives 2 µs at 10G minimum frames before `RX_NET_STALL`. | NET keeps `ready` high in steady state (IFC IF-03); NET to state its worst stall. | Protocol Stack Engineer |
| OI-MAC-04 | Multiple LIFs: VID map and per-LIF filters support `L3.LIF_MAX` up to 4 (answers L3 OI-L3-18). | Baseline 1 LIF. | Protocol Stack Engineer |
| OI-MAC-05 | Hardware timestamps accuracy (+/- 16 ns) is not IEEE 1588 grade. Keep the field for future use (ARCH OI-ARCH-10). | confirm no 1588 product need | with Scott via Project Lead |
| OI-MAC-06 | Uniform drop-reason enumeration (MEM OI-MEM-04). | MAC codes as §14. | Systems Architect, Verification Engineer |
| OI-MAC-07 | IF-25 `l2pt` is "reserved" in IFC v0.9 and `FEAT_L2PT` is reserved in ARCH §2. Activate both with the IDL of §12.2; add pools PKT_RX / PKT_TX (MEM OI-MEM-18); add tags `FEAT_TSO`, `FEAT_RSS`, `FEAT_LRO`. | §12.2 as written. | Systems Architect |
| OI-MAC-08 | Shared-MAC mode: NET reassembles all fragments, demultiplexes by port ownership and hands host-owned datagrams back on the new IF-03 `to_host` channel (IF-03 v0.3); NET must also program TO_HOST / TO_DEVICE port entries and `MAC_DEV_IP4/6`. | §12.2, §12.5. | Protocol Stack Engineer; Systems Architect (IF-03 v0.3) |
| OI-MAC-09 | Host isolation policy: confirm the anti-spoof checks of §12.7 as the security boundary between host netdev traffic and the device stack, and that `MAC_PKT_SPOOF` is `MG`. | All checks on, `MG`. | Security Engineer |
| OI-MAC-10 | Closed (Project Lead 2026-12-04): DWRR default 1:1 between stack and host data; control token bucket 20 % of line rate, 16 KiB burst; both configurable via MGT (EN-MAC-304). | - | - |
| OI-MAC-11 | Packet-path verification content (reference classifier, spoof set, mixed-traffic fairness) to be added to 50-verification.md. | §19 hooks. | Verification Engineer |
