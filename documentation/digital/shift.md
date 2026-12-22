# 74HC595 shift register

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Power 16/8; SER 14, shift clock 11, latch clock 12, /OE 13 low, /SRCLR 10 high. Shift 0xA5 MSB first then latch.

## Expected analytical result
QA through QH read 1,0,1,0,0,1,0,1.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check bit order with a nonsymmetric second pattern and separate latch edge.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
