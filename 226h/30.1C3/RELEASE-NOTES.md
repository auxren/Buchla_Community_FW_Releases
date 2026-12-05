# 226h Control Voltage Processor — Community firmware 30.1C3 (beta)

**Based on:** Buchla 226H firmware **30.1** (`226Hv301.hex`, Buchla download dated 2019-06-04, sha256
`4944b09e5dda909ead7d4f45b5d4b04c1571d4680d8a82bcf71b99671a2c01b6`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) or below is byte-for-byte Buchla's 30.1. The version this build reports
(the panel's version announcement on the bus) is **30.1C3**; the number is Buchla's version followed by `C` (a community build made with Claude) and a revision number, so the module always says what it is based on.

**Status: beta for bench testers. Emulator-verified, not yet run on hardware, not yet independently reviewed.** See [Test status](#test-status).

## Files
| file | what | sha256 |
|---|---|---|
| `226Hv301_30.1C3.hex` | firmware image (Intel HEX) | `d453edd1fcf3d0250b3aa42b664bf4b227855ac3798010195ae563cd059761ea` |
| `226Hv301_30.1C3.card.bin` | the same image as a 224 KB firmware-card image (the larger card layout used by the 200e's 32-bit modules) | `5333c997345a3b88c58e4db9d0ce9d9f68ff0fea838f49cec634444cfe4c7fc3` |

The file names keep Buchla's `226Hv301…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.1; that is cosmetic. The module itself reports 30.1C3.

The image is 30.1C2 plus a small addition in a flash page that Buchla's own update already writes. Nothing else is written, and the
preset bank is not touched by the update.

## What is new in 30.1C3

### A twinkle at power-up
Every time the module powers up (with or without a preset manager), all 10 panel LEDs twinkle at random for about 5 seconds, then
show the module's normal state. It is the sign that the module runs community firmware.

Between none and three LEDs are lit at a time, and only in combinations that Buchla's own firmware can show (at most one of the six
channel LEDs and at most one of the three mode LEDs, plus the indicator LED). The pattern changes about 15 times a second.

The module works normally during the twinkle: it keeps reading its CV inputs and responding to them, and the encoder, the buttons,
the presets and the bus behave exactly as in 30.1C2. Only the LEDs are taken over; whatever you select in those 5 seconds shows as
soon as the twinkle ends. The twinkle's LED updates are made between the module's other tasks, never in the middle of one. It
happens once per power-up and never again while the module stays on.

Nothing else differs from 30.1C2. Sound, presets, the preset format and the bus protocol are unchanged.

## Still included
- **From 30.1C2:** bus Copy (0x07) and Exchange (0x08) commands are range-checked: a command whose slot numbers leave the 30-slot
  bank is ignored instead of writing over memory outside the bank. Unchanged in 30.1C3.
- **From 30.1C1:** turning the module's rotary encoder quickly no longer drops nearly every step after the first; it keeps counting
  steps up to roughly 200 steps per second on clean contacts. Extremely fast flicks can still be misread (see [KNOWN-ISSUES.md](KNOWN-ISSUES.md)).

Details in [FIXED-BUGS.md](FIXED-BUGS.md). Everything else, including the buttons, the bus behaviour and the presets, is unchanged.

## Test status
**Beta: emulator-verified only.**
- The module's own firmware code was run in a software emulator, 30.1C2 beside 30.1C3: the routines that build and send the LED
  states, for many panel states, before, during and after the twinkle. Outside the first 5 seconds every LED update is identical to
  30.1C2's; during them the LEDs twinkle, stay inside what stock itself shows, and the panel state underneath is kept. Every one of
  the 10 LEDs lights at some point during the twinkle. It ends at 5 seconds with one refresh to the normal state, and does not come
  back, even after the module's internal clock wraps around (after about 50 days).
- The module's start-up sequence and its whole main program were not run in the emulator; that the twinkle begins at power-up was
  checked by reading the code.
- The Copy/Exchange check and the 30.1C1 encoder fix are byte-for-byte those of 30.1C2.
- It has **not** been flashed to a module, and has not yet been reviewed by anyone other than its author.
- Not yet confirmed on hardware: how the twinkle looks on the panel, that each part of it lights one LED (worked out from the
  firmware; no schematic was available), and that the extra LED updates do not disturb the CV inputs (see [KNOWN-ISSUES.md](KNOWN-ISSUES.md)).

### Please check
1. After loading and a plain power-cycle, the module reports **30.1C3** (with a preset manager attached, the version appears on the bus).
2. At power-up without a preset manager: the channel, mode and indicator LEDs twinkle for about 5 seconds (up to three at a time),
   then the panel shows the normal selection.
3. The same with a preset manager polling: the twinkle looks the same, and the module answers the preset manager during it.
4. During the twinkle, turn the encoder and press the buttons: the LEDs keep twinkling, and your selection shows when the twinkle
   ends. Feed CV to the inputs during the first 5 seconds and afterwards: the module's response follows the CV throughout, with no
   glitch or jump.
5. Leave it running; change channel and mode, toggle Remote: the LEDs behave as before, and the twinkle does not come back.
6. Turn the encoder 20 detents slowly each way: exactly 20 steps each way, as with stock. Spin it briskly and flick it: steady
   movement, no stall; note any reversed steps. Rock it slowly back and forth around one detent: no double step.
7. Recall and save presets as usual. With Remote on, send one Copy inside the bank (for example slot 0 to slot 1), which should copy,
   and one out of range (for example first 0, last 0, destination 30), which should change nothing. Do not send a Copy or Exchange
   with last slot 255 to a module that is not running 30.1C2 or later.

Please report what you saw: what the twinkle looked like (which LEDs lit, roughly how long it lasted), any glitch on the CV response
in the first 5 seconds, and anything that surprised you.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 30.1 the same way.
To go back to 30.1C2, load its files from the [30.1C2 folder](../30.1C2/RELEASE-NOTES.md) the same way.
