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
- Use established terminology in the target language rather than literal
  translations.
- Keep sections and instructions in one-to-one correspondence. Preserve
  triggers, scope, instruction strength, order, exceptions, verification,
  identifiers, commands, and external links. For internal links, prefer the
  counterpart in the same language when available; otherwise use the master.
- Do not add a translation-only preface or note. Clarify the master first
  and mirror the change in both editions.
- Share scripts, code, configuration, and non-documentation assets. Write
  code comments in English.

## Evidence for rules

Keep evidence needed to explain why a rule exists, judge when it applies, or
recheck its result. A specification or observed behavior is worth recording
when it explains why an obvious alternative fails to produce the intended
outcome. If a direct source link answers that question, stop there. Otherwise
record the relevant version or environment and the smallest input with its
expected result in a reference named for the rule. Link to it from the
runtime instructions only if it is needed to apply the rule. Keep
maintenance-only evidence and recheck inputs beside the skill, not in
`SKILL.md`. Distinguish specification examples from measured behavior.
Omit research history and evidence that does not help someone apply,
explain, or verify the rule.

Choose examples that directly show the intended point and are easy to check
without unrelated project context. Judge a source by what it establishes,
not by who owns it or how widely it is used. Prefer a spec example or an
implementation test when it demonstrates the point directly. If existing
examples require distracting context, use a minimal reproduction instead.
When public evidence suffices, prefer it to private material to reduce the
risk of accidentally disclosing nonpublic information.

## Versioned guidance

When revising a skill, review version information in its instructions,
examples, and templates, even if the edit is not about versions. Check
uncertain values against maintained upstream sources and the project's
adoption policy. Refresh stale values in scope; keep intentional older pins
when supported and needed. If a pin changes, update its lock, invocation,
tests, and corresponding localized text together. Routine runs use the
reviewed pins without checking for or installing newer releases.

## Check helpers

Use Python for new standalone check helpers by default and prefer the
standard library when sufficient. New bundled Python check helpers must
start with this PEP 723 header and use the locked workflow below. Recommend
adopting both when revising existing helpers.

```python
# /// script
# requires-python = ">=3.15,<3.16"
# dependencies = []
# [tool.uv]
# exclude-newer = "P7D"
# ///
```

Support only the latest stable Python minor by default. Check the
[official Python releases](https://www.python.org/downloads/) when creating
a helper or changing its target, not on routine runs. A single minor keeps
compatibility branches and the test matrix small. List reviewed external dependencies.
Keep `dependencies = []` and `exclude-newer = "P7D"` even without external
dependencies. Commit the adjacent `<script>.py.lock` from `uv lock --script`
and invoke the helper with `uv run --locked --script`. Follow `security-check`
for dependency adoption.
