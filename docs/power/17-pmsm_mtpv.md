# Voltage-constrained torque

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0069.html)


Status: tutorial not executed.

Component: `unified:pmsm_mtpv`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set I_vdc=48, I_direction=1; sweep I_speed using confirmed units.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Feasible points satisfy current limit and voltage limit; torque typically falls at high speed.

## Limitations and troubleshooting
Do not assume speed units or modulation scaling. Check units, input ranges, initial state and solver timestep before interpreting deviations.
