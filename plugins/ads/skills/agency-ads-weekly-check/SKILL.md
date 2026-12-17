---
name: agency-ads-weekly-check
description: "Weekly Google Ads and Meta Ads check across every client brand of a marketing agency, one table ranked by urgency (act today, this week, watch, fine) with the number behind each call. Use when the user asks which clients need attention, wants a Monday ads review across all accounts, or manages many ad accounts at once."
---

# Agency weekly ads check

Look at every client brand once and answer one question: which ones need someone today, which this week, which to watch, and which are fine.

1. Call `list_brands`. Keep the brands with `google_ads` or `meta_ads` connected.
2. Ask once, in one message, for the client targets the agency keeps, if the user has them: monthly budget per platform and target cost per conversion or ROAS per brand. Without them, run the checks that need no targets and mark the rest "not checked". Never invent a target.
3. For each brand and connected platform, one at a time:
   - `ads_compare` or `meta_ads_compare` for the last 7 full days against the 7 before;
   - `ads_overview` or `meta_ads_overview` for the last 28 days, as the baseline.
4. Apply the rules in order and keep the most urgent:
   - **Act today**: conversions fell to zero or under a fifth of the weekly average while clicks held at 70% or more (tracking likely broke); spend fell to zero with no planned pause; weekly spend runs at 125% or more of the monthly budget's weekly share.
   - **This week**: cost per conversion above target and rising; ROAS below target and falling; weekly spend between 110% and 125% of its share, or under 80% for two weeks.
   - **Watch**: a metric moved more than 30% with fewer than 10 conversions behind it; off target with no trend.
   - **Fine**: everything else.
   The weekly share of a monthly budget is the monthly budget times 12 divided by 52.
5. **Report**: one table sorted by urgency with brand, platform, status, the reason in a few words and the number behind it. Then two lines for each "Act today" brand with the next step. Keep "Fine" brands to one line each.
6. Offer to open any brand with ads-performance-drop or ads-account-audit.

## Rules

- Each platform in its own currency; never add platforms or brands together.
- This check only reads. Changes follow ads-change-safety, brand by brand.
