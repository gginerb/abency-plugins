---
name: organic-traffic-drop
description: "Diagnose an organic traffic drop from Google: find the day it started, the pages and queries that lost clicks, whether rankings, impressions or CTR fell, and the likely cause such as an algorithm update, a technical problem, seasonality or AI Overviews. Use when the user says Google traffic, organic clicks or SEO visits fell."
---

# Diagnose an organic traffic drop

1. Call `list_brands`, confirm the brand and ask when the user noticed the drop.
2. **Find the day.** Call `gsc_search_analytics` with dimension date for the last 90 days. Look for a step change (a break on one day) or a slow slide.
3. **Size it.** Compare the 28 days before and after the break with dimensions page, then query. Find the pages and queries that lost most clicks.
4. **Read what moved**:
   - impressions and position down on many queries: rankings fell. Check the date against known Google updates and against site changes the user made;
   - impressions steady, clicks and CTR down: the results page changed. Call `gsc_search_breakdown` for AI Overviews and AI Mode traffic, and `keywords_tracked_list` for SERP features on tracked keywords;
   - one section of the site down to zero: a technical problem. Call `seo_technical_health` for indexability, robots rules, canonicals and the sitemap;
   - the same drop last year at this time: seasonality. Compare with the same weeks a year ago.
5. If Google Analytics is connected, confirm with `ga4_report` by page and date.
6. **Report**: what fell and by how much, when, which pages and queries, the most likely cause with its evidence, and the fix in order of impact.

## Rules

- Search Console data runs about three days behind.
- Do not blame an algorithm update without matching dates and patterns.
