# NPC balancing

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.

[Current component entry](../reference/0084.html)


Status: tutorial not executed.

Component: `unified:npc_balance_pwm`

Where to find it: Component Library, at the right of the Circuit and Schematic views

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Apply balanced phase references, 48 V bus, upper=26 V lower=22 V, phase currents and enable.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. The names of the buttons are in the user guide.

## Expected result / acceptance
Observe offset and neutral-current estimate; compare with balanced 24/24 V case.

## Limitations and troubleshooting
Gate commands alone do not establish capacitor balancing. Check units, input ranges, initial state and solver timestep before interpreting deviations.
