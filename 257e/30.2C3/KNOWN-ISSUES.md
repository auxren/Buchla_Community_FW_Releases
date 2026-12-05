# Known issues — 257e 30.2C3

## New in 30.2C3
- **The power-up twinkle hides the panel's real state for about 5 seconds.** The module works normally underneath; only the LEDs
  are taken over. This also happens with a preset manager connected, and hides anything it recalls in the first 5 seconds.
- **The 5 seconds are counted from early in the module's start-up**, so the time the module takes to start comes out of them: the
  visible twinkle can be a little shorter than 5 seconds.
- **What each LED is was worked out from the firmware**, without a schematic. The twinkle only ever lights combinations that Buchla's
  own firmware lights, so whatever the wiring, nothing is driven harder than stock drives it; but which LEDs and dots you see light
  may differ from what we expect. Please report what you see.
- **A dot on a dot-matrix display may stay lit a little longer than in normal scanning** during the twinkle (the same dot can come up
  more than once in a row). Its brightness at any moment is the same as always.

## The fixes have not been exercised on hardware
30.2C1 loaded and ran on one module and reported its version; 30.2C2 and 30.2C3 have not been loaded. The 30.2C1 fixes, the
Copy/Exchange range check and the twinkle were checked in the lab only.

## Installing erases the presets
The update contains an empty preset bank, as Buchla's own does. Take a BACKUP first if the presets matter.

## A freeze after a bus SAVE has been seen, cause not established
On one occasion a 257e running Buchla's 30.2 froze after a SAVE sent to all modules over the bus. This build does not claim to fix
that: the likeliest cause is the unlimited bus waits described below, which are unchanged.

## Waits on the bus
Some bus transfers wait with no time limit and the hardware watchdog remains off, as in 30.2. A stuck bus can freeze the module until
power-cycle. The module also queues one event every thousandth of a second and handles one per pass of its main program, so a stall
of about 30 ms makes it drop events silently. Unchanged.

## Buttons
The buttons share one debounce state and a lockout of about a tenth of a second: a second button pressed shortly after the first can
be ignored. Unchanged.

## Pots at power-up
The module starts from its first preset, not from the panel; a pot takes effect once it has been turned. Unchanged.

## Remote Enable with no preset manager
With no preset manager having polled the bus since power-up, a short press of Remote Enable stores the current settings into the
first preset. Unchanged. The module also only announces its version (on a hold of about a second) once a preset manager has polled.

## Copy / Exchange range check (from 30.2C2)
Only the slot numbers are checked. A Copy whose destination range overlaps its source inside the bank is still accepted, as in Buchla's firmware.
A frame that is damaged in a way that still looks like a valid in-range Copy or Exchange is still carried out. Turning **Remote off** when
you are not using bus preset functions remains the safest setting.

## Version information
The module reports **30.2C3**. The firmware-card image header still reads 30.2 (cosmetic).

## Beta
This build is **emulator-verified only**: not yet run on a module and not yet independently reviewed.
