# Voltage-constrained torque

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0069.html)


Status: historical registry; tutorial not executed.

Component: `unified:pmsm_mtpv`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set I_vdc=48, I_direction=1; sweep I_speed using confirmed units.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
Feasible points satisfy current limit and voltage limit; torque typically falls at high speed.

## Limitations and troubleshooting
Do not assume speed units or modulation scaling. Check units, input ranges, initial state and solver timestep before interpreting deviations.
