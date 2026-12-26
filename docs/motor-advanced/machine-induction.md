# Three-phase induction machine

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0185.html)


Part ID: `unified:machine_induction`; not run in the Studio.

## Setup
Use balanced three-phase source or inverter; couple mechanical load.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
ns=120f/P; slip=(ns−n)/ns.

## Proposed acceptance test
At 50 Hz and four poles, synchronous speed is 1500 rpm; at 1450 rpm slip is 3.33%.

## Troubleshooting
Check pole count, rotor parameters and load sign.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
