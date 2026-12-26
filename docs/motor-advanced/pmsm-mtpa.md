# PMSM maximum torque per ampere

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0064.html)


Part ID: `unified:pmsm_mtpa`; not run in the Studio.

## Setup
Feed torque demand and machine parameters to current-reference generator.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Minimize id²+iq² subject to torque equation.

## Proposed acceptance test
For Ld=Lq and nonzero PM flux, optimal id≈0; compare against brute-force current sweep.

## Troubleshooting
Saliency and saturation change optimum.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
