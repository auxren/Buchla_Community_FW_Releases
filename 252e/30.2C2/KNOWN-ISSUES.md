# Known issues and behaviour that is unchanged from Buchla's 30.2

## A very hard spin is thinned out, and can step the wrong way
The fix keeps the knobs working during a fast spin, but it still limits how many steps a knob can deliver: a spin faster than about
140 steps per second delivers roughly 140–215 steps per second rather than every step. With worn or noisy contacts, an extremely
fast flick can also produce an occasional step in the wrong direction. Normal turning is unaffected.

## Two knobs together
Two knobs turned at the same time still share one reader, so each loses some steps (fewer than before, but not none).

## Most buttons have no debounce
Fifteen of the 21 panel buttons act on every contact change. Because their actions toggle, a bounce can cancel a tap, and on the
hold buttons a bounce can trigger the short-press action early. Unchanged.

## Waits on the bus
Several bus transfers wait with no time limit, and the hardware watchdog remains off, as in 30.2. A stuck bus can freeze the module
until power-cycle. Long operations (preset SAVE, BACKUP) can drop panel events while they run.

## Version information
The module reports **30.2C2**. The firmware-card image header still reads 30.2 (cosmetic).

## Copy / Exchange range check (new in 30.2C2)
Only the slot numbers are checked. A Copy whose destination range overlaps its source inside the bank is still accepted, as in Buchla's firmware.
A frame that is damaged in a way that still looks like a valid in-range Copy or Exchange is still carried out. Turning **Remote off** when
you are not using bus preset functions remains the safest setting.

## Release candidate
This build is **emulator-verified and independently reviewed, but not yet run on a module**. The range check, and everything described as
fixed in 30.2C1, is unconfirmed on hardware until someone tries it.
