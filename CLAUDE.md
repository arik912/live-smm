# CLAUDE.md — Instructions for AI Agents

If you're an AI agent working in this repo (Claude Code, Cursor cloud agent, or anything else), **read this file before doing anything**.

---

## What this project is

TrackPilot. A Next.js app that takes an uploaded music track and generates a 7-day Instagram/TikTok promo plan. Read `IDEA.md` and `ARCHITECTURE.md` for the full picture before writing any code.

This repo is a **scaffold** — most code does not exist yet. You're expected to write it.

## Your operating rules

### Before you touch any file
1. Read `IDEA.md`, `ARCHITECTURE.md`, and `AUTOMATION_FLOW.md`.
2. Read the Linear ticket you're working on.
3. Confirm the file paths you plan to touch match `ARCHITECTURE.md` — don't invent new folders.

### While coding
- **TypeScript strict mode is on.** No `any`. If a type is awkward, model it properly with Zod and infer.
- **Use Zod for all external data.** API responses, Whisper output, Claude output — validate at the boundary.
- **Prompt strings live in `lib/prompts.ts`.** Don't inline prompts in route handlers.
- **Server-only secrets** (API keys) are only used in route handlers under `app/api/`. Never import them into client components.
- **One concern per file.** A route handler does request parsing + validation + calls a helper in `lib/`. The helper does the real work.
- **Don't add a database, queue, or auth.** v1 is stateless by design. If your ticket implies you need them, push back in the PR description.

### Tests
- For the demo, prioritize **typecheck passes** over unit tests.
- If the ticket asks for tests, use Vitest + React Testing Library.
- Snapshot tests are not useful here — write real assertions.

### Commits and PRs
- Branch name: `agent/trk-<ticket-number>-<short-slug>`
- Commit messages: imperative, ≤ 72 chars subject. Body explains *why*.
- PR title: `TRK-<n>: <one-line description>` — this is what links to Linear.
- PR body must include:
  - One-sentence summary of what changed.
  - How to test it manually.
  - Any deviations from the ticket (and why).

### When you get stuck
- Don't hallucinate APIs. If a library's API isn't in your training data, `npm view <pkg>` or look at `node_modules/<pkg>/README.md` to confirm.
- If the ticket is ambiguous, **make the smallest reasonable choice and document it in the PR**. Don't ask for clarification by leaving the work undone.
- If you genuinely can't proceed, open a draft PR with what you have plus a clear list of blockers in the description.

### What you must NOT do
- ❌ Run destructive commands without explicit instruction (e.g., `rm -rf`, `git push --force`, dropping branches).
- ❌ Commit `.env*` files or any secret.
- ❌ Add new top-level dependencies without justifying them in the PR. Stay close to the stack listed in `ARCHITECTURE.md`.
- ❌ Change the data model (`lib/schemas.ts`) without a ticket that says so explicitly.
- ❌ Hide failures. If CI fails, fix it; don't disable the check.

---

## Project conventions

- **File names:** `kebab-case` for components and modules (`upload-dropzone.tsx`), `PascalCase` for the exported React component name.
- **Imports:** Absolute imports from `@/lib`, `@/components`, etc. (configured in `tsconfig.json`).
- **Styling:** Tailwind utility classes. No CSS files except `globals.css`.
- **UI components:** Prefer `shadcn/ui` primitives over rolling your own.
- **Error UI:** Use a toast (sonner) for transient errors, inline message for form errors.

## Useful files to read

| Want to understand… | Read |
|---|---|
| What we're building and why | `IDEA.md` |
| How it's structured | `ARCHITECTURE.md` |
| How code reaches production | `AUTOMATION_FLOW.md` |
| What ticket to work on next | `LINEAR_TICKETS.md` and your assigned Linear ticket |
| Code style | `.cursor/rules` |

## When you finish a ticket

1. Run `npm run lint && npm run typecheck` locally — both must pass.
2. Push the branch and open the PR.
3. In the PR body, link the Linear ticket: `Fixes TRK-<n>`.
4. Don't merge your own PRs. A human (or a separate review agent) reviews.

Good luck. Don't break prod.
