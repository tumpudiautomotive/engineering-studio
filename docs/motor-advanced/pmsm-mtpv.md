# PMSM maximum torque per voltage

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0069.html)


Historical registration: `unified:pmsm_mtpv`; latest Alpha V2 unverified.

## Setup
Apply voltage and current constraints at high electrical speed.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
vd=Rsid−ωeLqiq; vq=Rsiq+ωe(Ldid+ψf).

## Proposed acceptance test
Check sqrt(vd²+vq²)≤Vlimit and current magnitude≤Ilimit; compare torque with feasible grid search.

## Troubleshooting
Use consistent modulation and voltage conventions.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
