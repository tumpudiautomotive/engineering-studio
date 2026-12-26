# 74HC151 multiplexer

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Power 16/8; /enable 7 low; select A/B/C at 11/10/9; set D0 pin 4 high and other data low. Observe Y pin 5.

## Expected analytical result
Y high only for select 000; complementary output pin 6 opposite.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Verify manufacturer pinout and enable polarity.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
