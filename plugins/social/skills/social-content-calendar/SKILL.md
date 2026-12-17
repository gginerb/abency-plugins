---
name: social-content-calendar
description: "Plan a social media content calendar for a client brand, two to four weeks of Instagram, Facebook, LinkedIn, TikTok and YouTube posts with themes, formats, captions and dates, saved as drafts in Abency for the team to review. Use when the user asks for a content plan, an editorial calendar, a month of posts or post ideas for a brand."
---

# Social media content calendar

1. Call `list_brands`, then `get_brand` for sector, tone, audience and competitors, and `get_connections` for the networks the brand uses.
2. **Learn from what worked.** Call `social_post_metrics` for the last 90 days ordered by `engagement`, and `social_metrics_summary` for the same window: which formats, topics and days perform best on each network.
3. **Check what is already planned.** Call `list_posts` with status scheduled and draft for the period, so the plan does not collide with existing posts.
4. **Agree on the brief**: period, posts per week per network, campaigns or dates that matter (launches, holidays, events), and any topics to avoid.
5. **Propose the calendar** as a table: date and time, network, format (feed, carousel, reel, story), theme, hook, caption draft and the visual needed. Mix content pillars, for example education, proof, behind the scenes, offer and community, and keep a steady rhythm rather than bursts.
6. **Revise** with the user until they approve it.
7. **Save as drafts.** For each approved post call `create_post` without `scheduled_at`: it is saved as a draft and never published. Put the planned date in your summary so the team can schedule it after adding the visuals.
8. Report how many drafts were created, and where the team finds them in Abency.

## Rules

- Never schedule the calendar directly unless the user asks for it and every post has its media; then follow schedule-social-post for each one.
- Write in the brand's language and tone; do not invent offers, prices or claims.
- Call the Abency tools one at a time.
