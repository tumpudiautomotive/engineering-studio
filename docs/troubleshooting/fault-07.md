# Half bridge shoot-through

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
Complementary PWM, gate driver, two MOSFETs. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Observe both gate-source voltages and DC link current. Record configuration, solver, time step and measured signals.

## Expected benchmark
No simultaneous commanded on-state; actual dead time must exceed switching overlap.

## Correction
Add interlock and validate turn-off delays.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
