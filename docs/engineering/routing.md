# PCB routing and return paths

> Learning material. This page was not run as a circuit of its own; circuits that were run are in the tested examples.


Status: conceptual workflow; native support unconfirmed. Not executed.

## Setup
Place buck input capacitor close to half bridge; minimise commutation loop and keep switch node compact. Route feedback away from switching node.

## Acceptance reference
Inspect loop area, return continuity and clearance; compare extracted inductance if available.

## Verification procedure
Record software version, selected backend, inputs, units, output and any warnings. Compare against the acceptance reference; retain screenshots or exported data. Do not mark passed until executed.
