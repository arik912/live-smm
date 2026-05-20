<!--
PR title MUST start with `TRK-<n>:` so Linear auto-links the ticket.
Example: `TRK-3: Implement /api/upload route`
-->

## What changed

<!-- One-sentence summary. -->

## Why

<!-- The Linear ticket explains what; this section explains the choices you made. -->

Fixes TRK-<n>

## How to test manually

<!--
Step-by-step. Assume the reviewer doesn't know the codebase.
1. ...
2. ...
3. Expected: ...
-->

## Deviations from the ticket

<!-- Anything you chose differently from the ticket's acceptance criteria, and why. -->

## Checklist

- [ ] `npm run lint` passes
- [ ] `npm run typecheck` passes
- [ ] `npm test` passes (if tests were added/changed)
- [ ] No secrets or `.env*` files committed
- [ ] No new top-level dependencies added (or justified above)
- [ ] Vercel preview URL renders without crashing
