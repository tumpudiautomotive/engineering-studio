# Single-phase induction machine

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0192.html)


Historical registration: `unified:machine_induction_single`; latest Alpha V2 unverified.

## Setup
Connect main and auxiliary winding with correctly rated phase-shift capacitor.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Auxiliary phase shift produces starting torque.

## Proposed acceptance test
Compare start with and without auxiliary branch at zero speed; correct branch must produce intended starting direction.

## Troubleshooting
Do not assume capacitor value or winding rating.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
