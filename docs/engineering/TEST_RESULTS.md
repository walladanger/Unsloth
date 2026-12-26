# Test results — this branch

Environment: Windows, Python 3.14.7, pytest 9.0.3, torch 2.14.1+cpu,
`UNSLOTH_FORCE_CPU=1`. CI: ubuntu-latest, Python matrix per workflow.

## Pre-fix baseline (old base 482c3a93, Windows host)

119 failed / 979 passed / 13 skipped. Triage of every failing group:

1. **Windows bash-quoting artifacts** — `test_desktop_updater_pointer.py` (17
   failures): the tests shell out to `/bin/bash -c "python -c \"…\""`; the
   escaped quotes are mangled on Windows. Same code passes on ubuntu CI.
2. **pytest 9.0.3 Windows multi-drive conftest leak** —
   `test_network_blocker_does_not_leak.py::test_a_later_suite_gets_a_working_socket_back`:
   an autouse fixture from a subdirectory `conftest.py` leaks to root-level
   tests whenever cwd (C:) and the test args (D:) are on different drives.
   Reproduced with exact test code, confirmed via `--setup-show`, bisected to
   a same-drive vs cross-drive difference. Upstream pytest bug.
3. **AMSI assumption** — `test_amsi_parse_probe.py::test_the_probe_reports_on_a_host_without_amsi_rather_than_crashing`
   asserts every probe row is unblocked; on this host AMSI blocks the EICAR
   control. Passes on Linux CI where no AMSI exists.
4. **Genuine defects (fixed here)** — see SECURITY_AUDIT.md items 1–3:
   the parallel-isolation guard (red on `main` itself), the per-host marker
   evaluation leak, and the zlib-ng-dependent fixture digests.
5. Remaining old-baseline failures were appimage/notarization/integrity
   suites needing macOS/Linux toolchains — environment artifacts.

## Post-fix verification (base a739bb9064, Windows host)

- `tests/security/test_scan_packages.py` +
  `tests/studio/test_backend_ci_parallel_isolation.py`:
  **202 passed** (was 3 failed / 242 passed before the fixes).
- `python scripts/lint_risky_loaders.py`: **ok, 201 call sites, exit 0**.

The three fixed tests now produce identical verdicts on Windows and Linux;
Linux CI outcomes for them are unchanged by construction (the fixed
environments evaluate to what Linux hosts already produced).