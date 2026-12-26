# Battery ECM pulse

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0044.html)


Status: tutorial not executed.

Component: `unified:battery_ecm`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set soc0=0.5, R0=0.02; apply a 10 A discharge pulse at 25 C.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Immediate ohmic drop 0.2 V; slower polarization follows RC time constants.

## Limitations and troubleshooting
Confirm sign and thermal assumptions. Check units, input ranges, initial state and solver timestep before interpreting deviations.
