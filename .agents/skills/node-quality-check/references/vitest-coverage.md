# Vitest coverage

Use `test-quality-check` for the coverage policy. Preserve the repository's
declared thresholds and scope. For a new gate, default to 100% statements and
branches for maintained first-party executable code. Enforce any explicitly
required additional metrics, including 100% lines and functions when the
repository requires all four.

1. Set `coverage.include` to cover the maintained scope, including files no
   test imports. Include first-party task scripts and shared task code when
   they are within the gate's scope. Verify that the report lists an untested
   file in scope and the gate fails when it misses the required thresholds.
2. Collect the suites that exercise the same source scope in one instrumented
   run when possible. If runs are split, merge compatible execution data for
   the same source revision before checking the thresholds. For Vitest shards,
   use blob reports and Vitest's coverage-enabled `--merge-reports` flow when
   supported by the pinned release. Keep the coverage thresholds in the merge
   step and fail the gate if an expected report is missing or incompatible.
   Use one complete instrumented run if the pinned runner cannot merge the data.
3. Set `coverage.thresholds` for the required metrics and make the gate fail
   below them. For the default per-file gate, use `perFile: true` with
   `statements: 100` and `branches: 100`. Add `lines: 100` and `functions: 100`
   when all four are required. Run the same source scope and threshold checks
   locally and in CI through the repository's validation entry point.
