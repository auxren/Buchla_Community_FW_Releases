# Fixed bugs — 281e 30.6C1 (relative to Buchla 30.6)

What was and was not checked on a module is in the [release notes](RELEASE-NOTES.md#test-status).

## 1. A bus message cut short garbled the messages after it
**Symptom.** With a few percent of bus messages cut short, the stock firmware could lose about half of the intact messages that
followed, and now and then read the leftovers as a different command, such as a preset exchange. In use this shows as envelopes
missed in fast sequences or fired on the wrong note, and preset changes lost. It is the likely cause of owners' reports of "missed
envelopes in fast sequences" and of "preset changes dropped near a clock, quadrature lights stuck", though that link has not been
proven.
**Cause.** When a message on the bus is cut short (two devices talking at once, a bus error), the part that did arrive stayed in the
module's receive queue. The module then read the start of the next message as the rest of the cut one, and every message after it
was read out of step.
**Fix.** A message that ends early is dropped whole when the next message starts or the bus reports the end or an error, so the
messages behind it arrive intact. A receive queue that fills up is emptied cleanly instead of overwriting the oldest message.
Complete messages are handled exactly as in 30.6.
**What you may notice.** Fewer missed envelopes and lost preset changes on a busy bus. A note or preset change whose own message
was cut is still lost (it never fully arrived), but it no longer takes the next ones with it.

## 2. An out-of-range RECALL or SAVE locked out every later preset change
**Symptom.** After one RECALL or SAVE of a preset slot beyond the module's 30 (from a preset manager bug or a garbled message), the
module ignored every later RECALL and SAVE until it was powered off.
**Cause.** The slot number was not checked, and the out-of-range request left the preset handling stuck.
**Fix.** A RECALL or SAVE of a slot beyond the 30 changes nothing, and the next RECALL or SAVE works. Slots inside the bank behave as
before. As in 30.6, every RECALL or SAVE makes the module briefly deaf to the bus, so messages that arrive in that moment are dropped.

## 3. Bus Copy and Exchange with slot numbers out of range could hang the module and wear its flash
**Symptom.** A stray or garbled bus Copy or Exchange preset command could scramble the preset bank, or make the module erase and
rewrite its flash in a loop until it was powered off.
**Cause.** Buchla's firmware takes the first, last and destination slot numbers from the message and never checks them against the
30 preset slots.
**Fix.** The commands are carried out only if the whole range, source and destination, lies inside the 30 slots. Anything else is
ignored: nothing is written. There is no error reply (the bus command has none). Copy and Exchange inside the bank do exactly what
they did before.

## 4. A button press during the handling of another could be lost
**Symptom.** Rarely, a press of a mode button, a quadrature button or Remote did nothing, when it came while the module was still
acting on another press.
**Cause.** The module read a button and then cleared it in two steps; a press that arrived between the two was wiped out.
**Fix.** Each button is read and cleared in one step, so a press that arrives meanwhile is kept for the next pass.

## 5. Attack and decay times jumped at a few points of the range
**Symptom.** Sweeping a time CV (or the knob) slowly, the stage time jumped up and back at a few points instead of growing smoothly:
by about 40 % near the short end of the range and by 3 to 8 % at five points further up. A slow time sweep had audible bumps.
**Cause.** Seven entries of the module's time table were out of line with their neighbours. Six of them can be reached by a CV
alone; the seventh only with the knob and CV together near the top of the range.
**Fix.** The seven entries are replaced by values that sit between their neighbours. Every other entry, the knob and CV ranges and the
way time follows the knob and CV are unchanged. Measured on the test module: the times on all four generators follow the corrected
table, and a fine sweep across the six points a CV can reach (on two of the generators) shows no jump.

## Version
The module reports **30.6C1** in the version announcement it sends from the panel (both processors).
