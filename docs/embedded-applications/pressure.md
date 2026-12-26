# Pressure measurement

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Related model; full application unverified.

## Circuit and configuration
Configure linear 0–100 kPa to 0.5–4.5 V; apply 50 kPa; use 5 V ADC or suitable divider.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. The names of the buttons are in the user guide.

## Expected result
2.5 V output.

## Diagnostics
Confirm absolute versus gauge pressure and voltage tolerance.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.

## Definition
See the current public component entry for pins and exposed settings.
