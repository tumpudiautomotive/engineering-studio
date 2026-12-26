# IGBT losses

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0203.html)


Status: workflow unverified. Not executed.

## Setup
Assume Vce(sat)=1.8 V, 10 A during conduction, duty 0.5.

## Acceptance reference
Conduction loss=9 W; add switching energy and diode recovery separately as appropriate.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Part ID
ID: `unified:switch_thermal_igbt`

Access: Component Library, at the right of the Circuit and Schematic views

Limitations: Sampled gate; implicit finite-resistance power path (behavioural); verify solver, parameter units and validity range for the actual use case.

Definition:
See the current public component entry for pins and exposed settings.
