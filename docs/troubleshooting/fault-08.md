# Relay chatters

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
Sensor threshold, relay coil, transistor driver. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Plot sensor voltage and relay command around threshold. Record configuration, solver, time step and measured signals.

## Expected benchmark
With 2.4 V off and 2.6 V on, 0.2 V hysteresis.

## Correction
Add hysteresis and check supply sag and flyback path.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
