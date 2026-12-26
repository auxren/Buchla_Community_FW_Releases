# Fixed bugs and changes — 259e 31.3C2 (relative to Buchla 31.3)

These changes first appeared in the community builds for 31.2 and are carried over to 31.3.

## New in 31.3C2: MIDI from a 225e was ignored
**Symptom.** With 31.2C9, 31.2C9.1, 31.2C10 or 31.3C1, the 259e did not respond to MIDI sent over the bus by a 225e: no notes, no pitch bend,
no fine tune. Preset changes from the same 225e worked.
**Cause.** Those builds check every bus message for damage. The check expected MIDI messages to name the preset manager as their sender. The 225e
leaves that field empty, so its MIDI was thrown away. Buchla's firmware does not look at the field. The 226h appears to be affected as well.
**Fix.** MIDI is accepted from any sender. Cut-short messages are still discarded, and preset commands are checked as before.

## 1. The panel froze when the preset manager disappeared
**Symptom.** If a preset manager was unplugged or stopped answering while it was polling the module, knobs, buttons and bus commands
stopped responding until a power cycle. The sound kept playing.
**Fix.** The module drops the message it could not deliver. Any wait for the bus ends after about one second, and the panel carries on.

## 2. Short button taps were lost
**Symptom.** A tap shorter than about 40 ms could be missed, so a button sometimes needed several tries.
**Fix.** Presses are remembered until the panel looks at them. Every tap counts.

## 3. Knob movements could leave a half-updated value
**Symptom.** Now and then a moving knob could cause a tiny blip, or leave a small lasting offset.
**Fix.** Values are read and written whole.

## 4. Bus traffic could disturb the sound
**Symptom.** A bus message could arrive at the worst moment and make the oscillator repeat one sample.
**Fix.** The sound has priority over the bus.

## 5. A damaged bus message could rewrite presets
**Symptom.** A message cut short on the bus could be misread as a Copy or Exchange command, which rewrites presets and other stored
data. The slot numbers in those commands were never checked. See the notice in the repository [README](../../README.md).
**Fix.** Incomplete messages are discarded. A message whose length does not fit its command, or a preset command from an unexpected
sender, is ignored. RECALL, SAVE, Copy and
Exchange with slot numbers outside the 30 presets are ignored, and nothing is written. Correct messages work as before.

## New: Original wavetables on A, B and C
Hold **TIMBRE** while switching on and release it when the lights come on: positions A, B and C play the tables of the original 259e. Hold
**SHAPE** the same way to return to Twisted. The choice is remembered. A choice made on an earlier community build is kept.

## New: custom wavetables
The module has two slots for your own wavetables, and a map that says which table sits on positions 2 to 5 of each side. Both are written
over the bus by a program that supports it. With nothing sent, all positions play their factory tables. Storing a table stops the sound for
about a quarter of a second. Custom tables and the map survive firmware updates.

## New: stored calibration of the two pitch inputs
A program that measures the module can store a gain and an offset for each pitch input. With none stored, pitch is exactly Buchla's 31.3.
A calibration made on 31.2 is **not** used on 31.3, because the two firmwares do not turn a voltage into the same pitch. It stays stored
and is used again after going back to 31.2C10 or 31.2C11.
