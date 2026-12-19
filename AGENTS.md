# Repository Guide

## Layout

- `.apm/skills/<skill-name>/SKILL.md` is the canonical source for a skill.
- `.apm/skills/<skill-name>/agents/openai.yaml` supplies its Codex interface
  metadata.
- `.agents/skills/` is APM-managed deployment output. Do not edit it by hand;
  regenerate it with APM from the canonical source and reviewed dependencies.
- Keep detailed optional material in a skill's `references/` directory and
  deterministic helpers in its `scripts/` directory.
- Keep repository-level documents such as [README.md](README.md),
  [LICENSE](LICENSE), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) at
  the root. The README is the public skill index.

## Maintaining Skills

When adding or substantially changing a skill:

1. Keep the directory name and the `name` in `SKILL.md` in lowercase
   hyphen-case. When the target is identifiable, put it before the action or
   workflow (for example, `lethal-company-analyze` and `apm-workflow`).
2. Make the frontmatter description state both the capability and its trigger
   conditions. Require `agents/openai.yaml` unless the repository records an
   explicit exception. Keep its display name, short description, and default
   prompt aligned with the skill.
3. Keep the default workflow in `SKILL.md`; move detailed variants and
   examples to files directly linked from `references/`.
4. Add, update, or remove the corresponding README table row. It must link to
   `.apm/skills/<skill-name>/README.md`.
5. Keep each skill's user-facing `README.md` limited to `Overview` and
   `Install`. Use a local `apm install aoirint/skills/.apm/skills/<skill-name>`
   command there. Put agent instructions only in `SKILL.md` and its resources.
6. Run the applicable skill and documentation quality checks. For a new or
   materially revised skill, also run scenario-based validation and test any
   changed scripts with a representative invocation.

## Skill Prose and Check Scripts

- Keep `SKILL.md` and supporting documents concise. In new skills and when
  revising existing ones, recommend delegating rules with fully mechanical,
  repeatable outcomes to a helper when that reduces overall complexity.
  Reuse an existing checker before writing another. Keep contextual judgment
  and interpretation in prose; do not require a retroactive conversion.
- Use Python for new standalone check helpers by default; prefer the
  standard library when sufficient. New bundled Python check helpers must
  start with this PEP 723 header and use the locked workflow below. Recommend
  adopting both when revising existing helpers; do not require a bulk migration.

  ```python
  # /// script
  # requires-python = ">=3.11,<3.15"
  # dependencies = []
  # [tool.uv]
  # exclude-newer = "P7D"
  # ///
  ```

  Set `requires-python` to the supported range and list reviewed external
  dependencies, if any. Keep `dependencies = []` when there are none and
  retain `exclude-newer = "P7D"` even then. Commit the adjacent
  `<script>.py.lock` from `uv lock --script` and invoke the helper with
  `uv run --locked --script`. Follow `security-check` for dependency
  adoption. Pin the uv and Python versions used for maintained test runs.
- Write tests for new helpers and changed behavior. Run them with reviewed,
  locked dependencies and a pinned runner. If using standard-library
  `unittest`, the pinned Python runtime pins the runner; otherwise lock the
  runner and its transitive dependencies with the test environment. Do not
  add separate test tooling when the standard library suffices.
- State when to run the helper and how to act on its results in the skill.
  Put the invocation, inputs, outputs, and exit codes in CLI help or a
  short adjacent contract. Keep concrete cases in tests; document design
  rationale or invariants only when the code and tests do not explain them.
  Keep such notes discoverable beside the helper for debugging or changes;
  do not require reading them before routine use.

## Language Editions

- For each new skill, use English as the master language. Put `SKILL.ja.md`
  next to `SKILL.md`; the Japanese document is not a separate skill.
- Apply the same convention to Markdown documentation authored for the
  skill, including its README and references: place `<name>.ja.md` next to
  `<name>.md` with the same basename. Update existing pairs together.
- When substantially revising an existing skill, recommend adding missing
  Japanese counterparts for the revised Markdown. If Japanese is the current
  master, recommend moving the canonical role to the English edition while
  retaining the Japanese counterpart and preserving behavior. Do not require
  backfill or a language-master migration for a narrow fix.
- Keep sections and instructions in one-to-one correspondence. Use natural
  Japanese without changing triggers, scope, requirements, order, exceptions,
  or verification. Preserve identifiers, literal commands, and external links.
  Link to the corresponding Japanese internal document if it exists; otherwise
  keep the canonical target.
- Do not add a translation-only label, preface, or translator's note. If a
  clarification is needed, improve the English master first and reflect the
  change in both editions in the same patch.
- Write script and code comments in English. Do not create translated copies
  of scripts, code, configuration, or non-documentation assets.

## APM and Third-Party Content

- This repository publishes APM-managed skills for OpenAI Codex. Keep the
  `targets` entry in `apm.yml` scoped to `codex`; adding a target changes the
  public deployment scope and requires explicit maintainer approval.
- Keep the root README's collection command global. Individual skill READMEs
  use local installation so the dependency is recorded in the consumer project.
- When changing the `apm-workflow` bootstrap version, update this repository's
  CI pin in `.github/actions/check-repository-source/action.yml` and any pins for
  local work on this repository in the same change. Follow `apm-workflow` to
  migrate this repository's lockfile. Consumer CI templates and projects have
  separate version policies.
- Preserve the existing `apm.yml`; do not run `apm init --yes` in this
  repository.
- Treat `apm.yml`, `apm.lock.yaml`, and `.agents/` deployment output as one
  reviewable unit. After a source or dependency change, run `apm lock`, review
  the lockfile, run `apm install --frozen`, then run `apm audit --ci`.
- Keep Skills used to maintain this collection, rather than to assist consumers,
  in `devDependencies`. Production dependencies are transitive for consumers
  of the root APM package.
- Remote dependencies require a full commit SHA, source review, and the
  seven-day cooldown. For a monorepo subdirectory, calculate the cooldown from
  the last commit affecting that subdirectory.
- Unless otherwise specified, repository content is MIT licensed. Before
  committing third-party APM-deployed content, record its source, pinned SHA,
  license, and required notices in `THIRD_PARTY_NOTICES.md`. A third-party
  license or notice overrides the default for that content.
- Do not place license notices inside `.agents/skills/`.

## Documentation Checks

Before handoff:

1. Confirm every `.apm/skills/*/SKILL.md` has one README table row and no stale
   row remains.
2. Confirm each listed link resolves to the corresponding skill README.
3. Run `git diff --check` and review Markdown tables and APM-generated diffs.

## Git Practice

- Treat uncommitted or untracked files outside the task as user work.
- Use an isolated worktree for implementation work unless the user requests a
  different workspace arrangement. Do not remove another worktree unless the
  user explicitly asks.
- Keep commits focused; do not combine unrelated changes or rewrite published
  history unless explicitly requested.
- When an AI agent materially contributes to a commit, include its documented
  `Co-authored-by:` trailer. For Codex, use
  `Co-authored-by: Codex <noreply@openai.com>`.

## Pull Request Merges

- Merge pull requests with squash merge.
- Set the squash commit title to `<pull request title> (#<number>)`, including
  the pull request number as in GitHub's standard squash-merge title.
- Preserve applicable attribution trailers in the squash commit message and
  verify the stored commit message after merging.
