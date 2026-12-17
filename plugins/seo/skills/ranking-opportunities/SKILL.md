---
name: ranking-opportunities
description: "Find SEO quick wins for a client brand: queries ranking on page 2 (positions 11 to 30) or with high impressions and low CTR, the page that ranks for each, and what to change to reach page 1, ready to apply in WordPress. Use when the user asks for SEO opportunities, quick wins, striking distance keywords, or how to get more organic clicks fast."
---

# Ranking opportunities

1. Call `list_brands` and confirm Search Console is connected.
2. Call `keywords_gsc_opportunities` with `min_impressions` suited to the site's size (for example 100 for a small site): queries with impressions at improvable positions.
3. Call `gsc_search_analytics` for the last 28 days with dimensions query and page to see which page ranks for each opportunity, and its CTR.
4. Sort the opportunities:
   - **Page 2 (positions 11 to 20)** with real impressions: the closest wins;
   - **Top 10 with low CTR** for its position: the title and description need work;
   - **Positions 21 to 30**: need more content or internal cross-references from related pages.
5. For each top opportunity, propose the change: a title that leads with the query, a meta description with a reason to click, a section that answers the query better, internal cross-references from related pages. If WordPress is connected, read the page with `wp_get_post` and `wp_get_seo_meta` first.
6. Show a table: query, impressions, position, CTR, page, proposed change. Offer to apply the approved changes with wordpress-seo-update.
7. Offer to track the chosen queries with `keywords_tracked_add` so the next report shows the effect.

## Rules

- One page per query: if two pages rank for the same query, use keyword-cannibalization first.
