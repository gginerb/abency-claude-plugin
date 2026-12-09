---
name: social-performance-report
description: Use when the user asks how a brand is doing on social media, wants a social media report, or asks for reach, engagement, follower growth or best-performing posts over a period, with Abency.
---

# Social performance report with Abency

This workflow only reads data.

1. Call `list_brands`. If the user did not name a brand, ask whether they want one brand or every brand in the organization.
2. Agree on the period. Default to the last 30 days.
3. For each brand, call `social_metrics_summary` with `brand_id` and the number of `days`. It returns totals, the change against the previous period, a breakdown by platform and content type, and ready-made insights.
4. Call `social_post_metrics` with `order_by` set to `engagement` (or the metric the user cares about) to find the top posts.
5. Write the report:
   - **Headline:** reach, engagement and their change against the previous period.
   - **By platform:** what grew and what dropped.
   - **Top 3 posts:** with links, and why they likely worked (format, topic, timing).
   - **Next steps:** 2 or 3 concrete recommendations for the next period.

## Rules

- Call the Abency tools one at a time, brand after brand.
- The data comes from a nightly sync. Say so if the user asks about today.
- Report only numbers the tools return. If a platform has no data, say it is not connected or has no posts.
