# AGENTS.md — guidance for coding agents

This is the `walladanger/Unsloth` fork of `unslothai/unsloth`. Engineering
records for autonomous maintenance work live in [`docs/engineering/`](docs/engineering/).

## Environment

- Windows workstations in this project run the suite with
  `$env:UNSLOTH_FORCE_CPU = '1'` (CPU-only torch). CI runs on ubuntu-latest.
- Test pins (see `.github/workflows/workflow-trigger-lint.yml`):
  `pytest==9.0.3`, `pytest-xdist`, `pyyaml==6.0.2`, `vermin==1.8.0`.
- Run tests from the repository root; `tests/security` is self-contained and
  offline. `studio/backend/tests` needs the studio backend on `sys.path` and
  runs under `pytest -n 4` in CI.

## GitHub access

- The remote for this fork is `walladanger/Unsloth`. The `gh` CLI defaults to
  `unslothai/unsloth`; always pass `--repo walladanger/Unsloth` for
  fork-scoped commands.

## Known Windows-host artifacts (do NOT "fix" the repo for these)

These fail on a Windows workstation but pass on the Linux CI runners; they are
environment artifacts, documented with root causes in
[`docs/engineering/TEST_RESULTS.md`](docs/engineering/TEST_RESULTS.md):

1. `tests/security/test_desktop_updater_pointer.py` — bash/subprocess quoting
   artifacts when `python -c` snippets pass through `/bin/bash` on Windows.
2. `tests/security/test_amsi_parse_probe.py` — asserts host-has-no-AMSI; only
   true on Linux CI.
3. pytest 9.0.3 on Windows leaks an autouse fixture from a subdir `conftest.py`
   to root-level tests when cwd and test args are on different drives (C: vs
   D:). Same-drive runs never leak. Upstream pytest bug, not repo code.
4. AppImage/notarization/integrity suites expect macOS/Linux toolchains.

## Deterministic guards

Several security guards are deterministic by contract ("offline and
deterministic" per their docstrings). When touching them, keep every input —
including the host platform and the interpreter's zlib build — pinned; see
`tests/security/test_scan_packages.py` for the two host-leak defects fixed in
this fork and how they were repaired.