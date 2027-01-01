---
name: monorepo-workflow
description: >-
  Design, migrate, and review monorepos using pnpm or uv workspaces. Use for
  package boundaries, root configurations, mise task names, shared container
  builds, and coordinated repository releases.
---

# Monorepo Workflow

1. **Inventory the workspace.** Identify each app, shared package, task
   package, package manifest name, internal dependency, and release output.
   Keep direct dependencies with the member that consumes them. Use the
   existing pnpm or uv workspace and its root lock for its members. Apply
   `node-quality-check` or `python-quality-check` for ecosystem policy.
2. **Name operations by their scope.** Default to mise as the task runner and
   apply `mise-workflow`. Use the same public `mise run` entry points in
   contributor instructions, operations, and CI. Give workspace operations and
   workflows that intentionally span package boundaries unqualified names.
   Name operations that start from one package `<package>:<operation>` using
   the manifest-derived prefix. A package task keeps its scope when it builds
   a dependency as a prerequisite. Add public names for independently used
   operations. Read [workspace layouts and examples](references/workspaces.md)
   to choose names for a single app, a primary app, or multiple apps.
3. **Put shared rules at the root.** Keep common type checking, linting,
   formatting, and test configuration at the workspace root. Use member
   settings for runtime or framework differences and inherit the shared rules
   where the tool supports it. Keep source selection and rules in config files.
   Have tasks select the config or package and run the tool. Preserve existing
   coverage scope, thresholds, and compatible report aggregation. Apply
   `test-quality-check` and the relevant ecosystem skill for coverage policy.
4. **Define outputs and container builds.** Record the producing package,
   working directory, artifact location, and publication target for each output.
   Give local verification, remote destination checks, and publication their own
   entry points when they have different prerequisites or effects. For container
   outputs, default to a root multi-stage `Dockerfile`, a root `.dockerignore`,
   `<repo>/<package>` image names, and a single Bake build job for the selected
   group. See [container builds and releases](references/delivery.md).
5. **Release the repository as a unit.** For coordinated releases, put one
   stable or prerelease SemVer in the root `VERSION`. Derive one Git release tag
   from it and project the same version into participating package metadata
   and image tags using [the release procedure](references/delivery.md).
   Apply the VERSION-driven CI contract in `github-actions-quality-check`.
6. **Keep repository guidance at its owning level.**
   - Use the root `README.md` for orientation and shared commands. Link to
     independently useful package READMEs and operating procedures. Use
     `domain-architecture-docs-workflow` for detailed documentation placement.
   - Keep the developer `CHANGELOG.md` at the root for coordinated releases.
     Use `changelog-workflow` for the canonical history and
     `release-note-workflow` for each publication channel's notes.
   - Start with a root `AGENTS.md`. Add member instructions only where
     scope-specific rules are needed, using `agents-md-workflow`.
   - When using APM, keep repository-wide skill declarations and their lock at
     the root. Follow `apm-workflow` for ownership, frozen deployment, and
     notices. Use the root `THIRD_PARTY_NOTICES.md` to record applicable
     third-party notices and verify which notices belong in each shipped
     artifact with `security-check` and the artifact's owning skill.
   - Keep shared ignore rules in the root `.gitignore`, with scoped sections for
     the languages and tools actually used. Use `gitignore-workflow` for
     template provenance, preservation of local rules, and ignore checks.
7. **Migrate and verify.** Inventory existing entry points, CI callers, package
   relationships, artifact destinations, and tracked lockfiles. Route retained
   compatibility commands to the same implementation with the same arguments,
   working directory, outputs, and exit status. Remove an entry after its
   supported callers migrate. Verify exact member selection, root and member
   invocations, locked installation, and output identity with safe fixtures.
   Check that ordinary validation leaves tracked source and locks unchanged.
   Keep publication out of validation and record unverified boundaries.
