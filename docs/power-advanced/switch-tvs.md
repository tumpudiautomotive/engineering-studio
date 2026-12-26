# TVS clamp

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0206.html)


Part ID: `unified:switch_tvs`; not run in the Studio.

## Setup
Connect across protected node with source impedance and transient source.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Pulse energy=integral of clamp voltage times current.

## Proposed acceptance test
At 40 V and 5 A for 10 µs expect 2 mJ.

## Troubleshooting
Check dynamic clamp voltage and pulse rating.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
