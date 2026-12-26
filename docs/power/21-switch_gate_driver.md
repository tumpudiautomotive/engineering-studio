# Half-bridge gate driver

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0199.html)


Status: tutorial not executed.

Component: `unified:switch_gate_driver`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Use 12 V driver supply; provide bootstrap supply relative to HS; drive HI and LI separately then together.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Check UVLO below 8 V and interlock prevents simultaneous conduction.

## Limitations and troubleshooting
Electrical terminals are not signal ports; use compatible stimulus bridges. Check units, input ranges, initial state and solver timestep before interpreting deviations.
