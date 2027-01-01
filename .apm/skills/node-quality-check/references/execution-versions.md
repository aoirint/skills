# Node.js and pnpm execution versions

## Choose one pin per tool

- **Node.js.** Prefer an existing exact version file that the project's tools
  can read. Default to `.node-version` for the bundled Node setup action. Use
  an exact `node` entry in `[tools]` if mise is the designated authority.
  Keep `engines.node` as the supported range and verify the pin is in that range.
- **pnpm.** Store the exact `pnpm@<version>` in `packageManager` in the pnpm
  workspace root or standalone project manifest. Workspace members, including
  `.mise`, use the workspace pin. When a project already owns the pin through
  mise, keep one authoritative exact selection and align the manifest field
  when a package-manager or CI consumer requires it.

## Use the pin in each environment

1. Read the version selectors used by local development, CI, and hosted builds.
   Point consumers of shared workspace pins at the workspace root.
   Check for overrides, including `.nvmrc`, `devEngines.runtime`, and
   `devEngines.packageManager`. When both pnpm fields are present, verify
   which field the reviewed tools read and make them select the same exact
   version. Keep only the secondary declarations that active consumers need.
2. In a mise project, enable idiomatic version files in the repository's mise
   settings for each tool whose ecosystem selector the baseline release can
   read. Use `settings.idiomatic_version_file_enable_tools` and omit the
   corresponding duplicate `[tools]` entry. If the baseline cannot read the
   authoritative pin, derive its exact `[tools]` value from that pin and
   check for drift before tool setup. Apply the same rule to any other
   consumer that needs a separate version setting. Use `mise-workflow` for
   selecting the backend, storing resolved artifacts, and locked installation.
3. Verify the binaries actually used by the local and CI entry points with
   `node --version` and `pnpm --version`, using mise to execute the commands in a
   mise-managed project. Confirm they match the authoritative pins in the
   working directories used by those entry points and that frozen installation
   leaves the dependency lock unchanged. Verify hosted consumers against the
   runtime they actually use.
