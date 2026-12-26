# IPMSM MTPA

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0064.html)


Status: tutorial not executed.

Component: `unified:pmsm_mtpa`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set Ld=1 mH, Lq=2 mH, flux=0.04 Wb; I_current=10 A.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Current magnitude should not exceed 10 A; optimal negative id approximately -2.25 A under standard torque model.

## Limitations and troubleshooting
Check peak versus RMS convention. Check units, input ranges, initial state and solver timestep before interpreting deviations.
