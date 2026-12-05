# 252e Polyphonic Rhythm Generator — Community firmware 30.2C3 (beta)

**Based on:** Buchla 252E firmware **30.2** (`252Ev302.hex`, Buchla download dated 2019-06-04, sha256
`c159c03beeded16e2e1eee45a38529ec98174b6725715a91167ed6f4fdde64a6`).
Everything not listed under [Fixed bugs](FIXED-BUGS.md) or below is byte-for-byte Buchla's 30.2. The version this build reports
(the panel's version announcement on the bus) is **30.2C3**; the number is Buchla's version followed by `C` (a community build made with Claude) and a revision number, so the module always says what it is based on.

**Status: beta for bench testers. Emulator-verified, not yet run on hardware, not yet independently reviewed.** See [Test status](#test-status).

## Files
| file | what | sha256 |
|---|---|---|
| `252Ev302_30.2C3.hex` | firmware image (Intel HEX) | `b34063e0e7d3a9207c86839a86b904c5c701499bf86b520965992836ab8fabb9` |
| `252Ev302_30.2C3.card.bin` | the same image as a 224 KB firmware-card image (the larger card layout used by the 200e's 32-bit modules) | `10e268cefcf3c80ecb024dc62be0887ca9e6760ffe98fd7ab99730f80f059436` |

The file names keep Buchla's `252Ev302…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.2; that is cosmetic. The module itself reports 30.2C3.

The image writes only flash pages that Buchla's own 30.2 update already writes. The preset bank is not touched by the update.

## What is new in 30.2C3

### Store and recall presets from the panel, without a preset manager
With no preset manager connected (more exactly: when no preset manager has polled the module since power-up):

| gesture | result |
|---|---|
| hold **Remote Enable** | the pattern-number display shows the current preset number (1–30) |
| hold Remote Enable and turn the **pattern encoder** | steps through presets 1–30 (stops at both ends) |
| release Remote Enable after turning | loads the selected preset |
| keep holding Remote Enable for **3 seconds** (from the press, or from the last turn) | saves the current pattern into the selected preset (or into the current preset if you didn't turn); all LEDs twinkle for 2 seconds to confirm, then the panel shows its normal state |
| tap Remote Enable (no turn) | nothing |

**Changed from Buchla's 30.2: a tap of Remote Enable no longer saves.** In 30.2 a tap saved to the current preset, which was easy to do by
accident. Saving now takes the 3-second hold.

With a preset manager (225e, 206e…) on the bus, Remote Enable, its hold, the pattern encoder and bus STORE/RECALL behave exactly as in 30.2C2.

### A twinkle at power-up
Every time the module powers up, all LEDs twinkle at random for about 5 seconds, then show the loaded preset. It is the sign that the
module runs community firmware. The module works normally during the twinkle; only the LEDs are taken over.

## Still included
- **From 30.2C2:** bus Copy (0x07) and Exchange (0x08) commands are range-checked: a command whose slot numbers leave the 30-slot
  bank is ignored instead of writing over memory outside the bank. Same rule as 30.2C2, rebuilt to fit next to the new code.
- **From 30.2C1:** fast knob turns keep producing steps; a second tap on a lockout-protected button within 0.2 s now registers.

Details in [FIXED-BUGS.md](FIXED-BUGS.md). Sound, CV outputs, the preset format, the bus protocol and card BACKUP/RESTORE are unchanged.

## Test status
**Beta: emulator-verified only.**
- The module's own firmware code was run in a software emulator, stock beside 30.2C3: the Remote Enable / encoder sequences
  (select, recall, save, clamping at 1 and 30, tap, a preset manager appearing mid-hold, the polled case unchanged), the LED frames
  (identical to stock outside the twinkles, twinkling for 5 s from power-up and 2 s after a save), and the Copy and Exchange
  routines for 1,728 combinations of slot numbers each (in range: the same flash writes as before; out of range: none).
- It has **not** been flashed to a module, and has not yet been reviewed by anyone other than its author.
- Not yet confirmed on hardware: that the encoder used for selecting is the one you expect, how the twinkle looks on the panel, the
  3-second timing, and that saves and recalls from the panel reach flash.

### Please check
1. After loading, the LEDs twinkle for about 5 seconds, and the module reports **30.2C3** (with a preset manager attached).
2. Without a preset manager: hold Remote Enable — the pattern-number display shows **1**. Turn the pattern encoder: 1…30, stops at the ends.
3. Make a pattern, hold Remote Enable, turn to 5, keep holding 3 s: the LEDs twinkle for about 2 s, then the panel is as before.
4. Change the pattern, hold Remote Enable, turn to 5, release at once: the saved pattern comes back. Power-cycle and do it again: still there.
5. Tap Remote Enable: nothing is saved.
6. Save while a rhythm is running and note any hiccup.
7. With a preset manager polling: Remote Enable, STORE and RECALL as before.

Please report which encoder you turned, what the display showed, and anything that surprised you.

## Installing and going back
See [INSTALL.md](INSTALL.md). To return to stock, reflash Buchla's own 30.2 the same way.
To go back to 30.2C2, load its files from the [30.2C2 folder](../30.2C2/RELEASE-NOTES.md) the same way.
