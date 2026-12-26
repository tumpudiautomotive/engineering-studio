# Three-level NPC inverter

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0078.html)


Part ID: `unified:npc_three_level`; not run in the Studio.

## Setup
Split DC link with two capacitors; use clamping paths and valid switching states.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Ideal pole levels relative to midpoint are ±Vdc/2 and zero.

## Proposed acceptance test
400 V bus gives −200, 0, +200 V.

## Troubleshooting
Check neutral drift and illegal states.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
