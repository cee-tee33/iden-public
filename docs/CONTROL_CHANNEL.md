# Control channel, camping, and the system-information broadcast

This document covers what a handset has to receive and accept before it will use a cell: the
logical channels, the camping and registration sequence, and what is known about the broadcast
message that describes the cell. The radio layer underneath is in
[`AIR_INTERFACE.md`](AIR_INTERFACE.md).

Status labels (Measured / Firmware / Patent / Open) mean the same as in that document.

---

## 1. Logical channels

Several logical channels share the airtime of one physical channel. On the downlink, a handset
mainly deals with the **primary control channel** and what's carried inside it.

| Channel | Direction | Role |
|---|---|---|
| **PCCH**, Primary Control Channel | both | The channel an idle handset scans for and locks onto. One per cell, on a frequency listed in the handset's scan list. |
| **BCCH**, Broadcast Control Channel | down only | Carried on the PCCH. System information every handset needs before it can camp: cell identity, location area, neighbour cells, site parameters. |
| **SICH**, Slot Information Channel | down | Slot descriptor blocks that say which timeslots are allocated to what. |
| **CCCH**, Common Control Channel | down | Paging and service grants / channel assignments. |
| **RACH**, Random Access Channel | up only | Handsets requesting service. |
| **SCCH**, Secondary Control Channel | both | 0–4 per cell. Like a PCCH but without the BCCH system information. |
| **TCCH / DCCH / ACCH** | — | Temporary, dedicated, and associated control, once a session exists. |
| **TCH**, Traffic Channel | both | Voice and data. |

## 2. From power-on to "Ready"

The handset's display gives a reliable, visible test of whether a synthesized signal works:

1. **`Please Wait — Connecting`**: the handset is scanning. A healthy handset with no usable
   network in range stays here indefinitely. This isn't a fault.
2. **`Ready`, with signal bars**: the handset found a signal it accepts as a real, connectable
   cell. **This is the project's success criterion for the network path.** (On a real network, an
   unprovisioned phone shows `Ready`. A provisioned one then switches to the operator's name.)

Getting there takes these steps:

1. **Scan** the frequencies in the handset's scan list (its "bandmap").
2. **Synchronize** to a signal on one of them, and check its **colour code**.
3. **Decode the BCCH** and check that its contents are acceptable.
4. **Camp** on the cell.

**Registration** comes after camping and has two stages. First an **initial registration** keyed
to the device's hardware identity (IMEI) with a challenge/response authentication step. After
that, **re-registration** keyed to the subscriber identity (IMSI) whenever the handset moves into
a new **location area**.

While idle, the handset keeps measuring neighbouring cells: their signal quality (carrier to
interference plus noise), colour code, and signal strength. It uses these to choose the best
cell. Firmware strings name this logic "neighbour cell measurement", with a scan-and-camp
controller beside it.

## 3. The system-information broadcast (Firmware)

### How it was found

The layer-3 protocol code in the i576 itself is hard to follow: the relevant decoder isn't
self-contained. A breakthrough came from a different phone. The **BlackBerry 8350i**, an iDEN
BlackBerry, ships a full Motorola-lineage iDEN protocol stack inside its operating-system image,
**with debug strings intact**. Its message parser was located there and then found again,
instruction for instruction, in the i576's own firmware.

The message was named from the handset's own output, not by guesswork. The handset's standard
`AT+CREG` network-registration report prints two values taken from this message's fields, in the
3GPP-defined positions for **Location Area Code** and **Cell Identity**. The engineering screen
prints a third field under the label "AREA".

### What's known

- **Message ID `0x30` is the System Information broadcast.**
- It's **segmented**. Each segment has a small transport header:

  | Field | Size |
  |---|---|
  | Version | 3 bits |
  | Bank | 2 bits |
  | Segment number | 5 bits |
  | Total segments | 5 bits |
  | Type, subtype | 1 byte each |
  | Payload | 9 bytes |

  Segments are reassembled into up to **32 × 9 bytes per bank**, and there are two banks.
- **Bank 0** carries the network identity: mobile country and network codes in packed BCD, and a
  16-bit carrier key that the handset matches against a short built-in table of real iDEN
  operators.
- **Bank 1** carries the **Location Area Code**, the **AREA** value, and a **tag-length-value list
  of 13 information elements**. The tags are 48, 51, 65, 66, 79, 81, 98, 99, 103, 107, 108, 109,
  and 119.
- **Tag 107 is the neighbour / scan channel list.** Each entry is 3 bytes, and the channel number
  is:

  ```
  channel   = ((byte1 & 0x0F) << 8) | byte2        (12 bits)
  frequency = base + 12.5 kHz × channel             (base = 851.000000 or 935.006250 MHz)
  ```

  This matches the band plan in [`AIR_INTERFACE.md`](AIR_INTERFACE.md).
- Past the header, the reassembled message is **byte-aligned and record-structured**. It isn't a
  dense bit-packed stream read field by field. (A bit-cursor library found in the firmware was
  first assumed to be the BCCH parser. It turned out to belong to the assisted-GPS positioning
  protocol.)
- The **colour code isn't in this message.** It's carried only by the physical-layer symbols.

### What's not known

- The meaning of **12 of the 13 information-element tags**. Eight are linked to the handlers that
  use them, which gives their category but not their name. Four (48, 51, 66, 108) have no user
  anywhere in the firmware image. Tags 48 and 79 appear to write overlapping configuration
  storage, which might be mutually exclusive use or a latent bug.
- **How segments are packed into slots on the air**, and how they're scheduled across frames.
  This happens in the DSP at runtime, so it can only be learned by decoding a real, busy control
  channel.

### What a synthesized cell needs

Since the goal is a **new** cell rather than a copy of a real one, most values can be anything,
**as long as they're consistent**: cell identity, location area, a minimal or empty neighbour
list, nominal site parameters, and a valid colour code. The problem is the **exact layout the
handset's parser expects**, not the values themselves.

## 4. The scan list ("bandmap") (Firmware)

The bandmap is the list of frequencies a handset searches for a control channel. A handset only
camps on a frequency in its list, so this decides where a synthesized cell must transmit.

- Per-operator **carrier data files** define each network's channels as a **bitmap**: one bit per
  12.5 kHz step, most-significant bit first, with frequency = band base + n × 12.5 kHz. The project
  decoded all 31 operator files that ship with Motorola's service software.
- The handset's configuration holds its own scan list, which is effectively a **carrier selector**
  pointing into that data, plus a list of frequencies it has learned.
- The scan list can be set to arbitrary frequencies. This was verified end to end on a test
  handset.

## 5. Network ID (partially understood)

Handsets have a service-menu **Network ID** field with **four numeric entries**. It acts as an
operator filter for network selection and roaming, roughly like a PLMN in GSM. Nextel US's
former value is reported as **{5, 9, 15, 21}**. Some models (e.g. the i930) also have a "Roam All"
option that accepts any network.

- It's **separate from the bandmap**. The bandmap says *where* to look; the Network ID says *whose*
  cells to accept.
- It's **most likely separate from the colour code**. 21 is too large for a 4-bit colour code, and
  "Roam All" controls which networks are accepted, not how cells are told apart.
- **Open hypothesis:** if the broadcast treats colour codes as 6-bit values (0–63), {5, 9, 15, 21}
  could be the *set* of colour codes an operator's cells use. That would tie into Motorola's
  "colour code reuse" patent. This is untested.
- Observed: a handset only rejects a cell for Network ID *after* it has locked onto that cell's
  physical layer. Every over-the-air attempt so far has stopped before that point.
