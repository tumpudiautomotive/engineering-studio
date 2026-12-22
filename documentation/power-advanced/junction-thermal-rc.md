# Junction thermal model

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0093.html)


Historical registration: `unified:junction_thermal_rc`; latest Alpha V2 unverified.

## Setup
Feed device dissipation into thermal RC and ambient reference.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Steady rise=P Rθ; time constant=Rθ Cθ.

## Proposed acceptance test
5 W and 4 K/W give 20 K steady rise.

## Troubleshooting
Check thermal boundary and transient impedance.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
