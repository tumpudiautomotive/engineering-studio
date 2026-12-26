# Solver fails to converge

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual diagnostic exercise; This workflow was not tested on its own.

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
