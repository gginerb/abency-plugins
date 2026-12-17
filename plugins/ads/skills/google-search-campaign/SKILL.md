---
name: google-search-campaign
description: "Build and launch a Google Ads Search campaign for a client brand with Abency Ads, including budget, bidding, locations, languages, ad groups, keywords with match types, negative keywords and responsive search ads, created paused for review. Use when the user wants to create a new Google Ads campaign, start search ads, or add ad groups to an existing Search campaign."
---

# Build a Google Ads Search campaign

1. Call `list_brands`, confirm the brand has `google_ads` connected, and call `get_brand`.
2. **Agree on the plan** with the user, in one message:
   - the goal (calls, leads, sales, visits) and the landing page;
   - the daily budget in the account currency;
   - bidding: maximize clicks (optional maximum CPC) for a new account, or maximize conversions (optional target CPA) when conversion tracking works;
   - locations and languages;
   - whether the campaign contains EU political advertising. Always ask; never assume.
3. **Locations**: call `ads_geo_targets_search` for each place and confirm the right result with the user (same name, different country is common).
4. **Ad groups**: one theme each, with 5 to 20 close keywords. Use EXACT and PHRASE for the core terms; BROAD only with conversion bidding. Add campaign negatives for the obvious waste (jobs, free, second hand), and read `ads_search_terms` for past waste if the account has history.
5. **Ads**: write one to three responsive search ads per ad group with ad-copy-writer (3 to 15 headlines up to 30 characters, 2 to 4 descriptions up to 90).
6. **Prepare**: call `ads_prepare_create` with the campaign and its ad groups, or with `parent_campaign_id` to add ad groups to an existing Search campaign. It checks the limits and validates everything with Google without creating anything. If Google returns errors, fix them and prepare again.
7. **Show the full summary** and follow ads-change-safety: campaign, budget, bidding, locations, languages, every ad group with its keywords and ads, negatives, and the note that it will be created paused. Get a clear yes, then call `ads_execute_change`.
8. **After creation**: report what was created. The campaign is paused. When the user wants it live, prepare `ads_prepare_status_change` to ENABLED and confirm again.

## Rules

- A creation is all or nothing: if it fails, nothing was created.
- A budget above the account's safety threshold needs the user to confirm that exact amount.
- Only Search campaigns can be created here. For Performance Max, Shopping or Display, tell the user to use Google Ads.
