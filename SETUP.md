# SETUP — Connect GitHub, Vercel, Linear, and Cursor

This is the **pre-workshop checklist**. Do every step the night before the demo. By the end you'll have:

- `arik912/live-smm` on GitHub with the scaffold pushed.
- A Vercel project auto-deploying from `main`, with PR previews.
- A Linear project linked to the repo, with 10 tickets ready to pick up.
- A Cursor cloud agent authorized to open PRs against the repo.

Total time, first run: **~45 minutes.** Dry-run one ticket end-to-end at the end.

---

## 0. Prerequisites

- GitHub account: `arik912` (already created — remote is set).
- Vercel account (free tier is fine for the demo).
- Linear workspace (free tier is fine).
- Cursor installed locally, signed in, **cloud agents enabled** (Settings → Cursor Cloud).
- Anthropic API key, OpenAI API key.

Run from inside `live-smm/` for every command unless noted.

---

## 1. GitHub — push the scaffold (5 min)

The remote `git@github.com:arik912/live-smm.git` is already set. Confirm and push.

```bash
cd live-smm
git remote -v
# expect: origin  git@github.com:arik912/live-smm.git (fetch / push)

# stage and commit the scaffold
git add .
git commit -m "Initial scaffold: docs, configs, agent instructions"

# push
git push -u origin main
```

If `git push` fails with permission errors, your SSH key isn't on GitHub. Quick fix:
```bash
ssh -T git@github.com   # should say "Hi arik912!"
# if not: https://github.com/settings/keys → add the public key
# cat ~/.ssh/id_ed25519.pub
```

### Branch protection (1 min)
Go to **github.com/arik912/live-smm/settings/branches** → "Add branch ruleset" → name `main`:
- ✅ Require a pull request before merging
- ✅ Require status checks to pass (select `check` after the first CI run completes)
- ❌ Don't require approvals (so you can self-merge during the demo)

---

## 2. Vercel — auto-deploy from GitHub (10 min)

### 2.1 Import the repo
1. Go to **vercel.com/new**.
2. Pick the GitHub org → select `arik912/live-smm` → **Import**.
3. Framework preset: **Next.js** (Vercel auto-detects).
4. Build command, install command, output dir: leave defaults.
5. **Don't deploy yet** — set env vars first.

### 2.2 Set environment variables
In the Vercel project: **Settings → Environment Variables**. Add each for **Production, Preview, and Development**:

| Key | Value | Where to get it |
|---|---|---|
| `OPENAI_API_KEY` | `sk-...` | platform.openai.com → API keys |
| `ANTHROPIC_API_KEY` | `sk-ant-...` | console.anthropic.com → API keys |
| `BLOB_READ_WRITE_TOKEN` | (auto) | See 2.3 below |

### 2.3 Enable Vercel Blob
Project page → **Storage** tab → **Create Database** → **Blob** → name it `live-smm-tracks`. Vercel auto-injects `BLOB_READ_WRITE_TOKEN` into the project env. Confirm it shows up in Settings → Environment Variables.

### 2.4 First deploy
Project page → **Deployments** → "Redeploy". Wait ~30 seconds.

The build **will fail** because `app/page.tsx` doesn't exist yet — that's expected. The pipeline is working; the agent will create those files during the demo.

> **Note the production URL** — something like `live-smm-arik912.vercel.app`. You'll show this on screen during the demo.

### 2.5 Preview deployments per PR (default ON)
Already on by default. Verify at **Settings → Git** → "Automatic Deployments" is enabled. Every PR will get a unique URL posted as a PR comment.

---

## 3. Linear — project + tickets + GitHub link (15 min)

### 3.1 Create the project
- Linear → **Teams** (or your existing team) → **+ New project** → name: `Live SMM`.
- Identifier: `TRK` (so tickets are `TRK-1`, `TRK-2`, etc. — matches what's in `LINEAR_TICKETS.md`).

### 3.2 Connect GitHub
- **Workspace Settings → Integrations → GitHub** → **Connect**.
- Authorize the GitHub app on the `arik912` account.
- Pick the `arik912/live-smm` repo to enable.
- Settings to enable:
  - ✅ Link pull requests by branch name / PR title.
  - ✅ Move issue to "In Progress" when a linked PR opens.
  - ✅ Move issue to "Done" when the linked PR is merged.

After this, any PR whose title or branch contains `TRK-3` will auto-link to ticket `TRK-3` and move it through the workflow.

### 3.3 Create the 10 tickets
Open `LINEAR_TICKETS.md` (in this repo). For each ticket TRK-1 through TRK-10:

1. Linear → **+ New issue** in the `Live SMM` project.
2. Title: copy the heading exactly (e.g., `TRK-1: Project bootstrap`).
3. Description: paste the body of that section.
4. Status: `Backlog` (set TRK-1 to `Todo` only).
5. Save.

> **Shortcut:** if you have Linear API access, you can script this. For 10 tickets, doing it manually is faster.

### 3.4 Workflow states (one-time)
Linear → Team Settings → Workflow. Make sure you have these states: `Backlog`, `Todo`, `In Progress`, `In Review`, `Done`. The GitHub integration moves tickets between them automatically.

---

## 4. Cursor — cloud agent on the repo (10 min)

### 4.1 Enable cloud agents (one-time)
- Cursor → **Settings → Cursor Cloud** → toggle **Cloud Agents** ON.
- Authorize GitHub access (the in-app prompt walks you through it).

### 4.2 Connect the repo
- In Cursor, open the **Agents** panel (sidebar icon, or `Cmd+Shift+A`).
- "New agent" → pick `arik912/live-smm` from the dropdown.
- Base branch: `main`.

### 4.3 Confirm `.cursor/rules` is picked up
The agent should read `.cursor/rules` automatically. To verify before the demo:
- Start a small test agent with the prompt: *"Read .cursor/rules and CLAUDE.md, then summarize the rules in 5 bullets. Don't change any files."*
- It should reply with the rules. If it doesn't, the file isn't being read — check the path and re-push.

### 4.4 Dry-run TRK-1 (CRITICAL)
- In Cursor agents panel → new cloud agent.
- Paste the body of TRK-1 from `LINEAR_TICKETS.md` (or link the Linear ticket).
- Hit run.
- Expected: ~3-5 minutes later, a PR `TRK-1: Project bootstrap` appears on GitHub.
- Watch the CI run, watch Vercel post a preview URL.
- Merge the PR.
- Confirm: Linear ticket TRK-1 moved to **Done**, production URL now shows the placeholder page.

**If this dry-run works, the whole pipeline works.** Don't skip this step.

---

## 5. Final pre-demo checklist

The morning of the workshop:

- [ ] `git pull` to be sure local is up to date.
- [ ] Hit the production URL on your phone — does the placeholder load?
- [ ] Linear board open in a browser tab.
- [ ] GitHub PR list open in another tab.
- [ ] Vercel deployments tab open in another tab.
- [ ] Cursor agents panel open and signed in.
- [ ] Phone on hotspot ready in case the venue wifi is bad.
- [ ] A real audio file on the desktop (a DistroKid release works great).
- [ ] Screen recording of one full ticket cycle saved locally as a backup if everything breaks.

---

## 6. During the demo — the order of moves

1. **Open Linear**, show the backlog. Pick TRK-1.
2. **Cursor → new cloud agent**, link the ticket, hit run.
3. While it works, **switch to GitHub** and explain `.cursor/rules` and `CLAUDE.md`.
4. **PR appears** → switch back. Show the diff.
5. **CI passes**, **Vercel preview URL appears in PR comment**. Click it — show the page on screen.
6. **Merge.** Linear ticket auto-moves to Done. Production URL updates.
7. **Repeat with TRK-2 and TRK-3** as time allows. Each ticket is ~3-5 min of agent time.

If time runs short, jump to TRK-6 (the analyze pipeline) — that's the "wait, this actually works" moment for the audience.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `git push` says permission denied | SSH key not on GitHub | Add it: github.com/settings/keys |
| Vercel build fails: missing env var | Env var not added to Preview env | Settings → Env Vars → add for all three envs |
| Vercel build fails: TypeScript errors | Strict mode catching agent's bugs | The agent should fix on retry — push a comment |
| Linear ticket doesn't auto-link | PR title doesn't contain `TRK-N` | Edit the PR title manually |
| Cursor agent stalls | Agent hit autonomy budget or rate limit | Open the agent's run log, restart or split the task |
| Whisper returns 401 | OPENAI_API_KEY wrong/missing | Re-verify in Vercel env vars + redeploy |
| Anthropic returns 401 | ANTHROPIC_API_KEY wrong/missing | Same — re-verify and redeploy |
| BPM detection fails on some files | Codec not supported by Web Audio API | Send `bpm: null` and continue — already in spec |

---

## What's already in the repo, what's NOT

✅ In repo: docs, configs, .cursor/rules, .github/workflows/ci.yml, package.json — everything an agent needs to start coding.

❌ Not in repo (the agent will create these during the demo):
- `app/layout.tsx`, `app/page.tsx`
- `app/api/upload/route.ts`, `app/api/analyze/route.ts`
- `components/*`
- `lib/analyze.ts`, `lib/transcribe.ts`, `lib/prompts.ts`, `lib/schemas.ts`

That's the point — we're showing the agent build it, not running pre-cooked code.
