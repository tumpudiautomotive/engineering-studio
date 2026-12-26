# Drive protection

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0071.html)


Status: tutorial not executed.

Component: `unified:drive_protection`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set current_limit=30; apply I_ia=35, I_ib=-17.5, I_ic=-17.5, speed=0, temperature=25, bus=48, enable=1.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Overcurrent should assert and enable should inhibit according to model policy.

## Limitations and troubleshooting
This is not hardware short-circuit protection validation. Check units, input ranges, initial state and solver timestep before interpreting deviations.
