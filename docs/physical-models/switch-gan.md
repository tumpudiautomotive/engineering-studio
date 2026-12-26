# GaN FET

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0202.html)


Part ID: `unified:switch_gan`; not run in the Studio.

## Setup
Use compatible driver and short gate loop; compare reverse conduction.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Switching loss≈(Eon+Eoff)fs.

## Proposed acceptance test
20 µJ total at 100 kHz gives 2 W.

## Troubleshooting
Do not assume silicon body-diode behavior.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
