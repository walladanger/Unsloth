# CI/CD status

Fork: `walladanger/Unsloth` (note: `gh` defaults to `unslothai/unsloth`;
always pass `--repo walladanger/Unsloth`).

## `main` before this branch

Run 51816023651 (commit `a739bb90`):

- **workflow-trigger lint (pull_request_target / cache-poisoning)** — FAILED:
  `tests/studio/test_backend_ci_parallel_isolation.py::test_every_tight_elapsed_bound_is_isolated`
  flags `test_rag_upload_progress.py:520` and `test_training_worker_leftovers.py:94`
  as clock-derived comparisons running under `-n 4`. Reproduced locally on
  `a739bb9064`; fixed on this branch (SECURITY_AUDIT.md item 1).
- **security suites (torch-dependent)** — success. The `test_scan_packages`
  failures found locally are Windows-host artifacts of the two host-leak
  defects; on Linux the marker leak is inert and CI's zlib matches the old
  pinned digests, so CI was green there while the tests were still latently
  broken.

## This branch

Expectation after push: `workflow-trigger lint` green (guard passes; the only
changed CI-relevant files are the two test modules). PR CI verified after push.