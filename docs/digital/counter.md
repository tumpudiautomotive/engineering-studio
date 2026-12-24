# 74HC161 synchronous counter

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use 5 V at 16, ground at 8; clock 2, /CLR 1, /LOAD 9, enables 7 and 10 high; parallel inputs defined.

## Expected analytical result
After clear, 16 rising edges cycle 0000 through 1111 and back to zero.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check active-low controls and distinguish synchronous load from asynchronous clear.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
