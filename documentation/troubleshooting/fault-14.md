# DC motor runs backwards

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
H bridge, DC motor, encoder. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Compare voltage polarity and encoder direction. Record configuration, solver, time step and measured signals.

## Expected benchmark
Positive command must match declared positive speed.

## Correction
Correct direction convention before closing loop.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
