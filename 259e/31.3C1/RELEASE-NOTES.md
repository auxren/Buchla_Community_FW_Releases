# 259e Twisted Waveform Generator — Community firmware 31.3C1 (release candidate 1)

> **Archived 2026-12-29. Do not install from these historical instructions.** Ignores MIDI from the 225e. See [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **Read this before installing.** Any 31.3 firmware, Buchla's own included, converts the presets the first time it starts.
> If you later load an older 31.2 firmware (Buchla's 31.2, or community 31.2C1 to 31.2C9.1), **that older firmware erases all 30
> presets and the factory calibration.** The only safe way back is [31.2C10](../31.2C10/RELEASE-NOTES.md). Take a BACKUP of your
> presets first.

**Based on:** Buchla 259E firmware **31.3** (`259E_313.hex`, 8/6/2026, sha256
`a9e29bb9cbf73898d67b1f800dfe97b038b3cac3624cd751da02432d6e6034e7`). Everything not listed under [Fixed bugs](FIXED-BUGS.md) is
Buchla's 31.3, including its tuning and aliasing improvements. The version this build reports (the panel's version announcement on
the bus) is **31.3C1**.

**Status: release candidate, tested on hardware on one module.** Loaded on one 259e on 2026-12-25. See [Test status](#test-status)
for what was and was not checked. It has not had an independent review.

## Files
| file | what | sha256 |
|---|---|---|
| `259Ev313_31.3C1.hex` | firmware image (Intel HEX) | `f5fefd0f94f5033f5f8288d34e808ca5f3c1af183384ce308e57862fd2cea62c` |
| `259Ev313_31.3C1.card.bin` | the same image as a 64 KB firmware-card image | `2956921e8857a7f54d5844177bbb6c5e40136b4ad36de6e2c92fb8ea09923a8c` |

A card stand-in that checks what it serves should report 64 376 bytes with CRC-32 `db6e0909`. The card image's header shows version
31.3; that is cosmetic.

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
- **The timbre scan mode of 31.2C9 and 31.2C10.** Stay on 31.2C10 if you use it.
- The wider WARP range of the experimental 31.2C9.1.

## Test status
Checked on one 259e on 2026-12-25. Items marked * were checked on a development build that is identical apart from the version text.

| check | result |
|---|---|
| Loading | clean, first try |
| Preset conversion * | all 30 presets converted as expected, and unchanged by the later update to 31.3C1 |
| Pitch against Buchla's 31.3 * | three presets, within 0.2 cent |
| Twisted / Original at power-up, and remembered * | works |
| Custom wavetable: upload, store, assign, keep over a power cycle * | works; still in place after the update to 31.3C1 |
| Quick taps on the buttons | the owner reports that all of them register |
| Reported version | 31.3C1 |

**Not checked on a module:** a stored pitch calibration on 31.3; the preset manager disappearing while the module is sending;
damaged bus messages and out-of-range preset commands; a power loss during a flash write; going back to 31.2C10 from 31.3C1 itself
(it was checked coming from Buchla's 31.3); loading with Buchla's own USB Firmware Card (a stand-in for the card was used).
These were checked in the lab only.

## Installing and going back
See [INSTALL.md](INSTALL.md) and [KNOWN-ISSUES.md](KNOWN-ISSUES.md).
