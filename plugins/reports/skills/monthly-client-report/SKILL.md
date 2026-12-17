---
name: monthly-client-report
description: "Monthly marketing report for a client brand across every connected channel: social media, Google Search Console SEO, Google Analytics, Google Business Profile, Google Ads and Meta Ads, with KPIs, change against last month, highlights, the reasons behind them and next month's plan. Use when the user asks for a client report, a monthly marketing report or a results report."
---

# Monthly client report

This report only reads data.

1. Call `list_brands` and read the brand's `connected_platforms`. Only use the tools of connected channels.
2. Agree on the month (default: the last full month) and the audience: the client's marketing team, or the owner (then use executive-summary).
3. Call `get_brand` for the brand's context.
4. Gather, one call at a time, for the month and the month before:
   - **Social**: `social_metrics_summary` and `social_post_metrics` ordered by `engagement`, with `days` 30 (they cover the last days up to today);
   - **SEO**: `gsc_search_analytics` with dimensions date, query and page; `keywords_tracked_list`;
   - **Website**: `ga4_report` with dimensions date and page;
   - **Local**: `gbp_overview` with `days` 30 and `gbp_reviews`;
   - **Google Ads**: `ads_compare` and `ads_campaigns`;
   - **Meta Ads**: `meta_ads_compare` and `meta_ads_campaigns`.
5. Write the report:
   - a summary of three to five lines: the month in one sentence, the best result, the main concern;
   - one section per channel with its KPIs, the change, a highlight and the reason behind it;
   - next month's plan: three to five actions, each tied to a finding.
6. Offer the report as a page, a document or a slide deck if the user wants to send it.

## Rules

- Report each ad platform in its own currency; never add Google Ads and Meta Ads together.
- Explain changes with evidence from the data, never with guesses presented as facts.
- A change from zero has no percentage: say "new".
