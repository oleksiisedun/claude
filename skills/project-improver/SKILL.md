---
name: project-improver
description: Review a whole project against the user's global CLAUDE.md conventions and report gaps, then apply approved fixes. Use when the user asks to review, audit, or improve a project or repo as a whole, check it against their conventions, or make it better for AI-assisted development. Not for reviewing a diff (use code-review) or for README/CLAUDE.md-only audits (use readme-md-improver / claude-md-management:claude-md-improver).
---

# Project Improver

Audit the **current project** against the user's global `~/.claude/CLAUDE.md` and report where it falls short. The global CLAUDE.md is the single source of truth — this skill only says *how to audit*, never restates the rules. That keeps it correct when the rules change. The deliberate exceptions are the pre-commit/CI and Playwright limits under "Hard limits" below, which narrow the global rules for this skill only.

**Read-only until the user approves.** Produce the report first; change nothing before the user picks what to apply.

## Hard limits (from the global CLAUDE.md — they apply to this skill)

- Audit only the current working directory. Never read other projects on disk, even for inspiration.
- Never run deploy/publish commands (`clasp push`, `npm publish`, etc.). Commit and push only after Phase 5, as the global CLAUDE.md "Git commits" section says (see Phase 5).
- Never install tooling, a test framework, or a new file *unprompted* — these are **suggestions in the report**; they are applied only when the user approves that specific item.
- Never suggest a pre-commit hook or CI config in the report, even though the global CLAUDE.md's guardrails section mentions wiring one — that decision is out of scope for this skill.
- During the audit, don't run Playwright tests without asking first. Tests you write in Phase 5 follow `docs/playwright-tests.md`.

## Workflow

### Phase 1: Orient

Establish the facts the audit depends on, with `ls`, `git ls-files | head`, and the manifest files (`package.json`, `pyproject.toml`, `go.mod`, `CMakeLists.txt`, `Makefile`, `appsscript.json`, ...):

- Languages present — decides which language docs apply. Match them against the docs actually in `~/.claude/docs/` and linked from the CLAUDE.md "Language conventions" list, not a fixed list. Any language without a doc (C, Go, ...) is **undocumented**: list it, and handle it per "Undocumented languages" below.
- Front-end project? Uses `data-testid`? Has stylesheets? Uses Playwright? Is a clasp project?
- Existing check commands (lint, typecheck, format, build, test) and whether an aggregate one exists.
- Existing `README.md`, `CLAUDE.md`, `docs/`, `docs/decisions/`, CI config, pre-commit hooks.
- File sizes: `git ls-files | xargs wc -l | sort -rn | head -20` to spot scoping candidates.

If the repo is large, sample by module instead of reading everything; say what you sampled.

**Undocumented languages.** The user's conventions say nothing about them, so:
- Skip the *Language conventions* section for that language and say so under **Scope** ("no doc for Go — language conventions not audited"). It doesn't count toward the section's grade, so it can't read as compliant; if no language in the project has a doc, the whole section is skipped and ungraded.
- Don't invent rules or a test layout for it. The language-agnostic sections (duplication, unit tests, guardrails, README/CLAUDE.md, docs/ADRs, scoped files) still apply in full.
- Tooling suggestions for it (linter, formatter, type checker) are fine, but label them *general knowledge, not a user convention*.
- Add one suggestion: write `docs/<language>.md` and link it from the global CLAUDE.md, so the next audit has rules to check.

### Phase 2: Load the rules

1. Read `~/.claude/CLAUDE.md` **fresh** — do not rely on the copy in context.
2. Read only the linked docs that Phase 1 shows are relevant (e.g. `docs/javascript.md` only if JS/TS exists; `docs/data-testid.md` only if the project uses `data-testid`). Docs live next to that CLAUDE.md in `~/.claude/docs/`. Always read `docs/unit-tests.md`.

### Phase 3: Audit

Walk the CLAUDE.md **section by section**, in order, skipping sections that don't apply (say which were skipped and why). For each applicable section, check the project against what that section and its linked doc actually say. Guidance on *how* to check, per section:

| CLAUDE.md section | How to check |
|---|---|
| Language conventions | Grep for violations of the language doc's rules (e.g. legacy syntax, missing JSDoc/type hints, unquoted shell vars). Run the doc's linter/formatter in check mode if the project has it configured. |
| Code duplication | Look for repeated blocks, regexes, constants, and type definitions across files (`grep` for repeated literals; skim sibling modules). Flag each pattern that appears **twice**, with both locations. |
| Unit tests | Is there a test setup? Do tests live where the language doc says? Run the existing test command. Name untested functions where a test would catch a real bug (per `docs/unit-tests.md`). Playwright counts as a test setup: for an E2E-only project, don't suggest a unit framework unless the exception in `docs/unit-tests.md` ("E2E-only projects") applies, and then name the specific logic it would cover. No setup at all → suggest one, don't add it. |
| Playwright / data-testid / CSS design system | Only if applicable. Compare against the doc: naming, `:root` tokens, shared classes, one broad rule per interaction state, duplicate rules. |
| Machine-checkable guardrails | Inventory existing checks; list which of lint / typecheck / format check / build / boundary check are missing, and for each the specific mistake it would catch. Is there one aggregate entry point? Are commands documented in CLAUDE.md? |
| CLAUDE.md and README currency | Do commands, paths, and described structure match the repo now? Missing CLAUDE.md/README → suggest. Architecture section lacking a Mermaid diagram (checked against `docs/readme-mermaid.md`) → suggest. For a deep pass, hand off to `readme-md-improver` / `claude-md-management:claude-md-improver`. |
| Docs, splitting and ADRs | Oversized CLAUDE.md/README sections that should move to `docs/`; `@import` vs plain link used correctly; design choices that look wrong-but-intentional and deserve an ADR. |
| Scoped files | Files past ~300-400 lines **and** with more than one responsibility. Length alone is not a finding — cohesive long files are fine. |
| Agent behavior and safety | Mostly rules for how *you* behave; check the project side only where relevant. For clasp projects, always check the layout against the "Project layout" section of `docs/google-apps-script.md`; any mismatch → a finding **and** an `S` suggestion. `.clasp.json` is usually git-ignored — if it's absent, judge by whether `src/` exists and the README's setup mentions `rootDir`, not by the missing file. Never skip this check. |

Run existing, fast, read-only checks (lint, typecheck, tests) to ground findings in real output — but not builds or scripts with side effects. Verify every claim against the repo (`grep`, `ls`, tool `--help`); don't report from assumption. Drop findings you can't back with a file/line or command output.

### Phase 4: Report

Output the report **before** any change. Keep it scannable:

```
## Project Review: <project name>

**Scope:** <what was checked / sampled, which CLAUDE.md sections were skipped and why, undocumented languages>
**Checks run:** <commands and their result>
**Grades:** <Section> A · <Section> C · <Section> D · ... (skipped sections omitted)

### Top priorities
- **<ID>** <highest-impact finding, one line>
- ...

### Findings by CLAUDE.md section

#### 1. <Section name> — <grade> (<N findings by severity | compliant>)
- **1a · [High|Med|Low] <finding>** — `path/file.ext:42` — <evidence>. *Fix:* <concrete proposed change>. *Effort:* <S|M|L>
- **1b · ...**

#### 2. <Section name> — ...
- **2a · ...**

### Suggestions (need explicit approval — not applied by default)
- **S1** <new tooling / test framework / file move or restructure>, with the mistakes it would catch or the finding it resolves

### Already good
- <brief list of sections/areas that comply>
```

**IDs.** Every finding and suggestion gets a short ID so the user can pick by typing it instead of copying titles. Number the sections 1, 2, 3... in report order (only sections that appear in the report); findings within a section are lettered `a`, `b`, `c`... (`2a`, `2b`); suggestions are `S1`, `S2`... IDs are assigned once in the report and never renumbered afterwards. "Top priorities" only references IDs — it doesn't get its own numbering. A bare section number (`2`) selects every finding in that section.

**Suggestions must be complete.** Decide by the kind of change, not the wording of the *Fix*: introducing new tooling or a test framework, creating new files or directories, or moving/restructuring existing files must appear in **Suggestions** with its own `S` ID, even if it is also a finding. In-place edits (add a JSDoc, a test to an existing setup, rename an identifier, extract a helper) stay findings only. A finding may reference its suggestion (`see S3`) but must not replace it. Before finalizing, cross-check that every finding of that kind has a matching `S` entry and that each `S` entry is referenced by the finding that motivated it — except the `docs/<language>.md` suggestion for undocumented languages, which has no finding.

Rank by impact on an agent's ability to orient, verify its own work, and avoid regressions — not by count. Separate **fixes** (bring existing code in line with the rules) from **suggestions** (add something new). Don't pad: a compliant section is one line.

**Grades.** Give each applicable section a letter, derived mechanically from its finding severities — no separate judgment call:

| Grade | Rule |
|---|---|
| A | No findings |
| B | Low findings only |
| C | At least one Med, no High |
| D | At least one High |
| F | The area is absent entirely (e.g. no checks of any kind, no CLAUDE.md) |

Skipped sections get no grade. Do **not** compute a numeric score or an overall average — sections differ too much in weight (guardrails and CLAUDE.md/README currency matter far more than scoping) for an average to mean anything. Something the rules call for that is missing (no lint/type check, no test setup, no README) is itself a finding, graded by its severity — F if the whole area is absent. The **Suggestions** section holds the concrete proposals for those gaps (tooling, new files, moves/restructures) and is not graded separately.

End by asking which items to apply, by ID — e.g. `1a, 2b, S1`, a whole section (`2`), `all fixes`, or `none`.

### Phase 5: Apply

Apply only what the user approved (resolve the IDs they give against the report). When a finding and an `S` entry describe the same change, picking either ID applies it; `all fixes` covers findings only, never `S` entries. Follow the language docs and the duplication/scoping rules while editing. Then:

- Re-run the relevant lint/type/test commands and report actual results; if something fails, say so with the output.
- Re-grade only the sections you touched, re-checking each against the repo (not from memory of what you changed), and show a before/after table. Sections whose findings the user declined keep their old grade.

  ```
  | Section | Before | After |
  |---|---|---|
  | Machine-checkable guardrails | D | B |
  ```
- If edits change architecture, conventions, or setup, update README/CLAUDE.md per the "Keep CLAUDE.md and README current" section.
- Once the approved changes are applied and the checks pass, commit and push without asking, following the global CLAUDE.md "Git commits" rules: logical commits (one concern each), files staged by name, no secrets, current branch only, no force-push. Don't commit when nothing was applied or a check failed — report that instead. Bump the version first if the project's own CLAUDE.md requires it.
