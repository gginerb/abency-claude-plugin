---
name: gtm-audit
description: Use when the user wants to audit or check a brand's Google Tag Manager container, tracking setup, GA4 tags, ad pixels or consent mode, with Abency.
---

# Google Tag Manager audit with Abency

This workflow only reads data.

1. Call `list_brands` and confirm the brand.
2. Call `gtm_list_containers` and find the brand's container.
3. Call `gtm_container_overview` for the published version and the number of tags, triggers and variables.
4. Call `gtm_audit` for the health checks: GA4, conversion pixels, paused tags, Consent Mode and server-side tagging.
5. Write the audit:
   - **Overall status:** OK, warnings or problems.
   - **What works:** GA4, pixels and other key tags.
   - **Warnings and problems:** for each one, what it is, why it matters and how to fix it.
   - **Recommendations:** in priority order, starting with what affects measurement and privacy most.

## Rules

- Call the Abency tools one at a time.
- Explain the findings as actions. Do not paste raw JSON.
- The audit is read-only. Changes are made by the user in Google Tag Manager.
