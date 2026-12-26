# SSD1306 I2C OLED

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use compatible 3.3 V module, SDA/SCL pull-ups to logic rail; scan address, initialise 128×64 display and draw rectangle.

## GUI procedure
Start a blank project. Select the required models, check their pin maps and supply ratings, place and wire them. Configure stimulus or firmware as specified above; compile and associate firmware with the selected MCU if applicable. Run transient or co-simulation, observe the display or actuator and probe the relevant signals. Stop, change stimulus and repeat. The names of the buttons are in the user guide.

## Expected result
Typically ACK at 0x3C or 0x3D; rectangle appears.

## Diagnostics
Check reset, address and framebuffer transfer.

## Acceptance evidence
Record build, model IDs, wiring, stimulus, firmware, traces and observed response. No execution claimed.
