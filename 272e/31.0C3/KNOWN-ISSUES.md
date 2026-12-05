# Known issues and behaviour that is unchanged from Buchla's 31.0b1

## Bus RECALL / SAVE / BACKUP / RESTORE need a "polling complete" message after power-up
This is Buchla's original behaviour and is **not** changed in 31.0C3. The 272e only acts on RECALL, SAVE, BACKUP and RESTORE
received over the 200e bus once it has received the *polling complete* frame (`04 00 22 14 FF`) since power-up.
- The Remote-enable frame only lights the Remote LED; it does not allow these commands.
- The Remote button cannot allow them either until a polling-complete frame has been received.
- Buchla's Wireless Preset Manager sends polling-complete about 2 s after **its own** power-up when its *poll on start* setting is on.
- On a bus without a preset manager, the bus master must send it. The Xenomorpher firmware from Xenomorphicle commit `48938129` does this
  automatically about 8 s after boot when it sees no preset manager.
Without it, RECALL frames are received and silently ignored, and the Remote LED can still look lit.

## Remote LED
If no polling-complete has been received since power-up, the Remote LED can relight itself shortly after being turned off with the
Remote button. This is the original design and is unchanged.

## Waits and the watchdog
31.0C2 and later limit the waits on the bus paths and in the card BACKUP / RESTORE routines (see [Fixed bugs](FIXED-BUGS.md) items 7 and 10).
The module's hardware watchdog remains disabled, as in 31.0b1, because a reset in the middle of a preset save could corrupt flash.

## Bus collisions still happen
31.0C2 and later make a collision harmless to the module's receiving side, but they do not prevent collisions: on one bench bus the module still met a
few collisions in a few minutes when another device sent at the same moment. A message that collides is lost; messages after it are read normally.
The module's bus-free detection (which could avoid some collisions) is left as in Buchla's firmware, because it could not be checked without a scope on a real bus.

## Copy / Exchange range check
Only the slot numbers are checked. A Copy whose destination range overlaps its source inside the bank is still accepted, as in Buchla's firmware.
A frame that is damaged in a way that still looks like a valid in-range Copy or Exchange is still carried out. Turning **Remote off** when you are not using
bus preset functions remains the safest setting.

## Panel responsiveness
The panel is much more responsive, but the module's processor is still mostly occupied by its fast panel-scanning routine, as in
31.0b1. That scanning was not redesigned in this release.

## Version information
The module reports **31.0C3** (key code 22 and the bus announcement). The firmware-card image header still reads 31.0 (cosmetic).

## Release candidate
This build is **emulator-verified and independently reviewed**. The collision fixes of 31.0C2 passed a short test on one module; the Copy/Exchange range check has
**not yet been run on a module**. Items listed under "Test status" in the [release notes](RELEASE-NOTES.md) are still to be completed.
