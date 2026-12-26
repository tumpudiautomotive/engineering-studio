# Converter fault latch

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0094.html)


Part ID: `unified:converter_fault_latch`; not run in the Studio.

## Setup
Connect overcurrent and overvoltage comparators to PWM inhibit and manual reset.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
A latched fault persists after stimulus clears until valid reset.

## Proposed acceptance test
Inject overcurrent; PWM remains disabled after fault clears and until reset.

## Troubleshooting
Check reset priority and safe startup.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
