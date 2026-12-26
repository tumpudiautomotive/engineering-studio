# Smart irrigation

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual application; Not run in the Studio.

## Components
Analog moisture model, MCU, pump driver, reservoir switch

## Connections
Connect 0–3.3 V moisture output to ADC; pump through rated driver; reservoir switch to GPIO.

## Control logic
Assume linear 0–100% calibration; start below 30%, stop above 45%; empty reservoir overrides.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Sweep moisture 20→50%; repeat with empty reservoir. Stop simulation before rewiring. The names of the buttons are in the user guide.

## Acceptance criteria
Pump on then off; never on with empty reservoir.

## Troubleshooting
Calibrate actual sensor and add timeout.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
