# MOTOtalk (off-network direct mode)

MOTOtalk is the iDEN handset's **phone-to-phone push-to-talk mode**. It needs no base station, no
network, no registration, and no external timing source: two handsets simply find each other
over the air. Motorola describes it as deliberately **asynchronous and self-contained**. It
belongs to the same family as Motorola's DTR-series digital walkie-talkies.

It's a **completely separate air interface** from the iDEN network. Different band, different
modulation, different framing. Little of the network-side work in
[`AIR_INTERFACE.md`](AIR_INTERFACE.md) applies to it directly. (An early hypothesis in this project
that the two shared their coding was wrong.)

Status labels (Measured / Firmware / Patent / Open) are as in that document. "Measured" here
means measured from SDR recordings of real i576 handsets.

---

## 1. Enabling it

MOTOtalk is switched on and configured through the handset's configuration data, so a phone
without it enabled won't offer it. The configuration also includes a separate transmit
calibration table for this mode, alongside the cellular bands' tables.

## 2. Physical layer

| Property | Value | Status |
|---|---|---|
| Band | 902–928 MHz ISM | Firmware + Measured |
| Access | frequency-hopping spread spectrum | Measured |
| Carrier grid | **51 carriers**, `f(k) = 902.525 + 0.5 × k` MHz, k = 0…50 | Firmware + Measured |
| Hop order | `H(n) = (8 × n) mod 51` | Firmware (a 51-entry table, stored 5 times) |
| Modulation | **8-level FSK** | Measured |
| Symbol rate | **≈ 3.2 kBd** (measured ~3234 Bd) | Measured |
| Deviation step | 1584 Hz between levels; levels 0–7 span about ±11.1 kHz | Measured |
| Pulse shaping | Gaussian-shaped frequency pulse; 99 % occupied bandwidth about 12 kHz | Measured |
| Hop dwell (paging) | 86.5 ms | Measured |
| Burst timing | 5 ms idle / out-of-burst window | from Motorola's published GPL kernel source |

The grid and hop structure match the publicly documented DTR-series hopsets (see
[`SOURCES.md`](SOURCES.md)).

An early analysis read the symbol rate as 6.4 kBd with every symbol "doubled". That was an
artefact of demodulating at twice the true rate. Demodulated at ~3234 Bd, the doubling disappears.

## 3. Channels and codes

The user interface offers **10 channels × 15 codes**.

- **Channels change the hopping.** At channel 1 the measured frequencies match the grid above with
  no offset. For other channels there are two candidate rules, and they agree at channel 1, which
  is all that has been recorded:
  - a uniform **+50 kHz × (channel − 1)** shift of the whole grid, which is what public DTR
    documentation describes; or
  - a firmware table of per-channel starting offsets, which predicts different frequencies.

  **Open:** one recording on channel 2 would decide between them.
- **Codes don't change the hopping.** They act like talkgroup filters carried inside the
  call-setup payload. **Open:** where in the payload the code sits.

## 4. Call setup ("paging") (Measured)

A call begins with a fixed paging sequence that an idle handset can catch without already being
synchronized.

- **12 hops, one carrier at a time**, 86.5 ms each. For channel 1 the hop plan is:

  | Phase | Carriers (MHz) |
  |---|---|
  | Preamble | 903.525 → 921.525 → 912.525 |
  | Data A | 921.025 → 903.025 → 912.025 |
  | Data B | 905.025 → 903.525 → 917.525 |
  | Data C | 906.025 → 925.525 → 920.525 |

- **The preamble uses its own deviation**: a ±4372 Hz square wave, 8 symbols high and 8 low. This
  is *not* one of the data levels.

  **This turned out to be the key to acquisition.** The first synthesized pages used a preamble
  about 10 % too wide, and a real handset ignored them completely. With the measured deviation, the
  handset responds.
- The paging data carries **no separate CRC** that the application processor checks. Acceptance
  is decided in the DSP against thresholds: sync correlation, frequency error, signal strength,
  signal-to-noise, and per-slot checks of colour code, slot descriptor, and associated control.
- This structure (preamble, synchronization, identity, then payload, with the caller retrying if
  nobody answers) matches the call-setup framework in Motorola's patent US 8,565,145. With no
  other radio in range, the caller retries and then shows "user not available", just as that
  framework predicts.

### Burst types and link states (Firmware)

The firmware names the burst types a call is built from: preamble, sync, control, traffic, and
several identity, acknowledgement, and dummy bursts. It also names the link states: **scan → sync
→ transmit preamble → sync idle → traffic**, with separate states for sending and receiving
identity and acknowledgement.

There are two addressing modes:

- **Channel + code**: a broadcast to everyone on that channel/code. No handshake.
- **Private**: addressed to one radio. It needs an **identity + acknowledgement handshake** before
  any voice is sent.

### Private-call addressing (Measured)

Recordings of private calls between known phones showed where the addresses go:

- **Destination**: in the first data block, on the 903.025 / 912.025 / 921.025 MHz carriers, at
  symbol positions 13, 23, 33, and 43 (one symbol in each group of ten).
- **Source**: in the following block, as a variable-length field of decimal digits.
- The rest of the payload is **scrambled differently on every call**. That's why simple
  call-to-call comparisons failed until positions stable *within* one configuration were compared
  *across* configurations.
- **Open:** the exact mapping from digits to symbols. A few more controlled recordings should
  settle it.

## 5. Voice

- The voice codec is **VSELP**, the same family used on the network side.
- **Open:** decoding arbitrary voice. Each burst's coded block starts at an offset that the DSP
  computes at runtime, and that origin is unknown. Every offline approach has been run with
  proper controls and come back negative, including a known-audio "periodicity" test that should
  have found the right decoding if the coding model were right. An earlier, apparently partial
  decoding signal turned out to be a statistical artefact (see [`METHODS.md`](METHODS.md)).
- Capturing a handset's coded voice in a test transmit mode also needs the handset to have
  acquired frame timing from another radio first. So the next step needs a **second, synchronized
  transmitter** acting as the timing master, rather than more recordings.

## 6. What has been demonstrated

- **A synthesized page triggers a real, unmodified handset.** A call-setup sequence built from
  scratch and transmitted at minimum power makes a real i576 (channel 1, code 1) ring with an
  incoming MOTOtalk call. Replayed recorded voice is **intelligible** on the handset.
- **A passive receiver for channel/code (group) calls.** These calls are one-way broadcasts with no
  acknowledgement, so following them is purely receive-only. Offline hop-level matching reaches
  about 99 %.

## 7. What's still open

| Item | Needs |
|---|---|
| Arbitrary voice decode/encode | A synchronized second transmitter to hold a handset in a sustained transmit state |
| Does the called phone acknowledge? | One recording made next to the *receiving* phone |
| Answering a private call as "radio N" | The acknowledgement above, the digit mapping, and a real-time listen-and-respond loop |
| Channel → frequency rule, code → payload position | One receive-only recording pair |

See [`HELP_WANTED.md`](../HELP_WANTED.md) §4.
