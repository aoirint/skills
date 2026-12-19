---
name: agents-md
description: >-
  Write, revise, or review AGENTS.md. Keep repository instructions concise,
  scoped to the paths they govern, and separate from on-demand procedures.
---

# AGENTS.md

## Map the scope

Read the instruction files applicable to the requested paths, including
relevant nested files. Verify how each intended client discovers and
prioritizes them before changing their placement or scope. If you cannot
verify that behavior, preserve placement and report the gap.

## Decide what belongs

- Keep repository-specific rules agents need at the start: scope,
  prohibitions, approval boundaries, essential commands, and entry points.
  Put each rule at the narrowest scope that covers its intended work.
- Move reusable procedures to their existing skill owner; move detailed
  repository-specific guidance to its existing documentation owner. Add a
  new file only when no existing owner fits. Leave any mandatory trigger
  or restriction in the always-loaded instructions, with a precise pointer
  to the procedure. A pointer does not enforce the rule it links to.
- Remove duplicates, inactive rules, and context that no longer affects
  work. Do not shorten the file by dropping a safety gate or by assuming a
  reader will follow an optional reference.

## Check the result

Compare each moved or removed rule before and after: paths, trigger,
obligation, exceptions, and required references. Check that links resolve
and commands still apply. Keep a safeguard in place if its new coverage
cannot be verified. In a review, state the affected path, consequence,
and smallest useful fix.

Use `prose-quality-check` for general wording and `skill-quality-check` for
the design of the destination skill.
