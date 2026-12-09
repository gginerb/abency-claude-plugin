# Abency for Claude

Abency is a platform for marketing agencies. This plugin connects Claude to the
[Abency MCP connector](https://claude.ai/directory/connectors/abency) and adds skills
that walk Claude through the jobs an agency does every week, brand by brand:

- **Publish social posts**: images, carousels, Reels and videos on Instagram,
  Facebook, LinkedIn, TikTok, YouTube and Google Business Profile, scheduled or saved
  as drafts.
- **Social performance report**: reach, engagement and top posts per brand.
- **Monthly SEO report**: Search Console, tracked keywords and quick-win opportunities.
- **Ads performance report**: Google Ads and Meta Ads side by side, each in its own
  currency.
- **Local SEO review**: Google Business Profile views, calls, reviews and map ranking.
- **WordPress SEO update**: rewrite titles, meta descriptions and content. Edits to
  published pages become proposals that a person approves inside WordPress.
- **Google Tag Manager audit**: tags, GA4, pixels and consent checks.
- **Newsletter draft**: a Brevo campaign saved as a draft. Sending stays in the
  Abency dashboard.

## Requirements

An Abency account (free trial available at [abency.com](https://abency.com)). The
first time Claude uses a tool, you sign in to Abency with OAuth and choose the
organization. Each tool works only for the services connected to that brand, and some
need a higher plan.

## What the plugin contains

- `.mcp.json`: the remote Abency MCP server, `https://app.abency.com/mcp`. It is the
  same server as the Abency directory connector, so you see one set of tools.
- `skills/`: the guided workflows listed above.

The plugin runs no code on your computer.

## Privacy and support

- Privacy policy: https://abency.com/en/privacy-policy
- Support: info@abency.com
