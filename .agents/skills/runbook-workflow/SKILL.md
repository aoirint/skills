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

## Write the steps

- Put steps in execution order. Introduce each command block with a short
  sentence explaining what it does and when to run it.
- Make commands copyable in the stated shell. Define any input, variable,
  or path before it is used. Keep one-line commands on one line when readable.
- If commands must run together and each depends on the previous command's
  success, use the shell's success-only chaining (such as `&&` in POSIX sh).
  If the reader must inspect a result or make a decision, split at that point.
- For alternatives, tell the reader to run only the applicable branch. Give
  each branch its condition and its own command block; use headings for branches
  with multiple steps. Do not present alternatives as one command sequence.
- State how to recognize success. If a failed check would make the next step
  unsafe or invalid, say where to stop.
- For multiline formatting, use [long command examples](references/long-command-examples.md).
