# Tool and lock management

## Contents

- [Sources of truth](#sources-of-truth)
- [Backend selection](#backend-selection)
- [Adoption and update](#adoption-and-update)
- [Lock and install](#lock-and-install)
- [Migration](#migration)

## Sources of truth

- Put each tool's exact version in one place. When mise can read the exact
  version from a file used by the ecosystem, editor, or hosting platform,
  enable that tool in `settings.idiomatic_version_file_enable_tools`. Use a
  `[tools]` entry when mise owns the version selection.
- `mise.lock` records resolved versions, backends, specifier bindings, and the
  platform-specific URLs, checksums, and provenance supported by the backend.
- Keep project libraries in the package manager's manifest and lockfile.

Set `min_version` to the stable release adopted by the project. Run CI with
that version and allow newer releases locally. Choose a current baseline that
supports the project's features. Raising the baseline is a project change
when the configuration or task interface needs a newer release.

mise is the bootstrap. Set up the required executable before resolving
project tools or running tasks. Persistent changes to a user's global
installation require authorization.

## Backend selection

Choose the first route that uses an official source and meets the required
platform and verification policy.

1. Use mise's built-in `core` backend when it supports the tool.
2. Use an Aqua registry entry that resolves the official distribution.
3. Use the publisher's official release directly when the preceding routes
   cannot meet the requirements. Prefer an immutable release when available.
4. Use the official Git source when the project needs a source revision.
   Record the full commit SHA.

For a downloaded release, pin the exact version and the checksum of each
platform artifact. Check any signing or provenance information supplied by
the publisher. If the backend delegates downloading to an installer, verify
what it pins and verifies before relying on the lockfile for artifact
integrity.

## Adoption and update

Apply `security-check` before resolution or execution.

1. Identify the canonical publisher and repository for mise or the managed
   tool, its exact version, release time, supported platforms, runtime behavior,
   and license.
2. Set `minimum_release_age = "7d"` in `[settings]` to match
   `security-check`. It filters version candidates during resolution.
   Check the publication date of the release and the final platform artifact
   when selecting an exact version or accepting a locked version for adoption.
   A backend can repackage an older release in a newer executable bundle.
3. Inspect release notes and compatibility before changing `mise.toml`.
4. Resolve only the intended tools. Review backend changes and every `mise.lock`
   platform delta; a backend change is a new distribution path.
5. Use floating selectors for discovery and commit exact versions.

Do not use `mise up`, `mise upgrade`, `mise use ...@latest`, or
`mise self-update` as an ordinary reproduction command. They are update
operations and require an explicit scope.

## Lock and install

Generate locks with the project's baseline mise version. Commit `mise.lock`
for the project's supported platforms and use these repository settings:

```toml
[settings]
lockfile = true
locked = true
minimum_release_age = "7d"
```

Create or refresh the lock with `mise lock`. Inspect the diff before committing
it. `locked = true` makes ordinary installs and task runs fail if a required
lock entry is missing. `lockfile = true` enables lockfile management, including
automatic creation when running unlocked. Use `mise install --locked` for
explicit reproduction commands.

`[settings].locked` applies to tools loaded from parent, user, and system
configurations as well as the current project. Keep the inherited tools
locked in the configuration roots that declare them. Verify the locked
workflow with the settings contributors normally inherit.

Use a targeted `mise lock <tool>` only for an authorized update. Reject:

- missing platform entries;
- mutable or unexpected download URLs;
- absent or changed checksums without source review;
- provenance downgrade;
- a newly selected backend or installer;
- newly published repackaged artifacts still inside cooldown; or
- a frozen install that rewrites configuration or locks.

For a foreign platform, inspect the lock metadata against the publisher's
release API, checksums, and provenance, then require a native CI or maintainer
run before claiming install/runtime compatibility. Resolving a foreign URL on
one host is not execution evidence for that target.

Locked auto-install may populate the tool directory before a task. Permit that
only from the committed `mise.lock`; otherwise disable task auto-install and run
the explicit locked install first. Never describe a validation task as free of
all filesystem effects when its prerequisite intentionally synchronizes a tool
or package environment. Its non-mutating contract applies to maintained source,
configuration, and lockfiles.

Archive checksums do not make extraction safe by themselves. Apply
`security-check` artifact inspection before directly extracting or distributing
a downloaded archive.

## Migration

Inventory the tool-version files and their consumers before adopting mise.
Choose one exact version source for each tool and verify how mise reads it.
Keep a compatibility declaration when an external consumer needs it and
validate that it agrees with the canonical version. Remove installers, shims,
or update jobs after their replacements work locally and in CI.

Do not silently modify a user's global mise configuration, trust store, PATH,
or active installation. Repository work may document the required bootstrap or
use a task-scoped executable; persistent user-environment changes need
explicit authorization.
