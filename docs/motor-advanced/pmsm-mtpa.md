# PMSM maximum torque per ampere

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0064.html)


Historical registration: `unified:pmsm_mtpa`; latest Alpha V2 unverified.

## Setup
Feed torque demand and machine parameters to current-reference generator.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Minimize id²+iq² subject to torque equation.

## Proposed acceptance test
For Ld=Lq and nonzero PM flux, optimal id≈0; compare against brute-force current sweep.

## Troubleshooting
Saliency and saturation change optimum.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
