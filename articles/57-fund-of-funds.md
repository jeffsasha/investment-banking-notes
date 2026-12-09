# 57 | Fund of Funds: Paying Two Layers of Fees — and When It's Worth It

*In article 56 you sat through the J-curve of a single fund: three years of statements that said you were losing money, then the exits arrived. Now imagine you are not an LP in one fund but an LP in a fund that owns twenty funds. You have just hired a manager to pick managers. This article is about that second layer — what it costs, what it buys, and the uncomfortable evidence that in buyouts it usually costs more than it buys.*

> **Learning goals.** After this article you can: (1) explain what a fund of funds is and how it differs from investing directly in a fund; (2) work through the double-fee arithmetic — management fee and carry at both layers — and state exactly what the second layer costs in multiple and in IRR; (3) name the four things the second layer is supposed to buy (diversification, access, vintage smoothing, administration) and judge each one honestly; (4) summarise the academic evidence on whether funds of funds beat direct investing, and why the answer differs between buyout and venture capital; (5) decide, for a given investor, whether a fund of funds is worth it — and what questions to ask before committing.
>
> **Prerequisites.** Articles 47 (fund performance metrics — IRR, MOIC, DPI, TVPI, PME), 55 (fund economics — management fees, carry, and the waterfall), and 56 (the J-curve). You should be comfortable with the idea that a fund charges roughly 2% a year and 20% of the profit, and that an LP's money goes out in calls and comes back in distributions years later.

## 1. A Fund That Buys Funds

A **fund of funds** (FoF) is a fund whose portfolio is other funds. It does not buy companies. It writes cheques to buyout funds, venture capital funds, sometimes growth or distressed funds, and those funds write cheques to companies. You, the LP, sit one level further from the actual businesses than you did in article 55 — and you pay one more manager for the privilege.

The structure exists because direct fund investing has a minimum ticket problem. A serious buyout fund typically asks for a minimum commitment of $5 million to $10 million, and the best-known funds ask for more. An investor with $20 million who wants a diversified private equity programme — say, twenty funds across vintages, strategies, and geographies — would need $100 million to $200 million to do it directly. A fund of funds solves the arithmetic: it pools $200 million from a hundred investors, and each investor's $2 million buys a slice of twenty or thirty underlying funds. The minimum drops to $250,000 or $1 million, and the diversification that was unaffordable becomes affordable.

There are two main flavours, and they behave differently:

- **Primary FoFs** commit to new funds as they are raised, the way a direct LP would. They live through the full J-curve of every underlying fund, and their own J-curve is the average of twenty J-curves (more on that in section 4).
- **Secondary FoFs** buy existing LP interests in funds that are already partway through their lives (article 48). They skip the fee-heavy early years and step in just as distributions start — which is attractive, but means they pay a price that reflects it, and they inherit someone else's manager choices.

A third, newer flavour is the **evergreen or listed FoF**, which has no fixed ten-year life and lets investors redeem periodically. It solves the liquidity problem, but a fund that must keep cash available for redemptions cannot be fully invested in ten-year illiquid funds, so it carries a cash drag — and the returns show it.

The question that matters is not whether the structure is clever. It is whether the second layer of fees earns its keep. To answer that, you have to do the arithmetic first, because the arithmetic is worse than most people guess.

## 2. The Double Fee: Worked Example

Here is the whole cost of the second layer, in one table, with every number visible.

**The setup.** You commit $100 to a fund of funds. The FoF commits it across ten underlying buyout funds. Each underlying fund charges the standard terms from article 55: a 2% annual management fee on committed capital, and 20% carried interest on profits above an 8% preferred return. The FoF charges 1% a year on committed capital and 10% carry on its own profits above an 8% hurdle. The underlying funds, taken together, double the money gross of fees: $100 of invested capital becomes $200 of proceeds over ten years. Two simplifications, stated openly: I charge both layers' management fees on committed capital for the full ten years (in reality fees step down after the investment period, so this slightly overstates the fee bill), and I assume the 8% hurdles are cleared, so carry is charged on all of the profit net of fees.

| Step | Calculation | Amount |
|---|---|---|
| Gross proceeds from underlying funds | $100 invested, 2.00x gross | $200.00 |
| Underlying management fees | 2% × $100 × 10 years | −$20.00 |
| Underlying carry | 20% × ($200 − $100 − $20 profit) | −$16.00 |
| **Net to the FoF** | $200 − $20 − $16 | **$164.00** |
| FoF management fee | 1% × $100 × 10 years | −$10.00 |
| FoF carry | 10% × ($164 − $100 profit) | −$6.40 |
| **Net to you, the LP** | $164 − $10 − $6.40 | **$147.60** |

Read the table in three ways, because each one tells you something different.

**As a multiple.** A direct investor in the same underlying funds ends with 1.64x. You end with 1.48x. The second layer cost you 0.16x — sixteen cents on every dollar you committed — before it bought you anything. On a $10 million commitment, that is $1.64 million handed to the FoF manager.

**As an IRR.** A 1.64x multiple over ten years is an IRR of about 5.1% (since $1.64^{1/10} - 1 \approx 0.051$). A 1.48x multiple is about 4.0% ($1.476^{1/10} - 1 \approx 0.040$). The second layer costs roughly **1.1 percentage points of IRR per year, every year, for ten years**. That is the number to carry into every FoF pitch meeting: the manager has to add more than a point a year, net of everything, just to break even against your doing the same thing directly.

**As a share of the profit.** The underlying funds generated $100 of gross profit. The two layers of managers took $52.40 of it — $36 at the fund level, $16.40 at the FoF level. You kept $47.60. More than half the profit went to managers. That is not a typo and it is not an unusually greedy fee schedule: it is what 2-and-20 plus 1-and-10 does to a 2.00x gross return. The fee share gets worse when gross returns are lower, because the management fees are charged regardless — if the underlying funds had only returned 1.50x gross, the two layers would have taken roughly two-thirds of the profit. Fees are a fixed claim on an uncertain return, and the second layer makes the fixed claim bigger.

Two footnotes before you conclude the FoF is a scam. First, the 1% FoF fee in my example is on the high side for a large institutional FoF — many charge 0.5% to 0.75%, and some charge no carry at all. Run the same table with a 0.5% fee and no carry and the second layer costs about $5, not $16.40, and the IRR drag falls to roughly 0.5 points. The fee schedule matters enormously, and it is negotiable — large LPs routinely negotiate the FoF fee down, which is itself a reason the biggest investors rarely use FoFs at all. Second, the table assumes you *could* invest directly in the same funds. Often you could not, which is the whole point of section 4. The cost is only a cost if the alternative was available to you.

## 3. What the Second Layer Is Supposed to Buy

A FoF manager pitching you will make four claims. Each one is partly true. Here they are, with the honest version of each.

**Claim one: diversification.** A single buyout fund holds ten to fifteen companies. One bad deal can cost you a fifth of the fund. A FoF holding twenty funds holds two to three hundred companies, and the idiosyncratic risk — the risk that one specific company blows up — mostly washes out. The maths is the familiar portfolio rule: if each fund's return has an idiosyncratic volatility of $\sigma$, a portfolio of $n$ uncorrelated funds has idiosyncratic volatility of roughly $\sigma / \sqrt{n}$. With twenty funds, that is about 22% of the single-fund level — a reduction of nearly four-fifths. The catch is the word *uncorrelated*. Funds in the same vintage year buy companies in the same credit environment and sell them into the same exit market, so their returns move together more than the textbook formula assumes. Diversification across funds in the same vintage is real but modest; diversification across *vintages* is where the risk reduction actually lives, because a 2019 fund and a 2023 fund faced different entry prices. A FoF that spreads commitments across five vintage years genuinely smooths the outcome. A FoF that piles into one hot vintage does not, however many funds it holds.

**Claim two: access.** The best-performing funds are usually closed to new investors. Kaplan and Schoar (2005), studying 746 funds, found that performance persisted across a manager's successive funds — a top-quartile manager's next fund was likely to be top-quartile again. That persistence is exactly what makes access valuable and exactly what makes it scarce: everyone wants into the persistent outperformers, so they raise their next fund from existing LPs in a week and never take a meeting with you. A FoF that has been an LP in those funds for twenty years gets the allocation; you, on your own, do not. This is the strongest argument for a FoF, and it is the only one that can plausibly be worth 1.1 points of IRR — *if* the FoF actually has the access it claims. The test is simple: ask which underlying funds are closed to new investors and what share of the FoF's portfolio they represent. If the answer is mostly funds that would take your cheque directly, you are paying for access you do not need.

**Claim three: a smoother J-curve.** From article 56: a single fund's value dips below what you paid in for years, then climbs. A FoF holds funds of different ages — some in year two of their dip, some in year eight distributing — so the dips and climbs partly cancel. The FoF's own J-curve is shallower and shorter than any single fund's. For an investor who reports to a board or an investment committee, that smoothness has real value: nobody has to explain a −9% interim IRR. But notice what smoothing does not do: it does not change the total return. Paying 1.1 points of IRR a year for a smoother path is a legitimate choice — pension funds do it deliberately — but recognise it as a choice about comfort, not about return.

**Claim four: administration.** Running a direct private equity programme means diligence on dozens of managers, negotiating side letters (article 54), tracking capital calls from twenty GPs, handling tax reporting across jurisdictions, and monitoring valuations. A small endowment or a family office with two investment staff cannot do that well. A FoF does it for them, at scale. This is the least glamorous claim and the most honest one: for a small investor, the alternative to a FoF is not a well-run direct programme, it is no private equity programme at all, or a badly run one. The fee buys competence you do not have in-house.

## 4. What the Evidence Actually Says

The claims above are arguments. The evidence is a study, and it is unusually clean, because it uses the same Burgiss cash-flow data behind the direct-fund results in articles 47 and 53.

Harris, Jenkinson, Kaplan, and Stucke (2018) studied roughly 300 funds of funds, vintages 1987 to 2007, and benchmarked them two ways: against public equity markets, using the public market equivalent (PME) from Kaplan and Schoar (2005), and against portfolios of direct funds. Their findings split sharply by strategy, and the split is the most important fact in this article:

- **Buyout FoFs beat public markets, but lose to direct buyout funds.** After all fees, buyout FoFs delivered returns equal to or above the S&P 500 — a PME above 1.0 — so the asset class still earned its keep. But they underperformed portfolios of direct buyout funds, net of fees, by a meaningful margin. The fee drag was real, and manager selection skill at the FoF level did not offset it in buyouts. In plain terms: the FoF managers were not picking buyout funds well enough to pay for themselves.
- **Venture capital FoFs roughly matched direct VC funds.** The average VC FoF performed on a par with direct venture investing. The interpretation the authors offer is access: venture returns are far more dispersed than buyout returns — a handful of funds capture most of the gains — and the top venture funds are the hardest to get into. A VC FoF that can get into the funds you cannot is worth its fee in a way a buyout FoF, fishing in a less dispersed pond, is not.

Two related findings sharpen the picture. Fang, Ivashina, and Lerner (2015) studied large institutions that tried to skip the intermediaries entirely and invest directly in deals. Solo direct investments outperformed fund benchmarks, but co-investments — deals done alongside a fund — underperformed the very funds they co-invested with, apparently because managers offered their LPs the deals they least wanted to keep. The lesson generalises: cutting out an intermediary only helps if you can solve the information problem the intermediary was solving.

Second, the dispersion point from Kaplan and Schoar (2005) cuts both ways for FoFs. Persistence means that picking the right managers matters enormously — the gap between top- and bottom-quartile funds is several points of IRR a year. A FoF that picks well earns its fee many times over; a FoF that picks the median fund charges you for the privilege of owning the median. The trouble is that FoF performance itself persists too, and there is no cheap way to know in advance which FoF is the good picker. You are making a manager-selection bet one level up, with less information than the FoF manager has about its own funds.

One more piece of evidence, from the fundraising side: the FoF share of private equity commitments has been shrinking for years, as large LPs built in-house teams and went direct. That is not proof that FoFs are bad — small investors still need them — but it is a market verdict on who the product is for. The investors who can afford to go direct, increasingly do.

## 5. When It Is Worth It — and When It Is Not

Put the arithmetic and the evidence together and the decision rule is fairly crisp. A fund of funds is worth its fee when at least one of these is true:

1. **You are too small to diversify directly.** If your private equity allocation is $5 million to $25 million, you can buy one or two funds directly. One fund is a concentrated bet on one manager, one vintage, one strategy. A FoF turns that into twenty funds. The diversification alone is worth more than the fee, because a single bad fund at that size can sink your whole programme.
2. **You need access you do not have.** If the FoF can document allocations to funds that are closed to you — top-quartile venture funds, oversubscribed buyout funds — the access is the product, and the fee is the price of it. Verify it: ask for the list, and check which of those funds would take a direct commitment from an investor of your size.
3. **You have no team.** If you have nobody in-house who can diligence a GP, negotiate a side letter, and monitor twenty capital-call schedules, the FoF is buying you an investment office. Compare its fee to the cost of hiring that team, not to zero.

And it is not worth it when the opposite holds: you are large enough to build a diversified direct programme, you already have relationships with the managers you want, or you have an in-house team. In those cases you are paying 1.1 points of IRR a year for a smoother J-curve and someone else's manager selection — and the evidence says that manager selection, in buyouts at least, does not pay for itself. The minimums tell you who the product is really for: a direct buyout fund wants $5 million to $10 million from you, a FoF wants $250,000 to $1 million. If you are writing a $500,000 cheque, the FoF is not a luxury — it is the only way into the asset class. If you are writing a $50 million cheque, it is a choice, and you should make it with the worked example from section 2 open on your desk.

## 6. How to Judge a FoF Before You Commit

If you do use one, judge it on its own terms — net of *both* fee layers, because that is what you actually receive:

1. **Ask for the look-through fee.** The FoF's stated fee is only half the bill. Ask for the total expense ratio including the underlying funds' fees and carry, on a net basis. If the manager cannot or will not show it, that is your answer.
2. **Ask for the net PME, not the net IRR.** A FoF's IRR flatters it in the same way a single fund's IRR does (article 56), and a FoF's J-curve is smoother by construction, which makes its interim IRR look better than a direct fund's at the same age. The PME — your return versus the same cash flows invested in the S&P 500 — is the honest comparison, and it is the one Harris et al. (2018) used.
3. **Check the vintage spread.** Count the vintage years in the portfolio. A FoF committed across five or more vintages is genuinely diversified. A FoF concentrated in one or two vintages is a bet on those years, whatever its fund count says.
4. **Ask who is in the portfolio that you could not buy yourself.** Get the list of underlying funds, mark the ones closed to new investors, and add up their weight. If it is less than a third of the portfolio, you are mostly paying for funds you could have bought directly.
5. **Check the FoF's own persistence.** Ask for the net returns of the manager's previous FoFs, same strategy, net of both layers. A FoF manager with a top-quartile record across two or three prior funds has earned the presumption that its selection skill is real. A first-time FoF has not, and should be priced accordingly — which in practice means a lower fee.

The fund of funds is not a bad product. It is a product with a precisely measurable cost and a benefit that depends entirely on who you are. The cost is 1.1 points of IRR a year in our worked example, more when gross returns are low, less when the fee is negotiated down. The benefit is diversification, access, smoothing, and administration — real things, but things that are worth very different amounts to a $5 million investor and a $500 million one. Know which one you are before you sign.

> **Further reading.** Harris, R., Jenkinson, T., Kaplan, S. & Stucke, R. (2018). *Financial Intermediation in Private Equity: How Well Do Funds of Funds Perform?* Journal of Financial Economics. Roughly 300 funds of funds, vintages 1987–2007, benchmarked against public markets and direct funds: buyout FoFs beat the S&P 500 but underperformed direct buyout investing net of fees, while venture FoFs roughly matched direct VC — the evidence behind section 4's buyout/venture split. Fang, L., Ivashina, V. & Lerner, J. (2015). *The Disintermediation of Financial Markets: Direct Investing in Private Equity.* Journal of Financial Economics, 116(1), 160–178. Large institutions investing directly in deals: solo investments outperformed fund benchmarks, co-investments underperformed the funds they invested alongside — the warning behind section 4 that cutting out an intermediary only helps if you can solve the information problem it was solving. Kaplan, S. & Schoar, A. (2005). *Private Equity Performance: Returns, Persistence, and Capital Flows.* Journal of Finance, 60(4), 1791–1823. Performance persists across a manager's successive funds — the reason access to top-quartile managers is valuable, and scarce.

---

## Common Misconceptions

- **"A fund of funds is diversified, so it is safer."** Diversified across *funds*, yes; diversified across *risk*, only partly. Twenty buyout funds from the same vintage year buy companies in the same credit environment and exit into the same market, so their returns are correlated. Real diversification comes from spreading across vintage years, strategies, and geographies — count those, not the number of funds.
- **"The FoF fee is only 1% — the 2-and-20 is the underlying fund's problem."** No. You pay both, and the carry stacks too: the underlying GP takes 20% of the profit, and then the FoF takes 10% of what is left. In the worked example the two layers together took more than half the gross profit. Always ask for the look-through fee — the total, net of both layers.
- **"A smoother J-curve means a better fund."** A FoF's J-curve is smoother by construction, because it averages funds of different ages. Smoothness is a property of the averaging, not evidence of skill, and it costs about a point of IRR a year. Do not pay for the shape of the line; pay for where it ends.
- **"If the FoF beats the S&P 500, it was worth it."** Beating public markets is the wrong benchmark for this decision. The question is whether the FoF beat *direct fund investing* — the same underlying funds without the second layer. Harris et al. (2018) found buyout FoFs cleared the public-market bar and still failed the direct-fund bar. Clear the right bar.
- **"Cutting out the middleman always saves money."** Fang, Ivashina, and Lerner (2015) showed that institutions investing directly often did worse than the funds they bypassed, because the intermediary was solving a real information problem — which deals to pick, which to avoid. A fee is only a waste if the service behind it is worth less than the fee. Sometimes it is worth more.

## Test Yourself

**Q1.** You commit $100 to a FoF. The underlying funds return $200 gross. Underlying fees are 2% a year for 10 years plus 20% carry on profit net of fees; the FoF charges 1% a year for 10 years plus 10% carry on its profit. What do you end up with, and what is the multiple?
*A1. Underlying management fees: 2% × $100 × 10 = $20. Profit net of fees: $200 − $100 − $20 = $80, so underlying carry is 20% × $80 = $16. Net to the FoF: $200 − $20 − $16 = $164. FoF management fee: 1% × $100 × 10 = $10. FoF profit: $164 − $100 = $64, so FoF carry is 10% × $64 = $6.40. Net to you: $164 − $10 − $6.40 = $147.60 — a 1.48x multiple, versus 1.64x investing directly in the same funds. The second layer cost $16.40, or about 1.1 points of IRR per year.*

**Q2.** A FoF holds 25 buyout funds, all from the 2021 vintage. Another FoF holds 10 funds spread across the 2018–2023 vintages. Which is better diversified, and why?
*A2. The second one, despite holding fewer funds. Funds from the same vintage buy in the same credit environment and exit into the same market, so their returns are correlated — adding more funds from one vintage adds less diversification than the fund count suggests. Spreading across vintage years diversifies entry prices and exit windows, which is where the real risk reduction lives. Count vintage years, not funds.*

**Q3.** A buyout FoF reports a net PME of 1.15 versus the S&P 500. Its underlying funds, held directly, would have had a net PME of 1.30. Was the FoF worth it for an investor who could have invested directly?
*A3. No — not on return. The FoF beat public markets (PME 1.15 > 1.0), but the investor gave up 0.15 of PME — fifteen points of outperformance — to the second fee layer. The right benchmark for the FoF decision is direct fund investing, not the public market. (The FoF could still be justified on other grounds — smoothing, administration — but not on return.)*

**Q4.** A venture FoF and a buyout FoF both charge the same fees. According to Harris, Jenkinson, Kaplan, and Stucke (2018), which one is more likely to justify its fee — and why?
*A4. The venture FoF. The study found buyout FoFs underperformed direct buyout investing net of fees, while venture FoFs roughly matched direct VC returns. The reason is access: venture returns are far more dispersed than buyout returns, a few funds capture most of the gains, and the top venture funds are the hardest to get into. A VC FoF that can get you into funds you could not buy directly is selling something scarce; a buyout FoF mostly is not.*

---

*Next up — **58 | Direct Investing and Co-Investments: Bypassing the Fund — and What It Costs**: after paying two layers of fees, we ask the opposite question — what happens when a big LP skips the fund entirely and buys the company itself?*
