# Fixed bugs — 226h 30.1C2 (relative to Buchla 30.1; items 1 to 1 are carried over from 30.1C1)

The fix has not been run on hardware yet; see the [release notes](RELEASE-NOTES.md#test-status).

## 1. Fast turns of the rotary encoder dropped nearly every step
**Symptom.** Turning the module's rotary encoder briskly made it stop counting: above roughly 150 steps per second most or all steps
after the first were lost until you paused (at 200 steps per second essentially nothing got through).
**Cause.** The module ignored any encoder movement within 3 ms of the previous one, and every ignored movement restarted that 3 ms
wait, so a steady fast turn never got through. In addition, movements of the encoder's second signal were also taken as
"new movements", which cancelled a step that was being measured, and a step that took more than five readings to settle was
silently abandoned.
**Fix.** The wait is now 1 ms, the encoder's second signal no longer triggers anything by itself (it is still read to work out the
direction), and a step now has ten readings to settle. On clean contacts every step is counted up to about 200 steps per second
and most steps up to about 300 steps per second. Normal turning (up to about 100 steps per second) behaves as before.

## 2. Bus Copy and Exchange commands were not range-checked (new in 30.1C2)
**Symptom.** A damaged or misread bus frame read as a Copy (0x07) or Exchange (0x08) preset command could make the module write over
memory outside its preset bank, or loop forever erasing and rewriting flash until power-off.
**Cause.** Buchla's firmware reads the first, last and destination slot numbers from the frame and never checks that they lie within the 30 preset slots.
**Fix.** The two commands now check the slot numbers first. If the last slot is above 29, the first slot is after the last, or the destination range would run
past slot 29, the command is ignored: no flash write, no change, and the module carries on. Commands inside the bank are unchanged.

## Version
The module reports **30.1C2** in the version announcement it sends from the panel.
