# Surface PMSM

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0183.html)


Historical registration: `unified:machine_pmsm_surface`; latest Alpha V2 unverified.

## Setup
Connect three-phase inverter and rotor angle feedback to FOC.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
T=1.5pψf iq when Ld=Lq.

## Proposed acceptance test
At p=4, ψf=0.05 Wb and iq=10 A peak, expect 3 Nm within 5% in ideal steady state.

## Troubleshooting
Check peak versus RMS current and electrical angle.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
