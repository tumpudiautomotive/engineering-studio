# Test results

Automated software tests of Engineering Studio, version 1.1.0-rc4, run on 2026-12-24 on a Windows computer. They check the software against known answers and expected behaviour. They are not measurements on hardware. Every file is listed in [test-results.json](test-results.json), including the failures.

## Summary

| Group | Passed | Failed | Skipped |
|---|---|---|---|
| Python tests | 1221 | 38 | 48 |
| Window test files | 24 | 0 | 0 |

0 test files did not finish within 240 s and are not counted as passed. Skipped tests need tools or hardware that this computer does not have, or were switched off. 4 files were run again on their own with a longer limit, because the computer was busy in the full run: `app/tests/test_board_languages.py`, `app/tests/test_diagnostic_cycle_loop.py`, `app/tests/test_field3d.py`, `app/tests/test_switching_machines.py`.

## What failed

- `app/tests/test_admin_policy.py`: 4 failed, 1 passed. test_admin_roles_csrf_and_locked: AssertionError: 403 != 200; test_durable_allow_and_block: AssertionError: False is not true; test_no_db_readonly: AssertionError: False is not true
- `app/tests/test_ai_link.py`: 6 failed, 4 passed. test_access: AssertionError: 403 != 404; test_account_page: AssertionError: '(test key)' unexpectedly found in '<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,ini; test_circuit: AssertionError: 'Simulations are switched off on this server. Ask its owner to finish the set-up' is not None
- `app/tests/test_ai_live.py`: 1 failed, 2 passed. test_every_action_reaches_the_screen: ValueError: Simulations are switched off on this server. Ask its owner to finish the set-up
- `app/tests/test_datasheet_advanced.py`: 1 failed, 22 passed. test_drawing: IndexError: list index out of range
- `app/tests/test_deep_engineering.py`: 1 failed, 16 passed. test_pdf_table: studio_pdf.LayoutUnavailable: PDF layout support not installed; install requirements-pdf-layout.txt
- `app/tests/test_deployment.py`: 1 failed, 6 passed. test_access_is_denied_unless_allowed: AssertionError: False is not true
- `app/tests/test_diagnostic_converter.py`: 5 failed, 18 passed. test_native_startup_is_not_steady: FileNotFoundError: [Errno 2] No such file or directory: '(path)'; test_native_dcm: FileNotFoundError: [Errno 2] No such file or directory: '(path)'; test_native_ccm[buck]: FileNotFoundError: [Errno 2] No such file or directory: '(path)'
- `app/tests/test_diagnostic_converter_step26.py`: 1 failed, 14 passed. test_dcm_native_opt_in: FileNotFoundError: [Errno 2] No such file or directory: '(path)'
- `app/tests/test_diagnostic_waveform_requirements.py`: 1 failed, 9 passed. test_automatic_pwm_windows: FileNotFoundError: [Errno 2] No such file or directory: 'evidence\\cycle_examples\\semiconductor_buck_request.json'
- `app/tests/test_final_eight.py`: 1 failed, 20 passed. test_pdf_legend: studio_pdf.LayoutUnavailable: PDF layout support not installed; install requirements-pdf-layout.txt
- `app/tests/test_finalisation.py`: 4 failed, 1 passed. test_bootstrap_and_catalog: AssertionError: 403 != 200; test_disabled_and_continuous: AssertionError: 403 != 503; test_job_submit_reconnect_cancel_and_expiration: AssertionError: 403 != 202
- `app/tests/test_hosted_live_preview.py`: 1 failed, 1 passed. test_gate_and_queue_ownership: RuntimeError: Execution disabled
- `app/tests/test_hosted_workspace.py`: 1 failed, 3 passed. test_assets: AssertionError: unexpectedly None
- `app/tests/test_license_pdf.py`: 3 failed, 2 passed. test_blank_visual_no_inference: studio_pdf.LayoutUnavailable: PDF layout support not installed; install requirements-pdf-layout.txt; test_plot: studio_pdf.LayoutUnavailable: PDF layout support not installed; install requirements-pdf-layout.txt; test_table_dimensions_pins: studio_pdf.LayoutUnavailable: PDF layout support not installed; install requirements-pdf-layout.txt
- `app/tests/test_pcb_boards.py`: 1 failed, 1 passed. test_board_grows_for_large_parts: AssertionError: False is not true : [{'level': 'error', 'kind': 'copper-clearance', 'message': 'Driverc pad 1 and Track 76 are too close: 0.24 mm, needs 0.25 mm.', 'at': [62.5, 3.1099999999999994]}]
- `app/tests/test_phase2_magnetic_completion.py`: 1 failed, 8 passed. test_all_isolated_converters: ValueError: Magnetic implicit evaluation/time budget exceeded
- `app/tests/test_queue.py`: 5 failed, 1 passed. test_cancel_block_and_limit_for_one_account: ValueError: Durable access policy not configured; test_failure_frees_the_place: ValueError: Durable access policy not configured; test_fair_order: ValueError: Durable access policy not configured

## Not finished in time

None.

## Ready examples

All 118 ready examples were run on 2026-12-24 in the calculation container of the server, with the limits every visitor has, and all finished. 106 run a program on a microcontroller board. The measured values of each are in [tested-examples.json](tested-examples.json), and on [a page of its own](tested-examples.md).

How close results are to exact answers is measured separately: [accuracy benchmark](benchmark.md).

## Limits

- Models are approximate. A passed test shows that the software calculates as expected; a real board still needs its own measurements.
