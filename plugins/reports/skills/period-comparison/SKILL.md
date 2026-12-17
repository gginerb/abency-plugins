---
name: period-comparison
description: "Compare any two periods for a client brand across social media, SEO, website, local and ads, such as year over year, this campaign against the last one, or before and after a website launch, with the change of each KPI and what explains it. Use when the user asks to compare months, years, campaigns or before and after."
---

# Period comparison

This comparison only reads data.

1. Call `list_brands` and read `connected_platforms`.
2. Agree on the two periods exactly (start and end dates). Periods of the same length compare best; say so when they differ.
3. For each connected channel, call the tools once per period:
   - `social_metrics_summary`;
   - `gsc_search_analytics` with dimension query for both periods;
   - `ga4_report` with dimension page;
   - `gbp_overview`;
   - `ads_overview` and `meta_ads_overview`.
4. Build a table per channel: KPI, period A, period B, change. Then explain the three biggest changes with the queries, pages, posts or campaigns behind them.

## Rules

- `social_metrics_summary` and `gbp_overview` only cover the last days up to today (up to 90): use them only when period B ends today, and say when a channel cannot be compared for older periods.

- Year over year removes seasonality; consecutive periods do not: say which one you used.
- Each ad platform in its own currency; a change from zero is "new".
