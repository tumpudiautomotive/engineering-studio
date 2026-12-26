# Vehicle CAN network

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual application; Not run in the Studio.

## Components
Two MCU targets, CAN controllers/transceivers, dashboard, two 120 Ω terminations

## Connections
Connect CANH/CANL bus and reference; terminate physical bus at both ends.

## Control logic
Node A sends ID 0x123 every 100 ms, payload speed in 0.1 km/h units little endian; node B decodes and times out after 300 ms.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Send 50 km/h as F4 01; stop transmitter. Stop simulation before rewiring. The names of the buttons are in the user guide.

## Acceptance criteria
Dashboard 50 km/h; stale indication after timeout; unpowered bus resistance near 60 Ω if electrical model supports it.

## Troubleshooting
Check bitrate, termination, byte order and distinction between frame and electrical models.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
