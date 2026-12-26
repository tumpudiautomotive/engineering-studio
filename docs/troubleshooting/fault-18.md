# Battery charger never enters CV

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual diagnostic exercise; This workflow was not tested on its own.

## Reproduce
Cell model, CC-CV controller, converter. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Plot cell voltage, current and active limit. Record configuration, solver, time step and measured signals.

## Expected benchmark
At configured voltage ceiling current should taper with suitable cell model.

## Correction
Check voltage feedback, limits and model SOC dependence.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
