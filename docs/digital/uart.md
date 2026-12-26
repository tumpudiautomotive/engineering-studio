# UART framing

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Connect compatible TX to RX and common ground; 9600 baud 8N1, send 0x55.

## Expected analytical result
Bit period 104.17 µs; ten-bit frame 1.042 ms; idle high, start low.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Check baud mismatch, voltage and bit order.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
