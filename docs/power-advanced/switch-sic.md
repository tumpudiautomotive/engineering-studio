# SiC MOSFET

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0201.html)


Part ID: `unified:switch_sic`; not run in the Studio.

## Setup
Use device-specific gate voltage and low-inductance commutation loop.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Overshoot ΔV=L di/dt.

## Proposed acceptance test
20 nH at 2 A/ns gives 40 V overshoot.

## Troubleshooting
Check model capacitances and gate limits.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
