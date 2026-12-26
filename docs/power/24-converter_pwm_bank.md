# Interleaved PWM

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0087.html)


Status: tutorial not executed.

Component: `unified:converter_pwm_bank`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set phases=2, period=100 us, duty=0.4, enable=1.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Expected phase spacing 50 us and no complementary overlap.

## Limitations and troubleshooting
Verify phase count and output mapping. Check units, input ranges, initial state and solver timestep before interpreting deviations.
