# Buchla Community FW Releases

Community-maintained firmware builds for Buchla 200e modules. This repository holds **releases only**:
the firmware images, their checksums, and the documentation for each release.

> **Notice (2026-12-04): bus Copy/Exchange commands can damage flash.** The 200e bus preset commands Copy (0x07) and
> Exchange (0x08) carry slot numbers that stock Buchla firmware never range-checks, and neither do the community builds
> listed below except **227e 30.1C2**. A corrupted bus frame (for example one cut short by bus noise or a misbehaving
> device) can be read as one of these commands by every module that has **Remote** enabled. Depending on the module it can
> rewrite presets outside the bank or wipe the bank, overwrite calibration data (for example the 259e factory calibration),
> or loop forever erasing and rewriting flash until power-off. On the **223A/223M, 291e, 250e, 225e, 261e and 206e/207e**
> it can overwrite the module's startup code, which can leave the module unable to boot.
>
> Until fixed builds are listed here: turn **Remote off** on modules when you are not using bus preset functions, avoid
> sending bus MIDI (for example a MIDI-to-bus thru) on a busy bus, and keep preset and calibration backups. Builds with
> range checks are being prepared and tested; each will be added to the table below when published.

| Module | Release | Based on | Status |
|---|---|---|---|
| 272e Polyphonic Tuner | [31.0C1](272e/31.0C1/RELEASE-NOTES.md) | Buchla 272E **31.0b1** | release candidate |
| 257e Control Voltage Processor | [30.2C1](257e/30.2C1/RELEASE-NOTES.md) | Buchla 257E **30.2** | pre-release (release candidate 1), flashed on one module 2026-11-19; the fixes themselves **not yet checked on hardware**; loading erases the module's presets |
| 259e Twisted Waveform Generator | [31.2C3](259e/31.2C3/RELEASE-NOTES.md) (Original wavetables at power-up, choice remembered) | Buchla 259E **31.2** | release candidate, tested on hardware 2026-10-20 ([31.2C2](259e/31.2C2/RELEASE-NOTES.md), [31.2C1](259e/31.2C1/RELEASE-NOTES.md)) |
| 210e Control & Signal Router | [30.5AC1](210e/30.5AC1/RELEASE-NOTES.md) | Buchla 210E **30.5A** | release candidate, **not yet run on hardware** |
| 225e MIDI Decoder / Preset Manager (225E MIDI processor) | [30.9C1](225e/30.9C1/RELEASE-NOTES.md) | Buchla 225E **30.9** | release candidate, **not yet run on hardware** |
| 225e MIDI Decoder / Preset Manager (225S storage processor) | [32.3C1](225s/32.3C1/RELEASE-NOTES.md) | Buchla 225S **32.3** | release candidate, **not yet run on hardware** |
| 226h Control Voltage Processor | [30.1C1](226h/30.1C1/RELEASE-NOTES.md) | Buchla 226H **30.1** | release candidate, **not yet run on hardware** |
| 227e System Interface | [30.1C2](227e/30.1C2/RELEASE-NOTES.md) | Buchla 227E **30.1** | pre-release (release candidate 2) adding pan mode on the swirl inputs, **tested on hardware**: loaded on one module 2026-11-04, pan mode and its preset save checked and working (the notes list what is not yet verified); replaces [30.1C1](227e/30.1C1/RELEASE-NOTES.md) (flashed on one module 2026-10-20) |
| 250e Dual Arbitrary Function Generator | [30.6C1](250e/30.6C1/RELEASE-NOTES.md) | Buchla 250E **30.6b1** | release candidate, **not yet run on hardware** |
| 251e Quad Sequential Voltage Source | [30.7C3](251e/30.7C3/RELEASE-NOTES.md) | Buchla 251E **30.7** | pre-release (release candidate 3), **partly tested on hardware**: 2 of 11 sequencer checks passed (on an earlier build with the same sequencer code), the calibration code has been loaded and measured against but never used to write a calibration; replaces [30.7C2](251e/30.7C2/RELEASE-NOTES.md) and [30.7C1](251e/30.7C1/RELEASE-NOTES.md) |
| 252e Polyphonic Rhythm Generator | [30.2C1](252e/30.2C1/RELEASE-NOTES.md) | Buchla 252E **30.2** | release candidate, **not yet run on hardware** |
| 260e Duophonic Pitch Class Generator | [30.1C1](260e/30.1C1/RELEASE-NOTES.md) | Buchla 260E **30.1** | release candidate, **not yet run on hardware** |
| 267e Dual Random Voltage Generator | [30.1C1](267e/30.1C1/RELEASE-NOTES.md) (external c.v. <-> random mix pot saved and recalled with presets) | Buchla 267E **30.1** | release candidate, flashed and checked on one module 2026-11-19; loading erases the module's presets. **Do not install on a module that reports 30.2** |
| 291e Triple Morphing Filter | [30.1C1](291e/30.1C1/RELEASE-NOTES.md) | Buchla 291E **30.1** | release candidate, **not yet run on hardware** |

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

Each release folder contains `RELEASE-NOTES.md`, `FIXED-BUGS.md`, `KNOWN-ISSUES.md`, `INSTALL.md`, the images and a `SHA256SUMS` file.
