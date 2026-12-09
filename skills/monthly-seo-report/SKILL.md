---
name: monthly-seo-report
description: Use when the user asks for an SEO report, how a brand ranks on Google, keyword position changes, Search Console performance or SEO opportunities for a brand, with Abency.
---

# Monthly SEO report with Abency

This workflow only reads data.

1. Call `list_brands` and confirm the brand. Check that Search Console is connected for it.
2. Agree on the period. Default to the last full month. Search Console data is complete only up to about three days ago.
3. Call `gsc_search_analytics` for clicks, impressions, CTR and average position over the period.
4. Call `gsc_top_queries` for the queries with the most clicks and impressions.
5. Call `keywords_tracked_list` and then `keywords_snapshots` to see how the tracked keywords moved.
6. Call `keywords_gsc_opportunities` for keywords in positions 5 to 20 that could reach the top results with some work.
7. Write the report:
   - **Summary:** two or three sentences on the trend.
   - **Search Console:** clicks, impressions, CTR and position, with the change.
   - **Movements:** keywords that went up and down, old position → new position.
   - **Opportunities:** each keyword with the page to improve and a concrete action (content, internal links, search intent).
   - **Next steps:** in priority order.

## Rules

- Call the Abency tools one at a time.
- Use the numbers the tools return and do not invent data. If a tool returns nothing, say so.
- Keyword research tools (`keywords_search`, `keywords_suggestions`, `keywords_search_volume`) use the agency's quota. Call them only if the user asks for new keyword ideas.
