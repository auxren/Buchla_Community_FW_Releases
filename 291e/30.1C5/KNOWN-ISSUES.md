# Known issues and behaviour that is unchanged from Buchla's 30.1

## Key responsiveness
Key presses can still wait a short time (up to a bit over half a millisecond, longer while the display is being updated) before they are read. This is
unchanged. Only hangs are fixed, not response time.

## Other waits are untouched
Only the waits listed under "Fixed bugs" are limited. Some other bus waits, and the hardware watchdog (still off), are as in Buchla's 30.1.

## Timing figures are approximate
The time limits follow from the instruction count and the module's clock setup, which was read from the code and not measured on a module.

## A full key buffer drops new keys
When the buffer is full, further key presses are lost until the module reads some. This replaces the old behaviour, where everything was lost at once.

## Version information
The module reports **30.1C5**. The firmware-card image header still reads 30.1 (cosmetic).

## Copy / Exchange range check (from 30.1C2)
Only the slot numbers are checked. A Copy whose destination range overlaps its source inside the bank is still accepted, as in Buchla's firmware.
A frame that is damaged in a way that still looks like a valid in-range Copy or Exchange is still carried out. Turning **Remote off** when
you are not using bus preset functions remains the safest setting.

## More processor time on CV updates (new in 30.1C5)
The faster CV updates use more of the processor than in 30.1: with still inputs about a fifth of it, and up to about a third while many
CVs are moving (30.1 used about an eighth). The display, keys and encoders kept working in the emulator and no problems were noticed on the tested module, but this has
not been checked over long use.

## DAC deadband (new in 30.1C5)
A CV that changes by only 1 DAC count (of 1024) is sent at the next full refresh, up to about 1.2 s later. Any larger change is sent at the next update.

## High-Q noise is not firmware
At maximum Q the filters can ring on the module's own noise floor and whistle at their centre frequency. This was checked on the tested
module and is the analogue circuit, not the firmware; backing Q off slightly removes it.

## Experimental
This build is **emulator-verified, not independently reviewed, and run on one module that was programmed over JTAG**. It has not been loaded
through the USB Firmware Card.
