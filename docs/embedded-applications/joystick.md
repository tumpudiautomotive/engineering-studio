# Analog joystick

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Connect two potentiometer wipers to ADC inputs with 3.3 V reference; center both axes.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. The names of the buttons are in the user guide.

## Expected result
Ideal 12-bit readings about 2048 each; sweep each axis independently.

## Diagnostics
Calibrate center, endpoints and dead zone.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.
