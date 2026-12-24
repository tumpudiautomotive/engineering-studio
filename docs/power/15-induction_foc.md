# Induction motor FOC

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0063.html)


Status: historical registry; tutorial not executed.

Component: `unified:induction_foc`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Supply flux angle/speed and measured currents; set d/q references 3 A and 2 A; enable with 48 V bus.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
Track current references without exceeding voltage/current limits.

## Limitations and troubleshooting
Flux estimator and plant must be separately validated. Check units, input ranges, initial state and solver timestep before interpreting deviations.
