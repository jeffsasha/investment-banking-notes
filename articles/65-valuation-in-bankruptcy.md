# 65 | Valuation in Bankruptcy: The Fight Over What the Company Is Worth

*Outside bankruptcy, valuation is an opinion you can walk away from. Inside Chapter 11, it is closer to a verdict: one number decides who owns the reorganized company, who gets paid, and who gets wiped out. So of course everyone hires an expert to prove a different number.*

> **Learning goals.** After this article you can: (1) explain why enterprise value, not any single claim, is the contested number in Chapter 11; (2) map a valuation onto recoveries and find the fulcrum class at different values; (3) run the three valuation approaches bankers actually present in court — DCF, trading comparables, and precedent transactions — and say where each one bends; (4) spot the assumption choices that move value the most, and in whose favor; and (5) explain why cases settle around a valuation instead of always litigating one, and what tools (warrants, contingent value rights, toggle plans) parties use to split the difference.
>
> **Prerequisites.** Articles 03 (enterprise vs equity value), 04 (trading multiples), 05 (precedent transactions), 06–07 (DCF), 13 (restructuring 101), 16 (distressed DCF), 37 (distressed debt investing), 62 (Chapter 11 plans), and 64 (rights offerings). You should already be comfortable with the absolute priority rule: senior claims are paid in full before junior claims receive anything.

## 1. Why One Number Runs the Whole Case

Start with the intuition. A Chapter 11 plan (article 62) does not create value; it *divides* value. The reorganized company is worth something — call it enterprise value, $EV$, the value of the operating business to all capital providers together. The plan hands that value out as a package of new debt, new equity, and sometimes cash, in priority order. Secured lenders first, then unsecured creditors, then equity.

That makes valuation the master key. If $EV$ is low, value "breaks" high in the capital structure: secured lenders take most of the new equity, unsecured creditors get pennies, old shareholders get nothing. If $EV$ is high, value reaches further down: unsecured creditors are paid in full and old equity may even survive. The class where value runs out — the **fulcrum security** — is the class that effectively becomes the new owner, and every class near the break has a direct financial interest in pushing the number its way.

Notice the incentives, because they explain almost everything you will see in a valuation fight:

- **Senior creditors who will receive equity** often prefer a *low* valuation. A low $EV$ means junior classes are out of the money and can be wiped out, so the seniors keep a bigger slice of the reorganized company. If the company later turns out to be worth more, they capture the upside.
- **Junior creditors and old equity** prefer a *high* valuation. A high $EV$ is the only way value reaches them at all.
- **The debtor's management** has mixed motives: it wants a confirmable plan and a feasible capital structure, which argues for conservative projections — but it may also be aligned with whichever creditor group will employ it after emergence, and its equity incentives are usually set off the plan valuation.

None of this requires bad faith. Valuation of a distressed company is genuinely uncertain: projections depend on a turnaround that has not happened yet, comparables are imperfect, and the discount rate for a company that just defaulted is not printed anywhere. Uncertainty plus opposing incentives equals a range wide enough to fight over. Douglas Baird and Donald Bernstein made the deeper point in their 2006 *Yale Law Journal* essay "Absolute Priority, Valuation Uncertainty, and the Reorganization Bargain": even in a system fully committed to absolute priority, deviations from it are inevitable once the value of the reorganized firm is uncertain, because the parties are really bargaining over how to share that uncertainty. Keep that sentence in mind. It is the best one-line summary of this article.

Valuation also shows up at specific legal checkpoints, not just in the background bargaining. A court may need a value to decide whether a plan is "fair and equitable" to a dissenting class under the cramdown standards, whether a secured creditor is adequately protected, whether the debtor was insolvent at some earlier date (for example in a fraudulent-transfer fight), or whether a sale price is fair. The purpose matters, because the right premise — going-concern value versus liquidation value, value on the filing date versus value at confirmation — depends on the question being asked. A number that is correct for one purpose can be wrong for another.

## 2. The Waterfall: Turning Value Into Recoveries

Before the methods, do the arithmetic that makes the fight concrete. Suppose a debtor has:

- $400 million of secured debt,
- $500 million of unsecured notes,
- old equity behind both.

Ignore fees, priority claims, and cash for a moment, and run enterprise value through the waterfall:

```math
\text{Recovery to a class} = \min\bigl(\max(EV - \text{claims senior to it},\ 0),\ \text{its own claims}\bigr)
```

| Enterprise value | Secured ($400m) | Unsecured ($500m) | Old equity |
|---:|---:|---:|---:|
| $650m | $400m (100%) | $250m (50%) | $0 |
| $800m | $400m (100%) | $400m (80%) | $0 |
| $950m | $400m (100%) | $500m (100%) | $50m |
| $1,050m | $400m (100%) | $500m (100%) | $150m |

Read the table as a political map. Between $400m and $900m, every extra dollar of value goes to the unsecured notes — they are the fulcrum, and they will argue for the top of the range while the secured lenders, who receive the new equity, argue for the bottom. Above $900m, unsecured creditors are whole and stop caring; the fight becomes unsecured-versus-equity no longer, but equity fighting to prove value exceeds $900m at all. Below $400m, even the secured lenders are impaired and the unsecured are spectators.

Two refinements matter in real cases. First, recoveries are usually paid in *paper*, not cash: new notes and new stock whose value depends on the same contested $EV$. A class told it is recovering 80 cents in new equity at the plan valuation may recover far more or less when that equity actually trades. Second, the plan valuation also sets the *exchange ratios* — how much new equity each dollar of claim receives — and the strike prices of any warrants, the subscription price of a rights offering (article 64), and often management's equity pool. So the valuation is not just a label on the deal; it is baked into every instrument the deal issues. A low plan valuation quietly transfers wealth from everyone who does not participate to everyone who does.

## 3. Approach One: The DCF, and Where It Bends

The workhorse in court is the discounted cash flow analysis from articles 06–07: project unlevered free cash flow (UFCF) — cash generated by operations after tax, capital spending, and working capital, before any debt payments — and discount it at the weighted average cost of capital (WACC), plus a terminal value for the years beyond the projection.

```math
EV = \sum_{t=1}^{n} \frac{\text{UFCF}_t}{(1+\text{WACC})^t} + \frac{\text{TV}}{(1+\text{WACC})^n}, \qquad \text{TV} = \frac{\text{UFCF}_{n+1}}{\text{WACC} - g}
```

Take our debtor. Management projects UFCF of $60m, $70m, $80m, $85m, and $90m over five years, with 2% terminal growth. Watch what the discount rate alone does:

| WACC | PV of 5 years of UFCF | Terminal value | PV of terminal value | Enterprise value |
|---:|---:|---:|---:|---:|
| 10% | $286m | $1,148m | $713m | **$999m** |
| 11% | $279m | $1,020m | $605m | **$884m** |
| 13% | $264m | $835m | $453m | **$717m** |

Same projections, same company: a three-point argument about WACC swings value from $717m to $999m — across the $900m line where old equity comes back to life. And note the terminal value is 63–71% of the answer. In a bankruptcy DCF, most of the value sits in years nobody has projected, which is exactly why cross-examination focuses there.

Where does each input bend?

**The projections.** Debtor projections in a disclosure statement are supposed to be management's best estimate, but "best estimate" for a company in Chapter 11 includes a turnaround: cost cuts, contract rejections, a recovery in demand. A junior class arguing for high value will call the projections conservative — sandbagged to hand the company to senior creditors cheaply. Seniors will call them hockey sticks. There is evidence the skepticism is warranted in a specific direction: Gilson, Hotchkiss, and Ruback, in "Valuation of Bankrupt Firms" (*The Review of Financial Studies*, 2000), compared the market values of 63 firms emerging from Chapter 11 with values implied by the cash-flow forecasts in their reorganization plans, and found the plan-based estimates were systematically biased relative to market values — a reminder that the projections in the plan are a negotiating document as well as a forecast.

**The discount rate.** WACC for a reorganized company should reflect the risk of its *assets* and a target capital structure, not the distressed structure it filed with. Experts build it from a risk-free rate, an equity beta from comparable companies, an equity risk premium, and sometimes a **company-specific risk premium** — an extra add-on for this debtor's particular troubles. That last item is a favorite target: Ayotte and Morrison, in "Valuation Disputes in Corporate Bankruptcy" (*University of Pennsylvania Law Review*, 2018), examined court opinions in valuation disputes and documented pervasive, often self-serving errors in expert testimony, proposing simple finance-based checks for judges — including avoiding company-specific risk premia in discount rates, which can double-count risks already reflected in the cash-flow projections. When you see a 13% WACC in the table above, ask how much of it is a company-specific premium, and whether the projections were already haircut for the same risk. Counting the same risk twice is the oldest trick in the book, and it always pushes value down.

**Terminal value.** Exit-multiple terminal values (apply an EBITDA multiple to the final year) import the comparables debate into the DCF. Perpetuity-growth terminal values import the $g$ debate. Either way, an expert who wants a low value can get most of the way there in the terminal value alone, without touching a single projected year.

## 4. Approach Two: Trading Comparables

The second approach prices the debtor like its public peers (article 04): pick comparable companies, observe the multiple the market pays per dollar of EBITDA, and apply it to the debtor's projected EBITDA.

Suppose the debtor's normalized EBITDA — earnings before interest, tax, depreciation, and amortization, adjusted for one-off bankruptcy costs — is $120m. Then:

| EV / EBITDA multiple | Enterprise value |
|---:|---:|
| 5.5× | $660m |
| 6.5× | $780m |
| 7.5× | $900m |

Every half-turn of multiple is $60m of value — 12 points of recovery for our unsecured class. The fights here are about selection and adjustments:

- **Who is comparable?** Size, growth, margins, customer concentration, and cyclicality all matter. An expert arguing low value picks smaller, slower, lower-margin peers; the other side picks the industry leaders. A debtor that just went bankrupt is rarely truly comparable to a healthy public company, and both sides know it.
- **Which EBITDA?** Trailing EBITDA includes the distress; projected EBITDA includes the turnaround. "Normalized" or "run-rate" adjustments — adding back restructuring charges, pro-forming cost savings — can move the denominator by 20% before the multiple is even chosen. Always ask for the bridge from reported EBITDA to the number being multiplied.
- **Should there be a discount?** Some experts apply a discount for the debtor's smaller size, illiquidity, or customer risk relative to peers. Sometimes that is legitimate; sometimes it is the company-specific risk premium from Section 3 wearing a different hat, and if the same expert also used a high WACC in the DCF, the risk may be counted twice across approaches that are then averaged together.

The virtue of comparables is that they are anchored in real market prices rather than a forecast. The vice is that the anchor chain — peer set, EBITDA definition, discount — has three links, each chosen by an advocate.

## 5. Approach Three: Precedent Transactions and the Market Test

The third approach looks at what buyers actually paid for similar companies (article 05). Transaction multiples usually exceed trading multiples because they include a **control premium** — the extra a buyer pays to own and run the business rather than hold a minority stake. In bankruptcy this cuts both ways. A junior class will argue the reorganized company should be valued as a control asset, since creditors are receiving control. A senior class will answer that precedent deals involved healthy targets, synergies a financial holder cannot realize, and a sale process this debtor never ran.

Which raises the strongest valuation evidence of all: an actual market test. A Section 363 sale (article 63), a rights offering with real subscriptions (article 64), or even trading prices of the debtor's own claims can discipline the experts. If unsecured notes trade at 80 cents, the market is implicitly pricing enterprise value near $800m in our example — $400m of secured claims plus 80% of $500m — subject to adjustments for accrued interest, expected fees, and the time and risk until emergence. Claim prices are not a clean read: thin trading, holders with hedging or tax motives, and the option value of a better outcome all distort them. But a courtroom valuation wildly at odds with where informed money trades the claims deserves hard questions.

The catch is that a market test costs time and money, and sometimes destroys the very value it measures — customers and employees do not wait politely during a sale process. So most large cases do not fully test the market. They negotiate in the shadow of what a test *might* show, which brings us to how these fights usually end.

## 6. How Cases Actually Settle the Number

Full valuation trials — dueling experts, days of testimony, a judge picking a number — happen, but they are the exception. They are expensive, slow, and risky for everyone: the judge might land outside the range either side wanted, and the losing class may appeal. More often, the parties settle on a plan valuation inside a negotiated range and use financial engineering to share the uncertainty instead of pretending it away:

- **Warrants.** Junior classes that are out of the money at the plan valuation receive warrants — options to buy new equity at a strike set off a higher valuation. If the seniors are right that value is low, the warrants expire worthless and cost nothing. If the juniors are right, they participate in the upside. Warrants convert a fight about today's value into a shared bet on tomorrow's.
- **Contingent value rights (CVRs).** Similar idea, tied to a specific future event — an asset sale, a litigation recovery, an EBITDA target — rather than the whole equity value.
- **Toggle or "ratchet" structures.** The plan specifies different distributions depending on an observable outcome, such as the price at which new equity actually clears in a rights offering.
- **A bigger slice of a smaller pie.** Sometimes the settlement is simply distributional: juniors accept the low valuation in exchange for more new equity than strict priority at that valuation would give them. This is the Baird–Bernstein point in practice — the deviation from absolute priority is the price of avoiding a valuation trial neither side can be sure of winning.

When you read that a class "recovered 65 cents" under a plan, remember what that number is: the plan's own valuation of the paper it issued, at the moment of confirmation. The market's verdict arrives later, when the new equity trades. The gap between the two is where the winners and losers of the valuation fight are actually decided.

A last practical note on reading expert reports. Bankers present a **football field** (article 10) — ranges from each approach, side by side — and then select a point or a narrow range as their conclusion. The honest way to read it is to ask three questions. Do the approaches genuinely triangulate, or were they reverse-engineered to overlap? Which single assumption, moved within its plausible range, changes the conclusion most? And who hired the expert, and does the conclusion sit at the end of the range that helps that client? The third question is not cynicism; in an adversarial system it is due diligence.

## Common Misconceptions

**"The court determines the company's true value."** The court determines a value *for a legal purpose*, on the evidence presented, often by choosing between or splitting expert ranges. That number binds the plan; it does not bind the market, and the new equity frequently trades well above or below plan value after emergence. Treat a confirmed valuation as a settlement price with legal force, not a measurement of truth.

**"A low valuation hurts creditors."** It hurts *junior* creditors and old equity. Senior creditors receiving the new equity often benefit from a low valuation, because it wipes out junior claims on the upside. Always ask: low or high *for whom*?

**"The DCF is objective because it is mathematical."** The arithmetic is objective; the inputs are advocacy. As Section 3 showed, the discount rate alone moved value by nearly $300m on identical projections, and the terminal value — the least observable part — was most of the answer.

**"Trading prices of the claims settle the question."** Claim prices are evidence, not proof. They embed time to emergence, fees, taxes, liquidity, and option value, and a fulcrum class's notes can trade above their plan recovery precisely because buyers are betting the valuation fight will be won. Use them as a cross-check, not a verdict.

**"If juniors get warrants, priority was respected."** Warrants to an out-of-the-money class are a deviation from strict absolute priority — often a sensible, value-maximizing one, because it buys consent and avoids a trial. Calling it "priority" obscures the bargain actually being struck.

## Test Yourself

**Q1.** A debtor has $300m of secured debt and $700m of unsecured debt. At what enterprise values is the unsecured class the fulcrum, and what is its recovery at $650m?

*A1. The unsecured class is the fulcrum when value breaks inside it: $300m < EV < $1,000m. At $650m, secured lenders take $300m and $350m remains for $700m of unsecured claims — a 50% recovery, with old equity wiped out.*

**Q2.** Two experts use identical projections. Expert A uses a 10% WACC, Expert B 13%, and B's value is far lower. Name two questions you would ask B, based on the research cited in this article.

*A2. (1) How much of the 13% is a company-specific risk premium, and were the projections already reduced for the same risks — the double-count Ayotte and Morrison (2018) warn against? (2) What share of B's value sits in the terminal value, and what growth or exit multiple does it assume? A high discount rate plus a conservative terminal value can bury most of the answer in the least observable input. Bonus: who hired B, and which class benefits from the lower number?*

**Q3.** Senior lenders will receive 90% of the new equity under a plan valued at $700m. Unsecured creditors, who believe value is $950m, are offered warrants struck at a $900m valuation instead of a valuation trial. Why might both sides accept?

*A3. The seniors keep control and most of the upside if their low valuation is right, and avoid the cost, delay, and risk that a judge lands at $950m and hands juniors a large equity stake. The juniors give up a trial they might lose, but keep a claim on the upside if they are right: above the $900m strike, the warrants come into the money. It is the Baird–Bernstein bargain — sharing valuation uncertainty instead of litigating it.*

**Q4.** An expert values the debtor at 6.0× "normalized EBITDA" of $130m, or $780m. Reported EBITDA was $95m. What do you ask for before accepting the $780m?

*A4. The bridge from $95m to $130m: each add-back (restructuring charges, pro-forma synergies, run-rate savings), whether the savings require spending not yet incurred, and whether peers' EBITDA was adjusted the same way. Then the peer set itself — size, growth, margins — and whether a size or illiquidity discount was applied on top of adjustments that already assume the turnaround. A $35m EBITDA adjustment at 6.0× is $210m of value; the bridge is the valuation.*

---

*Next up — **66 | Fresh-Start Accounting and the Emerged Company**: the morning after confirmation, the reorganized company opens a new set of books at the plan valuation — and every number in this article becomes its opening balance sheet.*
