---
name: google-business-profile-post
description: "Post an update, offer or news to a client's Google Business Profile listing with Abency, with up to one image and a call to action button, scheduled from the same calendar as social media. Use when the user wants to post on Google Business Profile, Google Maps or the Google listing of a business."
---

# Google Business Profile update

1. Call `list_brands`, then `get_connections`. The Google Business Profile listing appears as a connection whose `id` starts with gbp.
2. Agree on the content:
   - text up to 1,500 characters, **without phone numbers** (Google rejects them);
   - at most one image; no video;
   - the button with `gbp_button`: learn more by default, which opens the listing's website, or NONE for no button.
3. For the image, call the Abency media tool and do what it returns; keep the `media_path`.
4. Show the summary, get a clear yes, then call `create_post` with the listing's `id` in `connection_ids`, the text, the image and `scheduled_at`.
5. Call `get_post_status` and report the result.

## Rules

- The same post can go to social accounts too, but Google takes only its text and first image.
- Keep the text local and useful: an offer, an event, news or a seasonal message.
