---
name: agents-md-workflow
description: >-
  Use when creating, shortening, reorganizing, or reviewing AGENTS.md files.
---

# AGENTS.md Workflow

## Map the scope

Read the instruction files applicable to the requested paths, including
relevant nested files. Verify how each intended client discovers and
prioritizes them before changing their placement or scope.

## Decide what belongs

- Keep repository-specific rules agents need at the start: scope,
  prohibitions, approval boundaries, essential commands, and entry points.
  Keep mandatory triggers and restrictions in always-loaded instructions
  with precise pointers to their procedures.
- Start with a root `AGENTS.md`. Add nested files when separate
  subproject instructions make their scope clearer.
- Move procedures that can be reused in other repositories into a suitable
  existing or new skill.
- Move repository-specific material that readers need only for particular
  tasks, such as design rationale and detailed procedures, from `AGENTS.md`
  to project documentation. Use `domain-architecture-docs-workflow` to
  choose the destination.
- Remove duplicates, inactive rules, and context that no longer affects
  work.

## Check the result

Compare each moved or removed rule before and after: paths, trigger,
obligation, exceptions, and required references. Check that links resolve
and commands still apply.

When reviewing, assess the applicable instruction files together. Recommend
changes to scope, organization, or ownership where they address the cause,
not just the wording. Cite the affected paths and explain the impact.

Use `prose-quality-check` for general wording and `skill-quality-check` for
the design of the destination skill.
