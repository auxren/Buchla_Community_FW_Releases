# 281e Quad Function Generator — Community firmware 30.6C4 (release candidate 4)

> **Use the distributed card image for the tested record order.** Repacking the HEX can lose interruption protection. Verify both processors separately. The factory utility route remains untested.

**Based on:** Buchla 281E firmware **30.6** (`281E_306.hex`, Buchla download dated 2025-06-02, sha256
`fd87df27bef5ee1d59e532c18ca8edb59aa8107b4ebc10b42b022781ab711fcb`), through the community builds
[30.6C1](../30.6C1/RELEASE-NOTES.md) and [30.6C3](../30.6C3/RELEASE-NOTES.md), whose fixes, curve shapes and panel light changes it
contains unchanged. Everything not listed under [Fixed bugs](FIXED-BUGS.md) is Buchla's 30.6. The version this build reports (the module's version announcement on the bus) is **30.6C4**; the number is Buchla's version followed by `C` (a community build) and a revision number, so the module always says what it is based on.
30.6C4 follows 30.6C3 directly.

**Status: release candidate, flashed on one 281e (both processors) on 2026-12-15 and tested on hardware: both loads checked complete, the power-up self-check passed on both processors, 1,669 of 1,669 bus-MIDI notes gave exactly one envelope, about 380 preset-manager queries with no freeze (including a 3-second bus hold that froze 30.6C3), and a preset BACKUP then RESTORE of both processors came back byte-identical. The refusal pattern and a bus hold longer than 3 seconds are not yet checked on the module.** See [Test status](#test-status).

## Why this release
30.6C4 is a robustness release. It changes nothing in how the module sounds, plays, times its envelopes, shows its mode lights or
stores presets. It fixes two things seen while testing 30.6C3:
- **A freeze on a held bus.** When the module was sending on the bus (for example its answer to a preset manager's query) and
  another device held the bus, the module waited for the bus with no time limit, and stopped playing while it waited.
- **A silent incomplete load.** One load of 30.6C3 ran the new firmware but announced a blank version: part of the image had not
  been loaded, and nothing said so.

## Files
| file | what | sha256 |
|---|---|---|
| `281Ev306_30.6C4.hex` | firmware image (Intel HEX) | `cccd7b3b5a98e3869d37c9e5fd1b46ae35f2d8422ae1187c4914b028b2e40f4e` |
| `281Ev306_30.6C4.card.bin` | the same image as a 64 KB firmware-card image | `20c952362d4d66e89c26fc34ed48f82f5fdf20f77eb92817d3f5245959e79c98` |

The file names keep Buchla's `281Ev306…` naming pattern because Buchla's flashing tools read the module and version from it, so the
card image's header still shows version 30.6; that is cosmetic. The module itself reports 30.6C4. A card stand-in that checks what
it serves should see the card image serve 33 516 bytes with CRC-32 `d5fe5673`.

Loading this image does not change the module's presets. Going back to 30.6C3 is safe for presets; **before going back to 30.6C1 or
Buchla's firmware, read the [rollback caveat](INSTALL.md#rollback-caveat-set-shapes-back-to-lin-first)**, as for 30.6C3.

## What changed relative to 30.6C3
Details in [FIXED-BUGS.md](FIXED-BUGS.md#new-in-306c4).

1. **No freeze when another device holds the bus.** Before, a module that was sending while another device held the bus waited
   forever: a few seconds with a bus manager that clears a held bus, until power-off with one that doesn't. Now it gives up after
   about a quarter of a second, drops that one message and carries on playing. A preset manager that misses a reply asks again.
2. **Power-up self-check.** At every power-up the module checks its own firmware. If anything is missing or damaged (for example
   after an incomplete load), it refuses to run, and that processor's eight lights alternate in two groups of four until it is
   loaded again. A good image starts about 20 ms later than before.
3. **A card image that shows an incomplete load.** The card image is ordered so that a load that drops its first record loses
   nothing, and a load that stops early leaves the version blank (and the self-check refuses to run it).
4. **A latent bus-addressing weakness closed** on one of the two processors: a garbled bus request could make it answer when it
   should not and hold the bus. It now ignores such a request; normal messages to it are handled as before.

## Test status
**Loaded on one 281e on 2026-12-15**, both processors, from a card stand-in (a Xenomorpher serving the card image). Its card-load
check rated both loads complete, and both processors started normally, so the power-up self-check passed on both.

Tested on that module on 2026-12-15:
- **Notes:** 1,669 of 1,669 bus-MIDI notes, spread over all four channels, gave exactly one envelope each.
- **No freeze:** about 380 queries from a preset manager, to both processors, in bursts while the module was playing, with no freeze.
  During them the bus was held for 3 seconds (a hold that froze 30.6C3); the module kept playing straight through it, and the next
  query was answered.
- **Presets:** a preset BACKUP then RESTORE of both processors, read back with a second BACKUP, came back byte-identical.

**Not yet checked on the module:** the refusal pattern (it needs a deliberately damaged load) and a bus hold longer than 3 seconds.
Both were checked in the lab only.

**From 30.6C3 and 30.6C1:** the curve shapes, the mode lights and the five 30.6C1 fixes are unchanged in this build; see the
[30.6C3 test status](../30.6C3/RELEASE-NOTES.md#test-status) and the [30.6C1 test status](../30.6C1/RELEASE-NOTES.md#test-status).

Reports from anyone who flashes it are welcome, especially from a system whose bus manager does not clear a held bus.

## Installing and going back
See [INSTALL.md](INSTALL.md). **A 281e is two processors and needs two loads**, and the load button is the pair's quadrature button,
not Remote Enable. Let go of it once the load has started. After each load, read that processor's version: a blank version or the
alternating-lights refusal means load that processor again. To go back, load [30.6C3](../30.6C3/INSTALL.md),
[30.6C1](../30.6C1/INSTALL.md) or Buchla's own 30.6 (or 30.2) the same way; before going back to 30.6C1 or Buchla's firmware, set
shaped generators back to LIN and save those presets (see the rollback caveat in INSTALL.md).
