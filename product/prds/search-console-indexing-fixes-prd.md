# Search Console Indexing and Structured Data Fixes PRD

**Document Owner:** Product / SEO
**Last Updated:** 2026-12-04
**Status:** Releases 1 and 3 deployed; Release 4 built on branch `fix/canonical-leaks` (not merged); R2-2 open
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

## 3b. Release 3: sitemap hygiene *(added 2026-11-28, after an SEO panel review)*

**Why:** the sitemap must list only pages that answer 200, are indexable and have content. A 502 on the always-empty `sitemap-recent-pages.xml`, a cold listings build of about 18 s, and occasion pages missing from the sitemap are the gaps. Panel: technical SEO, large-catalog e-commerce SEO, Google sitemap guidelines.

**Requirements**
- **R3-1 Occasion pages in the sitemap, only when non-empty.** Add `/gifts` to `sitemap-default.xml`. Add `/occasions/:slug` only if a `listings.query` (perPage 1, same `pub_occasion` filter the page uses) returns at least one listing. Do not gate by season: an always-indexed URL ranks better ahead of a festival. Leave out `/occasions/gifting` if it duplicates `/gifts`.
- **R3-2 Empty occasion pages send `noindex, follow`.** `GiftingPage` uses the same "confirmed empty" rule as `isCategoryConfirmedEmpty` (not while loading or on error). This fixes a soft-404 pattern.
- **R3-3 Empty categories out of the sitemap.** `CategoryPage` already sends noindex for confirmed-empty categories. `sitemap-default.xml` must apply the same non-empty check, so it never lists a noindex page.
- **R3-4 Drop `sitemap-recent-pages.xml`.** Remove it from `sitemap-index.xml`, and let the route fall through to 404. Every CMS page has a fixed path already listed in the default sitemap.
- **R3-5 Listings sitemap never makes Googlebot wait.**
  - Warm it when the server starts (`app.listen` callback).
  - Concurrent cold requests share one build (an in-flight promise).
  - After the 6 h TTL, serve the stale copy and rebuild in the background.
  - Log a warning at 80% of the 10,000-listing cap.
- **R3-6 Bug fixes in `sitemapListings`.**
  - The 403 branch sends a response and then also calls `res.status(500)`, a headers-already-sent error. Add a `return`.
  - `Cache-Control` uses the 1-day `ttl` instead of `listingsTtl`.
- Brands are already correct: `getAllBrandSlugs` excludes noindex brands, and delisted brands are removed from the config.

**Not doing:** `lastmod` (no reliable modified time; `createdAt` would mislead), `priority`/`changefreq`, an image sitemap, filtered or chip URLs, `/s`, `/l/:id`, `/brands/:slug/:variant`, splitting the listings sitemap (not until close to 10,000), and relying on `Crawl-Delay` (Google ignores it).

**Acceptance criteria**
- [~] AC-R3-1 *(unit tests pass 2026-11-28; SSR curl not run)*: `sitemap-default.xml` contains `/gifts`. Every `/occasions/x` in it returns 200 with no `noindex` and has at least one listing (unit test with a mocked SDK, plus SSR curl).
- [x] AC-R3-2 *(unit tests: sitemap filter + `isGiftingConfirmedEmpty`; page render not tested)*: an occasion with zero listings is absent from the sitemap, and its page renders `noindex, follow` (unit tests).
- [x] AC-R3-3 *(unit test)*: a category with zero listings is absent from the sitemap (unit test).
- [x] AC-R3-4 *(unit tests: index children, route falls through to `next()`; live 404 to check after deploy)*: `sitemap-index.xml` lists exactly two children (default, recent-listings). `/sitemap-recent-pages.xml` returns 404.
- [x] AC-R3-5 *(unit tests: 5 concurrent calls = 1 build; stale served with Age > TTL, then rebuild)*: 5 concurrent cold calls trigger one listings build (page 1 queried once). After the TTL, a request gets the stale body at once and a rebuild runs in the background (unit tests). The warm-up runs at server start and its errors are caught.
- [x] AC-R3-6 *(unit test)*: a mocked 403 from `listings.query` returns one empty urlset, with no second response and no 500. The listings `Cache-Control` max-age is 21600.
- [ ] AC-R3-7 (owner, after deploy): resubmit `sitemap-index.xml` in Search Console, remove the old `sitemap-recent-pages.xml` entry, 0 errors.

---

## 3c. Release 4: canonical leaks *(added 2026-12-04)*

**Trigger:** On about 2026-12-03, Search Console sent an alert: "Duplicate, Google chose different canonical than user." It affects **1 page**.

**What happened:** Google chose the old address of a Nicobar socks listing as the page's official ("canonical") address:

| | Address |
|---|---|
| Ours | `/l/cotton-socks-for-women-free-size-nicobar/6a45cb36-…` |
| Google's pick | `/l/6a45cb36-…` |

Until Release 1 (2026-11-27), our own site named that old address as official. Now it permanently redirects (301) to the new one. Google crawled the new page on 2026-11-30 but kept its earlier choice. Google says it can keep old groupings for up to two weeks.

**Checks done 2026-12-03:**
- 25 random sitemap listings: each slug URL returns 200 and names itself as canonical, and each old `/l/{id}` returns a 301 to it.
- The site's own pages contain no links to `/l/{id}`.
- Another listing (a Tarinika necklace) has already moved: Google indexed its new address.

**No code fix is needed for the alert.** The review did find three small leaks.

**Requirements**
- **R4-1 Turn off the Render copy of the site (owner, in Render).** `discoveronmela.onrender.com` serves every page with 200. Search Console lists it as a page that led Google to the socks listing. Fix: in Render, open the service's Settings, go to Custom Domains and set Render Subdomain to Disabled; requests to it then get a 404. No code change. Before switching, confirm that no login callback or webhook uses that hostname.
- **R4-2 No trailing slash in canonicals.** `/categories/Fashion/` used to name itself canonical, so Google saw two versions of each page. `Page.js` now drops a trailing slash from every canonical and `og:url`, except the root `/`, and keeps the query string. `canonicalRoutePath` is unchanged, because analytics uses it.
- **R4-4 Trailing-slash URLs redirect (added 2026-12-05).** A GET or HEAD request for a path ending in `/` (not the root) gets a 301 to the same path without it, with the query string kept. `/api`, `/.well-known` and `/static` are skipped, and a path such as `//evil.com/` is never redirected. Google recommends a redirect over a canonical tag alone. Built in `server/trailingSlash.js`.
- **Category page 2: no change needed (checked 2026-12-05).** Category pages have no page 2: they show one fixed set of products and no page links, and the app ignores `?page=`. So `/categories/Fashion?page=2` is the same page as `/categories/Fashion`, and pointing its canonical there is correct. If category pages ever get real page links, each page should name itself as canonical.
- **R4-3 The homepage canonical ignores query strings.** `/?ref=1` used to name itself canonical. The homepage now always declares `https://www.shopatmela.com/`.

**Open question: Soft 404 (1,989 pages, last crawled 2026-12-01)**
- The visible examples are old `/l/{id}` addresses.
- For one of them, Google reports that its 2026-12-01 fetch succeeded and that the page named its *old* address as official. After Release 1, that should not happen.
- We sent requests to 8 of these addresses, two of them as Googlebot. Every one redirected to a full, in-stock product page.
- Possible causes, none proven: Google showing old data, or a short outage during the crawl.
- **Next check:** run Search Console's "Test Live URL" on 3 of them, and read the Render logs for Googlebot requests to `/l/{id}` on 2026-12-01. Write code only if these show a fault.
- Don't click "Validate fix" on Soft 404 until the cause is known.
- Don't click it on "Alternate page with proper canonical" either: that status is usually expected. Some entries, like `/gifts?price=0,50`, are correct.

**Watch:** 1,506 of 7,390 sitemap listings share their name-slug with another listing; for example, 13 listings are "Creative Play Toy for Baby Choosekind". They have different IDs, so their URLs differ, but Google may treat near-identical pages as duplicates. The fix is better listing titles in the scraper, which needs its own plan.

**Acceptance criteria**
- [x] AC-R4-2 *(unit tests and local server, 2026-12-04)*: `/categories/Fashion/`, `/gifts/` and `/brands/` declare canonicals without the trailing slash. `/` keeps its slash.
- [x] AC-R4-3 *(unit test and local server, 2026-12-04)*: `/?ref=1` and `/?utm_source=x` declare `/` as canonical.
- [x] AC-R4-4 *(local server, 2026-12-04)*: listing pages are unchanged. A slug URL returns 200 with its own canonical, and `/l/{id}` returns a 301.
- [x] AC-R4-6 *(13 server unit tests and a local server, 2026-12-05)*: `/categories/Fashion/` → 301 `/categories/Fashion`; `/brands/?utm_source=x` → 301 `/brands?utm_source=x`; `/`, `/?ref=1` and `/robots.txt` → 200; `//evil.com/` → 404, not a redirect.
- [ ] AC-R4-1 (owner): `curl -I https://discoveronmela.onrender.com/` returns 404.
- [ ] AC-R4-5 (owner, around 2026-12-17): the socks listing has left the "Google chose different canonical" report, or the report has not grown.

---

## 4. Acceptance Criteria

**Release 1**
- [x] AC-1: A listing page's `<link rel="canonical">` and `offers.url` are the slug URL (unit test, both listing layouts). *(2026-11-27, `ListingPage.schema.test.js`)*
- [x] AC-2: `GET /l/{id}` → 301 to `/l/{slug}/{id}` with the query string kept; `GET /l/{wrong-slug}/{id}` → 301 to the current slug (SSR curl). *(2026-11-27, local SSR on a fresh build: `/l/{id}?utm…` → 301 to the slug URL with the query kept; `/l/old-title/{id}` → 301; slug URL → 200 with matching canonical and `offers.url`.)*
- [x] AC-3: Every `<loc>` in the listings sitemap has a slug and returns 200 (unit test, plus a curl sample of 5). *(2026-11-27: unit tests; local sitemap 7,390 `<loc>`, all slug form; 5 sampled across the file all 200.)*
- [ ] AC-4: The homepage JSON-LD contains no `Product` node without `offers` (unit test). Rich Results Test on `/` shows no Product snippet errors. *(Unit test passes; Rich Results Test after deploy.)*
- [x] AC-5: `/brands/doesnotexist`, `/categories/nope`, `/occasions/nope`, `/l/not-a-uuid` → 404 (SSR curl); a known occasion still renders 200. *(2026-11-27 local SSR: `/brands/doesnotexist`, `/brands/pluchi`, `/categories/nope`, `/occasions/nope`, `/occasions/toString`, `/l/not-a-uuid` → 404; `/categories/Fashion`, `/occasions/wedding`, `/occasions/diwali`, `/gifts`, `/` → 200. Note: the local server ran without `REACT_APP_ENV=development`, so its brand map is empty and every `/brands/:slug` 404s locally; check a real brand page returns 200 after deploy.)*
- [ ] AC-6: A simulated listing API 5xx/429 on SSR → 503 with `Retry-After` and `X-Robots-Tag: noindex` (unit test of the server branch, or SSR curl with the API unreachable). *(Unit tests pass for 429/500/503. The server's 503 branch fired in local SSR (a malformed id returned 503 before the 404 fix); the `Retry-After` and `X-Robots-Tag` headers were not captured.)*
- [x] AC-7: A closed listing's Offer is `OutOfStock`; a listing with no price emits no Product node (unit tests). *(2026-11-27)*
- [x] AC-8: Existing tests still pass: no `audience`, no `shippingDetails`, seller is the brand. *(2026-11-27: full client suite in band 188/188 suites, server suite 15/15.)*

**Release 2**
- [x] AC-9: `/brands/{slug}?x=1` canonical is `/brands/{slug}`. *(Already true: `ProfilePage.js` passes a query-free `brandCanonicalUrl`. Verified in code, no new change.)*
- [ ] AC-10: `/l/{slug}/{id}/anything` → 404 for an anonymous request. *(Not done: restricting the route to `:variant(draft|pending-approval)` breaks link building, because this repo's path-to-regexp v8 does not accept regex params. Needs explicit routes per variant; low priority.)*

---

## 5. Merchant listings: shipping and returns

**Decision 2026-11-28: the two warnings stay, permanently.** Google's merchant listing docs say only pages where a shopper can buy are eligible: "not pages with links to other sites that sell the product." Mela's product pages link out to brand stores, so they can't get merchant listings, and `shippingDetails` / `hasMerchantReturnPolicy` would earn nothing. Product snippets (the eligible experience) don't need them. Full reasoning and the kept design are in `international-shipping-transparency-prd.md` P2.1.

- Don't run Validate fix on the Merchant listings warnings; they won't clear.
- **Never** add these fields with made-up or brand-average values, or as Organization-level markup (that would claim Mela ships and accepts returns).

---

## 6. Measurement and rollout

After deploy (owner):
1. Confirm production is on the new build.
2. Search Console: resubmit `sitemap-index.xml`.
3. "Validate fix" on Product snippets, Soft 404, Alternate page with proper canonical, and Page with redirect. **Not** on the 404 bucket: those 404s are correct.
4. URL Inspection live test on 5 samples: a listing slug URL, `/l/{id}`, a bad brand slug, a closed listing, the homepage. Check that Google's selected canonical equals the declared one.
5. **Sitemap 502 on `sitemap-recent-pages.xml` (reported 2026-11-28):** re-fetched 2026-11-28 and it returned 200 in 0.3 s, with a valid but empty `<urlset>`. The app's own error path returns 500, never 502. A 502 comes from Cloudflare or Render when the origin isn't answering, most likely during the 2026-11-27 deploy restart. Action: resubmit the sitemap in Search Console. Optional cleanup: this sitemap is always empty, because every CMS page is on a fixed path, so it could be dropped from the sitemap index.
6. Expect movement over 2 to 8 weeks. 404s may rise briefly, then age out. "Page with redirect" won't reach zero: `/l/{id}` is now an intended 301.

---

## 7. Build Status

| Item | Status | Notes |
|---|---|---|
| R1-1 to R1-5 | ✅ Deployed | merged to main and deployed by the owner 2026-11-27. Production spot-checks pass (301, 200, 404). AC-4 and AC-6 post-deploy checks still open |
| R2-1, R2-2 | 🟡 R2-1 done (already true); R2-2 open | see AC-10 |
| R2-3 | 🔲 Later | content work |
| R3-1 to R3-6 | ✅ Deployed | web-client `484357b01`, merged and deployed by the owner. Production checked 2026-12-03: 2 sitemaps in the index; recent-pages returns 404 |
| R4-1 | 🔲 Owner | turn off the Render subdomain |
| R4-2 to R4-4 | 🟡 On local main, not pushed | web-client `67069d638` (canonicals) and the trailing-slash 301 commit (2026-12-05). Client 213/213 suites, server 18/18; checked on a local server |
| Soft 404 on old `/l/{id}` | 🔍 Investigating | see §3c |
| §5 shipping P2.1 | ⛔ Won't do (v1) | pages link out, so not eligible for merchant listings (2026-11-28) |
