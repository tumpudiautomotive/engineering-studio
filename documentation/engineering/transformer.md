# Transformer parasitics

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0210.html)


Status: historical registration; workflow unverified. Not executed.

## Setup
Use leakage inductance 100 nH and current slope 100 A/us to screen overshoot.

## Acceptance reference
L di/dt=10 V; actual ringing depends on capacitance, damping and layout.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Historical registration
ID: `unified:hf_transformer_parasitic_2`

Access: Design → Schematic → component library / unified model catalogue

Limitations: Linear conserving model; verify solver, parameter units and validity range for the actual use case.

Definition (historical):
See the current public component entry for pins and exposed settings.
