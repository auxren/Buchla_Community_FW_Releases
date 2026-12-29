# Known issues — 259e 31.3C1

> **Archived 2026-12-29. Do not install from these historical instructions.** Ignores MIDI from the 225e. See [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.3C2](../31.3C2/RELEASE-NOTES.md).

## Going back to an older 31.2 firmware erases presets and calibration
This applies to every 31.3 firmware, Buchla's own included. Buchla's 31.2 and community 31.2C1 to 31.2C9.1 take a module that has run
31.3 for a blank one, and rewrite all 30 presets and the factory calibration with defaults. **Load [31.2C10](../31.2C10/RELEASE-NOTES.md)
first.** Firmware tools do not warn you about this.

## Pitch calibration
- A calibration stored on 31.2 is ignored on 31.3 (see [FIXED-BUGS.md](FIXED-BUGS.md)).
- Existing calibration programs were made for 31.2 and need an update for 31.3. Until then the module refuses their calibration and plays
  with Buchla's own scaling.
- There is room for eight calibrations, shared between 31.2 and 31.3. Clearing the store to make room removes both kinds.

## Original mode and the attenuverted pitch input
In Original mode, positions A, B and C follow the pitch input that has the attenuverter, as positions 1 to 5 do. In Twisted mode they ignore
it. If that input has a small offset, a preset using A, B or C can sound slightly out of tune in Original mode. On the module we tested, one
preset was about 10 cents flat.

## Preset editors
31.3 stores the pitch in a preset differently from 31.2. A program that shows or edits single presets and was made for 31.2 may show or
write a wrong pitch. Backing up and restoring the whole bank is not affected.

## The power-up sound is preset 1
The module always starts with the first preset (preset 1 on screens that count from 1, slot 0 on the bus). Changes you have not saved are lost
at power-off. Holding Remote for about half a second saves the current panel into that preset, unless a preset manager is polling. This is
Buchla's behaviour, unchanged.

## Unchanged from Buchla's firmware
- All 30 presets share one block of memory, so a power loss during a save can lose all of them. Keep a BACKUP.
- The first knob or button change after power-up turns Remote on if no preset manager is polling.
- Card BACKUP and RESTORE wait for the bus without a time limit, with the sound paused.

## Order of the original tables
The three original tables per side are on A, B and C in the order they sit in the module's memory. The original 259e may have numbered them
differently.
