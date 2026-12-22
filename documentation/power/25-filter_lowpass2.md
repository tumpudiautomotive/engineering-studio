# Second-order filter

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0109.html)


Status: historical registry; tutorial not executed.

Component: `unified:filter_lowpass2`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set omega=100 rad/s, zeta=0.707; apply unit step.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
DC gain expected unity; approximately 4.3% overshoot for canonical second-order model.

## Limitations and troubleshooting
Confirm transfer function and initial conditions. Check units, input ranges, initial state and solver timestep before interpreting deviations.
