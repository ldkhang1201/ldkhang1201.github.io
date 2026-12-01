# My Blog

Minimal Jekyll blog for GitHub Pages, styled after [Bear Blog](https://bearblog.dev)'s default theme.

## Write

Add `_posts/YYYY-MM-DD-slug.md`:

```markdown
---
layout: post
title: My post
---
Content here.
```

## Deploy

1. Push to GitHub.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. If the repo is not `<user>.github.io`, set `baseurl: "/<repo-name>"` in `_config.yml`.

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```
