# Open-loop V/f

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0050.html)


Status: tutorial not executed.

Component: `unified:vf_open`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set base_Hz=50, base_line_Vrms=415, boost_Vrms=0; apply I_frequency_Hz=25.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
207.5 V line RMS; 750 rpm synchronous speed for four poles.

## Limitations and troubleshooting
Actual rotor speed depends on slip. Check units, input ranges, initial state and solver timestep before interpreting deviations.
