# 257e Control Voltage Processor — Community firmware 30.2C2 (release candidate 2)

**Based on:** Buchla 257E firmware **30.2** (`257Ev302.hex`, Buchla download dated 2019-06-04, sha256
`17bf45b0c5fc73d7663d7d16d8bc3c9be57b17061abff8f250becbdc0d0e860c`).
The application is byte-for-byte Buchla's 30.2 except for what is listed under [Fixed bugs](FIXED-BUGS.md). The version this build
reports (the module's version announcement on the bus) is **30.2C2**; the number is Buchla's version followed by `C` (a community build made with Claude) and a revision number, so the module always says what it is based on.

**Status: release candidate, emulator-verified and independently reviewed, not yet run on hardware.** This build replaces [30.2C1](../30.2C1/RELEASE-NOTES.md). See [Test status](#test-status).

## Files
| file | what | sha256 |
|---|---|---|
| `257Ev302_30.2C2.hex` | firmware image (Intel HEX) | `91bb271a6336194a4627f9dced2d458f7f76fb392deff807f28a9ccd06b3400c` |
| `257Ev302_30.2C2.card.bin` | the same image as a 224 KB firmware-card image (the larger card layout used by the 200e's 32-bit modules) | `3651008cd944c8db6cb488e622795f4558826fec2aed6bc0c362837f57d7ec79` |

The file names keep Buchla's `257Ev302…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.2; that is cosmetic. The module itself reports 30.2C2.

**Two differences from Buchla's file in what the image covers** (see [INSTALL.md](INSTALL.md#what-the-image-covers)):
- Buchla's `257Ev302.hex` also contains 32 KB for the area in front of the application, where the module's loader lives. This
  image contains the application only and leaves that area alone, like Buchla's files for the other 32-bit modules.
- It adds a little code in previously unused space, inside a flash page Buchla's update already writes (24 bytes in 30.2C1 and 60 more in 30.2C2).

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
Three robustness fixes; nothing about how the module processes voltages or what its panel does. Details in [FIXED-BUGS.md](FIXED-BUGS.md).
1. A preset **SAVE or RECALL sent over the bus for a slot beyond the module's 30** is ignored (the module used to act on any
   slot number).
2. The **reply the module sends after loading a preset** ends in the module's own address instead of an accidental byte.
3. A **bus message arriving while a button press or timer event was being queued** can no longer corrupt that event.

Everything else, including the control-voltage processing, the pots, the buttons and the presets themselves, is unchanged.

## Test status
**Release candidate: emulator-verified and independently reviewed, not yet run on hardware.**
- The module's own firmware code was run in a software emulator. Copy and Exchange commands with out-of-range slot numbers were sent in
  large numbers, including every possible combination of the three slot numbers; each one was ignored with no flash write, while 30.2C1 wrote
  outside the bank or never returned on the same commands. Commands inside the bank wrote the same data in the same order as 30.2C1.
- The change was reviewed independently of its author.
- It has **not** been flashed to a module. 30.2C1 was loaded on one module on 2026-11-19 (the load worked, the module reported 30.2C1); 30.2C2 itself has not been loaded, and none of the three 30.2C1 fixes has been checked on hardware either.

If you try it: after loading, check that the module reports **30.2C2**, recall and save presets as usual, and (with Remote on) send one
Copy inside the bank (for example slot 0 to slot 1), which should copy, and one out of range (for example first 0, last 0, destination 30),
which should change nothing. Do not send a Copy or Exchange with last slot 255 to a module that is not running 30.2C2.
Reports are welcome.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 30.2 the same way.
To go back to 30.2C1, load its files from the [30.2C1 folder](../30.2C1/RELEASE-NOTES.md) the same way.
