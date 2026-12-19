# 67 | Executory Contracts and Leases: Assume, Reject, or Renegotiate

*Every struggling company is sitting on a pile of promises it made in better times — store leases signed at the peak, supply deals priced for a bigger business, a headquarters it no longer needs. Chapter 11 hands the debtor a remarkable power over those promises: keep the good ones, walk away from the bad ones, and pay the counterparty in bankruptcy dollars. This article is about how that power works, and what it is worth.*

> **Learning goals.** After this article you can: (1) explain what makes a contract "executory" and why that label matters; (2) state what assumption requires — cure, compensation, and adequate assurance — and what assignment adds; (3) compute a landlord's capped rejection-damages claim under § 502(b)(6) and translate it into expected recovery; (4) describe the deadlines and interim-payment rules that govern leases while the debtor decides; and (5) use § 365 the way bankers do — as a portfolio-triage and renegotiation tool whose value shows up in EBITDA, cure cash, and claim dilution.
>
> **Prerequisites.** Articles 13 (restructuring 101), 37 (distressed debt investing), 62 (Chapter 11 plans), and 63 (Section 363 sales). You should be comfortable with the idea that general unsecured claims share pro rata in whatever value is left for them.

## 1. The Option Hiding in Every Contract

Start with the intuition. Outside bankruptcy, a contract is a contract. If you signed a ten-year lease at above-market rent, you pay it, sublet at a loss, or negotiate your way out — and the landlord has no reason to help you. The contract's downside is yours.

Section 365(a) of the Bankruptcy Code changes that. It provides that the trustee — in most Chapter 11 cases, the debtor in possession — "subject to the court's approval, may assume or reject any executory contract or unexpired lease of the debtor." Two verbs, and they are the whole game:

- **Assume**: keep the contract, on its original terms, and perform going forward.
- **Reject**: stop performing, and let the counterparty file a claim for its damages.

Read that as an options trader would. Every executory contract becomes an option the estate can exercise either way. A below-market lease is an in-the-money asset: assume it, or assume and assign it to a buyer for cash. An above-market lease is a liability you can put back to the landlord, converting years of future rent into a single unsecured claim that will be paid at whatever cents on the dollar the plan delivers. The debtor cherry-picks across its whole contract portfolio, keeping winners and discarding losers. No counterparty consented to this when it signed; it is simply the price of doing business with a company that later files.

Court approval sounds like a constraint, but in practice it is a light one. Courts apply a **business judgment** standard: if the debtor articulates a sound business reason — the store loses money, the supply contract is above market, the service is no longer needed — rejection is routinely approved. The judge is not asked whether rejection is fair to the counterparty. It almost never is, in any colloquial sense. The question is only whether it benefits the estate.

Two features make the option especially valuable. First, the debtor generally decides contract by contract; there is no requirement to treat similar counterparties alike. Second, the *threat* of rejection is itself a negotiating weapon. A landlord facing a capped unsecured claim (section 5 below) will often accept lower rent, a shorter term, or a blend-and-extend rather than be rejected. A large share of the value § 365 creates never shows up in a rejection motion at all — it shows up in amended contracts signed quietly during the case. When a retailer's rent expense drops 15% in Chapter 11 without closing many stores, this is usually why.

## 2. What Counts as Executory?

The Code never defines "executory contract," which is an odd omission for such a central term. Courts have filled the gap with the definition proposed by Professor Vern Countryman in his 1973 article *Executory Contracts in Bankruptcy: Part I*, 57 Minnesota Law Review 439: a contract under which the obligations of both parties are so far unperformed that failure by either to complete performance would constitute a **material breach** excusing the other party's performance.

The intuition is clean. Section 365 exists for contracts where performance still has to flow in both directions — goods for payment, space for rent, services for fees. If only one side still owes performance, there is nothing to assume or reject:

- If the counterparty has fully performed and only the debtor owes money, that is just a claim. The supplier who delivered goods pre-petition and awaits payment cannot be "rejected"; it files a proof of claim like everyone else.
- If the debtor has fully performed and only the counterparty owes performance, that is an asset of the estate, enforceable like any receivable.

Only the genuinely two-sided middle — material obligations outstanding on both sides — gets the assume/reject option. A supply agreement with deliveries and payments still to come qualifies. A lease qualifies (the Code lists "unexpired leases" separately, so leases are covered even if you doubt they fit Countryman). An intellectual property license where the licensee must pay royalties and the licensor must maintain exclusivity usually qualifies. A completed loan, by contrast, does not: the lender has performed by funding, and the borrower's remaining obligation to repay is a claim, not an executory contract. That is why § 365 cannot be used to reject debt itself — debt is handled by the plan, not by rejection.

Edge cases generate real litigation, because the label decides who holds the option. Is a contract where one side's remaining duty is trivial — filing a report, maintaining records — still executory? Under Countryman, no: the unperformed obligation must be material. Bankers rarely litigate this themselves, but they should know the fight exists, because a counterparty arguing "this contract is not executory" is arguing the debtor has no walk-away right at all.

One more piece of vocabulary. Many contracts contain an **ipso facto clause**: a provision purporting to terminate or modify the contract automatically if a party files for bankruptcy or becomes insolvent. Section 365(e) makes such clauses generally unenforceable in bankruptcy. The counterparty cannot pull the plug merely because the debtor filed; the contract stays alive until the debtor assumes, rejects, or the applicable deadline runs. Without this rule, § 365 would be pointless — every well-lawyered contract would self-destruct on filing.

## 3. Assumption: Keep It, Cure It, Prove You Can Perform

Assumption is not free. Section 365(b) imposes three requirements when the debtor is in default:

1. **Cure** the default (or provide adequate assurance of prompt cure) — pay the arrears.
2. **Compensate** the counterparty for actual pecuniary losses from the default.
3. **Provide adequate assurance of future performance** — evidence the reorganized debtor can actually pay rent, take deliveries, and so on.

Note what cure means in cash terms. Pre-petition arrears on an assumed contract are not treated like other unsecured claims, paid in plan currency at a discount. They are paid in full, in cash, promptly, as the price of keeping the contract. This makes cure amounts a first-order item in any restructuring model: a debtor assuming hundreds of store leases may need tens of millions of dollars of cure cash at emergence, and in a Section 363 sale (article 63) the buyer typically funds cure for the contracts it takes. When you read a sale motion, the schedule of assumed contracts with estimated cure amounts is one of the most informative exhibits in the case — it is the buyer telling you, in dollars, which contracts it actually values.

Assumption is also all-or-nothing. The debtor must take the contract **cum onere** — with its burdens. It cannot assume the favorable pricing clause and reject the minimum-purchase clause in the same agreement. Cherry-picking happens *across* contracts, never *within* one. (Whether two documents are one contract or two severable contracts is, predictably, litigated.)

For shopping-center leases, § 365(b)(3) raises the adequate-assurance bar: the debtor or assignee must show, among other things, that rent will be paid, that percentage-rent provisions will not be gutted, and that the tenant mix will not be disrupted. Landlords of malls lobbied for this protection, and it gives them more leverage than an ordinary office landlord has.

## 4. Assume and Assign: Selling the Contract

The most bankerly use of § 365 is assumption *and assignment*. Under § 365(f), the debtor may assign an executory contract or lease to a third party even if the contract contains an anti-assignment clause — those clauses are generally overridden — provided the assignee gives adequate assurance of future performance. Cure must still be paid, but the counterparty's consent is not required.

This turns favorable contracts into saleable assets. A retailer with below-market leases in prime locations owns something a buyer will pay for, even if the retailer's own business is worthless. Lease-designation rights in retail cases are routinely auctioned: a buyer pays for the right to pick which leases to take, then assumes and assigns them to itself or to new tenants.

A quick valuation. Suppose a store lease has eight years remaining at $1.2 million per year, while market rent for the space is $1.6 million. The annual spread is $0.4 million, and its present value at an 8% discount rate is:

```math
PV = 0.4 \times \frac{1 - 1.08^{-8}}{0.08} = 0.4 \times 5.75 \approx \$2.3\text{m}
```

That $2.3 million is roughly what the leasehold is worth to an assignee before cure payments and transaction costs. If unpaid pre-petition rent (the cure) is $0.3 million, the estate might realize on the order of $2 million from a contract that, on the debtor's own books, was just a rent expense. Multiply across a portfolio of good locations and lease value can rival the value of inventory in a retail liquidation.

There are limits. Section 365(c) bars assumption or assignment where applicable law excuses the counterparty from accepting performance from a different party — classic examples are personal-services contracts and, in many courts' reading, certain non-exclusive intellectual property licenses, where the licensor cannot be forced to accept a substitute licensee. Government contracts and some franchises raise similar issues. The practical lesson: before valuing a contract portfolio, check which contracts are actually assignable. The best contract in the pile is sometimes the one that cannot move.

## 5. Rejection: Breach, Not Erasure — and the Caps

Rejection is widely misunderstood, so be precise. Section 365(g) provides that rejection "constitutes a breach" of the contract, deemed to have occurred immediately before the bankruptcy filing. Two consequences follow.

First, the counterparty's remedy is a damages claim, and because the breach is deemed pre-petition, that claim is a **general unsecured claim** — it queues with trade payables and unsecured notes, and gets paid whatever the plan pays that class. The debtor does not pay rejection damages in cash at rejection; it issues the counterparty a ticket in the unsecured pool.

Second, rejection is a breach, not a rescission. It does not unwind rights already granted under the contract. The Supreme Court settled this in *Mission Product Holdings, Inc. v. Tempnology, LLC*, 587 U.S. 370 (2019): a debtor-licensor rejected a trademark license and argued the licensee could no longer use the marks. The Court held, 8–1, that rejection operates as a breach, and just as a licensor's breach outside bankruptcy does not revoke a license already conveyed, rejection in bankruptcy cannot claw it back. The licensee could keep using the trademarks; the estate owed damages for whatever performance it stopped providing. The general principle travels well beyond trademarks: rejection frees the debtor from *performing*, but it does not let the estate recapture property rights it already transferred.

Congress has also capped the two most politically sensitive categories of rejection damages:

- **Landlords (§ 502(b)(6)).** A landlord's claim for lease-termination damages cannot exceed the rent reserved for the greater of one year or 15% of the remaining lease term, capped at three years, plus unpaid rent already due. The cap is a ceiling, not an entitlement — actual damages (for example, after re-letting the space) can be lower.
- **Employees (§ 502(b)(7)).** Damages from rejecting an employment contract are capped at roughly one year's compensation, plus unpaid amounts due. Executives with golden parachutes discover that bankruptcy is where parachutes go to shrink.

Now the worked example. Take the mirror image of section 4's lease: a money-losing store with eight years left at $1.2 million per year — $9.6 million of remaining contractual rent — and $0.3 million of unpaid pre-petition rent. If the debtor rejects, the landlord's allowed claim is:

```math
\text{Cap years} = \min\bigl(3,\ \max(1,\ 0.15 \times 8)\bigr) = 1.2 \text{ years}
```

```math
\text{Allowed claim} = 1.2 \times \$1.2\text{m} + \$0.3\text{m} = \$1.74\text{m}
```

The landlord's $9.6 million rent stream becomes a $1.74 million unsecured claim. If general unsecured creditors recover ten cents on the dollar, the landlord ultimately receives about $174,000 — under 2% of the remaining rent it was promised. That gap, between contractual entitlement and bankruptcy recovery, is exactly the leverage that makes landlords renegotiate instead.

Scale it up, because bankers meet § 365 at portfolio level. Imagine the retailer rejects 40 such leases. Remaining contractual rent shed: $384 million. New unsecured claims created: $69.6 million. Suppose the unsecured pool previously held $200 million of claims sharing $20 million of plan value — a 10% recovery. Adding the landlord claims dilutes everyone:

```math
\text{New recovery} = \frac{20}{200 + 69.6} \approx 7.4\%
```

Existing unsecured creditors lose about a quarter of their recovery to the landlords' capped claims, and the landlords collectively receive about $5.2 million for $384 million of promised rent. This dilution arithmetic is why unsecured creditors' committees scrutinize rejection decisions, and why your model of any retail or restaurant case needs a rejection-claims line, not just a rent-savings line. Rent saved improves EBITDA; claims created dilute recoveries. Both belong in the analysis.

## 6. The Clock, and Paying While You Decide

The option to decide is not open-ended, and it is not free while it lasts.

For nonresidential real property leases where the debtor is the tenant, § 365(d)(4) sets a hard clock: assume or reject within **120 days** of filing (or by plan confirmation, if earlier). The court may extend once by **90 days** for cause; any further extension requires the landlord's written consent. Miss the deadline and the lease is deemed rejected and the space must be surrendered. That 210-day maximum without landlord consent is why retail cases move so fast — the debtor must triage its entire store fleet, negotiate with landlords, and often run a lease auction inside roughly seven months.

While deciding, the debtor must timely perform its post-petition lease obligations under § 365(d)(3) — in plain terms, pay current rent. There is no free occupancy while you think it over. For other executory contracts, the debtor generally has until plan confirmation to decide (§ 365(d)(2)), though the counterparty can ask the court to set an earlier deadline, and a counterparty that keeps performing post-petition at the debtor's request may earn an administrative-expense claim — paid ahead of general unsecured claims — for the benefit conferred on the estate. The details matter for cash forecasting: the first months of a case include full rent on stores that will eventually be rejected, which is one reason DIP budgets (article 60) are built week by week.

## 7. Where Congress Took the Option Away

Section 365's general rule has carved-out regimes where the debtor's freedom is deliberately curtailed. Three are worth knowing.

**Collective bargaining agreements.** In *NLRB v. Bildisco & Bildisco*, 465 U.S. 513 (1984), the Supreme Court held that a Chapter 11 debtor could reject a collective bargaining agreement under § 365's ordinary standard — and could even modify it unilaterally before court approval without committing an unfair labor practice. Congress responded within months by enacting § 1113, which pulled labor agreements out of § 365 and imposed a demanding process: the debtor must propose modifications necessary to permit reorganization, share information, bargain in good faith, and persuade the court that the union refused without good cause and that the balance of the equities clearly favors rejection. Section 1114 does similar work for retiree benefits. Labor is not just another contract, and the Code now says so explicitly.

**Intellectual property licenses.** In *Lubrizol Enterprises, Inc. v. Richmond Metal Finishers, Inc.*, 756 F.2d 1043 (4th Cir. 1985), the court allowed a debtor-licensor's rejection to strip the licensee of its right to use licensed technology, leaving only a damages claim. The technology industry revolted, and Congress enacted the Intellectual Property Bankruptcy Protection Act of 1988, adding § 365(n): if the debtor-licensor rejects, the licensee may elect to retain its rights under the license for its duration, provided it keeps paying royalties. Note the famous gap — the Code's definition of "intellectual property" omits trademarks, which is precisely the gap *Tempnology* later filled through the breach-not-rescission principle.

**Aircraft and ships.** Section 1110 gives secured parties and lessors of aircraft equipment (and certain vessels) special rights: the debtor generally has 60 days to cure defaults and agree to perform, or surrender the equipment. Airlines therefore negotiate with lessors under a much tighter clock than a retailer faces with landlords — one reason aircraft lease restructurings happen so quickly after an airline filing.

There is also protection running the other way. If the *landlord* is the debtor and rejects a lease, § 365(h) lets the tenant elect to remain in possession for the balance of the term, offsetting damages against rent. The debtor's option was never meant to let a bankrupt landlord evict a performing tenant and re-let at a higher rent.

## 8. How Bankers Actually Use This

Pull the threads together and § 365 shows up in four places in a banker's work.

**Footprint and cost restructuring.** In retail, restaurant, and healthcare cases, the lease and contract portfolio *is* the restructuring. The model needs store-level four-wall economics, a triage into keep / renegotiate / reject, cure cash for the keeps, rejection claims for the rejects, and the EBITDA bridge from rent savings. A plan that assumes rent savings without the corresponding claims pool — or claims without the savings — is telling only half the story.

**Sale processes.** In a Section 363 sale, which contracts the buyer assumes, what cure it funds, and which leases get designated for later assignment are core economics, negotiated as hard as headline price. Anti-assignment override under § 365(f) is what makes a contract portfolio transferable at all; § 365(c) exceptions are the diligence trap.

**Recovery analysis.** Rejection claims are often the largest single source of new unsecured claims in a case. Estimating them — lease by lease, with the § 502(b)(6) cap — is essential to any unsecured recovery or fulcrum-security analysis (article 37). Landlords, knowing their capped position, frequently organize, trade their claims, or cut deals for assumption on amended terms.

**Renegotiation leverage, pre- and post-filing.** Even the *prospect* of a filing changes contract negotiations, because counterparties can compute their capped-claim outcome as well as you can. Out-of-court amendments signed in the shadow of § 365 are a quiet but real part of liability management (article 61).

The honest caveat: § 365 is powerful, not magic. It cannot reject funded debt, it cannot rewrite a contract's terms without the counterparty's agreement (assume means assume *as written*), cure must be paid in real cash, and the 120-day lease clock forces decisions before the business plan is fully proven. Used well, though, it is the single most important cost-restructuring tool in Chapter 11 — the mechanism by which a company sheds the promises of its former self.

## Common Misconceptions

- **"Rejection terminates the contract."** No — rejection is a breach deemed to occur pre-petition (§ 365(g)). Rights already granted survive, as *Tempnology* held for trademark licenses. The debtor stops performing; it does not erase history.
- **"The debtor can keep the good clauses and reject the bad ones."** No. Assumption is cum onere: the whole contract, burdens included. Cherry-picking works across contracts, not within one.
- **"Our contract says it terminates automatically if they file."** That ipso facto clause is generally unenforceable under § 365(e). The contract survives filing until the debtor decides or the deadline runs.
- **"The landlord gets all the remaining rent as a claim."** No. Section 502(b)(6) caps the claim at the greater of one year or 15% of the remaining term (maximum three years), plus unpaid rent due — and the cap is a ceiling, not a guarantee.
- **"Cure amounts get paid like other unsecured claims, at a discount."** No. Cure is the price of assumption and is paid in full, promptly, in cash. Budget for it.
- **"The anti-assignment clause blocks a sale of the business."** Generally no — § 365(f) overrides anti-assignment clauses if the assignee gives adequate assurance, subject to § 365(c) exceptions for contracts where the counterparty cannot be forced to accept a substitute performer.

## Test Yourself

**Q1.** A lease has 20 years remaining at $2 million per year, with $0.5 million of unpaid pre-petition rent. The debtor rejects. What is the landlord's maximum allowed claim under § 502(b)(6)?

*A1. Cap years = min(3, max(1, 0.15 × 20)) = min(3, 3) = 3 years. Maximum claim = 3 × $2m + $0.5m = $6.5m — against $40m of remaining contractual rent. And it is a general unsecured claim, so expected cash recovery is that amount times the unsecured recovery rate.*

**Q2.** A supplier delivered $5 million of goods pre-petition and has not been paid; no further deliveries are owed. Can the debtor reject this "contract" to avoid paying?

*A2. No. The supplier has fully performed, so under the Countryman test the arrangement is not executory — there are no material unperformed obligations on both sides. The supplier simply holds a $5m general unsecured claim. Section 365 gives no walk-away right where only the debtor still owes performance.*

**Q3.** A debtor-licensor rejects a patent license and a trademark license. What happens to each licensee?

*A3. The patent licensee can elect under § 365(n) to retain its rights for the license term, provided it continues paying royalties. Trademarks are outside § 365(n)'s definition of intellectual property, but after Mission Product Holdings v. Tempnology, 587 U.S. 370 (2019), rejection is a breach, not a rescission, so the trademark licensee likewise keeps the rights already granted; the estate's obligation to perform further is converted into a damages claim.*

**Q4.** A retailer assumes 200 leases with aggregate cure of $30 million, rejects 40 leases creating $69.6 million of capped claims, and cuts annual rent by $48 million. Name the three places these numbers hit the restructuring analysis.

*A4. (1) Liquidity/emergence cash: the $30m cure is paid in full in cash, so it belongs in the DIP budget and sources-and-uses. (2) EBITDA: $48m of annual rent savings lifts projected EBITDA and therefore enterprise value and debt capacity. (3) Recoveries: the $69.6m of new general unsecured claims dilutes existing unsecured creditors' percentage recovery under the plan.*

---

*Next up — **68 | Fraudulent Transfers and Avoidance Actions: Clawing Back Pre-Bankruptcy Payments**: what happens when the estate reaches back before the filing to undo transfers that left creditors holding the bag.*
