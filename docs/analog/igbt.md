# IGBT switching

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Part ID; not executed.

## Circuit and configuration
Connect collector through 20 Ω to 48 V, emitter to ground; apply model-compatible gate pulses.

## Expected analytical result
With assumed VCEsat=2 V, on current 2.3 A and conduction loss 4.6 W while on.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Check gate rating and tail current; simple switching model may omit tail losses.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
