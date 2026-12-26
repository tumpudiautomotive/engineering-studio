# Water tank controller

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual application; Not run in the Studio.

## Components
Two level switches, MCU, relay driver, flyback diode, pump model

## Connections
Wire switches to pull-up GPIO, active low; output to rated relay driver, diode across DC coil; contacts switch pump supply.

## Control logic
Start below low level; stop at high level; contradictory sensors force off.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Apply empty, intermediate, full and contradictory states. Stop simulation before rewiring. The names of the buttons are in the user guide.

## Acceptance criteria
Pump starts empty, stays on intermediate, stops full; invalid state off.

## Troubleshooting
Check contact ratings and sensor polarity.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
