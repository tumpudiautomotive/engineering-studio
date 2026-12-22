# Stepper motor positioning

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Related historical model; full application unverified.

## Circuit and configuration
Use compatible current-controlled driver and 1.8 degree motor; issue 200 full steps at low speed with acceleration ramp.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. Exact GUI labels and screenshots pending Alpha V2.

## Expected result
One revolution if no steps lost.

## Diagnostics
Check phase mapping, current limit and load torque.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.

## Historical model definition
See the current public component entry for pins and exposed settings.
