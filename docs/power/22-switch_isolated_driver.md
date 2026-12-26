# Isolated driver

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0207.html)


Status: tutorial not executed.

Component: `unified:switch_isolated_driver`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Supply output-side 12 V and apply logic input; exercise SENSE above and below desat threshold after blanking.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Verify output inhibition for sustained desaturation per model.

## Limitations and troubleshooting
Isolation rating and CMTI are not proven by this model. Check units, input ranges, initial state and solver timestep before interpreting deviations.
