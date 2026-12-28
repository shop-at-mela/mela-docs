# Pricing panel: taking orders before brands sign up (2026-12-23)

**Question:** Mela starts taking orders. A US shopper pays Mela, Mela buys on the brand's Indian store, and a person in India ships the order to the US. How should Mela price, how does it test demand without burning money, and will US shoppers pay a premium for access?

**Assumptions (from the owner, 2026-12-23):**
- Mela will form an entity and take payments.
- "1:1" means converting the India price at the exchange rate, then adding shipping and duties.
- Use average US shipping costs; ignore delivery-zone effects.
- The test budget isn't set yet, so the tests are tiered by cost.

**Evidence:**
- Catalog prices from the production CSVs (`Mela-scrapper-integrations/scrapper_csvs/*/classified_products_prod/`).
- Mela's price display, captured from production on 2026-12-17.
- Feedback log F-001 to F-063, and the personas (hypotheses).
- Web research on shipping and duties (sources at the end).
- The cost model: `nimbalyst-local/pricing-2026-12-23/model.py`.

**Exchange rate:** ₹92.85 per $1 (2026-12-23).

> **Nothing in the cost model is a quote.** Courier rates are aggregator estimates, and US duties on goods made in India changed several times in 2026, with sources disagreeing today. Get 2 courier quotes and one customs broker's answer before setting any price.

---

## Decisions you owe

1. **Pricing model:** adopt **"delivered price"**, one all-in price per item with duties and shipping included, plus a multi-item delivery discount. Keep "price + shipping + duties" only as the comparison arm in the test. Recommend yes.
2. **Stop showing the ₹ price as a headline** next to transactable items. Move it into a "what's in this price" breakdown. Recommend yes. Brand pages show it on every card today.
3. **Who the first test targets:** gift buyers and shoppers with no India price in mind, not Neha-type shoppers who price-check India. The cost floor can't meet Neha's 30–50% markup ceiling on this route (see A). Recommend yes.
4. **Exclude kids' products from the first paid test** until an attorney confirms what US children's-product rules require of Mela as the seller and importer (see E). This removes Mela's strongest category, so it's your call.
5. **Test budget:** pick a tier. **Tier 1** about $300 and 1 week (survey only). **Tier 2** about $1,000–1,500 and 3 weeks (30 real orders, recommended). **Tier 3** about $3,000+ (two price arms, more channels).
6. **Tell the test brands?** Recommend telling 4–6 brands before ordering from them: "we're sending you US orders; let's talk wholesale once there's volume." The orders become the pitch that solves the chicken-and-egg problem.

**Checks only you can do:** get 2 courier quotes (500 g, 1 kg and 2 kg, DDP to the US, commercial export with KYC) and one customs broker's answer on today's duty for cotton apparel, leather footwear and fashion jewelry from India.

---

## The answer in one paragraph

On this route, **landed cost alone is 1.5–2.8× the India price**, before Mela earns anything. Shipping and duties don't shrink with the item, so small single items are the worst case: a ₹1,500 kids item costs about $45 to land, almost 3× its $16 India price. That rules out winning on "fair markup over India", which is how Neha judges price. Mela can still win, but against different reference points: what similar handmade pieces cost in the US, the wait for the next India trip, and "nobody else here has this". So price all-in, show the breakdown honestly rather than hiding it, push baskets above about $100 with a real delivery discount, and target gifts and non-diaspora shoppers first. The path to Neha's price band runs through brand wholesale pricing (about 1.55× India price at 30% off), which only real orders can unlock. **The proxy route is for proving demand, not for long-term margin.**

---

## A. The cost floor

### What Mela sells today

Live brands, in-stock items priced in INR (5,691 items; delisted brands excluded):

| | 25th pct | Median | 75th pct | 90th pct |
|---|---|---|---|---|
| All | ₹1,999 ($22) | ₹3,195 ($34) | ₹5,490 ($59) | ₹7,999 ($86) |
| Baby and kids | ₹720 ($8) | ₹1,950 ($21) | ₹3,995 ($43) | ₹5,500 ($59) |
| Fashion | ₹2,290 ($25) | ₹3,270 ($35) | ₹6,900 ($74) | ₹8,999 ($97) |
| Jewelry (Isharya) | ₹3,499 ($38) | ₹4,799 ($52) | ₹6,299 ($68) | ₹10,499 ($113) |

**70% of items are under ₹4,500 ($48), and 93% are under ₹9,000 ($97).** The typical item is exactly where shipping hurts most.

**Eight brands already set their own USD prices** (Nicobar median $55, Tarinika $50, Fizzy Goblet $66, Suta $56, Banjaaran $90, Daughters of India $199, Hemant & Nandita $364, Vilvah $27). Their India prices weren't in the data, so their US markup is unknown. Comparing these would show what brands themselves think US shoppers will pay (see test T0).

### Landed cost per basket (model)

Assumptions:
- Economy DDP courier at about ₹1,400 for 500 g plus ₹700 per extra 500 g (aggregator estimate, unverified).
- The India person costs ₹250 per order to receive, check and repack, plus ₹80 domestic delivery.
- $5 per parcel for customs and DDP handling.
- Duty of 25% of item value (US base rate plus the extra 10% on India since July 2026), with a high case of 37%.
- Card and FX fees 4.5%; a 6% reserve for returns, damage and loss.

| Basket | India price | Shipping | Ops | Duty (25%) | **Landed cost** | **× India price** | Price with 15% margin | **× India price** |
|---|---|---|---|---|---|---|---|---|
| 1 kids item, 0.4 kg | $16 | $15 | $9 | $4 | **$45** | **2.8×** | $56 | 3.4× |
| 1 median item, 0.5 kg | $34 | $15 | $9 | $9 | **$69** | **2.0×** | $85 | 2.5× |
| 1 pair juttis, 1 kg | $48 | $23 | $9 | $12 | **$95** | **2.0×** | $118 | 2.4× |
| 2 items, 1 kg | $70 | $23 | $9 | $18 | **$123** | **1.8×** | $153 | 2.2× |
| ~$100 basket, 1 kg | $100 | $23 | $9 | $25 | **$162** | **1.6×** | $202 | 2.0× |
| ~$200 basket, 2 kg | $200 | $38 | $9 | $50 | **$309** | **1.5×** | $383 | 1.9× |

Express shipping adds about $9–20 per order. At 37% duty, every multiple rises by about 0.15.

### Levers on a $100 basket (price with 15% margin, as a multiple of the India price)

| Lever | Price | × India |
|---|---|---|
| Base | $202 | 2.0× |
| No Mela margin | $170 | 1.7× |
| GST refund on export (~5%, needs an Indian exporter setup; unverified) | $194 | 1.9× |
| **Brand wholesale at 30% off** | **$155** | **1.55×** |
| Wholesale + batch freight (shipping cut 40%) | $144 | 1.4× |
| 37% duty | $217 | 2.2× |
| 30% margin | $248 | 2.5× |

**What this means:**
1. **Single cheap items can't work.** Anything under about $25 in India price should only be sold in a set or bundle, or kept out of the test.
2. **Basket size is the biggest lever Mela controls.** The multiple falls from 2.5× to 2.0× between one item and $100.
3. **Only brand wholesale reaches Neha's band.** Margin cuts and GST refunds don't. Demand data is what gets brands to give wholesale prices.
4. **Proxy shipping may beat brands' own US rates.** House of Chikankari charges about $34 per order and Needledust about $45, while the economy aggregator estimate for 1 kg is about $23. Brands that ship may still be cheaper on the proxy route. Check against real quotes.

---

## B. How to show the price

### Price + shipping + duties, or one delivered price?

| | Split: "$34 + $15 shipping + ~$9 duties" | **Delivered: "$85 delivered, duties paid"** |
|---|---|---|
| First impression | Looks cheaper on the card | Looks higher on the card |
| At checkout | The add-ons arrive as a surprise: the exact fear in F-013 and F-022, and extra costs are the most reported reason shoppers abandon checkout | No surprise; what you see is what you pay |
| Diaspora shopper | Can see the India price, but the shipping on a $34 kurta feels punitive | Compares $85 to India's ₹3,195 and feels overcharged unless the breakdown explains it |
| Non-diaspora shopper | Confused by duties | Compares $85 to US boutique handwork: a plausible deal |
| Basket behaviour | Shipping per order nudges people to add items, but resentfully | Needs an explicit delivery discount to reward adding items |
| Fit with the north star (no-surprise purchases) | Weak | **Strong** |

**Recommendation: delivered price, with three supports.**
1. **"What's in this price"** on tap: India price, shipping, duties, Mela's service. Research on cost transparency (Mohan, Buell & John, *Management Science*, 2020) found that disclosing costs can raise willingness to buy. It turns "they're marking it up" into "I can see where my money goes". This is also the "receipts" idea from the moonshot review.
2. **A multi-item delivery discount framed as a gain:** "Add another piece, save $12 on delivery." It passes on the real shipping saving, so it's honest. It also beats a free-shipping threshold, which has to be padded into prices.
3. **A delivery date with a buffer:** "arrives Mar 12–19". The date is part of the price for occasion shoppers.

### Show the ₹ price?

The ₹ price is the strongest anchor on the page, and on this route it anchors to the wrong number. A shopper who sees ~₹3,195 next to an $85 delivered price reads "2.5× markup" before anything else. Keep it inside the breakdown, where it reads as transparency, not as the headline.

**Open question for the test:** does putting ₹ in the breakdown still lose diaspora buyers? F-037 and F-044 suggest it might.

### What the premium is for

The page has to give the shopper a reason the price is worth it, without any false claim:
- **Access:** "Made in Lucknow, not sold in US stores." True for most of the catalog. F-015 and F-047 report "few or none" findable elsewhere, though F-033 and F-040 found some.
- **Uniqueness:** "Hand-embroidered; no two the same." Only where the brand says so.
- **Saved effort:** "No waiting for someone's India trip." This is F-037's real alternative.
- **Occasion fit:** "Arrives before Holi." F-041 accepts a premium for gifts and needs.
- **Avoid:** "fair price" or "great value" claims. On this route they invite the India comparison and can't be backed up.

---

## C. Will US shoppers pay a premium for access?

**What we know (stated, not paid):**
- A premium is acceptable for needs and gifts, not casual buys (F-041).
- Price came up as a blocker 7 times, against four different reference points:
  - India price (F-030, F-037)
  - the brand's own site (F-044)
  - Amazon and Etsy (F-046)
  - an unspecified price point (F-050)
- Every respondent with price concerns is diaspora or married into it. **No stated cold, non-diaspora shopper has given a price reaction.**
- Neha's 30–50% markup ceiling over India is a persona hypothesis.

**Panel read:**
- **Diaspora shoppers** have a precise reference (the India price) and an alternative (the next trip). The premium they'll accept is probably smallest, except for gifts on a deadline.
- **Non-diaspora shoppers** have no India reference. They compare to US handmade and boutique prices, so the delivered model may look reasonable to them. This is untested; the log has none of these shoppers.
- **Gifts and occasions are the likeliest place for a premium.** The deadline makes "it arrives in time" worth paying for.

**Only a paid test can answer this.** A survey gives a range; orders give the answer.

---

## D. How to test demand cheaply

Run these in order. Each one decides whether the next is worth running.

### T0. Desk check (free, a few days, you)
- Get **2 courier quotes and a broker's duty answer** (the checks above).
- **Pick 30 items for the test:** in stock, over $25, about half under 0.5 kg, a mix of gifts and self-purchase. Compute each delivered price.
- **For 5 of the brands that set USD prices,** record India price against brand US price on 5 items each. This shows the markup brands already apply in the US.
- **Pass:** a $100 basket lands at ≤2.2× the India price with a 15% margin. If it's worse, rethink before spending.

### T1. Price survey (Tier 1, about $300, 1 week)
- **Who:** 150 US shoppers, half diaspora (WhatsApp and Facebook groups, plus past respondents), half non-diaspora (a paid panel such as Prolific at about $2–3 a response). The non-diaspora half is the point: Mela has never heard from them.
- **What:** show 6 real items as delivered price with the breakdown, and as the split price.
  - Van Westendorp questions: too cheap to trust, a bargain, getting expensive, too expensive.
  - One choice per item: buy now, wait for India, buy something similar on Amazon or Etsy, or skip.
- **Learn:** an acceptable price range by shopper type, and which display gets more "buy now".
- **Limit:** stated answers. Use them to set the T2 prices, not to decide whether there's demand.

### T2. 30 real orders (Tier 2, about $1,000–1,500 at risk, 3 weeks; recommended)
- **Setup:**
  - Holi window (orders in late February, delivery before mid-March), or the next gift window if sooner.
  - A simple page with about 20 items, delivered prices, the breakdown and a delivery date range.
  - Payment through a Stripe Payment Link on the new entity's account.
  - The concierge WhatsApp number from the moonshot review, as a second way in.
- **Fulfilment:** Mela orders on the brand's store, the India person checks and repacks, the DDP aggregator ships.
- **Cap:** 30 orders. Close when reached.
- **Money at risk:** the returns and damage reserve plus losses on mistakes (about $300–600), the India person's time (about $200–400), and courier deposits. Item costs are covered by customers' payments.
- **Channels:** split by group. Each WhatsApp group or channel gets one price display (delivered for some, split for others), so nobody compares two prices for one item in the same group. At least one non-diaspora channel is required.
- **Measures:** paid orders, average basket, share with 2+ items, which display converted better, delivered on time and at the quoted total (the "no-surprise" count), and a 3-question follow-up after delivery.
- **Thresholds (set before launch):**

| Result | Condition |
|---|---|
| **Pass** | ≥15 paid orders from people you don't know, average basket ≥$100, ≥80% delivered on time at the quoted total |
| **Promising** | 8–14 paid orders: keep the model, fix the channel or the edit, and rerun in the next window |
| **Fail** | <8 paid orders → demand at these prices isn't there; don't build checkout. Rethink the target shopper or wait for wholesale pricing |
| **Price signal** | One display converts ≥2× the other → adopt it. Otherwise keep delivered (fewer surprises) |

### T3. Premium probe (Tier 3, about $3,000+)
Only after T2 passes. Run two margins (10% and 30%) in separate channels on the same items, plus a delivery-speed option ("standard, 3–4 weeks" against "express, 10 days, +$15"). Learn how much access and speed are worth. A third option to test: a $49/year membership with free delivery, if repeat orders appear.

---

## E. Risks that can stop the test (check with the attorney first)

1. **Children's products.** In the US, the importer or seller of children's products generally has to issue a Children's Product Certificate based on third-party testing (lead and other rules), and kids' jewelry has extra limits. As the seller, Mela may carry this. **This is why decision 4 excludes kids from T2 until counsel confirms.** It's Mela's strongest category (F-042, F-060), so it matters.
2. **Textile labelling.** Imported apparel sold in the US needs fiber content, country of origin and care labels. Brand labels likely cover this; check a sample.
3. **Shipping-time promises.** US mail-order rules require shipping within the stated time (or 30 days) and notice of delays. Promise date ranges you can meet.
4. **Export from India.** Commercial goods must ship as commercial exports with KYC and the right paperwork, never declared as gifts. Use an aggregator that handles commercial DDP exports.
5. **Duties are moving.** Current sources disagree between about 26% and 37% total on cotton apparel. Build a 10-point buffer into delivered prices, and reprice when the broker confirms. *Update 2026-12-23:* CNBC (2026-12-15) reports the interim US–India deal announced on Dec 14 as concluded but **not signed, with no published tariff schedule and no effective date** (one analyst says mid-2027). The 17% rate is a USTR proposal that neither side's statement confirms. Expect today's rate (about 26%) through a Holi-window test, and the 37% case if the deal takes effect at 17% stacked on the normal duty. That rate is still unconfirmed.
6. **Brand reaction.** Buying at retail and reselling is legal in principle, but some brands' terms restrict resale. Telling them first (decision 6) turns a risk into the start of a relationship.
7. **Sales tax.** Below state thresholds Mela likely has no collection duty at test volumes. Confirm with the attorney or accountant once the entity exists.

---

## F. Monetization: charging shoppers, keeping brands free

- **At a 15% margin** and a $150 average order, Mela earns about $20 gross per order, before the India person's time. 100 orders a month is about $2,000: proof, not a business.
- **The margin that would make it a business comes from brands:** wholesale at 20–40% off turns into margin or into lower prices. Plan for this from the start.
  - Start with a shopper-side margin to prove demand.
  - Use the order data to get wholesale prices from brands.
  - Then choose between margin and price per brand.
- **A visible service line ("Mela import & delivery") is more honest than hiding margin in the item price,** and it fits the breakdown. Test it in T3, since a visible fee can also feel like a "junk fee".

---

## Panel (condensed)

- **0-to-1 marketplace operator:** "Do things that don't scale. 30 hand-fulfilled orders beat any model. Pick the 20 items yourself. Use the orders as the brand pitch." *Ignore:* building checkout in Sharetribe before T2 passes.
- **Lean validation coach:** "Only paid orders from strangers count. Set thresholds now. The survey only sets prices; it can't validate demand. Ask every buyer afterwards what they'd have done instead." *Ignore:* clickout A/B tests at today's traffic.
- **Cross-border logistics operator:** "Under 500 g, shipping is fixed cost, and that kills single items. Use a DDP aggregator, not post. Don't build a batch freight and US last-mile setup until you're sending 50+ parcels a month; the formal customs entries aren't worth it." *Ignore:* zone-based US pricing.
- **Pricing strategist:** "Price delivered, and give the multi-item saving back as a visible discount. Don't show ₹ as the anchor. Round to price points ($85, not $83.70). Keep a duty buffer." *Ignore:* free-shipping thresholds that need padded prices.
- **Consumer psychologist:** "People don't mind paying more. They mind being tricked, or feeling foolish next to a cheaper alternative. A breakdown handles the first; access, uniqueness and an on-time date handle the second. Never say 'fair price' here." *Ignore:* urgency and scarcity tactics.
- **Diaspora D2C founder:** "Diaspora shoppers will pay for deadlines and gifts, not for everyday wear they can bring back from India. Non-Indian buyers don't know the India price, and they're the bigger pool if the brand story lands. Make the first edit giftable." *Ignore:* Neha-type shoppers for the first test.
- **Skeptical investor:** "At 15% this is a services business with India-side labour. Fine as a test, but brand wholesale or a brand-paid fee is the business. Show me 15 stranger orders and 2 brands asking about wholesale." *Ignore:* a membership until there are repeat buyers.

**The one disagreement:** should the first test target diaspora gift buyers (they know the brands and have occasions, but carry the India anchor) or non-diaspora shoppers (no anchor, but Mela has never reached one)? T2 splits channels so the data settles it. Make sure at least one channel is non-diaspora.

---

## The 21 learning questions: where each stands

| # | Question | Answer from this analysis | Settled by |
|---|---|---|---|
| 1 | Landed cost per order | 1.5–2.8× the India price before margin (model) | T0 quotes |
| 2 | Where shipping stops being absurd | Below ~25% of basket from about $90 up; single items under $25 never | T0 quotes |
| 3 | Consolidation | Per-parcel DDP for now; batch freight after 50+ parcels a month | Later |
| 4 | Current duty | ~26–37% total on cotton apparel; sources conflict | T0 broker |
| 5 | Brands that ship vs proxy | Proxy economy may be cheaper than brands' $30–45 flat rates | T0 quotes |
| 6 | Split vs delivered price | Delivered recommended | T1, T2 |
| 7 | Show the ₹ price? | Move it into the breakdown | T1, T2 |
| 8 | Threshold vs flat fee vs folded in | Multi-item delivery discount | T2 |
| 9 | Bundles to lift the basket | Required for items under $25 | T2 |
| 10 | Size of the access premium | Unknown; margins under 30% leave room | T1 range, T3 |
| 11 | Diaspora vs non-diaspora | Hypothesis: non-diaspora tolerate more | T1, T2 channels |
| 12 | Occasion dependence | Gifts and deadlines (F-041) | T2 edit |
| 13 | What the premium buys | Access, uniqueness, saved effort, on-time delivery | T1, T2 follow-up |
| 14 | Cheapest valid test | T2: 30 hand-fulfilled orders | Decision 5 |
| 15 | Pass thresholds | Set in D | Before T2 |
| 16 | Two models with little traffic | Split by channel, not A/B | T2 |
| 17 | Proxy-ordering and brand reaction | Tell 4–6 brands first | Decision 6 |
| 18 | Returns and damage | 6% reserve; final sale except damage at first | T2 data |
| 19 | Delivery time vs occasion | About 2–4 weeks end to end; order 4 weeks before the date | T0, T2 |
| 20 | Is a shopper-side margin enough? | Proof yes, business no; wholesale is the business | T2, then brands |
| 21 | Where the margin sits | In the delivered price now; a visible service line tested in T3 | T3 |

## Not verified
- Courier rates (aggregator estimates), duty rates (conflicting sources), the GST refund on export, and the gift-exemption claims some blogs make.
- The legal points in E are general knowledge, not legal advice.
- Item weights are assumed, not measured.
- The 8 brands' India prices weren't in the data, so their US markups are unknown.
- No shopper has seen any of these prices.

## Sources
- Duties: [Apparel Views on Indian apparel duties](https://www.apparelviews.com/indian-apparel-could-face-higher-us-duties-than-52-rival-economies-even-with-a-trade-deal), [ETV Bharat on the 17% deal and 36.7% for garments](https://www.etvbharat.com/en/bharat/trade-deal-with-us-at-17-percent-tariff-means-indian-garments-would-face-36-dot-7-percent-tariff-trade-body-enn26120303131), [Tariffs tool: clothing from India](https://www.tariffstool.com/tariffs-on-clothing-from-india), [Tariffs tool: India tariff](https://www.tariffstool.com/guides/india-tariff), [Company Chronicle](https://thecompanychronicle.com/story/us-india-trade-deal-signed-17-percent-tariff-december-14-2026) (its "signed" claim is contradicted by CNBC), [CNBC on the concluded, unsigned interim deal](https://www.cnbc.com/2026/12/15/india-us-trade-g20-trump-modi.html)
- De minimis: [Federal Register, 2026-06-24](https://www.federalregister.gov/documents/2026/06/24/2026-12669/indefinite-suspension-of-the-de-minimis-exemption-for-mail-shipments-and-new-postal-informal-entry), [BDO summary](https://www.bdo.com/insights/tax/cbp-suspends-de-minimis-exemption-and-introduces-new-postal-entry-requirements), [ReachShip](https://reachship.com/de-minimis-exemption-ended-cross-border-sellers/)
- Shipping: [Clickpost: courier charges for USA](https://www.clickpost.ai/blog/courier-charges-for-usa), [Cargo Charges: India to USA](https://cargocharges.com/send-courier-from-india-to-usa-charges.html), [ShipGlobal](https://shipglobal.in/lp-india-to-usa-courier/)
- Cross-border leakage: [eChai: duties, shipping and pricing](https://echai.ventures/d2c/d2c-international-overview/how-duties-shipping-pricing-change-the-math), [Winvesta](https://www.winvesta.in/blog/businesses/global-ecommerce-expansion-a-2026-guide-for-indian-businesses)
