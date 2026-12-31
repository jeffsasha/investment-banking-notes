# 76 | Chapter 7 Liquidation: What the Trustee Actually Sells

*Chapter 11 gets the headlines because it is a negotiation. Chapter 7 is quieter and, in a way, more honest: nobody is pretending the company will be saved. A trustee takes the keys, sells what can be sold, abandons what cannot, sues over what was taken before the filing, and divides the money by a statutory ladder. If you want to understand what "liquidation value" really means in a restructuring model, this is the machine that produces it.*

> **Learning goals.** After this article you can: (1) explain who the Chapter 7 trustee is, how one is appointed, and what § 704 requires the trustee to do; (2) sort a debtor's assets into the four buckets that decide recoveries — encumbered, unencumbered, exempt or burdensome, and litigation claims; (3) describe how sales work under § 363, including free-and-clear sales and credit bidding; (4) run a full distribution waterfall under §§ 506, 507, and 726, including a secured creditor's deficiency claim; and (5) explain how the trustee is paid under § 326, and why that fee schedule shapes which cases get administered at all.
>
> **Prerequisites.** Articles 13 (restructuring 101), 63 (§ 363 sales), 68 (fraudulent transfers and avoidance actions), 71 (the automatic stay), and 75 (conversion and dismissal). You should already know the difference between a secured claim, a priority claim, and a general unsecured claim.

## 1. The Basic Idea: Replace the Owner With a Liquidator

Chapter 11 leaves management in place as debtor in possession and bets that a negotiated plan beats a fire sale. Chapter 7 makes the opposite institutional choice. Control passes to a **trustee** — a fiduciary for the estate, not for the debtor and not for any single creditor — whose job under § 704(a)(1) is to "collect and reduce to money the property of the estate" and close the estate "as expeditiously as is compatible with the best interests of parties in interest."

That last phrase is the whole tension of the chapter in one clause. Speed destroys value: a plant auctioned in thirty days fetches less than a plant marketed for six months. But delay also destroys value: insurance, security, property taxes, professional fees, and a deteriorating asset base all burn cash that would otherwise go to creditors. Every decision a Chapter 7 trustee makes — sell now or market longer, litigate or settle, operate briefly or shut the doors today — is that trade-off with a dollar sign on it.

Two consequences follow immediately, and bankers forget both.

First, **a corporation gets no discharge in Chapter 7.** Section 727(a)(1) limits the discharge to individual debtors. The corporate shell is simply emptied and left behind; nobody needs a discharge for an entity that will never operate again. (For individuals the discharge is usually the point of the filing, and exemptions under § 522 keep specified property out of the trustee's hands — which is why most consumer cases are "no-asset" cases.)

Second, **the trustee may operate the business only briefly and only with court authorization.** Section 721 allows the court to authorize operation "for a limited period" if it is in the best interest of the estate and consistent with orderly liquidation. Finishing work in progress, completing a seasonal sales cycle, or keeping a plant warm so it can be sold as a functioning unit can qualify. Running the company indefinitely in hopes of a turnaround does not — that is Chapter 11's job, and a case that needs it belongs there.

## 2. Who Is the Trustee, and Who Picks Them?

When a Chapter 7 case begins, the U.S. Trustee appoints an **interim trustee** from a panel of private trustees under § 701. Creditors then have a right, under § 702, to elect a trustee of their own choosing at the meeting of creditors — but the election mechanics are demanding: creditors holding at least 20% of eligible unsecured claims must request an election, and a candidate needs a majority in amount of the claims actually voting. In practice, elections are rare in small cases and occasionally fiercely contested in large ones, where unsecured creditors want a trustee who will pursue avoidance actions against insiders or lenders. If no election happens, the interim trustee simply serves.

Once in place, § 704 gives the trustee a checklist that reads like a job description for a one-person liquidation firm:

- Collect and reduce estate property to money (§ 704(a)(1)).
- Be accountable for all property received (§ 704(a)(2)).
- Investigate the debtor's financial affairs (§ 704(a)(4)) — this is where prepetition transfers to insiders get found.
- Examine proofs of claim and object to improper ones (§ 704(a)(5)) — every inflated claim that is knocked out raises everyone else's percentage recovery.
- Furnish information to parties in interest (§ 704(a)(7)) and file periodic and final reports (§ 704(a)(9)).

Notice what is *not* on the list: maximizing any particular creditor's recovery, saving jobs, or preserving the business except insofar as a going-concern sale raises the price. The trustee's client is the estate as a whole. The trustee can hire professionals — counsel, auctioneers, brokers — under § 327, paid as administrative expenses: necessary, and a cost that comes off the top of unsecured recoveries.

## 3. The Four Buckets: What the Trustee Actually Sells

Every asset on the debtor's balance sheet lands in one of four buckets, and the bucket — not the book value — decides whether unsecured creditors ever see a dollar from it.

**Bucket 1: Encumbered assets.** Property subject to a valid lien belongs, economically, to the secured creditor up to the value of its collateral. Under § 506(a), a claim is secured only to the extent of the value of the creditor's interest in the collateral; any excess claim is a general unsecured **deficiency claim**. If the collateral sells for more than the secured claim, the surplus belongs to the estate. If it sells for less, the secured creditor takes the proceeds (subject to the cost discussion below) and joins the unsecured pool for the shortfall.

This is why a balance sheet can show $200 million of assets and still produce a near-zero unsecured recovery: if $190 million of those assets are pledged to lenders, the trustee is really administering a $10 million estate with a $200 million costume on.

**Bucket 2: Unencumbered assets.** Cash, unpledged receivables, intellectual property nobody took a lien on, equity in subsidiaries, tax refunds, causes of action. This is the pool that pays administrative expenses, priority claims, and then general unsecured creditors. The trustee's core commercial job is converting this bucket to cash at the best net price: collecting receivables (often at a steep discount to face value, because customers dispute, delay, or are themselves shaky), selling inventory and equipment, and marketing intangibles like brands, patents, and customer lists — assets that are worth a great deal to the right buyer and nearly nothing at a general auction.

**Bucket 3: Burdensome or inconsequential assets — abandonment.** Under § 554, the trustee may abandon property that is burdensome to the estate or of inconsequential value and benefit. A contaminated parcel whose cleanup liability exceeds its value, obsolete equipment whose storage and auction costs exceed its price, a leasehold with no assignment value: the trustee gives them back rather than spend estate money administering them. Abandonment is the formal admission that some assets have negative net value *to the estate*, even if a secured creditor or a speculator might still want them. It is also, in environmental cases, one of the most litigated moves in the Code — the Supreme Court limited abandonment that would contravene state health and safety law in *Midlantic National Bank v. New Jersey Department of Environmental Protection*, 474 U.S. 494 (1986) — but the ordinary commercial point stands: the trustee is not obliged to lose money gracefully.

**Bucket 4: Litigation claims.** The estate owns the debtor's causes of action, including the avoidance powers from Article 68: preferences, fraudulent transfers, and claims against insiders. In many converted cases this bucket is the estate. The operating assets were fully encumbered and sold for the lenders' benefit in Chapter 11; what remains for unsecured creditors is a portfolio of lawsuits. The trustee must decide which to pursue, which to settle cheaply, and which to abandon as not worth the professional fees — a portfolio decision under uncertainty, exactly like a litigation funder's, except the funder's fees are paid from the same pool the lawsuits are meant to fill.

A useful mental formula for the whole chapter:

```math
\text{Unsecured recovery pool} = \text{unencumbered proceeds} + \text{surplus from encumbered sales} + \text{litigation recoveries} - \text{admin} - \text{priority}
```

Everything the trustee does moves one of those five terms.

## 4. How Sales Work: § 363 Without a Plan

The trustee sells estate property under § 363(b), which requires notice and a hearing for sales outside the ordinary course of business. In practice this means a motion, a marketing process proportionate to the asset, and a sale hearing where the court approves the winning bid as a sound exercise of business judgment. Article 63 covered the mechanics in the Chapter 11 context; three features matter even more in Chapter 7.

**Free and clear.** Under § 363(f), the trustee can sell property free and clear of liens and other interests if one of the statutory conditions is met — most commonly that the lienholder consents, or that the sale price exceeds the aggregate value of all liens, or that the interest is in bona fide dispute. The liens attach to the proceeds instead. This is what makes bankruptcy sales valuable to buyers: clean title, no successor liability surprises of the kind that poison out-of-court asset purchases, and a court order to wave at anyone who complains later. Buyers pay for that cleanliness, and the premium is real money to the estate.

**Credit bidding.** Under § 363(k), a secured creditor may bid its claim at a sale of its collateral — bidding paper instead of cash, up to the amount of its secured claim — unless the court orders otherwise for cause. Credit bidding protects the lender from a lowball cash sale of its collateral, and it sets a floor under the auction: a cash buyer must beat the lender's paper bid to win. For unsecured creditors, the important case is the reverse: if a third party outbids the lender in cash, the surplus above the secured claim flows to the estate. A well-run auction of encumbered property is therefore not just the lender's event; it is the unsecured creditors' option on any equity cushion in the collateral.

**The costs of selling encumbered property.** Who pays the auctioneer when the asset belongs economically to a lender? Section 506(c) lets the trustee surcharge collateral for the reasonable, necessary costs of preserving or disposing of it, to the extent the secured creditor benefited. In practice, trustees and lenders usually negotiate a **carve-out**: the lender agrees that a fixed amount of its collateral proceeds will fund the trustee's administration — including, in converted cases, a pot for unsecured creditors — in exchange for an orderly sale process and peace. When you read that a Chapter 7 case produced a small distribution to unsecured creditors despite fully encumbered assets, a negotiated carve-out is very often the reason.

The automatic stay still applies, so a secured creditor cannot simply seize its collateral on day one. It must seek stay relief under § 362(d) — usually straightforward in a liquidation, where there is no reorganization for the property to be necessary to — or wait for the trustee to sell or abandon. The stay here is mostly traffic management: a window for the trustee to decide whether the estate has an interest worth protecting.

## 5. The Waterfall: §§ 506, 507, and 726 With Numbers

Distribution in Chapter 7 is governed by § 726(a), which sets six tiers. Secured claims are handled first in economic substance — paid from their collateral under § 506 — and then the unencumbered pool flows down the § 726 ladder:

1. **Priority claims** in the order specified in § 507(a): administrative expenses first (§ 507(a)(2)), then certain wage claims (§ 507(a)(4)), employee benefit contributions, consumer deposits, and specified taxes (§ 507(a)(8)), among others. Within each § 507 paragraph, payment is pro rata if the money runs out mid-tier (§ 726(b)).
2. **General unsecured claims** that were timely filed (and certain tardily filed claims that qualify under § 726(a)(2)(C)).
3. **Tardily filed unsecured claims** that do not qualify for tier 2.
4. **Fines, penalties, and punitive damages** that are not compensation for actual pecuniary loss.
5. **Interest** at the legal rate from the petition date on claims paid in tiers 1–4.
6. **Anything left goes to the debtor** — in a corporate case, this almost never happens; if it does, the company was solvent and probably should not have been in Chapter 7.

Two wrinkles from earlier articles slot in here. In a case converted from Chapter 11, § 726(b) gives administrative expenses incurred in the Chapter 7 case after conversion priority over administrative expenses from the Chapter 11 phase — the new professionals get paid before the old ones, as Article 75 noted. And under § 510, claims can be subordinated — by agreement, or equitably for misconduct (Article 69) — which moves them down the ladder regardless of their nominal tier.

Now the arithmetic. Suppose a converted case, simplified:

- A plant and equipment, pledged to Lender A, sell for **$60 million** against A's claim of **$55 million**. Surplus to the estate: $5 million.
- A second facility, pledged to Lender B, sells for **$10 million** against B's claim of **$18 million**. B is secured to $10 million and holds an $8 million deficiency claim in the unsecured pool.
- Unencumbered assets: intellectual property sells for **$12 million**; receivables with a face value of $14 million collect **$8 million**; cash on hand is **$3 million**; avoidance-action settlements bring in **$4 million**.
- Chapter 7 administrative expenses (trustee, counsel, auctioneers, accountants): **$3.2 million**.
- Other priority claims (wages and taxes): **$6 million**.
- General unsecured claims, including B's $8 million deficiency: **$90 million**.

The estate pool for distribution is:

```math
\text{Pool} = 5 + 12 + 8 + 3 + 4 = \$32\text{m}
```

Pay administration and priority first:

```math
\text{Available for general unsecured} = 32 - 3.2 - 6 = \$22.8\text{m}
```

```math
\text{General unsecured recovery} = \frac{22.8}{90} \approx 25.3\%
```

Lender A is paid in full. Lender B recovers its $10 million of collateral value plus 25.3% of its $8 million deficiency — about $2.0 million — for a total of roughly $12.0 million on an $18 million claim, or about 67%. Notice how the deficiency claim dilutes everyone else: without B's $8 million in the pool, the other unsecured creditors would split $22.8 million over $82 million of claims, or 27.8%. An undersecured lender is simultaneously a secured creditor at the front of the line and an unsecured creditor diluting the back of it. That dual role explains a great deal of lender behavior in sale negotiations — including why lenders sometimes bid aggressively to keep collateral values, and therefore deficiency claims, in a range they prefer.

Also notice what did *not* appear: the $14 million face value of receivables contributed $8 million, and the plant's book value never entered the calculation at all. Liquidation value is a cash concept. Every haircut — collection discounts, auction costs, time, taxes on sale gains where applicable — comes out of the same pool before unsecured creditors are paid.

## 6. How the Trustee Gets Paid — and Why It Shapes the Case

Trustee compensation is capped by § 326(a) on a sliding scale applied to moneys disbursed or turned over to parties in interest (excluding the debtor, but including secured claim holders): up to 25% of the first $5,000, 10% of the next $45,000, 5% of the next $950,000, and reasonable compensation up to 3% of amounts above $1 million. The cap is a ceiling, not an entitlement — the court awards reasonable compensation under § 330 — but in asset cases the statutory maximum is the reference point everyone negotiates around.

Say a trustee disburses $40 million in total. The § 326(a) cap is:

```math
0.25(5{,}000) + 0.10(45{,}000) + 0.05(950{,}000) + 0.03(39{,}000{,}000)
= 1{,}250 + 4{,}500 + 47{,}500 + 1{,}170{,}000 = \$1{,}223{,}250
```

About 3.1% of disbursements at that scale. Two incentive effects follow, and both are visible in real cases.

First, **the fee is a percentage of money moved, including money paid to secured creditors.** A trustee who runs a large sale of encumbered property earns a fee on the lender's recovery too, which is one reason lenders negotiate carve-outs and fee arrangements up front rather than litigating § 506(c) surcharges afterward.

Second, **small estates are hard to administer.** In a case with $30,000 of unencumbered assets, the cap on the trustee's own fee is roughly $3,750, out of which the trustee must do the investigation, claims review, sale, and reporting — before paying any professionals. The predictable result is that trustees focus their energy where recoveries justify it, abandon marginal assets quickly, and close no-asset cases fast. That is not laziness; it is the fee schedule working as designed. If you are an unsecured creditor in a small case hoping the trustee will chase a speculative fraudulent-transfer claim, understand that you are asking someone to finance your option with their time.

The same logic explains the trustee's litigation settlements in Bucket 4. A claim with a 50% chance of recovering $2 million after two years and $400,000 of legal fees has an expected net value to the estate of about $600,000 before discounting — and a certain settlement of $700,000 today beats it. Trustees settle most avoidance actions for exactly this reason, and creditors who complain that the trustee "gave away" a claim usually have not priced the fees and the risk.

## 7. Closing the Case

When the assets are sold, the claims reconciled, and the money distributed, the trustee files a final report and account, and the court closes the case under § 350(a). Unclaimed distributions are handled under § 347 — money owed to a creditor who cannot be found is paid into court and eventually escheats under the applicable rules. A closed case can be reopened under § 350(b) to administer newly discovered assets — the forgotten bank account, the tax refund that arrives years later — which is why "closed" in bankruptcy means "finished unless something turns up," not "sealed forever."

For the corporate debtor, there is no emergence, no fresh start, no reorganized company. The entity is an empty shell that its owners may dissolve under state law or simply abandon to administrative dissolution. The fresh-start accounting of Article 66 belongs to Chapter 11; Chapter 7's ending is a final accounting, not a new set of books.

## Common Misconceptions

- **"Chapter 7 means everything is sold at fire-sale prices."** Not necessarily. The trustee's duty is to maximize net recovery compatible with expeditious closing, and § 363 sales with proper marketing — especially free-and-clear sales of a business unit — can approach going-concern value. Fire sales happen when assets are perishable, the estate cannot fund a marketing period, or nobody wants the asset at any price. The discount is a fact to investigate, not a definition.
- **"Unsecured creditors get nothing in Chapter 7."** Often true, but it is an empirical outcome, not a rule. Section 5's example paid general unsecured creditors about 25 cents on the dollar, because there was an equity cushion in encumbered property and real unencumbered value. The right question is never "Chapter 7 or Chapter 11?" in the abstract; it is "which buckets have value, and who stands in front of me?"
- **"The trustee works for the unsecured creditors."** The trustee is a fiduciary for the estate and all parties in interest, bound by the Code's priority ladder. In an insolvent case that usually aligns the trustee with unsecured creditors against insiders — but the trustee also owes duties that can cut the other way, including respecting valid liens and objecting to inflated unsecured claims.
- **"A secured creditor with a deficiency is just a secured creditor."** Under § 506(a) it is both: secured to the value of its collateral, and a general unsecured creditor for the rest, diluting the unsecured pool and voting (in Chapter 11) in the unsecured class to that extent. Ignoring the deficiency claim overstates everyone else's recovery.
- **"Abandoned assets are worthless."** Abandonment under § 554 means the asset has no net value *to the estate* after liens, costs, and liabilities. A lender may still foreclose on it profitably, and a speculator may buy it from the debtor afterward. "Inconsequential to the estate" and "worthless to everyone" are different statements.

## Test Yourself

1. A debtor's assets sell for $80 million in total. Of that, $70 million is proceeds of collateral securing a $75 million loan, and $10 million is unencumbered. Administrative expenses are $2 million, priority tax claims are $3 million, and other general unsecured claims are $45 million. What is the general unsecured recovery rate?
   **Answer.** The lender is secured to $70 million and holds a $5 million deficiency claim. The estate pool is the $10 million of unencumbered proceeds (there is no surplus from the collateral). After $2 million of administration and $3 million of priority claims, $5 million remains for general unsecured claims of $45 million + $5 million = $50 million. Recovery is $5m / $50m = 10%. The lender's total recovery is $70 million plus 10% of $5 million, or $70.5 million on a $75 million claim.
2. A trustee is deciding whether to litigate a fraudulent-transfer claim. Counsel estimates a 40% chance of recovering $5 million in two years, with $600,000 of fees incurred either way. The defendant offers $1.2 million to settle today. Ignoring discounting, should the trustee settle?
   **Answer.** The expected gross recovery from litigating is 0.40 × $5m = $2.0m; net of $0.6m of fees, the expected net is $1.4m. That exceeds the $1.2m settlement on a pure expected-value basis — but only by $200,000, before discounting two years of delay, the risk that fees overrun, and the cost of keeping the case open. A trustee could reasonably take the certain $1.2m, and a creditor challenging the settlement would need to argue the probability or recovery estimates are too low, not merely that $5 million is bigger than $1.2 million.
3. All of a debtor's operating assets are fully encumbered, and the only unencumbered asset is a warehouse with an expected sale price of $200,000, against $60,000 of sale costs, $90,000 of unpaid property taxes that are a lien on the property, and $80,000 of environmental remediation the estate would have to fund to sell it. What should the trustee do, and under what section?
   **Answer.** The net value to the estate is $200,000 − $60,000 − $90,000 − $80,000 = −$30,000. The property is burdensome and of inconsequential benefit to the estate, so the trustee should abandon it under § 554 (subject to the *Midlantic* limitation if abandonment would contravene health and safety law), rather than spend estate resources to produce a negative recovery. The tax lienholder and any secured parties can pursue the property outside the estate.
4. In a case converted from Chapter 11, the estate has $4 million. Chapter 7 administrative expenses incurred after conversion are $1 million, unpaid Chapter 11 administrative expenses are $2 million, priority wage claims are $1.5 million, and general unsecured claims are $20 million. Who gets paid, and how much?
   **Answer.** Under § 726(b), post-conversion Chapter 7 administrative expenses have priority over pre-conversion Chapter 11 administrative expenses. So the $1 million of Chapter 7 administration is paid first, then the $2 million of Chapter 11 administration, leaving $1 million. Priority wage claims of $1.5 million are next in the § 507 order and share that $1 million pro rata — about 67 cents on the dollar. General unsecured creditors receive nothing. Note the practical lesson from Article 75: conversion does not rescue unpaid Chapter 11 professionals; it subordinates them to the new case's costs.

**Next up:** 77 | Involuntary Bankruptcy: When Creditors File Against You

*Learning in public. Not investment advice — and not legal advice either.*
