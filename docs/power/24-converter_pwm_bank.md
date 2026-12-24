# Interleaved PWM

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0087.html)


Status: historical registry; tutorial not executed.

Component: `unified:converter_pwm_bank`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set phases=2, period=100 us, duty=0.4, enable=1.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
Expected phase spacing 50 us and no complementary overlap.

## Limitations and troubleshooting
Verify phase count and output mapping. Check units, input ranges, initial state and solver timestep before interpreting deviations.
