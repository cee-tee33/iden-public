# Sources

The public sources behind or corroborating the findings in this repository. Findings drawn from
them are described in this project's own words. Nothing here reproduces Motorola documentation,
firmware, or patent claim text.

---

## Motorola patents

Cited by number. Each was read in full; how far its content has been confirmed independently is
noted in the topic documents.

| Patent | What it contributes | Where used |
|---|---|---|
| **US 5,519,730** | The four-subcarrier 16-QAM transmitter, time-domain pilot symbols, corner-point pilot reference, and pilot-interpolating receiver | [`AIR_INTERFACE.md`](AIR_INTERFACE.md) §2 |
| **US 5,343,499** | The four-subcarrier sync design rule: mirror subcarriers carry complex-conjugate sync symbols. **Confirmed on air.** | §4.2 |
| **US 6,873,614** | Downlink and uplink slot symbol maps, colour-code placement, the error-correction framework, split mode | §4 |
| **US 2009/0156223** | The colour code as two QPSK-corner symbols, 16 values; colour-code reuse | §4.4 |
| **US 6,396,825** | How idle slots are filled from a 47-word circular buffer whose starting point depends on the colour code. **Confirmed on air**, and used to read the colour code. | §4.5 |
| **US 5,754,734** | Slot descriptor block coding (used for an independent colour-code check; inconclusive) | §4.5 |
| **US 5,548,631** | Layer-3 call setup for dispatch and interconnect | [`CONTROL_CHANNEL.md`](CONTROL_CHANNEL.md) |
| **US 8,565,145** | MOTOtalk call-setup framework: preamble, sync, identity, payload, retry | [`MOTOTALK.md`](MOTOTALK.md) §4 |

**Not iDEN, despite being cited as such elsewhere:** US 6,256,304 (IS-136 sync acquisition) and
US 6,882,663 (APCO P25 control-channel sync).

## Motorola's published open-source code

Motorola's GPL/LGPL compliance releases are hosted on SourceForge:
<https://sourceforge.net/motorola/wiki/Projects/>

Ten of the projects carry iDEN model names: **i1, i1x, i856, i867, i876/i877, i886, i9, i940,
Titanium (India), and HTM1000** (the last has no files). None of them is the i576, so every
constant taken from them is treated as needing confirmation. They show:

- the "Zeus" baseband chip is a **Freescale MXC91131** (kernel configuration files);
- diagnostics, provisioning, configuration, and factory test are **separate internal services**;
- **burst timing in prose**: MOTOtalk uses a 5 ms out-of-burst window, and iDEN a 15 ms transmit
  time;
- the container format of the baseband image file.

Tip: a project's SourceForge landing page shows only its most recent file. Browse the full file
list.

## Motorola documentation consulted (not redistributed)

These were used as background. They're cited by title and document number only, and none of
their content is reproduced.

| Document | Number | Note |
|---|---|---|
| iDEN Technical Overview | 68P81095E55-E | Logical channels, camping and registration flow, slot bit budget |
| i580 Field Service Manual | 68P80401P05 | Same handset generation as the i576 |
| Gen 3 Site Controller manual | 68P80801E30-A | Bench site-controller reference |
| R2600-series Communications System Analyzer Maintenance Manual | RLN5237A (General Dynamics) | The R2660D iDEN option |
| iDEN EBTS system manuals | — | Base-site hardware; little protocol detail |
| **iDEN Common Air Interface specification** | **68P81129E10** | **Not held.** It would answer most open questions. |

## Prior public work on related radios

Motorola's DTR-series 900 MHz frequency-hopping radios are related to MOTOtalk. Community
analysis of them was used to cross-check this project's MOTOtalk measurements:

- HFUnderground wiki: Motorola DTR series 900 MHz frequency-hopping hopsets
  <https://www.hfunderground.com/wiki/index.php/Motorola_DTR_series_900_MHz_frequency_hopping_hopsets>
- *The Orderwire* (2024): Motorola DTR-series handheld radios and frequency-hopping spread spectrum
  <https://theorderwire.com/2024/08/23/motorola-dtr-series-handheld-radios-frequency-hopping-spread-spectrum-for-the-rest-of-us/>
- RadioReference forums: receiving Motorola DLR FHSS radios
  <https://forums.radioreference.com/threads/receiving-motorola-dlr-fhss-radios.393016/>
- RadioReference forums: scanning DTR/DLR
  <https://forums.radioreference.com/threads/scanning-dtr-dlr.441301/>

As far as this project knows, **no prior public work has published a bitstream-level decode of
either the iDEN network air interface or MOTOtalk.**

## Other public references

- Legacy Portable Computing wiki: Motorola phone interfacing guide
  <https://lpcwiki.miraheze.org/wiki/Phone_interfacing_guide/Motorola>
- Keysight N6149A iDEN/WiDEN/MOTOtalk measurement application (commercial test software, evidence
  that these were measurable standards)
  <https://www.keysight.com/us/en/product/N6149A/idenwidenmototalk-measurement-application.html>
- Handset user guides (i580, i930, and others) are widely mirrored, e.g. on ManualsLib.
