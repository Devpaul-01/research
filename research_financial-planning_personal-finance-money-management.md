# Problem Discovery Report: Financial Planning (Personal Finance & Money Management)

**Research run:** 2026-12-08 to 2026-12-10
**Subcategory:** Financial planning (individual and household long-range planning: retirement, financial independence, goal projection, "when can I stop working", withdrawal and tax-aware drawdown planning)
**Verdict in one line:** The US DIY retirement-planning market is well served and crowded. The only opportunities with a credible gap are narrow, and none reaches "Strong" evidence. One (a productised plan audit for DIY planner users) is cheap enough to test before building anything. Pursuing none is a legitimate outcome.

---

## 1. Executive summary

- **The core problem is solved well for one segment.** US-based, tech-comfortable DIY planners (FIRE community, pre-retirees) have Boldin (free; $168/yr paid), ProjectionLab (free; $129/yr), MaxiFi, Pralana, Income Lab (~$20/month per one forum post), free calculators (FIRECalc, ficalc) and a growing set of open-source planners. Both Boldin (4.7/5, 185 Trustpilot reviews) and ProjectionLab (4.91/5, 11 Product Hunt reviews) are well rated.
- **Remaining pain is not "no tool exists".** In the evidence I could access it takes four forms: (1) trusting and verifying outputs (tools disagree, AI features contradict the tool, people hire reviewers); (2) coverage gaps outside the US, especially couples and drawdown in the UK; (3) price/usage mismatch for people who use a planner a few times a year; (4) people still rebuilding the model in spreadsheets because no tool fits their exact situation.
- **There is real, observable spending on human plan review.** A Boldin user reported paying about $180 for a staff review of his assumptions (HumbleDollar). ProjectionLab's own advisor directory lists self-reported plan-review prices from $125/hour to $600 for a deep-dive review. Boldin sells a $3,200 "Retirement Plan Checkup". Between "free AI chatbot" and "$200 to $3,200 human", there is a price gap.
- **A new second-order problem is emerging:** users now export plan data to an LLM to audit it (one ChooseFI user reports Claude finding about 10 mistakes in his ProjectionLab plan), while published tests of chatbot retirement plans find omissions, and open-source planners ship couple-modelling bugs that move a financial-independence number by about $850,000 in one example. Verification is becoming a job nobody owns.
- **Strongest candidate, with caveats:** a productised, narrowly scoped *plan audit* for people who already built a plan in a DIY tool. Evidence confidence: **Weak-to-Moderate**. Its biggest risk is that a free general-purpose LLM is already doing a version of this.
- **Research limits that matter:** Reddit, Bogleheads and BusinessDay blocked automated access, and several review-site fetches (G2, Capterra, Voyant pricing, Guiide pricing) did not complete. The evidence therefore leans on forums that were readable (HumbleDollar, ChooseFI, MoneySavingExpert, Hacker News), Trustpilot, Product Hunt and vendor pages. See section 4 for the full list.

---

## 2. Subcategory and boundaries

**In scope:** long-range planning for individuals and households: projecting whether and when goals (mostly retirement/FI) are achievable; modelling withdrawals, taxes, Social Security/state pensions, couples, scenarios; the tools, services and workarounds used for that.

**Adjacent only where they directly cause planning problems:** human advisers and plan-review services (they are the paid substitute), AI chatbots used as planners (a new competitor and a source of new errors).

**Out of scope (handled only in "Out-of-Scope Discoveries"):** budgeting, spending tracking, saving habits, bills, debt payoff, investing/brokerage products, tax filing.

**Research method note:** Per the prompt, I did not carry assumptions from other subcategories. Another agent had other subcategories (Saving, Spending tracking, etc.) marked as in progress; I did not use their work.

---

## 3. Customer segments and communities explored (Phase 1)

| Segment | Who / daily reality | What they struggle with | Where they talk | Worth deeper look? |
|---|---|---|---|---|
| **US FIRE / early-retirement DIYers** | Mostly tech-comfortable, 30s-50s, high savers; run Monte Carlo/backtests, tune withdrawal strategy | Too many inputs; tools giving different success rates; verifying their own model; subscription price for occasional use | ChooseFI forum, Hacker News, r/financialindependence (blocked), Discord (ProjectionLab) | Yes, but saturated |
| **US pre-retirees / retirees in decumulation** | 55-75, deciding Roth conversions, Social Security timing, ACA subsidies | Tax-aware drawdown detail; trusting assumptions; whether to pay an adviser ($3,200 checkup, $8,000 comprehensive in one Kiplinger piece) | HumbleDollar, Bogleheads (blocked), Boldin community | Yes: the plan-audit demand lives here |
| **UK pension-drawdown planners** | 50s-70s with DC pensions, DB pensions, tax-free cash choices | Few UK tools; couples not modelled; advanced tools are adviser-priced (Voyant about £150/month per one poster) | MoneySavingExpert forum, Trustpilot (Guiide) | Yes: clearest non-US gap seen |
| **Couples / households** | Two incomes, different ages, different pensions | Tools that depend on "first person entered" (an open-source bug), no partner support in Guiide | MSE forum, Trustpilot, GitHub | Yes (feature, not a standalone business) |
| **High-inflation / emerging-market users** | e.g. a Turkey-based ProjectionLab user | Monte Carlo built on US history gives nonsense under high inflation | One HN comment | Weak evidence only |
| **Freelancers / irregular income** | Variable pay, no employer plan | Calculators assume constant contributions | One undated forum post; SEO articles | Weak evidence only |
| **Tech employees with equity** | RSU/option holders across brokers | Modelling net proceeds and tax across accounts | One Blind post (2022) | Weak evidence only |
| **Solo/small fee-only planners (supply side)** | Use MoneyGuidePro/RightCapital/eMoney/Voyant/ProjectionLab Pro | Software cost (about $1,000 to $3,500/yr), satisfaction falling | Kitces research | Looked at, then eliminated |
| **Nigeria / emerging-market individuals** | Naira inflation, informal income | Little data found on *planning tools* | Local fintech/pension press | Not enough evidence; see section 9 |

---

## 4. Research sources used, and what was not accessible

### Accessed and used
- Forums: HumbleDollar, ChooseFI, MoneySavingExpert (UK), Hacker News (three threads), Blind (one thread), PersonalFinanceClub (one thread, undated).
- Review sites: Trustpilot (Boldin, Guiide), Product Hunt (via Product Hunt data tool).
- Vendor pages: Boldin pricing and advisor-engagement pages; ProjectionLab pricing and advisor directory.
- Independent/affiliate blogs: Retire Before Dad (affiliate), Rob Berger on Boldin (affiliate commission disclosed), Mad FIentist, Can I Retire Yet.
- Industry research: Kitces (fee data, advisor software cost), ThinkAdvisor (Kitces technology report summary), AARP.
- AI-as-planner coverage: Kiplinger, Yahoo/GOBankingRates, NPR.
- GitHub: RetireGolden pull request #765.

### Not accessible or incomplete (stated honestly, per the prompt)
- **Reddit:** blocked by the fetch tool. This is a significant gap for a FIRE/retirement-planning subcategory.
- **Bogleheads forum:** blocked by robots.txt for automated fetches.
- **G2 and Capterra:** requests were held by an approval hold and never completed; not read.
- **Voyant and Guiide pricing pages:** returned errors or no usable text.
- **ProjectionLab public roadmap:** failed to load.
- **BusinessDay (Nigeria):** robots-blocked. **WIEGO Nigeria micro-pension PDF:** returned garbled text.
- **Not attempted:** YouTube comments, public Discord archives, Stack Overflow, app-store reviews, job listings. The Upwork/Fiverr search returned listings but I did not open them, so freelance-marketplace evidence is **incomplete**.
- **Search tool limitation:** the search tool returns links only; many results were SEO pages that I did not rely on.

---

## 5. Most interesting recurring problems (Phases 2 to 4)

Classification scale from the prompt: occasional inconvenience / recurring annoyance / significant operational friction / expensive or consequential / critical.

### P1. People cannot easily verify a retirement plan, and they pay for or improvise reviews
- **Evidence (observed):**
  - ChooseFI, Jay Waltmunson: exported his ProjectionLab data as JSON, uploaded it to Claude; quote: "Claude found about 10 mistakes I made and inconsistencies which I was able to fix in my plan." (undated, relative "1 week ago" when fetched). [ChooseFI thread](https://choosefi.com/forums/retirement-withdrawal-strategies/is-projection-lab-premium-worth-the-129)
  - HumbleDollar: Anthony Zoellner "paid about $180 for a Boldin staff member to review his assumptions"; David Powell warns "Unless a tool is completely transparent about its data sources" assumptions can do more harm than good. Thread started Jul 27, 2025. [HumbleDollar thread](https://humbledollar.com/forum/recommendations-for-retirement-planning-tools/)
  - ChooseFI, JoeQ17: says every calculator has built-in assumptions that change results, and in his comparison ProjectionLab and Boldin gave lower success rates than Portfolio Visualizer. Laura Ricci (HumbleDollar) runs three tools and picks a withdrawal figure from them.
  - Trustpilot (Boldin; copy retrieved 2026-10-31): Howard (5 stars) "I found the AI to be giving information that contradicted basic planning features of the tool." Robert C. (2 stars) "The Ai is questionable at best." Tim (4 stars) "challenges working through a type of spend (charity giving) with results that don't make sense."
  - Product Hunt's summary of ProjectionLab user sentiment lists "questionable accuracy" among cons (summary produced by the data tool; one reviewer's reservation was about complexity of inputs, so treat as mild).
- **Workaround:** run several tools, build a private spreadsheet, ask an LLM, or pay a human.
- **Consequence:** wrong retirement date/withdrawal decisions; anxiety. No direct loss figures observed.
- **Recurring?** Yes, across HumbleDollar, ChooseFI, Trustpilot (independent sources).
- **Severity:** *Significant operational friction*, potentially *expensive/consequential* for someone about to retire early. I did not find a documented case of financial loss, so I am not rating it higher.
- **Being actively solved?** Yes (users paying for reviews, using LLMs; vendors adding AI, which users criticise).

### P2. Occasional users face subscription and access friction
- **Evidence:** HN 2023 thread on ProjectionLab (766 points, 288 comments; comments Jul 24-27, 2023; only the first ~100k of 232k characters were read): users asked for read-only access between paid periods and "access pass"/monthly options because they use the tool a few times a year (luke_s, pcchristie); beret4breakfast felt being asked to pay to restore a lost session was "ransom"; Pro-plan trial auto-charging about $540 plus tax surprised users (founder offered refunds). In 2026, a FinZot commenter (eecks) reported a "free" account leading to a payment screen for €91.39. ChooseFI: one user estimated $129 pays off if it saves about 13 hours.
- **Caveat:** The 2023 pricing complaints are three years old; ProjectionLab's current page shows $0 / $129 / $549 per year.
- **Severity:** *Recurring annoyance.* Low evidence of lost customers or money.

### P3. Non-US users and couples are under-served
- **UK (MoneySavingExpert thread, no dates visible):** Pat38493 lists Retireeasy ("a bit unintuitive"), Timeline (cannot model property purchase/downsizing; free trial for three clients), Voyant (most advanced, about £150/month "not viable for most individuals"), Guiide. Roger175: Guiide seems limited to age 55+ and cannot model couples. LateGenXer built their own calculator after finding Guiide lacked couples and lifetime-allowance modelling. "Several posters note that no tool says when to crystallise a pension." [MSE thread](https://forums.moneysavingexpert.com/discussion/6414120/uk-retirement-planning-tools)
- **Guiide on Trustpilot (retrieved 2026-12-09): 4.7 from 938 reviews, 192 in the last 12 months.** Reviewers describe it as free. Jonathan Heenan (29 Nov 2026, 4 stars) lists "Add in a partner" as missing and asks for lump-sum deductions and a fuller expenses planner. Michelle (19 Nov 2026, 2 stars): "IHT changes on pensions not considered"; the company replied it would add this before April 2027. The company says it provides "support and guidance not advice." [Guiide Trustpilot](https://uk.trustpilot.com/review/guiide.co.uk)
- **Boldin supports only the US** (Rob Berger review, published Sep 26, 2026, updated Dec 1, 2026, affiliate). ProjectionLab says it has dedicated Canada support and expanded UK/Australia/Netherlands/Germany support (Mad FIentist, May 14, 2026, updated Aug 5, 2026); readers there asked about UK modelling.
- **Couples modelling is hard:** open-source RetireGolden PR #765 (merged Sep 29, 2026): swapping the order of a couple changed results; in the example couple the financial-independence number was $4,406,941 where $3,552,680 was correct. [PR](https://github.com/RetireGolden/RetireGolden/pull/765)
- **Severity:** *Recurring annoyance* to *significant friction* for UK drawdown planners. But the leading UK tool is free and highly rated, and the vendor responds to feedback, which limits the gap.

### P4. People still build their own model
- Evidence: HumbleDollar: Mark Ukleja (Excel tax model that updates monthly), William Dorner, David Powell, RCC and tshort all use their own spreadsheets; ChooseFI: extr and tunesmith (HN 2023) use spreadsheets; PersonalFinanceClub poster wanted scenario changes (pausing investing while kids are in daycare) and said they may build their own calculator (undated); Can I Retire Yet author lists missing features: flexible inflation/Social Security, spending policies, comparing average/historical/Monte Carlo on the same inputs, side-by-side scenarios (undated).
- **Interpretation (inference):** for the technical segment, customisation is part of the hobby. Many of these users will not pay to replace a workaround they enjoy. I treat this as a *recurring annoyance*, not a business signal.

### P5. Cost of human planning pushes people to DIY, and the middle is thin
- Evidence: Boldin: $3,200 flat fee for a Retirement Plan Checkup; ongoing advice starts at $1,200/year (Rob Berger review). AARP (undated): hourly $200 to $400; a standalone plan averages about $2,500; AUM 0.25% to 1%, and planners "may not want small accounts". Kitces data (cited as 2018, outdated): average standalone plan $2,400; hourly about $220 to $238. Kiplinger (May 26, 2025; the author runs an adviser-matching platform): a reader asks if "peace of mind is worth $8,000". ProjectionLab Advisor Directory (retrieved 2026-12-09, 28 listings, self-reported): $125/hour ad-hoc plan review; $450 for a turn-key ProjectionLab plan with three one-hour sessions; $200 high-level review and $600 deep-dive review; $1,997 flat plan; some at $3,000 to $10,000/year.
- **Interpretation:** this is the price ladder any audit/review product would sit inside.

### P6. AI is becoming the default first stop, with known error patterns (emerging; see section 8)

---

## 6. Evidence-backed workarounds (Phase 3)

| Workaround | Evidence | Why it exists | Cost | Satisfied? | Opportunity signal |
|---|---|---|---|---|---|
| Multiple tools, then judgement | Laura Ricci (HumbleDollar); JoeQ17 (ChooseFI) | No tool is trusted alone; assumptions differ | Time; several subscriptions | Resigned | Moderate (a "why do tools disagree" explainer) |
| Personal Excel/Sheets models | HumbleDollar (Ukleja, Dorner, Powell, RCC, tshort); HN 2023 | Customisation, transparency, tax detail | Hours; maintenance | Mostly yes for builders | Weak (hobby behaviour) |
| LLM audit of exported plan | ChooseFI Jay Waltmunson | Cheap, fast second look | Near zero | Positive for one user; n=1 | Moderate but self-serve risk |
| Paying a staff member/CFP to review | HumbleDollar (about $180 Boldin review); ProjectionLab directory ($125/hr to $600); Boldin $3,200 | Want human assurance | $125 to $3,200 | Unknown | Moderate-Strong as spending proof |
| Building own calculator when no tool fits | LateGenXer (UK); PersonalFinanceClub poster | Missing couples/features | Dev time | Yes (they chose it) | Weak-Moderate |
| Ignoring tools; automate savings | HN 2023 (geph2021, bobboies, luke_s) | Planning seen as overkill | None | Yes | Shrinks the market |

---

## 7. Competitor findings (Phase 5)

| Product | Target | Pricing (source) | Strengths per evidence | Limitations per evidence |
|---|---|---|---|---|
| **Boldin (ex-NewRetirement)** | US DIY planners, pre-retirees | Basic free; PlannerPlus $14/mo billed annually = $168/yr, 14-day trial; Boldin Advisors $3,200 flat checkup (vendor page, retrieved 2026-12-08) | 4.7/5 from 185 Trustpilot reviews; "very inexpensive and very comprehensive" (HumbleDollar); automatic account link on paid plan | US only; free plan lacks Monte Carlo/detailed tax (Rob Berger); AI feature complaints (Trustpilot); a Trustpilot reviewer says it lacks accuracy for near-term taxes and uses Excel instead |
| **ProjectionLab** | US + growing intl; FIRE | Basic $0/yr; Premium $129/yr; Pro $549/yr (10 client seats, directory listing) (vendor page, retrieved 2026-12-08). A review page last modified Oct 2026 still quotes $9 to $14/month, so those older figures are stale. | PH 4.91 (11 reviews); strong visuals; active Discord; Roth conversion/tax tools | No automatic account connectivity (Retire Before Dad); steep first-use learning curve; 2023 billing/access complaints |
| **MaxiFi, Pralana, Income Lab, FIRECalc/ficalc, Portfolio Visualizer, Testfolio** | Detailed/advanced users | Income Lab about $20/month (one forum post); others not verified | Tax and optimisation depth; free options | MaxiFi: "uses a different approach that you need to get comfortable with"; misses some state tax details (HumbleDollar) |
| **Empower (free tools)** | Net worth tracking with planner | Free; advisory upsell | Broad use | Competitor blog (BankSync, Jan 25, 2024, biased) alleges unwanted advisor calls; treated as weak evidence |
| **Guiide (UK)** | UK 55+ drawdown | Described by reviewers as free | 4.7 from 938 Trustpilot reviews; easy | No couples, no pension IHT yet (promised before April 2027) |
| **Voyant / Timeline (UK)** | Advisers | Voyant about £150/month (forum post); Timeline free trial for 3 clients | Advanced | Not viable for most individuals (forum post) |
| **Adviser planning software** (MoneyGuidePro, RightCapital, eMoney) | Advisers | About $1,000 to $1,500/yr; eMoney $3,000 to $3,500+/yr (Kitces, undated) | Entrenched | Kitces tech report (ThinkAdvisor, Sep 8, 2025): satisfaction fell in all but three of 23 tech categories (planning software not singled out on the page) |
| **Open-source/indie** (RetireGolden, FinZot, Ignidash, Wealthfolio) | Privacy-minded DIY | Free/open source; FinZot has paid features | Privacy, price | Quality varies; the RetireGolden PR shows how basic bugs hide; Ignidash HN post had 0 comments |
| **Recent Product Hunt launches** | Mixed | Not exhaustive | Meet Warren 3.0 (Jun 12, 2026; pre-seed $200k), Ray (Apr 2026, open source), Bonsai Smart Wealth (Apr 28, 2026; seed about $391k), Wealthfolio (Sep 10, 2026), EQUO (Nov 4, 2025), ProsperPath (Sep 29, 2025) | Shows steady entry of new, small, AI-flavoured planners |
| **LLM chatbots** | Everyone | Free to about $20/mo | NPR: J.D. Power found 40% of 4,000 surveyed used AI to manage finances in the past 3 months and just over a third of those found it helpful | Kiplinger (Nov 19, 2026): can invent facts, misses personal facts, can't judge emotion; Yahoo/GOBankingRates (Mar 22, 2026): planners faulted a ChatGPT plan for ignoring property tax/insurance after mortgage payoff, assuming constant taxes and no emergency buffer |

**Saturation judgement (inference):** The US DIY planner market is saturated: two well-rated incumbents with free tiers, several niche paid tools, and a stream of new entrants. A "better planner" is not an opportunity. Any opportunity must be adjacent (verification, non-US, a specific segment).

---

## 8. Emerging and hidden problems (Phase 6)

1. **Verification gap for AI-built and open-source plans (second-order).** Evidence: FinZot offers a Claude connector to build/edit plans (HN, ~Nov 2026 fetch, relative dates only); Ignidash advertises AI chat/insights; RetireGolden's merged PR was co-authored with Claude and fixed an order-dependent couple bug; Boldin's own AI is criticised on Trustpilot. Users export plans to LLMs to audit them. *Inference:* as more planning is done through or alongside AI, "is this number right?" becomes a recurring question, and nobody is accountable. *Not proven:* that people will pay for this rather than use free chat.
2. **Regulatory drift users must track.** Guiide's response to a reviewer: pension IHT changes planned before April 2027. Tools that lag regulation produce wrong results. *Inference only.*
3. **Healthcare cost uncertainty.** Kiplinger citing the 2026 EBRI Retirement Confidence Survey: fewer than half of workers and retirees have figured out healthcare costs. Context for planner gaps; no direct tool evidence read.
4. **Regulatory exposure for tools that "advise".** Guiide explicitly says it gives "guidance not advice"; SEC 2026 exam focus on AI tools (per Kiplinger). A risk for any new entrant.

---

## 9. Problems eliminated and why

| Problem / idea | Why eliminated or parked |
|---|---|
| **A new US DIY retirement planner / FIRE simulator** | Saturated: Boldin and ProjectionLab are well rated and cheap; free tools and new entrants abound. No evidence of an unserved segment large enough. |
| **Planning software for solo advisers** | ProjectionLab Pro ($549/yr, 10 client seats) already targets this; adviser software prices are known ($1,000 to $3,500/yr); satisfaction trend is negative but the category is entrenched. Not a gap I could evidence. |
| **"Access pass"/pay-per-use pricing** | Complaints are from 2023 and concern pricing policy, not a missing product. Weak differentiation, easily copied. |
| **Freelancer/irregular-income planner** | One undated post and SEO articles. No pricing, workaround or spend evidence. Also overlaps the Saving subcategory. |
| **Equity-compensation net-proceeds planner** | One 2022 Blind thread; the commenter suggested Excel. Vendors exist (Secfi, others) but I did not evaluate them. Insufficient evidence; likely overlaps tax planning. |
| **High-inflation / emerging-market planner (Turkey, Nigeria)** | One HN comment (mcemilg: bankrupt projection; Monte Carlo doesn't capture high inflation). The Nigerian pages I found were SEO/lead-generation (nairaCompare) or inaccessible (BusinessDay, WIEGO PDF). Real problem plausibly exists but willingness to pay and reachability are unproven. Parked, not rejected on the merits. |
| **Generic "AI financial planner"** | Crowded, accuracy problems documented; no defensible unmet need. |

---

## 10. Strongest underserved segments

1. **Self-directed planners who already have a plan in a DIY tool and want it checked** (US FIRE and pre-retirees). Evidence: P1 and P5 spending. *Moderate.*
2. **UK pension drawdown planners who are couples.** Evidence: P3. *Weak-Moderate*; free incumbent.
3. **Non-US high-inflation users.** *Weak.*

---

## 11. Shortlisted opportunities (Phase 8)

### Opportunity A: Productised plan audit for DIY-planner users

| Section | Detail |
|---|---|
| **Name** | Independent audit of an existing DIY retirement plan (not a new planner) |
| **Problem** | Users are unsure their plan's inputs, assumptions and outputs are right; tools disagree; AI features contradict tools; human review is $125 to $3,200. |
| **Target customer** | US individuals/couples 45-65 who have built a plan in ProjectionLab, Boldin or similar and are within about 10 years of a retirement decision. |
| **Current workflow** | Re-run in another tool, paste into an LLM, ask a forum, or pay a CFP/tool-vendor staff. |
| **Evidence of pain** | ChooseFI (Claude found about 10 mistakes); HumbleDollar ($180 Boldin review; transparency concerns); ChooseFI (JoeQ17, tools give different success rates); Trustpilot (Boldin AI complaints). |
| **Existing solutions** | LLM chat (free); Boldin Advisors ($3,200); ProjectionLab directory advisers ($125/hr to $600 reviews); fee-only CFPs ($200 to $400/hr, AARP). |
| **Market gap** | A fixed-scope, mid-priced, fast, assumption-focused review (inputs sanity, internal consistency, tax/Social Security rules, cross-tool reconciliation) that is not a full financial plan and not a chatbot. *Inferred from the price ladder; no one has told me they want this.* |
| **Proposed opportunity** | Start as a manual/concierge service. If it works, partially automate consistency checks. Do not design a product yet. |
| **Why now** | Plan data is exportable (JSON) and LLMs are used for audits; trust issues with AI features are now visible. |
| **Business model** | Per-review fee; possible listing in vendor adviser directories; later subscription for re-checks. Nothing validated. |
| **Commercial evidence** | Observed prices for reviews: about $180 (HumbleDollar, one user), $125/hr, $200 and $600 reviews (ProjectionLab directory, self-reported by advisers), $3,200 (Boldin). |
| **Acquisition** | ChooseFI, HumbleDollar, ProjectionLab Discord, plus content on "why do tools disagree". Communities may restrict promotion. |
| **Risks** | Free LLMs substitute (strong); liability if the output is treated as advice (regulatory advice needed); small buyer pool; one-off use. |
| **Opportunity size** | Not estimated: I found no verified count of paying planner users. Boldin's Trustpilot count (185) and PH reviews (11) are tiny signals, not market size. |
| **Evidence confidence** | **Weak-to-Moderate.** Spending is observed, but the demand is inferred from a handful of users. |

### Opportunity B: Couple-aware UK drawdown/pension planner

| Section | Detail |
|---|---|
| **Problem** | UK drawdown planning for couples, with tax-efficient withdrawal and pension decision timing, has few tools; advanced ones cost adviser prices. |
| **Target customer** | UK couples aged 50-70 with DC and DB pensions, self-directed. |
| **Current workflow** | Guiide plus a spreadsheet; custom calculators (LateGenXer); free withdrawal-rate spreadsheets. |
| **Evidence of pain** | MSE thread (couples unsupported; no tool says when to crystallise a pension; Voyant about £150/month); Trustpilot (Jonathan Heenan "Add in a partner"; Michelle on IHT). |
| **Existing solutions** | Guiide (free, 938 reviews), Timeline, Voyant, Retireeasy, ProjectionLab UK support. |
| **Market gap** | Couples and pension-IHT, both of which the leading free tool says or implies it is working on. The gap may close. |
| **Commercial evidence** | Weak: the leading tool is free, and the only paid UK comparison (Voyant) is adviser-priced. No evidence consumers pay. |
| **Risks** | FCA-regulated advice boundary; free incumbent adding features; users may prefer an adviser. |
| **Evidence confidence** | **Weak.** |

### Opportunity C: Cross-tool reconciliation ("why do my tools disagree?")
Folded into A. Evidence (JoeQ17, Laura Ricci) shows the pain but no stand-alone spend. Not a separate shortlisted business.

---

## 12. Opportunity comparison and scoring (Phase 9)

Scores are 1 to 10 and are my judgement from the evidence above; they are not a scientific total, so I do not sum them.

| Dimension | A: Plan audit | B: UK couple drawdown | Generic new planner (rejected) |
|---|---|---|---|
| Pain intensity | 5 | 6 | 3 |
| Problem frequency | 3 (a few times a year at most) | 4 | 3 |
| Evidence of demand | 5 | 4 | 2 |
| Existing willingness to spend | 6 | 3 | 5 (but captured by incumbents) |
| Competitive gap | 5 | 5 | 1 |
| Customer accessibility | 7 | 6 | 7 |
| Revenue potential | 4 | 3 | 3 |
| Ease of reaching customers | 6 | 5 | 4 |
| Feasibility for a small business | 7 (concierge first) | 6 | 5 |
| Long-term sustainability | 3 (LLM substitution) | 4 | 2 |

**Trade-offs and uncertainties**
- **A:** The spend evidence is the best I found in this subcategory, and it is cheap to test. Its weakness is sustainability: if free LLMs get good enough at plan checks, the paid slice shrinks. It also depends on how willing users are to hand over personal financial data.
- **B:** The pain is plausible and specific, but the free incumbent is well loved and acknowledges the gaps. Revenue is the issue.
- **Rejected:** Everything in section 9.

**Classification**
- Reject: generic new planner; adviser software for solos; pay-per-use pricing.
- Too crowded: US DIY planner/FIRE simulator; AI financial planner.
- Interesting but commercially weak: B; freelancer planner.
- Needs more evidence: A; high-inflation/emerging-market planner; equity-comp planner.
- **None is strong enough to build today.** Recommendation: run the cheap test for A; if it fails the kill criteria below, pursue none in this subcategory.

---

## 13. Evidence-confidence assessment

| Claim | Confidence | Why |
|---|---|---|
| The US DIY planner market is crowded and well served | **Strong** | Vendor pricing pages, ratings, Product Hunt list, forum recommendations agree |
| People pay humans to review plans | **Moderate** | One reported $180 review; adviser-listed prices are self-reported and not purchase evidence |
| People use LLMs to audit plans and find errors | **Weak** | One first-hand report (n=1) plus press on AI limits |
| UK couples are under-served | **Weak-Moderate** | Two independent signals (MSE, Trustpilot), but the incumbent is free and responsive |
| High-inflation markets are under-served | **Weak** | One HN comment |
| Freelancers/equity-comp are under-served | **Weak** | Single undated/2022 posts |

---

## 14. The strongest opportunity

**Opportunity A (plan audit) is the only one that stands out, and only mildly.** It stands out because it is the one place where I observed people spending money to solve a problem the incumbent tools do not remove, at a price point (about $125 to $600) that a small business could serve.

## 15. Why it might still fail

- A free LLM does most of it (the one first-hand example used exactly that).
- Buyers purchase once, so revenue per customer is low and acquisition cost may exceed it.
- Users distrust uploading financial data to a new third party.
- Advisers who already sell reviews may cut prices, and vendors (Boldin, ProjectionLab) can add audit features or refer users to their own advisers.
- Regulatory risk if the output reads as personalised advice.
- The "pain" may mostly be a hobbyist's curiosity rather than a purchase need.

---

## 16. Customer validation plan (Phase 10)

### Hypotheses (all must hold)
1. At least some DIY-planner users have, in the last 12 months, spent money or more than 2 hours getting their plan checked.
2. They would pay a fixed price for a faster/narrower check than a CFP session.
3. They would not simply use a free LLM, or they already tried and were not satisfied.
4. They are reachable in specific communities without paid ads.
5. The audit can be done reliably by one person in under about 90 minutes.

### Potential customers and where to reach them
- ProjectionLab and Boldin users within about 10 years of retirement. Places: ChooseFI forum, HumbleDollar forum, ProjectionLab Discord, Boldin community. Read each community's self-promotion rules first; ask permission from moderators.
- Fee-only planners who review plans (as a possible partner channel and as competitor research).

### Interview strategy
10 to 15 conversations of 20 to 30 minutes, with people who have actually built a plan. Recruit through a short, non-promotional post ("researching how people check their retirement plan"), offering a plain-language summary of findings as thanks. Do not pitch.

### Interview questions (past behaviour, non-leading)
1. Walk me through how you built your retirement plan, from the first tool you tried to now.
2. When was the last time you felt unsure the plan was right? What happened?
3. What did you do to check it? How long did that take?
4. Have you used more than one tool or a spreadsheet on the same plan? What differed?
5. Have you asked an AI tool, a forum or a professional to look at it? What did they say? What did you change?
6. Have you spent money on reviewing or building the plan? How much, on what, and was it worth it?
7. What would have to be true for you to hand your plan file to a stranger or a new service?
8. What happens if the plan is wrong and you do not find out?
9. Who else is involved in the decision (spouse, adviser, accountant)?

### Demand tests (inexpensive, no product)
- **Concierge audit:** offer 5 free audits in exchange for a 30-minute interview and permission to describe findings anonymously. Record time taken and error types found.
- **Price test:** a one-page description with a fixed scope and three price points inside the observed range ($149, $249, $449) with a "request a slot" button; pre-sale 5 paid audits at the middle price to people who did not get a free one.
- **Alternative cost test:** ask each person to run the same plan through a free LLM first and compare what it found against the manual audit.

### Success criteria
- At least 5 of 10 interviewees report a past plan-check effort (money or more than 2 hours).
- At least 3 paid audits at $149 or more from strangers (not friends) within 4 weeks.
- Manual audits find material issues (inputs wrong, inconsistent assumptions, tax/benefit rule errors) in at least half of plans, and that a free LLM run misses a meaningful share of those.
- Average audit time at or under 90 minutes.

### Kill criteria
- Fewer than 3 of 10 interviewees have ever checked or paid to check a plan.
- Fewer than 2 paid audits after outreach to 100+ relevant people.
- LLM comparison shows the free tool finds substantially all issues the manual audit did.
- Buyers consistently want full financial advice (investment selection, tax filing), which changes the legal and cost picture.
- Legal advice indicates the service cannot be offered without registration at a viable cost.

---

## 17. First validation experiment

Run the **concierge audit + price test** above, starting with five free audits for users who volunteer in HumbleDollar or ChooseFI threads (after checking forum rules), measuring: time per audit, error types, whether an LLM catches the same issues, and whether anyone later pays. Cost: your time and no software.

---

## 18. Source appendix (pages I read; dates as shown on the page)

**Forums and community**
- ChooseFI, "Is ProjectionLab Premium worth the $129?": https://choosefi.com/forums/retirement-withdrawal-strategies/is-projection-lab-premium-worth-the-129 (relative dates only)
- HumbleDollar, "Recommendations for retirement planning tools" (started Jul 27, 2025): https://humbledollar.com/forum/recommendations-for-retirement-planning-tools/
- MoneySavingExpert, "UK retirement planning tools" (no dates visible): https://forums.moneysavingexpert.com/discussion/6414120/uk-retirement-planning-tools
- Hacker News, ProjectionLab launch thread (Jul 24, 2023): https://news.ycombinator.com/item?id=36849502
- Hacker News, FinZot: https://news.ycombinator.com/item?id=49835193
- Hacker News, Ignidash: https://news.ycombinator.com/item?id=46694134
- Blind, "Tool to model taxes from selling stock options and RSUs" (Mar 31, 2022): https://www.teamblind.com/post/tool-to-model-taxes-from-selling-stock-options-and-rsus-lkup0bvf
- PersonalFinanceClub, detailed retirement calculator (undated): https://community.personalfinanceclub.com/t/detailed-retirement-calculator/456

**Reviews and product data**
- Boldin on Trustpilot (copy retrieved 2026-10-31): https://www.trustpilot.com/review/boldin.com
- Guiide on Trustpilot (retrieved 2026-12-09): https://uk.trustpilot.com/review/guiide.co.uk
- Product Hunt data for ProjectionLab and related launches (via Product Hunt data tool; not an exhaustive catalogue)
- ProjectionLab pricing: https://projectionlab.com/pricing (retrieved 2026-12-08)
- ProjectionLab Advisor Directory: https://projectionlab.com/advisor-directory (retrieved 2026-12-09)
- Boldin pricing: https://www.boldin.com/retirement/pricing/ (retrieved 2026-12-08)
- Boldin Advisors engagement types: https://www.boldin.com/retirement/newretirement-advisors-engagement-types/ (retrieved 2026-12-08)

**Independent/affiliate reviews (affiliate relationships noted)**
- Retire Before Dad, ProjectionLab review (May 2, 2024; modified Oct 6, 2026; affiliate): https://www.retirebeforedad.com/projectionlab-review/
- Rob Berger, Boldin review (Sep 26, 2026; updated Dec 1, 2026; affiliate commission): https://robberger.com/boldin-review/
- Mad FIentist, ProjectionLab (May 14, 2026; updated Aug 5, 2026): https://www.madfientist.com/best-fire-software/
- Can I Retire Yet, "The perfect retirement calculator" (undated): https://www.caniretireyet.com/the-perfect-retirement-calculator/
- BankSync, Empower alternative (Jan 25, 2024; competitor marketing, biased): https://banksync.io/blog/empower-personal-dashboard-alternative

**Fees and industry**
- Kitces, average financial plan fee (data cited as 2018/2012; outdated): https://www.kitces.com/blog/average-financial-plan-fee-hourly-retainer-aum-plan-cost/
- Kitces, advisor fintech costs (undated): https://www.kitces.com/blog/how-advisors-pay-for-fintech-cost-of-revenue-vs-overhead-vs-clients/
- ThinkAdvisor on Kitces tech report (Sep 8, 2025): https://www.thinkadvisor.com/amp/2025/09/08/advisors-tech-use-is-up-but-satisfaction-is-down-kitces/
- AARP, financial planner costs (undated): https://www.aarp.org/money/personal-finance/financial-planner-costs/
- Kiplinger, "Is financial advice worth $8,000?" (May 26, 2025; author's firm matches advisers): https://www.kiplinger.com/retirement/is-financial-advice-worth-8000-dollars

**AI as planner**
- Kiplinger, AI mistakes in retirement plans (Nov 19, 2026): https://www.kiplinger.com/retirement/retirement-planning/ai-mistakes-in-your-retirement-plan
- Yahoo Finance/GOBankingRates (Mar 22, 2026): https://finance.yahoo.com/markets/options/articles/chatgpt-planned-50k-retirement-financial-181005984.html
- NPR (URL dated Aug 12, 2026; page shows no date): https://npr.org/2026/08/12/nx-s1-5924813/ai-chatbots-financial-advice

**Open source**
- RetireGolden PR #765 (merged Sep 29, 2026): https://github.com/RetireGolden/RetireGolden/pull/765

**Other**
- nairaCompare, Nigerian freelancer retirement (Sep 10, 2026; lead-generation site; no statistics cited): https://nairacompare.ng/blogs/how-to-save-for-retirement-without-a-salary-in-nigeria-2026
- WhereNext, retire-abroad FIRE calculators (Mar 10, 2026; vendor): https://getwherenext.com/blog/fire-calculator-retire-abroad

---

## 19. Out-of-Scope Discoveries (noted, not investigated)

- **Exporting Empower/net-worth data to Notion/Sheets** and Empower's upsell model (Spending tracking / net-worth tracking).
- **Informal-sector and freelancer retirement saving in Nigeria** (micro-pension schemes; nairaCompare, PenCom-related coverage) (Saving).
- **Equity compensation tax modelling** (RSU/ISO/AMT) (a tax-planning topic rather than long-range planning).
- **Households choosing between adviser fees and AUM models** (an adviser-selection question that sits closer to investing).
