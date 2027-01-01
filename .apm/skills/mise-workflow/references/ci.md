# CI with mise

Use the tasks documented for local development as CI entry points. In a
standard GitHub Actions validation job, set up mise and its tools, install
project dependencies with `mise run sync`, then run `mise run check`.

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

Setup mise installs the repository's standard tool set from `mise.toml` and
`mise.lock`. The action uses locked installation when it finds the
repository's lockfile. Use its default installed-tool cache and keep the tool
list in repository configuration. If a specialized operation needs extra
tools, declare them with that operation and adjust only the job that needs
them.

Install Dependencies restores project dependencies from their package-manager
lockfiles. Use a package-manager cache if those downloads warrant caching.
For jobs that publish artifacts, follow the action's release guidance and
disable its installed-tool cache.

See the [mise-action documentation](https://github.com/jdx/mise-action/tree/v5.7.0)
for its inputs and cache behavior.
