# Writing a blog post

Create a Markdown file in `_posts/` using the filename format:

```
YYYY-MM-DD-short-title.md
```

Example:

```markdown
---
layout: post
title: "Understanding Causal Abstractions"
date: 2026-12-10
description: "Notes on causal abstractions and mechanistic interpretability."
tags: [AI, interpretability]
categories: [research]
---

Write the post in Markdown here.
```

Push the file to the `master` branch. GitHub Actions will automatically build the site and deploy it to `gh-pages`.

The public URL for a post follows:

```
https://hainn2803.github.io/blog/YYYY/short-title/
```
