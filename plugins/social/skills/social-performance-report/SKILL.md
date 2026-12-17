---
name: social-performance-report
description: "Social media performance report for a client brand: reach, impressions, engagement, followers, video views, best and worst posts and content types per network on Instagram, Facebook, LinkedIn, TikTok and YouTube, with period over period change and recommendations. Use when the user asks how a brand is doing on social media or wants a monthly social media report."
---

# Social media performance report

This report only reads data.

1. Call `list_brands` and confirm the brand and the period. Default to the last 30 days.
2. Call `social_metrics_summary` for the period: totals with the change against the previous period, by network, by content type, the daily series and Abency's insights.
3. Call `social_post_metrics` for the same days, ordered by `engagement`, then by `reach`: the best posts and the weakest ones.
4. Optionally call `social_competitors` when the brand has Instagram competitors set.
5. Write the report:
   - headline numbers with their change;
   - one section per network: what grew, what fell, the best post and why it likely worked;
   - which formats work best (reel, carousel, image, video);
   - three recommendations for next month, each tied to a number.

## Rules

- Metrics come from a daily sync, not live: posts from today may not appear yet.
- A change from zero has no percentage: say "new".
- Engagement is not comparable across networks with different audience sizes: compare each network with itself.
