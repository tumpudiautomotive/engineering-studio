# Phototransistor optocoupler

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Drive input LED from 5 V through 680 Ω; isolated output uses 5 V and 4.7 kΩ pull-up.

## Expected analytical result
Assuming LED Vf=1.2 V, input current 5.59 mA; 50% CTR gives 2.79 mA available sink current.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check minimum CTR, saturation and isolation; do not join grounds if testing isolation.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
