# Three-phase modulation

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0052.html)


Status: historical registry; tutorial not executed.

Component: `unified:pwm_three_phase`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Apply balanced 10 V peak sinusoidal phase commands and I_vdc=48; compare mode settings only after confirming enum.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
SPWM ideal duty range 0.292–0.708; verify complementary outputs and clipping.

## Limitations and troubleshooting
Mode enumeration needs source audit. Check units, input ranges, initial state and solver timestep before interpreting deviations.
