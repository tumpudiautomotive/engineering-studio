# Half bridge driver

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0199.html)


Part ID: `unified:switch_gate_driver`; not run in the Studio.

## Setup
Connect complementary commands, bootstrap supply, two switches and dead time.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Bootstrap droop ΔV=Q/C.

## Proposed acceptance test
100 nC from 100 nF gives 1 V droop, excluding leakage.

## Troubleshooting
Check UVLO and shoot-through interlock.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
