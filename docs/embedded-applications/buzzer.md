# Piezo buzzer

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Drive passive piezo model with 2 kHz square wave through suitable driver.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. The names of the buttons are in the user guide.

## Expected result
Electrical period 0.5 ms; sound only if acoustic output implemented.

## Diagnostics
Distinguish active and passive buzzers.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.
