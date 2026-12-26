# Quartz crystal equivalent

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Related model; exact IC and execution unverified.

## Circuit and configuration
Use motional RLC series branch in parallel with shunt capacitance; example L=10 mH, C=25 fF. Sweep impedance.

## Expected analytical result
Series resonance about 10.07 MHz.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
A passive crystal model alone cannot oscillate; add sustaining amplifier and verify load capacitance.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
