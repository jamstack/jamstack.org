---
title: Pagemancer
repo: crashlattice57/pagemancer
homepage: https://pagemancer.com
opensource: "Yes"
typeofcms: "Git-based"
supportedgenerators:
  - Next.js
  - Astro
  - SvelteKit
  - 11ty
description: "Pagemancer is an open source visual editor for websites built with code. People click the words or picture they want to change on the page, and each publish is saved to the site's files as one Git commit."
---

[Pagemancer](https://pagemancer.com) is an open source (MIT) visual editor for websites built with code. It runs at `/pagemancer` on the site's own domain. Click a sentence, link or picture on the page, change it, review the edit and publish.

Your site's files in Git are the only copy of the content. A wording change touches only the characters that were edited, and every publish is one commit under the name of the person who made it.

## What editors can do

- Change text, links, pictures and page names on the page itself
- See every change as before and after, and hold back anything that isn't ready
- Take back a publish from History
- Sign in with an email and password, invited by the site's owner

## What it works with

Pagemancer has been tested on sample sites built with Next.js, Astro, SvelteKit, Vite with React, Vite with Vue, Eleventy and plain HTML. On Eleventy it edits Markdown files and their titles, and not yet the words in templates. Content that comes from a database or another service can't be edited on the page. The [status page](https://pagemancer.com/docs/status/) lists what was tested on each framework and host, and the known limits.

## Try it

You need Git and Node.js 20 or newer, on Linux, macOS or WSL. In your site's folder, run:

```bash
npx https://pagemancer.com/get
```

The editor opens in your browser. Your files stay as they are until you press Publish.

- [Documentation](https://pagemancer.com/docs/)
- [Source code](https://github.com/crashlattice57/pagemancer)
