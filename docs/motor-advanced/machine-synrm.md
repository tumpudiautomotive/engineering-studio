# Synchronous reluctance machine

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0184.html)


Historical registration: `unified:machine_synrm`; latest Alpha V2 unverified.

## Setup
Use three-phase inverter, rotor position and dq current control.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
T=1.5p(Ld−Lq)id iq.

## Proposed acceptance test
At p=2, Ld−Lq=0.01 H and id=iq=5 A peak, expect 0.75 Nm within 5%.

## Troubleshooting
Zero id or iq gives zero ideal torque.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
