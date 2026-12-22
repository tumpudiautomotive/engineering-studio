# N-channel JFET self-bias

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Connect drain via 2.2 kΩ to 12 V, source via 1 kΩ to ground, gate via 1 MΩ to ground. Use IDSS=4 mA and Vp=-4 V.

## Expected analytical result
Shockley model predicts ID about 1.53 mA and VGS about -1.53 V.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Verify pinch-off region and actual model; gate must remain reverse biased.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
