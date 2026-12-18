# Brand pages speed (/brands and /brands/{slug})

Date: 2026-12-17. Status: in build. Scope: web-client only, no visual redesign.

## Problem

Measured on production, 2026-12-17:

| Page | Server response | HTML (uncompressed) |
|---|---|---|
| / | 0.24 to 0.53s | 44KB |
| /brands | 2.9 to 3.1s | 4.2MB |
| /brands/suta | 1.8 to 2.4s | 1.9MB |
| /brands/nicobar | 3.6 to 4.5s | 3.9MB |
| /brands/tarinika | 6.1 to 6.6s | 7.3MB |

The visible markup is only 55 to 82KB. The rest is listing data embedded for the browser: every
product of the brand, every photo of every product, full descriptions. /brands stores its
bestseller data twice.

## Changes

1. Homepage fixes carried over: no Mapbox on these routes, `q:75;f:auto` on card images,
   width-limited hero image with high priority, lazy brand logos.
2. Card queries ask for one image per listing and only the fields a card or the hand-off to the
   product page reads (`LISTING_CARD_FIELDS`).
3. /brands embeds only the products it picked, once.
4. /brands/{slug}: the server embeds only the products in the first view (featured, first 12 of the
   grid, occasion panels) plus the full product count. The browser then loads the full list, as it
   already did. The server keeps each brand's first view, and each
   brand's bestseller query for /brands, in memory for 5 minutes (`src/util/serverCache.js`). When
   a refresh fails, usually on the Sharetribe rate limit, it serves the last good copy.
5. The browser no longer empties the product grid while it refreshes the list.

## Must not change

Product order, product count, occasion panels, structured data, links in the server HTML, infinite
scroll, the $0 product filter.

## Trade-off

A product closed or repriced in Sharetribe can show in the first view for up to 5 minutes, until
the browser refresh replaces it.
