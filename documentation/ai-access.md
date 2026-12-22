# AI-assisted learning and testing

The public documentation is designed for students, engineers and AI assistants. Read the [AI index](llms.txt), search the [catalogue](catalog.json) and consult the [tested examples](tested-examples.html). Pins, exposed settings, known scope and usage directions are available without access to proprietary implementation code.

## For users
Ask an AI to explain what a component does, identify terminals and units, guide circuit wiring step by step, predict expected results, or help interpret a measured waveform. Share only non-sensitive example data. Require the AI to distinguish historical teaching content, catalogue registration, actual test evidence and unsupported features.

## For independent testers
A separately installed local MCP interface can discover available fixtures, construct small basic electrical circuits, run supported examples, read waveforms, check numeric expectations and inspect draft PCB DRC. Its native MCU fixtures require an explicit operator opt-in and a configured runtime. Have the operator register the local interface with the compatible AI client. This is not a public remote server and does not allow arbitrary scripts, firmware, existing PC files or host commands.

Current scope: nine predefined examples and restricted basic-circuit construction. Full GUI operation, arbitrary MCU programming, PCB placement/routing, physical hardware and remote access are outside the interface. Use the individual test evidence instead of assuming a registered component is fully validated.

The AI should report observed value, expected value, actual engine, pass/fail/blocked and limitations. For anything unverified, request a screenshot or test evidence rather than inventing a result.
