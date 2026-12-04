# 52 | The End of the Fund: Wind-Downs, Extensions, and GP Removal

*Every private equity fund is born with an expiry date printed on it. That is the strangest thing about the whole structure when you first meet it: a vehicle designed to buy companies and hold them for years comes with a clock that starts ticking on day one, and when the clock runs out, the fund has to die — gracefully or not. This article is about the ending: the extensions, the wind-downs, the zombie funds that refuse to die, and the clause that lets investors fire the manager.*

> **Learning goals.** After this article you can: (1) explain why a fund has a fixed term, what the investment period and the harvest period are, and how extensions work; (2) compare the three ways a fund ends — orderly wind-down, tail-end secondary sale, and liquidation — and say who bears the cost of each; (3) run the extend-versus-sell math on a real tail portfolio, including the fee drag and the break-even sale price; (4) explain the key-person clause and what it does automatically when a named partner leaves; (5) distinguish for-cause from no-fault GP removal, including the vote thresholds, what happens to carried interest, and why removal almost never happens.
>
> **Prerequisites.** Articles 08 (LBO), 42 (continuation funds), 44 (fund finance), 47 (fund performance metrics), and 48 (the secondary market). The short version: a fund is a limited partnership — the GP manages it, the LPs commit capital, the GP earns a management fee plus 20% carried interest on profits — and the whole arrangement is governed by a contract called the limited partnership agreement, or LPA.

## 1. The Fund Has an Expiry Date

A typical buyout fund lives for ten years. That is not a law of nature; it is a negotiated term in the LPA, and ten has become the market standard because it roughly matches the life cycle of the strategy: about five years to invest the money (the **investment period**), then about five years to improve the companies and sell them (the **harvest period**). Venture funds sometimes run twelve years, because startups take longer to mature. Credit funds are often shorter.

Why build in an ending at all? Because the LPs are handing a manager a decade of discretion over their money, and the term is the ultimate check on that discretion. Without it, a GP could hold assets forever, collecting fees while the portfolio drifted. The term forces a reckoning: at some point the GP has to sell things, return the cash, and — if it wants more money — go back to the same LPs and ask for a new fund. The fundraising cycle is the real accountability mechanism in private equity, and the fund term is what makes the cycle happen.

The term also shapes behavior in ways that are easy to miss. In the last two years of a fund's life, a GP faces a genuine conflict: selling now locks in the return and lets the fund close on schedule, while holding on for two more years might produce a better price — but it means asking LPs for an extension and paying the fees that come with it. The last asset in a fund is usually the hardest one to sell, and that is exactly the asset the extension decision turns on.

## 2. Extensions: Who Gets to Say Yes, and What It Costs

Almost every LPA allows the GP to extend the fund's term, usually by one year at a time, up to two years in total. The mechanics vary, and the variation matters more than most LPs realize when they sign:

| Extension | Who decides | Typical conditions |
|---|---|---|
| First one-year extension | The GP, alone | Often a unilateral right; some LPAs require the GP to give notice and state a reason |
| Second one-year extension | The GP, with LPAC consent | The limited partner advisory committee must approve; the GP has to make a case |
| Any extension beyond that | A vote of the LPs | Usually a majority of LP interests; the GP has to negotiate, and LPs can attach conditions |

The conditions LPs attach are where the real negotiation happens. The standard ask is a **fee step-down**: during an extension, the management fee drops — say, from 2% of invested capital to 1%, or from a percentage of committed capital to a percentage of the remaining net asset value. The logic is simple. In year eleven, the GP is no longer sourcing deals or building a portfolio; it is managing a handful of remaining assets. Paying full freight for that is hard to justify, and LPs know it. A second common condition is a **carry reset or a shortened distribution timeline**: no new investments during the extension, distributions made as assets are sold rather than held for a final reckoning.

Extensions are so common that the industry has a name for the funds that keep needing them: **zombie funds**. A zombie fund has passed its original term, burned through its extensions, and still holds assets — usually one or two companies that could not be sold at an acceptable price. The GP keeps collecting a reduced fee, the LPs keep waiting, and nobody is happy. A zombie fund is not a fraud. It is what happens when the exit market closes at exactly the wrong moment and the contract has no clean answer.

## 3. The Wind-Down: How a Fund Actually Dies

When a fund reaches the end of its term, one of three things happens.

**The orderly wind-down.** The GP sells the remaining assets one by one, distributes the cash, pays the final expenses, and dissolves the partnership. This is the intended ending, and it works when the remaining assets are saleable. It is also slow: the last assets are, by definition, the ones that took longest to sell.

**The tail-end secondary sale.** The GP sells the entire remaining portfolio — the "tail" — to a secondary buyer in a single transaction, usually at a discount to NAV. Secondary buyers specialize in exactly this: they buy a basket of late-life assets, price the uncertainty, and take the wind-down risk off everyone's hands. The discount is the price of certainty. A 10–20% discount to NAV is common for a tail portfolio, and it can be wider if the assets are concentrated or the fund is under time pressure. Article 48 covered secondaries from the LP's side; here the seller is the fund itself.

**Liquidation.** If the assets cannot be sold at all — a bankrupt portfolio company, a disputed claim — the fund may distribute assets in kind, handing LPs shares in the underlying companies directly, or write them off entirely. In-kind distributions are rare and unloved: an LP that wanted cash gets a minority stake in a private company instead, and now has to value it, hold it, and eventually sell it itself.

Notice what all three endings have in common: the GP's fee keeps running until the fund is actually dissolved. That is the quiet incentive problem at the heart of the ending. Every month the fund stays alive is another month of fees for the GP, and the GP is the party that proposes the extension. The LPA's answer is the LPAC and the LP vote — the LPs, not the GP, decide whether the extra time is worth the extra fee.

## 4. Extend or Sell? The Math of the Tail

Here is the decision a real LPAC faces, with numbers. Keep the structure simple: a $200 million fund, fully called, 20% carried interest, hurdle already cleared, and no carry paid yet. The fund has distributed $240 million so far and holds two remaining companies with a combined NAV of $60 million. The term expires in three months. Two options:

**Option B — sell the tail now.** A secondary buyer offers a 15% discount to NAV: $60 \times 0.85 = \$51$ million in cash, today.

```math
\text{Total value} = 240 + 51 = \$291\text{m}
```

```math
\text{Profit} = 291 - 200 = \$91\text{m}
```

```math
\text{Carry} = 20\% \times 91 = \$18.2\text{m}
```

```math
\text{LPs receive in total} = 291 - 18.2 = \$272.8\text{m} \quad \Rightarrow \quad \text{remaining} = 272.8 - 240 = \$32.8\text{m}
```

**Option A — extend for two years.** The management fee during the extension is 1.5% of NAV per year, or $0.9 million a year — $1.8 million over the two years, paid out of the fund. Suppose the two companies grow at 10% a year and sell for $72.6 million at the end of year two ($60 \times 1.10^2 = \$72.6$m).

```math
\text{Total value} = 240 + 72.6 - 1.8 = \$310.8\text{m}
```

```math
\text{Profit} = 310.8 - 200 = \$110.8\text{m}
```

```math
\text{Carry} = 20\% \times 110.8 = \$22.16\text{m}
```

```math
\text{LPs receive in total} = 310.8 - 22.16 = \$288.64\text{m} \quad \Rightarrow \quad \text{remaining} = 288.64 - 240 = \$48.64\text{m}
```

The extension wins for the LPs by $48.64 - 32.8 = \$15.84$ million — *if* the growth assumption holds. And it wins for the GP too: carry of $22.16 million plus $1.8 million of fees, or $23.96 million total, versus $18.2 million from selling now. So far, so aligned.

But ask the break-even question, because that is where the decision actually lives. How far can the assets fall before the extension stops being worth it for the LPs? Let $X$ be the eventual sale price. The LPs' remaining proceeds under the extension are $0.8 \times (240 + X - 1.8) - 240$, which simplifies to $0.8X - 9.44$. Set that equal to the $32.8 million from selling now:

```math
0.8X - 9.44 = 32.8 \quad \Rightarrow \quad X = \$52.8\text{m}
```

The assets only need to sell for $52.8 million — a 12% fall from today's $60 million NAV — for the extension to beat a 15%-discount sale. The discount the secondary buyer demands is doing most of the work: selling now locks in a certain 15% haircut, while extending only loses if the assets fall by more than 12% over two years. On these numbers, the extension is the better bet unless you think the companies are genuinely deteriorating.

Now the uncomfortable part. Suppose the assets fall to $50 million instead. The LPs' remaining proceeds are $0.8 \times 50 - 9.44 = \$30.56$ million — worse than the $32.8 million from selling now, by $2.24 million. But the GP's take is $20\% \times (240 + 50 - 1.8 - 200) = \$17.64$ million of carry plus $1.8 million of fees, or $19.44 million — still $1.24 million *more* than the $18.2 million it would have earned from selling now. The GP prefers the extension even in the scenario where the LPs lose. The fee is guaranteed; the carry is 20% of the upside but the GP shares only 20% of the downside. That asymmetry is the whole reason the extension decision is given to the LPs, not the GP — and the whole reason LPs should actually read the extension request instead of rubber-stamping it.

## 5. The Key-Person Clause: The Tripwire

Before we get to firing the GP, there is a softer tripwire that trips far more often: the **key-person clause**. Most LPAs name two or three individuals — the founders, usually — whose continued involvement is a condition of the deal. If one of them leaves, dies, becomes disabled, or spends too little time on the fund (the LPA typically defines a minimum time commitment, often 75% of working time), a **key-person event** occurs.

What happens next is automatic, and that is the point. The **investment period suspends immediately**: the GP may not call capital for new investments. Existing portfolio companies can still receive follow-on funding — the fund is not frozen, just barred from starting anything new. The LPs, usually through the LPAC or a majority vote, then have a window — commonly 90 to 180 days — to do one of three things: approve a replacement key person, vote to reinstate the investment period, or let the suspension become permanent, which effectively ends the investment period and releases the uncalled capital.

The key-person clause exists because private equity is, more than almost any other business, a bet on specific people. An LP does not really invest in a firm; it invests in the two or three partners who pitched the fund, and if one of them walks out in year three, the thing the LP bought no longer exists. The clause is also the most commonly *triggered* governance protection in the industry — far more common than GP removal, because departures happen and fraud does not.

## 6. GP Removal: Two Doors, One Almost Never Used

If the key-person clause is the tripwire, **GP removal** is the nuclear option. Every LPA has it, and almost nobody uses it. There are two doors, and they are very different.

**For-cause removal.** The LPA lists specific triggers: fraud, willful misconduct, gross negligence, material breach of the LPA, a felony conviction of a key principal. The catch is in the proof. Most LPAs require the cause to be established by a final, non-appealable court judgment — a process that can take years, longer than the fund has left. Some newer, more LP-friendly documents accept a determination by an arbitrator or by the LPs themselves, but the court-judgment standard is still the market norm. The vote threshold is the lower of the two: typically a simple majority to two-thirds of LP interests. If removal succeeds, the GP usually forfeits its unvested carried interest and its right to future fees — the punishment fits the crime.

**No-fault removal.** This is the second door, and it does not ask why. If the LPs have lost confidence — chronic underperformance, a strategy that drifted beyond recognition, a key partner who has checked out but not left — they can vote the GP out without alleging any misconduct. The Institutional Limited Partners Association (ILPA) recommends a two-thirds vote threshold for no-fault removal; in practice many funds set the bar at 75%, and some as high as 80–90%. The price is that the outgoing GP keeps its earned carry, sometimes a portion of future carry, and often a termination payment of one or two years of management fees. The LPs are buying the GP out, not punishing it.

| Feature | For-cause removal | No-fault removal |
|---|---|---|
| Trigger | Fraud, gross negligence, willful misconduct, material breach, felony | None — any reason, or no reason |
| Proof required | Usually a final court judgment | None |
| Typical vote | Majority to two-thirds of LP interests | Two-thirds to 75% (some funds 80–90%) |
| What the GP keeps | Usually nothing — future carry and fees forfeited | Earned carry, sometimes future carry, often 1–2 years of fees |
| How often used | Almost never — the court standard is the bottleneck | Rarely — the vote threshold is the bottleneck |

Now the vote math, because the thresholds are where these clauses live or die. Take an $800 million fund. For-cause removal at a majority threshold needs just over $400 million of LP commitments voting yes. No-fault removal at 75% needs $600 million — and that means a blocking minority of just over $200 million can stop it. A single large pension fund, or two mid-sized ones acting together, can veto the removal of a manager that the other 74% of the capital wants gone. Organizing a supermajority of investors who owe each other no duty, agree on a replacement manager, and are willing to pay the termination fee is a coordination problem of the first order. That is why the clause exists mainly as leverage: the *threat* of removal, raised in an LPAC meeting, is what actually disciplines a GP. The vote itself is invoked in a handful of funds a year across the whole industry.

There is a third, quieter path worth knowing. LPs can also vote to **terminate the investment period** — a lower bar than removing the GP, usually a majority — which stops new investments but leaves the GP in place to manage the existing portfolio to exit. When LPs are unhappy but cannot organize a removal supermajority, this is usually what they actually do.

## 7. The Regulator Tried to Help, Then Didn't

A short detour into regulation, because it explains why everything in this article is contractual rather than legal. In August 2023, the SEC adopted the Private Fund Adviser Rules, which would have required registered private fund advisers to send investors standardized quarterly statements detailing fees and performance, and restricted practices like adviser-led secondaries. On June 5, 2024, the U.S. Court of Appeals for the Fifth Circuit vacated the rules in their entirety in *National Association of Private Fund Managers v. SEC*, holding that the SEC had exceeded its statutory authority. The SEC did not appeal.

The practical consequence is the one that matters for this article: LP protections in private funds come from the LPA, not from regulation. The quarterly statements LPs receive, the fee disclosures, the removal rights, the extension votes — all of it is negotiated, fund by fund, at the time of commitment. That is why the LPA terms discussed above are worth understanding before you commit capital, and almost impossible to fix after you have.

This also connects to a finding from the academic literature on fund contracts. Kate Litvak's 2009 study of venture capital partnership agreements, based on a hand-collected dataset of actual LPAs, showed that GP compensation has three elements, not two: the management fee, the carried interest, and the *timing* rules that decide when during the fund's life the GP gets paid. Shifting from the most common distribution rule to the second-most common can change the GP's compensation as much as moving the management fee from 2% to 2.5% — and because the GP can be paid carry on early winners before the fund as a whole has made money, the timing rules effectively give the GP an interest-free loan from the LPs. Her finding is directly relevant to the wind-down: how carry was already paid, deal by deal, determines whether the LPs are owed a **clawback** — a repayment of carry the GP took early that the fund's final results did not justify.

## 8. Common Misconceptions

**"The ten-year term means my money comes back in ten years."** No. The term is a deadline for the fund's *existence*, not a promise about distributions. Most of the money comes back in years five through eight, if the exits go well; the tail can drag on for years past the term through extensions, and a zombie fund can hold your capital for thirteen or fourteen years.

**"An extension is free because the GP is just finishing the job."** An extension costs the LPs a reduced but real fee — in the worked example, $1.8 million over two years — plus two more years of illiquidity and the risk that the assets fall instead of rising. It is worth it when the assets are genuinely appreciating and the secondary discount is steep. It is not worth it when the GP is simply avoiding a sale at a price it dislikes.

**"If the GP commits fraud, the LPs can just fire it."** Only after a court says so, in most LPAs — and a final, non-appealable judgment can take longer than the fund has left to live. What actually protects LPs in real time is the key-person clause, the investment-period termination vote, and the refusal to commit to the GP's next fund.

**"No-fault removal means LPs are in control."** The vote threshold says otherwise. At 75%, a blocking minority of just over 25% can veto removal — and the outgoing GP keeps its earned carry plus a termination payment. No-fault removal is a real right, but it is priced to be expensive, and its main value is as a threat.

## 9. Test Yourself

**Q1.** A fund has $800 million of commitments. Its LPA allows for-cause removal by a majority of LP interests and no-fault removal by a 75% vote. How much capital must vote yes under each path — and how much capital, acting together, can block the no-fault removal?

**A1.** For-cause removal needs just over half: more than $400 million. No-fault removal needs 75%, or $600 million. A blocking minority needs just over 25% of the capital, or just over $200 million — a single large LP holding $210 million could veto the removal alone, even if every other LP voted yes.

**Q2.** Use the fund from section 4: $200 million committed, $240 million already distributed, $60 million of NAV left, 20% carry, hurdle cleared. A secondary buyer offers $51 million today. An extension costs $1.8 million in fees over two years. (a) If the assets sell for $65 million after the extension, how much do the LPs receive in total under each option? (b) At what sale price is the extension exactly break-even for the LPs?

**A2.** (a) Selling now: total value $291 million, profit $91 million, carry $18.2 million, so the LPs receive $272.8 million in total ($32.8 million remaining). Extending: total value $240 + 65 - 1.8 = \$303.2$ million, profit $103.2 million, carry $20.64 million, so the LPs receive $303.2 - 20.64 = \$282.56$ million in total ($42.56 million remaining). The extension wins by $9.76 million. (b) From section 4, the LPs' remaining proceeds under the extension are $0.8X - 9.44$ where $X$ is the eventual sale price. Setting $0.8X - 9.44 = 32.8$ gives $X = \$52.8$ million — the assets can fall 12% from NAV and the extension still wins.

**Q3.** A $100 million fund makes two investments of $50 million each. Deal A exits for $90 million and, under a deal-by-deal carry rule, the GP immediately takes 20% of the $40 million gain. Deal B later exits for $30 million. Ignoring the hurdle, how much carry should the GP have earned on the fund as a whole, and how much must it repay under the clawback?

**A3.** The fund invested $100 million and returned $90 + 30 = \$120$ million, so total profit is $20 million and correct whole-fund carry is $20\% \times 20 = \$4$ million. The GP already took $20\% \times 40 = \$8$ million on Deal A, so it must repay $8 - 4 = \$4$ million under the clawback. The $4 million is the interest-free loan Litvak described: the GP held the LPs' money between Deal A's exit and the clawback.

**Q4.** A fund's star partner — one of two named key persons — resigns in year three of a five-year investment period. What happens automatically, and what three choices do the LPs have?

**A4.** A key-person event occurs and the investment period suspends automatically: the GP cannot call capital for new investments, though it may fund existing portfolio companies. Within the window the LPA sets (commonly 90 to 180 days), the LPs can (1) approve a replacement key person, (2) vote to reinstate the investment period, or (3) let the suspension stand, which ends the investment period and releases the uncalled capital.

---

**Next up:** 53 | How LPs Actually Pick a Fund: Due Diligence, Track Records, and the Reference Call — what institutions check before they commit, and why the reference call matters more than the track record.

---

*Facts verified: ILPA Principles recommendation of a two-thirds vote for no-fault GP removal, and market practice of 66.7–75% (up to 80–90%) thresholds for no-fault and majority to two-thirds for for-cause removal, with for-cause removal typically requiring a final court determination and forfeiture of future carry; SEC Private Fund Adviser Rules adopted August 23, 2023 and vacated in full on June 5, 2024 in National Association of Private Fund Managers v. SEC, No. 23-60471 (5th Cir. 2024); Litvak, K. (2009). "Venture Capital Limited Partnership Agreements: Understanding Compensation Arrangements." University of Chicago Law Review, Vol. 76, Iss. 1, pp. 161–218 — GP compensation has three elements (fee, carry, and distribution timing), and timing shifts can matter as much as fee or carry changes.*
