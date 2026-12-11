# 59 | Workouts and Amend-and-Extends: What Happens When a Leveraged Borrower Can't Pay

*For most of this series, debt has been a tool: it funds the buyout in article 08, it gets priced in article 25, it gets packaged in article 36. This article is about the morning the tool turns around. The loan matures in twelve months, the cash flow no longer covers the interest, and everyone in the room — sponsor, lenders, management — has to decide whether this company gets more time, less debt, new owners, or a courtroom.*

> **Learning goals.** After this article you can: (1) tell a liquidity problem from a solvency problem, and explain why the cure is different for each; (2) describe the workout menu — waiver, forbearance, amend-and-extend, distressed exchange, new money, and debt-for-equity swap — and what each one actually changes; (3) work through a numerical example and calculate what lenders recover in bankruptcy versus what they can accept out of court; (4) explain the holdout problem and why some restructurings turn coercive; (5) judge when an amend-and-extend is a genuine fix and when it is just extend-and-pretend.
>
> **Prerequisites.** Articles 08 (LBO sources, uses, and returns), 13 (restructuring 101 and Chapter 11), 16 (distressed DCF), 24–25 (private credit and leveraged finance), and 37 (distressed debt investing). You should be comfortable with leverage as debt divided by EBITDA, and with the idea that in bankruptcy creditors are paid in order of seniority before shareholders see a cent.

## 1. First Question: Can't Pay Now, or Can't Ever Pay?

Every workout starts with a distinction that sounds academic and is anything but.

A **liquidity problem** means the business is worth more than its debts, but the cash is in the wrong place at the wrong time. A loan matures next year, the refinancing market is shut, and the company cannot repay $600 million in cash even though it generates steady earnings. The asset is fine; the calendar is the problem.

A **solvency problem** means the debts are worth more than the business. Even with infinite time, the cash flows will not repay the principal, because the company borrowed against earnings that no longer exist. The calendar is not the problem. The arithmetic is.

The distinction decides the medicine. Liquidity problems are cured with *time*: extend the maturity, wait for markets to reopen or earnings to recover, and the loan is repaid in full. Solvency problems are cured only with *less debt* — a haircut, a debt-for-equity swap, or new equity money — because time alone makes a solvency problem worse: interest accrues on a balance the business can never repay.

In practice, of course, nobody announces which problem they have. The sponsor will always argue liquidity: earnings are temporarily depressed, the cycle will turn, just give us three more years. The lenders have to decide whether they believe that, because if they extend a solvency problem they are not being patient, they are funding losses. Almost everything in this article is a mechanism for resolving that argument without a judge.

One more piece of vocabulary. A **workout** is any negotiated restructuring of a borrower's debts outside bankruptcy court. **Liability management** is the newer, blander name for the same activity — managing the right-hand side of the balance sheet when the left-hand side has disappointed. Article 13 covered the courtroom version. This article covers the conference-room version, which is where most leveraged borrowers actually get restructured.

## 2. A Worked Example: Meridian Components

Let us put numbers on it. Meridian Components is a sponsor-owned manufacturer, bought in a leveraged buyout four years ago.

| Item | At buyout | Today |
|---|---:|---:|
| EBITDA | $100m | $60m |
| Term loan | $600m | $600m |
| Leverage (debt / EBITDA) | 6.0x | 10.0x |
| Cash interest rate | 8% | 10% |
| Annual cash interest | $48m | $60m |
| Interest coverage (EBITDA / interest) | 2.1x | 1.0x |
| Maturity | 7 years | 12 months |

Nothing exotic happened. Demand softened, a customer was lost, input costs rose. EBITDA fell 40%, and because the debt did not fall at all, leverage went from a comfortable 6.0x to 10.0x and interest coverage fell to exactly 1.0x — every dollar of EBITDA is already spoken for by interest, before capital expenditure, taxes, or working capital. And the $600 million loan matures in a year. No new lender will refinance 10.0x leverage at any price Meridian can afford.

What is the business worth? Comparable manufacturers trade at about 8x EBITDA, so:

```math
Enterprise value = 8 × $60m = $480m
```

The debt is $600 million. The business is worth $480 million. On these numbers Meridian has a solvency problem, not just a liquidity problem: even if the loan never matured, the enterprise is worth $120 million less than the claim against it. The sponsor's equity, which cost real money four years ago, is economically worth zero — it only has value if EBITDA recovers a lot, which is an option, not a fact. Keep that option in mind; it drives the sponsor's behaviour throughout the negotiation.

Now the lenders' alternative. If Meridian files for Chapter 11, assume the business is sold or reorganised at the same $480 million enterprise value, and the process — lawyers, bankers, court, disruption — costs $30 million, a figure that is, if anything, kind for a contested case. What is left for the term loan lenders is:

```math
Distributable value = $480m − $30m = $450m
Lender recovery = $450m / $600m = 75 cents on the dollar
Equity recovery = $0
```

That 75 cents is the lenders' **outside option** — what they get if negotiations fail. It is the single most important number in the room, because no rational lender accepts a workout worth less than 75 cents, and the sponsor cannot credibly offer less. Conversely, a workout that delivers lenders value between $450 million and $480 million makes *both* sides better off than bankruptcy, because it saves the $30 million of process costs and splits the saving. That $30 million gap — plus whatever value a quicker, quieter fix preserves in customer and supplier confidence — is the entire economic reason workouts exist.

Everything that follows is a fight over three things: how big that surplus really is, who gets it, and whether EBITDA recovers enough to make today's solvency problem look, in hindsight, like a liquidity problem after all.

## 3. The Workout Menu

Think of the options as a ladder, from least to most invasive. Borrowers start at the top; lenders push them down.

**Waiver and forbearance.** The mildest tools. A *waiver* excuses a specific breach — say, a covenant test the borrower just failed — usually for a fee. *Forbearance* is an agreement by lenders not to exercise their remedies (accelerating the loan, enforcing security) for a defined period, while a longer-term fix is negotiated. Neither changes the debt. They buy weeks or months, and their real function is to stop the clock so the real negotiation can happen without a default cascading through cross-default clauses in other documents.

**Amend-and-extend (A&E).** The workhorse. Lenders agree to push the maturity out — in Meridian's case, say from one year to four years — in exchange for better terms: a higher interest rate, an upfront fee, tighter covenants, perhaps some amortisation or a cash sweep. The principal does not change. An A&E is the right medicine for a liquidity problem: the business is worth more than the debt, it just needs time.

Watch what it does to Meridian, though. Suppose lenders extend for three extra years at 12% instead of 10%, with a 2% fee. The fee is $12 million. Cash interest becomes $72 million a year against $60 million of EBITDA — coverage of 0.83x. Meridian cannot pay that in cash, so part of the interest will be **PIK** — payment-in-kind, added to the loan balance instead of paid. If half the 12% is PIK, the balance compounds at 6% a year:

```math
Debt after 3 years = $600m × 1.06^3 ≈ $715m
```

Three years from now Meridian owes $715 million instead of $600 million. For that to be repayable at 6.0x leverage, EBITDA would need to reach about $119 million — double today's level and well above the buyout case. An A&E on these terms does not fix Meridian. It converts a problem today into a bigger problem in three years, while paying the lenders a fee and higher interest for the privilege of waiting. Sometimes that bet is right — earnings really do recover. Often it is what practitioners call **extend-and-pretend**: everyone agrees to act as if the loan is performing, because recognising the loss today is painful for the lender's marks and fatal for the sponsor's equity.

**Distressed exchange.** Lenders swap their existing loans for new instruments worth less than face value — less principal, or a mix of smaller new debt plus equity. This is the solvency medicine: the debt itself shrinks. Rating agencies usually treat a distressed exchange as a default, which is honest, because economically it is one; the lender is accepting less than promised to avoid getting even less in court.

**New money.** Fresh cash into the company — from the sponsor, from existing lenders, or from a new investor — in exchange for priority over the old debt. New money is almost always *senior* money: nobody puts fresh cash behind a $600 million claim on a $480 million business. It can be the piece that makes a deal work, because it funds the business through the restructuring and gives the sponsor a way to protect some of its position — at a price.

**Debt-for-equity swap (equitization).** Lenders cancel part of the debt and take ownership instead. The balance sheet is fixed in one stroke, and the lenders become the shareholders — with all the governance that implies. This is what bankruptcy would do to them anyway; doing it out of court just saves the $30 million.

Now design a deal for Meridian that respects the 75-cent floor. Sustainable debt for a business like this is around 5.0x EBITDA:

```math
Sustainable debt = 5.0 × $60m = $300m
```

So: lenders exchange $600 million of old loans for $300 million of new term loan plus 80% of the equity. The sponsor injects $50 million of new money (which, to keep the arithmetic clean, assume goes to fund working capital and fees rather than changing enterprise value) and keeps 20% of the equity. Value the package at today's $480 million enterprise value. Equity value after the deal is $480m − $300m = $180m. The lenders' package is worth:

```math
New debt $300m + 80% × $180m equity = $300m + $144m = $444m
```

That is 74 cents on the dollar — just *below* the 75-cent bankruptcy floor. The lenders should reject it, or demand more: 85% of the equity would give them $300m + $153m = $453m, just above the floor, leaving the sponsor 15% worth $27 million in exchange for its $50 million of new money and its cooperation. That little calculation is the whole negotiation in miniature. The bargaining zone is narrow — between $450 million and $480 million of value — and every point of equity, every fee, every basis point of interest is a claim on that $30 million surplus and on the recovery option if EBITDA comes back.

Note also who is *not* obviously better off: the sponsor. Its equity was worth zero in bankruptcy and is worth $27 million here, but only after writing a $50 million cheque. Whether that trade makes sense depends entirely on how much the sponsor believes in the recovery — and on reputational considerations, because sponsors who walk away from portfolio companies find the next financing harder to raise.

## 4. The Holdout Problem, and Why Some Workouts Turn Coercive

If the maths above is so clear, why do workouts fail? Because "the lenders" are not a person. Meridian's loan might be held by forty funds, and each one reasons as follows: *if the other thirty-nine accept 85% equity and I hold out, the company is fixed, my loan is now money-good, and I get paid in full.* Every lender prefers to be the one who does not take the haircut. If enough of them act on that preference, there is no deal, and everyone gets the 75 cents — or less, if the delay destroys value.

Loan documents try to solve this with voting thresholds. Ordinary amendments typically need a majority of lenders by principal amount; the sacred rights — reducing principal, cutting the interest rate, extending maturity for a non-consenting lender — usually need that lender's own consent. That protection is precisely what makes a true haircut hard to impose out of court, and it is why Chapter 11 exists: a court can bind dissenting creditors to a plan approved by the required majorities, which no private contract can fully replicate.

Where the documents have gaps, aggressive borrowers and majority lenders have learned to route around the holdouts instead of persuading them. Two structures recur. In an **uptier**, a majority of lenders amend the documents to allow new senior debt, exchange their own loans into that senior layer, and leave the minority behind in what is now effectively a junior claim. In a **drop-down**, the borrower moves valuable assets — a subsidiary, intellectual property — outside the lenders' collateral package and borrows new money against them, again leaving the original lenders with a claim on a smaller business. Both are forms of liability management; both have produced years of litigation; and both are best understood as the holdout problem solved by force rather than by consent. The minority's complaint is not really that a restructuring happened. It is that the restructuring's losses were allocated to them specifically.

For a student of this series, the lesson is not to memorise the structures — they mutate with every credit agreement — but to see the incentive underneath: whenever a workout requires losses to be shared, each creditor wants the sharing to happen to somebody else, and the documents decide how far that instinct can go.

## 5. What the Evidence Says

Two studies frame what we know. Gilson, John, and Lang (1990) examined 169 financially distressed companies from 1978 to 1987 and found that about half restructured their debt privately, outside Chapter 11. The firms that managed a private workout tended to owe more of their debt to banks, owe fewer separate lenders, and hold more intangible assets — exactly the pattern the holdout logic predicts: fewer creditors means an easier negotiation, and intangible assets lose the most value in a courtroom sale, so everyone has more reason to deal. Shareholders were systematically better off when debt was restructured privately, consistent with the surplus-splitting story in section 2.

Hotchkiss, Smith, and Strömberg (2021) asked whether private equity ownership changes the ending. Studying leveraged borrowers from 1997 to 2010, they found that sponsor-backed firms default more often — they carry more debt — but conditional on leverage, no more often than other borrowers. And when they do default, they restructure faster, more often out of court, and are less likely to be liquidated, with sponsors often injecting capital as distress approaches. In Meridian's terms: the sponsor's $50 million cheque is not charity, it is a documented pattern, and it is part of why lenders tolerate sponsor leverage in the first place.

Read together, the evidence supports the conference room over the courtroom when the creditor group is small enough to negotiate and the business is worth preserving. It also quietly explains the modern anxiety: today's leveraged loans are held by dispersed funds and CLOs rather than relationship banks, which pushes every workout toward the hard end of Gilson, John, and Lang's spectrum — more lenders, weaker ties, more holdouts, more coercion.

## 6. How to Judge an Amend-and-Extend

You will see A&E announcements constantly, usually described as a success: maturity extended, liquidity enhanced, runway secured. Sometimes that is true. Here is the checklist this article gives you for telling the difference.

1. **Did the debt go down, or only the date move?** If principal is unchanged and leverage is above what the business can carry at through-cycle EBITDA, the solvency problem is still there. Meridian at 10.0x needed a haircut, not a calendar.
2. **Can the borrower pay the new interest in cash?** If the extension only works with PIK interest, the balance is growing toward the next wall. Compute the balance at the new maturity, as we did: $600 million became $715 million. Then ask what EBITDA that balance requires.
3. **Who put in new money, and on what priority?** A sponsor writing a real cheque alongside the extension is evidence of belief. An extension with no new money, where the sponsor keeps all the upside and lenders fund the wait, is evidence of the opposite.
4. **Was the deal pro rata?** If all lenders were offered the same terms, it was a negotiation. If a majority improved its position at the minority's expense, it was an uptier or a drop-down wearing an A&E's clothes — and litigation, not stability, may be what follows.
5. **What has to go right?** Write down the EBITDA the new structure needs, and compare it with the best year the company has ever had. If the plan requires a record year just to be refinanceable, you are looking at extend-and-pretend.

None of this makes amend-and-extend a bad tool. For a genuinely liquid-but-solvent borrower — good business, bad maturity, shut markets — it is exactly right, and lenders are paid a fee and a higher rate for providing time that is genuinely valuable. The error is applying a liquidity cure to a solvency disease and calling the absence of a default a recovery.

That is the thread through this whole series, really. Leverage does not create value; it reallocates it, between sponsor and lenders, between today and tomorrow, between the people in the room and the people who were not invited. A workout is simply where that reallocation stops being theoretical. The next article follows the cases where the conference room fails and the courtroom takes over — and who funds the company while it is there.

> **Further reading.** Gilson, S. C., John, K. & Lang, L. H. P. (1990). *Troubled Debt Restructurings: An Empirical Study of Private Reorganization of Firms in Default.* Journal of Financial Economics, 27(2), 315–353. In 169 distressed firms, about half restructured privately; success was more likely with more bank debt, fewer lenders, and more intangible assets. Hotchkiss, E. S., Smith, D. C. & Strömberg, P. (2021). *Private Equity and the Resolution of Financial Distress.* The Review of Corporate Finance Studies, 10(4), 694–747. Sponsor-backed borrowers default more because they borrow more, but restructure faster and more often out of court once they do.

---

## Common Misconceptions

- **"If the company hasn't defaulted, it must be fine."** Default is a legal event, not an economic one. Meridian was economically insolvent — $600 million of debt against a $480 million business — while still current on interest. Waivers, forbearance, and PIK toggles can keep a borrower technically performing for years after the equity is worthless.
- **"An amend-and-extend means the lenders believe in the company."** It might. It might also mean the lenders prefer a fee, higher interest, and a later loss to a smaller loss recognised today, or that a majority of lenders improved their own position at the minority's expense. Read the terms — principal, cash interest, new money, pro rata or not — before reading the press release.
- **"Lenders who accept a haircut are being generous."** They are being arithmetic. Accepting a package worth $453 million beats recovering $450 million in Chapter 11, and both sides know it. The haircut is not generosity; it is the price of avoiding the $30 million bonfire of process costs.
- **"The sponsor's equity is worthless, so the sponsor doesn't matter."** The equity is an option on recovery, and options on volatile businesses are valuable. The sponsor also controls the board, the information, and the timing of any filing — which is why lenders negotiate with it rather than around it, and why sponsors can retain a slice of equity in deals where a strict reading of priority would give them nothing.
- **"Out of court is always cheaper than Chapter 11."** Usually, but not always. A coercive liability-management deal can generate years of litigation that costs as much as a bankruptcy would have, and a failed workout that ends in a filing anyway pays for both processes. The saving is real only if the deal actually settles the capital structure.

## Test Yourself

**Q1.** Meridian has $60 million of EBITDA, $600 million of debt, and trades at 8x EBITDA. Chapter 11 would cost $30 million. What is the lenders' recovery in bankruptcy, in cents on the dollar, and why does that number anchor the workout negotiation?
*A1. Enterprise value is 8 × $60m = $480m. After $30m of process costs, $450m is distributable, so recovery is $450m / $600m = 75 cents. It anchors the negotiation because it is the lenders' outside option: no lender should accept a workout package worth less than 75 cents, and any package worth between $450m and $480m splits the saved process costs between lenders and sponsor.*

**Q2.** Instead of a haircut, Meridian's lenders amend-and-extend for three years. Half the 12% interest is PIK, so the balance compounds at 6% a year. What does Meridian owe at the new maturity, and what EBITDA would it need to be back at 6.0x leverage?
*A2. $600m × 1.06^3 ≈ $715m. At 6.0x leverage that balance requires EBITDA of $715m / 6 ≈ $119m — roughly double today's $60m and above the $100m buyout case. That is the extend-and-pretend test: the extension only works if earnings more than recover, so it treats a solvency problem with a liquidity cure.*

**Q3.** Lenders are offered $300 million of new debt plus 80% of the equity, with enterprise value of $480 million. What is the package worth, and should they accept it if bankruptcy recovers $450 million? What equity share would just beat bankruptcy?
*A3. Equity value is $480m − $300m = $180m, so the package is $300m + 0.80 × $180m = $444m — below the $450m bankruptcy recovery, so they should reject or renegotiate. They need $150m of equity value on top of the $300m of debt, which is $150m / $180m ≈ 83% of the equity. At 85% the package is worth $453m and just beats the courtroom.*

**Q4.** Why does a workout get harder as the number of lenders grows, and what did Gilson, John, and Lang (1990) find about which distressed firms restructured privately?
*A4. Each lender prefers that the others take the haircut while it is repaid in full — the holdout problem — and sacred-rights provisions mean principal cuts generally need each affected lender's consent, so more lenders means more potential holdouts. Gilson, John, and Lang found about half of 169 distressed firms restructured privately, and those that did owed more debt to banks, owed fewer separate lenders, and held more intangible assets — precisely the firms where negotiation is easiest and bankruptcy destroys the most value.*

---

*Next up — **60 | DIP Financing and Prepackaged Bankruptcies: Funding a Company Inside Chapter 11**: when the workout fails and the courtroom takes over, someone still has to lend the company money to operate — and that lender gets to jump the queue.*
