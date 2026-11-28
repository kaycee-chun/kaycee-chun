---
type: decision-memo
title: "Hedge Decision Memo: EUR 8.6M Receivable, Subsea Inspection Services"
scenario: "subsea-inspection"
date: 2026-11-27
to: "CFO / Director of Treasury"
from: "Kaycee Chun, Treasury Analyst"
llm_used: "Claude (drafting support; figures checked by hand, see validation analysis)"
---

# Hedge Decision Memo: EUR 8.6M Receivable

**To:** CFO / Director of Treasury  **From:** Kaycee Chun, Treasury Analyst  **Date:** 2026-11-27
**Evidence:** Market-data memo (2026-11-27) and workbook v1.2; hand checks in `analysis/2026-11-27-subsea-inspection-validation-analysis.md`.

## Recommendation in one paragraph

Hedge 100% of the EUR 8.6M with a **forward sale of euros**, executed only on a **fresh, firm bank quote**. Do not execute at the stale 1.1705 indication unless the bank confirms it firmly against today's spot. At a parity-consistent rate of about 1.1067 the forward locks in about **$9.52M**, which is $110k more than leaving the exposure open at today's spot and $284k more than the put's floor. If the bank cannot requote promptly, the money-market hedge replicates the same $9,517,589 without needing their quote.

## A · Exposure summary

We invoiced an Italian energy company EUR 8,600,000, due in 360 days (Stage 4 tenor; the original sheet said 182). At live spot of 1.0939 the receivable is worth **$9,407,540**. Every 1% fall in the euro costs about $94,000 of cash.

## B · Hedge outcomes

| Strategy | USD at settlement | What it tells us |
|---|---|---|
| No hedge | $9,407,540 at today's spot; $8.94M to $9.88M across a ±5% move | Full exposure. It beats the CIP-priced forward only if the euro ends above 1.1067 (+1.2%). |
| Forward at the 1.1705 quote | $10,066,300 | Looks excellent, but it sits 7.00% above spot against a 1.17% rate-justified premium. It is an unreconciled quote, not a price we can bank on. |
| Forward at CIP rate (1.1067) | $9,517,589 | The realistic benchmark. Positive carry versus spot because USD rates exceed EUR rates. |
| Money-market hedge | $9,517,589 | Same as the CIP forward by construction. Needs EUR 8,321,158 borrowed today, so it uses balance sheet. |
| Put at 1.0939 | Floor $9,233,092 (1.0736 per EUR net of premium) | Premium of $166,840 now ($174,448 carried) buys a floor that is **$174k below** the no-hedge outcome at today's spot. |

## C · Sensitivity interpretation

- **EUR falls 5% (1.0392):** no hedge $8,937,163. Forward (CIP) $9,517,589 and put $9,233,092 both protect; the forward protects $284k more.
- **EUR flat:** the forward beats the put by $284k. The put's premium is a sure cost.
- **EUR rises 5% (1.1486):** no hedge $9,877,917; put $9,703,469; forward $9,517,589. The put gives up only the premium; the forward gives up all the upside ($360k versus no hedge).
- **The put overtakes a CIP-priced forward only above 1.1270 (+3.0%).** The euro must rally three times as far as the forward already implies (+1.2%) before the premium pays back.
- The workbook's "forward wins on every row" is an artifact of the 1.1705 quote, which sits above the whole grid. It is not evidence about hedge quality. Against the stale quote the put breakeven is 1.1908 (+8.9%); against parity it is 1.1270. That difference is why the quote matters to the decision.

## D · Recommendation and the parity gap

**Choice: forward, full notional, firm quote required.**

**Do the bank's quote and CIP agree? No.** The quote is 1.1705; CIP gives 1.1067 (1.0939 × 1.0456 / 1.03351). The gap is **0.0638 per EUR, or $548,711** on EUR 8.6M (5.8% of the quote, 5.8% of notional value).

**What I think explains it.**
1. **Stale quote.** It dates from 30 Oct. Spot has since fallen about 2% (1.1140 to 1.0939 on the spec's figures), while the quote did not move. The spot that would justify 1.1705 at today's rates is 1.1570, 5.8% above live spot.
2. **Tenor mismatch.** The quote was for 182 days; our comparison is at 360. This weakens the comparison, but it does not explain the gap: at 182 days the gap was about $595k, as large as at 360.
3. **Indicative, not firm.** A firm 1.1705 against 1.0939 spot would be a $549k riskless profit for us, which no bank would honor.

I could not confirm cause 1 or 3 with the bank. I have not asked for a requote yet.

**Does it change the recommendation?** It changes the price, not the strategy. Priced off 1.1705, the forward wins every scenario by a wide margin. Priced off parity, the forward still gives certainty and still beats the put at flat and falling spot. I would only move toward the put if the board holds a view that the euro will rise more than 3%, and I have no evidence of that view in our materials.
**If the bank firmly confirms 1.1705 at a matching tenor, accept it immediately** and re-verify. That would add $548,711 over the parity outcome.

## E · Executive justification

- **Cash-flow stability and budget certainty:** the forward fixes USD proceeds today; no EUR move changes the budget line.
- **Liquidity:** no upfront cash. The put needs $166,840 now; the money-market hedge needs EUR borrowing and a USD deposit on the balance sheet.
- **Optionality:** the forward gives up EUR upside (about $360k at +5%). We accept that because the firm's stated objective is protecting USD value at an acceptable cost, not speculating on the euro. *[Kaycee: confirm this reflects the firm's risk posture; the spec does not state one.]*
- **Premium cost:** the put's cost is about 1.85% of notional, charged whether or not the euro falls.
- **Accounting:** hedge accounting (ASC 815) is out of scope here; treasury should confirm designation before execution.

## Next actions

1. Request a firm forward quote for EUR 8.6M at today's spot and the actual settlement tenor (182 days per the scenario sheet; confirm against the invoice terms).
2. Re-run the workbook with the new quote (`F0_in` only) and update Section D.
3. Confirm the tenor with the invoice terms; if 182 days, use 6-month rates (CIP forward 1.1013).
