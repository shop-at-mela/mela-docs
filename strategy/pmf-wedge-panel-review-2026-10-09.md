# PMF Wedge Panel Review (2026-10-09)

## Document Information
- **Review run**: 2026-10-09 (simulated 6-expert panel, run twice; this records the second run)
- **Documented**: 2026-11-27
- **Evidence base**: `UXR/feedback-log.md` F-001 → F-057. **F-058 → F-063 (2026-10-12 → 10-14) were logged after this review and are not reflected here.**
- **Other inputs**: `UXR/buyer-personas.md` (as hypotheses), `product/PRD_TRACKER.md` (context only, not the option set), `strategy/competitive-analysis.md`, `product/prds/international-shipping-transparency-prd.md`
- **Stage framing**: Mela is at -1 → 0. The only question: is there a buyer with a repeatable reason to buy, and what is the smallest wedge that proves it?

> **Timing caveat (2026-11-27).** The experiment below was designed for the Diwali window (Oct 12–25; Diwali was Nov 8). That window has passed. Whether any DO NOW item was executed is not recorded here. Before acting on this doc, check status and re-time the experiment to the next occasion window (e.g. wedding season, Lohri/Sankranti in January, Holi in March).

---

## 1. Decisions

### DO NOW (≤3; at least one must be NEW, not in any PRD)

1. **NEW — Two-arm occasion edit with brand-exclusive codes.**
   - Two edits of ~20 products each. **Arm A:** gifts by recipient. **Arm B:** festive for you and your little one (self + kids).
   - Ask 4–6 brands in the edits for a Mela-only code (e.g. 10% off or free shipping). Codes do two jobs: price relief (F-045 names "discounts" as a return trigger), and **purchase attribution** — purchases happen on vendor sites, so today a purchase can never be observed, but brands can report code redemptions.
   - Legal check first: a discount code earns Mela nothing, so it should sit inside the no-affiliate-income constraint (`storefront-validation-readiness-prd.md`). Confirm that reading before asking brands.
   - **Prerequisite (EXISTING, `utm-attribution-restoration-prd.md`):** stop stripping UTMs before GTM, and confirm `brand_clickout` fires end to end. GA4 logged 0 clickouts Sep 5 – Oct 2; unknown whether that is real or a tracking gap.
   - Rests on: F-011, F-031, F-041, F-044, F-045, F-046, F-047; the five unconverted "realistically buy" answers (F-015, F-029, F-037, F-043, F-046).
2. **NEW — Price audit of the ~20 edit items.**
   - For each item compare Mela's price with the brand's India price, the brand's own US/international price, the nearest Amazon/Etsy equivalent, and shipping + duty on top.
   - Why: Mela's USD price is a straight FX conversion, so F-044 ("more expensive than the original site") shouldn't be possible. Suggests stale scraped prices or brands pricing US shoppers differently (unverified).
   - Settles whether the price objection is a fixable data bug or structural, and gives the first real test of Neha's 30–50% markup ceiling, which the log can't answer.
   - Rests on: F-013, F-030, F-037, F-044, F-046, F-050.
3. **EXISTING (`international-shipping-transparency-prd.md`, P0 only) — remove the seven false shipping/duty claims.**
   - Cold visitors from item 1 would land on a FAQ promising "no surprises at your door," which is false for DDU brands. Claim removal only, not the P1 build.
   - Rests on: F-013, F-022, F-030, F-036.

**Five-minute items (NEW):**
- Message the five people who said "I'd realistically buy it" (F-015, F-029, F-037, F-043, F-046) and ask whether they bought.
- Add a **"Recruited via"** column to `UXR/feedback-log.md`. Without it, warm vs cold weighting can't be done. (Kirat F-051–F-054 and Ruchir F-048–F-050 were described as "cold" in the log; the log only shows they were first-time visitors, not how they were recruited.)

### DEFER
- Shipping PRD P1 merge, after the copy comprehension test (F-013, F-022).
- Visual point-of-view and density pass, until a wedge is chosen (F-048, F-051, F-052, F-055, F-057).
- Mobile fixes beyond the edit pages: size visibility (F-043), back-nav scroll restore (F-038), carousel affordances (F-039).
- Catalog breadth outside the wedge (F-014, F-019).
- Intercultural-family persona (F-042).
- Monetization design, until there is demand to price (see §3.6).

### IGNORE for now (incl. planned work the evidence doesn't support)
- SEO/AEO (tracked as P0), AI-ready discovery, brand storefront JSON-LD, FAQPage/answer-engine half of the shipping PRD — optimizing traffic that doesn't exist yet.
- `isBestseller` tagger (tracker build-order item 5): F-010 says bestseller labels on a thin catalog read as untrustworthy.
- WhyIndia section: the tracker justifies it by Sarah and Arun conversion value; neither persona has support in the log.
- Newsletter/Beehiiv; dashboards beyond clickout.
- Instagram-only discovery (F-005), nav redundancy (F-017), cart density (F-023).

---

## 2. Experiment

**Riskiest assumption:** a stranger outside the founder's network will buy from a curated Mela page.

- **Setup:** the two arms from DO NOW 1, with the 2-line title clamp (F-056), sizes visible before redirect (F-043), and no blocking popup on first load (F-018 — unverified whether it still blocks).
- **Traffic:** each arm shared in 3–4 Indian-parent WhatsApp/Facebook groups where the founder knows no one, plus one small Instagram boost. Separate UTMs and separate codes per arm.
- **Duration:** 2 weeks, inside an occasion's buying window (allow 1–2 weeks shipping from India).

| Outcome | Condition (proposed — fix before launch, don't move after) |
|---|---|
| Volume floor | ≥150 visitors per arm, or the result is inconclusive |
| Pass | ≥6% clickout **and** ≥3 code redemptions reported by brands, in either arm |
| Fail | <2% clickout in both arms, or 0 redemptions → rethink the bet, not the UI |
| Wedge | Arm with ≥2× the other's redemptions wins; if too few to compare, use clickouts |

### Questions for the next five cold respondents
1. "Tell me about the last Indian-made thing you bought. Where, for whom, what did it cost?"
2. "Walk me through your last Diwali, wedding or baby-shower gift. How did you find it?"
3. After they pick an item: "Go to the brand checkout and read me the total. Would you pay it right now?"

Recruit people with a live need (shopping for an occasion this month), not general browsers — four respondents said "I wasn't looking to buy today" (F-037, F-046, F-050, F-053).

---

## 3. Panel findings (condensed)

**Agreement:** diaspora respondents read the curation as real (F-008, F-012, F-028, F-043, F-049); price is the most repeated blocker (F-013, F-022, F-030, F-037, F-044, F-046, F-050); nobody has watched a stranger buy.

**The one real disagreement — gifting vs self and kids.** Gifting is the most-stated need (F-009, F-011, F-025, F-031, F-032) and the only moment the premium is accepted (F-041). But all five "realistic buy" picks were for the respondent or their own child, never a gift (F-015 kurti, F-029 and F-046 juttis, F-037 dress, F-043 boy briefs). Stated behavior points to gifting; revealed choices point to self and kids. The two-arm experiment settles it.

### 3.1 Marketplace cold-start operator
- Catalog too broad for an atomic network: ~16 respondents across four categories, none dense enough to return to.
- Occasion is when people arrive: festival-cadence visits (F-027, F-046, F-048), occasion return triggers (F-033, F-045, F-047), gift-finding failures (F-009, F-011, F-025).
- Kids is the moat (Society of Cloth has none); toddler parents keep appearing (F-042, F-043–F-050).
- Narrow supply, not just the page: recruit 3–5 brands for gifting depth, e.g. hampers (F-031); offer the code as a co-marketing slot.

### 3.2 Customer-discovery coach (Mom Test)
- Most positive signal is family politeness: F-012, F-027, F-035, F-055, F-057 are warm. "Would you realistically buy?" is hypothetical.
- Real signal: specific repeated objections (F-044, F-046, F-050), unprompted differentiation reads (F-008, F-049), and "not looking to buy today" ×4 — the survey reaches browsers, not buyers.
- **Stop signal:** cold visitors with a live occasion still don't click out.

### 3.3 Cross-border e-commerce / landed-cost operator
- Mela can't set prices (no inventory, no affiliate income, FX-converted USD price).
- Moves: audit first (F-044 may be a data bug); negotiate brand-funded codes or free-shipping thresholds; concentrate on price-tolerant moments — gifts and needs (F-041). Casual self-purchase loses to India trips (F-037) and marketplaces (F-046).
- Honest total cost will make price look worse before better; do shipping P0 anyway.

### 3.4 Brand designer (South Asian retail)
- Two problems: density ("busy" F-051, F-055; 4-line titles F-056) and no point of view ("template" F-057, "an Amazon" F-052, "old website" F-048, echoing F-002/F-003).
- The split is by eye, not usability: warm diaspora respondents call it "clean" (F-032) and "user friendly" (F-012).
- A point of view comes from a decision: make each experiment arm an editorial edit (photography, one-line reason per item, 2-line titles; Society of Cloth as benchmark). If it converts, that look becomes the site's. Don't redesign the homepage first.

### 3.5 Mobile commerce UX lead
Every respondent with a recorded device used a phone. On the edit pages only: 2-line title clamp (F-055, F-056); sizes visible before redirect (F-029, F-043, F-046 — avoids repeating F-020's after-redirect failure); no blocking popup (F-018).

### 3.6 Skeptical early-stage investor
- Would pass today: no demand outside the network, no observed purchases, near-zero site activity, a roadmap aimed at SEO and answer engines.
- Biggest non-product issue: **no way to make money.** A no-affiliate directory under a personal name doesn't pay even if it works. **Founder decision (not now):** form an entity and allow commission, or charge brands for featured placement. Brand code redemption data is the first monetization evidence.
- Metric that changes the verdict: code redemptions by strangers.

---

## 4. Persona check

| Persona | Verdict | Evidence |
|---|---|---|
| Sarah | **Park.** No match in the log | None |
| Priya | **Revise.** Intercultural households are real, but the buyer can be either partner; the most negative respondent (Kirat) shares this household shape | F-042, F-043, F-051–F-054 |
| Neha | **Keep.** Best supported. Her "inspiration mode on Mela" is contradicted: inspiration browsers didn't buy | F-013, F-030, F-044, F-046; F-037, F-050, F-053 |
| Arun | **Untested.** One 2nd-gen respondent, occasion-led | F-027–F-034 |
| New: occasion gifter, not necessarily a parent | **Add as hypothesis** | F-009, F-011, F-016, F-025 |

---

## 5. Unverified at time of review
- Whether brands will issue codes and report redemptions.
- The legal reading that discount codes don't count as affiliate income.
- The stale-price explanation for F-044.
- Whether the feedback popup still blocks interaction on the live site (F-018).
- Whether 0 `brand_clickout` events is real or a tracking gap.
- Experiment thresholds are proposals, not benchmarks.

---

## 6. Panel prompt (to re-run)

Re-run after new feedback lands; update the date and evidence range in the doc header.

```
You are convening a review panel for Mela, a curated marketplace of Indian brands
for US shoppers. Mela is at the -1 → 0 stage: no product-market fit yet, small
catalog, checkout redirects to vendor sites. The goal is a sustainable marketplace,
but right now the only question that matters is: is there a buyer with a repeatable
reason to buy, and what is the smallest wedge that proves it?

## Input
1. Mela/mela-docs/UXR/feedback-log.md — primary evidence. Read in full. Weight by
   source: warm vs cold, in-segment (diaspora) vs not.
2. Mela/mela-docs/UXR/buyer-personas.md — HYPOTHESES, not findings (see its
   "Known Gaps" section). Test each persona against the log: which ones does real
   feedback support, contradict, or not cover? Don't map respondents into
   personas to explain them.
3. Mela/mela-docs/product/PRD_TRACKER.md — context only, NOT the option set.
   Use it to (a) avoid re-proposing work that's already built, and (b) flag
   planned work the evidence doesn't support. Your recommendations should come
   from the evidence first; most of the best ones at this stage may not be in
   any PRD — new experiments, research, sourcing, partnerships, pricing or
   distribution moves, things to stop doing. For each DO NOW item, label it
   NEW or EXISTING (PRD name).
4. Mela/mela-docs/strategy/competitive-analysis.md — positioning context.
5. (Pricing expert only) Mela/mela-docs/product/prds/international-shipping-transparency-prd.md
6. The most recent Mela/mela-docs/strategy/pmf-wedge-panel-review-*.md — what
   was decided last time. Say what changed and whether the last experiment ran.

Evidence order when sources conflict: feedback log > PRDs > personas.

## Panel
Answer as each expert in turn, in their own voice, max ~200 words each:
1. Marketplace cold-start operator — is the catalog too broad to form an atomic
   network? Which wedge (gifting, toddler/kids, festival occasions, intercultural
   families, other) has the strongest evidence?
2. Customer-discovery coach (Mom Test lens) — how much of the positive signal is
   warm-sample politeness? What's real? What result would mean "stop"?
3. Cross-border e-commerce / landed-cost operator — price came up repeatedly vs
   India, vendor-direct, Amazon and Etsy. Fixable, or must Mela win on something
   price can't touch?
4. Brand designer with South Asian retail sensibility — "busy," "template,"
   "feels like an Amazon": density fix or missing point of view? Fix now or after
   the wedge is chosen?
5. Mobile commerce UX lead — the 3 mobile fixes worth making before recruiting
   more users, and why those.
6. Skeptical early-stage investor — what in this data would make you pass?
   What single metric would change your mind? What non-product move (sourcing,
   pricing, channel, monetization) matters most?

Each expert must cite feedback IDs (F-0XX) for every claim, and must say what
they would IGNORE for now.

## Then, as moderator
- Where the panel agrees, and the one real disagreement (don't paper over it).
- A ranked list: DO NOW (≤3, not limited to product or engineering work) /
  DEFER / IGNORE — each with the F-IDs it rests on.
- One 2-week experiment that tests the riskiest assumption, with a pass/fail
  threshold set before running it.
- The 3 questions to ask the next 5 cold respondents.
- Persona verdict: keep / revise / retire / add, for each persona, with F-IDs.

## Rules
- Stage discipline: reject anything that's scale-stage polish (SEO, analytics
  depth, design systems) unless it directly unblocks proving demand.
- Don't invent data. If the log can't answer something, say so and name the
  respondent type needed.
- At least one DO NOW item must be NEW (not in any PRD). If the panel can't
  find one, say why.
- Lead the output with the moderator's DO NOW list, then the expert detail.
```
