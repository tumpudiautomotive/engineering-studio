# Isolated driver

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0207.html)


Status: historical registry; tutorial not executed.

Component: `unified:switch_isolated_driver`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Supply output-side 12 V and apply logic input; exercise SENSE above and below desat threshold after blanking.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
Verify output inhibition for sustained desaturation per model.

## Limitations and troubleshooting
Isolation rating and CMTI are not proven by this model. Check units, input ranges, initial state and solver timestep before interpreting deviations.
