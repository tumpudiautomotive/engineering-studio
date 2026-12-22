# Converter fault latch

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0094.html)


Historical registration: `unified:converter_fault_latch`; latest Alpha V2 unverified.

## Setup
Connect overcurrent and overvoltage comparators to PWM inhibit and manual reset.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
A latched fault persists after stimulus clears until valid reset.

## Proposed acceptance test
Inject overcurrent; PWM remains disabled after fault clears and until reset.

## Troubleshooting
Check reset priority and safe startup.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
