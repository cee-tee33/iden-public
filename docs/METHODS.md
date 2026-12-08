# Methods, measurement, and lessons learned

How the findings in this repository were measured, how accurate the tools are, and the
mistakes that cost the most time, written down so others don't repeat them.

---

## 1. Hardware and safety

- **SDR:** LimeSDR-USB, used through SoapySDR / LimeSuite on macOS. (The Windows USB 3 driver path
  for this board didn't work.)
- **Transmit rules:** all transmitting falls in licensed SMR spectrum (851–870 MHz) or the 900 MHz
  ISM band. It's done at **minimum power, near-field, into a shielded enclosure or dummy load where
  possible**, against personally owned handsets, and only with explicit authorization for each
  session. The project's tools refuse to transmit unless that authorization is given. Receiving
  has no such restrictions.
- **Reference recording:** a 5.25-second off-air recording of an iDEN control channel at
  855.137 MHz, from a network operating in 2013. It's used for analysis only and isn't published.

## 2. The cabled loopback: a known-answer test rig

A coaxial cable from the SDR's transmit port to its receive port is the **only setup where the
exact transmitted samples are known**. That allows signal quality to be measured **with no
demodulator involved**, by comparing directly against the file that was sent.

- **The RF chain itself measures 5.4–5.7 % EVM** (error vector magnitude) on good runs.
- **Watch out:** EVM varies widely between device opens, from 5.2 % to 38.9 % with identical
  settings, but stays stable within one open. Ten likely causes were tested and ruled out,
  including drive level, IQ imbalance, LO leakage, timing slips, drift, compression, and
  interference. The root cause is unknown. Image rejection tracks EVM, but correcting the image
  doesn't fix it. **Never trust a single run.** Use several runs, or a quality gate.
- There's no inline attenuator. Keep transmit gain well below the receiver's input limit.

## 3. Demodulators: blind vs. data-aided

| Receiver | No hardware (source file) | Loopback (5.70 % reference) |
|---|---|---|
| Blind (estimates timing and phase from the payload) | **17.45 %** | 13.8 % |
| Blind, repaired | 2.10 % | 8.7 % |
| **Data-aided** (uses sync and pilot symbols) | **0.43 %** | **5.73 %** |

**The blind receiver had a 17.45 % error floor of its own.** iDEN slots are short (60 symbols),
and blind carrier, phase, and timing estimation doesn't converge in that time. A burst-length
sweep showed the floor falling slowly: 64 symbols → 29 %, 512 → 15 %, 3500 → 12 %. Every "the
recording is too distorted" verdict from the blind receiver was partly a verdict on the receiver.
The ≤ 12 % quality target being applied couldn't even be measured with that tool.

The **data-aided receiver** estimates timing and per-slot phase only from the 11–12 known
overhead symbols in each slot. That keeps the payload as an independent measurement. Its own
loss on hardware is about 0.6 %, so what it reports is the signal, not the tool. The largest
single error it removed came from a periodicity artefact in an FFT-based resampler.

## 4. Idle vs. occupied: content beats quality

A control channel is continuously keyed, so on a waterfall it always *looks* active. When the site
is quiet, though, the slots carry **filler** rather than real signalling.

- Of the three off-air recordings held, one has **no pilot lattice at all**. The other (855.137 MHz)
  does lock, but its payload is a **fixed pattern repeating every 46 slots**, which is idle fill.
- An error-correction test on that payload scores **exactly the same as a shuffled control**
  (0.1086 vs. 0.1086). The same test recovers a planted codeword at a worse signal quality than the
  recording's own. **So the recording is idle. That was demonstrated, not assumed.**
- A long time was spent measuring the quality of recordings that never contained the needed
  information. **Check content (traffic vs. idle) before measuring quality.**

The idle fill did turn out to be useful in its own right: it's how the colour code was read
(see [`AIR_INTERFACE.md`](AIR_INTERFACE.md) §4.5).

## 5. Statistical traps that produced false positives

Each of these looked like progress and cost at least one session.

- **Taking a minimum over many trials as evidence.** The best Viterbi decoding metric across ~350
  possible alignments reaches about the same value for *any* input, shuffled noise included (0.231
  real vs. 0.226 shuffled). An apparent "partial decode" of MOTOtalk voice was exactly this. **Always
  compare against the same search run on structureless input.**
- **Judging a search's winner against the null's maximum or 99th percentile.** The winner *is* the
  maximum of its own trials, so comparing against the null maximum is circular. The 99th percentile
  tracks the bulk of the distribution. A pure negative once scored 2.2× the 99th percentile and was
  briefly called a detection.
- **Using Berlekamp–Massey on noisy off-air symbols.** At realistic error rates (about one wrong
  symbol in 90), it fails silently while appearing to work. Use a soft matched correlation instead.
- **Reading values off patent drawings by eye.** The relevant figures have no text layer. One
  colour-code position was transcribed one row off (58 instead of 59).
- **Mis-citing patents.** Two patents first used as iDEN references turned out to describe other
  systems (IS-136 and APCO P25).
- **Disassembling with the wrong instruction set.** Reading M·CORE code as ARM produced a false
  "the code is compressed" conclusion.
- **Snapping noisy estimates onto a constellation.** Early sync values came from a noisy receiver
  and were rounded onto the 16-QAM grid. That forced a structure onto them that a clean
  measurement later contradicted (the real sync symbols have constant amplitude on a 45° phase
  grid).

## 6. How firmware findings are checked

- Coding tables are rebuilt from first principles (e.g. from code generators) and compared
  **byte-for-byte** with the firmware copy.
- Encoders are round-tripped through decoders, and where possible through real SDR hardware, with
  a **zero bit-error** requirement.
- Layer-3 findings are cross-checked between **two independent images** (the BlackBerry 8350i and
  the i576), and named from **the handset's own output** (e.g. its standard registration report)
  rather than inferred.
- Negative results are kept, with their controls, so dead ends are recorded rather than retried.
