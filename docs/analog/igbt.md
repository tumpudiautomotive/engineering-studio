# IGBT switching

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Historical registration; not executed.

## Circuit and configuration
Connect collector through 20 Ω to 48 V, emitter to ground; apply model-compatible gate pulses.

## Expected analytical result
With assumed VCEsat=2 V, on current 2.3 A and conduction loss 4.6 W while on.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check gate rating and tail current; simple switching model may omit tail losses.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
