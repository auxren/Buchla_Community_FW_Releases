# Known issues — 226h 30.1C3

## New in 30.1C3
- **The twinkle's LED updates share a connection with the CV input converters.** The panel LEDs and the converters that read the CV
  inputs are reached over the same internal connection. The twinkle adds about 15 LED updates a second during the first 5 seconds,
  made between the module's other tasks, exactly where Buchla's own firmware makes its LED updates. This has not been tried on
  hardware: **please report any glitch, jump or dropout in the module's response to CV during the first 5 seconds after power-up.**
- **The power-up twinkle hides the panel's real state for about 5 seconds.** The module works normally underneath; only the LEDs
  are taken over. This also happens with a preset manager connected, and hides anything it recalls in the first 5 seconds.
- **The 5 seconds are counted from early in the module's start-up**, so the time the module takes to start comes out of them: the
  visible twinkle can be a little shorter than 5 seconds.
- **Which LED is which was worked out from the firmware**, without a schematic. The twinkle only ever shows combinations that Buchla's
  own firmware shows, so nothing is driven harder than stock drives it. Please report what you see.

## Wrong-direction steps on very fast flicks
The encoder's direction is worked out from where its two signals settle after a movement. On a very fast flick, or when the second
signal follows the first very closely, that can come out reversed. This was already so in 30.1 and is not changed. Contact bounce at
around 100 steps per second can swap some lost steps for some wrong-direction steps; at normal speed this does not happen.

## What was assumed about the encoder
The behaviour was worked out from the firmware alone; the encoder itself has not been measured. If your unit counts a different
number of steps per click than before, please go back to Buchla's 30.1 and report it.

## Buttons
The buttons share one debounce state and a long lockout: a second button pressed shortly after the first can be ignored. Unchanged.

## Waits on the bus
Some bus transfers wait with no time limit and the hardware watchdog remains off, as in 30.1. A stuck bus can freeze the module until
power-cycle. The module's event queue can also silently drop events if the main program stalls for more than about 30 ms. Unchanged.

## Copy / Exchange range check (from 30.1C2)
Only the slot numbers are checked. A Copy whose destination range overlaps its source inside the bank is still accepted, as in Buchla's firmware.
A frame that is damaged in a way that still looks like a valid in-range Copy or Exchange is still carried out. Turning **Remote off** when
you are not using bus preset functions remains the safest setting.

## Version information
The module reports **30.1C3**. The firmware-card image header still reads 30.1 (cosmetic).

## Beta
This build is **emulator-verified only**: not yet run on a module and not yet independently reviewed. The twinkle, the range check
and the 30.1C1 encoder fix are unconfirmed on hardware until someone tries them.
