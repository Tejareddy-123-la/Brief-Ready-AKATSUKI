# BriefReady

**Turn vague client project requests into evidence-backed briefs — without silent assumptions.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-brief--ready--akatsuki.vercel.app-0f172a?style=flat-square)](https://brief-ready-akatsuki.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)
[![Node >= 22](https://img.shields.io/badge/Node-%3E%3D22-334155?style=flat-square)](./package.json)

BriefReady never asks an AI _"what does the client want?"_. Instead, it separates **reading** from **deciding**: an LLM points at exact spans and proposes two faithful interpretations (strictest vs. broadest), while deterministic code verifies every quote, computes interpretation spread, assembles a template-only brief, and prioritizes short multiple-choice questions for the client.

> **Live App:** https://brief-ready-akatsuki.vercel.app

---

## Why BriefReady?

Freelancers, small agencies, and student teams routinely receive short, ambiguous requests such as `"Build a modern website quickly"`. Standard AI brief generators silently invent page counts, tech stacks, and timelines, turning guesses into text that looks like settled fact.

BriefReady prevents silent assumptions through three core mechanisms:

1. **Decision Schemas (7 Project Types)** — Versioned JSON schemas (`website`, `landing_page`, `ecommerce`, `mobile_app`, `branding`, `content`, `other`) define required decision slots, criticality weights, dependency links (`blocks`), `friendly`/`formal` question phrasing, and concise (`<= 6`-word) tap-ready options for closed choices.
2. **Grounding Verifier ("No quote, no Confirmed")** — Every extracted claim must map to an exact substring of the source text, contain no vague wording from the `82`-term `v4` lexicon, and match an agreed Probe reading before code labels it `Confirmed`. Ungrounded claims are rejected and logged.
3. **Divergence Probe (Reader A vs. Reader B)** — Measures ambiguity instead of guessing. Reader A captures the narrowest faithful scope and Reader B captures the widest faithful scope; when they diverge, the slot stays `Unclear` with visible A/B spread that directly drives question ranking and answer choices.

---

## Key Features

- **Glacier Mint Tabbed Workspace (`Review` · `Client questions` · `Client reply`)**
  - **Interactive 3D Folder Preview:** Homepage preview opens an interactive example brief before pasting a request.
  - **Original Request:** Live green (`Confirmed`) and amber (`Unclear` / vague) span highlighting synchronized on hover and keyboard focus.
  - **Decision Ledger:** Slot-by-slot status (`✓ Confirmed`, `? Unclear`, `! Missing`, `✎ Builder decision`), exact cited quotes, Reader A/B readings with spread %, inline **Builder decision** edits with one-click revert, status filtering, and collapsible rejected-claims audit log.
  - **Draft Brief (TipTap):** Editable ProseMirror brief with per-slot provenance marks, template-enforced `"To be confirmed"` placeholders for unsettled fields, automatic delivery checklist, and Markdown / plain-text export.
- **Prioritized Client Questions** — Scores open slots by `criticality × spread × (1 + blocking)`, merges related slots via `mergeGroup`, caps at the top `5–7` questions (`Must ask` / `Optional`), toggles `Friendly` vs. `Formal` tone, supports dismiss/restore, and copies ready-to-send messages.
- **Client-Reply Reconciliation** — Paste a client's follow-up reply to verify new answers (`From reply · Confirmed` with reply quote provenance) and surface contradictions as explicit Conflicts without silently overwriting `Confirmed` or `Builder decision` items.
- **Multi-Provider Resilience, Privacy & Accessibility**
  - Emails, URLs (`http`/`https`/`wa.me/`), phone numbers, and heuristic greeting/sign-off names are masked in the browser (`[NAME_1]`, `[EMAIL_1]`, `[REPLY_EMAIL_1]`, etc.) before leaving the client and restored locally (`src/lib/privacy/mask.ts`).
  - Zero server-side storage or logging of request/reply text; optional opt-in `localStorage` draft persistence stays on the user's device.
  - Multi-provider LLM client (`Groq` primary with automatic `NVIDIA NIM` fallback on `429`/outage when `NVIDIA_API_KEY` is configured), route-namespaced per-IP rate limiting (`20 req/min`, optional Upstash Redis REST with in-memory fallback), `32 KiB` body cap, strict Zod validation, automatic `rules_only` fallback, and WCAG 2.0/2.1 AA compliance (`0` serious/critical Axe violations).

---

## Architecture

```text
Browser (Next.js Client)
  ├─ maskPII() ──► [NAME_1], [EMAIL_1], [PHONE_1], [REPLY_EMAIL_1] (stays in browser)
  └─ POST /api/analyze | POST /api/reconcile
         │
         ▼
Stateless Next.js API Routes (per-IP 20/min rate limit, 32 KiB cap, Zod input validation)
  ├─ Deterministic NLP: classifyProject(), findVagueTerms() (v4 82-term lexicon)
  ├─ LLM Stages (Promise.allSettled):
  │    ├─ extractClaims() / extractReplyClaims()  ──┐  Groq (openai/gpt-oss-120b)
  │    └─ runProbe() (Reader A vs. Reader B)       ──┼─► + optional NVIDIA NIM fallback
  ├─ Grounding & Labelling: verifyQuote() (UTF-16 spans), labelSlots(), reconcile()
  └─ Compile Questions: compileQuestions() (top 5–7 prioritized, friendly/formal)
         │
         ▼
Browser Unmask + Render
  └─ unmaskResponse() / unmaskReconcileResponse() ─► Ledger + TipTap Brief + Questions
```

**Stack:** Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · TipTap · Zod · `chrono-node` · Groq SDK (`openai/gpt-oss-120b`) + NVIDIA NIM fallback (`qwen/qwen4-35b-a3b`) · Vitest · Playwright · `@axe-core/playwright`

For detailed technical specifications, see:

- [Architecture Overview](./docs/ARCHITECTURE.md)
- [System Design & Failure Modes](./docs/SYSTEM_DESIGN.md)
- [Analysis Pipeline & Labelling Flowchart](./docs/PIPELINE.md)
- [Data Flow & State Transitions](./docs/DATA_FLOW.md)
- [Shared Contracts](./docs/CONTRACTS.md) · [Design Decisions](./docs/DECISIONS.md)
- [Full Test Notes & Benchmark Logs](./docs/dev/test-notes/README.md)

---

## Measured Evaluation & QA Report

Measured across our `25`-case gold benchmark (`data/eval/gold/`), `10` reply reconciliation fixtures (`data/eval/replies/`), `52`-request corpus stress suite (`data/corpus/`), `30`-request human annotation study, Playwright + `@axe-core/playwright`, and production Chrome DevTools audits:

| Benchmark / Gate                                 | Measured Result                                                            | Scope & Notes                                                                                                                       |
| ------------------------------------------------ | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Unsupported Confirmed rate (full LLM)**        | **`0%` (`0` unsupported)**                                                 | `npm run eval:full` (`25` gold cases, `0` crashes on `openai/gpt-oss-120b`)                                                         |
| **Missing-slot recall (full LLM)**               | **`87.67%` (`0.8767`)**                                                    | `25` gold cases (`openai/gpt-oss-120b`, exceeds `>= 85%` target; `p50: 14.0s`)                                                      |
| **Tool vs. gold Cohen's κ (full LLM)**           | **`0.3986`**                                                               | `25` gold cases (`openai/gpt-oss-120b`, up from Round 2 `0.3279`; `104/129` confirmed slots conservatively fell back to `unclear`)  |
| **Reply reconciliation (`eval:reconcile:full`)** | **`53.85%` promotion recall · `50%` conflict recall · `0` hallucinations** | `10` reply fixtures (`001..010`, post-Option C `gpt-oss-20b`; up from `7.69%` promotion & `25%` conflict pre-fix)                   |
| **52-request corpus stress suite**               | **`52/52` pass (`0` crashes, `0` unsupported Confirmed)**                  | [corpus-smoke.test.ts](./src/server/pipeline/corpus-smoke.test.ts) (`~1.0–2.1s`)                                                    |
| **Automated test & build suite**                 | **`38` Vitest files (`214` tests) + `2` Playwright + Axe + `next build`**  | `npm run check`, `npm run boundaries`, `npm run e2e` (`0` critical/serious WCAG 2.1 AA issues)                                      |
| **Live full-stack E2E (`RUN_LIVE_E2E=1`)**       | **Pass (`49.0s` on `120b`)**                                               | Section 8 worked example + PII/injection + reply conflict + `400`/`413` ([live-smoke.spec.ts](./e2e/live-smoke.spec.ts))            |
| **Production performance & Lighthouse**          | **`LCP 345ms`, `CLS 0.00` · A11y `100` · SEO `100`**                       | Chrome DevTools trace + Lighthouse on `npm run start` (`/favicon.ico` `404` fixed post-audit)                                       |
| **Human–human annotation agreement**             | **`74.69%` (`298/399`), `κ = 0.6180`**                                     | `30` corpus requests independently labeled across `7` schemas                                                                       |
| **Primary research (P2.4)**                      | **`13/13` positive interviews · `25` survey (`80%` median vague)**         | [p2.4-summary.md](./docs/dev/research/p2.4-summary.md) & [p2.4-survey-responses.csv](./docs/dev/research/p2.4-survey-responses.csv) |
| **Live user feedback (`n = 9`)**                 | **`77.8%` send questions "As is" (`100%` usable) · `100%` saves time**     | [user-feedback.md](./docs/dev/test-notes/user-feedback.md) (`88.9%` 10s clarity, `4/5` median ease & accuracy; `1` PDF request)     |

See [docs/dev/test-notes/README.md](./docs/dev/test-notes/README.md) for the full confusion matrix, per-case breakdown, and Chrome DevTools audit logs.

### Current Scope & Limitations

- **Export & editor sync:** The Draft Brief exports as **Markdown** and **plain text** (browser Print/PDF export, `v1` Scope Baseline diff, and `#q=` Tap-to-Answer client links are queued on the roadmap). Typing manual edits inside the TipTap editor pauses automatic ledger sync until `Reset from ledger` is clicked, and manual TipTap prose edits are not persisted across reloads by the opt-in `localStorage` draft toggle.
- **Conservative `κ` & language coverage:** Ambiguous or slightly differently phrased Extractor vs. Probe outputs intentionally fall back to `Unclear` (`κ = 0.3986` vs. human `0.6180`), protecting the `0%` unsupported-Confirmed invariant. Classifier (`classifier.ts`) covers English plus French, Spanish, and Hinglish cues; the `82`-term `v4` lexicon covers English, Hinglish, French, and Spanish phrasing.
- **Fallback & privacy boundaries:** When all configured LLM providers fail or hit rate limits, `/api/analyze` falls back to deterministic `rules_only` mode. Client-side PII masking handles emails, URLs, and phones deterministically, while person names rely on greeting/sign-off heuristics rather than full NER (`D-7`).
- **Rate limiting & user feedback:** The `20 req/min` per-IP limit uses optional Upstash Redis REST (`UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN`) with in-memory fallback. `9` live-site Google Form evaluations are recorded in [user-feedback.md](./docs/dev/test-notes/user-feedback.md) (where `2/9` respondents rated ease `1/5` and `1` requested PDF export), while the `5` structured facilitator `P4.1` lab logs remain `[AWAITING INPUT]`.

---

## Quick Start

### Prerequisites

- **Node.js** `>= 22` and `npm`
- Optional: a [Groq](https://console.groq.com/) API key (`GROQ_API_KEY`) and/or [NVIDIA NIM](https://build.nvidia.com/) API key (`NVIDIA_API_KEY`) for full LLM analysis (without a key, the app runs safely in deterministic `rules_only` mode)

### Run Locally

```bash
git clone https://github.com/Tejareddy-123-la/Brief-Ready-AKATSUKI.git
cd Brief-Ready-AKATSUKI
npm ci
cp .env.example .env.local   # Optional: set GROQ_API_KEY (and optional NVIDIA_API_KEY)
npm run dev
```

Open http://localhost:3000 in your browser.

### Available Scripts

| Script                                           | Purpose                                                                                             |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| `npm run dev`                                    | Start local Next.js development server                                                              |
| `npm run build`                                  | Build production Next.js bundle                                                                     |
| `npm run check`                                  | Run `typecheck`, `vitest run`, `prettier --check`, and `next build`                                 |
| `npm run eval`                                   | Run `25`-case evaluation harness (`rules_only` without API key)                                     |
| `npm run eval:full`                              | Run `25`-case evaluation harness loading `.env.local` (supports `--report`, `--only`, `--delay-ms`) |
| `npm run eval:reconcile` / `eval:reconcile:full` | Run `10`-fixture reply reconciliation benchmark                                                     |
| `npm run e2e`                                    | Run Playwright + `@axe-core/playwright` E2E suite (`RUN_LIVE_E2E=1` for unmocked live flow)         |
| `npm run boundaries`                             | Verify ownership boundaries in `ownership.json`                                                     |

---

## Repository Structure

```text
.
├── src/
│   ├── app/              # Next.js App Router pages, favicon/icon, and stateless API routes (/api/analyze, /api/reconcile)
│   ├── components/       # Three-tab workspace UI (HighlightedRequest, LedgerPane, BriefEditorPane, ClientQuestionsPane, ReplyReconcilePane)
│   ├── contracts/        # Shared Zod schemas, types, and sample fixture
│   ├── lib/
│   │   ├── client/       # API client, TipTap provenance, draft storage, highlights, ledger state
│   │   └── privacy/      # Browser-side PII masking/unmasking and offset round-tripping
│   ├── server/
│   │   ├── llm/          # Groq + NVIDIA NIM structured-output clients, fallback wrapper, prompts, extractors, Probe
│   │   ├── pipeline/     # Segmenter, vague/entity rules, classifier, Verifier, labeler, reconcile, rate-limit
│   │   └── questions/    # Priority question compiler
│   └── shared/           # Template brief composer, state transitions, schema/lexicon loaders
├── data/                 # 7 decision schemas, 82-term v4 lexicon, 52 anonymized requests, annotations, 25 gold & 10 reply cases
├── eval/                 # Evaluation metrics (unsupported Confirmed, recall, κ, --report) and analyze/reconcile runners
├── e2e/                  # Playwright + @axe-core/playwright mocked and live E2E specs
├── docs/                 # Product architecture, pipeline, contracts, decisions, and plan PDF
│   └── dev/              # Team workflow, handoffs, progress logs, research, reports, and test-notes/
├── scripts/              # Repo boundary, sync, and progress board utilities
├── CONTRIBUTING.md       # Contribution guidelines
├── CODE_OF_CONDUCT.md    # Contributor Covenant v2.1
├── SECURITY.md           # Privacy model & vulnerability reporting policy
└── LICENSE               # MIT License
```

---

## Contributing, Security & License

- **Contributing:** See [CONTRIBUTING.md](./CONTRIBUTING.md) and our [Code of Conduct](./CODE_OF_CONDUCT.md).
- **Security & Privacy:** See [SECURITY.md](./SECURITY.md) for browser PII masking guarantees and vulnerability reporting.
- **Team & Build Archive:** Internal engineering workflows, task lists, handoffs, research notes, and test notes are archived under [docs/dev/](./docs/dev/README.md).
- **License:** Released under the [MIT License](./LICENSE).

### AI & Runtime Disclosure

- **Runtime model:** Groq-hosted LLM (`openai/gpt-oss-120b` default, configurable via `GROQ_MODEL`) with optional NVIDIA NIM fallback (`qwen/qwen4-35b-a3b`) behind strict `json_schema` output validation and deterministic code verification.
- **Libraries:** Next.js, React, TypeScript, Tailwind CSS, TipTap (ProseMirror), Zod, `chrono-node`, `groq-sdk`, Vitest, Playwright, and `@axe-core/playwright` (see [package.json](./package.json)).
- **Development assistance:** Built by Team AKATSUKI (`Janardhan S`, `Sameer S`, `Nikhil Sk`, `Teja L A`) with AI coding assistance (Google Antigravity; initial plan formatting and scaffold generation assisted by Claude).
