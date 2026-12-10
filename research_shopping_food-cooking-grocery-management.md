# Problem Discovery Report: Shopping

**Category:** 3. Food, Cooking & Grocery Management
**Subcategory:** Shopping
**Research date:** 2026-12-09 to 2026-12-10
**Evidence labels used:** **[Observed]** = seen in a source I accessed · **[Inference]** = my reasoning from observed evidence · **[Speculation]** = unverified

---

## 1. Executive Summary

I found **no standalone opportunity that clears the bar** in this subcategory. The pain is real and frequent, but nearly every problem I traced falls into one of four buckets:

1. **Already solved, saturated and priced near zero** (shared grocery lists: dozens of apps, annual prices of roughly $10–15).
2. **Owned by the retailer or platform** (substitutions, stock accuracy, aisle location, agentic checkout), so a third party cannot fix the root cause.
3. **Dominated by a well-funded incumbent** (SNAP/EBT shopping aid: Propel; blind and low-vision shopping: Be My Eyes and retailer partnerships).
4. **Belonging to another subcategory** (price comparison, meal planning, pantry/expiry, nutrition tracking).

Two narrow candidates survive as **"promising but needs more evidence"**, both with Weak-to-Moderate confidence:

- **A. Multi-allergy household shopping with cross-contact-aware product vetting.** Real consequence and some proof of spending, but crowded, data-expensive and liability-heavy.
- **B. Remote-caregiver proxy grocery coordination.** The payer is not the user (an adult child with money), but my evidence is mostly forum Q&A and the workarounds appear to work.

**Recommendation:** Pursue neither as a product yet. If you want to spend any effort, run the cheap interview-based validation in Section 14 for A and B. Be ready to kill both.

---

## 2. Subcategory Definition and Boundaries

"Shopping" appears twice in the category file (also under Fashion). This report covers only the **Food, Cooking & Grocery Management** instance.

**In scope:** the act and workflow of buying food and groceries for a household. That means building and sharing the list, in-store trips, online ordering/pickup/delivery, substitutions, shopping on behalf of someone else, and shopping under dietary or benefit constraints at the point of purchase.

**Out of scope (adjacent subcategories I did not investigate):**

| Topic | Belongs to |
|---|---|
| Price comparison, deals, coupons, markups | Grocery prices |
| What to cook, recipe-to-list generation | Meal planning |
| Pantry inventory, expiry, spoilage | Food waste |
| Calorie/macro/medical-diet tracking | Nutrition organisation |

Where these influenced a shopping problem, I note it. I did not investigate them further.

---

## 3. Customer Segments and Communities Explored

| # | Segment | Who / workflow | Where they talk | Verdict |
|---|---|---|---|---|
| 1 | Households sharing a list | Couples/families adding items from phone, voice assistants, apps | r/googlehome, tech press, app reviews | Saturated; platform-owned |
| 2 | Online grocery orderers | Build carts, handle substitutions, pickup/delivery | UX research, forums | Platform-owned |
| 3 | Allergy / restricted-diet households | Read labels, vet products, avoid cross-contact | Allergy blogs, app reviews | Shortlisted (A) |
| 4 | Remote caregivers | Adult children ordering for elderly parents | Mumsnet carers, AgingCare, AARP forums | Shortlisted (B) |
| 5 | SNAP/EBT shoppers | Eligibility confusion amid state-by-state restrictions | Propel pages, local news | Eliminated (Propel) |
| 6 | ADHD / executive-dysfunction shoppers | Forgotten items, overwhelm, impulse buys | r/ADHD-style advice content | Eliminated (low WTP, solved by lists + pickup) |
| 7 | Gig shoppers (Instacart/Shipt) | Shop on behalf of others | Shopper forums | Eliminated (labor, platform ToS) |
| 8 | Blind / low-vision shoppers | Find products and read labels in-store | Be My Eyes, Hadley, NFB | Eliminated (well-served; accessibility category) |
| 9 | Immigrants / international students | Find culturally specific ingredients | Community guides, Remitly | Eliminated (maps + community guides suffice) |
| 10 | Bulk-buy / warehouse-club shoppers | Split Costco-size purchases with others | Advice articles, tiny apps | Eliminated (weak demand; overlaps Grocery prices) |
| 11 | Roommates | Split shared groceries | Splitwise discourse | Out of scope (expense splitting) |
| 12 | Clinical-diet patients (e.g., kidney disease) | Choose compliant products | Kidney Fund, app stores | Folded into A; tracking is Nutrition organisation |

---

## 4. Research Sources Used

**Accessed:** Baymard Institute grocery UX research (2022, updated 2026); Android Authority / 9to5Google / Droid Life coverage of Google Home list bugs (Aug 2026); Instacart and tech coverage of ChatGPT checkout; Fox13 and follow-up coverage on SNAP restriction litigation; Propel app listing, partner pages and state explainer pages; AnyList help center and App Store listing; The Verge's grocery-list-app piece; Mumsnet carers threads; GoGoGrandparent pages; Aging and Health Technology Watch (ShieldCart release); Be My Eyes / Tesco / Hadley materials; multiple app-store and review aggregators.

**Limitations (stages incomplete or weak):**
- Reddit, Hacker News and Trustpilot threads were reachable mostly via search snippets and press coverage, not by browsing full threads, so **first-person quotations are scarce** and I did not invent any.
- I did not systematically mine G2/Capterra, job listings or freelance marketplaces for this subcategory (consumer-heavy, little B2B signal).
- Several revenue and ratings figures are third-party estimates or company claims and are labeled as such.
- Product pricing and ratings change; re-verify before relying on them.

---

## 5. Most Interesting Recurring Problems

| # | Problem | Class | Evidence summary |
|---|---|---|---|
| P1 | Voice/assistant shopping lists break or misrecord | Recurring annoyance | Aug 25, 2026: Google Home users reported voice commands failing to add items to Keep lists; Google said fixed Aug 28 [Observed]. Earlier commentary describes mis-heard items ending up on lists (paraphrase). |
| P2 | Online-grocery substitution decisions are exhausting | Recurring annoyance (significant when allergies are involved) | Baymard (Jan 2022): 76% of test users had some difficulty with substitutions; some abandoned when faced with choosing substitutes for 50+ items [Observed]. Baymard's 2026 study is revisiting this. |
| P3 | Vetting products against allergens/cross-contact at the shelf | Significant friction; potentially consequential | Many scanner apps exist; critiques focus on cross-contact/manufacturing data accuracy (see Section 8) [Observed]. |
| P4 | Remote caregivers struggling to run a parent's grocery supply | Recurring annoyance | Mumsnet carers threads show adult children improvising [Observed]. |
| P5 | SNAP shoppers unsure what is eligible as state rules shift | Recurring annoyance | A June 24, 2026 ruling struck down restrictions in some states; USDA appealed in Sept 2026; state patchwork persists [Observed]. |
| P6 | List-app fragmentation: no "perfect" app | Occasional inconvenience | The Verge's piece argues no perfect list-making app exists; many 2026 indie launches [Observed]. |

---

## 6. Workarounds Found

| Workaround | Who | Why it persists | Assessment |
|---|---|---|---|
| Apple Reminders / Keep / Notes shared lists | Households | Free, already installed | Good enough for most; fails on reliability occasionally. Not an opening. |
| Paid list apps (AnyList, Bring!, OurGroceries) | Households wanting categories, recipes | Cheap, polished | Market is mature; users can switch freely. |
| "Allow substitutions" blanket setting or shopper chat | Online orderers | Avoids item-by-item choices | Cheap workaround; platform owns the fix. |
| Calling the grocer / using grocer's recurring-order or accessibility features | Caregivers | Grocers offer instruction fields and repeat orders | Works for many; GoGoGrandparent offers phone-based ordering as a paid service. |
| Manual label reading plus bookmarked "safe lists" | Allergy families | No trusted automated source | Painful, but trust in automation is the barrier, not tooling. |
| Pickup/curbside to avoid impulse buying | ADHD shoppers | Reduces store overload | Already solved by retailers. |

**Assessment:** the workarounds are mostly *adequate*. The ones with real pain (allergy vetting) are limited by data trust rather than by missing UI.

---

## 7. Problems Eliminated and Why

| Problem / segment | Why eliminated |
|---|---|
| Shared grocery list app | Dozens of competitors and weekly indie launches; AnyList charges about $9.99/yr (individual) or $14.99/yr (household) per its site/App Store listing; tiny WTP; platform lists (Reminders/Keep/Alexa) are free. |
| Voice-list reliability (P1) | Platform bug; Google fixed within days; a third party cannot own the voice layer. |
| Substitution UX (P2) | Retailer/platform-owned; Baymard sells the fix to retailers as an audit/guideline product. |
| Agentic grocery checkout | Instacart launched full checkout inside ChatGPT (Dec 2025) [Observed]; retailers and AI labs own the layer. A "verify what the agent bought" tool is **[Speculation]** with no demand evidence. |
| SNAP/EBT shopping aid | Propel: free, ad-supported, 4.9 rating from ~486K App Store ratings, claims 5M+ monthly users, offers eligibility barcode scanning and state-restriction explainers [Observed; usage is a company claim]. Low-income users have low WTP. Rules are legally volatile. |
| Gig-shopper tooling | Labor-market problem; platform-dependent; tools drift toward ToS violations. |
| Stock/aisle accuracy | Requires retailer inventory data; not accessible to a small third party. |
| Blind/low-vision shopping | Served by Be My Eyes (retailer partnerships incl. Tesco), Seeing AI and others; belongs under Accessibility. |
| Ethnic-ingredient finding | Maps, community guides and specialty online grocers cover it; no sign of unmet paid demand. |
| Costco/bulk splitting | Advice-article demand; the micro-apps I found had very few ratings, suggesting minimal traction. Savings framing overlaps Grocery prices. |
| ADHD shopping | Pain is real but solved by list habits and pickup; no spending evidence. |

---

## 8. Competitor Findings

### Shared / smart lists
- **AnyList**: ~75–77K iOS ratings at about 4.9; $9.99 individual / $14.99 household per year [Observed from its help center / App Store at time of research]. Strong incumbent.
- **Bring!, OurGroceries, Listonic, Out of Milk**: established. Reviews cite sync reliability as a recurring weakness for some. **Platform lists** (Apple Reminders, Google Keep, Alexa) are free and bundled.
- **Market signal:** The Verge's piece concludes the perfect list app doesn't exist; indie developers keep launching new ones in 2026. **[Inference]** This is a crowded, low-price market where complaints do not translate into a defensible gap.

### Allergen / restricted-diet scanners
- **Fig**, **Spokin**, **SnackSafely**, **Celiac/allergy scanners**, and others. A third-party analytics site estimated Fig at roughly **$80K/month** in revenue; **this is an unverified estimate, low confidence**.
- Critics highlight **cross-contact/manufacturing-line accuracy** and reliance on ingredient text as limitations (SnackSafely commentary, 2023).
- **Clinical-diet apps** such as KidneyDiet charge roughly **$4.99/month or $41.99/year** [Observed in listing]; reviews mention inconsistent nutrient data.

### Caregiver / proxy shopping
- **GoGoGrandparent** offers phone-based grocery ordering for seniors as a paid service. **Instacart** publishes senior-delivery guidance. Large grocers provide instruction fields and repeat orders.
- **ShieldCart** (a caregiver-founded free pilot announced in autumn 2026) targets oversight of dementia-related *general* online shopping, which is mostly outside this subcategory (see Out-of-Scope).

### SNAP/EBT
- **Propel** dominates (see Section 7).

---

## 9. Emerging and Hidden Problems (Phase 6)

| Trend | Second-order problem | Persistence | Assessment |
|---|---|---|---|
| **AI agents doing grocery checkout** (Instacart in ChatGPT, retailer assistants) | Households may need to check what an agent put in the basket against allergies, brands and budget | Unknown | **[Speculation]**. Retailers can add review steps; no evidence people want a separate tool. |
| **Voice assistants moving to LLMs** (Gemini for Home, Alexa+) | Regressions break previously reliable list commands | Likely to recur during transitions | **[Observed]** for Google; fixes arrive fast, and the fix is the platform's. |
| **State-by-state SNAP restrictions** (2026) | Shoppers can't tell what is eligible; rules change in court | Likely persists through appeals | **[Observed]**. Already addressed by Propel and retailer "EBT-eligible" labels. |
| **Third-party shoppers + substitutions** | Preference rules don't travel across retailers | Persistent | Platform-owned. |

None of these produced a credible third-party gap.

---

## 10. Commercial Demand Evidence

| Segment | Existing spend | Payer = user? | WTP evidence | Comment |
|---|---|---|---|---|
| Shared lists | ~$10–15/yr (AnyList) | Yes | Actual pricing | Very low ceiling |
| Allergy scanners | Subscriptions exist; Fig revenue estimate (unverified) | Yes (parent) | Indirect | Spending exists but market is contested |
| Clinical-diet apps | ~$42/yr (KidneyDiet) | Yes | Actual pricing | Overlaps Nutrition organisation |
| Caregiver proxy shopping | GoGoGrandparent paid service; grocer fees | Often **no** (adult child pays) | Indirect | Plausible budget, thin evidence |
| SNAP aid | Ads/partnerships, not user fees | Payer ≠ user | N/A | Not a user-pay market |

**My WTP estimates** (clearly estimates, not evidence): allergy-vetting $30–80/yr; caregiver coordination $10–30/month only if it saves meaningful time. **[Speculation]**

---

## 11. Shortlisted Opportunities

### Opportunity A: Cross-contact-aware product vetting for multi-allergy households

| Section | Detail |
|---|---|
| **Problem** | Families managing multiple or severe allergies spend significant time deciding which specific products are safe, and ingredient lists don't reveal cross-contact risk. |
| **Target customer** | Parents of children with multiple food allergies (e.g., peanut + egg + sesame). |
| **Current workflow** | Read labels, rely on brand-specific "safe lists," contact manufacturers, use scanner apps. |
| **Evidence of pain** | Crowded category of scanner apps; commentary criticising accuracy on cross-contact (SnackSafely, 2023) [Observed]. First-hand parent testimony **not collected** in this run. |
| **Existing solutions** | Fig, Spokin, SnackSafely, other scanners, allergy-organization guidance. |
| **Market gap** | Possibly trusted, manufacturer-confirmed cross-contact data per product. **[Inference]**, unproven. |
| **Proposed opportunity** | Verified-data layer or concierge vetting service, not a new scanner. |
| **Why now?** | Cheap LLM-based label parsing makes ingredient reading commoditized, which shifts the value to *trusted* data. |
| **Business model** | Consumer subscription; possibly data licensing. Not validated. |
| **Commercial evidence** | Subscriptions exist in the category; Fig revenue is an unverified estimate. |
| **Acquisition** | Allergy parent communities, allergist offices, advocacy groups. |
| **Risks** | Medical liability if wrong; expensive data collection; trust barrier; strong competitors. |
| **Opportunity size** | Not credibly sizeable from my evidence. |
| **Evidence confidence** | **Weak–Moderate** |

### Opportunity B: Remote-caregiver proxy grocery coordination

| Section | Detail |
|---|---|
| **Problem** | Adult children manage groceries for a parent in another location: setting up orders, handling substitutions, confirming delivery and put-away. |
| **Target customer** | Adult children (30s–60s) of parents who can't or won't shop, not yet in formal care. |
| **Current workflow** | Use the parent's account or their own, phone calls, grocer instruction fields, recurring orders. |
| **Evidence of pain** | Mumsnet carers threads show improvisation [Observed]; the solutions people share appear to work. |
| **Existing solutions** | Grocer features, Instacart, GoGoGrandparent. |
| **Market gap** | Unclear. Possibly a human-assisted "shopping proxy" service. **[Speculation]** |
| **Proposed opportunity** | Concierge service first. Retailer integrations are the blocker. |
| **Why now?** | Aging population; online grocery normalization. General trend, not specific evidence. |
| **Business model** | Monthly subscription paid by caregiver. |
| **Commercial evidence** | GoGoGrandparent shows a paid market for phone-based ordering. |
| **Acquisition** | Caregiver forums, Facebook groups, employer benefits. |
| **Risks** | Labor-heavy service; low margin; retailer API access; liability; adequate existing workarounds. |
| **Opportunity size** | Unverified. |
| **Evidence confidence** | **Weak** |

### Opportunity C (rejected on review): Cross-retailer substitution-preference profile
Retailers control checkout and have no consumer-facing API for third-party rules; the proven buyer of the fix is the retailer (Baymard). Not realistic for a small team.

---

## 12. Scoring and Comparison (1–10)

Scores are judgment calls, not measurements.

| Dimension | A: Allergy vetting | B: Caregiver proxy | C: Substitution profile | Shared-list app (rejected) |
|---|---|---|---|---|
| Pain intensity | 7 | 5 | 4 | 3 |
| Frequency | 8 | 6 | 6 | 9 |
| Evidence of demand | 5 | 3 | 3 | 5 |
| Existing willingness to spend | 5 | 4 | 2 | 2 |
| Competitive gap | 4 | 3 | 2 | 1 |
| Customer accessibility | 6 | 5 | 4 | 3 |
| Revenue potential | 4 | 4 | 2 | 2 |
| Ease of reaching customers | 6 | 5 | 3 | 3 |
| Small-business feasibility | 3 | 4 | 2 | 6 |
| Long-term sustainability | 4 | 4 | 2 | 2 |

**Trade-offs:** A has the best pain and some spend evidence but heavy data and liability burdens. B has an attractive payer but thin evidence and adequate workarounds. C and the list app fail on gap and price.

**Classification:**
- *Reject:* shared list apps, voice lists, substitution profile, SNAP aid, gig tooling, stock accuracy.
- *Too crowded:* lists, allergen scanners (generally).
- *Interesting but commercially weak:* ADHD shopping, bulk splitting, ingredient finding.
- *Promising but needs evidence:* A, B.

---

## 13. Strongest Opportunity and Why It Might Still Fail

**No opportunity genuinely stands out.** If forced to rank, **A** edges **B** on pain and existing spend.

**A fails if:** parents are satisfied with existing apps plus manufacturer calls; trusted data costs more than subscriptions can fund; a single labeling error creates liability; Fig or similar adds the feature.

**B fails if:** grocer features and family workarounds are enough; the service is labor-intensive with low margins; people won't hand over parent accounts.

---

## 14. Customer-Validation Plan

### Hypotheses
- **A:** Parents of multi-allergy children regularly lack a trusted source for cross-contact risk and would pay for one.
- **B:** Adult children spend several hours a month on a parent's groceries, find current options inadequate, and would pay for coordination.

### Potential customers and where to reach them
- A: parent groups for specific allergies, allergist-office newsletters, allergy advocacy forums.
- B: caregiver forums (AgingCare, AARP community), local Facebook caregiver groups, employer caregiver-benefit programs.

### Interview strategy
10–12 interviews per hypothesis, 30 minutes, recruited from the communities above. Ask for the most recent concrete episode. Do not pitch.

### Interview questions (non-leading)
1. Walk me through the last time you did a full grocery shop for (your child / your parent).
2. When was the last time you weren't sure whether a product was OK? What did you do?
3. What have you tried to make this easier? What happened?
4. How much time does it take per week or month?
5. Have you paid for any app, service or help with this? What and how much?
6. What happened the last time something went wrong (reaction, wrong item, missed delivery)?
7. Who else is involved, and who decides what to use?

### Demand tests (no product built)
- **A:** Landing page offering "ask us to vet a product for your allergen set" via form; manually research 5–10 products for free and see if people return and pay.
- **B:** Concierge pilot: manage one parent's weekly order for a small fee for four weeks.

### Success criteria
- ≥6 of 10 interviewees describe a recent, costly incident or recurring hours-per-month burden.
- ≥3 of 10 have paid for something related or accept a paid pilot at ≥$20/month (A) or ≥$30/month (B).
- Concierge participants renew after the trial.

### Kill criteria
- Fewer than 3 of 10 describe sustained pain.
- Nobody has spent money or will commit to a paid trial.
- Existing tools are described as "good enough" by most.
- For A: data-sourcing cost per product clearly exceeds plausible revenue.

### First validation experiment
**Run 10 interviews with parents of multi-allergy children** (Opportunity A), plus a free manual vetting test. It is the cheapest test and the more consequential pain. Only run B if A is killed and you still want to explore this subcategory.

---

## 15. Evidence-Confidence Summary

| Item | Confidence | Why |
|---|---|---|
| Lists are saturated, low-price | **Strong** | Pricing and market evidence observed |
| Substitution friction is real but platform-owned | **Strong** (pain) / **Strong** (platform ownership) | Baymard primary |
| SNAP aid is covered by Propel | **Strong** | App store and company pages; user numbers are company claims |
| Allergy vetting gap | **Weak–Moderate** | Competitor critiques, no direct parent testimony |
| Caregiver proxy gap | **Weak** | Forum threads only |
| Agentic-checkout second-order problem | **Weak (speculative)** | No demand evidence |

---

## 16. Source Appendix

All URLs were returned by my searches or fetches in this run. Reddit threads cited by press were not browsed directly.

**Platform list reliability**
- Android Authority, Google Home / Keep list bug (Aug 25, 2026): https://www.androidauthority.com/google-home-keep-lists-bug-3702731/
- Android Authority, fix reported (Aug 28, 2026): https://www.androidauthority.com/google-home-keep-lists-glitch-3704554/
- 9to5Google (Aug 25, 2026): https://9to5google.com/2026/08/25/google-home-keep-integration-broken-due-to-bug/

**Online grocery / substitutions**
- Baymard, substitution preferences (Jan 18, 2022): https://baymard.com/research-articles/grocery-substitutions
- Baymard, launch takeaways (Jan 11, 2022): https://baymard.com/blog/grocery-site-ux-launch
- Baymard, 2026 study overview: https://baymard.com/research-articles/online-grocery-ecommerce-ux-2026

**SNAP / EBT**
- Propel App Store listing: https://apps.apple.com/us/app/propel-ebt-snap-wic-more/id1112719759
- Propel partner page (company claim of 5M+ monthly users): https://partner.propel.app/our-users/
- Propel, Iowa restrictions page (court-ordered pause note): https://www.propel.app/snap/iowa-snap-junk-food-ban-new-rules
- Fox13, Florida SNAP ruling coverage (June 2026): https://www.fox13news.com/news/florida-states-judge-snap-restrictions-buying-sugary-drinks-candy

**Lists market**
- AnyList help / pricing: https://help.anylist.com/articles/purchase-subscription
- AnyList App Store: https://apps.apple.com/app/anylist/id522167641

**Caregivers**
- Mumsnet carers thread: https://www.mumsnet.com/talk/carers/4882001-online-shopping-for-elderly-parent
- GoGoGrandparent groceries: https://gogograndparent.com/services/groceries-for-seniors
- Instacart, grocery delivery for seniors: https://instacart.com/company/ideas/grocery-delivery-for-seniors
- ShieldCart pilot release: https://www.ageinplacetech.com/pressrelease/caregiver-built-shieldcart-opens-free-pilot-help-families-manage-dementia-related

**Clinical-diet apps**
- KidneyDiet App Store listing: https://apps.apple.com/us/app/kidneydiet/id373471282

**Accessibility**
- Be My Eyes and Tesco: https://www.bemyeyes.com/?p=21193654
- Hadley, AI shopping tips: https://hadleyhelps.org/blog/shop-smarter-ai-real-tips-people-vision-loss

**Not independently re-verified in the final pass (treat with care):** Fig revenue estimate (third-party analytics site); SnackSafely 2023 accuracy commentary; Instacart-in-ChatGPT launch date (Dec 2025, confirmed earlier in the run from Instacart-related coverage); The Verge list-app article.

---

## 17. Out-of-Scope Discoveries (not investigated)

- **Roommate cost splitting** (Splitwise paywall backlash): Household operations / Personal finance.
- **Dementia-related general online-shopping oversight** (ShieldCart, mostly non-grocery): Family/caregiving or fraud-prevention category.
- **Small independent grocers building online ordering:** Retail / E-commerce.
- **Dynamic or experimental pricing on delivery platforms:** Grocery prices.
- **Pantry inventory / repeat-purchase reminders:** Food waste.
- **Condition-specific nutrient tracking and scoring:** Nutrition organisation.
- **Blind/low-vision in-store assistance:** Accessibility & assistive technology.
- **Savings from splitting bulk purchases:** Grocery prices.

---

## 18. Research Log: Incomplete Items

- Direct browsing of Reddit/HN threads was limited; first-person evidence is thin, especially for A and B.
- No G2/Capterra/Trustpilot/job-listing/freelance-marketplace mining.
- No primary interviews (by design: this run ends at validation preparation).
- Revenue/usage figures for Fig and Propel come from third parties or company claims.
