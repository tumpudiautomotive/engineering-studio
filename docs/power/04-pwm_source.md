# Complementary PWM

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0042.html)


Status: tutorial not executed.

Component: `unified:pwm_source`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set period=100 us, duty=0.4, deadtime=2 us.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
10 kHz period; nominal on-time 40 us before dead-time adjustment; no overlap.

## Limitations and troubleshooting
Resolve edges with timestep below 0.2 us. Check units, input ranges, initial state and solver timestep before interpreting deviations.
