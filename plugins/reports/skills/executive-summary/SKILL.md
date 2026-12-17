---
name: executive-summary
description: "One page executive summary of marketing results for a client's owner or manager: the business outcomes that matter (leads, sales, calls, visits, spend and return), what changed, why, and the decisions needed, in plain language without jargon. Use when the user wants a short client update, a CEO summary, or results for a non-marketing audience."
---

# Executive summary

This summary only reads data.

1. Call `list_brands` and `get_brand`; read `connected_platforms`.
2. Ask, if unknown, what the business cares about most: leads, sales, calls, bookings or visibility.
3. Gather only the outcome metrics for the period and the one before:
   - ads: `ads_overview` and `meta_ads_overview` (spend, conversions, cost per conversion, ROAS);
   - local: `gbp_overview` (calls, directions, website clicks);
   - search: `gsc_search_analytics` with dimension date (clicks);
   - social: `social_metrics_summary` (reach and engagement).
4. Write at most one page:
   - **The result in one sentence**;
   - **Four to six numbers** that matter, each with its change and a plain explanation;
   - **What we did** in three bullets;
   - **What comes next** and any decision the client must take (budget, approvals, content).

## Rules

- No jargon: say "people who found you on Google" rather than "impressions".
- Each ad platform in its own currency.
- Never overstate: if results fell, say so and say what is being done.
