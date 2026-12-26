# 24 V to 12 V buck

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0027.html)


Status: tutorial not executed.

Component: `unified:buck_average`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set I_vin=24, I_duty=0.5, I_load_current=2; use L=1 mH, C=1 mF.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Ideal 12 V; with 0.05 ohm series loss expect approximately 11.9 V. At 20 kHz a separate switching model predicts 0.3 A peak-to-peak ripple.

## Limitations and troubleshooting
Average model cannot establish switching ripple. Check units, input ranges, initial state and solver timestep before interpreting deviations.
