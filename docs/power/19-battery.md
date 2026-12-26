# Battery discharge

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0030.html)


Status: tutorial not executed.

Component: `unified:battery`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set Ah=50, soc0=1; apply 10 A discharge using confirmed current sign for 360 s.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
SOC falls by 0.02; resistive loss 5 W at R=0.05 ohm.

## Limitations and troubleshooting
Confirm current sign before running. Check units, input ranges, initial state and solver timestep before interpreting deviations.
