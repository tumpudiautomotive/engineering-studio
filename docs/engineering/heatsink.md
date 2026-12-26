# Heatsink thermal screening

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

New: [Cooling for hot parts](../gui/cooling.html): pick a heat sink for a hot part, or design your own, from the last run.

[Current component entry](../reference/0370.html)


Status: workflow unverified. Not executed.

## Setup
Use 10 W, ambient 40 C, Rjc=1, Rcs=0.5, Rsa=3 K/W.

## Acceptance reference
Steady junction temperature=85 C under lumped assumptions; check airflow and transient limits.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Part ID
ID: `analysis:02:thermal-heatsink-screen`

Access: Engineering → Engineering tools → Thermal, EMC and control analysis → thermal heatsink screen

Limitations: Standalone analysis; not live coupling or certified EMC. Sample values are not validated product specifications.

Definition:
See the current public component entry for pins and exposed settings.
