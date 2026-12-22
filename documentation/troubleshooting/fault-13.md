# CAN messages missing

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
Two CAN nodes, transceivers and bus termination. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Check bit rate, identifiers, filters and ACK. Record configuration, solver, time step and measured signals.

## Expected benchmark
Two 120 Ω end terminators give 60 Ω unpowered bus resistance.

## Correction
Correct termination, configuration and transceiver state.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
