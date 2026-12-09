# Vikk Ads – Product & Pricing Cheat Sheet

Built from the sales collateral Nick's team uses (all files in `source/`). This is what I need in my head before the first demo. Anything marked **ASK** is something the collateral does not answer and I need Nick to confirm.

---

## The consumer side (where the leads come from)

- **Vikk AI** is a consumer legal-assistant app (web + iOS/Android). Users ask legal questions, upload or draft documents (leases, demand letters, motions), and can "connect with a lawyer."
- 30+ languages, 50+ legal categories, state-specific answers. Free trial, then paid plan ("Chats Remaining: 5" in the demo account).
- Scale claims vary by document: **500K+ users** (Ads collateral), **120,000+ active users, 4.8 rating, 3,000+ reviews** (Consumer Reviews doc). Use "500K+ consumers" when pitching, as Nick does. **ASK** which number is current.
- Credibility: AWS + Meta "Build with Llama" program (1 of 30 startups), represented by Cooley LLP, fractional CMO Brian Gomez (Elite Legal Marketing), advisors include Holly Davis (Kirker Davis LLP, also a customer).
- Positioning vs ChatGPT/Claude/Gemini: purpose-built for legal, state-specific, lower hallucination risk, built-in attorney escalation "via the Vikk Lawyer Ad Center." Security doc: encrypted, PII filtered before analysis, data not sold.

**What the walkthrough video shows** (3:46, demo account "Jessica Mathias"):

1. User types "I got into a car accident, I need to know my rights." Vikk asks for name and state.
2. As the chat goes on, a **"Sponsored" rail** appears on the right, filtered to the user's state (Illinois), showing attorney cards with star ratings (Levinson & Stefani 5.0, McCready Law 4.7). That is a **Banner Ad**.
3. A **"Connect with Legal Pro"** button appears under Vikk's answers. Tooltip: "Send your enquiry details to independent legal pros for potential initial consultation. Vikk is not a law firm."
4. Clicking an attorney card opens a full profile: practice area, distance from user's zip, rating/review count, bio, "Message Attorney" button, website and phone behind "Show" buttons. Labeled "Attorney Advertisement."
5. The connect form ("Message 3 attorneys") is the important part:
   - **My Legal Matter**: an AI-written case summary the user can edit (e.g. "Nick was involved in a car accident in Illinois, resulting in a broken arm and requiring medical assistance. He has not filed a police report or reported the accident to his insurance...").
   - **Keywords (auto-detected)**: Car Accident, Illinois, Personal Injury, Property Damage, Broken Arm, Medical Assistance, Police Report, Insurance, Legal Claims, Driver Information.
   - **Additional Auto Accident Injury details (optional)**: Do you have an attorney? Injury type. Did you receive doctor treatment? Incident date. Were you at fault? Any physical injury? Accident type.
   - Name, preferred contact (email/phone), email, consent checkbox, Send.

That form is the whole case for the lead-specificity idea. Vikk already extracts case facts and has structured intake fields per case type. See `notes.md`.

---

## The three products

| Product | What the attorney gets | How it's bought | Consumer entry point |
|---|---|---|---|
| **Banner Ads** | Featured profile card at the top / side of the chat, filtered to practice area + location | Monthly placement. **3 slots per area.** | Sees the card while chatting, taps to view profile or contact directly |
| **Connect Ads** | Profile shown when user taps "Connect with Legal Pro." Consumer sees up to 5 sponsored attorneys and can send one case to several at once (the demo shows 3). | Monthly budget, **pay per connect**. Only charged when the consumer selects the profile. | Taps Connect, reviews profiles, chooses |
| **Legal Directory** | Public attorney listing. Free claim = **Verified** badge. Paid = **Featured** placement at top. | Free to claim; Featured is paid (price **ASK**) | Arrives from Google search, filters by location, picks who to contact |

Flow Vikk uses in every deck: **Ask → Show → Choose → Connect.** The connect lands in the firm's intake / CRM.

Key talking point vs. shared-lead vendors: the consumer **chooses** the attorney. It is not a lead blasted to five firms who race to call.

But the collateral contradicts itself on exclusivity. The customer story says "she read his profile and picked him." The walkthrough video shows the consumer on a **"Message 3 attorneys"** screen, sending one case to three firms at once. The customer story also says "every consumer sees up to five attorneys." **ASK** for the approved answer before an attorney asks "is this exclusive?" 

Targeting claim in the Media Kit: "Your profile appears based on practice area, location, and the **specific legal issue** being discussed." The Established Practices use case says "pick high-value leads that match your expertise." Confirm whether issue-level targeting exists in the dashboard today.

Sign-up path: vikk.ai/ad-center/ (attorneys), also ad.vikk.ai. Agencies: vikk.ai/ad-center/solutions/agencies-brand/. Support: lawyer@vikk.ai.

---

## Pricing

### Plan packages (PRICING.pdf)

| Plan | Price | Credits | Bonus (one-time) | Directory | Extras |
|---|---|---|---|---|---|
| Activate Growth | **$5,000** | 5,000 | +30% | Basic profile | Dedicated AM |
| Scale Your Growth ("Most Popular") | **$7,500** | 7,500 | +35% | Priority placement | AM, white-glove onboarding, monthly strategy calls |
| Dominance Plan ("Best Value") | **$10,000** | 10,000 | +40% | Featured placement | Same as Scale |

All three include "sponsored placement in AI conversations." **1 credit = $1.** So the bonus is 1,500 extra credits on Activate, 2,625 on Scale, 4,000 on Dominance. **ASK** whether credits are spent on connects at the matrix rate below, on Banner Ads, or both.

### Per-connect price matrix (Connect_Ads_Lead_Pricing.pdf)

Price per connect varies by **state × practice area**. 17 practice areas, every state + DC + territories.

**Column order in the PDF is alphabetical**, so Medical Malpractice sits just before Personal Injury. Read carefully when quoting.

Default row (no state override):

| Practice area | $/connect |
|---|---|
| Medical Malpractice | **230** |
| Personal Injury | **165** |
| Family Law | 90 |
| DUI / Traffic | 85 |
| Business / Corporate | 80 |
| IP | 80 |
| Criminal Defense | 70 |
| Tax | 70 |
| Consumer / Civil / Employee Rights | 65 |
| Entertainment / Media | 60 |
| Real Estate | 60 |
| Immigration | 55 |
| Bankruptcy | 50 |
| Environmental | 50 |
| Wills & Estates | 45 |
| Administrative | 40 |
| Pro Bono / Access to Justice | 25 (DC is 30) |

PI by state, highest to lowest (the number I'll quote most):

| PI $/connect | States |
|---|---|
| 245 | DC |
| 230 | CA, NJ |
| 225 | MA |
| 220 | HI, MD, UT, WA |
| 215 | CO, CT |
| 205 | NH, VA |
| 200 | NY, RI |
| 195 | AK, IL |
| 190 | DE, MN |
| 185 | NV |
| 180 | AZ, OR |
| 175 | PA |
| 170 | FL, TX, WI |
| 165 | GA, NE, VT |
| 160 | ID, IN, IA, ME, MI, ND, OH, PR |
| 155 | KS, MO, NC |
| 150 | SD, WY, territories |
| 145 | AL, KY, LA, MT, NM, OK, SC, TN |
| 140 | AR, MS, WV (lowest) |

Medical malpractice runs about 1.4× PI in every state: CA and NJ $320, DC $340, TX $245, FL $240, MS $195.

California for the other big categories: Family $130, DUI $120, Business $110, IP $110, Criminal $100, Immigration $100, Tax $100.

Rule of thumb across all practice areas: CA, NJ, DC and MA run about 1.4–1.5× default. TX and FL run about 1.07×. The South and Plains run about 0.85–0.9×.

### Averages (50 states + DC)

Overall average across every cell is $84, median $70. Useless on a call because of the spread. Use the practice-area average instead:

| Practice area | Default | Average | Low | High |
|---|---|---|---|---|
| Medical malpractice | 230 | 247 | 195 | 340 |
| Personal injury | 165 | 177 | 140 | 245 |
| Family | 90 | 99 | 80 | 135 |
| DUI / Traffic | 85 | 91 | 70 | 130 |
| Business / Corporate | 80 | 85 | 70 | 115 |
| IP | 80 | 85 | 70 | 115 |
| Criminal defense | 70 | 78 | 60 | 105 |
| Tax | 70 | 78 | 60 | 105 |
| Consumer / Civil / Employee | 65 | 71 | 55 | 100 |
| Entertainment / Media | 60 | 63 | 50 | 85 |
| Real estate | 60 | 63 | 50 | 85 |
| Immigration | 55 | 61 | 40 | 100 |
| Environmental | 50 | 56 | 45 | 80 |
| Bankruptcy | 50 | 54 | 40 | 70 |
| Wills & Estates | 45 | 49 | 40 | 70 |
| Administrative | 40 | 46 | 40 | 65 |
| Pro bono | 25 | 25 | 25 | 30 |

Most expensive states averaged across all practice areas: DC $115, NJ $110, CA $109, MA $108, MD $106. Cheapest: MS $67, WV $68, KY, MT, AR $69.

On a call: quote their exact cell from prep. If they want a range first, "most states are between $140 and $245 for PI, average about $177."

### What the plan credits buy (if 1 credit = $1, unconfirmed)

| Plan | Credits incl. bonus | CA PI connects at $230 | Effective $/connect | Default PI connects at $165 |
|---|---|---|---|---|
| $5,000 | 6,500 | 28 | ~$177 | 39 |
| $7,500 | 10,125 | 44 | ~$170 | 61 |
| $10,000 | 14,000 | 60 | ~$167 | 84 |

The bonus is effectively a 23–29% discount on connects. That is a cleaner close than "bonus credits" if Nick confirms the mechanics.

### Customer story math (Customer_Story.pdf)

Joseph Samo, Samo Law Group, Vista CA, personal injury:

- **13 qualified PI connects in 30 days**
- **$230 per connect**
- **$2,990 first-month spend**

This matches the matrix exactly: California PI is $230 per connect. The deck calls California "the toughest PI market in the US."

What "qualified" means in the case study: every connect was tagged **Real Person, PI matter, Real contact info**. That is the bar today. It is not a merit screen, even though the Lead Acquisition Matrix talks about "merit assessment." Don't promise more than real person + right practice area + real contact info until Nick says otherwise.

The story's consumer connects at **11:47 PM**. Late-night demand is a selling point for firms with 24/7 intake and a warning for firms without it.

Fine print to respect: "Results are specific to this advertiser and don't guarantee future results; outcomes vary by practice area, geography and budget. Vikk is a technology company, not a law firm or lawyer referral service." Repeat that framing on calls.

### What the collateral does NOT tell me (ASK list)

1. Banner Ad monthly price, per slot per area. And what counts as billable on a banner: the profile page has "Show Website," "Show Phone," and "Message Attorney." If a consumer clicks the banner and reveals the phone number or website, is that charged? Credit deduction or covered by the placement fee? Same for the directory.
2. Legal Directory "Featured" price.
3. Do plan credits = dollars? Do they buy connects at the matrix rate?
4. Is issue-level targeting live? The Media Kit says profiles appear "based on practice area, location, and the specific legal issue being discussed." If an attorney can already target "truck accidents" inside PI, that changes the Premium Connect pitch.
5. Minimum commitment / contract length. Is a plan a one-time credit purchase or a monthly subscription?
6. Can an attorney buy connects without a plan (pay-as-you-go), and at what budget floor?
7. **Refunds and quitting.** A firm buys Activate Growth, $5,000 up front. Three weeks in they've had two connects, or the connects were junk, and they want out. Do they get their money back? Unused credits refunded, or credited only, or gone? Is there a cancellation window? This is the first question a skeptical attorney asks after the price, and I need the real answer, not a guess.
   - Do unused credits expire? After how long?
   - Can a firm pause a campaign and keep its credits?
   - Bad connect (wrong practice area, out of state, spam, no response from consumer): is the connect credited back, and who decides?
   - Is there any volume guarantee or minimum connects per month? If not, what do we say when they ask?
   - Can they start smaller than $5,000 to test it?
8. What exactly the attorney receives per connect: the full "My Legal Matter" summary + keywords + structured fields? Or just name and contact?
9. Exclusivity: when a consumer selects 3 attorneys, do all 3 pay? How do I position that?
10. What does the attorney dashboard look like (targeting, ad limits, reporting)?

---

## Positioning (Lead Acquisition Matrix)

Vikk vs. Google LSA / PPC vs. billboards. Four evaluation axes they want the attorney to use: **Intent Timing, Verification, Operational Load, Cost Volatility.**

| | Vikk Ads | Google LSA / PPC | Billboard |
|---|---|---|---|
| Intent stage | **Pre-search** (education phase, before any competitor ad) | Post-search (shopping, 5 tabs open, calling multiple firms) | Zero intent |
| Lead quality | AI-verified case summary: case facts, jurisdiction match, merit assessment | Raw contact / click; legal PPC converts ~4–7% | Impressions only |
| Ops load | AI does intake 24/7; staff sees only qualified | Heavy manual intake; missed LSA calls hurt ranking | Needs a call center |
| Cost | Fixed per verified connect, no auction | Clicks $100–$300, LSA leads $150+, volatile | Big sunk cost |

Best-fit firms per the deck: PI firms needing better intakes, high-CPC markets, firms with thin intake staff, firms wanting earlier-funnel demand.

**Be careful with the per-lead comparison.** Per lead, Vikk is not cheaper than the LSA floor Vikk's own deck quotes. CA PI is $230 per connect against "$150+" for an LSA lead. The argument has to be quality and ops load: case summary attached, consumer chose you, no missed-call penalty, no auction. Don't lead with "cheaper."

**My angle (I've sold LSA):** don't trash LSA. Attorneys who run LSA already know cost-per-lead math and already hate missed-call penalties and shared leads. Vikk is the layer *before* search, with a case summary attached. Pitch it as additive to LSA, then let the numbers do the work.

---

## Social proof I can use

- Joseph Samo (Samo Law Group, PI, Vista CA): 13 connects in 30 days at $230. **He is also a seed investor.** Say so when I use the story.
- Holly R. Davis (Kirker Davis LLP, Austin TX), 4.7/5, also an advisor.
- Logo wall ("Firms Who Trust Vikk"): Levinson & Stefani, McCready Law, Sky Law Firm, Parker Law Firm, Dell Disability Lawyers, Malman Law, Petrov PI, Betts Law Group, Kirker Davis, Samo Law Group, Monge & Associates, Steele Law (criminal), Right Lawyers (divorce), Law Office of John Guidry (criminal defense), Flesch Law (Denver injury), Sara Poster (West Hollywood accident/injury), and ~40 more. Heavy on PI, but criminal, family, disability, tax and labor are represented.
- Consumer reviews: 4.8 avg, "way more accurate than ChatGPT" is a recurring theme.

---

## Agency Partner Program (second channel)

- Up to **20% revenue share** on firms the agency brings.
- Client-return program: Vikk sends firms needing hands-on marketing back to partner agencies.
- Enterprise CS, training for agency staff, custom collateral, co-marketing, Crossbeam + Slack, logo on partner page.
- Relevant to me: the posting says inbound includes agency referrals. Agencies I know from the LSA world are warm intros here.

---

## Collateral errors I spotted (easy early win to hand Nick)

- **Vikk Ads One Pager:** the Legal Directory description is a copy of the Banner Ads text ("Your profile card sits at the top of the conversation..."). The directory is actually reached from search engines.
- **Agency Partner Program:** the "Crossbeam + Slack access" box repeats the "Enterprise-level CS support" description word for word.
- **Lead Acquisition Matrix:** "Verifcation" is misspelled in the How to Evaluate row.
- **Consumer Journey:** "User's see" should be "Users see."
- **User counts disagree:** 500K+ users in the Ads decks, 120,000+ active users in the Consumer Reviews doc.
- **Exclusivity story disagrees** between the customer story and the product, as noted above.
