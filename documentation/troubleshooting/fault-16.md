# BLDC motor fails to start

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
Three-phase inverter, Hall sensors, BLDC. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Check Hall sequence, phase order and commutation table. Record configuration, solver, time step and measured signals.

## Expected benchmark
Six valid Hall states per electrical revolution for typical 120° arrangement.

## Correction
Correct mapping for the actual motor; reject invalid states.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
