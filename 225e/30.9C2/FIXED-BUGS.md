# Fixed bugs — 225e 30.9C2 (relative to Buchla 30.9; items 1 to 2 are carried over from 30.9C1)

## 1. Encoder clicks could be lost
**Symptom.** Occasionally a click of the encoder did nothing, more often on a worn encoder or when turning quickly.
**Cause.** When the encoder contacts chatter, an edge could arrive in the instant between the module reading the encoder pins and acknowledging the edge. The edge was acknowledged without ever being read, so the module lost track of the knob position and discarded the next click as well.
**Fix.** The module now makes sure a late edge is always noticed.

## 2. First click after power-up could restart the display
**Symptom.** If the first thing done after power-up was to turn the encoder (before any button press or bus message), the click was lost and the display went through its start-up again.
**Cause.** The page that should receive the click had not yet been selected, and the module jumped to nothing.
**Fix.** A click with no page selected yet is now simply dropped. As soon as any page is selected, the encoder works as before.

## 3. Bus Copy and Exchange commands were not range-checked (new in 30.9C2)
**Symptom.** A damaged or misread bus frame read as a Copy (0x07) or Exchange (0x08) preset command could make the module write over
memory outside its preset bank (which can include its startup code, so it might not boot again), or loop forever erasing and rewriting flash
until power-off.
**Cause.** Buchla's firmware reads the first, last and destination slot numbers from the frame and never checks that they lie within the 30 preset slots.
**Fix.** The two commands now check the slot numbers first. If the last slot is above 29, the first slot is after the last, or the destination range would run
past slot 29, the command is ignored: no flash write, no change, and the module carries on. Commands inside the bank are unchanged.

## Version
The module reports **30.9C2** in its version announcement.
