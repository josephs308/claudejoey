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
| **Connect Ads** | Profile shown when user taps "Connect with Legal Pro." User picks up to 5 attorneys to send their case to. | Monthly budget, **pay per connect**. Only charged when the consumer selects the profile. | Taps Connect, reviews profiles, chooses |
| **Legal Directory** | Public attorney listing. Free claim = **Verified** badge. Paid = **Featured** placement at top. | Free to claim; Featured is paid (price **ASK**) | Arrives from Google search, filters by location, picks who to contact |

Flow Vikk uses in every deck: **Ask → Show → Choose → Connect.** The connect lands in the firm's intake / CRM.

Key talking point vs. shared-lead vendors: the consumer **chooses** the attorney. It is not a lead blasted to five firms who race to call. (Though the user can select up to five attorneys, so a connect is not necessarily exclusive. **ASK** how that is positioned when an attorney asks "is this exclusive?")

Sign-up path: vikk.ai/ad-center/ (attorneys), also ad.vikk.ai. Agencies: vikk.ai/ad-center/solutions/agencies-brand/. Support: lawyer@vikk.ai.

---

## Pricing

### Plan packages (PRICING.pdf)

| Plan | Price | Credits | Bonus (one-time) | Directory | Extras |
|---|---|---|---|---|---|
| Activate Growth | **$5,000** | 5,000 | +30% | Basic profile | Dedicated AM |
| Scale Your Growth ("Most Popular") | **$7,500** | 7,500 | +35% | Priority placement | AM, white-glove onboarding, monthly strategy calls |
| Dominance Plan ("Best Value") | **$10,000** | 10,000 | +40% | Featured placement | Same as Scale |

All three include "sponsored placement in AI conversations." **1 credit appears to equal $1** (5,000 credits for $5,000). **ASK** to confirm, and whether credits are spent on connects at the matrix rate below, on Banner Ads, or both.

### Per-connect price matrix (Connect_Ads_Lead_Pricing.pdf)

Price per connect varies by **state × practice area**. 17 practice areas, every state + DC + territories.

Default row (no state override):

| Practice area | $/connect |
|---|---|
| Personal Injury | **230** |
| Medical Malpractice | 165 |
| Immigration | 90 |
| Family Law | 85 |
| Business / Corporate | 80 |
| IP | 80 |
| DUI / Traffic | 70 |
| Tax | 70 |
| Criminal Defense | 65 |
| Entertainment / Media | 60 |
| Real Estate | 60 |
| Consumer / Civil Rights / Employee | 55 |
| Bankruptcy | 50 |
| Environmental | 50 |
| Wills & Estates | 45 |
| Administrative | 40 |
| Pro Bono / Access to Justice | 25 (flat everywhere) |

PI by state, highest to lowest (the number I'll quote most):

| State | PI $/connect |
|---|---|
| DC | 340 |
| CA, NJ | 320 |
| MA | 315 |
| MD | 310 |
| HI, UT, WA | 305 |
| CO, CT | 300 |
| NH, VA | 290 |
| NY | 285 |
| RI | 280 |
| AK, IL, MN | 270 |
| DE | 260 |
| NV, OR | 255 |
| AZ, PA | 250 |
| TX | 245 |
| FL | 240 |
| WI | 235 |
| GA, MI, NE, ND, VT | 230 |
| OH, ID, IN, IA, KS, ME, NC, PR | 220 |
| AL, AR, KY, OK, WV | 200 |
| MS | 195 (lowest) |

Rule of thumb for other practice areas: CA/NJ/DC/MA run ~1.3–1.5× default, TX/FL ~1.05–1.1×, the South and Plains ~0.85–0.9×.

### Customer story math (Customer_Story.pdf)

Joseph Samo, Samo Law Group, Vista CA, personal injury:

- **13 qualified PI connects in 30 days**
- **$230 per connect**
- **$2,990 first-month spend**

**DISCREPANCY to raise with Nick:** the matrix lists California PI at **$320**, not $230. $230 is the default row. Either Samo was on a promotional / early rate, the matrix is newer than the case study, or the case study used the default. I need to know which before I quote a CA PI firm.

### What the collateral does NOT tell me (ASK list)

1. Banner Ad monthly price, per slot per area.
2. Legal Directory "Featured" price.
3. Do plan credits = dollars? Do they buy connects at the matrix rate?
4. Is the matrix current? (The $230 vs $320 CA PI question.)
5. Minimum commitment / contract length. Is a plan a one-time credit purchase or a monthly subscription?
6. Can an attorney buy connects without a plan (pay-as-you-go), and at what budget floor?
7. Refund / credit policy on a bad connect (wrong practice area, spam, out of state).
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

**My angle (I've sold LSA):** don't trash LSA. Attorneys who run LSA already know cost-per-lead math and already hate missed-call penalties and shared leads. Vikk is the layer *before* search, with a case summary attached. Pitch it as additive to LSA, then let the numbers do the work.

---

## Social proof I can use

- Joseph Samo (Samo Law Group, PI, Vista CA): 13 connects in 30 days at $230.
- Holly R. Davis (Kirker Davis LLP, Austin TX), 4.7/5, also an advisor.
- Logo wall ("Firms Who Trust Vikk"): Levinson & Stefani, McCready Law, Sky Law Firm, Parker Law Firm, Dell Disability Lawyers, Malman Law, Petrov PI, Betts Law Group, Kirker Davis, Samo Law Group, Monge & Associates, Steele Law (criminal), Right Lawyers (divorce), Law Office of John Guidry (criminal defense), Flesch Law (Denver injury), Sara Poster (West Hollywood accident/injury), and ~40 more. Heavy on PI, but criminal, family, disability, tax and labor are represented.
- Consumer reviews: 4.8 avg, "way more accurate than ChatGPT" is a recurring theme.

---

## Agency Partner Program (second channel)

- Up to **20% revenue share** on firms the agency brings.
- Client-return program: Vikk sends firms needing hands-on marketing back to partner agencies.
- Enterprise CS, training for agency staff, custom collateral, co-marketing, Crossbeam + Slack, logo on partner page.
- Relevant to me: the posting says inbound includes agency referrals. Agencies I know from the LSA world are warm intros here.
