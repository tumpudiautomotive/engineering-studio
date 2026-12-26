# Custom footprint

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: workflow unverified. Not executed.

## Setup
Create a two-pad test package with 2.54 mm centre spacing; specify copper, mask and paste separately.

## Acceptance reference
Measure pad spacing and verify orientation; do not infer drill or pad diameter from pitch alone.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Part ID
ID: `action:server-dispatch:footprint`

Access: See server.py branch for endpoint

Limitations: Not an exhaustive API schema; delegated/dynamic routes may require further review. Never run trusted code or HIL without authorization.

Definition:
See the current public component entry for pins and exposed settings.
