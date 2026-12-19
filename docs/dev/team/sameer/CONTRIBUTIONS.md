# Sameer S — AI Pipeline Lead (Extraction, Divergence Probe & Question Compiler)

- **Role:** AI Pipeline Lead — Structured LLM Integration, Divergence Probe & Question Prioritization
- **Owned Paths:** `src/server/llm/`, `src/server/questions/`
- **Session Logs:** [progress/sameer.md](../../progress/sameer.md) · **Handoff:** [handoff/sameer.md](../../handoff/sameer.md)

## Key Technical Contributions

1. **Structured-Output Groq LLM Client (`src/server/llm/client.ts`)**
   - Implemented `GroqLLMClient` enforcing `response_format: { type: "json_schema", strict: true }` via `toGroqStrictSchema()`, Zod runtime parsing of every model response, timeout `AbortController`, exponential backoff retries, and `getLLMClient()` singleton caching ([client.ts](../../../../src/server/llm/client.ts)).

2. **Prompt Engineering & Injection Defence (`src/server/llm/prompts.ts`)**
   - Authored versioned prompts (`buildExtractClaimsPrompt`, `buildProbePrompt`, `buildReplyClaimsPrompt`) wrapping untrusted user text inside `<client_request>...</client_request>` XML delimiters (`wrapRequestData()`), preventing pasted prompt-injection instructions from overriding schema rules ([prompts.ts](../../../../src/server/llm/prompts.ts)).
   - Added bilingual/code-mixed verbatim quote rules (`v1.4.0`), numbered tap-reply extraction support (`v1.4.1`), and canonical `value` normalization guidance.

3. **Quote-Anchored Extractors (`extractor.ts`, `reply-extractor.ts`)**
   - Implemented `extractClaims(text, schema)` to extract `{ slot, value, quote, start, end }` candidates strictly matching Decision Schema slot IDs ([extractor.ts](../../../../src/server/llm/extractor.ts)).
   - Implemented `extractReplyClaims(reply, schema, items)` focused on unresolved (`unclear`/`missing`) or potentially conflicting settled slots using `reply`-only verbatim quotes ([reply-extractor.ts](../../../../src/server/llm/reply-extractor.ts)).

4. **Divergence Probe & Spread Calibration (`src/server/llm/probe.ts`)**
   - Built `runProbe(text, schema)` generating independent **Reader A** (strictest/smallest faithful scope) and **Reader B** (broadest faithful scope) interpretations per slot with `effort` (`1–5`) and supporting `quote` ([probe.ts](../../../../src/server/llm/probe.ts)).
   - Implemented `computeSpread(a, b)` (`D-2`), `canonicalizeNormalized()` post-processing, and unit tests covering Hinglish and French phrasing (`extractor.test.ts`, `probe.test.ts`, `reply-extractor.test.ts`).

5. **Priority Question Compiler (`src/server/questions/compiler.ts`)**
   - Implemented `compileQuestions(items, schema)` ranking unresolved (`unclear` + `missing`) slots by `criticality × spread × (1 + blocking)` (`D-5`), deduplicating via `mergeGroup`, capping at `5–7` prioritized questions (`mustAsk` tags), preserving `friendly` vs `formal` tone pairs, and surfacing Reader A / Reader B readings as tap-ready options ([compiler.ts](../../../../src/server/questions/compiler.ts)).
