# UJT relaxation oscillator

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use 12 V supply, 100 kΩ charging resistor and 100 nF capacitor; assume intrinsic standoff ratio 0.6 and diode drop 0.7 V.

## Expected analytical result
Peak threshold about 7.9 V; ideal charge from zero takes 10.74 ms.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Verify valley voltage and peak/valley current constraints; discharge time changes frequency.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
