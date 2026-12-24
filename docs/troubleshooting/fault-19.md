# Solver fails to converge

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual diagnostic exercise; Individual workflow not verified in candidate 05.

## Reproduce
Circuit with ideal sources and switching elements. Begin with a known-good configuration, save a copy, then introduce one fault at a time.

## Diagnose
Check reference nodes, floating nets and contradictory ideal constraints. Record configuration, solver, time step and measured signals.

## Expected benchmark
Simple grounded resistor circuit solves before adding switching network.

## Correction
Add physically justified parasitics; reduce step size and isolate failing subcircuit.

## Retest
Restore the baseline and repeat with identical settings. Record actual versus expected, tolerance justified by model fidelity, and pass/fail. If the required component or engine is unavailable, mark blocked rather than passed.
