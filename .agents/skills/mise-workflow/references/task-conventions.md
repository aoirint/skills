# Task conventions

## Core task names

Use these names when the repository has the corresponding operation.

| Task | Action |
| --- | --- |
| `sync` | Install project dependencies from package-manager locks. |
| `dev` | Start the development process. |
| `format` | Format source files. |
| `lint` | Run static checks such as linters, formatting checks, and type checks. |
| `test` | Run tests and check coverage. |
| `check` | Run `lint` and `test`. |
| `build` | Produce build output. |
| `update` | Update tools or project dependencies. |
| `clean` | Remove generated or temporary files. |

## Public task names and scope

Name operations that people run independently. Put repeatable pass/fail
checks from operating instructions into tasks and use those tasks in the
instructions and CI.

Use an unqualified operation name for the workspace, including tasks spanning
packages or checking package boundaries. For an operation that starts from
one package, use `<package-name>:<operation>`, such as `web:check`. Take the
package name from its manifest. Use the short name of a scoped package if
it is unique. If short names collide, use a unique, file-compatible prefix
that includes the scope, such as `staff-web:check` for `@staff/web`.
Preserve compatibility when migrating established names.

Name operational tasks with a verb that describes the action. When people
update tools and project dependencies separately, use `update:tools` for tools
such as the package manager itself and `update:deps` for dependencies it manages.
For a dependency update that starts from the `web` package, use `web:update:deps`.

## File tasks

Put file tasks in `.mise/tasks/`. Use executable `.mts` entry points and a
mise-managed Node.js runtime, including for tasks that invoke one external
command. In Python projects that do not use Node.js, use executable `.py`
entry points with the uv workspace layout below.

Put shared implementation in `.mise/lib/` and task tests in `.mise/tests/`.
Check that file tasks are discovered and can run directly on the supported
platforms. Keep the entry points small and forward arguments as an array.

### pnpm workspace for TypeScript tasks

When using pnpm for TypeScript mise tasks, default to using the existing
pnpm workspace or creating one at the repository root. Keep `.mise` as a
workspace member. Create `.mise/package.json` with `"private": true` even
when the tasks have no npm dependencies. Declare any npm dependencies
used by the tasks in this manifest and use the workspace root's
`pnpm-lock.yaml`.

Use the `node-quality-check` template for the root `pnpm-workspace.yaml`,
including its comments. Preserve existing member patterns and any stricter
policy settings. Add `.mise` to `packages` if the existing patterns do not
already include it.

```yaml
packages:
  # Manage mise task dependencies with the workspace lockfile.
  - '.mise'
```

### uv workspace for Python tasks

For Python mise tasks, use the existing uv workspace or create one at the
repository root. Create `.mise/pyproject.toml` even when the tasks have no
third-party dependencies. Give the member a unique project name such as
`mise-tasks`, set `package = false` under `[tool.uv]`, and declare task
dependencies in `[project]`. Follow `python-quality-check` for Python
compatibility and uv dependency policy.

Include `.mise` in `[tool.uv.workspace].members` in the workspace root's
`pyproject.toml`. Preserve existing member patterns and policy settings. Use
the workspace root's `uv.lock`. From the workspace root, run the script with
the member's locked environment.

```shell
uv run --locked --package mise-tasks .mise/tasks/check-inputs.py
```

Keep dependency declarations in the member manifest and omit inline script
metadata so uv uses the workspace environment. If dependency installation is
a separate step, sync the task member before running tasks with `--no-sync`.

## Task execution and dependencies

- Put reusable internal steps in hidden tasks.
- Declare actual prerequisites as task dependencies.
- Put platform-specific branches in a tested script or declare and verify
  the supported platforms for the public task.
- Use the package manager's locked mode, such as `uv run --locked` or
  `pnpm install --frozen-lockfile`. After installing dependencies, use the
  package manager's no-sync option when available.
- Run updates separately from routine tasks. Confirm the target and expected
  versions, scope the command accordingly, and show the configuration and
  lockfile changes.
- Run `clean` separately from validation. Limit it to documented repository
  paths and use the tool's cleanup command or a recoverable operation.

## Test entry points

Use `test` for the default suite. Add a suffix when people run a suite
independently, as in `test:unit` or `web:test:e2e`.
Use a reproducible environment for the default suite. Give suites that need a
running application, a database, or credentials their own task. Document the
prerequisites and run the task in an environment that provides them.
Run shared test cases once per required CI environment.

## Secrets supplied to tasks

Default to fnox's [OS keychain provider][fnox-keychain] locally. Pin fnox in
`mise.toml` and lock it with `mise.lock`. In `fnox.toml`, set a stable
`service` and record references by key name.
`env = "exec"` keeps these values out of fnox shell integration and makes
them available for a mise task grant.

On Linux, use a Secret Service over D-Bus, such as GNOME Keyring in an
Ubuntu Desktop 24.04 or 26.04 session. Use Credential Manager on Windows
and Keychain on macOS. The login session needs access to the unlocked
store. Report the setup needed if the store is unavailable.

```toml
env = "exec"

[providers.keychain]
type = "keychain"
service = "com.example.myapp"

[secrets]
API_TOKEN = { provider = "keychain", value = "API_TOKEN" }
```

Configure [mise's fnox integration][mise-fnox] in `mise.toml`. Task grants
require mise 2026.10.4 or later, fnox 1.39.0 or later, and
`[settings].experimental = true`.

```toml
[settings]
experimental = true

[secrets.fnox]
```

In `.mise/tasks/publish.mts`, declare the required keys in the file header.
`mise run publish` resolves those keys through fnox for the task.

```typescript
#!/usr/bin/env node
//MISE secrets=["API_TOKEN"]
```

In CI, select the [fnox configuration for the CI profile][fnox-profiles]
with `FNOX_PROFILE=ci`. Each key in `fnox.ci.toml` replaces the entire
definition of the matching key in `fnox.toml`. With no provider or value
declared for the key, fnox reads it from the environment.
`if_missing = "error"` makes fnox fail if the key is absent. Pass
`FNOX_PROFILE` and `API_TOKEN` to the CI step that runs only `mise run publish`.
Both paths use the file task's grant. Have the task fail before the
operation if the value is empty.

```toml
[secrets]
API_TOKEN = { if_missing = "error" }
```

[mise-fnox]: https://github.com/jdx/mise/blob/28b789153d9376cae51787e5f281d86d24bcfe8a/docs/environments/secrets/fnox.md
[fnox-keychain]: https://github.com/jdx/fnox/blob/62e51a47c0febc8a2df721f3d3ae140930b931cc/docs/providers/keychain.md
[fnox-profiles]: https://github.com/jdx/fnox/blob/62e51a47c0febc8a2df721f3d3ae140930b931cc/docs/guide/config-files.md

## Secret isolation within a task

When a task runs multiple processes, define which process needs each value.
Locally, mise supplies secrets to the task that declares them, and its child
processes can inherit them. In CI, task dependencies can also inherit
variables from the workflow step.

Use an outer credential task and a separate application task when the
application must receive a narrower environment.

1. Start the credential task with only its required inherited variables when
   mise sandboxing is available.
2. Select the declared inputs. When reading provider objects directly,
   retrieve only the selected objects and validate their identity.
3. Check that required values are present without printing them.
4. Remove access tokens, secret identifiers, and temporary variables.
5. Invoke a hidden application task with environment inheritance denied and
   only the declared application variables allowed.

Public key names and repository-owned keychain labels can live in `fnox.toml`.
Keep private selectors, resource IDs, and secret values in local or CI secret
configuration. Keep them out of task definitions, tracked files, lockfiles,
logs, cache keys, and diagnostics.
Let the provider Skill define which immutable ID, collection/project identity,
key/name, duplicate, and rename checks establish object identity. Do not pass
secret values through `env KEY=value command`, an evaluated shell string, or
another argv-visible form. Disable shell tracing and verbose output on
secret-bearing paths.

Test with synthetic values and fake provider/application executables. Assert
the selected object calls, forwarded arguments, fail-closed behavior, child
environment names, and the mapping from each synthetic provider object to its
expected application variable. Let the fake application compare values in
memory without printing them. Capture stdout and stderr and assert that they do
not contain synthetic values, bootstrap tokens, or selectors. Do not use real
secret values as test fixtures or print the resulting environment values. Seed
unrelated sentinel variables and inspect the final application process after
nested mise configuration has loaded. Verify the allowlist boundary with the
baseline mise release before running the task with real credentials.
Run fake-provider boundary tests in ordinary `check` and CI validation.
In CI, use real secrets only in the workflow step for the authorized operation.
