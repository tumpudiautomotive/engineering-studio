# Common-emitter amplifier

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use 12 V supply, 2.2 kΩ collector resistor, 1 kΩ emitter resistor and base divider 56 kΩ/10 kΩ. Couple a 10 mV sine input through 1 µF.

## Expected analytical result
For beta=100 and VBE=0.7 V, DC emitter current about 1.03 mA; collector about 9.75 V. Output inverted.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Check bias before AC sweep; source impedance and transistor model change gain.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
