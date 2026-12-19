---
name: runbook-workflow
description: >-
  Use when writing or reviewing command-based runbooks for one outcome or a
  related set of routine operations.
---

# Runbook Workflow

## Define the scope

Cover one concrete outcome or a related set of routine operations. Make the
filename, title, and opening sentence describe the same outcome or group.
For a group, give each operation its own heading.

## Establish prerequisites

Start with a short list of the intended environment and prerequisites:
the OS or runtime, shell, working directory, tools, and access needed for
the procedure. Include only what affects execution. Link to the official
installation instructions for tools the audience is unlikely to have.

Give the reader a concrete way to meet any non-obvious prerequisite. If a
required prerequisite cannot be met, say that the procedure is blocked.

## Write the steps

- Put steps in execution order. Introduce each command block with a short
  sentence explaining what it does and when to run it.
- Make commands copyable in the stated shell. Define any input, variable,
  or path before it is used.
- Avoid commands that change the caller's shell state, such as changes made
  with `set` or `umask`. Do not ask readers to make the same changes in prose.
  Scope any required settings to the task or script that needs them.
- If a command depends on the previous step succeeding, give it a separate
  command block and say what to confirm before continuing.
- For alternatives, tell the reader to run only the applicable branch. Give
  each branch its condition and its own command block; use headings for branches
  with multiple steps. Do not present alternatives as one command sequence.
- Put complex mechanical checks in a repository task or script, such as a Mise
  task in a repository that already uses Mise. Write and run tests when adding
  or changing it. Document the short invocation, not a long inline command
  or a vague instruction to check.
- State how to recognize success. If a failed check would make the next step
  unsafe or invalid, say where to stop.
- Keep commands on one line when readable. When a command needs wrapping, use
  [long command examples](references/long-command-examples.md).
