# MOSFET overheats

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual diagnostic exercise; This workflow was not tested on its own.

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
