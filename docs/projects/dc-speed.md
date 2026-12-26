# DC motor speed controller

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual application; Not run in the Studio.

## Components
12 V supply, H-bridge, PM DC motor, encoder, MCU

## Connections
Connect bridge to motor; encoder to timer inputs; current probe in motor branch.

## Control logic
PI speed loop at 1 ms; PWM 20 kHz; clamp duty and current, anti-windup.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Command 500 rpm then 800 rpm; apply load step within motor rating. Stop simulation before rewiring. The names of the buttons are in the user guide.

## Acceptance criteria
Speed settles within 5% if feasible; current stays below configured limit.

## Troubleshooting
Check encoder scaling, feedback sign and saturation; tune gains for selected plant.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
