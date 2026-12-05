# 251e Quad Sequential Voltage Source — Community firmware 30.7C6 (release candidate 6)

**Based on:** Buchla 251E firmware **30.7** (`251Ev307.hex`, Buchla download dated 2019-06-04, sha256
`68e7261af629b332f77c3eaad8ed06c86af1ed7a48d1d5be6a545800b3a7dab2`), through the community build
[30.7C3](../30.7C3/RELEASE-NOTES.md), whose code it contains unchanged. Everything not listed under [Fixed bugs](FIXED-BUGS.md) is
byte-for-byte Buchla's 30.7. The version this build reports (the panel's version announcement on the bus) is **30.7C6**; the number is
Buchla's version followed by `C` (a community build) and a revision number, so the module always says what it is based on.
30.7C4 and 30.7C5 were internal builds of the same code as 30.7C3; they were never published, so the numbering jumps from C3 to C6.

**Status: release candidate, independently reviewed and emulator-verified; loaded on one module on 2026-12-04: normal play, preset RECALL and SAVE, the sync-next ring on all four sequencers, and the bus Copy/Exchange range check (in-range copy and exchange correct; out-of-range destination 30, destination 72 and end slot 255 ignored with nothing written) verified on hardware; the cut-frame/short-frame handling and the calibration functions not yet exercised on hardware beyond a single truncated frame followed by a correct recall.** This build replaces [30.7C3](../30.7C3/RELEASE-NOTES.md). Partly tested on hardware; see [Test status](#test-status).

## Why this release
30.7C3 lists, under known issues, a bus command that can damage the module: the preset COPY (0x07) and SWAP / exchange (0x08) commands
do not check their slot numbers. One badly formed frame can rewrite flash beyond the preset bank, including the page that holds a
stored CV calibration record, or loop for ever rewriting flash. 30.7C6 closes that, and two other known 30.7 bugs with it.

## Files
| file | what | sha256 |
|---|---|---|
| `251Ev307_30.7C6.hex` | firmware image (Intel HEX) | `80c609bcb8060e95aadf6418f746ad71dc188ca913b46ace798c9c24cc8e103b` |
| `251Ev307_30.7C6.card.bin` | the same image as a 224 KB firmware-card image (the larger card layout used by the 200e's 32-bit modules) | `fc5cd31e8b326c8d311d5ce5a92e162471f3edca37356dbaddc93bd31f3b319a` |

The file names keep Buchla's `251Ev307…` naming pattern because Buchla's flashing tools read the module and version from it.
The module itself reports 30.7C6. A card stand-in that checks what it serves should see the card image serve 154 018 bytes with CRC-32 `dae0ca20`.

The image programs the same 113 flash pages as 30.7C3 (Buchla's 112 plus the one page of previously unused space that holds the
calibration code). The page that holds a stored calibration record is not written by the update. **The update does program the page holding the first
byte of the preset bank, as Buchla's own update and 30.7C3 do, so back up your presets before loading.** See [INSTALL.md](INSTALL.md#the-extra-flash-page).

## What changed relative to 30.7C3
Three fixes (items 19–21 of [FIXED-BUGS.md](FIXED-BUGS.md)); nothing else. Sound, sequencing, tempo, pulses, knobs, presets, BACKUP /
RESTORE and the calibration code are byte-for-byte those of 30.7C3.

19. **Bus COPY / SWAP with slots out of range are ignored.** A COPY (0x07) or SWAP (0x08) frame is carried out only if its last
    slot is at most 29, its first slot is not after its last, and the destination range ends at slot 29 or before (the 251e holds
    30 presets, 0–29). Anything else is ignored: nothing is written, and the module carries on as after any other command. Valid
    COPY and SWAP frames do exactly what they did before. There is no error reply (the bus command has none), so a preset manager
    that sent an out-of-range request sees nothing happen. No known preset manager sends one.
20. **Sync-next set on all four sequencers no longer freezes the module.** With sync-next on stage 1 of all four sequencers, entering
    one of those stages used to start the others in a ring that never ended, until the module froze and had to be powered off.
    Now each sequencer in the chain is started once, and the chain stops where it would come back to a sequencer that is already
    being started. A chain that is not a ring behaves as before. Buchla never documented what a closed ring should do; this is a
    safe stop, not a reconstruction of an intended behaviour.
21. **A short, empty or inconsistent bus frame no longer repeats the previous command.** The module now acts on a frame only when
    at least 4 bytes arrived and the frame's own length byte matches the number of bytes received. Before, an empty or cut-off
    frame (a bus glitch, an aborted transfer) re-ran the previous command with its old arguments, for example another SAVE or
    RECALL. Malformed frames (a length byte that does not match, under 4 bytes, and most over-long ones) are ignored; a few over-long
    frames, of about 21 to 33 bytes, can still pass because the receive buffer wraps, as on 30.7C3. Every frame sent by the Xenomorpher, the WPM,
    Bus Buccaneer and Buchla's preset managers already has the right length, so normal use is unaffected. **What is now ignored:** a frame typed
    by hand (for example with the Xenomorpher's raw-frame command) whose length byte is wrong or that is shorter than 4 bytes, and the WPM's short
    "V2" frames, which a 251e never understood. If a hand-made frame seems to do nothing, check its first byte: it must equal the number of bytes after it.

## Test status
**Emulator-verified, independently reviewed, and partly run on one module.**

On hardware (one module, loaded 2026-12-04):
- Normal play, and preset RECALL and SAVE, worked as usual.
- The sync-next ring on all four sequencers no longer freezes the module (checked on all four sequencers).
- The bus Copy/Exchange range check: an in-range copy and an in-range exchange gave the correct result; an out-of-range destination 30,
  destination 72 and end slot 255 were ignored with nothing written.
- A single truncated frame followed by a correct recall: the recall worked.

**Not yet exercised on hardware:** the cut-frame and short-frame handling beyond that one truncated frame, and the calibration functions
(the calibration code is unchanged from 30.7C3; see its [test status](../30.7C3/RELEASE-NOTES.md#test-status), including that no calibration record has
ever been written to a real module).

In the emulator, each fix was checked by running this image's own bytes in a model of the module's processor, against the same checks run on 30.7C3:
- COPY / SWAP: 112 out-of-range requests (including destination 30, destination 72 — the calibration page — and last slot 255)
  write nothing on 30.7C6; on 30.7C3, 66 of the same requests wrote flash or never finished (12 never finished, 22 wrote over
  the calibration record page); the other 46 (first slot after last slot) were already ignored by 30.7C3. 72 valid requests make exactly the same flash writes, in the same order, on both
  builds. The accept/ignore rule was checked on 90 720 slot combinations.
- Sync-next ring: on 30.7C3 the ring never returns; on 30.7C6 it returns after starting each sequencer once, from any of the four,
  also when a second start is simulated in the middle of the chain.
- Frames: on 30.7C3 an empty or cut-off frame repeats a RECALL, SAVE or bus clock; on 30.7C6 it does not. 3 584 correctly formed
  frames (every command byte, several lengths) give identical results on both builds.
- The full test suites of 30.7C3 (sequencer fixes and calibration) pass on the 30.7C6 bytes.

The model does not include the module's interrupts, its bus hardware or flash timing. Please report: the version after loading (30.7C6); that
presets RECALL and SAVE as usual; and, if you can send bus frames, that a valid COPY copies and an out-of-range one changes nothing.
**Do not send an out-of-range COPY or SWAP to a module that is not running 30.7C6.**

## Still not fixed
An overlapping upward COPY inside the bank (for example slots 0–5 to 2–7) still copies the first slots over the later ones. A well-formed
frame that is too short for its command (a RECALL without its slot byte) still uses an older argument byte. Once, on 2026-12-04, the
module held the bus data line for about 3 seconds when it was queried right after acting on a command; it recovered on its own and is
under investigation. JA mode stage 1 and RESTORE after a card error are as in 30.7C3. See [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

## Installing and going back
See [INSTALL.md](INSTALL.md); back up your presets first. To go back, reflash [30.7C3](../30.7C3/INSTALL.md) or Buchla's own
30.7 the same way. 30.7C6 stores nothing new in flash, so going back to 30.7C3 leaves any calibration record as it was.
