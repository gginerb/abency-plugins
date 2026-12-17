---
name: ai-search-visibility
description: "AI search visibility for a client brand, also called GEO or AEO: traffic from Google AI Overviews and AI Mode, whether AI Overviews cite the brand on tracked keywords, and whether ChatGPT, Perplexity, Claude and Google AI crawlers can read the website. Use when the user asks about visibility in AI search, AI Overviews, ChatGPT or generative engine optimization."
---

# AI search visibility

1. Call `list_brands` and confirm Search Console is connected.
2. **Google AI traffic.** Call `gsc_search_breakdown` for the last 28 days and the 28 before: clicks and impressions from AI Overviews and AI Mode, their share of web search and the top pages. Data starts in May 2026.
3. **Citations.** Call `keywords_tracked_list`: for each tracked keyword, whether the results page shows an AI Overview and whether it cites the brand, plus the organic top 3.
4. **Access.** Call `seo_technical_health` for AI crawler access and content visible without JavaScript.
5. Write the findings:
   - how much search traffic comes from Google AI and its trend;
   - tracked keywords with an AI Overview, and the share that cites the brand;
   - pages that earn AI traffic, and pages that rank but are not cited;
   - access problems that stop AI assistants from reading the site.
6. Recommend: answer-first sections that state the key fact in the first lines, clear headings phrased as questions, structured data, fresh dates and sources, and unblocking AI crawlers. Offer wordpress-seo-update to apply them.

## Rules

- AI Overview citation status can be unknown: report it as unknown, not as not cited.
