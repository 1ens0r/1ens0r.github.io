---
layout: post
title: "Hello World: Memo Format & Static Pipeline Reference"
date: 2026-12-22
memo_id: "M-000"
tags: [meta, tooling]
abstract: "Reference memo documenting the frontmatter schema, monospace telemetry blocks, fenced code blocks, figures, and print layout used on 1ens0r.github.io."
proof_of_life: |
  artifact : static HTML + single CSS file (0 JS, 0 webfonts, 0 themes)
  pipeline : _posts/YYYY-MM-DD-slug.md -> jekyll (kramdown) -> /posts/:title/
  status   : template verified
errata:
  - "2026-12-22: Initial reference memo; delete or archive once real technical memos are live."
---

Drop a Markdown file named `YYYY-MM-DD-slug.md` into `_posts/` and Jekyll publishes it under `/posts/slug/` and adds a row to the directory table on the index automatically.

## Benchmark / Telemetry Block (`<pre>`)

Use raw `<pre>` blocks for artifact-first measurements, profiler dumps, or wide ASCII tables. Horizontal overflow scrolls cleanly on narrow viewports without breaking the 680px column:

<pre>
metric              target        budget        notes
-------------------------------------------------------------------------------
javascript          0 B           0 B           hard constraint; no script tags
stylesheets         1 file        &lt;= 70 lines   assets/style.css only
external fonts      0 requests    0 requests    system serif + system monospace
theme dependency    none          none          custom _layouts/default.html
</pre>

## Code Block

Fenced code blocks render in system monospace inside the same bordered `<pre>` frame:

```python
# Minimal frontmatter required for a new memo in _posts/YYYY-MM-DD-slug.md
FRONTMATTER = """---
layout: post
title: "Your Memo Title"
memo_id: "M-001"
tags: [systems, ml]
abstract: "One-sentence summary of the result."
---
"""
```

## Figure Syntax

Wrap diagrams or plots in `<figure>` and `<figcaption>`. Both `<img>` and inline `<svg>` scale responsively (`max-width: 100%; height: auto;`).

<figure>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 84" width="600" height="84" role="img" aria-label="Static build pipeline diagram">
  <rect x="10" y="20" width="165" height="44" fill="#ffffff" stroke="#111111" stroke-width="1.2"/>
  <text x="92" y="46" text-anchor="middle" font-family="monospace" font-size="12" fill="#111111">_posts/*.md</text>
  <line x1="175" y1="42" x2="215" y2="42" stroke="#111111" stroke-width="1.2"/>
  <polygon points="215,38 223,42 215,46" fill="#111111"/>
  <rect x="223" y="20" width="154" height="44" fill="#ffffff" stroke="#111111" stroke-width="1.2"/>
  <text x="300" y="46" text-anchor="middle" font-family="monospace" font-size="12" fill="#111111">jekyll + kramdown</text>
  <line x1="377" y1="42" x2="417" y2="42" stroke="#111111" stroke-width="1.2"/>
  <polygon points="417,38 425,42 417,46" fill="#111111"/>
  <rect x="425" y="20" width="165" height="44" fill="#ffffff" stroke="#111111" stroke-width="1.2"/>
  <text x="507" y="46" text-anchor="middle" font-family="monospace" font-size="12" fill="#111111">/posts/:title/</text>
</svg>
<figcaption>Fig. 1 — Build pipeline from Markdown memo to static HTML on GitHub Pages.</figcaption>
</figure>

<!-- Raster image equivalent:
<figure>
  <img src="/assets/fig-01.png" alt="Training loss curve">
  <figcaption>Fig. 1 — Training loss vs. step.</figcaption>
</figure>
-->

## Optional Frontmatter Keys

`_layouts/post.html` supports `memo_id`, `tags`, `subtitle`, `abstract`, `proof_of_life`, and `errata` (string or YAML list). Omit any key you do not need; `memo_id` defaults to `--` on the index listing.
