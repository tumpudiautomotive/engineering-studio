# GaN FET losses

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0202.html)


Status: workflow unverified. Not executed.

## Setup
Check reverse conduction, output capacitance energy and gate voltage limits; use device-specific model.

## Acceptance reference
At 20 uJ total switching energy and 100 kHz, switching loss=2 W; avoid double counting Coss energy.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Part ID
ID: `unified:switch_gan`

Access: Component Library, at the right of the Circuit and Schematic views

Limitations: Sampled gate; implicit finite-resistance power path (behavioural); verify solver, parameter units and validity range for the actual use case.

Definition:
See the current public component entry for pins and exposed settings.
