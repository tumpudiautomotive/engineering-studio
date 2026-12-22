# Op amp output saturates

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
Noninverting gain 11, 1 V input, ±5 V rails. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Compare requested output with supply and output swing. Record configuration, solver, time step and measured signals.

## Expected benchmark
11 V ideal demand cannot be delivered.

## Correction
Reduce gain or input; check common-mode limits.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
