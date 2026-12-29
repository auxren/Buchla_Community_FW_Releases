# Known issues and behaviour that is unchanged from Buchla's 30.6

> **Archived 2026-12-29. Do not install from these historical instructions.** A held bus can freeze the module. This build also lacks the C4 load self-check. See [30.6C4](../30.6C4/RELEASE-NOTES.md).

## The module can freeze while sending a reply if another device holds the bus
When the module sends a reply on the bus (for example its answer to a query from a preset manager) and another device interferes
and holds the bus, the module waits for the bus to come free with no time limit. While it waits, its panel and bus handling stop.
With a bus manager that clears a held bus, the module carries on once the bus is clear (seen once on the test bench: about
6 seconds). **With a bus manager that never clears a stuck bus, the module stays frozen until it is powered off.** This is Buchla's
30.6 behaviour, not caused by this build, and not fixed yet.

## The loader can silently drop part of a load
A load can lose part of the image without any error, and a partly loaded processor can look and behave almost normally. Always read
each processor's version after its load; a blank, garbled or old version means the load was incomplete, and loading again fixes it.
See [INSTALL.md](INSTALL.md#if-the-version-is-blank-or-wrong-load-that-processor-again).

## 3 unexplained missed notes in sustained (gate) mode
In one sustained-mode test run on a bus where about 1 % of messages were being cut short, 3 of about 1 080 bus-MIDI notes sent
shortly after a cut message produced no envelope, although their own messages went out normally. A repeat of the same run had no
misses, and neither did the transient-mode runs; these 3 are the only misses in about 31 000 notes. The cause is not known: it may be
the module, or the way the test device recovers the bus after a cut. If you see missed envelopes on a busy bus, please report it with the mode the channel was in.

## Notes and preset changes whose own message is cut are still lost
This build stops a cut message from damaging the messages after it. A message that was itself cut never fully arrived, so that note
or preset change does not happen.

## RECALL and SAVE drop messages that arrive at the same moment
As in 30.6, a RECALL or SAVE makes the module deaf to the bus for a moment, and messages queued behind it are dropped. Unchanged.

## Holding a mode button at power-up counts as a press
A mode button held while the module powers up counts as one press, as in 30.6. With no button held, nothing happens at power-up.
(Holding a quadrature button at power-up starts a firmware load if a card is present; see [INSTALL.md](INSTALL.md).)

## Quadrature button: a short hold saves before a preset manager has polled
Until a preset manager has polled the module since power-up, holding a quadrature button for about a third of a second saves the
panel into the current preset. Once a manager has polled, a hold of about 2 seconds announces the version instead. Buchla's
behaviour, unchanged.

## Other behaviour unchanged from 30.6, seen while testing
- A link or unlink tap on a quadrature button restarts the slower generator of that pair from 0 V.
- Stepping a mode button from sustained mode on to the next mode fires one envelope.
- While a pair is linked, a bus note for the second generator holds it high until the first generator reaches the bottom of its cycle.
- The four generators do not give exactly the same stage time for the same CV: the difference is a few percent, from the module's
  analog CV inputs. A CV on one stage can also lengthen the other stage of the same channel slightly (up to about 3 % on the test
  module).

## Copy / Exchange and RECALL / SAVE range checks
Out-of-range commands are ignored silently; there is no error reply. These checks were made in the lab and have not been sent to a
module. Do not send an out-of-range Copy or Exchange to a module that is not running a build with the check.

## Version information
The module reports **30.6C1** on both processors. The firmware-card image header still reads 30.6 (cosmetic).

## Release candidate
Tested on one module; see the [release notes](RELEASE-NOTES.md#test-status) for what was and was not run on hardware.
