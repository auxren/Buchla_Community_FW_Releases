# Fixed bugs — 210e 30.5AC3 (relative to Buchla 30.5A; item 1 is carried over from 30.5AC1)

## 1. Rotary encoders skip steps, and sometimes step backwards
**Symptom.** Turning an encoder at more than a slow pace could make it miss detents. Now and then a turn in one direction
produced a step in the other direction. The faster the turn, and the more the module was busy (display updates, bus
traffic), the more steps were lost.
**Cause.** An encoder makes two contact changes for each detent, usually a millisecond or less apart. The module was deaf to its
encoders for roughly half of every internal update cycle (a few milliseconds each), and for a while after every encoder step
while it redrew the display. Two changes that both fell inside a deaf period were seen as a single jump, which the module
discards; three were seen as one step backwards.
**Fix.** The module now listens to its encoders all the time. The listener only counts what it sees; the counted steps are then
applied by the module's main program on its next pass, and the display is redrawn there too, not while listening.
Step size, the one-step-per-detent behaviour, display and bus behaviour are unchanged.

**One change in feel.** A turn is now applied on the module's next pass through its main program rather than at the very
instant it happens. That is a few milliseconds (up to about 5 ms) and is not expected to be noticeable. A step forward and a step back that
arrive within the same few milliseconds cancel out instead of both being applied.

## 2. Encoder values skipped off 0 and off the maximum (new in 30.5AC3; first in the unpublished 30.5AC2)
This is an improvement over Buchla's own behaviour. Buchla's stock 30.5A and 30.5AC1 behave the same way here.
**Symptom.** Turning an encoder into its lowest or highest value and a little further, or with contact chatter at that point, could leave the value
one step away from the limit: a CV encoder moved 4 steps back off 0 or the maximum, an audio encoder went from 0 to 3 or from the maximum to 0xE3. The step then stayed.
**Cause.** The value is clamped at the limit, but the encoder's own step count keeps going, so the next small movement is applied from the wrong place.
**Fix.** Once the value is at its limit, further turning toward that limit is ignored. The value stays at the limit and the first click back is one step.
The display and indicator updates still run on an ignored step.

**What you may still notice.** Chatter or overshoot at a limit can shift the count by one transition. After that, chatter at rest on the side
away from the limit can flash one step and come straight back (for example 0 to 4 and back to 0); the final value is correct. Also unchanged from Buchla:
the top of the CV ladder is uneven (0xFC + 4 clamps to 0xFF, and 0xFF - 4 = 0xFB, so the way down from the maximum is one lower than the way up).

## 3. Bus Copy and Exchange commands were not range-checked (new in 30.5AC3)
**Symptom.** A damaged or misread bus frame read as a Copy (0x07) or Exchange (0x08) preset command could make the module write over
memory outside its preset bank, including the bank's own markers (which can make the module reformat the whole bank at its next power-up), or loop forever
erasing and rewriting flash until power-off.
**Cause.** Buchla's firmware reads the first, last and destination slot numbers from the frame and never checks that they lie within the 30 preset slots.
**Fix.** The two commands now check the slot numbers first. If the last slot is above 29, the first slot is after the last, or the destination range would run
past slot 29 (including a sum that overflows), the command is ignored: no flash write, no change, and the module carries on. Commands inside the bank are unchanged.

## Version
The module reports **30.5AC3** in the version announcement it sends on the bus.
