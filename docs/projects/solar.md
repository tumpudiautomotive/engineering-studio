# Solar MPPT controller

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual application; Not run in the Studio.

## Components
PV model, boost converter, voltage/current sensors, controller, DC load

## Connections
Connect PV to boost input, sensors at PV terminals; output to suitable DC sink; gate driver and protection.

## Control logic
Perturb PV voltage reference by 0.2 V every 100 ms; retain direction when power increases, reverse otherwise; inner loop regulates PV voltage.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Use illustrative PV curve with MPP 18 V, 5 A; step irradiance and compare against curve maximum. Stop simulation before rewiring. The names of the buttons are in the user guide.

## Acceptance criteria
Near 90 W at nominal curve, target within 5% after settling; lower power at reduced irradiance.

## Troubleshooting
Check converter operating range, sampling settling and reference-to-duty sign.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
