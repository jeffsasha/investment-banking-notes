# 53 | How LPs Actually Pick a Fund: Due Diligence, Track Records, and the Reference Call

*Every fund pitch sounds the same: top-quartile returns, a disciplined team, a differentiated strategy. The LP's job is to figure out which of those claims survive contact with the numbers — and then to make one phone call that matters more than all of them.*

> **Learning goals.** After this article you can: (1) explain why picking a fund is a harder problem than picking a stock; (2) read a track record the way an LP does — IRR, MOIC, DPI, and PME, and what each one hides; (3) separate a manager's skill from its vintage-year luck; (4) run through the four parts of due diligence; (5) explain why the off-list reference call is the highest-value hour in the whole process.
>
> **Prerequisites.** Articles 44 (fund finance), 47 (fund performance metrics), and 49 (fundraising). You should be comfortable with IRR, MOIC, DPI, and TVPI — if those are rusty, reread 47 first.

## 1. The LP's Problem: A Ten-Year Bet Made on a Pitch Deck

Picking a stock is a reversible decision. You buy on Tuesday, you change your mind on Thursday, you sell. Picking a private equity fund is not like that. A **limited partner (LP)** — a pension fund, an endowment, a sovereign wealth fund, a family office — commits capital to a fund for ten years, sometimes twelve. The money is called over the first five years, returned over the next five, and in between the LP has almost no ability to exit. There is a secondary market (article 48), but selling a fund stake mid-life usually means accepting a discount.

So the LP is not really buying a track record. It is buying a *team*, a *strategy*, and a *process*, and it has to judge all three from the outside, before a single dollar is invested. The information asymmetry is brutal: the GP (general partner, the manager) knows its deals, its people, and its near-misses far better than any outsider ever will. And the GP is selling.

That is the whole game of fund selection: how do you tell the difference between a manager who is genuinely good and a manager who had one lucky fund, a rising market, and a good graphic designer?

There are four tools, and they work in order. First, the track record — the numbers. Second, attribution — was it skill or luck? Third, due diligence — the team, the strategy, the operations. Fourth, the reference call — asking other people what the numbers cannot say. Most LPs spend too long on the first and too little on the fourth. This article argues the order should be roughly reversed in terms of weight.

## 2. Reading the Track Record: Four Numbers, Four Lies Each One Can Tell

A GP's track record is usually presented as a table of its past funds: vintage year, fund size, IRR, MOIC, DPI, TVPI. You learned all four metrics in article 47. Here is what each one can hide when you read it the way a salesperson wants you to.

**IRR (internal rate of return)** measures the annualised rate at which your money grew, and it is the easiest number to inflate. The classic trick is the subscription line, which you met in article 44: the GP borrows from a bank to fund investments, then calls LP capital months later. The LP's money is at work for a shorter period, so the IRR jumps — sometimes by three or four percentage points — while the actual profit barely changes. An LP who sees a 25% IRR should always ask: *how much of this is the subscription line?* Serious LPs now ask for the IRR both with and without the line. If the GP will not show the unlevered version, that refusal is itself information.

**MOIC (multiple on invested capital)** cannot be gamed by timing, which is its great virtue. A 2.0x is a 2.0x. But MOIC says nothing about *when* the money came back. A 2.0x over four years and a 2.0x over twelve years are very different investments, and MOIC treats them as identical.

**DPI (distributions to paid-in capital)** is the honest number: cash actually returned, divided by cash actually paid in. A DPI above 1.0x means the LP has its money back plus profit. The problem is that young funds have low DPI by construction — the money has gone out and not yet come back. So DPI is nearly useless for a fund raised three years ago, and nearly definitive for a fund raised twelve years ago.

**TVPI (total value to paid-in)** adds unrealised value to DPI, and unrealised value is where the games live. The GP marks its own portfolio. A fund can report a 1.8x TVPI that is 0.3x DPI and 1.5x of the GP's own marks — marks that, in a bad year, have a habit of drifting down just as the next fund is being raised. The LP's rule of thumb: *trust DPI, discount TVPI, and ask what fraction of TVPI is realised.*

But the single most useful number is one many pitch books leave out: the **PME, or public market equivalent**. It asks the only question that really matters — *would I have done better just buying the S&P 500?* It takes the fund's actual cash flows, discounts both the calls and the distributions at the public index's return, and divides. A PME above 1.0 means the fund beat the index; below 1.0, it lost to it. Kaplan and Schoar (2005) introduced the method, and it remains the cleanest single test of whether a manager earned its fees.

### Worked example: the fund with a good IRR and nothing to show for it

Consider Meridian Capital Fund IV. An LP commits \$100 million. The calls and distributions look like this:

| Year | Cash flow (\$m) |
|:---:|---:|
| 0 | −40 (call) |
| 1 | −35 (call) |
| 2 | −25 (call) |
| 4 | +30 (distribution) |
| 6 | +60 (distribution) |
| 8 | +80 (distribution) |

Total invested: \$100 million. Total returned: \$170 million. So MOIC is a clean 1.70x.

The IRR solves the equation that sets the net present value of these cash flows to zero. Working it out: at a 10% discount rate the NPV is about −\$0.8 million; at 9.7% it is about +\$0.6 million. So the IRR is roughly **9.8%**. A pitch book would print "9.8% IRR, 1.70x MOIC" and move on.

Now run the PME. Suppose the S&P 500 returned 10% a year over the same period. Discount every cash flow at 10%:

```math
\text{PV of calls} = 40 + \frac{35}{1.10} + \frac{25}{1.10^2} = 40 + 31.82 + 20.66 = \$92.48\text{m}
```

```math
\text{PV of distributions} = \frac{30}{1.10^4} + \frac{60}{1.10^6} + \frac{80}{1.10^8} = 20.49 + 33.87 + 37.32 = \$91.68\text{m}
```

```math
\text{PME} = \frac{91.68}{92.48} = 0.99
```

A PME of 0.99 means the LP would have ended up with almost exactly the same money by putting the same cash flows into an index fund — without the ten-year lock-up, the 2% management fee, or the 20% carry. The 9.8% IRR sounds respectable. The PME says the manager added nothing.

Now change one assumption: suppose the S&P 500 returned only 8% a year over that period. Re-discounting at 8%, the present value of calls is \$93.84 million and of distributions is \$103.08 million, so the PME is 1.10 — the fund genuinely beat the market by about 10% over its life. Same fund, same cash flows, opposite conclusion. That is the point: an IRR is a number without a benchmark, and a number without a benchmark is a story, not an analysis. The PME supplies the benchmark.

Two practical rules follow. First, always ask for the PME against more than one index — the S&P 500 and a small-cap index, say — because the answer moves with the benchmark. Second, remember the academic finding behind all this: Harris, Jenkinson, and Kaplan (2014), studying nearly 1,400 U.S. buyout and venture funds, found that average buyout funds beat the S&P 500 by roughly 20% to 27% over the life of the fund, more than 3% a year. So outperformance is possible — but *average* outperformance is not the same as *your* manager's outperformance, and the spread between the best and worst funds is enormous.

## 3. Attribution: Skill, Vintage, or One Lucky Deal?

Suppose the track record survives the PME test. The next question is harder: *why* did it work? Three explanations compete, and they imply very different things about the next fund.

**Vintage-year luck.** Funds raised just before a boom look like geniuses; funds raised just before a bust look like fools, and the difference is often the calendar, not the manager. Buy low in 2009 and everything works. Buy high in 2007 and almost nothing does. So never judge a fund against the whole industry — judge it against its own vintage year. A 2.0x fund from the 2009 vintage might be median; a 1.6x fund from the 2007 vintage might be top quartile. The quartile ranking only means something if it is vintage-matched, and some pitch books quietly compare against all vintages or against a flattering peer set.

**Concentration: one deal doing all the work.** Ask for the attribution — how much of the fund's profit came from its best deal? If a 2.0x fund is really one 8.0x winner plus nine mediocre deals, the track record is a lottery ticket, not a process. The question to ask is whether the same team, running the same playbook, could plausibly do it again. A good sign is *breadth*: several deals each returning 2x to 3x. A bad sign is a single heroic outcome that the pitch book mentions on every page.

**Persistence: does good performance repeat?** This is where the academic evidence matters most, and it is genuinely encouraging — with a catch. Kaplan and Schoar (2005) found strong persistence: GPs whose funds outperformed in one fund tended to outperform in the next, and this held not just between consecutive funds but between a fund and the one two generations earlier. That is strikingly different from mutual funds, where persistence is weak. It is the single best justification for the entire LP due-diligence industry: if past performance did not predict future performance, none of this work would be worth doing.

The catch comes from the follow-up research. Harris, Jenkinson, and Kaplan (2014) and related work found that persistence has weakened since 2000, particularly for buyout funds, as more capital chased the same deals and the best managers' funds got bigger. Persistence existed when skill was scarce and capital was scarce. As capital flooded in, the edge compressed. So the modern LP's position is: persistence is real but fading, which means the track record is a *starting point* for diligence, not a conclusion. A top-quartile Fund III earns the manager a meeting, not a commitment.

There is one more attribution trap: **survivorship bias in the data itself**. The commercial databases — Burgiss, Preqin, Cambridge Associates — are built from voluntary reporting. Managers with bad funds stop reporting; managers with good funds report eagerly. Harris, Jenkinson, and Kaplan (2014) found that Burgiss data, sourced from over 200 LPs rather than from GPs self-reporting, gave a more flattering picture of buyout performance than the older Venture Economics data. Every benchmark is built from a sample somebody chose, and the LP should know whose.

## 4. Due Diligence: The Four Rooms

Once the numbers pass a first screen, the LP's team does due diligence, and it helps to think of it as four separate rooms, each with its own questions. A fund can be clean in three rooms and disqualified in the fourth.

**Room one: the team.** Who actually made the money? A track record belongs to people, not to a logo, and people leave. The LP asks for deal-by-deal attribution by individual — which partner sourced it, led it, sat on the board — and then checks who is still at the firm. A fund whose returns were made by two partners who have since departed is a different fund from the one on the cover. This is also where the key-person clause from article 52 matters: the LP checks who the named key persons are and whether the team has a succession plan. Team turnover is the single most common reason an LP passes on an otherwise attractive fund.

**Room two: the strategy.** Is the strategy repeatable, and is the fund the right size for it? A manager that made 3.0x buying \$50 million companies cannot simply raise a \$5 billion fund and do the same thing — the deal universe changes, the competition changes, and the returns compress. Kaplan and Schoar (2005) found exactly this: funds that grew very quickly saw performance fall. So the LP asks: *what is the fund's edge, in one sentence, and does the fund size fit it?* If the answer takes ten minutes, there is no edge. If the fund is three times the size of the last one with the same strategy, the LP should want a very good explanation.

**Room three: the terms.** Fees, carry, the hurdle, the distribution waterfall — the economics you learned in articles 44, 47, and 52. The LP reads the limited partnership agreement (LPA) the way a banker reads a credit agreement: looking for the traps. Is the management fee charged on committed capital or invested capital? Is carry taken deal-by-deal or whole-fund? Is there a clawback, and is it backed by anything? The LP also checks the GP commitment — how much of the partners' own money is in the fund. A 1% GP commitment is a rounding error; a 3% to 5% commitment means the managers feel the losses too.

**Room four: operations (operational due diligence, or ODD).** This is the unglamorous room, and it is where frauds and blow-ups are caught. Does the fund use a reputable third-party administrator, or does it mark its own books? Who audits the fund? How are valuations set, and who challenges them? After the Madoff fraud, ODD went from a box-ticking exercise to a discipline of its own. An LP that skips it is trusting a manager's back office on faith, and back offices are where the bodies are buried.

The work product of all four rooms is the **due diligence questionnaire (DDQ)** — a long document the GP fills in, covering everything from investment process to compliance history — plus on-site visits, where the LP's team sits in the manager's office and watches how the place actually works. The industry body ILPA publishes a standard DDQ that most large LPs use as a starting point. A GP that answers the DDQ evasively, or takes six weeks to return it, is telling you something.

## 5. The Reference Call: The Hour That Decides

Here is the part the textbooks underweight. After the numbers and the four rooms, the LP makes reference calls — and the calls that matter are not the ones the GP arranges.

Every GP supplies a reference list: happy LPs, friendly CEOs, a co-investor who owes them a favour. Those calls are useful but bounded; nobody puts a critic on their own reference list. The real diligence is the **off-list reference**: a former employee, a CEO the GP fired from a portfolio company, an LP who declined to re-up, a lender who watched the manager in a restructuring. The LP's network is what makes this possible — this is why large LPs with deep networks have a structural advantage over small ones. They can find the people the GP would rather they did not call.

What do you ask? Not "is this a good manager?" — that question produces a polite yes. You ask for stories:

- *"Tell me about a deal that went wrong. What did they do?"* Character shows up in losses, not in wins. Did the GP hide the problem, or call the LPs early? Did it throw good money after bad?
- *"When did you last disagree with them, and how did it go?"* You are testing whether the GP takes challenge well or punishes it.
- *"Who on the team would you not back, and why?"* Individuals, not firms, make decisions.
- *"Would you commit to their next fund — and if not, what would have to change?"* This is the only question that forces a real answer, because it has a price attached.

Then the LP triangulates: the same story told by three people who do not know each other is probably true; a story told only by the GP is a claim. One bad off-list reference rarely kills a fund on its own. A *pattern* across independent references does — especially a pattern about honesty, because a GP that shades the truth about a small thing will shade the truth about a big thing.

## 6. Putting It Together: Two Funds, One Commitment

A mid-sized pension fund has \$50 million to commit and two finalists. The scoring below is simplified — real LP scorecards have dozens of lines — but the logic is the real one: weight the factors by what actually predicts outcomes, score honestly, and let the total speak.

| Factor (weight) | Meridian Fund IV | Atlas Fund VI |
|---|---:|---:|
| Track record — PME, vintage-matched quartile (30%) | 9 — PME 1.25, top quartile | 7 — PME 1.10, second quartile |
| Team stability and attribution (25%) | 4 — top two deal partners left in 2024 | 9 — same core team across three funds |
| Strategy fit and fund size (20%) | 7 — same strategy, but fund 2.5x larger | 8 — fund 1.3x larger, same deal size |
| Terms and alignment (15%) | 6 — deal-by-deal carry, 1% GP commitment | 7 — whole-fund carry, 3% GP commitment |
| Operations and transparency (10%) | 8 — clean ODD, third-party admin | 9 — clean ODD, third-party admin |

The weighted scores:

```math
\text{Meridian} = 9(0.30) + 4(0.25) + 7(0.20) + 6(0.15) + 8(0.10) = 2.70 + 1.00 + 1.40 + 0.90 + 0.80 = 6.80
```

```math
\text{Atlas} = 7(0.30) + 9(0.25) + 8(0.20) + 7(0.15) + 9(0.10) = 2.10 + 2.25 + 1.60 + 1.05 + 0.90 = 7.90
```

Meridian has the better track record — and loses. The team that made its returns is gone, the fund is far bigger than the strategy supports, and the carry is taken deal-by-deal. Atlas is less exciting on paper and more likely to repeat its performance. A scorecard does not make the decision for you — the weights are judgements — but it forces the judgement out into the open, where it can be argued about. The most common LP mistake is not having a bad process; it is having no process, and letting the best pitch book win.

## Common Misconceptions

**"Top quartile means top quartile."** Quartile rankings depend on the database, the vintage-year matching, and the peer set — and all three can be chosen flatteringly. A "top quartile" fund in Preqin can be second quartile in Burgiss. Always ask which database, which vintage, and which peers. And remember that the quartile is a ranking of the *past*; the question is the future.

**"A high IRR means a good fund."** An IRR can be manufactured with subscription lines (article 44), by exiting winners early and holding losers, or by a short fund life. A 25% IRR over three years on a small amount of capital is less impressive than a 14% IRR over ten years on a large one. Pair every IRR with a MOIC and a PME before believing it.

**"Persistence means I should just back last cycle's winners."** Persistence is real but has weakened since 2000 as capital flooded in, and it is weakest exactly where the money is chasing it hardest. Past performance is a reason to do diligence, not a substitute for it. The managers everyone wants are also the managers whose funds have grown fastest — and rapid growth is itself a predictor of lower future returns.

**"Due diligence is about the numbers."** The numbers are the easy part; they are audited, formatted, and presented. The hard part is the people: who made the returns, whether they are still there, and how they behave when things go wrong. That is why the reference call earns its own section in this article and its own line in the scorecard.

**"A big GP commitment means the manager is aligned."** It helps, but alignment is about more than the cheque. A GP that takes carry deal-by-deal, charges fees on committed capital for a decade, and keeps the management-fee stream regardless of performance can be comfortable even when LPs are not. Check the whole economics, not one number.

## Test Yourself

**Q1.** A fund calls \$100 million from you and distributes \$170 million over eight years, with the cash flows in the worked example of section 2. Its IRR is about 9.8% and its MOIC is 1.70x. If the S&P 500 returned 10% a year over the same period, what is the fund's PME, and what does it tell you?

**A1.** The PME is 0.99: the present value of the distributions discounted at 10% is about \$91.68 million, and the present value of the calls is about \$92.48 million, so 91.68 / 92.48 ≈ 0.99. It tells you the fund roughly matched the index — the LP would have done about as well in an S&P 500 index fund, without the lock-up or the fees. A respectable IRR and MOIC can still mean zero value added over public markets.

**Q2.** A GP shows you a fund with a 28% IRR and a 1.4x MOIC, raised three years ago. Name two reasons to be sceptical of the IRR, and say which metric you would trust more at this stage.

**A2.** First, subscription lines: if the GP borrowed to fund investments and called LP capital later, the LP's money was at work for less time, inflating the IRR without changing the profit. Second, a young fund's IRR is driven by early exits and unrealised marks, and a 1.4x MOIC over three years is modest — the high IRR mostly reflects speed, not scale. At this stage, trust MOIC and DPI more than IRR: MOIC cannot be gamed by timing, and DPI counts only cash actually returned. (Also ask for the IRR calculated without the subscription line.)

**Q3.** Two buyout funds both report a 2.0x MOIC. Fund A is from the 2009 vintage and ranks at the median of its vintage year. Fund B is from the 2007 vintage and ranks in the top quartile of its vintage year. Which fund's manager has the stronger claim to skill, and why?

**A3.** Fund B's manager. Vintage year is a huge driver of returns — buying in the trough of 2009 flattered everyone, while buying at the 2007 peak punished everyone. A median 2.0x in a kind vintage says little about skill; a top-quartile 2.0x in a brutal vintage says the manager outperformed peers who faced the same market. Always compare within the vintage, never across it.

**Q4.** You are on an investment committee and the GP's reference list is glowing, but two off-list references — a former portfolio CEO and an LP who declined to re-up — both describe the same pattern: the GP hid bad news from LPs until it could not be hidden any longer. The fund's numbers are top quartile. How should you weigh this, and what would you do next?

**A4.** Weigh it heavily — more heavily than the track record. A pattern across two independent off-list references is evidence about character, and character is what a ten-year illiquid commitment actually rests on: you cannot monitor a GP the way you monitor a stock, so honesty in bad times is the core asset. Next, triangulate: call a third independent source (a lender or a co-investor who was in the same deals) and ask the GP directly about the specific episodes. If the pattern holds, pass — no track record compensates for a manager you cannot trust to tell you the truth.

---

**Next up:** 54 | The Side Letter: How Big LPs Get Special Terms — what the largest investors negotiate that the rest never see, and why it matters for everyone else.

---

*Facts verified: Kaplan, S. N. & Schoar, A. (2005). "Private Equity Performance: Returns, Persistence, and Capital Flows." Journal of Finance, 60(4), 1791–1823 — average fund returns net of fees roughly equal the S&P 500, substantial heterogeneity, strong persistence across funds, and the concave flow-performance relationship; Harris, R. S., Jenkinson, T. & Kaplan, S. N. (2014). "Private Equity Performance: What Do We Know?" Journal of Finance, 69(5), 1851–1882 — nearly 1,400 U.S. buyout and venture funds from Burgiss, buyout outperformance vs the S&P 500 averaging 20–27% over a fund's life, more than 3% annually. PME and IRR worked examples calculated from the stated cash flows in the text.*
