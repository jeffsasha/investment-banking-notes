# 66 | Fresh-Start Accounting and the Emerged Company

*Confirmation day feels like the finish line. Then the accountants walk in, draw a black line through the old books, and tell you the company you just valued no longer exists — at least not for reporting purposes. A successor company opens the next morning with the same factories, the same customers, and a completely new balance sheet.*

> **Learning goals.** After this article you can: (1) state the two tests that force a company emerging from Chapter 11 to adopt fresh-start accounting under ASC 852; (2) walk from plan enterprise value to reorganization value to an opening balance sheet, including where goodwill comes from; (3) explain the predecessor/successor split and why pre- and post-emergence statements are not comparable; (4) predict how fresh-start adjustments distort depreciation, margins, returns on capital, and leverage ratios in the first years after emergence; and (5) read an emerged company's first filings like a banker — what to normalize, what to distrust, and what actually tells you whether the restructuring worked.
>
> **Prerequisites.** Articles 02 (financial statements), 03 (enterprise vs equity value), 13 (restructuring 101), 62 (Chapter 11 plans), and 65 (valuation in bankruptcy). You should be comfortable with the idea that a plan allocates enterprise value among claimants by priority.

## 1. Why the Books Get Thrown Out

Start with the intuition. Ordinary accounting is historical: assets sit on the balance sheet at what they cost, minus depreciation, and retained earnings accumulate every profit and loss since founding. That works while ownership and the capital structure evolve gradually.

Chapter 11 breaks both continuities at once. Old shareholders are usually wiped out or nearly so, creditors become the new owners, billions of debt disappear, and the court has just blessed a valuation of the whole enterprise (article 65). Keeping the old book values after that would be fiction: the balance sheet would show assets at costs incurred by a company that, economically, no longer exists, funded by claims that no longer exist.

Fresh-start accounting — formally, fresh-start reporting under FASB Accounting Standards Codification Topic 852, *Reorganizations* (ASC 852) — is the accounting system's answer. If the restructuring is deep enough, the emerged company is treated as a **new reporting entity**. Its assets and liabilities are recorded at fair value on the emergence date, retained earnings start at zero, and the old company's statements are labeled **predecessor** while the new one's are labeled **successor**. The two are explicitly not comparable, and filings draw what practitioners call the black line between them.

Think of it as purchase accounting without a purchase. In an acquisition (ASC 805, *Business Combinations*), the buyer records the target's identifiable assets and liabilities at fair value and plugs the excess price into goodwill. In fresh start, there is no buyer writing a check — but there is a court-approved enterprise value, and the new owners (mostly former creditors) are in substance acquiring the business in exchange for their claims. So the mechanics deliberately mirror an acquisition.

## 2. The Two Tests: Insolvent and Taken Over

Fresh start is not elective. A company emerging from Chapter 11 **must** adopt it when both of the following conditions hold at confirmation, and **must not** when either fails:

1. **The insolvency test.** The reorganization value of the emerging entity's assets, measured immediately before confirmation, is less than the total of all post-petition liabilities and allowed claims. In plain English: the company really was worth less than what it owed. Claims are being compromised, not paid in full.
2. **The change-of-control test.** Holders of the voting shares immediately before confirmation receive less than 50% of the voting shares of the emerging entity. In plain English: the old owners really did lose the company.

Both tests ask whether the restructuring was real. If creditors are paid in full and old shareholders keep control, nothing fundamental changed, and the old books continue — this happens in cases that are really just a refinancing or a litigation fix dressed as Chapter 11. If the company was insolvent and control turned over, continuity is a lie, and the books restart.

Note what the tests do not ask: whether management changed, whether the name changed, or whether the business changed. A company can emerge with the same CEO, same plants, same logo — and still be a brand-new entity in the financial statements, because the *claims* on it are new.

## 3. From Plan Value to Opening Balance Sheet

Three numbers get confused constantly, so let us separate them.

- **Enterprise value (EV)** is the plan valuation from article 65: the value of the operating business to all capital providers, before subtracting debt and adding cash.
- **Reorganization value** is the fair value of the successor's assets before considering liabilities — roughly, what a willing buyer would pay for the assets of the entity immediately after restructuring. It is the number that gets allocated across the opening balance sheet.
- **Emergence equity value** is what the new shares are worth: EV minus new debt plus cash (the bridge from article 03).

The bridge from EV to reorganization value adds back what EV nets out: cash on the balance sheet and liabilities the successor assumes that are not part of the debt in the EV bridge (trade payables, pension and environmental obligations, deferred revenue, and so on). Filings reconcile this explicitly, and it is worth reading the reconciliation rather than assuming reorganization value equals EV — it usually does not.

Once reorganization value is set, it is allocated like a purchase price:

1. Identifiable tangible and intangible assets are recorded at fair value — cash, receivables, inventory, plant and equipment, identifiable intangibles such as customer relationships, trade names, and favorable contracts.
2. Liabilities assumed are recorded at fair value (for debt, typically face amount if it bears a market rate).
3. Any excess of reorganization value over the fair value of identifiable net assets is recorded as **goodwill** — the going-concern premium that cannot be pinned to a separable asset: workforce, assembled operations, expected synergies of the reorganized business.
4. Old goodwill, old retained earnings (usually a large deficit), and old share capital are eliminated. The successor starts with zero retained earnings.

### A worked example

Suppose the plan values the business at an enterprise value of $800m. At emergence the company holds $50m of cash, carries $100m of non-debt liabilities that survive (payables, pension, environmental), and issues $350m of new debt under the plan. The emergence equity value is:

```math
\text{Equity value} = \text{EV} - \text{new debt} + \text{cash} = 800 - 350 + 50 = \$500\text{m}
```

Reorganization value — the asset-side number to allocate — is:

```math
\text{Reorganization value} = \text{EV} + \text{cash} + \text{assumed non-debt liabilities} = 800 + 50 + 100 = \$950\text{m}
```

Appraisers value the identifiable assets: cash $50m, receivables and inventory $150m, plant and equipment $400m, identifiable intangibles $150m — a total of $750m. Goodwill is the plug:

```math
\text{Goodwill} = 950 - 750 = \$200\text{m}
```

The opening balance sheet then balances by construction:

| Successor opening balance sheet | $m |
|---|---:|
| Cash | 50 |
| Receivables and inventory | 150 |
| Plant and equipment | 400 |
| Identifiable intangibles | 150 |
| Goodwill | 200 |
| **Total assets** | **950** |
| New debt | 350 |
| Assumed non-debt liabilities | 100 |
| **Total liabilities** | **450** |
| **Equity (new shares)** | **500** |
| **Total liabilities and equity** | **950** |

Check the leverage a lender would compute on day one: net debt is $350m − $50m = $300m against an $800m enterprise value, so the plan has delevered the company to 37.5% net debt to EV. Whatever the old balance sheet said — perhaps $1.4bn of debt against assets carried at $1.1bn — is gone. That is the point, and also the trap: every ratio computed off the new books inherits the plan valuation, not a market transaction.

## 4. What Fresh Start Does to the Income Statement

The balance sheet reset echoes through reported earnings for years. Four effects matter most.

**Depreciation and amortization step to the new basis.** If plant was carried at $520m by the predecessor and written down to $400m fair value, with a 10-year remaining life, annual depreciation falls from roughly $52m to $40m. EBIT rises by $12m a year with zero change in operations or cash. The reverse also happens: assets written *up* — common for intangibles that were never on the old books, like internally built customer relationships — create new amortization that depresses reported earnings. Either way, successor EBIT and predecessor EBIT are measuring different cost bases. EBITDA strips this out, which is one reason bankers lean on it for emerged companies — but EBITDA also strips out the real economic cost of the asset base, so the cure has its own side effects.

**Inventory and contract adjustments hit early margins.** Inventory recorded at fair value (often stepped up to near selling price less disposal costs) flows through cost of goods sold as it sells, compressing gross margin in the first quarters. Deferred revenue is often written down to the cost of fulfilling the obligation plus a margin, so successor revenue can be understated relative to cash collected. A weak first quarter after emergence may be accounting, not operations — and a strong one may be too.

**Goodwill sits there, then occasionally explodes.** Successor goodwill is not amortized; it is tested for impairment. Because it is a plug from a negotiated valuation, it embeds the plan's optimism. If the business underperforms the projections that justified the plan value, a large impairment a few years later is often the accounting system conceding the valuation was too high. Watch for it: it is non-cash, but it is not meaningless.

**The gain on discharge is real but not performance.** On emergence, the predecessor typically records a large gain on settlement of liabilities subject to compromise — debt discharged for less than face. It can make the final predecessor period look spectacularly profitable. It is a transfer from creditors, not value created by operations, and no serious analysis annualizes it.

There is also a tax shadow. Debt discharge generally creates cancellation-of-debt income, but bankruptcy provides an exclusion coupled with reduction of tax attributes (net operating losses and basis) under the Internal Revenue Code, and ownership-change rules can further limit the use of surviving losses. The practical point for a banker: an emerged company's NOL carryforwards are usually worth far less than the headline number, and its cash taxes can normalize faster than a naive model assumes. The exact rules are specialist territory — flag them, do not improvise them.

## 5. Reading an Emerged Company Like a Banker

Put the pieces together and a checklist emerges for the first filings after emergence:

- **Respect the black line.** Do not compute growth rates, margin trends, or returns across the predecessor/successor boundary without adjusting. Filings sometimes provide combined or pro-forma presentations; use them, and say what you did.
- **Rebuild the bridge.** Find the disclosure-statement EV, the reorganization value, and the allocation table. The size of goodwill relative to reorganization value tells you how much of the plan value is unidentifiable hope versus appraised assets. In our example, $200m of $950m — about 21% — is goodwill. A much higher share deserves questions.
- **Normalize the first year.** Adjust for inventory step-up in COGS, deferred-revenue write-downs, new amortization, and one-off emergence costs before judging run-rate margins.
- **Check leverage against cash flow, not book equity.** Book equity is the plan valuation wearing a costume. Debt to EBITDA, interest coverage, and free cash flow after maintenance capex tell you whether the capital structure the plan chose is actually sustainable.
- **Ask whether the plan value was a settlement or a verdict.** As article 65 showed, many valuations are negotiated to get a deal done. Fresh-start numbers inherit that negotiation. Academic work confirms the discretion is real: Reuven Lehavy, in "Reporting Discretion and the Choice of Fresh Start Values in Companies Emerging from Chapter 11 Bankruptcy" (*Review of Accounting Studies*, 2002), studied 72 firms adopting fresh-start reporting and found reported fresh-start equity values understated by about 4% on average relative to post-emergence market value, with average absolute errors around 11% — and the misstatement related to bargaining dynamics in the case, not just to asset values. In other words, the opening balance sheet is partly a record of who had leverage in the negotiation.

That last point generalizes. Randall Heron, Erik Lie, and Kimberly Rodgers, in "Financial Restructuring in Fresh-Start Chapter 11 Reorganizations" (*Financial Management*, Winter 2009), found that firms substantially reduce debt in fresh-start reorganizations yet still emerge with higher debt ratios than industry peers, and that pre-reorganization debt ratios still influence post-reorganization ones — Chapter 11 does not perfectly reset capital structures. For a banker, that is the sober summary: emergence is a genuine reset, but an imperfect one, negotiated under pressure, and the new books should be read as the opening position of the next negotiation with reality, not as a certificate of health.

## 6. Why Bankers Care Beyond the Accounting

Fresh start is not just an audit topic; it shapes deals. A buyer evaluating an emerged company two years later gets a balance sheet already marked to a (stale) fair value, which makes some diligence easier and other parts treacherous: appraised plant values may anchor negotiations long after market conditions move. Lenders underwriting exit financing (article 64's cousins) size debt off projected EBITDA, knowing reported earnings will be noisy. And when an emerged company returns to the capital markets — a follow-on offering, a refinancing, a sale — the equity story is built on successor-period numbers whose comparability limits every banker in the room should be able to explain.

There is a deeper lesson that runs through this whole restructuring arc, from workouts (article 59) to valuation fights (article 65): Chapter 11 is a machine for converting contested claims into a new capital structure at a contested value. Fresh-start accounting is where that conversion becomes permanent ink. Reading it well means remembering which numbers were measured, which were negotiated, and which were plugged.

## Common Misconceptions

- **"Fresh start means the company is fixed."** It means the *books* are new. The business, its market, and often much of its cost structure are the same. Plenty of emerged companies restructure again; the accounting reset neither causes nor prevents that.
- **"Reorganization value equals enterprise value."** Usually not. Reorganization value is an asset-side number that includes cash and assumed non-debt liabilities; EV is the value to capital providers. Confusing them overstates or understates goodwill and leverage.
- **"Goodwill on emergence means they overpaid."** There was no purchase. Goodwill is the residual of a negotiated plan value over appraised identifiable assets. A large balance signals valuation optimism or genuinely valuable intangibles that could not be separately identified — you have to look to tell which.
- **"Successor earnings growth shows the turnaround working."** Successor and predecessor earnings use different asset bases, different capital structures, and different share counts. Growth across the black line is arithmetic, not evidence, until you normalize depreciation, step-ups, and interest.
- **"The discharge gain means the final year was profitable."** The gain on settling compromised liabilities is a creditor transfer recorded in the predecessor period. Operations may have lost money throughout.

## Test Yourself

**Q1.** A company emerges with reorganization value of $950m, post-petition liabilities and allowed claims of $1,300m, and old shareholders receiving 10% of the new voting shares. Does fresh-start accounting apply? What if old shareholders instead receive 60%?

*A1. Yes in the first case: $950m < $1,300m passes the insolvency test, and 10% < 50% passes the change-of-control test, so fresh start is mandatory. If old shareholders receive 60%, the control test fails and fresh start must not be applied, however insolvent the company was — the old books continue.*

**Q2.** Plan EV is $800m, cash is $50m, assumed non-debt liabilities are $100m, identifiable assets are appraised at $750m, and new debt is $350m. Compute reorganization value, goodwill, and emergence equity value.

*A2. Reorganization value = 800 + 50 + 100 = $950m. Goodwill = 950 − 750 = $200m. Equity value = 800 − 350 + 50 = $500m. The opening balance sheet totals $950m: liabilities of $450m ($350m debt + $100m other) plus equity of $500m.*

**Q3.** An emerged company's EBIT margin jumps from 4% (predecessor) to 9% (successor) while EBITDA margin is flat. Name the most likely explanation and one check you would run.

*A3. The asset basis changed: plant written down at emergence lowers depreciation, and/or old intangibles were eliminated, so EBIT rises without any operating improvement — consistent with flat EBITDA. Check the fresh-start allocation table and depreciation/amortization lines across the black line to quantify the basis effect before crediting management.*

**Q4.** Why might a successor balance sheet with very large goodwill relative to reorganization value worry a lender, even though goodwill is non-cash?

*A4. Goodwill is the plug from a negotiated plan valuation. If most of the value is unidentifiable, the appraised asset coverage behind the loan is thin, and the plan value may embed optimistic projections. A later impairment would confirm the value was not there — and by then the lender's collateral cushion, in economic terms, never was either.*

---

*Next up — **67 | Executory Contracts and Leases: Assume, Reject, or Renegotiate**: the debtor's power to keep the contracts it likes, walk away from the ones it doesn't, and leave the counterparty holding a claim.*
