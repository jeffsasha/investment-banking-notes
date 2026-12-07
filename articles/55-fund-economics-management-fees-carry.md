# 55 | Fund Economics: How Managers Get Paid — Management Fees, Carry, and the Distribution Waterfall

*Every fund you've read about in this series — the buyout fund in article 08, the LP picking a manager in article 53, the side letter in article 54 — runs on one contract: the manager gets paid a fee for showing up and a share of the profit for doing well. This article is about that contract. It looks boring. It decides almost everything.*

> **Learning goals.** After this article you can: (1) explain the two revenue streams of a fund manager — the management fee and carried interest — and why the split between them matters more than either one alone; (2) calculate a management fee before and after the investment period, including fee offsets; (3) work through a distribution waterfall step by step — return of capital, preferred return, catch-up, and the final split; (4) explain the difference between a European (whole-fund) and an American (deal-by-deal) waterfall, and why the difference ends in a clawback; (5) translate gross fund returns into net LP returns and see exactly where the gap goes.
>
> **Prerequisites.** Articles 08 (LBO analysis), 47 (fund performance metrics — IRR, MOIC, DPI), and 49 (fundraising). You should be comfortable with the idea that a fund is a ten-year pool of committed capital, not a pile of cash sitting in a vault.

## 1. The Two Revenue Streams: Salary and Bonus

Strip away the jargon and a fund manager — the **general partner**, or GP — gets paid like almost every professional with upside: a salary for doing the job, and a bonus for doing it well.

- The **management fee** is the salary. A percentage of the fund, charged every year whether the investments work or not. It pays rent, salaries, travel, and the analysts' bonuses. It arrives on schedule and it does not depend on performance.
- **Carried interest** — "carry" — is the bonus. A percentage of the fund's *profits*, paid only if the fund actually makes money above a minimum bar. The standard deal, repeated so often it has a nickname, is **"2 and 20"**: a 2% annual management fee and 20% of the profits.

That nickname hides the interesting question. In a 2-and-20 fund, which half matters more? The honest answer is: it depends entirely on how the fund performs. In a great fund, carry dwarfs the fee. In a mediocre fund, the fee is most of what the manager takes home — and the LPs pay it regardless. That asymmetry is the first thing to understand about fund economics, and it is not a small effect. Metrick and Yasuda (2010), studying 238 funds raised between 1993 and 2006, found that about two-thirds of a manager's expected revenue came from fixed components — fees that do not depend on performance. Keep that number in your head while you read the rest of this article: the "performance fee" business is, in expectation, mostly a fee business.

A few definitions before we start, because the waterfall below is unreadable without them:

- **Committed capital** is what LPs promise. **Called capital** (or contributed capital) is what they have actually wired in. A $500m fund might call only $450m in its first five years.
- **Invested capital** is called capital minus fees and expenses — the money that actually buys companies.
- The **limited partners (LPs)** supply ~99% of the capital. The GP supplies a small slice of its own, the **GP commitment**, usually 1–5% of the fund. It matters less as money than as a signal: the manager has skin in the game.
- The **preferred return** — the "pref" or hurdle rate, usually 8% a year — is the minimum return LPs must receive before the GP earns any carry at all.

## 2. The Management Fee: Simple Arithmetic, Careful Base

The management fee looks trivial — a percentage times a base — but the base changes over the fund's life, and that change is where the money moves.

**During the investment period** (typically the first five years, when the fund is buying companies), the fee is charged on **committed capital**. A $500m fund at 2% pays $10m a year. That is the expensive phase: the fund is charging fees on money it hasn't even called yet, let alone invested.

**After the investment period**, the fee base switches to **invested capital** — the cost of the deals still held — and often the rate steps down too. If that $500m fund invested $450m, a 2% fee on invested capital is $9m a year instead of $10m. As companies are sold, the base shrinks further. The fee fades as the fund winds down, which is exactly the point: the fee is meant to fund the work of *managing* a portfolio, and a smaller portfolio needs less management.

Three details that trip people up:

1. **Fees are paid out of capital calls.** LPs don't write a separate cheque for fees. The fund calls, say, $102m in a year — $100m to buy a company, $2m to pay the manager. That is why "invested capital" is always less than "called capital," and why gross returns always look better than net returns.
2. **Fee offsets.** GPs also charge the portfolio companies directly — transaction fees when a deal closes, monitoring fees while they own it. In the old days the GP kept those. Today, LPs typically require 100% of those fees to be **offset** against the management fee: if the GP collects a $1m monitoring fee from a portfolio company, the management fee it charges the fund falls by $1m. The LP is indifferent in theory; in practice, offsets are one of the most negotiated lines in a fund agreement, and a side letter (article 54) often improves an individual LP's offset terms.
3. **Fund expenses are separate.** The management fee is not the fund's only cost. Audit, legal, administration, and the cost of deals that *didn't* close ("broken-deal expenses") are charged to the fund on top of the fee. When an LP asks about "total expense," the fee is the headline, not the whole bill.

A quick sanity check on scale: a $500m fund at 2% on committed capital collects $10m a year for five years — $50m over the investment period alone, before a single company is sold. That is 10% of the fund. Every point of fee is a point of return the investments must earn back before LPs break even. This is why LPs care so much about fees, and why first-time managers — who cannot point to a track record — often accept a lower fee or a fee that steps down faster.

## 3. Carried Interest: The Bonus, With a Bar to Clear

Carry is 20% of the profits. That sentence is simple; the machinery behind it is not. The GP does not simply take 20% of whatever is left at the end. Distributions follow a strict order — the **distribution waterfall** — and the GP gets nothing until each earlier step is satisfied.

The standard European-style waterfall has four steps:

1. **Return of capital.** All distributions go to LPs until they have received back 100% of the capital they contributed.
2. **Preferred return.** Next, LPs receive the pref — typically 8% a year, compounded, on their contributed capital. The GP still gets nothing.
3. **GP catch-up.** Now the GP receives 100% of distributions until it has "caught up" — that is, until its carry equals 20% of *all* profits distributed so far (the pref plus the catch-up itself).
4. **The split.** Whatever remains is split 80/20 — 80% to LPs, 20% to the GP.

Why the catch-up? Without it, the GP would earn 20% of profits *above* the hurdle but 0% of the first 8% — its effective carry rate on total profit would be less than 20%. The catch-up fixes that: once it is complete, the GP has received exactly 20% of every dollar of profit distributed, including the pref. The formula is clean. If the pref paid to LPs is $P$ and the carry rate is $c$, the catch-up $C$ satisfies $C = c \times (P + C)$, so:

```math
C = P \times \frac{c}{1 - c}
```

At $c = 20\%$, the catch-up is $P \times 0.25$ — one quarter of the pref. That little piece of algebra is worth memorizing: it is the single most common calculation in fund accounting, and it is the step most people fumble.

One more nuance: the pref is calculated on **contributed capital**, compounded annually. If LPs contributed $100m and the fund runs five years, the pref is not $100m \times 8\% \times 5 = \$40m$. It is:

```math
\text{Pref} = \$100\text{m} \times \left(1.08^5 - 1\right) = \$100\text{m} \times 0.4693 = \$46.93\text{m}
```

Compounding adds almost $7m. People who do the simple-interest version understate the hurdle — and therefore overstate the carry.

## 4. European vs. American: When Does the GP Get Paid?

The waterfall above is the **European waterfall** (whole-fund): the GP earns no carry until *all* LPs have their capital and pref back across the *entire* fund. It is LP-friendly, and it is the standard in Europe and increasingly common in the US for first-time and mid-market funds.

The alternative is the **American waterfall** (deal-by-deal): carry is calculated and paid on each investment as it exits, without waiting for the whole fund to clear its hurdle. The GP gets paid earlier — sometimes years earlier — which is exactly why GPs prefer it and LPs resist it.

The catch is the **clawback**. Under a deal-by-deal waterfall, the GP can take carry on an early winner and later watch a loser erase the fund's overall profit. At the end of the fund's life, the totals are reconciled: if the GP received more carry than 20% of the fund's total profit, it must give the excess back. That repayment is the clawback, and it is enforced by an escrow — a portion of early carry is typically held back precisely because clawbacks are awkward, slow, and sometimes uncollectable when partners have already spent the money or left the firm.

Section 6 works a clawback example in full. For now, remember the trade-off in one line: the European waterfall makes the GP wait but never overpays; the American waterfall pays early but sometimes has to ask for the money back.

## 5. Worked Example: The Whole Machine, End to End

Time to put every piece together. One fund, one investment, five years, no shortcuts.

**The setup.** A fund with $100m of committed capital. Management fee 2% of committed capital during the five-year investment period. Carry 20%, pref 8% compounded, 100% GP catch-up, European waterfall.

**Step 0 — the calls.** Over five years the fund calls $100m: $10m of it pays management fees ($2m a year × 5 years), and $90m buys a single company.

**Step 1 — the exit.** In year 5 the company is sold for $180m. Total cash to distribute: $180m.

**Step 2 — return of capital.** The first $100m goes to LPs: their full contributed capital back. Remaining: $80m.

**Step 3 — preferred return.** The pref on $100m at 8% compounded for five years:

```math
\text{Pref} = \$100\text{m} \times (1.08^5 - 1) = \$100\text{m} \times 0.4693 = \$46.93\text{m}
```

All of it goes to LPs. Remaining: $\$80\text{m} - \$46.93\text{m} = \$33.07\text{m}$.

**Step 4 — GP catch-up.** The GP receives 100% until its carry is 20% of all profit distributed so far:

```math
C = \$46.93\text{m} \times \frac{0.20}{0.80} = \$46.93\text{m} \times 0.25 = \$11.73\text{m}
```

Remaining: $\$33.07\text{m} - \$11.73\text{m} = \$21.34\text{m}$.

**Step 5 — the split.** The remaining $21.34m is split 80/20: LPs receive $17.07m, the GP receives $4.27m.

**The tally.**

| | LPs | GP | Total |
|---|---|---|---|
| Return of capital | $100.00m | — | $100.00m |
| Preferred return | $46.93m | — | $46.93m |
| GP catch-up | — | $11.73m | $11.73m |
| Final 80/20 split | $17.07m | $4.27m | $21.34m |
| **Total** | **$164.00m** | **$16.00m** | **$180.00m** |

Check the carry: $16.00m is exactly 20% of the $80m total profit above returned capital. The waterfall did its job. And the GP's total economics: $10m of fees plus $16m of carry — $26m on a $100m fund.

**Gross vs. net, in one line each.** Gross, the investment doubled: $90m became $180m, a 2.00x multiple and a gross IRR of $2^{1/5} - 1 \approx 14.9\%$ a year. Net, the LP put in $100m and got back $164m: a 1.64x multiple and a net IRR of $1.64^{1/5} - 1 \approx 10.4\%$ a year. Fees and carry cost the LP about 4.5 percentage points of annual return in this strong scenario — and the cost is proportionally *worse* when returns are weaker, because the fee is charged regardless. That is the real price of the structure, and it is the number an LP should compute before committing, not after.

Notice also the timing: under this European waterfall, the GP received no carry at all until year 5. Five years of work, $10m of fees to keep the lights on, and the bonus arrives only at the exit. This is by design — the delay is the point.

## 6. The Deal-by-Deal Trap: A Clawback in Miniature

Now the same fund, but American-style, with two investments instead of one. Fees and hurdle aside for clarity — this is about the carry timing, not the pref math.

- The fund invests $50m in Company A and $50m in Company B.
- **Year 3:** Company A is sold for $110m — a $60m profit. Deal-by-deal, the GP takes 20% carry immediately: **$12m**.
- **Year 6:** Company B is sold for $40m — a $10m loss.

Fund totals: $100m invested, $150m returned, $50m of total profit. Correct total carry: 20% × $50m = **$10m**. But the GP already received $12m in year 3. The excess — **$2m** — must be clawed back.

Two things make clawbacks painful in practice. First, the $12m was taxed as income in year 3, and clawback provisions typically require repayment only of the *after-tax* amount, so the LP rarely recovers the full $2m. Second, by year 6 the people who received the carry may have left the firm. This is why LP agreements require a portion of deal-by-deal carry to sit in escrow, and why many LPs simply insist on the European waterfall instead. The extra years of waiting are cheaper than the argument at the end.

## 7. Why the Fee–Carry Split Drives Behaviour

Once you can compute both revenue streams, you can predict how a manager will behave — which is the real reason to learn this material.

- **Fees scale with fund size; carry scales with performance.** A manager choosing between raising a $2bn fund and a $1bn fund is choosing between roughly double the fee revenue and roughly double the work. The fee is certain; the carry is not. This is the quiet engine behind fund-size inflation, and the reason LPs ask hard questions when a successful $500m manager suddenly wants to raise $3bn.
- **Fees arrive early; carry arrives late.** In the first years of a fund, fees are the only revenue. A manager with three funds in their investment period simultaneously is collecting fees on all three — a fact that explains both the economics of large platforms and the LP complaint that managers are incentivised to raise the next fund before the current one has proven itself.
- **The hurdle changes risk appetite.** Below the 8% pref, carry is zero, so a manager sitting at a 6% fund return faces a strange incentive: a modest improvement earns nothing, while a big swing for the fences might clear the hurdle. Above the hurdle, the manager keeps 20 cents of every extra dollar — still a strong incentive to maximise value, but now shared with LPs. Neither zone is "wrong"; both are worth recognising when you read a track record.
- **The fee–carry split is negotiable, and it moves.** First-time funds often charge less than 2%, or accept a lower carry, because they have no track record to sell. Star managers charge 2% and 20% — or more, with tiered carry that rises if returns beat a higher bar. The direction of travel in recent years has been toward lower fees and more LP-friendly terms, because LPs got better at comparing them.

This is where the academic evidence bites. Metrick and Yasuda's finding — roughly two-thirds of expected manager revenue from fixed fees — means the "2 and 20" label understates how fee-driven the business is for the average fund. Carry is the headline; fees are the business. When you evaluate a fund, the fee is not a footnote to the return story. It *is* a large part of the return story, because it is charged in the years when the fund has not yet earned anything at all.

> **Further reading.** Metrick, A. & Yasuda, A. (2010). *The Economics of Private Equity Funds.* Review of Financial Studies, 23(6), 2303–2341. Using records on 238 funds raised from 1993 to 2006, they model expected manager revenue from fund contracts and find about two-thirds comes from fixed, performance-insensitive components, with sharp differences between venture and buyout funds. It is the paper to read if you want the numbers behind the intuition in this article.

## 8. What to Look For in a Fund Agreement

If you ever sit on either side of a fundraise — as an LP analyst (article 53) or at a manager — these are the terms that actually move the economics:

1. **Fee base and step-down.** Is the fee on committed or invested capital after the investment period, and does the rate fall? A fee that stays on committed capital forever is a red flag.
2. **Fee offsets.** What percentage of transaction and monitoring fees offsets the management fee? 100% is the LP-friendly standard now.
3. **Hurdle and catch-up.** Is the pref 8%? Is the catch-up 100% to the GP, or a slower split like 80/20? A slower catch-up leaves more for LPs.
4. **Waterfall type.** European or American? If American, is there an escrow and a real clawback obligation — and does it survive after partners leave?
5. **GP commitment.** 1% is the minimum that signals anything; 2–5% is where alignment starts to feel real. Watch whether the GP commitment is funded in cash or — a weaker variant — waived against future fees.
6. **Recycling.** Can the manager reinvest early exit proceeds instead of distributing them? Recycling lets a fund put more than 100% of commitments to work, which raises gross returns — and also raises total fees and carry.

None of these is a trick question. They are all just the fee and the carry, expressed in six different places. Learn to compute the waterfall and you can price any of them.

---

## Common Misconceptions

- **"Carry is 20% of the fund's total return."** No — 20% of the *profit above returned capital and the hurdle*. In the worked example the fund returned $180m on $100m, but carry was $16m, not $36m. The return of capital and the pref come first.
- **"The management fee is 2% of the money invested."** Only after the investment period, and even then on invested capital — which shrinks as exits happen. During the investment period it is 2% of *committed* capital, which is a larger number and includes money not yet called.
- **"A European waterfall is always better for LPs."** Usually, but not by magic: it delays the GP's carry, which is LP-friendly, but it can also delay *distributions* in structures where the GP's catch-up gates interim payouts. The protection is real; the mechanism is timing, not generosity.
- **"If the fund makes money, the GP makes carry."** Not unless it clears the hurdle. A fund that returns 1.35x over five years may pay no carry at all if the 8% pref was never met — the fee is still charged, though.
- **"Clawbacks mean LPs always get overpaid carry back."** In theory. In practice the clawback is usually after-tax, sometimes capped, and occasionally uncollectable. Escrow provisions exist precisely because the clawback itself is unreliable.

## Test Yourself

**Q1.** A $200m fund charges a 2% management fee on committed capital during its five-year investment period. How much does it collect in fees over that period, and how much capital is left to invest?
*A1. $200m × 2% = $4m a year, so $20m over five years. That leaves $180m to invest — fees consume 10% of commitments before a single deal closes.*

**Q2.** In the worked example in section 5, why is the GP's total carry exactly $16m — and why is that the right number, not a coincidence?
*A2. Total profit above returned capital is $180m − $100m = $80m, and 20% of $80m is $16m. The waterfall's four steps — return of capital, pref, catch-up, split — are engineered so that, once the hurdle is cleared, the GP ends up with exactly the carry rate applied to all profit. The catch-up is the step that makes the arithmetic come out right.*

**Q3.** A fund uses a deal-by-deal (American) waterfall. Deal A makes $40m of profit and the GP takes $8m of carry in year 2. Deal B then loses $30m. What is the correct total carry, and what happens next?
*A3. Total fund profit is $40m − $30m = $10m, so correct total carry is 20% × $10m = $2m. The GP already received $8m, so $6m must be clawed back — typically after tax, and typically from an escrow account if one was set up. Under a European waterfall this could not have happened, because no carry would have been paid until the whole fund cleared its hurdle.*

**Q4.** A $100m fund charges 2% on committed capital for five years (so $10m of fees), invests the remaining $90m, and exits everything for $135m — a 1.50x gross multiple on invested capital. Does the GP earn any carry? What is the LP's net multiple?
*A4. No carry. Total profit above contributed capital is $135m − $100m = $35m, but the pref alone is $100m × (1.08⁵ − 1) = $46.93m — the fund never clears its hurdle, so the waterfall stops at the pref step and the GP gets nothing beyond fees. The LP receives all $135m, a net multiple of 1.35x on $100m contributed. A fund can look profitable gross and still pay zero carry: the hurdle is a real bar, not a formality.*

---

*Next up — **56 | The J-Curve: Why Great Funds Look Terrible in Year Three**: fees go out first, exits come later, and the shape that panics every first-time LP.*
