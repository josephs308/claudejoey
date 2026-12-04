# Vikk Ads – Running Notes

Newest at the top. Date each entry.

---

## 2026-12-04 – Second pass: corrections

Re-checked every source. Fixes, most important first:

- **I misread the price matrix.** The PDF's columns are alphabetical, so Medical Malpractice comes right before Personal Injury, and I had them swapped. Several other columns were shifted too. **PI default is $165, not $230. California PI is $230, not $320.** Med mal is the $230 default / $320 California column. All tables in `product-and-pricing.md` are rebuilt from the PDF.
- **There is no $230 vs $320 discrepancy.** The Samo case study ($230 per CA PI connect) matches the matrix exactly. Do not raise it with Nick.
- **The LSA comparison was apples to oranges.** I compared Vikk's cost per signed case to LSA's cost per lead. Per lead, Vikk is pricier than the "$150+" LSA floor its own deck quotes. The pitch has to be quality and ops load, not price. The 30% sign rate was my assumption, not a sourced number.
- **"Qualified" means less than the decks imply.** The case study defines a qualified connect as real person, PI matter, real contact info. The "merit assessment" line in the Lead Acquisition Matrix goes further than that. Don't promise merit screening.
- **Issue-level targeting may already exist.** The Media Kit says profiles show "based on practice area, location, and the specific legal issue being discussed." Ask Nick before pitching Premium Connect as new.
- **Exclusivity contradiction.** The case study says the consumer "picked him." The product shows a "Message 3 attorneys" screen.
- **Bar-rule risk on Premium Connect.** Paying per lead is generally allowed when the vendor does not recommend a lawyer and payment is not tied to the fee. Charging more for "better cases," or Vikk judging merit, edges toward a referral service, which the fine print says Vikk is not. Frame it as attorney-chosen filters, never tie price to case value or outcome, and ask Nick whether Cooley has reviewed pricing.
- **The 30% commission is not in the Upwork contract.** The offer itself is $25/hr only. The 30% lives in a chat message. Also, the offer is not accepted yet and expires Dec 10.
- **Collateral typos and copy-paste errors** listed at the bottom of `product-and-pricing.md`. Small, easy win to hand Nick in week one.
- Audio transcription of the walkthrough video was blocked in this environment. Notes on the video still come from the screens only.

---

## 2026-12-04 – Went through the sales collateral (15 files from Nick's deck folder)

*Some figures in this entry were wrong. See the corrections entry above.*

Everything is summarized in `product-and-pricing.md`. What changed in my thinking:

- **Vikk already prices leads by specificity, on two axes.** The Connect Ads matrix sets a price per connect by **state × practice area** (PI default $165, CA $230, DC $245; med mal default $230, CA $320; wills & estates $45; pro bono $25). So "more specific = higher cost" is not a new idea to them. It is how they already price. My pitch to Nick needs to be about the **third axis**: case facts *within* a practice area.
- **The data for that third axis already exists in the product.** The walkthrough video shows the connect form generating an editable "My Legal Matter" summary, **auto-detected keywords** (Car Accident, Illinois, Broken Arm, Medical Assistance, Police Report, Insurance...), and **structured intake fields per case type** (injury type, doctor treatment, at fault, incident date, accident type, already has an attorney). Nobody is pricing on those fields yet, as far as the collateral shows. That is the opening.
- **Reframe the tiers.** Old draft was Visibility / Qualified / Case-matched. Better to map to what exists: Banner Ad = visibility, standard Connect = practice area + state (today's matrix), **Premium Connect** = standard price plus an uplift when the case clears attorney-set thresholds (e.g. PI: injury confirmed + medical treatment + not at fault + no attorney yet). Attorney sets the filters; Vikk charges more for a connect that matches them and routes non-matching connects at the standard rate or not at all.
- **Cost-per-case math now has real inputs.** Samo: 13 connects, $2,990 in month one. If, say, 30% sign, that's ~4 PI cases for $2,990, about $750 per signed case. Compare cost per case to cost per case, using the firm's own LSA sign rate, not Vikk's price per lead to LSA's.
- **"Exclusive" is a trap question.** Consumers see up to five attorneys, and the demo shows one case sent to three firms at once. The Vikk line is "the consumer chooses you," which is true and better than a blind shared lead, but it is not exclusive. Need Nick's approved answer.
- **Scale numbers don't agree across docs.** Ads collateral says 500K+ users. Consumer Reviews doc says 120,000+ active users, 3,000+ reviews. Use 500K+ (Nick's number) but know the gap.
- **Agency channel is real.** Up to 20% rev share for agencies. Agencies I know from the LSA world are a warm list worth building in week two.

---

## 2026-12-04 – Day 1 prep

Drafted `day-1-with-nick.md`: what to ask for, what to present, and a 30-day plan. New ideas added alongside lead specificity:

- **Speed-to-lead SLA.** 5-minute human response on inbound during business hours, tracked in Zoho. Cheapest lever on close rate and an early "progression" signal for Nick.
- **Claim-your-profile funnel.** Add practice-area / will-not-take / market questions to the claim flow. Trigger a sales touch on claim, not a drip.
- **Cost-per-case calculator.** One-pager for calls: lead price, contact rate, sign rate, average case value. Reuse the LSA cost-per-lead framing attorneys already know.
- **Feedback loop.** Objection and feature-request log plus a weekly 15-minute sync with Nick.
- **Commission definition.** Get the 30% defined in writing on day 1 (what base, what period, when paid, churn handling).

---

## 2026-12-03 – Make our leads extremely specific

**The idea:** price and pitch leads by how specific they are. The more specific the case type, the higher the cost to the attorney.

**Why it works:**

- Vikk already segments by practice area, market, and budget. Specificity is the natural next layer: not "personal injury" but "rear-end collision, Houston, injured party already treated at an ER." A PI attorney will pay far more for that than for a generic "I was in an accident" lead.
- Attorneys already think in cost-per-case. A hyper-specific lead has a much higher expected case value and a much higher sign rate, so a higher price is easy to justify on a first call.
- Vikk's consumer side is an AI assistant. It is collecting exactly the detail that makes a lead specific (facts, timeline, jurisdiction, injuries, damages, prior counsel). That data is the asset. Most directories and lead-gen shops only have a name, a phone number, and a category.
- This also answers the "I've tried online ads and it didn't work" objection. Generic ads failed because they bought volume. We sell precision.

**How a tiered model could look (draft, needs Nick's input on actual pricing):**

| Tier | What the attorney gets | Example |
|---|---|---|
| Visibility | Profile placement by practice area + market | "Family law attorney, Dallas" |
| Qualified | Lead pre-screened on a few hard filters | "Divorce, Dallas, kids involved, no prenup" |
| Case-matched | Lead pre-screened on case-type-specific facts the AI gathered | "Contested divorce, Dallas, marital assets > $500k, opposing party has counsel" |

Higher tiers = higher price per lead and lower volume. Attorneys can mix tiers by budget.

**Things to work out:**

- Which case-type attributes actually move price for each practice area. Start with PI, family, criminal defense, employment, immigration. Ask attorneys on calls what the "tell" is that makes a lead worth taking.
- How much of the consumer's data Vikk can share with the attorney pre-retention (privacy, bar rules on solicitation, state by state).
- Whether pricing is per-lead, per-month with a lead cap, or a hybrid. Specificity pricing is easiest to explain per-lead.
- Make sure the directory "claim your profile" flow captures the attorney's own specificity preferences (what cases they want, what they will not take). That becomes the matching criteria.

**Next step:** raise this with Nick in week one. Ask for the current packaging and price list first so the proposal slots into what exists rather than replacing it.

**Update 2026-12-04:** got the price list. Vikk already prices by practice area × state. The proposal is now a third axis (case facts within a practice area) using the intake fields the connect form already collects. See the 2026-12-04 collateral entry above and `product-and-pricing.md`.
