# BriefReady

**Turn vague client project requests into evidence-backed briefs — without silent assumptions.**

[![Live App](https://img.shields.io/badge/Live%20App-brief--ready--akatsuki.vercel.app-0f172a?style=flat-square)](https://brief-ready-akatsuki.vercel.app/)
[![Product PDF](<https://img.shields.io/badge/Submission%20PDF-Updated%20Plan%20(22p)-1e3a8a?style=flat-square>)](./docs/Final%20Updated%20plan%20PDF%20for%20BriefReady%20-%20Round%203.pdf)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)
[![Node >= 22](https://img.shields.io/badge/Node-%3E%3D22-334155?style=flat-square)](./package.json)

BriefReady never asks an AI _"what does the client want?"_. Instead, it separates **reading** from **deciding**: an LLM points at exact spans and proposes two faithful interpretations (strictest vs. broadest), while deterministic code verifies every quote, computes interpretation spread, assembles a template-only brief, and prioritizes short multiple-choice questions for the client.

> **Live App:** https://brief-ready-akatsuki.vercel.app/ · **Final Product Report (PDF):** [Final Updated plan PDF for BriefReady - Round 3.pdf](./docs/Final%20Updated%20plan%20PDF%20for%20BriefReady%20-%20Round%203.pdf) · **3-Minute Demo Script:** [docs/dev/demo/README.md](./docs/dev/demo/README.md)

---

## Judge & Reviewer Quick Map

| Area                              | Summary                                                                                                                                                     | Deep-Dive Links                                                                                                                                                                                                                                              |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Submission Report (PDF)**       | 22-page technical specification, evaluation evidence, user research, Round 3 updates, and product roadmap                                                   | [Final Updated plan PDF for BriefReady - Round 3.pdf](./docs/Final%20Updated%20plan%20PDF%20for%20BriefReady%20-%20Round%203.pdf)                                                                                                                            |
| **Architecture & Pipeline**       | Stateless Next.js routes, browser PII masking, deterministic verifier, `Promise.allSettled` LLM stages, Groq + NVIDIA NIM fallback                          | [ARCHITECTURE.md](./docs/ARCHITECTURE.md) · [PIPELINE.md](./docs/PIPELINE.md) · [SYSTEM_DESIGN.md](./docs/SYSTEM_DESIGN.md) · [DATA_FLOW.md](./docs/DATA_FLOW.md)                                                                                            |
| **Contracts & Decisions**         | Strict Zod API/LLM schemas and recorded engineering trade-offs (`D-1`–`D-8`)                                                                                | [CONTRACTS.md](./docs/CONTRACTS.md) · [DECISIONS.md](./docs/DECISIONS.md) · [FEATURES.md](./docs/FEATURES.md)                                                                                                                                                |
| **Test & Benchmark Evidence**     | `0%` unsupported `Confirmed`, `87.67%` missing recall, `52/52` corpus stress, WCAG 2.1 AA (`0` serious/critical Axe issues), `LCP 345ms`, `n = 9` live form | [Test Notes Index](./docs/dev/test-notes/README.md) · [Eval Benchmarks](./docs/dev/test-notes/eval-benchmarks.md) · [Browser & A11y](./docs/dev/test-notes/browser-and-a11y-tests.md)                                                                        |
| **User Research & Live Feedback** | `52`-request corpus, `30`-request two-annotator study (`κ = 0.6180`), `13` interviews, `25` P2.4 surveys, `n = 9` live site evaluations                     | [Research Summary](./docs/dev/research/README.md) · [P2.4 Findings](./docs/dev/research/p2.4-summary.md) · [Live Form (n=9)](./docs/dev/test-notes/user-feedback.md)                                                                                         |
| **Team AKATSUKI Contributions**   | Role ownership (`npm run boundaries`) and per-member verified code/dataset contributions                                                                    | [Team Overview](./docs/dev/team/README.md) · [Janardhan](./docs/dev/team/janardhan/CONTRIBUTIONS.md) · [Sameer](./docs/dev/team/sameer/CONTRIBUTIONS.md) · [Nikhil](./docs/dev/team/nikhil/CONTRIBUTIONS.md) · [Teja](./docs/dev/team/teja/CONTRIBUTIONS.md) |

---

## Why BriefReady?

Freelancers, small agencies, and student teams routinely receive short, ambiguous requests such as `"Build a modern website quickly"`. Standard AI brief generators silently invent page counts, tech stacks, and timelines — turning guesses into text that looks like settled fact. Across our `25` P2.4 practitioner survey responses, teams reported **50%–100% of requests arrive vague (median 80%)**, causing **12 to ~40 hours of unpaid rework (median 20)** in `9` numeric interview reports.

BriefReady eliminates silent assumptions with three deterministic mechanisms:

1. **Decision Schemas (`7` Project Types)** — Versioned JSON schemas ([`data/schemas/`](./data/schemas/)) cover `website`, `landing_page`, `ecommerce`, `mobile_app`, `branding`, `content`, and `other`, defining slot `criticality` (`1–3`), dependency `blocks`, `mergeGroup`, distinct `friendly`/`formal` prompts, and concise (`<= 6`-word / `<= 60`-char) tap-ready options.
2. **Grounding Verifier ("No quote, no Confirmed")** — Every extracted claim must map to a UTF-16 exact substring in the original text ([verifier.ts](./src/server/pipeline/verifier.ts)), contain zero vague terms from the `82`-term `v4` lexicon ([vague-terms.json](./data/lexicon/vague-terms.json)), and agree with the Divergence Probe (`valueMatchesAgreedProbe()`, [labeler.ts](./src/server/pipeline/labeler.ts)). Ungrounded claims are rejected and logged.
3. **Divergence Probe (Reader A vs. Reader B)** — Simulates the builder/client expectation gap: **Reader A** extracts the strictest faithful reading and **Reader B** extracts the broadest faithful reading ([probe.ts](./src/server/llm/probe.ts)). When readings drift (`1 week vs 4 weeks`), the slot stays `Unclear` with visible spread `%` driving question priority and answer choices.

---

## Complete Feature Set & The Three Improvements

### Core Shipped Features (`v0.1.0`)

- **Glacier Mint Tabbed Workspace (`Review` · `Client questions` · `Client reply`)** — Self-hosted typography (`Manrope` + `DM Serif Display`), responsive mobile layout (`375x812`), and interactive CSS **3D Folder Example Brief** preview on the homepage ([src/components/](./src/components/)).
- **Original Request Highlighter** — Live green (`Confirmed`) and amber (`Unclear` / vague) span highlights synchronized on hover and keyboard focus without dropping overlapping spans ([HighlightedRequest.tsx](./src/components/HighlightedRequest.tsx)).
- **Decision Ledger** — Filterable accordion showing status via **icon + text + color** (`✓ Confirmed`, `? Unclear`, `! Missing`, `✎ Builder decision`), cited quotes, Reader A/B spread bars with WCAG 2.5.3 `Use A` / `Use B` quick picks, inline `Builder decision` edits with one-click revert, and a collapsible **Rejected ungrounded claims** audit log ([LedgerPane.tsx](./src/components/LedgerPane.tsx)).
- **Template Brief Editor (TipTap)** — ProseMirror brief composed deterministically (`composeBrief()`) with per-slot provenance marks, `"To be confirmed"` unresolved fields, an auto-generated delivery checklist, and Markdown / plain-text export ([BriefEditorPane.tsx](./src/components/BriefEditorPane.tsx), [src/shared/](./src/shared/)).
- **Prioritized Client Questions** — Scores open slots by `criticality × spread × (1 + blocking)` (`D-5`), merges related slots, caps at `5–7` questions (`Must ask` / `Optional`), toggles `Friendly` vs. `Formal` tone, allows dismiss/restore, and copies client-ready messages ([compiler.ts](./src/server/questions/compiler.ts), [ClientQuestionsPane.tsx](./src/components/ClientQuestionsPane.tsx)).
- **Privacy, Resilience & Accessibility** — Browser PII masking (`maskPII()` for emails, URLs/`wa.me/`, international/WhatsApp phones, greeting/sign-off names, plus `REPLY_` namespacing; [mask.ts](./src/lib/privacy/mask.ts)), opt-in `localStorage` drafts, stateless `32 KiB`-capped routes, route-namespaced `20 req/min` rate limiting (Upstash Redis REST + in-memory fallback; [rate-limit.ts](./src/server/pipeline/rate-limit.ts)), automatic `Groq → NVIDIA NIM` failover ([client.ts](./src/server/llm/client.ts)), deterministic `rules_only` offline fallback, and strict WCAG 2.0/2.1 AA compliance (`0` severe Axe violations).

### The Three Committed Improvements (Judged Across Rounds 2 & 3)

| #     | Improvement                                 | What Was Built & Measured Proof                                                                                                                                                                                                                                                                                                                                |
| ----- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | **Divergence Probe with Visible Spread**    | `runProbe()` + `computeSpread()` surface Reader A vs. Reader B readings and `%` spread directly in ledger cards, `Use A`/`Use B` picks, and multiple-choice client question options.                                                                                                                                                                           |
| **2** | **Grounding Verifier & 25-Case Eval**       | Exact-span verifier + rejected-claims audit log + CI eval harness. Measured on `25` gold cases (`120b`): **`0%` unsupported `Confirmed`**, **`87.67%` missing-slot recall**, **`0` crashes**, `52/52` corpus stress pass.                                                                                                                                      |
| **3** | **Client-Reply Reconciliation (`Round 3`)** | `POST /api/reconcile` verifies follow-up reply spans (`From reply · Confirmed`), flags contradictions as Conflicts, and preserves `Builder decision` items. Option C (`valueMatchesAgreedProbe` + prompt `v1.4.5`) lifted promotion recall `7×` (**`7.69% → 53.85%`**) and conflict recall `2×` (**`25% → 50%`**) with **`0` hallucinations** (`gpt-oss-20b`). |

---

## Architecture

```text
Browser (Next.js Client)
  ├─ Interactive 3D Example Preview & 3-Tab Workspace (Review | Client questions | Client reply)
  ├─ maskPII() ──► [NAME_1], [EMAIL_1], [PHONE_1], [URL_1], [REPLY_EMAIL_1] (never leaves browser unmasked)
  └─ POST /api/analyze  |  POST /api/reconcile
         │
         ▼
Stateless Next.js API Routes (20 req/min rate limit via Upstash Redis REST / Map · 32 KiB body cap · Zod validation)
  ├─ Deterministic NLP: findVagueTerms() (v4 82-term lexicon) + classifyProject() (EN/FR/ES/Hinglish cues)
  ├─ LLM Stages (Promise.allSettled):
  │    ├─ extractClaims() / extractReplyClaims()  ──┐  Groq SDK (openai/gpt-oss-120b, reasoning_effort="low")
  │    └─ runProbe() (Reader A vs. Reader B)       ──┼─► + automatic NVIDIA NIM fallback (qwen/qwen4-35b-a3b)
  ├─ Grounding & Labelling: verifyQuote() (UTF-16 spans), labelSlots() / reconcile() (valueMatchesAgreedProbe)
  └─ Compiler & Composer: compileQuestions() (top 5–7) + composeBrief() ("To be confirmed" template)
         │
         ▼
Browser Unmask + Render
  └─ unmaskResponse() / unmaskReconcileResponse() ─► Ledger + TipTap Brief + Prioritized Questions
```

**Tech Stack:** Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · TipTap (ProseMirror) · Zod · `chrono-node` · Groq SDK (`openai/gpt-oss-120b`) + NVIDIA NIM (`qwen/qwen4-35b-a3b`) · Upstash Redis REST (optional) · Vitest · Playwright · `@axe-core/playwright` · Vercel · GitHub Actions CI

---

## Measured Evaluation & QA Report

All figures below come directly from executed test suites, eval reports, browser traces, and recorded user surveys (see [docs/dev/test-notes/README.md](./docs/dev/test-notes/README.md)):

| Benchmark / Gate                                   | Measured Result                                                            | Scope & Raw Logs                                                                                                                                                            |
| -------------------------------------------------- | -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Unsupported Confirmed rate (full LLM)**          | **`0%` (`0` unsupported)**                                                 | `npm run eval:full -- --report` (`25` gold cases `001..025`, `openai/gpt-oss-120b`, `0` crashes) ([raw JSON](./docs/dev/test-notes/eval-full-120b-report.json))             |
| **Missing-slot recall (full LLM)**                 | **`87.67%` (`0.8767`)**                                                    | `25` gold cases (`openai/gpt-oss-120b`, exceeds `>= 85%` target; `p50: 14.0s`, `p95: 21.4s`)                                                                                |
| **Tool vs. gold Cohen's `κ` (`pre-Option C`)**     | **`0.3986`** _(human baseline: `0.6180`)_                                  | `25` gold cases (`120b`, up from Round 2 `0.3279`; `104/129` confirmed slots conservatively fell back to `unclear` before Option C)                                         |
| **Reply reconciliation (`eval:reconcile:full`)**   | **`53.85%` promotion recall · `50%` conflict recall · `0` hallucinations** | `10` reply fixtures (`001..010`, post-Option C `gpt-oss-20b`; `87.5%` promotion / `80%` conflict precision) ([raw JSON](./docs/dev/test-notes/eval-reconcile-postfix.json)) |
| **52-request corpus stress suite**                 | **`52/52` pass (`0` crashes, `0` unsupported `Confirmed`)**                | [corpus-smoke.test.ts](./src/server/pipeline/corpus-smoke.test.ts) (`~1.0–2.1s`)                                                                                            |
| **Automated test & build suite (`npm run check`)** | **`38` Vitest files (`214` tests) + `tsc` + `prettier` + `next build`**    | Zero errors across unit, API, pipeline, contract, security, and robustness suites                                                                                           |
| **Playwright + `@axe-core/playwright` E2E**        | **`2/2` mocked + `1/1` live (`49.0s` on `120b`) · `0` severe Axe issues**  | Covers Landing, Review, Questions, Reply, mobile `375x812`, PII masking & prompt injection ([e2e/](./e2e/))                                                                 |
| **Chrome DevTools & Lighthouse (`npm run start`)** | **Cold `LCP 345ms`, `CLS 0.00` · A11y `100` · SEO `100`**                  | Production audit ([browser-and-a11y-tests.md](./docs/dev/test-notes/browser-and-a11y-tests.md)); `/favicon.ico` `404` resolved                                              |
| **Human–human annotation agreement (P2.2)**        | **`74.69%` (`298/399`), `κ = 0.6180`**                                     | `30` requests independently labeled across `7` schemas ([docs/dev/research/README.md](./docs/dev/research/README.md))                                                       |
| **Primary practitioner research (P2.4)**           | **`13/13` positive interviews · `25` surveys (`80%` median vague)**        | [p2.4-summary.md](./docs/dev/research/p2.4-summary.md) · [p2.4-survey-responses.csv](./docs/dev/research/p2.4-survey-responses.csv)                                         |
| **Live website feedback (`n = 9` Google Form)**    | **`77.8%` send questions "As is" (`100%` usable) · `100%` saves time**     | `88.9%` 10s clarity, `4/5` median ease & accuracy, `1` request for PDF download ([user-feedback.md](./docs/dev/test-notes/user-feedback.md))                                |

### Current Limitations & Roadmap (`v0.2` / `v0.3`)

- **Queued `v0.2` / `v0.3` features (not shipped in `v0.1.0`):** Direct brief **PDF / Print Sign-Off export** (`@media print` sheet — requested in `n = 9` feedback), **`v1` Scope Baseline lock & Change-Order diff**, stateless **`#q=` Tap-to-Answer** mobile link, persistent TipTap manual edits across reloads (manual edits currently pause auto-sync until `Reset from ledger`), and semantic probe alignment to close `κ` toward `0.6180`.
- **Fallback & language boundaries:** If Groq hits daily quota or network limits and no `NVIDIA_API_KEY` is configured, `/api/analyze` degrades safely to `rules_only` (detecting vague terms, missing slots, and template questions with nothing `Confirmed`). Browser name masking uses greeting/sign-off heuristics rather than full NER (`D-7`). `9` live Google Form evaluations are complete while the `5` formal facilitator think-aloud lab logs ([user-testing/](./docs/dev/user-testing/README.md)) remain `[AWAITING INPUT]`.

---

## Clone & Run Locally (Quick Start)

BriefReady runs out of the box with **zero database** and **zero required API keys** (using deterministic `rules_only` mode when no LLM key is set, or **full LLM mode** with a free Groq / NVIDIA NIM key).

### 1. Prerequisites

- **Node.js `>= 22`** (`node -v`) and **npm** (`npm -v`)
- **Git**
- Optional (for `full` LLM analysis): a [Groq API key](https://console.groq.com/) (`GROQ_API_KEY`) and/or [NVIDIA NIM API key](https://build.nvidia.com/) (`NVIDIA_API_KEY`)

### 2. Clone, Install & Start

**macOS / Linux (bash / zsh):**

```bash
git clone https://github.com/Tejareddy-123-la/Brief-Ready-AKATSUKI.git
cd Brief-Ready-AKATSUKI
npm ci
cp .env.example .env.local   # Optional: add GROQ_API_KEY (and/or NVIDIA_API_KEY) inside .env.local
npm run dev
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/Tejareddy-123-la/Brief-Ready-AKATSUKI.git
cd Brief-Ready-AKATSUKI
npm ci
Copy-Item .env.example .env.local   # Optional: add GROQ_API_KEY (and/or NVIDIA_API_KEY) inside .env.local
npm run dev
```

Open **http://localhost:3000** in your browser. Click the **3D folder** for the interactive example brief, or paste any client message (for example, `"Build a modern website quickly"`) and click **Analyze request**.

### 3. Optional Environment Variables (`.env.local`)

| Variable                                              | Default               | Purpose                                                                                              |
| ----------------------------------------------------- | --------------------- | ---------------------------------------------------------------------------------------------------- |
| `GROQ_API_KEY`                                        | _(unset)_             | Enables `full` LLM extraction & Divergence Probe (omit to run cleanly in `rules_only` mode)          |
| `GROQ_MODEL`                                          | `openai/gpt-oss-120b` | Override Groq model (e.g. `openai/gpt-oss-20b` for higher free-tier RPM/RPD limits)                  |
| `NVIDIA_API_KEY`                                      | _(unset)_             | Automatic failover if Groq errors/`429`s (or set `LLM_PROVIDER=nvidia` to use NVIDIA as primary)     |
| `NVIDIA_MODEL`                                        | `qwen/qwen4-35b-a3b`  | NVIDIA NIM model (`enable_thinking: false` configured automatically)                                 |
| `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` | _(unset)_             | Optional shared rate limiting across serverless instances (falls back to in-memory `Map` when unset) |

### 4. Verify & Run Benchmarks Yourself

```bash
npm run check                  # Typecheck + 38 Vitest files (214 tests) + Prettier check + Next.js build
npm run boundaries             # Enforce ownership boundaries from ownership.json
npm run eval                   # 25-case benchmark in deterministic rules_only mode (no key needed)
npm run eval:full -- --report  # 25-case full LLM benchmark using .env.local (metrics + confusion matrix)
npm run eval:reconcile         # 10-fixture client-reply benchmark (use eval:reconcile:full with .env.local)
npx playwright install chromium && npm run e2e   # Run mocked + strict WCAG 2.1 AA Axe E2E tests
```

---

## Repository Structure

```text
.
├── src/
│   ├── app/              # Next.js App Router pages, favicon/icon, and stateless API routes (/api/analyze, /api/reconcile)
│   ├── components/       # Glacier Mint tabbed workspace UI + interactive 3D hero folder preview
│   ├── contracts/        # Shared Zod schemas, types, and sample fixture (src/contracts/index.ts)
│   ├── lib/
│   │   ├── client/       # PII-safe API client, TipTap provenance, draft storage, highlights, ledger state
│   │   └── privacy/      # Browser-side PII masking/unmasking (maskPII, REPLY_ namespacing) & offset round-tripping
│   ├── server/
│   │   ├── llm/          # Groq + NVIDIA NIM structured clients, FallbackLLMClient, delimited prompts, extractors, Probe
│   │   ├── pipeline/     # Vague/entity rules, classifier, Verifier, labeler, reconcile, rate-limit, corpus stress
│   │   └── questions/    # Priority question compiler (criticality * spread * (1 + blocking))
│   └── shared/           # Template brief composer, ledger state transitions, schema/lexicon loaders
├── data/                 # 7 v1 schemas, 82-term v4 lexicon, 52 corpus requests, 30 paired annotations, 25 gold & 10 reply cases
├── eval/                 # Evaluation metrics (unsupported Confirmed, recall, κ, --report) and analyze/reconcile runners
├── e2e/                  # Playwright + @axe-core/playwright mocked and live full-stack E2E specs
├── docs/                 # Final Plan PDF, architecture, pipeline, contracts, decisions & evaluation docs
│   └── dev/
│       ├── team/         # Team AKATSUKI ownership matrix & individual member CONTRIBUTION sheets
│       ├── test-notes/   # Master QA scorecard, raw JSON eval reports, DevTools/Axe & n=9 live user feedback
│       ├── research/     # Corpus notes, P2.2 annotation agreement (κ = 0.6180), P2.4 interviews & surveys
│       ├── user-testing/ # P4.1 think-aloud session protocol and scaffolds
│       ├── demo/         # 3-minute live demo script
│       └── report/       # Round evaluation summary
├── scripts/              # Ownership boundary guard, progress board generator & git hook setup
├── CONTRIBUTING.md       # Contribution guidelines
├── CODE_OF_CONDUCT.md    # Contributor Covenant v2.1
├── SECURITY.md           # Stateless privacy model & vulnerability reporting policy
└── LICENSE               # MIT License
```

---

## Team AKATSUKI

Built by **Team AKATSUKI** (Shree Devi Institute of Technology, Mangaluru — CodeEncoders):

| Member          | Role                                               | Key Modules & Deliverables                                                                                                                   | Contribution Sheet                                                       |
| --------------- | -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Janardhan S** | Team Leader · Backend, Verifier, Privacy & Release | Zod contracts, Grounding Verifier, labeler/reconcile, browser PII masking, rate limiter, eval harness, multi-provider fallback & integration | [janardhan/CONTRIBUTIONS.md](./docs/dev/team/janardhan/CONTRIBUTIONS.md) |
| **Sameer S**    | AI Pipeline Lead                                   | Structured Groq client, delimited prompts, quote-anchored extractors, Divergence Probe, Question Compiler                                    | [sameer/CONTRIBUTIONS.md](./docs/dev/team/sameer/CONTRIBUTIONS.md)       |
| **Nikhil Sk**   | Frontend & UX Lead                                 | Glacier Mint 3-tab UI, interactive 3D folder hero, TipTap brief editor, highlight sync, Playwright E2E                                       | [nikhil/CONTRIBUTIONS.md](./docs/dev/team/nikhil/CONTRIBUTIONS.md)       |
| **Teja L A**    | Research & Product Lead                            | `7` `v1` schemas, `52`-request corpus, `v4` `82`-term lexicon, `25` gold + `10` reply cases, P2.2/P2.4 research, demo/reports                | [teja/CONTRIBUTIONS.md](./docs/dev/team/teja/CONTRIBUTIONS.md)           |

See [CONTRIBUTING.md](./CONTRIBUTING.md), [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md), [SECURITY.md](./SECURITY.md), and the [MIT License](./LICENSE).

### AI & Runtime Disclosure

- **Runtime model:** Groq-hosted LLM (`openai/gpt-oss-120b` default, `reasoning_effort: "low"`, strict `json_schema`) with automatic NVIDIA NIM fallback (`qwen/qwen4-35b-a3b`, `enable_thinking: false`) behind deterministic quote verification.
- **Libraries:** Next.js, React, TypeScript, Tailwind CSS, TipTap, Zod, `chrono-node`, `groq-sdk`, Vitest, Playwright, and `@axe-core/playwright` (see [package.json](./package.json)).
- **Development assistance:** Built with AI coding assistance (Google Antigravity; initial plan formatting and scaffold generation assisted by Claude).
