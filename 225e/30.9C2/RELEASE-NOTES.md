# 225e MIDI Decoder / Preset Manager (MIDI processor, 225E) — Community firmware 30.9C2 (release candidate 2)

> **Bench candidate only.** The supplied card is v1 (64 KB). Utility analysis indicates v2 for this processor. Physical compatibility of these routes has not been confirmed. Defer routine installation pending loader testing.

**Based on:** Buchla firmware **30.9** (`225E_309_MIDI.hex`, file dated 2025-06-02 on buchla.com/download, sha256
`95ab5c4385e77b31525c99b65c6144929aa1e93f425e80b8015231e4b774f3d6`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) is byte-for-byte Buchla's 30.9. The version this build reports
(the module's version announcement on the bus) is **30.9C2**; the number is Buchla's version followed by `C` (a community build made with Claude) and a revision number, so the module always says what it is based on.

**Status: release candidate, emulator-verified and independently reviewed, not yet run on hardware.** This build replaces [30.9C1](../30.9C1/RELEASE-NOTES.md). See [Test status](#test-status).

## Files
| file | what | sha256 |
|---|---|---|
| `225Ev309_30.9C2.hex` | firmware image (Intel HEX) | `9276bcbbbef27d583319e33444cd16360b364872348a1837a05d2e05ca1c88c0` |
| `225Ev309_30.9C2.card.bin` | the same image as a 64 KB USB-Firmware-Card image | `c77c18864a15a0bf695474c8a19c08f47734144dd8b90816c73dc3fd6ed4a99b` |

The file names keep Buchla's `225Ev309…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.9; that is cosmetic. The module itself reports 30.9C2.

The image is 30.9C1 plus a small addition in the last flash page that Buchla's own update already writes. Nothing else is written, and the preset bank is not touched by the update.

## What is new in 30.9C2 (summary)
**New in 30.9C2: the bus Copy (0x07) and Exchange (0x08) commands are now range-checked.** These two preset commands carry
slot numbers (first slot, last slot, destination slot). Buchla's firmware, and 30.9C1, never checked them against the 30 preset
slots, so a damaged or misread bus frame could make the module write over memory outside the preset bank, or loop forever
erasing and rewriting flash until power-off. In 30.9C2 a Copy or Exchange command whose slot numbers leave the preset bank
(last slot above 29, first slot after last, or destination range running past slot 29) is ignored: nothing is written to flash and the
module carries on as if the frame had not arrived. A Copy or Exchange command that is inside the bank behaves exactly as before.

Nothing else differs from 30.9C1: the version string and the added check are the only changes. Sound, presets, the preset format and the bus
protocol are unchanged. Details in [FIXED-BUGS.md](FIXED-BUGS.md).

**This build replaces 30.9C1.** Everything 30.9C1 fixed is still fixed here.

## What 30.9C1 changed (still included)
Two problems in 30.9 are fixed. Details in [FIXED-BUGS.md](FIXED-BUGS.md).
1. The encoder could lose a click, more often on a worn or bouncy encoder.
2. The first encoder click after power-up, before anything else had been touched, could make the module restart its display start-up.

Everything else, including sound, presets and the bus protocol, is unchanged.

## Test status
**Release candidate: emulator-verified and independently reviewed, not yet run on hardware.**
- The module's own firmware code was run in a software emulator. Copy and Exchange commands with out-of-range slot numbers were sent in
  large numbers, including every possible combination of the three slot numbers; each one was ignored with no flash write, while 30.9C1 wrote
  outside the bank or never returned on the same commands. Commands inside the bank wrote the same data in the same order as 30.9C1.
- The change was reviewed independently of its author.
- It has **not** been flashed to a module. 30.9C1's own changes are as described in the sections below and are not changed by this build.

If you try it: after loading, check that the module reports **30.9C2**, recall and save presets as usual, and (with Remote on) send one
Copy inside the bank (for example slot 0 to slot 1), which should copy, and one out of range (for example first 0, last 0, destination 30),
which should change nothing. Do not send a Copy or Exchange with last slot 255 to a module that is not running 30.9C2.
Reports are welcome.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 30.9 the same way.
To go back to 30.9C1, load its files from the [30.9C1 folder](../30.9C1/RELEASE-NOTES.md) the same way.
