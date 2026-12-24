# Temperature PID controller

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: conceptual application; Alpha V2 execution not verified.

## Components
Thermal mass 100 J/K, thermal resistance 2 K/W, 100 W heater, sensor, controller

## Connections
Connect heater power to thermal mass, resistance to 25 °C ambient, temperature feedback to controller.

## Control logic
Set 50 °C target; PI with initial Kp=5 W/K, Ki=0.05 W/(K s), output 0–100 W and anti-windup.

## GUI and simulation procedure
Create a blank project, select compatible models, verify pin maps, place and wire components, configure parameters, and compile firmware if required. Associate binary with MCU and select compatible solver. Run 1000 s, sample controller every 0.1 s. Stop simulation before rewiring. Exact GUI labels and screenshots pending.

## Acceptance criteria
Steady heater power near 12.5 W; temperature within 1 °C of target after settling.

## Troubleshooting
Check units, saturation and thermal time constant 200 s.

## Evidence required
Record build, model IDs, project file, firmware source/binary if applicable, solver settings, screenshots and measured traces. No runnable project or execution claimed.
