# SEO & AEO — Category Pages + Brand Storefront Pages PRD

**Document Owner:** Product / SEO Team  
**Last Updated:** 2026-12-22  
**Status:** Partial — Category pages shipped with SEO schema; brand pages have canonical slugs, Organization schema and their own meta; breadcrumbs and product lists on brand pages not yet built. Shopper-question guide pages (§5C) and `/llms.txt` (§5D) added 2026-12-22; on 2026-12-23 both moved to their own PRDs (`guides-content-program-prd.md`, `llms-txt-prd.md`)  
**Priority:** High — Organic acquisition foundation  
**Related PRDs:** `brand-storefront-prd.md`, `brands-page-prd.md`, `technical/sitemap-prd.md`, `international-shipping-transparency-prd.md` (source of the `brandUsShipping` data the guides list), `homepage-faq-geo-signals-prd.md`

## Build Status Summary *(updated 2026-09-25)*

| Requirement | Status | Notes |
|-------------|--------|-------|
| Dedicated `CategoryPage` component (not SearchPage) | ✅ Shipped | `src/containers/CategoryPage/CategoryPage.js` (450 lines) |
| `BreadcrumbList` JSON-LD on category pages | ✅ Shipped | Confirmed in `CategoryPage.js` lines 138–141 |
| `CollectionPage` + `ItemList` JSON-LD on category pages | ✅ Shipped | Confirmed in `CategoryPage.js` lines 192–212 |
| Canonical URL on category pages | ✅ Shipped | `CategoryPage` uses `Page` component with canonical |
| Subcategory navigation pills on L0 pages | ✅ Shipped | `CategoryBreadcrumb` component + category pills |
| `/brands` directory (`BrandsPage`) | ✅ Shipped | `src/containers/BrandsPage/BrandsPage.js` (266 lines) with canonical URL + schema |
| `/brands/:brandSlug` → dedicated brand storefront | ❌ Not built | Route exists but renders `ProfilePage`, not a dedicated storefront with `Organization` JSON-LD |
| `Organization` JSON-LD on brand pages | ✅ Shipped | `ProfilePage.js` builds an `Organization` node with `@id` and `url` set to `/brands/:slug` (checked 2026-12-05) |
| `BreadcrumbList` on brand storefront pages | ❌ Not built | |
| `ItemList` JSON-LD for brand's products | ❌ Not built | |
| `<title>` + `<meta description>` per brand page | ✅ Shipped | Brand title includes the category, e.g. "Suta \| Indian Fashion Brand \| Mela", plus a brand description (live, checked 2026-12-05) |
| Brand slug canonical → `/brands/:brandSlug` | ✅ Shipped | Brand pages declare `/brands/:slug` as canonical, and `/u/:id` redirects there (checked 2026-12-05). The redirect is a 302 (temporary); a 301 would be the stronger signal, a small follow-up |
| Category pages in `sitemap-default.xml` | ✅ Shipped | 34 category URLs in the live sitemap (2026-12-05); empty categories are left out |
| Brand slugs in the sitemap | ✅ Shipped | 23 `/brands/:slug` URLs in `sitemap-default.xml`, not a separate `sitemap-brands.xml` (live, 2026-12-05). Noindex brands are left out |
| Editorial description + FAQ on category pages | ✅ Shipped | `CATEGORY_CONTENT` in `CategoryPage.js` expanded to self-contained 40–60 word paragraphs (rendered in the page header, satisfying the "first third" requirement); each category also gets one question-form `<h2>` + answer paragraph, mirrored as a `Question`/`Answer` JSON-LD node — rendered inside a **collapsed-by-default `<details>`/`<summary>` accordion after the product grid**, per this PRD's own §5A/§8C spec ("visible to user, not hidden," positioned near the bottom), not stacked in the header |
| Last-reviewed date (published/updated) on category pages | ✅ Shipped | Manually maintained "content last reviewed" date per category (`CATEGORY_CONTENT_LAST_UPDATED`), stored next to its copy and bumped by hand only when that copy changes (never derived from listing data). Passed to `Page`'s existing `published`/`updated` props → `article:published_time` / `article:modified_time`, plus a small visible "Last reviewed {date}" line in the header |
| Author/Organization byline on category pages | ✅ Shipped | Visible "Curated by the Mela team" byline (in the FAQ accordion, not the header — see note below) + `author`/`publisher` reference to the global Organization entity `Page.js` already injects (`@id: ${marketplaceRootURL}#organization`). No named author persona, no new entity |
| Google Rich Results Test passing | ⚠️ Not verified | Run after verifying schema output |
| Shopper-question guide pages at `/guides/:guideSlug` (§5C) | ❌ Not built | Added 2026-12-22; built under `guides-content-program-prd.md` (Wave 1 directory guides) |
| `/llms.txt` (§5D) | ❌ Not built | Live site returns 404 (checked 2026-12-22); specified in `llms-txt-prd.md` |

> **2026-12-22 update:** An AgentFirst agent-readiness audit of shopatmela.com (50/100) asked ChatGPT (with web search) and Gemini (model knowledge only, no web search) five shopper questions without naming Mela. ChatGPT named Mela in 3 of 5, ranked first twice. Gemini named it in 0 of 5. Gemini's zero is expected: `robots.txt` blocked Google-Extended until the 2026-12-18 change (web-client `7fd9fa88b`, now deployed). ChatGPT missed two questions that Mela's own data can answer: "Indian jewelry brands under $200 that ship to the US with free shipping over a certain amount" and "Can I use my US credit card to buy directly from Indian brands, and is there a directory of ones that ship here?" The audit also found no `/llms.txt`. This update moves "buying guides" out of §13 future scope into §5C, and adds `/llms.txt` as §5D. The audit's contact-form, scheduler, chat and agent-endpoint fixes are deliberately not taken up: they score a lead-gen site, not a shopping directory, and an agent endpoint for the catalogue would make Mela easier to skip.

> **2026-09-25 update:** A GEO (AI-answer-engine) audit of `/` and the `/categories/*` pages found gaps this PRD never specified: no published/last-updated date anywhere in the HTML and no authorship signal (byline or Person/Organization attribution). Added the two rows above, matching §7 checklist rows, and §9 acceptance criteria. The homepage's equivalent work is in `homepage-faq-geo-signals-prd.md`, which follows the date/authorship convention set here.
>
> **2026-09-25 correction:** the first implementation pass stacked the FAQ question/answer/byline directly in the page `<header>`, above the subcategory pills and product grid — a real deviation from this PRD's own §5A/§8C spec (FAQ as a collapsible accordion, positioned after the product grid) that a design/research review caught: on mobile, the stacked header roughly tripled in height (~130px → ~380px), pushing the first product off-screen on first load. Corrected to match the original spec: the description paragraph + a minimal "Last reviewed" line stay in the header (needed there for the first-third requirement); the FAQ question/answer and "Curated by the Mela team" byline moved into a `<details>`/`<summary>` accordion after the product grid, collapsed by default, with the question/answer text still present in the DOM at all times so it stays crawlable regardless of expand state.

**Overall:** Category page SEO is substantially built. Brand pages now have canonical slugs, Organization schema and their own meta (status table corrected 2026-12-05). Still missing on brand pages: `BreadcrumbList` and an `ItemList` of the brand's products.

---

## Executive Summary

**Feature:** Permanent, SEO-optimized category URLs and fully-instrumented brand storefront pages, optimized for both traditional search engines (Google, Bing) and AI answer engines (Perplexity, ChatGPT Search, Gemini).  
**Target URLs:**
- `/categories/:L0` — e.g., `/categories/baby-clothing`
- `/categories/:L0/:L1` — e.g., `/categories/baby-clothing/rompers`
- `/brands/:brandSlug` — e.g., `/brands/masilo`

**Target Users:** Diaspora parents actively searching for Indian baby products by category or brand name.  
**Business Objective:** Own the long-tail search surface for Indian baby product categories and brand discovery; build sustainable organic acquisition that doesn't depend on paid media.

**Primary Success Metrics:**
- Organic impressions on category + brand queries: **+200% in 6 months**
- Google Rich Result eligibility for brand pages: **>80% of brand pages**
- AI answer engine citations (Perplexity, Gemini): **trackable via referrer logs**
- `/categories/*` pages indexed by Google: **100% within 30 days of launch**
- Category page bounce rate: **< 55%** (vs ~70% on generic `/s` SearchPage)

---

## 1. Problem Statement

### Current State

The category and brand URL infrastructure exists in routing but is technically served as generic search pages with no SEO differentiation:

| Route | Component | Schema Type | Problems |
|-------|-----------|-------------|----------|
| `/categories/:level1/:level2?` | SearchPage | `SearchResultsPage` | Wrong schema type; no breadcrumbs; no editorial content |
| `/brands/:brandSlug` | SearchPage | `SearchResultsPage` | Wrong schema type; no Organization entity; no brand content |
| `/u/:id` | ProfilePage | None documented | UUID-based URL — not indexable under human-readable slug |

**The `/brands/:brandSlug` route currently renders SearchPage.** A user visiting `/brands/masilo` sees a filtered product grid with no brand story, no certifications, no founder narrative — just a product list with a tab title. This is not a brand storefront; it's a search results page with a pretty URL.

**Category pages have no editorial content.** `/categories/baby-clothing` ranks as well as `/s?pub_categoryLevel1=baby-clothing` from Google's perspective because they render identical DOM. There is no H1 introducing the category, no descriptive text, no FAQ — nothing to differentiate the URL from a parameterized search.

### User Pain Points

- A parent searching "organic baby rompers India" lands on a product grid with no context — no trust signal that this is a curated category, not a generic search.
- A parent researching Masilo specifically lands on a filtered product list — no founder story, no certifications summary, no "why Masilo" narrative. The brand storefront PRD requirements are fully unimplemented at the `/brands/:brandSlug` URL.
- AI assistants (Perplexity, ChatGPT) cannot build entity-rich answers about Mela's brand roster because no structured `Organization` or `Brand` schema exists on brand pages.

### Business Impact of Inaction

- Every month without canonical category URLs is a month of crawl budget wasted on parameterized URLs.
- Competitors building equivalent category pages will claim the long-tail rankings Mela could own.
- Brand partners expect their brand page to represent them — the current `/brands/masilo` rendering SearchPage is a trust risk with brand partners.
- AI search (Perplexity, Gemini, ChatGPT Search) is becoming a significant discovery channel; pages without structured entity data are invisible to these systems.

---

## 2. PRD Consolidation Decision

There are currently two brand-related PRDs with significant scope overlap:

| PRD | Current Focus | Recommended Scope Post-Consolidation |
|-----|--------------|--------------------------------------|
| `brands-page-prd.md` | `/brands` directory + brand profiles | **Keep — scope to `/brands` directory only** |
| `brand-storefront-prd.md` | `/u/:id` profile page (conversion-focused) | **Supersede — expand scope to `/brands/:brandSlug` as the canonical brand storefront URL** |

**Decision:** `brand-storefront-prd.md` is the active storefront PRD. Add this SEO/AEO PRD's requirements as a new section in `brand-storefront-prd.md`. The profile page at `/u/:id` should serve as a **redirect target or secondary URL**, with `/brands/:brandSlug` as the canonical, indexable, human-readable URL.

> **Action for PM:** Add a note to `brand-storefront-prd.md` referencing this PRD for SEO/AEO requirements. The storefront page described there should be built at `/brands/:brandSlug`, not `/u/:id`.

---

## 3. Goals & Non-Goals

### Goals

- Permanent, human-readable, crawlable URLs for every category level (L0, L1, L2 where applicable).
- Dedicated `CategoryPage` React component — not SearchPage — with editorial content zone, structured data, and breadcrumb navigation.
- Dedicated `BrandStorefrontPage` React component at `/brands/:brandSlug` — not SearchPage — with brand entity schema, product list schema, and AEO content blocks.
- Canonical URL strategy: `/brands/:brandSlug` is canonical for brand pages; `/u/:id` redirects to slug or includes `rel=canonical`.
- Full Schema.org markup: `BreadcrumbList`, `ItemList`, `Organization`, `FAQPage` where applicable.
- Sitemap coverage: all category paths + all brand slug URLs in `sitemap-default.xml` and `sitemap-brands.xml` respectively (per `technical/sitemap-prd.md`).

### Non-Goals

- Dynamic search result pages (`/s?keywords=...`) — excluded; canonical content only.
- Buyer profile pages (`/u/:id` for non-sellers) — no SEO value.
- Restructuring the Sharetribe category data model — work with current `categoryLevel1/2/3` public data fields.
- Real-time category page content management via CMS — use config-driven editorial copy initially.

---

## 4. User Stories

| As a... | I want to... | So that... | Priority |
|---------|-------------|------------|----------|
| Diaspora parent | Search "Indian organic baby clothing" and land on a page with curated products, editorial context, and trust signals | I understand I'm on a discovery platform, not a generic e-commerce search | P0 |
| Brand partner | See my brand at `/brands/masilo` with my story, certifications, and products — not a SearchPage | I trust that Mela represents me professionally | P0 |
| SEO crawler | Traverse `/categories/baby-clothing` → `/categories/baby-clothing/rompers` via BreadcrumbList schema | I can build a topical authority graph for Mela | P0 |
| AI answer engine | Find Organization schema at `/brands/masilo` with name, description, certifications, and country of origin | I can include Masilo in an answer about "Indian baby brands with GOTS certification" | P1 |
| Parent researching a brand | Get answers to "Is Masilo safe?" "What certifications does Masilo have?" from the brand page | I don't need to leave Mela to verify brand credibility | P1 |
| Parent browsing categories | See subcategory links from `/categories/baby-clothing` to `/categories/baby-clothing/rompers` | I can narrow my search without guessing the URL | P1 |

---

## 5. Feature Requirements

### 5A — Category Pages (`/categories`, `/categories/:L0/:L1?/:L2?`)

#### Root Page `/categories` — Must Have (P0)

- Renders `CategoryPage` component (not SearchPage).
- `loadData: null` — no API call; page is entirely config-driven from `categoryConfiguration`.
- Displays all L0 categories as **cards** (name + top 3 subcategory names + "Browse →" link).
- Occasion strip above cards: Diwali, New Baby, Gifting, Everyday — links to SearchPage with `pub_occasion` filter.
- Featured brands strip: 3 brand logos/names, links to `/brands/:slug`.
- `BreadcrumbList` schema: Home only.
- `ItemList` schema: one `ListItem` per L0 category (AEO).
- `<title>`: `All Categories — {marketplaceName}`.
- `<meta name="description">`: editorial, not templated.

#### Root Page `/categories` — Should Have (P1)

- Product count per category card (e.g., "47 products") when available.
- Occasion strip localised for seasonal context (Diwali strip visible Oct–Nov; New Baby always visible).

---

#### Must Have (P0)

**Dedicated `CategoryPage` component** — not SearchPage.
- Accepts `level1`, `level2`, `level3` path params and maps to category config.
- Renders product grid using same data pipeline as SearchPage (`loadData` via SearchPage.loadData with pre-applied category filters).
- Does NOT show the search bar or filter panel prominently — this is a browse page, not a search page.

**Editorial content block (above product grid):**
- H1: Category display name (e.g., "Baby Clothing")
- Subtitle/description: **per-category editorial copy** (2–3 sentences, human voice, not a template). A generic `"Discover authentic Indian {categoryName} products"` template used across all categories is treated as thin/duplicate content by Google and fails the Arun/Sarah trust test.
- Certification callout bar (when certifications are configured for this category): e.g., "✓ GOTS Certified · ✓ OEKO-TEX · ✓ Handcrafted in India".
- Breadcrumb nav: Home > Category L0 > Category L1 (clickable, routes to parent category URLs).

**Structured data (JSON-LD):**
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://mela.com/" },
        { "@type": "ListItem", "position": 2, "name": "Baby Clothing", "item": "https://mela.com/categories/baby-clothing" },
        { "@type": "ListItem", "position": 3, "name": "Rompers", "item": "https://mela.com/categories/baby-clothing/rompers" }
      ]
    },
    {
      "@type": "CollectionPage",
      "name": "Baby Clothing — Authentic Indian Baby Products",
      "description": "...",
      "url": "https://mela.com/categories/baby-clothing",
      "mainEntity": {
        "@type": "ItemList",
        "itemListElement": [ /* top N products as ListItem */ ]
      }
    }
  ]
}
```

**Canonical URL:** `<link rel="canonical" href="https://mela.com/categories/baby-clothing" />` — no query params in canonical.

**Meta tags:**
- `<title>`: `{CategoryName} — Authentic Indian Baby Products | Mela`
- `<meta name="description">`: Config-driven editorial description per category (not auto-generated from URL slug).

**Subcategory navigation links:**
- If on L0 page: render subcategory pills/cards linking to L1 URLs.
- If on L1 page: render sibling subcategory links.
- Purpose: internal link equity, user wayfinding, and AEO entity relationships.

**Sitemap inclusion (per `technical/sitemap-prd.md`):**
- All L0 and L1 category paths enumerated in `sitemap-default.xml`.
- `changefreq: weekly`, `priority: 0.8` for L0; `priority: 0.7` for L1.

#### Should Have (P1)

**FAQ block per category (AEO):**
- 3–5 hardcoded Q&As per L0 category (config-driven).
- Example for "Baby Clothing": "What certifications should I look for in Indian baby clothing?", "What is GOTS certification?", "Are Indian baby clothes safe for newborns?"
- Rendered as collapsible accordion (visible to user, not hidden).
- Marked up with `@type: FAQPage` + `@type: Question` / `@type: Answer` JSON-LD.
- **Rationale for AEO:** Perplexity and ChatGPT pull from FAQ schema to answer parenting product questions. This is the highest-leverage AEO tactic for category pages.

**Category-specific featured brands section:**
- Below product grid: "Brands in this category" — 3–4 brand cards linking to `/brands/:brandSlug`.
- Adds entity relationship signals: category → brand.

**"Related categories" footer links:**
- Cross-link to sibling or parent categories.
- SEO value: improves crawl connectivity; AEO value: helps AI engines understand taxonomy.

#### Nice to Have (P2)

**Dynamic editorial copy** via CMS (Sharetribe hosted pages) rather than config-driven static copy.  
**Category-level aggregate review schema** (when sufficient product review data exists).  
**Product count badge** in page header ("47 products").

---

### 5B — Brand Storefront Pages (`/brands/:brandSlug`)

> Note: This section defines SEO/AEO requirements. Conversion UX requirements (brand story, tabs, demographic-specific layouts) are defined in `brand-storefront-prd.md`. These requirements should be read together.

### Current State Correction

**The brand storefront is already fully built — it lives at `/u/:id` (ProfilePage → BrandStorefront component).** It includes certifications, brand story, mission, about/bio, Organization schema, AggregateRating, founder year, and logo. None of this needs to be rebuilt.

The SEO problem is simpler than it appears: **the content exists, but at a UUID URL that Google cannot meaningfully index.** The only work is connecting `/brands/masilo` to the existing page.

`/brands/:brandSlug` currently routes to SearchPage — a filtered product list with no brand content.

#### Must Have (P0)

**Redirect `/brands/:brandSlug` → `/u/:id`**

The simplest implementation that solves the SEO problem without rebuilding anything:

1. Add `slug` field to each brand entry in `configBrands.js` (alongside existing UUID config).
2. In the `/brands/:brandSlug` route handler: look up UUID from slug in config, then 301-redirect to `/u/:uuid`.
3. Result: `mela.com/brands/masilo` resolves to the existing fully-built brand storefront. Google indexes the slug URL.

```js
// configBrands.js — add slug to existing entries
'68ebd6d5-ffce-4cb9-9605-3b69f2b67152': {
  slug: 'masilo',          // ← add this field
  featuredProductIds: [...],
}
```

This approach requires **zero changes to BrandStorefront, ProfilePage, or any brand content components.**

**Canonical URL tag on ProfilePage (P0):**

Once the slug exists, add a canonical tag to `ProfilePage.js` for provider users so Google knows `/brands/masilo` is the authoritative URL — even when someone navigates directly to `/u/:uuid`:

```jsx
// In ProfilePage.js — for isProvider === true:
<Page
  title={schemaTitle}
  schema={schemaMarkup}
  canonicalRootURL={publicData?.brandSlug
    ? `${config.marketplaceRootURL}/brands/${publicData.brandSlug}`
    : undefined}
>
```

**Canonical URL strategy summary:**
- Canonical URL: `/brands/:brandSlug` — Google indexes this.
- `/u/:id` for brand users: includes `rel=canonical` pointing to `/brands/:brandSlug`.
- `/brands/:brandSlug`: 301 redirects to `/u/:id` (user ends up at working page; Google credits the slug URL).
- No content rebuild required.

**Structured data (JSON-LD):**
```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://mela.com/" },
        { "@type": "ListItem", "position": 2, "name": "Brands", "item": "https://mela.com/brands" },
        { "@type": "ListItem", "position": 3, "name": "Masilo", "item": "https://mela.com/brands/masilo" }
      ]
    },
    {
      "@type": "Organization",
      "name": "Masilo",
      "url": "https://mela.com/brands/masilo",
      "logo": "https://[cdn]/masilo-logo.jpg",
      "description": "...",
      "foundingLocation": { "@type": "Place", "addressCountry": "IN" },
      "hasCredential": [
        { "@type": "EducationalOccupationalCredential", "name": "GOTS Certified" }
      ],
      "sameAs": ["https://www.masilo.in"]
    },
    {
      "@type": "ItemList",
      "name": "Masilo Products on Mela",
      "itemListElement": [ /* top N products as ListItem */ ]
    }
  ]
}
```

**Meta tags:**
- `<title>`: `{BrandName} — Indian Baby Products | Mela`
- `<meta name="description">`: Brand tagline + top certification + "Shop authentic Indian baby products by {BrandName} at Mela."
- `<meta property="og:image">`: Brand hero/logo image.

**Sitemap inclusion (per `technical/sitemap-prd.md`):**
- All `/brands/:brandSlug` URLs in `sitemap-brands.xml`.
- `changefreq: weekly`, `priority: 0.9`.

#### Should Have (P1)

**AEO content blocks:**

1. **"About {BrandName}" section** (visible, not hidden):
   - 2–3 sentences drawn from brand profile bio.
   - Maps to `Organization.description` in JSON-LD.
   - AEO rationale: AI engines extract "about" content for entity summaries. This is how Perplexity builds its answer for "Tell me about Masilo."

2. **Certifications panel** (visible badges + text labels):
   - Maps to `Organization.hasCredential` in JSON-LD.
   - Each certification rendered as a named credential, not just a badge icon.
   - AEO rationale: "Which Indian baby brands are GOTS certified?" — AI engines answer this by reading credential entities.

3. **FAQ block per brand** (P1):
   - 3 hardcoded questions per brand or template questions:
     - "Is {BrandName} organic?" → answer from certifications data.
     - "Where is {BrandName} made?" → answer from country of origin.
     - "Does Mela ship {BrandName} to the US?" → standard answer about Mela's model.
   - `@type: FAQPage` JSON-LD.

4. **Country of origin + founding year** (from brand profile publicData):
   - Maps to `Organization.foundingLocation` and `Organization.foundingDate`.
   - Renders in brand header (e.g., "Founded 2019 · India").

#### Nice to Have (P2)

**AggregateRating schema** — when product reviews exist, roll up to brand level.  
**301 redirect from `/u/:id` → `/brands/:brandSlug`** for brand users (evaluate after canonical approach is validated).  
**`sameAs` links** to brand's own website, Instagram — strengthens entity disambiguation in Google's Knowledge Graph.

### 5C — Shopper-question guide pages (`/guides/:guideSlug`) *(added 2026-12-22)*

> **2026-12-23:** these three guides are now Wave 1 directory guides in `guides-content-program-prd.md`, which owns the guides system (file format, data blocks, routes, freshness). This section stays as the content spec for the three guides. Where the two differ on the system (for example config-in-JS vs Markdown files), the guides PRD wins.

**Why:** Category and brand pages answer "what is this brand / what's in this category". They don't answer the cross-brand questions shoppers type into ChatGPT and Google, such as "which Indian jewelry brands under $200 ship free to the US". Mela already holds the facts to answer them: each brand's `brandUsShipping` terms (duties, method, free-shipping threshold, ships-from, checked date) and live listing prices. A guide page turns those facts into one quotable answer with a list of brands.

#### Must Have (P0)

**Three launch guides.** Each H1 is the shopper's question in plain words. Slugs are final once published.

| Slug | H1 (question) | Brand list shows |
|------|---------------|------------------|
| `/guides/indian-brands-that-ship-to-the-us` | Where can I buy independent Indian fashion and jewelry brands that ship to the US? | Every live brand with US shipping, grouped by category, with its US shipping line |
| `/guides/indian-jewelry-under-200-us-shipping` | Which Indian jewelry brands under $200 ship to the US, and when is shipping free? | Jewelry brands with listings under $200, each with its free-shipping threshold (or "shipping shown at checkout") |
| `/guides/buy-indian-brands-with-us-credit-card` | Can I use a US credit card to buy from Indian brands online? | Every live brand that ships to the US, with a short "you pay on the brand's own store" explanation |

**Page structure (same order on every guide):**
1. H1 = the question.
2. A self-contained 40–60 word answer paragraph directly under the H1, written so it can be quoted alone.
3. Visible "Last reviewed {date}" line and "Curated by the Mela team" byline, using the same hand-maintained date convention as category pages (§7). The date is bumped only when the copy changes.
4. The brand list. Each row: brand name linking to `/brands/:slug` (an internal link, never straight to the brand's store), category, and the US shipping line built from `brandUsShipping` through the existing `src/util/brandShipping.js` helpers and en.json strings.
5. Two or three follow-up Q&As (e.g. "Who pays US import duties?"), rendered visibly, not collapsed-only.

**Data rules (the page must never say something Mela doesn't know):**
- The brand list is built from live data at render time, never typed into the copy. A brand on `DELISTED_BRAND_SLUGS` or noindexed never appears.
- "Duties included" or "no duties on delivery" is shown only when `brandUsShipping.duties === 'ddp'`. Missing, stale (older than `SHIPPING_STALE_AFTER_DAYS`) or malformed shipping data shows nothing, not a guess.
- Free-shipping amounts come from `freeOverUsd` / `freeOverApprox` only, with "about" for approximate values, as on listing pages.
- "Under $200" means the brand has at least one live listing priced under $200 in USD. Brands with none are left out of that guide.

**SEO/AEO plumbing:**
- Server-rendered. The H1, answer paragraph and brand list are in the raw HTML.
- Self-referencing canonical, `index, follow`, unique `<title>` and meta description.
- JSON-LD: `Article` (headline = H1, `author`/`publisher` → `{rootURL}#organization`, `datePublished`/`dateModified` from the reviewed date) + `ItemList` of the brands (each item → `/brands/:slug`) + `FAQPage` for the follow-up Q&As. No new Organization or Person entity.
- Listed in `sitemap-default.xml`.
- Reachable within two clicks of `/`: link from the homepage FAQ answers and the footer, and link each guide from the matching category page (the jewelry guide from the jewelry category, and so on).

**Copy rules:** Plain words, no "curated marketplace" jargon. The guides may say purchases happen on the brand's own store (the rule against that wording applies to the homepage hero only). No claim about a brand's quality, authenticity or ranking that Mela hasn't checked; list order is alphabetical within a group unless a ranking rule is agreed.

#### Should Have (P1)

- **Fourth guide:** `/guides/south-asian-brands-us-duties-included` — "Which South Asian brands ship to the US with duties included?" Built only if at least 3 live brands have `duties === 'ddp'`; otherwise the page would be thin.
- `guide_view` and `guide_brand_click` analytics events (see §10).

#### Won't do now

- A blog, CMS, or programmatic guide matrix (age × category × price). Revisit once the three guides have 60+ days of Search Console data.
- Guides for questions where Mela has no data of its own (sizing, returns policies per brand).

#### Open questions for dev

- Listing prices are not stored per brand today (the brand page shows listings, not a computed range). The "under $200" guide needs a per-brand query or a value cached at sitemap-build time. Pick the approach that stays inside the Sharetribe rate limit (see the per-brand caching lesson from `brand-pages-speed-prd.md`).
- Config shape: proposed `src/config/configGuides.js` holding slug, H1, answer paragraph, follow-up Q&As, reviewed date and a brand-filter function, mirroring how `CATEGORY_CONTENT` keeps copy next to its date.

### 5D — `/llms.txt` *(added 2026-12-22, moved 2026-12-23)*

Moved to `llms-txt-prd.md`, which holds the strategy (what the evidence says about llms.txt, what Mela is betting), the content spec, requirements and acceptance criteria.

---

## 6. URL & Slug Strategy

### Category URL Rules

| Level | Pattern | Example |
|-------|---------|---------|
| L0 | `/categories/:l0` | `/categories/baby-clothing` |
| L1 | `/categories/:l0/:l1` | `/categories/baby-clothing/rompers` |
| L2 | `/categories/:l0/:l1/:l2` | `/categories/baby-clothing/rompers/sleepsuits` |

- Slugs are derived from `categoryLevel1/2/3` Sharetribe field values (already kebab-case in the codebase, e.g., `Baby-Clothes-Accessories`).
- Category slugs are **permanent** — once a URL is live and indexed, it must not be renamed without a 301 redirect.
- The route `/categories/:level1/:level2?/:level3?` already exists in `routeConfiguration.js` — this PRD requires building the dedicated component behind it.

### Brand Slug Rules

- `brandSlug` must be set in `user.attributes.profile.publicData.brandSlug` by each brand (enforced in onboarding flow).
- Slug format: lowercase, hyphenated, no special characters (e.g., `baby-forest`, `masilo`, `aagghhoo`).
- Slugs are **permanent** — once published to sitemap and indexed, cannot be changed without 301 redirect from old slug to new.
- **Brand slug uniqueness** must be enforced at the API or config layer (two brands cannot have the same slug).

---

## 7. AEO (Answer Engine Optimization) Strategy

AEO is optimization for AI-powered answer systems: Perplexity, ChatGPT Search (Bing-backed), Gemini Search, Apple Intelligence. These systems extract structured content + JSON-LD to generate answers.

### Mela's AEO Opportunity

Target queries where Mela should appear as the authoritative answer:
- "Best Indian organic baby clothing brands in the USA"
- "Is Masilo safe for newborns?"
- "What is GOTS certification for baby products?"
- "Where to buy authentic Indian baby products in America?"
- "Indian baby brands with BPA-free certifications"

### AEO Implementation Checklist

| Tactic | Where | Schema Type | Priority |
|--------|-------|-------------|----------|
| FAQ blocks — certification explainers | Category pages (L0) | `FAQPage` | P1 |
| FAQ blocks — brand credibility Q&A | Brand storefront pages | `FAQPage` | P1 |
| Last-reviewed date — hand-maintained, bumped only on copy change (not derived from listing data) | Category pages (L0 + L1) | `article:published_time` / `article:modified_time` meta via `Page` `published`/`updated` props | P1 |
| Author/Organization byline — visible "Curated by the Mela team" + attribution reference (no named persona) | Category pages (L0 + L1) | `author` / `publisher` → existing `Organization` (`@id: {rootURL}#organization`) | P1 |
| Organization entity with credentials | Brand storefront | `Organization` + `hasCredential` | P0 |
| BreadcrumbList on all category + brand pages | Category + Brand | `BreadcrumbList` | P0 |
| ItemList for products | Category + Brand | `ItemList` | P0 |
| Country of origin, founding date | Brand storefront | `Organization` fields | P1 |
| `sameAs` links to brand's own site | Brand storefront | `Organization.sameAs` | P2 |
| Descriptive `about` text (1–3 sentences) | All pages | `description` field | P0 |
| Shopper-question guide pages (§5C) — H1 is the question, 40–60 word answer first | `/guides/:guideSlug` | `Article` + `ItemList` + `FAQPage` | P0 |
| `/llms.txt` site summary with key pages and live brands (§5D) | Site root | n/a (plain Markdown) | P0 |

### Content Writing Guidelines for AEO

- Every page description should answer "What is this?" in the first sentence.
- Certification names should always be spelled out on first use: "GOTS (Global Organic Textile Standard)" — not just "GOTS certified."
- Avoid jargon in FAQ answers. Write for a US parent who knows nothing about Indian certification bodies.
- FAQ answers should be 2–3 sentences: long enough to be authoritative, short enough to be extracted as a snippet.

---

## 8. UX Requirements

### 8A — UXR Findings (April 2026)

*Based on persona analysis against current implementation. See `UXR/buyer-personas.md` for full persona details.*

#### The Core UXR Problem

None of our four personas think in L0 category taxonomy. They think in **occasions** (Diwali, new baby gift), **values** (organic, GOTS), and **brand names** (Masilo, Baby Forest). A flat list of category labels answers "what do you sell?" — not "what's right for me?"

#### Persona × Page Audit

| Persona | `/categories` root | L0 page | Critical gap |
|---------|-------------------|---------|--------------|
| **Priya** (heritage seeker) | ❌ No occasion entry points — her primary mental model | ⚠️ Subcategory pills don't explain cultural context ("Angrakha" means nothing) | Occasion strip missing |
| **Arun** (cultural reclaimer) | ❌ No editorial guidance — feels like a filing cabinet | ❌ No trust anchors explaining why these products matter | Copy is SEO boilerplate, not human |
| **Neha** (first-gen) | ⚠️ Doesn't name brands she recognises | ❌ "No products yet" empty state signals poor inventory — she will leave | Empty state is a trust-killer |
| **Sarah** (conscious shopper) | ❌ No sustainability/certification filter visible | ❌ No certification callout before the product grid | Trust signals below the fold |

#### Copy Principle (from UXR anchoring rule)

> *"Mela" carries the cultural identity so copy doesn't have to.*

Category page copy must **describe the products** (cultural origin, craft, certification), never **describe the user** ("your Indian finds"). See `UXR/buyer-personas.md` Cross-Cutting Insight for full guidance.

**Living culture, not heritage (added 2026-08-05).** Editorial category copy frames craft as **alive and made now**, not as an ancient "500-year-old tradition" or a museum relic. Lead with what contemporary Indian brands make today and who makes a living from it. Prefer present-tense, current framing ("block printed by hand in Rajasthan today") over antique framing ("an age-old art passed down through generations"). Reasons: it's AEO-stronger (specific + current beats vague + old), it matches Mela's actual catalog of contemporary brands reinterpreting craft, and it avoids the exoticizing/othering trap. This is the same reframe applied to brand storefront copy (`shopify_brands.py` brand-voice house rule) and to social education content (`mela-docs/social/education-topics.yaml` → `meta.framing`); keep the three surfaces consistent.

---

### 8B — `/categories` Root Page Layout

The root page is a **curated discovery hub**, not a sitemap. Priority content order:

```
┌─────────────────────────────────────┐
│ [Topbar]                            │
├─────────────────────────────────────┤
│ Breadcrumb: Home › All Categories   │
│ H1: Shop by Category (or "Explore") │
├─────────────────────────────────────┤
│ OCCASION STRIP (above the fold)     │
│  🪔 Diwali  🌸 New Baby  🎁 Gift   │
│  ☀️ Everyday                        │
│  → links to /s?pub_occasion=X       │
├─────────────────────────────────────┤
│ CATEGORY CARDS (2-col mobile,       │
│  3-col desktop)                     │
│  ┌──────────┐  ┌──────────┐         │
│  │Baby&Kids │  │ Home &   │         │
│  │ Clothing │  │ Kitchen  │         │
│  │ Footwear │  │ Bedding  │         │
│  │ Skincare │  │ Décor    │         │
│  │ Browse→  │  │ Browse→  │         │
│  └──────────┘  └──────────┘         │
├─────────────────────────────────────┤
│ FEATURED BRANDS strip               │
│ [Masilo] [Baby Forest] [Aagghhoo]  │
│ → Browse all brands                 │
├─────────────────────────────────────┤
│ [Footer]                            │
└─────────────────────────────────────┘
```

**Key decisions:**
- Occasion strip links to **SearchPage** with `pub_occasion` filter (has full filter UI) — not CategoryPage, which doesn't render filters yet.
- Category cards show name + top 3 subcategory names as a preview — not just a pill label.
- Featured brands strip: 3 logos with brand names, link to `/brands/:slug`.
- No product grid on root page — this is navigation, not search results.
- `loadData: null` — page is entirely config-driven, no API call needed.

**Schema for `/categories` root:**
- `ItemList` of L0 categories (AEO: AI engines can answer "what categories does Mela have?")
- `BreadcrumbList`: Home only

---

### 8C — L0 Category Page Layout (`/categories/:level1`)

```
┌─────────────────────────────────────┐
│ [Topbar]                            │
├─────────────────────────────────────┤
│ Breadcrumb: Home > Baby & Kids      │
│ H1: Baby & Kids                     │
│ Editorial intro (2–3 sentences,     │
│   human voice — not SEO template)   │
├─────────────────────────────────────┤
│ CERTIFICATION CALLOUT BAR           │
│  ✓ GOTS Certified  ✓ OEKO-TEX      │
│  ✓ Handcrafted in India             │
│  (shown when certifications exist   │
│   in this category)                 │
├─────────────────────────────────────┤
│ Subcategory pills:                  │
│  [Clothing] [Footwear] [Skincare]   │
├─────────────────────────────────────┤
│ Product Grid (12–24 products)       │
├─────────────────────────────────────┤
│ Featured Brands in this category    │
│ [BrandCard] [BrandCard] [BrandCard] │
├─────────────────────────────────────┤
│ FAQ Accordion (P1)                  │
│ Q: What certifications...?          │
│ Q: What is GOTS?                    │
├─────────────────────────────────────┤
│ [Footer]                            │
└─────────────────────────────────────┘
```

**Key UX decisions:**
- Editorial intro is **per-category config-driven copy**, not a template (`"Discover authentic Indian {categoryName} products"`). Template copy is both SEO-thin and fails the Arun/Sarah trust test.
- Certification callout bar renders only when relevant certifications are configured for this category.
- Empty state: show brand logos/names (with links to `/brands/:slug`) rather than "No products in X yet" — preserves trust for Neha.
- No search bar on CategoryPage (curated browse, not ad-hoc search).
- Filter panel: minimal — Age Group and Certification only (not full SearchPage filter set).
- Mobile: breadcrumb collapses to "‹ Baby & Kids" back-arrow pattern.

---

### 8D — L1 Category Page Layout (`/categories/:level1/:level2`)

Same structure as L0 but:
- Breadcrumb: Home > Baby & Kids > Clothing
- H1: the L1 category name
- No subcategory pills (or sibling category links if L2 exists)
- Deeper product grid (more specific = higher intent = more products expected)

---

### Brand Storefront Page Layout

The layout is fully specified in `brand-storefront-prd.md`. SEO/AEO additions:

- Brand header must include: founding year, country of origin, certification badges with **text labels** (not icon-only — text is what gets indexed).
- "About" section must be a real `<p>` tag (not a modal, not a tooltip) so it's crawlable.
- FAQ accordion must be server-rendered (not client-only) for crawlability.
- All certification names must be spelled out in full at least once per page.

### Brand Storefront Page Layout

The layout is fully specified in `brand-storefront-prd.md`. SEO/AEO additions:

- Brand header must include: founding year, country of origin, certification badges with **text labels** (not icon-only — text is what gets indexed).
- "About" section must be a real `<p>` tag (not a modal, not a tooltip) so it's crawlable.
- FAQ accordion must be server-rendered (not client-only) for crawlability.
- All certification names must be spelled out in full at least once per page.

### States to Handle

| State | Category Page | Brand Storefront Page |
|-------|--------------|----------------------|
| Loading | Skeleton grid, breadcrumb placeholder | Skeleton header + grid |
| No products | "Coming soon" message + CTA to related category or `/brands` | "No products listed yet" + brand contact CTA |
| Invalid slug/category | 404 page | 404 page |
| Brand has no `brandSlug` in publicData | N/A | Fall back to `/u/:id` (canonical tag still required) |

---

## 9. Acceptance Criteria

### Category Pages

- [ ] `/categories/baby-clothing` renders `CategoryPage` component (not SearchPage).
- [ ] H1 on category page matches the category display name from config. (Partial 2026-10-13: the hosted config stores raw slugs as names, so the code now humanizes them, e.g. "Lighting & Outdoor", in `8b8e30e3b`. Proper display names belong in the Console category config.)
- [ ] Breadcrumb renders as: Home > [L0 name] > [L1 name] for nested categories.
- [ ] `BreadcrumbList` JSON-LD present in page `<head>` with correct URLs.
- [ ] `CollectionPage` JSON-LD with nested `ItemList` present in `<head>`.
- [ ] `<link rel="canonical">` points to the clean `/categories/:l0/:l1` URL (no query params).
- [ ] `<title>` tag = `{CategoryName} — Authentic Indian Baby Products | Mela`.
- [ ] `<meta name="description">` is editorial (config-driven), not auto-generated from URL.
- [ ] Subcategory pills render on L0 pages with correct links to L1 URLs.
- [x] All L0 and L1 category paths appear in `sitemap-default.xml`. (web-client `beac3954c`, verified on an SSR build 2026-10-13. Empty categories are listed but render `noindex`.)
- [ ] Category pages return HTTP 200 (not a redirect to `/s?pub_categoryLevel1=...`).
- [x] FAQ block renders (P1): one question-form Q&A per L0 category, marked up as `FAQPage`/`Question`/`Answer` JSON-LD. Rendered as a collapsed-by-default `<details>`/`<summary>` accordion after the product grid (not inline/hidden — text stays in the DOM regardless of expand state).
- [x] Each category's description is a self-contained 40–60 word paragraph, rendered in the header (first third of the page).
- [x] Each category renders one question-form `<h2>` (inside the FAQ accordion) with a visible answer paragraph, and the same question/answer text appears as a `Question`/`Answer` node in the page's JSON-LD.
- [x] Each category page emits `article:published_time` and `article:modified_time` meta tags from a hand-maintained last-reviewed date stored with that category's copy (not computed from listing data or build time), plus a visible "Last reviewed {date}" line in the header.
- [x] A visible "Curated by the Mela team" byline renders on every category page (inside the FAQ accordion).
- [x] Category page JSON-LD includes `author` and `publisher` references to `{marketplaceRootURL}#organization`, and no new Person or Organization entity is added to the `@graph`.
- [ ] Google Rich Results Test passes for BreadcrumbList on at least one category page.
- [ ] Mobile: breadcrumb navigation is functional and touch-friendly at 375px viewport.

### Brand Storefront Pages

- [x] `configBrands.js` has a `slug` field for every curated brand (13 brands as of 2026-06-21, incl. The Nesavu).
- [x] `/u/{brand-uuid}` client-side redirects to `/brands/:brandSlug` — canonical URL is `/brands/:slug` (direction reversed from original AC: slug is the canonical, not the redirect target).
- [x] Brand storefront content (name, logo, tagline, certifications, about, brand story) renders via `BrandStorefront` component at `/brands/:brandSlug`.
- [ ] Certifications rendered as text labels (not icon-only) — verify existing implementation satisfies this.
- [ ] `Organization` JSON-LD present with: `name`, `url`, `logo`, `description`, `foundingLocation`, `hasCredential` (from certifications data).
- [ ] `BreadcrumbList` JSON-LD present: Home > Brands > {BrandName}.
- [ ] `ItemList` JSON-LD present for brand's products.
- [x] `<link rel="canonical">` on `/brands/:brandSlug` points to itself (ProfilePage passes `canonicalURL={brandCanonicalUrl}` to Page component).
- [x] `<link rel="canonical">` on `/u/:id` (for brand users) points to `/brands/:brandSlug` (ProfilePage.js computes `brandCanonicalUrl` and passes to `<Page canonicalURL=...>`; client redirect also fires for direct UUID access).
- [ ] `<title>` = `{BrandName} — Indian Baby Products | Mela`.
- [ ] `<meta name="description">` includes brand tagline + top certification + Mela context.
- [ ] `<meta property="og:image">` set to brand logo or hero image.
- [x] All brand slugs appear in `sitemap-brands.xml`. (Shipped in `sitemap-default.xml` instead of a separate file, web-client `beac3954c`. Pluchi excluded while its delist is pending.)
- [ ] FAQ block renders (P1): 3 Q&As, marked up as `FAQPage` JSON-LD.
- [ ] Google Rich Results Test passes for Organization schema on at least one brand page.
- [ ] Invalid/unknown `brandSlug` returns 404 (not an empty product grid).

### Guide Pages + `/llms.txt` *(added 2026-12-22)*

- [ ] The three §5C guides return 200 with `index, follow` and a self-referencing canonical; an unknown `/guides/:slug` returns 404.
- [ ] On each guide, the raw server HTML (no JavaScript) contains the H1 question, the 40–60 word answer paragraph and every brand in the list.
- [ ] Each guide shows a visible "Last reviewed {date}" line and "Curated by the Mela team" byline, and emits `article:published_time` / `article:modified_time` from the hand-maintained date.
- [ ] Each guide's JSON-LD has an `Article` (author/publisher → `{rootURL}#organization`), an `ItemList` whose items link to `/brands/:slug`, and a `FAQPage` matching the visible Q&As; no new Organization or Person entity.
- [ ] A brand added to `DELISTED_BRAND_SLUGS` disappears from every guide and from `/llms.txt` with no other change (unit test).
- [ ] "Duties included" appears for a brand only when `brandUsShipping.duties === 'ddp'`; missing or stale shipping data renders no shipping claim (unit test).
- [ ] The jewelry guide lists only jewelry brands with at least one live listing under $200 USD, each with its free-shipping threshold or "shipping shown at checkout".
- [ ] Brand rows link to `/brands/:slug`, not to brand stores.
- [ ] All guide URLs are in `sitemap-default.xml`, and each is reachable within two clicks of `/` (homepage FAQ or footer link).
- [ ] `/llms.txt` returns 200 `text/plain`, starts with `# Mela`, uses the live root URL (not `my.marketplace.com`), lists the key pages and every live brand, and lists no private route (`/saved`, `/login`, `/signup`, `/api/`).
- [ ] Re-run the AgentFirst audit (or the same five questions by hand in ChatGPT with search) 60 days after the guides ship and record the result here.

---

## 10. Success Metrics & Measurement

### SEO Metrics (Google Search Console)

| Metric | Baseline | 30-day target | 90-day target |
|--------|----------|---------------|---------------|
| Category page impressions | 0 (not indexed) | 500+ | 5,000+ |
| Brand page impressions | ~low (UUID URLs) | 1,000+ | 10,000+ |
| Pages indexed (category) | 0 | 100% of published categories | 100% |
| Pages indexed (brand) | ~partial | 100% of published brands | 100% |
| Average position — category queries | N/A | < 30 | < 15 |
| Average position — brand name queries | N/A | < 10 | < 5 |

### AEO Metrics

- Track referrer `perplexity.ai`, `bing.com/search` (ChatGPT), `bard.google.com` in analytics.
- Set up Google Search Console rich result monitoring for BreadcrumbList and FAQPage.
- **Guide pages (§5C):** baseline from the 2026-12-22 AgentFirst audit: ChatGPT named Mela in 3 of 5 shopper questions, Gemini in 0 of 5. Target: ChatGPT names Mela for the jewelry-under-$200 and US-credit-card questions within 60 days of the guides shipping; Gemini mentions start once Google-Extended has recrawled (months, not weeks). Track Search Console impressions per `/guides/*` URL.
- Monitor Google Knowledge Panel creation for top 3 brands (Masilo, Baby Forest, etc.) — indicates entity disambiguation success.

### Analytics Events to Track

| Event | Trigger | Properties |
|-------|---------|------------|
| `category_page_view` | CategoryPage mount | `{ category_l0, category_l1, product_count }` |
| `brand_storefront_view` | BrandStorefrontPage mount | `{ brand_slug, product_count, source_url }` |
| `subcategory_click` | Click on subcategory pill | `{ from_category, to_category }` |
| `brand_card_click` | Click brand card on category page | `{ brand_slug, source_category }` |
| `faq_expand` | Open FAQ accordion item | `{ page_type, question_index }` |
| `guide_view` | Guide page mount (§5C, P1) | `{ guide_slug, brand_count }` |
| `guide_brand_click` | Click a brand row on a guide (§5C, P1) | `{ guide_slug, brand_slug, position }` |

---

## 11. Dependencies & Risks

### Technical Dependencies

| Dependency | Owner | Risk |
|------------|-------|------|
| `brandSlug` field in user `publicData` for all published brands | Brand onboarding flow | Medium — some brands may not have slug set; need fallback |
| Category config in `configListing.js` (or Sharetribe hosted assets) for display names + editorial copy | Developer | Low — already exists |
| Server-side rendering of JSON-LD schemas | Already implemented via `Page` component | Low |
| Sitemap generation of brand + category URLs | `technical/sitemap-prd.md` | Medium — dependent on sitemap PRD implementation |
| SDK query for brand's published listings | Same as ProfilePage today | Low |

### Risks

**Brand slug gaps:** If a brand user hasn't set `brandSlug` in their profile, `/brands/:brandSlug` has no target. Mitigation: audit all published brands in config, manually backfill slugs for the initial curated set (currently ~10 brands).

**Slug permanence enforcement:** If a brand changes their slug after indexing, all indexed URLs 404. Mitigation: treat `brandSlug` as immutable after first publication; surface a warning in brand profile settings.

**Category content quality:** Config-driven editorial copy will be generic initially. Mitigation: prioritize writing copy for the top 5 L0 categories before launch.

**SearchResultsPage schema on category/brand routes:** Currently, `/categories/*` and `/brands/*` return `@type: SearchResultsPage` (from `SearchPage.shared.js` L583). This is incorrect. The new dedicated components must emit the correct schema types. **The existing SEO logic in `SearchPage.shared.js` (isCategoryPage / isBrandPage) is a band-aid — it emits wrong schema and should be replaced, not extended.**

---

## 12. Sitemap PRD Relationship

This PRD defines the **page content and SEO requirements**. The `technical/sitemap-prd.md` defines the **URL discovery and indexing requirements**. Both must ship together for SEO impact:

- Sitemap PRD Gap 3 (brand URLs in `sitemap-brands.xml`) is a pre-requisite for brand page indexing.
- Sitemap PRD Gap 4 (category paths in `sitemap-default.xml`) is a pre-requisite for category page indexing.
- **Both sitemap changes are blocked until the dedicated page components exist** — submitting sitemap URLs that return SearchPage content wastes crawl budget and risks a thin-content penalty.

**Recommended sequencing:**
1. Build `CategoryPage` component + `BrandStorefrontPage` component (this PRD).
2. Implement sitemap changes (sitemap PRD) to submit new URLs.
3. Submit to Google Search Console.
4. Monitor indexing + impressions at 30/60/90 days.

---

## 13. Out of Scope / Future Considerations

- **CMS-driven category editorial copy** — Phase 2; start with config-driven copy.
- **Category-level blog posts / buying guides** — Three data-driven guides moved into scope as §5C on 2026-12-22. A blog or CMS stays out of scope.
- **Brand comparison pages** (e.g., `/compare/masilo-vs-baby-forest`) — Future; powerful SEO/AEO target.
- **Programmatic SEO pages** (age-group × category × certification matrix) — e.g., `/categories/baby-clothing/newborn/organic` — Very high volume potential; evaluate after Phase 1 performance data.
- **`/u/:id` → `/brands/:brandSlug` 301 redirect** — P2; implement after canonical tag approach is validated in Search Console.
- **Update 2026-11-27:** 404s for unknown brand, category and occasion slugs, and the listing canonical/redirect rules, are now specified and built under `search-console-indexing-fixes-prd.md`.
- **International SEO / hreflang** — Out of scope for current US-only focus.
