# ADC readings stuck

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
Potentiometer, MCU ADC, 3.3 V reference. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Check pin mode, ground, reference and sample trigger. Record configuration, solver, time step and measured signals.

## Expected benchmark
Ideal 12-bit midpoint approximately 2048.

## Correction
Correct channel mapping or ADC configuration.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
