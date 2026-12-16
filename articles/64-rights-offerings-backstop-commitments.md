# 64 | Rights Offerings and Backstop Commitments: Who Funds the Exit?

*Confirming a plan is only half the job. On the effective date, somebody has to wire real cash — to repay the DIP, pay fees, and leave the reorganized company with enough liquidity to survive its first quarter. Very often, that somebody is the creditors themselves, buying new equity at a discount, with a subset of them paid a fee to guarantee the money shows up.*

> **Learning goals.** After this article you can: (1) explain why a Chapter 11 plan needs new cash at emergence and where that cash can come from; (2) describe how a rights offering works — who gets rights, how they are priced, and what happens to rights nobody exercises; (3) compute the value of a subscription right and show who actually pays for the discount; (4) explain what a backstop commitment is, how the backstop premium is set, and why courts scrutinize it; and (5) judge when a rights offering beats the alternatives — exit debt, a private placement, or a sale.
>
> **Prerequisites.** Articles 03 (enterprise vs equity value), 13 (restructuring 101), 26 (equity capital markets beyond the IPO), 37 (distressed debt investing), 60 (DIP financing), and 62 (Chapter 11 plans). You should be comfortable with the fulcrum security — the class where the value breaks — because that class is usually the one being asked for the new money.

## 1. The Problem: A Plan Is a Promise, Emergence Is a Wire

Article 62 ended with a confirmed plan: classes classified, votes counted, cramdown standards met. But confirmation is a court order, not a bank balance. To go effective, the debtor typically has to pay, in cash, on day one:

- **The DIP loan** (article 60), which almost always must be repaid or refinanced at emergence;
- **Administrative and professional fees** — the lawyers, bankers, and advisors who ran the case, plus cure costs for assumed contracts;
- **Cash distributions** promised to senior classes that are not taking paper;
- **Opening liquidity** — enough cash on the balance sheet that the reorganized company does not trip straight back into distress.

Add those up and you get the **uses of cash at emergence**. Against them stand the **sources**: cash on hand, a new exit term loan or revolver, asset-sale proceeds — and, very frequently, new equity. A company that just proved it had too much debt cannot solve its emergence bill by borrowing all of it. Some of the money has to be equity, and equity in a freshly reorganized company is not something you can sell to the general public on a Tuesday. There is no roadshow for a coal company exiting Chapter 11.

So the debtor turns to the people who already own the risk: its creditors, above all the fulcrum class that is receiving the reorganized equity anyway. The instrument is the **rights offering**: existing claimholders are given the right — not the obligation — to buy new shares of the reorganized company, pro rata to their claims, at a price set at a discount to the value the plan assigns to that equity. And because "the right, not the obligation" is a problem when the plan *needs* the cash, a group of large holders signs a **backstop commitment**: a binding promise to buy every share the rights offering fails to sell, in exchange for a fee called the **backstop premium**.

That pair — discounted rights plus a paid guarantee — is the standard equity check in modern Chapter 11. It is also, not coincidentally, one of the most litigated value transfers in restructuring. This article is about seeing both sides of it clearly.

## 2. How a Rights Offering Actually Works

Strip away the bankruptcy wrapper and a rights offering is a familiar equity capital markets tool (article 26): existing holders get first refusal on new shares, pro rata, so nobody is diluted without being offered the chance to pay to stay whole. In Chapter 11 the mechanics have their own flavor:

1. **Eligible holders.** Rights usually go to one or two impaired classes — typically the fulcrum class and sometimes the class just above or below it. Holders of allowed claims as of a **record date** receive subscription rights in proportion to their claims.
2. **Subscription price.** The price per share is set at a **discount to plan value** — the per-share equity value implied by the enterprise value the plan was confirmed on. Discounts of 20–45% are common; they are the inducement to wire new money into a company the market just watched go bankrupt.
3. **Exercise window.** Holders elect to subscribe (and fund into escrow) during a window that usually runs alongside plan solicitation, so the debtor knows the money is committed before confirmation.
4. **Oversubscription.** Holders who exercise in full may ask for extra shares — the ones other holders leave behind — usually allocated pro rata among those who asked.
5. **The backstop.** Whatever is still unsubscribed after oversubscription, the backstop parties must buy, at the same subscription price. The debtor therefore knows, from the day the backstop agreement is signed, that the full amount will be raised if the plan goes effective.
6. **Securities-law plumbing.** Shares issued under a plan are generally exempt from Securities Act registration under **Section 1145** of the Bankruptcy Code, which is one reason debtors prefer to raise the equity inside the plan rather than through a registered offering. Rights are typically **non-transferable** — you cannot sell your right to someone else; you exercise it or lose it — and participation may be limited to accredited investors, which quietly excludes smaller holders.

That last point matters more than it looks. In a public-company rights issue, a holder who cannot or will not subscribe can sell the rights and capture their value. In Chapter 11, the right usually dies unexercised, and its value is captured by whoever buys the leftover shares — the oversubscribers and the backstop parties. Keep that in mind; it is where the money moves.

## 3. The Discount Is Not Free Money — It Is a Transfer

Here is the single most important piece of arithmetic in this article. The discount does not create value. It **reallocates** the reorganized equity from creditors who do not subscribe to creditors who do.

Suppose the plan values the reorganized equity (fully diluted, after the new money comes in and the emergence uses are paid) at $E$, and the rights offering raises $R$ of new cash at a discount $d$ to plan value per share. Subscribers pay $R$ and receive shares worth, at plan value:

```math
\text{Value of rights shares} = \frac{R}{1 - d}
```

The excess over the cash paid,

```math
\text{Discount value} = \frac{R}{1-d} - R = R \cdot \frac{d}{1-d},
```

has to come from somewhere, and the only somewhere available is the rest of the equity pie: the shares distributed to the fulcrum class on account of its claims shrink by exactly that amount (plus whatever the backstop premium takes). So every dollar of discount value is a dollar transferred from the class as a whole — including non-participants — to the subscribers.

Two corollaries follow, and both surprise people the first time:

- **If every holder exercises exactly pro rata, the discount is neutral** (ignoring the backstop premium). Each holder's distribution shrinks, but each holder buys back the shrinkage at the discounted price, in proportion. The discount only bites when participation is uneven.
- **The value of your right is measurable.** Per dollar of claim in the eligible class, if the class has claims of $C$, your right lets you invest $R/C$ and receive shares worth $(R/C)/(1-d)$. The profit, $(R/C) \cdot d/(1-d)$ per dollar of claim, is the points of recovery you gain by exercising — and lose, relative to your classmates, by not exercising.

This is why distressed investors talk about rights offerings in "points" of recovery, and why a creditor who cannot fund its rights — a CLO with reinvestment limits, a fund at the end of its life, a holder who is not accredited — can watch several points of its recovery walk over to the holders who can.

## 4. The Backstop: Selling Certainty, at a Price

A rights offering without a backstop is a hope. The plan's feasibility — a legal requirement for confirmation, Section 1129(a)(11) — depends on the emergence cash actually arriving. So the debtor buys certainty from the holders best able to provide it: a subset of large fulcrum creditors, often the ad hoc group that negotiated the restructuring support agreement (RSA) in the first place.

In exchange for committing to purchase all unsubscribed shares, backstop parties typically receive:

- **A backstop premium**, commonly in the range of roughly 3–10% of the offering amount, usually paid in new shares (sometimes cash). It is owed whether or not the backstop is ever drawn — it is the price of the commitment, like an underwriting fee or an insurance premium.
- **A ticking fee** in some deals, accruing over time until closing, compensating parties for keeping capital committed while the case drags on.
- **Expense reimbursement and termination payments** if the deal falls apart for specified reasons.
- **The unsubscribed shares themselves**, bought at the discounted subscription price — which, per section 3, is where the real upside sits if participation is low.
- Often, **governance**: board seats in the reorganized company, reflecting that the backstop parties are about to become its largest owners.

In return, backstop parties sign the RSA, vote for the plan, and accept conditions and termination rights that are heavily negotiated: the commitment typically dies if the plan is not confirmed by an outside date, if the plan changes materially, or if the debtor breaches the agreement. The debtor, for its part, will usually seek court approval of the backstop agreement early in the case, because an approved, binding commitment is what lets it tell the court — and every other creditor — that the exit financing is real.

Is the premium fair? That is genuinely contested, and it is the right question. The backstop party is taking real risk: it commits capital months before emergence, at a fixed price, in a company whose value could fall; if the plan value turns out to be optimistic, the backstop buys the most shares at the worst moment. But the backstop party is also frequently the party that negotiated the plan value, the discount, and its own premium, while holding enough of the fulcrum class to control the vote. Both things are true at once, which is why these fees get litigated.

## 5. A Worked Example

Take a stylized case. All figures in $ millions.

**The setup.** A manufacturer emerges with a plan enterprise value that, after exit debt, values the reorganized equity at **$600** on a fully diluted basis. The fulcrum class — unsecured notes — has **$500** of claims and receives the equity. Emergence uses (repay the DIP, fees, opening cash) require **$180** of new equity, raised through a rights offering to the noteholders at a **25% discount** to plan value. An ad hoc group holding 30% of the notes backstops the offering for a premium of **8% of the offering**, paid in shares valued at plan value.

**Step 1: Slice the equity pie.**

| Piece | Value at plan value | % of equity |
|---|---:|---:|
| Rights offering shares: $180 / (1 − 0.25)$ | $240.0 | 40.0% |
| Backstop premium shares: 8% × $180 | $14.4 | 2.4% |
| Distribution to noteholders on their claims | $345.6 | 57.6% |
| **Total reorganized equity** | **$600.0** | **100%** |

**Step 2: Two identical creditors, different choices.** Each holds $50 of notes (10% of the class).

- **The participant** exercises in full: wires 10% × $180 = $18, receives rights shares worth $24, plus its distribution of 10% × $345.6 = $34.56. Total value $58.56, less the $18 cash wired, for a net recovery of $40.56 — **81.1 cents** on its claim.
- **The non-participant** wires nothing and receives only the $34.56 distribution — **69.1 cents**.

The 12-cent gap is exactly the right's value from section 3: per dollar of claim, $(180/500) \times 0.25/0.75 = 0.12$. Nothing about the company changed; the non-participant simply funded the participant's bargain through dilution of the distribution pool.

**Step 3: The backstop group's extra.** The ad hoc group holds $150 of notes. On top of its pro rata economics, it collects the entire $14.4 premium — worth 9.6 cents per dollar of *its* claims, paid for by diluting everyone. And if participation is weak — say 40% of the rights go unexercised — the backstop must buy an extra $72 of shares worth $96 at plan value, capturing another $24 of discount value that non-participants left on the table. In the extreme, the backstop group can end up owning well over half the reorganized company: its distribution, its own rights shares, the premium shares, and the leftovers.

**Step 4: Sanity-check the neutrality claim.** If every noteholder exercised pro rata and there were no backstop premium, the distribution pool would be $600 − $240 = $360, and our $50 holder would net $36 + $24 − $18 = $42. With the premium, full participation nets $40.56 — the $1.44 difference is exactly its 10% share of the $14.4 premium. So under full participation, the discount washes out and the only real cost to the class is the premium. The discount becomes a wealth transfer only to the extent participation is uneven — which, in practice, it always is.

## 6. When It Goes to Court: Peabody and Pacific Drilling

The tension above is not hypothetical. In **Peabody Energy's** 2016–17 Chapter 11, the plan raised about $1.5 billion of new money: a $750 million rights offering at a 45% discount to plan value, alongside a $750 million private placement of preferred stock at a 35% discount, with backstop parties receiving an 8% commitment premium plus a 2.5% ticking premium, paid in stock. Creditors who were shut out of the private placement argued the structure violated the Bankruptcy Code's equal-treatment rule — Section 1123(a)(4), which requires the same treatment for each claim in a class — because only holders who signed the backstop and plan-support agreements could access the best-priced paper. The Eighth Circuit ultimately upheld the plan in *In re Peabody Energy Corp.*, 933 F.3d 918 (2019), reasoning in substance that the extra value compensated backstop parties for the commitments and risks they took on, rather than being extra payment on their claims.

A year earlier, in **Pacific Drilling**, the bankruptcy judge pushed back on a proposed $500 million equity raise in which the backstop fee was 8% of the entire raise, questioning whether the fee bore any relationship to the actual risk and whether it was a plum opportunity reserved for a favored group. The deal was revised. Read together, the two cases sketch the current boundary: backstop compensation is legitimate payment for a real commitment, but courts will ask whether the fee is sized to the risk, whether access was genuinely open to similarly situated holders, and whether the discount-plus-premium package is quietly re-cutting the plan's recoveries in favor of insiders.

For a banker, the practical lesson is to build the record before anyone asks: market-check the fee against comparable deals, open backstop participation to eligible holders on the same terms where possible (often through a joinder window), and be able to show the math of section 3 — who gains, who pays, and why the certainty was worth the price.

## 7. Rights Offering vs the Alternatives

A rights offering is one way to fund the exit, not the only one. The honest comparison:

- **Exit debt** (term loan, revolver, new notes) avoids dilution and needs no creditor vote, but it re-levers a company that just delevered, and lenders will cap it at a multiple the reorganized cash flows can carry. Most plans use exit debt *and* new equity together.
- **A private placement to a sponsor or strategic investor** brings a single check and possibly governance or operational help, but the price is negotiated bilaterally, existing creditors get no chance to participate, and equal-treatment and control fights follow.
- **A Section 363 sale** (article 63) sidesteps the funding problem entirely by selling the business — at the cost of giving up the reorganized company's upside and accepting whatever the auction clears.
- **A rights offering** keeps ownership with the fulcrum class, is executable inside the plan under Section 1145, and — with a backstop — delivers certainty a court can rely on for feasibility. Its costs are the discount transfer, the premium, and the exclusion of holders who cannot fund.

The choice usually turns on two questions: how much equity the balance sheet truly needs, and whether the fulcrum holders *want* to own this company. If they do, the rights offering is not just financing; it is the mechanism by which the new owners buy in at a price they helped set. That is precisely why everyone else watches the discount and the premium so closely.

## Common Misconceptions

- **"The discount is a gift from the company."** There is no company money to gift. The discount is paid by diluting the distribution to the eligible class; non-participants subsidize participants. If participation were perfectly pro rata, the discount would wash out entirely.
- **"The backstop premium is only paid if the backstop is drawn."** No — the premium pays for the commitment itself, like an underwriting fee. It is typically owed at closing whether the offering was fully subscribed or the backstop bought half of it.
- **"Rights offerings are fair because everyone gets rights."** Everyone in the eligible class gets rights, but rights that are non-transferable and require fresh cash are worth very different amounts to a hedge fund with dry powder and to a holder that legally or practically cannot fund. Equal rights, unequal ability to use them — that gap is where value moves.
- **"A bigger discount means a better deal for creditors."** A bigger discount means a bigger transfer from non-participants to participants and a bigger prize for the backstop. For the class as a whole, it creates nothing; it may even signal that plan value is soft and subscribers needed bribing.
- **"The backstop parties are just lenders providing a service."** Sometimes. Often they are also the fulcrum holders who negotiated the plan, will own the reorganized company, and take board seats. Price the commitment as financing, but analyze the parties as incoming owners.

## Test Yourself

**Q1.** A plan values reorganized equity at $800 million. A rights offering raises $200 million at a 20% discount to plan value, backstopped for a 5% premium paid in shares at plan value. How is the equity pie sliced?

*A1. Rights shares are worth $200 / 0.80 = $250 million (31.25% of the equity). The premium is 5% × $200 = $10 million (1.25%). The distribution to the eligible class on its claims is $800 − $250 − $10 = $540 million (67.5%).*

**Q2.** In the worked example of section 5, a creditor holds $25 million of the $500 million note class and cannot participate. A classmate with the same holding exercises in full. What is each one's net recovery in cents, and what explains the difference?

*A2. Each is 5% of the class. The participant wires $9 million, receives rights shares worth $12 million plus a $17.28 million distribution: net $20.28 million, or 81.1 cents. The non-participant receives only $17.28 million, or 69.1 cents. The 12-cent gap is the value of the subscription right per dollar of claim, $(180/500) \times (0.25/0.75) = 0.12$, transferred through dilution of the distribution pool.*

**Q3.** Why would a debtor pay an 8% backstop premium instead of simply pricing the rights offering at a deeper discount to ensure it sells?

*A3. A deeper discount still leaves subscription voluntary — holders who cannot fund still cannot fund, and the debtor has no guarantee the full amount arrives, which puts plan feasibility at risk. The backstop converts a hope into a binding commitment the court can rely on, and the premium is the price of that certainty and of the capital committed during the case. The trade-off is real, though: the premium is a certain cost to the class, while a deeper discount only transfers value if participation is uneven — which is why courts and committees ask whether the fee is sized to the actual risk.*

**Q4.** An unsecured creditors' committee is reviewing a proposed rights offering with a 40% discount and a 10% backstop premium, open only to an ad hoc group. Name three questions it should ask.

*A4. (1) Is the discount justified by genuine uncertainty in plan value, or is plan value set low to make the rights valuable to insiders? (2) Was backstop participation opened to all eligible holders on the same terms — for example through a joinder window — and is the 10% premium in line with comparable deals for the risk actually taken? (3) What happens to holders who cannot fund — are rights transferable, is there an oversubscription mechanism, and how many points of recovery do non-participants lose to participants and the backstop? Bonus: what termination rights let the backstop walk away, and does the commitment really guarantee feasibility?*

---

*Next up — **65 | Valuation in Bankruptcy: The Fight Over What the Company Is Worth**: every number in this article — the discount, the premium, the fulcrum — depends on one contested input, the enterprise value, and in Chapter 11 that number is argued in court like a fact.*
