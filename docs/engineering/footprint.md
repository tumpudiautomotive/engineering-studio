# Footprint selection

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: workflow unverified. Not executed.

## Setup
Use a manufacturer package drawing; map pin numbers, pad pitch, body outline, pin-one marker and exposed pad.

## Acceptance reference
For a 0.5 mm pitch package, adjacent pad centres must be 0.5 mm apart. Check land pattern against manufacturer recommendation.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.

## Part ID
ID: `action:server-dispatch:design-footprint`

Access: See server.py branch for endpoint

Limitations: Not an exhaustive API schema; delegated/dynamic routes may require further review. Never run trusted code or HIL without authorization.

Definition:
See the current public component entry for pins and exposed settings.
