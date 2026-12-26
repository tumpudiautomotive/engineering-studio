# SynRM maximum torque per ampere

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0099.html)


Part ID: `unified:synrm_mtpa`; not run in the Studio.

## Setup
Generate dq references for positive reluctance torque.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
For constant inductances, id=iq maximizes positive torque at fixed current when Ld>Lq.

## Proposed acceptance test
At 10 A vector magnitude expect id=iq≈7.071 A.

## Troubleshooting
Saturation shifts optimum.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
