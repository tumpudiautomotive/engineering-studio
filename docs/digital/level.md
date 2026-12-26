# Logic-level translation

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Related model; exact IC and execution unverified.

## Circuit and configuration
Translate 3.3 V logic to 5 V using compatible model; drive 1 kHz square wave and measure both sides.

## Expected analytical result
Output logic swing follows configured rail; measure delay if supported.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Check direction, open-drain requirements and voltage tolerance.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
