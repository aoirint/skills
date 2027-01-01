# CI with mise

Use the local mise tasks in CI. This example installs tools, installs project
dependencies, and validates in separate steps.

```yaml
steps:
  - name: Checkout
    uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    with:
      persist-credentials: false

  - name: Setup mise
    uses: jdx/mise-action@c722c743dbd892aaee8cd40b27c07c71f159aa28 # v5.7.0
    with:
      version: "2026.12.22"

  - name: Install Dependencies
    run: mise run sync

  - name: Check
    run: mise run check
```

Set the action's `version` input to the repository's `min_version`. Give
validation jobs read-only repository access.

Let Setup mise install the tools declared in `mise.toml` from `mise.lock`.
The action enables locked installation when it finds the lockfile. Use the
default installed-tool cache for validation workflows. Declare specialized tools
with the tasks that use them.

Install Dependencies uses the package-manager lockfiles. For validation
workflows, cache package downloads through the package manager. Run
artifact-publishing workflows with fresh installs and no cache restores.
Set `cache: false` on Setup mise in those workflows.

See the [mise-action documentation](https://github.com/jdx/mise-action/tree/c722c743dbd892aaee8cd40b27c07c71f159aa28)
for its inputs and cache behavior.
