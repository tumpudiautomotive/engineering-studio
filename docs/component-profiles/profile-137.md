# LDR / photoresistor

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0256.html)


Part ID: `spice:p24524715653aff2a6d`. This workflow was not tested on its own.

LUX voltage encodes illumination; static resistance law.

## Access
Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.
Missing units or parameters must be confirmed in the Properties panel or with the datasheet; do not infer them.

## Proposed bench procedure
1. Confirm exact ID and model type in the current registry. Place the component on a blank canvas.
2. Inspect port direction and electrical versus signal domain; connect compatible sources and probes only.
3. Use recorded defaults after confirming units and limits. Run a nominal case, then vary one parameter at a time within its verified range.
4. Record inputs, outputs, solver settings, and compare with an independent reference calculation or datasheet. Test invalid inputs and stop/restart.

## Limitations
Generic SPICE model; the model was not compared with measurements of the real part.

No executable circuit, exact GUI procedure or quantitative acceptance result is established by this profile.
