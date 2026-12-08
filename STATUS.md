 # Status

A plain-language snapshot of where the research stands. **Last updated: November 2026.**

## The goal

**An open, software-defined iDEN network that real handsets treat as real**: they camp on it,
register, and use its features. It's the iDEN equivalent of Osmocom (GSM/UMTS) or 1xBTS (CDMA).
The work has two phases:

1. **Get a handset on the air.** Either through the network path, where a handset goes from
   `Please Wait — Connecting` to `Ready` with signal bars on a synthesized cell
2. **Provide network services.** Registration, over-the-air provisioning, phone calls, and
   push-to-talk dispatch, across several handsets. See
   [`docs/NETWORK_ARCHITECTURE.md`](docs/NETWORK_ARCHITECTURE.md).

**Phase 1 is the critical path, and it's waiting on hardware.** It isn't waiting on more reverse
engineering: every offline route to the remaining values has been tried and the negative results
are documented. What's left needs a real signal or a base-site instrument. See
[`HELP_WANTED.md`](HELP_WANTED.md).

---

## Network path

| | Capability | State |
|---|---|---|
| ✅ | Two-way RF with an SDR | Transmit, receive, and real-time operation all work |
| ✅ | Physical layer | Modulation, slot / frame / superframe timing, band plan, and bit budget all established |
| ✅ | Handset uplink | A live handset's transmission recorded and demodulated |
| ✅ | Handset control | The service software's USB provisioning protocol independently reimplemented; configuration data read and written |
| ✅ | Configuration and storage layout | Decoded exactly |
| ✅ | Downlink waveform | A synthesized waveform validated against a real off-air recording |
| ✅ | Error-correction coding | Recovered from DSP firmware; round-trips with zero errors |
| ✅ | Bit placement within a slot | Recovered from firmware and consistent with Motorola's patents |
| ✅ | Slot geometry on real air | Sync alphabet, pilot rotation and sign pattern, and colour-code positions measured; colour code read as C = 1 |
| ✅ | Accurate receiver | A data-aided demodulator with 0.43 % error on a clean signal |
| ✅ | Broadcast message structure | System Information (message 0x30) identified and its element layout recovered on two different handsets |
| ⏳ | Colour-code sync/pilot values | **Blocked:** needs recordings of two cells on different colour codes |
| ⏳ | Broadcast packing into slots | **Blocked:** needs a recording of a *busy* control channel |
| ⏳ | Handset acquisition | A synthesized downlink once produced a genuine physical-layer lock on a real handset. The latest, fully corrected waveform hasn't yet produced a reported sync. |
| 🎯 | **Handset shows `Ready`** | Not yet achieved |

## Off-network path (MOTOtalk)

| | Capability | State |
|---|---|---|
| ✅ | Call setup synthesized from scratch | A real, unmodified handset receives the call; replayed audio is intelligible |
| ✅ | Passive receiver for group/channel calls | Receive-only; about 99 % hop-level match |
| ✅ | Hopping grid and hop order | Confirmed from firmware and recordings |
| ✅ | Private-call addressing | Destination and source fields located in recordings |
| ⏳ | Arbitrary voice | **Blocked:** needs a synchronized second transmitter |
| ⏳ | Called-party acknowledgement | **Blocked:** needs one recording made next to the receiving phone |
| ⏳ | Answering private calls | Depends on the item above |
| ⏳ | All channels and codes | **Blocked:** needs one receive-only recording pair |

## Network services (phase 2)

Not started. Each depends on a handset first camping and registering:

- Registration and authentication
- Over-the-air provisioning
- Phone calls (interconnect)
- Push-to-talk dispatch (private and group)
- Several handsets on one synthetic site

## What would move things forward

In order of value (details in [`HELP_WANTED.md`](HELP_WANTED.md)):

1. A recording of a **busy** iDEN control channel, ideally from **two sites**
2. Base-site test equipment, or an operational load for the bench site controller
5. The iDEN Common Air Interface specification, or anyone who knows its contents

## Ground rules

All transmitting is in licensed SMR or ISM spectrum, at minimum power, near-field, against
personally owned handsets, with explicit per-session authorization. iDEN is a retired standard,
and this work is not aimed at any live commercial network. Receiving is unrestricted.
