---
name: publish-social-post
description: Use when the user wants to publish, schedule or draft a social media post (single image, carousel, Reel, video or text) for one of their brands on Instagram, Facebook, LinkedIn, TikTok, YouTube or Google Business Profile with Abency.
---

# Publish a social post with Abency

Follow these steps to create a post in a brand's Abency publishing calendar.

1. **Pick the brand.** Call `list_brands`. If the user has not named the brand, ask which one. Pass its `brand_id` to every later Abency call.
2. **Learn the brand.** Call `get_brand` to read the brand's sector, tone and whether `requires_client_approval` is true.
3. **Pick the accounts.** Call `get_connections` and note the `connection_id` of each account the post goes to. If the account the user wants is not connected, say so and stop.
4. **Agree on the content.** Confirm with the user:
   - the caption, adapted to each network if they ask for it;
   - the images or videos, in order;
   - the post type when it matters (feed post, Reel, story);
   - the date and time, as `scheduled_at` in ISO 8601 with a time zone, for example `2026-05-10T10:00:00+02:00`. Without `scheduled_at` the post is only a draft and is never published.
5. **Upload the media.** Call `get_media_upload_url` once, with the array of all file names. Send each file to the one-time upload link that the tool returns for it, as a multipart form upload with the file in a field named `file`, and keep each returned `media_path`. Never send images as base64 inside a tool call. If you cannot upload files from this environment, ask the user to add the images in the Abency composer instead.
6. **Show a summary and get a yes.** Publishing is public. Before you create the post, show the brand, accounts, caption, media and time, and wait for the user to confirm.
7. **Create the post.** Call `create_post` with `connection_ids`, the caption, `scheduled_at` and the media:
   - one image or video: `media_path` is that path;
   - a carousel: `media_type` is `carousel` and `media_path` is a JSON array of paths in order (2 to 10 images).
   Instagram, TikTok and YouTube need media. Only Facebook and LinkedIn accept text-only posts.
8. **Confirm.** Call `get_post_status` and tell the user the result. If the brand requires client approval, explain that the post waits for the client in their portal and is not published until they approve it.

## Rules

- Call the Abency tools one at a time.
- If a failed post needs to go out again, tell the user and let them reschedule it. Do not retry it on your own: they may already have published it by hand.
