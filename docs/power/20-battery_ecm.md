# Battery ECM pulse

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0044.html)


Status: historical registry; tutorial not executed.

Component: `unified:battery_ecm`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set soc0=0.5, R0=0.02; apply a 10 A discharge pulse at 25 C.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
Immediate ohmic drop 0.2 V; slower polarization follows RC time constants.

## Limitations and troubleshooting
Confirm sign and thermal assumptions. Check units, input ranges, initial state and solver timestep before interpreting deviations.
