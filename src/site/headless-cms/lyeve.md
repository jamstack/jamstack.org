---
title: LyEve
repo: lyeve-labs/lyeve-core
homepage: https://lyeve.com
twitter: LyEve_Labs
opensource: "No"
typeofcms: "API Driven"
supportedgenerators:
  - All
description: Self-hosted headless CMS in Go with a REST API, on PostgreSQL, MySQL or SQL Server. The engine and LyEve Console code is MIT, and the plugins, license verification and visual editors are commercial.
images:
  - path: /img/cms/lyeve.png
---

## LyEve

LyEve is a self-hosted headless CMS written in Go. You define content types in LyEve Console, editors write, review and publish entries there, and your site reads them over a REST API. It runs on PostgreSQL, MySQL or SQL Server.

Any static site generator or frontend framework can read from it, at build time or at request time. Client libraries for TypeScript, React, Vue and Svelte are on npm.

## Try it

The [quick start](https://lyeve.com/docs/getting-started/quickstart/) starts the engine and a PostgreSQL database on Docker, then writes and reads a first entry in about ten minutes.

## License and pricing

The engine and LyEve Console code is MIT licensed. These parts of the official images are commercial: the license verification in the engine image, every plugin under the [Plugin EULA](https://lyeve.com/legal/eula), the free ones included, and the visual flow and schema editors in the LyEve Console image. Any other LyEve code in the images whose source is not public is under the Plugin EULA too. [Source code](https://lyeve.com/docs/trust/source-code/) shows what is open and what is not. The free tier needs no account and no license key. Paid plans and capabilities, listed on the [pricing page](https://lyeve.com/pricing), add features such as the audit log, GraphQL and full-text search.

## Resources

- [Documentation](https://lyeve.com/docs/)
- [Engine on GitHub](https://github.com/lyeve-labs/lyeve-core)
- [LyEve Console on GitHub](https://github.com/lyeve-labs/lyeve-console)
- [Client libraries](https://lyeve.com/docs/sdk/)
- [Pricing](https://lyeve.com/pricing)
