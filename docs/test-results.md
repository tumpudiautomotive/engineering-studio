# Test results

Automated software tests of Engineering Studio, version 1.1.0-rc4, run on 2026-12-26 on a Windows computer. They check the software against known answers and expected behaviour. They are not measurements on hardware. Every file is listed in [test-results.json](test-results.json), including the failures.

## Summary

| Group | Passed | Failed | Skipped |
|---|---|---|---|
| Python tests | 1507 | 0 | 50 |
| Window test files | 35 | 0 | 0 |

0 test files did not finish within 900 s and are not counted as passed. Skipped tests need tools or hardware that this computer does not have, or were switched off.

## What failed

Nothing failed.

## Not finished in time

None.

## Ready examples

All 119 ready examples were run on 2026-12-26 in the calculation container of the server, with the limits every visitor has, and all finished. 107 run a program on a microcontroller board. The measured values of each are in [tested-examples.json](tested-examples.json), and on [a page of its own](tested-examples.md).

These runs show that every example runs to its end. They do not judge the design of the examples: noise, heat and load are on the page of each example and depend on its parts and values. How close results are to exact answers is measured separately: [accuracy benchmark](benchmark.md).

## Limits

- Models are approximate. A passed test shows that the software calculates as expected; a real board still needs its own measurements.
