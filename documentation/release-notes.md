# Phase 1 test documentation release

Both the current component catalogue and retained educational guides are aligned to candidate 05 + optional MCP add-on 06 as of 19 December 2026. Current registration and tested behavior are identified separately. User-facing workflows, component descriptions, pins and configurable defaults are public; implementation and licensing analysis are restricted to developer documentation.

The full local Studio and static browser demo are separate. Hosted beta, all-vendor native MCU execution, complete model/pin extraction, production PCB closure, full thermal/EMI/multiphysics acceptance and public/commercial distribution remain pending. The documentation archive is static; it does not install, start, or publish the simulator.

See [current test status](release-status.json) and [testing examples](tested-examples.html).

## Server package update (20 December 2026)

Studio can now be installed as a single server package on Windows or Linux. The interface is a separate, replaceable part, so menus and layout may change; component names, pins, units and simulation behaviour do not. Hosted simulations may run for up to 240 seconds by default, and access is by invitation.

## Windows trial update

For the compiled host examples, use the bundled controller and select the matching protocol and board. Run the 400-step bench example and check for successful completion and stop acknowledgements. The Windows controller now preserves message checksums. This test uses a simulated board.

For a live RC circuit, start continuous mode, pause, resume and stop. Confirm that simulated time advances after resuming. Signal pins and component defaults are unchanged. For an independent finite test, connect a 3 V step through a 2 kΩ resistor to a 1 µF capacitor. Connect the capacitor return and source negative to ground. Set initial voltage to zero, duration to 6 ms and maximum step to 4 µs. The final capacitor voltage should be about 2.85 V.

The example PCB starts unrouted. Disconnected VIN, GND and OUT are expected before routing. Resolve all findings and inspect fabrication exports before considering manufacturing.
