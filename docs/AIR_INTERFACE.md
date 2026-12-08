# The iDEN air interface (network side)

This document covers how an iDEN base station and handset exchange radio signals: the band plan,
modulation, slot structure, the overhead symbols in each slot, and the error-correction coding.
Each claim is marked with how firm it is:

- **Measured**: confirmed on real over-the-air or hardware-loopback signals.
- **Firmware**: recovered from handset firmware and checked byte-for-byte.
- **Patent**: stated in a Motorola patent, but not yet confirmed independently.
- **Open**: unknown. These are collected in [`OPEN_QUESTIONS.md`](OPEN_QUESTIONS.md).

Higher layers (logical channels, the broadcast system-information message, camping) are covered
in [`CONTROL_CHANNEL.md`](CONTROL_CHANNEL.md). Sources are listed in [`SOURCES.md`](SOURCES.md).

---

## 1. Band plan

iDEN uses the 800 MHz and 900 MHz Specialized Mobile Radio (SMR) bands. A channel is 25 kHz
wide, placed on a 12.5 kHz raster.

| Band | Downlink (base → handset) | Uplink (handset → base) | Duplex spacing |
|---|---|---|---|
| 800 | 851–870 MHz | 806–825 MHz | 45 MHz |
| 900 | 935–940 MHz | 896–901 MHz | 39 MHz |

**Channel number to frequency (Firmware + Measured):**

```
800 band downlink:  f = 851.000000 MHz + 0.0125 MHz × n
800 band uplink:    f = 806.000000 MHz + 0.0125 MHz × n
900 band downlink:  f = 935.006250 MHz + 0.0125 MHz × n
```

The 800 MHz formula was checked against a live handset uplink at 806.0125 MHz (n = 1) and the
reference downlink recording at 855.1375 MHz (n = 331). The handset's own neighbour-list decoder
uses the same 851.000000 and 935.006250 MHz bases (see [`CONTROL_CHANNEL.md`](CONTROL_CHANNEL.md)).
The 900 MHz base hasn't been checked against 900 MHz hardware.

## 2. Modulation (Measured + Patent)

Each 25 kHz channel carries **four subcarriers**, symmetric about a suppressed centre carrier:

| Subcarrier | Label used here | Offset from centre |
|---|---|---|
| Lower outer | LO | −6.75 kHz |
| Lower inner | LI | −2.25 kHz |
| Upper inner | RI | +2.25 kHz |
| Upper outer | RO | +6.75 kHz |

- Each subcarrier runs **16-QAM at 4000 symbols/s** with root-raised-cosine shaping, roll-off
  about 0.2. That's 4 bits × 4 subcarriers = 16 bits per symbol time, so **64 kbit/s gross**.
- Each subcarrier is about 4.8 kHz wide and they're 4.5 kHz apart, so they **overlap into one flat
  block**. The measured 99 % occupied bandwidth is **~17.4 kHz**. The measured difference between
  subcarrier centres and the gaps between them is only 0.7 dB.
- **16-QAM mapping:** a 4-bit symbol `b3 b2 b1 b0` maps `(b3, b2)` to the I level and `(b1, b0)` to
  the Q level, each Gray-coded:

  | bits | 00 | 01 | 11 | 10 |
  |---|---|---|---|---|
  | level | +3 | +1 | −1 | −3 |

  So `0000` is (+3, +3) and `1010` is (−3, −3). The handset's DSP holds this mapping as a lookup
  table, and the whole table reduces to a single 3-bit permutation combined with a fixed XOR
  pattern (Firmware).

## 3. Time structure

| Unit | Duration | Notes |
|---|---|---|
| Symbol | 0.25 ms | per subcarrier |
| **Slot** | **15 ms** | 60 symbol positions × 4 subcarriers = 240 symbol cells |
| Frame | 90 ms | 6 slots |
| Superframe | 720 ms | 8 frames |

- **6:1 mode** (dispatch / push-to-talk) gives a call one slot per frame.
- **3:1 mode** (interconnect phone calls) gives a call two slots per frame, for better voice
  quality.
- **Split mode** divides a 15 ms slot into two 7.5 ms half-slots. Uplink (handset) bursts use
  half-slots.
- Base-site timing is disciplined to GPS in a real network. For a single emulated site, the SDR's
  own clock is enough.

## 4. What's inside a downlink slot

Each slot is a grid of **4 subcarriers × 60 positions** (numbered 0–59). Most cells carry
payload. A fixed set carry overhead that the receiver uses to lock on.

### 4.1 Overhead map

| Element | Positions | Status |
|---|---|---|
| **Sync** | 0, 1, 2 on all four subcarriers (12 symbols) | Measured |
| **Pilots**, outer (LO, RO) | 5, 13, 21, 29, 37, 45, 53 (every 8th, from 5) | Measured |
| **Pilots**, inner (LI, RI) | 9, 17, 25, 33, 41, 49, 57 (every 8th, from 9) | Measured |
| **Constant overhead cells** | 3 on RI and RO · **11 on all four** · 59 on all four | Measured |
| **Associated control (ACP) bursts** | about 7–9 and 39–41 on LO; about 17–19 and 41–43 on RO | Patent (intermittent, so hard to see in a long average) |
| **Slot descriptor (SDB)** region | about 3–10 | Measured (by elimination) |
| **Data** | everything else (178 cells) | Measured |

The constant cells came from scoring all 240 cells for stability across 166 slots of a real
recording. The two populations separate cleanly: overhead cells score 0.990–0.997, data cells
average about 0.19, and nothing falls in between.

Two of those findings differ from what has been published:

- **Position 11** holds a constant symbol on all four subcarriers, but **no published slot map
  shows anything there**.
- The colour-code cells are at **positions 3 and 59**. One patent figure was previously read as
  "58". Re-reading the image confirmed that was a transcription error, and 58 reads as ordinary
  data on air.

### 4.2 Sync

- **Measured:** all 12 sync symbols have **constant amplitude**, and their phases relative to each
  other lie on a **45° grid**.
- **Measured (confirms a patent):** mirror-image subcarriers carry **complex-conjugate** sync
  symbols: LO is the conjugate of RO, and LI is the conjugate of RI. This is the design rule in
  US 5,343,499. It makes the combined sync waveform real-valued, which simplifies the receiver's
  sync filter, and it halves the number of free sync values from 12 to 6. The measured mismatch
  was 0.023 (LO/RO) and 0.045 (LI/RI).
- **Measured:** the sync pattern **rotates by ±90° every slot**: LO and RI step +90° per slot, LI
  and RO step −90°. Conjugation reverses the direction of rotation, which is why mirror pairs turn
  in opposite directions. The same rotation applies to the payload cells.
- **Open:** the *absolute* sync values. Every measurement is relative to the cell's own pilot (see
  §4.3).

### 4.3 Pilots

- Pilots are 16-QAM **corner points** that the receiver uses as its amplitude and phase reference.
- **Measured:** pilots **rotate ±90° per slot along with the sync**, and **alternate sign from one
  pilot to the next** along the lattice. Accounting for this improved the pilot fit on the
  reference recording by a factor of about 177 (residual from 2040 % to 11.5 %). A static pilot
  model, which this project's own transmitter originally used, doesn't fit real air at all.
- **Open:** which of several possible **pilot sets** a given cell uses. Because the receiver must
  treat the pilot as its own reference, one recording can't reveal the pilot's absolute value.
  Two cells on different colour codes can.

### 4.4 Colour code

The colour code is a short per-cell value (16 possibilities) that stops a handset locking onto
a neighbouring cell on the same frequency. A handset that receives a technically valid signal
with the wrong colour code throws it away.

- **Patent:** carried as two QPSK-corner "reserve" symbols near the start and end of each slot
  (US 2009/0156223, US 6,873,614).
- **Measured:** the reference recording reads **colour code C = 1**, by the method in §4.5.
- **Open:** the full mapping from colour code to sync and pilot values, which is the 96-entry
  "sync/pilot colour-code map". That's the main missing piece for a handset to accept a
  synthesized cell. See [`OPEN_QUESTIONS.md`](OPEN_QUESTIONS.md).

### 4.5 Idle slots, and reading the colour code from them

When a slot has nothing to carry, the base station fills its payload with a known filler
sequence rather than leaving it empty. US 6,396,825 describes the scheme, and the reference
recording matches it:

- A circular buffer holds **47 sixteen-bit words**. Each idle slot transmits **41** of them,
  starting at:

  ```
  start = ((1 + C) × (1 + (S mod 46))) mod 47
  ```

  where **C** is the colour code (0–15) and **S** is the slot number (0–30239).
- **One 16-bit word is one symbol time**: 4 bits on each of the four subcarriers. The fill goes
  into payload cells only, skipping the pilot lattice.
- Because the start index advances by (1 + C) each slot, **the colour code can be read from how
  fast the filler slides**, without knowing the buffer's contents. The measured slide is 2
  positions per slot, giving **C = 1**. Fitting the full formula picks C = 1 with a score of 0.996,
  against 0.21–0.26 for the other 15 codes. Both halves of the recording agree independently.
- The `S mod 46` term explains why idle content repeats every **46 slots (690 ms)**.
- The buffer's 47 values are undocumented. A search confirmed they are **not** a simple
  linear-feedback shift register sequence, but they aren't needed to read C.

**Caveat:** this is one method, and the slide rate is exactly what separates the codes, so the
two checks above aren't fully independent. A second, independent check (decoding the slot
descriptor using US 5,754,734) came back **inconclusive**, possibly because that block is also
scrambled by slot number in a way not yet modelled. A recording from a second site is the
strongest remaining check.

## 5. Bit budget per slot (Patent/documentation + Firmware)

Motorola's system documentation gives a 15 ms slot this payload:

| Part | Bits |
|---|---|
| Embedded signalling | 24 |
| Error-correction-protected bits | 304 |
| Voice (or control payload on a control slot) | 360 |
| **Total** | **688** |

The 6:1 and 3:1 modes use the same 688-bit unit. They differ only in how often it's sent and
whether it's spread across one or two slots.

**Open:** the measured slot has 178 data cells × 4 bits = 712 bits, which is **24 bits more** than
688. (The earlier estimate of 182 data cells gave a 40-bit gap.) Those 24 bits are presumably
extra overhead or padding, but where they go hasn't been established.

## 6. Error-correction coding and interleaving (Firmware)

This was recovered from the signal-processing (DSP) firmware of an iDEN baseband: the coding
tables were extracted directly, and the encoder chain was traced and reimplemented. An
independent encoder round-trips with **zero residual errors**, and the result is consistent with
Motorola's patents.

### Control channel payload

- **Code:** systematic, **rate 1/2, constraint length 6** convolutional code, generators
  **40 (systematic) and 55 (parity)** in octal.
- **Chain:** 166 information bits → 332 coded bits (166 two-bit pairs) → **interleaved** by a
  166-entry permutation → **truncated to 304 bits** by dropping the last 14 pairs (28 bits).
- That truncation gives **unequal error protection**: 138 bits are fully protected, and 28 bits
  lose their parity and are effectively sent uncoded.
- The exact order in which coded bits are placed into a slot, including the puncturing, was also
  recovered from firmware and is consistent with the patents.

### Voice / traffic

- Voice uses a **different** code: rate 1/2, constraint length 5, generators **35 and 23** octal.
  It is one of a bank of codes in the DSP (rates 1/2, 1/3 and 1/4). An early mistake in this
  project was attributing this code to the control channel.
- Interleaver tables of several sizes are present (99, 126, and 166 pairs, plus a 336-entry
  table), apparently one per mode (6:1, 3:1, split). A 51-entry table that was first taken for an
  interleaver turned out to be the MOTOtalk frequency-hopping order (see [`MOTOTALK.md`](MOTOTALK.md)).
- The vocoder is **VSELP**. The DSP firmware also contains an AMBE implementation.

### What the coding doesn't tell us

Firmware shows how a block of bits is coded and placed into a slot. It does **not** show how a
broadcast message is **cut into segments and scheduled across slots and superframes**. No
bit-cursor, FEC-decode, or de-interleave code exists in any of the layer-3 firmware examined,
because that work happens in the DSP at runtime. The only remaining way to learn it is to decode
a real, busy control channel. See [`HELP_WANTED.md`](../HELP_WANTED.md).

## 7. What has been demonstrated with this model

- A synthesized downlink built to the measured geometry (sync alphabet, rotating and alternating
  pilots, rotating payload, measured colour-code positions) **decodes bit-exactly** after going
  through real SDR hardware on a cabled loopback.
- The same receiver that locks onto the real base-station recording also locks onto the
  synthesized one.
- An earlier synthesized downlink produced a **genuine physical-layer sync on a real, unmodified
  handset**: the handset detected and locked onto it, but didn't camp.
- The most recent waveform was radiated at minimum power to a monitored handset at four
  attenuation levels. **It hasn't yet produced a reported sync.** Waveform continuity, sample rate,
  LO, AGC, and tuning have been ruled out. Receive level and the handset's diagnostic reporting
  path have not.

Measurement methods and accuracy figures are in [`METHODS.md`](METHODS.md).
