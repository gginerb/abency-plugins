---
name: technical-seo-audit
description: "Technical SEO audit of a client website: indexability, HTTPS, titles and meta descriptions, canonical tags, robots rules, XML sitemap, structured data, content visible without JavaScript and AI crawler access, with a prioritized fix list. Use when the user asks for a technical SEO check, a site audit, or why pages are not indexed."
---

# Technical SEO audit

1. Call `list_brands` and confirm the brand.
2. Call `seo_technical_health`. It returns the last saved check: indexable, HTTPS, title and description, canonical, robots rules, sitemap, structured data, content without JavaScript, the AI guidance file and whether AI crawlers can read the site. Each check is ok, warn, fail or info. It needs the Growth or Pro plan.
3. Call `gsc_search_analytics` with dimension page for the last 28 days to see which pages get impressions, and compare with what the site should rank.
4. Explain each fail and warn in plain words, why it matters, and the fix:
   - not indexable or blocked by robots rules: pages cannot appear in Google;
   - missing or wrong canonical: Google may pick another page;
   - no sitemap or a stale one: new pages are found late;
   - no structured data: fewer rich results;
   - content only visible with JavaScript: some crawlers and AI assistants see an empty page;
   - AI crawlers blocked: the site cannot be cited by ChatGPT, Perplexity or Claude.
5. Report a fix list ordered by impact, saying who usually fixes each item (content team, developer, hosting).

## Rules

- The check is the last saved one: say when it was taken, and that a fix shows up after the next check.
