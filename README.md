# carlo-claude

A reusable Claude Code toolkit to drop into any new project. Copy it into a fresh
repo and you get the project workflow rules, the review/commit/PR skills, the design
workflow, the review agents, and a secret-blocking guard from day one.

It is built on **kane-claude** (the hardened, stack-pinned base) and adds the
**`design`** UI workflow. The default review gate is **Claude review** (`/claude-review`),
with Codex available as an optional second opinion.

## What's inside

- `CLAUDE.md` — root project instructions; wires in the rules below.
- `.claude/rules/` — binding policy
  - `workflow.md` — orchestration discipline → TDD → **Claude review** gate → finish.
  - `security-hygiene.md` — what may be committed under `.claude/` (no secrets, no machine paths).
  - `stack.md` — the single place that pins the tech stack (Next.js App Router + TypeScript,
    shadcn/ui + Tailwind, TanStack Query / Zustand, RHF + Zod, Vitest/Jest + MSW). Edit **only
    this file** when reusing the config on a different stack.
- `.claude/skills/` — `design`, `commit`, `claude-review`, `codex-review`, `create-pr`.
  - `design` — ASCII-wireframe-first UI design for Next.js + shadcn + Tailwind. Run it **before**
    building any new screen/component, or when something "doesn't look good."
  - `claude-review` — the **default** review gate: a fresh-context Claude instance reviews the
    diff (or a design spec) read-only, in multiple rounds, until APPROVE.
  - `codex-review` — an **optional** second opinion from a different model family (Codex). Run it
    alongside `claude-review` for high-stakes merges; it does not replace the gate.
  - `commit` — groups changes by concern into Conventional Commits and refuses to stage `.env*` / keys.
  - `create-pr` — the pre-PR review gate: dispatches the review agents in diff-scoped mode, drives
    fixes, then opens the PR.
- `.claude/agents/` — `dry-checker`, `security-reviewer`, `api-checker`, `general-code-reviewer`,
  `design-reviewer`.
  - `design-reviewer` — judges UI/visual quality of a diff (token discipline, spacing/type scale,
    shadcn composition, states, responsiveness, a11y). Dispatched by `create-pr` **only when the
    diff touches UI**.
- `.claude/hooks/check-staged-secrets.sh` — a `PreToolUse` hook that **blocks `git commit`** when
  the staged files look like secrets (`.env`, `*.pem`, `id_rsa*`, `credentials.json`, `secrets/`).
  A deterministic backstop under the `security-hygiene` rule.
- `.claude/settings.json` — a read-only permission **allowlist** (git status/diff/log, `rg`, `ls`,
  `wc`) plus a **deny list** for secret files and destructive git commands, and the hook wiring.

## How to use it in a new project

```bash
# from the root of your new repo
cp -R /Users/carlocanda/dev/carlo-claude/.claude .
cp /Users/carlocanda/dev/carlo-claude/CLAUDE.md .
```

Then adjust per-project:

1. **`stack.md`** — this is the single source of truth for stack conventions. If the new project
   isn't Next.js + shadcn + Tailwind, edit this file; the agents and skills read their
   stack-specific rules from it, so you don't touch them.
2. **Review gate** — `workflow.md` and `create-pr` use `/claude-review` as the sanctioned gate.
   If you want a second model family on high-stakes merges, also run `/codex-review` (requires the
   Codex CLI on `PATH`).
3. **Design workflow** — keep `design` + `design-reviewer` for UI work; drop both if the project
   has no frontend.

## The review gate at a glance

```
implement (TDD, in subagents)
        │
        ▼
  /claude-review   ← default gate, read-only, multi-round until APPROVE
        │           (optionally also /codex-review for a second model family)
        ▼
   /create-pr       ← dispatches dry-checker · security-reviewer · api-checker ·
        │             general-code-reviewer  (+ design-reviewer if UI changed),
        ▼             fixes Critical/Important, then opens the PR
     merge
```

## Notes

- These are instruction/prompt files only — **no application code, no network calls**. The only
  executable is `check-staged-secrets.sh`, which reads staged filenames and blocks obvious secrets.
- The review skills run their reviewers **read-only** (`--permission-mode plan` for Claude,
  `--sandbox read-only` for Codex). Keep those guards — never pass `--dangerously-skip-permissions`
  or `--full-auto`.
- The `commit` skill refuses to stage `.env*` / keys, and the hook blocks them at commit time. Keep both.
- If you add a `.claude/settings.local.json` (for local env like an API key), **git-ignore it** —
  add `.claude/settings.local.json` to your project's `.gitignore` so the key never gets committed.

## Lineage

`base_claude` (template) → `kane-claude` (added `stack.md`, `api-checker`, the secret-blocking hook,
and the locked-down `settings.json`; Codex-default review) → **`carlo-claude`** (re-added the
`design` skill + `design-reviewer`, and made **Claude review** the default gate with Codex optional).
