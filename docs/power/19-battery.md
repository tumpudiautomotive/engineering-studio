# Battery discharge

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0030.html)


Status: historical registry; tutorial not executed.

Component: `unified:battery`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set Ah=50, soc0=1; apply 10 A discharge using confirmed current sign for 360 s.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
SOC falls by 0.02; resistive loss 5 W at R=0.05 ohm.

## Limitations and troubleshooting
Confirm current sign before running. Check units, input ranges, initial state and solver timestep before interpreting deviations.
