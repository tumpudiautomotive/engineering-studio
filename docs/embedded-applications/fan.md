# Temperature-controlled fan

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Related historical model; full application unverified.

## Circuit and configuration
Connect temperature sensor to ADC and PWM output to rated motor driver. Set fan off below 30 °C, on above 35 °C. Sweep 25→40→25 °C.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. Exact GUI labels and screenshots pending Alpha V2.

## Expected result
Fan command turns on at upper threshold and off at lower threshold; no chatter between.

## Diagnostics
Check sensor scaling, hysteresis, supply and motor feedback.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.

## Historical model definition
See the current public component entry for pins and exposed settings.
