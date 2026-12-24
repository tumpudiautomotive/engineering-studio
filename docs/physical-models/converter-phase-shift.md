# Phase-shift converter control

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0088.html)


Historical registration: `unified:converter_phase_shift`; latest Alpha V2 unverified.

## Setup
Use isolated bridges and leakage inductance; verify phase commands.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
For ideal single-phase-shift DAB, P=V1 V2ref φ(1−abs(φ)/π)/(ωL).

## Proposed acceptance test
At zero phase shift ideal transferred power is zero; reversing phase reverses power.

## Troubleshooting
Check transformer ratio, flux balance and circulating current.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
