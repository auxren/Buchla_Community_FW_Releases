# 281e Quad Function Generator — Community firmware 30.6C1 (release candidate 1)

> **Archived 2026-12-29. Do not install from these historical instructions.** A held bus can freeze the module. This build also lacks the C4 load self-check. See [30.6C4](../30.6C4/RELEASE-NOTES.md).

**Based on:** Buchla 281E firmware **30.6** (`281E_306.hex`, Buchla download dated 2025-06-02, sha256
`fd87df27bef5ee1d59e532c18ca8edb59aa8107b4ebc10b42b022781ab711fcb`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) is Buchla's 30.6. The version this build reports (the module's version announcement on the bus) is **30.6C1**; the number is Buchla's version followed by `C` (a community build) and a revision number, so the module always says what it is based on.

**Status: release candidate, flashed on one 281e (both processors) on 2026-12-14 and tested on hardware: envelopes under a long stream of bus-MIDI notes with some bus messages cut short, attack/decay time against CV on all four generators, modes, quadrature, buttons and preset banks.** The out-of-range Copy/Exchange and RECALL/SAVE commands were checked in the lab only. See [Test status](#test-status).

## Why this release
The 281e's own firmware had five problems, two of which can matter in normal use:
- On a busy 200e bus, a message cut short (for example when two devices talk at once) left the module out of step with the
  messages behind it: envelopes were missed or fired on the wrong note, and preset changes were lost.
- A slowly swept attack or decay CV did not give a smooth change of time: the time jumped at a few points of the range.

The other three are protective: an out-of-range bus Copy or Exchange command could hang the module and wear out its flash (see
the notice in the repository [README](../../README.md)), an out-of-range RECALL or SAVE locked out every later preset change, and
a button press could be lost.

## Files
| file | what | sha256 |
|---|---|---|
| `281Ev306_30.6C1.hex` | firmware image (Intel HEX) | `0865550933bde5335237112268060593dd9315a04ac113a3781ca38929739f33` |
| `281Ev306_30.6C1.card.bin` | the same image as a 64 KB firmware-card image | `15e6684ecb6778ce51233fa94c9fb60f6534bd488d2898038adebc35dbd89aed` |

The file names keep Buchla's `281Ev306…` naming pattern because Buchla's flashing tools read the module and version from it, so the
card image's header still shows version 30.6; that is cosmetic. The module itself reports 30.6C1. A card stand-in that checks what
it serves should see the card image serve 30 796 bytes with CRC-32 `f804a24a`.

Loading this image does not change the module's presets (checked on the test module: both preset banks read back identical before
and after the load).

## What changed (summary)
Details in [FIXED-BUGS.md](FIXED-BUGS.md).
1. **Bus Copy / Exchange out of range** no longer hang the module or rewrite its flash: they are ignored, with nothing written.
2. **An out-of-range RECALL or SAVE** no longer locks out later preset changes: it is ignored, and the next RECALL or SAVE works.
3. **A bus message cut short** (for example by another module talking at the same time) no longer garbles the messages after it.
   The cut message is dropped whole; the following notes and preset changes arrive intact.
4. **A second button press** made while the module is still handling the first is no longer lost.
5. **Attack and decay times no longer jump** at a few points of the time range, so a slow CV sweep changes the time smoothly.

Not changed: the sound and shape of the envelopes, the modes, quadrature, the panel, knob behaviour, the bus-MIDI mapping, the
preset format and the presets themselves.

**If your module runs Buchla's 30.2:** this build is based on 30.6, so loading it also brings Buchla's own changes from 30.2 to
30.6. The ones we know of: the module responds to bus MIDI without first waiting for a preset manager to appear on the bus, it keeps
better track of held bus-MIDI notes, and a timing problem in trigger handling is fixed. Presets made on 30.2 load unchanged.

## Test status
**Loaded on one 281e on 2026-12-14**, both processors, from a card stand-in (a Xenomorpher serving the card image), not from
Buchla's own USB Firmware Card. Both processors announced **30.6C1** afterwards. The module had been running Buchla's 30.2.

Checked on that module:
- **Bus-MIDI notes.** About 31 000 notes were sent to the four generators over the bus, in transient (trigger) mode and in sustained (gate) mode, while about
  1 % of bus messages were being cut short by another device on the bus. Every note whose message arrived intact produced its
  envelope, except 3 in one sustained-mode run (see below); no envelope appeared without a note. Of about 2 000 notes sent within a third
  of a second after a cut message, all triggered except those 3. A note whose own message was cut produced no envelope at all, never
  a partial one.
- **The 3 unexplained misses.** In one sustained-mode run, 3 of about 1 080 notes sent shortly after a cut message produced no
  envelope. A repeat of the same run had none, and the transient-mode runs had none. The cause is not known. See [KNOWN-ISSUES.md](KNOWN-ISSUES.md).
- **Attack and decay time against CV,** measured on the attack and decay of all four generators over 0 to 10 V: the times follow
  the corrected table and rise steadily with the CV. A fine sweep across the six old jump points a CV can reach, on two of the
  generators, showed no jump. A CV changed in the middle of a stage changes the rate at once, as before.
- **Modes, quadrature, buttons:** all four modes, linking and unlinking each pair, single presses, fast presses and two buttons at
  once. Every press gave exactly one step, none lost and none extra. (A person cannot press fast enough to prove the button fix
  itself; this was a check that nothing got worse.)
- **Presets:** RECALL from a preset manager worked, and both preset banks read back identical to the backups taken before the load,
  several times over two days of testing.

**Checked in the lab only, not sent to a module:** out-of-range Copy, Exchange, RECALL and SAVE commands, and a button press arriving
during the handling of another.

**Not checked:** Buchla's own USB Firmware Card route; trigger and gate jacks other than through bus MIDI.

Reports from anyone who flashes it are welcome: the version both processors announce, that presets recall as before, and whether
envelopes are still missed on a busy bus.

## Installing and going back
See [INSTALL.md](INSTALL.md). **A 281e is two processors and needs two loads**, and the load button is not Remote Enable. To go
back, reflash Buchla's own 30.6 (or 30.2 if your module came with it) the same way.
