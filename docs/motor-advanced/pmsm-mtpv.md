# PMSM maximum torque per voltage

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0069.html)


Part ID: `unified:pmsm_mtpv`; not run in the Studio.

## Setup
Apply voltage and current constraints at high electrical speed.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
vd=Rsid−ωeLqiq; vq=Rsiq+ωe(Ldid+ψf).

## Proposed acceptance test
Check sqrt(vd²+vq²)≤Vlimit and current magnitude≤Ilimit; compare torque with feasible grid search.

## Troubleshooting
Use consistent modulation and voltage conventions.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
