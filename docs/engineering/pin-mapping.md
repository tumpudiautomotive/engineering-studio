# Symbol to model to footprint mapping

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual workflow; native support unconfirmed. Not executed.

## Setup
For a MOSFET, map G/D/S by datasheet pin number, not symbol order. Include exposed pad and duplicated pins.

## Acceptance reference
Check continuity from schematic net to physical pad and model terminal; verify package variant.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.
