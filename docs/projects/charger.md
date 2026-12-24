# Lithium-ion CC-CV charger

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual application; Alpha V2 execution not verified.

## Components
12 V source, synchronous buck, gate driver, bootstrap, 100 µH, 220 µF, single-cell model

## Connections
Wire high/low NMOS half bridge, switch node to inductor and cell; sense cell voltage and current; bootstrap diode/capacitor per driver.

## Control logic
For illustrative 4.2 V-rated cell, limit current to 1 A if permitted by cell; transition to 4.2 V CV, terminate at 0.1 A; independent fault cutoff.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Start with 3.6 V cell model; run switching test at 50 kHz, then averaged long-duration charge. Stop simulation before rewiring. Exact GUI labels and screenshots pending.

## Acceptance criteria
CC near 1 A, CV near 4.2 V, current tapers; no overvoltage.

## Troubleshooting
Verify cell chemistry, temperature limits, reverse current and model validity; not hardware charging instructions.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
