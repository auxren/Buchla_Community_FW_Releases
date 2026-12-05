# 272e Polyphonic Tuner — Community firmware 31.0C3 (release candidate 3)

**Based on:** Buchla 272E firmware **31.0b1** (`272Ev310b1.hex`, sha256 `dd2695636cf38f575ed385cc1824752ddb19760ce741eb8dc165f140aa143a21`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) is byte-for-byte Buchla's 31.0b1. The version this build reports
(key code 22 and the module announcement on the bus) is **31.0C3**; the number is Buchla's version followed by `C` (a community build made with Claude) and a revision number, so the module always says what it is based on.

**Status: release candidate, emulator-verified and independently reviewed, not yet run on hardware.** This build replaces [31.0C1](../31.0C1/RELEASE-NOTES.md) (the only 272e build published until now). It contains two sets of changes made since 31.0C1: the bus-collision fixes of an interim build, 31.0C2 (loaded and briefly tested on one module), and a new range check on the bus Copy and Exchange commands. See [Test status](#test-status).

## Files
| file | what | sha256 |
|---|---|---|
| `272Ev310b1_31.0C3.hex` | firmware image (Intel HEX) | `b40d10297b4436ef26fc5579179020476ad2acd20b61b3db29bfd44ce8c0d950` |
| `272Ev310b1_31.0C3.card.bin` | the same image as a 64 KB USB-Firmware-Card image | `bd5ce4627127ed89ad2ef6acd10cdc2adcc76f25aed2cc06b7c0394922b3c2ca` |

The file names keep Buchla's `272Ev310…` naming pattern because Buchla's flashing tools read the module and version from it.
The card image's header therefore still shows version 31.0; that is cosmetic. The module itself reports 31.0C3.

**This image writes one flash page that Buchla's own update never writes** (addresses `0x8C00` to `0x8FFF`, which Buchla's 31.0b1 does not use; the same
loader programs other modules' images well beyond it). The module's preset flash page is not touched by the update.

## What is new compared with 31.0C1 (summary)
Details in [FIXED-BUGS.md](FIXED-BUGS.md) (items 8 to 11).

**New in 31.0C3: the bus Copy (0x07) and Exchange (0x08) commands are now range-checked.** These two preset commands carry slot numbers
(first slot, last slot, destination slot). Buchla's firmware, 31.0C1 and 31.0C2 never checked them against the 30 preset slots, so a damaged or misread
bus frame could make the module write over memory outside the preset bank, or loop forever erasing and rewriting flash until power-off. In 31.0C3 a Copy or
Exchange command whose slot numbers leave the preset bank (last slot above 29, first slot after last, or destination range running past slot 29) is ignored:
nothing is written to flash and the module simply waits for its next frame. A Copy or Exchange inside the bank behaves exactly as before.

**New in 31.0C2 (included in 31.0C3): fixes for what a 200e bus collision did to the module.**
1. After a bus message was cut short (a collision with another device, a bus error, a stop in mid-message) the module could go "deaf but sending": panel and display alive, still sending messages, but no longer answering queries from the bus, because the left-over bytes of the cut message shifted every later message. The partial message is now thrown away and the next complete message is read normally.
2. A bus send that gave up waiting now really cancels its pending start; before, that start could still fire at the end of somebody else's message.
3. Waits with no time limit that remained on the bus paths (SAVE and Copy/Exchange waiting for a stuck bus, the card BACKUP/RESTORE transfer waits, and the waits for the radio chip during tune and seek) now give up and carry on.

**This build replaces 31.0C1.** Everything 31.0C1 fixed is still fixed here. Nothing else differs from 31.0C1 except the version string.

## What 31.0C1 changed (still included)
Seven problems in 31.0b1 are fixed, all of them cases where the module could lag, freeze or lock up. Details in [FIXED-BUGS.md](FIXED-BUGS.md).
1. About 2 s of frozen display and LEDs after turning a tuner knob quickly.
2. Lag after pressing Remote or other panel controls.
3. Possible permanent lock-up when the 200e bus is slow, busy or stuck (three places).
4. A stray panel key code 23 halted the module until power-cycled.
5. A stuck panel-encoder line could freeze the whole module.
6. A burst of more than 127 panel events could wipe the whole event queue.
7. Card BACKUP / RESTORE could hang the module waiting on a stuck bus (four places).

No function, panel behaviour or preset format was changed.

## Test status
**Release candidate: emulator-verified and independently reviewed, not yet run on hardware.**
- **31.0C2's collision fixes** were loaded on one 272e on 2026-12-03 and briefly tested: in about three minutes of bus traffic with the module's Remote held repeatedly, it met six bus collisions and kept answering queries with its panel alive, where 31.0C1 stopped answering after three. That short repeat of the problem passed. The longer (five minute) run has not been done.
- **The Copy/Exchange range check (the only change from 31.0C2 to 31.0C3) has not been run on hardware.** In the software emulator, the module's own firmware code was given out-of-range Copy and Exchange commands in large numbers, including every possible combination of the three slot numbers; each was ignored with no flash write, where 31.0C2 wrote outside the bank or never returned. Commands inside the bank wrote the same data in the same order as before.
- The changes were reviewed independently of their author.
- The 31.0C1 test results (fast knob spins and bus RECALL on one module; the image booting and reporting its version) were for 31.0C1 and are not repeated for this build. Not yet run on hardware for 31.0C1 either: all four tuners and two knobs at once, every panel control and the frequency limits, SAVE/RECALL across a power cycle, BACKUP then RESTORE of the bank, and a long soak.

If you try it: after loading, check that the module reports **31.0C3**, recall and save presets as usual, and (with Remote on and polling complete sent) send one Copy inside the bank (for example slot 0 to slot 1), which should copy, and one out of range (for example first 0, last 0, destination 30), which should change nothing while the module keeps answering queries. Do not send a Copy or Exchange with last slot 255 to a module that is not running 31.0C3. Reports are welcome.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 31.0b1 the same way. To go back to 31.0C1, load its files from the [31.0C1 folder](../31.0C1/RELEASE-NOTES.md) the same way.
