# Repository audit — walladanger/Unsloth

Date: 2026-05 session on branch `walladanger-automatic-engine`, rebased onto
`origin/main` = `a739bb9064` ("Context parallel: the faster int8 LoRA base…").

## Shape

- Fork of `unslothai/unsloth`; default branch tracks upstream closely.
- Major areas: `unsloth/` (kernels/training), `unsloth_zoo` (installed
  dependency), `unsloth_cli/`, `studio/backend/` (FastAPI studio with its own
  test tree and CI), `scripts/` (lint/scan tooling with JSON baselines),
  `tests/security/` (offline deterministic security guards), `.github/workflows/`.

## Guard infrastructure worth knowing

- `scripts/lint_risky_loaders.py` + `scripts/risky_loaders_baseline.json`:
  every dynamic-import "risky loader" call site must be recorded with a
  justification. Verified green on `a739bb9064` (201 call sites).
- `scripts/scan_packages*` + `tests/security/test_scan_packages.py`:
  digest-pinned third-party packages must be exactly pinned across every
  supported Python; marker coverage is evaluated offline.
- `tests/studio/test_backend_ci_parallel_isolation.py`: static AST guard that
  fails CI when a studio backend test compares clock-derived values while also
  running under `pytest -n 4`; remedies are prescribed in the failure message
  (isolate, or record in `BENIGN_TIMING` with a reason).
- `.github/workflows/workflow-trigger-lint.yml` runs
  `pytest -q -n 4` over `tests/security` on `pull_request_target`.

## Baseline test state (before this branch's fixes)

Old base (pre-rebase), `UNSLOTH_FORCE_CPU=1`, Windows host:
119 failed / 979 passed / 13 skipped. Nearly all failures were Windows-host
artifacts (see TEST_RESULTS.md); a handful were genuine and are fixed here.