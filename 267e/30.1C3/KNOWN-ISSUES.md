# Known issues — 267e 30.1C3

## New in 30.1C3
- **Only the Remote Enable LED twinkles.** The module's other panel indicator outputs appear to control the module's modes (what
  the two mode buttons switch), so they are deliberately left alone and show their real state, steady, during the twinkle. If some of
  them turn out to be plain LEDs, a later build can add them.
- **The twinkle's LED updates share a connection with the module's voltage converters.** The panel LED / mode outputs and the
  converters behind the module's inputs and outputs are reached over the same internal connection. The twinkle adds about 17 LED
  updates a second during the first 5 seconds, made between the module's other tasks, exactly where Buchla's own firmware makes its
  LED updates. This has not been tried on hardware: **please report any glitch, jump or dropout in the module's outputs during the
  first 5 seconds after power-up.**
- **The 5 seconds are counted from early in the module's start-up**, so the time the module takes to start comes out of them: the
  visible twinkle can be a little shorter than 5 seconds.
- **That it is the Remote Enable LED that blinks was worked out from the firmware**, without a schematic. Please report which LED
  you see blink.

## Do not install over 30.2
Some 267e modules carry firmware 30.2, which Buchla has not published and which we do not have. This build is based on 30.1 and
replaces whatever is on the module. If your module reports 30.2, keep it. The one module 30.1C1 was loaded on reported
30.2 beforehand; that firmware could not be read out first and is gone from that module.

## Checked on one module only (30.1C1)
30.1C1 was loaded and checked on one module, with a long soak not done. 30.1C2 and 30.1C3 have not been loaded on any module.

## The two mix pots at power-up and after a recall
These now follow the stored preset (see [FIXED-BUGS.md](FIXED-BUGS.md)). At power-up, and after any recall, the pot position on the
panel can differ from the mix in use until the pot is turned. This is how the module's other eight pots already behaved.

## Installing erases the presets
The update contains an empty preset bank, as Buchla's own does. Take a BACKUP first if the presets matter.

## Buttons
The buttons share one debounce state and a lockout of about a tenth of a second: a second button pressed shortly after the first can
be ignored. Unchanged.

## Timing runs about 9 % fast
The module's internal time base is about 9 % faster than nominal, so its button hold times are that much shorter than intended
(the 1.5 s hold is about 1.36 s). Unchanged. (The 5-second twinkle is timed with this taken into account.)

## Waits on the bus
Some bus transfers wait with no time limit and the hardware watchdog remains off, as in 30.1. A stuck bus can freeze the module until
power-cycle. The module's event queue can also silently drop events if the main program stalls. A bus frame arriving at the wrong
moment can corrupt a panel event that is being queued. Unchanged.

## Preset slots are not range-checked
A RECALL sent over the bus for a slot beyond the 30 the module has is still acted on and loads meaningless values. Unchanged (only the
Copy and Exchange commands are range-checked); preset managers do not send such slots.

## Copy / Exchange range check (from 30.1C2)
Only the slot numbers are checked. A Copy whose destination range overlaps its source inside the bank is still accepted, as in Buchla's firmware.
A frame that is damaged in a way that still looks like a valid in-range Copy or Exchange is still carried out. Turning **Remote off** when
you are not using bus preset functions remains the safest setting.

## Version information
The module reports **30.1C3**. The firmware-card image header still reads 30.1 (cosmetic). The module only announces its version
when a preset manager has polled the bus since power-up.

## Beta
This build is **emulator-verified only**: not yet run on a module and not yet independently reviewed. The twinkle, the range check
and the 30.1C1 changes are unconfirmed on hardware in this build until someone tries it.
