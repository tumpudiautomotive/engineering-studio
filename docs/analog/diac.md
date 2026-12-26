# DIAC breakover

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Sweep a current-limited bipolar source through 10 kΩ and a DIAC model with nominal ±30 V breakover.

## Expected analytical result
Conduction begins near model breakover in each polarity; snapback only if model supports it.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Use transient sweep and check holding current; ideal threshold model cannot predict snapback.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
