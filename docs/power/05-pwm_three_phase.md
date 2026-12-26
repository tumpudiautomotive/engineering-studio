# Three-phase modulation

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0052.html)


Status: tutorial not executed.

Component: `unified:pwm_three_phase`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Apply balanced 10 V peak sinusoidal phase commands and I_vdc=48; compare mode settings only after confirming enum.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
SPWM ideal duty range 0.292–0.708; verify complementary outputs and clipping.

## Limitations and troubleshooting
Mode enumeration needs source audit. Check units, input ranges, initial state and solver timestep before interpreting deviations.
