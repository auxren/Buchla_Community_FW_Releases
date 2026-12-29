# Installing 259e 31.3C1

> **Archived 2026-12-29. Do not install from these historical instructions.** Ignores MIDI from the 225e. See [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **Going back needs care.** After any 31.3 firmware, the only safe 31.2 firmware is [31.2C10](../31.2C10/RELEASE-NOTES.md). Download it now, so you
> have it if you want to return.

**Before you start:** take a BACKUP of your presets.

**Never program the module's chip directly with a debug adapter** (a Silicon Labs USB Debug Adapter with SiUtil or the
Flash Programming Utility, an Atmel/Microchip JTAG tool, or any other JTAG/C2 programmer). Buchla locks the module's flash at the
factory; those tools can only get past the lock by erasing the whole chip, which destroys the module's bootloader, its factory
tables and calibration, and its presets. The files here are meant only for the USB Firmware Card route or a device that stands in
for the card, as described below.

## With Buchla's USB Firmware Card
1. Power off the 200e system. Connect the USB Firmware Card to your computer.
2. In Buchla's firmware utility, load `259Ev313_31.3C1.hex` onto the card. Keep the file name: the utility reads the module and version from
   it. Wait for the card's LED to finish.
3. Put the card in the 200e card slot.
4. Power on the system **while holding the 259e's Remote Enable button**. Keep holding until the module's LEDs change.
5. Wait one to two minutes, then power-cycle the system without holding anything.
6. Check that the module announces **31.3C1**: with a preset manager polling, hold Remote for half a second.

This firmware was tested with a device that stands in for the card, not with Buchla's own card.

## With a device that stands in for the card
`259Ev313_31.3C1.card.bin` is the same image laid out as a 64 KB firmware-card image. A stand-in that checks what it serves should report
64 376 bytes with CRC-32 `db6e0909`. Then follow steps 4 to 6. A Xenomorpher with firmware-card mode can serve it.

## Verify your download
`shasum -a 256 -c SHA256SUMS`

## Going back
- **To any 31.2 firmware:** load [31.2C10](../31.2C10/INSTALL.md) **first** and start the module with it once. Never load Buchla's 31.2 or community
  31.2C1 to 31.2C9.1 directly after a 31.3 firmware: they erase all 30 presets and the factory calibration.
- **To Buchla's own 31.3:** load its hex file the same way. The presets need no conversion.
