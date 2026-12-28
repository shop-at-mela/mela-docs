# Pricing panel, part 2: routing rules and a low-burn order test (2026-12-23)

Follows [pricing-panel-2026-12-23.md](pricing-panel-2026-12-23.md). Same panel, same cost model, plus new price data pulled from the brands' own stores today.

**The owner's proposed rules:**
1. DDP and priced in $: use the price as-is; the brand ships to the customer.
2. DDP and priced in ₹: convert to $.
3. DDU and priced in $: add 25%, and call it out on the product and cart pages.
4. DDU and priced in ₹: convert to $ and add 25%.
5. Ships to the US for free: the brand ships to the customer.
6. Ships to the US for a fee: the brand ships to India, and Mela ships to the US, with an extra shipping fee at checkout.

**Goal:** learn as much as possible, with minimal burn. Treat duties and shipping as customer-acquisition cost (CAC) instead of paying Meta and Google, if word of mouth follows.

> Model figures are estimates. Courier rates are aggregator estimates, duty is 25% (a broker should confirm), and the carrier door fee comes from FedEx and DHL fee pages that aren't US-specific. Store prices were pulled today from the brands' public product feeds. Model: `nimbalyst-local/pricing-2026-12-23/routes.py`.

---

## Decisions you owe

1. **Price items at the brand's own US price, not the converted India price.** For DDU brands, add 25% for duties (rules 2–4 change). The converted India price understates what Mela actually pays by 20–100% for 9 of the 20 live brands (see A). Five of them (House of Chikankari, aagghhoo, Saphed, Needledust, and Isharya, whose catalog prices are still stale ₹ prices) are already listed below their US price on Mela today. Recommend yes.
2. **Send DDU brands through the India hub instead of shipping direct with a bill at the door** (rules 3–4 change). Shipped direct, the shopper or Mela pays a carrier fee of about $17–22 on top of the duty, and the shopper gets the surprise bill that the feedback log flags as the trust breaker. The hub costs less for every DDU cart modelled. Recommend yes.
3. **One delivery fee from Mela: $10 under $100, free at $100 and over.** This replaces a per-brand fee at checkout (rule 6). Recommend yes.
4. **Test with 8 brands, not 20:** Nicobar, Tarinika, House of Chikankari, Isharya, Fizzy Goblet, Banjaaran, Hemant & Nandita and Needledust. **Leave out** Gully Labs (about $78 loss per order), Alternate India and Polite Society ($23–32 loss), kids' brands (the legal check from part 1), Saphed (made to order, email-only for the US) and Pluchi (doesn't ship).
5. **Start week 1 with direct-only brands** (Banjaaran, Hemant & Nandita, Nicobar carts of $200+). This needs no India person while the hub is set up. Recommend yes.
6. **Run a "first delivery on us" window of 2 weeks, capped at $300,** with a referral card in every parcel. This tests duties and shipping as CAC. Recommend yes, after the first 10 orders at normal pricing.
7. **Show both buttons on product pages, "Buy with Mela" and "Buy from the brand",** so you learn what Mela's layer is worth. Recommend yes.

**Checks only you can do:**
- **The India person's export setup.** Commercial e-commerce exports usually need an exporter code and GST registration, or an aggregator that accepts the sender's KYC for commercial parcels. Ask 2 aggregators.
- **One self-test order per route,** shipped to a friend in the US. Use one hub order (House of Chikankari) and one direct order (Banjaaran or Nicobar).
- **Courier and broker quotes,** still open from part 1.

---

## The answer in one paragraph

Your rules are close, but two of them cost money you don't need to lose. First, **the brands already charge US shoppers 1.4–2.0× their India price** (Nicobar 1.49×, Fizzy Goblet 1.41×, Tarinika 1.97×, Isharya 1.37×, Hemant & Nandita 1.56×). Four INR-only stores quietly charge US visitors 1.2–1.5× more than the India price Mela shows. So "convert the ₹ price" sells below what Mela pays. Second, **DDU direct shipping is the worst route**: duty plus a carrier fee at the door, and the surprise bill shoppers hate. The fix is one per-item price that matches the brand's own US price (plus 25% for DDU brands), one Mela delivery fee, and routing every order the cheapest way behind the scenes. Then Mela is **never more expensive than buying direct, and usually $20–50 cheaper**. Most of that saving comes from routing, not cash burn: modelled loss is about **$6–16 per order on the recommended brands**, mostly payment fees and a returns reserve. That's well under the $35–90 a paid channel spends to win a fashion customer. Whether that spending counts as CAC depends on one number the test must measure: referred orders per buyer.

---

## A. New evidence: what the brands already charge US shoppers

**Brands with a separate US store** (same products matched by handle across the India and US stores, pulled 2026-12-23):

| Brand | Products matched | US price ÷ India price (median) | Middle half | Duties | US shipping |
|---|---|---|---|---|---|
| Nicobar | 937 | **1.49×** | 1.47–1.51× | Included (DDP) | $30 under $150, free at $200 |
| Fizzy Goblet | 341 | **1.41×** | 1.30–1.58× | At the door (DDU) | $15 under $100 |
| Tarinika | 1,392 | **1.97×** | 1.82–2.18× | At the door (DDU) | $7.99 under $99 |
| Isharya | 319 | **1.37×** | 1.36–1.95× | At the door (DDU) | $25 under $250 |
| Hemant & Nandita | 347 | **1.56×** | 1.41–1.57× | Included (DDP) | Free at $199 |

**INR-only stores, as seen from a US session** (one product each, so treat as a signal, not a census):

| Brand | India price | Price shown to a US session | Uplift |
|---|---|---|---|
| House of Chikankari | ₹3,650 | ₹5,110 | **1.40×** |
| aagghhoo | ₹1,499 | ₹2,248 | **1.50×** |
| Saphed | ₹6,999 | ₹9,099 | **1.30×** |
| Needledust | ₹499 | ₹599 | **1.20×** |
| Masilo, SuperBottoms, Ankid, Alternate India, Gully Labs, Polite Society, Baby Forest | — | Same as India | 1.0× |
| ChooseKind | ₹3,499 | $39 | 1.03× |

**What this means:**
- **"Convert ₹ to $" (rules 2 and 4) would sell below cost for 9 brands** before shipping is even counted, because the brand charges a US address 1.2–2.0× its India price. Mela already uses USD prices for most of the brands with a US store, but **five brands are listed below their US price today**: House of Chikankari, aagghhoo, Saphed and Needledust (converted India price), and Isharya (stale ₹ catalog prices; noted 2026-10-09).
- **It's the best evidence yet on the premium question.** Five established brands have sold to US shoppers at about 1.4–2× India prices, with shipping on top. That proves a market exists at that price, though not how big it is. It also resets the reference point from part 1: Neha's "30–50% over India" is already exceeded by the brands' own US stores.
- **Hub routing earns Mela a spread on these brands.** Mela buys at the India price and sells at the brand's US price. The spread pays for shipping.

---

## B. Your six rules, one by one

| Rule | Keep? | What to change and why |
|---|---|---|
| 1. DDP + $: price as-is, direct | **Keep** | But the brand's shipping fee still applies under its threshold (Nicobar $30 under $150). Below the threshold, send the order through the hub or charge Mela's delivery fee. |
| 2. DDP + ₹: convert | **Change** | Use the brand's **US-session price**, not the India price. For Gully Labs, the brand's international shipping (about ₹6,000) makes every order lose about $70. Drop it from the test. |
| 3. DDU + $: +25%, call it out | **Keep the 25%, change the route** | Shipped direct, the carrier bills duty plus a processing fee (FedEx lists about $22 per informal entry; DHL about $17.50 or 2%) to whoever is on the parcel. Route through the hub and ship DDP, so the shopper never meets a door bill. |
| 4. DDU + ₹: convert, +25% | **Change** | Same two fixes: use the US-session price, and route through the hub. |
| 5. Free shipping: direct | **Keep, for DDP brands only** | Free shipping isn't duty-free (Tarinika, Fizzy Goblet and Isharya are free over a threshold but DDU). Rule 5 applies only when the brand is DDP. |
| 6. Paid shipping: hub, extra fee at checkout | **Keep the hub, change the fee** | A per-brand fee makes the cart price jump depending on which brand is in it. Use one Mela delivery fee ($10 under $100, free at $100+) and let routing absorb the difference. |

**The missing rule:** the displayed price must not depend on the route. The shopper sees one price per item. Mela picks the route per order, out of sight. Otherwise the same kurta shows a different price depending on what else is in the cart.

**The routing rule that replaces 1–6:**
1. **Direct** if the brand is DDP **and** shipping is free for this cart.
2. **Hub** for everything else (DDU, paid shipping, no US shipping). Mela ships DDP.
3. **Exception:** if direct costs no more than hub + $15, go direct (fewer hands and faster), even when the hub is slightly cheaper (for example Hemant & Nandita).

---

## C. Per-order economics, recommended policy

Policy: parity price (the brand's own US price, +25% if DDU), $10 delivery under $100 and free at $100+, Mela pays all duty, cheapest route. Columns are per order, in USD.

| Cart | Shopper pays on Mela | Buying direct from the brand, delivered | Route | Mela's loss (with 6% returns reserve) | Cash loss only |
|---|---|---|---|---|---|
| Tarinika, 4 pieces, $100 | 125 | 145 | hub | **−10 (profit)** | −17 |
| Tarinika, 1 pendant | 41 | 59 | hub | 6 | 4 |
| House of Chikankari, 1 kurta | 79 | 121 | hub | 6 | 1 |
| Isharya, earrings | 84 | 119 | hub | 6 | 1 |
| Nicobar, 1 kurta | 69 | 89 | hub | 16 | 12 |
| Nicobar, 3 pieces ($178) | 178 | 178 | direct | 16 | 5 |
| Fizzy Goblet, 1 pair | 125 | 145 | hub | 19 | 12 |
| Needledust, juttis | 83 | 136 | hub | 20 | 15 |
| Banjaaran dress | 245 | 245 | direct | 22 | 7 |
| Hemant & Nandita top | 298 | 298 | direct* | 22 | 4 |
| *Left out of the test:* | | | | | |
| Polite Society top | 91 | 128 | hub | 23 | 18 |
| SuperBottoms, 2 packs | 64 | 107 | hub | 28 | 24 |
| Alternate India sandals | 104 | 136 | hub | 32 | 26 |
| Gully Labs sneakers | 129 | 194 | direct | 78 | 71 |

*Hub is $8 cheaper, but the direct-route exception applies.

**Pattern:** brands that already charge US shoppers more lose Mela little or nothing. Brands that charge US shoppers the India price lose Mela $20–80 per order, because Mela pays the shipping their price never included. That's the test-brand rule in decision 4. It also gives a later test arm: price the no-uplift brands at 1.4× India, the median that peer brands charge, and see whether they still sell.

**Model assumptions:**
- ₹92.85 to $1, plus 1.5% to pay ₹ stores.
- Card processing 2.9% + $0.30.
- 6% reserve for returns and damage.
- Duty 25%, valued at Mela's selling price (the export sale), not the India purchase price.
- Hub costs: ₹80 domestic + ₹250 handling, a courier estimate of ₹1,400 per 500 g, and a $5 DDP fee.
- Weights are assumed by category.

---

## D. The options

| | Option | Burn per order | What you learn | Catch |
|---|---|---|---|---|
| 1 | Your rules as written | $17–69 on ₹ brands (India price × 1.25 + $10 fee) | Demand at prices below cost | Sells below cost; DDU door bills; cart price jumps |
| **2** | **Parity price + cheapest route (recommended)** | **About $6–22 on the 8 test brands** | Demand at a price that already exists in the market; route costs; door-bill-free experience | Needs the India person's export setup for hub orders |
| 3 | Direct-only start (week 1) | About $5–7 cash per order | Will anyone buy through Mela instead of the brand? | Only 3 brands, mostly $150+ carts |
| 4 | Delivery as CAC (first delivery and duties free) | Option 2 + $10–25 | Does free delivery lift conversion, and does it bring referrals? | Can fake demand if run first; cap it and run it after a baseline |

**Recommended sequence:**
- Option 3 in week 1, while the hub gets set up.
- Option 2 from week 2.
- Option 4 as a 2-week window once 10 orders have come in at normal pricing.

---

## E. Duties and shipping as CAC: the math

- **Paid benchmark:** fashion and apparel CAC is about $35–90 per new customer across benchmark sets. Meta's median CPA was about $40 in one 2026 dataset, and up to $91 for a new customer in another.
- **Mela's spend per first order** on the recommended policy is about $6–22, or about $10–25 more during the free-delivery window.
- **Effective CAC = spend per first order ÷ (1 + referred buyers per buyer).** At $20 spend and 0.3 referred buyers per buyer, effective CAC is about $15.
- **The honest version:** subsidy counts as CAC only if it brings back something you can measure. Spend that doesn't produce referrals or repeat orders is just a discount. So:
  - **Repeat at full price** is the real demand signal. The first-delivery perk applies once per customer.
  - **Referred orders per buyer** is the CAC signal. Put a printed card in every parcel with a personal code: "Give a friend free delivery on their first order." Add a required "How did you hear about us?" field at checkout, and use a separate link for each WhatsApp group (the UTM tracking is already live).
  - **Kill rule:** after 30 orders, fewer than 0.1 referred orders per buyer (3 total) means word of mouth isn't happening at this scale. Stop the subsidy and treat delivery as a cost to price in.
- **Why this route is unusually CAC-friendly:** most of the shopper's saving against buying direct ($20–50) comes from routing, not subsidy. It holds up after the test, so it isn't a fake signal. That's true only while brands keep their US uplift, which is another reason to tell them (part 1, decision 6).

---

## F. What the test should teach you, and how you'll know

| # | Learning | How it's measured | Signal |
|---|---|---|---|
| L1 | Will strangers pay the brand's US price through Mela? | Paid orders from people you don't know | ≥15 in 6 weeks = pass; <8 = fail (as in part 1) |
| L2 | What is Mela's layer worth (duties included, one cart, US support)? | "Buy with Mela" vs "Buy from the brand" click share on the same product page | Mela ≥40% of buy clicks |
| L3 | Does hub delivery time (about 11–17 days vs 6–10) cost orders? | Abandonment after the delivery date shows; post-purchase "was it worth the wait?" | Qualitative + drop-off |
| L4 | Does the $100 free-delivery line raise basket size? | Share of carts at $100–130 | Clustering just above $100 |
| L5 | Does free delivery lift conversion? | Conversion in the window vs before it | Big effects only at this volume |
| L6 | Is there word of mouth? | Referred orders per buyer; code redemptions | ≥0.1 continue; ≥0.3 strong |
| L7 | Will they buy again at full price? | Repeat orders within 60 days | Any repeat is a strong signal at n=30 |
| L8 | Do real costs match the model? | A per-order ledger: actual courier, duty, fees, days, damage | Within ±20% of model |
| L9 | How do brands react? | Replies from the 4–6 brands told in advance | ≥2 ask about wholesale or direct listing |
| L10 | Which brands and categories sell to whom? | Orders by brand, channel, diaspora vs not | Directional |

**Honest limit:** 30–40 orders can't settle fine A/B questions (L5 especially). They can show large effects, a working route and real costs. Treat L2, L6 and L7 as the most valuable reads.

**Budget and caps:**
- About 40 orders × about $15 average ≈ **$600**.
- Plus the free-delivery window, **capped at $300**.
- Plus 2 self-test orders (about $150).
- **Total about $1,000**, with stop rules: halt if the average loss passes $25 per order or any route loses a parcel twice.
- Shoppers pay upfront, so no inventory or working capital is at risk.

**Running it without building checkout:** list the 8 brands' test items with a "Buy with Mela" button that opens a Stripe payment link or a short order form. Fulfil by hand and track everything in a sheet. Build the Sharetribe transaction flow only if T2 passes.

---

## G. Product and cart page copy (rule 3's callout)

Don't show duties as a "+25%" surcharge line. That reads as a fee added on. Show one price, with what's inside it:

- **Product page:** "$79 · US duties included · nothing to pay at your door". Expandable "What's in this price":
  - Item: $55 (House of Chikankari's own price for US orders)
  - US import duties: $14, paid by Mela
  - Delivery: $10, free on orders over $100
  - Arrives: [date range]
- **Cart:** the same lines summed, plus "Delivery free over $100: add $21 more".
- **Optional, with care:** "About $121 if bought direct (₹ price, ₹2,950 shipping and duties at the door)". This is a comparative price claim, so show it only where it was checked at the last price fetch, with the date. Get the attorney's view first.
- Keep the part 1 rules: no "fair price" claims, and no ₹ as the headline. Name where things are made, never label the shopper.

---

## H. What the product fetcher should capture (for the PRD, not built yet)

Per brand:
- Duty terms, shipping type, fee and threshold (already in `shopify_brands.py`).
- **New:** a US-price source:
  - `usd_store` for brands with a separate US store (Nicobar, Fizzy Goblet, Tarinika, Isharya, Hemant & Nandita, Banjaaran, Suta, Vilvah, Daughters of India).
  - `us_session` for ₹ stores with an international uplift.
  - `india_price` for ₹ stores without one.
- **New:** an `intl_uplift` factor per ₹ store, measured on a 10–20 product sample from a US session. Shopify market adjustments are usually one percentage per market, but check that it's uniform per brand.

Per item:
- India price.
- US price, with its source.
- Weight in grams. The product feeds carry it for Fizzy Goblet, Hemant & Nandita and some Isharya items, but not Nicobar or Tarinika, so fall back to category defaults.
- Stock.
- Fetch date.

Computed per item:
- Mela price: US price, plus 25% if DDU, rounded to a price point.
- Estimated cost by route, and the cheaper route.
- Estimated loss or margin.
- A test-eligibility flag (estimated loss ≤ $15 at a typical cart).

Fetch notes:
- Plain `curl` gets a bot check on these stores. The scraper's Python `requests` client works.
- Matching by handle across India and US stores found 94–98% of US products for 4 of 5 brands (Isharya 21%, because its US store carries a different range).
- Re-fetch prices weekly, and reprice when FX moves more than 2%.

Per the usual flow, this goes into a PRD in `mela-docs/product/prds` before anything is built.

---

## Panel (same seven, condensed)

- **0-to-1 marketplace operator:** "Start this week with the three direct brands and a payment link. No India person, no code. You'll have real orders before the hub is ready." *Ignore:* building the fetcher before 10 orders.
- **Lean validation coach:** "Put both buttons on the page. Mela's share of buy clicks is the cheapest big learning here. Write the kill rules now, especially the referral one." *Ignore:* A/B testing price at 30 orders.
- **Cross-border logistics operator:** "Never ship DDU into a Mela order: duty, a $17–22 carrier fee and an angry customer. Ship hub parcels DDP at the real sale value. Sort out the sender's export paperwork before the first hub order." *Ignore:* consolidating multi-brand carts until it happens naturally.
- **Pricing strategist:** "Match the brand's own US price. It's a price the market already accepts and the shopper can check. One delivery fee, free at $100. Round to price points." *Ignore:* cost-plus pricing from part 1 for brands that have a US price; parity replaces it.
- **Consumer psychologist:** "'Same as the brand's US price, duties included, nothing at your door' answers the overpaying fear outright. Don't print +25%; print what's inside the price." *Ignore:* scarcity badges.
- **Diaspora D2C founder:** "Gift buyers care most about the door bill, because the recipient pays it. 'Nothing to pay at the door' is the gift message." *Ignore:* pushing Neha-type shoppers before parity is proven.
- **Skeptical investor:** "The routing spread is real, but it lives on the brands' US markups, which they control. Tell them before they notice. Fine to call delivery CAC, but only with a referral number attached." *Ignore:* subsidy beyond the $300 cap without referrals.

**The one disagreement:** run the free-delivery window early (operator, D2C founder: it makes the first orders easier) or late (coach, investor: it hides real demand). Recommended: after the first 10 orders at normal pricing, so there's a baseline to compare against.

---

## Not verified

- Store prices are from public product feeds pulled 2026-12-23. The INR-store uplift comes from **one product per brand**.
- Carrier door fees come from FedEx and DHL pages that may not be the current US rates.
- Courier costs and the 25% duty are carried over from part 1, and still need quotes.
- Item weights are assumed. The customs-value treatment for hub parcels (selling price, not purchase price) is the conservative reading; confirm with the broker.
- Export setup for the India sender (exporter code, GST, aggregator KYC) is unconfirmed.
- No shopper has seen any of these prices.

## Sources

- CAC benchmarks: [First Page Sage via Prospeo](https://prospeo.io/s/cac-for-ecommerce), [MobiLoud](https://www.mobiloud.com/blog/average-customer-acquisition-cost-for-ecommerce), [ATTN Agency](https://attnagency.com/blog/cac-benchmarks), [Triple Whale Meta benchmarks](https://www.triplewhale.com/blog/facebook-ads-benchmarks), [Wicked Reports](https://www.wickedreports.com/blog/paid-traffic-truth-dtc-benchmark-jul-19-25-2026), [Eightx](https://eightx.co/blog/average-cac-ecommerce-vertical)
- Carrier door fees: [FedEx ancillary charges](https://www.fedex.com/fragments/ancillary/en-us/tc), [DHL customs services](https://www.dhl.com/us-en/home/express/products-and-solutions/products-and-services-overview/customs-services.html)
- Brand stores' public product feeds and shipping registry (`shopify_brands.py`), checked 2026-10-04 to 10-08 and 2026-12-23.
