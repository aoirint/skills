# Skill Validation

## Check the packaged skill

- Run the repository's structural validators and applicable Markdown,
  formatting, packaging, and integrity checks. Confirm changed links resolve
  and changed metadata and deployed files match the canonical source and
  local policy. Try changed scripts with representative inputs.
- If a validator cannot start, prefer an existing, reviewed lockfile-backed
  environment. Otherwise identify the exact dependency and use an isolated
  invocation that meets the applicable provenance and cooldown policy. Record
  the command and resolved version. Do not silently omit the check or change
  the project or user environment just to run it; report a blocker if the
  dependency cannot be reviewed or run. In a read-only review, a check that
  never started is unverified, not failed; do not imply a dependency was
  rejected if it was not reviewed.
- For rendered artifacts, check the declared consumers or renderers. Syntax,
  image dimensions, and a preview in another renderer are not evidence of
  compatibility or readability in the intended consumer.
- For consolidation, check the retained entry paths and guardrails as well
  as retired references. Follow the project packaging procedure for
  generated and installed copies.

## Test mechanical helpers

- Test new helpers and changed behavior: include passing, failing, and
  invalid-input cases as applicable. Check the actual CLI and exit status
  when callers depend on them.
- Use the repository's pinned runtime and test runner, with locked direct
  and transitive dependencies. Pin uv and Python for maintained test runs.
  The pinned Python version also pins standard-library `unittest`; lock an
  external runner and its dependencies with the test environment. Check
  that routine runs reject stale locks.
- Keep the use condition and next action in the skill. Put the CLI contract
  in help or a short adjacent document, and executable examples in tests.
  Put any non-obvious design rationale or invariants beside the helper for
  maintainers. Routine use should run the helper, not load its design notes.

## Test behavior

1. Before execution, define two or three realistic scenarios for new or
   materially revised skills: a typical case and a boundary or near-miss.
   Give each an observable critical requirement. For consolidation, also
   cover every retained entry path and an unseen case for the resulting
   skill's own trigger, even if that takes more than three scenarios.
2. If the trigger changed, measure actual loading in a supported runtime
   when possible. Compare intended requests and close nonmatches. A manual
   read tests the instructions, not whether the runtime selects them.
3. For findings that depend on external evidence, test both complete and
   incomplete inputs. For audit-only work, missing evidence stays unknown.
   For an apply operation, retain the intended values or request payload and
   require a read-back check. Do not equate a plan or an execution claim with
   a verified outcome.
4. Give the skill and scenario to a fresh executor without prior outcomes
   or proposed fixes. Score the deliverable against the fixed requirements
   and inspect reported ambiguity and discretionary decisions. Use
   `empirical-prompt-tuning` for an explicitly requested tuning loop when
   available; otherwise report the extent and limits of scenario validation.
5. Fix one related issue at a time and rerun with a fresh executor. Record
   the skill revision, results, changes, stopping reason, and any unavailable
   measurements. Keep test evidence in the review record rather than in the
   reusable skill.
