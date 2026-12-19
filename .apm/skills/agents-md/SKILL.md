---
name: agents-md
description: >-
  Use when creating, shortening, reorganizing, or reviewing AGENTS.md files.
---

# AGENTS.md

## Map the scope

Read the instruction files applicable to the requested paths, including
relevant nested files. Verify how each intended client discovers and
prioritizes them before changing their placement or scope.

## Decide what belongs

- Keep repository-specific rules agents need at the start: scope,
  prohibitions, approval boundaries, essential commands, and entry points.
  Put each rule at the narrowest scope that covers its intended work.
- Move reusable procedures to their existing skill owner; move detailed
  repository-specific guidance to its existing documentation owner. Add a
  new file only when no existing owner fits. Leave any mandatory trigger
  or restriction in the always-loaded instructions, with a precise pointer
  to the procedure.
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
