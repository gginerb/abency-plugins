---
name: keyword-cannibalization
description: "Find keyword cannibalization on a client website: several pages ranking for the same Google query and splitting clicks and positions, and decide which page to keep, merge, redirect or refocus. Use when the user asks about cannibalization, duplicate content in Google, or pages competing with each other."
---

# Keyword cannibalization

1. Call `list_brands` and confirm Search Console is connected.
2. Call `gsc_search_analytics` for the last 90 days with dimensions query and page.
3. Find queries where two or more pages each get a meaningful share of impressions. Ignore brand queries and queries with very few impressions.
4. For each case, compare the pages: clicks, impressions, average position and how well each matches the query's intent. Read the pages with `wp_get_post` if WordPress is connected.
5. Recommend one action per case:
   - **Keep and refocus**: the stronger page owns the query; retitle the other towards its own topic;
   - **Merge**: two thin pages on the same topic become one, with the other redirected;
   - **Point**: the weaker page refers readers to the stronger one, using the query as the anchor text.
6. Report a table: query, pages, clicks and position of each, recommended action. Offer to apply title and content changes with wordpress-seo-update; redirects are done in WordPress or the server by the team.

## Rules

- Two pages for one query is normal for broad queries; flag only when the split hurts clicks or positions.
