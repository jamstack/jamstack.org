---
title: Kardalum
homepage: https://kardalum.com
opensource: "No"
typeofcms: "API Driven"
supportedgenerators:
  - All
description: A free, self-hosted CMS built on Node.js and React. Use it headless through its REST API, or let it render the pages itself. Every save is a new version, so content is never overwritten.
images:
  - path: /img/cms/kardalum-editor.png
    alt: A blog home page open in the Kardalum editor, with the Desktop and Mobile switch, Save draft and Publish
  - path: /img/cms/kardalum-content.png
    alt: The content tree of a Kardalum site, with its pages, the scheduled list and the trash
---

[Kardalum](https://kardalum.com) is a free CMS you host yourself. Its packages are on npm under the Apache-2.0 licence. You can run it headless and read your content from any front end over a REST API, or have it render your pages from templates, or both on the same site.

## Headless

Content is delivered as JSON over a REST API, described by an OpenAPI reference. API keys have their own permissions, so a build step or a front end only gets the access it needs. The docs walk through [building a headless front end](https://kardalum.com/docs/v1/headless/build-a-headless-frontend/).

## Content that keeps its history

A save never overwrites a page. Each save adds a new version, and rolling back picks an earlier one as current. Page trees are stored with a materialized path and read page by page, so large sites stay fast.

## Databases and hosting

Kardalum runs on PostgreSQL, MySQL or SQLite. It installs on a VPS, in Docker, or on shared hosting with cPanel and Passenger or Windows IIS.

## Languages

Sites can have several languages, including right-to-left ones such as Arabic and Hebrew. The admin itself is available in English, German and Arabic.

## Plugins

Plugins add features without changing the core, such as forms and SEO. They are typed, installed from the [marketplace](https://kardalum.com/marketplace) and store their data through an API that works on all three databases.

## AI apps

Each site has its own MCP address, so an AI app can build document types, templates and pages on it, within the permissions the site owner gives.

## Get started

```
npm create kardalum@latest my-site
```

[Website](https://kardalum.com) | [Documentation](https://kardalum.com/docs/) | [Installation](https://kardalum.com/docs/v1/manual/installation/) | [Marketplace](https://kardalum.com/marketplace) | [Blog](https://blog.kardalum.com)
