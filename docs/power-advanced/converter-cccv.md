# CC-CV converter stability

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0086.html)


Part ID: `unified:converter_cccv`; not run in the Studio.

## Setup
Connect current and voltage loops to converter and battery model; include saturation and anti-windup.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Ideal charging power=V I.

## Proposed acceptance test
At 12 V and 5 A expect 60 W; current must taper after voltage limit.

## Troubleshooting
Check loop interaction, overshoot and battery protection.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
