# Pulse voltage generator

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0233.html)


Part ID: `spice:pec00448ac57abe7ef6`; not run in the Studio.

## Setup
Apply 0–5 V pulses, 1 ms period and 250 µs on-time to a resistive load.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for voltage and current, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
D=Ton/T

## Proposed acceptance test
25% duty, 1.25 V average for ideal edges.

## Troubleshooting
Check rise/fall time and pulse width convention.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
