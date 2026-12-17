---
name: seo-performance-report
description: "Monthly SEO report for a client brand from Google Search Console and Google Analytics: organic clicks, impressions, CTR and average position with the change, top queries and pages, tracked keyword rankings, wins, losses and next steps. Use when the user asks for an SEO report, how a website ranks on Google, or how organic traffic is doing."
---

# SEO performance report

This report only reads data.

1. Call `list_brands` and read `connected_platforms`. Search Console must be connected; use Google Analytics only if it is.
2. Agree on the period. Default to the last full month, compared with the month before.
3. Call `gsc_search_analytics` for both periods with dimensions date, then query, then page: totals, top queries and top pages.
4. Call `keywords_tracked_list` for the tracked keywords with their position, and `keywords_snapshots` for their history over the period.
5. If Google Analytics is connected, call `ga4_report` with the page dimension for organic landing pages and users.
6. Write the report:
   - clicks, impressions, CTR and average position with their change;
   - top 10 queries and pages, and the biggest winners and losers;
   - tracked keywords that entered or left the top 3 and the top 10;
   - three next steps, each tied to a number (for example, pages with high impressions and low CTR to rewrite).

## Rules

- Search Console data has a delay of about three days: say so when the period ends today.
- A position is an average: a move from 8.4 to 7.9 is noise unless clicks moved too.
- Offer ranking-opportunities or wordpress-seo-update for the next steps.
