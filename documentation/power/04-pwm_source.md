# Complementary PWM

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0042.html)


Status: historical registry; tutorial not executed.

Component: `unified:pwm_source`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set period=100 us, duty=0.4, deadtime=2 us.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
10 kHz period; nominal on-time 40 us before dead-time adjustment; no overlap.

## Limitations and troubleshooting
Resolve edges with timestep below 0.2 us. Check units, input ranges, initial state and solver timestep before interpreting deviations.
