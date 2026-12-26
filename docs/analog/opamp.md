# Inverting operational amplifier

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Part ID; not executed.

## Circuit and configuration
Use compatible supply rails, ground noninverting input; 10 kΩ input and 100 kΩ feedback; apply 0.1 V peak sine at 100 Hz.

## Expected analytical result
Ideal output 1 V peak inverted; finite gain and bandwidth may reduce it.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Check input common mode, output swing, gain-bandwidth and slew rate.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
