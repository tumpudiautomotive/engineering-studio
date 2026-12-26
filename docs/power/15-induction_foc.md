# Induction motor FOC

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0063.html)


Status: tutorial not executed.

Component: `unified:induction_foc`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Supply flux angle/speed and measured currents; set d/q references 3 A and 2 A; enable with 48 V bus.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Track current references without exceeding voltage/current limits.

## Limitations and troubleshooting
Flux estimator and plant must be separately validated. Check units, input ranges, initial state and solver timestep before interpreting deviations.
