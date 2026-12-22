# Automatic streetlight

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual application; Alpha V2 execution not verified.

## Components
5 V MCU, LDR, 10 kΩ resistor, LED, 330 Ω resistor

## Connections
LDR to 5 V, resistor to ground, midpoint to A0; D9 through 330 Ω to LED and ground.

## Control logic
Sample A0 every 100 ms; turn on below 300 counts, off above 400; retain state between.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Set LDR resistance to 30 kΩ then 5 kΩ. Stop simulation before rewiring. Exact GUI labels and screenshots pending.

## Acceptance criteria
ADC approximately 256 then 682 on 10-bit ADC; LED on then off.

## Troubleshooting
Check divider orientation and hysteresis.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
