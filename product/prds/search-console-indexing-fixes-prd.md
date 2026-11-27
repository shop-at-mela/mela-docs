# Search Console Indexing and Structured Data Fixes PRD

**Document Owner:** Product / SEO
**Last Updated:** 2026-11-27
**Status:** Ready: Release 1 and Release 2 items R2-1, R2-2 in build
**Priority:** P0: Google is spending its crawl on redirects and empty pages instead of products
**Related PRDs:** `seo-aeo-category-brand-pages-prd.md` (bad-slug 404s, `/u/:id` redirect), `international-shipping-transparency-prd.md` (P2.1 `shippingDetails`), `dev-to-production-migration-prd.md` (www root URL, sitemap)

---

## Executive Summary

**Feature:** Give every product exactly one indexable URL, return honest status codes for missing and broken pages, and remove structured data that Google marks invalid.
**Surfaces:** listing pages `/l/:slug/:id`, the listings sitemap, the homepage JSON-LD, brand pages `/brands/:slug`, category pages, occasion pages, and server-side rendering status codes.
**Business objective:** Mela's discovery depends on search and AI answer engines finding product and brand pages. Today Google reports more pages it won't index than pages it will.

**Primary success metrics (Google Search Console):**
- "Page with redirect" and "Alternate page with proper canonical" fall as listing URLs consolidate.
- "Soft 404" falls toward zero.
- Product snippets: 0 invalid items.
- Indexed pages rise.

---

## 1. Problem Statement

### Search Console report (2026-11-27)

| Report | Issue | Count / severity |
|---|---|---|
| Product snippets | Either "offers", "review", or "aggregateRating" should be specified | Invalid items |
| Merchant listings | Missing `hasMerchantReturnPolicy` (in offers) | Non-critical |
| Merchant listings | Missing `shippingDetails` (in offers) | Non-critical |
| Merchant listings | Invalid object type for field `audience` | Non-critical |
| Not indexed | Alternate page with proper canonical tag | 3,622 |
| Not indexed | Page with redirect | 3,584 |
| Not indexed | Not found (404) | 2,330 |
| Not indexed | Soft 404 | 1,945 |
| Not indexed | Excluded by noindex | 1,493 |
| Not indexed | Blocked by robots.txt | 16 |
| Not indexed | Server error (5xx) | 8 |
| Not indexed | Discovered, currently not indexed | 3,002 |
| Not indexed | Crawled, currently not indexed | 2,166 |

### Root causes (verified in code and on the live site, 2026-11-27)

1. **Canonical loop on every listing.** The canonical tag on `/l/:slug/:id` points to `/l/:id` (`web-client/src/util/routes.js` `canonicalRoutePath`), the listings sitemap lists `/l/:id` (`server/resources/sitemap.js`, about 7,390 URLs), and `/l/:id` answers with a **302** to `/l/:slug/:id` (`ListingPageCarousel.js`, `server/index.js` `res.redirect`). Google is told the canonical is a URL that redirects back to a page declaring it canonical. This drives the "Page with redirect" and "Alternate page" buckets, which match the listing count. Live: `GET /l/6ae61ea0-…` → 302 → slug URL → 200 with `canonical=/l/6ae61ea0-…`.
2. **Invalid Product on the homepage.** `MelaHomePage.js` emits `Store → hasOfferCatalog → Offer → itemOffered: Product {name, category}` three times. These placeholder Products have no offers, review or rating. Listing Products always include `offers`.
3. **Soft 404s.**
   - Unknown or delisted brand slug: `ProfilePage.duck.js` calls `showUserError`, which is not defined. The ReferenceError is swallowed by `server/dataLoader.js`, and the page renders an empty 200. Live: `/brands/pluchi`, `/brands/doesnotexist` → 200.
   - Unknown category: `CategoryPage.js` returns `null` (200).
   - Unknown occasion: `/occasions/:slug` renders generic copy for any slug (200).
   - Listing errors other than 404 (invalid id, rate limit, API 5xx) render `ErrorPage`/`LoadingPage` with 200 and `index, follow`.
4. **Offer integrity.** Listings without a stock record are marked `InStock` even when the listing is closed. If the server-side INR→USD rate fetch fails (1.5 s timeout, deliberately no fallback rate), the Offer is emitted without `price` or `priceCurrency`.
5. **`audience`:** removed in web-client `72fb90b6a` (2026-10-06). The warning comes from older crawls and will clear on re-crawl.
6. **`shippingDetails`, `hasMerchantReturnPolicy`:** deliberately omitted (see §5).

### Expected and harmless
- **404 (2,330):** listings deleted as brand catalogues are re-harvested, and search pages past page 20. These are correct 404s.
- **noindex (1,493):** closed listings, `/s` search pages and empty categories are noindexed on purpose.
- **robots.txt (16):** checkout, draft and edit paths are blocked on purpose.
- **5xx (8):** render-slot overload (503) during crawl spikes. Monitor.

---

## 2. Goals and Non-Goals

### Goals
- One canonical, 200, indexable URL per open listing: `/l/:slug/:id`.
- The sitemap lists only URLs that return 200 and are indexable.
- Missing things return 404, temporary failures return 503, and nothing returns an empty 200.
- No structured data node that Google marks invalid; no Offer without a price.

### Non-goals
- No `shippingDetails`, `hasMerchantReturnPolicy`, reviews or ratings in this PRD (§5).
- No 301 of deleted or closed listings, or delisted brands, to the homepage or `/brands`. Google treats irrelevant redirects as soft 404s.
- No robots.txt blocks on `/l/` or error URLs; Google needs to see the 404s and noindex tags.
- Making listing pages richer (breadcrumbs, related items, crawlable pagination) is R2-3, later.
- 410 for permanently removed listings: deferred until it is clear whether closed listings ever reopen.

---

## 3. Requirements

### Release 1 (P0: ship together)

**R1-1. Slug URL is canonical.**
- A listing page's canonical is `https://www.shopatmela.com/l/{slug}/{id}`, where `slug = createSlug(title)` of the current title. `offers.url` in the Product JSON-LD uses the same URL.
- `/l/:id` returns **301** to `/l/{slug}/{id}`, keeping the query string (UTM attribution).
- A wrong or old slug (`/l/old-title/{id}`) returns **301** to the current slug URL.
- Draft and pending-approval variants are unchanged.
- All other redirects stay as they are (302).

**R1-2. Sitemap lists slug URLs.**
- The listings sitemap emits `/l/{slug}/{id}` for published listings, built from a paginated listings query with titles and the same `createSlug`.
- Cache for 6 hours instead of 24.
- No `lastmod` (no reliable per-listing timestamp).
- Must ship with R1-1 so the sitemap never lists redirects.

**R1-3. Homepage structured data.**
- Remove `Store`, `OfferCatalog` and the placeholder `Product` nodes from `MelaHomePage.js`.
- Keep `WebPage` (description "A curation of independent Indian brands…") and `FAQPage`.
- Organization and WebSite keep coming from `Page.js`.

**R1-4. Status codes.**
- Unknown or delisted brand slug → 404 (`NotFoundPage`). Fix the undefined `showUserError` with a real reducer action.
- Unknown category slug → 404.
- Unknown occasion slug (not in the occasion or gift-occasion values, and no curated copy) → 404. Known occasions keep the generic template.
- Listing fetch errors with status 400 (invalid id) → 404.
- Listing fetch errors that are temporary (429, 5xx, network) and server-side data that never loaded → **503** with `Retry-After: 300` and `X-Robots-Tag: noindex`.

**R1-5. Offer integrity.**
- A closed listing's Offer says `OutOfStock`; it stays a 200 with `noindex` as today.
- If no price is available, omit the Product JSON-LD block entirely rather than emit an Offer without a price. The no-fallback-rate rule stays.

### Release 2 (P1)

**R2-1.** Brand page query variants (`/brands/:slug?…`) canonicalise to the bare `/brands/:slug`. *(Verify first: `ProfilePage` already passes a query-free `canonicalURL`.)*
**R2-2.** `/l/:slug/:id/<anything>` returns 404 for anonymous visitors instead of a 302 to login.
**R2-3 (later).** BreadcrumbList on listing pages, related items from the same brand and category, crawlable paginated links on brand and category pages.

---

## 4. Acceptance Criteria

**Release 1**
- [ ] AC-1: A listing page's `<link rel="canonical">` and `offers.url` are the slug URL (unit test, both listing layouts).
- [ ] AC-2: `GET /l/{id}` → 301 to `/l/{slug}/{id}` with the query string kept; `GET /l/{wrong-slug}/{id}` → 301 to the current slug (SSR curl).
- [ ] AC-3: Every `<loc>` in the listings sitemap has a slug and returns 200 (unit test, plus a curl sample of 5).
- [ ] AC-4: The homepage JSON-LD contains no `Product` node without `offers` (unit test). Rich Results Test on `/` shows no Product snippet errors.
- [ ] AC-5: `/brands/doesnotexist`, `/categories/nope`, `/occasions/nope`, `/l/not-a-uuid` → 404 (SSR curl); a known occasion still renders 200.
- [ ] AC-6: A simulated listing API 5xx/429 on SSR → 503 with `Retry-After` and `X-Robots-Tag: noindex` (unit test of the server branch, or SSR curl with the API unreachable).
- [ ] AC-7: A closed listing's Offer is `OutOfStock`; a listing with no price emits no Product node (unit tests).
- [ ] AC-8: Existing tests still pass: no `audience`, no `shippingDetails`, seller is the brand.

**Release 2**
- [ ] AC-9: `/brands/{slug}?x=1` canonical is `/brands/{slug}`.
- [ ] AC-10: `/l/{slug}/{id}/anything` → 404 for an anonymous request.

---

## 5. Merchant listings: shipping and returns

The two non-critical warnings stay for now, on purpose.

- **`shippingDetails`:** `international-shipping-transparency-prd.md` P2.1 already designs it and sets three unblock conditions:
  1. Seller = brand, passing the Rich Results Test. **Met** (P1.9, `getOfferSeller`, tested 2026-10-07).
  2. Price-accuracy check: for USD-priced brands, Mela's price within 2% of the brand's US store price on 10 listings per brand. INR-converted brands stay excluded. **Not done** (a data check, not code).
  3. `checkedAt` within 90 days. Checks ran 2026-10-04 and 2026-10-08, so valid until early January 2027.
  Shape: `OfferShippingDetails` with `shippingDestination` US and `shippingRate` from `brandUsShipping.feeUsd`, for flat-rate methods only (`free`, `flat_rate`, `flat_rate_free_over_threshold`). Brands with `calculated_at_checkout` get none. Never `deliveryTime` (not collected). Whether Google's schema supports a free-over threshold here is unverified.
  **Follow-up:** run the price-accuracy check, then build P2.1 for eligible brands.
- **`hasMerchantReturnPolicy`:** there is no per-brand return data (`us_returns` is an open question in the shipping PRD §8). Not added.
- **Never** add these fields with made-up or brand-average values to clear a warning.

---

## 6. Measurement and rollout

After deploy (owner):
1. Confirm production is on the new build.
2. Search Console: resubmit `sitemap-index.xml`.
3. "Validate fix" on Product snippets, Soft 404, Alternate page with proper canonical, and Page with redirect. **Not** on the 404 bucket: those 404s are correct.
4. URL Inspection live test on 5 samples: a listing slug URL, `/l/{id}`, a bad brand slug, a closed listing, the homepage. Check that Google's selected canonical equals the declared one.
5. Expect movement over 2 to 8 weeks. 404s may rise briefly, then age out. "Page with redirect" won't reach zero: `/l/{id}` is now an intended 301.

---

## 7. Build Status

| Item | Status | Notes |
|---|---|---|
| R1-1 to R1-5 | 🔲 In build | web-client feature branch |
| R2-1, R2-2 | 🔲 In build | |
| R2-3 | 🔲 Later | content work |
| §5 shipping P2.1 | ⛔ Blocked | price-accuracy check |
