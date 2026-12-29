# Installing 281e 30.6C4

> **Use the distributed card image for the tested record order.** Repacking the HEX can lose interruption protection. Verify both processors separately. The factory utility route remains untested.

**Before you start:**
- Read the version your module announces (see [Reading the version](#reading-the-version)). Install only on a 281e that reports
  **30.6C3**, **30.6C1**, **30.6** or **30.2** (or this build). **Do not install on a 281h** (Buchla's 30.6b builds) or on a module
  that reports anything else.
- Keep Buchla's own 281E firmware and the community builds [30.6C3](../30.6C3/INSTALL.md) and [30.6C1](../30.6C1/INSTALL.md) on hand
  so you can go back (see [Going back](#going-back), and read its caveat about shaped presets before you need it).
- Loading does not change the presets, but take a BACKUP of both processors if you want a copy. After a power-up the 281e answers
  BACKUP only with Remote enabled.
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

**Let go of the quadrature button once the load has started.** Do not keep holding it until the load ends: if the button is still
held when the new firmware starts, it saves the panel over the current preset.

## With a device that stands in for the card (the route this image has been loaded by)
`281Ev306_30.6C4.card.bin` is the image laid out as a 64 KB firmware-card image. A card stand-in that checks what it serves should
report 33 516 bytes with CRC-32 `d5fe5673`. A Xenomorpher with firmware-card mode can serve it; see the Xenomorphicle project.
1. Power off the 200e system and put the card image on the stand-in following its own instructions. The stand-in must be running
   and serving before the 281e powers up.
2. Power on the system **while holding the quadrature button of channels 1–2**, and let go once the load has started (a card
   stand-in that shows progress will show it).
3. Power-cycle the system normally and read the version of channels 1–2 (below). It must read **30.6C4**.
4. Make the card image available again if your stand-in turns it off after a load, then repeat steps 2 and 3 holding the
   **quadrature button of channels 3–4**, and read that processor's version.

## With Buchla's USB Firmware Card
`281Ev306_30.6C4.hex` can be given to Buchla's firmware utility: load it onto the card, put the card in the 200e card slot, then
follow steps 2 to 4 above (power on holding one pair's quadrature button and let go once the load has started, power-cycle, check
the version; then the other pair). **This route has not been tried with this image.**

## Reading the version
With a preset manager running on the bus, hold a pair's quadrature button for about 2 seconds: that processor announces its version,
and the preset manager (or another device that listens on the bus) shows it.

**Read versions only with the preset manager running.** Until a preset manager has polled the module since power-up, a hold of the
quadrature button of about a third of a second saves the panel into the current preset instead, as in Buchla's 30.6.

## If the version is blank, or the lights alternate, load that processor again
After each load, check that processor:
- **It announces 30.6C4 and plays normally:** the load is complete.
- **Its version is blank, garbled or still the old one,** or it does not answer at all: the load did not complete.
- **Its eight lights alternate in two groups of four** (every other light, then the other four, about four times a second) and it
  plays nothing: the power-up self-check found the firmware incomplete or damaged and refuses to run it.
- **It shows neither normal behaviour nor that pattern** (for example dark and silent): the load stopped right at its start.

In every case but the first, **load that processor again** (the other one does not need it). Loading again is always safe: the
loader is never overwritten, the module can always be loaded again the same way (a refusing processor included), and the presets are
not touched. If a second load of the same processor still refuses, go back to 30.6C3.

## Verify your download
Compare the files with `SHA256SUMS`:
`shasum -a 256 -c SHA256SUMS`

## Going back
Load the older firmware the same way, once per processor (power on holding each pair's quadrature button, let go once the load has
started), and check both versions afterwards. The older images do not have the self-check or the new card order, so a blank, garbled
or old version is the only sign of an incomplete load: read the version after each load.
- **30.6C3:** [the community build](../30.6C3/INSTALL.md), with the curve shapes and without this release's bus and load changes. Its
  presets are the same as 30.6C4's: nothing to do first. A card stand-in should report 31 684 bytes with CRC-32 `ba8a3430`.
- **30.6C1:** [the community build](../30.6C1/INSTALL.md), with the five fixes and no curve shapes. Read the caveat below first.
- **Buchla 30.6:** `281E_306.hex`, from Buchla's download page at buchla.com (download `281E_306.hex.zip`, dated 2025-06-02). Read
  the caveat below first.
- **Buchla 30.2,** if your module came with 30.2 and you want it back: `281Ev302.hex` (download `281Ev302.hex_.zip`). Buchla also
  publishes a second 30.2 build, `281Ev302_is_h.hex`; both announce 30.2. Use the plain one unless you know your module ran the
  `is_h` build. Read the caveat below first.

### Rollback caveat: set shapes back to LIN first
30.6C3 and 30.6C4 store the curve shapes the same way. 30.6C1 and Buchla's firmware do not know about curve shapes. If they load a
preset that was saved with a generator on **LOG or EXP**, they misread that generator's mode: **its mode light stays dark, it no
longer cycles or sustains** (a trigger fires one envelope and that is all), and its mode button has to be pressed about 240 times
before it comes round to a normal mode again.

**Recommended path (to 30.6C1 or Buchla's firmware):**
1. While still on 30.6C4, take a BACKUP if you want to keep the shaped versions of your presets. Restore such a backup only into
   30.6C3 or 30.6C4.
2. For every preset that has a shaped generator: recall it, hold the mode button to step that generator back to **LIN** (steady
   light), and SAVE the preset again.
3. Then load the older firmware.

**If you have already gone back with shaped presets:** load 30.6C4 (or 30.6C3) again, set the affected generators to LIN, SAVE those
presets, then go back. Fixing them on the older firmware also works, but it means about 240 mode-button presses per affected
generator before the SAVE.

Presets saved with every generator on LIN are in the same format as 30.6C1, 30.6 and 30.2 and load unchanged there.

## Not for the 281h
Buchla's 281h images (version 30.6b) are laid out differently, and none of these changes applies to them. Do not load this card on
a 281h or on any module that reports 30.6b.
