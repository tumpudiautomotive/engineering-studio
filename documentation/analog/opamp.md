# Inverting operational amplifier

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Historical registration; not executed.

## Circuit and configuration
Use compatible supply rails, ground noninverting input; 10 kΩ input and 100 kΩ feedback; apply 0.1 V peak sine at 100 Hz.

## Expected analytical result
Ideal output 1 V peak inverted; finite gain and bandwidth may reduce it.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check input common mode, output swing, gain-bandwidth and slew rate.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
