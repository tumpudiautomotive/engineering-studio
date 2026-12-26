# Compound DC machine

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0180.html)


Part ID: `unified:machine_dc_compound`; not run in the Studio.

## Setup
Connect series and shunt fields with documented polarity.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Φ≈Φsh±Φse; cumulative compounding raises flux with load.

## Proposed acceptance test
Compare torque at equal armature current with series field aiding and opposing; aiding torque must be higher in unsaturated region.

## Troubleshooting
Incorrect polarity causes differential compounding.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
