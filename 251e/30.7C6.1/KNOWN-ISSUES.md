# Known issues of 30.7C6.1

**Status: experimental. Loaded on one 251e on 2026-12-16 and the chord works; the items below are not all checked yet.** Everything in [the 30.7C6 known issues](../30.7C6/KNOWN-ISSUES.md) applies
unchanged. This page lists what is specific to the stage-number setting.

## Not yet tried on a real module
Loading this image, the four-button hold, the "1" / "0" confirmation, the saved setting after a power cycle, and what the setting
looks like on the panel have all been checked only away from the hardware. Expect surprises and please report them. If the setting
does not survive a power cycle, say so: the build has a second place it can keep it.

## What to expect on the panel
- **The module reports 30.7C6**, not 30.7C6.1. Check the sha256 of the file, or try the chord.
- **Hold all four DISP/EDIT buttons for the full 2 seconds.** Each press acts as usual until then; if you let go early, nothing is
  switched. If a button contact bounces during the hold, the 2 seconds start again.
- **During the 2 second confirmation** all ten displays show "1" or "0", blinking fields stop blinking, and one display may show its
  "1" or "0" on the right where it normally puts single digits on the left. If you see flicker when the confirmation appears, please report it.
- **A blinking confirmation** means the choice could not be saved. It still applies, but only until the next power-off.
  Please report it.
- **Afterwards** the panel is redrawn from live values; in display mode the stage field shows the live stage.
- **Do the chord with COPY and CLEAR idle.** With one of them armed, the chord should still leave it as it was, but that is part of
  what is untested.
- **Sound.** The sequencers should not be affected. The module pauses for a few milliseconds while the choice is saved to flash, as
  it does for a preset SAVE. If you hear a glitch in a running sequence when you do the chord, please report it.

## Limits
- Only the numbers on the panel change. Anything that shows or sends stage numbers elsewhere, such as a preset manager, still
  uses 0-49.
- The setting is stored in one flash page outside the update. A later firmware load may reset it to 0-49, and loading
  [30.7C6](../30.7C6/INSTALL.md) leaves it unused.
- Values outside 0-49 are drawn as in 30.7C6 (the setting never changes them).

## Version information
The module reports **30.7C6**. This build is unlisted and experimental; it is not a replacement for 30.7C6 as the recommended build.
