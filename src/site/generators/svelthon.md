---
title: Svelthon
repo: svelthon/svelthon
homepage: https://github.com/svelthon/svelthon
language:
  - Python
license:
  - MIT
templates:
  - Svelte
description: Svelte 5 and SvelteKit in Python — build static sites (SSG) or full-stack web apps with fine-grained client-side reactivity.
---

Svelthon lets you write Svelte 5 components (`<script lang="py">`) and SvelteKit routes in Python, compiled at build time so the browser has nothing left to compile on page load.

Use it as a modern Python **Static Site Generator (SSG)** with SvelteKit prerendering and `@sveltejs/adapter-static` to deploy rich, interactive static sites to GitHub Pages, GitLab Pages, or any CDN — or as a **full-stack** SSR framework with Vite HMR, Python server routes, and remote functions.

### Features

- **Python syntax, Svelte 5 reactivity**: `count = 0` for state, `double => count * 2` for derived values, `count := count + 1` for updates, and standard Python type annotations for props.
- **Static Site Generation (SSG) & Full-Stack SSR**: full SvelteKit integration (`prerender`, static builds, SSR, server loads, remote functions, and hooks in Python).
- **Rich client-side interactivity without JavaScript**: fine-grained reactive DOM updates in the browser, ideal for data-heavy static sites (search, filters, tables, visualizations) hosted without a Python server.
- **Build-time compilation**: Python is compiled ahead of time via Vite with source-mapped diagnostics and HMR.
