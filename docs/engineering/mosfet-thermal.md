# Electrothermal silicon MOSFET

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0200.html)


Status: workflow unverified. Not executed.

## Setup
Use 5 A RMS during conduction, 10 mOhm Rds(on), duty 0.5; add switching loss separately.

## Acceptance reference
Conduction loss=0.125 W at assumed resistance; use temperature-dependent resistance and actual switching waveforms for total loss.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Part ID
ID: `unified:switch_thermal_mosfet`

Access: Component Library, at the right of the Circuit and Schematic views

Limitations: Sampled gate; implicit finite-resistance power path (behavioural); verify solver, parameter units and validity range for the actual use case.

Definition:
See the current public component entry for pins and exposed settings.
