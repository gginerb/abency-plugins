---
name: local-business-report
description: "Marketing report for a local business such as a shop, clinic, restaurant, hotel or service company: Google Business Profile calls, direction requests and reviews, local map ranking, local search traffic, social media and ads, in plain language for the owner. Use when the client is a local business or the user asks for a local marketing report."
---

# Local business report

This report only reads data.

1. Call `list_brands` and read `connected_platforms`.
2. **Google Business Profile**: `gbp_overview` with `days` 30 for views, calls, direction requests and website clicks with their change, and the search terms people use; `gbp_reviews` for new and unanswered reviews; `gbp_geogrid` for the local map ranking.
3. **Search**: `gsc_search_analytics` with dimension query for local queries (the city, "near me", the service).
4. **Social**: `social_metrics_summary`.
5. **Ads**, if connected: `ads_overview` and `meta_ads_overview`.
6. Write the report for the owner:
   - customers' actions first: calls, directions, website visits and bookings;
   - reputation: rating, new reviews and the ones awaiting a reply;
   - where the business appears on the map for its main searches;
   - three simple actions for next month.

## Rules

- The geo-grid is an estimate, not what every user sees.
- Each ad platform in its own currency.
