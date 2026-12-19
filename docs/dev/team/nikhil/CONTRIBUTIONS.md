# Nikhil Sk — Frontend & UX Lead (Glacier Mint Workspace, TipTap Editor & E2E)

- **Role:** Frontend & UX Lead — Editorial UI Architecture, Interactive Highlighting, TipTap Provenance & Playwright E2E
- **Owned Paths:** `src/app/page.tsx`, `src/app/layout.tsx`, `src/app/globals.css`, `src/components/`, `src/lib/client/`, `e2e/`, `public/`, `playwright.config.ts`
- **Session Logs:** [progress/nikhil.md](../../progress/nikhil.md) · **Handoff:** [handoff/nikhil.md](../../handoff/nikhil.md)

## Key Technical Contributions

1. **Glacier Mint Editorial Homepage & Interactive 3D Preview (`src/app/`, `src/components/RequestInput.tsx`)**
   - Designed and built the Glacier Mint three-tab editorial workspace (`Review` · `Client questions` · `Client reply`) with self-hosted `Manrope` and `DM Serif Display` typography ([layout.tsx](../../../../src/app/layout.tsx), [globals.css](../../../../src/app/globals.css)).
   - Built an interactive CSS 3D folder artwork with hover tilt and click-to-open **Example Brief** preview directly from the landing fold, alongside the `4,000`-char request input form, project-type override selector, and `D-7` privacy disclosure notice ([RequestInput.tsx](../../../../src/components/RequestInput.tsx)).

2. **PII-Safe Client API Wrapper & Opt-In Draft Storage (`src/lib/client/`)**
   - Built `analyzeRequest()` and `reconcileRequest()` in [api.ts](../../../../src/lib/client/api.ts) to call `maskPII()` in the browser before network transmission and restore original names/emails/phones/URLs + character offsets on return.
   - Built `draft-storage.ts` (`localStorage` persistence strictly behind user opt-in and `try/catch` guards) and `clipboard.ts` (`formatQuestionsMessage()` for `friendly`/`formal` tones + safe copy helpers).

3. **Original Request Highlighter & Filterable Decision Ledger (`HighlightedRequest.tsx`, `LedgerPane.tsx`, `highlights.ts`)**
   - Built `buildHighlightSegments()` ([highlights.ts](../../../../src/lib/client/highlights.ts)) splitting original text cleanly across overlapping confirmed evidence and vague-wording spans without dropping or duplicating characters.
   - Built [HighlightedRequest.tsx](../../../../src/components/HighlightedRequest.tsx) with hover/keyboard-focus synchronization and screen-reader labels, plus [LedgerPane.tsx](../../../../src/components/LedgerPane.tsx) accordion cards featuring color+icon+text status pills, Reader A vs B spread bars, `Use A` / `Use B` quick picks, inline `Builder decision` edits/reverts (`ledger-state.ts`), status filter pills, and collapsible rejected-claims audit log.

4. **TipTap Brief Editor, Client Questions & Reply Reconciliation Tabs (`BriefEditorPane.tsx`, `ClientQuestionsPane.tsx`, `ReplyReconcilePane.tsx`)**
   - Built stacked-paper TipTap/ProseMirror brief editing ([BriefEditorPane.tsx](../../../../src/components/BriefEditorPane.tsx)) with custom `ProvenanceMark` attributes ([tiptap-provenance.ts](../../../../src/lib/client/tiptap-provenance.ts)), manual-edit freeze banner (`Reset from ledger`), and Markdown/plain-text copy menu.
   - Built dedicated [ClientQuestionsPane.tsx](../../../../src/components/ClientQuestionsPane.tsx) (`Friendly` / `Formal` toggle, question dismiss/restore, `Must ask` badges, one-click message copy) and [ReplyReconcilePane.tsx](../../../../src/components/ReplyReconcilePane.tsx) (reply paste flow, `From reply` badges, conflict resolution cards) plus loading skeletons, error retry, and `rules_only` banner.

5. **Playwright E2E Suite & Accessibility (`e2e/brief-flow.spec.ts`)**
   - Authored end-to-end Playwright flows covering `paste → PII mask → ledger → Builder edit/revert → Markdown/question copy → reply reconciliation → error retry → rules_only fallback → 375x812 mobile stacking`, skip link, Escape-to-cancel keyboard containment, and WCAG AA contrast ([brief-flow.spec.ts](../../../../e2e/brief-flow.spec.ts)).
