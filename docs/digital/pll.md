# PLL lock and tracking

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: Related model; exact IC and execution unverified.

## Circuit and configuration
Apply balanced three-phase 50 Hz reference to compatible SRF PLL; introduce a small phase step.

## Expected analytical result
Estimated frequency settles to 50 Hz; phase error returns near zero after transient.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. The names of the buttons are in the user guide.

## Diagnostics
Confirm model units, gains and lock range; not a CD4046 package model.

## Definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
