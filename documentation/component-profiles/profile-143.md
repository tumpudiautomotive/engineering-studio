# Seven-segment LED, common cathode

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0273.html)


Historical ID: `spice:pa3e230068b3779785c`. Individual workflow not verified in candidate 05.

Electrical diode model for eight segments. Visible glyph rendering is outside this model.

## Access
Design → Schematic → Browse component catalog; Live ngspice

## Usage reference
See the current public component entry for pins and exposed settings.
Missing units or parameters must be confirmed in the Properties panel or with the test operator; do not infer them.

## Proposed bench procedure
1. Confirm exact ID and model type in the current registry. Place the component on a blank canvas.
2. Inspect port direction and electrical versus signal domain; connect compatible sources and probes only.
3. Use recorded defaults after confirming units and limits. Run a nominal case, then vary one parameter at a time within its verified range.
4. Record inputs, outputs, solver settings, and compare with an independent reference calculation or datasheet. Test invalid inputs and stop/restart.

## Limitations
Generic SPICE model; model status is historical catalogue metadata, not a fresh transient check or manufacturer qualification.

No executable circuit, exact GUI procedure or quantitative acceptance result is established by this profile.
