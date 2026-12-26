# Schematic to PCB

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0350.html)


Status: workflow unverified. Not executed.

## Setup
Build a 24 V buck schematic; assign unique references and footprints; transfer net connectivity to layout.

## Acceptance reference
Compare every schematic net against the PCB netlist; no missing or extra connections. Verify transfer command in current build.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Part ID
ID: `workspace:pcb-editor`

Access: Design → PCB editor

Limitations: Workspace exists; complete workflow and native desktop acceptance remain separate.

Definition:
See the current public component entry for pins and exposed settings.
