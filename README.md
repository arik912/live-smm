# Live SMM (TrackPilot)

Upload a track. Get a 7-day Instagram/TikTok promo plan, generated for you.

> **First time here?** Read **[`SETUP.md`](./SETUP.md)** — it walks through connecting GitHub, Vercel, Linear, and Cursor end-to-end before the live demo. Do this once, the night before.

This is a workshop demo project — built **live** in front of an audience to showcase an end-to-end agentic workflow:

> **Linear ticket → Cursor remote agent → GitHub PR → Vercel preview → merge → production.**

The whole point: nobody writes the code by hand. The agent does. We watch.

---

## What's in this repo (right now)

This is a **docs-first scaffold** — no implementation yet. The code is what the agent will write during the demo. The files below define what we want and how we want it built.

| File | What it is |
|---|---|
| `SETUP.md` | **One-time integration guide** for GitHub, Vercel, Linear, Cursor. Start here. |
| `IDEA.md` | Product spec — what we're building, user flow, scope. |
| `ARCHITECTURE.md` | Tech architecture — stack, services, data flow, file layout. |
| `AUTOMATION_FLOW.md` | The automated pipeline (Linear → Cursor → GitHub → Vercel). |
| `CLAUDE.md` | Instructions for any Claude agent working in this repo. |
| `LINEAR_TICKETS.md` | The 10 pre-written tickets the remote agent will pick up live. |
| `.cursor/rules` | Cursor coding conventions and guardrails. |
| `.github/pull_request_template.md` | PR template enforcing the `TRK-N` Linear link. |
| `package.json` | Next.js + TypeScript setup, ready to `npm install`. |
| `vercel.json` | Build framework + extended `maxDuration` for the analyze route. |

---

## Quick start (for humans)

```bash
git clone git@github.com:arik912/live-smm.git
cd live-smm
npm install
cp .env.example .env.local   # fill in API keys (see SETUP.md §2.2)
npm run dev
```

This won't actually run yet — the agent has to write `app/page.tsx` first.

## Quick start (for the live demo)

Full guide in [`SETUP.md`](./SETUP.md). Short version:

1. Push this repo to GitHub. *(remote already set to `arik912/live-smm`)*
2. Connect Vercel (`vercel.com/new` → import repo → set env vars → first deploy).
3. Connect Linear → GitHub integration → create the 10 `TRK-*` tickets.
4. Enable Cursor cloud agents → connect the repo → dry-run TRK-1 to validate the pipeline.
5. During the workshop: pick a ticket, hand to Cursor, watch PR → preview → merge → prod.

---

## Stack at a glance

- **Frontend:** Next.js 14 (App Router) + React + TypeScript + Tailwind
- **Backend:** Next.js API routes (Node runtime)
- **Audio analysis:** OpenAI Whisper (lyrics), Anthropic Claude (analysis + plan generation)
- **Storage:** Vercel Blob (uploaded tracks)
- **Hosting:** Vercel (auto-deploy)
- **Issue tracking:** Linear (auto-link via PR titles)
- **CI:** GitHub Actions (lint + type-check on PR)

See `ARCHITECTURE.md` for the full picture.
