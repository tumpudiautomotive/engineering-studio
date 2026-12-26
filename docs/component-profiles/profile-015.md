# Alternator coupled

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0049.html)


Part ID: `unified:alternator_coupled`. This workflow was not tested on its own.

Alternator coupled signal-flow model. Inputs: I_vd, I_vq, I_shaft_torque, I_ambient; outputs: O_out, O_id, O_iq, O_torque, O_angle, O_flux_d, O_flux_q, O_winding_T, O_stator_T, O_rotor_T, O_copper_loss, O_iron_loss, O_loss, O_shaft_input_W, O_electrical_output_W.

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
Scalar signal-flow; verify solver, parameter units and validity range for the actual use case.

No executable circuit, exact GUI procedure or quantitative acceptance result is established by this profile.
