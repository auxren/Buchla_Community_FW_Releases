# Fixed bugs — 250e 30.6C2 (relative to Buchla 30.6b1; item 1 is carried over from 30.6C1)

## 1. Fast encoder turns skip steps or go the wrong way
**Symptom.** Turning the encoder briskly lost steps: a quick flick that should move the stage cursor (or change a value) by
eight or sixteen steps moved it by noticeably fewer, and a very fast spin could move it backwards. Slow, deliberate turns
were fine. Buchla's 30.5 behaves the same way, so this is not new in 30.6b1.
**Cause.** The module looks at the encoder only a few hundred times a second (about every 5 ms). If the knob moves two or
more positions between two looks, the module cannot tell which way it went, so it drops those steps; three positions at once
look like one step the other way. This starts to show above roughly 190 encoder positions per second and gets steadily worse.
**Fix.** The encoder is now looked at much more often: first twice as often as before, and in addition on the module's fast
2 kHz timer, so about every 0.5 ms. Lab checks show every step delivered, in both directions, at speeds up to about
1,900 encoder positions per second, well beyond what a hand can do. The CPU cost is well under 1 %. The slow-turn feel, the
step size (one step per detent) and the button handling are unchanged.

## 2. Bus Copy and Exchange commands were not range-checked (new in 30.6C2)
**Symptom.** A damaged or misread bus frame read as a Copy (0x07) or Exchange (0x08) preset command could make the module write over
memory outside its preset bank (which can include its startup code, so it might not boot again), or loop forever erasing and rewriting flash
until power-off.
**Cause.** Buchla's firmware reads the first, last and destination slot numbers from the frame and never checks that they lie within the 30 preset slots.
**Fix.** The two commands now check the slot numbers first. If the last slot is above 29, the first slot is after the last, or the destination range would run
past slot 29, the command is ignored: no flash write, no change, and the module carries on. Commands inside the bank are unchanged.

## Version
The module reports **30.6C2** in the version announcement it sends from the panel.
