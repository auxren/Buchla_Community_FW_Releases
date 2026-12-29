# 259e Twisted Waveform Generator — Community firmware 31.2C10 (release candidate 10)

> **Recovery only.** This is the hardware-tested way back from 31.3. It ignores MIDI from a 225e. [31.2C11](../31.2C11/RELEASE-NOTES.md) includes the MIDI fix and still awaits a hardware test.

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.2C11](../31.2C11/RELEASE-NOTES.md).

**The safe way back from 31.3.** Load this build first if your 259e has run any 31.3 firmware and you want to return to 31.2.

**Based on:** Buchla 259E firmware **31.2** (`259E_312.hex`, 11/26/2024, sha256
`556a839b2b0216bbf4e23ba596b0b7a92c202e702438018cf7c39adf5b20c096`), through the community build
[31.2C9](../31.2C9/RELEASE-NOTES.md), whose behaviour it keeps. The version this build reports (the panel's version announcement on
the bus) is **31.2C10**.

**Status: release candidate, tested on hardware on one module.** Loaded on one 259e on 2026-12-25, before and after Buchla's 31.3. It
has not had an independent review.

## Files
| file | what | sha256 |
|---|---|---|
| `259Ev312_31.2C10.hex` | firmware image (Intel HEX) | `dea192738ac38d90ebe9fbff613b09ff4d786532d65d151193e4acd8e36c4b3c` |
| `259Ev312_31.2C10.card.bin` | the same image as a 64 KB firmware-card image | `714a86d116c4da7bd35d2fa04cfc0b0b1f207b32650702b00c8c0597a645f6d1` |

A card stand-in that checks what it serves should report 62 073 bytes with CRC-32 `30345da8`.

## Why this release
Buchla's 31.3 converts the presets the first time it starts, and marks the module as converted. Older 31.2 firmware takes that mark for a
blank module and rewrites all 30 presets and the factory calibration with defaults. That includes Buchla's 31.2 and community 31.2C1 to
31.2C9.1.

## What changed relative to 31.2C9
Details in [FIXED-BUGS.md](FIXED-BUGS.md).

- **The module accepts presets left by 31.3.** Nothing is erased.
- **31.3 presets are converted when you recall them.** A preset is stored in the 31.2 form the next time you save it.

Everything else is 31.2C9, including the timbre scan mode. The wider WARP range of the experimental 31.2C9.1 is not included.

## Test status
On one 259e on 2026-12-25, going from 31.2C9 to 31.2C10, to Buchla's 31.3, and back to 31.2C10:

| check | result |
|---|---|
| All three loads | clean, first try |
| 31.2C10 over 31.2C9 | presets and stored pitch calibration unchanged |
| 31.2C10 after Buchla's 31.3 | nothing erased, stored pitch calibration unchanged |
| Pitch of a steady preset | within 0.2 cent of 31.3 |
| Two modulated presets, recalled from the converted bank | about 4 cents from their original 31.2 pitch |

**Not checked on a module:** coming back from community 31.3C1 rather than Buchla's 31.3; the version announcement; reading the factory
calibration directly (the code that would erase it also rewrites the presets, and the presets were intact); loading with Buchla's own USB
Firmware Card (a stand-in for the card was used).

## Installing and going back
See [INSTALL.md](INSTALL.md) and [KNOWN-ISSUES.md](KNOWN-ISSUES.md).
