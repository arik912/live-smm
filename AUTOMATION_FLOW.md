# Automation Flow

The point of the live demo is **not** the app. The point is the pipeline: a ticket in Linear becomes a live feature in production without anyone touching a keyboard for the implementation.

## The full pipeline

```
┌─────────────┐    ┌──────────────────┐    ┌──────────┐    ┌────────┐
│   Linear    │──▶ │ Cursor remote    │──▶ │  GitHub  │──▶ │ Vercel │
│   ticket    │    │ agent (cloud)    │    │  PR      │    │ deploy │
└─────────────┘    └──────────────────┘    └──────────┘    └────────┘
       ▲                                         │                │
       │                                         ▼                ▼
       └──── linked via PR title ──────  CI: lint+typecheck   Preview URL
                                                                   │
                                                  (merge to main)  ▼
                                                            Production URL
```

## Step by step (what we'll show live)

### 1. Linear ticket exists
Pre-created in Linear (see `LINEAR_TICKETS.md`). Each ticket has:
- A clear title (e.g., `TRK-3: Implement /api/upload route`)
- A short description with acceptance criteria
- The ticket ID becomes part of the branch name and PR title.

### 2. Hand the ticket to the Cursor remote agent
- In Cursor: open the agents panel → "New cloud agent"
- Paste the Linear ticket link or copy/paste the ticket body
- Pick the repo + branch (`main`) + base prompt (defined in `.cursor/rules` and `CLAUDE.md`)
- Hit run. Walk away.

### 3. The agent works
Background. It will:
- Clone the repo into Cursor's cloud sandbox
- Read `CLAUDE.md` + `IDEA.md` + `ARCHITECTURE.md` + relevant files
- Plan, code, run typecheck, iterate
- Commit to a feature branch named `agent/trk-<n>-<slug>`
- Open a PR with title `TRK-<n>: <description>` — **Linear auto-links the ticket.**

### 4. CI runs on the PR
GitHub Actions (`.github/workflows/ci.yml`):
- Install deps
- `npm run lint` (ESLint)
- `npm run typecheck` (tsc --noEmit)
- Fail the PR if either fails — the agent should fix on retry.

### 5. Vercel builds a preview
On every PR, Vercel builds and posts a preview URL as a PR comment.
- The URL is shareable (we'll project it during the demo).
- A second agent (or a human reviewer — your call live) reviews the PR.

### 6. Merge → production
Click "Merge". Vercel auto-deploys `main` to the production URL within ~30 seconds.
- Linear ticket moves to **Done** via the GitHub integration.
- The audience sees the change appear at the prod URL.

### 7. Repeat
Pick the next ticket from `LINEAR_TICKETS.md`. Hand it off. Watch.

---

## Setup checklist (do this BEFORE the demo)

- [ ] Create the GitHub repo, push this scaffold.
- [ ] Connect GitHub → Vercel. Set env vars (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `BLOB_READ_WRITE_TOKEN`).
- [ ] Connect GitHub → Linear (Linear Settings → Integrations → GitHub).
- [ ] In Linear, create a project "TrackPilot" and import tickets from `LINEAR_TICKETS.md`.
- [ ] In Cursor, enable cloud agents and grant access to the repo.
- [ ] Add a Slack webhook for PR notifications (optional but looks great on screen).
- [ ] Dry-run one ticket end-to-end at least once before the workshop.
- [ ] Pre-load the demo track on your laptop (a real DistroKid release works great).

## Failure modes and fallbacks

| What can break | Fallback |
|---|---|
| Wifi cuts out | Use a phone hotspot; have a screen recording of one full ticket as backup. |
| Cursor cloud agent times out | Show the PR it already opened; explain what step it was on. |
| CI fails repeatedly | Walk the audience through the error in the PR view — that's *also* a great demo of agentic debugging. |
| Vercel build fails | Show the build log — usually one missing env var; fix in the dashboard while talking. |
| Claude returns bad JSON | Same as above — show the fix happen live. |

> **The whole demo is more honest when something breaks.** Don't hide failures — talking through them is the most valuable part of the workshop.

## What "good" looks like at the end

By the end of the live demo, the audience should be able to:

1. Hit the production URL on their phone.
2. Upload a real track.
3. See a real 7-day plan come back.
4. Watch a Linear ticket move from `In Progress` → `In Review` → `Done` while we talk.
