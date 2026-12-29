# Installing 259e 31.2C10

> **Recovery only.** This is the hardware-tested way back from 31.3. It ignores MIDI from a 225e. [31.2C11](../31.2C11/RELEASE-NOTES.md) includes the MIDI fix and still awaits a hardware test.

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.2C11](../31.2C11/RELEASE-NOTES.md).

**Before you start:** take a BACKUP of your presets.

**Never program the module's chip directly with a debug adapter** (a Silicon Labs USB Debug Adapter with SiUtil or the
Flash Programming Utility, an Atmel/Microchip JTAG tool, or any other JTAG/C2 programmer). Buchla locks the module's flash at the
factory; those tools can only get past the lock by erasing the whole chip, which destroys the module's bootloader, its factory
tables and calibration, and its presets. The files here are meant only for the USB Firmware Card route or a device that stands in
for the card, as described below.

## With Buchla's USB Firmware Card
1. Power off the 200e system. Connect the USB Firmware Card to your computer.
2. In Buchla's firmware utility, load `259Ev312_31.2C10.hex` onto the card. Keep the file name: the utility reads the module and version from
   it. Wait for the card's LED to finish.
3. Put the card in the 200e card slot.
4. Power on the system **while holding the 259e's Remote Enable button**. Keep holding until the module's LEDs change.
5. Wait one to two minutes, then power-cycle the system without holding anything.
6. Check that the module announces **31.2C10**: with a preset manager polling, hold Remote for half a second.

This firmware was tested with a device that stands in for the card, not with Buchla's own card.

## With a device that stands in for the card
`259Ev312_31.2C10.card.bin` is the same image laid out as a 64 KB firmware-card image. A stand-in that checks what it serves should report
62 073 bytes with CRC-32 `30345da8`. Then follow steps 4 to 6. A Xenomorpher with firmware-card mode can serve it.

## Verify your download
`shasum -a 256 -c SHA256SUMS`

## The timbre scan gesture and the Original tables
Both are as in 31.2C9: see its [INSTALL.md](../31.2C9/INSTALL.md).

## Going back
Start the module with 31.2C10 once. After that you can load [31.2C9](../31.2C9/INSTALL.md) or an older 31.2 firmware the same way. Take a BACKUP first.
If the module then runs any 31.3 firmware again, come back through 31.2C10 again.
