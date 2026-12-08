# Open questions: what we still need to know

Each unknown is listed with why it matters, what would answer it, and what has already been
ruled out. Anything that can be settled offline has been tried. What remains needs a signal or
equipment we don't have; see [`HELP_WANTED.md`](../HELP_WANTED.md).

---

## Network side: getting a handset to camp

### 1. The colour-code sync/pilot map ⭐

**What:** the full mapping from a cell's colour code to the absolute sync and pilot values it
transmits (the "96-entry sync/pilot colour-code map"), including which pilot set a cell uses.

**Why it matters:** a handset throws away any signal whose colour-code markers don't match. This is
the main reason a synthesized cell that is otherwise correct isn't accepted.

**What's known:** positions, rotation, conjugate-pair structure, and *relative* values are all
measured. The reference recording's colour code reads as C = 1 (see
[`AIR_INTERFACE.md`](AIR_INTERFACE.md) §4).

**Why it can't be finished from one recording:** the receiver has to use the pilot as its
amplitude and phase reference, so every symbol is measured *relative to* the pilot. Locking on the
pilot alone also leaves a four-way ambiguity in slot phase. This is a structural limit, not a
quality problem.

**What would answer it:** recordings of **two cells using different colour codes**. These would
also give an independent check of C = 1. A base-site simulator would answer it directly.

**Ruled out:** further firmware analysis (the values are computed in the DSP at runtime and appear
in no readable image); reading the values from constant cells in a single recording; a live
handset debug mode that was hoped to expose them (tested; the command isn't accepted); buying a
service monitor (too expensive for now).

### 2. How broadcast messages are packed into slots

**What:** how the System Information message's segments are bit-packed into slot payloads, and
how they're scheduled across slots and superframes.

**Why it matters:** without it, a synthesized control channel can't carry a broadcast the handset
can parse.

**What's known:** the error-correction coding and the placement of coded bits within one slot (from
firmware); the reassembled message's structure (from firmware); a 688-bit slot budget.

**What would answer it:** decoding a **busy** control channel. This is now the **only** route. No
bit-cursor, FEC-decode, or de-interleave code exists in any layer-3 firmware examined. Five
separate static methods also failed to find the routine that walks one particular dispatch table.

**Ruled out:** decoding the 855.137 MHz recording's payload. It is idle fill, and that has been
shown with a calibrated test. **Don't try again.**

### 3. The 24 unexplained bits per slot

**What:** the measured slot has 178 data cells (712 bits), but the documented payload is 688 bits.

**What would answer it:** a busy-channel decode (same as #2).

### 4. Meaning of most system-information elements

**What:** 12 of the 13 information-element tags in the broadcast are unnamed. An unnamed
configuration value is reached through a separate 366-record dispatch table, and an
interconnect-vs-dispatch location-area split is an untested candidate for it.

**Why it matters:** not for camping. A synthesized cell can leave most of them empty or nominal.
This is depth, not a blocker.

### 5. Why the latest synthesized downlink shows no sync on a handset

**What:** a downlink built to the full measured geometry was radiated to a monitored handset at
four attenuation levels, and never produced a sync report. Waveform continuity, sample rate, LO,
AGC, and receiver tuning have all been ruled out.

**Remaining suspects:** receive level, which wasn't controlled in open air (an inline attenuator
and a cabled or shielded setup would control it); and whether that handset's firmware version
reports sync through the diagnostic path being watched at all (it has never been seen to report
on that version).

### 6. The Network ID's relationship to the colour code

See [`CONTROL_CHANNEL.md`](CONTROL_CHANNEL.md) §5. Not on the critical path, because a handset
checks Network ID only after it has locked onto the physical layer.

## Off-network side (MOTOtalk)

| Question | What would answer it | Ruled out |
|---|---|---|
| Where each voice burst's coded block starts (needed for arbitrary voice) | A synchronized second transmitter that holds a handset in sustained test transmit, then a recording of its output | Every offline decoding approach, with controls; a known-audio periodicity test; better recordings (signal-to-noise, geometry, demodulation and symbol rate are all excluded); the diagnostic-console path |
| Does the called phone send an acknowledgement? | One recording made next to the receiving phone | All existing recordings were made next to the caller |
| Digit → symbol mapping for private-call addresses | A few more controlled private-call recordings | — |
| Channel number → RF frequency for channels 2–10 | One channel-2 paging recording | — |
| Where the code sits in the setup payload | One code-2 paging recording | Treating it as a hopping parameter (it isn't one) |

## Beyond camping (not started)

Once a handset camps, the next unknowns are the **registration and authentication exchange**,
then call control for dispatch and interconnect. They're defined in
[`NETWORK_ARCHITECTURE.md`](NETWORK_ARCHITECTURE.md) but deliberately not worked on, because none
of them can be tested until a handset camps.
