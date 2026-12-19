# Janardhan S — Team Leader, Backend, Grounding Verifier & Reliability

- **Role:** Team Lead, Backend Architecture, Deterministic Verification, Browser Privacy, Evaluation Harness & Release Engineering
- **Owned Paths:** `src/contracts/`, `src/shared/`, `src/server/pipeline/`, `src/lib/privacy/`, `src/app/api/`, `eval/`, `scripts/`, `.github/`, `.githooks/`, root project/governance configs, and architecture docs
- **Session Logs:** [progress/janardhan.md](../../progress/janardhan.md) · **Handoff:** [handoff/janardhan.md](../../handoff/janardhan.md)

## Key Technical Contributions

1. **Shared Contracts & Template Composer (`src/contracts/`, `src/shared/`)**
   - Defined strict Zod schemas (`AnalyzeRequest`, `AnalyzeResponse`, `ReconcileRequest`, `ReconcileResponse`, `LedgerItem`, `RawClaim`, `ProbeSlot`, `MAX_INPUT_CHARS = 4000`) enforced across API boundaries and LLM outputs ([src/contracts/index.ts](../../../../src/contracts/index.ts)).
   - Implemented deterministic template brief generation (`composeBrief()`), checklist generation, `"To be confirmed"` unresolved placeholders, `Builder decision` transitions (`userEdit` / `revert`), and Markdown/plain-text formatters ([src/shared/](../../../../src/shared/)).

2. **Zero-Hallucination Grounding Verifier & Labeler (`src/server/pipeline/`)**
   - Built `verifyQuote()` with whitespace/case normalization, whole-word boundaries, UTF-16 surrogate-pair offset safety after emojis, and `D-1` exact-span offset recovery ([verifier.ts](../../../../src/server/pipeline/verifier.ts)).
   - Built `labelSlots()` implementing Figure 5 (`Confirmed` requires verified non-vague quote + normalized Reader A/B agreement via `valueMatchesAgreedProbe()` and canonical currency/shorthand normalization `normalizeValue()`; any ambiguity falls back safely to `Unclear` or `Missing`) ([labeler.ts](../../../../src/server/pipeline/labeler.ts)).
   - Built `classifyProject()` (English + French, Spanish, Hinglish cues), `findVagueTerms()` (`82`-term `v4` lexicon matcher) & `parseEntities()` (`chrono-node`), and `segment()` (`rules.ts`, `segmenter.ts`, `classifier.ts`).

3. **Client-Reply Reconciliation (`reconcile.ts`, `/api/reconcile`)**
   - Implemented `reconcile()` verifying reply claims against `reply` text (`source = "reply"`), promoting settled answers with `From reply` provenance, flagging contradictions as explicit `Conflict` items even when reply wording is vague, preserving `user_set` Builder decisions, and gating ambiguous promotions with `valueMatchesAgreedProbe()` ([reconcile.ts](../../../../src/server/pipeline/reconcile.ts)).

4. **Stateless API Routes, Multi-Provider Failover & Rate Limiting (`src/app/api/`, `src/server/pipeline/rate-limit.ts`, `src/server/llm/client.ts`)**
   - Orchestrated `POST /api/analyze` and `POST /api/reconcile` with `Promise.allSettled([extractClaims, runProbe])` (`runExtractAndProbe()`), `32 KiB` body cap, `hasLLMConfig()` gating, and automatic `rules_only` fallback.
   - Added `NvidiaLLMClient` (`qwen/qwen4-35b-a3b`, `chat_template_kwargs: { enable_thinking: false }`, `60s` timeout) + `FallbackLLMClient` (automatic Groq → NVIDIA failover on quota/outage) and `reasoning_effort: "low"` + `25s` timeout fixes for `openai/gpt-oss-120b`.
   - Built `checkRateLimit()` & `checkRateLimitAsync()` (`20 req/min` per IP, route-namespaced, spoof-hardened `getClientIp()`, optional Upstash Redis REST with SHA-256 hashed keys and silent in-memory fallback).

5. **Browser Privacy Masking (`src/lib/privacy/mask.ts`)**
   - Implemented `maskPII()` and `unmaskResponse()` / `unmaskReconcileResponse()` handling emails, URLs/`wa.me/`, international/WhatsApp/bidi phone numbers, Unicode greeting/sign-off names (`D-7`), collision-free `REPLY_` namespacing, `restoreDraftPiiMap()`, and exact offset recalculation ([mask.ts](../../../../src/lib/privacy/mask.ts)).

6. **Evaluation Harness, Primary Field Research & QA Engineering (`eval/`, `scripts/`, `docs/dev/test-notes/`)**
   - Built `eval/metrics.ts`, `eval/run.ts` (`--report` confusion matrix & `p50`/`p95` latencies, `429 Retry-After` backoff, `--delay-ms`, `--only`), `eval/reconcile-run.ts`, `corpus-smoke.test.ts` (`52/52` corpus stress), `robustness.test.ts`, `security.test.ts`, and `e2e/live-smoke.spec.ts`.
   - Completed P2.2 second-annotator labels (`data/annotations/janardhan/`), recorded P2.4 interviews & survey data, fixed `Use A`/`Use B` WCAG 2.5.3 `aria-label` & favicon assets, deployed to Vercel, and managed PR integrations & repo governance.
