# Linear Tickets (for the live demo)

Pre-written tickets the Cursor remote agent will pick up during the workshop. Paste each one into Linear as a separate issue under the **TrackPilot** project.

The tickets are intentionally **small and well-scoped** so each one ships in 3–7 minutes of agent time. Order matters — they build on each other.

---

## TRK-1: Project bootstrap

**Description**

Set up the Next.js app skeleton so the dev server runs.

**Acceptance criteria**
- `npm install` succeeds.
- `npm run dev` starts on port 3000 and serves a placeholder home page.
- `app/layout.tsx` and `app/page.tsx` exist.
- Tailwind is wired up (test by adding `<h1 className="text-3xl font-bold">TrackPilot</h1>` to the home page).
- `npm run lint` and `npm run typecheck` both pass.

**Out of scope**
- Real UI, real features. Just make the framework run.

**Files expected to change**
- `app/layout.tsx`, `app/page.tsx`, `app/globals.css`, `tailwind.config.ts`, `postcss.config.js`

---

## TRK-2: Upload UI + dropzone component

**Description**

Build the landing-page upload UI per `IDEA.md` "User flow" steps 1-2.

**Acceptance criteria**
- Home page (`/`) shows a hero headline, subhead, and a drag-and-drop upload area.
- Accepts `.mp3`, `.wav`, `.m4a`. Rejects everything else with an inline message.
- Max 20 MB; reject larger files with an inline message.
- File selected → show its name + size + a "Continue" button.
- "Continue" doesn't do anything yet — just `console.log` the file. Wiring comes in TRK-3.
- Component lives in `components/upload-dropzone.tsx`. Page composes it.
- Use Tailwind. No external dropzone library — keep it dependency-light.

**Out of scope**
- API call, storage, analysis. Pure client-side UI.

---

## TRK-3: `/api/upload` route + Vercel Blob storage

**Description**

Implement the upload API route. Store the file in Vercel Blob and return a `track_id`.

**Acceptance criteria**
- `POST /api/upload` accepts `multipart/form-data` with a single audio file.
- Validates mime type and size (same rules as TRK-2). Returns `415` / `413` accordingly.
- Stores the file in Vercel Blob with a random `track_id` (use `crypto.randomUUID()`).
- Returns `{ track_id, url, content_type, size }`.
- Wire the home-page upload to call this route on "Continue" and navigate to `/analyze/<track_id>`.
- Add a `<AnalyzingProgress />` placeholder on the analyze page that just says "uploaded, ready to analyze".

**Out of scope**
- Actual analysis. Just upload + redirect.

**Env vars needed**
- `BLOB_READ_WRITE_TOKEN` (set in Vercel project settings)

---

## TRK-4: Whisper transcription helper

**Description**

Add `lib/transcribe.ts` that calls OpenAI Whisper API and returns plain text lyrics.

**Acceptance criteria**
- Exports `transcribeFromUrl(url: string): Promise<string>`.
- Downloads the audio from the URL, posts to Whisper, returns the transcript.
- Empty transcript → return empty string, no throw.
- API errors → throw a typed error class `TranscribeError`.
- Add a small smoke test that mocks the fetch (Vitest).

**Out of scope**
- Calling it from a route — that's TRK-6.

**Env vars needed**
- `OPENAI_API_KEY`

---

## TRK-5: Analysis prompt + Claude wrapper

**Description**

Add `lib/prompts.ts` with the analysis prompt and `lib/analyze.ts` with the Claude call.

**Acceptance criteria**
- `lib/prompts.ts` exports `ANALYSIS_PROMPT` and `PROMPT_VERSION = '1'`.
- The prompt takes `{ lyrics, bpm, hint }` and instructs Claude to return JSON matching the `AnalysisResult` shape from `ARCHITECTURE.md`.
- `lib/analyze.ts` exports `analyze({ lyrics, bpm, hint }): Promise<AnalysisResult>`.
- Validates Claude's response with Zod (`lib/schemas.ts`). If invalid, retry once with a stricter "JSON only" reminder.
- Add a Vitest test that stubs the Claude SDK and checks the schema validation.

**Out of scope**
- Wiring it into the API route — that's TRK-6.

**Env vars needed**
- `ANTHROPIC_API_KEY`

---

## TRK-6: `/api/analyze` route — full pipeline

**Description**

Wire transcription + analysis together. This is the moneymaker.

**Acceptance criteria**
- `POST /api/analyze` accepts `{ track_id, url, bpm, hint? }`.
- Calls `transcribeFromUrl` → calls `analyze` → returns the `AnalysisResult` JSON.
- The `/analyze/[id]` page calls this on mount, shows a 3-step progress UI (transcribing / analyzing / planning), and renders the result.
- On error, show a friendly message + a "Try again" button.

**Out of scope**
- BPM detection (it's in TRK-7).

---

## TRK-7: Client-side BPM detection

**Description**

Detect tempo in the browser using `web-audio-beat-detector` and include it in the `/api/analyze` call.

**Acceptance criteria**
- After file selection (TRK-2), run BPM detection in a Web Worker if the lib supports it, else on the main thread with a "this may take a moment" indicator.
- Store the detected BPM and include it in the `/api/analyze` body.
- If detection fails, send `bpm: null` — don't block the flow.

---

## TRK-8: Result UI — TrackDNA and 7-day cards

**Description**

Render the analysis result properly per `IDEA.md`.

**Acceptance criteria**
- TrackDNA section at top: genre, mood tags, tempo, energy, themes, hook line.
- 7 day cards in a responsive grid (1 col mobile, 2 col tablet, 3-4 col desktop).
- Each card shows: day number, platform badge, format, content idea, caption, hashtags, posting time, asset notes.
- Components live in `components/track-dna.tsx` and `components/day-card.tsx`.

---

## TRK-9: Copy/export plan

**Description**

Let the user copy the plan as Markdown or download as JSON.

**Acceptance criteria**
- Two buttons at the top of the result page: "Copy as Markdown" and "Download JSON".
- Markdown format is human-readable; JSON is the raw `AnalysisResult`.
- Copy uses `navigator.clipboard`; download triggers a file download.

---

## TRK-10: Polish — empty state, loading shimmer, footer

**Description**

Make the demo presentable.

**Acceptance criteria**
- Hero has a tasteful background gradient.
- Loading states use a shimmer/skeleton, not a spinner.
- Footer says "Built live in 75 minutes with Cursor + Claude. ⚡"
- Lighthouse ≥ 90 on `/`.

---

## How to use these in the demo

Order: **TRK-1 → TRK-2 → TRK-3** are the safe early wins (each ships fast, visible progress). Save **TRK-6** for mid-demo — it's the one that makes the audience go "wait, it actually works."

If you're tight on time, **skip TRK-7 and TRK-9** and go straight to TRK-8 + TRK-10 for the visual finale.
