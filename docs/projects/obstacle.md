# Obstacle detection

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual application; Alpha V2 execution not verified.

## Components
MCU, ultrasonic model, display, buzzer driver

## Connections
Trigger and echo to GPIO with level conversion as required; display via I2C with pull-ups; buzzer via driver.

## Control logic
Measure echo duration with timeout; distance=343*t/2; alarm below 0.3 m.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Set target 1 m then 0.2 m, then no echo. Stop simulation before rewiring. Exact GUI labels and screenshots pending.

## Acceptance criteria
Echo 5.83 ms then 1.17 ms; alarm only near target; timeout displayed as invalid.

## Troubleshooting
Check echo voltage and timing.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
