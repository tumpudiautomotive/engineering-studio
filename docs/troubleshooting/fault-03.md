# RC waveform does not settle

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual diagnostic exercise; This workflow was not tested on its own.

## Reproduce
1 kΩ, 100 µF, 5 V step. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Probe capacitor voltage and extend simulation duration. Record configuration, solver, time step and measured signals.

## Expected benchmark
3.16 V at 100 ms; 4.97 V at 500 ms.

## Correction
Check units, initial conditions and run duration.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
