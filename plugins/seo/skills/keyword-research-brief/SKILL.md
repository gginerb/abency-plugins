---
name: keyword-research-brief
description: "Keyword research for a client brand with search volume, keyword difficulty, intent and opportunity, grouped into topics, then an SEO content brief and an optional WordPress draft, and rank tracking for the chosen keywords. Use when the user asks for keyword research, keyword ideas, a content brief, blog topics or what to write about for SEO."
---

# Keyword research and content brief

1. Call `list_brands` and `get_brand` for sector, audience, location and competitors.
2. Agree on the seed topics, the country and language, and the goal (blog traffic, service pages, local leads).
3. **Research**: `keywords_search` and `keywords_suggestions` from each seed; `keywords_search_volume` and `keywords_difficulty` for the shortlist. Keyword research uses quota: keep the lists focused.
4. **Check what the site already has**: `gsc_search_analytics` with dimension query for queries the site already ranks for, so the brief improves an existing page instead of creating a competing one.
5. **Group** the keywords by intent and topic: one main keyword per page, with its close variants. Mark the opportunity: good volume, reachable difficulty, matching intent.
6. **Brief** for the chosen topic: main keyword and variants, search intent, suggested title and meta description, outline with headings, questions to answer, internal cross-references to add from related pages, and what competitors cover that the page must too.
7. If the user wants it and WordPress is connected, write the article and create it with `wp_create_draft` with the SEO title, meta description and focus keyword. It stays a draft until a person publishes it.
8. Offer to add the main keywords to daily tracking with `keywords_tracked_add`.

## Rules

- Never invent volumes or difficulty: use the tool results and name the country.
- Write in the brand's language and tone.
