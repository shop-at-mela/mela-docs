# LinkedIn post ideas: Mela (follow-up later)

**Last updated:** 2026-11-27
**Status:** parked. One job-search post drafted (2026-11-07), not yet confirmed as posted. Everything else is for later.

## Context
- Goal: PM interviews (marketplaces, growth, vertical AI). Hiring managers and founders first.
- The post is proof of judgment. Most conversations come from about 20 personal notes, not the feed.
- Gates before anything public: the owner's personal legal checks (kept outside this repo), co-builder sign-off, a hand check of the live site.
- Never name a brand with a shipping, stock or policy problem. Never quote a tester without consent. Avoid "founder", "startup", "marketplace" (for Mela) and revenue language.

## Post 1: shipping transparency (final draft, 2026-11-07)

> 16 people tested Mela, my side project for discovering Indian brands in the US. Their top worry: what will this cost by the time it reaches my door?
>
> Mela curates contemporary, independent Indian brands, the kind my friends used to bring back in suitcases. These brands already sell on their own online stores. What's missing is one place to find them and know what you'll pay.
>
> Our own site was part of the problem. It said prices included shipping and import costs. For all 19 brands, they didn't.
>
> We switched to each brand's policy page. Still not always right. So I updated our brand-onboarding AI agent to also check each store's cart. For 6 of 25 brands, the cart disagreed with the policy. One said $20 on the page and charged $25 at checkout. Mela now shows what checkout charges.
>
> The principle: trust what people and systems do over what they say. A policy page is a claim; checkout is the record. Same with customers: a survey answer is a claim; a purchase is the record.
>
> I'm looking for my next PM role in marketplaces, growth or vertical AI, where I can keep working this way: start with what customers worry about, then check it against what actually happens.

**First comment (optional, once the legal checks clear):** "Mela: www.shopatmela.com. Happy to walk through the other AI agents we use to build and run it. Message me, and I may write about them next."

**Decisions:** "AI agent" wording is the owner's choice. The 6-month re-check rule is left out (reads as a long-term venture). No closing question. No hashtags needed; turn on Open to Work for recruiters only.

**Facts (checked 2026-11-07):**
- 63 feedback notes from about 16 to 18 people, Jul to Oct 2026 (`UXR/feedback-log.md`). Do not use "25 people / 80+ notes".
- False "includes shipping & import costs" claim and 19 brands: `product/prds/international-shipping-transparency-prd.md` lines 28, 76.
- 6 policy vs checkout mismatches across the 25 brands checked; only 4 were live at the time. $20 vs $25: PRD line 46.
- No agent by a single name exists in the repos: AI sessions ran cart rate checks (2026-10-04) and re-read policies (2026-10-08). Be ready to describe it in one sentence if asked.
- Still to confirm: that policy-based costs were shown on the site first and then found wrong.

## The ~20 notes
Private messages the owner writes and sends to people who know them: former managers and colleagues now leading product, founders they've met, PM leaders at target companies. Each note: a personal line, Mela in one sentence, one question that person can answer (e.g. "how do you decide when 15 feedback notes are enough to act on?"), the post link, and plainly that the owner is looking. Send a few a day over 2 to 3 days after posting. Track sends and replies in a sheet.

## Later posts (only if replies justify them)
1. **Mela introduction, told as decisions:** what I noticed (friends' suitcases), the one bet and what would prove it wrong, what I deliberately didn't build (no checkout), what's learned and still unproven. About a week after post 1, as a second touch to the same 20 people.
2. **Occasion tagging, coverage vs accuracy:** only after the 50-tag sample in `nimbalyst-local/tag-accuracy/label-tags.html` is labelled and rerun with images. Gift tags were all valid values; about 75-80% right by eye, not yet measured.
3. **Feedback triage → brand filter → scroll bug:** two-pass LLM triage of tester feedback, the filter shipped (F-024, 2026-09-06), the scroll-reset bug found and fixed. Disclose that the "panel" was AI.
4. **How I work with AI:** Claude Code skills, a weekly social routine, LLM pipelines, panels before builds. Use accurate names for each tool.

## Reviewer notes worth keeping
- Lead with the customer problem, then name Mela in the first line so readers know what to expect.
- Show judgment (which source wins, what you cut), not the tool. One named principle, not three.
- Keep each post standalone; no "part 1 of N".
- A post that ends in "not done" or a zero hurts; lead with finished work.

The full idea bank (39 ideas, past-post sequels, facts not to use) is archived in the owner's Claude plan file `~/.claude/plans/create-a-plan-to-parallel-bonbon.md`.
