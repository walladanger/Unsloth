# Work queue — walladanger/Unsloth maintenance

## Done on this branch

| Item | Verdict | Fix |
|---|---|---|
| CI `workflow-trigger lint` red on `main` (isolation guard) | Genuine defect | Two poll deadlines recorded in `BENIGN_TIMING` with reasons |
| Pin-coverage guard flips verdict per host (`sys_platform` leak) | Genuine defect | Evaluate markers against a fixed POSIX `_MARKER_ENV` |
| Fixture digest guard fails on zlib-ng interpreters | Genuine defect | Pin canonical decompressed-member digests |
| `_compressed_quantize.py` risky-loader baseline entry | Already fixed upstream | Dropped redundant local change during rebase |

## Deliberately NOT changed (Windows-host artifacts)

| Failing group | Root cause | Why not "fixed" |
|---|---|---|
| `tests/security/test_desktop_updater_pointer.py` (17) | `python -c` snippets mangled through `/bin/bash` quoting on Windows | Tests are correct; CI runs them on ubuntu-latest |
| `test_network_blocker_does_not_leak.py::test_a_later_suite_gets_a_working_socket_back` | pytest 9.0.3 Windows bug: subdir-conftest autouse fixture leaks to root tests when cwd and args are on different drives | Upstream pytest bug; minimal repro verified; repo fixture is correct |
| `test_amsi_parse_probe.py::test_the_probe_reports_on_a_host_without_amsi…` | Test asserts the host has no AMSI; false on Windows | Test is Linux-conditional by nature; passes on CI |
| AppImage / notarization / integrity suites | Require macOS/Linux toolchains | Out of scope for a Windows workstation |

## Open / follow-up

- None blocking. If upstream changes `studio/backend/requirements/extras.txt`
  or the studio CI halves again, re-run
  `tests/security/test_scan_packages.py` and
  `tests/studio/test_backend_ci_parallel_isolation.py`.