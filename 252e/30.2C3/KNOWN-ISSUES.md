# Known issues — 252e 30.2C3

## New in 30.2C3
- **A tap of Remote Enable no longer saves.** Deliberate: saving from the panel is now the 3-second hold.
- **The power-up twinkle hides the loaded preset's LEDs for about 5 seconds.** The preset is loaded and the module works normally
  underneath; only the LEDs are taken over. This also happens with a preset manager connected, and hides anything it recalls in the
  first 5 seconds.
- **Power-up always loads preset 1**, as in Buchla's 30.2; the module does not remember which preset was last used.
- **A save briefly stalls the module**, as every preset save in 30.2 does: a running rhythm can hiccup at that moment, and panel
  events during the save can be lost. The twinkle starts after the save.
- **After the 3-second save, the module still sends its version announcement on the bus**, as a 1-second hold does in 30.2.
- **Once the save has happened, turning the encoder while still holding Remote Enable edits the pattern number again.**
- **A save from a preset manager (bus STORE) does not twinkle.** Only panel saves do.
- **Remote Enable has no debounce** (unchanged from 30.2): a bouncy contact could end a hold early. Please report it if a hold ends
  by itself.

## Unchanged from 30.2C2 / Buchla's 30.2
- **A very hard spin is thinned out, and can step the wrong way.** A spin faster than about 140 steps per second delivers roughly
  140–215 steps per second; with worn contacts an extremely fast flick can produce an occasional step the wrong way.
- **Two knobs together** still share one reader, so each loses some steps.
- **Most buttons have no debounce.** Fifteen of the 21 panel buttons act on every contact change.
- **Waits on the bus.** Several bus transfers wait with no time limit and the hardware watchdog remains off: a stuck bus can freeze the
  module until power-cycle.
- **Copy / Exchange check.** Only slot numbers are checked; a damaged frame that still looks like a valid in-range command is carried out.

## Version information
The module reports **30.2C3**. The firmware-card image header still reads 30.2 (cosmetic).

## Beta
This build is **emulator-verified only**: not yet run on a module and not yet independently reviewed.
