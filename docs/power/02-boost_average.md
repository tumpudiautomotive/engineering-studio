# 12 V to 24 V boost

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0041.html)


Status: tutorial not executed.

Component: `unified:boost_average`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set I_vin=12, I_duty=0.5, I_load_current=1.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Ideal 24 V and 2 A input; losses reduce voltage.

## Limitations and troubleshooting
Check duty bounds and discontinuous conduction separately. Check units, input ranges, initial state and solver timestep before interpreting deviations.
