# Battery charger never enters CV

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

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
