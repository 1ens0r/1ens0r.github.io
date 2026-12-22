---
layout: default
title: colophon
permalink: /colophon/
---
# colophon

## stack

- Static site generator: Jekyll via GitHub Pages (`kramdown` + `jekyll-feed`).
- Styling: one hand-written stylesheet (`assets/style.css`), no Jekyll theme, no CSS preprocessor or framework.
- Typography: system monospace across the entire site (prose, headings, code, tables, navigation, and metadata).
- Palette: light (`#ffffff` background, `#111111` ink, `#0000ee` / `#551a8b` links) and dark (`#111111` background, `#e8e8e8` ink, `#7aa2ff` / `#c299ff` links), toggled via `[t]` with `localStorage` persistence and `prefers-color-scheme` support.

## minimal-js note

The only JavaScript on the site is tiny inline snippets for single-key navigation shortcuts (`h`, `p`, `b`, `n`, `c`, `t`), a dark mode toggle, and a live IST clock on the index page (which falls back statically to `UTC+05:30` without JS). There are no frameworks, no external scripts, no analytics, no cookies, and no webfont downloads. Every page works without JS in text browsers (`lynx`, `w3m`), RSS readers, and `Ctrl+P` PDF prints.

## philosophy

Styled after 1990s Unix, Bell Labs, and CERN technical memoranda rather than a portfolio site. Posts are written as an internal engineering logbook: lead with the artifact, measurement, or code, then document what worked, what broke, and any errata discovered later.
