# Guides Library (Content Program) PRD

**Document Owner:** Founder (PM) + Developer  
**Created:** 2026-12-23  
**Last Updated:** 2026-12-23  
**Status:** Draft, not started  
**Priority:** P1. Organic and AI-assistant acquisition; a repeatable program, not one-off pages.  
**Strategy:** `strategy/guides-content-strategy-2026-12-23.md` (pillars, roadmap, workflow, measurement; panel review)  
**Related PRDs:**
- `seo-aeo-category-brand-pages-prd.md`: its §5C (three launch guides) now lives here as Wave 1 directory guides.
- `llms-txt-prd.md`
- `international-shipping-transparency-prd.md`: source of `brandUsShipping`.
- `gifting-festival-traffic-prd.md`: occasion tags and `/occasions/*`.
- `homepage-faq-geo-signals-prd.md`: the FAQ answers link to Pillar 1 guides.
- `brand-pages-speed-prd.md`: Sharetribe rate-limit lesson.

---

## Executive Summary

**Feature:** A guides library at `/guides`. It holds evergreen, reviewed pages that answer shoppers' pre-purchase questions, organised into five pillar hubs. Guides are written as Markdown files in the repo, rendered on the server, and can embed live data blocks (brand lists, tagged products) that update themselves.  
**Target users:** US shoppers with a question before buying (duties, gifts, what to wear), and the AI assistants and search engines that answer them.  
**Business objective:** Mela gets named and linked when shoppers ask those questions, and the reader ends on a Mela brand page.

**Primary success metrics** (detail in the strategy, §9):
- Half of Wave 1 guides have Search Console impressions by day 60.
- Mela is named in 8 of 20 questions in the monthly prompt panel within 6 months. The baseline is ChatGPT 3/5 and Gemini 0/5.
- Guide → brand page click rate (`guide_brand_click`): set a baseline, then improve it.
- 100% of guides reviewed on schedule.

---

## 1. Problem Statement

- Shoppers' most repeated blockers are unanswered questions: duties at the door (F-013, F-022, F-030), price vs India (F-041, F-044), who they're buying from (F-020), and gift guidance (F-009, F-011, F-031). Today the only answers are one-line homepage FAQ entries.
- AI assistants miss Mela on questions its own data could answer (AgentFirst, 2026-12-22).
- Any page added today is a one-off React component or a config entry. There's no template, hub, review date or data binding. A program of 50+ guides isn't feasible that way.

---

## 2. Goals & Non-Goals

### Goals
- Publishing a new guide is **one Markdown file plus images**. No new component, no route change, no copy in `en.json`.
- Every guide has the same SEO/AEO plumbing: the answer first, review date, byline, structured data, canonical, sitemap and internal links.
- Guides can embed **live data blocks** so facts about brands are never typed by hand and never go stale silently.
- **Freshness is enforced:** a guide past its review date is visible to the owner and never shows a misleading date.

### Non-Goals
- A dated, reverse-chronological blog, comments, an author system or a newsletter platform.
- A CMS or Sharetribe Console Pages for guides. Console Pages can't embed live data or emit the structured data needed (decided below; revisit at 100+ guides or a second writer).
- Product reviews, ratings or purchase counts (UX review kill list).
- Auto-generating pages without human review.

---

## 3. Key Decision: where guides live

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| **Markdown files in the repo** (`src/content/guides/*.md` with frontmatter) | Versioned in git; reviewable in PRs; AI-assisted writing fits it; the repo already has `unified` / `remark-parse` / `remark-rehype` / `rehype-sanitize` / `rehype-react` | A deploy per guide | **Chosen.** One deploy per guide is fine at 1–2 a week. |
| Sharetribe Console Pages (`/p/:pageId`) | No deploy | No live data blocks; little control of structured data; content outside git | Rejected for guides |
| Config JS objects (like `CATEGORY_CONTENT`) | Simple | Long prose in JS strings is hard to write and review | Rejected beyond Wave 0 |
| Headless CMS | Non-technical editing | New vendor, cost, integration | Revisit at 100+ guides or a second writer |

---

## 4. Requirements

### 4A. Guide file format (P0)

`src/content/guides/{slug}.md`, frontmatter plus a Markdown body:

```yaml
slug: indian-brands-that-ship-to-the-us      # permanent once published; no year
title: Where can I buy independent Indian fashion and jewelry brands that ship to the US?   # H1, written as a question
metaTitle: Indian Brands That Ship to the US | Mela
metaDescription: ...                         # 140–160 chars
pillar: brand-directories                    # one of the 5 pillar ids
type: directory                              # answer | directory | occasion | style | craft | brand-story
answer: >-                                   # 40–60 words, quotable on its own; rendered under the H1
  ...
published: 2027-01-20
reviewed: 2027-01-20                         # bumped only when content is checked or changed
reviewEvery: 6m                              # 3m | 6m | 12m
occasion: holi                               # optional; occasion guides only (enum from configListing occasion)
featuredBrands: [isharya, nicobar]           # optional; slugs, checked against the listed brands
related: [buy-indian-brands-with-us-credit-card]   # 2–3 sibling slugs
faq:                                         # optional; rendered visibly and as FAQPage
  - q: Who pays US import duties?
    a: ...
sources:                                     # required for answer guides; rendered as a "Sources" list
  - label: US Customs and Border Protection, ...
    url: https://www.cbp.gov/...
heroImage: ...                               # optional; brand-supplied or Mela-owned only
status: published                            # draft | published | retired
```

- **Build-time validation fails the build** if any of these are true:
  - a required field is missing;
  - the slug isn't unique or doesn't match the file name;
  - the `answer` is outside 35–70 words;
  - a `featuredBrands` or `related` slug doesn't exist;
  - an answer guide has no `sources`.
- `status: draft` files are not routed, not in the sitemap and not in hubs.

### 4B. Live data blocks (P0)

Authors embed directives in the Markdown body. The server resolves them at render time:

| Block | Renders | Data rules |
|---|---|---|
| `:::brand-list{filter="ships-us" category="jewelry" maxPriceUsd=200}` | A list of brands. Each row has the brand name linked to `/brands/:slug`, the category and the US shipping line. | Live, listed brands only (`DELISTED_BRAND_SLUGS` and noindexed brands excluded). Shipping text comes from `src/util/brandShipping.js` and its en.json strings. Missing or stale data (`SHIPPING_STALE_AFTER_DAYS`) shows no claim. "Duties included" only when `duties === 'ddp'`. |
| `:::product-grid{occasion="holi" recipient="parents" maxPriceUsd=60 limit=8}` | Live listing cards (the existing `ListingCard`) | Published listings with the occasion tag. Out-of-stock listings are excluded. |
| `:::brand-card{slug="house-of-chikankari"}` | One brand card with a link to the brand page | Hidden if the brand is delisted. The review flag (§4F) also fires. |
| `:::shipping-facts{slug="isharya"}` | The brand's shipping facts with the "checked on" date | Same rules as `brand-list` |

- **Minimums (anti-thin-content):** a `brand-list` that resolves to fewer than 5 brands renders the guide with `noindex` and logs a warning. Only directory guides may set a lower minimum, and only with a written reason in the frontmatter (`minBrandsReason`).
- **Rate limits:** data blocks use the per-brand cached queries from `brand-pages-speed-prd.md`, not a fresh query per page view. Listing-price facts ("under $200") come from a per-brand value computed and cached at sitemap-build time. The dev lead confirms this approach.
- Unknown directives fail the build.

### 4C. Routes and pages (P0)

| Route | What | Notes |
|---|---|---|
| `/guides` | Library hub | The five pillar sections, newest-reviewed first within each. Self canonical. |
| `/guides/:pillar` | Pillar hub | Pillar ids: `buying-from-south-asia`, `occasions`, `brand-directories`, `style`, `crafts`. Pillar intro (in a `src/content/guides/_pillars/{id}.md` file) + all its guides. |
| `/guides/:slug` | A guide | Guide slugs and pillar ids share one namespace; the build fails on a clash. |
| `/occasions/:occasionSlug` | Existing occasion page | **Extended:** if a published guide has `type: occasion` and this `occasion`, its answer, body and FAQ render above the product grid, and the occasion page is that guide's canonical. No separate `/guides/:slug` page is served for it; that path 301s to the occasion page. |

- Unknown slugs return 404. Retired guides (`status: retired`) 301 to the `redirectTo` slug if one is set, otherwise to the pillar hub.
- **Server-rendered:** the H1, answer, body, data blocks and FAQ are all in the raw HTML.

### 4D. Page layout (P0)

In this order:
1. Breadcrumb: Guides › {Pillar}.
2. H1 (the question).
3. Answer paragraph.
4. "Last reviewed {date} · Curated by the Mela team".
5. Body with data blocks.
6. FAQ (visible; not collapsed-only).
7. Sources.
8. Related guides (2–3).
9. "More in {pillar}".

- Mobile-first, readable measure (max ~70ch). It uses the existing type scale; no new design system.
- All UI strings (labels, "Last reviewed", "Sources") live in `en.json`. Guide prose lives in the Markdown file.
- Images: brand-supplied or Mela-owned only, with alt text required in Markdown and lazy-loaded below the fold.

### 4E. SEO and structured data (P0)

- `<title>` = `metaTitle`, meta description = `metaDescription`, self canonical (or the occasion page for occasion guides), `index, follow` unless the minimums fail.
- `article:published_time` / `article:modified_time` come from `published` / `reviewed`.
- JSON-LD `@graph`:
  - `Article` with headline = title and `author`/`publisher` → `{rootURL}#organization`. No Person.
  - `BreadcrumbList`.
  - `FAQPage` when there's a FAQ.
  - `ItemList` for each `brand-list`, with items → `/brands/:slug`.
- All published guides and pillar hubs go in `sitemap-default.xml`, with `lastmod` = `reviewed`.
- **Internal links:**
  - Category pages show up to 3 guides whose `pillar`/`featuredBrands` match (config mapping).
  - Brand pages show "Guides featuring {brand}" when a guide lists it in `featuredBrands`.
  - The homepage FAQ answers link to the matching Pillar 1 guides.
  - The footer links `/guides`.

### 4F. Freshness (P0)

- **If a guide is overdue for review** (`reviewed + reviewEvery` has passed):
  - the page still shows the true `reviewed` date (never today's date);
  - a server log warning fires;
  - the guide appears in an "Overdue" list in a build report (`yarn guides:report`).
- The report also lists:
  - guides that mention a delisted brand;
  - guides whose data blocks fell below the minimums;
  - guides with no `related` links;
  - occasion guides due within 8 weeks of their occasion.
- The report runs on every build and is printed in CI output. Hard failures stay limited to §4A validation.

### 4G. Analytics (P1)

| Event | Trigger | Properties |
|---|---|---|
| `guide_view` | Guide or pillar hub mount | `{ guide_slug, pillar, type, reviewed_age_days }` |
| `guide_brand_click` | Click on a brand in a data block or prose link to `/brands/*` | `{ guide_slug, brand_slug, block, position }` |
| `guide_product_click` | Click on a product in `product-grid` | `{ guide_slug, listing_id, position }` |
| `guide_related_click` | Click on a related or pillar link | `{ from_slug, to_slug }` |

The existing `brand_clickout` is reused unchanged downstream. A GA4 exploration joins guide sessions to brand clickouts.

### 4H. Editorial workflow (P0, process not code)

- One guide = one PR in web-client, containing:
  - the Markdown file;
  - the images;
  - any internal-link config;
  - a checklist ticked in the PR body: facts checked against sources, receipts rule, cultural review if needed, and no ratings or "best" without criteria.
- The question bank lives in a sheet (link in the strategy doc). The roadmap (strategy §6) is the source of order.

### 4I. Wave 1 content (P1, after the system)

Wave 1 is the 12 guides in strategy §6. The three directory guides inherit the spec in `seo-aeo-category-brand-pages-prd.md` §5C: titles, slugs and data rules.

---

## 5. Not doing now

- A blog, RSS feed, comments, author pages or newsletter.
- A headless CMS.
- Translations or hreflang.
- `.md` mirrors of guides for AI tools. See `llms-txt-prd.md` P2, which depends on evidence from crawl logs.
- Comparison pages naming competitors.
- An on-page AI chat about a guide (UX review kill list: no unsupervised chatbot).

---

## 6. Acceptance Criteria

### System
- [ ] A new guide is published by adding one `.md` file. No component, route or en.json change is needed (shown by a test fixture guide).
- [ ] Build fails when:
  - a required frontmatter field is missing;
  - a slug is duplicated or mismatched;
  - the answer is outside 35–70 words;
  - an answer guide has no sources;
  - a featured or related slug doesn't exist;
  - a directive is unknown (unit tests for each).
- [ ] `status: draft` guides return 404 and are absent from hubs and the sitemap.
- [ ] `/guides`, `/guides/:pillar` and `/guides/:slug` return 200 with self canonicals and `index, follow`. An unknown slug returns 404.
- [ ] Raw server HTML (no JS) contains the H1, answer, body text, every data-block row and the FAQ.
- [ ] JSON-LD contains `Article` (author/publisher → `#organization`, no Person), `BreadcrumbList`, `FAQPage` matching the visible FAQ, and an `ItemList` per brand list with items → `/brands/:slug`.
- [ ] `article:modified_time` and the sitemap `lastmod` equal `reviewed`. The visible date is never the render date.

### Data blocks
- [ ] Adding a brand to `DELISTED_BRAND_SLUGS` removes it from every `brand-list` and hides its `brand-card` (unit test).
- [ ] "Duties included" renders only for `duties === 'ddp'`. Missing or stale shipping data renders no shipping claim (unit test).
- [ ] A `brand-list` resolving to fewer than 5 brands sets `noindex` unless `minBrandsReason` is set (unit test).
- [ ] Data blocks make no uncached Sharetribe query per page view (verified in a test with a mocked SDK call count).
- [ ] Brand rows and brand cards link to `/brands/:slug`, never to brand stores.

### Occasions
- [ ] An occasion guide renders on `/occasions/:occasionSlug` above the grid. Its `/guides/:slug` path 301s there, and the canonical is the occasion page.

### Freshness and links
- [ ] `yarn guides:report` lists overdue guides, guides naming delisted brands, guides below the minimums and occasion guides due within 8 weeks.
- [ ] Category and brand pages show matching guides. The footer links `/guides`. The homepage FAQ links Pillar 1 guides once they're published.

### Analytics
- [ ] `guide_view` and `guide_brand_click` fire with the listed properties (P1).

---

## 7. Risks

| Risk | Mitigation |
|---|---|
| Rendering Markdown with directives adds bundle weight | Render on the server; ship only what the guide route needs (Loadable). Check the guide route's JS size in the PR. |
| Data blocks hit the Sharetribe rate limit | Per-brand caches and sitemap-time price values (4B) |
| Stale guides erode trust | §4F report; the strategy cadence counts refreshes as output |
| Occasion guides and pages compete for the same query | One canonical per intent (4C) |
| Untrusted Markdown injection | Content is in the repo and reviewed in PRs; still run `rehype-sanitize` with an allow-list |

---

## 8. Open Questions for Dev Lead

- Directive syntax: `remark-directive` (a new dependency) or a small custom parser on top of `remark-parse` v9? Check version compatibility with `unified` 9.
- Should guide content be bundled into the server build or read from disk at startup? Either way it must work on Render, with no file reads per request.
- Where to compute the per-brand "min listing price in USD" value: the sitemap build or a separate cached job.
