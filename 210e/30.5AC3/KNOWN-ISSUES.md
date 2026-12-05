# Known issues and behaviour that is unchanged from Buchla's 30.5A

## Buttons: two presses close together
A second button pressed within about 11 ms of the first can erase the first press, and two button events inside the same pass of the
main program can overwrite each other. This is Buchla's original behaviour and is unchanged.

## Bus waits have no time limit
Some waits on the bus have no time limit, as in Buchla's 30.5A; a fault on the bus can still hang the module until a power cycle.

## Display must be watched
The display is now redrawn from the main program instead of while the module is listening to the encoders. We have not yet seen
this on a module: the displays should never glitch while an encoder is turned quickly during bus traffic. A glitch would be worth reporting.

## Encoders at their limits
Chatter or overshoot at a limit can still shift the encoder's count by one transition; after that, chatter at rest on the side away from the limit
can flash one step and come straight back (for example 0 to 4 and back to 0). The final value is correct. The top of the CV ladder is uneven, as in Buchla's firmware.
This behaviour was checked in an emulator only.

## Timing figures are calculated, not measured
The lost-step windows quoted for 30.5A (a few milliseconds blind in each update cycle) are derived from the code and the clock setup,
not measured on a module.

## Version information
The module reports **30.5AC3**. The firmware-card image header still reads 30.5A (cosmetic).

## Copy / Exchange range check (new in 30.5AC3)
Only the slot numbers are checked. A Copy whose destination range overlaps its source inside the bank is still accepted, as in Buchla's firmware.
A frame that is damaged in a way that still looks like a valid in-range Copy or Exchange is still carried out. Turning **Remote off** when
you are not using bus preset functions remains the safest setting.

## Release candidate
This build is **emulator-verified and independently reviewed, but not yet run on a module**. Neither the encoder-limit change nor the range check, and nothing described as
fixed in 30.5AC1, is confirmed on hardware until someone tries it.
