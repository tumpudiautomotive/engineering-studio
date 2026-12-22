# Temperature feedback

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Related historical model; full application unverified.

## Circuit and configuration
Use linear sensor configured 10 mV/°C, zero offset; vary temperature 25 to 50 °C; read ADC.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. Exact GUI labels and screenshots pending Alpha V2.

## Expected result
0.25 to 0.50 V; ideal 12-bit 3.3 V ADC about 310 to 620 counts.

## Diagnostics
Confirm model temperature units and offset.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.

## Historical model definition
See the current public component entry for pins and exposed settings.
