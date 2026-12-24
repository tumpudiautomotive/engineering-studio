# Zener shunt regulator

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Connect 12 V through 330 Ω to reverse-biased 5.1 V Zener and parallel 1 kΩ load.

## Expected analytical result
Ideal Zener current 15.81 mA, dissipation 80.6 mW; output about 5.1 V.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check knee current, power rating and tolerance at minimum and maximum load.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
