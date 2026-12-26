# Switching loss estimation

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0092.html)


Part ID: `unified:device_loss_estimator`; not run in the Studio.

## Setup
Supply operating current, voltage, frequency and device energy data.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Psw=fs(Eon+Eoff).

## Proposed acceptance test
100 µJ total at 50 kHz gives 5 W.

## Troubleshooting
Avoid extrapolating beyond datasheet conditions.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
