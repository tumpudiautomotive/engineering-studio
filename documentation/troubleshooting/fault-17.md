# PMSM FOC produces wrong torque

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
PMSM, dq controller, inverter, rotor angle. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Check electrical angle, phase order and current scaling. Record configuration, solver, time step and measured signals.

## Expected benchmark
For 4 pole pairs, 0.05 Wb and 10 A peak iq, ideal surface PMSM torque 3 Nm.

## Correction
Correct angle offset and transform convention.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
