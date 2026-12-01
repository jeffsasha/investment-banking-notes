# 49 | Fundraising: How a Private Equity Fund Gets Raised

*Every fund you've read about in this series — the buyouts, the continuation funds, the secondaries — started the same way: with a manager asking strangers for billions of dollars, promising to lock it up for ten years, and having almost nothing to show yet except a track record and a slide deck. This is the article about that ask.*

> **Learning goals.** After this article you can: (1) name the main types of limited partners (LPs) and what each one needs from a fund; (2) walk through a fundraise from first meeting to final close, including first close, hard cap, and target size; (3) run the fee and carry math that decides whether a fund is worth an LP's money; (4) explain the J-curve with a worked example and say why a young fund's IRR looks terrible; (5) explain why some funds close in weeks and others never close at all.
>
> **Prerequisites.** Articles 08 (LBO), 42 (continuation funds), 44 (fund finance), and 47 (fund performance metrics: IRR, MOIC, DPI, TVPI). If those are fuzzy, the short version is: a fund is a ten-year partnership where the GP (the manager) invests money committed by LPs, charges roughly 2% a year plus 20% of the profits, and is judged on cash returned, not paper marks.

## 1. The Raise in One Sentence

A fundraise is a **promise sale**: the GP is selling the right to hand over money over the next five years, wait patiently while it gets invested, and get it back — hopefully more of it — over the following five.

That sounds like a strange thing to buy, and it is. The LP cannot sell the commitment, cannot redeem it, cannot see what it owns day to day, and pays fees from the moment it signs. The reason anyone does it anyway is the same reason the whole series exists: done well, private equity has historically delivered returns that public markets could not, and — crucially — the good managers have tended to stay good. That last point is not folklore; it is the most cited finding in the academic literature on fund performance, and it is the engine that makes fundraising possible at all.

So the whole process is really a credibility contest. The GP's job is to prove, with numbers an LP can check, that the last fund's returns were skill and not luck, and that the next fund will look like the last one. Everything else — the roadshow, the data room, the lawyers — is scaffolding around that one argument.

## 2. Who Actually Writes the Cheques

LPs are not one kind of investor. A fundraise is assembled from different species, each with its own constraints, and the mix matters as much as the total.

| LP type | Typical cheque | What they care about most | Their constraint |
|---|---|---|---|
| **Public pension funds** (e.g. CalPERS, Canadian pensions) | $50m–$500m+ | Long-term net returns, governance, fees | Public scrutiny; slow, committee-driven decisions |
| **Endowments & foundations** (universities, charities) | $10m–$100m | Perpetual returns to fund spending | Small teams; can only cover a few managers deeply |
| **Sovereign wealth funds** | $100m–$1bn+ | Scale, co-investment rights, strategic access | Political sensitivity; want influence, not just returns |
| **Insurance companies** | $25m–$200m | Steady cash flows, capital treatment under regulation | Regulators penalise illiquid holdings |
| **Funds of funds** | $10m–$75m | Diversification across many managers | An extra layer of fees; slower to commit |
| **Family offices** | $5m–$50m | Flexibility, relationships, niche strategies | One family's money — decisions can be fast or capricious |
| **High-net-worth individuals** | $1m–$10m | Access to a brand-name manager | Ticket sizes too small to anchor a large fund |

Two things follow from this table. First, a $1bn fundraise is not a thousand small decisions; it is roughly 30–60 large ones, and the first five or six — the "anchors" — do most of the work. An anchor LP committing $150m does not just supply 15% of the fund; it supplies the signal that makes the next twenty LPs comfortable. Second, different LPs want different things from the same fund. A sovereign wealth fund may ask for co-investment rights (the right to invest extra money directly into deals alongside the fund, at no fee — see article 46). A pension may ask for a fee discount in exchange for size. These side deals are negotiated privately, in **side letters**, and they are one reason two LPs in the same fund can have genuinely different economics.

The GP's target list — the "pipeline" — is built before the fund is even announced. A first-time manager without anchor relationships is raising in the hardest possible mode: cold. An established manager is mostly re-raising from existing LPs, and the fundraise is closer to a renewal negotiation.

## 3. The Timeline: From Whisper to Final Close

A fundraise has a shape. It is not one meeting; it is a campaign that runs 9–18 months for an established manager, and longer for a first-timer.

**Phase 1 — The quiet marketing (months 1–3).** The GP circulates a **private placement memorandum (PPM)** — the fund's prospectus, laying out strategy, team, track record, terms, and risks — to a shortlist of LPs. The PPM is a legal document; every claim in it can be checked, and LPs do check. At the same time the GP opens a **data room**: deal-by-deal track records, audited financials, references from CEOs of portfolio companies, and the all-important **quarterly reports from prior funds**. An LP's due diligence team will spend weeks in this room, and the most common reason a fundraise stalls is that the numbers in the PPM and the numbers in the data room tell slightly different stories.

**Phase 2 — The roadshow and the diligence gauntlet (months 3–9).** The GP's partners fly to meet LP investment committees. The questions are predictable and brutal: Which deals in the last fund actually made the money, and which ones lost it? How much of the return was leverage, how much was multiple expansion, how much was real earnings growth? (This decomposition — called **value-creation attribution** — is the single most important slide in the deck.) Who on the team is leaving, and what happens if a named partner quits? That last one is formalised in the **key-person clause**: if named individuals depart, LPs can suspend new investments. LPs also run **reference calls** — not to the references the GP suggests, but to people they find themselves.

**Phase 3 — First close (months 6–12).** Once enough LPs have signed — usually 40–60% of the target — the fund holds its **first close**. This is the point of no return: capital can now be called, deals can be done, and the clock starts. LPs who join later pay an **equalisation** amount — they contribute as if they had been in from the start, plus interest, so early LPs are not diluted. First close is the fundraise's real deadline; everything before it is courtship, and everything after it is momentum.

**Phase 4 — Final close (months 12–18).** The GP keeps raising until the **final close**, the last date new money can enter. Funds are usually raised against a **target size** (say $1bn) and a **hard cap** (say $1.25bn) — the legal maximum. Raising above target but below the hard cap is a triumph; a GP that closes far below target has a smaller fund, smaller fees, and a credibility problem for the next fund. A GP that closes *at* the hard cap and turns money away has the best problem in the business.

The single most important fact about this timeline: **fundraising is procyclical**. When markets are hot and prior funds are distributing cash, LPs are flush and eager; when markets fall, distributions dry up, LPs find themselves over-allocated to private equity (the **denominator effect** — the private slice grows as the public slice shrinks), and new commitments freeze. The best time to raise is exactly when you least need to — and the worst time is when you most need to.

## 4. The Math LPs Actually Run

LPs do not decide on the roadshow story. They decide on three numbers, and the GP's deck is built to survive them.

### 4.1 The fee drag

The classic "2 and 20" is not 2% of what you invest — it is 2% of what you *commit*, for the whole investment period, and then 2% of what is *invested* after that. Take a $500m fund with a five-year investment period:

```math
\text{Management fee, years 1–5} = 2\% \times \$500\text{m} = \$10\text{m per year}
```

That is $50m over five years — 10% of the fund gone before a single exit. After the investment period, the fee base switches to invested capital. If $450m is invested:

```math
\text{Management fee, years 6–10} = 2\% \times \$450\text{m} = \$9\text{m per year}
```

Total fees over the fund's life run to roughly $90m–$95m on a $500m fund — nearly a fifth of committed capital. That is the hurdle the investments must clear before the LP sees a dollar of profit, and it is why the fee negotiation is the fiercest part of the fundraise. Large LPs routinely negotiate the fee down (1.5% is common for a $100m+ commitment), and some funds now charge fees only on *invested* capital from day one. Every half-point of fee is worth tens of millions of dollars over a fund's life.

### 4.2 The carry, the hurdle, and the catch-up

The GP's 20% share of profits — **carried interest**, or carry — is only paid on profits, and only after the LPs have earned a minimum return, the **preferred return** or **hurdle**, typically 8% a year. The standard structure has three steps, and it is worth seeing them in order, because the order is the whole game:

1. **Return of capital:** all distributions first return the LPs' invested capital.
2. **Preferred return:** LPs then receive an 8% annual return on their capital.
3. **Catch-up:** the GP then receives 100% of further distributions until the GP has caught up to 20% of *all* profits distributed so far — including the preferred return.
4. **Split:** after that, everything splits 80/20 in favour of the LPs.

A worked example, simplified to one LP committing $10m. The fund calls the full $10m, and over its life distributes $15m. Profit is $5m. Ignoring the hurdle timing for a moment, the carry is:

```math
\text{Carry} = 20\% \times \$5\text{m} = \$1\text{m to the GP}, \quad \$4\text{m of profit to the LP}
```

The LP's total back is $14m on $10m in — a 1.4x multiple *after* carry, and the GP earned $1m for producing the $5m profit. (In reality the hurdle and catch-up change the split at the margin, and the European-style "whole-fund" waterfall — carry paid only after *all* capital plus the hurdle is returned — is more LP-friendly than the American deal-by-deal version, where the GP can take carry on early winners before the losers are known. LPs have been pushing the whole industry toward the European version for a decade, and winning.)

### 4.3 The J-curve, worked out properly

This is the calculation that surprises every first-time LP, and the one that kills the most fundraising conversations. A fund's reported return looks terrible in its early years — negative, often deeply so — and only turns positive late. The reason is mechanical: fees and early write-downs hit immediately, while exits take years.

Take our LP's $10m commitment. The capital calls and distributions run like this (in $m, from the LP's perspective — negative means money out):

| Year | Capital called | Distributions | Net cash flow |
|---|---|---|---|
| 1 | 3.0 | 0.0 | −3.0 |
| 2 | 3.0 | 0.0 | −3.0 |
| 3 | 2.0 | 0.0 | −2.0 |
| 4 | 1.0 | 1.0 | 0.0 |
| 5 | 1.0 | 2.0 | +1.0 |
| 6 | 0.0 | 3.0 | +3.0 |
| 7 | 0.0 | 4.0 | +4.0 |
| 8 | 0.0 | 5.0 | +5.0 |
| **Total** | **10.0** | **15.0** | **+5.0** |

Total distributions of $15m on $10m called give a **MOIC of 1.5x**. The IRR — the discount rate that sets the net present value of this stream to zero — works out to almost exactly 10%:

```math
\text{NPV at } r = 10\% = -\frac{3}{1.10} - \frac{3}{1.10^2} - \frac{2}{1.10^3} + \frac{1}{1.10^5} + \frac{3}{1.10^6} + \frac{4}{1.10^7} + \frac{5}{1.10^8} \approx 0
```

So the IRR is ≈ 10% and the MOIC is 1.5x — the two headline numbers from article 47, produced by the same cash flows. But now look at the *reported* IRR at the end of year 2, when the LP has sent $6m and received nothing: the interim IRR is deeply negative, and the reported value of the portfolio is held at cost minus fees. That is the J-curve — the dip below zero before the recovery — and it is not a sign of failure. It is the shape of the business. The implication for fundraising is direct: a GP raising its next fund in year 3 of the current one has nothing to show but a negative IRR and a promise. This is why funds are usually raised in year 4 or 5 of the predecessor, when the first exits have landed and the DPI (distributed cash, from article 47) is finally a real number rather than a projection.

### 4.4 What the LP is actually underwriting

Pulling it together, the LP's decision reduces to four checks:

1. **Net returns vs. public markets:** the PME (public market equivalent) — would the same cash flows in the S&P 500 have done better? A PME above 1.0 means yes, the fund earned its fees.
2. **Attribution:** how much of the last fund's return was earnings growth (repeatable skill) versus leverage and multiple expansion (market conditions that may not repeat)?
3. **Team stability:** is the team that produced the track record the team that will manage this fund?
4. **Terms:** fees, hurdle, waterfall, key-person clause, and the GP's own commitment — the GP usually invests 1–5% of the fund from its own partners' pockets, so it loses money alongside the LPs if the fund fails. A GP that will not commit its own capital is telling you something, and LPs listen.

## 5. Why Some Funds Close in Weeks and Others Never Close

The dispersion in fundraising outcomes is extreme, and the academic evidence explains why. Kaplan and Schoar (2005) — in "Private Equity Performance: Returns, Persistence, and Capital Flows," *Journal of Finance* 60(4) — found that fund performance persists strongly across a manager's successive funds: GPs whose earlier funds outperformed tend to outperform again, and underperformers tend to repeat too. Better performers are also more likely to raise follow-on funds, and larger ones. The relationship between past performance and fund growth is *concave* — top performers grow proportionally less than average ones — but the direction is unambiguous: the track record is the fundraise.

That persistence is why the fundraising market looks the way it does:

- **Top-quartile managers** raise oversubscribed funds in weeks, at the hard cap, with LPs competing for allocation. They are selling a scarce good: access to a persistent outperformer.
- **Middle managers** raise slowly, fund by fund, leaning on relationships and fee concessions. Their fundraise is a grind.
- **Bottom-quartile managers** often cannot raise a next fund at all. Their LPs decline to re-up, new LPs ask why the old ones left, and the manager shrinks or disappears. This is the market working as intended.

There is also a structural accelerant that did not exist twenty years ago: the **placement agent**. Most mid-size GPs hire an agent — a specialist advisory firm — to run the fundraise, make introductions, and manage the pipeline, for a fee of roughly 1–2% of capital raised. A good agent is worth it; a bad one is an expensive way to learn that your track record does not sell.

And then there is the cycle. In a boom, first-time funds close, terms loosen, and LPs chase access. In a downturn, only the proven managers raise, terms tighten, and the denominator effect freezes everyone else out. The fundraise you can close tells you, with unusual honesty, what the market thinks of you — which is why GPs dread it and LPs trust it.

## 6. The Other Side of the Table

One last shift of perspective, because it matters for anyone who ends up on the banking side of this. Investment banks *advise* on fundraisings too — the private funds groups inside large banks are the placement agents for the biggest managers, and they earn fees that look a lot like M&A fees. More importantly, the same dynamics show up in every capital raise you will ever see: the issuer is selling a promise, the buyer is underwriting a track record, the first commitments set the price of the rest, and the terms are where the real negotiation happens. An IPO bookbuild (article 19), a bond deal (article 20), and a fundraise are the same play with different instruments.

If you remember one sentence from this article, make it this one: **in private markets, the track record is the product, and the fundraise is the moment the market prices it.**

---

## Common Misconceptions

- **"A fund that raised $2bn is a successful fund."** No — raising money is not the same as making money. A large fundraise proves the GP can *sell*; only distributions prove it can *invest*. The two are correlated, not identical, and the largest funds of a boom vintage are often the worst performers, because too much capital chases too few good deals.
- **"The 2% management fee is 2% of the money invested."** It is 2% of *committed* capital during the investment period — charged even on money that has not been called yet. On a $500m fund that is $10m a year from day one, which is why fee drag is the first thing a diligent LP models.
- **"A negative IRR in year 3 means the fund is failing."** It means the fund is young. The J-curve guarantees early negative returns: fees and write-downs arrive before exits. Judge a fund by its DPI in year 6, not its IRR in year 3.
- **"All LPs in a fund get the same deal."** Side letters mean they often do not — fee discounts, co-investment rights, reporting extras, and most-favoured-nation clauses quietly create different economics inside one fund. The headline terms are the starting point, not the whole story.
- **"Past performance guarantees the next fund."** Persistence is real (Kaplan & Schoar, 2005), but it is a tendency, not a law. Teams change, strategies drift, funds get too big for their market — and the biggest predictor of a bad next fund is a great last fund that doubled in size.

## Test Yourself

**Q1.** A $800m fund charges a 2% management fee on committed capital during its five-year investment period. How much does the GP collect in fees over those five years, and what fraction of the fund is that?
*A1. 2% × $800m = $16m per year, so $80m over five years — 10% of committed capital, before a single deal has exited.*

**Q2.** An LP commits $20m to a fund. Capital calls are $6m, $6m, $4m, $2m, $2m in years 1–5, and distributions are $2m in year 4, $4m in year 5, $6m in year 6, $8m in year 7, and $10m in year 8. What is the MOIC? Why does the fund's reported IRR look bad at the end of year 2?
*A2. Total called = $20m; total distributed = $30m; MOIC = 30 ÷ 20 = 1.5x. At the end of year 2 the LP has sent $12m and received nothing, so the interim IRR is deeply negative — that is the J-curve, not failure: fees and investments precede exits by years.*

**Q3.** Why do GPs usually wait until year 4 or 5 of a fund's life before raising the next one, rather than raising immediately?
*A3. Because in years 1–3 there are no exits and no DPI — only a negative interim IRR and a promise. By year 4–5 the first realisations have landed, so the LP can underwrite actual cash returned rather than a projection.*

**Q4.** A GP's last fund returned 2.0x net, and it doubles the fund size for the next raise, from $500m to $1bn. Using the Kaplan & Schoar (2005) findings and the economics in this article, give one reason to be optimistic and one reason to be cautious.
*A4. Optimistic: performance persists across a GP's successive funds, so a 2.0x manager is more likely than average to outperform again — the track record is real evidence, not luck. Cautious: the relationship between past performance and fund growth is concave, and a doubled fund must find twice as many good deals in the same market; size can dilute returns, and fee income on $1bn is attractive to the GP regardless of performance.*

---

*Next up — **50 | The Limited Partnership Agreement: The Contract Behind the Fund**: the document that actually governs the GP–LP relationship — fees, waterfalls, key-person clauses, and the fine print LPs negotiate when the roadshow ends.*
