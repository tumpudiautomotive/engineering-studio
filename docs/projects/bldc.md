# BLDC six-step drive

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual application; Not run in the Studio.

## Components
24 V supply, three half bridges, gate drivers, Hall BLDC, current sensing

## Connections
Connect phases U/V/W; Hall outputs to MCU; each bridge with complementary gate signals and dead time.

## Control logic
Use Hall sequence calibrated to motor phase order; energize two phases and float third; disable on invalid Hall state.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Start at low duty, sweep load; inject invalid Hall state. Stop simulation before rewiring. The names of the buttons are in the user guide.

## Acceptance criteria
Six commutations per electrical revolution; positive torque; invalid state disables gates.

## Troubleshooting
Check Hall mapping, dead time and current limit before raising duty.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
