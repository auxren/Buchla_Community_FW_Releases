# 291e Triple Morphing Filter — Community firmware 30.1C5 (experimental, unlisted)

**Status: experimental, unlisted. Run on one 291e (loaded over JTAG, December 2026): 1 ms pulses into the CV inputs reach the filters. The card route and the other checks below have not been done.**

This build is shared by direct link only. It is not listed in the README or the release catalog, and it is not a stable release.
It will be updated here after more people have tried it.

**Based on:** the community build [30.1C2](../30.1C2/RELEASE-NOTES.md), which is based on Buchla firmware **30.1** (`291Ev301.hex`,
sha256 `669ad2921da2dce72ef4915db4c90c3259a1fbd9d6aa6f5880548c90253500a2`). Everything not listed below is byte-for-byte 30.1C2,
including all of its fixes. The module reports **30.1C5**. (30.1C3 and 30.1C4 were test builds that were never published; their
changes are included here.)

## Files
| file | what | sha256 |
|---|---|---|
| `291Ev301_30.1C5.hex` | firmware image (Intel HEX) | `d76192beb2ff06d32d9777974c42d266d275861a567073f37b7cad371355acbb` |
| `291Ev301_30.1C5.card.bin` | the same image as a 64 KB USB-Firmware-Card image | `c3090586c9a2b25ab7aad04b57036ec41a448ea8ba37962d08388685aee6245f` |

The file names keep Buchla's `291Ev301…` naming pattern because Buchla's flashing tools read the module and version from it,
so the card image's header still shows version 30.1; that is cosmetic. The card image was made with the same tool as 30.1C2's
(the tool rebuilds 30.1C2's card image byte for byte from its `.hex`).

The added code sits in the last flash page that Buchla's own update already writes (as in 30.1C2). No other flash is written,
and the preset bank is not touched by the update.

## What is new since 30.1C2 (summary)
**The 12 CV inputs are read about 6.5 times as often, so short pulses reach the filters.** In Buchla's 30.1 (and 30.1C2) the CV
inputs are read and the DACs updated only every 4.9 ms, so short pulses fed into a CV input, for example to ping a filter at high Q,
are often missed or arrive late. Details in [FIXED-BUGS.md](FIXED-BUGS.md), items 7 to 9.

| | 30.1C2 | 30.1C5 |
|---|---|---|
| CV read + DAC update, sequence stopped | every 4.9 ms | every 0.75 ms |
| CV read + DAC update, sequence running | every 4.9 ms | every 1.13 ms |
| 1 ms pulses into a CV input that reach the filter (emulator) | about 1 in 4 | all |
| 0.5 ms pulses into a CV input that reach the filter (emulator) | about 1 in 6 | about 2 in 3 |
| words clocked into the DAC chain per second, inputs still (emulator) | about 3 300 frames | about 13 frames |
| CV update held off while the panel LEDs are updated | up to about 0.5 ms (one update can be lost) | under 0.1 ms |

1. **Faster CV updates.** The full CV read and DAC update runs on every 2nd timer tick (every 3rd while the sequence runs) instead of every 12th.
   Frames 9–16 of each DAC update only ever carried no-op words and are no longer sent, and the DAC chip-select waits are
   shortened (still more than ten times what the LTC1660/LTC1665 need).
2. **DAC frames are only sent when they change.** The module keeps a copy of what it last sent to the DACs and skips frames that
   have not changed. A DAC value must move by 2 counts (of 1024) before it is sent; every second or so all frames are sent anyway,
   which also catches up any 1-count difference. With the inputs and knobs still, the DAC chain is almost silent.
3. **Shorter panel-LED update.** Updating the panel LEDs (on a sequence step, a key press or a preset change) paused the CV
   updates for about 0.5 ms; it now pauses them for under 0.1 ms.
4. **Version string** `30.1C2` → `30.1C5`.

Sound, presets, the preset format and the bus protocol are unchanged. The words sent to the DACs are the same as in 30.1C2, apart from
the 2-count deadband (at most 1 count, for at most about a second).

## Test status
**Experimental: emulator-verified, not independently reviewed, run on one module.**
- Emulator (cycle-counting C8051F121 model, the module's own code run from reset): the figures in the table above; DAC values
  compared with 30.1C2/30.1C3 for still inputs, steps, a slow ramp and noisy inputs (identical, or within 1 count inside the deadband);
  the LED routine latches the same 64 bits as before; cold boot with a preset bank keeps the presets.
- One module (Jon, Sweden): an earlier build with the same CV-speed change catches 1 ms pulses into the CV inputs, also at fast repeat
  rates. 30.1C5 was then loaded and runs. That module has no code loader, so it was programmed over JTAG; the image it ran differs from
  this one only in the version byte (it reported 30.1C3).
- **Not done:** a load through the USB Firmware Card; independent review; checks that the display, keys, encoders, LEDs and
  sequencer chase all behave as before over longer use.

If you try it: check that the module reports **30.1C5**, that keys, encoders, display and the LEDs (including the sequencer chase)
look as before, and that 1 ms pulses into a filter's CV input with high Q ring the filter every time. Reports are welcome.

## Installing and going back
See [INSTALL.md](INSTALL.md). To go back to 30.1C2, load its files from the [30.1C2 folder](../30.1C2/RELEASE-NOTES.md) the same way.
To return to stock, reflash Buchla's own 30.1 the same way.
