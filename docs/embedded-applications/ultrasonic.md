# Ultrasonic ranging

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Trigger compatible HC-SR04 model with 10 µs pulse; set target 1 m; measure echo width.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. The names of the buttons are in the user guide.

## Expected result
About 5.83 ms at 343 m/s.

## Diagnostics
Use level shifting for 3.3 V MCU; handle timeout and temperature.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.
