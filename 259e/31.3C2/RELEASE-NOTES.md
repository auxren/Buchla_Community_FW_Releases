# 259e Twisted Waveform Generator — Community firmware 31.3C2 (release candidate 2)

> **Read this before installing.** Any 31.3 firmware, Buchla's own included, converts the presets the first time it starts.
> If you later load an older 31.2 firmware (Buchla's 31.2, or community 31.2C1 to 31.2C9.1), **that older firmware erases all 30
> presets and the factory calibration.** The only safe way back is [31.2C10](../31.2C10/RELEASE-NOTES.md) or [31.2C11](../31.2C11/RELEASE-NOTES.md). Take a BACKUP of your
> presets first.

**Based on:** Buchla 259E firmware **31.3** (`259E_313.hex`, 8/6/2026, sha256
`a9e29bb9cbf73898d67b1f800dfe97b038b3cac3624cd751da02432d6e6034e7`). Everything not listed under [Fixed bugs](FIXED-BUGS.md) is
Buchla's 31.3, including its tuning and aliasing improvements. The version this build reports (the panel's version announcement on
the bus) is **31.3C2**.

**Status: release candidate, tested on hardware on one module.** Loaded on one 259e on 2026-12-26. See [Test status](#test-status)
for what was and was not checked. It has not had an independent review.

## Files
| file | what | sha256 |
|---|---|---|
| `259Ev313_31.3C2.hex` | firmware image (Intel HEX) | `9553ba7f68c15be2e5242e9895114bbbb8f4b9d2802f7f554667f8a59944f347` |
| `259Ev313_31.3C2.card.bin` | the same image as a 64 KB firmware-card image | `0a2d15a077895654e3c69cacc07ef1989498fcf070256f435c394383fd22675e` |

A card stand-in that checks what it serves should report 64 376 bytes with CRC-32 `1f26d498`. The card image's header shows version
31.3; that is cosmetic.

## What changed relative to 31.3C1
**MIDI from a 225e works.** 31.3C1 ignored it. Nothing else changed. If you use a 225e to play the 259e, install this build.

## What changed relative to Buchla's 31.3
Details in [FIXED-BUGS.md](FIXED-BUGS.md).

- **Quick button taps register.** Very short taps are no longer missed.
- **No frozen panel when the preset manager disappears.** The module gives up after about a second and carries on.
- **Damaged bus messages can no longer scramble presets.** Cut-short messages are discarded, and preset commands with slot numbers
  outside the 30 presets are ignored.
- **Cleaner knob handling.** A knob movement can no longer leave a half-updated value behind.
- **Original wavetables on A, B and C.** Hold TIMBRE at power-up for Original, SHAPE for Twisted. The choice is remembered.
- **Two custom wavetable slots**, loaded over the bus. Any factory or custom table can be put on positions 2 to 5 of either side.
- **Stored calibration for the two pitch inputs**, written over the bus. With none stored, pitch is exactly Buchla's 31.3.

## Not in this build
- **The timbre scan mode of 31.2C9 to 31.2C11.** Use 31.2C11 if you want it.
- The wider WARP range of the experimental 31.2C9.1.

## Test status
Checked on one 259e on 2026-12-26 with this build:

| check | result |
|---|---|
| Loading over 31.3C1 | clean, first try |
| Presets, custom wavetable and its assignment | unchanged by the update |
| MIDI notes and pitch bend in the 225e's message format | played, at the same pitch as in the format that already worked (within 0.2 cent) |
| Fine-tune message at its default value | leaves the pitch unchanged |
| Preset recall after MIDI | brings the preset's own pitch back |

**Not checked with a real 225e yet.** The messages were sent by another device in the 225e's format. Reports are welcome.

Everything else is identical to 31.3C1, whose checks (preset conversion, pitch, Twisted / Original, custom wavetables, button taps) are listed in its
[release notes](../31.3C1/RELEASE-NOTES.md#test-status).

**Not checked on a module:** the version announcement of this build; a stored pitch calibration on 31.3; the preset manager disappearing while the module is sending;
damaged bus messages and out-of-range preset commands; a power loss during a flash write; going back to 31.2C10 from community 31.3C1 or 31.3C2
(it was checked coming from Buchla's 31.3); loading with Buchla's own USB Firmware Card (a stand-in for the card was used).
These were checked in the lab only.

## Installing and going back
See [INSTALL.md](INSTALL.md) and [KNOWN-ISSUES.md](KNOWN-ISSUES.md).
