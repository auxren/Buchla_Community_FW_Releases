# 267e Dual Random Voltage Generator: Community firmware 30.1C2 (release candidate 2)

> **Manual installation only on confirmed 30.1 systems.** If the version is unknown or 30.2, stop. There is no archived 30.2 rollback. Loading erases presets.

**Based on:** Buchla firmware **30.1** (`267Ev301.hex`, sha256 `3d9294f79fbae5b51c57e4ca82aa5ac21f11adfec426130a256b6f5b8f76ce3f`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) is byte-for-byte Buchla's 30.1. The version this build reports
(the module's version announcement on the bus) is **30.1C2**; the number is Buchla's version followed by `C` (a community build
made with Claude) and a revision number, so the module always says what it is based on.

**Status: release candidate, emulator-verified and independently reviewed, not yet run on hardware.** This build replaces [30.1C1](../30.1C1/RELEASE-NOTES.md). See [Test status](#test-status).

> **If your 267e reports version 30.2, do not install this.** This build is made from Buchla's published 30.1. Some modules carry a
> later firmware, 30.2, which is not among Buchla's downloads and which we do not have. Installing this build replaces it, there is
> no way back to 30.2, and we do not know what 30.2 changed (it may already contain Buchla's own fix for the bug below). The module
> 30.1C1 was loaded on reported 30.2 beforehand, and that firmware is gone from it. Check your module's version first; see
> [INSTALL.md](INSTALL.md#check-your-version-first).

## Files
| file | what | sha256 |
|---|---|---|
| `267Ev301_30.1C2.hex` | firmware image (Intel HEX) | `1664c1f6d50edb57fb17247feaf0148c6e502a95477c8934d356707416856244` |
| `267Ev301_30.1C2.card.bin` | the same image as a 224 KB USB-Firmware-Card image | `eda3a0c950c2f10a06edd5b64064695fb8a73a61ae7697f90acd5abd672e5d16` |

The file names keep Buchla's `267Ev301…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.1; that is cosmetic. The module itself reports 30.1C2.

The image is 30.1C1 plus a small addition (60 bytes of code, two changed pointers and the version string) in a flash page that Buchla's own update already writes. Nothing else is written.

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
Details in [FIXED-BUGS.md](FIXED-BUGS.md).
1. The "external c.v. <-> random" mix pot of each random section (A and B) is saved with a preset and recalled with it, like
   the module's other pots.
2. The two stored mix values can no longer push the mix outside its range if a preset record is damaged.

Everything else, including sound, the bus protocol and the other pots, is unchanged.

## Test status
**Release candidate: emulator-verified and independently reviewed, not yet run on hardware.**
- The module's own firmware code was run in a software emulator. Copy and Exchange commands with out-of-range slot numbers were sent in
  large numbers, including every possible combination of the three slot numbers; each one was ignored with no flash write, while 30.1C1 wrote
  outside the bank or never returned on the same commands. Commands inside the bank wrote the same data in the same order as 30.1C1.
- The change was reviewed independently of its author.
- It has **not** been flashed to a module. 30.1C1 was loaded and checked on one module on 2026-11-19; 30.1C2 itself has not been loaded.

If you try it: after loading, check that the module reports **30.1C2**, recall and save presets as usual, and (with Remote on) send one
Copy inside the bank (for example slot 0 to slot 1), which should copy, and one out of range (for example first 0, last 0, destination 30),
which should change nothing. Do not send a Copy or Exchange with last slot 255 to a module that is not running 30.1C2.
Reports are welcome.

## Before you load it
**Loading firmware erases the module's 30 presets.** Take a BACKUP first if you want them. Stock Buchla 267E **30.1** remains
available from Buchla and is the way back. A module that shipped with a newer factory firmware than 30.1 (some report 30.2) will
lose whatever that newer firmware changed, because this build is based on 30.1; read the version your module announces before
you load.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 30.1 the same way.
To go back to 30.1C1, load its files from the [30.1C1 folder](../30.1C1/RELEASE-NOTES.md) the same way.
