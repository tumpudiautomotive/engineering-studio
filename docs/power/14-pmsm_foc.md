# Sensored PMSM FOC

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0054.html)


Status: tutorial not executed.

Component: `unified:pmsm_foc`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set id reference zero, iq reference 5 A; supply phase currents, rotor angle, speed, 48 V bus and enable.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
For 4 poles and flux 0.04 Wb, ideal torque 0.6 Nm at tracked iq=5 A.

## Limitations and troubleshooting
Check angle units, voltage saturation and current feedback. Check units, input ranges, initial state and solver timestep before interpreting deviations.
