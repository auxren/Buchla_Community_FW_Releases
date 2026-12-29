# Installing 281e 30.6C1

> **Archived 2026-12-29. Do not install from these historical instructions.** A held bus can freeze the module. This build also lacks the C4 load self-check. See [30.6C4](../30.6C4/RELEASE-NOTES.md).

**Before you start:**
- Read the version your module announces (see [Reading the version](#reading-the-version)). Install only on a 281e that reports
  **30.6** or **30.2** (or this build). **Do not install on a 281h** (Buchla's 30.6b builds) or on a module that reports anything else.
- Keep Buchla's own 281E firmware on hand so you can go back (see [Going back](#going-back)).
- Loading does not change the presets, but take a BACKUP if you want a copy. After a power-up the 281e answers BACKUP only with
  Remote enabled.
- This is a release candidate; flash it only on a module you can afford to reflash.

**Never program the module's chip directly with a debug adapter** (a Silicon Labs USB Debug Adapter with SiUtil or the
Flash Programming Utility, an Atmel/Microchip JTAG tool, or any other JTAG/C2 programmer). Buchla locks the module's flash at the
factory; those tools can only get past the lock by erasing the whole chip, which destroys the module's bootloader, its factory
tables and calibration, and its presets. The files here are meant only for the USB Firmware Card route or a device that stands in
for the card, as described below.

## A 281e is two processors: load twice
A 281e has two processors, one for each pair of channels (1–2 and 3–4). **Each load updates only one of them**: the one whose
pair's **quadrature button** (the button whose tap links the pair) you hold while the system powers up. The load button is that
quadrature button, **not Remote Enable**.

So load twice: once holding the quadrature button of channels 1–2, once holding the quadrature button of channels 3–4. Check each
processor's version straight after its own load.

## With a device that stands in for the card (the route this image has been loaded by)
`281Ev306_30.6C1.card.bin` is the image laid out as a 64 KB firmware-card image. A card stand-in that checks what it serves should
report 30 796 bytes with CRC-32 `f804a24a`. A Xenomorpher with firmware-card mode can serve it; see the Xenomorphicle project.
1. Power off the 200e system and put the card image on the stand-in following its own instructions. The stand-in must be running
   and serving before the 281e powers up.
2. Power on the system **while holding the quadrature button of channels 1–2**, and let go once the load has started (a card
   stand-in that shows progress will show it). Do not keep holding it until the load ends: if the button is still held when the
   new firmware starts, it saves the panel over the current preset.
3. Power-cycle the system normally and read the version of channels 1–2 (below). It must read **30.6C1**.
4. Make the card image available again if your stand-in turns it off after a load, then repeat steps 2 and 3 holding the
   **quadrature button of channels 3–4**, and read that processor's version.

## With Buchla's USB Firmware Card
`281Ev306_30.6C1.hex` can be given to Buchla's firmware utility: load it onto the card, put the card in the 200e card slot, then
follow steps 2 to 4 above (power on holding one pair's quadrature button, power-cycle, check the version; then the other pair).
**This route has not been tried with this image.**

## Reading the version
With a preset manager running on the bus, hold a pair's quadrature button for about 2 seconds: that processor announces its version,
and the preset manager (or another device that listens on the bus) shows it.

**Read versions only with the preset manager running.** Until a preset manager has polled the module since power-up, a hold of the
quadrature button of about a third of a second saves the panel into the current preset instead, as in Buchla's 30.6.

## If the version is blank or wrong, load that processor again
The module does not report a failed load. The loader can silently drop part of a load, and a partly loaded processor can look and
even behave almost normally. **If a processor's version is blank, garbled, or still the old one, the load did not complete: load that
processor again** (the other one does not need it). Loading again is always safe: the loader is never overwritten, the module can
always be loaded again the same way, and the presets are not touched.

## Verify your download
Compare the files with `SHA256SUMS`:
`shasum -a 256 -c SHA256SUMS`

## Going back
Load Buchla's own firmware the same way, once per processor (power on holding each pair's quadrature button), and check both
versions afterwards. The files are on Buchla's download page at buchla.com:
- **Buchla 30.6:** `281E_306.hex` (download `281E_306.hex.zip`, dated 2025-06-02).
- **Buchla 30.2,** if your module came with 30.2 and you want it back: `281Ev302.hex` (download `281Ev302.hex_.zip`). Buchla also
  publishes a second 30.2 build, `281Ev302_is_h.hex`; both announce 30.2. Use the plain one unless you know your module ran the
  `is_h` build.

Presets made on 30.6C1 are in the same format as 30.6 and 30.2 and load unchanged there.

## Not for the 281h
Buchla's 281h images (version 30.6b) are laid out differently, and none of these changes applies to them. Do not load this card on
a 281h or on any module that reports 30.6b.
