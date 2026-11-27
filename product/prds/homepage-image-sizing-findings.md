---
title: Homepage image sizing — findings and changes
status: implemented (web-client branch feat/homepage-bigger-images, uncommitted)
date: 2026-11-27
owner: Parin
related: homepage-hero-prd.md, brand-hero-card-webclient-prd.md, homepage-redesign-prd.md
---

# Homepage image sizing — findings and changes

## 1. Why

The owner felt the homepage images were too small on desktop and on mobile. A
panel review (UX design, UX research, PM, dev lead) looked at it, mockups were
made from the live page, and the options below were picked and built.

**Success measure (not yet instrumented as a test):** homepage-to-listing and
homepage-to-brand clicks per session, and scroll depth past the hero. Compare
four weeks before and after release.

## 2. What we measured (before the change)

Local dev server, 2026-11-27. Desktop at 1421px wide and 2x pixel density,
mobile at 386–390px. Sizes are the rendered image box in CSS pixels.

| Section | Desktop | Mobile | Verdict |
|---|---|---|---|
| Hero brand card | **340×340, 24% of width** | 315×315, 82% | Desktop too small; mobile fine |
| Occasion mosaic | 561×398 ×2 | 158×197 tiles (swipe) | Fine; `sizes` attribute wrong |
| Brand Spotlight banner | 1421×280 | 386×190 | Not changed |
| Spotlight bestsellers | 254×339 ×4 | 153×191 ×2 | Not changed (see §5) |
| New from India | 266×355 ×4 | 174×218 ×2 | Not changed (see §5) |
| Craft Stories tiles | 450×220 ×3 | **354×110 strips** | Mobile too short |
| Earned Its Place photo | **304×228 ×3.3** | **279×209** | Small and short |

## 3. What changed

| # | Change | Desktop | Mobile |
|---|---|---|---|
| 1 | Hero brand card 340 → **440px**, overlay type scaled up (name 26→30px, tagline 13.5→14.5px, logo 40→44px). `sizes` → 440px; Shopify fallback image width 700 → 900 | 440×440 | unchanged |
| 2 | Mosaic `sizes` now follows the tile count (2 tiles → 600px / 50vw) instead of a flat 25vw | same size, correct file | unchanged |
| 3 | Craft Stories mobile: one wide 16:10 lead tile + two 4:5 tiles side by side, 14px titles in the half tiles, `object-position: center 25%` so heads are not cropped | unchanged (3 × 220px row) | 358×224 + 174×218 ×2 |
| 4 | Earned Its Place desktop: **2.5 cards** in view from 1024px (was ~3.3) | 411×308 (+83% area) | unchanged |
| 5 | Earned Its Place mobile: **4:5 portrait** main photo via a new `portrait-card` image size | unchanged (4:3) | 279×348 (+66% area) |

Verified after the change on the dev server (1280×820, 1440×900, 390×844): sizes
above, no page errors, the portrait file (960×1200) loads on mobile and the 4:3
file (800×600) on desktop, `/brands` carousel cards unchanged (310px). Not
checked on a physical phone, and not checked on production.

## 4. Tradeoffs we accepted

- **Hero vs. the trust strip.** The bigger card makes the hero ~100px taller. The
  "23 brands, hand vetted" strip now ends at y=896: still on screen at 1440×900,
  **below the fold at 1280×820** (it was at y=796, on screen). 500px was mocked
  and rejected because it pushes the strip off even at 900px tall.
- **Page length:** about +200px on mobile (Craft Stories +97, Earned Its Place
  +140; whole page 5,275 → 5,479px) and about +200px on desktop (hero +100,
  Earned Its Place +107).
- **Desktop brand carousel shows 2.5 brands instead of 3.3.** The cut-off third
  card is the swipe cue.
- **Extra image URLs in the brand product payload.** Every query that feeds
  brand product photos now also asks for `portrait-card` / `portrait-card2x`
  (`BrandsPage.duck.js`). That includes `/brands` and category pages, which don't
  use them. Only URLs are added; nothing extra is downloaded there.

## 5. Options considered and not taken

| Option | Why not |
|---|---|
| Hero card at 500px | Trust strip falls below the fold at 1440×900 too |
| Craft Stories mobile tiles 110 → 200px, stacked | +270px of page for three photos; the grid gives two-thirds of the gain for a third of the length |
| Earned Its Place desktop 3 across at 4:5 | Tall narrow cards look thin on desktop; crops cut product out (Fizzy Goblet became shins) |
| Spotlight bestsellers / New from India 4 → 3 per row on desktop | Panel split: fewer products in view hurts comparison browsing. Revisit with click data |
| New from India 1 per row on mobile | 2-up is the norm for scanning products on a phone |
| Making the mosaic bigger | Already the largest images on the page; some occasion photos are low-resolution originals (one served at 284×355) and would look soft larger |

## 6. How to adapt later

All the knobs, in one place:

| To change | Where (web-client `src/`) |
|---|---|
| Hero card width | `HeroSection.module.css` `.brandTrack` and `.brandSkeleton` `max-width` (keep both equal, or the page jumps on load); `BrandHeroCard.js` `HERO_IMAGE_SIZES` |
| Hero overlay type | `BrandHeroCard.module.css`, the `--viewportLarge` block at the end |
| Mosaic `sizes` | `CategoryShowcase.js` `mosaicImageSizes()` (assumes the 1200px container) |
| Craft Stories mobile layout | `CraftStories.module.css`: `.tiles` grid, lead-tile rule, `.tileImage` `object-position` |
| Brand carousel width on the homepage | `BrandCarousel.module.css` `.cardWide` (opt-in via `cardSize="wide"` in `EarnedItsPlace.js`; other pages use the default) |
| Brand photo shape on mobile | `BrandPhotoCard.module.css` `.mainPhotoPortrait`; breakpoint `PORTRAIT_MEDIA` in `BrandPhotoCard.js` |
| Portrait crop size | `BrandsPage.duck.js` `PORTRAIT_CARD_IMAGE_VARIANTS` (480×600 and 960×1200) |

**Rollback:** each change is independent. Remove `cardSize="wide"` to restore
the desktop carousel; delete the `portrait-card` fields to fall back to 4:3 on
mobile (the card detects missing portrait files and keeps the 4:3 frame).

## 7. Open items

1. **Trust strip at 1280×820.** If it must stay visible on smaller laptops, trim
   the hero's vertical padding (`MelaHomePage.module.css` `.heroSection`,
   currently 2.5rem / 3rem from 1024px) or move the category pills into the empty
   space under "Explore Brands".
2. **Measure.** Add the before/after comparison in §1 to the analytics dashboard
   once the change is in production.
3. **Low-resolution occasion photos.** Some mosaic source images are under 300px
   wide. Worth a data pass before the mosaic is ever enlarged.
4. **Spotlight bestsellers / New from India** 3-per-row on desktop: revisit with
   click data (§5).

## 8. Artifacts

- Mockups (before/after HTML + PNG): `nimbalyst-local/mockups/homepage-hero-desktop-*`,
  `homepage-craft-stories-mobile-*`, `homepage-brand-photo-carousel-*`
- Replicas of the pre-change page: `nimbalyst-local/existing-screens/homepage-hero-desktop.mockup.html`,
  `homepage-craft-stories-mobile.mockup.html`, `homepage-brand-photo-carousel-{desktop,mobile}.mockup.html`
