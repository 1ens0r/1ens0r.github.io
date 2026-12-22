---
layout: default
title: colophon
permalink: /colophon/
---
# colophon

## stack

- Static site generator: Jekyll via GitHub Pages (`kramdown` + `jekyll-feed`).
- Styling: one hand-written stylesheet (`assets/style.css`, ~65 lines), no Jekyll theme, no CSS preprocessor or framework.
- Typography: system serif (`Georgia`) for prose and system monospace for code, tables, navigation, and metadata.
- Palette: `#ffffff` background, `#111111` ink, default browser hyperlink blue (`#0000ee`) and visited purple (`#551a8b`). Light mode only.

## minimal-js note

Posts, notes, and this colophon ship zero JavaScript. The only script on the site is a ~6-line inline IST clock on the index page (which falls back statically to `UTC+05:30` without JS). There are no client-side frameworks, no syntax highlighter scripts, no analytics, no cookies, and no external webfont downloads. Every page works in text browsers (`lynx`, `w3m`), RSS readers, and `Ctrl+P` PDF prints.

## philosophy

Styled after 1990s Unix, Bell Labs, and CERN technical memoranda rather than a portfolio site. Posts are written as an internal engineering logbook: lead with the artifact, measurement, or code, then document what worked, what broke, and any errata discovered later.
