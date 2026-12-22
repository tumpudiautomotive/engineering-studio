# 74HC74 D flip-flop

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use 5 V at 14, ground at 7; first section D=2, CLK=3, Q=5, /Q=6; /CLR=1 and /PRE=4 held high.

## Expected analytical result
Q captures D on rising clock edge and holds between edges.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check setup/hold and asynchronous controls; never assert both preset and clear in normal use.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
