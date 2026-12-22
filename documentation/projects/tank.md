# Water tank controller

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual application; Alpha V2 execution not verified.

## Components
Two level switches, MCU, relay driver, flyback diode, pump model

## Connections
Wire switches to pull-up GPIO, active low; output to rated relay driver, diode across DC coil; contacts switch pump supply.

## Control logic
Start below low level; stop at high level; contradictory sensors force off.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Apply empty, intermediate, full and contradictory states. Stop simulation before rewiring. Exact GUI labels and screenshots pending.

## Acceptance criteria
Pump starts empty, stays on intermediate, stops full; invalid state off.

## Troubleshooting
Check contact ratings and sensor polarity.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
