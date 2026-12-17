---
name: local-seo-review
description: "Local SEO review of a client's Google Business Profile: Google Search and Maps views, calls, direction requests and website clicks, reviews and unanswered reviews with suggested replies, search terms, and the local map ranking geo-grid. Use when the user asks about local SEO, Google Maps visibility, a Google Business Profile, or Google reviews."
---

# Local SEO review

1. Call `list_brands` and confirm the brand has `google_business_profile` connected.
2. Call `gbp_overview` with `days` 30: views on Search and Maps, calls, direction requests and website clicks with their change, reviews (total, average, unanswered) and the search terms people use.
3. Call `gbp_reviews` with `only_unanswered` true.
4. Call `gbp_geogrid` for the latest map ranking per keyword: average position and share of points in the top 3, against the previous scan. It needs the Growth or Pro plan.
5. Write the review:
   - the actions that matter to a local business (calls, directions, website clicks) and their trend;
   - reviews: average, new ones, and the unanswered ones;
   - where the business ranks on the map and where it is weak;
   - three actions, for example reply to reviews, post updates, complete the profile, add photos.
6. **Draft replies** to the unanswered reviews in the business's language and tone: thank, address the point, invite back. Abency does not post review replies: the user pastes them in Google Business Profile.
7. Offer to post a profile update with the Abency Social plugin's google-business-profile-post skill.

## Rules

- The geo-grid is an estimate from Google Places, not what each user sees.
- Never write a reply that admits fault or offers compensation without the user's approval.
