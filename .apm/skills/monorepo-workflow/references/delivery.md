# Container builds and releases

## Build package images with Bake

1. Put the multi-stage `Dockerfile` and `.dockerignore` at the repository
   root. Keep inputs needed by locked builds, including manifests, locks,
   required sources, and `VERSION` when used. Exclude credentials and
   unrelated caches and generated files from the build context. Verify
   these boundaries separately from `.gitignore`.
2. Define a named runtime stage and one Bake target for each image-producing
   package in the root `docker-bake.hcl`. Set the image to `<repo>/<package>`.
   Map scoped manifest names to unambiguous image-safe names. Inherit shared
   Bake settings and reuse Dockerfile stages whose inputs and platforms agree.
3. Default to one CI job, one BuildKit builder, and one Bake invocation for
   the selected image group. Keep common work in the same stages to make it
   reusable across targets. Split jobs when platforms, available storage,
   permissions, or release boundaries require it. Keep ordinary targets free
   of registry push outputs.
4. Use `docker buildx bake --print <group-or-target>` to inspect the resolved
   context, stages, image names, tags, and outputs. Run the reviewed builder's
   checks against the same targets and verify the built images with
   `docker-quality-check`. Publish only in the authorized release workflow.

Example for two package images:

```hcl
variable "REPO" {
  default = "repo"
}

variable "TAG" {
  default = "local"
}

group "default" {
  targets = ["web", "worker"]
}

target "_workspace" {
  context    = "."
  dockerfile = "Dockerfile"
}

target "web" {
  inherits = ["_workspace"]
  target   = "web"
  tags     = ["${REPO}/web:${TAG}"]
}

target "worker" {
  inherits = ["_workspace"]
  target   = "worker"
  tags     = ["${REPO}/worker:${TAG}"]
}
```

## Project the repository version for release

- Use one bare SemVer line in the root `VERSION`. Accept stable `X.Y.Z` and
  supported prerelease values. Follow `github-actions-quality-check`'s
  `version-file-releases.md` for parsing, the integration trigger, the
  read-only release plan, and the single immutable tag, normally `v<VERSION>`.
  Have the read-only plan check exact SemVer syntax and supported destination
  projections. Treat build metadata as outside the default release format.
- For releases that include public Python packages, use the following
  unambiguous SemVer subset. Require an explicit numeric prerelease counter
  and reject other prerelease labels unless the project defines and tests a
  compatible mapping.

  | VERSION | pnpm package version and image tag | Python package version |
  | --- | --- | --- |
  | `2.4.0` | `2.4.0` | `2.4.0` |
  | `2.4.0-alpha.1` | `2.4.0-alpha.1` | `2.4.0a1` |
  | `2.4.0-beta.2` | `2.4.0-beta.2` | `2.4.0b2` |
  | `2.4.0-rc.3` | `2.4.0-rc.3` | `2.4.0rc3` |

- Start release preparation with a clean worktree. Update only participating
  manifests with exact values derived from `VERSION`. Use the pnpm example
  when the pinned release has a built-in `version` command that supports the
  exact filter and options. Otherwise, update `version` in each selected
  `package.json` with a structured manifest edit. The pnpm example allows the
  expected batch edits and disables automatic commits and tags. The uv command
  defers locking and syncing until the batch is complete.

  ```shell
  pnpm --filter @example/web --fail-if-no-match version 2.4.0-rc.3 --no-git-tag-version --no-git-checks
  uv version --package api --frozen 2.4.0rc3
  ```

- Refresh the affected root lock once after the version projections, including
  any intended internal dependency changes. Review the diff and check locked
  replay. Mark incidental private members, such as `.mise`, as outside the release set.
- On the integrated commit, check manifest and artifact versions against the
  plan. Record the publication set and destinations separately from the build
  prerequisites. Build once, publish the selected artifacts, and test the
  published outputs. Create the Git tag and release for that exact commit
  after those tests pass. Use the channel determined by `VERSION`. Record
  artifact digests so a retry can verify and reuse any matching published
  artifacts. Handle conflicts and existing tags with the VERSION-driven contract.

Sources include [Bake configuration][bake], [the Buildx Bake CLI][cli],
[Semantic Versioning][semver], [Python package version specifiers][pep440],
[pnpm package versioning][pnpm-version], and [uv package versioning][uv].

[bake]: https://docs.docker.com/build/bake/reference/
[cli]: https://docs.docker.com/reference/cli/docker/buildx/bake/
[semver]: https://semver.org/
[pep440]: https://packaging.python.org/en/latest/specifications/version-specifiers/
[pnpm-version]: https://pnpm.io/cli/version
[uv]: https://docs.astral.sh/uv/guides/package/
