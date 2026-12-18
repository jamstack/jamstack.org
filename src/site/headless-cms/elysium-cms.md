---
title: Elysium CMS
repo: Schneewittchelchen/elysium-cms
homepage: https://elysium-cms.com
opensource: "Yes"
typeofcms: "Visual, API Driven"
supportedgenerators:
  - All
description: Open-source headless CMS for editors who aren't developers – they edit right on your real website, developers get clean JSON. One Node.js process with SQLite, MIT licensed.
images:
  - path: https://raw.githubusercontent.com/Schneewittchelchen/elysium-cms/main/docs/images/visual-editor.png
---

Elysium CMS is a self-hosted headless CMS built for teams whose editors aren't developers. Editors manage pages in a page tree and edit them directly on your real website: they click a headline and type. Developers get every page as plain JSON through a delivery API and build the frontend with whatever framework they like.

![Editing a page directly on the website in Elysium CMS](https://raw.githubusercontent.com/Schneewittchelchen/elysium-cms/main/docs/images/visual-editor.png)

## Key features

- **Visual editing on your own site** – a small script connects any frontend to the editor; no theme, no lock-in.
- **Starter sites** – the installer can create a working site for Nuxt, Next.js, React, Vue or Angular, with visual editing already wired up.
- **Page tree, drafts and versions** – scheduled publishing, releases, redirects, a trash and a version history for every page.
- **Multilingual** – translated pages and addresses with hreflang data; optional AI translations.
- **Forms, media and records** – reusable forms with spam protection, a media library and structured content types.
- **MCP server** – Claude, Cursor or your own agent can read and edit content with one user's permissions.
- **One-click updates** – every release is signed and tested on a copy of your database before it goes live.

## Architecture

One Node.js process with SQLite – no database server to run. Back up a single folder, move it to another server, done. Runs with the installer, with Docker or from a clone of the repository.

## Resources

- [Website](https://elysium-cms.com)
- [Documentation](https://elysium-cms.com/docs/)
- [GitHub](https://github.com/Schneewittchelchen/elysium-cms)
