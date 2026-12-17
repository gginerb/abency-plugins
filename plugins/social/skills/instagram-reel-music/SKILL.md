---
name: instagram-reel-music
description: "Add trending or licensed music to an Instagram reel before it is published with Abency, searching Meta's music catalogue by song or artist and setting the volume of the music and the video. Use when the user wants music, a song or trending audio on an Instagram reel."
---

# Music on an Instagram reel

1. The reel must exist and not be published yet: create it with schedule-social-post using `post_type` reel and a video, or find it with `list_posts`.
2. Call `instagram_reel_audio_search` without a query for trending music, or with a song or artist name. Only music that Meta lets other apps use comes back. It works only when the brand's Instagram is connected through Facebook.
3. Show the options with title, artist and the preview Abency returns for each, so the user can listen outside the chat. The music cannot be played inside the chat.
4. After the user picks one, call `instagram_reel_audio_set` with the post and the `audio_id`. Set `audio_volume` and `video_volume` from 1 to 100 when the user wants the voice or the music louder; both default to 100.
5. To remove the music, call `instagram_reel_audio_set` with an empty `audio_id`.

## Rules

- Instagram cannot preview the reel with the music: say so before the user confirms.
- Search results expire after about a day: search again if the user comes back later.
