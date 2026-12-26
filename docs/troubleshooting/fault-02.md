# Voltage divider reads incorrectly

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual diagnostic exercise; This workflow was not tested on its own.

## Reproduce
10 kΩ upper and lower resistors, 5 V source, ADC. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Measure unloaded and loaded midpoint; check ADC reference. Record configuration, solver, time step and measured signals.

## Expected benchmark
2.5 V unloaded; 1.667 V with 10 kΩ load.

## Correction
Buffer input or reduce divider impedance within power budget.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
