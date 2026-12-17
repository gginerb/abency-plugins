---
name: ad-copy-writer
description: "Write Google Ads responsive search ads (15 headlines up to 30 characters, 4 descriptions up to 90) and Meta Ads copy for Facebook and Instagram (primary text, headline, call to action) in the brand's voice. Use when the user asks for ad copy, new headlines, ad variations, RSA ideas or Facebook ad text for a client brand."
---

# Ad copy writer

1. Call `list_brands`, then `get_brand` for the brand's sector, tone, audience and competitors.
2. For existing Google ads, read `ads_ads` for the last 30 days: keep what the best ads say, and avoid repeating headlines that already run. For Meta, read `meta_ads_structure` for the campaign the copy is for.
3. Ask, if it is not clear: the product or offer, the audience, the landing page, the language, and any words the client never uses.

## Google Ads responsive search ad

- 15 headlines of up to 30 characters, each one able to stand alone, in any order. Cover: the main keyword (3 to 4), benefits (3 to 4), proof or numbers (2), the offer or price (2), a call to action (2), the brand (1).
- 4 descriptions of up to 90 characters: benefit plus proof, offer plus call to action, objection handled, brand promise.
- Count characters for every line and show the count. Rewrite any line over the limit.
- No exclamation mark in headlines, no repeated headlines, no all capitals.

## Meta Ads

- Primary text: a first line that works alone before "see more", then two or three short lines, then the call to action. Write a short version and a longer one.
- Headline: up to 40 characters. Description: up to 30.
- Call to action from Meta's list (Learn more, Sign up, Shop now, Contact us, Get quote, Book now).
- Give three angles: problem and solution, proof, offer.

## Rules

- Write in the brand's language and tone; never invent prices, discounts, ratings or claims the user did not give.
- Respect advertising policies: no personal attributes ("Are you diabetic?"), no unrealistic promises.
- The copy is a draft. To use it in a new campaign, continue with google-search-campaign or meta-campaign.
