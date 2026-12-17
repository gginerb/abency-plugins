---
name: ads-change-safety
description: "Rules for every change to Google Ads or Meta Ads (Facebook and Instagram ads) made with Abency Ads, such as pausing or enabling a campaign, changing a budget, adding negative keywords, editing targeting or creatives, or creating a campaign. Use before any change, and when the user says \"show me first\" or \"don't change anything until I approve\"."
---

# Change safety for Google Ads and Meta Ads

A change to an ad account can spend real money. Every change in Abency Ads takes two steps, and the second one needs the user's yes to the exact preview.

## The two steps

1. **Prepare.** Call the matching prepare tool (`ads_prepare_status_change`, `ads_prepare_budget_change`, `ads_prepare_negative_keyword`, `ads_prepare_create`, `meta_ads_prepare_update` or `meta_ads_prepare_create`). It reads the live account, checks the change with Google or Meta without applying it, and returns a proposal with the before and after, the currency and any warnings. Nothing has changed yet.
2. **Show and confirm.** Show the user the whole proposal as it came back: brand, ad account, campaign, what changes, the before and after, the currency, the warnings. Ask a direct question, such as "Apply this change?".
3. **Execute.** Only after a clear yes to that proposal, call `ads_execute_change` (Google) or `meta_ads_execute_change` (Meta) with the `proposal_id` and `confirmation_hash` it returned and `user_confirmed` set to true.

## Rules

- Preparing a proposal is never a confirmation. The user's own words are.
- A yes covers only the proposal the user saw. If anything changes (an amount, a campaign, a keyword), prepare a new proposal and ask again.
- Proposals expire after 15 minutes. If one expires, prepare it again; do not reuse an old one.
- Amounts are in the account's own currency, written with a dot as the decimal separator, never in cents or micros.
- A budget more than 3 times the current one is refused as a likely units mistake. Pass `allow_large_increase` or `allow_large_budget` only when the user has confirmed that exact amount.
- New campaigns, ad sets and ads are created paused. Going live is a separate status change with its own preview and yes.
- If execution answers `already_executed`, nothing new was sent: report the stored result. If it answers `failed`, nothing was applied: explain Google's or Meta's reason. If it answers `executing` or `unknown`, check `ads_change_status` or `meta_ads_change_status` and ask the user to look at the account before trying anything similar. Never repeat a change on your own.
- If a change tool is not available, edits are not enabled for this organization: tell the user to make the change in Google Ads or Meta Ads Manager.
- Call the Abency Ads tools one at a time.
