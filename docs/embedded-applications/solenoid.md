# Solenoid switching

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Related model; full application unverified.

## Circuit and configuration
Use 12 V supply, low-side NMOS, flyback diode cathode to supply; configure coil 24 Ω and 48 mH.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. The names of the buttons are in the user guide.

## Expected result
Steady current 0.5 A; electrical time constant 2 ms.

## Diagnostics
Check diode orientation; coil model alone does not establish mechanical force.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.

## Definition
See the current public component entry for pins and exposed settings.
