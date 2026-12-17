---
name: quarterly-business-review
description: "Quarterly business review (QBR) for a marketing client: three months of social media, SEO, website, local and paid ads results with trends, wins, misses, lessons, and the plan and budget for next quarter. Use when the user prepares a QBR, a quarterly client meeting or a quarterly marketing review."
---

# Quarterly business review

This review only reads data.

1. Call `list_brands`, `get_brand` and read `connected_platforms`.
2. Agree on the quarter and the goals that were set for it, if the user has them.
3. For each connected channel, gather the quarter month by month and the quarter before:
   - `social_metrics_summary` with `days` 90 (it always covers the last days up to today, so run the review right after the quarter ends);
   - `gsc_search_analytics` with dimension date; `keywords_snapshots` for tracked keywords;
   - `ga4_report` with dimension date;
   - `gbp_overview` with `days` 90 (also up to today);
   - `ads_timeseries` and `ads_campaigns`; `meta_ads_timeseries` and `meta_ads_campaigns`.
4. Build the review:
   - goals against results;
   - the trend of each channel across the three months, not only the total;
   - three wins and three misses, with the reason for each;
   - lessons learned;
   - next quarter: goals, the plan per channel and the budget question for the client.
5. Offer it as a slide deck for the meeting.

## Rules

- Each ad platform in its own currency.
- Never invent the goals: if none were set, say so and propose goals for next quarter.
