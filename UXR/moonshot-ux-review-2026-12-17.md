# Moonshot UX review: homepage, brand pages, category pages

2026-12-17. Prompt: `nimbalyst-local/plans/mela-moonshot-ux-north-star-prompt.md`. Evidence: F-001 to F-063, production captured today (12 pages, 390x844 and 1280x800, analytics blocked), a blind first read by a separate agent, and a challenge pass by another agent. Screenshots and page text: `nimbalyst-local/moonshot-review-2026-12-17/`. No code was changed.

Labels: *Shopper-reported* (F-IDs), *Seen on site* (today), *Reviewer opinion*, *Persona hypothesis*.

## Decisions you owe

1. **Approve the order of work?** First the truth pass (Bet 3, step 1) so strangers don't land on unbacked claims. Then a 2-week WhatsApp concierge test (Bet 2) that quotes hand-computed door totals (Bet 1 without any guarantee). Recommend yes.
2. **Test window:** (a) Holi in March: about 10 weeks to set up and 1–2 weeks for shipping, recommended. (b) Wedding season now: faster, but there's no time to recruit a non-diaspora channel.
3. **Own the transaction or stay a guide?** Not for now. But Bet 1's end state (guaranteed total, returns, one box from India) needs Mela to carry money or risk, which needs an entity and your attorney. Decide whether it's ever on the table before more work goes into it.
4. **Truth fixes, as one batch?** Remove "Vetted by Mela" until there are written criteria and a per-brand record. Fix "Supper Bottoms", Isharya's "Los Angeles, USA" against "designed in India", and "23 brands" (20 are linked). Fix the baby-shower gifting blurb on Fashion and Home, the "Diwali & Festivals" module still showing in December, "marketplace" on `/categories`, and "Bestsellers from Isharya". Recommend yes. Some are already queued (`TODO.md`).
5. **Hero H1:** the live H1 says "rooted in **South Asia's** rich, regional culture". My saved rule says "India's". Which is current?
6. **Interim metric:** count purchases that concierge requesters confirm when asked, until Mela can observe purchases itself? Recommend yes. Otherwise none of the bets can show progress.

**Checks only you can run:** find one non-diaspora channel for the test (Bet 2). Ask the F-061 respondent to try his shopping agent on Mela (still open in the log).

## North star

> **A stranger who has never heard of Mela finds something from a South Asian brand they love, buys it knowing what they'll pay at the door and when it arrives, and comes back at the next occasion.**
>
> **Metric: no-surprise purchases.** Confirmed purchases by first-time visitors where the delivered total and date matched what Mela showed. Second metric: the share who buy again in the next occasion window.

What changed from the draft:
- **"Indian-made" became "a South Asian brand",** because the live site now says South Asia (decision 5).
- **"With full confidence" became a measurable "no surprise".** Confidence can't be counted, but a total and a date that matched can, and that is exactly the fear behind F-013 and F-022.
- **"Buys" now has to be confirmed.** Mela sees no purchases today, so a metric Mela can't observe would steer nothing. Any bet has to create a way to confirm purchases (brand codes, receipts, or Mela taking part in the transaction).
- **"Next occasion" stays.** Every return trigger in the log is an occasion or a discount (F-033, F-045, F-047, F-062). F-063 hints at everyday wear as a second loop, but it's one warm respondent.

## The answer in one paragraph

The pages say "curated", but at the moment of decision they behave like a catalog that hands you off. The blind read summed it up: it would leave on the product page, where "Add to Cart" sits under "ships for about $34, duties extra", asking *"Am I buying from Mela or from them? And what's my real total?"* That is F-020 and F-013 in one sentence. Trust is strongest in the brand header (photos, place, story, an honest shipping box) and drains away in the grids, keyword titles, letter-tile logos and "Everything Else" buckets below it. All three bets attack that gap from different sides: **know the total** (Bet 1), **be guided by a person, not a grid** (Bet 2), and **be able to check every claim** (Bet 3).

**The challenge's strongest objection, which stands:** trust may not be the first bottleneck. The most common reason given for not buying was "I wasn't really looking to buy today" (F-037, F-046, F-050, F-053, F-060), visits follow occasions, and no cold non-diaspora shopper has been reached at all. That is why Bet 2 runs first. It is the only bet that is also a way for people to arrive with a live occasion, and the only one that can confirm a purchase without brands' help.

## The three north-star bets

Revised after the challenge pass, in the order to run them.

### Bet 2 (run first). Tell us who it's for

**The shopper's version:** "I told them it's for my mother-in-law for Holi, under $60, and got three pieces with a reason for each, what I'd pay at the door, and when it would arrive. I sent the list to my husband, we picked one, and it came on time."

**What Mela becomes:** a guide with a person behind it (human plus AI), not a grid. Later, the same service answers shoppers' own AI agents.

**The pages once it exists:**
- **Home:** opens under the H1 with "Who are you shopping for?" (recipient, occasion, budget). The brand carousel moves below it.
- **Category:** 3–5 hand-made edits sit above the grid, each 6–9 pieces with a one-line reason ("Chikankari you can wear to work", "Matching for Diwali"). The full grid stays one tap away, because F-026 wants everything visible all year.
- **Brand:** products carry "picked for" context from the edits they appear in.
- **Route:** every shortlist is a shareable page that family can react to.

**Rests on:** F-011 and F-025 (unguided gifting fails; F-009 and F-011 are one warm person), F-031 and F-032, F-041 (a premium is accepted for gifts), F-062 and F-063. Counter-evidence: F-026. Note that F-009's own fix was "bigger catalog", and For Dad still has almost nothing to show. A person can work around a thin catalog; a grid can't.

**Steps from today:**
1. A WhatsApp concierge, done by hand.
2. A shareable shortlist page (already Phase 2 in `saved-items-pasand-prd.md`).
3. Edits on category pages.
4. A guided entry on the homepage.
5. The same answers through an agent-readable feed.

**Test (2 weeks, the chosen occasion window):**
- **Setup:** a WhatsApp number posted in 3–4 diaspora groups where you know no one, plus **at least one non-diaspora channel**. Every shortlist goes out as a tracked link. Door totals are computed by hand, with no guarantee.
- **Confirming purchases:** ask every requester a week later whether they bought.
- **Pass:** ≥30 requests, ≥40% of shortlist links opened by someone other than the requester, and ≥3 purchases confirmed by requesters.
- **Inconclusive (10–29 requests):** the reason or the channel is the problem, not the service. Change the channel and run once more.
- **Fail:** <10 requests.
- **Cost:** about 10–15 hours of your time for 30 requests (challenge estimate).
- **Risk:** shoppers' personal details land on your WhatsApp. Keep a written note of what you store.

### Bet 3 (run before any stranger traffic). Receipts

**The shopper's version:** "Every claim I could check. Where the brand really is, who makes it, when Mela last checked shipping, what returns look like. Where Mela didn't know, it said so."

**What Mela becomes:** the site that only says what it can back. The visible part is the workshop: makers, place, craft and on-body photos. The receipts sit one tap under each claim. (The challenge notes most people won't tap, and F-035 says cold visitors need visual cues.) **Dropped for now:** Mela as a standards body that certifies brands. It raises exposure before Mela has any record of its own.

**The pages once it exists:**
- **Home:** the "Earned its place" lines become real per-brand reasons with a date.
- **Category:** a place-and-craft line ("Lucknow · chikankari") replaces keyword titles.
- **Brand:** the workshop first, then a facts panel: based in, makes in, shipping checked on, returns, price source.
- **Product:** claims link to the facts panel.

**Rests on:** F-010 (a label with nothing behind it cost trust), F-008, F-012 and F-049 (stories land with diaspora shoppers), F-035 and F-057 (generic visuals), plus the overclaims seen today. Nobody asked for receipts directly. The evidence is that claims with nothing behind them hurt.

**Steps from today:**
1. The truth pass (decision 4) and returns terms on brand pages.
2. Written vetting criteria and a per-brand record.
3. Workshop content for 2 brands, supplied by them.
4. Place and craft lines across the cards (the Place Names direction).

**Test:** step 1 is hygiene and needs no test. For steps 3 and 4, rebuild 2 brand pages by hand and show them, alongside the current pages, to 5 cold non-diaspora and 5 warm shoppers. Ask what they'd trust, and watch whether they look for a total and returns. A stated answer isn't a purchase, so treat it as direction only. Recruiting the 5 cold non-diaspora people is the real cost: the log has none.

### Bet 1 (later, after decision 3). The Door Price

**The shopper's version:** "The price I saw was the price I paid at my door, and it came when they said."

**What Mela becomes, eventually:** the party that carries the risk of the total: a guaranteed door price, returns help, and in the end one consolidated box from India as seller of record. **Not now.** The challenge showed this is the highest exposure of the three. Mela isn't a party to the sale, has no entity, and its own price data still has known gaps (the November review: stored rate ₹83 against a live rate around ₹94.6, and an Isharya ring at $32 on Mela against $44 on the brand's store). Shipping data also contradicts itself for at least one brand (Vilvah).

**What runs now, with no guarantee:** honest door totals. Show "about $X at your door, arriving in N weeks" where it's knowable (Nicobar today: duties included, $30 shipping, free over $150, *Seen on site*), and say plainly where it isn't.

**Rests on, split honestly:**
- **Not knowing the total:** F-013, F-022, F-030. All warm or unstated; none cold.
- **The price being too high:** F-037, F-044, F-046, F-050. A door total doesn't fix these; it makes the number bigger. That half of the price problem needs a different answer: occasions where a premium is accepted (F-041), or brand-funded codes and parity (I-19). F-044's "more expensive than the original site" may also be a data error.
- **Open question:** showing the India price beside the US price (already on brand cards) may invite the comparison that lost F-037 and F-044. Test it; don't assume either way.

**Steps from today:**
1. Door totals where knowable (stepping stone 1).
2. Price accuracy across Mela.
3. Brand-funded promises.
4. A guarantee and returns help, after decision 3.
5. Consolidated shipping as seller of record.

**Test:** fold it into Bet 2. The concierge quotes door totals and asks buyers afterwards whether the delivered total matched. That gives the first real "no-surprise" count. A separate A/B test on clickouts was dropped: at today's traffic, 1.5× clickouts is about 8 against 12 clicks, which is noise.

## Stepping stones (on today's stack, weeks not months)

Each moves more than one bet.

1. **A door-total line where it can be known.** Nicobar's total is fully knowable today (duties included, $30 shipping, free over $150). Show "about $X at your door" on its product and brand pages, and an honest "total shown at the brand's checkout; duties collected by the courier" elsewhere. The data is already on the site (`brandShipping.js`). *Moves Bets 1 and 3.*
2. **Truth pass on brand facts.** Remove "Vetted by Mela" until written criteria and a per-brand record exist. Fix "Supper Bottoms" (still on the homepage, brand H1 and page title, Baby & Kids), Isharya ("Los Angeles, USA" and "designed in India" side by side) and the letter-tile logos. Add each brand's returns terms to its brand page: today returns appear only as a collapsed homepage FAQ question. *Moves Bets 3 and 1.*
3. **A shareable shortlist with a WhatsApp share.** This is already Phase 2 of `saved-items-pasand-prd.md` (`/saved/share/[token]`). It is the cheapest piece of Bet 2, and gives Neha and Arun what they asked for. *Moves Bet 2, and Bet 1 if the door total shows on the shared list.*

## Kill list

- **Star ratings or "X families bought this".** There's no purchase data, so these would be empty or invented. Revisit once purchases are confirmed.
- **"Bestsellers from Isharya"** on the homepage. F-010 already showed bestseller labels lose trust on a thin catalog, and the blind read saw the cards with no names or prices.
- **An unsupervised AI chatbot.** One wrong size or duty answer is the surprise the north star counts against. AI is fine behind a person (Bet 2), not on its own.
- **A native app.** F-048 asks for an app-like feel, not an install. Return visits are occasion-led, so nothing justifies an app yet.
- **A membership or subscription box.** There's no evidence of frequency.
- **A swipe-to-shortlist flow.** Novelty, and F-039 already reports confusion about which way to scroll.
- **A pop-up store.** Costly, with no evidence yet. Reconsider at a festival once Bet 2 shows which items sell.

## Trust-break map

The question left unanswered at each step. *Persona hypothesis* unless an F-ID is given.

| Shopper | Home | Category | Brand | Product | Buying |
|---|---|---|---|---|---|
| **Neha** | "Do they have brands I know?" The hero carousel answers this well | "Why does All Fashion open with $428–$598 dresses?" | "₹870 is $9, fair. But $34 shipping and unknown duties on a $9 kurta: what's my total?" (F-013, F-030) | "Total? Returns?" (F-044) | "Sizes and total only at the brand checkout" (F-022, F-043) |
| **Intercultural family** | "Is this for us, or for Indian families?" (F-035) | "Where are matching sets? 'Gifting' here talks about baby showers" | "Which prints come in adult and kids' sizes?" (F-062) | "Flat-lay: how does it look on a child?" (F-059) | "Will US sizes fit?" (F-043) |
| **Occasion gifter** | "Gifting" tile, but nothing by recipient | "Gifts for mom and dad?" For Mom and For Dad returned 0 or 1 in November (F-009, F-011, F-025) | Not reached | "Will it arrive by the date?" | "Gift message? On time?" |
| **Arun** | "Am I Indian enough for this?" | "What's a bandi, an angrakha, 'FS'?" Some glosses exist ("Lehenga (Skirt Set)") | "Modern or costume?" | "How do I wear this on a normal day?" (F-063) | Not reached |
| **Cold skeptic** | Premium first screen, but nothing to buy until the third (blind read) | SEO paragraph, "Other", "Everything Else": "it's an Amazon" (F-051, F-052, F-057) | "Vetted by whom?" Letter-tile logos | **"Am I buying from Mela or from them?"** (blind read, F-020) | Redirect |
| **AI agent** | Not reached | Sizes are in the titles; stock isn't shown | Total can't be computed | "Its checkout shows the cost": nothing machine-readable on total or returns (F-061) | Brand checkout |
| **Sarah** (parked) | Not reached | Not reached | "Eco conscious", "Ayurveda inspired": where's the certificate? | Claims with no source (the November review found "Non-toxic") | Not reached |

**The shared break:** the product-to-buying step, for everyone. Total, returns and "who am I buying from" are unanswered there.

## Ledgers: what the pages claim and what proves it

All *Seen on site*, 2026-12-17, unless labelled.

### Homepage `/`

| | Seen |
|---|---|
| **Claims** | H1 "Modern brands, rooted in South Asia's rich, regional culture."; "23 brands, hand vetted"; "Every Brand Here Earned Its Place. Not a directory. A decision."; place lines on brand cards; FAQ; "Last reviewed 2026-11-04" |
| **Proves it** | Place names and one-line reasons per brand ("juttis stitched by hand in Mumbai"): the start of a receipt. The FAQ says plainly that you pay on the brand's store |
| **Unproven or contradicted** | "Hand vetted" with 3 general criteria and no per-brand record. "23 brands", but `/brands` links 20 brand pages. Isharya: "LOS ANGELES, USA" plus "designed in India". "Supper Bottoms". Several cards fall back to "MADE IN INDIA" with a letter tile |
| **Reasons to stay or return** | Brand photo carousel; "Earned its place" stories (blind read: "I'd stay for these"). Only two occasions (Wedding Season, Gifting) in December. Nothing new, nothing personal |
| **Reasons to leave** | Nothing to buy until the third screen; vetting explained twice (blind read). "Bestsellers from Isharya" cards with no names or prices (blind read) |

### Category pages `/categories/Fashion`, `/Baby-Kids`, `/Home-Kitchen`

| | Seen |
|---|---|
| **Claims** | An intro paragraph per category ("made in India today by designers, artisans, and makers"); "Last reviewed 2026-10-07". `/categories` says "Mela is a marketplace"; the footer says "a curated directory… not a retailer" |
| **Proves it** | Prices in $, variant counts, brand rows with city lines |
| **Unproven or contradicted** | Fashion and Home both use the gifting blurb "Curated gifts for baby showers, naming ceremonies, and first milestones", next to platform wedges, a men's pyjama set and cookie trays. Titles stuffed with "for Wedding" and "Made in India". The Home gifting card shows a blank white box (blind read, not checked) |
| **Engagement** | Occasion rows exist but are generic. All Fashion opens with 20+ Hemant & Nandita pieces at $128–$598, so one brand and one price band fill the first screens. Landscape photos are letterboxed in portrait cards (fashion m05). Pages run 7.6 to 10.2 phone screens |

### Brand pages `/brands/{slug}` (Nicobar, Superbottoms, House of Chikankari, Needledust)

| | Seen |
|---|---|
| **Claims** | "VETTED BY MELA" on all four; "MADE IN INDIA" badge; city; product count (1,205 for House of Chikankari); "Ships to the US"; story; "The craft" |
| **Proves it** | **The best trust surface on the site.** India price next to the US price on every card (~₹870 / $9), which is exactly Neha's check. A candid shipping box with a checked date ("checked October 4, 2026"). Nicobar's total is fully knowable: duties included, $30, free over $150 |
| **Unproven or contradicted** | "Vetted" with no record behind it. Grey letter tiles instead of logos (Nicobar, House of Chikankari). A watermarked hero image (House of Chikankari). "Supper Bottoms" in the H1 and "SuperBottoms" in its own story. No returns terms on any brand page |
| **Engagement** | Shop by Occasion still shows "Diwali & Festivals" in December (House of Chikankari, Needledust). Near-identical items repeat (three "Chikankari Short Top for Women S–XL" at $21–$24). Pages run 11 to 12.5 phone screens. Network-idle time was 5 to 12 s in one run (rough, not LCP) |

### Product pages (secondary; the route ends here)

- **Honest:** "ships to the US for about $34. Import duties are extra"; "Estimated from the ₹3,960 India price".
- **Breaks trust:** "Add to Cart" under "you pay on the brand's store" (blind read: the biggest trust drop on the route). "About the listing author". "Material: Fabric". Breadcrumb "Home > Fashion > Other > Everything Else". "Colors: Ivory" against "Color: White" lower down. A desktop "SS" avatar for House of Chikankari (blind read). For the $3 Superbottoms trunk, no shipping figure ("Its checkout shows the cost").

## All ideas and scores

Scores are 1 to 5. Truth safety and test cost: higher is safer or cheaper. Backlog status is checked against `PRD_TRACKER.md`, `TODO.md` and the PRDs.

| # | Idea | Expert | Trust | Engage | Evidence | Bold | Safe | Cheap | Total | Backlog | Bet |
|---|---|---|---|---|---|---|---|---|---|---|---|
| I-01 | Door price, guaranteed | Cross-border | 5 | 3 | 5 | 4 | 3 | 4 | 24 | Display EXISTING (shipping PRD); guarantee NEW | 1 |
| I-07 | Receipts on every claim | Behavioural | 5 | 2 | 4 | 4 | 5 | 4 | 24 | NEW (no vetting record anywhere) | 3 |
| I-14 | Concierge on WhatsApp (person + AI) | Community | 4 | 4 | 4 | 4 | 4 | 4 | 24 | NEW | 2 |
| I-13 | Shortlist the family votes on | Community | 3 | 5 | 3 | 3 | 5 | 4 | 23 | EXISTING, saved-items Phase 2 | 2 |
| I-04 | Brand page as a workshop visit | Creative | 4 | 4 | 3 | 4 | 4 | 3 | 22 | Partly EXISTING, brand-storefront maker story | 3 |
| I-05 | Edits, not grids | Creative | 3 | 4 | 4 | 3 | 4 | 4 | 22 | Partly EXISTING, occasion merchandising | 2 |
| I-08 | Three picks, not three hundred | Behavioural | 3 | 4 | 4 | 3 | 4 | 4 | 22 | NEW | 2 |
| I-09 | Fair-price meter: India vs US against a markup band | Behavioural | 4 | 2 | 4 | 3 | 4 | 5 | 22 | Partly live (₹ on brand cards) | 1 |
| I-18 | Occasion autopilot from the family calendar | AI-native | 2 | 5 | 3 | 4 | 4 | 4 | 22 | NEW | 2 |
| I-11 | Right size, one tap into the brand's cart (cart deep link) | Mobile | 4 | 2 | 4 | 3 | 4 | 4 | 21 | NEW | 1 |
| I-19 | "Mela Promise": brands fund parity or returns in exchange for placement | Partnerships | 4 | 2 | 4 | 4 | 4 | 3 | 21 | NEW | 1, 3 |
| I-02 | One box from India: Mela as seller of record, consolidated shipping | Cross-border | 4 | 3 | 4 | 5 | 2 | 2 | 20 | NEW | 1 (later) |
| I-16 | Stylist from a photo or reel | AI-native | 3 | 4 | 2 | 5 | 3 | 3 | 20 | NEW | 2 (later) |
| I-06 | US families' own on-body photos | Creative | 4 | 3 | 3 | 3 | 4 | 2 | 19 | Mentioned, brand-storefront UGC | 3 |
| I-21 | Live try-on sessions with makers | Partnerships | 3 | 4 | 2 | 3 | 4 | 3 | 19 | NEW | 3 |
| I-03 | First order: fit or credit | Cross-border | 4 | 2 | 3 | 3 | 3 | 3 | 18 | NEW | 1 |
| I-20 | Matching-set drops made with brands | Partnerships | 2 | 4 | 2 | 4 | 4 | 2 | 18 | Mentioned in TODO | 2 |
| I-17 | Agent-ready catalog: sizes, stock, door total, returns | AI-native | 3 | 2 | 1 | 4 | 4 | 3 | 17 | Partly EXISTING, ai-ready PRD | 2 (later) |
| I-10 | Swipe to shortlist | Mobile | 2 | 3 | 1 | 3 | 4 | 3 | 16 | NEW | Killed |
| I-12 | Installable app with reminders | Mobile | 1 | 3 | 2 | 2 | 5 | 3 | 16 | NEW | Killed |
| I-15 | "Families near you bought this" | Community | 4 | 3 | 2 | 3 | 2 | 2 | 16 | NEW | Killed (no data) |

Provocations added after the first round: "what if a category page behaved like a stylist" sharpened I-08, and "what if every claim came with a receipt" became I-07.

## Panel (condensed)

- **Cross-border operator.** The trust break is structural: Mela isn't part of the transaction, so it can't answer the total. A $9 kurta with ~$34 shipping and courier-collected duties is the problem in one line. Ideas: I-01, I-02, I-03. *Ignore:* catalog growth until the total is answerable.
- **Creative director.** The brand header is the one place Mela has a point of view. Extend it down the page and into categories, and drop keyword titles and buckets. Ideas: I-04, I-05, I-06. *Ignore:* a new colour system; place and makers are the identity (the Place Names direction).
- **Behavioural scientist.** Cold shoppers can't verify anything, so "vetted" reads as decoration. Make every claim checkable, and cut choices from hundreds to three. Ideas: I-07, I-08, I-09. *Ignore:* urgency and scarcity devices.
- **Mobile designer.** On a phone, the size and the item should carry into the brand's cart. Today the hand-off loses both. Ideas: I-11, I-10, I-12. *Ignore:* animation polish before the hand-off works.
- **Community lead.** Diaspora buying decisions happen in WhatsApp and with family (Priya's "would my mom approve", Arun showing Anjali). Ideas: I-13, I-14, I-15. *Ignore:* public reviews.
- **AI-native designer.** F-061 shows where shopping is heading: a person texts a reel and an agent buys. Start with a person behind the agent. Ideas: I-16, I-17, I-18. *Ignore:* an on-site chatbot.
- **Partnerships lead.** Brands can fund what Mela can't: codes, return promises, exclusives, makers on camera. Placement is the currency. Ideas: I-19, I-20, I-21. *Ignore:* anchor-brand recruiting as a UX fix.

**The one real disagreement: own the transaction, or stay a guide?** The cross-border operator argues that the blind read's question ("am I buying from Mela or from them?") can't be designed away. As long as the brand owns the checkout, Mela can't promise a total, a date or a return, so trust tops out. The creative director and community lead argue that becoming the seller of record turns Mela into a thin-margin importer, contradicts the "directory, not retailer" position on every page footer, and has legal weight. Their view is that Mela should win by guiding and proving instead. This review doesn't settle it. Bet 1's test (a small reimbursement budget) is the cheapest way to learn whether shoppers act differently when Mela carries the risk, before Mela carries the transaction.

## Challenge pass: what changed

A separate agent saw only the three draft bets, then tried to break them against the feedback log, the November review and the PMF panel.

- **Bet 1 was demoted from first to last, and its guarantee removed.** Its evidence was stretched: only F-013, F-022 and F-030 are about not knowing the total; the rest say the price is too high, which a door total doesn't fix. It also carries the most exposure (no entity, price data with known gaps), and its clickout test was noise at today's traffic.
- **Bet 2 became the first test,** with four changes: tracked links, a verdict for 10–29 requests, purchases confirmed by asking, and one non-diaspora channel. F-061 was re-read as a shopper using his own agent, not a request for a Mela concierge.
- **Bet 3 split into hygiene now** (no test needed) and the workshop later. The standards-body idea was dropped, and F-010 added as its best support.
- **The north-star metric is kept,** but there's an interim measure (decision 6), because Mela can't observe purchases today.
- **One challenge claim was checked and doesn't hold:** it couldn't confirm Nicobar's terms from the docs. Nicobar's brand page says today: "ships to US addresses for $30 per order, free on orders over $150. Nicobar includes US import duties in its prices" (*Seen on site*).

## What this review can't tell you

- **Devices:** Chromium emulation at 390x844 and one desktop width, not a real iPhone or Safari. Interactions (sheets, carousels, the trust sheet, the redirect) weren't exercised.
- **Time and sample:** one day's production state, 4 of 20 brands and 3 of 7 categories. Load times are network-idle from one run, not LCP.
- **Shoppers:** missions are *Persona hypothesis* except where F-IDs are cited. The log is warm and mostly diaspora (1 of 17 stated cold, none both cold and non-diaspora). No idea here has been shown to a shopper.
- **Not verified:** the blank white box on the Home gifting card (blind read only); whether `/brands` hides brands beyond the 20 linked; duty rates and current US import rules for India (needed before any guarantee); whether brands would fund codes or promises; the legal side of reimbursing or becoming seller of record.
- **Taste:** idea scores are the panel's judgment, not measurements.
