# Skill Audit Checklist

## Bound the evidence

- Name the review question, included skills, exclusions, and source revision.
  Distinguish canonical sources from generated deployments. Record what was
  read, excluded, unavailable, or only partially inspected; do not generalize
  a sample to the collection.
- Separate discoverability, observed selection, instructions actually
  delivered, and application. Current source establishes a current contract,
  not historical behavior.
- For authorized historical evidence, preserve the source revision and
  distinguish the original request, later changes, superseded instructions,
  retries, and delegated work. Do not double-count work or use an executor's
  own completion claim as independent verification.
- Leave missing artifacts, exact commands, historical behavior, and intended
  values unknown. In a read-only audit, distinguish a check blocked before
  execution from a check that ran and failed. Do not install dependencies
  or run a script with side effects just to close an evidence gap.

## Use the findings

- Distinguish an absent rule from a rule that was available but not applied.
  Separate a proposed design improvement from an observed defect and an
  intentional exception from an accidental omission.
- Prioritize by demonstrated impact, confidence, scope, and maintenance cost.
  Identify shared causes and dependencies rather than counting the same
  correction twice. Report serious problems without expanding repair scope.
- Keep measured behavior and effort separate from estimates. Do not infer
  savings from file length or causation from co-occurrence.
- Before publishing findings or fixtures, use `security-check` and verify
  the evidence may be shared. Support public claims with public sources or
  label them as design reasoning; do not publish private evidence merely
  because its identifying details were removed.
