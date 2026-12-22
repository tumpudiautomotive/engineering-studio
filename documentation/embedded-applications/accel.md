# Accelerometer

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use 3-axis model; stationary sensor with Z aligned upward; configure ±2g range.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. Exact GUI labels and screenshots pending Alpha V2.

## Expected result
Magnitude about 9.81 m/s²; Z sign depends on convention.

## Diagnostics
Check units, offset and orientation.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.
