# Digital humidity sensor

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use DHT22-compatible model and pull-up; set 60% RH and 25 °C; request measurement.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. Exact GUI labels and screenshots pending Alpha V2.

## Expected result
Decoded humidity 60%, temperature 25 °C, valid checksum.

## Diagnostics
Check minimum sampling interval and protocol timing.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.
