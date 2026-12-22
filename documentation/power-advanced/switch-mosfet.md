# MOSFET switching

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0196.html)


Historical registration: `unified:switch_mosfet`; latest Alpha V2 unverified.

## Setup
Drive gate through resistor; provide freewheel path and probe Vds and Id.

Use the recorded port and parameter metadata below; confirm exact units and compatible domains in the current application before wiring. Add probes for electrical and mechanical quantities, initialize at rest where appropriate, and run until the measured output settles.

## Engineering principle
Pcond=Irms²Rds(on).

## Proposed acceptance test
At 10 A RMS and 20 mΩ expect 2 W conduction loss.

## Troubleshooting
Check gate voltage, body diode and temperature.

## Historical definition
See the current public component entry for pins and exposed settings.

No native execution, GUI screenshot or actual result verified. Numerical values are proposed ideal benchmarks, not recorded simulation results.
