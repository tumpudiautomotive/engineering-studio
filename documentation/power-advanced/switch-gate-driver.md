# Half bridge driver

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0199.html)


Historical registration: `unified:switch_gate_driver`; latest Alpha V2 unverified.

## Setup
Connect complementary commands, bootstrap supply, two switches and dead time.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Bootstrap droop ΔV=Q/C.

## Proposed acceptance test
100 nC from 100 nF gives 1 V droop, excluding leakage.

## Troubleshooting
Check UVLO and shoot-through interlock.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
