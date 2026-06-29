# base_claude

A clean, reusable Claude Code toolkit to drop into any new project. Copy it into a
fresh repo and you get the project workflow rules, the review/commit/PR skills, and
the review agents from day one.

## What's inside

- `CLAUDE.md` — root project instructions; wires in the rules below.
- `.claude/rules/` — binding policy
  - `workflow.md` — orchestration discipline → TDD → review gate → finish.
  - `security-hygiene.md` — what may be committed under `.claude/` (no secrets, no machine paths).
- `.claude/skills/` — `design`, `commit`, `claude-review`, `codex-review`, `create-pr`.
  - `design` — ASCII-wireframe-first UI design for Next.js + shadcn + Tailwind. Run it **before** building any new screen/component, or when something "doesn't look good."
- `.claude/agents/` — `dry-checker`, `security-reviewer`, `general-code-reviewer`, `design-reviewer`.
  - `design-reviewer` — judges UI/visual quality of a diff (token discipline, spacing/type scale, shadcn composition, states, responsiveness, a11y). Auto-dispatched by `create-pr` when the diff touches UI.

## How to use it in a new project

```bash
# from the root of your new repo
cp -R "/Users/carlocanda/Desktop/workspace/base_claude/.claude" .
cp "/Users/carlocanda/Desktop/workspace/base_claude/CLAUDE.md" .
```

Then adjust per-project:

1. **`CLAUDE.md`** — keep the rules section; tweak "How the pieces fit together" if you
   add/remove skills.
2. **Review gate** — `workflow.md` and `create-pr` use `/claude-review` as the sanctioned
   gate (Codex optional). If Codex is available in the new project and you want a
   second model family, run both.
3. **Agents** — `general-code-reviewer` and `security-reviewer` mention Next.js / shadcn /
   TanStack conventions. Edit those to match the new project's stack, or they'll review
   against conventions you aren't using.

## Notes

- These are instruction/prompt files only — no executable code, no network calls.
- The `commit` skill refuses to stage `.env*`/keys; the review skills run reviewers
  read-only. Keep those guards.
