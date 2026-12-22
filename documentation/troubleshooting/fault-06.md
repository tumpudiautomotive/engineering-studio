# Buck converter ripple too high

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
24 V to 12 V, 50 kHz, 120 µH, 220 µF. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Measure inductor current and output ripple in CCM. Record configuration, solver, time step and measured signals.

## Expected benchmark
1 A peak-to-peak inductor ripple; ideal capacitive ripple 11.36 mV.

## Correction
Check ESR and inductance; doubling L halves ideal current ripple.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
