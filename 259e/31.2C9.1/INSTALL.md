# Installing 259e 31.2C9.1 (experimental)

> **Archived 2026-12-29. Do not install from these historical instructions.** After any 31.3, loading this directly erases all 30 presets and factory calibration. Use [31.2C10](../31.2C10/RELEASE-NOTES.md) or [31.2C11](../31.2C11/RELEASE-NOTES.md) first. This build also ignores MIDI from a 225e. See [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.2C11](../31.2C11/RELEASE-NOTES.md), which does not have the wider WARP range.

> **Do not load this build on a module that has run any 31.3 firmware** (Buchla's 31.3 or community 31.3C1). It would erase all 30 presets and
> the factory calibration. Load [31.2C10](../31.2C10/RELEASE-NOTES.md) first.

**Before you start:** take a BACKUP of your presets, and keep the community build [31.2C9](../31.2C9/INSTALL.md) and Buchla's
own 259E 31.2 (from buchla.com) on hand so you can go back. This is an experimental build that has not yet been loaded on a module:
flash it only on a module you can afford to reflash. Do not flash while the 200e system is under power if your tool warns you not to.

**Never program the module's chip directly with a debug adapter** (a Silicon Labs USB Debug Adapter with SiUtil or the
Flash Programming Utility, an Atmel/Microchip JTAG tool, or any other JTAG/C2 programmer). Buchla locks the module's flash at the
factory; those tools can only get past the lock by erasing the whole chip, which destroys the module's bootloader, its factory
tables and calibration, and its presets. The files here are meant only for the USB Firmware Card route or a device that stands in
for the card, as described below.

## With Buchla's USB Firmware Card (the standard route)
1. Power off the 200e system. Connect the USB Firmware Card to your computer.
2. In Buchla's firmware utility, load `259Ev312_31.2C9.1.hex` onto the card. Wait for the card LED to finish.
3. Put the card in the 200e card slot.
4. Power on the system **while holding the 259e's Remote Enable button**; keep holding until the module's LEDs change.
5. Wait one to two minutes for the module to program itself, then power-cycle the system normally.
6. The module announces **31.2C9** (this build keeps that version number; see [RELEASE-NOTES.md](RELEASE-NOTES.md)).
   Turn WARP from 0 to fully up with nothing patched: the timbre should keep changing all the way to the end of the knob's travel.

## With a device that stands in for the card
`259Ev312_31.2C9.1.card.bin` is the same image laid out as a 64 KB firmware-card image. A card stand-in that checks what it
serves should report 61 827 bytes with CRC-32 `cdf6bd78`. Write it to whatever stands in for the card, then follow steps 4 to 6
above. A Xenomorpher with firmware-card mode can serve it; see the Xenomorphicle project.

## Verify your download
Compare the files with `SHA256SUMS`:
`shasum -a 256 -c SHA256SUMS`

## Going back
Reflash [31.2C9](../31.2C9/INSTALL.md), or Buchla's own 259E 31.2, the same way. The update programs only `0x4000` to `0xBFFF` and
leaves the preset bank, the calibration page and the user-table area alone.
