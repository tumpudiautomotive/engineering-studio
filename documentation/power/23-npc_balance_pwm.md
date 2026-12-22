# NPC balancing

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0084.html)


Status: historical registry; tutorial not executed.

Component: `unified:npc_balance_pwm`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Apply balanced phase references, 48 V bus, upper=26 V lower=22 V, phase currents and enable.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
Observe offset and neutral-current estimate; compare with balanced 24/24 V case.

## Limitations and troubleshooting
Gate commands alone do not establish capacitor balancing. Check units, input ranges, initial state and solver timestep before interpreting deviations.
