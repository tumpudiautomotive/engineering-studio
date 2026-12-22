# NPC neutral balancing

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0084.html)


Historical registration: `unified:npc_balance_pwm`; latest Alpha V2 unverified.

## Setup
Feed midpoint error into redundant-state selection with current polarity.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Capacitor voltage change ΔV=ΔQ/C.

## Proposed acceptance test
1 mC net charge into 1 mF gives 1 V change.

## Troubleshooting
Check correction sign and modulation limits.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
