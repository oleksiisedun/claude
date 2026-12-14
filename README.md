# Claude Code Global Config

Personal configuration for [Claude Code](https://claude.ai/code) — the Anthropic CLI. Tracked files are applied globally across every project session.

## What's in this repo

| File / Directory | Purpose |
|---|---|
| `CLAUDE.md` | Global coding conventions loaded by Claude at the start of every session |
| `statusline-command.sh` | Status line script — model, effort level, session (5h) usage bar, context usage bar |
| `docs/` | Situational convention detail linked from `CLAUDE.md` and read on demand: `javascript.md`, `python.md`, `shell.md`, `data-testid.md`, `playwright-tests.md`, `unit-tests.md`, `css-design-system.md`, `readme-mermaid.md`, `google-apps-script.md` |
| `skills/` | Personal skills (`SKILL.md` per subdirectory), available across every project |
| `.gitignore` | Deny-all with explicit allowlist — only the files above are tracked |

## skills/

| Skill | Summary |
|---|---|
| [sync-main](skills/sync-main/SKILL.md) | Merges an updated main/master into the current feature branch so a PR merges cleanly |
| [readme-md-improver](skills/readme-md-improver/SKILL.md) | Audits README.md files against a quality template and applies targeted fixes |
| [project-improver](skills/project-improver/SKILL.md) | Audits the whole current project against the global `CLAUDE.md` (read fresh at run time), reports graded findings by section, and applies only approved fixes |
| [setup-vscode-locked-group-fix](skills/setup-vscode-locked-group-fix/SKILL.md) | One-time setup: merges a user-level VS Code task into `tasks.json` that unlocks and joins editor groups on folder open, working around the empty locked group on startup |

## CLAUDE.md

| Section | Summary |
|---|---|
| [Conversation language](CLAUDE.md#conversation-language) | Reply in the language the conversation started in; Ukrainian in Cyrillic, never Russian; code and repo artifacts keep the project's language |
| [Language conventions](CLAUDE.md#language-conventions) | Read-before-editing pointers: [JavaScript/TypeScript](docs/javascript.md), [Python](docs/python.md), [shell](docs/shell.md), [Google Apps Script](docs/google-apps-script.md) |
| [Code duplication](CLAUDE.md#code-duplication) | Extract a helper on the second duplicate, not the third; centralize config and magic values; prefer a clear duplicate over a confusing abstraction |
| [Tests](CLAUDE.md#tests) | Use the existing test setup and run it without asking; flag untested code worth covering; never add a framework unprompted ([unit tests](docs/unit-tests.md)). Playwright rules in [docs/playwright-tests.md](docs/playwright-tests.md) |
| [Front-end repos only](CLAUDE.md#front-end-repos-only) | `data-testid` naming rules in [docs/data-testid.md](docs/data-testid.md); CSS tokens and shared classes before one-off rules, full rules in [docs/css-design-system.md](docs/css-design-system.md) |
| [Making the project better for AI-assisted development](CLAUDE.md#making-the-project-better-for-ai-assisted-development) | Suggest machine-checkable guardrails; keep README/CLAUDE.md in sync; split growth into `/docs` and record re-litigated choices as ADRs; keep files single-purpose; Mermaid architecture diagrams per [docs/readme-mermaid.md](docs/readme-mermaid.md) |
| [Agent behavior and safety](CLAUDE.md#agent-behavior-and-safety) | Commit and push logical commits without asking once checks pass; ask before creating branches or force-pushing; never read outside the project directory without permission; never run `clasp push` without explicit go-ahead |
