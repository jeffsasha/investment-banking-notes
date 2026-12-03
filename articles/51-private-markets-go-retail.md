# 51 | Private Markets Go Retail: Interval Funds, BDCs, and the 401(k) Question

*For fifty years, private markets had a velvet rope. You needed to be an institution, or rich enough to count as one, and you needed to write a seven-figure check and wait ten years to see it back. That rope is coming down — not because the assets changed, but because the wrappers did. This article is about those wrappers: the interval funds, BDCs, and non-traded REITs that let an ordinary investor buy a slice of private equity, private credit, and private real estate — and whether any of it belongs inside your 401(k).*

> **Learning goals.** After this article you can: (1) explain why private markets were historically closed to retail investors — the legal thresholds and the drawdown structure — and what changed; (2) describe how an interval fund works under SEC Rule 23c-3, including the 5–25% repurchase band and what proration does to you; (3) describe a BDC's three defining rules — the 70% qualifying-asset test, the leverage cap, and the 90% distribution rule — and run the leverage math on a simple BDC; (4) explain what happened to Blackstone's BREIT in late 2022 and why it was the system working as designed; (5) trace the regulatory history of private equity in 401(k) plans from the 2020 DOL information letter to the August 2025 executive order, and name the three risks a fiduciary has to manage.
>
> **Prerequisites.** Articles 08 (LBO), 24 (private credit), 25 (leveraged finance), 28 (valuing real estate companies), 44 (fund finance), and 50 (the denominator effect). The short version: a traditional private equity or credit fund is a ten-year drawdown partnership — LPs commit capital, the GP calls it over several years, and the money comes back only when assets are sold.

## 1. The Wall: Why Private Markets Were Institutional-Only

There were two walls, and they reinforced each other. The first was legal. A private fund in the United States is exempt from registering under the Investment Company Act of 1940 only if it limits itself to certain investors. The most common exemption, Section 3(c)(7), admits only **qualified purchasers** — people with at least $5 million in investments. The other common route, Section 3(c)(1), admits up to 100 beneficial owners who are **accredited investors**: income of $200,000 a year ($300,000 with a spouse) or net worth of $1 million excluding the primary residence.

The second wall was structural. Even if you qualified, the product itself was built for institutions. A drawdown fund asks you to commit, say, $5 million, then calls it in unpredictable tranches over four or five years, charges you fees on committed capital, and returns nothing for years. No individual with a mortgage and a 401(k) can plan around that.

So for decades, the deal was simple: institutions got private markets, individuals got stocks and bonds. And then three things happened at once. First, private markets outgrew public markets in the ways that matter — the number of listed U.S. companies roughly halved from its 1990s peak while private equity assets compounded at double-digit rates — so "just buy the index" started to feel incomplete. Second, the asset managers realized that the global wealth channel, almost entirely untouched by private markets, was the largest untapped source of capital on earth. And third, the lawyers found wrappers that fit private assets into the 1940 Act — the same statute that governs your mutual fund. The wrappers are the story of this article.

## 2. The Evergreen Idea: Same Assets, Different Plumbing

The core innovation is the **evergreen fund**: an open-ended vehicle with no fixed end date that continuously accepts new money and offers periodic liquidity. Contrast it with the drawdown fund from article 08:

| Feature | Drawdown fund (traditional) | Evergreen fund (retail wrapper) |
|---|---|---|
| Life | Fixed, ~10 years + extensions | Perpetual, no end date |
| Capital | Committed, then called over years | Invested immediately, in full |
| Liquidity | None until exits; money back in years 5–10 | Periodic — quarterly or monthly windows |
| Minimum | Typically $5m (institutions) | Often $2,500–$25,000 |
| Fees | 2% on committed capital + 20% carry | ~1–1.5% management + 10–15% performance fee |
| Valuation | Quarterly NAV, lagged (article 50) | Monthly or quarterly NAV, still lagged |

The scale of the shift is striking. Interval and tender offer funds — the two main registered evergreen structures — reached $233 billion in net assets across 308 funds by the end of 2025, according to XA Investments, up $61 billion in a single year. Interval fund assets alone grew from $39 billion in 2020 to $131 billion in 2025, per the Investment Company Institute. The universe of registered evergreen vehicles now exceeds 500 funds.

But note the catch hiding in the table: the liquidity column says "periodic," not "daily." The evergreen structure does not make an illiquid asset liquid. It rations liquidity — and understanding how is the whole game, because the rationing is where retail investors get surprised.

## 3. Interval Funds: Liquidity by Appointment

An **interval fund** is a closed-end fund registered under the 1940 Act that continuously offers shares at net asset value — like a mutual fund on the way in — but only lets you sell at set intervals. The rulebook is **SEC Rule 23c-3**, and its central number is a band: **5% to 25%**.

Every interval fund must make periodic offers to repurchase between 5% and 25% of its outstanding shares at NAV; in practice, almost every fund chooses quarterly offers at the 5% minimum. The offer is a **fundamental policy** — it can only be changed by a shareholder vote — so the fund cannot quietly cancel its liquidity window when times get tough, though it can suspend an offer in limited circumstances, such as when it cannot fairly value its assets.

Here is the part investors misunderstand. The 5% is 5% of the **fund's** shares, not 5% of **your** shares. If requests exceed the offer, everyone gets prorated. Work it through:

> An interval fund has $1 billion of NAV. Its quarterly repurchase offer is 5%, so it will buy back $50 million of shares. Shareholders submit requests totaling $150 million. Every request is filled at $50/150$, or one-third. You asked to redeem $30,000; you receive $10,000 and keep the remaining $20,000 invested until at least the next quarter — when the same thing may happen again.

Two more details matter. First, the fund may charge a repurchase fee of up to 2%. Second, the price you get is not known when you submit: you tender your shares, the fund sets the NAV on the pricing date (up to 14 days after the deadline), and you are paid within seven days of that. The whole process can take up to 63 days. You are selling at a price you will not know for weeks, into a queue you may not clear.

Why would anyone accept this? Because the trade is real: in exchange for giving up daily liquidity, you get access to assets — private credit, private equity secondaries, real estate debt — that a daily mutual fund legally cannot hold in size. A mutual fund may hold no more than 15% of its assets in illiquid investments; an interval fund has no such cap. The 5% quarterly window is the price of admission, and the honest question is not whether the window is small — it is — but whether you need the money before the window opens.

## 4. BDCs: The Oldest Retail Wrapper in Private Markets

If interval funds are the new wrapper, the **business development company** is the old one — and it is the only one Congress built on purpose for retail investors. BDCs were created in 1980 by the Small Business Investment Incentive Act, to channel capital to small and mid-sized American businesses that banks had stopped lending to. A BDC is a closed-end fund under the 1940 Act, and it lives by three rules:

**Rule 1: The 70% test.** At least 70% of a BDC's assets must be **qualifying assets** — generally securities of U.S. companies that are private, or public with a market capitalization under $250 million. This keeps a BDC focused on the middle market rather than drifting into whatever is fashionable.

**Rule 2: The leverage cap.** A BDC must maintain 150% asset coverage, which means it can borrow up to $2 for every $1 of equity. Before the Small Business Credit Availability Act of 2018, the cap was 1:1. Leverage is the engine of BDC returns, and it is also the risk, as the worked example below shows.

**Rule 3: The distribution rule.** To keep its pass-through tax status as a regulated investment company, a BDC must distribute at least 90% of its taxable income to shareholders each year. That is why BDCs pay the high dividends that attract income investors — and why they cannot retain much earnings to grow.

BDCs come in two flavors. **Traded BDCs** list on an exchange (Ares Capital, Blue Owl Capital Corp), so you can buy and sell daily — but the price is set by the market, and traded BDCs routinely swing to 10–20% discounts to NAV in a downturn, which is the market repricing the same assets the NAV has not yet marked down. **Non-traded BDCs** are sold through broker-dealers and offer only periodic repurchases, like interval funds.

### A BDC, worked through

Take a BDC with $100 million of equity. It borrows $100 million at 6% (the maximum under the 2:1 cap) and invests the full $200 million in senior secured middle-market loans yielding 9.5% — the kind of floating-rate, SOFR-plus-550-basis-point loans that dominate BDC portfolios.

```math
\text{Gross income} = 200 \times 9.5\% = \$19.0\text{m}
```

```math
\text{Interest expense} = 100 \times 6.0\% = \$6.0\text{m}
```

```math
\text{Management fee (1.5\% of gross assets)} = 200 \times 1.5\% = \$3.0\text{m}
```

```math
\text{Net investment income} = 19.0 - 6.0 - 3.0 = \$10.0\text{m}
```

That is a 10% return on the $100 million of equity — the leverage turned a 9.5% loan portfolio into a 10% equity return, which looks like not much magic at all. Then the incentive fee: typically 20% of net investment income above a 7% hurdle on equity. The hurdle is $7 million, so the fee is $20\% \times (10.0 - 7.0) = \$0.6$ million, leaving $9.4 million for shareholders — a 9.4% dividend yield.

Now stress it. Suppose defaults push the portfolio yield down to 7% and the BDC has to write off 2% of the portfolio, or $4 million. Gross income falls to $14 million, interest and fees are unchanged at $9 million, so net investment income is $5 million — a 5% return — and the $4 million write-off comes straight out of NAV. The equity absorbs the entire loss because the debt is senior and must be paid first. That is leverage working in reverse: the same 2:1 ratio that added return on the way up doubles the pain on the way down. A BDC is not a bond fund with a high coupon. It is a levered lender to companies too small or too risky for the public bond market, and its dividend is the compensation for that risk, not a free lunch.

## 5. The BREIT Lesson: What a Gate Actually Is

The most instructive episode in retail private markets is not a fund that failed. It is a fund that worked exactly as its prospectus said it would — and investors were still furious. **Blackstone Real Estate Income Trust (BREIT)**, a non-traded REIT and the largest ever raised, lets investors request redemptions monthly but caps total repurchases at **2% of NAV per month and 5% per quarter**. When requests exceed the cap, everyone is prorated and the unfilled portion does not carry over.

In November 2022, redemption requests surged past the cap as rising rates made bonds competitive with real estate yields again. BREIT filled only about 43% of what investors asked for that month — roughly $1.3 billion of nearly $3 billion requested. Requests peaked at $5.3 billion in January 2023, of which Blackstone filled about $1.3 billion, or 25%. The gate stayed on for more than a year; BREIT did not fill 100% of requests again until February 2024, and by then it had paid out over $15 billion to redeeming shareholders.

The lesson is about expectations, not about Blackstone. BREIT's underlying performance was not the problem — the fund was still reporting positive returns when the gate went up. The gate was triggered by a **liquidity mismatch**: many investors wanting cash at once from a fund that owns apartment buildings, warehouses, and data centers. And the cap did what it was designed to do: it prevented a forced sale of buildings at fire-sale prices, which would have hurt the investors who stayed far more than the queue hurt the investors who left.

## 6. The 401(k) Question: Private Equity in America's Retirement Plans

Everything so far has been about individuals choosing to buy a wrapper. The 401(k) question is bigger: it concerns $12 trillion of retirement savings, and the decision would be made for participants by plan fiduciaries, not by the participants themselves.

The regulatory history runs in three acts.

**Act one: the 2020 information letter.** On June 3, 2020, the Department of Labor issued an information letter — requested on behalf of Pantheon and Partners Group — saying that a fiduciary could prudently offer private equity as a **component of a professionally managed asset allocation fund**, such as a target date or balanced fund, inside a defined contribution plan. Two guardrails mattered. First, the private equity exposure was to be a limited portion of the fund, and the DOL suggested fiduciaries consider a 15% cap, borrowing the SEC's limit on illiquid holdings in mutual funds. Second, the letter did not authorize standalone private equity as a direct investment option — participants could only get it blended inside a diversified fund managed by a professional. In December 2021, the DOL under the next administration issued a supplemental statement warning fiduciaries to be cautious, which had a chilling effect: almost no plan sponsor wanted to be the test case for an ERISA lawsuit.

**Act two: the 2025 executive order.** On August 7, 2025, President Trump signed Executive Order 14330, "Democratizing Access to Alternative Assets for 401(k) Investors," directing the DOL to reexamine its guidance within 180 days and to curb the ERISA litigation risk that kept fiduciaries away. The order's definition of "alternative assets" was broad — private equity, private credit, and private real estate, but also digital assets, commodities, infrastructure, and lifetime income strategies. Five days later, on August 12, the DOL rescinded the December 2021 supplemental statement. The message was unmistakable: the policy direction had reversed.

**Act three: the products.** Asset managers moved before the regulators finished. In 2025, several large managers launched target date funds with a private markets sleeve — typically 5–15% private equity and private credit inside an otherwise conventional glide path — and announced partnerships pairing traditional managers with private markets firms (T. Rowe Price with Goldman Sachs, Capital Group with KKR). The bet is that a small private allocation captures most of the diversification benefit while the liquid 85–90% of the fund absorbs redemptions.

Should you be excited or worried? Both, and the honest answer depends on which risk you weight more. The **case for** is straightforward: defined benefit pensions — the old-fashioned kind — have held 15–20% in private markets for decades, and the evidence from article 50 (Lerner, Schoar, and Wongsunwai, 2007) is that sophisticated institutions earned substantially higher private equity returns than the average LP. Denying 401(k) savers the same toolkit while their own employer's pension enjoys it is hard to defend. And a 10% allocation inside a target date fund, rebalanced annually, is a genuinely different risk from a retail investor putting half their savings in a single interval fund.

The **case against** has three parts, and each is real. First, **fees**: a target date fund charging 0.10% that adds a private sleeve charging 1.25% plus a performance fee is a different product, and the fee drag compounds for forty years. Second, **valuation and liquidity**: the private sleeve is valued on lagged NAVs (article 50), so a participant who retires during a downturn may be cashed out at a stale price. Third, **litigation**: ERISA fiduciaries are sued over fees constantly, and a private allocation gives plaintiffs' lawyers a new exhibit. The 180-day DOL review ordered by the executive order is supposed to address exactly this, but as of this writing it has not produced a safe harbor a plan sponsor can rely on.

The right question is not "should 401(k)s hold private equity?" but "under what terms?" A 10% sleeve inside a professionally managed target date fund, with independent valuation, a hard cap, and fees disclosed in plain language, is a defensible product. A 30% sleeve, or a standalone private equity option on the menu, or a product where the fees are buried in a footnote, is not. The wrapper decides.

## 7. The Fee Stack: What Democratization Actually Costs

Retail access has a price, and it is easiest to see with a single year of arithmetic. Take $10,000 invested in an evergreen private equity fund that charges a 1.25% management fee and a 12.5% performance fee on gains (a common retail structure — lower than the 2-and-20 of a drawdown fund, but not low). Suppose the portfolio gains 10% gross in the year, to $11,000.

```math
\text{Management fee} = 1.25\% \times \$10,000 = \$125
```

```math
\text{Performance fee} = 12.5\% \times \$1{,}000 = \$125
```

```math
\text{Net gain} = 1{,}000 - 125 - 125 = \$750 \quad \Rightarrow \quad 7.5\% \text{ net vs. } 10\% \text{ gross}
```

A quarter of the year's return went to fees — in a good year, with a simplified structure (no hurdle, no administration fees, no fund-of-funds layer). In a flat year, the management fee still gets paid: a 0% gross year is a −1.25% net year.

This is not an argument against the wrappers. The institutional funds charge 2-and-20, which is more. The argument is about expectations: the "private equity premium" you read about in the headlines is a **gross** premium, measured before fees, on portfolios that institutions access at institutional prices. What a retail investor actually earns is the net premium after a fee stack that is heavier than anything in their index fund — and the premium has to be large enough to survive it. When you see a backtest showing that adding private equity to a 60/40 portfolio improved returns, the first question is always: net of what fees?

## 8. Common Misconceptions

**"Retail private markets mean I can finally invest like Yale."** No. Yale's endowment invests through drawdown funds with negotiated fees, co-investment rights, and a staff of dozens monitoring managers. A retail investor buys a registered wrapper with standardized fees, no co-investment, and a prospectus. You get exposure to the same asset class, not the same deal. The gap between the two is the whole point of articles 47 and 50: access is not the same as access on institutional terms.

**"Quarterly liquidity means I can get my money out every quarter."** It means you can *ask* every quarter. The fund offers to repurchase 5% of its shares; if requests exceed that, you are prorated. BREIT investors in January 2023 got 25% of what they asked for. Treat the repurchase window as a lottery ticket with a known maximum payout, not as an ATM.

**"The NAV is the value."** For a registered evergreen fund, the NAV is the manager's estimate of value, produced monthly or quarterly from appraisals and models — the same lagged, smoothed number from article 50. When BREIT's NAV was still rising in late 2022 while public REITs had fallen 25%, the gap was not evidence that private real estate was immune. It was evidence that the marks had not caught up.

**"A BDC's 9% dividend is like a bond's 9% yield."** A bond's coupon is a contractual promise from a single borrower; a BDC's dividend is a distribution of the net income of a levered portfolio of loans to small companies, and it can be cut. When a BDC's dividend is cut, the share price usually falls at the same time, because the same defaults that cut the income also cut the NAV. The yield is compensation for credit risk and leverage.

## 9. Test Yourself

**Q1.** An interval fund has $800 million of NAV and offers to repurchase 5% of its shares this quarter. Shareholders submit requests totaling $120 million. You requested $24,000. How much do you receive, and what happens to the rest?

**A1.** The offer is $5\% \times 800 = \$40$ million. Requests total $120 million, so the fill rate is $40/120 = 1/3$. You receive $24,000 \times 1/3 = \$8,000$. The remaining $16,000 stays invested until you submit a new request next quarter, when the same proration may apply.

**Q2.** A BDC has $50 million of equity and borrows the maximum allowed. It invests everything in loans yielding 9%, pays 5.5% on its debt, and charges a 1.5% management fee on gross assets. What is its net investment income before any incentive fee, and what return on equity is that?

**A2.** Maximum borrowing at 2:1 debt-to-equity is $100 million, so gross assets are $150 million. Gross income = $150 \times 9\% = \$13.5$m. Interest = $100 \times 5.5\% = \$5.5$m. Management fee = $150 \times 1.5\% = \$2.25$m. Net investment income = $13.5 - 5.5 - 2.25 = \$5.75$m, which is $5.75/50 = 11.5\%$ on equity — leverage turned a 9% portfolio into an 11.5% equity return, and a 2-point fall in portfolio yield would cut net income by $3 million, more than half.

**Q3.** Why did BREIT limit redemptions in November 2022 even though its reported returns were still positive? Name the mechanism and the cap.

**A3.** The trigger was a liquidity mismatch, not poor performance: redemption requests exceeded the repurchase plan's caps of 2% of NAV per month and 5% per quarter, so the fund prorated requests — filling about 43% in November 2022. The caps prevent forced sales of illiquid buildings at discounts, which would harm remaining shareholders. The gate was the prospectus working as designed.

**Q4.** A target date fund adds a 10% private equity sleeve charging 1.25% management plus 12.5% performance fee, while the other 90% of the fund charges 0.10%. In a year when the private sleeve gains 10% gross and the rest gains 8%, what is the blended net return, and how much did fees cost versus the gross blended return?

**A4.** Gross blended return = $0.10 \times 10\% + 0.90 \times 8\% = 8.2\%$. Net return on the sleeve: management fee 1.25% plus performance fee $12.5\% \times 10\% = 1.25\%$, so the sleeve nets $7.5\%$. Net on the rest: $8\% - 0.10\% = 7.9\%$. Blended net = $0.10 \times 7.5\% + 0.90 \times 7.9\% = 7.86\%$. Fees cost $8.2\% - 7.86\% = 0.34$ percentage points — of which the 10% sleeve, charging roughly 25 times the base fee rate, contributed $0.25$ points, nearly three-quarters of the total fee drag despite being one-tenth of the portfolio.

---

**Next up:** 52 | The End of the Fund: Wind-Downs, Extensions, and GP Removal

---

*Facts verified: Executive Order 14330 (August 7, 2025); DOL Information Letter (June 3, 2020) and rescission of the December 2021 Supplemental Statement (August 12, 2025); SEC Rule 23c-3 (5–25% repurchase band, quarterly offers, proration, up to 2% fee); Small Business Investment Incentive Act of 1980, BDC 70% test, 150% asset coverage after the 2018 Act, 90% RIC distribution rule; interval and tender offer funds at $233 billion across 308 funds at end-2025 (XA Investments); ICI interval fund AUM $39 billion (2020) to $131 billion (2025); BREIT 2%/5% caps, 43% fulfillment in November 2022, $5.3 billion of requests in January 2023, full fulfillment resuming February 2024.*
