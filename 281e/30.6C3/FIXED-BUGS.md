# Fixed bugs and changes — 281e 30.6C3 (relative to Buchla 30.6)

30.6C3 contains everything in [30.6C1](../30.6C1/FIXED-BUGS.md), unchanged, and adds the curve shapes and the cleaner panel light
update described under [New in 30.6C3](#new-in-306c3). 30.6C2 was an internal build and was never published. What was and was not
checked on a module is in the [release notes](RELEASE-NOTES.md#test-status).

## New in 30.6C3

### Curve shapes: LIN, LOG and EXP
**What.** Each of the four generators can draw its stages as a straight line (LIN, as before), or as one of two curves:

| shape | rising stage | falling stage | character |
|---|---|---|---|
| LIN | straight | straight | as 30.6 and 30.6C1 |
| LOG | fast, then slow | fast, then slow | like a capacitor charging and discharging: the analog-style envelope |
| EXP | slow, then fast | slow, then fast | snappy, percussive |

One shape per generator applies to both its rise and its fall. The curves are a square law. **Only the contour changes:** the stage
time is the time the knob and CV set, exactly as in 30.6C1, and both ends of every stage reach the same 0 and full levels as LIN.
Triggers, gates, quadrature, the pulse outputs and the bus are unchanged.

**Choosing a shape.**
- **Hold** a channel's mode button (the button that steps cycle / transient / sustained / off). After about 1 second the shape steps
  LIN → LOG → EXP → LIN, and it steps again at each further second held. Releasing keeps the shape you reached, and a release after a
  shape step does not change the mode.
- **A tap still steps the mode, but on release.** 30.6 and 30.6C1 step the mode when the button goes down; 30.6C3 steps it when the
  button comes up, because only then does it know the press was a tap. A press released before 1 second is a tap, and a tap never
  changes the shape.
- **Off mode** has no shape and shows none; a hold in off mode does nothing. The shape comes back when a tap leaves off mode.
- Both mode buttons of a pair can be held at once; each steps its own generator's shape.

**No clicks.** When a stage reverses part-way (a sustained gate released during the rise, a retrigger during the fall), the new stage
starts from the level already reached, on its own curve, so the output does not jump; only its slope turns, the same corner a straight
ramp has. Changing the shape of a running generator does not make it jump either. As with a capacitor, the rest of the stage follows
the level actually reached: for example, LOG released at half the rise time is at about 75 %, and its fall then takes about 87 % of
the full fall time.

**Presets.** The shape is saved with the preset: panel SAVE, bus SAVE, BACKUP and RESTORE all carry it. It is stored alongside the
mode in the same preset record, which keeps its size, so BACKUP and RESTORE from a preset manager work as before. A preset made on
30.6 or 30.6C1 loads as LIN, exactly as before. **Older firmware does not understand a preset saved with LOG or EXP**; see the
rollback caveat in [INSTALL.md](INSTALL.md#going-back).

### The mode light shows the shape
| shape | mode light |
|---|---|
| LIN | steady, as in 30.6C1 |
| LOG | slow blink: 1 second on, 1 second off |
| EXP | fast blink: 200 ms on, 200 ms off (2.5 per second) |

Off mode stays dark. The quadrature (link) lights and the other generator's lights are unaffected. On one processor (channels 1–2 or
3–4) the two blinks run from the same clock, so a LOG light comes on a tenth of a second after an EXP light on the same processor; the
two processors run their own clocks and drift apart.

### Panel lights no longer flicker when one of them changes
**Symptom.** In the internal 30.6C2, whose LOG light breathed (faded up and down), the dark lights next to it, and the other channel's
lights on the same processor, flickered and glowed faintly. Buchla's 30.6 shows the same glow, less strongly, while a knob is turned.
**Cause.** Each processor drives its eight panel lights through one chain in which every update passes the new pattern through all
eight lights on its way, so lit lights briefly show on dark ones. A breathing light needs hundreds of updates a second, and an update
could also be stretched by other work the module was doing.
**Fix.** LOG is now a slow blink, which needs two updates every two seconds. Each update is also faster and can no longer be stretched
by other work. The owner of the test module saw no flicker or glow on the lights next to a blinking LOG or EXP light.

---

# From 30.6C1 (unchanged)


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
The module reports **30.6C3** in the version announcement it sends from the panel (both processors).
