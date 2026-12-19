# Evaluation (plan section 12)

> Detailed benchmark methodology, confusion matrices, raw JSON reports, and browser/user logs live in [docs/dev/test-notes/](./dev/test-notes/README.md).

## Evaluation Matrix (`v0.1.0` Measured Results)

| Metric                                           | Target                        | Measured Result                                                                                        | Scope / Reference                                                                                                                               |
| ------------------------------------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Unsupported Confirmed rate**                   | `0%`                          | **`0%`** (`0` unsupported)                                                                             | `25` gold cases (`rules_only` & `120b`), `52` corpus requests, `10` reply fixtures ([eval-benchmarks.md](./dev/test-notes/eval-benchmarks.md))  |
| **Missing-slot recall**                          | `>= 85%`                      | **`87.67%` (`0.8767`)**                                                                                | `25` gold cases (`openai/gpt-oss-120b`, `p50: 14.0s`)                                                                                           |
| **Cohen's `κ` (tool vs. gold / human baseline)** | Close to human `κ`            | Human `κ: 0.6180` (`74.69%`) · Tool `κ: 0.3986`                                                        | `30` paired human annotations; `25`-case `120b` pre-Option C eval (up from Round 2 `0.3279`)                                                    |
| **Reply reconciliation (`eval:reconcile:full`)** | Verified promotion & conflict | **`53.85%` promotion recall (`87.5%` prec) · `50%` conflict recall (`80%` prec) · `0` hallucinations** | `10` reply fixtures (`001..010`, post-Option C `gpt-oss-20b`; up from `7.69%` / `25%` pre-fix)                                                  |
| **Question usefulness (`n = 9` live form)**      | `>= 70%` "would send"         | **`77.8%` (`7/9`) "As is"** + `22.2%` "With edits" (`100%` usable, `0` "Wouldn't use")                 | Live Google Form ([user-feedback.md](./dev/test-notes/user-feedback.md)); formal `5`-session `P4.1` lab logs `[AWAITING INPUT]`                 |
| **Performance & Accessibility**                  | `< 2 min`, WCAG AA            | **Cold LCP `345 ms`, CLS `0.00` · Lighthouse `100` A11y / `100` SEO · `0` severe Axe issues**          | Production Chrome DevTools + `@axe-core/playwright` ([browser-and-a11y-tests.md](./dev/test-notes/browser-and-a11y-tests.md)); live E2E `49.0s` |
| **Robustness**                                   | No crash                      | **`0` crashes**                                                                                        | `25` gold cases (EN/FR/ES/Hinglish/Devanagari/injection/empty/`4,000`-char) + `52` corpus + `10` reply fixtures                                 |

## Running Evaluations Locally

- `npm run eval` runs `25` gold cases in `rules_only` CI mode (warns if `.env.local` exists locally without `GROQ_API_KEY` loaded).
- `npm run eval:full -- --report` loads `.env.local` and reports missing-slot recall, Cohen's `κ`, classifier accuracy, confusion matrix, and latency percentiles.
- `npm run eval:reconcile:full` benchmarks all `10` client-reply fixtures (`001..010`).
- Crash errors log only safe metadata (error name, status, code) — never request text or secrets. Report only directly observed numbers.
