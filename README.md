# Buchla Community FW Releases

Community-maintained firmware builds for Buchla 200e modules. This repository holds **releases only**:
the firmware images, their checksums, and the documentation for each release.

## Release guidance · 2026-12-29

- **Withdrawn** — [251e 30.7C1](251e/30.7C1/RELEASE-NOTES.md), also distributed as 0.rc.1. Do not flash either file. A worn CV encoder can leave the output stuck below 2 V.
- **259e** — [31.3C2](259e/31.3C2/RELEASE-NOTES.md) is the current 31.3 candidate. After any 31.3, use [31.2C10](259e/31.2C10/RELEASE-NOTES.md) for hardware-tested recovery or [31.2C11](259e/31.2C11/RELEASE-NOTES.md) for the 225e MIDI fix (awaiting hardware tests). Earlier 31.2 builds erase presets and factory calibration on a direct downgrade.
- **267e** — Manual only on confirmed 30.1 systems. Never replace 30.2. **257e** — Avoid raw factory rollback files containing the loader. Both processors lose presets on installation.
- **225E and 225S** — Card format needs bench confirmation. **281e** — Use the supplied C4 card for its protective record order and verify both processors.
- **Release candidates** are for evaluation. **Experimental** builds stay outside the catalog. **Recovery** builds address specific transitions. [Archived](archive/README.md) and withdrawn versions are excluded from ordinary downloads. No build is designated stable.
- The module catalog uses a development signature. Its development key is publicly available and cannot establish publisher identity. The table below covers modules beyond the catalog as well.

> **Notice (2026-12-04): bus Copy/Exchange commands can damage flash.** The 200e bus preset commands Copy (0x07) and
> Exchange (0x08) carry slot numbers that stock Buchla firmware never range-checks, and neither do the community builds
> below that are not listed as fixed here. A corrupted bus frame (for example one cut short by bus noise or a misbehaving
> device) can be read as one of these commands by every module that has **Remote** enabled. Depending on the module it can
> rewrite presets outside the bank or wipe the bank, overwrite calibration data (for example the 259e factory calibration),
> or loop forever erasing and rewriting flash until power-off. On the **223A/223M, 291e, 250e, 225e, 261e and 206e/207e**
> it can overwrite the module's startup code, which can leave the module unable to boot.
>
> **Builds with range checks, including historical versions** (the slot numbers are range-checked and out-of-range commands are ignored with no flash
> write; commands inside the bank behave as before): **291e 30.1C2, 250e 30.6C2, 225e 30.9C2, 260e 30.1C2, 272e 31.0C3,
> 226h 30.1C2, 252e 30.2C2, 257e 30.2C2, 267e 30.1C2, 210e 30.5AC3, 251e 30.7C6, 259e 31.2C9, 259e 31.2C10, 259e 31.2C11, 259e 31.3C1, 259e 31.3C2, 281e 30.6C1, 281e 30.6C3 and 281e 30.6C4**. **227e 30.1C2** already had the check. The ten
> builds other than the 251e, 259e and 281e are release candidates, emulator-verified and independently reviewed, **not yet run on hardware**
> (for the 272e see its table row). They
> replace the earlier builds of the same modules, which do not have the check. (The 210e build also includes a separate
> encoder change, see its release notes.) The 251e 30.7C6 is also independently reviewed and emulator-verified, and its check
> was verified on one module on 2026-12-04 (see its table row). The 259e 31.2C9 to 31.2C11, 31.3C1 and 31.3C2 were checked in the lab (the range check has not been sent to a 259e on hardware), and 31.2C9
> ran on one module with bus frames cut short and no freeze (see its table row). The 281e builds 30.6C1, 30.6C3 and 30.6C4 were each loaded
> on one module; their range check was checked in the lab and has not been sent to a module (see their table row).
>
> **Not affected:** the 225e's 225S
> storage processor (32.3C1) does not act on these commands at all. Modules with only stock Buchla firmware and no community
> build (**223A/223M, 261e, 206e/207e**) have no fix.
>
> For any module without a fixed build: turn **Remote off** when you are not using bus preset functions, avoid sending bus
> MIDI (for example a MIDI-to-bus thru) on a busy bus, and keep preset and calibration backups.

| Module | Release | Based on | Status |
|---|---|---|---|
| 272e Polyphonic Tuner | [31.0C3](272e/31.0C3/RELEASE-NOTES.md) (bus-collision fixes and Copy/Exchange range check) | Buchla 272E **31.0b1** | release candidate, emulator-verified and independently reviewed; the collision fixes (from interim 31.0C2) were loaded and briefly tested on one module 2026-12-03 and the short repro passed, the Copy/Exchange range check itself is **not yet run on hardware**; replaces [31.0C1](272e/31.0C1/RELEASE-NOTES.md) |
| 257e Control Voltage Processor | [30.2C2](257e/30.2C2/RELEASE-NOTES.md) (bus Copy/Exchange range check added) | Buchla 257E **30.2** | release candidate, emulator-verified and independently reviewed, **not yet run on hardware**; bus Copy/Exchange range check added; loading erases the module's presets; replaces [30.2C1](257e/30.2C1/RELEASE-NOTES.md) (flashed on one module 2026-11-19, its fixes not yet checked on hardware) |
| 259e Twisted Waveform Generator | [31.3C2](259e/31.3C2/RELEASE-NOTES.md) (button, panel and bus fixes, Original tables at power-up, custom wavetables, stored pitch calibration; no timbre scan mode) and [31.2C11](259e/31.2C11/RELEASE-NOTES.md) (the 31.2 line, with the timbre scan mode and the safe way back from 31.3) | Buchla 259E **31.3** and **31.2** | release candidates, **no independent review**. 31.3C2 loaded and tested on one module 2026-12-26; 31.2C11 **not yet run on hardware**. **Both fix MIDI from a 225e, which 31.2C9, 31.2C9.1, 31.2C10 and 31.3C1 ignore.** **After any 31.3 firmware, Buchla's own included, load 31.2C10 or 31.2C11 before any other 31.2 firmware: older ones erase all presets and the factory calibration.** |
| 210e Control & Signal Router | [30.5AC3](210e/30.5AC3/RELEASE-NOTES.md) (encoder values no longer skip off 0 or max, and bus Copy/Exchange range check added) | Buchla 210E **30.5A** | release candidate, emulator-verified and independently reviewed, **not yet run on hardware**; neither the encoder change nor the range check has run on a module; replaces [30.5AC1](210e/30.5AC1/RELEASE-NOTES.md) |
| 225e MIDI Decoder / Preset Manager (225E MIDI processor) | [30.9C2](225e/30.9C2/RELEASE-NOTES.md) (bus Copy/Exchange range check added) | Buchla 225E **30.9** | release candidate, emulator-verified and independently reviewed, **not yet run on hardware**; bus Copy/Exchange range check added; replaces [30.9C1](225e/30.9C1/RELEASE-NOTES.md) |
| 225e MIDI Decoder / Preset Manager (225S storage processor) | [32.3C1](225s/32.3C1/RELEASE-NOTES.md) | Buchla 225S **32.3** | release candidate, **not yet run on hardware** |
| 226h Control Voltage Processor | [30.1C2](226h/30.1C2/RELEASE-NOTES.md) (bus Copy/Exchange range check added) | Buchla 226H **30.1** | release candidate, emulator-verified and independently reviewed, **not yet run on hardware**; bus Copy/Exchange range check added; replaces [30.1C1](226h/30.1C1/RELEASE-NOTES.md) |
| 227e System Interface | [30.1C2](227e/30.1C2/RELEASE-NOTES.md) | Buchla 227E **30.1** | pre-release (release candidate 2) adding pan mode on the swirl inputs, **tested on hardware**: loaded on one module 2026-11-04, pan mode and its preset save checked and working (the notes list what is not yet verified); replaces [30.1C1](227e/30.1C1/RELEASE-NOTES.md) (flashed on one module 2026-10-20) |
| 250e Dual Arbitrary Function Generator | [30.6C2](250e/30.6C2/RELEASE-NOTES.md) (bus Copy/Exchange range check added) | Buchla 250E **30.6b1** | release candidate, emulator-verified and independently reviewed, **not yet run on hardware**; bus Copy/Exchange range check added; replaces [30.6C1](250e/30.6C1/RELEASE-NOTES.md) |
| 251e Quad Sequential Voltage Source | [30.7C6](251e/30.7C6/RELEASE-NOTES.md) (bus Copy/Exchange range check, sync-next ring bound and short-frame drop added; numbering jumps from C3 because C4 and C5 were internal) | Buchla 251E **30.7** | release candidate, independently reviewed and emulator-verified; loaded on one module 2026-12-04: normal play, preset RECALL and SAVE, the sync-next ring on all four sequencers and the bus Copy/Exchange range check verified on hardware; the cut-frame/short-frame handling and the calibration functions **not yet exercised on hardware**; replaces [30.7C3](251e/30.7C3/RELEASE-NOTES.md) (partly tested on hardware: 2 of 11 sequencer checks passed on an earlier build with the same sequencer code; the calibration code has been loaded and measured against but never used to write a calibration) |
| 252e Polyphonic Rhythm Generator | [30.2C2](252e/30.2C2/RELEASE-NOTES.md) (bus Copy/Exchange range check added) | Buchla 252E **30.2** | release candidate, emulator-verified and independently reviewed, **not yet run on hardware**; bus Copy/Exchange range check added; replaces [30.2C1](252e/30.2C1/RELEASE-NOTES.md) |
| 260e Duophonic Pitch Class Generator | [30.1C2](260e/30.1C2/RELEASE-NOTES.md) (bus Copy/Exchange range check added) | Buchla 260E **30.1** | release candidate, emulator-verified and independently reviewed, **not yet run on hardware**; bus Copy/Exchange range check added; replaces [30.1C1](260e/30.1C1/RELEASE-NOTES.md) |
| 267e Dual Random Voltage Generator | [30.1C2](267e/30.1C2/RELEASE-NOTES.md) (external c.v. <-> random mix pot saved and recalled with presets; bus Copy/Exchange range check added) | Buchla 267E **30.1** | release candidate, emulator-verified and independently reviewed, **not yet run on hardware**; bus Copy/Exchange range check added; loading erases the module's presets. **Do not install on a module that reports 30.2**; replaces [30.1C1](267e/30.1C1/RELEASE-NOTES.md) (flashed and checked on one module 2026-11-19) |
| 281e Quad Function Generator | [30.6C4](281e/30.6C4/RELEASE-NOTES.md) (no freeze when another device holds the bus while the module is sending, power-up self-check that refuses to run a damaged or incomplete load, card image ordered so that an incomplete load shows; plus the 30.6C3 curve shapes and panel light fix and the five 30.6C1 fixes, unchanged) | Buchla 281E **30.6** | release candidate; loaded on one module (both processors) 2026-12-15, both loads checked complete and the self-check passed: 1,669 of 1,669 bus-MIDI notes gave one envelope, about 380 preset-manager queries with no freeze (it kept playing through a 3-second bus hold that froze 30.6C3), and a BACKUP/RESTORE of both processors came back byte-identical; the refusal pattern and holds longer than 3 seconds **not yet checked on hardware**. **A 281e needs two loads, one per processor, holding each pair's quadrature button (not Remote Enable) and letting go once the load has started.** Go back to C1 or stock only after setting shapes to LIN. |
| 291e Triple Morphing Filter | [30.1C2](291e/30.1C2/RELEASE-NOTES.md) (bus Copy/Exchange range check added) | Buchla 291E **30.1** | release candidate, emulator-verified and independently reviewed, **not yet run on hardware**; bus Copy/Exchange range check added; replaces [30.1C1](291e/30.1C1/RELEASE-NOTES.md) |

These are community builds provided **as is, without warranty**. They are not Buchla factory firmware.
Flashing firmware can leave a module unusable until it is reflashed; keep the base firmware for your module on hand
(each release's notes say which version it was built from and how to go back).

**Never program the module's chip directly with a debug adapter** (a Silicon Labs USB Debug Adapter with SiUtil or the
Flash Programming Utility, an Atmel/Microchip JTAG tool, or any other JTAG/C2 programmer). Buchla locks the module's flash at the
factory; those tools can only get past the lock by erasing the whole chip, which destroys the module's bootloader, its factory
tables and calibration, and its presets. The files here are meant only for the USB Firmware Card route or a device that stands in
for the card, as described in each release's `INSTALL.md`.

Release candidates marked **not yet run on hardware** have been checked only in the lab; they are published for owners who can test them and report back. Each release's notes say what to check.

Version numbers are Buchla's version followed by `C` (a community build made with Claude) and a revision number:
`30.7C1` is the first community revision built on Buchla 30.7. A module reports this string on the bus when the preset manager
asks for its version, so it always says what it is based on. (Releases before 2026-10-20 were numbered `0.rc.1` / `0.rc.2`;
the images are the same except for the version string.)

Current release folders include installation and release notes, known issues, firmware and checksums. For historical builds see the [archive](archive/README.md).
