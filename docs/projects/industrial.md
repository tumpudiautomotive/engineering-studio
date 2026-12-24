# Industrial conveyor interlock

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual application; Alpha V2 execution not verified.

## Components
24 V sensors, isolated inputs, controller, motor driver, stop and guard switches

## Connections
Use normally closed stop/guard inputs; output to motor enable; separate safety-rated hardware required for real machinery.

## Control logic
Run only with guard closed, stop healthy and start command; latch off on fault; require manual restart.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Start, open guard, close guard, restart; repeat stop test. Stop simulation before rewiring. Exact GUI labels and screenshots pending.

## Acceptance criteria
Motor command drops on fault and does not automatically restart.

## Troubleshooting
Check fail-safe input polarity; simulation is not safety certification.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
