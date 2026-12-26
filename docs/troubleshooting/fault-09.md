# ADC readings stuck

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual diagnostic exercise; This workflow was not tested on its own.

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
