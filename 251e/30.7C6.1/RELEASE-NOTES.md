# 251e Quad Sequential Voltage Source: community firmware 30.7C6.1 (experimental, unlisted)

**Status: experimental, unlisted. Loaded on one 251e on 2026-12-16: the four-button chord switches the stage numbering as described**

This build is shared by direct link only. It is not listed in the README or the release catalog, and it is not a stable release.
It will be updated here after it has been tried on a real module.

**Based on:** the community build [30.7C6](../30.7C6/RELEASE-NOTES.md), unchanged except for one addition (below). Everything else,
sound, sequencing, tempo, pulses, knobs, presets, BACKUP / RESTORE, the calibration code and the bus fixes, is exactly 30.7C6.

## The addition: stage numbers 1-50, if you want them
The 251e counts its stages 0 to 49 on the panel. Some people prefer 1 to 50. This build lets you choose, from the panel, with
no other tool.

- **Default: 0-49**, exactly as on 30.7C6 and Buchla's own 30.7.
- **To switch:** hold **all four DISP/EDIT buttons down together for 2 seconds**. Hold them until all ten displays change.
  They then all show the new first stage number, **"1"** (stages now count 1-50) or **"0"** (back to 0-49), for 2 seconds. After
  that the panel is redrawn from the live values.
- **What changes:** only the numbers shown in the stage fields: the playing stage of each of the four sequencers, and the edit stage.
  The stages themselves, the presets, the bus messages and the sound are untouched; a preset saved with the setting on is the same
  preset as one saved with it off.
- **It is saved.** The choice is kept in flash and survives power cycles. A later firmware load may reset it to 0-49. If the
  "1" / "0" confirmation **blinks** instead of staying steady, the choice could not be saved: it applies only until the next
  power-off. Please report it if you see this.
- **Using the chord:** do it with COPY and CLEAR idle. Each DISP/EDIT press acts normally until the full 2 seconds have passed;
  when the chord completes, the panel goes back to the edit selection and mode it had before you pressed the four buttons, so
  the chord leaves no trace except the new numbering. If you let go early, it was just ordinary button presses and nothing is
  switched. Pressing and holding fewer than four buttons never switches.

## It reports 30.7C6
The module still announces **30.7C6**, the same as the build it is based on. To know which one you have:
- compare the sha256 of the file you loaded with `SHA256SUMS`; or
- try the chord: if the displays show "1" or "0" after the 2 second hold, you have 30.7C6.1.

## Files
| file | what | sha256 |
|---|---|---|
| `251Ev307_30.7C6.1.hex` | firmware image (Intel HEX) | `d6d36ff2e1117c2c51a18a8d53bda25e475d422142d0cb2ed5f3031a43a46aca` |
| `251Ev307_30.7C6.1.card.bin` | the same image as a 224 KB firmware-card image (the larger card layout of the 32-bit modules) | `de5baf24bf22444e5aa7bc6c782e9c4b93a80e3e8c61e3e4edf8e13ce2453b08` |

A card stand-in that checks what it serves: the card image serves 155 984 bytes with CRC-32 `22809759`.
This image programs two more flash pages than 30.7C6 (115 in all instead of 113). The page that holds the preset bank's first
byte is written, as with 30.7C6 and Buchla's own update, so take a BACKUP first. The page that holds a stored calibration
record is not written. The setting is kept in one more page, which the update does not write and which is written only when you
use the chord.

## What has and has not been tried
Nothing on a real module yet. Please report:
- that the module reports 30.7C6 after loading, and presets still RECALL and SAVE as usual;
- that the four-button hold switches the numbering and the "1" / "0" confirmation appears on all ten displays;
- that the choice is still there after a power cycle;
- that sequences keep playing, with no audible change, while you do the chord and when it saves.

## Installing and going back
See [INSTALL.md](INSTALL.md). Known limits are in [KNOWN-ISSUES.md](KNOWN-ISSUES.md). To go back, load [30.7C6](../30.7C6/INSTALL.md)
the same way.
