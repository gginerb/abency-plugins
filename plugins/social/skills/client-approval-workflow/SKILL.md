---
name: client-approval-workflow
description: "Client approval of social media posts with Abency: send scheduled posts to the client's portal, check which are pending, approved, expired or have requested changes, read the client's comments and fix the posts. Use when the user asks what the client approved, whether a client asked for changes, or to resend posts for approval."
---

# Client approval workflow

Brands with `requires_client_approval` true in `get_brand` send every scheduled post to the client's Abency portal. The post is published only after the client approves it; if the time arrives without an answer, it goes back to draft.

1. Call `list_brands` and `get_brand` to confirm the brand uses client approval.
2. **See where things stand.** Call `list_posts` with `approval_status` set to pending, then changes_requested, then expired. Summarize: how many posts wait, which the client asked to change, which expired.
3. **Read the requests.** For each post with changes requested, call `get_post_status` and read the client's comment.
4. **Fix.** Draft the change the client asked for and show the before and after to the user. After their yes, call `update_post` with the new caption or media. Changing the text or media sends the post back to the client; changing only the date of an approved post does not.
5. **Expired posts** went back to draft. Ask the user for a new date and update them with `update_post`; they go to the client again.
6. Report what was resent and what still waits for the client.

## Rules

- You cannot approve a post on the client's behalf. Only the client approves, in their portal.
- Never change a post the client already approved without telling the user that it will need approval again.
- Call the Abency tools one at a time.
