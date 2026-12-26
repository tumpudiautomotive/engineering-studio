# Wound-field DC machine

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0179.html)


Part ID: `unified:machine_dc_field`; not run in the Studio.

## Setup
Separate field and armature supplies; couple shaft to inertia and load.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
E=kΦω; T=kΦIa. At fixed flux, doubling armature current doubles torque.

## Proposed acceptance test
Sweep armature current at fixed flux; compare torque ratio to 2 within 5% in linear region.

## Troubleshooting
Field loss can cause overspeed; impose speed limit.

## Definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
