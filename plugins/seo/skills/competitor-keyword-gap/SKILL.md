---
name: competitor-keyword-gap
description: "Competitor keyword gap analysis for a client brand: keywords competitors rank for on Google that the brand does not, shared keywords where competitors outrank it, and the best opportunities to target. Use when the user asks what keywords competitors rank for, an SEO competitor analysis, or content gaps against competitors."
---

# Competitor keyword gap

1. Call `list_brands` and `get_brand`; its competitor domains are the starting point. Ask the user to confirm or add competitors.
2. For each competitor, call `keywords_analyze_competitor`: shared keywords, gaps and opportunities against the brand. Use `keywords_for_site` when the user wants the full list a domain ranks for. These calls use quota: start with two or three competitors.
3. Sort the findings:
   - **Gaps**: keywords competitors rank for and the brand does not, filtered by relevance to what the brand sells;
   - **Weak spots**: shared keywords where competitors rank clearly higher;
   - **Strengths**: keywords the brand wins.
4. Group the gaps into topics and rank them by volume, difficulty and fit.
5. Report the top ten opportunities with the competitor that ranks, the volume and the difficulty, and the content each needs. Offer keyword-research-brief for the first topic.

## Rules

- Relevance first: a competitor's keyword about a product the brand does not sell is not a gap.
