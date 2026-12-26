# UART text corrupted

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual diagnostic exercise; This workflow was not tested on its own.

## Reproduce
Two UART endpoints, common ground. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Compare baud, framing and logic levels. Record configuration, solver, time step and measured signals.

## Expected benchmark
9600 baud bit period about 104.17 µs.

## Correction
Match settings and clock; avoid incompatible voltage levels.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
