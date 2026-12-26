# Fixed bugs and changes — 259e 31.2C9 (relative to Buchla 31.2)

31.2C9 contains everything in 31.2C3 and adds, in order of importance, the items below. 31.2C4 to 31.2C8 were never published; their
changes are described here.

## 5. A cut-short bus frame could be read as another command and rewrite flash (new since 31.2C3; 31.2C8)
**Symptom.** On a bus where frames are sometimes cut short (noise, a master that stops mid-frame), the module could read the
leftover bytes as a different command. The case worked out in the emulator: a bus-MIDI note frame cut after 3 bytes was read as the
Exchange command (0x08) with slot arguments 0, 34 and 15, which swaps slot *i* with slot *i + 15* for 35 slots, erasing and rewriting
about 53 KB of the preset area (the bank and about 20 "slots" beyond it) on every such event. With a cut after 4 bytes the same command
fired on the third MIDI frame afterwards. Other cut lengths left the receive ring out of step, so later frames were lost or misread. The
calibration page and the user-table area were not reachable by that event, but a worse misparse (an unbounded Copy or Exchange)
reached them in the emulator. Also on the stock 31.2: Copy (0x07) and Exchange (0x08) never range-checked their slot numbers at all.
**Fix.** Four changes, all in the bus receive path, working together:
1. *Ring rollback.* The module remembers where each frame started in its receive ring. If the bus ends a frame early (stop, bus
   error, a not-acknowledged byte, a new start), the partial frame is taken back out, so the ring only ever holds complete frames.
2. *Pop bound.* A frame's length byte must fit in the complete bytes actually received; otherwise nothing is taken and the
   incomplete data is dropped.
3. *Frame check before dispatch.* A frame whose length or source does not fit its command is dropped: RECALL and SAVE must be 4
   bytes, Copy 7, Exchange 6, card BACKUP / RESTORE 7, bus MIDI 7 or 8, all from source 0x22. Other commands are not length-checked
   (the argument-less ones accept any length of 3 or more), so a preset manager is not locked out.
4. *Slot bounds.* RECALL and SAVE with a slot of 30 or more are ignored. Copy and Exchange are carried out only if the first slot is not
   after the last, the last slot is at most 29, and the destination range ends at slot 29 or before. Anything else is ignored whole:
   nothing is written. Valid frames behave exactly as before.
**What you may notice.** A hand-made frame (for example from a raw-frame command) with a wrong length byte, a wrong source or a slot
outside the bank now does nothing and there is no error reply (the bus command has none). A frame split over two bus transactions is
now discarded. Every frame sent by the Xenomorpher, the WPM, the Bus Buccaneer and Buchla's preset managers was already the right
length. **Correction (2026-12-26):** MIDI from a 225e names no sender, so this build drops it. Fixed in
[31.2C11](../31.2C11/RELEASE-NOTES.md).
**Verification.** 212 emulator checks against the module's own receive interrupt, ring pop and dispatcher, which fail on 31.2C6 and
31.2C7 and pass here; eight mutation checks (each fix removed in turn makes its section fail). Hardware: see the
[release notes](RELEASE-NOTES.md#test-status); the range check itself has not been exercised on a 259e.

## New: timbre scan mode (from 31.2C7; gesture moved to MOD TYPE + TIMBRE in 31.2C9)
**What.** A performance mode. While it is on, the MORPH knob, MORPH CV input and its attenuator no longer set the green / red blend:
they choose a position among timbres 1 to 5 of the side TIMBRE edits (MORPH at minimum is position 1, at maximum position 5; no
wrap-around) and glide linearly between neighbours with about 10 ms of smoothing. An LFO into MORPH CV sweeps through the timbres; a
sequencer steps through them; with user tables on positions 4 and 5 the scan passes through them too. The other side is not heard
while the mode is on. WARP, calibration, tuning and the principal oscillator's pitch are unchanged.
**Gesture.** Hold **MOD TYPE and TIMBRE** together for about 3 seconds (press the second button within about 0.4 s of the first);
the mode toggles once per hold. While both are held neither button does its own action (no modulation-destination step, no timbre
step, no side switch), and releasing either one restarts the count. In 31.2C7 and 31.2C8 the gesture used the SYNC button with TIMBRE,
which did not work as intended on a real module: the other button's release click stepped a modulation setting. In 31.2C9 SYNC + TIMBRE
does what it does in stock again.
**While the mode is on.** A TIMBRE click does nothing; a TIMBRE hold switches the scanned side; MOD TYPE's click still steps its
destination. The MORPH LEDs breathe slowly (about one second per cycle) instead of showing MORPH; the TIMBRE LED of the scanned side
follows the scan. Entering, leaving, switching sides, and a recall that changes the mode go through a short crossfade, so there are no
clicks at the edges.
**Presets.** The mode is stored in two bytes of the preset (offsets 24 and 25: `53 01` on, `7F FF` off). A preset saved with the mode
on enters it on recall and at power-up (preset 0 is the power-up preset). SAVE while the mode is on stores the timbres you edited,
not the scanned position. Stock 31.2 and 31.2C1 to 31.2C3 ignore the two bytes, so such a preset plays there with MORPH as a blend.
**Cost.** With the mode off the sound and panel are those of 31.2C6. Every audio-interrupt path stays within the stock worst-case time
(emulator figures: 1282 of 1495 cycles per sample).

## New: user CV calibration of the pitch inputs (from 31.2C4; reply-buffer fix in 31.2C5)
**What.** The module can hold a gain and an offset for each of its two pitch inputs (principal pitch and modulation pitch), stored by a
program that measures the module and sends the record over the bus. With a valid record both inputs use
`clamp(((x * gain) >> 16) + offset, 0, 0x7FFF)` instead of the baked-in scaling, and the power-up button-1 offset calibration no
longer affects pitch while a record is valid. With no valid record the module runs exactly the 31.2C3 code on the pitch paths.
**Storage.** Eight record slots of 32 bytes at `0xD300` to `0xD3FF` in the calibration page; a commit programs the next unused slot
byte by byte and never erases the page, so a power loss cannot blank the area that holds the preset-initialisation markers. A record is
checked at power-up (magic, format, module, channel count, CRC); a damaged one is ignored and the newest valid one wins. After eight
commits the module refuses another unless the sender sets the compaction flag, which rewrites the page (the only path that erases it;
the sender must confirm with the owner and take a preset backup first). A new record equal to the active one is not written again.
**31.2C5 fix.** In the unpublished 31.2C4, READ of the stored record returned two wrong bytes in every 8-byte chunk because the
reply buffer overlapped variables of the module's own send routine. The buffer moved; the read-back was verified on a module
(all 30 bytes identical to the stored record).
**Not claimed.** That a particular calibrated record makes the module track pitch better has not been established in this release;
the feature only provides the mechanism and its checks.

## New: custom transfer tables over the bus (from 31.2C6)
**What.** Two user table slots (2048 signed 16-bit entries each, the factory format), sent over the bus into RAM, checked by CRC and
written to flash at `0xE000` or `0xF000`; and a map that lets each of timbres 1 to 4 on each side play any of the 14 factory tables
(including the six original-259e tables the Twisted firmware never uses) or a user slot. Changing the map is immediate and costs no
flash; SAVE makes it the power-up state (a journal at `0xD400` to `0xD7FF`, 32 records, one page erase when full); RESET returns to
factory. Timbre 0, a / b / c, Twisted / Original mode, WARP, MORPH, presets and the calibration are unchanged; a preset stores timbre
numbers, not tables, so an existing preset plays whatever the map puts on its timbre numbers.
**Safety.** The erase and write addresses are constants in the code; no bus byte reaches an address. The emulator test fills the
presets, calibration page and journals with random data and checks they are byte-identical after every frame and boot.
**Needs a sender.** Nothing happens unless a program sends the table commands (command 0x0C, READ 0x10 to 0x13).

## Version
The module reports **31.2C9** in the version announcement it sends from the panel.

---

# From 31.2C3 and earlier (unchanged)

## New in 31.2C3: the Twisted / Original choice is remembered
**What.** Power up holding **TIMBRE** until the LEDs come on: Original tables, and the module remembers it. Power up holding
**SHAPE** the same way: Twisted, remembered. A normal power-up, or one with both buttons held, comes back in the mode you last
chose; a module that has never been told is Twisted, as before.
**How.** The choice is one byte in the module's calibration area, which Buchla's firmware never clears and which a firmware
update does not touch. Each change writes the next unused byte of a 1008-byte strip rather than erasing anything, so there is
never a moment when the calibration area is blank; a power loss during the write cannot trigger the firmware's "reinitialise
everything" path and cannot cost you your presets (a preset SAVE, by contrast, has always erased and rewritten its whole bank).
After about a thousand changes the strip is full and the last choice stays.
**The hold itself** is swallowed, as in 31.2C2: holding TIMBRE or SHAPE at power-up does not step the timbre or change the
waveform.

## From 31.2C2: Original wavetables at power-up
**What.** Hold the **TIMBRE** button while powering the system up, and keep holding it until the module's LEDs come on
(about a second). The module then runs with the a, b and c timbre positions pointing at the six factory transfer tables that
the Twisted firmware leaves unused: three per side, the tables of the original 259e Complex Waveform Generator. They are
ordered a, b, c on each side in the order they sit in the module's memory, which may not be the order the original panel
printed; listen and tell us.
**In that mode.** a, b and c behave like the numbered timbres: Warp folds the sine through the table, Morph crossfades, and
the FM knobs and inputs are FM (on Twisted they become table scanners for a, b and c). The memory-scan indication is off.
Timbres 1 to 5 are exactly as before.
**Back to Twisted.** Power up holding SHAPE (remembered). With both buttons held nothing changes.
**Presets.** A preset only stores the timbre number. A preset saved on "a" plays the original table in Original mode and the
memory scan in Twisted mode. Nothing in the preset bank changes.
**The hold itself** is swallowed: holding TIMBRE at power-up does not step the timbre or switch the green/red side.

## 1. Panel freezes permanently if the bus master stops acknowledging while polling (from 31.2C1)
**Symptom.** With the module in polling mode (a preset manager had started polling), unplugging or resetting the manager
and then touching a knob or button could leave the module with dead knobs, dead buttons and no response to bus commands.
The sound kept playing. Only a power cycle recovered it.
**Cause.** Every knob or button edit in polling mode sends a short reply on the bus. If nobody acknowledges that reply, the
module retried it forever and waited for it to finish with no time limit. The same unlimited wait was used before every bus
transmission and in the panel's bus re-initialisation.
**Fix.** A reply that is not acknowledged is now dropped, and repeated loss of the bus to another master gives up after a
generous number of attempts. Every wait on the bus is limited to about one second; on timeout the module resets its bus
interface, as it already does for an unknown bus state, reports the failure through the normal status path, and carries on.
When the master returns, the bus works again without a power cycle.

## 2. A knob edit could reach the sound engine half-updated (from 31.2C1)
**Symptom.** Very occasionally while turning a knob: a brief blip in pitch, warp or morph; or, after a long session, one
parameter sitting slightly away from where the knob and preset said it should be.
**Cause.** Knob values and parameters are two-byte quantities, written by the panel and read by the audio engine without
protection against the two sides interleaving. Because the knobs work relatively, a wrong knob reading was folded into the
parameter permanently.
**Fix.** The two accesses on the knob path are now indivisible.

## 3. A bus message could delay the audio engine (from 31.2C1)
**Symptom.** A faint crackle during bus traffic, if audible at all.
**Cause.** The bus interrupt had the same priority as the audio engine's sample interrupt.
**Fix.** The bus interrupt now runs below the audio interrupt. Bus timing is unaffected.

## 4. Short button taps were lost (from 31.2C1)
**Symptom.** A quick tap on Remote (or another button) sometimes did nothing.
**Cause.** The panel only sampled the buttons once every 42 ms.
**Fix.** Presses are now captured between samples, so every tap registers. Holds and long presses behave exactly as before.

