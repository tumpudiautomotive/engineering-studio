# IPMSM MTPA

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0064.html)


Status: historical registry; tutorial not executed.

Component: `unified:pmsm_mtpa`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set Ld=1 mH, Lq=2 mH, flux=0.04 Wb; I_current=10 A.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
Current magnitude should not exceed 10 A; optimal negative id approximately -2.25 A under standard torque model.

## Limitations and troubleshooting
Check peak versus RMS convention. Check units, input ranges, initial state and solver timestep before interpreting deviations.
