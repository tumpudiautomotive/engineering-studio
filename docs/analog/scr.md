# SCR latching

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use 12 V source, 100 Ω load and series SCR; pulse gate via current-limiting resistor then interrupt anode current.

## Expected analytical result
Assuming 1 V on drop, current 110 mA; latch persists only above holding current.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Gate removal does not normally turn SCR off; verify latching and holding currents.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
