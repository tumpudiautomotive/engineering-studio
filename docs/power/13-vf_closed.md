# Slip-compensated V/f

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0051.html)


Status: tutorial not executed.

Component: `unified:vf_closed`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Use pole_pairs=2, speed reference and measured speed in confirmed units; introduce load step.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Slip correction should stay within 5 Hz default limit.

## Limitations and troubleshooting
Speed units and sign need source audit. Check units, input ranges, initial state and solver timestep before interpreting deviations.
