# Evaluation & Benchmark Logs (`eval/` + `corpus`)

## 1. Round 2 vs. Round 3 Gold Benchmark (`data/eval/gold/`)

| Run                              | Cases        | Model / Provider                                | Crashes | Unsupported Confirmed | Missing Recall          | Cohen's `κ`        | Notes                                                                     |
| -------------------------------- | ------------ | ----------------------------------------------- | ------- | --------------------- | ----------------------- | ------------------ | ------------------------------------------------------------------------- |
| Round 2 Baseline (`20` cases)    | `001..020`   | Groq `openai/gpt-oss-120b` (`v1.2.1`)           | `0`     | **`0%`**              | `86.4%` (`0.864`)       | `0.3279`           | First full-mode baseline                                                  |
| Round 3 CI (`rules_only`)        | `001..025`   | Deterministic only                              | `0`     | **`0%`**              | `100%` (`1.0`)          | `0`                | Adds Hinglish, Spanish, Devanagari (`021..025`)                           |
| Round 3 Pre-Fix (`20b`)          | `001..025`   | Groq `openai/gpt-oss-20b` (`v1.4.1`)            | `0`     | **`0%`**              | `69.18%` (`0.6918`)     | `0.2993`           | `821.8s` with `--delay-ms 15000`                                          |
| **Round 3 (`120b`, `--report`)** | `001..025`   | Groq `openai/gpt-oss-120b` (`GROQ_API_KEY_2`)   | **`0`** | **`0%`**              | **`87.67%` (`0.8767`)** | **`0.3986`**       | Exceeds `>= 85%` missing recall; `p50: 14.0s`, `p95: 21.4s`, `max: 24.1s` |
| NVIDIA NIM Check (`001`, `021`)  | `001`, `021` | `qwen/qwen4-35b-a3b` (`enable_thinking: false`) | `0`     | **`0%`**              | `0.2857` / `0.6667`     | `0.137` / `0.2632` | Requires `60s` timeout & `enable_thinking: false`; used as fallback only  |

### Confusion Matrix (`25` Cases, `openai/gpt-oss-120b`)

| Gold \ Predicted        | `confirmed` | `unclear` | `missing` |
| ----------------------- | ----------- | --------- | --------- |
| **`confirmed`** (`129`) | `16`        | `104`     | `9`       |
| **`unclear`** (`67`)    | `2`         | `55`      | `10`      |
| **`missing`** (`146`)   | `0`         | `18`      | `128`     |

- **Classifier accuracy:** `21 / 25` (`84%`). Misclassifications: `003` (`website -> other`), `005` (`landing_page -> branding`), `008` (`ecommerce -> mobile_app`), `020` (`other -> branding`).
- **Root cause of `κ = 0.3986` (`104/129` confirmed → unclear):** `extractClaims` emitted natural English (`"Website design and development"`) while `runProbe` emitted snake_case (`"website"`), failing `claimMatchesProbe` even when Reader A and Reader B agreed (`purpose: 21`, `deliverable: 15`, `features: 13`, `content_owner: 9`, `deadline: 8`). Fixed in Option C (`9e42998`: `valueMatchesAgreedProbe` + `PROMPT_VERSION` `"1.4.5"`).

---

## 2. Client-Reply Reconciliation Benchmark (`data/eval/replies/001..010.json`)

| Run                                       | Cases | Crashes | Hallucinated Promotions | Promotion Recall      | Promotion Precision | Conflict Recall   | Conflict Precision |
| ----------------------------------------- | ----- | ------- | ----------------------- | --------------------- | ------------------- | ----------------- | ------------------ |
| `rules_only` (`eval:reconcile`)           | `10`  | `0`     | `0`                     | `0%`                  | `100%`              | `0%`              | `100%`             |
| Pre-Fix (`120b`, `v1.4.3`)                | `10`  | `0`     | `0`                     | `7.69%` (`1/13`)      | `50%`               | `25%` (`2/8`)     | `100%`             |
| **Post-Fix (`20b`, `9e42998`, `v1.4.5`)** | `10`  | **`0`** | **`0`**                 | **`53.85%` (`7/13`)** | **`87.5%`**         | **`50%` (`4/8`)** | **`80%`**          |

- **Post-fix per-fixture highlights:** `001` (`visual_style`), `008` (`revisions` promoted + `integrations` & `deadline` conflicts), `009` Hinglish (`3/4` promoted), and `010` Spanish (`integrations` & `revisions` promoted + `payments` conflict) all succeeded cleanly. Remaining misses (`003`, `004`, `005`) are implicit scope pivots in real GitHub/PPH threads.

---

## 3. Deterministic Corpus Stress & Automated Unit Suite

- **52-Request Corpus Stress ([corpus-smoke.test.ts](file:///d:/Brief-Ready/src/server/pipeline/corpus-smoke.test.ts)):** Processed all `52` anonymized requests (`001..052.json`) through `maskPII` → `classifyProject` → `findVagueTerms` → `labelSlots` (`rules_only`) → `compileQuestions` → `composeBrief` → `unmaskResponse` in `~1.0s–2.1s` with `0` crashes, `0` unsupported `Confirmed`, and `<= 7` questions per request.
- **Full `npm run check` (`task-656`):** `tsc --noEmit`, `vitest run` (`38` test files / `214` tests), `prettier --check`, and `next build` all passed cleanly.
