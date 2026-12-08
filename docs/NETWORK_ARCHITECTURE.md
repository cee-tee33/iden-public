# iDEN network architecture, and what emulating it involves

The project's purpose is an **open, software-defined iDEN network** that real handsets treat as
real: they camp on it, register, and use its features. It's the iDEN counterpart of Osmocom for
GSM/UMTS and 1xBTS for CDMA. This page maps the whole network from handset to back office, and
shows which parts an emulator has to reproduce and which can be stubbed.

Element names come from public Motorola and industry descriptions of iDEN. Apart from the handset,
the air interface, and the site controller (which the project has on the bench), these elements
are described here as reference only. This project hasn't reverse-engineered them.

> **Names.** "iDEN" is the air interface and system. "Harmony" was Motorola's brand for the iDEN
> *infrastructure* equipment sold to small network operators. "Nextel" was the largest US operator. They are the
> technology, the equipment line, and a carrier, not three different architectures.

---

## 1. Three traffic planes

All iDEN traffic shares the air interface and the cell site, then splits into three separate
back-end systems:

| Plane | Carries | Back end | User features |
|---|---|---|---|
| **Dispatch** | Push-to-talk voice (half-duplex, packet-switched) | Dispatch Application Processor (DAP) + metro packet switch | Private call (1:1), group call, call alert, availability |
| **Interconnect** | Telephone calls (full-duplex, circuit-switched) | Mobile switching centre (MSC) + home/visitor location registers | Making and receiving calls, hold, caller ID, forwarding |
| **Packet data** | IP data | Mobile data gateway | Web, messaging, provisioning transport |

Dispatch is what made iDEN distinctive, and it **never touches the MSC**. Interconnect is fairly
conventional cellular telephony with GSM-derived call control.

## 2. Topology

```mermaid
graph TD
    subgraph SUB["Subscriber"]
        SU["Handset + SIM"]
    end

    subgraph AIR["Air interface"]
        CC["Control channel (PCCH / BCCH)"]
        TC["Traffic channels"]
    end

    subgraph SITE["Cell site (EBTS)"]
        BR["Base Radios<br/>one per 25 kHz carrier"]
        ISC["Site controller (iSC / ACG)"]
        GPS["GPS timing"]
        BR --- ISC
        GPS --- ISC
    end

    subgraph CORE["Core network"]
        DAP["DAP<br/>dispatch call control"]
        MPS["Metro packet switch"]
        MSC["MSC<br/>interconnect call control"]
        HLR["HLR / VLR"]
        XCDR["Transcoder"]
        MDG["Mobile data gateway"]
        OMC["OMC<br/>operations + software loads"]
        DAP --- MPS
        MSC --- HLR
        MSC --- XCDR
    end

    SU <--> CC
    SU <--> TC
    CC --- BR
    TC --- BR
    ISC -->|T1/E1| DAP
    ISC -->|T1/E1| MSC
    ISC -->|T1/E1| MDG
    OMC -.->|software load| ISC
    MSC --- PSTN["Public telephone network"]
    MDG --- INET["Internet"]
```

**A handset only ever talks to one cell site, over the air.** Every feature reaches it through
that site. So if an emulator reproduces what the site puts on the air, the core network behind
it can be any software that answers correctly. Osmocom's GSM stack and 1xBTS take the same
approach: an SDR base station plus a small software core replace an operator's whole network.

## 3. Element reference

| Element | Role | In this project |
|---|---|---|
| Handset | The subscriber device | Several i576 units on the bench; firmware studied |
| SIM | Subscriber and dispatch identity | Fields known from handset configuration data |
| Control channel | What an idle handset scans for and camps on | **To emulate.** This is where the project is blocked. |
| Traffic channels | Voice timeslots assigned per call | To emulate, after camping works |
| Base Radio | RF transceiver: coding and waveform for one carrier | **The SDR stands in for it** |
| Site controller (iSC / ACG) | Controls Base Radios, timing, links to the core | A Gen 3 unit on the bench, but without its operational software load |
| GPS site timing | 1 PPS + 5 MHz reference; iDEN is synchronous | Not needed for a single site (the SDR's own clock is enough) |
| DAP | Dispatch call setup, floor control, availability | To emulate in software |
| Metro packet switch | Dispatch backbone between sites | Not needed for one site |
| MSC | Interconnect call control | To emulate in software |
| HLR / VLR | Identity, location, service profile | To emulate as a table |
| Transcoder | iDEN vocoder ↔ PCM for the phone network | Not needed for phone-to-phone calls |
| Mobile data gateway | IP data | Only needed if data is a goal |
| OMC | Configuration and software loads | Reference only. It's why the bench site controller can't bring up a cell: the load came from here. |
| Over-the-air provisioning | Writes subscriber settings remotely | To emulate, once handsets can camp |

## 4. What an emulated network consists of

In order of necessity:

1. **A synthetic cell site on an SDR.** Broadcast a control channel a handset accepts, then assign
   and run traffic channels. **This is the current blocker.** See
   [`OPEN_QUESTIONS.md`](OPEN_QUESTIONS.md).
2. **A registration and authentication responder.** After camping, the handset tries to register.
   The emulator must answer the location-update, authentication, and identity exchanges that the
   MSC and HLR normally handle.
3. **A software core for each feature:**
   - **Interconnect:** enough call-control state to set up, hold, and clear a call, present caller
     ID, and apply forwarding.
   - **Dispatch:** a software DAP for target lookup, floor control (talk permit), and the error
     paths ("user not available", "busy in private").
   - **Provisioning:** push subscriber settings over the air and watch the handset's configuration
     change.
4. **Several handsets on one synthetic site**, so calls can run between real devices.

**Not needed:** real Base Radio hardware, the metro packet switch, the transcoder, GPS timing for
a single site, or any connection to the public telephone network.

## 5. Features and the element that owns each

| Feature | Plane | Element to emulate | Requires |
|---|---|---|---|
| Over-the-air provisioning (IDs, talkgroups, scan list, Network ID, feature flags) | management | Provisioning server + subscriber database | camp + register |
| Receive a phone call | interconnect | MSC (paging, mobile-terminated setup) | camp + register |
| Place a phone call | interconnect | MSC (mobile-originated setup) | camp + register |
| Hold, caller ID, forwarding | interconnect | MSC + HLR | an active call / registration |
| Private call (1:1 PTT) | dispatch | DAP | camp + register |
| Group call | dispatch | DAP + group membership | camp + register + group provisioned |
| Call alert | dispatch | DAP | register |
| Error notifications | dispatch | DAP negative-acknowledgement paths | a dispatch attempt |

Every feature has the same two prerequisites, **camp** and **register**. That's why the whole
roadmap sits behind the control-channel problem.
