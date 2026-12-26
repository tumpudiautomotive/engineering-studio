# CAN physical layer

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use two CAN transceivers, 120 Ω termination at each end, compatible bit rate and controller frames.

## Expected analytical result
Dominant differential voltage typically about 2 V; recessive near zero; valid frame acknowledged by other node.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Check arbitration, termination and controller versus transceiver distinction.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
