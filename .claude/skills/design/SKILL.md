---
name: design
description: Designs and implements UI for Next.js (App Router) + shadcn/ui + Tailwind via an ASCII-wireframe-first process — sketch the layout, lock a small design baseline, then build to it. Use whenever a new screen or component is about to be built, or an existing one looks off — phrases like "/design", "design this screen/page", "build the UI for X", "lay out this page", "the design doesn't look good", "make this look better", "this looks bad", "style this component". Run it BEFORE writing any markup, so structure and the spacing/type/color baseline are agreed before CSS exists.
---

# design

Make design a deliberate step, not an accident. Screens built ad-hoc from default unstyled components end up with no consistent spacing, type scale, color, or hierarchy — "everything looks bad" is almost always a structure problem wearing a CSS costume. This skill forces the structure decision **first**, in a cheap ASCII wireframe, before a single class is written.

## Why this skill exists

The expensive mistake is critiquing hierarchy *after* it's coded. Once a screen exists in JSX, every layout change is a refactor, so nobody makes them — the bad first draft ships. A wireframe is free to throw away. By sketching regions and the primary action in ASCII and getting them approved before building, the layout argument happens when it costs nothing, and the build phase becomes mechanical: map regions to shadcn components, apply the locked baseline, done.

So the goal isn't decoration — it's **structure first, baseline second, build last**.

## The workflow

Follow these phases in order. **Do not skip the wireframe approval gate** (Phase 2) — that gate is the whole point.

### Phase 1 — Frame the screen

In one or two sentences, state:

- The screen's **single job** (if you can't name one job, the screen is doing too much).
- The **primary action** — the one thing the user is most likely here to do.
- The **data** it shows.
- The **key states**: empty, loading, error — not just the happy path.

### Phase 2 — ASCII wireframe FIRST (approval gate)

Sketch the layout in a monospace box-drawing wireframe. Show **regions, hierarchy, where the primary action sits, and rough sizing** — annotate fixed sizes (`sidebar · 280px`, `topbar 64px`) and fluid regions (`fluid`). Use box-drawing chars: `┌ ─ ┐ │ └ ┘ ├ ┤ ┬ ┴`.

Show it to the user and **get approval or iterate before writing any code.** Critiquing hierarchy here is free; critiquing it in JSX is a refactor.

Worked example — a dashboard "members" screen:

```
┌──────────────────────────────────────────────────────────────┐
│  Topbar 64px            Acme            [ search ]   ( avatar )│
├────────────────┬───────────────────────────────────────────────┤
│ Sidebar        │  Members                      [ + Invite ]◄── │  primary action
│ · 280px        │  ─────────────────────────────────────────    │  top-right
│                │                                                │
│  ▸ Overview    │  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  ▸ Members ◄── │  │ card    │  │ card    │  │ card    │  fluid │
│  ▸ Settings    │  │ name    │  │ name    │  │ name    │  grid  │
│                │  │ role    │  │ role    │  │ role    │        │
│                │  └─────────┘  └─────────┘  └─────────┘        │
│                │                                                │
│                │  (empty: "No members yet — invite someone")    │
└────────────────┴───────────────────────────────────────────────┘
```

Annotate the primary action and call out where empty / loading / error states render.

### Phase 3 — Lock a design baseline

Before building, pin the small set of rules the build will follow. Write them down; the build obeys them, no ad-hoc values.

- **Spacing** — Tailwind's 4px scale only. Pick a base rhythm (e.g. `gap-4` between cards, `p-6` inside them, `space-y-8` between sections). No arbitrary `px`, no `p-[13px]`.
- **Type scale** — a small set of steps mapped to roles. One decision, reused:
  - `text-2xl font-semibold` → page heading
  - `text-lg font-medium` → section heading
  - `text-sm` → body
  - `text-xs text-muted-foreground` → labels / metadata
  - One font-family decision (default to the project's existing one).
- **Color** — semantic CSS-variable tokens from the shadcn theme **only**: `bg-background`, `text-foreground`, `text-muted-foreground`, `border`, `bg-primary`, `text-primary-foreground`, `bg-muted`, `bg-destructive`. **Never** hardcoded hex or `bg-[#0ea5e9]`. Tokens are defined in `app/globals.css` under `:root` and `.dark` — add a new one there if you genuinely need it, never inline a color.
- **Radius / shadow / density** — one decision each, applied consistently (e.g. `rounded-lg` on cards, `shadow-sm` for resting elevation, comfortable density). Don't mix `rounded-sm` and `rounded-2xl` on sibling elements.

### Phase 4 — Map regions → shadcn components

Each wireframe region becomes a shadcn component:

| Region                | shadcn component        |
| --------------------- | ----------------------- |
| Cards / panels        | `Card`                  |
| Primary / secondary action | `Button`           |
| Text fields, search   | `Input`, `Label`        |
| Side panel / drawer   | `Sheet`                 |
| Sectioned content     | `Tabs`                  |
| Forms                 | `Form` (RHF + Zod)      |

Rules:

- **Compose / wrap shadcn, never fork it.** shadcn primitives live in `src/components/ui/` and are managed by the shadcn CLI — your custom components compose them, they don't duplicate them.
- **Forms** = React Hook Form + Zod + shadcn `Form`. No hand-rolled validation.
- Every custom component **accepts `className`** and merges it via `cn()` so callers can adjust spacing without forking.

### Phase 5 — Implement against the wireframe

Build to the locked baseline, not to ad-hoc values.

- **Server components by default**; add `"use client"` only when the component needs hooks, events, or browser APIs.
- **Named exports** for everything except `page.tsx` / `layout.tsx` (Next.js requires default exports there).
- **kebab-case file names** (`member-card.tsx` → `MemberCard`).
- Props via a typed interface (no inline prop types, no `any` — use `unknown` + a guard if needed).
- Build the regions in the order the wireframe shows them; the wireframe is the spec.

### Phase 6 — Self-check before done

Run the checklist at the bottom of this file. Grep the diff for arbitrary values — none should remain.

## Design principles (why it looks good)

The build phase applies these. They're what separates "styled" from "designed":

- **Visual hierarchy via size, weight, color, and space — not borders everywhere.** A heavier weight and more whitespace separate sections better than a box around each one.
- **Consistent spacing rhythm.** Reuse the same gaps; inconsistent spacing reads as broken even when nothing is.
- **Restrained type scale.** Three or four steps, each with a clear role. More than that looks noisy.
- **Restrained color.** Neutral base (`background` / `foreground` / `muted`) plus one accent (`primary`), all via tokens. Color earns attention; spend it sparingly.
- **Generous whitespace.** Crowding is the most common reason a screen "looks bad." When in doubt, add space.
- **Every interactive element has hover, focus, and disabled states.** shadcn gives you these — don't strip them.
- **Design the empty / loading / error states**, not just the happy path. An empty state with a helpful prompt is part of the design.
- **Responsive, mobile-first.** Start at the narrow layout, add `sm:` / `md:` / `lg:` as it widens. Test all three.
- **Accessibility is design.** WCAG AA contrast, a visible focus ring on every focusable element, touch targets ≥44px, and a label (or `aria-label`) on every icon-only button.

## Self-check checklist

Before declaring a screen done:

- [ ] Wireframe was shown and **approved before** any code was written
- [ ] Spacing uses the Tailwind 4px scale — no arbitrary `px` (grep the diff for `p-[`, `m-[`, `gap-[` — none should remain)
- [ ] Type uses the locked scale — a small set of steps, mapped to roles
- [ ] Colors use semantic tokens only — grep the diff for `#` hex and `bg-[` / `text-[` arbitrary color values; none should remain
- [ ] shadcn primitives composed, not forked; custom components live outside `src/components/ui/`
- [ ] Every custom component accepts `className` and merges via `cn()`
- [ ] Empty, loading, and error states are built — not just the happy path
- [ ] Keyboard focus is visible on every interactive element; icon-only buttons have labels
- [ ] Contrast meets WCAG AA
- [ ] Layout verified responsive at `sm`, `md`, and `lg`
