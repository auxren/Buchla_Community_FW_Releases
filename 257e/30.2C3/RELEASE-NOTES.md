# 257e Control Voltage Processor — Community firmware 30.2C3 (beta)

**Based on:** Buchla 257E firmware **30.2** (`257Ev302.hex`, Buchla download dated 2019-06-04, sha256
`17bf45b0c5fc73d7663d7d16d8bc3c9be57b17061abff8f250becbdc0d0e860c`).
The application is byte-for-byte Buchla's 30.2 except for what is listed under [Fixed bugs](FIXED-BUGS.md) and below. The version this build
reports (the module's version announcement on the bus) is **30.2C3**; the number is Buchla's version followed by `C` (a community build made with Claude) and a revision number, so the module always says what it is based on.

**Status: beta for bench testers. Emulator-verified, not yet run on hardware, not yet independently reviewed.** See [Test status](#test-status).

## Files
| file | what | sha256 |
|---|---|---|
| `257Ev302_30.2C3.hex` | firmware image (Intel HEX) | `11dbdc5a4c07dec3e513856ce5215ebb1a9ab20d8098f237e0a7d5492d14e592` |
| `257Ev302_30.2C3.card.bin` | the same image as a 224 KB firmware-card image (the larger card layout used by the 200e's 32-bit modules) | `9e6bff8dfe789f1ab444f107ac58f2d82f9a26d2b7e185e5bb08025add2ef4c7` |

The file names keep Buchla's `257Ev302…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.2; that is cosmetic. The module itself reports 30.2C3.

**Two differences from Buchla's file in what the image covers** (see [INSTALL.md](INSTALL.md#what-the-image-covers)):
- Buchla's `257Ev302.hex` also contains 32 KB for the area in front of the application, where the module's loader lives. This
  image contains the application only and leaves that area alone, like Buchla's files for the other 32-bit modules.
- It adds a little code in previously unused space, inside a flash page Buchla's update already writes (24 bytes in 30.2C1, 60 more in
  30.2C2 and 256 more in 30.2C3). No additional flash page is written.

## What is new in 30.2C3

### A twinkle at power-up
Every time the module powers up (with or without a preset manager), the panel's indicator LEDs and the two small dot-matrix displays
twinkle at random for about 5 seconds, then show the module's normal state (the first preset, or whatever a preset manager has
recalled). It is the sign that the module runs community firmware.

The module works normally during the twinkle: the pots, the buttons, the control-voltage processing, the presets and the bus all
behave exactly as in 30.2C2. Only the LEDs are taken over; whatever you change in those 5 seconds shows as soon as the twinkle ends.
It happens once per power-up and never again while the module stays on.

Each twinkle frame lights only what Buchla's own firmware can itself light: on each dot-matrix display at most one dot at a time
(scanned the same way as normally), and never two LEDs of a pair that stock never lights together.

Nothing else differs from 30.2C2. Sound, presets, the preset format and the bus protocol are unchanged.

## Still included
- **From 30.2C2:** bus Copy (0x07) and Exchange (0x08) commands are range-checked: a command whose slot numbers leave the 30-slot
  bank is ignored instead of writing over memory outside the bank. Unchanged in 30.2C3.
- **From 30.2C1:** a bus SAVE or RECALL for a slot beyond the module's 30 is ignored; the reply the module sends after loading a
  preset ends in the module's own address instead of an accidental byte; a bus message arriving while a button press or timer event
  is being queued can no longer corrupt that event.

Details in [FIXED-BUGS.md](FIXED-BUGS.md). Everything else, including the control-voltage processing, the pots, the buttons and the
presets themselves, is unchanged.

## Test status
**Beta: emulator-verified only.**
- The module's own firmware code was run in a software emulator, 30.2C2 beside 30.2C3: the routine that sends the panel's LED
  states, for many panel states, before, during and after the twinkle. Outside the first 5 seconds every LED frame is identical to
  30.2C2's; during them the frames twinkle, stay inside what stock itself lights, and do not depend on or change the panel state.
  The twinkle ends at 5 seconds and does not come back, even after the module's internal clock wraps around (after about 50 days).
- The module's start-up sequence itself was not run in the emulator; that the twinkle begins at power-up was checked by reading the
  code.
- The Copy/Exchange check and the 30.2C1 fixes are byte-for-byte those of 30.2C2.
- It has **not** been flashed to a module, and has not yet been reviewed by anyone other than its author. 30.2C1 was loaded on one
  module on 2026-11-19 (the load worked, the module reported 30.2C1); 30.2C2 and 30.2C3 have not been loaded, and none of the
  fixes has been checked on hardware.
- Not yet confirmed on hardware: how the twinkle looks on the panel, and which LED each part of the twinkle actually lights (worked out
  from the firmware; no schematic was available).

### Please check
1. After loading and a plain power-cycle, the module reports **30.2C3** (hold Remote Enable for about two seconds with a preset
   manager in the system).
2. At power-up without a preset manager: the indicator LEDs and both dot-matrix displays twinkle for about 5 seconds, then the panel
   shows the first preset's state as usual.
3. The same with a preset manager polling: the twinkle looks the same, and the module answers the preset manager during it.
4. During the twinkle, turn pots and press buttons: the twinkle carries on, the control-voltage outputs follow the pots throughout,
   and your changes show on the panel when the twinkle ends.
5. Leave it running, toggle Remote Enable and change pots: the LEDs behave as before, and the twinkle does not come back.
6. Recall and save presets from a preset manager as usual; a SAVE of slot 3 sent to all modules does not freeze it; a RECALL of slot
   40 over the bus changes nothing.
7. With Remote on, send one Copy inside the bank (for example slot 0 to slot 1), which should copy, and one out of range (for example
   first 0, last 0, destination 30), which should change nothing. Do not send a Copy or Exchange with last slot 255 to a module that
   is not running 30.2C2 or later.

Please report what you saw: what the twinkle looked like (which LEDs and dots lit, roughly how long it lasted), whether any LED or dot
looked unusually bright or stayed lit oddly, and anything that surprised you.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 30.2 the same way (read the note in INSTALL.md first).
To go back to 30.2C2, load its files from the [30.2C2 folder](../30.2C2/RELEASE-NOTES.md) the same way.
