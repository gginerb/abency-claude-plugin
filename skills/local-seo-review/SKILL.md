---
name: local-seo-review
description: Use when the user asks about a brand's Google Business Profile, local SEO, Google Maps visibility, calls and direction requests, or Google reviews that still need a reply, with Abency.
---

# Local SEO review with Abency

This workflow only reads data.

1. Call `list_brands` and confirm the brand. Check that Google Business Profile is connected for it.
2. Call `gbp_overview` for views on Search and Maps, website clicks, calls and direction requests, with the change against the previous period, plus the searches people use to find the listing.
3. Call `gbp_reviews` with `only_unanswered` set to true to list reviews that still need a reply.
4. If the user asks how the brand ranks on the map for a keyword, call `gbp_geogrid`.
5. Write the review:
   - how people find the business and what they do next (calls, directions, website);
   - the rating and how many reviews still need a reply;
   - a suggested reply for each unanswered review, in the reviewer's language;
   - 2 or 3 actions to improve local visibility.

## Rules

- Call the Abency tools one at a time.
- The tools do not post replies to reviews. Give the user the suggested replies to post themselves in Google.
