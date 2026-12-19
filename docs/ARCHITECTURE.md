# Architecture (plan section 10, Figure 8)

## Layers

```text
Browser — Next.js / React (client)
  PII masker (maskPII / REPLY_ namespacing) -> API client -> unmaskResponse
  3-tab Glacier Mint workspace: Review | Client questions | Client reply
  Interactive 3D folder example preview · TipTap Brief Editor · composeBrief · ledger transitions
  Opt-in localStorage drafts (device only)

Stateless API routes (/api/analyze & /api/reconcile)
  Per-IP rate limiter (Upstash Redis REST / in-memory Map fallback · 20 req/min)
  Rule layer (82-term v4 vague lexicon) -> multilingual project classifier -> Decision Schema
  -> Promise.allSettled([LLM extractor, Divergence probe]) -> Grounding verifier (UTF-16 spans)
  -> Labeler / reconciler (valueMatchesAgreedProbe) -> Question compiler -> Template brief composer

Hosted LLM API + Fallback
  Groq SDK (openai/gpt-oss-120b, reasoning_effort="low", strict json_schema)
  + automatic NVIDIA NIM fallback (qwen/qwen4-35b-a3b, enable_thinking: false)
  + deterministic rules_only offline fallback
```

> Note: `segment()` (`src/server/pipeline/segmenter.ts`) and `parseEntities()` (`chrono-node`, `src/server/pipeline/rules.ts`) are retained as unit-tested standalone modules and are not invoked inside `/api/analyze`.

## Folder map

| Path                                          | Contents                                                         | Owner     |
| --------------------------------------------- | ---------------------------------------------------------------- | --------- |
| `src/contracts`                               | Zod schemas, types, sample fixture                               | janardhan |
| `src/shared`                                  | Stage 8 template composer, state transitions, data loaders       | janardhan |
| `src/server/pipeline`                         | Vague rules, classifier, verifier, labeler, reconcile, RL        | janardhan |
| `src/server/llm`                              | Groq + NVIDIA NIM clients, prompts, extractors, probe            | sameer    |
| `src/server/questions`                        | Stage 7 priority question compiler                               | sameer    |
| `src/lib/privacy`                             | Browser PII masking (`REPLY_` prefix support) & unmasking        | janardhan |
| `src/app/api`                                 | Stateless `/api/analyze` and `/api/reconcile` API routes         | janardhan |
| `src/app`, `src/components`, `src/lib/client` | Glacier Mint tabbed UI, TipTap editor, interactive 3D hero       | nikhil    |
| `data`                                        | 7 v1 schemas, 82-term v4 lexicon, 52 requests, gold & reply sets | teja      |
| `eval`                                        | Analyze & reconcile eval runners, `--report`, metrics/kappa      | janardhan |
| `e2e`                                         | Playwright + `@axe-core/playwright` mocked & live E2E specs      | nikhil    |

## Stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS v4 · TipTap (ProseMirror) · Zod · `chrono-node` · Groq SDK (`openai/gpt-oss-120b`) + NVIDIA NIM (`qwen/qwen4-35b-a3b`) fallback · optional Upstash Redis REST · Vitest · Playwright · `@axe-core/playwright` · Vercel · GitHub Actions. No user accounts or server-side database.

## Dependency direction

`UI -> contracts, shared, lib`. `Routes -> server, shared, contracts`. `server/*` never imports UI. Nothing in the browser imports `server/*`. Enforced mechanically by `npm run boundaries` ([ownership.json](../ownership.json)).
