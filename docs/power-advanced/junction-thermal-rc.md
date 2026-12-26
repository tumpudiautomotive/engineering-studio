# Junction thermal model

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0093.html)


Part ID: `unified:junction_thermal_rc`; not run in the Studio.

## Setup
Feed device dissipation into thermal RC and ambient reference.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Steady rise=P Rθ; time constant=Rθ Cθ.

## Proposed acceptance test
5 W and 4 K/W give 20 K steady rise.

## Troubleshooting
Check thermal boundary and transient impedance.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
