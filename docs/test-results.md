# Test results

Automated software tests of Engineering Studio, version 1.1.0-rc4, run on 2026-12-23 on a Windows computer. They check the software against known answers and expected behaviour. They are not measurements on hardware. Every file is listed in [test-results.json](test-results.json), including the failures.

## Summary

| Group | Passed | Failed | Skipped |
|---|---|---|---|
| Python tests | 1128 | 37 | 47 |
| Window test files | 23 | 0 | 0 |

2 test files did not finish within 240 s and are not counted as passed. Skipped tests need tools or hardware that this computer does not have, or were switched off. 2 files were run again on their own with a longer limit, because the computer was busy in the full run: `app/tests/test_board_languages.py`, `app/tests/test_pmsm_advanced.py`.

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
- `app/tests/test_phase2_magnetic_completion.py`: 1 failed, 8 passed. test_all_isolated_converters: ValueError: Magnetic implicit evaluation/time budget exceeded
- `app/tests/test_queue.py`: 5 failed, 1 passed. test_cancel_block_and_limit_for_one_account: ValueError: Durable access policy not configured; test_failure_frees_the_place: ValueError: Durable access policy not configured; test_fair_order: ValueError: Durable access policy not configured

## Not finished in time

- `app/tests/test_field3d.py`
- `app/tests/test_switching_machines.py`

## Converters built from real parts

19 of 118 ready examples are built fully from real parts with microcontroller feedback. Each was simulated for 12 ms on the server's calculation worker; the output is the mean over the last 2 ms, then the peak-to-peak ripple. Register date: 2026-12-22.

| Key | Example | Simulated output |
|---|---|---|
| `converter_llc_frequency` | LLC frequency feedback | 8.12 V, 0.11 V p-p |
| `converter_buck` | Buck converter | 12.00 V, 0.13 V p-p |
| `converter_boost` | Boost converter | 23.95 V, 0.43 V p-p |
| `converter_buck_boost` | Inverting buck-boost converter | −12.01 V, 0.31 V p-p |
| `converter_sync_buck` | Sync buck converter | 12.00 V, 0.13 V p-p |
| `converter_sync_boost` | Sync boost converter | 24.06 V, 0.32 V p-p |
| `converter_four_switch` | Four switch converter | 30.02 V, 0.87 V p-p |
| `converter_sepic` | SEPIC converter | 11.80 V, 0.52 V p-p |
| `converter_cuk` | Ćuk converter | −12.12 V, 0.49 V p-p |
| `converter_zeta` | Zeta converter | 11.88 V, 0.27 V p-p |
| `converter_interleaved_buck` | Interleaved buck converter | 12.00 V, 0.15 V p-p |
| `converter_interleaved_boost` | Interleaved boost converter | 23.93 V, 0.12 V p-p |
| `converter_flyback` | Flyback converter | 12.01 V, 0.80 V p-p, Vds 74 V |
| `converter_forward` | Forward converter | 12.05 V, 0.45 V p-p, Vds 57 V |
| `converter_push_pull` | Push pull converter | 12.03 V, 0.40 V p-p, Vds 61 V |
| `converter_half_bridge` | Half bridge converter | 12.04 V, 0.35 V p-p |
| `converter_full_bridge` | Full bridge converter | 12.03 V, 0.44 V p-p |
| `converter_llc` | LLC converter | 12.09 V, 0.09 V p-p |
| `converter_series_resonant` | Series resonant converter | 12.12 V, 0.03 V p-p |

## Limits

- Models are approximate. A passed test is not proof that a circuit is safe or that a board meets a standard.
- The other ready examples still contain ideal blocks.
- The dual active bridge from real parts is not finished: its simulation is still too slow for the server's time limit.
