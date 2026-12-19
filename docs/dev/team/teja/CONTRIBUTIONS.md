# Teja L A — Research & Product Lead (Schemas, Corpus, Lexicon & Validation)

- **Role:** Research & Product Lead — Domain Decision Schemas, Request Corpus, Lexicon, Annotations & Evaluation Datasets
- **Owned Paths:** `data/schemas/`, `data/lexicon/`, `data/corpus/`, `data/eval/`, `data/validate.test.ts`, `docs/dev/research/`, `docs/dev/user-testing/`, `docs/dev/demo/`, `docs/dev/report/`, `README.md`
- **Session Logs:** [progress/teja.md](../../progress/teja.md) · **Handoff:** [handoff/teja.md](../../handoff/teja.md)

## Key Technical & Research Contributions

1. **7 Version-1 Decision Schemas (`data/schemas/*.json`)**
   - Authored and tuned all `7` domain schemas (`website`, `landing_page`, `ecommerce`, `mobile_app`, `branding`, `content`, `other`) with slot definitions, `criticality` weights (`1–3`), `blocks` dependency links, `mergeGroup` keys, `100%` distinct jargon-free `friendly`/`formal` question wording, and concise (`<= 6`-word / `<= 60`-char) tap-ready answer options ([data/schemas/](../../../../data/schemas/)).

2. **52-Request Anonymized Corpus (`data/corpus/`)**
   - Collected, deduplicated, PII-scrubbed, and structured `52` real client project requests across all `7` categories (`website` `9`, `landing_page` `8`, `ecommerce` `8`, `mobile_app` `8`, `branding` `7`, `content` `7`, `other` `5`, including French wording) with research documentation in [docs/dev/research/README.md](../../research/README.md).

3. **v4 Multilingual Vague-Terms Lexicon (`data/lexicon/vague-terms.json`)**
   - Expanded the deterministic vague-term lexicon from real corpus phrases, interviews, survey responses, and multilingual edge cases to **82 terms (`version: 4`)** covering English, Hinglish, French, and Spanish scope/budget/time minimizers while guarding against flagging concrete units.

4. **Gold Evaluation & Reply Reconciliation Datasets (`data/eval/`, `data/validate.test.ts`)**
   - Built **25 `GoldCase` benchmark fixtures** (`001..025`: `15` real corpus requests + `10` adversarial/edge cases including empty-ish, `4,000`-char, French, prompt-injection, already-complete, Hinglish, Spanish, and Devanagari Hindi+English requests) ([data/eval/gold/](../../../../data/eval/gold/)).
   - Curated **10 client-reply reconciliation fixtures** (`001..010` covering PPH/GitHub/Reddit real threads, CRM scope creep, Hinglish tap-to-answer replies, and Spanish conflicts) ([data/eval/replies/](../../../../data/eval/replies/)) plus integrity checks in [data/validate.test.ts](../../../../data/validate.test.ts).

5. **Primary Research, Agreement Study & Product Reporting (`docs/dev/research/`, `docs/dev/report/`, `docs/dev/demo/`)**
   - Co-labeled `30` corpus requests (`399` slot pairs) in [data/annotations/teja/](../../../../data/annotations/teja/) establishing human–human agreement of **`74.69%` (`κ = 0.6180`, only `1/399` `confirmed↔missing`)**.
   - Designed P2.4 interview/survey guides (`13` interviews, `25` survey responses), authored `P4.1` usability session scaffolds (`docs/dev/user-testing/`), authored the 3-minute live demo script ([docs/dev/demo/README.md](../../demo/README.md)), and maintained Round 2/3 evaluation reports ([docs/dev/report/README.md](../../report/README.md)).
