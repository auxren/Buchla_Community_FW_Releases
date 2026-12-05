# 210e Control & Signal Router — Community firmware 30.5AC3 (release candidate 3)

**Based on:** Buchla firmware **30.5A** (`210Ev305A_SSM.hex`, file dated 2024-07-16 on buchla.com/download, sha256
`1a1334cf957cde9a12ab5768a6d75f947c6266611b275cf75da6119643c66362`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) is byte-for-byte Buchla's 30.5A. The version this build reports
(the module's version announcement on the bus) is **30.5AC3**; the number is Buchla's version followed by `C` (a community build made with Claude) and a revision number, so the module always says what it is based on.

**Status: release candidate, emulator-verified and independently reviewed, not yet run on hardware.** This build replaces [30.5AC1](../30.5AC1/RELEASE-NOTES.md). **Neither of the two changes below (the encoder-limit change and the Copy/Exchange range check) has been run on a module.** See [Test status](#test-status).

## Files
| file | what | sha256 |
|---|---|---|
| `210Ev305A_30.5AC3.hex` | firmware image (Intel HEX) | `43e998e255e9927d0a5b495e7060797b08e8582f42c68c1b5be0920950ad967c` |
| `210Ev305A_30.5AC3.card.bin` | the same image as a 64 KB USB-Firmware-Card image | `f52a87dfdc7c9879601c79e3e47a06ad49980cb2b34f299311f78cfbee915165` |

The file names keep Buchla's `210Ev305A…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.5A; that is cosmetic. The module itself reports 30.5AC3.

The image is 30.5AC1 with the encoder-limit change (below) and a small addition, 28 bytes of code in the last flash page that Buchla's own update already writes (just below the preset bank). The preset bank is not touched by the update.

## What is new compared with 30.5AC1 (summary)
There are two changes. An interim build, 30.5AC2, carried the first of them but was never published; 30.5AC3 includes both, so go from 30.5AC1 straight to 30.5AC3.

1. **Encoder values no longer skip off 0 or the maximum (first in the unpublished 30.5AC2).** This is an improvement over Buchla's own 30.5A
   behaviour, not a fix for something 30.5AC1 broke: a tester who reinstalled Buchla's stock 30.5 saw the same behaviour as with 30.5AC1. In 30.5A
   and 30.5AC1, when you turn an encoder into its lowest or highest value the value stops there, but the module keeps counting the turn. A little
   contact chatter or overshoot at the limit then moves the value one step back off it (for a CV encoder four steps, for an audio encoder
   0 to 3 or the maximum to 0xE3), and the step stays. In 30.5AC3, once a value is at its limit, further turning toward the limit is ignored, so it stays there and the first click back
   is one step. Details in [FIXED-BUGS.md](FIXED-BUGS.md).
2. **The bus Copy (0x07) and Exchange (0x08) commands are now range-checked (new in 30.5AC3).** These two preset commands carry slot numbers
   (first slot, last slot, destination slot). Buchla's firmware, and 30.5AC1, never checked them against the 30 preset slots, so a damaged or misread
   bus frame could make the module write over memory outside the preset bank (including the bank's own markers, which can make the module reformat
   the whole bank at its next power-up) or loop forever erasing and rewriting flash until power-off. In 30.5AC3 a Copy or Exchange command whose slot
   numbers leave the preset bank (last slot above 29, first slot after last, or destination range running past slot 29) is ignored: nothing is written
   to flash and the module carries on as if the frame had not arrived. A Copy or Exchange command inside the bank behaves exactly as before.

Everything 30.5AC1 fixed (the dropped and reversed encoder steps) is still fixed here. Sound, presets, the preset format and the bus protocol are unchanged.

## What 30.5AC1 changed (still included)
One problem in 30.5A fixed. Details in [FIXED-BUGS.md](FIXED-BUGS.md).
1. Turning a rotary encoder quickly could skip steps, and now and then register a step in the wrong direction. The module did not listen to its encoders during a large part of each of its internal update cycles, and again while it redrew its display.

## Test status
**Release candidate: emulator-verified and independently reviewed, not yet run on hardware. Neither the encoder-limit change nor the Copy/Exchange range check has been run on a module.**
- Encoder-limit change: the module's own firmware code was run in a software emulator with simulated encoder input, turning each encoder into 0 and into
  its maximum with clean contacts, chatter and overshoot. Of 96 simulated trials per encoder and limit, stock 30.5A left the limit in 20, 30.5AC1 in 16,
  and this build in none. A whole-module emulation (main program and both interrupt routines) gave the same result. These are emulator results, not a bench test.
- Copy/Exchange range check: Copy and Exchange commands with out-of-range slot numbers were sent in large numbers, including every possible combination of the three slot numbers;
  each one was ignored with no flash write, while 30.5AC1 wrote outside the bank or never returned on the same commands. Commands inside the bank wrote the same data in the same order as 30.5AC1.
- The changes were reviewed independently of their author.
- It has **not** been flashed to a module, and neither has the unpublished 30.5AC2. 30.5AC1 has not been run on hardware either.

If you try it: after loading, check that the module reports **30.5AC3**, recall and save presets as usual, and turn each encoder to its limits (past the limit with a few extra clicks and a wiggle):
the value must stay at the limit, and one click back must be one step. Then, with Remote on, send one Copy inside the bank (for example slot 0 to slot 1), which should copy, and one
out of range (for example first 0, last 0, destination 30), which should change nothing. Do not send a Copy or Exchange with last slot 255 to a module that is not running 30.5AC3.
Reports are welcome.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 30.5A the same way.
To go back to 30.5AC1, load its files from the [30.5AC1 folder](../30.5AC1/RELEASE-NOTES.md) the same way.
