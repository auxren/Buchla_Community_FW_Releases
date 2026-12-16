# Fixed bugs and changes — 281e 30.6C4 (relative to Buchla 30.6)

30.6C4 contains everything in [30.6C3](../30.6C3/FIXED-BUGS.md) (the LIN / LOG / EXP curve shapes, the mode light that shows the
shape, and the cleaner panel light update) and everything in [30.6C1](../30.6C1/FIXED-BUGS.md) (the five fixes), all unchanged, and
adds the bus and load robustness changes under [New in 30.6C4](#new-in-306c4). None of them changes how the module sounds, plays,
times its envelopes, shows its mode lights or stores presets. What was and was not checked on a module is in the
[release notes](RELEASE-NOTES.md#test-status).

## New in 30.6C4

### 1. The module could freeze when another device held the bus while it was sending
**Symptom.** When the module was sending a message on the bus (for example its answer to a preset manager's query) and another
device held the bus, the module stopped: no envelopes, no panel, no bus handling. With a bus manager that clears a held bus it
carried on after a few seconds; with one that never clears it, it stayed frozen until power-off.
**Cause.** Buchla's firmware waits for the bus with no time limit, in several places: to send, for its own message to finish, for a
free bus before a RECALL, SAVE, Copy or Exchange, and inside BACKUP and RESTORE.
**Fix.** Every one of these waits now gives up after about a quarter of a second. The module then frees its side of the bus, drops
that one message and carries on playing. A preset manager that misses a reply asks again, as after any lost message. A message that
is refused or keeps colliding with another device's is tried 9 times and then dropped, instead of being retried forever. A BACKUP
or RESTORE that runs into a held bus stops cleanly: RESTORE stops before the preset it could not read (the presets before it are
restored, the rest keep their old contents), and BACKUP keeps the presets done so far. See [KNOWN-ISSUES.md](KNOWN-ISSUES.md) for
what this costs.
**Tested.** On the test module it kept playing straight through a 3-second bus hold that froze 30.6C3.

### 2. Power-up self-check
**What.** At every power-up, before anything else, the module checks its whole firmware against a checksum stored in it.
- **If the check passes,** the module starts exactly as before, about 20 ms later.
- **If anything is missing or damaged** (for example after an incomplete load), the processor refuses to run. Its eight panel lights
  show a pattern no normal panel state shows: **every other light lit, then the other four, alternating about four times a second**
  (never more than four lit at once). It plays no envelopes, holds its pulse outputs low and does not answer the bus, so a preset
  manager sees its version as missing. Its presets are not touched.
- **What to do:** load that processor again (see [INSTALL.md](INSTALL.md)). A refusing processor loads like any other. If a second
  load refuses too, go back to 30.6C3.

If the running firmware ever went astray into the unused part of its memory, it now ends in the same refusal instead of running on
into the preset memory.

### 3. A card image that shows an incomplete load
**Symptom.** One load of 30.6C3 ran the new firmware but announced a blank version: one record of the card image had not been loaded,
and nothing reported it. A partly loaded processor can look and behave almost normally.
**Fix.** The card image holds the same records as before, in a new order:
- the first record is one that the module's loader reads and then discards anyway, so a load that drops its first record (as
  happened with 30.6C3) loses nothing;
- the records that make the module refuse come next, so a load that stops early refuses to run instead of running part of the
  firmware;
- the version comes last, so a load that stops anywhere before the end leaves the version blank;
- a record skipped in the middle is caught by the self-check.

### 4. A latent bus-addressing weakness on one processor
**Symptom.** None seen. On one of the two processors, a garbled bus request could make the processor answer when it should not and
then hold the bus.
**Fix.** That processor now ignores such a request. Normal messages to it, and messages to all modules, are handled exactly as
before.

## From 30.6C3 and 30.6C1 (unchanged)
- **Curve shapes LIN, LOG and EXP**, chosen by holding a mode button, saved in presets; the mode light shows the shape; neighbouring
  lights no longer flicker. Details in [30.6C3 FIXED-BUGS.md](../30.6C3/FIXED-BUGS.md#new-in-306c3).
- **The five 30.6C1 fixes:** a cut-short bus message no longer garbles the messages after it; an out-of-range RECALL or SAVE no
  longer locks out later preset changes; bus Copy and Exchange are range-checked; a button press during the handling of another is
  no longer lost; attack and decay times no longer jump at a few points of the range. Details in
  [30.6C1 FIXED-BUGS.md](../30.6C1/FIXED-BUGS.md).

## Version
The module reports **30.6C4** in the version announcement it sends from the panel (both processors).
