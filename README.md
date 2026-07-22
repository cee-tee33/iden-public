# iDEN Protocol Notes

Documentation of an independent research effort to reverse-engineer **iDEN**, the proprietary
Motorola cellular/push-to-talk technology used by Nextel and other carriers' handsets (such as
the Motorola i576) before the iDEN network was shut down. The goal is to understand — and,
eventually, reproduce with a software-defined radio (SDR) — how the iDEN air interface and its
off-network "MOTOtalk" direct-mode walkie-talkie feature actually work at the protocol level.

## Why this exists

iDEN networks were shut down years ago (Nextel's US network in 2013; most international iDEN
carriers followed). The phones, however, still exist in large numbers, and Motorola never
published the air-interface specification. Once a network standard like this goes dark, the
protocol knowledge behind it tends to disappear with the engineers who built it and the
companies that owned it — nobody else preserves the primary-source specs, and public
documentation was never released for the SMR/CAI physical layer these devices spoke.

This project treats that as worth preventing. The intent is **historical preservation and
research**: documenting how iDEN worked, using publicly available hardware, public patents,
public Motorola open-source releases, and independent radio-frequency (RF) analysis of a
personally-owned handset — in the spirit of amateur-radio and SDR reverse-engineering projects
that have done the same for other retired standards (e.g. GSM, POCSAG, various trunked-radio
systems). It is not an attempt to interfere with, clone, or attack any live commercial network —
iDEN is a dead standard, and any over-the-air testing here has been done at minimal power in a
controlled setting against personally-owned hardware.

## What's being researched

Two parallel questions:

- **The network air interface.** How does an iDEN handset talk to a cell tower? What does the
  broadcast control channel look like, and what would it take for a from-scratch SDR transmitter
  to get a real handset to recognize it as a valid signal and register?
- **MOTOtalk (off-network direct mode).** Independent of any network, iDEN handsets can talk
  directly to each other in a walkie-talkie-style mode over the 900 MHz ISM band. What does that
  protocol look like on the air, and can it be understood and reproduced independently?

Both questions are being pursued through a combination of RF capture and analysis (with a
LimeSDR), and study of publicly available Motorola documentation — including patents and
Motorola's own open-source (GPL/LGPL) code releases for related devices, which incidentally
confirm and corroborate several independently-derived findings.

## What's in this repository

This repository is **documentation only** — no source code, no firmware, no captured radio
data, and no vendor software. It exists to make the *findings* of this research accessible and
readable, separate from the private working repository where the actual RF captures,
firmware images, analysis code, and day-to-day lab notes live (none of which are appropriate for
public redistribution — see below).

| File | What it is |
|---|---|
| [`STATUS.md`](STATUS.md) | Current state of the research — what's understood, what's still unresolved, what's next. |
| [`docs/TECHNICAL_SPECS.md`](docs/TECHNICAL_SPECS.md) | A written summary of the iDEN and MOTOtalk air-interface findings to date. |

### What this repo is not

- **Not a how-to for operating or reprogramming the hardware.** Where the technical notes touch
  on the phones' diagnostic/service interfaces, they describe *what exists*, not step-by-step
  operating instructions.
- **Not a redistribution of Motorola material.** No firmware, no proprietary manuals, no
  vendor software, and no verbatim excerpts from Motorola's technical documentation are included.
  Findings derived from those sources are described independently, in this project's own words.
  Motorola's own *published, open-source* code releases are cited directly, since Motorola
  released them publicly.
- **Not affiliated with Motorola.** "iDEN," "MOTOtalk," and related names are used solely to
  identify and describe the technology being documented (nominative use). This project is
  independent research, not endorsed by, sponsored by, or affiliated with Motorola Solutions,
  Motorola Mobility, Nextel, or any successor entity.

## License

This repository's original written content is licensed under
[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE) — see
[`LICENSE`](LICENSE) for the scope of what that does and doesn't cover.
