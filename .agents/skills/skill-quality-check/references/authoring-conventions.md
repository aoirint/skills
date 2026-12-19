# Skill Authoring Conventions

## Document placement

- Match the lowercase hyphenated skill name to its directory. When the title
  names a specific target, put that target before the action.

- Keep always-needed repository-specific instructions and routing in a
  concise `AGENTS.md`. Move reusable procedures and checks to on-demand
  skills rather than duplicating instructions across both.
- For a new skill, place the Japanese `SKILL.ja.md` beside the English
  master `SKILL.md`. Use the same convention for READMEs and references:
  `<name>.md` and `<name>.ja.md`. On substantial revisions, recommend adding
  missing counterparts or moving a Japanese master to the English edition.
- Keep sections and instructions in one-to-one correspondence. Preserve
  triggers, scope, instruction strength, order, exceptions, verification,
  identifiers, commands, and external links. For internal links, prefer the
  counterpart in the same language when available; otherwise use the master.
  Do not add a translation-only preface or note. Clarify the master first
  and mirror the change in both editions.
- Share scripts, code, configuration, and non-documentation assets. Write
  code comments in English.

## Check helpers

Use Python for new standalone check helpers by default and prefer the
standard library when sufficient. New bundled Python check helpers must
start with this PEP 723 header and use the locked workflow below. Recommend
adopting both when revising existing helpers.

```python
# /// script
# requires-python = ">=3.11,<3.15"
# dependencies = []
# [tool.uv]
# exclude-newer = "P7D"
# ///
```

Set the supported Python range and list reviewed external dependencies.
Keep `dependencies = []` and `exclude-newer = "P7D"` even without external
dependencies. Commit the adjacent `<script>.py.lock` from `uv lock --script`
and invoke the helper with `uv run --locked --script`. Follow `security-check`
for dependency adoption.
