# System design

## API

| Route                 | Request            | Response            | Errors                                                             |
| --------------------- | ------------------ | ------------------- | ------------------------------------------------------------------ |
| `POST /api/analyze`   | `AnalyzeRequest`   | `AnalyzeResponse`   | `400` invalid, `413` too large, `429` rate limit, `500` safe error |
| `POST /api/reconcile` | `ReconcileRequest` | `ReconcileResponse` | same                                                               |

Error body: `{ "error": string }`. Never echo request or reply text in errors or logs.

## Modes

- `full`: LLM enabled (`hasLLMConfig()` true) and `extractClaims` succeeded (if `runProbe` fails, extracted claims survive and missing probe data marks them `unclear`).
- `rules_only`: no LLM keys set, or primary + fallback LLM providers failed/timed out. Vague terms, Missing slots, and template questions still work with nothing `Confirmed`.
- `fixture`: internal contract fixture mode used by UI sample previews (`bakery.json`).

## Limits and failure

- Input cap: `4000` characters (`MAX_INPUT_CHARS`); HTTP request body cap: `32 KiB` (`MAX_BODY_BYTES`).
- Rate limit per IP (`20 req/min`), namespaced per route (`analyze`, `reconcile`), preferring `x-real-ip` and rightmost non-private `x-forwarded-for`. Uses Upstash Redis REST (`UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN`, SHA-256 hashed keys, `1.5s` timeout) via `checkRateLimitAsync()`, falling back silently to the in-memory `Map` when unset or unreachable.
- Multi-provider LLM resilience: `FallbackLLMClient` wraps primary `GroqLLMClient` (`openai/gpt-oss-120b`, `reasoning_effort: "low"`, `25s` timeout, `4096` max tokens) with automatic `NvidiaLLMClient` fallback (`qwen/qwen4-35b-a3b`, `enable_thinking: false`, `60s` timeout) when both `GROQ_API_KEY` and `NVIDIA_API_KEY` are present; degrades to `rules_only` on total failure.
- Extraction and probe run in parallel via `Promise.allSettled` (`runExtractAndProbe`): a `runProbe` failure keeps `extractClaims` output as `unclear`, while an `extractClaims` failure falls back to `rules_only`.
- Groq structured outputs do not stream, so the UI shows loading state (`docs/DECISIONS.md` D-4).

## Security and privacy (plan section 11)

- Emails, phones (international/spaced/bidi/WhatsApp), URLs (`http`/`https`/`wa.me/`), and greeting/sign-off names are masked in the browser (`REPLY_` namespaced on follow-up replies) and restored locally on return.
- API keys stay exclusively in server environment variables (`GROQ_API_KEY`, `NVIDIA_API_KEY`, `UPSTASH_REDIS_REST_*`).
- Every model response is validated with Zod strict schemas and grounded against verbatim spans before labeling.
- Prompt injection: untrusted request/reply text is wrapped inside `<client_request>` delimiters (`wrapRequestData()`); labels come from deterministic code, never the model.
- Zero server storage or logging of request text. Drafts remain opt-in `localStorage` on the user's device.

## Accessibility

Text, icon, and color status pills, skip link, Escape-to-cancel focus management, WCAG 2.0/2.1 AA contrast and accessible button names (`Use A` / `Use B` WCAG 2.5.3 compliant, `0` critical/serious `@axe-core/playwright` violations), screen-reader labels on span highlights, and explicit form `id`/`name` attributes.
