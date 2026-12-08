# Technical notes: overview

iDEN (integrated Digital Enhanced Network) was Motorola's cellular and push-to-talk dispatch
system. Nextel deployed it in the US from the 1990s until the network shut down in 2013, and
carriers elsewhere used it too. It combines a TDMA network layer with an unusual four-subcarrier
16-QAM radio. Its handsets also have an independent off-network walkie-talkie mode called
**MOTOtalk**.

This page summarizes the key numbers. Details, evidence, and confidence levels are in the topic
documents:

| Document | Covers |
|---|---|
| [`AIR_INTERFACE.md`](AIR_INTERFACE.md) | Band plan, modulation, slot structure, sync / pilots / colour code, idle fill, error-correction coding |
| [`CONTROL_CHANNEL.md`](CONTROL_CHANNEL.md) | Logical channels, camping and registration, the system-information broadcast, scan lists, Network ID |
| [`MOTOTALK.md`](MOTOTALK.md) | The off-network direct mode: frequency hopping, 8-FSK, call setup, addressing |
| [`NETWORK_ARCHITECTURE.md`](NETWORK_ARCHITECTURE.md) | The whole network from handset to core, and what an emulator needs |
| [`HANDSET.md`](HANDSET.md) | The i576's processors, firmware layout, and reference devices |
| [`METHODS.md`](METHODS.md) | Measurement rigs, demodulator accuracy, and lessons learned |
| [`OPEN_QUESTIONS.md`](OPEN_QUESTIONS.md) | Everything still unknown, and what would answer it |
| [`SOURCES.md`](SOURCES.md) | Patents, open-source releases, and prior work |

---

## Network air interface at a glance

| | |
|---|---|
| Bands | 800 MHz SMR (downlink 851–870, uplink 806–825, 45 MHz duplex); 900 MHz SMR (downlink 935–940, uplink 896–901, 39 MHz duplex) |
| Channel | 25 kHz on a 12.5 kHz raster; downlink f = 851.000 MHz + 12.5 kHz × n |
| Modulation | 4 subcarriers at ±2.25 and ±6.75 kHz, 16-QAM, 4000 symbols/s each, RRC β ≈ 0.2; 64 kbit/s gross; ~17.4 kHz occupied |
| Timing | 15 ms slot (60 symbols × 4 subcarriers) · 90 ms frame (6 slots) · 720 ms superframe |
| Modes | 6:1 dispatch (1 slot per frame), 3:1 interconnect (2 slots per frame), split mode (7.5 ms half-slots) |
| Slot overhead | Sync at positions 0–2; pilots every 8th position (5… on outer, 9… on inner subcarriers); constant cells at 3, 11, and 59 |
| Sync | Constant amplitude, 45° phase grid, conjugate pairs across mirror subcarriers, rotates ±90° per slot |
| Colour code | 16 values; read as C = 1 on the reference recording via the idle-fill pattern |
| Control coding | Rate-1/2, K = 6 systematic convolutional code (octal 40, 55); 166 bits → 332 → interleaved → truncated to 304 |
| Voice | VSELP, protected by a separate rate-1/2, K = 5 code (octal 35, 23) |
| Slot budget | 688 bits = 24 signalling + 304 FEC + 360 voice / control |
| Broadcast | System Information = message 0x30; segmented (9-byte segments, 2 banks); 13 tag-length-value elements; tag 107 = neighbour channel list |

## MOTOtalk at a glance

| | |
|---|---|
| Band | 902–928 MHz ISM, frequency hopping |
| Grid | 51 carriers, f = 902.525 MHz + 0.5 MHz × k; hop order H(n) = 8n mod 51 |
| Modulation | 8-FSK at ≈ 3.2 kBd, 1584 Hz per level, Gaussian-shaped |
| Paging | 12 sequential hops of 86.5 ms; a dedicated ±4372 Hz square-wave preamble |
| Addressing | 10 channels (change hopping) × 15 codes (filters in the setup payload); private calls carry decimal-digit source and destination fields |
| Voice | VSELP; burst-level coding not yet decoded |

## Corrections to earlier versions of this repository

The July 2026 version of these notes has since been refined:

- The **colour code** is in more cells than the two the patents show: constant symbols are
  measured at positions 3, 11, and 59. Position 11 appears in no published map.
- The sync symbols aren't arbitrary 16-QAM points: they have constant amplitude on a 45° phase
  grid.
- The MOTOtalk grid has **51** carriers rather than 50, and its symbol rate is about 3.2 kBd.
- What blocks camping is now narrower and better understood: see
  [`OPEN_QUESTIONS.md`](OPEN_QUESTIONS.md).
