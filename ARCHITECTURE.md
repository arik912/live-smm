# TrackPilot — Architecture

## Stack

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js 14 (App Router) | One repo, one deploy target, Vercel-native. |
| Language | TypeScript (strict mode) | Catches bugs the agent would otherwise ship. |
| Styling | Tailwind CSS | Fast, no design bikeshedding in a demo. |
| UI primitives | shadcn/ui (radix-based) | Clean defaults; agent can drop components in. |
| API | Next.js Route Handlers (Node runtime) | No second service to deploy. |
| Audio analysis | OpenAI Whisper API + Anthropic Claude API | Whisper for transcription, Claude for reasoning. |
| BPM detection | `web-audio-beat-detector` (client-side) | Free, runs in browser, good enough. |
| Storage | Vercel Blob | Temporary track storage; auto-cleanup. |
| Hosting | Vercel | Auto-deploy from `main`, preview per PR. |
| Issue tracking | Linear | Built-in GitHub integration; PR auto-links. |
| CI | GitHub Actions | Lint + type-check on every PR. |

## Repo layout (target)

```
trackpilot/
├── app/
│   ├── layout.tsx
│   ├── page.tsx                 # Upload UI
│   ├── analyze/
│   │   └── [id]/page.tsx        # Result page
│   └── api/
│       ├── upload/route.ts      # POST: accept audio, store, return id
│       ├── analyze/route.ts     # POST { id } → returns analysis + plan
│       └── transcribe/route.ts  # Whisper call (server-side)
├── components/
│   ├── upload-dropzone.tsx
│   ├── analyzing-progress.tsx
│   ├── track-dna.tsx
│   ├── day-card.tsx
│   └── ui/                      # shadcn/ui generated components
├── lib/
│   ├── analyze.ts               # Claude call: produces TrackDNA + 7-day plan
│   ├── transcribe.ts            # Whisper wrapper
│   ├── bpm.ts                   # client-side BPM helper
│   ├── prompts.ts               # Prompt templates (versioned)
│   ├── schemas.ts               # Zod schemas for TrackDNA + DayPlan
│   └── types.ts
├── public/
├── .cursor/rules
├── .github/workflows/ci.yml
├── .env.example
├── package.json
├── tsconfig.json
├── next.config.js
├── tailwind.config.ts
└── postcss.config.js
```

## Data model (TypeScript)

```ts
type TrackDNA = {
  genre: string;
  mood: string[];          // 2-4 mood tags
  tempo_bpm: number | null;
  energy: 'chill' | 'moderate' | 'high';
  themes: string[];        // 3-5 lyrical themes
  hook_line: string | null;
};

type DayPlan = {
  day: 1 | 2 | 3 | 4 | 5 | 6 | 7;
  platform: 'TikTok' | 'Instagram';
  format: string;          // "Reel", "Story", "POV video", etc.
  content_idea: string;
  caption: string;
  hashtags: string[];
  best_post_time_local: string;  // "19:00–21:00"
  asset_notes: string;
};

type AnalysisResult = {
  track_id: string;
  dna: TrackDNA;
  plan: DayPlan[];         // length 7
  created_at: string;
};
```

All API responses validated by **Zod schemas** in `lib/schemas.ts`. The Claude response is forced to JSON via a strict schema in the prompt; we then parse + Zod-validate.

## Data flow

```
[User] → upload audio
         │
         ▼
[POST /api/upload] → Vercel Blob → returns { track_id }
         │
         ▼
[Client] detects BPM in-browser (web-audio-beat-detector)
         │
         ▼
[POST /api/analyze { track_id, bpm, hint? }]
         │
         ├─→ Whisper: audio → lyrics text
         │
         ├─→ Claude (single call, structured output):
         │   inputs: lyrics, bpm, hint
         │   outputs: TrackDNA + 7-day plan
         │
         ▼
[Result page] renders TrackDNA + DayPlan cards
```

## Why a single Claude call (not multi-step)

We could split into "analyze track" then "generate plan" — but for a 7-day plan that depends on the analysis, a single call is:
- Cheaper (one round trip).
- More coherent (the model holds the full context).
- Simpler to debug (one prompt to tune).

The prompt is in `lib/prompts.ts` and **versioned** — every change bumps `PROMPT_VERSION` so we can roll back.

## External services and keys

| Service | Env var | What for |
|---|---|---|
| OpenAI | `OPENAI_API_KEY` | Whisper transcription |
| Anthropic | `ANTHROPIC_API_KEY` | Claude reasoning + plan generation |
| Vercel Blob | `BLOB_READ_WRITE_TOKEN` | Track upload storage |

All keys go in Vercel project settings (Production + Preview). Never commit `.env.local`.

## Error handling (the agent must implement these)

- Upload > 20 MB → reject with `413`.
- Wrong file type → reject with `415`.
- Whisper returns empty → return a `TrackDNA` with `themes: []` and `hook_line: null` rather than failing.
- Claude returns malformed JSON → retry once with a stricter prompt; second failure → `500` with a friendly message.
- Anything else → log to Vercel + show a generic error toast.

## What we deliberately don't do (in v1)

- No database — the result lives in the URL (`/analyze/[id]`) for the session; close the tab and it's gone. Add Vercel KV later if needed.
- No queue / no background jobs — analysis runs in a single API call. If it takes > 30s, Vercel will time out; we'll bump to the Edge runtime later or use a background function.
- No auth.
- No rate limiting in v1 — fine for demo. Add Upstash Ratelimit before any public launch.

## Performance targets

- Upload + analysis end-to-end: < 25 seconds for a 3-minute track.
- First contentful paint on the result page: < 1 second.
- Lighthouse score: ≥ 90 on the upload page (it's a single landing).
