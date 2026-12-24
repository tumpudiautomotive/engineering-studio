# Sensored PMSM FOC

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0054.html)


Status: historical registry; tutorial not executed.

Component: `unified:pmsm_foc`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set id reference zero, iq reference 5 A; supply phase currents, rotor angle, speed, 48 V bus and enable.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
For 4 poles and flux 0.04 Wb, ideal torque 0.6 Nm at tracked iq=5 A.

## Limitations and troubleshooting
Check angle units, voltage saturation and current feedback. Check units, input ranges, initial state and solver timestep before interpreting deviations.
