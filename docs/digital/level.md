# Logic-level translation

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Related historical model; exact IC and execution unverified.

## Circuit and configuration
Translate 3.3 V logic to 5 V using compatible model; drive 1 kHz square wave and measure both sides.

## Expected analytical result
Output logic swing follows configured rail; measure delay if supported.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check direction, open-drain requirements and voltage tolerance.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
