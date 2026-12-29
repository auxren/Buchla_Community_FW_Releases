# Known issues and behaviour that is unchanged from Buchla's 31.2

> **Archived 2026-12-29. Do not install from these historical instructions.** After any 31.3, loading this directly erases all 30 presets and factory calibration. Use [31.2C10](../31.2C10/RELEASE-NOTES.md) or [31.2C11](../31.2C11/RELEASE-NOTES.md) first. See [31.3C2](../31.3C2/RELEASE-NOTES.md).

## The Original-table mode has been run on one module only
The power-up selection and the Original-table mode are new in 31.2C2 and have been flashed and checked on one 259e
(2026-10-20). Reports from other modules are welcome, in particular what the timbre LEDs show for a, b and c in Original
mode. If a module misbehaves, powering up without TIMBRE gives the Twisted behaviour of 31.2C1, and Buchla's 31.2 can be
reflashed.

## The choice is not remembered
Original mode has to be selected at every power-up by holding TIMBRE. A stored choice is planned for a later release; it
needs a flash write that has not been tested yet.

## Order of the original tables
The three original tables per side are assigned to a, b and c in the order they sit in the module's memory. The original
259e may have numbered them differently. If you know the original order, say so and it can be changed.

## Knobs stop a little short of full scale when swept upwards
Buchla's 31.2 keeps a small dead band on each knob so that noise and direction reversals do not jitter the parameter. A side
effect is that a knob swept upwards reads about 0.7 % below its true position. Unchanged because changing it changes the
knob feel.

## All 30 presets live in one flash block
Every SAVE rewrites the entire preset bank. A power loss during the save window loses all 30 presets. Buchla's original
design, unchanged. Keep a BACKUP of your bank.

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
calibration.

## Version information
The module reports **31.2C2**. The firmware-card image header still reads 31.2 (cosmetic).

## Release candidate
Items listed as still open in the [release notes](RELEASE-NOTES.md) (card RESTORE, SAVE / RECALL across a power cycle, long
soak) are still to be completed.
