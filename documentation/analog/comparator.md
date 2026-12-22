# Open-collector comparator

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Historical registration; not executed.

## Circuit and configuration
Compare 0–5 V ramp with 2.5 V reference; use 4.7 kΩ pull-up to 5 V on open collector output.

## Expected analytical result
Output changes state near 2.5 V; low-state sink current about 1 mA.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Verify input polarity and common mode; pull-up is mandatory.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
