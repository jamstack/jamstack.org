---
title: sitecms
homepage: https://sitecms.se/en
opensource: "No"
typeofcms: "API Driven"
supportedgenerators:
  - Next.js
  - Astro
  - Nuxt
  - SvelteKit
description: A hosted headless CMS from Sweden where business owners edit the text, images, news, services and prices on their website themselves, and the developer connects the site with an npm package.
---

sitecms is a Swedish headless CMS where business owners edit the text, images, news, services and prices on their website themselves, and where the developer connects the site with an npm package for Next.js, Astro, Nuxt, SvelteKit or plain JavaScript.

It is a hosted service (SaaS) and cannot be self-hosted. The npm packages are MIT-licensed. The editing panel is in Swedish and English. Support is in Swedish.

## How it works

- The developer declares which texts, images and content types should be editable in a config file. `npx sitecms-next init` (or `sitecms-astro`, `sitecms-nuxt`, `sitecms-sveltekit`, `sitecms-js`) verifies the API key, sets `CMS_API_KEY`, adds a revalidation route and syncs the fields.
- The customer edits the content in the panel. A signed webhook revalidates the site within seconds, without a new deploy. Static sites can use a deploy hook instead.
- Content is read from a REST API with an `x-api-key` header. An OpenAPI 3.1 description is available at https://sitecms.se/openapi.json.

## Included in every plan

- Pages with fields, posts and services, plus custom content types (up to 20 collections, 30 fields and 2,000 entries per collection)
- Drafts and publishing, scheduled publishing and version history
- Up to 10 languages per site with `?locale=` and field-level fallback
- Custom roles with selectable permissions and unlimited editors
- Live preview, quote request forms with attachments, an SEO score and cookie-free visitor statistics

## Pricing

Plans differ only in the number of sites: Solo SEK 149/month (1 site), Studio SEK 499/month (5 sites), Byrå SEK 1,490/month (20 sites). Yearly billing costs ten months. 30 days free, no card. After that, one site with a single member stays free (Hobby). Pricing: https://sitecms.se/en/pricing
