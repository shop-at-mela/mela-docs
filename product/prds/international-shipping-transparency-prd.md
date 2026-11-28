# International Shipping Transparency PRD

## Document Information
- **Created**: 2026-10-06
- **Status**: 📋 Draft, reviewed 2026-10-06 by /dev-lead, /ux-design, /uxr, and the `/ux-design panel` P1 gate (all folded in; see §11)
- **Owner**: Product Team
- **Source**: UXR F-013, F-015, F-022, F-030, F-036 (`UXR/feedback-log.md`); per-brand US shipping audit in `shopify_brands.py` (Mela-scrapper-integrations `6fcec40`, checked 2026-10-04); code read of web-client on 2026-10-06
- **Related Docs**:
  - `product/TODO.md` (F-013 tariff transparency item; 2026-10-04 `us_*` wiring item; 2026-10-06 Isharya critical fix; 2026-09-25 quarterly review trigger)
  - `product/prds/trust-conversion-signals-prd.md` (§3.3a static "Ships to US" line: **superseded by this PRD**, see P0.7)
  - `product/prds/storefront-validation-readiness-prd.md` (no-affiliate legal constraint; brand template v2; P1.1b data contract this PRD extends)
  - `product/prds/homepage-faq-geo-signals-prd.md`, `product/prds/seo-aeo-category-brand-pages-prd.md` (visible-FAQ + JSON-LD + last-reviewed conventions reused here)
  - `product/prds/dev-to-production-migration-prd.md` (prod seeding steps added, see Rollout)
  - `technical/analytics/crossshop-tracking.md`, `technical/analytics/analytics-fixes-handoff-2026-10-04.md` (event schema, current volume)

> **Verification legend.** "Verified in code" means read in the repo on 2026-10-06. "Unverified" means not checked in code, data, or a browser. No claim in this PRD was checked in a live browser unless it says so.

---

## Executive Summary

**Feature**: Show each brand's own US shipping cost and duty terms on product pages, the pre-redirect trust sheet, and brand pages; remove the shipping and duty claims that are false today; publish the same facts as quotable, dated brand-page copy and matching structured data.

**Target URL / Entry Points**: `/l/:slug/:id` (OrderPanel, ListingTrustChips, RedirectTrustSheet), `/saved` (RedirectTrustSheet), `/brands/:brandSlug` (hero meta line + new "Shipping to the US" section), `/` (FAQ, vetting strip, meta description).

**Target Users**: Neha (needs total-cost clarity before she commits) and Sarah (distrusts international shipping). Priya and Arun benefit from the same facts but did not drive the requirements.

**Business Objective**: Total-cost and duty uncertainty is the most repeated downstream blocker in UXR (F-013, F-022, F-030). Answer it with each brand's real policy, and stop Mela making claims that are false today: the "no surprises at your door" FAQ is false for the 8 live DDU brands, "ships to all 50 states" is false for Pluchi and Isharya, and "price includes shipping & import costs" is false for all 19, since the USD price is a straight currency conversion.

**Primary Success Metrics** (detail in §7):
- Next feedback round: zero respondents who reach a product page say they could not tell the shipping cost or whether duties are included.
- Copy comprehension test: at least 4 of 5 participants correctly answer "Will you pay anything when this arrives?" for each duty state.
- RedirectTrustSheet "helpful" share, split by DDP vs DDU brand: directional only (volume is near zero today, see §7).

**Guardrail**: clickout rate on DDU brands does not drop more than 20% relative to its pre-launch baseline, evaluated only once the volume floor in §7 is met.

> **Legal constraint (roadmap §P0-A, restated in `storefront-validation-readiness-prd.md`)**: Mela is a curated directory under a personal name with **no affiliate income**. Every string and every structured-data field in this PRD must describe the **brand's** policy. Nothing may imply that Mela sells, ships, collects duties, or sets prices.

---

## Build Status Summary *(updated 2026-10-20)*

| Item | Priority | Status | Notes |
|------|----------|--------|-------|
| Per-brand `us_*` data for 25 brands | P0 input | ✅ Exported and seeded to dev (2026-10-06) | `shopify_brands.py` `6fcec40`: 6 DDP, 12 DDU, 7 unknown (verified by loading the module 2026-10-06). Exported as `usShipping` with the six P1.1 fields; Isharya not seeded (see the critical Isharya item in `product/TODO.md`). |
| Isharya repoint to isharya.co | Prerequisite | ✅ Done (verified 2026-10-09) | Sharetribe API read of all 567 Isharya listings: 532 published on isharya.co, 35 closed (handle not on isharya.co), 0 published on www.isharya.com. The prod CSV still has .com rows for products that never became listings; judge by the API, not the CSV. `brandUsShipping` for Isharya seeded to dev (the live site) 2026-10-09: duties paid on delivery, cost calculated at checkout, free over $250. Checkout is the source of truth: the policy page says $20 below $250 and checkout charged $25 on one $100 cart, so no fee is shown. Show $25 only if a second cart test (one cheap item, one near $250) also charges $25 |
| P0.1 to P0.7 false-claim removal | P0 | ✅ Live | web-client `1459820ab` (P0) and `0f90b0889` (remaining blanket claims) on origin/main. Hosted JSON-LD description "An online marketplace." removed in Console and verified live 2026-10-19 (§12 Q4). Homepage card and shipping claims fixed in `2339fab21` (§12 Q5), committed 2026-10-20, not yet deployed |
| P0.8 Pluchi | P0 | 🟡 In progress: removed from `configBrands.js` (web-client `a32b50e41`, main, 2026-10-24); listings not closed yet | Before 2026-10-24, `/brands/pluchi` returned 200 with the fallback "Pluchi doesn't ship to the US yet." Since web-client `8b709f839` (2026-10-13) it carries `noindex, follow` and is out of the sitemap (verified live 2026-10-20). The 404 depends on fixing `ProfilePage.duck.js:273`, which calls an undefined `showUserError` (§12 Q2, Q3) |
| P0.9 exporter + seeder (existing fields) | P0 | ✅ Merged, seeded to dev | `feat/brand-us-shipping-export` (Mela-scrapper-integrations) and `feat/seed-brand-us-shipping` (product-listing-integration) are merged to main. Seeded to dev (the live site): 19 brands, plus Isharya on 2026-10-09. Contract uses `feeUsd`/`feeApprox`/`freeOverUsd`/`freeOverApprox` (not P1.1's `fee`/`feeCurrency`). Thresholds export only when their source currency is known. The web-client reader `src/util/brandShipping.js` uses the same keys and method values (checked 2026-10-09). Not seeded to production (§12 Q13) |
| P1 data additions (fee, currency, checked date, ships from) | P1 dependency | 🟡 Partial | Fields added in `d7f047a`. Filled for the brands outside the re-check list; the 10 re-check brands are mostly None, so most have no `checkedAt` and would fail closed (P1.10). Fee and threshold currency now set for Nicobar, ChooseKind and Isharya from policy text pasted 2026-10-06. Still open: Banjaaran `us_duties_collected`, Kaunteya threshold currency, Isharya $20 policy vs $25 cart test. See §12 Q7 and Q8. |
| Brand outreach (7 unknown duty terms) | Post-launch | ❌ Not started | Drafts only, never sent (§12 Q11) |
| Copy comprehension test (5 people) | Post-launch check | ❌ Not started | Run on the live pages (§12 Q12). 3 recruits named in UXR; 2 more needed |
| Mockup (mobile first) + `/ux-design panel` | P1 gate | ✅ Panel run 2026-10-06; both device checks passed 2026-10-09 | `nimbalyst-local/mockups/international-shipping-transparency-mobile.mockup.html`. Owner phone checks: Fizzy Goblet duty sentence visible on first load at 375 × 667; trust sheet Continue visible with the keyboard open. Desktop 1440px and loading states not drawn |
| P1 per-brand display, brand page section, analytics, SEO fixes | P1 | ✅ Merged and live | web-client `79b74ee0c` (Stage 3), `fc2f5de1e` (copy), `b63597074` (possessives) on origin/main; live check 2026-10-09 (Isharya brand page shows its US shipping section). ACs still open: GTM/GA4 `duties_type` (§12 Q6) and the copy test (§12 Q12) |
| P2 `offers.shippingDetails` | P2 | ⛔ Won't do (v1) | 2026-11-28: Mela pages link out, so they aren't eligible for merchant listings (P2.1) |

---

## 1. Problem Statement

### Current State

**Shoppers ask about total cost and Mela either says nothing or says something false.**

Three of the UXR respondents raised shipping or duties without being asked:
- **F-013** (1st-gen, 20+ years in the US): "Your prices are good but wanna know if tariff [is] included." She had paid tariff on an order from another site ("the loom site"); she did not say whether it was charged at checkout or at the door. In the same session she found a House of Chikankari kurti she would "realistically buy" (F-015). House of Chikankari is DDU: its own US rate is named "Standard Shipping (Duties Excluded)", so the courier collects duties at her door.
- **F-022**: "If it's going to be exorbitant that would deter me from buying the item." She never reached a brand checkout, so she never saw a shipping cost.
- **F-030**: "Pricing compared to cost to purchase in India, duty?"

With the US $800 de minimis exemption suspended, DDU means duties are due on small orders too, so "it's under $800" no longer protects a shopper. (Customer copy does not state this or a date, see §11, 2026-10-08.)

**What Mela tells shoppers today (verified in code 2026-10-06):**

| # | Where | Current copy | Why it's wrong |
|---|-------|--------------|----------------|
| 1 | `OrderPanel.priceConvertedDisclaimer` (en.json:891), desktop OrderPanel only | "Estimated from Indian retail price · US brand price includes shipping & import costs" | False for the DDU brands (8 live, 12 of 25 total), and the USD figure is a straight FX conversion with no shipping or duty added (TODO 2026-08-06 entry). Also uses "Indian" on the user layer |
| 2 | `RedirectTrustSheet.trustShipping` (en.json:1872), every brand | "Ships to the US · US cards accepted" | Pluchi ships nowhere outside India. Isharya's linked store (isharya.com) returns no US rates |
| 3 | `VettingStrip.shipping` (en.json:636), homepage | "Ship to all 50 states" | False while Pluchi and Isharya are live |
| 4 | `BrandStorefront.metaShipping` (en.json:1048), **every brand page hero**. Not in the brief | "Ships to all 50 US states" | Same; shown on Pluchi's own page |
| 5 | Homepage FAQ Q1 (`MelaHomePage.js:38`, visible + FAQPage JSON-LD). Not in the brief | "Every brand featured on Mela ships directly to US addresses, to all 50 states." | Same. "Directly" is also wrong for Daughters of India (US warehouse) |
| 6 | Homepage FAQ Q3 (`MelaHomePage.js:48`, visible + JSON-LD). Not in the brief | "Each brand's own checkout will calculate and display any applicable duties or import taxes before you pay, so there are no surprises at your door." | **The most harmful claim on the site.** For the DDU brands (8 live, 12 of 25 total), duties are not shown at checkout; the courier collects them at the door. This is the kind of surprise F-013 is wary of |
| 7 | Homepage meta description (`MelaHomePage.js:65`). Not in the brief | "...Ships to all 50 states." | Same as #3, in search results |

Related, lower severity (handled in P0.6 and P1.9):
- Hero copy "shipped to your door worldwide" and "shipped worldwide" (`SectionMelaHero.heroSubheadline`, `breadthCount`, en.json:650/654) reads as Mela shipping, and "worldwide" is unverified for every brand.
- Homepage FAQ Q4 says "Mela vets all partners for fair return terms." Per the brief, Nicobar, Polite Society, Needledust and Saphed don't accept returns from abroad (**unverified**: this is not in `shopify_brands.py` notes).
- Product JSON-LD names Mela as `offers.seller` (`ListingPageCarousel.js:413`), which asserts Mela sells the product.
- The unused `coverPhoto` listing layout (`ListingPageCoverPhoto.js:453`) emits a blanket US `shippingDetails` for every brand. `configLayout.js` selects `carousel`; whether the hosted layout config overrides that is **unverified**.

**Where the price context actually renders (verified in code, not in a browser):** below 1024px the OrderPanel's full price block (USD, INR line, disclaimer) sits inside `ModalInMobile`, which stays closed for brand listings because their CTA is Add to Cart, not the order modal. The mobile sticky bar shows only the USD price (`PriceMaybe` with `showCurrencyMismatch`). So on phones, shoppers see no INR line, no disclaimer, and no shipping information of any kind on the product page. Claim #1 only reaches desktop users. Any mobile shipping line in this PRD is a new in-page element, not an edit to an existing one.

*Correction (`/ux-design panel`, 2026-10-06):* phones do already see an INR figure before the product page. Brand and search grid cards show "~₹3,600" under the USD price (`ListingCard` `showInrPrice` defaults to true; homepage modules pass false). Verified in code, not in a browser. The INR line is new on the mobile **product page** only.

**The trust sheet reaches few shoppers (verified in code + analytics docs):** `RedirectTrustSheet` opens only on the first outbound click per session (`shouldShowRedirectTrust`). In-stock product pages no longer link out (Add to Cart saves instead, since 2026-08-12), so the sheet appears on `/saved` "Shop on" clicks and out-of-stock product pages only. GA4 had 0 `brand_clickout` events from Sep 5 to Oct 2 and 3 `saved_listing_toggle` events in 28 days (`analytics-fixes-handoff-2026-10-04.md`). **The product page is the surface that has to carry the shipping and duty facts.** The trust sheet is a second chance, not the main one.

### User Pain Points (persona lens)
- **Neha**: her stated trust need is "What's the total cost including shipping?" and she rejects "vague shipping estimates" (`buyer-personas.md`). Today she gets no number on mobile and a false "includes shipping & import costs" on desktop.
- **Sarah**: "International shipping usually means long waits and high $." The persona doc's Known Gaps notes her distrust of international shipping is never answered with a trust signal. A blanket "Ships to all 50 states" that turns out false for a brand she clicks confirms the distrust.
- **Talia (F-036, non-diaspora, no persona yet)**: assumes everything comes "straight from India to me." Three brands ship partly or wholly from US stock (Tarinika, Hemant & Nandita, Daughters of India).

### Business Impact of Inaction
- A shopper like F-013's respondent, buying the House of Chikankari kurti she picked, would get the duty bill at her door after Mela's FAQ (claim #6) promised no surprises. That is the trust failure the curation model cannot recover from, and she is the kind of shopper who shares in WhatsApp groups.
- Validation data stays contaminated: Pluchi clickouts can never convert, and Isharya clickouts land on a store that cannot sell to the US.
- Mela's structured data and FAQ state facts that are false, which is a search-quality risk as well as a trust one.

---

## 2. Goals & Non-Goals

### Goals
1. Remove every false or unverifiable shipping, duty, and seller claim listed in §1 (P0).
2. On every product page and brand page, state the brand's own US shipping cost and whether US import duties are included, using only structured data fields (P1).
3. Never imply Mela ships, collects duties, sells, or sets prices.
4. Give answer engines one quotable, dated, self-contained "Shipping to the US" passage per brand, with FAQPage JSON-LD that exactly matches the visible copy (P1).
5. Keep the data true over time: named owner, re-check cadence, and a fail-closed rule for stale data.

### Non-Goals
- **Closing the price gap vs buying in India (F-037, F-041).** This PRD does not address it. A shipping line does not close that gap and can widen it for Neha: "$34 shipping, duties extra" on top of a USD price she already compares to Myntra makes the gap larger and more visible. That is acceptable because hiding it is worse, but it means this PRD should not be expected to move price objections. Track them separately.
- Duty amount estimates (HS codes, rates, per-product duty).
- A landed-cost calculator.
- A "duties included" search filter or sort. (This is the only reason duty data would ever need copying onto listings; see §8.)
- Computing whether a specific item or cart ships free.
- International returns policy display (open question, §8).
- Changing which listings or prices Mela shows, other than the Pluchi delisting.

---

## 3. User Stories

| As a... | I want to... | So that... | Priority |
|---------|-------------|------------|----------|
| Any shopper | never be told something about shipping or duties that turns out false | I can trust the rest of what Mela says | P0 |
| Neha | see what the brand charges to ship to the US and whether duties are included, on the product page | I can work out the total before I leave Mela | P1 |
| F-013's shopper (Neha) | be told plainly when duties are paid at the door | I'm not surprised by a courier bill again | P1 |
| Sarah | see that the brand, not an unknown middleman, handles shipping, and when Mela last checked | I can judge whether to trust a cross-border order | P1 |
| Any shopper | see a free-shipping threshold as the brand states it | I can decide whether to add more from that brand | P1 |
| Shopper about to leave for the brand's store | see that brand's shipping and duty terms one more time | the brand's checkout matches what Mela said | P1 |
| Shopper asking an AI assistant "does House of Chikankari ship to the US?" | get Mela's dated answer quoted | I find Mela as the source | P1 |
| PM | split behavior by DDP vs DDU brands | I can see whether honest disclosure changes clickouts | P1 |

---

## 4. Feature Requirements

### Copy rules (apply to every phase)
- **Brand as subject.** "Nicobar includes duties in its US prices." "Suta ships to the US for $20." Never "we ship", "shipping is", or anything without the brand's name or "its/the brand's" nearby.
- **Name the brand once per block** (from the mockup, 2026-10-06). The first sentence carries the brand name; any second sentence in the same line or answer uses "It" or "Its" ("It adds US duties at checkout..."). This saves about 15 characters per state at 375px and keeps the brand as the subject. Exception: brand-page passages and FAQ answers stand alone when quoted, so they repeat the name where a sentence could be lifted out on its own.
- **No DDP/DDU terms shown to shoppers.** Explanations go in a tooltip (P1.4).
- **House rules** (`shopify_brands.py` docstring): no dash characters (no hyphen, en dash, or em dash in copy; use commas, colons, or separate sentences), US spelling, "hard to find" never "unavailable", and "Indian" stays off the user layer ("India price", not "Indian retail price").
- **Never parse `us_shipping_note`.** Every shopper-facing string is a template filled from structured fields only.
- **Unknown stays unknown.** A missing field produces the "unknown" copy, never a guess and never the old blanket claim.

### Must Have (P0): remove false claims *(target: ship first, mostly copy-only)*

P0 is copy plus the existing three `us_*` fields. It does not wait for the comprehension test, the mockup, or the P1 data additions, because every P0 string is either neutral or a deletion.

**P0.1: `OrderPanel.priceConvertedDisclaimer`**
- Replace with: **"Estimated from the India price. {brand} sets the final price at checkout."** (Passes `brand` as a value; the component already has `publicData.brand`.)
- Drops the false "includes shipping & import costs" and the user-layer "Indian".
- P1.2 later merges this into the single estimate line; P0 is the immediate text swap.

**P0.2: `RedirectTrustSheet.trustShipping`**
- Split into two list items driven by the brand's `publicData.brandUsShipping` (P0.9). Until P1 adds fee data, P0 shows method and duties only:
  - Shipping item: "{brand} ships to the US" (any method except `none`). If no data: **"{brand} sets shipping at its checkout"**.
  - Duties item: DDP "{brand} includes US import duties"; DDU "US import duties are paid on delivery"; unknown or no data "{brand} doesn't say if US duties are included".
- "US cards accepted" moves onto the checkout item: "Secure checkout on {brand}'s store · US cards accepted". (Card acceptance was not tested per brand; **unverified**. Keep the existing claim; do not extend it.)
- **Spike first (dev-lead):** no listing-page code reads `author.attributes.profile.publicData` today. Confirm on one dev listing that the included author carries `profile.publicData.brandUsShipping` before building anything on it.
- The sheet needs the brand's profile. On the listing page this is `ensuredAuthor` (already loaded via `include: ['author', ...]`, verified in `ListingPage.duck.js:70`). On `/saved`, `savedListings.duck.js:252` includes `author` (verified); confirm the author entity carries `profile.publicData` in that response (**unverified**, same SDK shape as the listing page, so expected).

**P0.3: `VettingStrip.shipping`**
- Remove the item now. Restore it as **"Every brand ships to the US"** only after Pluchi is delisted (P0.8) and Isharya is repointed. "All 50 states" is not restored: no brand was tested beyond a New York 10001 address.

**P0.4: `BrandStorefront.metaShipping`**
- Replace the hard-coded hero fact with the brand's own short fact (same data as P0.2): "Ships to the US" when method is known and not `none`; omit the item when there is no data. "Duties included" is appended for DDP brands only in P1.6.

**P0.5: Homepage FAQ (`FAQ_ITEMS` in `MelaHomePage.js`) and meta description**
- Q1 answer: "Every brand on Mela ships to US addresses from its own store. Shipping costs and delivery times are set by each brand; each brand page shows that brand's US shipping cost and whether its prices include import duties." (Ship this only after P0.8 and the Isharya fix; until then drop the first sentence.)
- Q3 answer: "It depends on the brand. Some brands include US import duties in their prices. For others, the courier collects duties before delivery. Each brand page and product page says which applies." (Replaces the false "no surprises at your door".)
- Meta description: drop "Ships to all 50 states."
- Bump `HOMEPAGE_LAST_UPDATED`. Remove dash characters from all four answers while editing (current Q1 and Q3 contain "7–10", "3–7", and "Possibly —").

**P0.6: Related claims**
- Hero `heroSubheadline` / `breadthCount`: replace "shipped to your door worldwide" / "shipped worldwide" with wording that names the brands as shippers (e.g. "...from brands that ship to the US"). Exact strings go through `/ux-design` with P0; they are positioning copy.
- Homepage FAQ Q4: replace "Mela vets all partners for fair return terms" with "Each brand sets its own return policy, including whether it accepts returns from the US. Check the brand's policy before you buy." (Does not depend on the unverified four-brand list; true either way.)

**P0.7: Supersede the static "Ships to US" line**
- `trust-conversion-signals-prd.md` §3.3a ("🇺🇸 Ships to the US · 💳 US cards · ✅ Sold by [Brand]", P0 ❌ not built) and the PRD_TRACKER "Now #1" recommendation to build it are **superseded**: a static line would recreate claim #2 on every product page. Update both docs to point here.

**P0.8: Pluchi (decision: delist)**
- Options considered:
  - *Hide the claim, keep listing*: every Pluchi clickout is still a guaranteed dead end, and it corrupts OCTR.
  - *Label it* ("Pluchi doesn't ship to the US yet"): honest but it turns Mela into a showcase of products a US shopper can't buy, the opposite of "brands that already export".
  - *Delist* ✅: close Pluchi's listings and remove it from the active brand set in `configBrands.js` (dev block) until its policy changes. Closing listings is reversible.
- Closing listings and removing Pluchi from `configBrands.js` still leaves `/u/:id` and possibly `/brands/pluchi` reachable with an empty grid. Return 404 for `/brands/pluchi` (consistent with the "404 for bad slugs" item in `seo-aeo-category-brand-pages-prd.md`) and noindex the `/u/:id` profile.
- Add to the `shopify_brands.py` ACTIVATION CHECKLIST: **`us_shipping` must not be `"none"`**. This makes the vetting claim structurally true for future brands.
- Code fallback (defense in depth): if a profile ever has `method: "none"`, product and brand pages show "{brand} doesn't ship to the US yet" and the trust sheet shows the same line before Continue.
- **Owner confirmation needed before execution** (it removes a live brand).

**P0.9: Export + seed the existing three fields**
- `export_brand_content.py`: export `us_duties`, `us_shipping`, `us_free_shipping_over_usd` into `brand_content.json` as `usShipping: { duties, method, freeOverUsd }`, omitting empty or `None` values.
- `seed-brand-profiles.js`: write `publicData.brandUsShipping` (one nested key). Map `"DDP"`→`"ddp"`, `"DDU"`→`"ddu"`; omit `duties` when `""`.
- **Shallow-merge caveat (verified in seeder):** Sharetribe merges `publicData` one level deep, so writing `brandUsShipping` replaces the whole nested object. That is the desired behavior (a removed sub-field disappears). But if a brand's export has **no** `usShipping` at all, the seeder skips the key and the old object stays. The seeder must write `brandUsShipping: null` for brands whose export has no shipping data, so stale data cannot survive.
- **Isharya guard:** skip Isharya's `usShipping` (or write `null`) until its `base_url` is `https://isharya.co`. Its data describes isharya.co, and listings still link to isharya.com.
- The exporter takes the first entry per `brand_name`. Today all six multi-entry brands (Masilo, SuperBottoms, Pluchi, Nicobar, Saphed, The Nesavu) have the primary entry first (verified 2026-10-06). Add an assertion that fails the export if a brand's `us_*` fields appear on a non-first entry.
- **Seeding "dev" is seeding the live site.** shopatmela.com runs on the dev Sharetribe app (`dev-to-production-migration-prd.md` §1). Run `--dry-run` first and spot-check 3 brands via the Integration API.

### Should Have (P1): per-brand display

**P1.1: Data additions** *(dependency for P1.2 onward)*

New fields in `shopify_brands.py`, on the primary entry only, documented in the module docstring:

| Field | Type | Rule |
|-------|------|------|
| `us_shipping_fee` | number or None | The flat US rate below any threshold, in the store's currency. Set only for `flat_rate` and `flat_rate_free_over_threshold`. None for `calculated_*` (weight based; no single number exists) and `free` |
| `us_shipping_fee_currency` | `"USD"` \| `"INR"` | Currency the store charges in. Required when `us_shipping_fee` is set |
| `us_free_shipping_over_currency` | `"USD"` \| `"INR"` | **New, not in the brief.** Thresholds stated in INR are converted at ~₹88/$ today and shown as exact dollars. The UI must prefix INR-sourced thresholds with "about". Store the source currency so it can |
| `us_shipping_checked` | ISO date | Date of the last policy + cart check. Today it exists only inside the note |
| `us_ships_from` | `"india"` \| `"us_warehouse"` \| `"mixed"` \| omitted | Optional. From notes: Tarinika `mixed`, Hemant & Nandita `mixed`, Daughters of India `us_warehouse`. The brief said all three ship from US warehouses; the notes say two of them ship from India or the US |
| `us_duties_collected` | `"in_price"` \| `"at_checkout"` | **New, not in the brief.** DDP only. Vilvah adds a fixed $10 duty at checkout rather than including it in prices, so "Vilvah includes duties in its US prices" would be false. Default `in_price` |

Exported and seeded as `publicData.brandUsShipping`:
```
{ duties: 'ddp'|'ddu', dutiesCollected: 'in_price'|'at_checkout',
  method: 'free'|'flat_rate'|'flat_rate_free_over_threshold'|
          'calculated_at_checkout'|'calculated_free_over_threshold'|'none',
  fee: number, feeCurrency: 'USD'|'INR',
  freeOver: number, freeOverCurrency: 'USD'|'INR',
  shipsFrom: 'india'|'us_warehouse'|'mixed',
  checkedAt: 'YYYY-MM-DD' }
```
Every key is optional. Unknown values are left out, never guessed. (`freeOverUsd` from P0.9 is replaced by `freeOver` + `freeOverCurrency`; the P1 seed overwrites the whole object, so no migration is needed.)

**INR values are converted at export, not at render** (dev-lead review). The exporter also writes `feeUsd` and `freeOverUsd`, rounded to whole dollars, plus `approx: true` on either when the source is INR. The UI reads only the USD fields and adds "about" when `approx` is set. Why: `util/liveInrRate.js` fetches the live rate only in the browser and falls back to 1/83 during SSR, so converting at render would give different text on the server and the client (hydration mismatch), and the brand-page JSON-LD would no longer equal the visible FAQ. One documented export rate (currently ~₹88/$, the rate the notes use) keeps every surface identical. Note that listing prices are converted at 1/83 at ingestion; the two rates are knowingly different and both are labeled as estimates.

**Re-check required before display** (from the notes; one pass, record `us_shipping_checked`):

| Brand | Issue in note |
|-------|---------------|
| Isharya | After the repoint: policy says $20 below $250, cart test returned $25 at $100 |
| Vilvah Store | Banner says $10 fixed duty over $59; older policy text says customer pays duties; unknown below $59 |
| Nicobar | Threshold stored as $150, but $30 was charged at exactly $150 and free only seen at $200 |
| Daughters of India | Policy Economy $12; cart test $17.25 to $43.13. Also adds state sales tax. Fit decision still open (TODO 2026-10-04) |
| Hemant & Nandita | Rate below $199 not verified (rate limited) |
| ChooseKind | Policy says free over $150; cart showed free at $96 and $115 |
| Saphed | Tested on an empty cart only; made to order, 15 to 20 working days |
| Suta | Free threshold not published (charged at $119, free at $182) |
| Polite Society | Banner says free over $500; cart at ~$557 still charged |
| Needledust | Policy pages state the threshold as both $200 and $250 |

Until a brand's re-check is done, show its shipping item without the threshold (and Vilvah's duty line as unknown).

**P1.2: Product page price context (OrderPanel desktop + new mobile block)**

One shared component (working name `ListingShippingTerms`) renders in two places from the same props, so desktop and mobile can't drift:
- **Desktop (≥1024px):** inside OrderPanel's `PriceMaybe` full block, under the USD price, replacing the separate INR and disclaimer lines.
- **Mobile (<1024px):** a new in-page block directly under the H1 in `ListingPageCarousel.js`, above `ListingTrustChips`. It shows the USD price plus the same lines. The sticky bottom bar is unchanged (price + Add to Cart). (Reason: on mobile the existing price block is never rendered, see §1.)

**Layout decision: at most two logical lines of grey text under the price, and at most three visual lines at 375px.** The five-line stack (INR, disclaimer, shipping, threshold, duties) is rejected. On mobile the price appears twice (in the page and in the sticky bar); that is intended, since the in-page price anchors the grey lines.

```
375px, DDU brand, INR store, flat rate:

  $41.00
  House of Chikankari ships to the US for about $34.       ← shipping line (may
  Import duties are extra, paid on delivery ⓘ                wrap to a 2nd visual line)
  Estimated from the ₹3,600 India price ⓘ                 ← estimate line

375px, DDP brand, USD store, threshold:

  $180.00
  Nicobar ships to the US for $30, free on orders over $150.   ← shipping line only
  [✓ Duties included]   ← positive chip, in ListingTrustChips under the H1
```

**Order (decided at the `/ux-design panel`, 2026-10-06): price, then shipping and duties, then the estimate.** The shipping line comes directly after the price on every breakpoint (one component, one order). Why: in the mockup at 375 × 667, the block starts about 550px down and the sticky bar starts at 595px, so with the estimate first, the shipping and duty facts loaded under the sticky bar while the India price was visible. Even with the new order, the shipping line's second visual line can still sit under the bar on a 667px phone; the live check below decides whether more is needed.

- **Shipping line (shipping, then duties):** one sentence for shipping, then one short sentence for duties unless duties are shown as a chip. May wrap to two visual lines; never three at 375px.
- **Estimate line:** "Estimated from the {inrPrice} India price ⓘ". Shown only when the price was converted from INR (`formattedINRPrice`), as today. Tooltip: "{brand} sets the final US price at its own checkout, and it can differ from this estimate." This merges today's INR line and the P0.1 disclaimer into one line. Kept on mobile (panel decision): grid cards already show the INR figure (§1 correction), so hiding it here would make it disappear between the card and the product page. The label "India price" is tested with a non-diaspora reader (§7).
- **Line limit is a build check, not a runtime fallback** (panel). The component can't measure wraps during server rendering. Measured in Chrome at 375px (327px text width, 13px/18px Hanken Grotesk), the shipping line wraps to a third visual line at 108 to 116 characters depending on the words. A unit test over every seeded brand asserts the shipping line is **at most 100 characters**, leaving room for device font differences. Over budget, the product page drops the threshold clause (e.g. "Fizzy Goblet ships to the US for $15. Import duties are extra, paid on delivery"); the threshold stays on the brand page and the trust sheet. Fizzy Goblet's full sentence is 105 characters, so it already uses the fallback.
- **Tooltip near the sticky bar:** the ⓘ popover opens upward when there isn't room above the sticky bar, and the page scrolls the trigger into view before opening.
- **Live check before build:** open a live product page at 375 × 667 and record where the shipping line lands on first load. The mobile gallery has no fixed height and is sized by the photo (`ListingImageGallery.module.css`, verified in code), so portrait photos may push the block lower than the mockup's 380px placeholder. **Result (owner, 2026-10-09): pass.** The Fizzy Goblet duty sentence is visible on first load at 375 × 667. Device not recorded.
- Order is fixed: price, shipping, duties, estimate.
- **DDP on desktop (ux-design review):** the chip sits in the left column, away from the OrderPanel price, so on desktop only line 2 also ends with "Duties included." On mobile the block sits directly above the chip row, so no extra text is needed.
- Styling: existing `marketplaceTinyFontStyles`, `--colorGrey500`. Duties-not-included uses the same grey as everything else. No warning color, icon, or weight change.

**Implementation (dev-lead):** one helper module, e.g. `util/brandShipping.js`: `getDutiesType(usShipping)`, `isShippingStale(checkedAt, now)` (with `now` injected so tests are deterministic), and sentence builders that compose a few small en.json keys. Avoid one large nested ICU `select`. The product block, trust sheet, brand hero, brand passage, brand FAQ and JSON-LD all call this module.

**Shipping sentence templates** (en.json keys, filled from `brandUsShipping`; `{fee}` and `{threshold}` formatted as USD, prefixed "about" when the source currency is INR, rounded to whole dollars for INR):

| `method` | Template |
|----------|----------|
| `free` | "{brand} ships free to the US." |
| `flat_rate` | "{brand} ships to the US for {fee}." |
| `flat_rate_free_over_threshold` | "{brand} ships to the US for {fee}, free on orders over {threshold}." If threshold unknown: "{brand} ships to the US for {fee}. Larger orders may ship free." **If fee unknown** (e.g. Vilvah until re-checked; gap found in the mockup): "{brand} ships free to the US on orders over {threshold}." with no below-threshold clause. If both are unknown: "{brand} ships to the US." |
| `calculated_at_checkout` | "{brand} ships to the US. Its checkout shows the shipping cost." |
| `calculated_free_over_threshold` | "{brand} ships free to the US on orders over {threshold}. Below that, its checkout shows the cost." |
| `none` | "{brand} doesn't ship to the US yet." |
| no data / stale (P1.10) | "{brand} sets shipping and duties at its checkout." (no duty sentence) |

Thresholds are text about the brand's whole order. Never compare them with this item's price, never say "this item ships free", never show progress toward a threshold.

**Duty sentence / chip:**

| State | Product page | Tooltip (ⓘ) |
|-------|-------------|-------------|
| DDP, `in_price` | Chip "✓ Duties included" in `ListingTrustChips` (no sentence) | Chip tooltip: "{brand} includes US import duties in its prices, so nothing is due when your order arrives." |
| DDP, `at_checkout` | Sentence: "It adds US duties at checkout, so nothing is due on delivery." | none |
| DDU | Sentence: "Import duties are extra, paid on delivery ⓘ" (wording is a test candidate, P1.11) | "{brand}'s prices don't include US import duties. The courier collects them before delivery. Mela can't estimate the amount." |
| Unknown, shipping cost known | Sentence: "It doesn't say if US duties are included." (test candidate; see UXR note below) | none |
| Unknown, shipping cost **not** known (`calculated_*` below threshold, or fee unknown) | **Merged with the shipping sentence** (gap found in the mockup: two separate sentences took 4 visual lines for Masilo): "{brand} ships to the US. It doesn't list its shipping cost or say if duties are included." | none |

> UXR note for the test: the brief's unknown copy was "Check duties at [brand]'s checkout". If the brand is actually DDU, its checkout will not show duties at all, so that wording can reassure falsely. The candidates above state the gap and drop "check at checkout". Test the brief's wording against them.
>
> Line counts measured in the mockup (Chrome, 375px, 24px gutters, 13px Hanken Grotesk, 2026-10-06): every state is at or under 3 visual lines once the two fixes above are applied. Not checked on a real iOS or Android device. Character budget and fallback: see the line limit rule above.

**P1.3: ListingTrustChips**
- Accept a new optional prop (e.g. `usShipping`) and render the DDP chip before certification chips. Same `certChip` styling (positive). No chip for any other state.
- **Guardrails (panel, 2026-10-06):** the chip states a real difference in what the shopper pays, so it stays, but it is not a ranking signal. It appears on the product page and brand page only, never on grid cards, and it is never used as a sort, filter or ranking input without a new review. The DDP vs DDU split is read through `duties_type` (P1.11). The brand outreach email tells brands how duty terms are displayed. Whether the chip makes brands without it look worse is a copy test question (§7).

**P1.4: Tooltip pattern**
- Follow `CertificationBadge`'s `showTooltip` content pattern (bold label + one short paragraph), **but** CertificationBadge's tooltip is CSS `:hover` on a non-focusable `div` (verified in code), so it does not work on touch or keyboard. The new ⓘ must be a `<button>` with an accessible name, open on tap and focus, close on outside tap and Escape, and connect via `aria-describedby`. Fixing CertificationBadge itself is out of scope but should reuse this.

**P1.5: RedirectTrustSheet with full data**
- Same two items as P0.2, now with fee and threshold. The sheet heading already names the brand ("You're visiting {brand}'s official store"), so items drop the repeated name (ux-design review): "Ships to the US for $15, free on orders over $100", "US import duties are paid on delivery", "Duties are included in the price" (DDP `in_price`; no chip in the sheet). The brand-as-subject rule is met by the heading.
- At 375 × 667px, with 4 items and the sentiment row expanded, Continue must stay visible without scrolling. **Measured (mockup frame H, built from `RedirectTrustSheet.module.css`, Chrome 2026-10-06):** the expanded sheet's natural height is 569px against the 85% cap of 567px, so the feedback area gives up 2px and scrolls inside itself, and Continue stays fully visible. There is no spare room: a fifth item or a shorter viewport makes the feedback area scroll (Continue still stays visible). **Keyboard check (owner, 2026-10-09): pass.** Continue stays visible with the on-screen keyboard open. Device not recorded.
- **"US cards accepted"** (panel): shown on the checkout item only for brands whose payment page was checked in the P1.1 re-check pass. Brands not checked by P1 ship show "Secure checkout on {brand}'s store" without it. Richer card and payment signal: separate TODO (2026-10-06).
- Item order: checkout + cards, shipping, duties, returns ("Returns handled by {brand}" unchanged pending §8).
- Hosts: `ListingPageCarousel.js`, `ListingPageCoverPhoto.js`, `SavedPage.js`. Each passes the brand's `brandUsShipping`.

**P1.6: Brand page hero meta line** (`BrandStorefront.js` `heroMetaStatic`)
- `{N} products · Ships to the US · Duties included · Shipping details ↓` (the last item is an anchor link to P1.7)
- **"US cards accepted" is removed from the hero** (panel, 2026-10-06): it was never checked per brand, and the meta row is the densest row on the page. With it removed, the row still wraps to 2 lines at 375px for a DDP brand (measured in the mockup).
- "Duties included" for DDP (either collection mode) only. No duty item for DDU or unknown (the section below carries it). No fee or threshold in the hero.

**P1.7: Brand page "Shipping to the US" section**
- Placement: on the Products tab (the canonical `/brands/:brandSlug` URL), **after the Featured row and `BrandOccasionModule`, before All Products** (confirmed at the panel; matches the render order in `BrandStorefront.js`). Not after the grid: All Products loads 12 at a time on scroll (`loadMoreRef` in `BrandStorefront.js`, verified), so for a 308-product brand like Fizzy Goblet anything after the grid can't be reached (ux-design review). This deviates from the category-page "after main content" rule for that reason. Not on the About tab, which is a separate route.
- The hero meta line gets a "Shipping details" anchor link to this section (P1.6).
- **Height (decided at the panel, 2026-10-06): passage always visible, every FAQ item collapsed by default.** Measured at 375px: 382px for a DDU brand with 2 FAQ items (down from 438px with the first item open), 407px for a DDP brand with 3 items, and 502px if the duty answer is opened. "Read more" is rejected because the cut would fall before the duty sentence, the fact most likely to change the purchase. About 382px before All Products is accepted as a known tradeoff. Alternatives considered: the About tab (separate route, rarely opened) and a hero disclosure (the hero is already the densest block). Escalated, not blocking: a single cross-brand shipping page for "which brands include duties" queries.
- Content, in order:
  1. `<h2>` "Shipping to the US"
  2. **Passage**: 40 to 60 words, self-contained (names the brand, says it ships to US addresses, the cost, the duty terms, that checkout happens on the brand's store), always visible. Built from the same templates as P1.2 plus fixed connective sentences, never hand-written per brand. Examples in Appendix A.
  3. **FAQ**: collapsed-by-default `<details>` items reusing the category page's accordion markup and styles (`CategoryPage.js:439`, `css.faqAccordion`). **Correction to the brief:** the homepage `FAQSection` is not an accordion; it renders always-open cards under a hard-coded "Shipping, Payment & Returns for US Shoppers" heading (verified in code). Use the category pattern, or generalize `FAQSection` to take a heading and an accordion option.
     - "Does {brand} ship to the US?" → shipping sentence + ships-from sentence when `shipsFrom` is set (see §8 open question) 
     - "Will I pay import duties on {brand} orders?" → duty sentence in full (tooltip text included, since there's no tooltip in an answer). Openers by state (panel; the earlier "Yes, usually." put the hedge on whether you pay, when the real uncertainty is how much):

       | State | Answer |
       |-------|--------|
       | DDP `in_price` | "No. {brand} includes US import duties in its prices, so nothing is due when your order arrives." |
       | DDP `at_checkout` | "Yes, at checkout. {brand} adds US import duties to its order total, so nothing is due on delivery." ("No." would be false: the shopper pays them.) |
       | DDU | "Yes. {brand}'s prices don't include US import duties, so the courier collects any duty owed before delivery. Mela can't estimate the amount." |
       | Unknown | "{brand} hasn't confirmed whether its prices include US import duties." No yes or no opener. Wording is a copy test candidate (§7). |
     - "Does {brand} offer free shipping to the US?" → only when a threshold or `free` is known
  4. **Byline**: "Shipping details checked {Month D, YYYY} · Curated by the Mela team". The date is `checkedAt`, shown here only, never on product pages. No date shown → no section (fall back to the neutral passage without a date).
- Brands with no data: the section shows the neutral passage ("{brand} sets its own US shipping costs and duty terms, shown at its checkout...") and only the first FAQ item.

**P1.8: Brand page structured data**
- Add a `FAQPage` node to the brand page schema. `ProfilePage.js:431` builds a single Organization object today; change it to pass an array `[organization, faqPage]`, which `Page.js:223` already wraps into `@graph` (verified). Questions and answers must be **character-identical** to the visible FAQ: build both from one function (e.g. `buildBrandShippingFaq(brandName, brandUsShipping, intl)`), the same single-source pattern as `FAQ_ITEMS` on the homepage.
- `author`/`publisher` reference the existing Organization `@id` (`${marketplaceRootURL}#organization`), per `homepage-faq-geo-signals-prd.md` §3.
- Note: Google limits FAQ rich results to a small set of authoritative sites, so the value here is answer-engine readability, not a SERP feature. Do not set a rich-result target for FAQPage.

**P1.9: Product JSON-LD corrections** (`ListingPageCarousel.js`)
- **Seller (decision): make the seller the brand.** `offers.seller` becomes `{ '@type': 'Organization', name: brandName }` (plus `url: brandStoreUrl` when present). Mela as seller states that Mela sells the product, which breaks the no-retailer rule regardless of shipping. Drop the `description` "...Marketplace for US Indian Diaspora".
- Keep `offers.url` as the Mela page for now (**unverified** whether Google prefers the brand's product URL for a third-party offer; /dev-lead to check against Google's merchant listing docs during the Rich Results Test).
- **Audience:** remove `audience: "Indian Diaspora Shoppers in USA"` and the `additionalProperty` "Target Market: US Indian Diaspora Families". Both contradict "Indian brand discovery for everyone" (positioning decision 2026-07-26). The fallback `generateSEODescription` ("...for Indian diaspora families... Trusted Indian brands delivered to USA") has the same problem plus a delivery claim; replace it.
- Apply the same to `ListingPageCoverPhoto.js` and **remove its blanket `shippingDetails`** (false for any brand without US rates).
- Verify with Google's Rich Results Test on 3 listings (one DDP, one DDU, one unknown); record results in this PRD.
  - **Result (2026-10-07, run by the owner in Google's Rich Results Test, Code mode):** Nicobar (DDP), Fizzy Goblet (DDU) and Ankid (unknown duties). All three: Product detected, no errors. Non-critical, optional-field warnings only: missing `review`, missing `aggregateRating`; and under Merchant listings, missing `shippingDetails`. The `shippingDetails` gap is intentional (P2.1 is blocked, see below); do not add it to clear the warning. Mela publishes no reviews or ratings.
  - **What was tested:** the server-rendered `<head>` of each listing (title, meta tags, canonical, Product JSON-LD) with an empty body, not the full page HTML; the JSON-LD is character for character what the local SSR build emitted (web-client `72fb90b6a`, curl of `localhost:4000`). Confirmed in that HTML: `offers.seller` is the brand with its store URL, no `audience`, no "Target Market", no `shippingDetails` in the offer, `offers.url` without query string or hash. No screenshots were saved, so the "screenshots linked here" part of AC P1-11 is not met.
  - **Still unverified:** whether Google prefers the brand's product URL over the Mela page for `offers.url` (the Rich Results Test does not say).

**P1.10: Freshness**
- **Owner**: the brand pipeline owner (founder), who owns `shopify_brands.py`.
- **Cadence**: every quarter, as part of the existing quarterly review trigger (`trig_01DSghwC4tntP5eFdKqKhDGZ`, Jan/Apr/Jul/Oct, TODO 2026-09-25). Extend its checklist: re-run the policy + cart test for any brand whose `us_shipping_checked` is older than 90 days, then export + seed.
- **Event triggers**: a shopper or brand reports a mismatch; a brand is onboarded; a brand changes store domain (Isharya).
- **Fail closed**: if `checkedAt` is older than 180 days or missing, every surface shows the "no data" copy. Stale facts are never shown as current.
- **Legal claim in copy** (panel, superseded 2026-10-08): customer copy no longer states the de minimis suspension or any date ("Since August 2025 ... any value" was removed from the product tooltip, brand passage, brand FAQ and homepage FAQ). DDU copy says only that the courier collects duties before delivery and that Mela cannot estimate the amount. Nothing to re-confirm each quarter. Background checked 2026-10-08: the de minimis suspension for all countries (effective 2025-08-29, still in force per a 2026-06-24 Federal Register notice) and the 2026 US-India framework did not zero duties on Indian goods.

**P1.11: Analytics**
- Add `duties_type` (`'ddp' | 'ddu' | 'unknown' | 'none'`) to `brand_clickout` (`util/analytics/brandClickout.js`), set from the brand's `brandUsShipping`. `'unknown'` means the brand profile loaded and duties aren't stated (or data is stale). Send `null` when the event's surface has no brand profile at all (e.g. a heart icon on a search grid card), so missing data is not counted as unknown duties.
- **Also add it to `listing_view` and `saved_listing_toggle`.** With in-stock product pages no longer firing `brand_clickout`, those two events carry nearly all product-page intent. (Extends the brief, which named `brand_clickout` only.)
- GTM: new `DLV - duties_type`, add the parameter to the three GA4 tags, publish a new version; GA4: register Event-scoped custom dimension **Duties Type**. `duties_type` is not a reserved name (checked against the `session_id` lesson in `crossshop-tracking.md` §3); confirm in DebugView anyway.
  - **Status 2026-10-07:** the dataLayer side is shipped and unit tested (web-client `72fb90b6a`: `getDutiesTypeForAnalytics`, `duties_type` on all three events, `null` when no brand profile is loaded). **GTM and GA4 are not done**: nothing reads `duties_type` yet, so it is not reaching GA4. No GTM or GA4 change has been made since the insights PRD updates of 2026-10-04 (the docs last record GTM Version 10).
  - **Steps for the owner** (full detail in `crossshop-tracking.md` §3, "`duties_type`"): (1) GTM `GTM-5JSJ54C2`: create Data Layer Variable `DLV - duties_type`; (2) add the event parameter `duties_type` → `{{DLV - duties_type}}` to the three GA4 Event tags (`brand_clickout`, `listing_view`, `saved_listing_toggle`); (3) publish a new version and record its number there; (4) GA4: register the Event-scoped custom dimension **Duties Type** once the parameter has fired (24 to 48 hours to populate in standard reports; DebugView shows it at once); (5) verify in DebugView with one DDP and one DDU brand on each event. This adds one custom dimension, so check the property's quota (`basic-dashboards-prd.md` §8: reuse a dimension where the parameter name already matches; none does here).
  - **Volume caveat:** per §7 the guardrail is only evaluated once each of DDP and DDU has at least 100 product-page sessions with a save or clickout, so there is no reason to rush this ahead of the P1 UI, but the baseline window starts only once the dimension is live.
- Update `crossshop-tracking.md` §3 schema and the handoff doc's open items.
- **Optional (panel):** a `brand_shipping_faq_open` event (`brand`, `question`) when a brand-page FAQ item is expanded. It's the only way to learn whether the collapsed FAQ is ever opened; cheap, and not a P1 blocker.

**P1.12: UTM leak in product JSON-LD**
- `productURL` in `ListingPage.shared.js:259` includes `location.search` and `location.hash` (verified), so `offers.url` carries UTM parameters into structured data. Use the canonical path only. Coordinate with `utm-attribution-restoration-prd.md`, which is changing how UTMs are handled.

### Nice to Have (P2): offer-level structured data

**P2.1: `offers.shippingDetails`** ⛔ won't do in v1 *(decision 2026-11-28; the design below is kept for reference)*
- **Decision 2026-11-28: don't build it.** Google's merchant listing docs (checked 2026-11-28) make the field useless for Mela, whatever the three conditions below say:
  1. **Mela pages aren't eligible for merchant listings.** Google: "Only pages where a shopper can purchase a product are eligible for merchant listing experiences, not pages with links to other sites that sell the product." Every Mela product page links out to the brand's store. `shippingDetails` only feeds merchant listings, so adding it earns nothing. Mela stays eligible for Product snippets, which don't use it.
  2. **`deliveryTime` is listed as required inside `OfferShippingDetails`** (from a summary of the page's property table; confirm on the live page before relying on it). Mela doesn't collect delivery times, so markup without it would turn today's non-critical warning into an error.
  3. **A free-over threshold can't be expressed at Offer level.** Google supports it only in Organization-level shipping policy (`Organization.hasShippingService` → `ShippingService.shippingConditions` with `orderValue.minValue` and `shippingRate.value: 0`). That markup describes the *site owner's* shipping, so on Mela it would claim Mela ships. Never use it.
  4. **Shipping calculated at checkout has no markup.** Those brands could never be included anyway.
- **What this means for Search Console:** the "Missing `shippingDetails`" and "Missing `hasMerchantReturnPolicy`" warnings in the Merchant listings report are expected and permanent while Mela links out to brand stores. Leave them. They're non-critical and don't affect Product snippets or indexing.
- **What would reopen it:** shoppers buying on Mela's own pages (checkout on Mela). That's a business-model change, not an SEO task.
- **The visible shipping line is unaffected.** Product pages keep reading `brandUsShipping` from the brand profile through `getBrandUsShipping(author)` for the on-page text, which is where shoppers actually see it.
- **If P2.1 is ever reopened, the data path is already there:** `shopify_brands.py` (`us_shipping`, `us_shipping_fee`, `us_free_shipping_over_usd`, `us_shipping_checked`) → exporter → brand profile `publicData.brandUsShipping` → a pure builder in `src/util/productSchema.js` at render time. No per-listing data is needed. Add `us_price_checked` + result (condition 2) and delivery days (for `deliveryTime`) to the pipeline first. Emit only for flat-rate methods with exact USD fees (`feeApprox` unset), both checks within 90 days; for threshold brands, set the rate per product (0 if the item's own price clears the threshold).
- **Return policy:** the same reasoning applies to `hasMerchantReturnPolicy`. Organization-level return markup would describe Mela's returns, which don't exist. Not added.
- **Status 2026-11-27 (superseded):** condition 1 met; conditions 2 and 3 as below.
- **Status 2026-11-27:** condition 1 (seller = brand, Rich Results Test passed) is met. Condition 2 (price-accuracy check) is not done; condition 3 holds until early January 2027. The Search Console merchant-listing warnings are tracked in `search-console-indexing-fixes-prd.md` §5, which keeps this field out until conditions 2 and 3 are met.
- **Why it's blocked:** with `offers.seller` = Mela and `offers.url` = Mela's page (today), shippingDetails would assert that Mela ships the product. That breaks the no-retailer rule and risks a mismatch in Google's product listings, because Mela's price is "Estimated from Indian retail price" and won't match the brand's checkout.
- **Unblock conditions** (all three):
  1. P1.9 seller = brand shipped and passing the Rich Results Test.
  2. A price-accuracy check: for USD-priced brands, Mela's displayed price matches the brand's US store price (a sample of 10 listings per brand, within 2%). INR-converted brands stay excluded until a decision on price display.
  3. Brand has a re-checked `checkedAt` within 90 days.
- **Shape:** `OfferShippingDetails` with `shippingDestination` US, `shippingRate` from `fee`/`feeCurrency` (flat only), and a separate free-shipping threshold only if Google's schema supports it for this case (**unverified**). Never add `deliveryTime` (not collected).
- If the price-accuracy check fails, the decision is final for v1: keep the Offer without shipping details.

**P2.2: `/saved` brand group threshold text**
- `SavedBrandGroup` header can show the brand's threshold as text ("Nicobar ships free on orders over $150"). Never compare it to the group's saved total. Depends on the comprehension test showing thresholds help rather than add anxiety.

---

## 5. UX Requirements

- **Process gate:** a mobile-first mockup (375px primary, 1440px adaptation) and a `/ux-design panel` review before any P1 build. P0 copy changes go through a lighter `/ux-design` copy check only.
- **Mockup must show all six display states** on the product page at 375px: DDP in-price (chip), DDP at-checkout (Vilvah), DDU flat INR (House of Chikankari), DDU threshold USD (Fizzy Goblet), unknown calculated (Masilo), no data / stale. Plus the brand page section for DDP, DDU, unknown.
- **Longest-string check:** "Hemant & Nandita" and "House of Chikankari" in line 2 at 375px.
- **Two grey lines max** under the price (§4 P1.2): the shipping line (at most two visual lines, enforced by the 100-character test) then the estimate line, so at most three visual lines at 375px. Anything else the design needs goes in a tooltip or on the brand page.
- **Order:** price, shipping and duties, estimate (§4 P1.2).
- **Neutral tone for DDU:** same grey, same weight, no icon other than ⓘ. Never warning color.
- **Positive tone for DDP:** chip only, in the existing trust-chip row.
- **Unknown never implies an answer:** no "probably", no "usually", no default to DDP or DDU.
- **No "last checked" date on product pages** (brand page only).
- **Thresholds are text about the brand's order.** No cart math, no "this item ships free", no progress bars.
- **Tooltips work on touch and keyboard** (P1.4). Tooltip text must also be reachable by screen readers. The ⓘ hit area is at least 24 × 24px (WCAG 2.2 target size) even though the glyph is small. On mobile the popover is full width minus 16px gutters and never renders under the sticky bottom bar.
- **Empty and loading:** while the author entity loads, render nothing in the shipping slot (no layout shift beyond one line; reserve the line height on desktop). Never flash the "no data" copy before data arrives.
- **Copy owner:** every new string lives in en.json (or the shared FAQ builder), reviewed by `/uxr` for Neha and Sarah before P1 ships.
- **Hosted translations:** Console-hosted translations override en.json (`AGENTS.md`). Check the hosted translations asset for the changed keys; if present, edit them in Console too, or the en.json fix won't show (**unverified** whether they're present).

---

## 6. Acceptance Criteria

**P0**
- [ ] P0-1: No rendered page contains "includes shipping & import costs", "Ship to all 50 states", "Ships to all 50 US states", "to all 50 states", "no surprises at your door", "shipped to your door worldwide", or "Indian retail price" (grep built HTML of `/`, one brand page, one listing page, `/saved`; and grep en.json + JS sources).
- [ ] P0-2: The homepage FAQPage JSON-LD and the visible FAQ match character for character after the rewrite (existing test pattern).
- [ ] P0-3: `RedirectTrustSheet` for Fizzy Goblet (DDU) shows "Fizzy Goblet ships to the US" and "US import duties are paid on delivery"; for Nicobar (DDP) shows "Nicobar includes US import duties"; for Ankid (unknown) shows "Ankid doesn't say if US duties are included"; for a brand with no `brandUsShipping`, shows "{brand} sets shipping at its checkout". Unit tests cover all four. Verified once live on `/saved` and on an out-of-stock listing.
- [ ] P0-4: Pluchi listings are closed; Pluchi absent from `/brands`, homepage brand modules, and search; `/brands/pluchi` returns 404 and its `/u/:id` page is noindex. `shopify_brands.py` ACTIVATION CHECKLIST includes the `us_shipping != "none"` rule. (After owner confirmation.)
- [ ] P0-5: `VettingStrip` shipping item is removed; restored as "Every brand ships to the US" only after P0-4 and the Isharya fix are both live.
- [ ] P0-6: Every brand page hero shows "Ships to the US" only when `brandUsShipping.method` is set and not `none`.
- [ ] P0-7: Export + seed: `--dry-run` output shows `brandUsShipping` for 17 live brands (19 minus Pluchi and Isharya), with `null` for Isharya until it is repointed; three brands spot-checked via the Integration API; a brand with no data has `brandUsShipping: null`.
- [ ] P0-8: The exporter fails loudly if any brand's `us_*` fields are on a non-first entry.
- [ ] P0-9: `trust-conversion-signals-prd.md` §3.3a and PRD_TRACKER "Now #1" marked superseded by this PRD.
- [ ] P0-10: No dash characters in any string changed under P0.

**P1**
- [ ] P1-1: `shopify_brands.py` has the six P1.1 fields documented in the docstring and filled for all 25 brands where known; the 10 re-checks in P1.1 are done and dated.
- [ ] P1-2: All six display states render per the approved mockup at 375px and 1440px, in the order price, shipping and duties, estimate; at most two logical / three visual grey lines under the price at 375px with "House of Chikankari" and "Hemant & Nandita"; a unit test asserts every seeded brand's shipping line is at most 100 characters (threshold clause dropped when over); ⓘ hit area ≥24 × 24px; the popover opens upward near the sticky bar.
- [x] P1-2b: Live product page checked at 375 × 667 before build, with where the shipping line lands on first load recorded here. *(Pass, owner, 2026-10-09: Fizzy Goblet duty sentence visible on first load.)*
- [ ] P1-3: Desktop and mobile use the same component; a unit test renders each `method` × `duties` combination and asserts the exact string, including the fee-unknown fallback (Vilvah) and the merged unknown sentence (Masilo).
- [ ] P1-4: No template ever reads `us_shipping_note` or `brand_content.json` free text (grep).
- [ ] P1-5: INR-sourced fees and thresholds display with "about"; USD-sourced do not. Server-rendered HTML and the hydrated page show the same dollar amounts (no client-side conversion).
- [ ] P1-6: No string compares a threshold to an item or cart value (code review + grep for threshold math).
- [ ] P1-7: A brand with `checkedAt` older than 180 days (test fixture) shows the "no data" copy on every surface.
- [ ] P1-8a: The brand page section renders after the Featured row and `BrandOccasionModule`, before All Products, with every FAQ item collapsed by default; the hero "Shipping details" link scrolls to it; the hero has no "US cards accepted".
- [ ] P1-8: Brand page "Shipping to the US" passage is 40 to 60 words for every live brand (unit test over all seeded brands' data), names the brand, and appears in server-rendered HTML (view-source, not just DOM).
- [ ] P1-9: Brand page FAQPage JSON-LD equals the visible FAQ text exactly (test asserts equality from the shared builder).
- [ ] P1-10: "Last checked" date appears on brand pages and does not appear on product pages.
- [ ] P1-11: Product JSON-LD: `offers.seller.name` is the brand; no `audience`, no "Target Market" property; `offers.url` has no query string or hash. `ListingPageCoverPhoto.js` has no `shippingDetails`. Rich Results Test passed on 3 listings, screenshots linked here.
- [ ] P1-12: Tooltips open on tap (iOS Safari, Android Chrome) and on keyboard focus, close on Escape and outside tap, and are announced by VoiceOver.
- [ ] P1-13: `duties_type` reaches GA4 on `brand_clickout`, `listing_view`, and `saved_listing_toggle` (DebugView, one event each from a DDP and a DDU brand); schema doc updated. *(2026-10-07: code and schema doc done; GTM and GA4 setup pending, so not met.)*
- [ ] P1-14: Copy comprehension test done before P1 ships, chosen wordings recorded in this PRD.
- [ ] P1-15: Outreach emails sent to the 7 unknown-duty brands; replies folded into `shopify_brands.py`.
- [ ] P1-16: Every AC above verified mobile first at 375px, then 1440px, in a real browser (state which device or emulator).
- [ ] P1-17: SEO/AEO baselines captured before P1 ships: the answer-engine check logged in §7 (18 answers), and the Search Console `/brands/*` 28-day baseline recorded (or noted as unavailable if Search Console isn't verified).

**P2**
- [ ] ~~P2-1: Unblock conditions met and documented; `shippingDetails` only on eligible brands; Rich Results Test clean.~~ Won't do in v1 (P2.1 decision 2026-11-28).

---

## 7. Success Metrics & Measurement

**Reality check on volume.** In the 28 days before 2026-10-04, GA4 recorded 3 `saved_listing_toggle` events from 1 user and 0 `brand_clickout` events, and the internal-traffic filter only became active on 2026-10-04. No quantitative metric below will be statistically meaningful for weeks or months. The qualitative measures are primary for that reason.

| Metric | Type | Baseline | Target | Instrument |
|--------|------|----------|--------|------------|
| Total-cost objections in the next feedback round | Primary | 3 respondents raised shipping/duty cost unprompted (F-013, F-022, F-030). Count price-vs-India (F-037, F-041) separately; it is a non-goal | Of respondents who reach a product page, zero say they couldn't tell the shipping cost or whether duties are included | Same survey + feedback log tagging |
| Copy comprehension | Primary (P1 gate) | n/a | ≥4 of 5 correct on "Will you pay anything when this arrives?" for DDU, DDP and unknown; median anxiety rating no worse for the chosen DDU wording than the current copy | §Research |
| RedirectTrustSheet "helpful" share, DDP vs DDU | Secondary, directional | Current thumbs-up share | No target; report only. **Caveat:** the sheet's question is "Did you find what you were looking for?", which measures finding, not shipping clarity | Existing sentiment webhook + `duties_type` join |
| Clickout rate on DDU brands | Guardrail | 4-week baseline starting at P0 ship (post internal-traffic filter) | Does not drop more than **20%** relative to baseline. Evaluate only once each segment (DDP, DDU) has ≥100 product-page sessions with a save or clickout; until then report "insufficient volume" | `listing_view` → `saved_listing_toggle` → `brand_clickout`, split by `duties_type` |
| Shipping data freshness | Health | n/a | 100% of live brands with `checkedAt` within 120 days | Quarterly review |

### SEO and AEO measurement *(added 2026-10-06)*

P1.7, P1.8, P1.9 and P1.12 exist to make Mela the quoted source for "does {brand} ship to the US / will I pay duties" questions. None of the metrics above measures that, so these are tracked separately. All are directional: brand-page search volume is low and answer-engine output varies run to run.

| Metric | Type | Baseline | Target | Instrument |
|--------|------|----------|--------|------------|
| Answer-engine citation and accuracy | AEO, directional | Run once before P1 ships | No citation target. **Every answer that cites Mela must match the brand's current terms (100%)**; a wrong answer that cites Mela is a data-freshness bug | Manual check, logged below |
| Brand-page search impressions and clicks | SEO, directional | 28 days before P1 ships | Report the trend; no target. Watch queries containing "ship", "shipping", "duty", "duties", "tariff" | Google Search Console, pages matching `/brands/*` (**unverified**: whether Search Console is verified for shopatmela.com; `dev-to-production-migration-prd.md` §3f) |
| Structured data health | SEO, health | n/a | 0 errors on Product and FAQ structured data across sampled pages | Rich Results Test or Schema Markup Validator on 3 product pages and 3 brand pages; Search Console enhancement reports where they exist (FAQ reporting may not appear, since Google limits FAQ rich results) |

**Answer-engine check (manual).**
- **Queries:** "Does {brand} ship to the US?" and "Will I pay import duties on {brand} orders?" for House of Chikankari (DDU), Nicobar (DDP) and Ankid (unknown). That's 6 queries.
- **Engines:** ChatGPT with search, Perplexity, and Google AI Overviews. That's 18 answers per run.
- **Record per answer:** whether Mela is cited (yes or no), and whether the answer matches the brand's terms in `shopify_brands.py` (yes or no).
- **When:** a baseline before P1 ships, again at 4 and 12 weeks after, then as part of the existing quarterly review (`trig_01DSghwC4tntP5eFdKqKhDGZ`), so no new cadence is added.
- **Owner:** the same person who owns data freshness (P1.10).
- **Log:** add a dated row per run to the table below.

| Date | Run | Mela cited (of 18) | Mela-cited answers correct | Notes |
|------|-----|--------------------|----------------------------|-------|
| | Baseline (pre P1) | | | |

**Segmenting:** every metric above is split by `duties_type` (DDP, DDU, unknown). A lower clickout rate on DDU brands after honest disclosure is acceptable and expected; a drop on DDP brands would be a signal that the new block itself hurts.

**Decision rule:** if the guardrail trips on DDU brands, do not revert to hiding duties. Test the alternate DDU wording from the comprehension study first.

### Research (before P1 ships)
- **Five-person copy comprehension test.** Participants: F-013/F-015's respondent (same person; she was charged duties before, so she is the most important tester), F-034 (Megha, opted into the early-tester group), F-042 (Talia; the log calls her a "strong browse-along recruit" but does not record an explicit opt-in, **unverified**), plus two more, at least one non-diaspora shopper with no family tie to the team (the missing cold verdict).
- Show static mockups of the product page block for one DDP, one DDU, one unknown brand. Test 2 to 3 DDU wordings, e.g.:
  - A: "Import duties are extra, paid on delivery"
  - B: "US import duties are paid to the courier on delivery"
  - C: "{brand}'s prices don't include US import duties"
- And 2 unknown wordings: "{brand} doesn't say if US duties are included. Check at its checkout." vs "Check duties at {brand}'s checkout."
- **Order of questions (uxr review: avoid priming):** first an open task, "What would it cost you, in total, to get this to your door?", with no mention of duties. Then probe: "Will you pay anything when it arrives, and to whom?", "Who decides the shipping cost?" (expected: the brand), and a 1 to 5 anxiety rating.
- **Vocabulary variants to include:** "duties" vs "tariffs" (F-013 said "tariff", F-030 "duty"; US news since 2025 says "tariffs"); "courier" vs "delivery company" ("courier" is Indian English usage; a Sarah-type reader says "carrier").
- **Unknown variant to add:** "{brand} hasn't confirmed whether its prices include US duties." "Doesn't say" can read as blaming the brand (supply-side respect).
- **Line 1 check:** ask a non-diaspora participant what "Estimated from the ₹3,600 India price" means to them. It is new on mobile and may read as "this is sold in India, not here".
- **Duties chip (panel):** show one brand with the "Duties included" chip next to one without and ask which they'd rather buy from and why. Only users can tell whether the chip reads as "the other brand is worse".
- **FAQ opener (panel, low priority):** does "Yes." followed by "any duty owed" read as more certain than it should?
- **Ask, don't claim:** whether participants have paid a carrier processing or brokerage fee on top of duties. Plausible for DDU shipments but **unverified**, so it stays out of copy unless confirmed.
- **Sample rule:** at least one participant who is non-diaspora and has never ordered from India (the Sarah gap: none of the 3 named recruits fits). Screen every participant for prior duty experience and record it next to their results.

---

## 8. Dependencies & Risks

**Dependencies**
- 🔴 **Isharya repoint** (TODO 2026-10-06, `a301f8c`): this PRD must not show Isharya's US terms until listings link to isharya.co. The exporter guard in P0.9 enforces it.
- **Data pipeline (decided):**
  1. `scripts/export_brand_content.py` adds the `us_*` fields to `brand_content.json` (P0.9, P1.1).
  2. `product-listing-integration/scripts/seed-brand-profiles.js` writes `publicData.brandUsShipping` (one nested key), with `null` for brands without data.
  3. Read path: product pages read the brand profile (`ListingPage.duck.js` already loads `include: ['author', ...]`); `/saved` likewise (`savedListings.duck.js`). No copy onto listings. Copying onto listings (`create-listings.js`) becomes relevant only for a "duties included" filter, a v1 non-goal.
  4. Production: not seeded. Steps added to `dev-to-production-migration-prd.md` §3d.
- **Brand outreach** to the 7 unknown-duty brands (Masilo, Pluchi, Aagghhoo, Baby Forest, ChooseKind, The Alternate India, Ankid) before P1 ships. Ask: who pays US duties (in price, at checkout, on delivery); whether they accept returns from the US; where US orders ship from. P1 ships with "unknown" copy for any brand that hasn't answered. (Pluchi: ask whether US shipping is planned.)
- **Mockup + `/ux-design panel`** before P1 build; **comprehension test** before P1 ship.
- **Hosted translations** in Console may override en.json keys (§5).

**Risks**
| Risk | Mitigation |
|------|-----------|
| Data goes stale (brands change rates, Vilvah's own pages already disagree) | Owner + quarterly cadence + 180-day fail-closed (P1.10); brand-page date is visible so shoppers see the age |
| INR conversion drift (~₹88/$ fixed in notes) | INR-sourced values show "about"; store source currency (P1.1) |
| Honest DDU disclosure lowers clickouts | Accepted (§7); guardrail splits DDP/DDU so a DDP drop is caught |
| Shipping line widens price-vs-India gap for Neha (F-037, F-041) | Accepted and stated in Non-Goals; tracked separately |
| Wording implies Mela ships or collects duties | Brand-as-subject rule; `/uxr` review; P0-1 grep |
| Seeding dev = changing the live site | `--dry-run`, Integration API spot-check, and `null` for no-data brands |
| "Check duties at checkout" falsely reassures for brands that are really DDU | Test alternate wording (§7 Research) |
| Google treats Mela's offer as a merchant listing with a mismatched price | P1.9 seller = brand; P2 gated on price accuracy |
| Returns: "Returns handled by {brand}" implies returns exist | Open question below; P0.6 FAQ rewrite is true either way |

**Data limits (state in any public copy review):** INR thresholds converted at ~₹88/$; three brands have partly unverified notes per the brief (Hemant & Nandita below $199, Saphed, ChooseKind), and the re-check list in P1.1 adds seven more.

**Open questions**
1. **International returns.** Per the brief, Nicobar, Polite Society, Needledust and Saphed don't accept returns from abroad. This is not in `shopify_brands.py` and is **unverified**. Should a `us_returns` field be collected in the same re-check pass, and shown in the trust sheet in place of "Returns handled by {brand}"? Recommendation: collect it now (cheap during the re-check), decide display after the comprehension test.
2. **Ships-from.** Surface `shipsFrom` to shoppers? It answers F-036's "straight from India" assumption, but "ships from a US warehouse" may read as less authentic to some shoppers. Recommendation: include it only in the brand-page FAQ answer for v1 (no product-page line), and add a ships-from question to the comprehension test.
3. **Daughters of India** fit decision (TODO 2026-10-04) and its state sales tax: if activated, does the passage mention sales tax? Recommendation: yes, one clause, since it changes the total.
4. ~~**"US cards accepted"** is kept but was never tested per brand.~~ **Resolved at the panel (2026-10-06):** removed from the brand hero; on the trust sheet only for brands checked in the re-check pass (P1.5). A richer card and payment signal, plus the homepage "US cards verified" claim, is a separate TODO (2026-10-06).

---

## 9. Rollout

**Order:**
1. **Prerequisite:** Isharya repoint (separate 🔴 item).
2. **P0 copy** (P0.1, P0.3, P0.5, P0.6 neutral versions, P0.7 doc updates), one PR. Owner confirmation on Pluchi, then P0.8.
3. **P0.9 export + seed** to dev (= live) with `--dry-run` first; then P0.2 and P0.4 per-brand.
4. **Restore** the VettingStrip item and the full homepage FAQ Q1 once Pluchi is delisted and Isharya is live.
5. **In parallel:** brand outreach emails; P1.1 data re-check pass; recruit and run the comprehension test; mockup + `/ux-design panel`.
6. **P1 build:** P1.2 to P1.12. P1.9 and P1.12 (JSON-LD fixes) can ship independently and early; they don't depend on the mockup.
7. **Measure:** baseline window starts at P0 ship; report at 4 weeks with the volume caveat.
8. **P2:** only if unblock conditions are met.

**Production (when the prod Sharetribe environment exists):** run the exporter, then `NODE_ENV=production node scripts/seed-brand-profiles.js --dry-run`, then the real run; verify `brandUsShipping` on 3 prod brand profiles; confirm Pluchi is not in the prod `configBrands.js` map. Added to `dev-to-production-migration-prd.md` §3d.

**Rollback:** copy changes revert with the PR. Data: re-seed with `brandUsShipping: null` for every brand, which drops all surfaces to the neutral "no data" copy (never the old false claims).

---

## 10. Out of Scope / Future Considerations
- Landed-cost calculator and duty estimates (would need HS codes and per-product data).
- "Duties included" filter or sort (requires copying data onto listings via `create-listings.js`).
- Price display changes to address price vs India.
- Brokered DDP via a logistics partner (Xportel, TODO F-013 item): would change what brands can offer, not what Mela displays.
- Delivery-time display (not collected; Neha's "vague shipping estimates" trust signal remains open).
- Fixing `CertificationBadge` tooltips for touch (reuse P1.4 when done).

---

## 11. Review Log (2026-10-06)

All three reviews ran on the draft and are folded in above.

**/dev-lead** (pipeline, schema, structured data). Complexity medium, scope M.
- Converting INR at render would break SSR/client parity (live rate is browser-only, SSR falls back to 1/83) and break FAQ/JSON-LD equality → convert at export (P1.1).
- No listing-page code reads the author's profile publicData yet → spike first (P0.2).
- `saved_listing_toggle` from grid cards may lack brand data → `null`, not `unknown` (P1.11).
- Delisted brand pages stay reachable → 404 `/brands/pluchi`, noindex `/u/:id` (P0.8).
- Use one helper module, not one big ICU select; `ProfilePage.js` must pass a schema array (P1.2, P1.8).

**/ux-design** (placement, mobile).
- Brand grid scrolls infinitely, so "after the grid" can't be reached → section moved above All Products, plus a hero anchor link (P1.6, P1.7).
- On desktop the DDP chip is far from the price → line 2 adds "Duties included." on desktop (P1.2).
- "Two lines" clarified as 2 logical / 3 visual; ⓘ hit area 24 × 24px; popover never under the sticky bar (§5).
- Trust sheet items drop the repeated brand name (heading carries it); Continue stays visible at 375 × 667 (P1.5).

**/uxr** (copy, personas, evidence).
- Example passages said "from India" without data → removed; origin only from `shipsFrom` (Appendix A).
- F-013 citation overstated (she didn't say the charge came at the door) → softened (§1).
- Test design: open total-cost task before any duty question; add "tariffs" and "delivery company" variants, a brand-neutral unknown variant, a line 1 check, and a non-diaspora participant (§7 Research).

**Mobile mockup** (`nimbalyst-local/mockups/international-shipping-transparency-mobile.mockup.html`, line counts measured in Chrome).
- `flat_rate_free_over_threshold` had no template for an unknown fee (Vilvah) → fallback added (P1.2).
- Unknown duties plus unknown shipping cost took 4 visual lines (Masilo) → one merged sentence (P1.2).
- Brand named once per block, second sentence uses "It" (copy rules).
- Brand page section is about 440px tall → options and recommendation for the panel (P1.7). Expanded trust sheet not measured (P1.5).

**/ux-design panel** (P1 gate, 2026-10-06; mockup updated and measured in Chrome at 375px).
1. Brand page section height: passage always visible, FAQ collapsed (382px, down from 438); no "Read more" (P1.7).
2. Placement kept, after Featured and `BrandOccasionModule`; cross-brand shipping page escalated (P1.7).
3. "US cards accepted" removed from the brand hero; on the trust sheet only where checked (P1.5, P1.6, §8 Q4).
4. "Duties included" chip kept with guardrails: no grid cards, no sort or filter input, `duties_type` split, brands told in outreach (P1.3).
5. Mobile estimate line kept: grid cards already show the INR figure (§1 correction).
6. Line and pronoun rules kept; the line limit becomes a 100-character unit test with a drop-the-threshold fallback (P1.2).
7. Duty FAQ openers per state; "usually" dropped; "Yes, at checkout." for Vilvah-type brands (P1.7).
8. Expanded trust sheet measured: Continue stays visible, no spare room; keyboard not checked (P1.5).
- New finding: at 375 × 667 the shipping line loaded under the sticky bar while the estimate line was visible. **Owner decision (2026-10-06): shipping and duties come directly after the price, then the estimate** (P1.2). Live page check still required.
- Copy fixes: Appendix A Nicobar ("Shipping is" broke the brand-as-subject rule) and Ankid ("check the total at checkout", flagged by /uxr) passages.

**Stage 3 build and data review (2026-10-07 to 2026-10-08).**
- Built in web-client `79b74ee0c` (P1.2 to P1.8), `fc2f5de1e` (copy), `b63597074` (possessives), branch `feat/us-shipping-stage3`, unmerged. Real browser checks were desktop 1420px plus a 375px iframe for layout only; the first load fold at 375 x 667 puts the shipping line's second visual line and the info icon partly under the sticky bar for Fizzy Goblet (photo height decides). No real phone, no VoiceOver.
- Copy decisions: "Since August 2025 ... orders of any value" removed everywhere (owner, 2026-10-08). Duties stay disclosed: the 2026 US-India framework cut the reciprocal rate (18% in Feb 2026), it did not zero duties, so the DDU and unknown wording is unchanged apart from the date clause.
- Data decisions: a flat fee is exported only when the brand's own policy states it; a rate seen on a few test carts is not (Ankid, Gully Labs, Tarinika, The Alternate India became calculated at checkout; Saphed's empty-cart "free" removed; Ankid duties set to DDU from its delivery page). Where the policy page and checkout disagree, checkout wins and the gap is recorded in `us_policy_mismatch` in `shopify_brands.py` for brand outreach (Daughters of India, Isharya, ChooseKind, Polite Society, Vilvah, Suta). Committed in Mela-scrapper-integrations `9621037`.
- Seeded to dev (the live site) 2026-10-08: 18 profiles, Isharya held back (listings still link to isharya.com), production not seeded. *(Isharya seeded 2026-10-09 after the repoint was verified; production still not seeded.)*
- Still open: flat fees for House of Chikankari, The Nesavu, Kaunteya, Polite Society and Little Muffet rest on cart tests with no stated policy rate (re-test with a one item and a heavy cart); Daughters of India ships from Australia and USA warehouses, outside the `shipsFrom` vocabulary; sales tax at checkout not in the copy; "Supper Bottoms" (profile display name) and "House Of Chikankari" (listing `publicData.brand`) are data typos.

**Not yet done (required before build):** the desktop 1440px adaptation and loading states. *(The fold check and the trust sheet keyboard check both passed on 2026-10-09.)*

---

## 12. Follow-up queue *(added 2026-10-11)*

Work top to bottom, one item open at a time. An item closes only after an API or live check, recorded in its Done when cell. Ask before any live write (seeding dev is the live site) and before Console or GTM changes.

| # | Item | PRD ref | Gate | Done when |
|---|------|---------|------|-----------|
| Q1 | Bring the Build Status table, TODO and PRD_TRACKER up to date | Build Status | Owner yes on mela-docs | ✅ Done 2026-10-11 |
| Q2 | Fix `ProfilePage.duck.js:273`: `showUserError` is called but never defined, so an unknown `/brands/:slug` throws in SSR | P0.8 prerequisite | Code only | An unknown slug returns a 404 in SSR |
| Q3 | Delist Pluchi: close its listings, remove it from `configBrands.js` (dev block), 404 `/brands/pluchi`, noindex `/u/:id`; add "us_shipping must not be none" to the `shopify_brands.py` ACTIVATION CHECKLIST | P0.8 | **Postponed by owner (2026-10-11).** Interim: brand page noindexed, out of sitemap (`8b709f839`) | API shows 0 published Pluchi listings; curl shows the 404 and the noindex |
| Q4 | Delete the hosted `Page.schemaDescription` and `LandingPage.schemaDescription` overrides | P1.12 | Owner, in Console | ✅ Done 2026-10-19: curl of `/` and `/brands` shows the en.json description in the WebSite JSON-LD and neither key in the hosted set. Same session: hosted `TopbarSearchForm.placeholder` deleted 2026-10-20 (live now shows the en.json text, which says "Indian"); hosted `ListingPage.aboutProviderTitle` ("About the listing author") kept, owner undecided |
| Q5 | Replace the homepage card claims and the missed shipping claim: `VettingStrip.cards`, TrustAssurance tiles (cards, "Ships Directly to the US", "Verified Indian Brands"), homepage FAQ Q2 (visible and FAQPage JSON-LD). `BrandsPage.description` already had no card claim (`c04905e42`) | P0 copy, TODO 2026-10-06 | Owner approved the copy 2026-10-20; no hosted overrides for these keys | 🟡 Built in web-client `2339fab21` on main (2026-10-20, unpushed): copy in en.json, FAQ reads the same key, banned-phrase tests, full suite green. Close after a live curl shows no card verification claim |
| Q6 | GTM/GA4 `duties_type`: DLV, parameter on `brand_clickout`, `listing_view` and `saved_listing_toggle`, event-scoped dimension "Duties Type" | P1.11 | **Postponed by owner (2026-10-20).** Setup steps were given in session 2026-10-11 | DebugView shows `ddu` for Fizzy Goblet and `ddp` for Banjaaran Studio on all three events |
| Q7 | Data gaps, each from a cited source: `us_shipping_checked` for the P1.1 re-check brands; Banjaaran, Nicobar, Daughters of India and Hemant & Nandita `us_duties_collected`; Kaunteya threshold currency; Isharya `checkedAt` after its policy re-read | P1.1, P1.10 | A source per field, never a guess | Export has no fail-closed brand without a recorded reason |
| Q8 | Flat-fee re-tests: House of Chikankari, The Nesavu, Kaunteya, Polite Society, Little Muffet, plus Isharya's second cart. Checkout wins: a fee shows only if a one-item cart and a heavy cart charge the same rate, else calculated at checkout and the gap goes in `us_policy_mismatch` | P1.1, §8 | Owner runs the carts | One `shopify_brands.py` edit, one export, one dry run, one seed (with Q7) |
| Q9 | Isharya prices (stale INR values, e.g. abakka-statement-earrings about $138 on Mela vs $67 on isharya.co). Check first: ingester logs "Store currency: USD", HTTP 429 handling, `--all-updated` syncs rows whose currency changed. Then rescrape, `update_classified_products.py`, `create-listings.js`. The scraper reads only the first variant price | Pipeline | Dry run, then live write | The example listing shows the isharya.co price |
| Q10 | Merge `data/isharya-repoint-to-isharya-co` after Q9 (may conflict). Confirm the www.isharya.com CSV rows are gone. Reopen the 35 closed listings only if isharya.co now carries their handles | Pipeline | Merge | CSV and API agree |
| Q11 | Outreach drafts to the brands with unknown duty terms (Masilo, Aagghhoo, Baby Forest, ChooseKind, The Alternate India, Ankid; Pluchi only if not delisted): who pays US duties, US returns, where US orders ship from, how Mela shows duty terms | P1 dependency | Drafts only, never sent | Drafts saved in mela-docs |
| Q12 | Five-person copy test as a post-launch check: session script and screenshot set from the live pages | §7 Research | None | Script and shot list written |
| Q13 | Production seed steps in `dev-to-production-migration-prd.md` §3d | P0.9 | Owner yes on mela-docs | Steps documented; nothing seeded |

---

## Appendix A: Example passages (40 to 60 words)

Generated from templates; shown here to size the copy and check tone. Origin ("from India", "from a US warehouse") appears only when `shipsFrom` is set; it is known for 3 brands only (uxr review caught an earlier draft stating "from India" without data). Numbers come from the 2026-10-04 notes and must be re-checked where P1.1 says so.

**Nicobar (DDP, USD, threshold)** (41 words)
> Nicobar ships to US addresses for $30 per order, free on orders over $150. Nicobar includes US import duties in its prices, so nothing is due when your order arrives. You pay on Nicobar's own store, which sets the final cost.

**House of Chikankari (DDU, INR, flat)** (53 words)
> House of Chikankari ships to US addresses for about $34 per order. Its prices don't include US import duties: the courier collects them before delivery. You pay on House of Chikankari's own store, which sets the final cost. Mela links to House of Chikankari's store and does not sell, ship or collect duties.

**Masilo (unknown duties, calculated shipping)** (45 words)
> Masilo ships to US addresses. Its checkout shows the shipping cost. Masilo hasn't confirmed whether its prices include US import duties. You pay on Masilo's own store, which sets the final cost. Mela links to Masilo's store and does not sell, ship or collect duties.

Passages under 40 words get a fixed sentence about Mela's role (a longer one under 27 words), so every state stays at 40 to 60 words. Names ending in "s" take "'" not "'s" (Gully Labs' store).

## Appendix B: Brand data snapshot (from `shopify_brands.py`, checked 2026-10-04)

| Brand | Live? | Duties | Method | Fee | Free over | Notes for display |
|-------|-------|--------|--------|-----|-----------|-------------------|
| Masilo | Live | unknown | calculated | — | — | Outreach |
| SuperBottoms | Live | DDU | calculated | — | — | |
| Pluchi | Live | unknown | none | — | — | Delist (P0.8) |
| Aagghhoo | Live | unknown | calculated | — | — | Outreach |
| Baby Forest | Live | unknown | calculated | — | — | Outreach; high rates ($51 to $116) |
| ChooseKind | Live | unknown | calculated, free over | — | $150 | Outreach; threshold re-check |
| Gully Labs | Live | DDP | flat | ₹6,000 (~$68) | — | |
| The Alternate India | Live | unknown | flat | ₹2,000 (~$23) | — | Outreach |
| Banjaaran Studio | Live | DDP | free | — | — | |
| Fizzy Goblet | Live | DDU | flat, free over | $15 | $100 | |
| Tarinika | Live | DDU | flat, free over | $7.99 | $99 | Ships from US or India |
| Isharya | Live | DDU | flat, free over | $20 | $250 | Blocked on repoint; re-check |
| Vilvah Store | Live | DDP (at checkout) | flat, free over | re-check | $69 | Re-check; conflicting policy |
| Nicobar | Live | DDP | flat, free over | $30 | $150 | Threshold re-check |
| The Nesavu | Live | DDU | flat | ₹3,487 (~$40) | — | |
| House of Chikankari | Live | DDU | flat | ₹2,950 (~$34) | — | F-013/F-015 brand |
| Kaunteya | Live | DDU | flat, free over | ₹4,500 (~$51) | ₹33,000 (~$350 to $375) | Threshold source currency INR |
| Polite Society | Live | DDU | flat | ₹2,500 (~$28) | — | Banner threshold contradicted by cart |
| Ankid | Live | unknown | flat | ₹2,500 (~$28) | — | Outreach |
| Suta | Next wave | DDU | flat, free over | $20 | unknown | |
| Little Muffet | Next wave | DDU | flat, free over | $20 | $200 | |
| Needledust | Next wave | DDU | flat, free over | ₹4,000 (~$45) | ₹20,000 (~$227) | Policy states $200 and $250 |
| Saphed | Next wave | DDU | free | — | — | Empty-cart test only |
| Daughters of India | Next wave | DDP | flat, free over | $12 (policy) | $380 | US warehouse; sales tax; fit decision |
| Hemant & Nandita | Next wave | DDP | calculated, free over | — | $199 | Ships from India or US |
