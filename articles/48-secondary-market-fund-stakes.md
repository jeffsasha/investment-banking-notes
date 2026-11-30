# 48 | The Secondary Market: Buying and Selling Stakes in Funds

*You commit to a private equity fund for ten years. In year six, something changes — your board wants the allocation down, or you need cash, or you have simply lost faith in the manager. There is no stock exchange to sell on. There is no "sell" button. But there is a market — a quiet, negotiated, handshake-heavy one — where someone will buy your place in line. This article is about that market: who sells, who buys, and why the price is almost never the number on the statement.*

> **Learning goals.** After this article you can: (1) explain what a secondary transaction is and what exactly changes hands — the NAV *and* the unfunded commitment; (2) price a stake as a percentage of NAV and compute the buyer's MOIC and IRR from the cash flows; (3) explain why stakes usually sell at a discount to NAV, and when they sell at a premium; (4) distinguish LP-led, GP-led, and structured secondaries, and connect GP-led deals back to continuation funds; (5) read the research on what secondary buyers actually earn — and what sellers give up.
>
> **Prerequisites.** Article 08 (LBO) for fund structure, committed capital, and capital calls; article 42 (continuation funds) for GP-led deals; article 44 (fund finance) for subscription lines; article 47 (fund performance metrics) for NAV, DPI, TVPI, IRR, and PME.

## 1. The Idea in One Paragraph

A private equity fund is a ten-to-twelve-year commitment, and commitments are easy to make and hard to keep. A pension fund's allocation drifts over target; an endowment needs cash for a building; a bank's regulator changes the rules; a family office simply changes its mind. In the public market, you would sell the shares and move on. In private equity, there is no market — until you build one. The **secondary market** is where an existing investor (the seller) transfers its whole position in a fund — its share of the portfolio *and* its obligation to fund the remaining capital calls — to a new investor (the buyer), at a negotiated price, with the fund manager's consent. The price is almost always quoted as a percentage of **NAV** (net asset value): "88 percent of NAV" means the buyer pays 88 cents for each dollar of the seller's stated account value. The discount is the price of illiquidity, and the whole market exists because that price is worth paying — in both directions.

## 2. Why Would Anyone Sell a Good Fund?

The first instinct is to assume the seller knows something bad. Sometimes that is true. But most secondary sales have nothing to do with the fund at all. The common reasons:

**The denominator effect.** This is the big one, and it is pure arithmetic. Suppose a pension fund targets 10 percent of its portfolio in private equity. Then the public markets fall 20 percent while the private portfolio is marked roughly flat — private valuations move slowly, which is a feature until it is not. Suddenly private equity is 12 or 13 percent of a smaller portfolio, over target, and the fund *must* sell something to get back to 10 percent. It sells not because the funds are bad, but because the denominator shrank. The 2008 crisis and the 2022 drawdown both produced waves of exactly this selling.

**Rebalancing and strategy changes.** An LP decides to exit a strategy — say, venture capital — or to consolidate from forty managers to fifteen. Selling fund stakes is faster than waiting a decade for the funds to wind down, and it frees the team to focus on the managers that remain.

**Liquidity needs.** Endowments fund budgets; insurers pay claims; a corporate pension faces a contribution holiday ending. Cash today can be worth more than a larger sum spread over four years, especially when the alternative is selling public equities at a bad moment.

**Manager disappointment — the honest reason.** Sometimes the seller *has* lost faith: the fund is underperforming, the team has turned over, the strategy has drifted. This is the sale buyers worry about most, because it carries information. A seller exiting a fund in year three, before any exits, is sending a different signal than a pension fund trimming an overweight allocation in year eight.

**Regulation.** Banks under capital rules and insurers under solvency regimes sometimes find that holding fund stakes has become punitively expensive in capital terms. The Volcker Rule's restrictions on banks holding private equity stakes produced a wave of secondary sales in the early 2010s.

Notice what these reasons have in common: in four cases out of five, the seller is selling because of *its own* circumstances, not because the fund is broken.

## 3. What Exactly Changes Hands

This is the part people get wrong, so slow down. A secondary sale is not a sale of shares. There are no shares. What the buyer acquires is a **bundle of three things**:

1. **The seller's share of the fund's existing investments**, valued at the NAV on the statement — the companies the fund already owns, marked at the manager's estimate of their value.
2. **The seller's obligation to fund the remaining capital calls** — the unfunded commitment. If the seller committed $14 million, $10 million has been called, and $4 million has not, the buyer steps into the $4 million obligation. The buyer does not get to choose whether to fund it; the fund will call it when it calls it.
3. **The seller's right to all future distributions** from the fund — every dollar the remaining portfolio eventually returns.

The seller, in exchange, receives a lump sum today and walks away: no more capital calls, no more distributions, no more quarterly letters. The fund itself does not change — the same manager, the same portfolio, the same remaining life. Only the name on the capital account changes.

Three mechanics govern the transfer. First, **GP consent**: the fund's partnership agreement almost always requires the manager's approval before an interest can transfer. The GP wants to know who its new partner is, and it will not approve a buyer it considers unsuitable — a competitor, a litigious investor, or someone who cannot fund the remaining calls. Second, **right of first refusal (ROFR)**: some agreements give the GP or the other LPs the right to match the buyer's price and take the stake themselves. Third, the **transfer documents**: the buyer signs up to the original partnership agreement, including the fee terms and the remaining commitment, as if it had been there from the start.

## 4. The Worked Example: Buying a Stake at 88 Cents on the Dollar

Run the numbers on one transaction, by hand. You are the buyer — a secondary fund.

**The stake.** Six years ago, a pension fund committed $14 million to a buyout fund. $10 million has been called; $4 million remains unfunded. Its share of the fund's NAV — the stated value of its slice of the remaining portfolio — is **$10 million**. The fund has four years left to run.

**The price.** You agree to pay **88 percent of NAV**, or **$8.8 million**, and you assume the $4 million of unfunded commitment. The seller gets $8.8 million in cash today and walks away.

**The future.** Over the next four years, the fund calls the remaining $4 million ($2 million in year 1, $2 million in year 2) and distributes a total of $18 million as it sells the portfolio ($4 million in year 2, $6 million in year 3, $8 million in year 4). Your cash flows, as the buyer, are:

| Year | Capital calls | Distributions | Net cash flow |
|---|---|---|---|
| 0 | — | — | −$8.8m (purchase price) |
| 1 | $2.0m | — | −$2.0m |
| 2 | $2.0m | $4.0m | +$2.0m |
| 3 | — | $6.0m | +$6.0m |
| 4 | — | $8.0m | +$8.0m |
| **Total** | **$4.0m** | **$18.0m** | |

Your total outlay is $8.8 million plus $4.0 million of calls — **$12.8 million**. Your total receipts are **$18.0 million**. So:

```math
\text{MOIC} = \frac{\$18.0\text{ million}}{\$12.8\text{ million}} \approx 1.41\text{x}
```

```math
\text{Profit} = \$18.0\text{m} - \$12.8\text{m} = \$5.2\text{ million}
```

**IRR** is the rate $r$ that makes the net present value of these flows zero:

```math
0 = -8.8 - \frac{2.0}{(1+r)} + \frac{2.0}{(1+r)^2} + \frac{6.0}{(1+r)^3} + \frac{8.0}{(1+r)^4}
```

Try $r = 13\%$. The discount factors are 0.885, 0.783, 0.693, and 0.613:

```math
\text{NPV at 13\%} = -8.80 - 1.77 + 1.57 + 4.16 + 4.91 = +\$0.06\text{ million}
```

Try $r = 13.5\%$:

```math
\text{NPV at 13.5\%} = -8.80 - 1.76 + 1.55 + 4.10 + 4.82 = -\$0.09\text{ million}
```

So the buyer's IRR is about **13.2 percent**, with a 1.41x multiple. That is a good return for a diversified, late-life portfolio with only four years of remaining risk — and it comes mostly from the discount, not from the fund being extraordinary. Here is the proof: run the same flows at full NAV — pay $10.0 million instead of $8.8 million, everything else unchanged. The IRR falls to about **9.4 percent**. The 12 percent discount to NAV is worth roughly **380 basis points** of IRR. That is the whole business model of a secondary buyer in one number: buy the same cash flows cheaper, and the return appears.

**The seller's side of the same trade.** If the seller had held on, it would have received $18 million and paid $4 million of calls — $14 million net, spread over four years. Selling converts that into $8.8 million today. Discount those future net flows at 10 percent and their present value is about $9.8 million. So the seller gave up roughly $1.0 million of present value — about 10 percent — for immediate cash and certainty. Whether that is foolish or sensible depends entirely on why it is selling. For a pension fund forced to rebalance by its own rules, $1.0 million is the cost of compliance, and it is cheap. For an LP that simply got impatient, it is an expensive lesson in the cost of illiquidity.

## 5. The Deal Menu: LP-Led, GP-Led, and Structured

Not all secondaries look like the example above. The market has three broad families.

**LP-led transactions** are the classic form: an individual LP sells its stake, or a portfolio of stakes across many funds, to a secondary buyer. A single-fund stake is a one-off negotiation. A portfolio sale — twenty fund positions at once — is usually run as an auction by an adviser, with several secondary funds bidding on the whole portfolio. The seller gets a single price for the bundle; the buyer gets instant diversification. Most of the volume in the market, and all of the example in section 4, is LP-led.

**GP-led transactions** flip the initiator: the manager itself organises the deal. The best-known form is the **continuation fund**, covered in article 42 — the GP moves one or more prized assets out of an ageing fund into a new vehicle, offers existing LPs the choice of cashing out or rolling in, and brings in secondary buyers to fund the purchase. There are also **tender offers**, where the GP invites all LPs to sell some or all of their interests at a stated price, and **strip sales**, where the GP sells a slice of every LP's position — say, 10 percent of each commitment — to a buyer, giving every LP partial liquidity at once. GP-led deals are the fastest-growing part of the market, because they solve the GP's problem (a great asset trapped in an expiring fund) and the LPs' problem (no exit) at the same time. They also carry the sharpest conflicts: the GP is effectively on both sides of the price, which is why the fairness procedures — independent valuation, LP advisory committee approval, the roll-or-cash election — matter so much.

**Structured secondaries** are the bespoke corner. A **preferred equity** deal lets an LP (or a fund) borrow against its portfolio: the lender gets a preferred return and first claim on distributions, and the borrower keeps the upside above that — liquidity without selling. A **NAV loan** does the same thing at the fund level, which is why it appeared in article 44. And a **fund restructuring** can re-cut a whole fund's economics — extending its life, resetting fees — in exchange for giving existing LPs an exit. These are smaller in number but growing, because they let sellers keep the upside they believe in while solving the cash problem that forced them to the table.

## 6. Why NAV Is Not the Price

If the NAV is $10 million, why does anyone pay $8.8 million for it? Four reasons, and they stack.

**The NAV is stale.** Private companies are valued quarterly, by the manager, using comparables and models — not by a market clearing price. A NAV dated September 30 may not reflect what happened in October, and the buyer knows it. The discount is, in part, a haircut for the age of the information.

**Adverse selection.** The seller knows more about the fund than the buyer does. It has read every quarterly letter, attended every annual meeting, watched the team. If it is selling, the buyer has to ask why — and the rational response to "I don't know why they're selling" is to pay less. This is the classic lemons problem, and it is the deepest reason discounts exist: the price must be low enough that the buyer still profits even if the seller's private information is worse than the public information.

**The unfunded commitment is a liability, not an asset.** The buyer is not just buying $10 million of value; it is signing up to wire $4 million more, on the fund's schedule, into companies it did not choose. In a downturn, those calls arrive exactly when cash is scarcest. The buyer prices that obligation — and the buyer with the strongest balance sheet, who can fund calls in bad times, can afford to pay the most.

**The J-curve has not finished.** A stake in a six-year-old fund has already survived the J-curve's dip; its remaining companies are closer to exit, and the discount is modest. A stake in a two-year-old fund is mostly blind pool — capital called, little returned, valuations at cost, years of fees still to come. Discounts on young funds run far deeper, which is why most secondary volume concentrates in funds four to nine years old, where the portfolio is visible and the remaining life is short.

There is a counterweight, and it has been pulling the other way for a decade: competition. As more secondary funds raised more capital, bidding for the same stakes, discounts narrowed. In the strongest markets, high-quality stakes in popular funds now trade at or even above NAV. Which brings us to the research — because the question "is the discount a bargain or a trap?" has an empirical answer.

## 7. What the Research Says

The cleanest evidence comes from Nadauld, Sensoy, Vorkink, and Weisbach (2019), who obtained transaction data from a leading secondary intermediary covering 2006 to 2014. Their findings are the closest thing the market has to ground truth.

First, **most transactions happen at a discount, and the average discount was 13.8 percent of NAV** across their full sample. But the average is pulled up by very young funds sold during the financial crisis and very old funds sold after it. For the most common transaction — a stake in a fund four to nine years old — the average discount was about **9 percent**. That is close to the 12 percent in our worked example, which is reassuring: the example is representative, not extreme.

Second, **buyers outperform sellers by about five percentage points a year, market-adjusted**. Measured by public market equivalent, buyers averaged a PME of 1.023 against sellers' 0.976. The gap is the liquidity premium: flexible buyers earn returns by supplying liquidity to investors who need to exit. The sellers are not irrational — they are paying for something they value more than the return: cash, compliance, or a cleaner portfolio. But the price of that liquidity is real, and it is roughly five points a year.

Third, the discount is **bigger for smaller funds and smaller transactions** — where information is scarcer and the buyer's cost of learning is spread over less capital. It is also bigger when the seller is under pressure. The pattern is exactly what the lemons logic predicts: where the buyer knows least, it pays least.

The market has grown enormously since that sample period. Global secondary volume reached a record of roughly **$160 billion in 2024** — about $89 billion LP-led and $71 billion GP-led — up from barely $5 billion in 2003. LP-led pricing in 2024 averaged around 94 percent of NAV, the tightest in years, as record secondary fundraising met a flood of sellers. Discounts shrink as buyers multiply and selling a fund stake becomes a routine portfolio tool rather than a distress signal. But the structure of the trade has not changed. The buyer is still paying for someone else's illiquidity, and the seller is still paying for its own exit.

## 8. Common Misconceptions

**"A discount to NAV means the fund is in trouble."** Usually it does not. Most sellers are rebalancing, meeting a liquidity need, or exiting a strategy — not fleeing a bad fund. The discount compensates the buyer for illiquidity, stale valuations, and the unfunded commitment, not for a broken portfolio. A discount on a *young* fund is more informative than a discount on a mature one, because the buyer knows less about what it is buying.

**"NAV is the value, so anything below NAV is a bargain."** NAV is the manager's estimate, not a market price. It is unaudited in the economic sense — no buyer has ever validated it with cash. A 12 percent discount to an overstated NAV can still be an overpayment. The buyer's job is to underwrite the *companies*, not the NAV: what would these businesses fetch in a sale, and when?

**"Secondaries are a distressed market."** That was true in the early 2000s, when the market was small and sellers were mostly in trouble. It is not true now. A $160 billion market with competitive auctions, GP-led tenders, and pricing at 94 percent of NAV is a mainstream liquidity tool. The distressed corner still exists — it is just no longer the whole market.

**"The buyer gets the seller's track record."** No — the buyer gets the seller's *future* cash flows, not its past. The seller's DPI, its IRR, its history with the fund: all irrelevant to the buyer except as evidence about the portfolio. What matters is what the remaining companies are worth and when they will sell. The buyer is underwriting the future, and paying a price set against the past.

**"A premium to NAV means the buyer overpaid."** Not necessarily. A stake can be worth more than NAV: the NAV may be stale and conservative, the fund may hold a company about to exit at a large gain, or the buyer may value access to a closed, top-quartile manager more than the arithmetic of the statement. Premiums appear most often in competitive auctions for the best funds — and in GP-led tenders, where the GP sets a price designed to be accepted. The question is never "premium or discount?" but "what is the portfolio actually worth, and what return does this price imply?"

## 9. Test Yourself

**1.** A stake has a NAV of $20 million and $6 million of unfunded commitment. A buyer pays 90 percent of NAV and assumes the commitment. Over the next four years the fund calls the full $6 million ($3 million in year 1, $3 million in year 2) and distributes $30 million ($12 million in year 3, $18 million in year 4). What is the buyer's total outlay, total receipts, MOIC, and approximate IRR?

*Answer: The purchase price is 0.90 × $20m = $18m. Total outlay is $18m + $6m of calls = $24m. Total receipts are $30m. MOIC = $30m / $24m = 1.25x, and the profit is $6m. The IRR solves −18 − 3/(1+r) − 3/(1+r)² + 12/(1+r)³ + 18/(1+r)⁴ = 0, which gives roughly 7.2 percent a year. Notice how different this looks from the worked example: a 10 percent discount sounds similar to a 12 percent discount, but this fund's exits are back-loaded and its multiple is thinner, so the IRR is much lower. The discount is only half the story — the timing and size of the exits do the rest.*

**2.** A stake in a top-quartile buyout fund, five years old, sells at 103 percent of NAV — a premium. Give two reasons a rational buyer might pay above NAV, and one reason it might still be a mistake.

*Answer: First, the NAV may be stale and conservative — the fund's companies may have grown since the last valuation, or a portfolio company may be in a sale process at a price well above its carrying value, so the "true" NAV is higher than the statement. Second, access: the manager is closed to new investors, and the stake is the only way in — the buyer is paying for the relationship and the option on the manager's next fund, not just the current portfolio. It could still be a mistake if the premium was set by auction fever rather than underwriting — if three bidders chased the same scarce stake, the winner may have paid for the privilege of winning, and the return at 103 percent of an optimistic NAV can be thinner than a discounted stake in an ordinary fund.*

**3.** Two stakes are for sale. Stake A is in a fund two years old, NAV $10 million, unfunded commitment $8 million. Stake B is in a fund seven years old, NAV $10 million, unfunded commitment $1 million. Both are offered at 85 percent of NAV. Which discount is the better deal for the buyer, and why is the headline price misleading?

*Answer: Stake B is the better deal at the same headline price. Stake A is mostly blind pool: its NAV is close to cost, its portfolio is unproven, and the buyer must still fund $8 million — 80 percent of the NAV — into investments it did not choose, over years when the J-curve is still dipping. Stake B's portfolio is mature, its remaining life is short, and only $1 million of calls remain, so the buyer is mostly buying realised value. The headline "85 percent of NAV" hides the fact that the buyer of Stake A is committing $8.5 million plus $8 million of future calls ($16.5 million total) for $10 million of stated value, while the buyer of Stake B commits $8.5 million plus $1 million ($9.5 million). Same percentage, very different exposure.*

**4.** In a GP-led continuation fund, the GP offers existing LPs a choice: take cash now, or roll your interest into the new vehicle. A secondary buyer funds the cash elections. Who initiated this deal, who sets the price, and why do LPs who roll in still need to scrutinise it?

*Answer: The GP initiated it — that is what makes it GP-led rather than LP-led. The price is typically set by the GP with an independent valuation and the secondary buyer's bid, and approved by the LP advisory committee; the LPs do not set it themselves. LPs who roll in still need to scrutinise it because the GP sits on both sides: it is the seller of the asset (from the old fund) and the buyer (into the new fund), and it earns fresh fees and fresh carry in the new vehicle. Rolling LPs should ask whether the valuation is fair, whether the new fee terms are genuinely reset, and whether the asset is being held because it is still compounding — or because the GP wanted a second bite of carry. The election is only meaningful if the price is honest.*

## Next up

**49 | Fund Economics: Management Fees, Carry, and the Distribution Waterfall** — you can now judge a fund and trade a stake in one. But how does the manager actually get paid — the 2 percent, the 20 percent, the hurdle, the catch-up, and the waterfall that decides who gets each dollar, in which order?

---

*Papers cited: Nadauld, T., Sensoy, B., Vorkink, K., & Weisbach, M. (2019). "The Liquidity Cost of Private Equity Investments: Evidence from Secondary Market Transactions." Journal of Financial Economics 132(1), 158–181. Market volume figures: Evercore FY 2024 Secondary Market Review and Jefferies 2024 Global Secondary Market Review, as reported in 2025. All citations verified by web search before publication.*
