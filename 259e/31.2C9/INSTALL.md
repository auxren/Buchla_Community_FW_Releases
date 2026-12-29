# Installing 259e 31.2C9

> **Archived 2026-12-29. Do not install from these historical instructions.** After any 31.3, loading this directly erases all 30 presets and factory calibration. Use [31.2C10](../31.2C10/RELEASE-NOTES.md) or [31.2C11](../31.2C11/RELEASE-NOTES.md) first. This build also ignores MIDI from a 225e. See [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.2C11](../31.2C11/RELEASE-NOTES.md).

> **Do not load this build on a module that has run any 31.3 firmware** (Buchla's 31.3 or community 31.3C1). It would erase all 30 presets and
> the factory calibration. Load [31.2C10](../31.2C10/RELEASE-NOTES.md) first.

**Before you start:** take a BACKUP of your presets, and keep Buchla's own 259E 31.2 (from buchla.com) and the previous community build [31.2C3](../31.2C3/INSTALL.md) on hand so you can
go back. Do not flash while the 200e system is under power if your tool warns you not to.

**Never program the module's chip directly with a debug adapter** (a Silicon Labs USB Debug Adapter with SiUtil or the
Flash Programming Utility, an Atmel/Microchip JTAG tool, or any other JTAG/C2 programmer). Buchla locks the module's flash at the
factory; those tools can only get past the lock by erasing the whole chip, which destroys the module's bootloader, its factory
tables and calibration, and its presets. The files here are meant only for the USB Firmware Card route or a device that stands in
for the card, as described below.

## With Buchla's USB Firmware Card (the standard route)
1. Power off the 200e system. Connect the USB Firmware Card to your computer.
2. In Buchla's firmware utility, load `259Ev312_31.2C9.hex` onto the card. The file name keeps Buchla's pattern so the utility
   reads the module and version from it. Wait for the card LED to finish.
3. Put the card in the 200e card slot.
4. Power on the system **while holding the 259e's Remote Enable button**; keep holding until the module's LEDs change.
5. Wait one to two minutes for the module to program itself, then power-cycle the system normally.
6. Check the module announces **31.2C9** (with a preset manager polling, hold Remote for half a second).

## With a device that stands in for the card
`259Ev312_31.2C9.card.bin` is the same image laid out as a 64 KB firmware-card image (the card's data starts at offset `0x50`; unlike the 31.2C3 card, its hex lines are 32-byte records, which the module's loader accepts). A card stand-in that checks what it serves should
report 61 827 bytes with CRC-32 `f34ab7a7`. Write it to whatever stands in for the card, then follow steps 4–6 above. A Xenomorpher with firmware-card mode can serve it;
see the Xenomorphicle project.

## The timbre scan gesture
Hold **MOD TYPE and TIMBRE** together for about 3 seconds, after start-up, to enter or leave the timbre scan mode (see
[FIXED-BUGS.md](FIXED-BUGS.md)). Press the second button within about 0.4 s of the first. If the second button comes later, the
first button's own action happens instead: a MOD TYPE press that was not part of the gesture steps the modulation destination
by one when it is released; tap MOD TYPE until it is back where it was. Do not hold TIMBRE during power-up for this: that selects the
Original tables.

## Selecting the Original tables
Power up **holding TIMBRE** until the LEDs come on, then release: Original, and remembered. Power up **holding SHAPE** the
same way: Twisted, and remembered. A normal power-up comes back in the mode you last chose (Twisted until you choose). See
[FIXED-BUGS.md](FIXED-BUGS.md).

## Verify your download
Compare the files with `SHA256SUMS`:
`shasum -a 256 -c SHA256SUMS`

## Going back
Reflash [31.2C3](../31.2C3/INSTALL.md), 31.2C2 / 31.2C1, or Buchla's own 259E 31.2 the same way (load its `.hex` on the card and power
on holding Remote Enable). The update programs only `0x4000` to `0xBFFF` and leaves the preset bank, the calibration page and the
user-table area alone, but take a BACKUP of your presets first, as you would before any firmware change. Things this build may have
stored stay in flash and are ignored by earlier builds: the Twisted / Original choice and any calibration record (calibration page),
the custom-table map and user tables (`0xD400` and above). See [KNOWN-ISSUES.md](KNOWN-ISSUES.md#going-back-to-312c3-or-earlier) for one
case where going back to 31.2C3 matters.
