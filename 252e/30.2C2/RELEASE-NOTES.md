# 252e Polyphonic Rhythm Generator — Community firmware 30.2C2 (release candidate 2)

**Based on:** Buchla 252E firmware **30.2** (`252Ev302.hex`, Buchla download dated 2019-06-04, sha256
`c159c03beeded16e2e1eee45a38529ec98174b6725715a91167ed6f4fdde64a6`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) is byte-for-byte Buchla's 30.2. The version this build reports
(the panel's version announcement on the bus) is **30.2C2**; the number is Buchla's version followed by `C` (a community build made with Claude) and a revision number, so the module always says what it is based on.

**Status: release candidate, emulator-verified and independently reviewed, not yet run on hardware.** This build replaces [30.2C1](../30.2C1/RELEASE-NOTES.md). See [Test status](#test-status).

## Files
| file | what | sha256 |
|---|---|---|
| `252Ev302_30.2C2.hex` | firmware image (Intel HEX) | `ecfd1d7d033e717e06bab9fc5de168de1f07ef6fe91b699007b30707dba2c51c` |
| `252Ev302_30.2C2.card.bin` | the same image as a 224 KB firmware-card image (the larger card layout used by the 200e's 32-bit modules) | `b758b4926aa3728cf55b6e5702953a088709804a94203b2ffe9048813880c7dc` |

The file names keep Buchla's `252Ev302…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.2; that is cosmetic. The module itself reports 30.2C2.

The image is 30.2C1 plus a small addition (60 bytes of code, two changed pointers and the version string) in a flash page that Buchla's own update already writes. Nothing else is written, and the preset bank is not touched by the update.

## What is new in 30.2C2 (summary)
**New in 30.2C2: the bus Copy (0x07) and Exchange (0x08) commands are now range-checked.** These two preset commands carry
slot numbers (first slot, last slot, destination slot). Buchla's firmware, and 30.2C1, never checked them against the 30 preset
slots, so a damaged or misread bus frame could make the module write over memory outside the preset bank, or loop forever
erasing and rewriting flash until power-off. In 30.2C2 a Copy or Exchange command whose slot numbers leave the preset bank
(last slot above 29, first slot after last, or destination range running past slot 29) is ignored: nothing is written to flash and the
module carries on as if the frame had not arrived. A Copy or Exchange command that is inside the bank behaves exactly as before.

Nothing else differs from 30.2C1: the version string and the added check are the only changes. Sound, presets, the preset format and the bus
protocol are unchanged. Details in [FIXED-BUGS.md](FIXED-BUGS.md).

**This build replaces 30.2C1.** Everything 30.2C1 fixed is still fixed here.

## What 30.2C1 changed (still included)
Two problems in 30.2 are fixed, with a very small change. Details in [FIXED-BUGS.md](FIXED-BUGS.md).
1. Turning a panel knob quickly stopped it producing steps at all (above roughly 100 steps per second); it now keeps moving,
   though a very hard spin is still thinned out (see [KNOWN-ISSUES.md](KNOWN-ISSUES.md)).
2. After tapping one of the six lockout-protected buttons (including the two knob push switches), a second tap within a fifth of a
   second was ignored. The wait is now about 40 ms.

Sound, CV outputs, presets, the preset format, the bus protocol and card BACKUP/RESTORE are unchanged.

## Test status
**Release candidate: emulator-verified and independently reviewed, not yet run on hardware.**
- The module's own firmware code was run in a software emulator. Copy and Exchange commands with out-of-range slot numbers were sent in
  large numbers, including every possible combination of the three slot numbers; each one was ignored with no flash write, while 30.2C1 wrote
  outside the bank or never returned on the same commands. Commands inside the bank wrote the same data in the same order as 30.2C1.
- The change was reviewed independently of its author.
- It has **not** been flashed to a module. 30.2C1's own changes are as described in the sections below and are not changed by this build.

If you try it: after loading, check that the module reports **30.2C2**, recall and save presets as usual, and (with Remote on) send one
Copy inside the bank (for example slot 0 to slot 1), which should copy, and one out of range (for example first 0, last 0, destination 30),
which should change nothing. Do not send a Copy or Exchange with last slot 255 to a module that is not running 30.2C2.
Reports are welcome.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 30.2 the same way.
To go back to 30.2C1, load its files from the [30.2C1 folder](../30.2C1/RELEASE-NOTES.md) the same way.
