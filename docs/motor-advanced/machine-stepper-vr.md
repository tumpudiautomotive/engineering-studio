# Variable reluctance stepper

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0188.html)


Part ID: `unified:machine_stepper_vr`; not run in the Studio.

## Setup
Drive independent phases in sequence with current limiting.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
T=0.5 i² dL/dθ for linear magnetic model.

## Proposed acceptance test
At i=2 A and dL/dθ=0.1 H/rad expect 0.2 Nm within 5%.

## Troubleshooting
Check phase sequence and missed steps under load.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
