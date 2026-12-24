# Three-level NPC inverter

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0078.html)


Historical registration: `unified:npc_three_level`; latest Alpha V2 unverified.

## Setup
Split DC link with two capacitors; use clamping paths and valid switching states.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Ideal pole levels relative to midpoint are ±Vdc/2 and zero.

## Proposed acceptance test
400 V bus gives −200, 0, +200 V.

## Troubleshooting
Check neutral drift and illegal states.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
