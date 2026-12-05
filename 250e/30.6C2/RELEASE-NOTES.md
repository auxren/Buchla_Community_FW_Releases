# 250e Dual Arbitrary Function Generator — Community firmware 30.6C2 (release candidate 2)

**Based on:** Buchla 250E firmware **30.6b1** (`250Ev306b1.hex`, 2019-06-04, a Buchla beta, sha256
`b388f9b0cd7a7f739838ccb1010252c27daa2df46db1e3b7208f74d1d3cd2a2e`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) is byte-for-byte Buchla's 30.6b1. The version this build reports
(the panel's version announcement on the bus) is **30.6C2**; the number is Buchla's version followed by `C` (a community build made with Claude) and a revision number, so the module always says what it is based on.

**Status: release candidate, emulator-verified and independently reviewed, not yet run on hardware.** This build replaces [30.6C1](../30.6C1/RELEASE-NOTES.md). See [Test status](#test-status).

## Files
| file | what | sha256 |
|---|---|---|
| `250Ev306b1_30.6C2.hex` | firmware image (Intel HEX) | `ef57005db12969c46ae6f3b7b51100cd38463537b9d0edb9f32e6c037f9a7671` |
| `250Ev306b1_30.6C2.card.bin` | the same image as a 64 KB USB-Firmware-Card image | `f5add23eeac98a5d4d36b3bed9e7e84da58a1b093ed889e6301e87d6550316fd` |

The file names keep Buchla's `250Ev306b1…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.6b1; that is cosmetic. The module itself reports 30.6C2.

The image is 30.6C1 plus a small addition in the last flash page that Buchla's own update already writes. Nothing else is written, and the preset bank is not touched by the update.

## What is new in 30.6C2 (summary)
**New in 30.6C2: the bus Copy (0x07) and Exchange (0x08) commands are now range-checked.** These two preset commands carry
slot numbers (first slot, last slot, destination slot). Buchla's firmware, and 30.6C1, never checked them against the 30 preset
slots, so a damaged or misread bus frame could make the module write over memory outside the preset bank, or loop forever
erasing and rewriting flash until power-off. In 30.6C2 a Copy or Exchange command whose slot numbers leave the preset bank
(last slot above 29, first slot after last, or destination range running past slot 29) is ignored: nothing is written to flash and the
module carries on as if the frame had not arrived. A Copy or Exchange command that is inside the bank behaves exactly as before.

Nothing else differs from 30.6C1: the version string and the added check are the only changes. Sound, presets, the preset format and the bus
protocol are unchanged. Details in [FIXED-BUGS.md](FIXED-BUGS.md).

**This build replaces 30.6C1.** Everything 30.6C1 fixed is still fixed here.

## What 30.6C1 changed (still included)
One problem in 30.6b1 is fixed. Details in [FIXED-BUGS.md](FIXED-BUGS.md).
1. Turning the encoder quickly skipped steps, and a fast flick could even move the stage cursor or value the wrong way.

Sound, presets, the preset format, the bus protocol, card BACKUP/RESTORE, button timing and the feel of a slow, deliberate
turn are unchanged.

## Test status
**Release candidate: emulator-verified and independently reviewed, not yet run on hardware.**
- The module's own firmware code was run in a software emulator. Copy and Exchange commands with out-of-range slot numbers were sent in
  large numbers, including every possible combination of the three slot numbers; each one was ignored with no flash write, while 30.6C1 wrote
  outside the bank or never returned on the same commands. Commands inside the bank wrote the same data in the same order as 30.6C1.
- The change was reviewed independently of its author.
- It has **not** been flashed to a module. 30.6C1's own changes are as described in the sections below and are not changed by this build.

If you try it: after loading, check that the module reports **30.6C2**, recall and save presets as usual, and (with Remote on) send one
Copy inside the bank (for example slot 0 to slot 1), which should copy, and one out of range (for example first 0, last 0, destination 30),
which should change nothing. Do not send a Copy or Exchange with last slot 255 to a module that is not running 30.6C2.
Reports are welcome.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own firmware (30.5 or 30.6b1) the same way.
To go back to 30.6C1, load its files from the [30.6C1 folder](../30.6C1/RELEASE-NOTES.md) the same way.
