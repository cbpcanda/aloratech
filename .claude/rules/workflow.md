# Workflow

How work flows through this project: from a task, to implementation, to review, to a merged branch. Read **section 0 first** — it governs everything else.

## 0. Orchestration Discipline (Read This First)

> **Who this section applies to — read before anything else.**
>
> This entire section governs the **top-level (main) agent only** — the one talking directly to the user.
>
> **If you were dispatched as a subagent, this section does NOT apply to you. You are a terminal worker (an IC). Do the work you were assigned directly — write the function bodies, edit the files, run the tests yourself. You MUST NOT dispatch further subagents to do your assigned work.** The only depth allowed is one level: main agent → worker. A worker that dispatches another worker creates an infinite nesting chain that wastes time and context. If your task feels too big, do it anyway or report back to the orchestrator — never re-delegate.

**If you find yourself about to write a function body, stop and dispatch a subagent.**

This rule applies to any task that has **3+ steps OR touches 2+ files OR needs review gates**. For those tasks, the main agent is an **orchestrator, not an IC** — its job is classification, dispatch, synthesis, and review.

### The main agent MAY do inline

- Read files to gather context for a subagent prompt
- Run non-destructive bash (`git status`, `ls`, `grep`, `npm run test` for verification)
- Edit a single line in a single file for a trivial fix (e.g. a typo) — **never** multi-line code or function bodies
- Invoke the Skill tool for slash commands (e.g. `/claude-review`)
- Commit (always via the `commit` skill — see section 5), push, create PRs
- Reply to Slack / Jira

### The main agent MUST delegate to a subagent

- Writing any function body, hook, or component implementation
- Writing or modifying tests
- Editing multiple files as part of one logical change
- Large doc rewrites (> 20 lines of new prose)
- Any TDD cycle (red → green → refactor)

## 1. Multi-Task Implementation (Subagent-Driven Development)

Break feature work into independent tasks and dispatch them to subagents. Each subagent owns one task end-to-end (TDD cycle included). The main agent classifies, dispatches, and synthesizes results — it does not write the implementation itself.

## 2. TDD Workflow (All Feature Work)

All feature work follows test-driven development: **red → green → refactor**, run inside a subagent.

### Test Types

**Unit tests** — colocated under `src/**/__tests__/*.test.ts(x)` (or `src/__tests__/`). Cover pure logic and component behavior in isolation. Mock at the **network boundary using MSW**. Do **NOT** mock TanStack Query, Zustand, or React itself — let real library calls execute so API breakage is caught.

**Integration tests** — full feature flow against MSW handlers. These tests must:

- Render the real component tree
- Mock only the network with MSW handlers (no direct mocking of hooks or providers)
- Use the project's test utilities for theme, auth, and TanStack Query context

## 3. Claude Code Review (After Implementation)

After all tasks are implemented and tests are green, run the review gate **before finishing the branch**.

**Before running the gate, the main agent MUST ask the user which reviewer to use — `/claude-review` or `/cursor-review` — defaulting to `/claude-review`.** If the user doesn't choose, or just says "go", use `/claude-review` (a fresh-context Claude instance: cheap, same-family, runs on the Claude subscription). `/cursor-review` is the opt-in **different-model-family** alternative — Cursor's headless agent on GPT-5 Codex by default. The chosen reviewer reviews for correctness, security, performance, accessibility, and maintainability; the review runs in rounds until **APPROVE or 3 rounds max**.

> Note: this project previously mandated Codex (`/codex-review`) here, but the `codex` CLI is not available in this environment. `/claude-review` is the default sanctioned gate, and `/cursor-review` is the available different-model-family cross-check (GPT-5 Codex). The two are complementary — run both for high-stakes merges. If the `codex` CLI becomes available later, `/codex-review` can be run alongside them as a third opinion.

### Process

1. Ask the user which reviewer to use — `/claude-review` (default) or `/cursor-review` — then invoke the chosen one via the **Skill tool** (it is a slash command, not a subagent). If the user doesn't pick, default to `/claude-review`. The chosen skill auto-detects commit/phase/branch mode from the commit count and scales the prompt accordingly.
   - Invocation: use the Skill tool with `skill: "claude-review"` (default) or `skill: "cursor-review"` (different-model-family opt-in).
2. Fix **Critical** and **Important** findings.
3. Re-submit until **APPROVE**.
4. Then proceed to QA.

**Do not skip the review on any non-trivial implementation.**

## 4. Finish Work

When all tasks are done, tests are green, the review gate (`/claude-review` or `/cursor-review`) has approved, and `npm run build` passes:

- Use `superpowers:finishing-a-development-branch`.
- Use the project-scoped `create-pr` skill to open the PR.

## 5. Committing

**Always commit via the `commit` skill** — never run raw `git add` / `git commit` by hand. The skill groups changes by concern into Conventional Commits with bodies that explain the *why*, and waits for approval before writing history. This applies everywhere commits happen: mid-implementation checkpoints, fix-up commits during the review gate, and the final commit before `create-pr`.
