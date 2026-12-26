# I2C EEPROM 24LC256

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use 3.3 V, SDA/SCL pull-ups 4.7 kΩ, address pins low, WP low. Write 0x5A at address 0x0010; poll ACK then read.

## Expected analytical result
Read returns 0x5A after write cycle; 7-bit address 0x50.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Check page boundaries, busy NACK and nonvolatile persistence.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
