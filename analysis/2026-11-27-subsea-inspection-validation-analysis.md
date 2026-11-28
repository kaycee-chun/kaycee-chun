## Appendix A: Fresh-LLM run (to be completed)

1. Prompt used: see `prompt-log.md`, Stage 5.
2. Raw output:# EUR 8.6M Receivable Hedge: Outcomes and Recommendation

Subsea Inspection Services FX Transaction Hedge, Stage 4 live inputs. Prepared 2026-11-27.

Inputs: spot 1.0939, R\_USD 4.56%, R\_FC 3.351%, 360 days (ACT/360), EUR 8,600,000, bank forward quote 1.1705.

## Recommendation

**Hedge with the money-market hedge, not the forward, until the bank re-quotes. If the CFO wants to keep upside, the put is the alternative. Do not leave the exposure open.**

## Outcomes at settlement (USD)

| Strategy | Locked or floor rate | Proceeds at S\_T = spot (1.0939) | Profit vs no hedge |
| --- | --- | --- | --- |
| No hedge | none | $9,407,540 | n/a |
| Forward at the 1.1705 quote | 1.1705 | $10,066,300 | +$658,760 |
| Money-market hedge | 1.1067 | $9,517,589 | +$110,049 |
| Put (strike 1.0939, premium carried at R\_USD) | floor 1.0736 | $9,233,092 | -$174,448 |

The put premium is $166,840 today. It grows to $174,448 at settlement when carried at the USD rate.

## Sensitivity (USD proceeds, ±10% grid)

Forward and money market are flat across the grid at $10,066,300 and $9,517,589. The put floors at $9,233,092.

| S\_T | Move | No hedge | Put |
| --- | --- | --- | --- |
| 0.9845 | -10% | $8,466,786 | $9,233,092 |
| 1.0283 | -6% | $8,843,088 | $9,233,092 |
| 1.0720 | -2% | $9,219,389 | $9,233,092 |
| 1.0939 | 0% | $9,407,540 | $9,233,092 |
| 1.1158 | +2% | $9,595,691 | $9,421,243 |
| 1.1595 | +6% | $9,971,992 | $9,797,544 |
| 1.2033 | +10% | $10,348,294 | $10,173,846 |

## Breakevens

- **Put vs no hedge:** the put wins only if S\_T falls below 1.0736, which is -1.9% from spot.
- **Put vs money market:** the put beats the money-market hedge only if S\_T is above 1.1270. This is the extra cost of keeping upside.
- **Put vs forward:** the put beats the forward only above 1.1908 (+8.9%).
- **Forward vs no hedge:** the forward beats no hedge unless S\_T goes above 1.1705 (+7.0%).

## Why the money-market hedge

1. **The forward's lead is not real.** Its $548,711 edge over the money-market hedge is the parity gap, not skill. Both hedges lock in a rate, but the quote embeds a 7.0% premium over spot while the rates justify about 1.2%. The quote was given for the 182-day deal on 30 Oct against spot near 1.116. It is almost certainly stale, and a bank would not honour it today at 360 days. Recommending the forward would rest on an unobtainable price.
2. **The money-market hedge can be executed from today's market rates.** It locks 1.1067, which is $110,049 above leaving the exposure open at today's spot. The steps are to borrow EUR 8,321,158 against the receivable, convert it to $9,102,515, and invest that at 4.56%. It carries no premium and removes the downside entirely.
3. **The put is the insurance choice.** It costs $174,448 and protects only below 1.0736. It makes sense only if the CFO values upside participation above 1.127 more than about $284k of lower locked-in proceeds. That figure is the put floor ($9,233,092) versus the money-market lock ($9,517,589). With a EUR receivable, the main risk is euro depreciation, and the money-market hedge fully covers that.
4. **No hedge is unattractive.** A 10% euro fall costs about $941k, and there is no cushion.

## Conditions that would change this

- **A fresh forward at the matching tenor.** If the bank re-quotes near 1.1067 or better, the forward and money-market hedge become equivalent. Take whichever is operationally easier, since the forward needs no borrowing. If the bank re-quotes above 1.1067, take the forward and capture the difference.
- **A tenor confirmed at 182 days.** Revert `T_DAYS` and use 6-month rates, and the CIP forward becomes 1.1013 and the gap $594,928, per the Stage 4 memo. The recommendation holds.
- **A re-priced put.** The 0.0194 premium was quoted at spot 1.114 and is not repriced for this strike or tenor. A re-quote could move the put's cost and its ranking.

## Caveats

- The comparison excludes counterparty risk, bid-ask spreads and borrowing spreads. A retail EUR borrowing rate above Euribor would trim the money-market advantage.
- The sovereign-versus-interbank rate mix and the ACT/365 versus ACT/360 treatment barely move the result. The gap stays between $470k and $554k under every alternative in the Stage 4 memo.
- These are deterministic outcomes with no probability weighting. Choosing the put over the money-market hedge is a view on how likely the euro is to rise above 1.127.
.
