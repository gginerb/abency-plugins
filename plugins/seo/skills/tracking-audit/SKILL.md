---
name: tracking-audit
description: "Audit a client's Google Tag Manager container and GA4 tracking: GA4 configuration and duplicates, Google Ads conversion tags, tags without triggers, paused tags and unpublished changes, and whether GA4 records page views. Use when the user asks to audit Tag Manager, GTM, GA4 or conversion tracking."
---

# Tracking audit

1. Call `list_brands` and read `connected_platforms` for Tag Manager and Google Analytics.
2. Call `gtm_list_containers` to confirm the selected container, then `gtm_container_overview` for the published version and counts.
3. Call `gtm_audit`: GA4 configured and its measurement ids, GA4 duplicates, Google Ads presence, tags without a trigger, paused tags and changes pending publication. Each check is ok, warn, fail or na.
4. Call `gtm_list_tags` to name the tags behind each finding.
5. If Google Analytics is connected, call `ga4_report` with dimension date for the last 28 days: a day with zero page views means tracking stopped.
6. Report each finding with its evidence, why it matters (for example, a duplicate GA4 tag doubles page views; a missing Google Ads tag hides conversions from bidding) and the fix in Tag Manager.

## Rules

- The audit reads the published version synced each night: changes made today show tomorrow.
- These tools only read; the fixes are made in Tag Manager by the team.
