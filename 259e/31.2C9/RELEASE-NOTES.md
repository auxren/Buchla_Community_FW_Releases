# 259e Twisted Waveform Generator — Community firmware 31.2C9 (release candidate 9)

> **Archived 2026-12-29. Do not install from these historical instructions.** After any 31.3, loading this directly erases all 30 presets and factory calibration. Use [31.2C10](../31.2C10/RELEASE-NOTES.md) or [31.2C11](../31.2C11/RELEASE-NOTES.md) first. This build also ignores MIDI from a 225e. See [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.2C11](../31.2C11/RELEASE-NOTES.md).

> **Do not load this build on a module that has run any 31.3 firmware** (Buchla's 31.3 or community 31.3C1). It would erase all 30 presets and
> the factory calibration. Load [31.2C10](../31.2C10/RELEASE-NOTES.md) first.

**Based on:** Buchla 259E firmware **31.2** (`259E_312.hex`, 11/26/2024, sha256
`556a839b2b0216bbf4e23ba596b0b7a92c202e702438018cf7c39adf5b20c096`), through the community build
[31.2C3](../31.2C3/RELEASE-NOTES.md), whose behaviour it keeps. Everything not listed under
[Fixed bugs](FIXED-BUGS.md) is Buchla's 31.2 as modified by 31.2C1 to 31.2C3. The version this build reports (the panel's
version announcement on the bus) is **31.2C9**; the number is Buchla's version followed by `C` (a community build) and a
revision number, so the module always says what it is based on.
31.2C4 to 31.2C8 were internal builds, loaded only on the maintainer's bench module; they were never published, so the
numbering jumps from C3 to C9 and these notes cover everything since 31.2C3.

**Status: release candidate, emulator-verified and partly tested on hardware.** 31.2C8 (the bus fixes) and 31.2C9 (the scan gesture) were each loaded on one 259e, on 2026-12-04 and 2026-12-05; see [Test status](#test-status) for what was and was not run on a module. This build replaces [31.2C3](../31.2C3/RELEASE-NOTES.md). It has not had an independent review.

## Why this release
The 200e bus preset commands Copy (0x07) and Exchange (0x08) carry slot numbers that Buchla's firmware never range-checks, and a
bus frame cut short by noise can be read as one of them (see the notice in the repository [README](../../README.md)). On the 259e
that could rewrite presets and slots outside the bank, wipe or scramble the bank, and the receive path also had no way to drop a
half-received frame cleanly. 31.2C9 closes that, and carries the new features developed since 31.2C3.

## Files
| file | what | sha256 |
|---|---|---|
| `259Ev312_31.2C9.hex` | firmware image (Intel HEX) | `b89209673f7da75ebbf78333a46777e59d05a845609051ddd283aeb50e4033d2` |
| `259Ev312_31.2C9.card.bin` | the same image as a 64 KB firmware-card image | `9f87e228744829040a466c99f29f082ffc2905d83aee409550daa0e88b605f42` |

The file names keep Buchla's `259Ev312…` naming pattern because Buchla's flashing tools read the module and version from it, so the
card image's header still shows version 31.2; that is cosmetic. The module itself reports 31.2C9. A card stand-in that checks what
it serves should see the card image serve 61 827 bytes with CRC-32 `f34ab7a7`.

The update programs only the program area `0x4000` to `0xBFFF`; the image holds nothing at or above `0xC000`, so loading it does not
write the preset bank, the calibration page or the user-table area. (Back up your presets before any firmware change anyway.)

## What changed relative to 31.2C3
Details in [FIXED-BUGS.md](FIXED-BUGS.md).

- **Bus receive hardening and Copy/Exchange range check** (fix 5). A frame cut short on the bus is rolled back out of the receive
  ring instead of desynchronising it; a frame whose length or source does not fit its command is dropped; RECALL, SAVE, Copy and
  Exchange with slot numbers outside the 30-slot bank are ignored with no flash write. Valid frames behave as before.
- **Timbre scan mode** (from 31.2C7, gesture changed in 31.2C9). A performance mode in which MORPH (knob, CV and attenuator) scans
  timbres 1 to 5 of one side instead of blending green and red. **Hold MOD TYPE and TIMBRE together for about 3 seconds** to enter
  or leave it. A preset saved with the mode on recalls with it on.
- **User CV calibration of the two pitch inputs** (from 31.2C4/C5). The module can hold a stored gain and offset per pitch input,
  written over the bus by a program that measures the module (the 200e Bus Buccaneer with a Xenomorpher). With no stored record the
  pitch paths behave exactly as in 31.2C3.
- **Custom transfer tables over the bus** (from 31.2C6). Two user table slots and a map that lets each of timbres 1 to 4 on each
  side play any of the 14 factory tables or a user slot. With no table command sent, nothing changes.
- The memory for the Twisted / Original choice holds **752** changes (was 1008) because the calibration slots now share the page; see
  [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

Sound, knobs, timbres 1 to 5, Original-table choice at power-up, presets and the preset format, and card BACKUP / RESTORE are those of 31.2C3.

## Test status
**Emulator-verified, and partly run on one module.**

On hardware (one 259e, on a live 200e bus):
- **31.2C8 code, loaded 2026-12-04 and run into 2026-12-05** (this release contains it unchanged apart from the version digit and the gesture): the module reported the new version,
  played normally, its stored calibration record read back identical before and after the load, and its preset bank read back identical to its backup. It then ran for many
  hours with bus MIDI from a device (a Studio H CSR) that cuts about 2 to 3 percent of its frames short, with no freeze. This is the situation the
  receive hardening is for; it was observed, not measured against a 31.2C3 control on the same bus.
- **31.2C9, loaded 2026-12-05:** the new gesture, MOD TYPE + TIMBRE held for about 3 seconds, entered and left the scan mode, and the
  owner reported that it works and looks right.
- Loaded earlier and exercised on hardware: the 31.2C3 behaviour, and the calibration record read-back (31.2C5).

**Emulator only (8051 emulator running the module's own interrupt routines and handlers):** the Copy / Exchange / RECALL / SAVE
range checks. The out-of-range frames themselves were **not** sent to a 259e on hardware (that check was done on a 251e, not on this
module). Also emulator only: that SYNC + TIMBRE no longer enters the scan mode, that a MOD TYPE tap still steps the modulation destination,
the scan mode's fades, LEDs and preset flag, the custom-table commands (PUT, COMMIT, ASSIGN, SAVE, RESET) and the calibration commands' COMMIT and compaction paths.
Not exercised on hardware: a power loss during any of the flash writes, and the cases listed in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to the previous published build, reflash [31.2C3](../31.2C3/INSTALL.md); to return to stock, Buchla's own 31.2.
