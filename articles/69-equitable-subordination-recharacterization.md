# 69 | Equitable Subordination and Recharacterization: When Debt Is Not Really Debt

*Every capital structure has a label problem waiting for a bad year. In good times, calling an insider's money a "loan" costs nobody anything. In bankruptcy, that one word decides whether the sponsor queues with the trade creditors or stands behind them with the shareholders — and creditors will litigate the label hard.*

> **Learning goals.** After this article you can: (1) explain the difference between equitable subordination and recharacterization — they sound similar and do very different things; (2) state the three-part *Mobile Steel* test for equitable subordination under § 510(c); (3) apply the multi-factor substance-over-form test courts use to decide whether an advance was really debt or equity; (4) run the recovery math under each outcome and see who actually gains; and (5) spot, in diligence, the insider-loan features that invite a challenge.
>
> **Prerequisites.** Articles 3 (enterprise vs. equity value), 8 (LBO analysis), 13 (restructuring 101), 62 (Chapter 11 plans and the absolute priority rule), 65 (valuation in bankruptcy), and 68 (fraudulent transfers and avoidance actions). You should be comfortable with secured vs. unsecured claims and pro rata recoveries.

## 1. Two Doctrines, Two Different Questions

Start with the scene. A sponsor owns a leveraged company. Two years before the filing, when outside lenders would no longer lend, the sponsor wired in $100 million. The paperwork calls it a loan: there is a note, an interest rate, a maturity date. Now the company is in Chapter 11, the unsecured pool is short, and every dollar the sponsor recovers as a "creditor" is a dollar the bondholders and trade creditors do not get. They will attack the claim. But there are two distinct attacks, and confusing them is the most common error in this area.

**Recharacterization** asks: *what was this money, in substance, when it went in?* If the advance was really a capital contribution — equity wearing a loan costume — the court treats it as equity. No misconduct is required. The question is purely classificatory: debt or equity? The holder's claim disappears as a claim and becomes an interest, which in an insolvent case usually means it recovers nothing.

**Equitable subordination** asks a different question: *even if this is genuine debt, did the holder behave inequitably in a way that harmed other creditors?* If so, the court may push the claim down the queue — subordinate it to some or all other claims — but only to the extent needed to offset the harm. The claim stays a claim; its place in line changes.

A useful shorthand:

| | Recharacterization | Equitable subordination |
|---|---|---|
| Core question | Was it ever really debt? | Did the creditor act inequitably? |
| Misconduct needed? | No | Yes, generally |
| Result | Claim becomes an equity interest | Claim keeps its nature, loses its place |
| Remedy scope | All-or-nothing classification | Calibrated to the harm; can be partial |
| Main authority | Courts' equitable power to test validity of debts; multi-factor tests | 11 U.S.C. § 510(c); *Mobile Steel* test |

Both doctrines mostly target **insiders** — sponsors, controlling shareholders, officers, affiliates — because outsiders rarely get to set the terms of their own claims against a company they control. But neither doctrine is limited to insiders by its terms; a non-insider who engages in sufficiently inequitable conduct can be subordinated too, though courts demand more egregious conduct from non-fiduciaries.

## 2. Equitable Subordination: The Conduct Remedy

The statutory hook is short. Section 510(c) of the Bankruptcy Code provides that, after notice and a hearing, the court may "under principles of equitable subordination, subordinate for purposes of distribution all or part of an allowed claim to all or part of another allowed claim," and may order that any lien securing the subordinated claim be transferred to the estate. Note what the statute does *not* do: it does not define the principles. Congress codified a judge-made doctrine and left its content to case law.

The doctrine's roots are old. In *Pepper v. Litton*, 308 U.S. 295 (1939), a controlling shareholder had caused his company to confess judgment to him for supposedly unpaid salary, positioning himself to swallow the assets ahead of real creditors. The Supreme Court refused to let the form of the claim decide the matter, holding that a bankruptcy court, sitting in equity, may "sift the circumstances surrounding any claim to see that injustice or unfairness is not done." Insider claims, the Court said, get rigorous scrutiny.

The working test comes from the Fifth Circuit's decision in *Benjamin v. Diamond (In re Mobile Steel Co.)*, 563 F.2d 692 (5th Cir. 1977). Equitable subordination requires:

1. **Inequitable conduct** by the claimant;
2. **Injury to other creditors, or an unfair advantage** to the claimant, resulting from that conduct; and
3. **Consistency with the Bankruptcy Code** — subordination must not contradict the statutory distribution scheme.

What counts as inequitable conduct? The recurring fact patterns are: fraud or illegality; breach of fiduciary duty by an insider; using the debtor as an alter ego or instrumentality; and — most relevant for bankers — **substituting debt for equity capital in an undercapitalized company**, i.e., the sponsor funding with "loans" what should have been equity, so that if things go wrong the sponsor shares the creditors' recovery instead of absorbing the first loss. Control matters: a lender that merely enforces its contract rights is generally fine; a lender that takes over the borrower's decisions and uses that control to advantage itself at other creditors' expense is in danger.

Two limiting principles keep the doctrine from becoming a general fairness override. First, it is **remedial, not penal**: the claim is subordinated only to the extent necessary to offset the harm. If the inequitable conduct caused $30 million of injury, the court should not subordinate a $100 million claim in full just to punish. Second, **undercapitalization alone is usually not enough** — courts typically want undercapitalization *plus* something: misleading creditors, siphoning assets, overreaching in terms, or the like. A sponsor that honestly funds a thinly capitalized company on documented, market-ish terms has a real defense.

## 3. Recharacterization: The Classification Remedy

Recharacterization needs no villain. The court simply looks past the label and asks whether the advance had the economic substance of debt: an obligation to repay a fixed sum, on a fixed schedule, regardless of how the business performs. Equity, by contrast, is residual risk capital — repaid only if value remains after creditors, with returns that depend on success.

Because substance is fact-specific, courts use multi-factor tests borrowed largely from federal tax law. The most cited is the eleven-factor test the Sixth Circuit adopted in *Bayer Corp. v. MascoTech, Inc. (In re AutoStyle Plastics, Inc.)*, 269 F.3d 726 (6th Cir. 2001), drawn from *Roth Steel Tube Co. v. Commissioner*, 800 F.2d 625 (6th Cir. 1986). The factors:

1. The names given to the instruments evidencing the indebtedness;
2. Presence or absence of a fixed maturity date and payment schedule;
3. Presence or absence of a fixed interest rate and interest payments;
4. The source of repayment;
5. Adequacy or inadequacy of capitalization;
6. Identity of interest between creditor and stockholder;
7. Whether the advances were secured;
8. The company's ability to obtain outside financing;
9. The extent to which advances were subordinated to outside creditors;
10. Whether advances were used to acquire capital assets; and
11. Presence or absence of a sinking fund for repayment.

No single factor controls, and the list is not a scorecard you tally mechanically — although in practice, diligence teams do exactly that as a first pass. The factors that tend to matter most are the economic ones: Was the company adequately capitalized when the money went in? Could it have borrowed from an outsider on anything like these terms? Was repayment realistically expected from cash flow, or only from a hoped-for turnaround or sale? Were interest and principal actually paid when due, or endlessly deferred, PIK'd, and extended by the same people on both sides of the table?

Notice the overlap with fraudulent-transfer law from Article 68. An undercapitalized company that pays its sponsor a dividend invites a § 548 claim; an undercapitalized company that takes sponsor "loans" instead of equity invites recharacterization. Both doctrines police the same temptation: the insider arranging to be treated as a creditor in the downside while keeping the equity upside.

## 4. The Recovery Math: Who Gains, and How Much

Doctrines are abstract; distributions are not. Take a simple case.

**Setup.** After secured claims and priority claims are paid, $180 million of value remains for the unsecured pool. Trade and bondholder general unsecured claims total $200 million. The sponsor holds a $100 million insider note, documented as unsecured debt. Old equity is behind everyone.

**Scenario A — the note is respected as pari passu debt.** Total unsecured claims are $300 million against $180 million of value, a 60% recovery:

```math
\text{Recovery rate} = \frac{180}{200 + 100} = 60\%
```

Trade/bondholders get $120 million; the sponsor gets $60 million; equity gets nothing. Note the sponsor, who also owns the equity, recovers $60 million in a case where "shareholders are wiped out" — entirely through the loan label.

**Scenario B — the note is equitably subordinated to general unsecured claims.** The $180 million goes to the $200 million of outside claims first: a 90% recovery, $180 million paid, nothing left. The sponsor's claim is still a claim — but there is no value left at its new place in line, so it recovers $0.

**Scenario C — the note is recharacterized as equity.** Same dollars here: outside creditors take the $180 million (90%), and the sponsor's reclassified interest shares only in what remains after all claims — nothing. Recovery $0.

Scenarios B and C look identical in an insolvent case, which is exactly why people conflate them. The difference shows up when there is *more* value. Suppose instead that $330 million remains for the unsecured pool:

- **Respected as debt:** outside claims paid in full ($200m), sponsor note paid in full ($100m), $30m left for old equity.
- **Equitably subordinated:** outside claims $200m, then the sponsor's subordinated claim $100m, then $30m to equity. Subordination only reorders the claim relative to *other claims*; it does not demote it below equity. With enough value, the sponsor is still paid in full.
- **Recharacterized:** outside claims $200m, and the remaining $130m is equity value shared among all equity holders — including the sponsor in its capacity as holder of the reclassified interest, diluted by other shareholders. The sponsor no longer has a fixed $100 million entitlement; it has a pro rata slice of the residual.

That is the cleanest way to remember it: **subordination changes your place in the queue; recharacterization changes which queue you are in.**

**Partial subordination.** Because the remedy is calibrated to harm, courts can subordinate only part of a claim. Suppose the sponsor's inequitable conduct — say, causing the company to grant it a lien and extract fees while misleading trade creditors — caused $30 million of measurable injury, and value for the unsecured pool is $270 million. Without subordination, claims of $300 million recover 90%: outsiders $180m, sponsor $90m. If the court subordinates $50 million of the sponsor's claim behind outside claims, the first $220 million of claims ($200m outside + $50m unsubordinated sponsor, sharing pro rata... in practice courts structure this to transfer the harm amount) — the mechanics vary, but the target is a transfer of roughly the $30 million harm from sponsor to outsiders, not a windfall. When you model a subordination claim, model the *harm*, not the face amount of the insider claim.

## 5. How These Fights Actually Play Out in Deals

For a banker, these doctrines matter in three practical settings.

**Plan negotiations.** An insider claim that might be subordinated or recharacterized is a bargaining chip. The creditors' committee threatens an adversary proceeding; the sponsor discounts its claim, contributes new money, or accepts a smaller equity stake in the reorganized company in exchange for releases. Most such disputes settle inside the plan rather than being litigated to judgment — which means the *threat value*, estimated the way Article 68 estimated avoidance claims (face amount × probability × collectability, minus cost and delay), is the number that matters.

**Diligence on insider debt.** When you see shareholder loans on a target's balance sheet, the recharacterization factors are your checklist. Documented note, fixed maturity, market interest actually paid in cash, arm's-length enforcement, adequate equity beneath it, evidence outsiders would have lent — debt. Open account, no maturity, interest accrued and never paid, advances made when the company was balance-sheet insolvent and no outsider would lend, proportional to shareholdings — equity in substance, whatever the ledger calls it. Buyers price this: insider debt that may be recharacterized is not worth face in the sources-and-uses, and sellers are often asked to convert or forgive it at close.

**Structuring new money.** Sponsors who fund a distressed portfolio company today write the record for tomorrow's litigation. They document terms, benchmark pricing, take security properly perfected, get independent board approval, and sometimes invite outside co-lenders to validate that the loan is one a stranger would make. That paper trail is not bureaucracy; it is the defense exhibit.

One more boundary worth knowing: contractual subordination is separate from both doctrines. Under § 510(a), a subordination agreement is enforceable in bankruptcy to the same extent as under nonbankruptcy law. Intercreditor agreements (Article 25) live there. Equitable subordination is what a court imposes *without* an agreement, because of conduct.

## 6. Common Misconceptions

- **"Subordination and recharacterization are the same thing with different names."** No. One reorders a claim because of conduct; the other reclassifies an advance because of its substance. Different triggers, different remedies, different outcomes when value is plentiful (Section 4).
- **"If the paperwork says loan, it's a loan."** The label is factor one of eleven, and not the most important. Courts look at economic substance: repayment expectation, capitalization, outside-lender test, actual payment behavior.
- **"Insider loans are automatically subordinated."** They are scrutinized rigorously (*Pepper v. Litton*), but a documented, market-terms, actually-serviced insider loan to an adequately capitalized company routinely survives. Insider status raises the standard of proof in practice; it is not itself the offense.
- **"Undercapitalization alone proves inequitable conduct."** Generally not. Courts usually require undercapitalization plus some additional inequitable behavior for subordination — though thin capitalization is powerful evidence on the recharacterization side.
- **"Winning means the insider gets zero."** Only if value runs out at the insider's new place in line. Subordination is remedial and often partial; with enough enterprise value the subordinated claim is still paid, just later.
- **"This is only about sponsors."** Any claimant can be subordinated for inequitable conduct, and any advance can be recharacterized. Insiders are simply where the fact patterns concentrate.

## Test Yourself

**Q1.** A sponsor lends $50 million to its portfolio company on a documented note at a market rate, interest paid in cash, when the company is adequately capitalized. Two years later, as the company slides toward bankruptcy, the sponsor uses its board control to make the company grant it a lien on previously unencumbered assets and pay it a large "monitoring fee," while trade creditors are told payment is coming. Which doctrine fits the original loan, and which fits the later conduct?

*A1. The original loan looks like genuine debt — documented, market terms, serviced, adequate capitalization — so recharacterization is weak. The later conduct is the equitable-subordination pattern: insider control used to advantage itself (lien, fee) at other creditors' expense, i.e., inequitable conduct causing injury under the Mobile Steel test. The lien and fee may also draw avoidance claims under Article 68's doctrines.*

**Q2.** Value for the unsecured pool is $180 million; outside unsecured claims are $200 million; an insider note is $100 million. Compute outside creditors' recovery (a) if the note is respected, and (b) if it is recharacterized as equity.

*A2. (a) Total claims $300m against $180m = 60%; outsiders recover $120m. (b) The note leaves the claims pool; $180m against $200m of claims = 90%; outsiders recover $180m. The $60m difference is exactly what the insider would have taken in (a).*

**Q3.** Same claims, but value for the pool is $330 million. The insider claim is equitably subordinated to outside claims. How much does the insider recover, and why is the answer different from recharacterization?

*A3. Outsiders are paid $200m in full, then the subordinated claim is next: the insider recovers its full $100m, leaving $30m for equity. Subordination only reorders the claim behind other claims; it remains ahead of equity. If recharacterized instead, the insider would hold an equity interest sharing the $130m residual pro rata with other shareholders, with no fixed $100m entitlement.*

**Q4.** Name three features of an insider advance that point toward recharacterization as equity, and the single most persuasive piece of evidence pointing the other way.

*A4. Toward equity: no fixed maturity or payment schedule; interest accrued but never paid; advances made when the company was inadequately capitalized and no outside lender would lend; advances proportional to shareholdings; repayment expected only from a turnaround or sale. Most persuasive the other way: evidence that an unaffiliated lender actually lent (or firmly committed to lend) on comparable terms at the same time — the market test that the advance was one a stranger would make as debt.*

---

*Next up — **70 | The Automatic Stay and Relief from Stay: Bankruptcy's Pause Button**: what the stay stops, what it does not, and how a secured creditor persuades the court to let it foreclose anyway.*
