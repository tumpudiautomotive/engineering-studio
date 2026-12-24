# NMOS resistive switching

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Historical registration; not executed.

## Circuit and configuration
Connect drain through 10 Ω to 12 V, source to ground; drive gate with 0/10 V pulses through 10 Ω.

## Expected analytical result
With 10 mΩ on resistance, on current 1.199 A; off current near zero.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check VGS rather than gate-to-ground for floating source; threshold is not full enhancement.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
