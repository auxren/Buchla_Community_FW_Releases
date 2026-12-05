# 267e Dual Random Voltage Generator: Community firmware 30.1C3 (beta)

**Based on:** Buchla firmware **30.1** (`267Ev301.hex`, sha256 `3d9294f79fbae5b51c57e4ca82aa5ac21f11adfec426130a256b6f5b8f76ce3f`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) or below is byte-for-byte Buchla's 30.1. The version this build reports
(the module's version announcement on the bus) is **30.1C3**; the number is Buchla's version followed by `C` (a community build
made with Claude) and a revision number, so the module always says what it is based on.

**Status: beta for bench testers. Emulator-verified, not yet run on hardware, not yet independently reviewed.** See [Test status](#test-status).

> **If your 267e reports version 30.2, do not install this.** This build is made from Buchla's published 30.1. Some modules carry a
> later firmware, 30.2, which is not among Buchla's downloads and which we do not have. Installing this build replaces it, there is
> no way back to 30.2, and we do not know what 30.2 changed (it may already contain Buchla's own fix for the mix-pot bug below). The
> module 30.1C1 was loaded on reported 30.2 beforehand, and that firmware is gone from it. Check your module's version first; see
> [INSTALL.md](INSTALL.md#check-your-version-first).

## Files
| file | what | sha256 |
|---|---|---|
| `267Ev301_30.1C3.hex` | firmware image (Intel HEX) | `c21af826a7af0fb3d909eaea26535939fcd90cec202a4382ca223ea8e9ff8c55` |
| `267Ev301_30.1C3.card.bin` | the same image as a 224 KB USB-Firmware-Card image | `7b032848f1211cda18bafbf9a129eca7cb1e5233dae363ded3da696f8e27fdb6` |

The file names keep Buchla's `267Ev301…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.1; that is cosmetic. The module itself reports 30.1C3.

The image is 30.1C2 plus a small addition placed in unused space inside a flash page that Buchla's own update already writes. Nothing
else is written.

## What is new in 30.1C3

### A twinkle of the Remote Enable LED at power-up
Every time the module powers up (with or without a preset manager), the **Remote Enable LED** blinks at random for about 5 seconds,
then shows its normal state. It is the sign that the module runs community firmware.

**Only the Remote Enable LED twinkles.** The module's other panel indicator outputs appear to control the module's modes (what the
two mode buttons switch), not just to light LEDs, so blinking them at random could switch the module's modes, and its sound, for
5 seconds. They are therefore deliberately left alone: during the twinkle they show their real state, steady, exactly as before.
If you expected the whole panel to twinkle, this is why it does not.

The module works normally during the twinkle: the random voltages, the mode buttons, the pots, the presets and the bus behave
exactly as in 30.1C2. The twinkle's LED updates are made between the module's other tasks, never in the middle of one. It happens
once per power-up and never again while the module stays on.

Nothing else differs from 30.1C2. Sound, presets, the preset format and the bus protocol are unchanged.

## Still included
- **From 30.1C2:** bus Copy (0x07) and Exchange (0x08) commands are range-checked: a command whose slot numbers leave the 30-slot
  bank is ignored instead of writing over memory outside the bank. Unchanged in 30.1C3.
- **From 30.1C1:** the "external c.v. <-> random" mix pot of each random section (A and B) is saved with a preset and recalled with
  it, like the module's other pots; and the two stored mix values can no longer push the mix outside its range if a preset record is
  damaged.

Details in [FIXED-BUGS.md](FIXED-BUGS.md). Everything else, including sound, the bus protocol and the other pots, is unchanged.

## Test status
**Beta: emulator-verified only.**
- The module's own firmware code was run in a software emulator, 30.1C2 beside 30.1C3: the routine that builds and sends the panel
  LED / mode outputs, for many panel states, before, during and after the twinkle. Outside the first 5 seconds every update is
  identical to 30.1C2's; during them only the Remote Enable LED differs, every other output is exactly what 30.1C2 sends, and the
  panel state underneath is kept. The twinkle ends at 5 seconds with one refresh to the normal state, and does not come back, even
  after the module's internal clock wraps around.
- The module's start-up sequence and its whole main program were not run in the emulator; that the twinkle begins at power-up was
  checked by reading the code.
- The Copy/Exchange check and the 30.1C1 mix-pot changes are byte-for-byte those of 30.1C2.
- It has **not** been flashed to a module, and has not yet been reviewed by anyone other than its author. 30.1C1 was loaded and
  checked on one module on 2026-11-19; 30.1C2 and 30.1C3 have not been loaded.
- Not yet confirmed on hardware: how the twinkle looks, that it is the Remote Enable LED that blinks (worked out from the firmware;
  no schematic was available), and that the extra LED updates do not disturb the module's outputs (see [KNOWN-ISSUES.md](KNOWN-ISSUES.md)).

### Please check
1. Before loading, read the version your module announces (see [INSTALL.md](INSTALL.md#check-your-version-first)). After loading and
   a plain power-cycle, it reports **30.1C3**.
2. At power-up without a preset manager: the Remote Enable LED blinks irregularly for about 5 seconds, then shows its normal state.
   The other indicators stay steady throughout.
3. The same with a preset manager polling: the twinkle looks the same, and the module answers the preset manager during it.
4. During the twinkle, press the two mode buttons and feed pulses, and listen to the outputs: the modes change exactly as on 30.1C2
   (immediately, with no random switching), and the outputs show no glitch or jump in the first 5 seconds.
5. Leave it running; toggle Remote Enable and move a pot: the Remote Enable LED behaves as before, and the twinkle does not come back.
6. Mix A fully to random, save preset 2; fully to external c.v., save preset 3; recall 2 without touching the pot: the output is
   random again. The same for B.
7. With Remote on, send one Copy inside the bank (for example slot 0 to slot 1), which should copy, and one out of range (for example
   first 0, last 0, destination 30), which should change nothing. Do not send a Copy or Exchange with last slot 255 to a module that
   is not running 30.1C2 or later.

Please report what you saw: which LED blinked and roughly for how long, whether anything else on the panel changed during the first
5 seconds, any glitch in the outputs, and anything that surprised you.

## Before you load it
**Loading firmware erases the module's 30 presets.** Take a BACKUP first if you want them. Stock Buchla 267E **30.1** remains
available from Buchla and is the way back. A module that shipped with a newer factory firmware than 30.1 (some report 30.2) will
lose whatever that newer firmware changed, because this build is based on 30.1; read the version your module announces before
you load.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 30.1 the same way.
To go back to 30.1C2, load its files from the [30.1C2 folder](../30.1C2/RELEASE-NOTES.md) the same way.
