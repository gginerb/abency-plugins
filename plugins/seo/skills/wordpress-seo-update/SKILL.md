---
name: wordpress-seo-update
description: "Improve a client's WordPress SEO with Abency: rewrite SEO titles and meta descriptions with Yoast or Rank Math, improve page content, or create a new blog post or page as a draft. Changes to published pages become proposals approved inside WordPress. Use when the user wants to edit a WordPress page, update meta descriptions, or write a blog post for SEO."
---

# WordPress SEO update

1. Call `list_brands` and confirm WordPress is connected.
2. **Find the content.** `wp_list_posts` or `wp_list_pages` with a search, or `wp_list_post_types` for custom types. Then `wp_get_post` for the content and `wp_get_seo_meta` for the SEO title, meta description, focus keyword and the SEO plugin used.
3. **Base the change on data**: `gsc_search_analytics` with dimensions query and page for the page's real queries, CTR and position.
4. **Write the change**:
   - SEO title up to about 60 characters, the main query near the start;
   - meta description up to about 155 characters, with a reason to click;
   - content: answer the main query early, clear headings, internal cross-references.
5. Show the before and after and get a clear yes.
6. **Apply**: `wp_update_seo_meta` for title and description only; `wp_update_post` for content. A draft is edited in place. A published page is not touched: a change proposal is created and someone approves it inside WordPress.
7. **New content**: `wp_create_draft` with title, content and SEO fields, and categories from `wp_list_terms`. It is always a draft; a person publishes it.

## Rules

- Tell the user when a change became a proposal waiting for approval in WordPress.
- Keep the brand's tone; never invent facts, prices or reviews.
