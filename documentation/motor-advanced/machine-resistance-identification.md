# Machine resistance identification

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0107.html)


Historical registration: `unified:machine_resistance_identification`; latest Alpha V2 unverified.

## Setup
Lock rotor or use stationary test with controlled low DC current.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
R=ΔV/ΔI after inductive transient.

## Proposed acceptance test
At 2 V across a 1 Ω ideal winding expect 2 A; verify topology conversion for line measurements.

## Troubleshooting
Limit heating and account for inverter voltage drops.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
