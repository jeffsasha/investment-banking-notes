# 70 | Cross-Border Restructuring and Chapter 15: When the Company Is Everywhere at Once

*A domestic bankruptcy is hard enough: one court, one estate, one queue of creditors arguing over one pool of value. Now give the company a Dutch holding company, German factories, English-law bonds, New York bank accounts, and customers on three continents — and watch every court involved claim, quite reasonably, that the assets inside its borders are its business. Cross-border restructuring is the attempt to stop that reasonable instinct from destroying the value everyone is fighting over.*

> **Learning goals.** After this article you can: (1) explain the tension between territoriality and universalism and where "modified universalism" sits; (2) describe what Chapter 15 recognition is and is not; (3) distinguish a foreign main proceeding from a foreign nonmain proceeding using COMI and establishment; (4) map the relief that follows recognition — automatic under § 1520, discretionary under § 1521, provisional under § 1519; (5) work through the coordination math, including the § 1532 hotchpot rule; and (6) spot the forum-shopping and public-policy limits that decide hard cases.
>
> **Prerequisites.** Articles 13 (restructuring 101), 37 (distressed debt investing), 59 (workouts), 62 (Chapter 11 plans), 63 (Section 363 sales), and 65 (valuation in bankruptcy). You should already know what the automatic stay does and why a going-concern sale usually beats a piecemeal liquidation.

## 1. The Problem: One Company, Many Courts

Bankruptcy law is national. A U.S. court can stay lawsuits in Ohio; it cannot, by its own authority, stop a German creditor from attaching a German warehouse. Yet the modern debtor is not national at all. Its assets, contracts, employees, bank accounts, and creditors sit in different legal systems, each with its own insolvency statute, priority rules, and ideas about fairness.

That mismatch creates the oldest problem in the field, usually framed as a choice between two poles:

- **Territoriality.** Each country administers the assets within its borders for the creditors who show up there. Simple, sovereign, and often value-destroying: local creditors race to grab local assets, the business is sold in pieces, and recoveries depend on the accident of where assets happened to sit.
- **Universalism.** One main proceeding, in the debtor's home country, administers everything worldwide, and other courts assist it. Elegant and value-preserving in theory — but it asks every other country to trust a foreign court's priorities, including when local employees, tax authorities, or tort claimants would do worse under foreign rules.

Almost no real system sits at either pole. The working compromise is **modified universalism**: a main proceeding coordinates the case, other courts recognize and assist it, but each assisting court keeps safeguards for local creditors and can refuse help that offends its own fundamental policies. That compromise is what the UNCITRAL Model Law on Cross-Border Insolvency (1997) codifies, and what Chapter 15 of the U.S. Bankruptcy Code — enacted in 2005 — implements in the United States. UNCITRAL reports that 63 States in 66 jurisdictions have used the Model Law in reforming their cross-border insolvency law, though the details of each enactment vary. That last clause matters: a model law is a template, not a treaty, so the map is full of local variations.

For a banker, the practical question is never "which theory is right?" It is: *where will the value be administered, whose priority rules will govern it, and can a sale or plan in one country actually bind creditors in another?* Chapter 15 is the U.S. answer to the middle of that question.

## 2. What Chapter 15 Actually Is

Chapter 15 is an **ancillary** proceeding. That word does a lot of work. A Chapter 15 case is not a second full bankruptcy of the company; it is a U.S. court case whose purpose is to decide how much help a foreign insolvency proceeding gets inside the United States. The foreign case remains the main event. The U.S. case is the supporting act: it can freeze U.S. lawsuits, protect U.S. assets, compel discovery, and ultimately hand U.S. assets over to the foreign representative for distribution — or it can refuse.

A few definitions carry the whole structure:

- A **foreign proceeding** is a collective judicial or administrative proceeding in a foreign country, under a law relating to insolvency or adjustment of debt, in which the debtor's assets and affairs are subject to control or supervision by a foreign court, for reorganization or liquidation (§ 101(23)). "Collective" is key: a receivership run for one secured lender's benefit is generally not the kind of proceeding Chapter 15 recognizes, because it is not a collective process for creditors generally.
- A **foreign representative** is the person or body authorized in that proceeding to administer the reorganization or liquidation, or to act as its representative (§ 101(24)) — a liquidator, administrator, trustee, or sometimes the debtor itself where foreign law leaves management in possession.
- The foreign representative applies for **recognition** by filing a petition under § 1515, with documentary evidence of the foreign proceeding and the representative's appointment, plus a statement identifying all other foreign proceedings concerning the debtor.

Recognition is the gate. Before it, the foreign representative has limited standing in the U.S.; after it, the machinery of §§ 1520–1524 and the cooperation provisions switch on. Note what recognition does *not* do: it does not import the foreign country's priority rules wholesale, it does not confirm a foreign plan, and it does not guarantee any particular relief beyond the automatic effects described below. Recognition answers "is this a real collective proceeding, and what kind?" Everything else is negotiated relief.

One more boundary worth knowing early: Chapter 15 relief cannot be used to enjoin a police or regulatory action by a U.S. governmental unit (§ 1521(d)), and § 1506 preserves a narrow escape hatch — a court may refuse an action under Chapter 15 if it would be **manifestly contrary to the public policy of the United States**. "Manifestly" is doing heavy lifting; courts read the exception narrowly, as we will see in Section 8.

## 3. Main vs Nonmain: COMI and Establishment

Recognition comes in two grades, and the grade determines how much help arrives automatically.

A **foreign main proceeding** is pending in the country where the debtor has its **center of main interests**, or **COMI** (§ 1502(4)). COMI is not defined in the statute. Section 1516(c) supplies a presumption — the debtor's registered office (or habitual residence, for an individual) is presumed to be its COMI in the absence of evidence to the contrary — and case law fills in the rest: where the debtor's headquarters and decision-makers are, where its operations, employees, and assets are concentrated, where creditors would expect the main case to be, and whether those facts were ascertainable by third parties dealing with the company.

A **foreign nonmain proceeding** is pending in a country where the debtor has an **establishment** — "any place of operations where the debtor carries out a nontransitory economic activity" (§ 1502(2), (5)) — but not its COMI. A real branch with staff and ongoing business qualifies; a mailbox and a registered agent do not.

The classic illustration is *In re Bear Stearns High-Grade Structured Credit Strategies Master Fund, Ltd.*, 374 B.R. 122 (Bankr. S.D.N.Y. 2007), affirmed at 389 B.R. 325 (S.D.N.Y. 2008). Two hedge funds were incorporated in the Cayman Islands and in provisional liquidation there, and their liquidators sought recognition in New York — unopposed. The court denied it anyway. The funds had no employees or managers in the Caymans; the investment manager was in New York, the administrator and books and records were in the United States, and the liquid assets had been in the U.S. before the Cayman proceedings began. COMI was not in the Caymans, so the proceeding was not main; and with no nontransitory economic activity there either, it was not nonmain. No recognition at all. The lesson bankers should take: incorporation is a presumption, not a conclusion, and a court will look through a letterbox to where the business actually ran.

COMI also has a timing question: measured when? U.S. courts generally assess COMI as of the Chapter 15 petition date, but they may look back at the debtor's history — particularly where a recent move looks like manipulation to manufacture a favorable forum. A genuine, disclosed relocation of headquarters well before distress is one thing; a brass-plate move on the eve of filing is another, and courts know the difference even when the statute does not spell it out.

## 4. The Relief Menu: Provisional, Automatic, Discretionary

Chapter 15 relief arrives in three tranches, and confusing them is the most common analytical error in this area.

**Provisional relief (§ 1519).** Between the recognition petition and the court's decision, the court may grant urgent provisional relief to protect the debtor's assets or creditors' interests — staying execution against U.S. assets, entrusting administration of U.S. assets to the foreign representative or another authorized person, suspending transfer rights. It is discretionary, temporary, and meant to hold the ring while recognition is decided.

**Automatic relief (§ 1520).** Upon recognition of a foreign *main* proceeding, certain consequences follow without a separate showing: the automatic stay of § 362 applies to the debtor and its property within U.S. territorial jurisdiction, §§ 363, 549, and 552 apply to transfers of U.S. assets as they would in a domestic case, and the foreign representative may operate the debtor's U.S. business and exercise trustee-like rights to the extent provided. This is the real prize of main recognition — the U.S. asset pool is frozen against individual creditor grabs, just as in Chapter 11. Nonmain recognition triggers none of it automatically.

**Discretionary relief (§ 1521).** Upon recognition of either kind of proceeding, the court may grant "any appropriate relief" where necessary to effectuate Chapter 15's purpose and protect assets or creditor interests: staying actions and execution beyond § 1520, suspending transfer rights, ordering discovery and examinations, entrusting administration or distribution of U.S. assets to the foreign representative, extending provisional relief, and granting additional relief available to a trustee — with a telling carve-out. Section 1521(a)(7) excludes the avoidance powers (§§ 544, 545, 547, 548, 550, 724(a)). The foreign representative can only wield U.S. avoidance law if there is a concurrent U.S. case under another chapter, in which § 1523 gives the representative standing to bring those actions. Ancillary recognition alone does not unlock the clawback toolbox of Article 68.

Two conditions police the discretionary menu. Under § 1522, relief under § 1519 or § 1521 may be granted, modified, or terminated only if the interests of creditors and other interested entities, including the debtor, are **sufficiently protected**, and the court can impose conditions, including security or a bond. And for nonmain proceedings, § 1521(c) requires the court to be satisfied the relief relates to assets that should be administered in the nonmain proceeding or to information required there. On top of the menu, § 1507 allows "additional assistance" consistent with comity principles, considering among other things whether U.S. claim holders are treated justly and protected against prejudice in the foreign proceeding.

| | Provisional (§ 1519) | Main recognition (§ 1520) | Discretionary (§ 1521) |
|---|---|---|---|
| When | After petition, before recognition | Upon main recognition | Upon any recognition |
| Automatic? | No — urgent need shown | Yes | No — necessity + sufficient protection |
| Stay of U.S. actions | Can be granted | § 362 stay applies to U.S. property | Can extend beyond § 1520 |
| Hand U.S. assets to foreign rep | Entrust administration | Operate business; distribution via § 1521(b) | Yes, if U.S. creditors sufficiently protected |
| U.S. avoidance powers | No | No | Excluded; need concurrent case (§ 1523) |

## 5. A Worked Example: What Coordination Is Worth

Take GlobalCo, a fictional manufacturer. Its enterprise, sold as a going concern in one coordinated process, is worth $650 million. Sold piecemeal by local courts racing each other — U.S. plant here, European division there, IP stranded somewhere else — the pieces fetch $480 million. Unsecured claims total $1,000 million. A coordinated case costs $30 million in professional fees across jurisdictions; fragmented cases cost $70 million, because every court hires its own advisors to fight over the same value.

```math
\text{Coordinated recovery} = \frac{650 - 30}{1000} = 62\%
```

```math
\text{Fragmented recovery} = \frac{480 - 70}{1000} = 41\%
```

That 21-point gap — $210 million — is the entire economic case for modified universalism. Note where it comes from: $170 million of going-concern value that only exists if the business is sold whole, plus $40 million of duplicated costs avoided. Recognition proceedings, COMI fights, and cooperation protocols are all, economically, arguments about who captures that gap and who bears the risk of losing it.

Now the distribution subtlety. Suppose the coordinated case pays unsecured creditors 50 cents on the dollar overall, but one creditor, holding a $100 million claim, already collected $40 million from a local proceeding in a country that grabbed assets early. Can it also collect the full $50 million in the main distribution, for $90 million total? Section 1532, the **hotchpot rule**, says no: a creditor who has received payment in a foreign proceeding may not receive payment in a concurrent U.S. proceeding for the same claim so long as other creditors of the same class have received proportionately less. In practice the early collector is topped up only to the common level:

```math
\text{Top-up} = 50\% \times 100 - 40 = 10
```

The creditor ends with $50 million, like everyone else at 50% — the local grab bought it timing and certainty, not a bigger share. Hotchpot is modified universalism in miniature: local proceedings are tolerated, but double recovery is not.

## 6. Concurrent Proceedings and Cooperation

Sometimes recognition is not enough, and the debtor files a full Chapter 11 in the U.S. alongside the foreign main case — because it needs U.S. DIP financing, § 363 sale authority free and clear of liens, rejection of U.S. contracts, or the avoidance powers that Chapter 15 withholds. Sections 1528–1532 govern that overlap: after recognition of a foreign main proceeding, a U.S. case may be commenced only if the debtor has assets in the U.S., and its effects are generally restricted to U.S. assets; courts are directed to cooperate and coordinate under §§ 1525–1527, including communicating directly with foreign courts and approving cross-border protocols that allocate who sells what, who hears which claims, and how information flows.

In practice, the protocol is where the money is saved. A good cross-border protocol settles, in advance, questions that would otherwise be litigated asset by asset: which court approves a global sale, how claimants file once rather than three times, which law governs a disputed contract, and how sale proceeds are escrowed pending allocation fights. Bankers running a global sale process should read the protocol before the teaser — it tells you whether one bid can actually buy the whole company.

The same logic runs in reverse. A U.S. Chapter 11 debtor with foreign assets needs its U.S. case recognized abroad — under the Model Law as enacted in the U.K., Canada, Australia, and elsewhere, or under the EU Insolvency Regulation within the EU. Chapter 15 is only the inbound door; every serious cross-border case has an outbound map too, and the weakest door in the map often sets the timetable.

## 7. Enforcing a Foreign Plan: Where Recognition Ends

The hardest requests in Chapter 15 are not stays; they are asks to enforce the *outcome* of a foreign case — a scheme of arrangement, a restructuring plan, a discharge — against U.S. creditors who did not consent. Recognition alone does not do this. Enforcement typically comes through discretionary relief under § 1521 or additional assistance under § 1507, and courts examine whether the foreign process was fundamentally fair: adequate notice, a chance to be heard, distribution consistent with basic U.S. priority expectations, and no discrimination against U.S. claimants.

Releases are the flashpoint. A foreign plan that releases non-debtor third parties — sponsors, directors, lenders — asks a U.S. court to extinguish claims that U.S. law might not allow a domestic plan to extinguish without consent, an issue sharpened by the Supreme Court's skepticism of nonconsensual third-party releases in domestic cases. Chapter 15 courts have enforced foreign restructurings containing releases where the foreign process was fair and the releases were integral, but the analysis is fact-specific, and § 1506's public-policy exception hovers over the extreme cases. For deal design, the implication is concrete: if a restructuring's value depends on a release being effective in the U.S., that enforceability question belongs in the first-week diligence list, not the confirmation-week surprise list.

## 8. Forum Shopping, COMI Migration, and the Critics

Every system that lets debtors choose a forum invites the charge of forum shopping, and cross-border insolvency is no exception. Companies have moved COMI — relocating headquarters, changing governing law on bonds, inserting holding companies — to access restructuring tools their home systems lacked: England's scheme and restructuring plan, the Dutch WHOA, U.S. Chapter 11 itself. Defenders call this value-maximizing choice among legal technologies; critics call it creditors being dragged to a forum they never priced.

Recent scholarship is notably skeptical of COMI as the gatekeeper. Aurelio Gurrea-Martínez and Edward R. Morrison, in *The Failure of COMI and the Case for Revisiting the Model Law on Cross-Border Insolvency: Lessons from the Airline Industry* (European Corporate Governance Institute Law Working Paper No. 972/2026), argue that COMI generates litigation because it is often genuinely unclear, that large corporations treat COMI requirements as a toll to be paid rather than a real constraint, and that the doctrine can block medium-sized firms from choosing the system that would maximize recoveries. Their core claim is that COMI confuses two goals — maximizing value and distributing it fairly — and serves neither well. You do not have to agree to learn from it: it identifies the exact pressure points a banker will see in practice, namely COMI evidence fights, manufactured migrations, and smaller debtors priced out of the best forum.

A balanced view for practice: forum choice is neither inherently abusive nor inherently benign. The questions that separate the two are evidentiary. Was the move real and disclosed, or a letterbox? Did creditors who extended credit under one regime get adequate notice and a vote under the new one? Does the chosen forum produce more total value, and who captures the increment? Courts asking those questions, rather than applying labels, are doing modified universalism as intended.

## 9. A Banker's Checklist

When a credit crosses borders, diligence should map the insolvency geography before distress forces the issue:

1. **Where is COMI, really?** Headquarters, decision-makers, treasury, books, creditor expectations — and how easily could it move?
2. **Where are the assets and the cash?** Which courts can freeze or seize them, and how fast?
3. **Which law governs the debt?** English- or New York-law bonds with foreign issuers are the classic mismatch.
4. **What recognition doors exist?** Model Law enactments, EU Regulation, or nothing — and what relief each door actually delivers.
5. **What does the downside case look like territorially?** If coordination fails, who grabs what, and what is the piecemeal value from Section 5?
6. **Are releases, discharges, or plan outcomes needed in the U.S.?** If so, § 1521/§ 1507 enforceability is a gating item.
7. **Who are the local protected classes?** Employees, tax authorities, and pension claims often have local priorities that no protocol can wish away.

Priced properly, cross-border complexity is a spread input, not a footnote. Two otherwise identical credits deserve different prices if one's downside is a single coordinated sale at 62 cents and the other's is a territorial scramble at 41.

## Common Misconceptions

- **"Chapter 15 is the foreign company's U.S. bankruptcy."** No. It is an ancillary case in aid of the foreign proceeding. A full U.S. case requires a separate filing under another chapter, with its own eligibility and effects.
- **"Recognition means the U.S. court adopts the foreign plan and priorities."** No. Recognition classifies the proceeding and unlocks relief. Enforcing a foreign plan or discharge requires discretionary relief and a fairness inquiry.
- **"Incorporation decides COMI."** It creates a rebuttable presumption. *Bear Stearns* denied recognition entirely where the funds were Cayman-incorporated but run from New York.
- **"Nonmain recognition is just main recognition with less paperwork."** The difference is substantive: no automatic stay under § 1520, and discretionary relief must relate to assets properly administered in the nonmain proceeding (§ 1521(c)).
- **"A foreign representative can sue to claw back U.S. transfers once recognized."** Not under Chapter 15 alone. Section 1521(a)(7) excludes the avoidance powers; § 1523 standing requires a concurrent U.S. case.
- **"Collecting early in a local proceeding beats the global queue."** Timing, yes; share, no. The § 1532 hotchpot rule tops early collectors up to the common percentage rather than paying them twice.
- **"Public policy lets U.S. courts reject any foreign rule they dislike."** Section 1506 requires the action to be *manifestly* contrary to U.S. public policy, and courts construe it narrowly. Different is not manifestly contrary.

## Test Yourself

**Q1.** A shipping group is incorporated in Bermuda, managed from Athens, with vessels flagged in Liberia, U.S. dollar accounts in New York, and a liquidation opened in Bermuda where it has a registered office and one part-time administrator. Its liquidator seeks Chapter 15 recognition as a foreign main proceeding. What is the strongest objection, and what fallback classification should the liquidator consider?

*A1. COMI: the § 1516(c) presumption favors Bermuda, but management, operations, and creditor-facing activity in Athens are evidence to the contrary, as in Bear Stearns. The fallback is nonmain recognition — but that requires an establishment, meaning nontransitory economic activity in Bermuda, which a registered office and part-time administrator may not satisfy. Recognition could fail entirely, leaving a plenary U.S. filing as the route to protect the New York accounts.*

**Q2.** GlobalCo's coordinated sale nets $620 million against $1,000 million of unsecured claims. A creditor with a $100 million claim already received $40 million in a local proceeding. Under the hotchpot rule, how much more does it receive in the main distribution?

*A2. The common recovery is 620/1000 = 62%, so the creditor is entitled to $62 million in total. Having received $40 million, it is topped up by $22 million — not paid a further $62 million.*

**Q3.** A foreign main proceeding is recognized. The foreign representative asks the U.S. court (a) to stay a U.S. lawsuit against the debtor, and (b) to authorize a preference action under § 547 against a U.S. supplier, with no concurrent U.S. case pending. Which requests succeed, and under what provisions?

*A3. (a) The stay follows automatically from main recognition under § 1520, which applies § 362 to the debtor and its U.S. property. (b) The preference action fails on Chapter 15 authority alone: § 1521(a)(7) excludes §§ 544, 545, 547, 548, 550, and 724(a) from discretionary relief, and § 1523 standing to bring avoidance actions requires a case under another chapter pending concurrently.*

**Q4.** A foreign restructuring plan, approved by 90% of creditors by value after full notice, releases the sponsor from guarantee claims. A U.S. creditor who voted no argues the U.S. court cannot enforce the release because domestic law restricts nonconsensual third-party releases. How should a court analyze the request?

*A4. Enforcement is not automatic with recognition; it is sought as discretionary relief under § 1521 or additional assistance under § 1507. The court examines fundamental fairness — notice, opportunity to be heard, non-discrimination, consistency with basic priority expectations — and whether enforcement would be manifestly contrary to U.S. public policy under § 1506. Mere difference from domestic release law is unlikely to meet the "manifestly contrary" standard, especially after a fair, overwhelmingly supported vote, but the analysis is fact-specific and the release's centrality to the restructuring matters.*

---

*Next up — **71 | Mass Tort Bankruptcies and Third-Party Releases**: when the claimants number in the hundreds of thousands, the liabilities stretch decades into the future, and the fight is over whether a bankruptcy can settle claims against people who never filed.*
