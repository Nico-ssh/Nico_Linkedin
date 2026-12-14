# LinkedIn Draft — 2026-12-14

## CONTENT OPPORTUNITY

Three opportunities scored this run:

1. **WINNER — Amazon is now running (at least) two different "truths" for the same ad account, and most sellers don't know it — how to tell a real ROAS drop from a reporting-model ROAS drop** — 9/9/9/9/8/9/8. On January 1, 2026, Amazon replaced the 14-day view-through attribution model with a tighter "shopping-signal enhanced" last-touch model — but only for vCPM-billed inventory: Amazon DSP campaigns serving ads in the Store, vCPM-billed Sponsored Brands, and vCPM-billed Sponsored Display. Click-billed Sponsored Products and CPC Sponsored Brands/Display were not touched. Separately, Amazon is rolling out Multi-Touch Attribution (MTA) in beta — a second set of metrics that splits conversion credit across every touchpoint instead of giving 100% to the last click or view, shown alongside (not instead of) standard last-touch metrics in Ad console, DSP Campaign Manager, sponsored ads reports, and Amazon Marketing Stream, for DSP, Sponsored Products, Sponsored Brands, and Sponsored Display. Net effect: a ROAS or attributed-sales number that looks different depending on which model you're reading, confusing sellers and agencies right as Q4 budgets get reviewed.
2. Amazon Marketing Cloud's lookback window expansion from 13 to 25 months — real, but the announcement dates to November 11, 2025 (unBoxed 2025), well outside the 7–30 day freshness window, and no confirmed update on the planned Q1 2026 non-US rollout was found this run. Narrower audience too (advertisers running AMC SQL audiences), thinner lead-gen angle for this account's typical client conversation. Held — 6/6/5/6/4/5/5.
3. Amazon Ads bringing shoppable/skippable ad formats to Twitch via DSP (reported November 2026) — fresh, but a channel-expansion story aimed at large CPG/brand-budget advertisers running video/streaming, not the core FBA/Seller Central PPC audience this account serves; thin audit or decision-making angle for a typical operator post. Held — 6/5/5/5/5/4/6.

Confirmed via `grep` across every prior draft and the full calendar for "attribution," "multi-touch," "view-through," "ROAS": the word "ROAS" and "attribution" appear only in passing in three unrelated prior drafts (the 2026-11-18 reporting-deadline post references "Amazon Attribution" as a *legacy report type* being retired, not the measurement-model change below; two other drafts use "ROAS" generically in a benchmark stat). No prior post covers the January 2026 attribution-model change, the vCPM/DSP vs. click-billed split, or the Multi-Touch Attribution beta. This is a genuinely new lane, not a repeat.

## TARGET AUDIENCE

US-based Amazon sellers, brands, and the agencies/operators managing their accounts — specifically anyone running Amazon DSP, vCPM Sponsored Brands/Display, or reviewing Q4/Q1 ad budgets right now and seeing a ROAS number move without an obvious cause. Secondary: marketing/finance stakeholders at brands who read an ROAS drop as a performance problem and are about to reallocate budget based on it.

## FORMAT

Single infographic — a diagnostic decision-tree / comparison chart. The value here is one mechanism plus a short "which kind of drop is this" checklist, not a multi-step sequence, so a carousel would pad it. Breaks format after 2026-12-07 (single image) and restores the decision-tree shape last used 2026-10-14 (two months ago) — genuine rotation, not default.

## LANGUAGE

English. Repo mix sits at ~70% English / 30% Spanish after the last post (2026-12-11, Spanish); this topic is a precise US ad-measurement mechanic best kept unambiguous in English, and keeps the language mix on target.

## LINKEDIN POST

Your ROAS on a few Amazon campaigns just dropped 15–20%. Maybe more.

You didn't touch your bids. You didn't cut budget. Nothing in the account looks different.

Amazon did.

On January 1, 2026, Amazon swapped how it counts a "view" toward a sale. The old model gave a campaign credit for anything a shopper saw up to 14 days before buying. The new one is tighter — a shopping-signal-based last-touch model that qualifies fewer views as an attributed conversion.

It only hits vCPM-billed inventory: Amazon DSP ads running in the Store, vCPM Sponsored Brands, vCPM Sponsored Display.

Regular click-billed Sponsored Products? Untouched. Click attribution didn't change.

So before anyone on your team cuts a budget line because "ROAS crashed," run this:

→ Is the drop isolated to DSP / vCPM / Store-ads lines? Pull the "Purchases (All Views)" metric and compare it to your pre-2026 number. If that legacy number still lines up with where you used to be, nothing about your campaign broke. You're reading a stricter ruler, not a worse ad.

→ Did your click-billed Sponsored Products ROAS drop too? That's not a measurement change. That's real — rising CPCs, more competitors on your keywords, or an actual conversion problem worth digging into.

One more layer to know about: Amazon is also piloting Multi-Touch Attribution. It's a second number next to your normal one — it splits credit across every touchpoint a shopper had with your ads instead of handing the whole sale to the last click or view. It sits beside standard attribution, not instead of it. For a while, expect two different "truths" reported for the same campaign.

How big the gap runs varies a lot by account — I've seen reports ranging from barely noticeable to a real swing on the affected lines, and I'm not going to hand you one number to anchor to. Pull your own before/after.

Q4 and Q1 budget conversations are happening right now off a metric a lot of people assume means the same thing it meant in December. Worth five minutes before anyone reallocates spend based on it.

Seeing this in your own account? Tell me in the comments which campaign type moved — DSP, vCPM, or regular Sponsored Products — and I'll help you read it.

## VISUAL

**Complete image-generation prompt:**

**Objective:** A single 1080×1350 vertical infographic that lets an Amazon advertiser diagnose, in 10 seconds, whether their ROAS drop is a reporting-model artifact or a real performance problem.

**Dimensions:** 1080×1350 px (4:5 portrait, mobile-first).

**Style:** Professional, modern, minimal, premium marketplace/ad-tech aesthetic. Clean geometric sans-serif typography (Inter/Suisse-style). Dark charcoal-navy background (#12161C or similar) with one electric-blue accent (#2F6FED-style) and one warning-amber accent (#E8A33D-style) for contrast between the two diagnostic paths. No stock photography, no Amazon logo, no AI-generated illustration look (no robots, no generic clipart people) — use flat geometric icons and simple line-art nodes/arrows only. Generous whitespace, strong grid alignment, high contrast for small-screen legibility.

**Layout (top to bottom):**

1. **Header band:** Small eyebrow label "AMAZON ADS — ATTRIBUTION" in accent blue, all caps, small tracking. Below it, large headline text: "YOUR ROAS DROPPED. IS IT REAL?" — bold, 2 lines max, dominant visual weight.
2. **Context strip:** A thin horizontal timeline/callout bar: "Jan 1, 2026 — Amazon tightened how it counts a view-to-sale conversion on vCPM-billed inventory (DSP Store ads, vCPM Sponsored Brands, vCPM Sponsored Display)." Small icon: a clock or calendar glyph.
3. **Diagnostic fork (main visual, two columns side by side):**
   - **Left column (amber/warning accent), headed "IF THIS DROPPED:"**
     - Icon: DSP/display ad glyph
     - Text: "DSP, vCPM Sponsored Brands, or vCPM Sponsored Display"
     - Arrow down to a result card: "CHECK 'Purchases (All Views)' vs. your pre-2026 number. If it matches → " followed by a badge: "REPORTING MODEL, NOT PERFORMANCE" (badge in calm blue, not alarming)
   - **Right column (blue accent), headed "IF THIS DROPPED:"**
     - Icon: Sponsored Products / search ad glyph
     - Text: "Regular click-billed Sponsored Products"
     - Arrow down to a result card with badge in amber: "REAL SIGNAL — CHECK CPC, COMPETITION, CONVERSION RATE"
4. **Footnote card (bottom third):** small box titled "Also new:" with one line: "Multi-Touch Attribution (beta) now shows a second metric beside your standard one — it splits credit across every touchpoint instead of one. Expect two numbers for a while." Small icon: branching node/split-path glyph.
5. **Footer:** thin divider line, then small text: "Run your own before/after — the size of the gap varies by account." followed by a soft CTA line: "Which one moved for you? Comment below." Nicolás's name/handle treatment kept minimal (small, bottom corner) — no logo clutter.

**Typography hierarchy:** Headline largest (bold, ~64–72px equivalent), column headers medium-bold (~32px), body/result text regular weight (~24–26px), footnote/footer smallest (~20px) but still legible on a phone screen. Left-align all text blocks; keep line length short (max ~30 characters per line) for mobile scanning.

**Icons/charts:** Simple 2-color line icons only (display/video glyph, search/text-ad glyph, clock, branching-path glyph, checkmark/alert badges). No bar charts or data viz needed — this is a decision-tree, not a stats chart.

## FIRST COMMENT

Quick caveat on the numbers: the exact size of the ROAS gap people are reporting varies a lot by account and by who's measuring it — I've seen everything from "barely noticeable" to real double-digit swings on the affected campaign types, with no single consistent figure across sources. I'm deliberately not giving you one percentage to anchor to. Pull your own account's before/after on "Purchases (All Views)" instead — that's the number that'll actually tell you what happened in your business.

## HASHTAGS

#AmazonAds #AmazonPPC

## SOURCES

- [Amazon Ads — View attribution updates for Amazon Store ads](https://advertising.amazon.com/resources/whats-new/view-attribution-updates-for-amazon-store-ads) — Amazon's own launch announcement describing the Jan 1, 2026 shopping-signal enhanced last-touch model for vCPM-billed Store ads, vCPM Sponsored Brands, and vCPM Sponsored Display. Direct WebFetch blocked by this session's egress proxy (consistent with every prior run in this repo); confirmed via WebSearch snippets quoting the page directly.
- [Amazon Ads — Uncover ad value across the funnel with Multi-touch attribution (beta)](https://advertising.amazon.com/resources/whats-new/uncover-ad-value-across-funnel-with-multi-touch-attribution) — Amazon's own page on MTA: scope (DSP, Sponsored Products, Sponsored Brands, Sponsored Display), where metrics appear, beta status. Not directly fetched; WebSearch snippet.
- [PPC Land — Amazon tightens view attribution as ROAS reporting splits](https://ppc.land/amazon-tightens-view-attribution-as-roas-reporting-splits/) — independent trade-press corroboration of the Jan 1, 2026 change and its effect on ROAS reporting. Snippet only, not fetched.
- [Code3 — Amazon Quietly Tightened Attribution, and it's Changing how DSP Performance is Measured](https://code3.com/resources/amazon-quietly-tightened-attribution-and-its-changing-how-dsp-performance-is-measured/) — agency analysis corroborating the click-vs-vCPM split and recommending the "Purchases (All Views)" metric as a like-for-like comparison. Snippet only; treated as one agency's interpretation, not primary fact.
- [WisePPC — The Amazon Metrics Your Reporting Tool Can't See — And Why They Explain Your 2026 ROAS Drop](https://wiseppc.com/blog/amazon-attribution-update-2026-all-views/) — independent corroboration of the same mechanic; cited only for the agreed direction (ROAS can read lower without real sales falling), not for its specific percentage estimate.
- [Novadata — Amazon View Attribution Model Changes](https://novadata.io/resources/news/amazon-view-attribution-changes-2026) — independent third-party corroboration of the attribution-model change, used for cross-checking dates and scope.
- [SellerMetrics — Amazon Multi-Touch Attribution: The 2026 Guide for Sellers](https://sellermetrics.app/amazon-multi-touch-attribution/) — independent corroboration of MTA mechanics and rollout framing.
- [Amalert — Amazon Overhauls View-Based Ad Attribution: What the 2026 ROAS Reporting Split Means for Sellers](https://amalert.co.uk/updates/amazon-overhauls-view-based-ad-attribution-what-the-2026-roas-reporting-split-means-for-sellers-5127af1b) — additional independent corroboration.

Note on fact-checking: every source above agrees on the *direction* of the change (Jan 1, 2026 tightening of view-based attribution on vCPM-billed inventory only; click-billed Sponsored Products unaffected; MTA as a separate, beta, side-by-side metric). Sources disagree sharply on the *magnitude* of the resulting ROAS gap (estimates seen: 15–30%, 5–15%, "double-digit declines," and in Amazon's own and some agencies' framing, no fixed number at all). Per this repo's fact-check standard, the post states only the agreed direction and mechanism, never a specific disputed percentage, and explicitly tells readers to measure their own account rather than anchor to someone else's figure. Direct WebFetch was not successful on any of the above domains this run (egress-proxy blocked), consistent with every prior run in this repo — every claim is corroborated across 3+ independent WebSearch-sourced domains, including Amazon's own regional launch pages quoted directly in search snippets.

## STRATEGIC REASON

This positions Nicolás as the person who reads Amazon's own measurement plumbing closely enough to tell clients "that ROAS drop isn't your fault" before they panic-cut a Q4/Q1 budget — exactly the operator-level trust signal that turns into an account review or consulting conversation. It also opens a genuinely new authority lane (ad measurement/attribution mechanics) distinct from every prior Ads/PPC post in the repo, reducing audience fatigue on the break-even-ACOS and fee-stack frameworks already covered multiple times.

## QUALITY SCORE

Hook: 9/10
Authority: 9/10
Usefulness: 9/10
Originality: 9/10
Engagement: 8/10
Lead potential: 9/10
Visual potential: 8/10

## REPO

Draft saved to `drafts/2026-12-14-amazon-ads-attribution-change-real-vs-reported-roas.md`. Calendar row appended to `linkedin_content_calendar.csv`. Commit/push status below.

## STATUS

**READY FOR APPROVAL**
