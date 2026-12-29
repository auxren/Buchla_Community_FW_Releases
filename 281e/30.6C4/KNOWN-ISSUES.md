# Known issues and behaviour that is unchanged from Buchla's 30.6

> **Use the distributed card image for the tested record order.** Repacking the HEX can lose interruption protection. Verify both processors separately. The factory utility route remains untested.

## New with 30.6C4

### A message that keeps being refused or colliding is dropped
A message the module tries to send, and that is refused or keeps colliding with another device's, is tried 9 times and then
dropped, instead of being retried forever. Against a busy preset manager that refuses messages, 9 tries take roughly a millisecond,
so a reply that 30.6C3 would eventually have delivered can now be lost. The manager sees a missing reply and asks again. Likewise, if
another device keeps the bus busy for more than about a quarter of a second when the module wants to send, the module drops that
message.

### A BACKUP or RESTORE interrupted by a stuck bus still reports done
If the bus is held during a BACKUP or RESTORE, the module stops it cleanly (RESTORE stops before the preset it could not read; BACKUP
keeps the presets done so far) and goes back to normal operation, but it still sends the usual "done" message. A preset manager
cannot tell an interrupted transfer from a complete one by that message. If a BACKUP or RESTORE ran while the bus misbehaved, check
the result.

### Pulse outputs stay high about 20 ms longer at power-up
The power-up self-check takes about 20 ms, during which the pulse outputs stay high as they do while the loader runs. A good image
then starts as before.

### A load that dies right at the very start can still leave the module not starting
As with any load, a load that stops in its very first moments can leave a processor that neither runs nor shows the refusal pattern
(for example dark and silent). In a few early stopping points the refusal lights may also blink much faster and look dimmer. Load
that processor again; see [INSTALL.md](INSTALL.md#if-the-version-is-blank-or-the-lights-alternate-load-that-processor-again).

### Not yet checked on hardware
The refusal pattern (it needs a deliberately damaged load) and a bus hold longer than 3 seconds have been checked in the lab only.
See the [release notes](RELEASE-NOTES.md#test-status).

## Carried over from 30.6C3

### Shaped presets and older firmware
A preset saved with a generator on LOG or EXP is misread by 30.6C1 and by Buchla's firmware: that generator's light goes dark and it
no longer cycles. Set shapes back to LIN and save before going back; see [INSTALL.md](INSTALL.md#rollback-caveat-set-shapes-back-to-lin-first).
30.6C3 reads 30.6C4's presets unchanged.

### Shapes: not every combination checked on hardware
Quadrature order and pulse outputs with curved shapes have been checked in the lab only. The curves, their timing and click-free
changes were measured on a module with 30.6C3; see the [30.6C3 release notes](../30.6C3/RELEASE-NOTES.md#test-status).

### LOG and EXP respond a few microseconds later
Drawing a curve costs the module a little more time than a straight line. Actions started from the panel or the bus (a button, a
RECALL, a bus note, a quadrature tap) can start a few microseconds later than on 30.6C1, and now and then one generator step (a
tenth of a millisecond) later. That is inaudible and smaller than the module's own timing jitter. The stage times themselves are
unchanged.

### The light pattern pauses during a preset save
While a SAVE writes the module's flash, the LOG and EXP blink pauses for a moment and then carries on; it does not catch up.

### Mode buttons act on release
A tap steps the mode when the button is released, not when it is pressed, so the response feels slightly later than on 30.6.
A press held for 1 second or more changes the shape instead. Rare edge cases: a button released at the very moment its 1-second
shape step falls due, while the module is busy with another button, counts as a tap; and a tap can be lost if the module is held up
for more than a few milliseconds at that moment (for example by a SAVE).

### Flicker on neighbouring lights: reduced, not proven to be zero
Each light update still passes briefly through the other lights, for about 3 microseconds, one to six times a second while a LOG or
EXP light blinks. The owner of the test module saw no flicker or glow. If you see a faint tick on the other lights at the moment a
blinking light changes, please report it.

### The loader can silently drop part of a load
The module's loader itself is unchanged and can still lose part of a load without any error. With 30.6C4's card image such a load
now shows: a blank version, or the alternating-lights refusal. Always read each processor's version after its load; see
[INSTALL.md](INSTALL.md#if-the-version-is-blank-or-the-lights-alternate-load-that-processor-again). The older images you may go back
to do not have this protection.

### 3 unexplained missed notes in sustained (gate) mode (seen with 30.6C1)
In one sustained-mode test run of 30.6C1 on a bus where about 1 % of messages were being cut short, 3 of about 1 080 bus-MIDI notes
sent shortly after a cut message produced no envelope, although their own messages went out normally. A repeat of the same run had no
misses, and neither did the transient-mode runs. The cause is not known. The bus receive handling is unchanged in 30.6C4 (its 1,669
test notes had no misses). If you see missed envelopes on a busy bus, please report it with the mode the channel was in.

### Notes and preset changes whose own message is cut are still lost
30.6C1's fix stops a cut message from damaging the messages after it. A message that was itself cut never fully arrived, so that
note or preset change does not happen.

### RECALL and SAVE drop messages that arrive at the same moment
As in 30.6, a RECALL or SAVE makes the module deaf to the bus for a moment, and messages queued behind it are dropped. Unchanged.

### Holding a mode button at power-up counts as a press
A mode button held while the module powers up counts as one press, as in 30.6 and 30.6C1. With no button held, nothing happens at
power-up. (Holding a quadrature button at power-up starts a firmware load if a card is present; see [INSTALL.md](INSTALL.md).)

### Quadrature button: a short hold saves before a preset manager has polled
Until a preset manager has polled the module since power-up, holding a quadrature button for about a third of a second saves the
panel into the current preset. Once a manager has polled, a hold of about 2 seconds announces the version instead. Buchla's
behaviour, unchanged. This is also why the quadrature button must be let go once a load has started.

### Other behaviour unchanged from 30.6, seen while testing 30.6C1
- A link or unlink tap on a quadrature button restarts the slower generator of that pair from 0 V.
- Stepping a mode button from sustained mode on to the next mode fires one envelope.
- While a pair is linked, a bus note for the second generator holds it high until the first generator reaches the bottom of its cycle.
- The four generators do not give exactly the same stage time for the same CV: the difference is a few percent, from the module's
  analog CV inputs. A CV on one stage can also lengthen the other stage of the same channel slightly (up to about 3 % on the test
  module).

### Copy / Exchange and RECALL / SAVE range checks
Out-of-range commands are ignored silently; there is no error reply. These checks were made in the lab and have not been sent to a
module. Do not send an out-of-range Copy or Exchange to a module that is not running a build with the check.

## Version information
The module reports **30.6C4** on both processors. The firmware-card image header still reads 30.6 (cosmetic).

## Release candidate
Tested in part on one module; see the [release notes](RELEASE-NOTES.md#test-status) for what was and was not run on hardware.
