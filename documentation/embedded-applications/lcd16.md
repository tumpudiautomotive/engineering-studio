# 16×2 HD44780 LCD

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use 5 V compatible MCU; RS, E, D4–D7 to GPIO, RW to ground; contrast wiper from 10 kΩ potentiometer. Initialise 4-bit mode and print HELLO.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. Exact GUI labels and screenshots pending Alpha V2.

## Expected result
HELLO appears on first line; adjust contrast and update second line.

## Diagnostics
Check enable timing, contrast, initialization and logic voltage.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.
