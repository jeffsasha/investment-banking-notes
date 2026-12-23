# 71 | The Automatic Stay and Adequate Protection: The Breathing Room — and Its Price

*Chapter 11 begins with a magic trick that is not really magic. One minute, every creditor with a lawyer, a lien, or a tow truck is racing to grab what it can. The next minute — the minute the petition is filed — almost all of that stops, everywhere, without anyone asking a judge first. That sudden silence is the automatic stay. It is the most powerful sentence in restructuring, and, like most powerful things, it is not free. Somebody pays for the breathing room. This article is about who, and how the bill is calculated.*

> **Learning goals.** After this article you can: (1) explain what the automatic stay under § 362 stops, what it does not stop, and why stopping the race preserves value; (2) distinguish stay relief for "cause" from relief where the debtor has no equity and the property is not necessary to an effective reorganization; (3) define adequate protection under § 361 and compute it three ways — cash payments, replacement liens, and the indubitable equivalent; (4) work the equity-cushion arithmetic that decides most stay fights; and (5) explain why time in bankruptcy can create value for a while and destroy it after that.
>
> **Prerequisites.** Articles 13 (restructuring 101), 25 (leveraged finance), 37 (distressed debt investing), 60 (DIP financing), 62 (Chapter 11 plans), and 65 (valuation in bankruptcy). You should already know what a secured claim is and why collateral value, not face value, decides what a secured creditor really owns.

## 1. The Race the Stay Exists to Stop

Start with the intuition, because the statute only makes sense once you see the problem it solves.

A distressed company is a pool of value that is usually worth more assembled than disassembled. A factory with its machines, workers, contracts, and customer relationships might be worth $100 million as a going concern. The same factory sold piecemeal — machines at auction, inventory at a discount, the building empty — might fetch $55 million. That $45 million gap is the entire economic case for reorganization, and it is fragile. It survives only if the pieces stay together long enough to be sold or refinanced as a business.

Without a stay, each creditor faces a prisoner's dilemma. Suppose you are owed $10 million and you can seize equipment worth $8 million today. If everyone waits and the business is sold whole, you might recover $9 million. But if everyone else grabs first, there may be nothing left for you at all. Waiting is collectively rational and individually terrifying. So rational creditors grab, the business is torn apart in the grabbing, and the collective outcome is the $55 million liquidation nobody wanted. Economists call this a **common-pool problem**: individually sensible enforcement destroys the shared asset.

The **automatic stay**, § 362(a) of the Bankruptcy Code, is the legal answer. The filing of a petition "operates as a stay, applicable to all entities," of, among other things:

- starting or continuing lawsuits and other proceedings against the debtor over pre-petition claims, § 362(a)(1);
- enforcing pre-petition judgments against the debtor or estate property, § 362(a)(2);
- any act to obtain possession of, or exercise control over, property of the estate, § 362(a)(3);
- any act to create, perfect, or enforce a lien against estate property, § 362(a)(4);
- setoff of pre-petition debts, § 362(a)(7) (subject to the preservation rules in § 553).

Three features deserve emphasis. First, it is **automatic**: no motion, no hearing, no judge's signature. The petition itself does the work, which matters because the race it stops would otherwise be won in the hours before a hearing could be scheduled. Second, it is **broad**: it binds creditors who never agreed to it, including secured creditors whose contracts say they may foreclose on default. Third, it protects **property of the estate** and the debtor, not the world: as a general rule it does not stay actions against non-debtor co-defendants, guarantors, or officers, which is why plaintiffs' lawyers in mass-tort cases fight so hard over whether claims against non-debtors are really claims against the estate in disguise.

Violating the stay is not a technicality. Acts taken in violation are generally treated as void or voidable, and § 362(k) gives an individual injured by a willful violation actual damages, costs, attorneys' fees, and in appropriate circumstances punitive damages. For a banker, the practical translation is simple: after the petition date, nobody touches collateral, sweeps accounts, or exercises setoff without a court order or very careful advice. The first phone call in many cases is not about valuation. It is about stopping an automatic debit.

## 2. What the Stay Does Not Stop

A stay that stopped everything would be a license to misbehave, so § 362(b) carves out exceptions. The ones a finance reader should know:

- **Criminal proceedings** against the debtor are not stayed, § 362(b)(1). Bankruptcy is a debt-adjustment system, not an immunity bath.
- **Governmental police and regulatory power**, § 362(b)(4): a regulator can generally continue an enforcement action to protect public health, safety, or welfare, though enforcing a money judgment against estate property is a different matter. The line between "regulating" and "collecting" generates real litigation.
- Certain **financial-contract safe harbors**, §§ 362(b)(6), (7), (17), and related provisions in §§ 555–562, let qualifying counterparties terminate and net derivatives, repos, and similar contracts despite the stay. The policy is contagion control: freezing a derivatives book mid-crisis could transmit the failure to healthy institutions. The cost is that a whole class of creditors can still run, which is one reason financial-company bankruptcies look nothing like industrial ones.
- Tax audits, assessments, and certain notices can proceed in limited ways under § 362(b)(9), even though collection is stayed.

Notice the pattern. Each exception is a place where Congress judged that the collective value of the stay was outweighed by something else — public safety, systemic stability, the criminal law. When you read a credit agreement and see a creditor demanding safe-harbor treatment or regulatory carve-outs, you are watching that judgment being negotiated in advance.

## 3. Getting Out: Relief From the Stay

The stay is breathing room, not a permanent injunction. Section 362(d) lets a party in interest ask the court to terminate, annul, modify, or condition it. Two routes decide most corporate cases.

**Route one: cause, including lack of adequate protection, § 362(d)(1).** "Cause" is flexible — bad-faith filing, failure to maintain insurance, waste of collateral, inability to propose a confirmable plan, and, most commonly, the absence of **adequate protection** for a secured creditor whose collateral is declining in value. If the debtor cannot protect the creditor against that decline, the creditor gets to enforce.

**Route two: no equity and not necessary, § 362(d)(2).** The court shall grant relief if (A) the debtor has no equity in the property and (B) the property is not necessary to an effective reorganization. Both prongs must hold. A single-asset real estate debtor whose building is underwater and who has no realistic plan is the classic loser under this test; an operating company whose plant is essential and whose plan is plausibly confirmable usually survives it, because "necessary to an effective reorganization" is read to mean necessary to a reorganization that is in prospect, not merely imaginable — the Supreme Court's framing in *United Savings Association of Texas v. Timbers of Inwood Forest Associates*, 484 U.S. 365 (1988), the case that also denied undersecured creditors compensation for the delay itself, a point we return to below.

Two specialized routes matter in practice. Section 362(d)(3) imposes a fast clock in **single asset real estate** cases: within 90 days of filing (or 30 days after the court determines the case is single-asset), the debtor must file a plan with a reasonable possibility of confirmation or start making monthly interest payments, or the stay lifts. And § 362(d)(4) targets schemes to delay or defraud creditors through serial filings affecting real property. Both are Congress saying: the breathing room is for reorganizing, not for stalling.

Procedure matters too. Stay-relief litigation is meant to be fast — § 362(e) sets an initial hearing within 30 days of the motion in many circumstances, with the stay continuing only under conditions the statute specifies. In a large case, the real negotiation usually happens before the hearing: the debtor offers adequate protection, milestones, and reporting; the creditor agrees to a cash-collateral or DIP order that keeps the stay in place on negotiated terms. The motion is leverage. The order is the deal.

## 4. Adequate Protection: Paying for the Pause

Here is the conceptual heart of the article. A secured creditor bargained for the right to seize and sell specific collateral on default. The stay takes that right away, possibly for months. The constitutional and statutory compromise is that the creditor's **interest in the collateral** — its value, not its contract rights in the abstract — must be protected against decline caused by the stay, the debtor's use of the property, or a priming DIP lien. That protection is **adequate protection**, and § 361 lists how it may be provided:

1. **Cash payments**, periodic or otherwise, to the extent the stay, use, sale, lease, or new lien results in a decrease in the value of the creditor's interest, § 361(1).
2. **An additional or replacement lien**, to the extent of that decrease, § 361(2).
3. **Other relief** that results in the creditor realizing the **indubitable equivalent** of its interest, § 361(3) — a phrase borrowed from Judge Learned Hand and deliberately demanding: the substitute must be so clearly equivalent that doubt is unreasonable. An administrative-expense promise alone does not count; the statute says so expressly.

Read § 361 carefully and notice what is missing. Adequate protection compensates for **decline in the value of the creditor's interest in the collateral**. It does not, by itself, pay contract interest to an undersecured creditor for the time value of being stayed. That was *Timbers*: an undersecured creditor is not entitled to post-petition interest as adequate protection merely because foreclosure is delayed. Oversecured creditors are different — § 506(b) allows post-petition interest and reasonable fees to the extent of the equity cushion — but that is a claim-allowance rule, not adequate protection. Confusing the two is the single most common analytical error in this area, and it is expensive: it overstates what an undersecured lender can demand and understates what an oversecured one will collect.

The second thing to notice: adequate protection is measured against the creditor's **interest**, which is capped at the value of its collateral. If a lender is owed $80 million secured by equipment worth $60 million, its secured interest is $60 million (the remaining $20 million is an unsecured deficiency claim, Article 37's territory). If the equipment declines to $55 million during the case because the debtor keeps using it, the decrease to be protected is $5 million — not interest on $80 million, and not the $20 million deficiency. Valuation, Article 65's battlefield, is therefore built into every adequate-protection fight from day one.

## 5. The Equity Cushion: Where Most Fights Are Won

In practice, the first adequate-protection question is whether the creditor needs any current protection at all, and the answer usually turns on the **equity cushion**: the excess of collateral value over the secured claim, expressed as a percentage of the claim.

```math
\text{Equity cushion} = \frac{\text{Collateral value} - \text{Secured claim}}{\text{Secured claim}}
```

A thick cushion protects itself. If collateral worth $120 million secures an $80 million loan, the $40 million cushion absorbs a lot of decline, accruing interest, and professional fees before the creditor's interest is impaired. Courts often treat a cushion in the range of roughly 20 percent or more as meaningful protection, though there is no statutory threshold and the trend matters as much as the level: a 25 percent cushion shrinking by 2 percent a month is a countdown, not a comfort.

### Worked example

Consider a fictional manufacturer, Harborline Industries, which files Chapter 11 owing its term lender $80 million, secured by plant and equipment appraised at $96 million on the petition date. Assume the collateral is declining in value by $1.2 million per month through use and market softness, and ignore taxes and fees for clarity.

- **Initial cushion:** $(96 - 80) / 80 = 20\%$, or $16 million of headroom.
- **After six months:** collateral is $96 - 6 \times 1.2 = \$88.8$ million. The cushion is $8.8 million, or $11\%$ of the claim. The creditor is still oversecured, so § 506(b) interest may accrue against the cushion — which means the cushion is being consumed from both sides, by falling collateral and a growing claim.
- **When does the cushion vanish?** At $1.2 million per month, $16 / 1.2 \approx 13.3$ months, before interest. With post-petition interest at, say, 8 percent on $80 million ($0.53 million per month) accruing against the cushion, the combined erosion is about $1.73 million per month and the cushion is gone in roughly $16 / 1.73 \approx 9.2$ months.

Now change one fact: suppose the appraisal is $76 million, not $96 million. The lender is undersecured by $4 million on day one. There is no cushion. Every month of use destroys $1.2 million of the lender's $76 million interest, and § 361 requires that decline to be made good — by cash payments of $1.2 million per month, by replacement liens on other assets of equivalent value, or by some indubitable equivalent. If Harborline has no cash and no unencumbered assets, it cannot provide adequate protection, and the lender has a strong § 362(d)(1) motion. The stay, in that world, is only as durable as the debtor's ability to pay rent on the collateral it is using. That sentence, honestly, is most of restructuring finance.

A third variation shows why replacement liens are the usual currency. Suppose Harborline has $30 million of unencumbered receivables and inventory generated post-petition. The court can grant the term lender a replacement lien on that new collateral to the extent of the $1.2 million monthly decline. No cash leaves the business, the lender's position is held whole on paper, and the case proceeds — provided the new collateral is real, perfected, and not already promised to the DIP lender. When you read a DIP or cash-collateral order (Article 60) and see "adequate protection liens," "507(b) superpriority claims," and "adequate protection payments" listed together, you are reading this menu being served: replacement liens first, cash if necessary, and a superpriority claim under § 507(b) as the backstop if the protection turns out, in hindsight, to have been inadequate after all.

## 6. Cash Collateral: The Stay's Sibling

One related concept deserves its own paragraph because bankers meet it on day one. **Cash collateral** — cash, deposit accounts, and cash equivalents in which both the estate and another entity have an interest, § 363(a) — cannot be used by the debtor without the secured party's consent or a court order after notice and a hearing, § 363(c)(2), and the court must prohibit or condition use as necessary to provide adequate protection, § 363(e). In a typical leveraged company, essentially every dollar in the bank is a lender's cash collateral. So the stay stops the lender from sweeping the accounts, and § 363 stops the debtor from spending them freely. The negotiated cash-collateral order — budget, milestones, reporting, adequate-protection package — is where the first real restructuring bargain is struck, usually within days of filing. If you want to know who has leverage in a case, read that order before you read the plan.

## 7. Does Breathing Room Actually Create Value?

The stay rests on an empirical bet: that pausing enforcement preserves more value than it costs. The honest answer from research is "for a while."

Covitz, Han, and Wilson (2006), in the Federal Reserve staff working paper *Are Longer Bankruptcies Really More Costly?*, used instrumental variables to deal with the obvious selection problem — hard cases take longer and recover less, which does not prove that length caused the loss. They found that creditor recovery rates **increase** with restructuring duration for roughly the first year and a half after default, then **decrease** thereafter, suggesting an optimal time in default that a large share of cases overshoot. That is the stay's economics in one result: early breathing room lets a business stabilize, be marketed, and be sold as a going concern; indefinite breathing room lets value leak out through fees, decay, and strategic delay.

Cross-country evidence points the same way from the other direction. Degryse, Ioannidou, Liberti, and Sturgess, in *When Do Laws and Institutions Affect Recovery Rates on Collateral?* (working paper, 2016), studied secured loans by a single bank across 16 countries and found that legal regimes granting creditors stronger enforcement rights — including the absence of an automatic stay, one component of the creditor-rights index they use — are associated with higher expected collateral recovery rates, with the effect strongest for movable, fast-depreciating collateral. Stronger creditor rights raise recoveries on collateral; they also, the broader literature suggests, change how much credit is supplied and at what price before anyone defaults. The stay is therefore not a free good or a pure transfer. It is a policy dial: turn it toward debtors and you preserve going concerns at the cost of secured recoveries and, plausibly, ex ante lending terms; turn it toward creditors and you get the reverse. Good restructuring analysis holds both sides of that dial in view at once.

## 8. How a Banker Uses This

Pull the threads together into a checklist you can actually run when a credit starts to wobble:

1. **Map the collateral and the cushion.** What secures what, what is it worth on a going-concern and a liquidation basis, and how fast is it declining? The cushion arithmetic in Section 5 predicts the stay fight before it is filed.
2. **Find the cash collateral.** Whose consent does the debtor need to operate next week, and what will that consent cost in liens, payments, milestones, and control?
3. **Check the exceptions.** Derivatives, repos, regulatory actions, and criminal matters may not be stayed at all; a model that assumes a total freeze will be wrong in exactly the cases where speed matters.
4. **Price the pause.** Adequate protection is a carrying cost of the case, like DIP interest and professional fees. A plan that needs eighteen months must fund eighteen months of decline, or the collateral — and the creditor's patience — runs out first.
5. **Watch the clock against the evidence.** If recoveries tend to peak around a year and a half, a case drifting past that without a sale or plan in sight is not being patient. It is spending the estate.

None of this requires loving or hating the stay. It requires seeing it clearly: a collective-action solution, priced through adequate protection, bounded by exceptions and relief motions, and justified only while the value it preserves exceeds the value it consumes.

## Common Misconceptions

- **"The stay stops all lawsuits involving the company."** It stops actions against the debtor and estate property, with statutory exceptions. Actions against non-debtor guarantors, officers, and co-defendants are generally not stayed unless a court extends protection, and criminal and many regulatory actions proceed under § 362(b).
- **"Adequate protection means the secured lender keeps getting contract interest."** No. Under § 361 it protects against decline in the value of the creditor's interest in collateral. *Timbers* denies undersecured creditors interest merely for the delay of foreclosure; oversecured creditors' post-petition interest comes from § 506(b) and is limited to the cushion.
- **"If the debtor has no equity, the lender automatically gets the property back."** Section 362(d)(2) also requires that the property not be necessary to an effective reorganization. Essential property in a plausibly confirmable case usually stays.
- **"A replacement lien is just paper, so it cannot be adequate protection."** Section 361(2) expressly allows additional or replacement liens to the extent of the decline. The fight is over whether the new collateral is worth what the order says it is — which is a valuation fight, not a legal impossibility.
- **"Longer in bankruptcy always means lower recoveries."** The evidence is hump-shaped: recoveries rise with duration for roughly eighteen months, then fall. Speed is a virtue only after the business has had enough room to be sold or fixed as a whole.

## Test Yourself

1. A lender is owed $50 million secured by inventory worth $44 million that is declining by $0.8 million per month. What must adequate protection cover each month, and what does it not cover?
   **Answer.** It must cover the $0.8 million monthly decline in the value of the lender's interest in the inventory — by cash, replacement liens, or an indubitable equivalent under § 361. It does not cover contract interest on the $50 million claim or the $6 million deficiency; the lender is undersecured, so *Timbers* denies interest for the delay itself, and the deficiency is an unsecured claim.
2. Collateral is worth $130 million securing a $100 million loan, declining $2 million per month, with § 506(b) interest accruing at $0.6 million per month against the cushion. Roughly when is the cushion exhausted?
   **Answer.** The cushion is $30 million. Combined erosion is $2.6 million per month, so $30 / 2.6 \approx 11.5$ months — sooner if fees also accrue against the cushion or the decline accelerates.
3. Why can a derivatives counterparty often terminate despite the stay, while a term lender cannot foreclose?
   **Answer.** Congress created safe harbors (§§ 362(b)(6), (7), (17) and 555–562) for qualifying financial contracts to limit contagion from frozen netting sets. Ordinary secured lending has no such harbor; the term lender's remedy is a § 362(d) motion and adequate protection, not self-help.
4. A debtor's only asset is an underwater office building, it has no operations, and its proposed plan depends on a refinancing no lender has committed to. Which stay-relief route fits, and why?
   **Answer.** Section 362(d)(2): no equity in the property and the property is not necessary to an *effective* reorganization, because the reorganization is not realistically in prospect. Section 362(d)(3)'s single-asset clock likely applies as well.

**Next up:** 72 | Cash Collateral Orders and the First-Day Fight: Who Controls the Money?

*Learning in public. Not investment advice — and not legal advice either.*
