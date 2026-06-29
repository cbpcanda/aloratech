# Project Instructions

This repository is a set of Claude rules, skills, and agents for working on the project. The rules below are **binding** — read and follow them.

## Rules

@.claude/rules/workflow.md

@.claude/rules/security-hygiene.md

## How the pieces fit together

- **Rules** (`.claude/rules/`) — the binding policy. `workflow.md` governs how work flows (orchestration discipline → TDD → Claude review → finish). `security-hygiene.md` governs what may be committed under `.claude/`.
- **Skills** (`.claude/skills/`) — `design`, `commit`, `codex-review`, `claude-review`, `create-pr`. Invoke via the Skill tool / slash commands. Run `design` **before** building any new screen/component (ASCII-wireframe-first).
- **Agents** (`.claude/agents/`) — `dry-checker`, `security-reviewer`, `general-code-reviewer`, `design-reviewer`. Dispatched in diff-scoped mode by `create-pr`, or manually for full-project sweeps.
