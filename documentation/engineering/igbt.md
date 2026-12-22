# IGBT losses

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0203.html)


Status: historical registration; workflow unverified. Not executed.

## Setup
Assume Vce(sat)=1.8 V, 10 A during conduction, duty 0.5.

## Acceptance reference
Conduction loss=9 W; add switching energy and diode recovery separately as appropriate.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Historical registration
ID: `unified:switch_thermal_igbt`

Access: Design → Schematic → component library / unified model catalogue

Limitations: Sampled gate; implicit finite-resistance power path (behavioural); verify solver, parameter units and validity range for the actual use case.

Definition (historical):
See the current public component entry for pins and exposed settings.
