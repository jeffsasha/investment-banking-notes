# 62 | Chapter 11 Plans: Classification, Cramdown, and the Absolute Priority Rule

*Article 61 was about restructuring around the creditors who would say no. This article is about the opposite technology: a court process that lets you restructure over their objection, in the open, with a judge checking the math. That technology is the Chapter 11 plan — and the two ideas that make it work are classification and cramdown.*

> **Learning goals.** After this article you can: (1) explain what a Chapter 11 plan actually does and why it can bind creditors who voted against it; (2) describe how claims are sorted into classes and why the sorting itself is a strategic weapon; (3) compute whether a class has accepted a plan under the two-thirds-in-amount, majority-in-number test, and what a blocking position costs; (4) run a recovery waterfall at different enterprise values and identify the fulcrum security; and (5) state the cramdown tests — best interests, feasibility, no unfair discrimination, and the absolute priority rule — and use them to judge whether a plan can be forced on a dissenting class.
>
> **Prerequisites.** Articles 03 (enterprise vs equity value), 13 (restructuring 101), 37 (distressed debt investing), 59 (workouts), 60 (DIP financing and prepacks), and 61 (liability management). You should be comfortable with seniority: who gets paid first, and what "secured" means.

## 1. The Problem a Plan Solves

Start where Article 59 left off. Outside bankruptcy, restructuring is contract law. To cut a bond's principal or push out its maturity, you generally need each affected holder to agree — those are sacred rights, and one holdout can refuse, hoping to be bought out at par while everyone else takes a haircut. Multiply that holdout by a thousand bondholders and the workout dies of free-riding: everyone wants the deal to happen, as long as someone else pays for it.

Chapter 11 replaces unanimity with a vote, and replaces the holdout's veto with a set of judicial tests. The debtor proposes a **plan of reorganization**: a document that says, class by class, what every creditor and shareholder gets — cash, new debt, new equity, or nothing — and what the reorganized company will look like. If the plan is **confirmed** by the court, it binds everyone, including creditors who voted no and creditors who never voted at all. Old claims are discharged and replaced by whatever the plan gives them. That binding effect is the entire point of the exercise, and it is why companies endure the cost and publicity of a filing.

But the power to bind dissenters is fenced in by rules, and the rules are where the finance lives. Three questions dominate every contested case. How are claims grouped for voting (**classification**)? What does the company turn out to be worth (**valuation**)? And can the plan be imposed on a class that rejected it (**cramdown**)? Get those three right and you understand most of what restructuring bankers and lawyers actually argue about.

One framing note before the detail. A plan is not a valuation opinion with a court stamp. It is a negotiated allocation of a contested number. Almost every fight below — over classes, over votes, over priority — is really a fight over who captures the reorganized company's value, conducted in legal vocabulary.

## 2. Classification: Sorting Claims Into Voting Classes

Creditors do not vote as individuals on the plan as a whole. They vote **by class**, and the plan proponent — usually the debtor — draws the class lines. Section 1122 of the Bankruptcy Code sets the basic rule: a class may contain only claims that are **substantially similar** to each other. It does not say that all substantially similar claims must be in the same class, and that gap is where strategy enters.

Some sorting is mechanical. Secured claims with different collateral or different lien priority go in different classes, because their legal rights differ: a first-lien lender secured by everything is not similarly situated to a second-lien lender behind it. Priority unsecured claims (certain taxes, wages) sit apart from general unsecured claims. Equity interests form their own class or classes. A typical leveraged capital structure might produce classes like: first-lien term loan, second-lien notes, senior unsecured notes, general unsecured trade claims, existing equity.

The contested sorting is within general unsecured claims. Can trade creditors who will keep supplying the company be classified separately from bondholders, and paid more? Sometimes yes — courts accept separate classification when there is a legitimate business or legal reason, such as keeping critical vendors whole so the business survives. What courts reject is **gerrymandering**: splitting similar claims purely to manufacture a friendly class that will vote yes, when confirmation requires at least one impaired class to accept (more on that below). The classic abuse is carving a small group of yes-votes into its own class while the identical no-votes sit in another. Judges look for that, and debtors who try it usually lose the classification fight and, with it, weeks of momentum.

Classification also interacts with **impairment**. A class is impaired if the plan alters its legal, equitable, or contractual rights — pays less, pays later, changes the instrument. Two shortcuts follow. An **unimpaired** class (paid in full, or reinstated on original terms) is deemed to accept; it does not vote. A class that receives **nothing** under the plan is deemed to reject; it does not vote either. Only impaired classes that receive something actually cast ballots. So when a debtor designs a plan, it is also designing the electorate: who votes, in what groups, and whose consent can be assumed or overridden.

## 3. The Vote: Two-Thirds in Amount, Majority in Number

For a class of claims to accept a plan, section 1126(c) requires acceptance by creditors holding **at least two-thirds in amount** and **more than one-half in number** of the allowed claims in the class that actually vote. Both tests must pass, and the denominator is claims voted, not claims outstanding — abstentions shrink the denominator rather than counting as no.

The two tests protect against opposite abuses. The amount test stops a crowd of small claimants from expropriating the holders of most of the dollars. The number test stops one giant holder from dragging hundreds of small creditors along. In practice the amount test is usually the binding one in bond and loan classes, where holdings are concentrated — which produces the most useful number in distressed investing, the **blocking position**: hold more than one-third of the amount that votes, vote no, and the class cannot accept.

Run the arithmetic once and it sticks. Suppose an unsecured class has $300 million of notes, and $240 million actually votes. Acceptance needs at least $160 million of yes votes (two-thirds of $240 million) plus a majority of voting holders. A fund that wants to block needs more than $80 million of no votes — just over one-third of the amount voting. If the notes trade at 40 cents, that blocking position costs roughly $32 million to assemble, and it buys a seat at the negotiating table out of all proportion to the dollars spent. This is why distressed funds obsess over percentages of an issue, not just price: 34% of a class is leverage; 20% is an opinion.

The number test occasionally bites in classes of small trade claims, where a debtor can win the dollars and lose the headcount. It also explains a grubby tactic courts police: splitting one claim into many small claims to manufacture numerosity. Votes procured or cast in bad faith can be designated — thrown out — under section 1126(e).

Before anyone votes, they must receive a court-approved **disclosure statement** containing "adequate information" to judge the plan (section 1125): projections, valuation, risks, liquidation analysis. Soliciting votes without one is prohibited, which is why prepackaged cases (Article 60) are careful to solicit prepetition under securities-law-compliant materials. The debtor also gets a head start: an **exclusivity period** (section 1121) of 120 days to file a plan and 180 days to solicit acceptances, extendable by the court but capped at 18 and 20 months respectively. During exclusivity, creditors cannot file a competing plan — one reason debtors file with a **restructuring support agreement** (RSA) already signed, locking up the votes of key classes before day one.

## 4. Valuation Decides Who Owns the Company

Every plan allocates the reorganized company's value, so every plan contains an implicit enterprise value — and the classes above and below that value have opposite incentives about what the number should be. Senior creditors, who will be paid in full at almost any plausible value, often prefer a low valuation: it wipes out juniors, ends the argument, and hands them the equity cheaply. Junior creditors and old equity argue for a high valuation, because each incremental dollar of value flows to them once seniors are covered.

The class where value runs out is the **fulcrum security**: the most senior class that is not paid in full, and therefore the class that receives the reorganized equity and effectively becomes the new owner. Finding the fulcrum is the central analytical task in a restructuring, and it moves with the valuation.

Here is a worked example. Meridian Components (fictional) files with this capital structure: $600 million first-lien term loan, $400 million second-lien notes, $300 million senior unsecured notes, and existing equity behind all of it. Ignore administrative claims and fees for clarity — in a real case they come off the top and everyone below gets less.

```math
\text{Recovery of a class} = \frac{\max(\min(\text{EV} - \text{claims senior to the class},\ \text{class claims}),\ 0)}{\text{class claims}}
```

| Enterprise value | First lien ($600m) | Second lien ($400m) | Unsecured ($300m) | Old equity |
|---:|---:|---:|---:|---:|
| $700m | 100¢ | 25¢ | 0¢ | 0 |
| $900m | 100¢ | 75¢ | 0¢ | 0 |
| $1,100m | 100¢ | 100¢ | 33¢ | 0 |
| $1,400m | 100¢ | 100¢ | 100¢ | $100m residual |

At a $900 million enterprise value, the waterfall is simple: the first lien takes $600 million, the second lien takes the remaining $300 million against its $400 million claim (75 cents), and the unsecured notes and equity get nothing. The second lien is the fulcrum. A natural plan gives the first lien a new $600 million loan (or cash), gives the second lien all of the new equity — worth $300 million if the reorganized company carries $600 million of debt against a $900 million value — and cancels the unsecured notes and old shares.

Now watch the incentives. If the unsecured noteholders can persuade the court the company is worth $1,100 million, they recover 33 cents and the second lien is paid in full; the fulcrum moves down. If the second lien persuades the court the value is $700 million, its own recovery falls to 25 cents on paper — but it still receives all the equity, and if the company is really worth more, it captures the upside alone. Senior classes arguing for low valuations while taking the equity is not hypocrisy; it is the rational move the rules create. This is also why valuation hearings feature dueling DCFs (Articles 06–07) with discount rates doing heavy lifting: a point or two of WACC, argued by experts, can move a class from zero to a third of its claim.

## 5. Confirmation: The Tests Every Plan Must Pass

Voting yes is not enough. Section 1129(a) lists requirements the court must find before confirming, and four of them do most of the work in practice.

**Best interests of creditors** (section 1129(a)(7)): each impaired holder who did not accept must receive at least as much under the plan as it would in a Chapter 7 liquidation. This is the floor under every recovery — the disclosure statement's liquidation analysis exists to prove it. A going-concern reorganization usually clears this easily; a plan that pays a dissenter less than liquidation value cannot be confirmed over that dissenter's objection.

**Feasibility** (section 1129(a)(11)): confirmation must not be likely to be followed by liquidation or another reorganization. The reorganized company needs a capital structure it can actually service — projections that are not fantasy, enough liquidity, maturities it can meet. A plan that deleverages too little and lands back in court in eighteen months ("Chapter 22") is what this test exists to prevent, though courts apply it with varying skepticism.

**At least one impaired accepting class** (section 1129(a)(10)): if any class is impaired, at least one impaired class must accept, not counting insider votes. This is the requirement that makes classification gerrymandering tempting and blocking positions valuable: without one genuine yes class, there is nothing to build a cramdown on.

**Good faith and legality**: the plan must be proposed in good faith and comply with the Code — the catch-all under which courts examine whether the case is a genuine reorganization or a litigation tactic dressed as one.

If every impaired class accepts (or is unimpaired), the plan is consensual and confirmation is comparatively smooth. The interesting case is when a class votes no — or is deemed to reject because it gets nothing — and the debtor asks the court to confirm anyway. That is cramdown.

## 6. Cramdown and the Absolute Priority Rule

Section 1129(b) lets the court confirm a plan over a dissenting impaired class if the plan **does not discriminate unfairly** and is **fair and equitable** toward that class. Those phrases have specific content for each kind of class.

For a dissenting **secured** class, fair and equitable generally means the holders keep their lien and receive deferred cash payments whose present value equals their allowed secured claim — they can be forced to take a new note instead of cash, but the note must be worth, in present-value terms, what they are owed. The fight then moves to the interest rate on that note: too low, and the present value is illusory. Courts build the rate from a base rate plus a risk adjustment, and a percentage point on a large claim is real money, so expect expert testimony. (The alternative paths — sale of the collateral with the lien attaching to proceeds, or the "indubitable equivalent" — matter in specific cases; the deferred-payment note is the workhorse.)

For a dissenting **unsecured** class, fair and equitable means one of two things: the class is paid in full in present-value terms, **or** no holder of a junior claim or interest receives or retains anything on account of that junior position. The second branch is the **absolute priority rule**: a senior dissenting class must be paid in full before any junior class gets a dollar. It is the waterfall from Section 4, enforced as law against a plan that tries to skip a rung.

Apply it to Meridian at a $900 million value. The unsecured class receives nothing, so it is deemed to reject. Can the plan be crammed down on it? Yes — provided old equity also receives nothing, which the plan already provides. The second lien, senior to the unsecured notes, takes the equity; that respects priority. Now change one term: the sponsor, which owns the old equity, keeps a 10% stake in the reorganized company "for continuity," while unsecured noteholders still get zero. That plan cannot be crammed down on the unsecured class. Equity is junior, the unsecured class is not paid in full, and equity retaining value violates absolute priority — full stop, however good the business reasons sound.

There are exactly three ways around that wall, and bankers should know all of them. First, **consent**: if the unsecured class votes to accept, absolute priority does not apply — it constrains cramdown, not deals. Classes routinely accept less than their strict entitlement in exchange for certainty and speed. Second, **gifting**: a senior class may voluntarily share part of *its own* recovery with a junior class — the second lien giving the sponsor or the unsecured notes a slice of the equity it was entitled to. Courts are divided on when a gift is really the senior class's property to give versus estate property that must follow priority, so gifting structures are drafted carefully and litigated often. Third, **new value**: old equity contributes genuinely new capital — cash, at a market-tested price — to buy its stake in the reorganized company. After the Supreme Court's decision in *Bank of America National Trust & Savings Ass'n v. 203 North LaSalle Street Partnership*, 526 U.S. 434 (1999), an exclusive opportunity for old equity to buy in, without exposing the stake to competing bids or a competing plan, violates absolute priority. New money is welcome; a sweetheart price is not.

**Unfair discrimination** is the horizontal counterpart to absolute priority's vertical rule: classes of equal priority cannot be treated materially differently without a legitimate reason. Paying trade creditors 80 cents and noteholders 20 cents, when both are general unsecured claims, needs a justification — preserving supply relationships can be one — beyond "the trade class votes yes and the notes vote no."

## 7. Putting It Together: Reading a Plan Like a Banker

When a plan lands on your desk, read it in the order the fights will occur. First, the class structure: who is grouped with whom, who is impaired, who is deemed to accept or reject, and whether any class looks engineered to manufacture the one required yes. Second, the valuation: what enterprise value the plan implies, where the fulcrum sits, and which classes gain or lose if the court finds a value 20% higher or lower — the sensitivity table in Section 4 is the template. Third, the votes: which classes have signed an RSA, where blocking positions sit, and what they cost at current trading levels. Fourth, the cramdown analysis for every dissenting class: best-interests floor, feasibility of the new capital structure, absolute priority respected or circumvented by consent, gift, or new value.

Notice what this framework does to negotiation. Because everyone can compute the cramdown outcome — the waterfall at the court's likely valuation — the bargaining range is anchored by law rather than by bluster. A junior class that would get zero in a cramdown but can delay confirmation, litigate valuation, and threaten an appeal often settles for a small recovery: not because priority entitles it to anything, but because peace is worth a few points of equity to the fulcrum class. Most plans are consensual in the end precisely because cramdown defines what happens if they are not.

That is also the honest answer to why Chapter 11, for all its cost, remains the benchmark against which Article 61's liability management exercises are judged. An LME reallocates priority by contract among the invited; a plan reallocates it by vote and judicial test, with dissenters bound but protected by best interests, feasibility, and absolute priority. Whether that protection is worth the fees and delay is a genuine debate. That the two systems price the same distressed capital structure differently is not.

## Common Misconceptions

**"Creditors vote on the plan as a whole."** They vote by class, and the debtor draws the class lines subject to the substantially-similar rule and anti-gerrymandering review. Unimpaired classes are deemed to accept and zero-recovery classes are deemed to reject without voting at all. Designing the electorate is half the battle.

**"A majority of creditors can force any deal."** Class acceptance needs two-thirds in amount *and* more than half in number of claims actually voted — and even a yes vote does not confirm a plan that fails best interests, feasibility, or, for dissenting classes, cramdown. Conversely, a class voting no does not kill a plan that satisfies section 1129(b).

**"Absolute priority means equity always gets wiped out."** It means equity cannot retain value over a dissenting, unpaid senior class. If the company is worth more than its debts, equity keeps the residual; if senior classes consent, or gift part of their recovery, or old equity buys in with market-tested new value, equity can survive an insolvent balance sheet too. Priority constrains cramdown, not consensual deals.

**"The fulcrum security is fixed by the capital structure."** It is fixed by the valuation. In the Meridian example the fulcrum is the second lien at $900 million, the unsecured notes at $1,100 million, and arguably the first lien's collateral cushion at lower values. Every valuation argument is, underneath, an argument about who the new owner will be.

**"Cramdown means the judge sets recoveries from scratch."** The judge tests the debtor's plan against statutory floors — liquidation value, feasibility, priority. The allocation itself comes from negotiation in the shadow of those tests, which is why most confirmed plans are consensual or near-consensual.

## Test Yourself

**Q1.** An unsecured class has $500 million of claims. Holders of $400 million vote: $260 million yes across 60 holders, $140 million no across 40 holders. Does the class accept?
*A1. Amount test: $260m / $400m = 65%, short of the required two-thirds (66.7%). Number test: 60 / 100 = 60%, which passes. Both must pass, so the class rejects. Note the denominator is claims voted ($400m), not claims outstanding ($500m) — and a blocking position needed only more than one-third of the $400m voted, i.e. over ~$133m of no votes; the $140m held was enough.*

**Q2.** Meridian's enterprise value is found to be $1,050 million instead of $900 million. What are the recoveries, and who is the fulcrum?
*A2. First lien: $600m in full (100¢). Remaining value $450m pays the second lien's $400m in full (100¢), leaving $50m for the $300m unsecured class — about 17¢. Old equity still gets nothing. The fulcrum moves to the unsecured notes: they are the most senior class not paid in full, and they would receive the reorganized equity (or its value) under a priority-respecting plan.*

**Q3.** A plan pays a dissenting unsecured class 30 cents and lets old equity retain 15% of the reorganized company in exchange for the sponsor's promise to keep managing the business. Confirmable?
*A3. Not as a cramdown. The unsecured class is not paid in full and a junior interest (old equity) retains property on account of its old position — a textbook absolute-priority violation. Management services are not the kind of new value that cures it; the sponsor would need to contribute new capital at a market-tested price (per 203 North LaSalle, no exclusive sweetheart buy-in), or the unsecured class would need to vote to accept, or a senior class would need to gift the stake out of its own recovery.*

**Q4.** Why might a senior class that could cram down a zero recovery on juniors still offer them a small slice of new equity?
*A4. Because cramdown is a right, not a free one. Juniors can litigate valuation and classification, delay confirmation, and appeal — during which the business bleeds fees and customers. A small gift out of the senior class's own recovery buys releases, speed, and a consensual plan. The settlement price reflects litigation risk and delay costs, not the juniors' strict entitlement under absolute priority.*

---

*Next up — **63 | Section 363 Sales: Selling the Company Inside Bankruptcy**: when the plan is not to reorganize the debtor but to auction it — credit bidding, free-and-clear sales, and why buyers love buying from a bankruptcy estate.*
