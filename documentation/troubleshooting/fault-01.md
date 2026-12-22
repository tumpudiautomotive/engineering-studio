# LED does not light

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
5 V source, 330 ohm resistor, LED, ground. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Check polarity, continuity and forward voltage. Record configuration, solver, time step and measured signals.

## Expected benchmark
With 2 V forward drop expect about 9.1 mA.

## Correction
Reverse LED or open resistor; restore polarity or continuity.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
