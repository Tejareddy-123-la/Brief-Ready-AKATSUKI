# BriefReady Test Notes & Verification Archive

All measured automated, LLM-benchmark, browser, accessibility, performance, and primary research verification logs for BriefReady (`integration/round3-phase3`, commit `351cdc1`).

> Every figure below is directly observed from executed runs. Unrun human sessions or inaccessible external forms remain marked `[AWAITING INPUT]`.

## Contents

- [eval-benchmarks.md](./eval-benchmarks.md) — `25`-case gold benchmark (`rules_only` + Groq `120b` + `20b` + NVIDIA), `10`-fixture reply reconciliation benchmarks (pre-fix vs. post-fix), and `52`-corpus stress results.
- [browser-and-a11y-tests.md](./browser-and-a11y-tests.md) — Chrome DevTools MCP (`lighthouse_audit`, `performance_start_trace`, 3-cycle stability), Playwright + `@axe-core/playwright` WCAG 2.1 AA runs, and live Vercel smoke test.
- [user-feedback.md](./user-feedback.md) — `9`-respondent live website Google Form usability survey (`77.8%` send "As is", `100%` time-saving, median `4/5` ease & accuracy).
- [eval-full-120b-report.json](./eval-full-120b-report.json) — Raw PII-free JSON report from the `25`-case `openai/gpt-oss-120b` run (`--report`).
- [eval-reconcile-postfix.json](./eval-reconcile-postfix.json) — Raw PII-free JSON report from the post-fix `10`-fixture reply reconciliation run (`eval:reconcile:full`).

## Master Verification Scorecard

| Gate / Test Suite                      | Scope                                                                                        | Measured Result                                                                                                                                           | Status                        |
| -------------------------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| `npm run boundaries`                   | Ownership enforcement (`ownership.json`)                                                     | Pass (`0` violations)                                                                                                                                     | **PASS**                      |
| `npm run check`                        | `tsc --noEmit`, `vitest run`, `prettier --check`, `next build`                               | `38` files / `214` unit & integration tests, clean build                                                                                                  | **PASS**                      |
| `52`-request corpus stress             | `data/corpus/001..052.json` (`maskPII` → `labelSlots` → `compileQuestions` → `composeBrief`) | `52/52` clean (`1.26s`), `0` crashes, `0` unsupported `Confirmed`                                                                                         | **PASS**                      |
| `npm run eval` (`rules_only`)          | `25` gold cases (`001..025`, incl. Hinglish/Spanish/Devanagari)                              | `0` crashes, `0%` unsupported `Confirmed`, `missingRecall: 1`                                                                                             | **PASS**                      |
| `npm run eval:full -- --report`        | `25` gold cases (`openai/gpt-oss-120b`, `GROQ_API_KEY_2`)                                    | `0` crashes, **`0%` unsupported `Confirmed`**, **`87.67%` missingRecall**, **`κ = 0.3986`**, `p50: 14.0s`                                                 | **PASS (κ gap noted)**        |
| `npm run eval:reconcile:full`          | `10` reply fixtures (`001..010`, post-fix `gpt-oss-20b`)                                     | `0` crashes, `0` hallucinations, **`53.85%` promotionRecall** (up from `7.69%`), **`50%` conflictRecall** (up from `25%`)                                 | **IMPROVED**                  |
| `npm run e2e` (`@axe-core/playwright`) | Mocked E2E + WCAG 2.0/2.1 AA across all tabs & mobile `375x812`                              | `2/2` passed, **`0` critical & `0` serious** Axe violations                                                                                               | **PASS**                      |
| `RUN_LIVE_E2E=1 npm run e2e`           | Unmocked full-stack flow (`GROQ_API_KEY_2` `120b`)                                           | Passed (`49.0s`): Section 8 worked example + PII/injection + reconcile + `400`/`413`                                                                      | **PASS (`120b`)**             |
| Production Chrome DevTools Audit       | `npm run start` (`http://localhost:3000`): LCP, CLS, Lighthouse                              | Landing `LCP 345ms`, `CLS 0.00`; A11y **100**, SEO **100**, Best Practices **96 → fixed `/favicon.ico`**, `0` form-ID issues                              | **PASS**                      |
| Live Vercel Smoke Test                 | `https://brief-ready-akatsuki.vercel.app/` in Chrome                                         | PII masking, Builder edit/revert, questions, mobile `375x812` work; returned `rules_only` (stale `GROQ_API_KEY`) & `/favicon.ico` `404` (fixed on branch) | **NEEDS DEPLOY + ENV UPDATE** |
| Google Form Feedback                   | `https://forms.gle/kxPc3ELKj4AGA7kc7` (`n = 9`)                                              | `88.9%` 10s clarity, **`77.8%` questions "As is"** (`100%` usable), **`100%` saves time**, `4/5` median ease & accuracy                                   | **VERIFIED**                  |
