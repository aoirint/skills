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
package name from its manifest. Shorten scoped names only when the result is unique.
Preserve compatibility when migrating established names.

Name operational tasks with a verb that describes the action. When people
update tools and project dependencies separately, use `update:tools` for tools
such as the package manager itself and `update:deps` for dependencies it manages.
For a dependency update that starts from the `web` package, use `web:update:deps`.

## File tasks

Put file tasks in `.mise/tasks/`. Use executable `.mts` entry points and a
mise-managed Node.js runtime, including for tasks that invoke one external
command. In Python projects that do not use Node.js, use `.py` entry points
with dependencies locked by uv. Use the project lock or commit an adjacent
script lock for a standalone uv script. Run with uv's locked mode.

Put shared implementation in `.mise/lib/` and task tests in `.mise/tests/`.
Check that file tasks are discovered and can run directly on the supported
platforms. Keep the entry points small and forward arguments as an array.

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

## Secret-bearing tasks

Treat the outer task as a credential adapter and the application task as a
separate trust boundary.

1. Start the credential task with only its required inherited variables when
   mise sandboxing is available.
2. Retrieve only the selected secret objects. Avoid provider commands that
   inject an entire project or collection when the application needs a subset.
3. Validate object identity and non-empty values without printing them.
4. Remove access tokens, secret identifiers, and temporary variables.
5. Invoke a hidden application task with environment inheritance denied and
   only the declared application variables allowed.

Keep provider selectors, private-resource IDs, and secret values in local
or CI secret configuration. Keep them out of task definitions, tracked files,
lockfiles, logs, cache keys, and diagnostics.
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
Keep live secret-bearing tasks out of `check`; CI executes only their
fake-provider boundary tests.
