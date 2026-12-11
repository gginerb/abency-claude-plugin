---
name: publish-social-post
description: Use when the user wants to publish, schedule or draft a social media post (single image, carousel, Reel, video or text) for one of their brands on its connected social networks with Abency.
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
   - the date and time, as `scheduled_at` in ISO 8601 with the time zone offset. Without `scheduled_at` the post is only a draft and is never published.
5. **Add the media.** Call the Abency media tool once for all the images and videos, and do what it returns. Keep each `media_path` it gives back. If that is not possible here, ask the user to add the images in the Abency post editor instead.
6. **Show a summary and get a yes.** Publishing is public. Before you create the post, show the brand, accounts, caption, media and time, and wait for the user to confirm.
7. **Create the post.** Call `create_post` with `connection_ids`, the caption, `scheduled_at` and the media:
   - one image or video: `media_path` is the value you got back;
   - a carousel: `media_type` is `carousel` and `media_path` is a JSON array of the `media_path` values in order (2 to 10 images).
   Text-only posts work only on some networks. If `create_post` refuses a post without media, tell the user and ask for an image.
8. **Confirm.** Call `get_post_status` and tell the user the result. If the brand requires client approval, explain that the post waits for the client in their portal and is not published until they approve it.

## Rules

- Call the Abency tools one at a time.
- If a failed post needs to go out again, tell the user and let them reschedule it. Do not retry it on your own: they may already have published it by hand.
