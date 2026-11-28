---
type: market-data-memo
title: "Stage 4 Market-Data Memo: EUR 8.6M Receivable Hedge, Subsea Inspection"
scenario: "subsea-inspection"
date: 2026-11-27
llm_used: "Claude"
---

# Stage 4 Market-Data Memo: EUR 8.6M Receivable Hedge, Subsea Inspection

**Created by:** Kaycee Chun
**Date:** 2026-11-27 (all market data retrieved on this date)
**Workbook:** `capabilities/fx-hedging/model.xlsx`, version 1.2
**LLM used:** Claude (data search, workbook population, memo drafting; see `prompt-log.md`)

---

## 1. Summary

Live market data is loaded into the workbook through the named-range input cells, with the tenor set to **360 days (a full ACT/360 year)**. The headline finding is that the bank's indicative forward of **1.1705 is far above the covered-interest-parity (CIP) forward of 1.1067**. The quote embeds a 7.00% premium over today's spot of 1.0939, while the interest-rate gap between the two currencies justifies about 1.17%. On the EUR 8.6M receivable that is a gap of **$548,711**. I did not alter any input to close the gap; the quote is kept as the quote. A requote is needed before Stage 5.

| Output (live inputs, 360 days) | Value |
|---|---|
| No hedge, USD at today's spot | $9,407,540 |
| Forward at the 1.1705 quote | $10,066,300 |
| Money-market hedge | $9,517,589 |
| Put floor, net of premium carried at R_USD | $9,233,092 (1.0736 per EUR) |
| CIP-implied forward | 1.1067 |
| Parity gap, quote minus CIP | 0.0638 per EUR, **$548,711** |

**Tenor change.** The original scenario sheet gave 182 days. For Stage 4 the workbook and the FX Lab check use 360 days, and the interest rates were changed to 12-month rates to match. The bank quote of 1.1705 was given for the 182-day deal, so it is not a like-for-like quote for a 360-day tenor (see section 9).

---

## 2. Input provenance

An auditor should be able to re-pull every number from this table.

| Input | Value | Source | Retrieved | Proxy or computation |
|---|---|---|---|---|
| `S0_in` EURUSD spot | **1.0939** | Yahoo Finance, EURUSD=X historical data, 27 Nov 2026 close (22:29 GMT). https://finance.yahoo.com/quote/EURUSD=X/history/ | 2026-11-27 | None. Cross-checks on the same day: Investing.com close 1.0933; Trading Economics 1.0926 to 1.0937; Yahoo Singapore 1.0942. All within 0.0016 of the value used. |
| `F0_in` forward | **1.1705** (unchanged) | Bank indicative quote from the course scenario (Stage 1 brief, dated 2026-10-30) | 2026-10-30 | Kept as the quote. Not replaced by my own rate. A requote has not been requested yet. |
| `R_USD` | **4.56%** | Federal Reserve Board H.15, 1-year Treasury constant-maturity yield for 2026-11-25. https://www.federalreserve.gov/releases/h15/ | 2026-11-27 | Latest published figure; 26 Nov was a US holiday and 27 Nov had not yet been released. |
| `R_FC` | **3.351%** | 12-month Euribor fixing for 2026-11-25 (EMMI), republished by the Bank of Finland. https://www.suomenpankki.fi/en/statistics/interest-rates-and-exchange-rates/euribor-rates/ | 2026-11-27 | None. Latest fixing available (published with a 24-hour delay). |
| `K_PUT`, `K_CALL` | **1.0939** | Scenario convention (at the money) | 2026-11-27 | Set equal to live spot. |
| `PREM_PUT` | 0.0194 | Course scenario | n/a | **Assumption: scenario-given premium kept**, per Stage 4 guidance. It was quoted when spot was 1.114 and is not re-priced for the new strike or tenor. |
| `PREM_CALL` | 0.0296 | Course scenario | n/a | **Assumption: scenario-given premium kept.** Payable variant only. |
| `FC_AMT` | EUR 8,600,000 | Course scenario | n/a | None |
| `T_DAYS` | **360** | Stage 4 choice (a full ACT/360 year); scenario sheet said 182 | n/a | Changed from 182. Rates were re-selected at the 12-month tenor to match. |

---

## 3. Rate choices and rationale

**`R_USD`: 1-year Treasury constant-maturity yield.** It is a government rate at the 360-day tenor. It replaces the 3.90% Fed-range placeholder, which was an overnight policy rate, not a 1-year rate.

**`R_FC`: 12-month Euribor.** I rejected the ECB deposit facility rate (2.50%) that the placeholder used. It is an overnight rate, while the hedge runs a full year, and the euro curve is upward sloping (3-month 2.81%, 6-month 3.08%, 12-month 3.35%). Euribor is quoted ACT/360, which matches the model's day count. The trade-off is that the USD leg is a sovereign rate and the EUR leg is an interbank rate, so there is a small credit-spread mismatch. I did not find a euro-area government 12-month yield on a free source.

**Does the choice matter for the conclusion? No.** Under every alternative below the CIP forward stays between 1.1060 and 1.1159, and the gap stays between $470k and $554k:

| Alternative | CIP forward | Gap to 1.1705 | Gap, USD |
|---|---|---|---|
| Base case (4.56% / 3.351%) | 1.1067 | 0.0638 | $548,711 |
| EUR at deposit facility rate 2.50% | 1.1159 | 0.0546 | $469,691 |
| EUR at 6-month Euribor 3.077% (tenor mismatch) | 1.1096 | 0.0609 | $523,411 |
| USD at the 24 Nov value (4.59%) | 1.1070 | 0.0635 | $545,980 |
| USD converted from ACT/365 to ACT/360 (4.4975%) | 1.1060 | 0.0645 | $554,397 |

**Day-count note.** The Treasury constant-maturity yield is a bond-equivalent (ACT/365) yield and the model uses ACT/360. I entered 4.56% as published. The conversion effect is about 0.0007 on the forward (about $5.7k), far below the gap.

---

## 4. CIP-implied forward versus the bank quote

```
F_CIP = 1.0939 x (1 + 0.0456 x 360/360) / (1 + 0.03351 x 360/360) = 1.1067
```

| Measure | Quote | CIP |
|---|---|---|
| Forward rate | 1.1705 | 1.1067 |
| Premium over spot | +7.00% | +1.17% |
| USD on EUR 8.6M | $10,066,300 | $9,517,589 |

Gap: **0.0638 per EUR, or $548,711** (the quote is 5.8% above CIP). The spot that would make 1.1705 consistent with these rates is **1.1570**, which is 5.8% above the live spot. Since 30 Oct spot has moved from about 1.1160 to 1.0939 (-2.0%) while the quote stayed at 1.1705. The Stage 1 hypothesis (that the quote is stale) is not refuted by the live data: none of the "how I would know I was wrong" conditions (money market within about 0.2% of the quote, or a bank firmly confirming 1.1705 against today's spot) has occurred.

This memo does not interpret the gap further. A bank that firmly quoted 1.1705 against 1.0939 spot would be offering a large arbitrage, which is the reason to treat the quote as stale and ask for a requote. That is for Stage 5.

---

## 5. Workbook population

Only the named-range input cells on the Inputs tab were changed: `S0_in`, `R_USD`, `R_FC`, `T_DAYS`, `K_PUT`, `K_CALL`. `F0_in`, the premiums, `FC_AMT` and `BASIS` were left as they were. Text updates elsewhere were limited to source notes, the Source register, Cover metadata, one assumption line (T_DAYS) and the change log. Every formula output recalculated without error.

Results with live inputs:

| Item | Value |
|---|---|
| Forward hedge profit vs no hedge at S_T = S0 | +$658,760 |
| Money-market hedge profit vs no hedge | +$110,049 |
| Put hedge profit vs no hedge (premium cost, carried at R_USD) | -$174,448 |
| Put premium paid today | $166,840 |
| Put net floor rate (premium carried / undiscounted) | 1.0736 / 1.0745 |
| Breakeven S_T, forward vs no hedge | 1.1705 (+7.0%), outside the +/-5% grid |
| Breakeven S_T, put vs forward | 1.1908 (+8.9%) |

**Sensitivity grid.** It recalculated around the new spot, from 1.0392 (-5%) to 1.1486 (+5%). The forward comes out as the winner on every row, and also as the best active hedge on every row. That is a consequence of the stale quote (the forward locks in a rate above the whole grid), not evidence that the forward is a good hedge. The grid stops short of the 1.1705 breakeven (this was already flagged in the workbook notes).

---

## 6. Structural fix (documented)

**Problem.** Loading live data would have turned 10 validation checks (Notes rows 26 to 35) to FAIL. These "spec section 5.1" checks compare the model against the spec's worked example, whose reference values are typed for the placeholder case (spot 1.114, 182 days). They are regression tests of the build, not tests of the live data, so they must fail whenever any live input differs. That made the overall status ("FAILURES: 10") report a model error that does not exist.

**Fix.** Each of those 10 checks now shows `N/A (live data)` when `S0_in` differs from the spec baseline midpoint (`INDEX(REF_S_T_GRID,6)`). The overall status counts them as N/A: it now reads **"ALL CHECKS PASS (10 spec-baseline checks N/A on live data)"**. No tolerance and no input was changed.

**Regression test of the fix.** With the original placeholder inputs restored in a scratch copy, every pass/fail check (21) still passes, the parity line still reads REPORTED, and the overall status reads "ALL CHECKS PASS", so the checks still do their job when the spec baseline is loaded.

**Limitation of the fix.** The gate keys on spot only. If someone changes only a rate or the tenor while spot stays at 1.114, the spec checks would still evaluate and fail, which is correct, since those reference values assume the placeholder rates and tenor too.

No other formula needed to change. The model handled the change from 182 to 360 days through the `T_DAYS` input alone.

---

## 7. Parity check re-run

| Check | Result |
|---|---|
| Money-market parity forward equals S0 x DF_USD / DF_FC | PASS (1.1067 = 1.1067) |
| Parity gap, quote minus money market | **REPORTED: $548,711** (not forced to zero) |
| Put and call kink checks, grid symmetry, grid midpoint | PASS |
| Hand recomputations with plain cell references (forward, MM, put floor, premium) | PASS |
| No cell shows an error | PASS (0 errors) |
| Spec section 5.1 regression checks (10) | N/A on live data (see section 6) |

The gap is reported in section 4. No input was changed to make any check pass.

---

## 8. FX Lab cross-check

The lab (https://adamwstauffer.github.io/ai-lms/fxlab.html) is an interactive page. Its published formulas (forward = FC_AMT x F0_in; money market = FC_AMT / (1 + R_FC x T/360) x S0 x (1 + R_USD x T/360); parity forward = S0 x (1 + R_USD x T/360) / (1 + R_FC x T/360)) were recomputed independently in Python with the same inputs and match the workbook to the dollar:

| Lab output | Expected from independent recompute | Workbook | Lab value typed in by me |
|---|---|---|---|
| Forward | $10,066,300 | $10,066,300 | $10,066,300 |
| Money market, step 1 (EUR borrowed) | EUR 8,321,158 | EUR 8,321,158 | 8,321,158 EUR |
| Money market, step 2 (USD at spot) | $9,102,515 | $9,102,515 | $9,102,515 |
| Money market, step 3 (USD invested) | $9,517,589 | $9,517,589 | $9,517,589 |
| Implied (parity) forward | 1.1067 | 1.1067 | 1.1067 |
| Quoted forward | 1.1705 | 1.1705 | 1.1705 |

**Status: the interactive entry was not done by the assistant.** Lab inputs to type: FC_AMT 8,600,000; S0 1.0939; F0 1.1705; R_USD 4.56%; R_FC 3.351%; T 360; K_PUT 1.0939; put premium 0.0194. If any lab value differs from the table, record which side is wrong and why, here.

---

## 9. Assumptions and limitations

- **Tenor.** T_DAYS was changed from the scenario's 182 days to 360 days for Stage 4, with 12-month rates. The bank quote (1.1705) and the option premiums were given for the 182-day deal and have not been re-quoted at 360 days, so the quote-versus-CIP comparison is a rough guide until a matching-tenor requote is obtained.
- Option premiums are scenario-given and were quoted when spot was 1.114. At a strike of 1.0939 and a 360-day tenor they are an assumption, not a market price.
- The forward quote is dated 2026-10-30 (four weeks old) and has not been refreshed.
- Spot is a single daily close. Rates are the latest published (2026-11-25), two days before the spot date.
- No outright 360-day EURUSD forward from a free published source was found, so the independent check in the Notes tab (item 2a) remains pending and the CIP forward is the comparator.
- The USD rate is sovereign and the EUR rate is interbank; the day-count basis differs slightly between the two (section 3).
- Counterparty, margin, tax and bid-ask effects remain excluded, as in the spec.

## 10. Handoff to Stage 5

1. Confirm the tenor with the instructor (182 or 360 days). If 182 is the intended tenor, revert `T_DAYS` and use the 6-month rates (Treasury 4.44%, Euribor 3.077%); the earlier 182-day results were a CIP forward of 1.1013 and a gap of $594,928.
2. Request a fresh bank forward quote for EUR 8.6M at today's spot and the matching tenor, and re-run the workbook with it (change `F0_in` only).
3. Complete the FX Lab entry in section 8.
4. Obtain an outside reference forward (Notes item 2a) if a terminal or bank source is available.
5. Decide what the gap means for the recommendation. Do not read the current "forward wins everywhere" grid as a hedge recommendation while the quote is unreconciled.

## 11. Sources

- Yahoo Finance. (2026, November 27). *EUR/USD (EURUSD=X) historical prices*. https://finance.yahoo.com/quote/EURUSD=X/history/
- Investing.com. (2026, November 27). *EUR to USD historical exchange rate data*. https://www.investing.com/currencies/eur-usd-historical-data
- Trading Economics. (2026, November 27). *Euro US Dollar exchange rate (EUR/USD)*. https://tradingeconomics.com/euro-area/currency
- Board of Governors of the Federal Reserve System. (2026, November 27). *Selected interest rates (daily), H.15*. https://www.federalreserve.gov/releases/h15/
- Bank of Finland. (2026). *Euribor rates* (EMMI fixings, 24-hour delay). https://www.suomenpankki.fi/en/statistics/interest-rates-and-exchange-rates/euribor-rates/
- Stauffer, A. (2026). *Stage 4: Market data + population*. Kumu, Finance & Securities. https://adamwstauffer.github.io/ai-lms/fx-hedging-stage4.html
