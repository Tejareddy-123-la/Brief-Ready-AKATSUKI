# HANDOFF (lead-owned team state)

Per-member detail: `docs/dev/handoff/<name>.md`. History: `docs/dev/progress/<name>.md`, contributions: `docs/dev/team/<name>/CONTRIBUTIONS.md`, board: `docs/dev/PROGRESS.md`.

## Current phase

Round 3 Phase 3 integration (`integration/round3-phase3`) is complete, verified end-to-end across automated, benchmark, browser/accessibility, and live user feedback gates, and ready for final PR merge into `main`.

### Remaining release checklist (external dashboard only)

- Merge open PR (`integration/round3-phase3` -> `main`) on GitHub (`no squash`, merge commit).
- In Vercel project settings (`https://brief-ready-akatsuki.vercel.app/`), set an active `GROQ_API_KEY` (replacing the initial `10 RPD`-exhausted key) and optional `NVIDIA_API_KEY` so live production runs in `full` mode with automatic NVIDIA NIM failover.

## What works today (verified on `integration/round3-phase3`)

- **Core product (`v0.1.0`):** Glacier Mint three-tab workspace (`Review`, `Client questions`, `Client reply`), interactive 3D folder example brief preview, browser PII masking (`maskPII` with `REPLY_` namespacing and draft restoration), filterable Decision Ledger (`Use A`/`Use B` WCAG 2.5.3 compliant labels, `Builder decision` edit/revert), TipTap brief editor, Friendly/Formal question switching + clipboard copy, `POST /api/analyze` & `POST /api/reconcile` (`Promise.allSettled`, Upstash Redis REST / in-memory `20 req/min` rate limiter, `32 KiB` body cap), multi-provider `Groq → NVIDIA NIM` automatic fallback, `rules_only` offline fallback, and `/favicon.ico` + `/icon.svg`.
- **Verified gates:**
  - `npm run boundaries`: pass
  - `npm run check`: `tsc --noEmit`, `vitest run` (`38` files / `214` tests incl. `52`-corpus stress test), `prettier --check`, `next build`
  - `npm run e2e`: `2/2` strict Playwright + `@axe-core/playwright` (`0` critical/serious WCAG 2.1 AA violations); `RUN_LIVE_E2E=1` passed in `49.0s` on `openai/gpt-oss-120b`
  - `npm run eval` (`rules_only`, `25` cases): `0` crashes, `0%` unsupported `Confirmed`, `missingRecall: 1`
  - `npm run eval:full -- --report` (`25` cases, `GROQ_API_KEY_2`, `openai/gpt-oss-120b`): `0` crashes, `0%` unsupported `Confirmed`, `87.67%` missing recall, `κ = 0.3986`, `p50: 14.0s`, `p95: 21.4s`
  - `npm run eval:reconcile:full` (`10` reply fixtures, post-Option C `gpt-oss-20b`): `0` crashes, `0` hallucinations, `53.85%` promotion recall (`87.5%` precision), `50%` conflict recall (`80%` precision)
  - Chrome DevTools production audit (`npm run start`): cold `LCP 345 ms`, `CLS 0.00`, Lighthouse `100` Accessibility / `100` SEO
  - Primary & live research: `52` corpus requests, `30` paired annotations (`κ = 0.6180`), `13` P2.4 interviews, `25` P2.4 surveys, `n = 9` live Google Form responses (`77.8%` send "As is", `100%` usable, `100%` saves time)

## Stub owners & queued roadmap (`v0.2` / `v0.3`)

- Formal `P4.1` 5-session facilitator lab logs (`docs/dev/user-testing/sessions/session-P1..P5.md`) remain `[AWAITING INPUT]`.
- Queued roadmap features (`v0.2` / `v0.3`, not in `v0.1.0`): `@media print` / PDF brief export, `v1` Scope Baseline diff, `#q=` Tap-to-Answer mobile link, persistent TipTap edits, and semantic probe alignment to close `κ`.
