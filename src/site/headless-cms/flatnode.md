---
title: Flatnode
homepage: https://flatnode.net
opensource: "No"
typeofcms: "API Driven"
supportedgenerators:
  - All
description: Flatnode is an API-first headless CMS where every block on a page carries its own version, schedule and publication state. Content models are JSON Schema, editor forms are generated from them, and everything is delivered over a REST API addressed by UUID.
images:
  - path: /img/cms/flatnode-compose.jpg
    alt: A page in the Flatnode editor, each block showing its own promoted and live badges
  - path: /img/cms/flatnode-schema.jpg
    alt: One component's schema as a list of typed fields, next to its version history
  - path: /img/cms/flatnode-library.jpg
    alt: A block field bound to a library, with its own filter, sort, limit and returned fields
  - path: /img/cms/flatnode-translate.jpg
    alt: The same page in German, with untranslated blocks offering to start a translation
---

## Publish a block, not a page

Most systems publish a page. In [Flatnode](https://flatnode.net) a page is a container, and
every block inside it carries its own version, schedule and publication state — so you can fix
one paragraph and promote only that paragraph, or schedule a single teaser to appear on Friday
while the rest of the page stays as it is.

Content types are plain JSON Schema. Declare the fields and their constraints and the editor
form is generated from the schema; the same document validates every write through the API, so
there is no second definition of what a valid block is.

## Why Flatnode?

- **Per-block workflow.** draft → submit → approve → promote, on each block rather than on the
  page. The review gate is optional, a block can be withdrawn or rolled back on its own, and no
  version is ever destroyed.
- **Schemas are versioned.** Existing content stays on whatever schema version it was created
  under, even after a newer one is published. A schema change never retroactively rewrites live
  content.
- **Pages are composed from slots.** A `Page` declares a slot; hero, text and teaser are
  separate components mounted into it. Components `$ref` one another and slots nest, so the
  page never has to know what a hero is.
- **Libraries answer questions.** A library is a filterable collection of entries sharing one
  schema — events, products, press releases. The fields you declare filterable are indexed, and
  a field on a block carries its own filter, sort, limit and returned fields, authored per
  placement.
- **Translations are versions, not a second tree.** A translation is another version of a block
  with a language on it, with its own draft and publication state. Ask a page for German and
  each block answers in German where a German version exists, saying which language it actually
  resolved to — so a fallback is never mistaken for a translation.
- **Assets with variants.** Uploads are typed by their contents rather than their filename, a
  field references a file *and* the variant it wants, and `/render?w=800&format=webp` is
  computed once per distinct size and served with a one-year immutable cache header.
- **Project-wide search.** Documents, blocks, schemas, assets and libraries all come back from
  a single query, grouped by type, over the same API the editor uses.

## Delivery

Plain REST, JSON in the shape you modelled it, and one identifier scheme throughout: every
block carries a `_uuid` — the stable address you read, update and publish it by — and a
`_component` naming the schema it was built from, in URLs and request bodies alike.

```bash
# Write
curl -X POST "$API/content" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{ "DocumentId":  "1f1daf90-f21e-…",
        "ComponentId": "1f1daf91-5d0f-…",
        "position":    "first",
        "data":        "Hello, World!" }'

# Promote, then read
curl -X POST "$API/content/{uuid}/promote" -H "Authorization: Bearer $TOKEN"
curl "$API/document/{uuid}" -H "Authorization: Bearer $TOKEN"
```

New content is a draft: until something promotes it the document comes back with no body.

Tokens carry scoped abilities (`file.read`, `content.publish`, or a bare verb across every
resource), so a read-only delivery token cannot write anything. Webhooks are signed, carry
identifiers rather than content, are retried on failure and switch off automatically if an
endpoint stays broken. `?locale=de` on the same URL asks for a language with the read.

## Good to know

Flatnode is pre-1.0 and runs real sites, and the docs keep an honest list of what it does not
do yet. Two things worth knowing before you start:

- **Every route needs a bearer token, downloads included** — that is what keeps an unpublished
  asset unpublished. For public images you either put a CDN in front of the API with a fixed
  read-only header (Cloudflare, Bunny and CloudFront all support this natively) or pull the
  assets at build time.
- **A subset of JSON Schema.** `anyOf`, `if/then/else`, `patternProperties` and `const` on a
  property work; `allOf`, `oneOf` and `not` are refused outright. Wider coverage is the next
  piece of schema work.

## Get started

Create a free account at [flatnode.net](https://flatnode.net) — one project, 25 content
schemas, one editor and 15,000 API requests a month, with requests the editor makes on your
behalf not counting against the quota.

- [Documentation](https://docs.flatnode.net), opening with a five-step quick start in curl
- [OpenAPI 3.1 specification](https://docs.flatnode.net/openapi.yaml) — every path, body,
  response and error, with the token abilities each operation needs
- [Astro starter](https://github.com/flatnode/astro-starter) — a worked consumer, with loaders
  and blocks resolved by handle
- [llms.txt](https://docs.flatnode.net/llms.txt) for agents driving the API
