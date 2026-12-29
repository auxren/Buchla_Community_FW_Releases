# 281e Quad Function Generator — Community firmware 30.6C3 (release candidate 3)

> **Archived 2026-12-29. Do not install from these historical instructions.** A held bus can freeze the module. This build also lacks the C4 load self-check. See [30.6C4](../30.6C4/RELEASE-NOTES.md).

**Based on:** Buchla 281E firmware **30.6** (`281E_306.hex`, Buchla download dated 2025-06-02, sha256
`fd87df27bef5ee1d59e532c18ca8edb59aa8107b4ebc10b42b022781ab711fcb`), through the community build
[30.6C1](../30.6C1/RELEASE-NOTES.md), whose five fixes it contains unchanged. Everything not listed under [Fixed bugs](FIXED-BUGS.md)
is Buchla's 30.6. The version this build reports (the module's version announcement on the bus) is **30.6C3**; the number is Buchla's version followed by `C` (a community build) and a revision number, so the module always says what it is based on.
30.6C2 was an internal build (its LOG light breathed instead of blinking, which made the neighbouring lights flicker); it was never
published, so the numbering jumps from C1 to C3.

**Status: release candidate, flashed on one 281e (both processors) on 2026-12-15 and checked on hardware: the version on both processors, the shape gesture and the mode lights, presets storing and recalling shapes, no flicker on neighbouring lights, and the curves themselves measured on both processors (contours, timing, click-free reversal and shape changes). A BACKUP/RESTORE round trip of shaped presets over the bus is not yet checked on the module.** The five 30.6C1 fixes were tested on the same module with 30.6C1. See [Test status](#test-status).

## Why this release
The 281e's stages are straight-line ramps. 30.6C3 adds two curved contours, chosen from the panel with no new controls: **LOG**
for analog-style envelopes and **EXP** for snappy, percussive ones. Only the contour changes; the stage times, triggers, gates,
quadrature and the bus behave as in 30.6C1.

## Files
| file | what | sha256 |
|---|---|---|
| `281Ev306_30.6C3.hex` | firmware image (Intel HEX) | `b232ffbfc17f13d8ba3ab66b828ecb406c439cbb9317ba406df945bbd384a11d` |
| `281Ev306_30.6C3.card.bin` | the same image as a 64 KB firmware-card image | `f4aac809d60624769a4a9c492db1654a6d44c82fa5de0696e070e619dc7b896d` |

The file names keep Buchla's `281Ev306…` naming pattern because Buchla's flashing tools read the module and version from it, so the
card image's header still shows version 30.6; that is cosmetic. The module itself reports 30.6C3. A card stand-in that checks what
it serves should see the card image serve 31 684 bytes with CRC-32 `ba8a3430`.

Loading this image does not change the module's presets. **Before going back to 30.6C1 or Buchla's firmware, read the
[rollback caveat](INSTALL.md#going-back): presets saved with a LOG or EXP shape confuse older firmware.**

## What changed relative to 30.6C1
Details in [FIXED-BUGS.md](FIXED-BUGS.md#new-in-306c3).

- **Curve shapes LIN, LOG and EXP, one per generator.** Hold a channel's mode button for about 1 second to step the shape
  LIN → LOG → EXP → LIN (one step per second held). A tap still steps the mode, but **on release** (30.6 and 30.6C1 step on the press).
- **LOG** is fast-then-slow in both directions, like a capacitor charging and discharging: the analog-style envelope. **EXP** is
  slow-then-fast in both directions: the snappy one. **LIN** is the 30.6C1 ramp. The stage time is the same in every shape.
- **No clicks:** a stage that reverses part-way (a gate released mid-rise, a retrigger mid-fall) or a shape changed on a running
  envelope continues from the level reached.
- **Shapes are saved in presets** (panel SAVE, bus SAVE, BACKUP and RESTORE). Presets made on 30.6 or 30.6C1 load as LIN.
- **The mode light shows the shape:** steady for LIN, a slow blink (1 s on, 1 s off) for LOG, a fast blink (2.5 per second) for
  EXP. Off mode stays dark.
- **Cleaner panel light updates:** changing the lights no longer makes the neighbouring lights flicker or glow faintly.

## Test status
**Loaded on one 281e on 2026-12-15**, both processors, from a card stand-in (a Xenomorpher serving the card image).
Both processors announced **30.6C3** afterwards. One processor announced a blank version after its first load; a second load of
that processor fixed it (see [INSTALL.md](INSTALL.md#if-the-version-is-blank-or-wrong-load-that-processor-again)).

Checked on that module by its owner, by hand:
- the version on both processors;
- the hold gesture steps the shape, and the mode lights show LIN steady, LOG slow blink, EXP fast blink;
- storing and recalling presets brings the shapes back;
- no flicker or glow on the lights next to a blinking LOG or EXP light.

**Measured on the same module on 2026-12-15** (its envelope outputs recorded at 50 Hz while it cycled, about 1,060 stages):
- every LIN, LOG and EXP rise and fall follows its curve to about 0.01 % of full scale; the two wrong curves miss by 3 to 5 %.
  Both processors were covered (LIN and LOG on one, LOG and EXP on the other).
- switching a channel from LIN to LOG or EXP leaves its stage times and cycle period unchanged (within 0.04 %).
- four shape changes made on running envelopes, and five gate releases half-way up a LOG rise (sustained mode, gated by
  bus notes), were free of clicks: the output turned or changed contour from exactly where it was.

**Not yet checked on the module:** a BACKUP / RESTORE round trip of shaped presets over the bus (checked in the lab only), and
quadrature order and pulse outputs with curved shapes (checked in the lab only).

**From 30.6C1:** the five fixes were tested on the same module with 30.6C1 on 2026-12-14 (bus-MIDI notes on a bus with messages cut
short, attack/decay time against CV, modes, quadrature, buttons, presets); see the [30.6C1 test status](../30.6C1/RELEASE-NOTES.md#test-status).
They are unchanged in this build.

Reports from anyone who flashes it are welcome, especially a scope picture of each shape and of a gate released mid-rise.

## Installing and going back
See [INSTALL.md](INSTALL.md). **A 281e is two processors and needs two loads**, and the load button is not Remote Enable. To go
back, reflash [30.6C1](../30.6C1/INSTALL.md) or Buchla's own 30.6 (or 30.2) the same way, **after setting shaped generators back to LIN
and saving those presets** (see the rollback caveat in INSTALL.md).
