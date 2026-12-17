---
name: ads-account-audit
description: "Google Ads and Meta Ads account audit for a client brand, a PPC audit that checks campaign structure, budgets, bidding, search terms, ads, creatives, tracking signals and wasted spend, then ranks what to fix first. Use when the user asks to audit, review or health check an ad account, or takes over a new client's Google Ads or Facebook and Instagram ads."
---

# Ads account audit

The audit only reads data. Changes come afterwards, one by one, with ads-change-safety.

1. Call `list_brands`, confirm the brand and read `connected_platforms`. Audit only the connected platforms.
2. Use the last 30 days, and the 90 days before when a trend matters.

## Google Ads

3. `ads_campaigns` with `status_filter` all: type, status, budget, spend, conversions and value of each campaign.
4. `ads_ad_groups` for the main campaigns: ad groups that spend without converting, and ad groups with almost no traffic.
5. `ads_ads`: number of ads per ad group, headlines and descriptions, and which ones spend most.
6. `ads_search_terms` ordered by cost: share of spend on terms with no conversion.
7. Check, and mark each finding with the number behind it:
   - **Tracking**: clicks but zero conversions across the account, or conversions with no value, suggest broken or missing conversion tracking.
   - **Budget**: campaigns that spend their whole budget every day while converting well are limited; campaigns spending with no conversions are a leak.
   - **Structure**: ad groups with only one ad; very large ad groups mixing unrelated themes; Search campaigns with no negative keywords strategy (many irrelevant terms).
   - **Ads**: few headlines, headlines that repeat, no brand or offer in the copy.
   - **Wasted spend**: total cost of terms with clicks and no conversion.

## Meta Ads

8. `meta_ads_campaigns` with `status_filter` all: objective, status, budget, spend and results.
9. `meta_ads_structure` for the campaigns with most spend: ad sets, ads and creatives.
10. Check:
   - **Objective fit**: a traffic or engagement objective used where the client wants leads or sales.
   - **Creatives**: one creative per ad set, old creatives still running, missing call to action.
   - **Fragmentation**: many small ad sets splitting a small budget.
   - **Results**: cost per result against the account average; messaging conversations reported apart.

## Report

11. Start with a one line verdict per platform. Then a table of findings: issue, evidence (the number), impact (high, medium, low), fix. Put high impact first. End with the first three actions, and offer to prepare them one by one.

## Rules

- Each platform in its own currency; never add them together.
- Do not guess what the business sells from campaign names: ask when relevance matters.
- Say what the data cannot show, such as conversion settings or audiences that the tools do not return.
