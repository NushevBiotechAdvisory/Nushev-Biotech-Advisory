# nushevbiotech.com

Website of Nushev Biotech EOOD, served by GitHub Pages from this repository (custom domain in `CNAME`).

## What is where

- `index.html` – the homepage (a standalone page with its own styles and scripts)
- `_layouts/default.html` – shared design for the blog, privacy and legal pages
- `_layouts/post.html` – template for a single article
- `_posts/` – articles, one Markdown file each, named `YYYY-MM-DD-short-title.md`
- `blog/index.html` – the article list
- `privacy.html`, `legal.html`, `404.html` – privacy notice, legal notice, page-not-found
- `fonts/` – self-hosted Inter font files
- `og-image.jpg` – the preview image shown when the site is shared on LinkedIn and elsewhere

## Adding an article

Create `_posts/YYYY-MM-DD-short-title.md` starting with:

```
---
layout: post
title: "Article title"
date: YYYY-MM-DD
description: "One or two sentences shown in search results and link previews."
---
```

Write the article below in Markdown and commit. The blog list, RSS feed and sitemap update automatically.

## Updating a file

Use **Add file → Upload files** and drop in the new version with the same name: GitHub replaces it in a single commit. There is no need to delete the old file first; deleting it in a separate commit takes that page offline until the new upload arrives.
