# NPN BJT low-side switch

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Connect emitter to ground, collector through 1 kΩ to 5 V, base through 4.7 kΩ to 5 V.

## Expected analytical result
Assuming VBE=0.7 V and VCEsat=0.2 V, base current 0.915 mA and collector current 4.8 mA.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check forced beta, saturation and base current; never connect base directly to supply.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
