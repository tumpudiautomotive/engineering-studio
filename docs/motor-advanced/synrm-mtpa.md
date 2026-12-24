# SynRM maximum torque per ampere

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0099.html)


Historical registration: `unified:synrm_mtpa`; latest Alpha V2 unverified.

## Setup
Generate dq references for positive reluctance torque.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
For constant inductances, id=iq maximizes positive torque at fixed current when Ld>Lq.

## Proposed acceptance test
At 10 A vector magnitude expect id=iq≈7.071 A.

## Troubleshooting
Saturation shifts optimum.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
