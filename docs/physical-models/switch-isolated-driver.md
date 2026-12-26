# Isolated gate driver

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0207.html)


Part ID: `unified:switch_isolated_driver`; not run in the Studio.

## Setup
Use separate isolated output supply and reference to switch source.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Propagation mismatch reduces effective dead time.

## Proposed acceptance test
For 500 ns command dead time and 100 ns mismatch expect at least 400 ns before device delays.

## Troubleshooting
Isolation withstand and CMTI require separate verification.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
