# RC waveform does not settle

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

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
