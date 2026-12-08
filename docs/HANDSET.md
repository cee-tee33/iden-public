# The handset and its firmware

Findings here are mainly from the **Motorola i576**, part of the handset generation Motorola
called "Condor". Other models in that generation behave essentially the same at the protocol
level. Other iDEN devices were used for comparison where they exposed something the i576
doesn't.

This page describes **what is in the handset and how it's organized**. It deliberately leaves out
diagnostic command sets, provisioning procedures, firmware addresses, and how any firmware image
was obtained. See [What's deliberately not here](#whats-deliberately-not-here).

---

## 1. Three processors, often confused

| Processor | Where | Instruction set | Role |
|---|---|---|---|
| Application processor | i576 | **Motorola M·CORE**, big-endian 16-bit RISC, runs from flash | User interface, layer-3 protocol stack, configuration, diagnostics |
| Baseband control processor | Later iDEN devices ("Zeus" baseband) | **ARM** (Freescale MXC91131) | Layer-3 protocol stack in that generation |
| DSP | All iDEN handsets studied | **StarCore SC140**, 128-bit VLIW | All physical-layer work: modulation, error-correction coding, interleaving, vocoder, for both the network and MOTOtalk |

The i576's application processor was twice mistaken for ARM early on, and ARM disassembly of it
produces nonsense. The "Zeus" identification as a Freescale MXC91131 comes from kernel
configuration files in Motorola's own published open-source releases.

The **single DSP** handles both the network and MOTOtalk physical layers. The values the project
is missing are computed there at runtime.

## 2. What's in the i576 firmware image

The i576's main flash image (about 33 MB) has been accounted for completely, byte for byte. It
consists of:

| Part | Contents |
|---|---|
| Partition table | Component directory |
| Carrier database | Operator and network records |
| Main code | M·CORE firmware, about 13 MB, plus a media store |
| Component directory + certificate store | Security and DRM certificates |
| Configuration ("codeplug") | Carrier and user settings, plus UI resources |
| Font and theme packages | Glyphs, icons, graphics |
| Reflash bootstrap | Installer user interface |
| Unused | About 39 % of the image is erased flash |

**The DSP program isn't in this image.** The main code contains a **DSP loader** ("loading to
DSP"), so the DSP program lives somewhere this image doesn't cover and is loaded at runtime. This
is a large part of why the remaining physical-layer values can't be read from i576 firmware.

### Software components identified (from version and copyright strings)

- Compiler: Diab for M·CORE
- Secure boot: Motorola's high-assurance boot with a signing certificate chain
- A message-passing real-time OS with **136 named tasks**
- An InterNiche TCP/IP stack, layered under radio link protocols and PPP
- A Motorola SSL library; AES, RC4, SHA-1, MD5, RSA, DSA
- An Openwave WAP browser
- A Java ME runtime (CLDC 1.1 / MIDP 2.0)
- zlib, libpng, JPEG and GIF decoders
- vCard / vCalendar, and SyncML for over-the-air device management
- A Bluetooth stack
- Secure-voice (FNBDT/SCIP) message handling

## 3. Other devices used as references

- **BlackBerry 8350i.** An iDEN BlackBerry whose OS image carries a full Motorola-lineage iDEN
  protocol stack **with debug strings intact**. The system-information parser was found there
  first, then matched in the i576. See [`CONTROL_CHANNEL.md`](CONTROL_CHANNEL.md).
- **A later "Zeus"-generation baseband image.** The source of the DSP coding tables described in
  [`AIR_INTERFACE.md`](AIR_INTERFACE.md).
- **Motorola XT626.** An iDEN Android device whose host-side software gives a second, readable
  view of the baseband's command interface.
- **Motorola's published open-source code** for ten iDEN-family models (see
  [`SOURCES.md`](SOURCES.md)). None of them is the i576, but they confirm the baseband chip, the
  fact that diagnostics, provisioning, configuration, and factory test are separate internal
  services, and MOTOtalk / iDEN burst timing.

## 4. Interfaces (described, not documented)

Like most handsets of its era, the i576 has:

- **A serial diagnostic and test console** (called "BERBUG" in firmware), used in the factory for
  RF alignment and bit-error-rate testing. It can't read arbitrary memory.
- **A USB provisioning protocol**, used by Motorola's service software to read and write the
  handset's configuration file.
- **Built-in engineering screens** that show live signal quality, colour code, frequency, and
  scan-list state. They were useful for checking independently derived values.
- **An AT command interface**, including the standard network-registration report used in
  [`CONTROL_CHANNEL.md`](CONTROL_CHANNEL.md) and a set of iDEN-specific commands.

These interfaces confirmed several findings: for example, live colour-code and signal-quality
readouts, and which handsets have MOTOtalk enabled. Their command sets and procedures aren't
published here.

## 5. Bench equipment

- Several recovered **i576** handsets
- A **LimeSDR-USB** for transmit and receive
- A **Motorola Gen 3 iDEN Site Controller**. Its boot and install firmware work, and its GPS,
  Ethernet, and four T1 interfaces self-test. It has **no operational application load**, so it
  can't bring up a cell (see [`HELP_WANTED.md`](../HELP_WANTED.md) §2).

## What's deliberately not here

- Firmware images, binary dumps, or vendor software of any kind.
- Firmware addresses, disassembly listings, or extracted tables beyond the protocol constants in
  [`AIR_INTERFACE.md`](AIR_INTERFACE.md).
- How any firmware image was obtained or unpacked.
- Command catalogues, argument formats, key sequences, or step-by-step procedures for the
  diagnostic console, provisioning protocol, or engineering screens.
