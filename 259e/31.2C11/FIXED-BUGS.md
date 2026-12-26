# Fixed bugs and changes — 259e 31.2C11

31.2C11 contains everything in [31.2C10](../31.2C10/FIXED-BUGS.md) and adds:

## MIDI from a 225e was ignored
**Symptom.** With 31.2C9, 31.2C9.1, 31.2C10 or 31.3C1, the 259e did not respond to MIDI sent over the bus by a 225e: no notes, no pitch bend,
no fine tune. Preset changes from the same 225e worked.
**Cause.** Those builds check every bus message for damage. The check expected MIDI messages to name the preset manager as their sender. The 225e
leaves that field empty, so its MIDI was thrown away. Buchla's firmware does not look at the field. The 226h appears to be affected as well.
**Fix.** MIDI is accepted from any sender. Cut-short messages are still discarded, and preset commands are checked as before.
