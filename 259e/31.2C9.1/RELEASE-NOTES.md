# 259e Twisted Waveform Generator: community firmware 31.2C9.1 (experimental, unlisted)

> **Archived 2026-12-29. Do not install from these historical instructions.** After any 31.3, loading this directly erases all 30 presets and factory calibration. Use [31.2C10](../31.2C10/RELEASE-NOTES.md) or [31.2C11](../31.2C11/RELEASE-NOTES.md) first. This build also ignores MIDI from a 225e. See [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.2C11](../31.2C11/RELEASE-NOTES.md), which does not have the wider WARP range.

> **Do not load this build on a module that has run any 31.3 firmware** (Buchla's 31.3 or community 31.3C1). It would erase all 30 presets and
> the factory calibration. Load [31.2C10](../31.2C10/RELEASE-NOTES.md) first.

**Status: experimental, unlisted. Not yet loaded on a module.**

This build is shared by direct link only. It is not listed in the README or the release catalog, and it is not a stable
release.

**Based on:** the community build [31.2C9](../31.2C9/RELEASE-NOTES.md), unchanged except for the WARP range (below).
Everything else is exactly 31.2C9: sound, timbres, MORPH, the timbre scan mode, presets, custom tables, calibration and the
bus fixes.

## The change: WARP reaches the whole transfer table from the knob or the CV alone
WARP sets how wide a window of the transfer table the waveshaper scans, centred on the middle of the table. On 31.2C9 (and
Buchla's 31.2) the knob alone stops at about 60 % of the table, and so does +10 V on the warp CV input alone. Only the knob and
the CV together reach the whole table.

On 31.2C9.1 each reaches the whole table by itself:

| | 31.2C9 | 31.2C9.1 |
|---|---|---|
| WARP at 0, no CV | about 20 % of the table (entries 819 to 1229 of 2048) | same |
| WARP fully up, no CV | about 60 % (entries 410 to 1638) | the whole table |
| WARP at 0, +10 V into warp CV, attenuverter fully clockwise | about 60 % | the whole table |
| WARP plus CV past full | the whole table | the whole table (it stops there) |

- **The minimum is unchanged:** WARP at 0 still scans the same small window, as on 31.2C9.
- **WARP is about twice as sensitive.** The sound 31.2C9 gave at full knob now comes at about 12 o'clock, so presets saved
  with WARP above 0 sound brighter on this build. Presets themselves are not changed.
- **Knob plus CV stops at full.** Turning the knob up with CV applied, or adding CV with the knob up, holds the scan at the
  whole table. It does not wrap around to a small window.
- **Negative CV**, or the attenuverter turned counter-clockwise, pulls WARP down twice as fast as before.
- **Modulation into WARP** from the modulation oscillator is unchanged, except as noted in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

## It reports 31.2C9
The module announces itself as **31.2C9** (the version field has room for seven characters). Over the bus it cannot be told apart
from 31.2C9, so keep a note of which one you loaded.

## Files
| file | what | sha256 |
|---|---|---|
| `259Ev312_31.2C9.1.hex` | firmware image (Intel HEX) | `7f8cf61bfaaaa89d42564ac35ab96385396a2408815cf4876aeb20332f628c0e` |
| `259Ev312_31.2C9.1.card.bin` | the same image as a 64 KB firmware-card image | `55783c7cf3c86bb90ead5316afc0563be186aa24ac8745fb779100bb14d45e51` |

A card stand-in that checks what it serves should see the card image serve 61 827 bytes with CRC-32 `cdf6bd78`. As with 31.2C9,
the update programs only the program area `0x4000` to `0xBFFF`, so loading it does not write the preset bank, the calibration
page or the user-table area. Back up your presets anyway.

## Test status
Checked in an emulator running the module's own WARP code:
- WARP at 0 gives the same window as 31.2C9.
- The knob alone, and full CV alone, each reach the whole table.
- Knob plus CV holds at the whole table and never wraps.
- A sweep of the knob rises smoothly.
- Combinations of knob, CV, attenuverter and modulation give the expected width.

Independently reviewed. **Not yet loaded on a 259e.** Please report how it behaves on your module.

## Installing and going back
See [INSTALL.md](INSTALL.md). To go back, reflash [31.2C9](../31.2C9/INSTALL.md).
