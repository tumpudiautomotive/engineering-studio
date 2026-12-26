# Phase-shift converter control

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0088.html)


Part ID: `unified:converter_phase_shift`; not run in the Studio.

## Setup
Use isolated bridges and leakage inductance; verify phase commands.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
For ideal single-phase-shift DAB, P=V1 V2ref φ(1−abs(φ)/π)/(ωL).

## Proposed acceptance test
At zero phase shift ideal transferred power is zero; reversing phase reverses power.

## Troubleshooting
Check transformer ratio, flux balance and circulating current.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
