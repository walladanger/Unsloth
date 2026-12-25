# Security audit — walladanger/Unsloth

Scope: the repo's own security guard tooling and its test integrity, not the
upstream attack surface.

## Findings fixed on this branch

### 1. Parallel-isolation guard red on `main`

`tests/studio/test_backend_ci_parallel_isolation.py::test_every_tight_elapsed_bound_is_isolated`
fails on `origin/main` (`a739bb9064`): two studio backend tests compare
clock-derived values while running under `pytest -n 4`:

- `studio/backend/tests/test_rag_upload_progress.py:520`
- `studio/backend/tests/test_training_worker_leftovers.py:94`

Both are poll deadlines (`deadline = monotonic() + 30/240` inside a readiness
loop); descheduling can only delay the poll, it cannot falsify the condition —
the same benign shape already recorded ~20 times in `BENIGN_TIMING`. Fixed by
adding both `(file, enclosing function)` pairs to `BENIGN_TIMING` with reasons,
per remedy 2 of the guard's own failure message. Isolation (remedy 1) was
rejected because these are not performance claims and isolating them would
needlessly serialise two healthy suites in `studio-backend-ci.yml`.

### 2. Host-dependent marker evaluation in the pin-coverage guard

`test_digest_pinned_packages_are_pinned_on_every_supported_python` evaluates
requirement markers with `{"python_version": ...}` only. `packaging`'s
`Marker.evaluate` merges that dict on top of the host's `default_environment()`,
so `scikit-learn==1.7.1; sys_platform != "win32"` (studio
`requirements/extras.txt`, gated intentionally by upstream #25932) evaluates
True on Linux CI and False on Windows — the guard's verdict flipped per host
and contradicted its own "offline and deterministic" contract. Fixed by
evaluating against `_MARKER_ENV`, a fixed representative POSIX environment.
CI verdicts are unchanged (linux == linux); Windows hosts now agree with CI.

### 3. Toolchain-dependent fixture digests

`test_the_fixtures_are_published_atomically` pinned sha256 prefixes of the raw
archive bytes of the generated security fixtures. The archives are no longer
committed (0a12e131e5) — they are generated per run — and DEFLATE output
depends on the interpreter's zlib build (Python 3.14 ships zlib-ng; its bytes
differ from the classic-zlib digests the guard pinned). Fixed by pinning
canonical digests over the decompressed members (name + bytes), which are what
the scanner reads and are stable across toolchains. Verified: the new pinned
values equal the canonical digests of the last committed (reviewed) archives
from `0a12e131e5^`.

## Verified, no action needed

- `scripts/risky_loaders_baseline.json` on `a739bb9064` records all 201 call
  sites; `python scripts/lint_risky_loaders.py` exits 0. (An earlier local
  "missing entry" for `unsloth/_compressed_quantize.py` was already fixed
  upstream; the fork-side duplicate change was dropped during rebase.)
- `tests/security/conftest.py` network-blocker fixture is per-test autouse and
  correctly scoped; the one local leak observed is a pytest 9.0.3 Windows
  multi-drive bug (TEST_RESULTS.md item 3), not repo code.