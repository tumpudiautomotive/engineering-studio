# Seven-segment display

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Common cathode to ground; seven GPIO outputs through individual 330 Ω resistors; light a,b,c,d,g for digit 3.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. Exact GUI labels and screenshots pending Alpha V2.

## Expected result
Digit 3; with 5 V and 2 V LED drop each lit segment draws about 9.1 mA.

## Diagnostics
Check common anode inversion and total GPIO current limits.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.
