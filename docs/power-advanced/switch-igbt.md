# IGBT switching

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0197.html)


Part ID: `unified:switch_igbt`; not run in the Studio.

## Setup
Use rated gate drive and antiparallel diode with inductive load.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Pcond≈Vce(sat) I D for constant current.

## Proposed acceptance test
At 2 V, 10 A and D=0.5 expect 10 W.

## Troubleshooting
Check tail current and turn-off overshoot.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
