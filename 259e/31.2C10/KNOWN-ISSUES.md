# Known issues — 259e 31.2C10

> **Recovery only.** This is the hardware-tested way back from 31.3. It ignores MIDI from a 225e. [31.2C11](../31.2C11/RELEASE-NOTES.md) includes the MIDI fix and still awaits a hardware test.

> **This build ignores MIDI from a 225e.** Notes, pitch bend and fine tune sent by a 225e over the bus do nothing. Preset changes work.
> Fixed in [31.2C11](../31.2C11/RELEASE-NOTES.md).

The [known issues of 31.2C9](../31.2C9/KNOWN-ISSUES.md) apply here too. In addition:

- **Load this build first after 31.3.** It cannot bring back presets that an older firmware has already erased.
- **Pitch after the round trip.** Presets return exactly in the lower three octaves, and within about 8 cents above that. Pitches at the very top of the
  range can return up to about 28 cents off.
- **Going on to an older 31.2 build.** Once 31.2C10 has started, older 31.2 builds no longer erase the presets. They play presets that were not yet saved
  again on 31.2C10 slightly out of tune, so save those first.
- **The version announcement of this build has not been read on a module.**
- **A calibration of the pitch inputs stored on 31.2** is used again after coming back from 31.3, unless the store was cleared on 31.3C1.
