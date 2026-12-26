# Stepper motor positioning

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Related model; full application unverified.

## Circuit and configuration
Use compatible current-controlled driver and 1.8 degree motor; issue 200 full steps at low speed with acceleration ramp.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. The names of the buttons are in the user guide.

## Expected result
One revolution if no steps lost.

## Diagnostics
Check phase mapping, current limit and load torque.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.

## Definition
See the current public component entry for pins and exposed settings.
