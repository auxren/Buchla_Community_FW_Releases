# Known issues and behaviour that is unchanged from Buchla's 30.1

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

## Version information
The module reports **30.1C2**. The firmware-card image header still reads 30.1 (cosmetic).

## Copy / Exchange range check (new in 30.1C2)
Only the slot numbers are checked. A Copy whose destination range overlaps its source inside the bank is still accepted, as in Buchla's firmware.
A frame that is damaged in a way that still looks like a valid in-range Copy or Exchange is still carried out. Turning **Remote off** when
you are not using bus preset functions remains the safest setting.

## Release candidate
This build is **emulator-verified and independently reviewed, but not yet run on a module**. The range check, and everything described as
fixed in 30.1C1, is unconfirmed on hardware until someone tries it.
