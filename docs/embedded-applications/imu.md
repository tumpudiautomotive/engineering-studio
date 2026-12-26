# IMU attitude estimation

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Combine accelerometer and gyro; rotate 30 degrees about roll axis then hold.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. The names of the buttons are in the user guide.

## Expected result
Estimated roll settles near 30 degrees with suitable fusion gains.

## Diagnostics
Check coordinate convention, drift and acceleration disturbance.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.
