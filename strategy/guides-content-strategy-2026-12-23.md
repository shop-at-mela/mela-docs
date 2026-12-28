# Mela Guides: Content Strategy (Panel Review, 2026-12-23)

**Status:** Draft for owner decision  
**Owner:** Founder  
**Requirements:** `product/prds/guides-content-program-prd.md` (the guides system), `product/prds/llms-txt-prd.md` (`/llms.txt`)  
**Inputs:**
- `UXR/feedback-log.md` (F-001 to F-063)
- `UXR/moonshot-ux-review-2026-12-17.md`
- `UXR/buyer-personas.md` (hypotheses)
- `strategy/pmf-wedge-panel-review-2026-10-09.md`
- `product/prds/seo-aeo-category-brand-pages-prd.md`
- the AgentFirst agent-readiness report of 2026-12-22 (50/100)
- web research on llms.txt adoption, December 2026
- the live catalogue: 20 listed brands and the occasion tags on listings

> **How this panel was run:** one model (Claude) answered as each expert in turn, then ran a challenge pass against its own answers. It is structured thinking, not independent expert opinion. Treat disagreements between the "experts" as prompts for your judgment, not as votes.

---

## Decisions you owe

1. **Name and shape:** a **guides library** at `/guides`, not a dated blog. Guides are evergreen, reviewed and re-dated. Recommend yes.
2. **Pillars:** approve the five pillars in §3, ranked. Pillar 1 (buying from South Asia to the US: duties, shipping, payment, returns, sizing) goes first because it has the most shopper evidence. Recommend yes.
3. **Cadence you can keep:** **one new guide a week plus one refresh a week**, at 3–4 hours each, with AI drafting and you checking facts. Recommend yes. Two new guides a week is the stretch goal once the templates exist.
4. **First window:** the 12 guides in Wave 1 (§6) ship by the end of February 2027. The Holi guide must be live at least six weeks before Holi 2027. Recommend yes.
5. **Brand-supplied stories (Pillar 5):** ask two brands for workshop content (Bet 3, step 3 of the UX review). Yes or later?
6. **Non-diaspora pillar:** publish "what to wear / how to style" guides for intercultural families and non-South-Asian guests (Pillar 4). This is the one content route to the cold non-diaspora shopper the UX review says the log has never reached. Yes or later?

**Check only you can run:** your Search Console *Performance → Queries* export for the last 3 months. The question bank (§5) is built from shopper evidence and AI-prompt testing. Real queries should re-rank it before Wave 2.

---

## 1. Why content, and what it must do

Mela has three ways to be found: search engines, AI assistants, and people (social, WhatsApp, word of mouth). Category and brand pages answer "what's in this category" and "who is this brand". They don't answer the questions shoppers actually ask before buying across borders. The feedback log is full of those questions:

| Shopper question (evidence) | Is there a page that answers it today? |
|---|---|
| What will I pay at the door, including tariffs and duties? (F-013, F-022, F-030) | A one-line FAQ answer on the homepage |
| Is this more expensive than buying in India, or on Amazon or Etsy? (F-041, F-044, F-046, F-050) | No |
| Am I buying from Mela or from the brand? (F-020) | FAQ and About page only |
| What can I get for Mom or Dad for Diwali? (F-009, F-011, F-031) | Occasion pages with product grids, no guidance |
| What if it doesn't fit, or I want to return it? (F-044) | No |
| Matching outfits for the family at festivals (F-062) | No |
| Which of these brands can I trust? Are they genuine? (F-012, F-036, F-049) | Brand pages, partly |

**The content program must:**
1. **Be cited.** Give AI assistants and search engines a quotable answer from Mela for each of these questions. Baseline (AgentFirst, 2026-12-22): ChatGPT named Mela in 3 of 5 shopper questions, Gemini in 0 of 5.
2. **Route to brands.** Every guide ends in Mela brand pages, never straight on a brand's store. The brand page is where the shopping journey and the attribution work (UTM tags shipped 2026-12-18).
3. **Feed the occasion loop.** Every return trigger in the log is an occasion or a discount (F-033, F-045, F-047, F-062). The guides calendar should follow the festival calendar.
4. **Only say what Mela can back.** This is the UX review's "receipts" bet (Bet 3). A guide that overclaims does more harm than having no guide.

**What it will not do:** prove product-market fit. Content brings people with a question to Mela. Whether they buy is still the job of the bets in the UX review. The panel's skeptic (§2.8) insists this stays explicit.

---

## 2. The panel

### 2.1 SEO content strategist
Your domain is small and new, so don't fight for "Indian clothes". Win long-tail questions where nobody has a good answer *and* you have data nobody else does: per-brand US shipping terms, checked dates, duty treatment, free-shipping thresholds. That data is the moat. Build **topic clusters**: one hub per pillar, 6–15 guides under it, every guide linking up to its hub and across to 2–3 siblings. Never put a year in a slug (`/guides/diwali-gifts-for-parents`, not `...-2027`); refresh the page and its date each year so its links keep their value. Target questions with a clear buying intent first. Don't publish "history of Holi" pieces: high volume, no intent, and Wikipedia wins.

### 2.2 AI-answer (GEO) specialist
Assistants quote passages, not pages. Every guide needs: the question as the H1; a self-contained 40–60 word answer directly under it; dated, sourced facts; and lists with consistent fields (brand, ships from, duties, threshold). Assistants favour pages that look maintained: a visible "Last reviewed" date and a named organisation behind them. Gemini's zero is mainly a training-data problem; the Google-Extended change fixes access, and good guides give it something to learn. Track citations with a fixed prompt panel every month. Don't chase llms.txt: the evidence says major AI crawlers rarely fetch it (see `llms-txt-prd.md`). Clean HTML, structured data and clear facts matter far more.

### 2.3 Editorial director (craft and culture commerce)
The voice is a well-travelled friend who knows these brands, not a catalogue. Two content families work in this space: **useful** (how duties work, sizing) and **lovable** (what chikankari is, who makes these juttis, why block print smudges). The useful ones get you found; the lovable ones get you remembered and shared. Every craft explainer should show real photos from the brands, name the place ("Lucknow · chikankari"), and link to the brands that make it. No stock photos, no "timeless elegance". Cultural content needs care: festivals are religious for many readers. Describe practices accurately, don't rank religions' festivals as shopping events, and get a second reader from that tradition for anything beyond gift ideas.

### 2.4 Cross-border landed-cost specialist
Pillar 1 is your best pillar and your biggest liability. US import rules changed a lot in 2025, including the end of duty-free treatment for low-value parcels, and they may change again. Every duties guide needs: a "rules as of {date}" line; a link to the US Customs and Border Protection (CBP) source; worked examples with real Mela brands ("a $120 order from a brand that ships DDP: you pay $X at checkout and nothing at the door"); and a quarterly review date that is actually kept. Never give a single duty percentage for a whole category without a source. Phrase everything as "what to expect", not tax or legal advice. When rules change, update within a week and say so on the page. That responsiveness is itself a trust signal.

### 2.5 Diaspora and occasion specialist
The calendar is the content plan: Lohri/Pongal (January), Holi (March), Eid (dates move each year), Mother's Day (May), Raksha Bandhan (August), Onam, Navratri and Durga Puja, Karva Chauth, Diwali, Bhai Dooj, wedding season (roughly November–February), plus life events (baby shower, naming ceremony, first birthday, housewarming). Your listings already carry these occasion tags. Each occasion gets one permanent guide, organised by recipient and budget ("for parents", "for a sibling, under $50"), published 6–8 weeks before the date, because shipping from India takes 1–2+ weeks. South Asia is not one culture: Onam and Pongal readers are different people from Karva Chauth readers. Don't write "Indian festivals" as one block.

### 2.6 Intercultural and non-diaspora audience specialist
Talia (F-035, F-042) and Kirat's spouse are a real audience the site hasn't served: partners, in-laws and wedding guests who need help. "What to wear to an Indian wedding as a guest", "kurta for work", "matching Diwali outfits with my in-laws" are high-intent questions with big search volume and weak answers today. This is also your cheapest route to the cold non-diaspora shopper the UX review says is missing. Write for someone who doesn't know the words: explain lehenga, kurta, dupatta on first use, and show what's respectful.

### 2.7 Growth and measurement lead
Measure per guide, not per pillar: impressions and clicks (Search Console), AI-referral sessions (`chatgpt.com`, `perplexity.ai`, `gemini.google.com`, `claude.ai` in GA4), AI-crawler hits (the Profound log forwarding already live), and **guide → brand page → `brand_clickout`** rate. That last one is the business number. Run a monthly prompt panel of 20 fixed questions in ChatGPT, Gemini, Perplexity and Claude, and log whether Mela is named and linked. Kill or merge a guide that has no impressions after 120 days and no internal reason to exist. Repurpose each guide into Pinterest pins and a WhatsApp-friendly short version: the existing social routine needs destinations.

### 2.8 Skeptic (challenge pass)
Three worries. **Capacity:** a solo founder promising two posts a week will publish eight and stop; a library that says "Last reviewed 9 months ago" is worse than none. Set a cadence you'll hit and make refreshes part of it. **Thin, programmatic pages:** Google penalises mass-produced pages without unique value ("scaled content abuse"). A data-driven guide with 3 brands in it is thin; set minimums. **AI does the answering:** if a guide answers everything, the assistant quotes it and the shopper never visits. Accept that being named builds the brand, and keep the reasons to visit on Mela: live lists, checked dates, the shortlist and concierge from Bet 2. Finally, content doesn't fix "I wasn't really looking to buy today" (F-037, F-046, F-050). It only helps on the day they are.

### 2.9 Where the panel disagreed, and the call
| Question | Positions | Recommendation |
|---|---|---|
| Blog or guides? | Editorial wanted a dated "journal" for brand stories; SEO and skeptic wanted undated, reviewed guides | **Guides** for everything; brand stories live as guides with a "Brand story" type, still dated by review |
| Cadence | Growth wanted 2/week; skeptic wanted 1/week | **1 new + 1 refresh per week**; 2/week only once templates and the question bank exist |
| Programmatic lists (e.g. "brands under $X") | SEO for; skeptic against | **Yes, only with minimums**: at least 5 brands per list, unique facts per row, and a written answer above the list |
| Occasion content: new URLs or existing `/occasions/*` pages? | SEO warned of two pages competing for the same query | **Extend `/occasions/:slug`** with guide content for festivals that have pages; new `/guides/*` URLs only for questions an occasion grid doesn't answer (e.g. "how early to order for Diwali delivery in the US") |
| llms.txt | GEO: low value; growth: cheap, build it | **Build a small, accurate one**, measure fetches, don't expand without evidence (`llms-txt-prd.md`) |

---

## 3. Pillars (ranked)

| # | Pillar | Who it serves | Why it ranks here | Hub |
|---|---|---|---|---|
| 1 | **Buying from South Asia to the US**: duties and tariffs, shipping times, paying with US cards, returns, sizing, "Mela vs the brand" | Every shopper; the main blocker in the log | Most evidence (F-013, F-020, F-022, F-030, F-044); Mela has unique per-brand data | `/guides/buying-from-south-asia` |
| 2 | **Occasions and gifting** by recipient and budget | Diaspora families, gift givers | Return visits follow occasions; listings already tagged | `/guides/occasions` (+ existing `/occasions/*`) |
| 3 | **Brand directories** (data-driven lists): ships to the US, duties included, under $X, by category | Researchers, AI assistants | What ChatGPT already cites Mela for; must meet the minimums | `/guides/brand-directories` |
| 4 | **What to wear and how to style**: wedding guest, workwear, matching family sets, first Indian outfit | Intercultural families, non-diaspora | The only content route to the cold non-diaspora shopper (F-035, F-042, F-062, F-063) | `/guides/style` |
| 5 | **Crafts and the people behind them**: chikankari, block print, juttis, kundan, Banarasi; brand workshop stories | Heritage seekers, shoppers who want to learn | Builds trust (Bet 3) and gets shared; depends on brand-supplied photos | `/guides/crafts` |

**Not pillars:** festival history, recipes, travel, celebrity fashion, "Top 10 trends 2027". There's no buying intent, others win them, and the pages date fast.

---

## 4. Guide types and templates

| Type | Example | Template essentials | Refresh |
|---|---|---|---|
| **Answer guide** | "Do I pay duties when I buy from an Indian brand?" | Question H1, 40–60 word answer, worked examples with real brands, sources, FAQ | Quarterly, plus within a week of a rule change |
| **Directory** (data-driven) | "Indian jewelry brands under $200 that ship to the US" | Answer paragraph; live list built from brand data; at least 5 brands; per-row facts; method note ("how we built this list") | Automatic list; copy every 6 months |
| **Occasion guide** | "Diwali gifts for parents in the US" | By recipient and budget; order-by date for US delivery; tagged live products; links to brand pages | Yearly, 8 weeks before the date |
| **Style guide** | "What to wear to an Indian wedding as a guest" | Plain-language glossary; do's and don'ts; outfits from Mela brands; photos | Yearly |
| **Craft explainer** | "What is chikankari?" | Place, technique, how to spot it, care; brands that make it; real photos | Yearly |
| **Brand story** | "Inside Fizzy Goblet's jutti workshop" | Brand-supplied photos and quotes, credited; facts panel | When the brand updates |

Every type carries: a visible "Last reviewed" date and "Curated by the Mela team" byline; `Article` + `FAQPage` (+ `ItemList` where there's a list) structured data; 2–3 links to sibling guides and one to the pillar hub; and every brand mention linked to `/brands/:slug`.

---

## 5. The question bank (how topics get picked)

One spreadsheet, the single backlog. Sources:
1. The feedback log (every question a respondent asked or implied).
2. Search Console queries where Mela shows but ranks below 10.
3. The monthly AI prompt panel: questions where competitors are named and Mela isn't.
4. People Also Ask, Reddit (r/ABCDesis, r/IndianFashionAddicts, wedding subreddits), Quora: read for wording, never copy.
5. Concierge (Bet 2) and WhatsApp questions, once that runs.
6. Brand partners: what their US customers ask them.

**Score each question 1–3 on:** evidence (in the log?), demand (search or AI prompt seen?), data advantage (does Mela know something others don't?), closeness to a purchase, and effort (inverted). Write the top 12 each quarter.

---

## 6. Roadmap

Dates assume decision 3 (1 new + 1 refresh per week) and that the PRD's build ships in January 2027.

### Wave 0: foundations (January 2027, build)
- The guides system (`guides-content-program-prd.md`): `/guides` hub, `/guides/:slug`, pillar hubs, templates, structured data, sitemap, internal links.
- `/llms.txt` (`llms-txt-prd.md`).
- The question bank and the monthly prompt panel baseline (20 questions × 4 assistants).

### Wave 1: 12 guides by the end of February 2027
**Pillar 1 (5):**
- Do I pay import duties when I buy from an Indian brand? (rules as of the publish date, CBP source)
- How long does shipping from India to the US take?
- Can I use a US credit card on Indian brand websites?
- Mela or the brand: who am I buying from, and what about returns?
- Indian size charts vs US sizes: clothing and footwear

**Pillar 3 (3, data-driven):** the three guides first written into `seo-aeo-category-brand-pages-prd.md` §5C:
- Indian brands that ship to the US
- Indian jewelry under $200 that ships to the US
- Paying Indian brands with a US card (the directory version)

**Pillar 2 (2):**
- Holi: what to wear and gift in the US, published six weeks before Holi 2027
- Gifts from India for parents (evergreen; refreshed before Mother's Day, Diwali and the holidays)

**Pillar 4 (1):** What to wear to an Indian wedding as a guest (wedding season is on now).

**Pillar 5 (1):** What is chikankari, with House of Chikankari and other brands that make it.

### Wave 2: March–May 2027
- Mother's Day.
- Eid (check the year's dates).
- Matching family outfits.
- Kurta for work.
- Block print.
- Juttis and mojaris.
- Two brand stories (if decision 5 is yes).
- "Duties included" directory, if at least 3 brands ship DDP.
- First quarterly duty-rules review.

### Wave 3: June–September 2027
- Raksha Bandhan (live by mid-June).
- Onam.
- Navratri/Garba outfits.
- Durga Puja.
- Diwali ordering deadlines (live by early September).
- Baby shower and naming ceremony gifts.
- Comparison guides: "Indian brand direct vs marketplace", only if the evidence still supports them.

### Ongoing
- Yearly refresh of each occasion guide, 8 weeks before the date.
- Quarterly review of Pillar 1 facts.
- Monthly prompt panel.
- 120-day prune or merge of guides with no traction.

---

## 7. Production workflow (per guide, about 3–4 hours)

1. **Brief** (15 min): question, target reader, the answer in one sentence, brands to feature, facts needed and their sources.
2. **Draft** (45 min): AI drafts from the brief and the template. Brand facts come from Mela's own data, never from the model's memory.
3. **Fact check** (60 min, the owner): every number, date, policy and brand claim checked against its source. Mark anything unverified, or cut it.
4. **Edit** (30 min): voice, plain words, cultural review where needed (§2.3).
5. **Publish** (30 min): config entry, photos, links from at least two existing pages (a category or brand page plus a sibling guide).
6. **Distribute** (30 min): 2–3 Pinterest pins, an Instagram story, a WhatsApp-ready summary, and a note to any featured brand.

**Editorial standards (the "receipts" rule):**
- Every factual claim has a source a reader could check: a brand page, Mela's checked shipping data with its date, or a government page.
- No ratings, "bestseller" labels, purchase counts or "most loved" claims. Mela has no purchase data (UX review kill list).
- No "best" without written criteria on the page.
- Mela's own facts must match across the guide, the homepage FAQ and `/llms.txt` (one source; see the PRDs).
- AI-drafted, human-checked, owner-accountable. No author personas.

---

## 8. Distribution and internal links

- **On-site:** each category page links its 2–3 most relevant guides; each brand page links the guides that feature it; the homepage FAQ answers link to the Pillar 1 guides; the footer links the `/guides` hub.
- **Social:** guides become the destination for the weekly social routine (Pinterest first: diaspora shoppers plan occasions there, per the gifting PRD).
- **Brands:** a featured brand gets a link to share. This is a low-cost partnership asset and a backlink source.
- **Concierge (Bet 2):** answers link to guides instead of retyping them.
- **AI assistants:** structured data, clean HTML, `/llms.txt` pointing at the hubs, and Google-Extended now allowed.

---

## 9. Measurement

| Level | Metric | Source | Target (first 6 months) |
|---|---|---|---|
| Found | Impressions and clicks per guide | Search Console | 50% of Wave 1 guides have impressions by day 60 |
| Cited | Mela named in the monthly prompt panel | Owner's prompt log | ChatGPT 3/5 → 8/20; Gemini 0/5 → any mention by month 6 |
| Visited by AI | AI-referral sessions; AI-crawler hits on `/guides/*` | GA4, Profound | Upward trend; no fixed target |
| Useful | Guide → brand page click rate | GA4 `guide_brand_click` | Baseline in month 1, then improve |
| Business | Guide sessions ending in `brand_clickout` | GA4 | Baseline, then compare with category pages |
| Health | Share of guides reviewed on schedule | Config review dates | 100% (a stale guide is a broken promise) |

---

## 10. Risks

| Risk | Mitigation |
|---|---|
| Founder capacity; the library goes stale | Cadence of 1+1; refresh counts as output; the build flags overdue reviews |
| Duty rules change and a guide is wrong | "Rules as of" line, CBP links, quarterly review, one-week update rule |
| Thin or programmatic pages penalised | Minimums: 5 brands per list, a written answer, unique per-row facts, no auto-generated pages without review |
| AI answers instead of sending visitors | Keep live data and the shortlist and concierge on Mela; being named still builds the brand |
| Cultural missteps on festival content | Second reader from the tradition; describe, don't rank; no religious imagery as decoration |
| Brands delist or change terms | Lists are built from live data and `DELISTED_BRAND_SLUGS`; prose names brands only where they're part of the story, and the review checks them |
| Guide and occasion page compete for one query | Occasion guides extend `/occasions/:slug`; the PRD gives one canonical page per intent |

---

## 11. What this strategy can't tell you

- **Real search demand.** No keyword-volume data was available; the question bank is built from shopper evidence and AI-prompt testing. Re-rank it with Search Console queries before Wave 2.
- **Whether guides lead to purchases.** Mela can't see purchases yet. The UX review's interim metric (purchases confirmed by concierge requesters) is the only near-term check.
- **Gemini's timeline.** It depends on Google's training cycles.
