# 47 | Fund Performance Metrics: IRR, MOIC, DPI, TVPI — How Investors Actually Judge a Fund

*After forty-six articles, you can build a comps table, run a DCF, model an LBO, and follow a fund from its first close to its last distribution. But here is the question nobody has answered yet: when the fund sends you its quarterly letter and says "net IRR 24%, TVPI 1.9x", is that good? Compared to what — and over what time, and on whose money? This article is about the four numbers every LP quotes, the one number that compares a fund to the stock market, and all the ways each can flatter the manager who reports them.*

> **Learning goals.** After this article you can: (1) define IRR, MOIC, DPI, RVPI, and TVPI, and explain what each one measures and what it ignores; (2) compute all five from a single fund's cash flows, by hand; (3) explain why two funds with the same multiple can have wildly different IRRs, and why that matters; (4) compute a public market equivalent (PME) and explain what a PME above or below 1.00 means; (5) read a fund's track record the way an LP does — vintage year, quartile, net versus gross, and the traps that make a mediocre fund look top-quartile.
>
> **Prerequisites.** Article 06 (DCF I) for discounting and IRR; article 08 (LBO) for fund structure, committed capital, and capital calls; article 44 (fund finance) for subscription lines; article 46 (co-investments) for net versus gross returns and the fee drag.

## 1. The Idea in One Paragraph

A private equity fund is not a stock. You cannot look up its price, because there is no market for it, and you cannot compute a simple annual return, because your money does not go in on day one and come back on day ten — it is called in pieces over years and returned in pieces over more years. So the industry measures performance with a small family of numbers, and each one answers a different question. **IRR** (internal rate of return) answers: how fast did my money compound? **MOIC** (multiple on invested capital) answers: how many dollars came back for each dollar I put in? **DPI** (distributions to paid-in capital) answers: how much of that multiple is cash actually in my pocket? **RVPI** (residual value to paid-in capital) answers: how much is still paper — the value of the companies the fund has not sold yet? And **TVPI** (total value to paid-in capital) is the sum of the two: everything you got back plus everything still held, divided by everything you paid in. No single one tells the truth on its own. IRR can be gamed by timing. MOIC ignores timing. DPI ignores the future. RVPI *is* the future, estimated by the person who benefits from the estimate.

## 2. The Four Numbers, Defined Properly

Start with the vocabulary, because the industry uses these terms loosely in conversation and precisely in reporting, and the gap between the two is where misunderstandings live.

**IRR — internal rate of return.** The discount rate that makes the net present value of all the fund's cash flows equal to zero. In plain English: the single annual growth rate that would produce exactly the cash flows you experienced, if your money had grown smoothly at that rate. It is the only metric in the family that cares *when* money moves.

```math
0 = \sum_{t=0}^{T} \frac{CF_t}{(1 + \text{IRR})^t}
```

where $CF_t$ is the net cash flow to the investor in year $t$ — negative when capital is called, positive when distributions arrive, and including the remaining net asset value (NAV) as a final positive flow at the measurement date.

**MOIC — multiple on invested capital.** Total value created divided by total capital invested. For a fund, the standard version is the *net* MOIC, which is the same thing as TVPI (see below): everything the LP received plus everything still held, divided by everything the LP paid in. MOIC does not care about time at all. A 2.0x over four years and a 2.0x over twelve years are the same MOIC — and very different investments, which is why MOIC is never quoted alone.

**DPI — distributions to paid-in capital.** Cash actually distributed to the LP, divided by capital the LP has paid in. This is the "realised" multiple: money in the bank, not on paper. A DPI of 1.0x means you have your money back. A DPI of 1.4x means you have 40 percent profit in cash, whatever happens next.

**RVPI — residual value to paid-in capital.** The value of the fund's remaining, unsold investments (its NAV), divided by capital paid in. This is the unrealised multiple — the paper part. It depends entirely on how the manager values companies that have not been sold, which is a judgement, not a fact.

**TVPI — total value to paid-in capital.** DPI plus RVPI: everything you got back plus everything still held, over everything you paid in. This is the fund's total multiple, and it is identical to the net MOIC.

```math
\text{TVPI} = \text{DPI} + \text{RVPI} = \frac{\text{Distributions} + \text{NAV}}{\text{Capital called}}
```

One more distinction: **net versus gross**. Gross IRR and gross MOIC are measured before management fees and carried interest — what the fund's *investments* returned. Net is after fees and carry — what the *LP* received. The gap is the fee drag, roughly 2 to 3 percentage points a year (article 46). A manager quotes gross when it flatters and net when it must; an LP should only ever underwrite net. If a track record does not say which it is, assume gross — and discount accordingly.

## 3. The Worked Example: One Fund, Every Metric

Run every metric on one fund, by hand. You commit $10 million to a fund. Here are the cash flows from your side, the LP's side:

| Year | Capital called | Distributions | Net cash flow |
|---|---|---|---|
| 0 | $3.0m | — | −$3.0m |
| 1 | $3.0m | — | −$3.0m |
| 2 | $2.0m | $1.0m | −$1.0m |
| 3 | $2.0m | $3.0m | +$1.0m |
| 4 | — | $4.0m | +$4.0m |
| 5 | — | $6.0m | +$6.0m |
| **Total** | **$10.0m** | **$14.0m** | |

At the end of year 5 the fund still holds unsold companies valued at $4.0 million — that is the NAV. Now compute each metric.

**DPI** is the cash received over the cash paid in:

```math
\text{DPI} = \frac{\$14.0\text{ million}}{\$10.0\text{ million}} = 1.40\text{x}
```

You have your money back plus 40 percent profit, in cash.

**RVPI** is the paper value over what you paid in:

```math
\text{RVPI} = \frac{\$4.0\text{ million}}{\$10.0\text{ million}} = 0.40\text{x}
```

**TVPI** — the net MOIC — is the sum:

```math
\text{TVPI} = 1.40\text{x} + 0.40\text{x} = 1.80\text{x}
```

Every dollar you put in is worth $1.80 in total: $1.40 in the bank, $0.40 still in the ground.

**IRR** is the rate $r$ that makes the net present value of all cash flows zero, counting the $4.0 million NAV as a final inflow in year 5 alongside the $6.0 million distribution — so the year-5 inflow is $10.0 million:

```math
0 = -3.0 - \frac{3.0}{(1+r)} - \frac{1.0}{(1+r)^2} + \frac{1.0}{(1+r)^3} + \frac{4.0}{(1+r)^4} + \frac{10.0}{(1+r)^5}
```

Try $r = 20\%$. The discount factors are 0.833, 0.694, 0.579, 0.482, and 0.402:

```math
\text{NPV at 20\%} = -3.00 - 2.50 - 0.69 + 0.58 + 1.93 + 4.02 = +\$0.33\text{ million}
```

Positive NPV means the true IRR is higher than 20 percent. Try $r = 22\%$:

```math
\text{NPV at 22\%} = -3.00 - 2.46 - 0.67 + 0.55 + 1.81 + 3.70 = -\$0.07\text{ million}
```

Now the NPV is slightly negative, so the IRR sits between 20 and 22 percent. Interpolating — the NPV falls by $0.40 million across that 2-point range, and it needs to fall by $0.33 million from the 20 percent value — gives roughly:

```math
\text{IRR} \approx 20\% + 2\% \times \frac{0.33}{0.40} \approx 21.6\%
```

So the full scorecard for this fund is: **IRR 21.6%, TVPI 1.80x, DPI 1.40x, RVPI 0.40x**. The 1.80x says the fund made good money. The 21.6 percent says it made it reasonably fast. The DPI of 1.40x says most of it is already cash. The RVPI of 0.40x says a meaningful slice still depends on the manager's valuation being right.

Notice one thing about the IRR calculation: it treats the $4.0 million NAV as if it were cash received in year 5. It is not cash. It is an estimate. That means the reported IRR is only as honest as the NAV — a point that comes back in section 5, and it is why LPs read DPI first when a fund is young and its NAV is mostly guesswork.

## 4. Same Multiple, Different Clock: IRR versus MOIC

The most common beginner mistake is treating a multiple as a return. It is not — a multiple is a return *without a clock*, and the clock is where most of the money is made or lost. Two funds both return 2.0x:

- **Fund A** returns 2.0x in 4 years. Its IRR is $2.0^{1/4} - 1 \approx 18.9\%$ a year.
- **Fund B** returns 2.0x in 10 years. Its IRR is $2.0^{1/10} - 1 \approx 7.2\%$ a year.

Same multiple, same dollars in and out. Fund A's investors compounded at nearly 19 percent a year; Fund B's at barely 7 percent — worse than a long-run stock index, for ten years of illiquidity. If you only looked at the multiple, you would call them equal. No LP would.

This is why the two numbers are always quoted together, and why the combination matters more than either alone. A high IRR with a low MOIC usually means a quick flip — real, but small. A high MOIC with a low IRR usually means a long hold — real, but slow, and the money was locked up while other opportunities passed. The funds LPs fight to get into are the ones with both: a multiple above 2.0x *and* an IRR in the high teens or better.

There is a second, subtler point. IRR assumes that every dollar distributed is reinvested at the IRR itself — that is built into the mathematics of compounding. If a fund distributes $4 million in year 4 and reports a 21.6 percent IRR, the calculation implicitly assumes you could reinvest that $4 million at 21.6 percent. You almost certainly cannot. MOIC has the opposite flaw: it assumes no reinvestment at all. Neither is the truth. The truth is somewhere between them — which is why the PME, in section 6, exists.

## 5. What IRR Hides: Three Ways a Fund Flatters Itself

IRR is the number a fund manager prints in the biggest font — and the one with the most room for honest-looking manipulation. Three mechanisms do most of the work.

**The subscription line.** From article 44, a subscription line lets a fund borrow against LPs' commitments and delay calling their capital. Suppose our example fund had used a subscription line to delay the first $3.0 million call from year 0 to year 1 — the deals are identical, the exit is identical, only the timing of *your* cash changes. Your flows become: year 1, −$6.0 million; year 2, −$1.0 million; then the same distributions. Recompute the IRR and it comes out at about **24.9 percent** — roughly 330 basis points higher than the 21.6 percent without the line. Nothing about the investments changed. This is not fraud — subscription lines are disclosed — but it means an IRR with a subscription line and an IRR without one are not comparable, and a manager whose fund looks top-quartile on IRR may simply have the longest subscription line.

**The interim IRR and the NAV problem.** An IRR calculated mid-life treats the NAV as a cash flow, as we did in section 3. But the NAV is the manager's own estimate of what unsold companies are worth, and valuations tend to be sticky on the way down and generous on the way up. A fund in year 4 of a ten-year life with a reported IRR of 25 percent may simply be holding its winners at full value and its losers at cost. The DPI is the antidote — it only counts cash — which is why experienced LPs barely glance at the interim IRR of a young fund and look at DPI instead.

**The J-curve.** In a fund's first two or three years, the IRR is usually negative — and that is normal, not a warning sign. Fees are charged from day one, early investments are held at cost, and the first write-downs arrive before the first exits. The curve of a fund's IRR over time dips below zero, then rises — the J-curve. A fund that showed a positive IRR in year 2 would be the suspicious one, because it would mean the manager was marking its own portfolio up before anything had been sold. The J-curve is also why vintage-year comparisons matter: comparing a 2023 fund's IRR to a 2018 fund's IRR is comparing a fund in the dip to a fund on the rise.

## 6. The PME: Did You Actually Beat the Stock Market?

IRR and MOIC tell you how the fund did in isolation. But an LP's real question is comparative: would I have done better just buying the S&P 500? That is what the **public market equivalent (PME)** answers, and it is the most important metric in this article — the one that separates "good returns" from "good returns for the risk and the lock-up."

The Kaplan–Schoar PME works like this: take every dollar the fund called, and imagine investing it in the S&P 500 on the day it was called. Take every distribution the fund paid, and imagine it had been invested in the S&P 500 on the day it was paid. Then compare the two piles. If the fund's pile is bigger, the PME is above 1.00 and the fund beat the market; below 1.00, and you would have been richer in an index fund.

```math
\text{Index value of calls} = 3.0 \times 1.10^5 + 3.0 \times 1.10^4 + 2.0 \times 1.10^3 + 2.0 \times 1.10^2
```

```math
= 4.83 + 4.39 + 2.66 + 2.42 = \$14.31\text{ million}
```

```math
\text{Index value of distributions + NAV} = 1.0 \times 1.10^3 + 3.0 \times 1.10^2 + 4.0 \times 1.10 + 6.0 + 4.0
```

```math
= 1.33 + 3.63 + 4.40 + 6.00 + 4.00 = \$19.36\text{ million}
```

```math
\text{PME} = \frac{19.36}{14.31} \approx 1.35
```

A PME of 1.35 means the fund left you about 35 percent wealthier than the same cash flows invested in the index. Note what happened here: the fund's TVPI was 1.80x, but the market would have turned your calls into 1.43x on its own (14.31 over 10.00). The fund's *edge* over the market is 1.35x, not 1.80x. That is the honest number, and it is smaller than the headline multiple — as it should be, because part of any long-horizon return is just the market rising.

One caveat: the PME assumes a beta of one — that the fund is exactly as risky as the market. A leveraged buyout fund is riskier, and a risk adjustment would shrink the outperformance. And the benchmark matters: PME against the S&P 500 is the standard, but against a small-cap value index the answer changes.

The PME is how the best research on the industry is done. Kaplan and Schoar (2005) used it to show that the average private equity fund roughly matched the S&P 500 — an equal-weighted PME of 0.96, a capital-weighted PME of 1.05 — while the median fund trailed the market, with an equal-weighted PME of just 0.74. The average was saved by a minority of great funds. Their second finding still shapes LP behaviour today: performance **persisted** — a manager whose previous fund beat the market was likely to do so again, in a way that has no parallel in public mutual funds, where persistence is essentially absent. Harris, Jenkinson, and Kaplan (2014), using a better dataset of nearly 1,400 funds from Burgiss, found a brighter picture for buyouts: outperformance versus the S&P 500 averaging 20 to 27 percent over a fund's life, more than 3 percent a year. Venture capital outperformed in the 1990s and underperformed in the 2000s. Read together, the two papers give you the honest shape of the asset class: the average buyout fund beats the market, the median fund does not, and the gap between the two is why manager selection matters more in private equity than almost anywhere else in finance.

## 7. Reading a Track Record Like an LP

When a manager sends a track record, here is the order an experienced LP reads it in.

**Vintage year first.** A fund is only comparable to other funds raised in the same year, because the market conditions at entry and exit dominate the result. A 2021 fund that bought at peak prices and a 2009 fund that bought at the bottom are not competing — they played different markets. A "top-quartile" claim that does not name the vintage year is meaningless.

**Quartile second.** Funds in a vintage are ranked into quartiles — top 25 percent, second, third, bottom. Two things to know: first, the quartiles are usually computed on net IRR or net TVPI, and the two can disagree. Second, quartile boundaries move with the data provider — Burgiss, Cambridge Associates, and Preqin do not share identical fund universes, so a fund can be top-quartile in one database and second-quartile in another. Ask which database, and ask for both IRR and TVPI quartiles.

**Net, and which net.** Confirm the numbers are net of fees and carry, and confirm whose numbers they are — the fund's, or the manager's whole platform. A manager with five funds will show you the best one. Ask for every fund, every vintage, including the ones that are gone. The funds that disappear from a track record are usually the ones that underperformed.

**DPI before IRR for young funds.** If the fund is less than five years old, the IRR is mostly NAV, and the NAV is mostly an estimate. A 2022 fund quoting a 30 percent IRR with a DPI of 0.05x is telling you about its valuations, not its performance.

**One fund is not a track record.** A single great fund could be luck; persistence is a property of managers across funds, not of one fund. Three funds, three vintage years, all above median — that is a track record. One fund, however spectacular, is a story.

## 8. Common Misconceptions

**"A 2.0x is a 2.0x — the multiple is all that matters."** The multiple has no clock. A 2.0x in four years is a 19 percent IRR; a 2.0x in ten years is a 7 percent IRR, worse than the index, for a decade of illiquidity. Quote the multiple and the IRR together.

**"A high IRR means a great fund."** IRR rewards speed, and speed can be manufactured — delay the capital calls with a subscription line and the IRR rises by hundreds of basis points with no change in the investments. It can also be inflated by a generous NAV. Read the DPI next to it, and ask whether a subscription line was used.

**"DPI of 1.0x means the fund broke even."** No — it means you got your capital back. It does not mean you broke even, because your capital was locked up for years and could have earned the market return in the meantime. Break-even against the market is a PME of 1.00, not a DPI of 1.00x.

**"Top-quartile means top-quartile."** It means top-quartile in a specific vintage year, in a specific database, on a specific metric, net of fees — and sometimes on the metric the manager chose because the other one looked worse. Ask for the vintage, the database, and both IRR and TVPI.

**"The average fund beats the market, so any fund is fine."** The average buyout fund beats the market largely because the best funds beat it by a lot. The median fund, in Kaplan and Schoar's data, trailed the market with a PME of 0.74. "Average" is doing a lot of work in that sentence, and the dispersion between funds is the widest in any major asset class. Manager selection is the whole game.

**"A negative IRR in year 2 means the fund is failing."** Almost every fund shows a negative IRR early — fees from day one, investments held at cost, early write-downs before any exits. That is the J-curve, and it is normal. Judge a young fund on its DPI trajectory, not its interim IRR.

## 9. Test Yourself

**1.** You commit $20 million to a fund. Over its life it calls the full $20 million, distributes $30 million, and at the measurement date still holds companies valued at $10 million. What are the DPI, RVPI, and TVPI? What is the net MOIC?

*Answer: DPI = $30m / $20m = 1.50x. RVPI = $10m / $20m = 0.50x. TVPI = 1.50x + 0.50x = 2.00x. The net MOIC is the same as TVPI: 2.00x. The remaining 0.50x is still paper — if the NAV is written down by half, the TVPI falls to 1.75x while the DPI stays at 1.50x.*

**2.** Fund A and Fund B both return 2.0x. Fund A does it in 4 years, Fund B in 8 years. Compute each fund's IRR, and explain in one sentence why an LP would pay far more for access to Fund A.

*Answer: Fund A: IRR = 2.0^(1/4) − 1 ≈ 18.9% a year. Fund B: IRR = 2.0^(1/8) − 1 ≈ 9.1% a year. Same dollars, very different clocks — Fund A's investors get their money back twice as fast and can reinvest it, while Fund B's capital sits illiquid for eight years earning barely more than the public market.*

**3.** A fund calls $10 million at year 0 and distributes $15 million at year 5, with nothing in between and no remaining NAV. The S&P 500 returned 8 percent a year over the same five years. Compute the fund's MOIC, its IRR, and its PME. Did the fund beat the market, and by how much?

*Answer: MOIC = $15m / $10m = 1.50x. IRR = 1.5^(1/5) − 1 ≈ 8.4% a year. For the PME: the index would have grown the $10 million call to $10m × 1.08^5 = $14.69m, while the fund paid $15m. PME = 15.00 / 14.69 ≈ 1.02. The fund beat the market — but only just, by about 2 percent in wealth terms. A 1.50x multiple sounds respectable; the PME shows the edge over an index fund was almost nothing, because the market did most of the work.*

**4.** Go back to the worked example in section 3 (IRR 21.6%, TVPI 1.80x). The manager re-runs the fund with a subscription line that delays only the first $3.0 million call from year 0 to year 1. Nothing else changes. Roughly what happens to the IRR, and what happens to the TVPI? Which number should the LP trust, and why?

*Answer: The IRR rises to about 24.9 percent — roughly 330 basis points — because the clock on the first $3 million starts a year later while the exits are unchanged. The TVPI does not move at all: the same $10 million was called, the same $14 million distributed, the same $4 million NAV remains, so TVPI stays at 1.80x. The LP should trust the TVPI for the economics and treat the IRR as a timing measure the subscription line has distorted.*

## Next up

**48 | The Secondary Market: Buying and Selling Stakes in Funds** — now that you can judge a fund, what happens when an LP wants out early — and who buys a ten-year commitment halfway through?

---

*Papers cited: Kaplan & Schoar (2005), "Private Equity Performance: Returns, Persistence, and Capital Flows," Journal of Finance 60(4), 1791–1823; Harris, Jenkinson & Kaplan (2014), "Private Equity Performance: What Do We Know?" Journal of Finance 69(5), 1851–1882. Both verified by web search before publication.*
