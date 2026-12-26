# 259e Twisted Waveform Generator — Community firmware 31.2C11 (release candidate 11)

**MIDI from a 225e works again.** 31.2C9, 31.2C9.1 and 31.2C10 ignored it. This build is 31.2C10 with that one fix.

**Based on:** Buchla 259E firmware **31.2** (`259E_312.hex`, 11/26/2024, sha256
`556a839b2b0216bbf4e23ba596b0b7a92c202e702438018cf7c39adf5b20c096`), through the community build
[31.2C10](../31.2C10/RELEASE-NOTES.md), whose behaviour it keeps. The version this build reports (the panel's version announcement on
the bus) is **31.2C11**.

**Status: release candidate, checked in the lab, not yet run on hardware.** The same fix was tried on one 259e as part of
[31.3C2](../31.3C2/RELEASE-NOTES.md). It has not had an independent review.

## Files
| file | what | sha256 |
|---|---|---|
| `259Ev312_31.2C11.hex` | firmware image (Intel HEX) | `8a8bd1aa82009e1c0c27b89632adda6d60f06fefaba8a2a94b0be60eec4944f6` |
| `259Ev312_31.2C11.card.bin` | the same image as a 64 KB firmware-card image | `42ff8d4258d7d42de50241dae79ff1924f179e39879ddfbdb9cc95b8089f01e2` |

A card stand-in that checks what it serves should report 62 073 bytes with CRC-32 `1f97d646`.

## Which 259e build to use
- **On 31.2 with a 225e:** this one.
- **On 31.3:** [31.3C2](../31.3C2/RELEASE-NOTES.md). It has the same fix, but no timbre scan mode.
- **Coming back from any 31.3 firmware:** this build has the same protection as 31.2C10, so presets and factory calibration are kept. Only 31.2C10 has made
  that trip on a module.

## What changed relative to 31.2C10
Notes, pitch bend and fine tune sent by a 225e over the bus are played again. Details in [FIXED-BUGS.md](FIXED-BUGS.md).

## Test status
Checked in the lab: MIDI in the 225e's format is played, cut-short messages are still discarded, and preset commands behave as in 31.2C10. Not
checked with a real 225e.

## Installing and going back
See [INSTALL.md](INSTALL.md) and [KNOWN-ISSUES.md](KNOWN-ISSUES.md).
