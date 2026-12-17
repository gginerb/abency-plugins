---
name: post-troubleshooting
description: "Find out why a scheduled social media post failed or did not publish on Instagram, Facebook, LinkedIn, TikTok or YouTube with Abency, read the platform's error, and tell the user how to fix it. Use when a post failed, is stuck, published only partly, or a client says a post never went out."
---

# Post troubleshooting

1. Call `list_brands`, then `list_posts` with status failed, then partial, for the recent days.
2. For each post, call `get_post_status` and read the status and the error message on each platform.
3. Explain the cause in plain words and the fix. Common cases:
   - an expired or revoked connection: the account needs to be reconnected in Abency (check `get_connections`);
   - media the network refuses: wrong aspect ratio, too short or too long a video, a carousel with the wrong image sizes;
   - text-only posts on networks that need media;
   - a phone number in a Google Business Profile update.
4. If the post needs to go out again, tell the user and let them reschedule it once the cause is fixed.

## Rules

- Never retry or reschedule a failed post on your own: the team may already have published it by hand.
- A partial post published on some networks: do not repeat it where it already went out.
