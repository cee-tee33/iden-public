# Status

Where this research stands, in plain language. This is a snapshot, not a chronological log —
it describes what's true today, not the history of how the project got here.

## What's confirmed and working

**The radio-frequency foundation is solid.** Two-way RF bring-up with a software-defined radio
(LimeSDR) against a real handset works reliably: transmitting and receiving, in real time.

**The physical-layer signal structure is fully reconstructed.** The modulation scheme, the slot
and frame timing, the frequency band plan, and the bit-level "budget" of what fits in a single
radio time-slot have all been independently derived and cross-checked against real captured
signals from a live handset — both what a phone transmits and what a network broadcasts.

**A live handset's transmission has been captured and decoded**, and the device-programming
protocol used by Motorola's own service software to talk to a handset over USB (read/write the
phone's configuration data) has been fully reverse-engineered and independently reimplemented.

**The core forward-error-correction and interleaving scheme — the "coding" that protects every
radio transmission from bit errors — has been recovered byte-exact**, extracted from the
handset's own signal-processing firmware rather than guessed at. An independently-built encoder
based on this recovered scheme round-trips data with zero errors, and the result is corroborated
by Motorola's own patents on the technology.

**On the off-network side, a from-scratch synthesized "call setup" signal has been transmitted
over the air and successfully triggered a real, unmodified handset** to receive an incoming
direct-mode call — with no network involved at all, just two radios talking directly. The
replayed audio was intelligible. Separately, passively listening in on public/group-channel
traffic (a receive-only operation, since these are one-way broadcasts) has also been demonstrated
successfully offline.

## What's currently blocking further progress

**On the network side:** getting a real handset to fully register on a synthesized signal (as
opposed to just detecting and locking onto it, which already works) requires knowing the exact
bit-layout of a handful of specific fields in the network's broadcast control message. That
layout isn't published anywhere, and the two ways to recover it — decoding it from a very clean
over-the-air recording, or reading it out of a specific, hard-to-reach location in the phone's
memory — both require additional hardware access that hasn't happened yet. This is a narrow,
well-understood gap, not an open-ended unknown.

**On the off-network (MOTOtalk) side:** the remaining open problem is decoding arbitrary
two-way voice traffic between two handsets. The underlying voice codec and error-correction
scheme are understood and independently reproducible, but actually capturing a real handset's
coded voice output requires putting it into a sustained transmit state that, it turns out, only
happens once the phone has synchronized with another radio's timing — meaning a capture attempt
needs a second, carefully-timed transmitter acting as that synchronization partner. Earlier
attempts using a shorter, less-realistic trigger signal didn't sustain that state long enough.

## What's next

The most direct next step on the network side is authorized, minimum-power over-the-air testing
to push the already-working signal-lock the rest of the way toward full registration, alongside
pursuing the memory-read route as a parallel option. On the MOTOtalk side, the plan is to build
and test a proper synchronized "sync master" transmitter — one that can hold a handset in the
right transmit state long enough to capture a usable voice sample — plus a couple of additional
receive-only captures to close out smaller remaining questions (such as fully pinning down the
channel/code selection scheme and confirming whether a call recipient's device sends any
acknowledgment back).
