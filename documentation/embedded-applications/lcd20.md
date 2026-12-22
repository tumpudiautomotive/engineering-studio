# 20×4 character LCD

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use same 4-bit interface with 20-column, four-row configuration. Write distinct row labels.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. Exact GUI labels and screenshots pending Alpha V2.

## Expected result
Four distinct rows; typical DDRAM starts 0x00, 0x40, 0x14, 0x54.

## Diagnostics
Verify controller-specific row mapping.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.
