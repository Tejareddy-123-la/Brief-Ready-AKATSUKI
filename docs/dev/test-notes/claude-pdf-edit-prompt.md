# Copy-Paste Prompt for Claude to Update `docs/Updated plan PDF for BriefReady.pdf`

Use this prompt alongside attaching `docs/Updated plan PDF for BriefReady.pdf` (the 19-page portrait A4 document).

---

```text
You are updating the attached 19-page A4 portrait PDF (`docs/Updated plan PDF for BriefReady.pdf`) for our final hackathon/course submission of BriefReady.

STRICT RULES:
1. DO NOT redesign it into slides, PPT, or a flashy template. Preserve the exact same clean A4 portrait academic/technical report layout, font family, navy/slate colour scheme, callout boxes, tables, and vector Figures 1–7.
2. Keep Sections 1, 2, 4, 5, 6, 7.1–7.3, 8, 11, and 15 intact (preserving all exact wording and Figures 1, 2, 4, 5, 6, 7 unless a small label update is specified below).
3. Only update outdated Round 2 numbers/status notes, add the final Round 3 features, architecture updates, test metrics, Google Form user feedback, and a Product Roadmap & Future Development section — never invent numbers or claim unbuilt features are shipped.

Apply these exact targeted edits:

1. Page 1 (Cover Table):
   - Add row: `Repository | https://github.com/Tejareddy-123-la/Brief-Ready-AKATSUKI` right under `Live app`.
   - Keep `Date: December 2026 · Shipped v0.1.0 (Live on Vercel)` and Team AKATSUKI (`Sameer S · Janardhan S (Team Leader) · Nikhil Sk · Teja L A`).

2. Page 2 (Contents):
   - Update Contents list to include `15. Product roadmap and future development plan` and shift `Sources` to `16. Sources` (or insert `14.5` / `15. Roadmap`).

3. Page 4 (Section 3 — Research and validation plan table):
   - `Request corpus` row: update `55-term vague lexicon (v3), 20 gold eval cases` -> `82-term vague lexicon (v4, covering English, Hinglish, French, Spanish), 25 gold eval cases (001–025), 10 reply reconciliation fixtures (001–010)`.
   - `Usability sessions (P4.1)` row: replace `Pending: human sessions not yet run.` with:
     `Live Google Form feedback (n = 9: 8 student teams, 1 freelancer): 88.9% (8/9) understood in 10s, 77.8% (7/9) would send questions "As is" (100% usable, exceeding ≥70% target), 100% (9/9) say it saves time, 4/5 median ease & accuracy (1 user requested direct PDF download of the brief). Formal 5-session lab logs remain [AWAITING INPUT].`

4. Page 8 (Figure 3 — Screen concept):
   - Keep Figure 3 or add a brief caption note underneath: `Note: Shipped UI uses the Glacier Mint three-tab layout (Review | Client questions | Client reply) with an interactive 3D-folder example preview on the landing page.`

5. Page 9 & 14 (Figure 4 & Figure 8 — Architecture & Pipeline):
   - Keep Figure 4 clean; in Figure 8 (`Page 14`), update the stateless pipeline diagram & caption to reflect the shipped architecture:
     - `Browser — Next.js / React (client)`: 3-tab Glacier Mint workspace (`Review | Client questions | Client reply`), interactive 3D folder preview, TipTap brief editor, `maskPII()` (masks emails, URLs/`wa.me/`, phones, greeting/sign-off names + `REPLY_` namespacing) + opt-in `localStorage` drafts.
     - `Stateless API route (Next.js /api/analyze & /api/reconcile)`: remove `Segmenter` as an active pipeline stage (dead calls removed), keep `Rule layer (82-term v4 lexicon)` + `Project-type classifier (EN/FR/ES/Hinglish)` + `Promise.allSettled([LLM extractor, Divergence probe])` + `Grounding verifier (UTF-16 spans)` + `valueMatchesAgreedProbe()` labeler/reconciler + `Question compiler` + `Template composer`.
     - `Hosted LLM API`: `Groq SDK (openai/gpt-oss-120b / 20b) + automatic NVIDIA NIM fallback (qwen/qwen4-35b-a3b)` + `Upstash Redis REST / in-memory per-IP rate limiter (20 req/min)` + `rules_only` offline fallback.

6. Page 13 (Section 9 — Complete feature list & Round 3 improvements):
   - Expand `9.1 Core features` table (keep all 7 rows, add rows for shipped Round 3 capabilities):
     - `Homepage example preview & 7 schemas`: Interactive 3D folder opens an example brief; 7 tap-ready v1 Decision Schemas (≤ 6-word closed choices).
     - `Tab-organized review, questions & reply`: Dedicated `Review`, `Client questions`, and `Client reply` tabs; status filter, dismiss/restore questions, `Friendly` / `Formal` tones.
     - `Privacy, multilingual & accessibility`: Browser PII masking (`D-7` + `REPLY_` tokens), `82`-term `v4` lexicon + Hinglish/FR/ES cues, WCAG 2.0/2.1 AA (`0` critical/serious Axe violations), `rules_only` fallback.
   - Update `9.2 The three improvements` + add a short `9.3 Post-Round 2 improvements delivered (Round 3)` summary:
     - Keep Improvement #1 (`Divergence Probe with visible spread`), #2 (`Zero-hallucination Grounding Verifier + 25-case eval`: `0%` unsupported Confirmed, **`87.67%`** missing-slot recall, `0` crashes, tool `κ = 0.3986` on `openai/gpt-oss-120b`), and #3 (`Client-reply reconciliation`: Option C `valueMatchesAgreedProbe` + prompt `v1.4.5` lifted promotion recall `7×` from `7.69%` to **`53.85%`** and conflict recall `2×` from `25%` to **`50%`**, `0` hallucinations on `gpt-oss-20b`).
     - In `9.3`, list Round 3 upgrades: Glacier Mint 3-tab UI redesign, multi-provider `Groq` + `NVIDIA NIM` automatic fallback, Upstash Redis REST distributed rate-limit support, `52`-request corpus stress suite, `@axe-core/playwright` WCAG 2.1 AA verification (`Use A`/`Use B` fix), `/favicon.ico` + `/icon.svg`, and explicit form `id`/`name` attributes.
     - Acknowledge honestly (framed constructively): conservative `κ = 0.3986` (vs human `0.6180`) happens because `104/129` confirmed slots fall back safely to `Unclear` when Extractor vs Probe phrasing differs rather than risking false confirmation; manual TipTap edits pause auto-sync and are not yet persisted across reloads; PDF brief download, `v1` Scope Baseline diff, and `#q=` Tap-to-Answer mobile links are queued in Section 15 Roadmap.

7. Page 15 (Section 10 — Stack table & Data sources):
   - `Language model`: `Groq SDK (openai/gpt-oss-120b default, reasoning_effort="low", strict json_schema) + automatic NVIDIA NIM fallback (qwen/qwen4-35b-a3b, thinking disabled)`.
   - `Deterministic NLP`: `chrono-node, 82-term v4 vague lexicon, multilingual keyword classifier, UTF-16 span verifier`.
   - `Testing`: `Vitest (38 files / 214 tests incl. 52-corpus stress), 2 mocked + 1 live Playwright E2E with @axe-core/playwright, 25-case analyze eval & 10-fixture reconcile eval`.
   - `Data sources`: update to `52 corpus requests, 13 interviews, 25 P2.4 survey responses, 9 live website feedback responses, 7 tap-ready schemas, 82-term v4 lexicon, 25 gold eval cases, 10 reply fixtures`.

8. Page 16 (Section 12 — Evaluation plan table):
   - `Unsupported Confirmed rate`: `Target: 0%` | `Measured: 0% (25 cases full & rules_only, 52 corpus, 10 reply fixtures)`.
   - `Missing-slot recall`: `Target: ≥ 85%` | `Measured: 87.67% (0.8767, 25 cases, openai/gpt-oss-120b, exceeds target)`.
   - `Label agreement`: `Human κ: 0.6180 (74.69%) | Tool κ: 0.3986 (25 cases, 120b; up from Round 2 0.3279)`.
   - `Question usefulness`: `Target: ≥ 70% "would send"` | `Measured (n = 9 live feedback): 77.8% (7/9) "As is" + 22.2% "With edits" (100% usable, 0 "Wouldn't use")`.
   - `Time / Performance & A11y`: `Cold LCP: 345 ms, CLS: 0.00; Lighthouse: 100 Accessibility, 100 SEO, 0 serious/critical Axe WCAG 2.1 AA violations; live unmocked E2E: 49.0s (p50 analyze: 14.0s); 5 lab paste->copy logs remain [AWAITING INPUT]`.
   - `Robustness`: `0 crashes across 25 gold cases (incl. Hinglish/Spanish/Devanagari), 52 corpus requests, 10 reply fixtures, and prompt-injection tests`.
   - Also add a compact **Reply Reconciliation Benchmark** row: `Promotion recall: 53.85% (87.5% precision, up from 7.69%); Conflict recall: 50% (80% precision, up from 25%); 0 hallucinated promotions (10 fixtures, gpt-oss-20b)`.

9. Page 17 (Section 13.1 Build status):
   - Update `Build status` line to `38 Vitest files / 214 tests, 3 Playwright + Axe specs, 25-case eval:full (0 crashes, 0% unsupported Confirmed, 87.67% missing recall), and n = 9 live website evaluations complete.`

10. Pages 18–19 (Section 14 Challenges + NEW Section 15 Product Roadmap + Section 16 Sources):
    - Keep Challenges 1–5 intact, and add Challenge 6:
      `6. Model Quota Exhaustion, Probe-Claim Mismatch & WCAG Accessibility`
      - `Challenge`: Free-tier `openai/gpt-oss-120b` (`10 RPD` cap on initial key) degraded live Vercel to `rules_only`; English `claim.value` vs snake_case `probe.normalized` downgraded `104/129` confirmed slots to `unclear` and kept reply promotion recall at `7.69%`; Axe flagged `label-content-name-mismatch` on `Use A`/`Use B` buttons and `/favicon.ico` returned `404`.
      - `Resolution`: Added `NvidiaLLMClient` fallback (`FallbackLLMClient`) + `hasLLMConfig()` (`client.ts`), added `valueMatchesAgreedProbe()` (`labeler.ts`, `reconcile.ts`) + `PROMPT_VERSION` `1.4.5` (lifting reply promotion recall `7×` to `53.85%` and conflict recall `2×` to `50%`), fixed `Use A`/`Use B` `aria-label` (`0` critical/serious Axe issues), and added `favicon.ico`/`icon.svg`.
    - Insert **Section 15 — Product Roadmap & Future Development Plan** right before Sources:
      - **Near-Term (v0.2):**
        1. Direct brief **PDF / Print Sign-Off export** (`@media print` sheet — directly requested in `n = 9` user feedback).
        2. **Scope Baseline Lock (`v1 Baseline`) & Change-Order Diff** to highlight post-agreement scope creep.
        3. **Stateless `#q=` Tap-to-Answer client link** for mobile A/B/C replies without typing.
        4. **Persistent TipTap manual edits** + slot-aware bidirectional ledger sync.
      - **Medium-Term (v0.3):**
        1. Semantic probe alignment to raise tool `κ` from `0.3986` toward human `0.6180` while preserving `0%` unsupported `Confirmed`.
        2. Expanded non-English / regional-script deterministic classifiers and automated `eval:full` CI regression tracking.
    - Renumber `Sources` to **Section 16** and update AI disclosure line to mention `Groq (openai/gpt-oss-120b) with optional NVIDIA NIM fallback (qwen/qwen4-35b-a3b)`.
```
