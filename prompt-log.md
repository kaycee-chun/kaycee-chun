# Prompt Log

## 2026-10-09
- **What I asked:** Requested initial setup for portfolio repository `firstname-lastname` with standard directory skeleton, baseline `AGENTS.md` tailored to my resume, `CLAUDE.md`, `.gitignore`, `RESUME.md`, and first log entry.
- **What you produced:** Generated full repository layout, `.gitignore`, canonical rule pointers, tailored `AGENTS.md`, `RESUME.md`, and initial `prompt-log.md` entry.
- **What was wrong and how it was caught:** N/A (initial repository setup session created directly from specification).

## 2026-11-13

- **What I asked:** Asked Claude to build the FX hedge workbook from my committed spec (GitHub link), with all named ranges, formulas only, a cover page, a Legend/Key tab, all three hedge families, a ±5% sensitivity table with chart, and live validation checks, delivered as a downloadable .xlsx. Told it to ask me questions first if anything in the spec was ambiguous.
- **What you produced:** No workbook yet. Claude could not open the GitHub link, so it asked five questions: which spec was binding, which hedge families, receivable only or payable too, which input values, and which validation checks.
- **What was wrong and how it was caught:** My prompt said "ten named ranges" and a "build contract," but the spec has 11 named inputs and no section by that name. Claude caught it by comparing the prompt with the spec text and asked before building.
##
- **What I asked:** Pasted the full v1.1 spec into the chat and asked whether Claude could read it.
- **What you produced:** Confirmed it could read the spec, repeated the two mismatches (11 names, no build contract section), and proposed six defaults: all names, forward/money market/option plus no hedge, receivable plus the payable variant, spec §2.1 values unchanged, six validation checks, and the nine-tab layout.
- **What was wrong and how it was caught:** N/A (clarification step; the open points were already on the table).
##
- **What I asked:** Approved the six defaults and told Claude to build the workbook.
- **What you produced:** `FX_Hedge_Model_Subsea_Inspection.xlsx` with nine tabs, 50 named ranges, 652 formulas, sensitivity tables and charts for the receivable and the payable variant, and validation checks on the Notes tab. It recalculated with no errors and every check passed.
- **What was wrong and how it was caught:** Two validation checks first failed by $3.38 because the spec's "≈" money-market figure ($9,647,365) uses rounded intermediates and the workbook computes $9,647,361.62. The checks caught it; I applied the spec's own 0.05% tolerance to the "≈" values. Later, the Stage 3 page showed its color contract (green = formulas, gray = outputs), which differs from the workbook's colors. That is not fixed yet.

## Stage 4: Market data + population (2026-11-27)

**LLM:** Claude

**Task given:** Using the Stage 4 instructions, retrieve live market data for the subsea-inspection scenario, populate `model.xlsx` through the named-range inputs, write the market-data memo, and prepare the repo update.

**What Claude did:**
- Searched for EURUSD spot, 1-year US Treasury yield and 12-month Euribor as of 2026-11-27 (tenor changed to 360 days at my request); recorded source and date for each.
- Kept the bank forward (1.1705) and scenario premiums; set strikes at live spot.
- Computed the CIP-implied forward (1.1067) and the gap to the quote ($548,711).
- Edited the workbook XML directly (to keep both charts), recalculated, and verified against an independent Python calculation.
- Found one structural issue (spec section 5.1 regression checks fail by design on live data) and gated them to N/A; regression-tested with the original inputs.
- Drafted `data/2026-11-27-subsea-inspection-market-data-memo.md`.

**What I need to verify myself:** the source pages (re-pull spot and both rates), the rate-choice rationale, and the FX Lab entry (not done by Claude; see memo section 8).

**Not done by Claude:** commit and push to GitHub (no repository access); FX Lab browser entry; requesting a bank requote.

## Stage 5: Validate and Decision Memo (2026-11-27)

**Tool:** Claude (hand-verification support, decision memo drafting, repo polish). 

**Part 1, fresh run (no coaching).** :

> [Compute all hedge outcomes and recommend a strategy] 

Documents attached: spec v1.1 and market-data memo (2026-11-27). Nothing else. No follow-ups. Raw output: appendix of `analysis/2026-11-27-subsea-inspection-validation-analysis.md`.

**Parts 2 to 4, with Claude.** Gave Claude the Stage 5 instructions, the spec, and the market-data memo. Claude recomputed the figures, drafted the hand-verification table, the decision memo and the retrospective draft, and found six document discrepancies (validation analysis, section 4). I checked every figure and decided what to keep.
