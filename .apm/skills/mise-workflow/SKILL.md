---
name: mise-workflow
description: >-
  Configure and review mise-managed tool versions, lockfiles, task interfaces,
  installation, updates, and CI execution. Use when creating or editing
  mise.toml, mise.lock, .mise/tasks, mise version policy, or repository task
  conventions; pair with the ecosystem Skill that owns language dependencies.
---

# mise Workflow

## Scope

Use this skill for mise itself, tool versions and locks, tasks, installation,
updates, and migrations. Use the ecosystem skill for runtime compatibility
and package-manager commands. Use `security-check` when introducing, updating,
downloading, locking, or running tools. Use `github-actions-quality-check` for
CI events, permissions, runners, and action pins. Use the credential provider
skill for retrieval and credential management.

## Workflow

1. **Read the project configuration.**
   - Read repository guidance, mise configurations and tasks, version files,
     package-manager locks, CI, and instructions for contributors.
   - Verify the origin and exact version of the mise executable before running it.
     Use `mise --version`, `mise config ls`, `mise tasks ls`, and command help
     to inspect the project. Set up a supported executable if needed within
     the authorized scope.
2. **Set the mise baseline.**
   - Read [tool and lock management](references/tool-and-lock-management.md).
   - Use the project's `min_version` in CI. Allow newer releases locally.
     When setting or raising the baseline, choose a current stable release
     that supports the configuration and tasks.
   - If the installed mise is older than the baseline, set up a supported
     version before changing or running project tasks.
3. **Select and lock project tools.**
   - Prefer `core`, then Aqua, then direct official releases. Use Git source
     when the project needs a source revision. Verify the publisher, supported
     platforms, and artifact before choosing a backend.
   - Keep one version source per tool. Enable the ecosystem version files
     that mise should read with `idiomatic_version_file_enable_tools`.
   - Set `lockfile = true`, `locked = true`, and
     `minimum_release_age = "7d"` in `[settings]`. Generate and commit
     `mise.lock` for every supported platform, then install from that lock.
4. **Define the task interface.**
   - For a pnpm or uv workspace, use `monorepo-workflow` when deciding package
     boundaries, shared settings, or which operations span packages.
   - Read [task conventions](references/task-conventions.md). Use file tasks
     under `.mise/tasks/` and give each public task a distinct use.
   - Put deterministic checks from operating instructions into the relevant
     task. Update the instructions and CI when the task takes over a check.
   - Give updates explicit tasks and use lock-enforcing commands for routine operations.
5. **Limit the task environment.**
   - Keep entry points small and put shared behavior in tested code. Keep a
     security boundary in a task only if fake executables can exercise the
     whole boundary through its behavior.
   - For tasks that need a restricted environment, deny inheritance and
     allowlist the required variables. Use the baseline mise version to test
     the final process after all configuration layers load. For secrets,
     see [secrets supplied to tasks](references/task-conventions.md#secrets-supplied-to-tasks)
     and [isolation within a task](references/task-conventions.md#secret-isolation-within-a-task).
6. **Align local and CI use.**
   - Use the same `mise run` entry points in the README, operating instructions,
     and CI. Route retained compatibility commands to the same implementation.
   - For GitHub Actions, use [the CI example](references/ci.md) to install the
     standard tools, restore project dependencies, and run the checks. Keep
     workflow events and permissions with `github-actions-quality-check`.
7. **Verify and report.**
   - Run `mise tasks validate`, inspect `mise tasks info` for changed tasks,
     replay `mise install --locked`, and exercise every changed task with safe
     fixtures or sandboxed inputs.
   - Verify ordinary tasks respect their declared effects and dependency locks.
     Exercise live operator tasks only with explicit authorization.
   - Report exact mise and tool versions, supported platforms, artifact and
     cooldown evidence, task results, and lockfile changes. Report blockers and exceptions.

## Completion Checklist

- CI runs the mise release specified by `min_version`.
- Managed tools resolve from committed lockfiles.
- Every supported platform has the required lock metadata and provenance.
- Secondary ecosystem version files agree with the mise tool contract.
- Each public task has a distinct, documented purpose.
- Local and CI commands use the same task interface without implicit updates.
- Secret-bearing tasks fail closed and constrain the application environment.
- The relevant ecosystem, security, test, and GitHub Actions checks passed or
  have concrete blockers.
