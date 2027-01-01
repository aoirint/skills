# Workspace layouts and examples

## Choose the entry points

These are example public mise names. Adopt entries for operations people run
independently. `check` runs the workspace's required lint and test tasks. A
root `dev`, `build`, `preview`, or `deploy` describes a workspace contract when
one exists, including when the workspace delivers only one application.

| Workspace | Layout | Workspace entry points | Package entry points |
| --- | --- | --- | --- |
| pnpm | One web app and a shared package | `dev`, `check`, `build`, `preview`, `deploy` for the workspace product | `shared:test` for independent library checks |
| pnpm | Primary web app and a separate worker | `dev` starts both, `check` covers both | `web:preview`, `worker:deploy` for separate operations |
| pnpm | Multiple apps with a defined joint build | `check`, `build` for the declared set | `web:dev`, `admin:deploy` for one app |
| uv | One API app and a shared project | `dev`, `check`, `build`, `preview`, `deploy` for the workspace product | `shared:test` for independent library checks |
| uv | Primary API and a separate worker | `dev` starts both, `check` covers both | `api:dev`, `worker:deploy` for separate operations |
| uv | Multiple services with a defined joint build | `check`, `build` for the declared set | `api:dev`, `worker:deploy` for one service |

Define the aggregate targets and prerequisite order explicitly. For a joint
deployment, define the release group and the retry unit for partial failures.
An app's role as the primary app does not by itself make its independent
operation a workspace entry. Follow `mise-workflow` for package name
disambiguation and suffix placement.

## Preview built applications

For an application artifact that can be run locally, use `preview` as the
default entry point for checking its built behavior. Start the existing build
output with its runtime. If the output is missing, fail with the command to
build it. Keep rebuilds under `build` and publication under `deploy` or the
release workflow. For example, a Next.js app with standard server output can
run [`next start --hostname 127.0.0.1`][next-start] after its production build.

Use `preview` for the workspace product or an explicitly defined joint local
preview. Use `<package>:preview` for an independently previewed package.

1. Load preview-specific connection settings in the task and pass them to the
   built app. Point external API clients at local stubs or fixture endpoints.
   Fail on an absent or invalid preview endpoint before starting the app. If an
   endpoint is embedded at build time, set it during the explicit preview build.
   Keep outputs with preview-only settings out of the release artifact set.
2. When the app needs a database, start a disposable local instance of the
   required engine, such as a database service defined in Compose. Wait for
   readiness, apply the app's migrations, and seed synthetic data. Use separate
   preview storage and credentials. Reset only storage owned by the preview.
3. Start the built app on loopback or a private preview network. Wait for a
   successful response on its local readiness route and print the URL for
   inspection. Fail on startup or readiness errors. Keep the app running for
   manual inspection and stop only processes started by the preview when it ends.
4. If the check needs a real external service, give it a separate
   `preview:integration` or `<package>:preview:integration` entry point. Use
   a designated non-production destination and scope its credentials with
   `mise-workflow`.

## Select packages and configuration

- **pnpm.** Resolve the root `pnpm-lock.yaml` and use an exact manifest name
  for package filters, such as `pnpm --filter @example/web --fail-if-no-match run preview`.
  Check which package and working directory the script uses.
- **uv.** Resolve the root `uv.lock` and select the `[project].name` with
  `uv run --locked --package api …`. Package selection chooses the environment.
  Set the working directory separately when the command needs member-relative
  files, for example `uv --directory apps/api run --locked --package api <command>`.
  Check the actual environment and paths.

## Share rules and scope differences

- **TypeScript and Biome.** Default to a root `tsconfig.json` for shared
  TypeScript settings. Use strict type checking and keep compiler options and
  file selection in the config. Keep a shared base and extend it in members
  that need distinct project settings. Have mise select only the project
  configuration, for example `tsc --project tsconfig.json`. For Node.js tasks
  executed directly as `.mts`, use the adopted Node.js release's recommended
  TypeScript settings in the applicable config. Default to a root `biome.json`
  with the pinned Biome release's recommended rules and a shared formatter.
  Use root overrides for scoped rule differences and non-writing checks in CI.
- **Next.js.** Keep the framework's recommended options, plugin, and generated
  type includes in the app's `tsconfig.json` and extend the shared settings.
  When the adopted Next.js release supports `next typegen`, generate required
  types before a standalone type check. Scope Biome's `next: "recommended"`
  domain to the app through root overrides when supported by the pinned Biome
  release. Keep generated files out of ordinary source lint.
- **uv.** Keep common Ruff, mypy, and pytest settings in the root
  `pyproject.toml`, using `python-quality-check`. Use Ruff's `extend` for a
  member config and root mypy per-module overrides for exceptions that need
  them. Have mise invoke the locked validation commands. Keep tool policy
  and file selection in their configuration.

See [pnpm filtering][pnpm], [uv workspaces][uv], [Node.js TypeScript][node],
[Next.js type generation][next], [Biome configuration][biome],
[Biome domains][domains], [Ruff configuration][ruff], and [mypy configuration][mypy].

[pnpm]: https://pnpm.io/filtering
[uv]: https://docs.astral.sh/uv/concepts/projects/workspaces/
[node]: https://nodejs.org/api/typescript.html
[next]: https://nextjs.org/docs/app/api-reference/cli/next#next-typegen-options
[next-start]: https://nextjs.org/docs/app/api-reference/cli/next#next-start-options
[biome]: https://biomejs.dev/reference/configuration/
[domains]: https://biomejs.dev/linter/domains/
[ruff]: https://docs.astral.sh/ruff/configuration/
[mypy]: https://mypy.readthedocs.io/en/stable/config_file.html
