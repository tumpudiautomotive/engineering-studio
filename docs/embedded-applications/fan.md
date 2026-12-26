# Temperature-controlled fan

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Related model; full application unverified.

## Circuit and configuration
Connect temperature sensor to ADC and PWM output to rated motor driver. Set fan off below 30 °C, on above 35 °C. Sweep 25→40→25 °C.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. The names of the buttons are in the user guide.

## Expected result
Fan command turns on at upper threshold and off at lower threshold; no chatter between.

## Diagnostics
Check sensor scaling, hysteresis, supply and motor feedback.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.

## Definition
See the current public component entry for pins and exposed settings.
