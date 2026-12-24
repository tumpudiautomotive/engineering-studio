# Digital isolation

> Instructional material from the earlier guide collection. No individual execution is claimed; check the current candidate reference and tested examples.


Status: Conceptual; native model unconfirmed.

## Circuit and configuration
Use independent 3.3 V supplies and grounds on both sides of digital isolator; apply 1 kHz input.

## Expected analytical result
Output follows input with model-dependent delay without direct conductive ground connection.

## GUI and measurement procedure
Place the required parts on a blank canvas, wire named terminals, configure values and reference ground. Select DC operating point, AC sweep or transient analysis as appropriate to the stimulus above. Run, inspect voltage/current traces, stop and record the result. Exact GUI labels and screenshots pending Alpha V2.

## Diagnostics
Functional model does not verify isolation rating or CMTI.

## Historical model definition
See the current public component entry for pins and exposed settings.

Acceptance: compare with analytical reference using actual model assumptions; record build, settings, traces and deviations. No execution claimed.
