# Help wanted

The protocol work is mostly done. What's left needs **signals and equipment we don't have**. If
you can help with any item below, open an issue and we'll arrange how to get the file or
information to us.

Requests are listed in order of value. The first one matters most by a wide margin.

---

## 1. One recording of a busy iDEN control channel ⭐

**The short version:** a **receive-only** IQ recording of an iDEN base station's **control
channel**, at **851–869 MHz** (or 935–940 MHz), **2–5 minutes** long, from a site that is **in
use**, recorded **without overloading the receiver**.

You don't transmit anything. You don't need a phone, Motorola software, or any decoding. An old
wideband recording of the 800 MHz SMR band that's sitting on a drive may also qualify.

### Why

The physical layer, framing, error-correction coding, and layer-3 message formats are recovered
and checked against Motorola's own firmware. What's missing is a small set of physical-layer
values that the handset's DSP computes at runtime. They don't appear in any firmware image we
can read, so they can only be measured from a real signal. Every recording we hold is either
idle (filler, no real signalling) or too distorted to use.

See [`docs/OPEN_QUESTIONS.md`](docs/OPEN_QUESTIONS.md) for exactly what a good recording would
settle.

### Finding the signal

**Look for width, not structure.** An iDEN carrier is a **flat-topped block about 17.4 kHz
wide** in a 25 kHz channel. That's about **twice as wide** as the DMR and P25 signals around it.
A control channel is **keyed continuously**.

You will **not** see four subcarriers. iDEN does carry four (at ±2.25 kHz and ±6.75 kHz), but each
is 4.8 kHz wide and they sit only 4.5 kHz apart, so they merge. The measured difference between
subcarrier centres and the gaps between them is **0.7 dB**, which a waterfall can't show.

![Annotated spectrum of a real off-air iDEN downlink](docs/img/iden_psd_annotated.png)

*Averaged spectrum of a real control channel recorded off-air at 855.137 MHz. Flat top, steep
shoulders, no visible subcarrier structure.*

![Waterfall of a real off-air iDEN downlink](docs/img/iden_waterfall_zoom.png)

*The same signal as a waterfall: one continuous block. Regular on/off bursting means you've
found a traffic channel instead. Send it anyway if that's all you have; it just answers fewer
questions.*

![The same signal in a 1.25 MHz span](docs/img/iden_waterfall_wide.png)

*At ordinary band-scanning zoom it's a thin sliver and easy to scroll past. (This view comes
from a re-recording of a replay. It's shown only for scale.)*

![Width comparison against DMR, P25 and NXDN](docs/img/iden_width_vs_others.png)

*Why width gives it away: the band is mostly 12.5 kHz DMR/P25 and 6.25 kHz NXDN. (Schematic.
Only the iDEN row comes from a measurement.)*

| Property | Value |
|---|---|
| Downlink (what we want) | **851–869 MHz**, or **935–940 MHz** |
| Uplink (not what we want) | 806–825 MHz (−45 MHz), or 896–901 MHz (−39 MHz) |
| Channel → frequency | `851.000000 MHz + 0.0125 × n` (or `935.006250 MHz + 0.0125 × n`) |
| Channel | 25 kHz wide on a 12.5 kHz raster |
| Occupied bandwidth (99 %) | ~17.4 kHz |
| Modulation | 4 subcarriers, 16-QAM each, 4000 symbols/s, root-raised-cosine β ≈ 0.2 |
| Timing | 15 ms slot · 90 ms frame (6 slots) · idle fill repeats every 46 slots (690 ms) |

### Which channel, and when

- **The control channel**, meaning the one that's always on. Please **don't** target voice
  traffic. We don't want anyone's audio and it doesn't contain what we need.
- **Record while the site is busy.** This matters more than anything else on this page. When a
  site is quiet, its control channel still transmits, but it sends filler instead of real
  signalling, and a filler recording is useless however clean it is. All three off-air
  recordings we hold turned out to be idle. A populated area during business hours is usually
  enough. You don't need to place a call.
- **Two sites beat one.** One of the values we need (the colour code's sync and pilot patterns)
  can only be measured *relative to* the cell's own pilot. Two cells using different colour codes
  settle it by comparison. If you can record two different sites, 30–60 seconds each is plenty.
  The two recordings don't need to be made at the same time.

### Recording settings

| Setting | Requirement |
|---|---|
| Format | `cf32` (interleaved float32 I/Q) preferred; `cs16`, int16 stereo WAV (I = left, Q = right), or SigMF also fine. **Say which.** |
| Sample rate | At least 96 kHz complex. Multiples of 32,000 are ideal; 250 k, 500 k, 1.25 M and 2 M are all fine. **State it exactly.** |
| Tuning | **50–200 kHz off** the channel centre is preferred, to avoid the DC spike. **State the LO exactly.** |
| Duration | At least 70 s; 2–5 minutes preferred. **One continuous file.** No gaps, retunes, or gain changes. |
| Gain | **AGC off.** Fixed manual gain for the whole recording. |

### Level and linearity: the part that usually goes wrong

Every recording we hold failed here, including our own. **The failure is overload, not weak
signal.** An overloaded front end produces a file that *looks* fine, with good SNR and a clean
spectrum, but contains distortion that no processing can remove.

| Check | Pass | Our failed recordings |
|---|---|---|
| Peak sample | below 0.6 of full scale (hard limit 0.85), no clipping | — |
| Peak-to-average power ratio | 9–12 dB | ~5 dB (compressed) |
| Out-of-band shoulder | ≤ −34 dBc | −11 dBc |
| Error vs. averaging | falls as 1/√N when you average repeats | **flattens out**, so unusable |

**If in doubt, add physical attenuation rather than reducing gain.** Turning gain down *after*
an overloaded LNA doesn't undo the damage. Our worst recording showed +23 dB of spectral
regrowth with **no ADC clipping at all**: all of the saturation happened in the analog stages.

We run these checks on any file we receive. You don't have to.

### Please include

- SDR model
- Centre/LO frequency, plus the channel frequency if different
- Sample rate, sample format, byte order
- Gain per stage, and confirmation that AGC was off
- Antenna, plus any attenuator or filter
- Duration and UTC start time
- Rough location and the licensee/system, if known
- A spectrum or waterfall screenshot

### What we do *not* want

- ❌ Any transmitting
- ❌ Voice traffic or anyone's audio
- ❌ Any decoding on your part

---

## 2. Base-site test equipment

Either of these would generate a real control channel on the bench, under controlled and
repeatable conditions:

- **A Motorola/General Dynamics R2660D service monitor with the iDEN option.** Its "iDEN Mobile"
  mode simulates a base site and walks a handset through control-channel access, registration,
  and dispatch. This is effectively the whole network path in one box. We evaluated it from
  documentation, but buying one isn't currently realistic.
- **An operational software load for a Motorola Gen 3 iDEN Site Controller (iSC / ACG).** We have
  a working Gen 3 controller. Its boot and install firmware run and its interfaces self-test, but
  it has no operational application load, so it can't bring up a cell. That load was normally
  delivered to operators from the network's management centre (OMC) as part of a system
  release. We'd also need a compatible Base Radio.

If you have, or know the fate of, either one (including surplus or retired operator equipment),
please get in touch.

---

## 3. Documentation

- **The iDEN Common Air Interface specification** (Motorola document 68P81129E10). It defines the
  exact bit-level composition of each slot. We don't have it.
- Anyone who worked on iDEN infrastructure or handset DSP firmware and can describe, even
  approximately, how the control channel's broadcast messages were segmented into slots.

---

## 4. MOTOtalk recordings (smaller asks)

These are cheap and receive-only. They help the off-network side of the project:

- **A recording made next to the *receiving* phone** during a MOTOtalk call, with the caller far
  away or attenuated. This would show whether the called phone sends an acknowledgement.
- **A pair of paging recordings on channel 2 / code 1 and channel 1 / code 2** from the same
  phone. These pin down how channel number maps to RF frequency, and where the code sits in the
  setup message.

Suitable settings: centred on 915 MHz, at least 30 MS/s, covering 902–928 MHz.

---

## How to send

Open an issue describing what you have (no file needed yet), and we'll work out a transfer
method together. Please **don't** attach RF recordings to issues or pull requests. See
[`CONTRIBUTING.md`](CONTRIBUTING.md).
