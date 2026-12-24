# 12 V to 24 V boost

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0041.html)


Status: historical registry; tutorial not executed.

Component: `unified:boost_average`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set I_vin=12, I_duty=0.5, I_load_current=1.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
Ideal 24 V and 2 A input; losses reduce voltage.

## Limitations and troubleshooting
Check duty bounds and discontinuous conduction separately. Check units, input ranges, initial state and solver timestep before interpreting deviations.
