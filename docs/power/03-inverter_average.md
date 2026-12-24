# Averaged inverter

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0026.html)


Status: historical registry; tutorial not executed.

Component: `unified:inverter_average`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Apply I_vdc=48 and sweep I_duty from 0.25 to 0.75.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
Check monotonic response and determine whether output is pole or bipolar voltage from source implementation.

## Limitations and troubleshooting
Do not assume voltage convention. Check units, input ranges, initial state and solver timestep before interpreting deviations.
