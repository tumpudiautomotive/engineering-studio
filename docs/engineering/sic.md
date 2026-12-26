# SiC MOSFET losses

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0201.html)


Status: workflow unverified. Not executed.

## Setup
Use datasheet Eon/Eoff at matching voltage, current, gate resistance and temperature. Example sum 100 uJ at 50 kHz.

## Acceptance reference
Switching loss=5 W; do not extrapolate outside characterized conditions without validation.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Part ID
ID: `unified:switch_sic`

Access: Component Library, at the right of the Circuit and Schematic views

Limitations: Sampled gate; implicit finite-resistance power path (behavioural); verify solver, parameter units and validity range for the actual use case.

Definition:
See the current public component entry for pins and exposed settings.
