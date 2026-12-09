---
name: ads-performance-report
description: Use when the user asks how a brand's paid ads are performing, wants a Google Ads or Meta Ads (Facebook and Instagram ads) report, or asks about ad spend, ROAS, conversions, campaigns or search terms, with Abency.
---

# Ads performance report with Abency

This workflow only reads data.

1. Call `list_brands` and confirm the brand. `connected_platforms` says whether Google Ads and Meta Ads are connected. Only call the tools of a connected platform.
2. Agree on the period. Default to the last 30 days.
3. **Google Ads**, if connected:
   - `ads_compare` for the period against the previous one;
   - `ads_campaigns` for spend and results by campaign;
   - `ads_search_terms` for searches that spend without converting (Search and Shopping campaigns only).
4. **Meta Ads**, if connected:
   - `meta_ads_compare` for the period against the previous one;
   - `meta_ads_campaigns` for spend and results by campaign.
5. Write the report with one section per platform:
   - spend, clicks, CTR, CPC, conversions, conversion value and ROAS, with the change;
   - the campaigns that work and the ones that waste budget;
   - for Google Ads, search terms to add as negative keywords;
   - 3 recommendations in priority order.

## Rules

- Report each platform separately, in its own currency. Never add Google Ads and Meta Ads figures together.
- Meta "conversions" are the events the campaign optimizes for (leads, purchases), not necessarily sales. Messaging conversations are reported apart.
- Call the Abency tools one at a time.
- This report changes nothing. If the user wants to pause a campaign or change a budget, explain the change first and get a clear yes before using any tool that edits the account.
