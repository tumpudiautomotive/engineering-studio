# Open-loop V/f

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.

[Current component entry](../reference/0050.html)


Status: historical registry; tutorial not executed.

Component: `unified:vf_open`

Historical access: Design → Schematic → component library / unified model catalogue

## Usage reference
See the current public component entry for pins and exposed settings.

## Setup
Set base_Hz=50, base_line_Vrms=415, boost_Vrms=0; apply I_frequency_Hz=25.

Connect compatible sources to named inputs, observe named outputs, select a compatible analysis and run. Exact current UI labels are not audited.

## Expected result / acceptance
207.5 V line RMS; 750 rpm synchronous speed for four poles.

## Limitations and troubleshooting
Actual rotor speed depends on slip. Check units, input ranges, initial state and solver timestep before interpreting deviations.
