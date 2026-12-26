# Averaged inverter

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0026.html)


Status: tutorial not executed.

Component: `unified:inverter_average`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Apply I_vdc=48 and sweep I_duty from 0.25 to 0.75.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Check monotonic response and determine whether output is pole or bipolar voltage from source implementation.

## Limitations and troubleshooting
Do not assume voltage convention. Check units, input ranges, initial state and solver timestep before interpreting deviations.
