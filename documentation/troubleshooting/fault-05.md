# MOSFET overheats

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
10 A RMS through 20 mΩ MOSFET. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Probe Vgs relative to source and measure average device power. Record configuration, solver, time step and measured signals.

## Expected benchmark
2 W conduction loss before switching losses.

## Correction
Check gate drive, thermal path and switching loss.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
