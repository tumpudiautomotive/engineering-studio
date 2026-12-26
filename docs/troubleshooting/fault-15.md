# Speed controller oscillates

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual diagnostic exercise; This workflow was not tested on its own.

## Reproduce
Motor, encoder, PI controller. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Log command, feedback, error and saturation. Record configuration, solver, time step and measured signals.

## Expected benchmark
Negative feedback must reduce error after a small step.

## Correction
Check sign, reduce gains, add anti-windup and retest.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
