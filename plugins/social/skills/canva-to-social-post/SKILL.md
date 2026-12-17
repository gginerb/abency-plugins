---
name: canva-to-social-post
description: "Publish a Canva design on social media with Abency: find the design in the agency's Canva account, export it as an image, video or GIF, and schedule it as a post, carousel or reel for a client brand. Use when the user mentions a Canva design or wants to post something made in Canva."
---

# Publish a Canva design

1. Call `canva_list_designs`, with `query` when the user gives part of the title. Show the matches and confirm the right design.
2. Agree on the format: png or jpg for a feed image or carousel page, mp4 for a reel or video, gif when the network accepts it.
3. Call `canva_export_design` with the design and the format. It saves the file in Abency and returns a `media_path`. For a carousel, export each page or design and keep the values in order.
4. Continue with schedule-social-post using those `media_path` values.

## Rules

- Canva is connected once for the whole organization; the brand is chosen when the post is created.
- If Canva is not connected, tell the user to connect it in Abency.
