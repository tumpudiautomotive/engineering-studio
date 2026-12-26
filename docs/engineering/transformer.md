# Transformer parasitics

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0210.html)


Status: workflow unverified. Not executed.

## Setup
Use leakage inductance 100 nH and current slope 100 A/us to screen overshoot.

## Acceptance reference
L di/dt=10 V; actual ringing depends on capacitance, damping and layout.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Part ID
ID: `unified:hf_transformer_parasitic_2`

Access: Component Library, at the right of the Circuit and Schematic views

Limitations: Linear conserving model; verify solver, parameter units and validity range for the actual use case.

Definition:
See the current public component entry for pins and exposed settings.
