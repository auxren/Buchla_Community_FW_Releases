# Fixed bugs and changes — 259e 31.2C10

31.2C10 contains everything in [31.2C9](../31.2C9/FIXED-BUGS.md) and adds:

## Presets and calibration were erased when coming back from 31.3
**Symptom.** Loading a 31.2 firmware on a module that had run 31.3 reset all 30 presets and the factory calibration to defaults.
**Cause.** 31.3 marks the module when it converts the presets. Older 31.2 firmware does not know that mark and takes the module for a blank one.
**Fix.** The mark is recognised and set back. Nothing is erased. A module that really is blank is still set up as before.

## Presets saved by 31.3 are converted when recalled
31.3 stores pitch in a different form. 31.2C10 recognises such a preset and converts it as it is recalled. The stored preset changes only when
you save it again.
