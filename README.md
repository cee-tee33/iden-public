# iDEN network emulation: research notes

## In my own words (tl;dr)

Hey how's it going. I've been trying to learn more about the iDEN protocol so we can emulate an iDEN network for fun - think something similar to Osmocom or 1xBTS. This project started in 2017-2018 by means of documentation (patents, technical workbooks, system manuals) and software collection (firmware, RSS), and was picked back up ~mid-2026 when I started playing with LLMs/agentic coding. Many of these files are now [lost media](docs/files.md).

I believe that I've gone as far as I can at this point - what I think I need to move the project forward are some high quality IQ recordings of a busy iDEN network. In the USA, my research shows there are two iDEN networks left, the UTA (Utah Transit Authority) in Utah and ConEd (Consolidated Edison) in NY/NYC - requirements available in the [Help Wanted doc](HELP_WANTED.md). Something else which would help even more would be if anyone had an R2660D with the iDEN option enabled, that unit can pretty much emulate a barebones iDEN network (Registration, Interconnect, Dispatch) to test a handset. I'm in the Chicago area and happy to travel to use one.

Please feel free to contribute to this project. To reach me regarding this project, open a GitHub issue or email ceetee12345 at proton dot me.

***

**The goal of this project is an open, software-defined iDEN network**: an SDR-based base station
plus a software core that real, unmodified Motorola iDEN handsets will camp on, register with, and
use for calls and push-to-talk.

It's the iDEN counterpart of what **[Osmocom](https://osmocom.org/)** did for GSM and UMTS, and
what **1xBTS** did for CDMA: take a closed, operator-only cellular standard, reverse-engineer its
air interface, and rebuild the network side in open software so the phones can be used and studied
again.

iDEN was Motorola's proprietary cellular and push-to-talk system, best known as the Nextel network
(Motorola i-series handsets such as the i576). The primary networks are gone (Nextel's US network closed in
2013), but the handsets survive in large numbers. Motorola never published the air-interface
specification, so nobody can bring one back without first working out how it operates.

> ### 🙋 Can you help?
> The protocol work is mostly done. What's missing is a **recording of a busy iDEN control
> channel**: receive-only, a few minutes, any SDR. See **[`HELP_WANTED.md`](HELP_WANTED.md)**.

## What an emulated iDEN network involves

Like Osmocom's split between base station and core, the work divides into a radio side and a
network side:

| Part | What it does | State |
|---|---|---|
| **Synthetic base station (SDR)** | Broadcasts a control channel a handset accepts, then runs traffic channels | **In progress.** The current critical path. |
| **Registration / authentication** | Answers a camped handset's location update and authentication | Defined, waiting on the above |
| **Dispatch core** | Push-to-talk: private and group calls, call alert, availability | Defined, waiting on the above |
| **Interconnect core** | Phone calls: setup, hold, caller ID, forwarding | Defined, waiting on the above |
| **Provisioning** | Pushes IDs, talkgroups, and settings to handsets over the air | Defined, waiting on the above |

Every network service needs a handset to **camp first**. So the immediate milestone is a handset
going from `Please Wait — Connecting` to **`Ready`** on a synthesized cell. The full map is in
[`docs/NETWORK_ARCHITECTURE.md`](docs/NETWORK_ARCHITECTURE.md).

A second, parallel track covers **MOTOtalk**, the handsets' off-network walkie-talkie mode in the
900 MHz ISM band. A synthesized MOTOtalk call already rings a real handset.

## Where things stand

The physical layer, framing, error-correction coding, and broadcast message structure have been
reverse-engineered and checked against real signals and Motorola firmware. A synthesized downlink
has produced a genuine physical-layer lock on a real handset, but not yet a camp. The remaining
gap is a handful of physical-layer values that only exist on the air, which is why a real
recording is needed. Details are in [`STATUS.md`](STATUS.md).

## What's in this repository

This repository is **documentation**: the findings, written up so others can build on them. The
working repository holds RF recordings, firmware, analysis code, and lab notes, none of which can
be redistributed (see below).

| File | Contents |
|---|---|
| [`STATUS.md`](STATUS.md) | Where the project stands, what's blocked, and what's next |
| [`HELP_WANTED.md`](HELP_WANTED.md) | **What we need**: the recording request, equipment, documents |
| [`docs/files.md`](docs/files.md) | The source files the project works from (firmware, software, documentation), from a personal collection and public sources, with size and MD5. The files themselves aren't distributed. |
| [`docs/TECHNICAL_SPECS.md`](docs/TECHNICAL_SPECS.md) | Overview and key numbers, linking to the detailed documents |
| [`docs/NETWORK_ARCHITECTURE.md`](docs/NETWORK_ARCHITECTURE.md) | The iDEN network end to end, and what an emulator has to provide |
| [`docs/AIR_INTERFACE.md`](docs/AIR_INTERFACE.md) | Band plan, modulation, slot structure, colour code, coding |
| [`docs/CONTROL_CHANNEL.md`](docs/CONTROL_CHANNEL.md) | Camping, registration, the system-information broadcast |
| [`docs/MOTOTALK.md`](docs/MOTOTALK.md) | The off-network direct mode |
| [`docs/HANDSET.md`](docs/HANDSET.md) | The i576's processors and firmware layout |
| [`docs/METHODS.md`](docs/METHODS.md) | How things were measured, and lessons learned |
| [`docs/OPEN_QUESTIONS.md`](docs/OPEN_QUESTIONS.md) | Everything still unknown, and what would answer it |
| [`docs/SOURCES.md`](docs/SOURCES.md) | Patents, Motorola's open-source releases, prior work |

### What this repository is not

- **Not a redistribution of Motorola material.** No firmware, no proprietary manuals, no vendor
  software, and no verbatim excerpts from Motorola documentation or patent claims. Findings are
  described in this project's own words. Motorola's *published open-source* releases and patents
  are cited directly.
- **Not a how-to for the handset's service interfaces.** Diagnostic and provisioning interfaces are
  described by what they are, not by how to operate them.
- **No RF recordings.** They can identify real devices and networks.
- **Not affiliated with Motorola.** "iDEN", "MOTOtalk", "Motorola", and "Nextel" are used only to
  identify the technology (nominative use). This is independent research, not endorsed by,
  sponsored by, or affiliated with Motorola Solutions, Motorola Mobility, Nextel, or any successor.

### Ground rules for radio work

All transmitting is done in licensed SMR or ISM spectrum, at minimum power, near-field or into a
shielded enclosure or dummy load, against personally owned handsets, with explicit authorization
for each session. The aim is a **private, self-contained** network for retired hardware, not
interaction with any live commercial network.

## License

Copyright (c) the iden-notes contributors.

This repository's original written content (its documentation, prose, and analysis) is licensed
under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE). In short,
you may share and adapt it for any purpose, as long as you credit the iden-notes contributors,
link to the license, say if you made changes, and release your adaptations under the same license.
The full legal text is in [`LICENSE`](LICENSE); there is also a
[human-readable summary](https://creativecommons.org/licenses/by-sa/4.0/).

The license covers only this repository's own original content. It does **not** apply to, and
grants no rights in:

- Any Motorola-owned material referenced or described here (patents, technical manuals,
  trademarks, or other Motorola intellectual property), which remains the property of its owner
  and is not redistributed here.
- The files listed in [docs/files.md](docs/files.md), which are not distributed and remain the
  property of their respective owners.
- The names "iDEN," "MOTOtalk," "Motorola," "Nextel," and related trademarks, which are used only
  to identify and describe the technology being documented (nominative use).
