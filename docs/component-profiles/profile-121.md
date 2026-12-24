# LM5109B candidate (draft model)

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0224.html)


Historical ID: `primitive:DRV`. Individual workflow not verified in candidate 05.

TI LM5109B independent dual inputs, external bootstrap; 8 V conservative UVLO check, 25 ns typical propagation. Draft switched output, no full IC dynamics.

## Access
Design → Schematic → component library

## Usage reference
See the current public component entry for pins and exposed settings.
Missing units or parameters must be confirmed in the Properties panel or with the test operator; do not infer them.

## Proposed bench procedure
1. Confirm exact ID and model type in the current registry. Place the component on a blank canvas.
2. Inspect port direction and electrical versus signal domain; connect compatible sources and probes only.
3. Use recorded defaults after confirming units and limits. Run a nominal case, then vary one parameter at a time within its verified range.
4. Record inputs, outputs, solver settings, and compare with an independent reference calculation or datasheet. Test invalid inputs and stop/restart.

## Limitations
Solver and model dependent; SUBCKT is a generic container, not a single device. MCU requires its configured backend.

No executable circuit, exact GUI procedure or quantitative acceptance result is established by this profile.
