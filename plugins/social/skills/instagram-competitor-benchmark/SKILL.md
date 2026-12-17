---
name: instagram-competitor-benchmark
description: "Instagram competitor analysis for a client brand: followers and growth, posts per week, average interactions and engagement rate against its competitors, and the competitors' top posts to learn from. Use when the user asks how a brand compares with competitors on Instagram or wants a social media competitor benchmark."
---

# Instagram competitor benchmark

1. Call `list_brands` and confirm the brand.
2. Call `social_competitors` with `days` 30, or 7 or 90 when the user wants a different window. Competitors are added by the user in the Abency dashboard; if there are none, say so.
3. Build a table: the brand and each competitor with followers, follower change, posts per week, average interactions per post and interaction rate. Rank by interaction rate.
4. Read the competitors' top posts: format, topic, hook and timing.
5. Write the findings: where the brand leads, where it lags, and three content ideas inspired by what works for competitors, adapted to the brand's voice from `get_brand`.

## Rules

- The data is public and stored once a day.
- Never suggest copying a competitor's post; take the idea, not the content.
