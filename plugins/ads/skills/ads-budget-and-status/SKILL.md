---
name: ads-budget-and-status
description: "Pause or enable Google Ads campaigns and Meta Ads campaigns, ad sets and ads, change daily budgets, rename them, or change an ad set's schedule or targeting, with a before and after preview you confirm. Use when the user asks to pause a campaign, turn ads on or off, raise or cut an ad budget, or move budget between campaigns."
---

# Pause, enable and change budgets

1. Call `list_brands` and confirm the brand and platform.
2. **Find the object.** Google: `ads_campaigns` with `status_filter` all. Meta: `meta_ads_campaigns`, then `meta_ads_structure` for ad sets and ads. Confirm the exact name with the user when several are alike.
3. **Show the context** before proposing: last 30 days of spend and results for that campaign, so the user decides with the numbers.
4. **Prepare the change**:
   - Google, pause or enable a campaign: `ads_prepare_status_change`.
   - Google, daily budget: `ads_prepare_budget_change` with the new average daily amount. Shared budgets cannot be changed here.
   - Meta, status, daily budget or name of a campaign, ad set or ad: `meta_ads_prepare_update`. The budget is changed where it lives (campaign or ad set). Only daily budgets.
   - Meta, ad set schedule or targeting: `meta_ads_prepare_update`; the new targeting replaces the current one completely, so include everything that should stay.
5. **Confirm and execute** following ads-change-safety.
6. **Moving budget** between campaigns is two changes: prepare and confirm the cut first, then the increase.

## Rules

- A budget change can restart Meta's learning phase: say so when the change is large.
- A Google campaign that is enabled but has a paused or empty ad group still does not run: check with `ads_ad_groups` when the user expects traffic.
- Report every amount in the account currency.
