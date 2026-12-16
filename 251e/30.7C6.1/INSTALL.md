# Installing 251e 30.7C6.1 (experimental)

**Before you start:** take a BACKUP of your presets (take the 251e out of Remote Enable first, see
[the 30.7C6 known issues](../30.7C6/KNOWN-ISSUES.md)) and keep Buchla's own 251E 30.7 (from buchla.com) and the community build
[30.7C6](../30.7C6/INSTALL.md) on hand so you can go back. The update programs the flash page that holds the first byte of the
preset bank (as Buchla's own update and 30.7C6 do), so **do not count on your presets surviving it: back them up first.** This is an
experimental build that has been loaded on one module so far; flash it only on a module you can afford to reflash. Do not flash while the
200e system is under power if your tool warns you not to.

**Never program the module's chip directly with a debug adapter** (a Silicon Labs USB Debug Adapter with SiUtil or the
Flash Programming Utility, an Atmel/Microchip JTAG tool, or any other JTAG/C2 programmer). Buchla locks the module's flash at the
factory; those tools can only get past the lock by erasing the whole chip, which destroys the module's bootloader, its factory
tables and calibration, and its presets. The files here are meant only for the firmware-card route or a device that stands in
for the card, as described below.

## With a device that stands in for the card (the route 30.7C6 was loaded by)
`251Ev307_30.7C6.1.card.bin` is the image laid out as a 224 KB firmware-card image of the larger layout used by the 200e's 32-bit
modules. It needs a card stand-in that supports that larger card (three-byte addressing), for example a Xenomorpher serving it as its
firmware card; the 64 KB stand-ins used for the 8-bit modules cannot serve it.
1. Power off the 200e system and put the card image on the stand-in following its own instructions.
2. Power on the system **while holding the 251e's Remote Enable button**; keep holding until the module's LEDs change and the
   loader has finished reading the card (with a Xenomorpher, until its bus counters stop moving).
3. Wait for the module to program itself, then power-cycle the system normally.
4. Check the module announces **30.7C6** (hold Remote Enable for about a second; with a preset manager attached the version appears
   on the bus). It will say 30.7C6, the same as the build it is based on. To confirm you loaded this one, compare the sha256 of the
   file with `SHA256SUMS`, or try the chord: hold all four DISP/EDIT buttons for 2 seconds and the displays show "1" or "0". A card
   stand-in that checks what it serves should report 155 984 bytes with CRC-32 `22809759` for the card image.

While loading, keep other development modules that read the firmware card off the bus, and keep Remote Enable held throughout.

## With Buchla's USB Firmware Card
`251Ev307_30.7C6.1.hex` can be given to Buchla's firmware utility like the earlier releases: load it onto the card, put the card in the
200e card slot, power on holding Remote Enable, wait one to two minutes, power-cycle. **This route has not been tried with this
image.** The image programs two flash pages more than 30.7C6 does, and whether Buchla's firmware utility puts the extra pages on the
USB card has not been checked. The module's own loader programmed the extra calibration page of 30.7C6 when the card image was served
from a stand-in.

## Verify your download
Compare the files with `SHA256SUMS`:
`shasum -a 256 -c SHA256SUMS`

## The saved setting
The first-stage choice (0-49 or 1-50) is kept in one flash page that is not part of the update. A fresh module, or a module that
has never used the chord, shows 0-49. Loading this build or going back to 30.7C6 should not erase that page, but that has not been
tried on a module: if a load resets your choice, please report it. Any later firmware load, including one that is not from this
folder, may reset the setting to 0-49. If the choice does not survive a power cycle, report it. If the "1" / "0" confirmation
blinks instead of staying steady, the choice could not be saved: it applies until the next power-off. Please report that too.

## Going back
- To the community build [30.7C6](../30.7C6/INSTALL.md): load its image the same way. 30.7C6 ignores the saved setting,
  and presets and any stored calibration record are as they were.
- To Buchla's own 30.7: load its `.hex` the same way (on the card, power on holding Remote Enable). Take a BACKUP of your presets
  first, as you would before any firmware change.
Check the version the module announces afterwards.
