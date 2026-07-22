# Technical notes: the iDEN air interface and MOTOtalk

This is a written summary of what independent research and radio-frequency (RF) analysis have
established about how iDEN and its off-network "MOTOtalk" mode actually work at the protocol
level. It draws on public patents, Motorola's own published open-source code releases, public
prior reverse-engineering work by others, and independent capture/analysis of a personally-owned
handset. It does not reproduce any copyrighted Motorola manual text, firmware, or vendor
software — see [What's deliberately not here](#whats-deliberately-not-here) at the end.

## Overview

iDEN ("integrated Digital Enhanced Network") was Motorola's proprietary cellular and dispatch
(push-to-talk) technology, deployed commercially by Nextel in the US (and by carriers
internationally) from the 1990s until the US network's shutdown in 2013. It combines a
time-division multiple access (TDMA) network layer with a distinctive 4-subcarrier 16-QAM
physical layer, plus a completely separate off-network direct-mode feature ("MOTOtalk," a
relative of Motorola's DTR-series walkie-talkies) that lets two handsets talk to each other with
no network involved at all.

Two independent air interfaces are covered here:

- The **network air interface** — how a handset finds, synchronizes with, and registers on an
  iDEN cell tower.
- **MOTOtalk** — how two handsets communicate directly, off-network, over the 900 MHz ISM band.

## The network air interface

### Band plan and physical layer

iDEN network channels sit in the 800 MHz and 900 MHz Specialized Mobile Radio (SMR) bands, with
a fixed 45 MHz (800 MHz band) or 39 MHz (900 MHz band) duplex spacing between a handset's
transmit and receive frequencies. Each 25 kHz-wide radio channel carries **four separate 16-QAM
subcarriers** spaced a few kHz apart around a suppressed center carrier — effectively four
parallel narrowband channels riding inside one 25 kHz slot. This 4-subcarrier structure is
distinctive to iDEN and is described in Motorola's own patents on the technology (e.g. US
5,519,730 and US 6,873,614).

Time is divided into **15-millisecond slots**, grouped into **90-millisecond (6-slot) frames**,
grouped into **720-millisecond superframes**. A standard "6:1" dispatch call uses one slot per
frame; a higher-quality "3:1" interconnect (phone) call uses two slots per frame, and there's
also a "split" mode that further subdivides a slot into two 7.5 ms half-slots. This framing
structure, along with the exact 16-QAM bit-to-symbol mapping, has been independently confirmed
both from the patent literature and by directly analyzing a real, over-the-air captured downlink
signal — the predicted pattern of "static" (unchanging) symbol positions within each slot (sync
markers, pilot tones, and a color-code marker, described below) lines up with what's actually
measured in a live capture, at several times the rate expected by chance.

### Channels and the camping process

A handset doesn't just listen on one frequency — it has several logical channel types
multiplexed into the airtime of a physical control channel:

- **PCCH (Primary Control Channel)** — the channel a handset scans for and locks onto when
  idle. Carries call setup/paging and short messages.
- **BCCH (Broadcast Control Channel)** — broadcast-only system information every handset must
  successfully decode to "camp" on a cell: cell identity, the current Location Area, a list of
  neighboring cells to consider, and various site-specific link-control parameters.
- **SICH (Slot Information Channel)** — carries "slot descriptor" messages that tell handsets
  which timeslots are allocated to what traffic.
- **SCCH (Secondary Control Channel)** — an auxiliary control channel that mirrors the PCCH but
  without the system-wide BCCH broadcast.
- **RACH (Random Access Channel)** — the uplink direction handsets use to request service.
- Plus dedicated/associated control and traffic channels (**DCCH**, **ACCH**, **TCH**) once a
  call or session is actually established.

The **camping process** a handset goes through is: scan its configured list of candidate control
frequencies (its "bandmap") → synchronize to a signal found there → decode that cell's BCCH
broadcast → if the content is acceptable, camp on the cell. From there, **registration** is a
two-stage process: an initial registration keyed to the device's IMEI (hardware identity, with a
challenge/response authentication step), followed by ongoing re-registration keyed to the
subscriber identity (IMSI) whenever the handset moves between location areas.

A useful, human-visible confirmation of this model: a healthy handset with no valid signal in
range sits in a continuous "Please Wait — Connecting" search state indefinitely — that is not a
fault condition, it's the phone correctly and continuously scanning. A "Ready" status with signal
bars appears specifically when the handset has found and accepted a genuinely valid, connectable
downlink signal. That transition is the practical, observable success criterion this research
project uses to validate its own from-scratch synthesized signals.

### The color code

Each cell broadcasts a short **color code** value that the handset checks against its own
expected value before accepting a signal as valid — a lightweight mechanism to stop a handset
from locking onto the wrong cell. Per Motorola's own patent on the technique (US 2009/0156223),
the color code is carried as two dedicated marker symbols placed at the very start and end of
each timeslot, deliberately transmitted in a simpler, more robust modulation than the data around
them (16 possible values in total) so it's easy to detect even in poor signal conditions. A
handset that receives a technically well-formed signal with the wrong color code will discard it
— consistent with what this project observed when testing an early synthesized signal that got
every other parameter right.

### Forward error correction and coding

Every transmitted bit on the air interface is protected by a convolutional forward-error-correction
(FEC) code and interleaved before transmission, per a scheme this project extracted directly from
analysis of a handset's own internal signal-processing software (rather than from any published
specification — Motorola never released the physical-layer coding specification, which is a
document distinct from and much narrower in scope than any of the source code Motorola has
released; see [Corroborating public sources](#corroborating-public-sources) below). The control
channel specifically uses a systematic, rate-1/2, constraint-length-6 convolutional code. An
independently-built encoder implementing this recovered scheme has been validated to round-trip
data with zero residual bit errors after decoding, and separately, real captured downlink signals
show measurable coding gain consistent with this scheme being the one actually in use. The
project has not yet fully pinned down every detail of how coded bits are ultimately packed into
each transmitted slot (the exact ordering/composition step), which is one of the two open items
described in [`STATUS.md`](../STATUS.md).

## MOTOtalk (off-network direct mode)

MOTOtalk is Motorola's off-network, phone-to-phone direct-call feature — conceptually a digital
walkie-talkie mode, closely related to (and apparently sharing air-interface heritage with)
Motorola's commercial DTR-series direct-talk radios. Per Motorola's own description of the
feature, it is deliberately **asynchronous and self-contained**: it needs no base station, no
network registration, and no external timing reference of any kind — two handsets can simply
find each other over the air.

### Physical layer

MOTOtalk operates in the 900 MHz Industrial-Scientific-Medical (ISM) band (roughly 902–928 MHz)
using **frequency-hopping spread spectrum (FHSS)**: transmissions hop rapidly across a defined
grid of channels rather than sitting on one fixed frequency. Independent RF capture and analysis
by this project — cross-checked against prior public reverse-engineering of the closely-related
DTR radio family — found:

- A hop channel grid of **50 channels, spaced 500 kHz apart**, starting at 902.525 MHz — matching
  the publicly documented DTR-series "hopset" channel plan.
- **8-level frequency-shift keying (8-FSK)** modulation, with a hop dwell time on the order of
  90 milliseconds per hop.
- A **VSELP voice codec** — the same general family of voice compression used on the iDEN network
  side, corroborated by the presence of a VSELP codec implementation in the handset's firmware.

### Call setup

A MOTOtalk call begins with a distinctive, multi-phase call-setup ("paging") sequence, broadcast
simultaneously across a small fixed subset of the hop channels so a listening device can find it
without needing to already be synchronized. Independent capture and timing analysis of this
sequence lines up closely with the general call-setup framework Motorola itself describes in a
public patent on the feature (US 8,565,145), which documents the setup as a sequence of
preamble, synchronization, and identity-announcement phases, followed by the actual voice/data
payload, with the calling device retrying the whole sequence if no acknowledgment comes back —
exactly the retry behavior observed when testing against a handset with no other radio in range
("user not available").

This project has independently synthesized a call-setup transmission from scratch and
demonstrated, over the air, that a real, unmodified handset receives and responds to it as a
genuine incoming MOTOtalk call — including intelligible replayed audio. Decoding *arbitrary*
two-way voice traffic between two handsets (as opposed to synthesizing the fixed call-setup
sequence) remains an open item, described in [`STATUS.md`](../STATUS.md).

## The handset

Findings here are based primarily on a Motorola i576 handset — part of a hardware generation
Motorola internally referred to by the codename "Condor," which also includes several other
handset models sharing essentially the same underlying protocol behavior. Notably, the handset
uses a **single onboard digital signal processor (DSP) for both voice compression/decompression
and RF modulation/demodulation duties** — meaning the same chip that runs the voice codec also
implements the physical-layer radio coding described above for both the network interface and
MOTOtalk.

### Diagnostic and provisioning interfaces (high level)

Like most Motorola-era cellular handsets of this generation, the i576 includes a built-in serial
diagnostic/test console (referred to internally in the firmware as "BERBUG") used at the factory
for RF alignment and testing, and a separate USB-based device-provisioning protocol used by
Motorola's own service software to read and write a per-handset configuration file (a
"codeplug") containing network and feature settings.

Understanding that these interfaces exist, and their general architecture, was a useful
confirmation tool during this research — for example, live diagnostic readouts of signal quality
and color-code values could be cross-checked against independently-derived values, and reading a
handset's configuration data confirmed details like which handsets have the MOTOtalk feature
enabled and what frequency plan they're configured with. This document does not publish the
command sets, protocols, or procedures for using these interfaces, since that would function as
an operating manual for the hardware rather than as protocol documentation — see
[What's deliberately not here](#whats-deliberately-not-here).

## Corroborating public sources

Independent findings from this project's own RF analysis and firmware study are, in several
places, corroborated by material Motorola has itself made public:

- **Motorola's own open-source (GPL/LGPL) code releases.** Motorola published compliance source
  drops for several later iDEN-family Android and pre-Android handsets (models such as the i1,
  i856, i867, i876, i886, and i9) on its SourceForge-hosted open-source portal. While none of
  these releases are for the i576 specifically, they independently confirm several structural
  details relevant to this research: the identity of the baseband processor family used across
  this handset generation (a Freescale MXC91131-based part, internally codenamed "Zeus"), the
  existence of BERBUG, device-provisioning, and factory-test-mode as architecturally distinct
  internal communication services, and burst-timing constants for MOTOtalk that are consistent
  with the timing this project independently measured over the air.
- **Motorola's own patents**, cited by number throughout this document, which describe (at a
  conceptual, non-implementation level) several of the mechanisms independently confirmed here:
  the 4-subcarrier 16-QAM physical layer, the color-code marker mechanism, and the MOTOtalk
  call-setup framework.
- **Prior public reverse-engineering of Motorola's related DTR-series radios** by the amateur
  radio and SDR community (e.g. discussion and hop-channel documentation on the HFUnderground
  wiki and RadioReference forums, and a 2024 write-up by independent researcher publication *The
  Orderwire*), which independently documents the DTR family's hop-channel grid and general PHY
  characteristics and was useful for cross-checking this project's own MOTOtalk capture analysis.
  As of this research, no prior public work has published a full bitstream-level decode of either
  the iDEN network or MOTOtalk air interface.

## What's deliberately not here

This document intentionally does not include, and this repository will not publish:

- **Motorola's proprietary technical manuals or specifications**, or any excerpts, tables, or
  close paraphrases of them. Where those documents were consulted as background, findings are
  described here independently and cited only by title/document-number.
- **Firmware images, binary dumps, or Motorola vendor software** of any kind.
- **Raw RF capture files.** Captured radio data isn't included, both because of its size and
  because it can potentially carry identifying information about specific real devices.
- **Actionable operating instructions** for the handset's diagnostic console or device-provisioning
  protocol — command catalogs, argument grammars, or step-by-step procedures. What's described
  above is limited to what these interfaces are and what they helped confirm, not how to drive
  them.
- **Verbatim patent claim text.** Patents are cited by number as corroborating public prior art;
  their contents are described in this document's own words.
