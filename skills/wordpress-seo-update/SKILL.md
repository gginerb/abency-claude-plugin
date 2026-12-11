---
name: wordpress-seo-update
description: Use when the user wants to improve or edit a brand's WordPress website content, rewrite SEO titles or meta descriptions, or draft a new blog post or page, with Abency.
---

# WordPress SEO update with Abency

Abency never changes a published page directly. Edits to published content become proposals that a person approves inside WordPress.

1. Call `list_brands` and confirm the brand. The brand's WordPress site must be linked with the Abency Connector plugin.
2. Find the content:
   - `wp_list_post_types` shows the content types the site exposes;
   - `wp_list_posts` or `wp_list_pages` find the item;
   - `wp_get_post` and `wp_get_seo_meta` read its content and its current SEO title, meta description and focus keyword.
3. If the user wants SEO data first, read the page's queries with `gsc_top_queries` for that brand.
4. Propose the changes in the conversation: the current text next to the new text, and why. Keep the brand's tone (`get_brand`).
5. When the user agrees, apply them:
   - only SEO fields: `wp_update_seo_meta`;
   - content, with or without SEO fields: `wp_update_post`;
   - a new article or page: `wp_create_draft`. It is always created as a draft.
6. Tell the user what happened. On published content the result is `proposal_created`: someone has to review and approve it in WordPress, under the Abency menu, before it goes live.

## Rules

- Call the Abency tools one at a time.
- Do not change the slug or address of published content. It breaks links and rankings.
