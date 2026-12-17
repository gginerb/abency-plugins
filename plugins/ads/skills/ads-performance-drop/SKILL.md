---
name: ads-performance-drop
description: "Diagnose a drop in Google Ads or Meta Ads results, such as fewer conversions or leads, lower ROAS, a CPA or CPC spike, or falling clicks, and find the campaign and the day it started. Use when the user says ads stopped working, results fell, costs went up, or a client complains about fewer leads."
---

# Diagnose an ads performance drop

1. Call `list_brands`, confirm the brand and the platform with the problem. Ask what dropped and since when, if the user knows.
2. **Size it.** `ads_compare` or `meta_ads_compare` for the recent period against the one before it. Name the metric that moved most.
3. **Find the day.** `ads_timeseries` or `meta_ads_timeseries` for the last 60 days. Look for a step change on a single day (a break) or a slow slide (a trend).
4. **Find the campaign.** Repeat the time series with `group_by_campaign` set to true, and `ads_campaigns` or `meta_ads_campaigns` for both periods. Find the campaign that explains most of the change.
5. **Read the pattern:**
   - Clicks steady, conversions to zero or near zero overnight: tracking very likely broke. Check with the user whether the website or forms changed.
   - Spend fell with everything else: a budget cut, a paused campaign, a payment problem, or ads limited by policy.
   - Spend steady, clicks down, CPC up: more competition or lower ad quality.
   - Clicks steady, conversion rate down: the landing page, offer or season changed.
   - Meta: CPM up and results down across ad sets: creative fatigue or audience saturation; check `meta_ads_structure` for how long the same creatives have run.
   - Google Search: check `ads_search_terms` for new irrelevant terms that took the spend.
6. **Report**: what dropped and by how much, when it started, which campaign, the most likely cause with its evidence, and what to check outside Abency (website, conversion settings, billing, policy messages).
7. Offer the fix as a change and follow ads-change-safety.

## Rules

- Seasonal dips are real: compare with the same period last year when the user has that history.
- Fewer than 10 conversions per period is noise, not a trend.
- Each platform in its own currency.
