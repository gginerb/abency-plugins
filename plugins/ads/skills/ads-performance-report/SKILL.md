---
name: ads-performance-report
description: "Google Ads and Meta Ads performance report for a client brand: ad spend, ROAS, CPA, conversions, CTR, CPC, best and worst campaigns, period over period change and recommendations. Use when the user asks how a brand's paid ads, PPC, Facebook ads or Instagram ads are doing, or wants a monthly ads report for a client."
---

# Google Ads and Meta Ads performance report

This report only reads data.

1. Call `list_brands` and confirm the brand. `connected_platforms` says whether `google_ads` and `meta_ads` are connected. Only call the tools of a connected platform.
2. Agree on the period. Default to the last full month, or the last 30 days if the user wants it current.
3. **Google Ads**, if connected:
   - `ads_compare` for the period against the one before it;
   - `ads_campaigns` for spend and results by campaign;
   - `ads_search_terms` for the searches that spend most without converting (Search and Shopping only).
4. **Meta Ads**, if connected:
   - `meta_ads_compare` for the period against the one before it;
   - `meta_ads_campaigns` for spend and results by campaign, with the objective of each;
   - `meta_ads_overview` for messaging conversations, which are not part of conversions.
5. Write the report with one section per platform:
   - spend, clicks, CTR, CPC, conversions, cost per conversion, conversion value and ROAS, each with its change;
   - the campaigns that carry the results and the ones that spend without them;
   - three recommendations in priority order, each tied to a number.

## Rules

- Report each platform separately, in its own currency. Never add Google Ads and Meta Ads figures together.
- A change from zero has no percentage: say "new" instead.
- Meta "conversions" are the events each campaign optimizes for (leads, purchases), not necessarily sales.
- Fewer than 10 conversions in the period is too thin to judge cost per conversion: say so.
- If the user wants to act on a recommendation, follow ads-change-safety.
