---
name: skill-quality-check
description: >-
  Review Agent Skills when authoring, revising, splitting, or assessing them.
  Check whether the right requests select the skill, its instructions and
  resources fit the job, and its behavior is verifiable.
---

# Skill Quality Check

## Establish scope

- Identify the requested outcome, the skill's consumers, and its canonical
  source. Inspect the relevant resources, neighboring skills, repository
  rules, and target runtime. A review does not authorize edits, publication,
  or execution that changes external state.

### References by task

- Authoring or revising (versions, templates, and helpers):
  [skill authoring conventions](references/authoring-conventions.md)
- New or materially revised skill, or blocked checks: [skill validation](references/skill-validation.md)
- Collection or historical usage review: [skill audit checklist](references/audit-checklist.md)

## Check selection and ownership

- Compare the frontmatter trigger with the actual workflow. Check whether
  intended requests select the skill and similar but unrelated requests do
  not. Keep the capability and trigger early in the description; leave
  execution details in the body.
- Keep the description concise and clear. Remove phrases whose omission
  leaves the capability and intended requests just as clear. Retain
  wording that distinguishes a matching request from a close nonmatch.
- Give each skill one coherent job. Keep project-specific policy with the
  project and domain rules with the skill or reference that owns them. Check
  the applicable name, metadata, and packaging rules; align app metadata
  with the actual trigger, scope, and expected output. This collection
  requires `agents/openai.yaml` unless a repository exception is recorded;
  include `display_name`, `short_description`, and `default_prompt`.
- Follow the repository's language policy. Use `SKILL.md` as the canonical
  entrypoint, not a separate skill per language. Check companion filenames
  and compare both editions for omitted or added conditions, changed
  instruction strength, or altered identifiers and commands. Check that
  localized links lead to the corresponding resource. Fix ambiguity in the
  canonical text rather than adding a translation-only note.
  Apply the same check to localized supporting documents; keep executable
  resources shared.
- Use `prose-quality-check` for wording and reader intent, and `security-check`
  for security-sensitive behavior, executable artifacts, or dependency
  adoption. Resolve companion skills from the available catalog.

## Review structure and resources

- Keep the default workflow, critical guardrails, and routing in `SKILL.md`.
  Link directly to the focused reference for each supported variant and
  state applicability once, in the lead-in or link label where possible.
  Put variant procedure in its reference, not in the routing list unless
  it changes which reference to read. Name links, headings, and files for
  the same subject.
- Show relationships in the structure: place a condition or annotation next
  to what it governs, group peer choices, and state shared context once.
  Say what to choose or combine when a list could otherwise be misread.
  Make a necessary condition explicit when placement cannot preserve it,
  including when an item is meant to be used separately.
- Keep a rule in one authoritative place. Keep real differences between
  variants in their own instructions; do not add a variant or step merely
  for symmetry or because a tool supports it. Keep examples that clarify a
  likely mistake or demonstrate a supported workflow. When a standalone
  artifact needs a rule to stay usable, retain the necessary wording there
  and keep its authoritative source clear.
- Remove wording, status labels, links, and files that no longer help the
  agent select, perform, or verify the work. After removal, reassess the
  remaining headings, filenames, and boundaries. Merge sections that no
  longer serve separate needs; split content only when the reader has a
  reason to use it separately. Do not remove actual prerequisites,
  permissions, evidence, or compatibility constraints for brevity.
- Keep `SKILL.md` and its references concise. For new or revised skills,
  prefer a tested helper for repeatable, fully mechanical checks when it
  simplifies the workflow. Reuse existing checkers; keep judgment, safety
  gates, and interpretation in the instructions. Follow the repository's
  tooling and dependency policy.
- Use assets for reusable outputs. Retain a template extension only when a documented process
  consumes it as a template. For rendered outputs, distinguish the editable
  source, required derivatives, and intended consumers; exclude transient
  render files from committed outputs.
- Before a rename, consolidation, or retirement, map each retained trigger,
  guardrail, resource, and consumer to its destination. Update public indexes,
  callers, generated copies, and deployment metadata. Use the owning
  packaging procedure from project policy or the available skill catalog.
  If it cannot be resolved, stop the managed changes, not the static review.

## Verify and report

- Run the checks justified by the change.
- Report actionable findings with their location, evidence, consequence, and
  smallest correction. State what was verified and what could not be checked.
  Keep target-skill findings, input gaps, ambiguity in this checker, and
  unavailable measurements distinct when evaluating this checker.
