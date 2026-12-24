# Quartz crystal equivalent

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Related historical model; exact IC and execution unverified.

## Circuit and configuration
Use motional RLC series branch in parallel with shunt capacitance; example L=10 mH, C=25 fF. Sweep impedance.

## Expected analytical result
Series resonance about 10.07 MHz.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
A passive crystal model alone cannot oscillate; add sustaining amplifier and verify load capacitance.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
