# 291e Triple Morphing Filter — Community firmware 30.1C2 (release candidate 2)

**Based on:** Buchla firmware **30.1** (`291Ev301.hex`, file dated 2019-06-04 on buchla.com/download, sha256
`669ad2921da2dce72ef4915db4c90c3259a1fbd9d6aa6f5880548c90253500a2`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) is byte-for-byte Buchla's 30.1. The version this build reports
(the module's version announcement on the bus) is **30.1C2**; the number is Buchla's version followed by `C` (a community build made with Claude) and a revision number, so the module always says what it is based on.

**Status: release candidate, emulator-verified and independently reviewed, not yet run on hardware.** This build replaces [30.1C1](../30.1C1/RELEASE-NOTES.md). See [Test status](#test-status).

## Files
| file | what | sha256 |
|---|---|---|
| `291Ev301_30.1C2.hex` | firmware image (Intel HEX) | `9deabe581a84c61f863899f7bd5d300ce0561186f14741440cfd41c6f25cb67a` |
| `291Ev301_30.1C2.card.bin` | the same image as a 64 KB USB-Firmware-Card image | `36b1a3e0a3ae8cdeff2912cc611e7c53c428bd05efab035cfe3744294bf9d9c4` |

The file names keep Buchla's `291Ev301…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.1; that is cosmetic. The module itself reports 30.1C2.

The image is 30.1C1 plus a small addition in the last flash page that Buchla's own update already writes. Nothing else is written, and the preset bank is not touched by the update.

## What is new in 30.1C2 (summary)
**New in 30.1C2: the bus Copy (0x07) and Exchange (0x08) commands are now range-checked.** These two preset commands carry
slot numbers (first slot, last slot, destination slot). Buchla's firmware, and 30.1C1, never checked them against the 30 preset
slots, so a damaged or misread bus frame could make the module write over memory outside the preset bank, or loop forever
erasing and rewriting flash until power-off. In 30.1C2 a Copy or Exchange command whose slot numbers leave the preset bank
(last slot above 29, first slot after last, or destination range running past slot 29) is ignored: nothing is written to flash and the
module carries on as if the frame had not arrived. A Copy or Exchange command that is inside the bank behaves exactly as before.

Nothing else differs from 30.1C1: the version string and the added check are the only changes. Sound, presets, the preset format and the bus
protocol are unchanged. Details in [FIXED-BUGS.md](FIXED-BUGS.md).

**This build replaces 30.1C1.** Everything 30.1C1 fixed is still fixed here.

## What 30.1C1 changed (still included)
One problem in 30.1 fixed. Details in [FIXED-BUGS.md](FIXED-BUGS.md).
1. Five ways to hang the module are closed: a key code that stopped it for good, an unlimited wait for the key chip, a key buffer that erased itself when full, an unlimited wait for the display, and an unlimited wait for the bus.

Everything else, including sound, presets and the bus protocol, is unchanged.

## Test status
**Release candidate: emulator-verified and independently reviewed, not yet run on hardware.**
- The module's own firmware code was run in a software emulator. Copy and Exchange commands with out-of-range slot numbers were sent in
  large numbers, including every possible combination of the three slot numbers; each one was ignored with no flash write, while 30.1C1 wrote
  outside the bank or never returned on the same commands. Commands inside the bank wrote the same data in the same order as 30.1C1.
- The change was reviewed independently of its author.
- It has **not** been flashed to a module. 30.1C1's own changes are as described in the sections below and are not changed by this build.

If you try it: after loading, check that the module reports **30.1C2**, recall and save presets as usual, and (with Remote on) send one
Copy inside the bank (for example slot 0 to slot 1), which should copy, and one out of range (for example first 0, last 0, destination 30),
which should change nothing. Do not send a Copy or Exchange with last slot 255 to a module that is not running 30.1C2.
Reports are welcome.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 30.1 the same way.
To go back to 30.1C1, load its files from the [30.1C1 folder](../30.1C1/RELEASE-NOTES.md) the same way.
