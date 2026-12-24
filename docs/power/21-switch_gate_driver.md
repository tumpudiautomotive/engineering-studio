# Half-bridge gate driver

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0199.html)


Status: historical registry; tutorial not executed.

Component: `unified:switch_gate_driver`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Use 12 V driver supply; provide bootstrap supply relative to HS; drive HI and LI separately then together.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
Check UVLO below 8 V and interlock prevents simultaneous conduction.

## Limitations and troubleshooting
Electrical terminals are not signal ports; use compatible stimulus bridges. Check units, input ranges, initial state and solver timestep before interpreting deviations.
