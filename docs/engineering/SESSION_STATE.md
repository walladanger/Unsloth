# Session state

Branch: `walladanger-automatic-engine`, rebased onto `origin/main`
(`a739bb9064`). The earlier local change to `scripts/risky_loaders_baseline.json`
was dropped during rebase because upstream already contains the equivalent
entry (digest `73148fd1a3ba2e5d`).

Working-tree changes on this branch:

- `tests/studio/test_backend_ci_parallel_isolation.py` — two poll deadlines
  added to `BENIGN_TIMING` with reasons.
- `tests/security/test_scan_packages.py` — `_MARKER_ENV` / `_marker_covers_python`
  host-independent marker evaluation; canonical (decompressed) fixture digests.
- `AGENTS.md`, `docs/engineering/*` — records from the audit session.

Deliverable: one PR against `walladanger/Unsloth` `main` with the standard
agent-assessment block, followed by CI verification.