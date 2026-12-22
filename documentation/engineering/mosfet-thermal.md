# Electrothermal silicon MOSFET

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0200.html)


Status: historical registration; workflow unverified. Not executed.

## Setup
Use 5 A RMS during conduction, 10 mOhm Rds(on), duty 0.5; add switching loss separately.

## Acceptance reference
Conduction loss=0.125 W at assumed resistance; use temperature-dependent resistance and actual switching waveforms for total loss.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Historical registration
ID: `unified:switch_thermal_mosfet`

Access: Design → Schematic → component library / unified model catalogue

Limitations: Sampled gate; implicit finite-resistance power path (behavioural); verify solver, parameter units and validity range for the actual use case.

Definition (historical):
See the current public component entry for pins and exposed settings.
