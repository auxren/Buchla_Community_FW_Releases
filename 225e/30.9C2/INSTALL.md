# Installing 225e 30.9C2

> **Bench candidate only.** The supplied card is v1 (64 KB). Utility analysis indicates v2 for this processor. Physical compatibility of these routes has not been confirmed. Defer routine installation pending loader testing.

**Before you start:** take a BACKUP of your presets if your system has any, and keep Buchla's own 30.9 (`225E_309_MIDI.hex` from buchla.com) on hand so you can go back. Do not flash while the 200e system is under power if your tool warns you not to.

**Never program the module's chip directly with a debug adapter** (a Silicon Labs USB Debug Adapter with SiUtil or the
Flash Programming Utility, an Atmel/Microchip JTAG tool, or any other JTAG/C2 programmer). Buchla locks the module's flash at the
factory; those tools can only get past the lock by erasing the whole chip, which destroys the module's bootloader, its factory
tables and calibration, and its presets. The files here are meant only for the USB Firmware Card route or a device that stands in
for the card, as described below.

The 225e has a second processor with its own Buchla firmware file (225S); this release is for the 225E (MIDI) file only and does not touch the other.

## With Buchla's USB Firmware Card (the standard route)
1. Power off the 200e system. Connect the USB Firmware Card to your computer.
2. In Buchla's firmware utility, load `225Ev309_30.9C2.hex` onto the card. The file name keeps Buchla's pattern so the utility reads
   the module and version from it. Wait for the card LED to finish.
3. Put the card in the 200e card slot.
4. Power on the system **while holding the **DATA** button (per Buchla's flashing notes for the 225e)**; keep holding until the module's LEDs change.
5. Wait one to two minutes for the module to program itself, then power-cycle the system normally.
6. Check the module's version announcement on the bus reads **30.9C2**.

## With a device that stands in for the card
`225Ev309_30.9C2.card.bin` is the same image laid out as a 64 KB firmware-card image (the card's data starts at offset `0x50`).
Write it to whatever stands in for the card, then follow steps 4–6 above.

## Verify your download
Compare the files with `SHA256SUMS`:
`shasum -a 256 -c SHA256SUMS`

## Going back
To return to 30.9C1, load the files from the [30.9C1 folder](../30.9C1/INSTALL.md) the same way. To return to stock, reflash Buchla's own 30.9 the same way (load its `.hex` on the card and power on holding the same button).
This build writes only flash that Buchla's update also writes.
