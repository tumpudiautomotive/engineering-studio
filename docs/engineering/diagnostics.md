# Automated design corrections

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0355.html)


Status: workflow unverified. Not executed.

## Setup
For 24 to 12 V buck at 50 kHz with 22 uH, request 1 A ripple.

## Acceptance reference
Ideal CCM ripple=5.45 A; recommend 120 uH minimum and check saturation, DCR and control stability. Re-run after change.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Part ID
ID: `workspace:diagnostics`

Access: Results → Diagnostics

Limitations: Workspace exists; complete workflow and native desktop acceptance remain separate.

Definition:
See the current public component entry for pins and exposed settings.
