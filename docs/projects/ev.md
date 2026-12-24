# EV traction system

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual application; Alpha V2 execution not verified.

## Components
72 V battery model, inverter, PMSM, gear, wheel and vehicle mass

## Connections
Connect battery DC bus to inverter, phases to motor; mechanical shaft through gear to wheel and vehicle load.

## Control logic
Torque command with current and voltage limits; regenerative torque only within battery acceptance.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. For 200 kg vehicle, command 0.5 m/s² on level road; first neglect drag and rolling resistance. Stop simulation before rewiring. Exact GUI labels and screenshots pending.

## Acceptance criteria
Ideal tractive force 100 N; at 10 m/s mechanical power 1 kW; compare with losses enabled.

## Troubleshooting
Check gear ratio, wheel radius, torque sign and battery limits.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
