# SiC MOSFET losses

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0201.html)


Status: historical registration; workflow unverified. Not executed.

## Setup
Use datasheet Eon/Eoff at matching voltage, current, gate resistance and temperature. Example sum 100 uJ at 50 kHz.

## Acceptance reference
Switching loss=5 W; do not extrapolate outside characterized conditions without validation.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Historical registration
ID: `unified:switch_sic`

Access: Design → Schematic → component library / unified model catalogue

Limitations: Sampled gate; implicit finite-resistance power path (behavioural); verify solver, parameter units and validity range for the actual use case.

Definition (historical):
See the current public component entry for pins and exposed settings.
