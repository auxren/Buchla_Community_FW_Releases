# Known issues and behaviour that is unchanged from Buchla's 31.2

> **Archived 2026-12-29. Do not install from these historical instructions.** After any 31.3, loading this directly erases all 30 presets and factory calibration. Use [31.2C10](../31.2C10/RELEASE-NOTES.md) or [31.2C11](../31.2C11/RELEASE-NOTES.md) first. This build also ignores MIDI from a 225e. See [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.2C11](../31.2C11/RELEASE-NOTES.md).

## Going back to 31.2C3 or earlier
- The memory for the Twisted / Original choice now holds **752** changes (31.2C3: 1008), because the last 256 bytes of its area hold the eight
  calibration slots. A module that has already made more than 752 changes on 31.2C3 may, after loading this build, forget its
  remembered mode (it reverts to what the first 752 entries say). Very unlikely in practice. Holding SHAPE or TIMBRE at power-up sets it again.
- Going back from this build to 31.2C3 with a full choice memory (752 changes made) lets 31.2C3 append one more byte over the calibration
  slot area. That does not touch presets; it can invalidate a calibration slot (its CRC then fails and the module falls back to an older
  valid slot, or to stock scaling). Calibration records and custom tables are ignored by 31.2C3.

## Timbre scan mode
- **Mod oscillator pitch with a red timbre of A, B or C.** The stock code reads the red lookup's live index for the modulation oscillator's pitch.
  With the mode on, that index is a scanned position 1 to 5, so with a stored red A to C the modulation oscillator's pitch can step when
  entering and leaving the mode (the CV and calibration terms change roles), and a CV patched into the input behind it acts on pitch while the mode is on.
  The principal oscillator's pitch is unchanged. Not changed, because the alternative costs more audio-interrupt time than the stock worst case allows.
- A scan passing between two tables can show one output step up to about twice the local step for one sample update (244 microseconds).
- A fade ends at most about 23 ms after the event that started it; the scan holds still during a fade.
- Do the gesture after start-up. Holding TIMBRE during power-up selects the Original tables instead (31.2C3 behaviour, remembered).
- If the second button of the gesture is pressed more than about 0.4 s after the first, the first button's own action happens (a MOD TYPE
  release steps the modulation destination by one). Tap it back.
- Emulator-verified only: that SYNC + TIMBRE no longer enters the mode, and that a MOD TYPE tap steps the destination as before. See the
  [release notes](RELEASE-NOTES.md#test-status).

## Bus receive hardening
- Hand-made frames with a wrong length or source, or slot numbers outside the 30-slot bank, are silently ignored (no error reply). A frame
  split over two bus transactions is discarded.
- Copy and Exchange with slots inside the bank behave as in Buchla's 31.2, including when the source and destination ranges overlap
  (not examined here, not changed).
- The range checks were verified in the emulator; the out-of-range frames themselves have not been sent to a 259e. A power loss during
  a preset SAVE, a calibration compaction, or a custom-table write is not covered by any of these fixes.

## CV calibration and custom tables
- The calibration record and the table commands do nothing without a program that sends them. Whether a stored calibration makes pitch tracking
  better is established per module by whoever measures it; this release makes no claim. Eight commits fit; the ninth needs the compaction flag, which
  erases and rewrites the calibration page (a power loss in that window can make the module reinitialise its presets, the same exposure as the stock power-up calibration).
- Custom tables, their flash writes (`0xE000` to `0xFFFF`, `0xD400` to `0xD7FF`) and the roughly quarter-second main-loop stall of a table commit
  have been checked in the emulator only. The sender must pace table uploads (the receive ring is 256 bytes).
- A preset stores timbre numbers, not tables: a preset plays whatever table the current map puts on its timbre numbers.

## Order of the original tables
The three original tables per side are assigned to a, b and c in the order they sit in the module's memory. The original
259e may have numbered them differently. If you know the original order, say so and it can be changed.

## Knobs stop a little short of full scale when swept upwards
Buchla's 31.2 keeps a small dead band on each knob so that noise and direction reversals do not jitter the parameter. A side
effect is that a knob swept upwards reads about 0.7 % below its true position. Unchanged because changing it changes the
knob feel.

## All 30 presets live in one flash block
Every SAVE rewrites the entire preset bank. A power loss during the save window loses all 30 presets. Buchla's original
design, unchanged. Keep a BACKUP of your bank. (The stored mode choice, the calibration record and the table map do not use this mechanism.)

## Card BACKUP / RESTORE waits
The card transfer routines still wait for the bus with no time limit, with the audio engine paused for the duration, as in
31.2. The hardware watchdog remains disabled, as in 31.2.

## Remote LED turns on by itself
After power-up or a preset recall, the first knob or button edit turns Remote Enable on if no preset manager has started
polling. Buchla's original behaviour, unchanged.

## Holding Remote saves to preset 0
Holding the Remote button for about 0.4 s (when no preset manager is polling) saves the current settings into preset slot 0
and re-initialises the bus interface. Buchla's original behaviour, unchanged. When a preset manager is polling, the same hold
sends the version announcement instead.

## Attenuverter offset
Some owners report that turning a CV attenuverter with nothing patched adds a small offset. This release does not change
the stock power-up calibration.

## Version information
The module reports **31.2C9**. The firmware-card image header still reads 31.2 (cosmetic).

## Release candidate
Tested on one module and verified in an emulator; see the [release notes](RELEASE-NOTES.md#test-status) for what was and was not run on hardware.
