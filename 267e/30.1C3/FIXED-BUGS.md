# Fixed bugs and changes: 267e 30.1C3 (relative to Buchla 30.1; items 1 to 3 are carried over from 30.1C1 and 30.1C2)

None of these has been run on hardware yet in this build; see the [release notes](RELEASE-NOTES.md#test-status).

## 1. The external c.v. <-> random mix pot was not recalled with a preset (from 30.1C1)
**Symptom.** Each random section (A and B) has a pot that mixes an external control voltage with the random voltage. A preset
stored its position, but recalling the preset did not move the mix: it kept following wherever the pot physically was.
**Fix.** The mix now comes from the preset, like the module's other pots. It follows the recalled preset at power-up and on
recall, and picks up a turn of the pot once you move it.

**What you will notice.**
- A recalled preset sets the mix. The pot's physical position then no longer matches it until you turn the pot.
- Turning the pot is picked up after a small movement (its third change within a second) and the stored value then moves toward
  the pot proportionally, as on the module's other pots. Before, the mix followed the pot directly.
- At power-up the mix comes from the first preset, not from the panel. After a fresh install the presets are empty, so both
  sections start fully on the external control voltage until you turn the pots.

## 2. A damaged preset could push the mix out of range (from 30.1C1)
**Fix.** The stored mix value is limited to its valid range when it is read, so a damaged or foreign preset record cannot drive
the mix outside the range between external c.v. and random. A wrapped out-of-range value is not clamped to the end; it simply
cannot exceed the valid range.

## 3. Bus Copy and Exchange commands were not range-checked (from 30.1C2)
**Symptom.** A damaged or misread bus frame read as a Copy (0x07) or Exchange (0x08) preset command could make the module write over
memory outside its preset bank, or loop forever erasing and rewriting flash until power-off.
**Cause.** Buchla's firmware reads the first, last and destination slot numbers from the frame and never checks that they lie within the 30 preset slots.
**Fix.** The two commands now check the slot numbers first. If the last slot is above 29, the first slot is after the last, or the destination range would run
past slot 29, the command is ignored: no flash write, no change, and the module carries on. Commands inside the bank are unchanged.
Unchanged in 30.1C3.

## 4. Visual confirmation at power-up (new in 30.1C3)
At every power-up the Remote Enable LED blinks at random for about 5 seconds, then shows its normal state, to show that community
firmware is running. Only that LED twinkles: the module's other indicator outputs appear to control its modes and are left alone.
The module works normally during the twinkle. See the [release notes](RELEASE-NOTES.md#a-twinkle-of-the-remote-enable-led-at-power-up).

## Version
The module reports **30.1C3** in the version announcement it sends from the panel.
