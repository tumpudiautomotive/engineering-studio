# Pulse voltage generator

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0233.html)


Historical registration: `spice:pec00448ac57abe7ef6`; latest Alpha V2 unverified.

## Setup
Apply 0–5 V pulses, 1 ms period and 250 µs on-time to a resistive load.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for voltage and current, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
D=Ton/T

## Proposed acceptance test
25% duty, 1.25 V average for ideal edges.

## Troubleshooting
Check rise/fall time and pulse width convention.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
