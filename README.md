# aoirint Agent Skills

These skills are packaged and installed with
[APM](https://github.com/microsoft/apm) for use with
[OpenAI Codex](https://openai.com/codex/).

## Install

Install APM first.

### Install all skills globally

To install the complete collection into your user scope, run:

```shell
apm install --global "aoirint/skills#main"
```

### Update skills globally

If you initially installed the skills from the `main` branch (using `#main`), you can update them by running:

```shell
apm update --global
```

## Skills

| Skill | Purpose |
| --- | --- |
| [agents-md-workflow](.apm/skills/agents-md-workflow/README.md) | Write or review concise, scoped AGENTS.md instructions. |
| [apm-workflow](.apm/skills/apm-workflow/README.md) | Safely set up, pin, deploy, audit, and update APM-managed agent dependencies. |
| [aws-workflow](.apm/skills/aws-workflow/README.md) | Create CDK projects, migrate existing resources, and verify AWS changes safely. |
| [bws-workflow](.apm/skills/bws-workflow/README.md) | Use the Bitwarden Secrets Manager CLI safely with OS-backed access-token storage. |
| [bepinex-mono-mod-quality-check](.apm/skills/bepinex-mono-mod-quality-check/README.md) | Review BepInEx Mono repositories for structure, family alignment, dependencies, CI, package readiness, release, and Thunderstore quality. |
| [changelog-workflow](.apm/skills/changelog-workflow/README.md) | Maintain canonical developer changelogs and release history. |
| [code-quality-check](.apm/skills/code-quality-check/README.md) | Review implementation quality, verification, and evidence-backed migration or compatibility needs. |
| [commit-message-quality-check](.apm/skills/commit-message-quality-check/README.md) | Draft and review accurate Conventional Commit messages. |
| [dependency-update-workflow](.apm/skills/dependency-update-workflow/README.md) | Discover dependencies, compare cooldown-aware candidates, and coordinate scoped updates. |
| [development-environment-update-workflow](.apm/skills/development-environment-update-workflow/README.md) | Inventory and update developer toolchains on Windows, Ubuntu on WSL2, and native Ubuntu. |
| [docker-quality-check](.apm/skills/docker-quality-check/README.md) | Review Dockerfiles, Compose configurations, and container runtime changes. |
| [english-prose-quality-check](.apm/skills/english-prose-quality-check/README.md) | Refine English grammar, phrasing, register, and usage while preserving meaning. |
| [flet-project-quality-check](.apm/skills/flet-project-quality-check/README.md) | Create and review production-quality Python Flet projects. |
| [git-worktree-workflow](.apm/skills/git-worktree-workflow/README.md) | Set up and use isolated Git worktrees for repository work. |
| [github-actions-quality-check](.apm/skills/github-actions-quality-check/README.md) | Review and design secure, reliable GitHub Actions workflows and local actions. |
| [github-workflow](.apm/skills/github-workflow/README.md) | Manage GitHub repository settings and collaboration artifacts. |
| [gitignore-workflow](.apm/skills/gitignore-workflow/README.md) | Create and maintain repository `.gitignore` rules. |
| [hugo-quality-check](.apm/skills/hugo-quality-check/README.md) | Review pnpm-managed Hugo sites, local build assets, and CI. |
| [japanese-prose-quality-check](.apm/skills/japanese-prose-quality-check/README.md) | Refine Japanese phrasing, grammatical relationships, register, and notation. |
| [kopia-workflow](.apm/skills/kopia-workflow/README.md) | Design and operate verifiable Kopia backup repositories and replicas. |
| [lethal-company-analyze](.apm/skills/lethal-company-analyze/README.md) | Investigate version-specific Lethal Company mechanics with reproducible evidence. |
| [local-llm-workflow](.apm/skills/local-llm-workflow/README.md) | Use local LLMs, including multimodal variants, safely and efficiently while preferring direct agent work and simpler tools. |
| [mise-workflow](.apm/skills/mise-workflow/README.md) | Manage reviewed mise tool pins, lockfiles, and consistent repository tasks. |
| [monorepo-workflow](.apm/skills/monorepo-workflow/README.md) | Organize pnpm and uv workspaces, shared tasks, container builds, and coordinated releases. |
| [node-quality-check](.apm/skills/node-quality-check/README.md) | Review pnpm-managed Node.js source, dependencies, runtime, CI, configuration, and validation changes. |
| [prose-quality-check](.apm/skills/prose-quality-check/README.md) | Review prose for readable structure, useful context, and clear modifier scope without losing nuance. |
| [python-quality-check](.apm/skills/python-quality-check/README.md) | Create and review strict, reproducible uv-managed Python projects. |
| [release-note-workflow](.apm/skills/release-note-workflow/README.md) | Create, update, and review channel-specific release notes, and assess publication readiness. |
| [rollout-workflow](.apm/skills/rollout-workflow/README.md) | Roll out a validated canonical change to compatible repositories. |
| [runbook-workflow](.apm/skills/runbook-workflow/README.md) | Write and review runbooks with prerequisites and copyable commands. |
| [security-check](.apm/skills/security-check/README.md) | Review repository changes for practical security and supply-chain risks. |
| [skill-quality-check](.apm/skills/skill-quality-check/README.md) | Review Agent Skills for clear triggers, focused scope, and validation readiness. |
| [domain-architecture-docs-workflow](.apm/skills/domain-architecture-docs-workflow/README.md) | Maintain coherent documentation and distinguish lasting guidance from one-time PR context. |
| [test-quality-check](.apm/skills/test-quality-check/README.md) | Design focused tests, choose lasting regression evidence, and preserve required coverage without redundant cases. |
| [unity-game-analyze](.apm/skills/unity-game-analyze/README.md) | Trace Unity game behavior through decompiled code and serialized assets. |
| [wsl-workflow](.apm/skills/wsl-workflow/README.md) | Diagnose and configure reliable WSL environments, including persistent bindfs mounts. |

## License

Unless otherwise specified, repository content is licensed under the
[MIT License](LICENSE). Third-party skills may carry their own licenses; their
licenses and notices are recorded in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
