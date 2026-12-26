# 74HC138 decoder

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Power 16/8; A/B/C pins 1/2/3; G1 pin 6 high, /G2A and /G2B pins 4/5 low.

## Expected analytical result
Exactly one active-low output selected; 000 selects Y0 pin 15.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Do not interpret active-low outputs as active-high.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
