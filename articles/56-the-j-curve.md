# 56 | The J-Curve: Why Great Funds Look Terrible in Year Three

*In article 55 you watched a fund pay its manager $10 million in fees before a single company was sold. Now imagine you're the LP who wrote those cheques, and three years in, your statement says your $66 million is worth $55 million. This article is about that moment — the bottom of the J — and why panicking there is the most expensive mistake a first-time LP can make.*

> **Learning goals.** After this article you can: (1) explain what the J-curve is and why every closed-end fund traces one; (2) name the four mechanics that push a fund's value below what LPs paid in — and which of them are real losses and which are accounting; (3) work through a fund's full eight-year life, year by year, and compute its interim IRR, TVPI, and DPI at each step; (4) explain why an interim IRR in year three tells you almost nothing about the final return, and what to read instead; (5) recognise the tricks that flatten the J cosmetically — subscription lines, slow deployment, optimistic marks — and see through them.
>
> **Prerequisites.** Articles 47 (fund performance metrics — IRR, MOIC, DPI, TVPI), 50 (the denominator effect), and 55 (fund economics — fees, carry, and the waterfall). You should be comfortable with the idea that an LP's money goes out in capital calls over several years and comes back in distributions much later.

## 1. The Shape Everyone Panics About

Draw a fund's value over time and you get a letter J lying on its side. The line starts at zero, dives below the money paid in, stays underwater for years, then climbs — hopefully — above the starting point and keeps going. The dip is the J-curve, and it is not a sign that something went wrong. It is the shape a closed-end fund *has* to take, because of the order in which cash moves.

The order is the whole story. Money leaves the LP first and comes back last:

- **Years 1–5:** the LP wires capital in response to capital calls. The fund buys companies and pays fees. Nothing comes back.
- **Years 5–10:** the fund starts selling companies. Distributions begin, and only then does the value line turn upward.

So for the first few years, the LP has paid in real money and received nothing, while the fund's reported value — its **net asset value**, or NAV — is just the cost of the companies it bought, minus fees, minus any write-downs. Value below cost is not a disaster; it is arithmetic. A fund that ends at 1.75x spends its third year showing an interim IRR of about −9%.

That is the sentence to carry into every LP meeting you will ever sit in: **a fund can be down 9% a year in year three and finish at a 13.6% IRR.**

A few definitions, quickly (all from article 47, so this is a refresher):

- **Called capital** is what the LP has actually wired in. **Distributions** are what has come back. **NAV** is the reported value of what the fund still holds.
- **DPI** (distributions to paid-in) is distributions divided by called capital. In the early years it is zero, by definition — nothing has been sold yet.
- **TVPI** (total value to paid-in) is (distributions + NAV) divided by called capital. It is the closest thing to "how am I doing so far."
- **Interim IRR** is the IRR computed by treating the current NAV as if the fund liquidated today and handed it to you. That "as if" is doing a lot of work, as section 4 explains.

## 2. Four Reasons the Curve Dips

The dip has four separate causes, and it matters a great deal which one is doing the damage in any given fund, because three of them are not losses at all.

**First, fees leave before value arrives.** From article 55: a $100 million fund charging 2% on committed capital pays its manager $2 million a year during the five-year investment period — $10 million before a single exit. That money is gone from the LP's point of view. It bought management, not assets. So after year one, the LP has called $22 million and the fund holds $20 million of companies. TVPI is 0.91x and nothing has gone wrong. The fee is the deepest, most reliable contributor to the J: it is charged on schedule, in full, in the years when the fund has earned nothing.

**Second, investments are held at cost.** When a fund buys a company for $20 million, the fund's books say the company is worth $20 million — not $21 million, not $25 million, even if the GP is convinced it will sell for $40 million. Private equity valuations are conservative by design: auditors, LPs, and the GP's own caution all push toward marking investments at cost until there is hard evidence — a new funding round, a comparable sale, real earnings growth — to justify a mark-up. So in the early years, the portfolio cannot show a gain even when the underlying companies are doing well. The value line is flat by rule, while the fee line keeps ticking down. That asymmetry alone would create a J even if every investment were a winner.

**Third, the write-downs arrive before the wins.** The losers announce themselves early and the winners take years. A company that misses its plan gets written down in year two or three; a company that doubles in value usually does it in year six or seven, at exit. So the NAV in the middle years carries the full weight of the early markdowns and almost none of the eventual gains. Bad news is recognised when it happens; good news is recognised when it is sold.

**Fourth, DPI is zero.** No exits, no distributions. This sounds trivial, but it is the reason the J feels so bad to live through: the LP is watching money go out with nothing coming back, and the only number on the statement is a NAV that is falling. DPI of zero for three or four years is the norm for a buyout fund, not a warning sign. Venture funds are worse — their J is deeper and longer, because a startup portfolio takes even longer to produce an exit, and the failures are written off faster.

One more structural point: the J-curve belongs to **closed-end** funds — funds with a fixed life, like the ten-year buyout fund we have been studying. An open-ended or listed fund does not trace the same shape, because money flows in and out continuously.

## 3. Worked Example: One Fund, Eight Years

Enough theory. Here is a fund, followed from its first call to its last distribution, with every number on the table.

**The setup.** A $100 million fund. Management fee 2% of committed capital during the five-year investment period — $2 million a year, $10 million total. It buys five companies: A, B, C, and D at $20 million each, and E at $10 million. Total invested: $90 million. Fees: $10 million. Total called: $100 million.

| Year | Called (cum.) | What happens | NAV | Distributions (cum.) | TVPI | DPI | Interim IRR |
|---|---|---|---|---|---|---|---|
| 1 | $22m | Buys A ($20m), pays $2m fee | $20m | $0 | 0.91x | 0.00x | −9.1% |
| 2 | $44m | Buys B ($20m), pays $2m fee | $40m | $0 | 0.91x | 0.00x | −6.2% |
| 3 | $66m | Buys C ($20m), pays $2m fee; A written down to $15m | $55m | $0 | 0.83x | 0.00x | −8.8% |
| 4 | $88m | Buys D ($20m), pays $2m fee | $75m | $0 | 0.85x | 0.00x | −6.3% |
| 5 | $100m | Buys E ($10m), pays $2m fee | $85m | $0 | 0.85x | 0.00x | −5.0% |
| 6 | $100m | **A exits for $40m** | $70m | $40m | 1.10x | 0.40x | +2.5% |
| 7 | $100m | **B exits for $45m, C exits for $30m** | $30m | $115m | 1.45x | 1.15x | +9.3% |
| 8 | $100m | **D exits for $35m, E exits for $25m** | $0 | $175m | 1.75x | 1.75x | +13.6% |

Read the table slowly, because it contains the whole article in miniature.

**Years 1–2: the fee dip.** TVPI starts at 0.91x and stays there. Nothing has gone wrong; the fund simply spent $4 million on fees and holds $40 million of companies at cost. The interim IRR is negative (−9.1%, then −6.2%) because the IRR calculation treats the NAV as a cash flow received today, and $40 million received against $44 million paid is a loss — on paper.

**Year 3: the bottom of the J.** Company A misses its plan and is written down from $20 million to $15 million. TVPI falls to 0.83x, its lowest point, and the interim IRR drops back to −8.8%. This is the moment that panics first-time LPs: three years in, $66 million called, the statement says $55 million, and the IRR is negative. Notice what has actually happened, though. One company out of three has been marked down by $5 million. The fund has not *lost* $11 million; it has paid $6 million in fees and written down one position by $5 million. The other two companies are still sitting at cost, exactly as the rules require.

**Years 4–5: the flat bottom.** The fund finishes deploying. TVPI hovers at 0.85x, DPI is still zero, interim IRR around −5% to −6%. This is the long middle of the J, and it is where LPs who committed in year one start asking whether they made a mistake. The honest answer is that nobody knows yet: the value is all in unrealised companies, and unrealised value is a guess.

**Year 6: the inflection.** Company A — the one written down to $15 million — sells for $40 million. Twice what the fund paid for it, nearly three times its written-down value. The first distribution arrives, TVPI crosses 1.00x, and the interim IRR turns positive at +2.5%. The recovery is not gradual; it arrives in lumps, because exits arrive in lumps.

**Years 7–8: the climb.** B sells for $45 million (2.25x its cost), C for $30 million (1.50x), D for $35 million (1.75x), E for $25 million (2.50x). Total distributions: $175 million on $100 million called — a 1.75x multiple, a 13.6% final IRR. The fund that looked like a −9% disaster in year three was a good fund all along. Its returns were simply back-loaded, which is what fund returns are.

Two numbers from the table deserve a second look:

- The interim IRR at year 3 (−8.8%) and the final IRR (+13.6%) are **22 percentage points apart**. Same fund, same manager, same companies. The difference is entirely timing: in year three the exits had not happened yet, and the IRR had nothing to work with except fees, a write-down, and cost-basis NAVs.
- Total profit on invested capital was $175m − $90m = $85m, a near-doubling of the money actually put into companies. But the LP's multiple is 1.75x on *called* capital, not 1.94x on invested capital, because $10 million went to fees. The fee drag from article 55 is visible here in the final numbers, not just in the dip.

## 4. Why the Interim IRR Lies (and What to Read Instead)

The interim IRR is the most quoted and least trustworthy number in a young fund's report. Three separate problems stack up against it.

**Problem one: the NAV is not cash.** An interim IRR pretends the fund liquidated today at NAV. But NAV is an estimate — a conservative one, built on cost marks and early write-downs, as section 2 showed. Treating it as a sale price understates the value of a portfolio whose winners have not been sold yet. In our example, the year-three NAV of $55 million treated the three companies as worth exactly what the books said. Two years later, one of them sold for more than double its written-down value. The IRR could not have known that, because the IRR only knows what the books say.

**Problem two: IRR is hypersensitive to timing.** IRR is a money-weighted return: it cares enormously *when* cash moves, not just how much. Early in a fund's life, the cash flows are almost all outflows — calls and fees — with no inflows to balance them. A small change in the assumed terminal value swings the IRR wildly. That is why the interim IRR bounced around in our table (−9.1%, −6.2%, −8.8%, −6.3%, −5.0%) while nothing fundamental changed: the same portfolio, marked slightly differently each year, produced a different "return" each time.

**Problem three: the reinvestment assumption.** IRR implicitly assumes that any cash distributed early can be reinvested at the IRR itself. When the interim IRR is negative, that assumption is meaningless; when a fund later reports a high IRR because of one early exit, the assumption is flattering. Ludovic Phalippou showed this cleanly in his 2008 paper on the hazards of using IRR for private equity: because IRR assumes interim cash flows are reinvested at the IRR rate, it exaggerates performance when that rate is not achievable, and it overstates the spread between good and bad funds. His conclusion was blunt — modified IRR, which uses a realistic reinvestment rate, is a better measure.

So what should you read instead, in years one to five?

- **TVPI, and its slope.** TVPI is a multiple, not a rate, so it does not suffer from IRR's timing sensitivity. More important than the level is the direction: is TVPI rising, flat, or falling? A fund at 0.85x and climbing is a different story from a fund at 0.85x and falling. In our example, TVPI bottomed in year three and never looked back.
- **DPI, once it exists.** The first distribution is the first piece of hard evidence. A fund that has returned 0.40x by year six has proven it can sell something for more than it paid. A fund still at zero DPI in year seven has a question to answer.
- **The same vintage, side by side.** Kaplan and Schoar (2005), studying 746 funds, found that average buyout returns net of fees were roughly in line with the S&P 500 — but the dispersion was enormous, and performance persisted across a manager's successive funds. That dispersion is the reason a young fund's numbers only mean something relative to its peers: a 0.85x TVPI in year four is ordinary if the vintage median is 0.85x, and alarming if the median is 1.05x. Never judge a J-curve in isolation; always ask what the same-vintage funds look like at the same age.

## 5. What Makes the J Deeper or Shallower

Not every J looks like our example. The depth and the length of the dip vary, and the reasons why are diagnostic — they tell you something about the manager.

- **The fee load.** A 2% fee on committed capital digs the J about 2 points a year. A first-time fund charging 1.5%, or a fund with strong fee offsets (article 55), digs a shallower hole. The fee is the one part of the dip that is entirely predictable before you commit, which is why LPs negotiate it so hard.
- **Deployment speed.** A fund that deploys slowly stays near the top of the J longer — less capital called, less fee drag, but also no exits on the horizon. A fund that deploys fast digs deeper faster, then climbs sooner. Neither is better in itself; what matters is whether the pace matches the opportunity set. A fund still 40% undeployed in year five has a different problem from a deep J: it has not put its money to work at all.
- **Write-down discipline.** An honest GP marks losers down early, which deepens the J in years two and three — and makes the eventual recovery credible. A GP that holds every company at cost forever shows a suspiciously flat J and then a suspiciously sudden recovery. When you compare two funds, the one with the deeper early dip is sometimes the more honest one.
- **Subscription lines.** Here is the cosmetic trick (from article 44). A fund that borrows from a subscription line instead of calling LP capital delays the outflows, so the LP's money is at risk for less time — and the reported interim IRR looks better, because IRR rewards late calls and early distributions. The underlying investments are unchanged; only the clock has moved. A fund reporting a 12% interim IRR *with* a subscription line and a 4% IRR *without* it has not earned 12%. LPs who know this ask for both numbers.
- **Recycling.** If the fund reinvests early exit proceeds instead of distributing them (article 55, section 8), DPI stays at zero longer and the J stretches out. The total return may be higher — more money put to work — but the LP waits longer for the first cheque. It is a real trade-off, not a trick, and it should be disclosed, not discovered.

## 6. What LPs Actually Do About It

Knowing the J is normal does not make it comfortable. LPs manage it rather than eliminate it, and the tools are straightforward:

1. **Commit every year.** The classic defence is pacing: commit to a new vintage every year, so that at any moment you hold young funds in their dip and mature funds in their climb. The mature funds' distributions fund the young funds' calls, and the portfolio-level cash flow smooths out. A single-vintage commitment is a bet on one J; a programme of annual commitments is a portfolio of Js at different ages.
2. **Diversify by vintage.** Closely related, but worth stating separately: a bad vintage year hurts less when it is one of ten vintages than when it is the only one. Kaplan and Schoar's persistence finding cuts both ways here — good managers stay good, so the defence is to back proven managers repeatedly, not to chase a hot vintage.
3. **Buy the dip — literally.** Article 48 was about the secondary market: you can buy someone else's fund interest in year five or six, after the J has bottomed, at a discount to NAV. The seller gets liquidity; you skip the fee-heavy early years and step in just as distributions start. It is the only way to own a fund without living through its J.
4. **Judge the fund at the right age.** A fund in year three should be judged on deployment quality — are the companies real, are the marks honest, is the pipeline alive — not on its IRR. A fund in year eight should be judged on DPI. The most common LP error is applying a year-eight standard to a year-three fund, and then selling, or refusing to re-up, at exactly the bottom of the J.

## 7. The Honest Way to Read a J-Curve

When a fund report lands on your desk in the fund's early years, run this checklist:

1. **Look at TVPI, not IRR.** The multiple tells you where you stand; the interim IRR mostly tells you how young the fund is.
2. **Check the slope.** Is TVPI rising, flat, or falling? A bottomed-out TVPI that has started climbing is the inflection point — the moment the J turns.
3. **Ask what the NAV assumes.** Are investments held at cost, or marked up on real evidence? Are losers written down promptly? A conservative NAV makes a bad-looking interim IRR and a trustworthy fund.
4. **Compare to the vintage.** Same age, same strategy, same vintage year. A fund at 0.85x TVPI in year four is unremarkable if its peers are at 0.85x.
5. **Check the subscription line.** If the IRR looks surprisingly good for the fund's age, ask whether a credit line delayed the calls. Get the unlevered number.
6. **Wait for DPI.** The first distribution is the first fact. Everything before it is a forecast with a fee attached.

The J-curve is not a flaw in private equity. It is the price of the structure: money goes out before it comes back, fees are charged on schedule, and value is recognised at exit. A fund that never dips below 1.00x TVPI is either not charging fees, not writing anything down, or not investing — and none of those is a compliment. The dip is where the fees live and where the write-downs live. The climb is where the exits live. Learn to sit through the first without confusing it for failure, and you will still be holding the fund when the second arrives.

> **Further reading.** Kaplan, S. & Schoar, A. (2005). *Private Equity Performance: Returns, Persistence, and Capital Flows.* Journal of Finance, 60(4), 1791–1823. Average buyout fund returns net of fees roughly matched the S&P 500, dispersion across funds was enormous, and performance persisted across a manager's successive funds — the evidence behind section 4's point that a young fund only makes sense judged against its vintage peers. Phalippou, L. (2008). *The Hazards of Using IRR to Measure Performance: The Case of Private Equity.* Journal of Performance Measurement, 12(4), 55–67. Why IRR exaggerates performance and overstates the spread between funds, and why a modified IRR with a realistic reinvestment rate is the better measure — the argument behind section 4's warning about interim IRRs.

---

## Common Misconceptions

- **"A negative IRR in year three means the fund is failing."** No — it means the fund is three years old. Fees and write-downs dominate the early years by construction, and the interim IRR treats a conservative NAV as if it were a sale price. Judge a year-three fund on deployment and marks, not on IRR.
- **"The J-curve guarantees the recovery."** No — the J describes the *shape* of the cash flows, not their outcome. A bad fund traces the same dip and then stays down. The recovery comes from exits, and exits come from good investments. The curve promises timing, not returns.
- **"A flatter J is always better."** Not if it was flattened cosmetically. Subscription lines delay calls and flatter the interim IRR without changing a single investment. Slow deployment flattens the J by leaving money uncalled — which is not an achievement. Ask *why* the J is shallow before applauding it.
- **"TVPI below 1.00x in year four is a red flag by itself."** On its own, no. In our worked example TVPI was 0.85x in year four and the fund finished at 1.75x. The red flag is a TVPI that is falling when its vintage peers are rising, or a TVPI propped up by marks nobody can defend.
- **"IRR is the return on my money."** IRR is a money-weighted rate that assumes interim cash flows are reinvested at the IRR itself — an assumption Phalippou (2008) showed is unrealistic and flattering. In the early years, when there are no interim cash flows at all, the interim IRR is mostly a restatement of the NAV. Read TVPI and DPI first.

## Test Yourself

**Q1.** A fund calls $30 million in year 1 — $28 million invested in one company, $2 million in fees — and holds the company at cost. What is TVPI at the end of year 1, and why is it below 1.00x?
*A1. TVPI = $28m ÷ $30m = 0.93x. It is below 1.00x because the $2 million fee bought management, not assets: the fund holds $28 million of companies against $30 million called. Nothing has lost value; the fee is simply gone.*

**Q2.** In the worked example, the interim IRR at year 3 is −8.8% and the final IRR is +13.6%. Same fund, same manager — why are they 22 percentage points apart?
*A2. The interim IRR treats the year-three NAV of $55 million as if the fund liquidated at that price. But the NAV is conservative — companies held at cost, one written down to $15 million — and no exits have happened yet, so there is nothing to offset the fees and the write-down. The final IRR counts actual exits: Company A, written down to $15 million, sold for $40 million. The gap is timing and conservative marking, not a change in the investments.*

**Q3.** A fund reports an interim IRR of 12% in year three, but the unlevered IRR — computed as if LPs had funded every investment directly, with no subscription line — is 4%. Which number is closer to the LP's economic experience, and why?
*A3. The 4%. The subscription line borrowed the money for the first 18 months, so LP capital was at risk for less time, and IRR rewards late calls. The investments are identical in both calculations; only the timing of the LP's cash moved. The 12% flatters the fund by measuring the credit line's timing, not the investments' performance.*

**Q4.** Two buyout funds from the same vintage year, both in year four. Fund X: TVPI 0.82x, DPI 0.00x. Fund Y: TVPI 0.98x, DPI 0.15x. Which fund is ahead, and what else would you check before concluding anything?
*A4. Fund Y is ahead on both measures — more total value per dollar called, and real distributions already in hand. But before concluding Y is the better fund, check deployment pace (X may simply have deployed slower, leaving more capital uncalled and more of its J still to come), NAV marking policy (is Y marking up aggressively on thin evidence?), and what drove Y's DPI (a genuine exit, or a dividend recap that added leverage?). And compare both to the vintage median — if the median TVPI at year four is 0.85x, X is ordinary and Y is strong; if the median is 1.05x, both are behind.*

---

*Next up — **57 | Fund of Funds: Paying Two Layers of Fees — and When It's Worth It**: after six articles inside a single fund, we step one level up and ask what happens when you buy a fund that buys funds.*
