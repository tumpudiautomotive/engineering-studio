# PLL lock and tracking

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Related historical model; exact IC and execution unverified.

## Circuit and configuration
Apply balanced three-phase 50 Hz reference to compatible SRF PLL; introduce a small phase step.

## Expected analytical result
Estimated frequency settles to 50 Hz; phase error returns near zero after transient.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Confirm model units, gains and lock range; not a CD4046 package model.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
