# 50 | The Denominator Effect: Why LP Allocations Drift — and How Investors Fight Back

*You did everything right. You set a target — 20% of the portfolio in private equity — you hired good managers, and you didn't touch a thing. Then the stock market fell 20%, and your investment committee told you that you were suddenly over-allocated to private equity and had to stop committing. You hadn't bought anything. The allocation moved anyway. This article is about the arithmetic that moved it, and what investors do about it.*

> **Learning goals.** After this article you can: (1) define the denominator effect and compute it from a portfolio's asset weights; (2) explain why reported private equity weights overstate the problem — the NAV lag — and show the gap between the reported weight and the "true" weight with numbers; (3) describe the cash-flow squeeze that arrives at the same time as the denominator effect; (4) run a steady-state pacing model and compute an overcommitment ratio; (5) list the five tools LPs use to fight the effect, and name what each one costs.
>
> **Prerequisites.** Articles 08 (LBO), 44 (fund finance), 47 (fund performance metrics: IRR, MOIC, DPI, TVPI), 48 (the secondary market), and 49 (fundraising). The short version: a fund is a ten-year partnership where the GP invests money committed by LPs; an LP's "allocation" to private equity is usually measured as the net asset value (NAV) of its fund holdings divided by the total portfolio; and NAVs are reported quarterly, with a lag.

## 1. The Allocation That Moved While You Slept

An institutional investor — a pension fund, an endowment, a sovereign wealth fund — does not invest by feel. It writes an **investment policy statement**: a document that sets target weights for each asset class. Say the target is 60% public equities, 20% bonds, 20% private equity. The targets come with bands, usually a few percentage points wide: private equity may be allowed to drift between 17% and 23%, and breaching a band triggers a formal conversation, sometimes a forced action.

Now imagine you are the chief investment officer of that institution and the stock market falls 20% in a quarter. You did nothing. You bought nothing, sold nothing, committed to no new fund. But your private equity weight just jumped from 20% to over 22%, and your investment committee wants to know why you are suddenly over-allocated and what you plan to sell.

Nothing about your private equity portfolio changed. What changed was the **denominator**: the total value of the portfolio. The weight of any asset class is a fraction:

```math
w_{PE} = \frac{NAV_{PE}}{V_{total}}
```

When public equities fall, $V_{total}$ shrinks, and the fraction rises even though the numerator did not move. That is the denominator effect in one line: **your allocation to an asset class can breach its target because of what happened to everything else**.

It sounds like a bookkeeping curiosity. In practice it has stopped billions of dollars of commitments, forced sales of fund stakes at discounts, and shaped the entire private equity fundraising cycle — because it never arrives alone. It arrives in the same quarter that distributions dry up and capital calls keep coming, which is the subject of section 4. But first, the arithmetic, because the numbers contain a surprise: the reported overweight is usually an exaggeration, and acting on it at face value is often exactly the wrong move.

## 2. The Arithmetic: A $10 Billion Pension, Worked Through

Take a pension fund with a $10 billion portfolio at target weights:

| Asset class | Value | Weight | Target |
|---|---|---|---|
| Public equities | $5.0bn | 50% | 50% |
| Bonds | $3.0bn | 30% | 30% |
| Private equity (NAV) | $2.0bn | 20% | 20% |
| **Total** | **$10.0bn** | **100%** | |

Now suppose public equities fall 20% in a quarter, bonds are flat, and the reported private equity NAV is unchanged — private equity is valued quarterly, and the new marks have not arrived yet. The new picture:

| Asset class | Value | Weight |
|---|---|---|
| Public equities | $4.0bn | 44.4% |
| Bonds | $3.0bn | 33.3% |
| Private equity (NAV) | $2.0bn | 22.2% |
| **Total** | **$9.0bn** | **100%** |

The reported private equity weight is $2.0 / 9.0 = 22.2\%$, which is 2.2 percentage points over target. In dollars, the "excess" is $0.222 \times 9.0 - 0.20 \times 9.0 = 0.20$ billion — about $200 million of private equity the policy says should not be there.

But here is the catch. The private equity portfolio did not really hold its value while public equities fell 20%. The companies inside those funds sell the same products, borrow at the same rates, and face the same economy. If the true value of the private equity portfolio also fell 20%, it is worth $1.6 billion, not $2.0 billion — the reported NAV is simply stale. Recompute with true values:

```math
w_{PE}^{true} = \frac{1.6}{4.0 + 3.0 + 1.6} = \frac{1.6}{8.6} = 18.6\%
```

The true weight is 18.6% — **under** target by 1.4 percentage points. The reported 22.2% and the true 18.6% differ by 3.6 percentage points, and they point in opposite directions: the report says "sell," the truth says "you could buy more." An LP that mechanically rebalances to the reported number sells private equity at the worst moment — into a falling market, at a discount, in the secondary market — to fix an overweight that does not exist.

That is the first lesson of the denominator effect: **the numerator is a lagging estimate, and the denominator is a live market price, so the ratio is biased exactly when it matters most**. In a crash, reported private weights overstate the problem. In a boom, the same lag understates it — public equities rally, the denominator grows, the reported private weight falls, and the LP thinks it has room to commit more, just as valuations peak.

The 2021–2023 episode is the textbook case. According to Cliffwater research discussed by CFA Institute, private equity returned 54% in 2021 against 42% for public equities; in 2022 private equity was reported up 21% while public equities fell, outperforming stocks by 36 percentage points; then in 2023 private equity returned only 0.8% against 17.5% for equities. The 2022 gap was not mostly skill — it was mostly lag. Private valuations had not yet caught down to the public market, so LPs' reported private weights ballooned and fundraising froze: why commit to a new fund when your policy says you are already over-allocated? Then the marks caught up, the reported weights fell back, and the "over-allocation" quietly evaporated without anyone selling a thing.

## 3. Why the Denominator Is So Sticky: NAV Lag and Smoothing

Why does the numerator lag? Because a private equity NAV is not a market price; it is an estimate produced by the GP once a quarter, built from portfolio company financials, comparable public multiples, and discounted cash flows. Three features make it slow:

**Appraisal lag.** Portfolio companies report financials with a delay, and GPs mark funds quarterly, typically 45–90 days after quarter-end. A March shock shows up in June NAVs, if then. Public markets reprice in seconds; private marks reprice in quarters.

**Smoothing.** Because marks rely on trailing financials and peer multiples that themselves move slowly, reported private equity returns look smoother — less volatile — than the underlying economics. A recent working paper, Anand Systla's "The Smooth Operator: Benefits and Risks of Private Equity NAV Smoothing" (SSRN, 2025), finds that underfunded US public pensions have tilted toward managers with a history of stronger return smoothing, and argues that smoothing amplifies allocation risk in downturns precisely through the denominator effect: when public assets fall, the relative weight of smoothed private holdings is mechanically inflated, forcing some plans to sell in the secondary market at substantial discounts.

**Manager incentives.** This is the uncomfortable part, and it is a claim to treat carefully: GPs are not neutral measurers of their own performance. A GP raising its next fund has an interest in marks that look stable, and the valuation process leaves room for judgment — which comparable companies to use, what discount rate to apply. The evidence does not show systematic fraud, and auditors review the marks. But the structure of the process means NAVs are, at best, conservative and slow, and at worst, flattered. Either way, they lag.

The consequence for the LP is that the denominator effect is not a one-quarter event. It persists for two or three quarters while marks catch up, which is exactly the window in which a fundraising GP is asking for a commitment. That persistence is what turns a measurement quirk into a real constraint on capital formation: in 2022–23, many LPs paused new commitments not because they had changed their minds about private equity, but because their reported weights told them they were full.

## 4. The Cash-Flow Squeeze That Arrives With It

The denominator effect would be manageable if it were only a reporting problem. It is not, because the same market fall that shrinks the denominator also squeezes the LP's cash flows in two directions at once.

A private equity portfolio is a machine with money flowing both ways. **Distributions** flow in when funds sell companies or take them public; **capital calls** flow out when funds draw committed money to buy new companies. In a healthy market the two roughly balance: distributions fund the calls, and the LP rarely has to sell public assets to meet a call. In a downturn both sides turn against the LP:

- **Distributions dry up.** Exits stop. Nobody IPOs into a falling market, and strategic buyers get cautious. The distributions the LP was counting on to fund next quarter's calls do not arrive.
- **Calls keep coming.** Funds still in their investment period keep buying — often at better prices, which is exactly what the LP wants them to do — and the LP is contractually obliged to fund the calls. A missed call is a default with severe consequences, including forfeiture of the LP's interest.

So the LP is simultaneously told it is over-allocated (the denominator effect) and asked for cash it expected to receive rather than pay (the negative cash-flow cycle). This is why the 2022–23 denominator effect produced a surge in LP-led secondary sales: LPs sold fund stakes — the subject of article 48 — not because they had lost faith in the funds, but because they needed liquidity and their policy bands told them they were overweight. Selling a fund stake at a 10–20% discount to NAV to fix a measurement artifact is a painful trade, and it is the denominator effect's real cost.

Note the asymmetry. When public markets boom, the reverse happens: the denominator grows, reported private weights fall, distributions flood in, and the LP feels under-allocated and flush with cash — the perfect conditions for over-committing at the top. The denominator effect is a pro-cyclical force: it tightens the constraint in bad times and loosens it in good ones.

## 5. Pacing and Overcommitment: The Model LPs Actually Run

LPs do not just set a target weight and hope. They run a **pacing model**: a plan for how much to commit each year so that the NAV — the numerator — converges to target and stays there. Understanding the model explains the strangest-looking number in institutional investing: LPs routinely commit far more money than their target allocation.

Start with the steady state. Suppose our pension's target private equity NAV is $2.0 billion, and its funds distribute about 20% of NAV per year — $400 million. If distributions are the only thing shrinking NAV, then to hold NAV steady at $2.0 billion the funds must call $400 million a year to replace what was distributed.

How much must the LP commit each year to generate $400 million of annual calls? A typical fund calls its capital over about five years, roughly 25% in year one, 25% in year two, 20% in year three, and 15% in each of years four and five. In a steady state, with one new vintage committed every year, each year's calls come from five vintages at once:

```math
\text{Annual calls} = C \times (0.25 + 0.25 + 0.20 + 0.15 + 0.15) = C \times 1.00 = C
```

where $C$ is the annual commitment. So the LP must commit $C = \$400$ million every year — the same as the annual distributions — just to stand still.

Now count what is outstanding. After year one, the newest vintage has called 25% and still owes 75% ($300 million). After year two, the prior vintage owes 50% ($200 million). After year three, 30% ($120 million); after year four, 15% ($60 million); after year five, nothing. Total **uncalled commitments**:

```math
\text{Uncalled} = 300 + 200 + 120 + 60 + 0 = \$680\text{ million}
```

Total exposure — NAV plus uncalled — is $2,000 + 680 = \$2,680$ million, or 1.34 times the target NAV. That ratio is the **overcommitment ratio**, and 1.3–1.5x is normal. A newcomer seeing an LP commit $400 million a year to hold a $2 billion allocation might think the LP is being aggressive. It is not: it is replacing the money that flows out the door, and the uncalled pile is the price of keeping the pipeline full.

This is also why the denominator effect is so disruptive to pacing. When the reported weight jumps to 22.2%, the pacing model says "stop committing." A one-year pause does not just delay one vintage — it creates a hole in the vintage ladder. Five years later, that missing vintage means fewer distributions and a thinner portfolio, because private equity returns depend heavily on vintage-year diversification: the year you commit matters as much as the manager you pick. A pause taken for a measurement reason becomes a real, permanent gap in the portfolio. That is the second cost of the denominator effect, quieter than the secondary sale but larger over a decade.

## 6. How LPs Fight Back

There is no cure — you cannot make private assets mark to market daily, and you would not want to, since daily marks on illiquid companies would be noise. But experienced LPs have five tools, each with a price:

**1. Wider bands and "look-through" policies.** The simplest fix: widen the private equity band from, say, 17–23% to 15–25%, and write the policy so that a breach caused by public-market moves alone does not force action. Some LPs formally separate the target into a "reported NAV" target and an "economic exposure" target that adjusts for estimated lag. Cost: looser discipline, and a board that has to accept that the target is a guide, not a tripwire.

**2. Slow the pacing, don't stop it.** Instead of pausing commitments entirely, cut the annual commitment by a third and keep the vintage ladder intact. The hole in the ladder is smaller, and the LP keeps its relationships with GPs — which matters, because the best funds are oversubscribed and a LP that disappears for two years may not get back in. Cost: the portfolio drifts under target for longer, and the eventual catch-up requires larger commitments later.

**3. The secondary market.** Sell fund stakes to bring the reported weight down, as in article 48. In 2023, LP-led secondary volume surged precisely for this reason. Cost: discounts of 10–20% to NAV, the loss of the best-performing funds (buyers cherry-pick), and the admission that you are selling good assets to fix a ratio.

**4. Fund-level borrowing.** Subscription lines and NAV loans — the subject of article 44 — let the fund bridge the cash-flow gap so the LP's calls are smaller or later. Cost: leverage inside the fund, fees, and the risk that the bridge becomes permanent.

**5. Liquidity buffers and pacing models with scenarios.** The most sophisticated LPs run their pacing model under stress scenarios — "what if public equities fall 30% and distributions stop for two years?" — and hold a larger liquid buffer precisely for that case. David Swensen's *Pioneering Portfolio Management* (2000), the book that codified the Yale endowment model, made this point in a different way: the allocation is only as good as the liquidity plan underneath it. Cost: holding cash and bonds earns less than the private portfolio, so the buffer is a permanent drag on returns — insurance you pay for every year and use once a decade.

Which LPs navigate this best? The academic evidence points to the endowments. Lerner, Schoar, and Wongsunwai's "Smart Institutions, Foolish Choices: The Limited Partner Performance Puzzle" (*Journal of Finance*, 2007) found that endowments' private equity returns were nearly 21% greater per year than the average LP's, and — importantly for this article — that endowments were better at reinvestment decisions: they knew which managers to back again and which to drop. The authors' interpretation is that the difference is sophistication, not just access. And Kaplan and Schoar's "Private Equity Performance: Returns, Persistence, and Capital Flows" (*Journal of Finance*, 2005) showed that performance persists across a GP's funds — good managers stay good — which is why the pacing decision matters so much: pausing commitments to a persistent outperformer because of a denominator artifact is expensive twice over.

## 7. Common Misconceptions

**"Being over-allocated means you own too much private equity."** No — it means the ratio moved. You might own exactly the right amount, or even too little, in economic terms. The ratio confuses the numerator's staleness with a real position change. Always ask: is the weight up because the numerator grew, or because the denominator shrank?

**"The fix is to sell private equity until the weight comes back."** Sometimes, if the overweight is real and persistent. But if the overweight is a lag artifact, selling crystallizes a discount on an asset whose true value has also fallen — you sell at the bottom of both the market and the mark. The cheaper fix is usually to wait one or two quarters for the marks to catch up, and to fund calls from the liquidity buffer in the meantime.

**"Private equity is less volatile than public equity, so a big allocation is safe."** Reported volatility is lower because the marks are smoothed and lagged. The underlying companies are just as cyclical — often more so, because they carry leverage. The denominator effect is the bill for that smoothing arriving all at once: the volatility was always there, it was just hidden in the numerator until the denominator forced the issue.

**"Overcommitment means the LP is reckless."** A 1.3–1.5x overcommitment ratio is not leverage in the usual sense; it is the arithmetic of the pacing model in section 5. The danger is not the ratio itself but an overcommitment ratio built on optimistic distribution assumptions. If distributions run at 10% of NAV instead of 20%, the same commitment pace doubles the NAV in a decade — which is how LPs accidentally end up at 30% private equity and genuinely over-allocated.

**"The denominator effect only matters in crashes."** It also matters in booms, in the other direction: a rising denominator makes the LP feel under-allocated and flush with distributions, which is when over-commitment happens. The 2021 vintage — committed at the top, into the most expensive market in a decade — was partly a denominator effect in reverse.

## 8. Test Yourself

**Q1.** A pension has a $20bn portfolio: $12bn public equities, $4bn bonds, $4bn private equity (target 20%). Public equities fall 25%, bonds are flat, and reported PE NAV is unchanged. What is the reported PE weight, and how far over target is it in dollars?

**A1.** Public equities fall to $9bn. Total = $9 + 4 + 4 = \$17$bn. Reported PE weight = $4/17 = 23.5\%$. Over target by 3.5 percentage points, or $0.035 \times 17 = \$0.6$bn — about $600 million of "excess" private equity that the pension never bought.

**Q2.** In Q1's scenario, suppose the true value of the PE portfolio also fell 25%, to $3bn, but the marks have not caught up. What is the true PE weight? Is the pension really over-allocated?

**A2.** True total = $9 + 4 + 3 = \$16$bn. True weight = $3/16 = 18.75\%$ — under target by 1.25 points. No: the pension is under-allocated in economic terms. Selling to the reported 23.5% would mean selling roughly $600 million of PE at a moment when the true position is already light.

**Q3.** An LP targets a $1bn PE NAV, with distributions running at 20% of NAV per year and a five-year call schedule of 25/25/20/15/15. How much must it commit each year in steady state, and what is its overcommitment ratio?

**A3.** Annual distributions = $200m, so steady-state annual calls must be $200m, and since the call rates sum to 100%, annual commitments $C = \$200$m. Uncalled = $200m \times (0.75 + 0.50 + 0.30 + 0.15) = 200m \times 1.70 = \$340$m. Total exposure = $1,000 + 340 = \$1,340$m, so the overcommitment ratio is 1.34x.

**Q4.** An LP's policy band for private equity is 17–23%, and a market fall pushes its reported weight to 24%. Name two responses that do *not* involve selling fund stakes, and one cost of each.

**A4.** (i) Widen the band or waive the breach for denominator-driven moves — cost: looser discipline and a board conversation about what the target really means. (ii) Slow the pacing (cut commitments by a third) rather than pausing — cost: the portfolio drifts under target and the catch-up later is larger. (Alternatively: fund calls from a liquidity buffer — cost: the buffer earns lower returns; or wait for marks to catch up — cost: the breach persists for a quarter or two.)

---

**Next up:** 51 | Private Markets Go Retail: Interval Funds, BDCs, and the 401(k) Question

---

*Papers cited, all verified: Lerner, J., Schoar, A. & Wongsunwai, W. (2007). "Smart Institutions, Foolish Choices: The Limited Partner Performance Puzzle." Journal of Finance 62(2), 731–764. Kaplan, S. & Schoar, A. (2005). "Private Equity Performance: Returns, Persistence, and Capital Flows." Journal of Finance 60(4), 1791–1823. Systla, A. (2025). "The Smooth Operator: Benefits and Risks of Private Equity NAV Smoothing." SSRN working paper. Swensen, D. (2000). Pioneering Portfolio Management. Free Press. Cliffwater 2021–2023 private equity vs public equity returns as reported by CFA Institute, "Times Change: The Era of the Private Equity Denominator Effect" (2024).*
