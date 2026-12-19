# Features (plan section 9)

## Shipped Core MVP (`v0.1.0`)

| ID  | Feature                                                                                                                   | Status  | Primary Owners          |
| --- | ------------------------------------------------------------------------------------------------------------------------- | ------- | ----------------------- |
| F1  | Paste request (`4000`-char cap), interactive 3D folder example preview, side-by-side original text + span highlighting    | Shipped | nikhil                  |
| F2  | Extract deliverables, features, constraints, dates, responsibilities across `7` `v1` Decision Schemas                     | Shipped | sameer, janardhan, teja |
| F3  | Deterministic `Confirmed` / `Unclear` / `Missing` labels with cited exact spans and rejected-claims audit log             | Shipped | janardhan               |
| F4  | Flag vague terms (`82`-term `v4` lexicon, EN/Hinglish/FR/ES cues) and unsettled decisions                                 | Shipped | janardhan, sameer, teja |
| F5  | Template-composed editable TipTap brief & auto-generated checklist (`"To be confirmed"` placeholders)                     | Shipped | nikhil, janardhan       |
| F6  | Priority Question Compiler (top `5–7`, `Must ask` badges, `Friendly`/`Formal` tones, `<= 6`-word options, one-click copy) | Shipped | sameer, nikhil, teja    |
| F7  | Inline `Builder decision` edits with one-click revert; Markdown, plain-text, and question-message export                  | Shipped | nikhil, janardhan       |

## The Three Committed Improvements (Judged in Rounds 2 & 3)

| #   | Improvement                                         | Measured Proof                                                                                                                                                                                                                                                    | Owners                          |
| --- | --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| I1  | **Divergence Probe with visible spread**            | Reader A (strictest) vs Reader B (broadest) readings + spread `%` shown in Ledger and wired into question choices                                                                                                                                                 | sameer                          |
| I2  | **Grounding Verifier, rejected log & eval harness** | `0%` unsupported `Confirmed`, `87.67%` missing-slot recall, `0` crashes (`25`-case `120b`); `52/52` corpus stress clean                                                                                                                                           | janardhan, teja                 |
| I3  | **Client-reply reconciliation**                     | Reply quotes promote items (`From reply`) & surface contradictions without overwriting `Builder decision`; Option C `valueMatchesAgreedProbe` lifted promotion recall `7×` (`7.69% → 53.85%`) and conflict recall `2×` (`25% → 50%`, `0` hallucinations on `20b`) | janardhan, sameer, nikhil, teja |

## Additional Round 3 Shipped Enhancements

- **Glacier Mint 3-Tab Workspace:** `Review | Client questions | Client reply` navigation with filterable ledger accordion, dismiss/restore questions, and responsive mobile layout (`375x812`).
- **Multi-Provider Resilience & Distributed Rate Limiting:** Automatic `Groq → NVIDIA NIM` fallback (`FallbackLLMClient`), `Upstash Redis REST` rate-limit support (`20 req/min` with in-memory fallback), and deterministic `rules_only` offline mode.
- **Accessibility & QA Verification:** WCAG 2.0/2.1 AA verified via `@axe-core/playwright` (`0` critical/serious violations), Lighthouse `100` Accessibility & `100` SEO, `/favicon.ico` + `/icon.svg`.

## Queued Product Roadmap (`v0.2` / `v0.3` — Not Shipped in `v0.1.0`)

- **Near-Term (`v0.2`):** Direct `@media print` / PDF brief export (requested in live `n = 9` Google Form feedback), `v1` Scope Baseline lock & Change-Order diff, stateless `#q=` Tap-to-Answer mobile client link, and persistent TipTap manual prose edits + bidirectional ledger sync.
- **Medium-Term (`v0.3`):** Semantic probe alignment to raise tool `κ` from `0.3986` toward human `0.6180`, expanded regional-script classifiers, and live-mode CI regression tracking.
