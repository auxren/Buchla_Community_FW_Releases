# Known issues: 259e 31.2C9.1

> **Archived 2026-12-29. Do not install from these historical instructions.** After any 31.3, loading this directly erases all 30 presets and factory calibration. Use [31.2C10](../31.2C10/RELEASE-NOTES.md) or [31.2C11](../31.2C11/RELEASE-NOTES.md) first. This build also ignores MIDI from a 225e. See [31.3C2](../31.3C2/RELEASE-NOTES.md).

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.2C11](../31.2C11/RELEASE-NOTES.md), which does not have the wider WARP range.

Everything in the [31.2C9 known issues](../31.2C9/KNOWN-ISSUES.md) applies to this build as well. In addition:

- **Modulation into WARP while knob plus CV are already past full (unconfirmed).** This applies when the modulation
  destination includes WARP, and the knob plus CV are already past the whole table. In that case the scan may stay at the whole
  table even while the modulation oscillator swings negative, so the downward half of the modulation would not be heard until
  the knob or CV comes back below full. 31.2C9 could not get into this state. It does not wrap, click or go silent. If you
  hear it, turn WARP or the CV down a little.
- **CV noise is doubled.** Because the warp CV input now covers twice the range, any noise or jitter on that CV moves the scan
  twice as far as on 31.2C9.
- **It reports 31.2C9.** The module cannot be told apart from 31.2C9 over the bus.
- **Presets with WARP above 0 sound brighter** than they did on 31.2C9, because WARP is about twice as sensitive.
