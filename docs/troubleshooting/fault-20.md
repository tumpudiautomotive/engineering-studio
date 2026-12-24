# Mechanical model unstable

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
2 kg mass, 200 N/m spring, 40 Ns/m damper. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Check units, signs and integration step. Record configuration, solver, time step and measured signals.

## Expected benchmark
10 N constant force gives 50 mm steady displacement.

## Correction
Correct damping sign and compare smaller time steps.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
