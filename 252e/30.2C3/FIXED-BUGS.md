# Fixed bugs and changes — 252e 30.2C3 (relative to Buchla 30.2; items 1 to 3 are carried over from 30.2C1 and 30.2C2)

None of these has been run on hardware yet; see the [release notes](RELEASE-NOTES.md#test-status).

## 1. Fast knob turns produce no steps (from 30.2C1)
**Symptom.** Turning a panel knob quickly made it stop responding: above roughly 100 steps per second the steps dropped to almost
nothing until you paused. Turning two knobs together lost steps even at moderate speed.
**Fix.** The knob filter's wait is now about 7 ms and is counted from the last accepted movement, so a fast turn produces a steady
stream of steps. A very hard spin is still thinned out (see [KNOWN-ISSUES.md](KNOWN-ISSUES.md)).

## 2. A second tap on a protected button within 0.2 s was ignored (from 30.2C1)
**Fix.** The shared lockout of the six lockout-protected buttons (including the two knob push switches) is now about 40 ms instead of 0.2 s.

## 3. Bus Copy and Exchange commands were not range-checked (from 30.2C2)
**Symptom.** A damaged or misread bus frame read as a Copy (0x07) or Exchange (0x08) preset command could make the module write over
memory outside its preset bank, or loop erasing and rewriting flash until power-off.
**Fix.** A command whose last slot is above 29, whose first slot is after its last, or whose destination range runs past slot 29 is
ignored. In 30.2C3 the check sits at the start of the two preset routines instead of in front of them (so it fits beside the new
code); it accepts and rejects exactly the same commands as 30.2C2.

## 4. No way to choose a preset without a preset manager (new in 30.2C3)
**Before.** Standalone, a tap of Remote Enable saved to the current preset, and the current preset was always preset 1 (only a preset
manager could change it), so a 252e without a preset manager effectively had one preset.
**Now.** Hold Remote Enable and turn the pattern encoder to choose a preset; release to load it, or keep holding 3 s to save into it.
A tap no longer saves. See the [release notes](RELEASE-NOTES.md#store-and-recall-presets-from-the-panel-without-a-preset-manager).

## 5. Visual confirmation (new in 30.2C3)
A save from the panel twinkles all LEDs for 2 s. Every power-up twinkles all LEDs for about 5 s to show that community firmware is running.

## Version
The module reports **30.2C3** in the version announcement it sends from the panel.
