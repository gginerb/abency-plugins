---
name: agency-portfolio-overview
description: "Portfolio overview of every client brand of a marketing agency in one table: which channels are connected, the main KPI trend per brand across social, SEO, local and ads, and which clients need attention this week. Use when the user asks how all clients are doing, wants an agency dashboard, or prepares a weekly team meeting."
---

# Agency portfolio overview

This overview only reads data.

1. Call `list_brands`. For each brand note its `connected_platforms`.
2. For each brand, one call at a time and only for connected channels, compare the last 28 days with the 28 before:
   - social: `social_metrics_summary` (reach and engagement);
   - search: `gsc_search_analytics` with dimension date (clicks);
   - local: `gbp_overview` (calls and directions);
   - ads: `ads_compare` and `meta_ads_compare` (spend and conversions).
   With many brands, tell the user how many there are and offer to start with the ones they name.
3. Mark each brand:
   - **Needs attention**: a main metric fell more than 30%, ad conversions dropped to near zero with clicks steady, or a channel stopped reporting;
   - **Watch**: a fall of 15 to 30%;
   - **Good**: stable or growing.
4. Report one table sorted by status: brand, channels, the main change with its number, status. Then two lines for each brand that needs attention.

## Rules

- Never add brands or ad platforms together; each ad platform in its own currency.
- Missing data is not zero: say "not connected" or "no data".
