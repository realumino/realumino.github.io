# Lumino’s Corner

Personal Jekyll site published by GitHub Pages at <https://realumino.github.io>.

This file is repository documentation. It is listed in `_config.yml` under `exclude`, so it is not published.

## Publishing a post

Create a file at `_posts/YYYY-MM-DD-slug.md`. The slug in the filename, not the front matter `title`, becomes the URL segment. Lowercase ASCII with hyphens is the safe choice.

Minimal English post:

```markdown
---
title: "Post title"
date: 2026-12-05 21:30:00 +0800
tags: [Tooling]
---

First paragraph. This becomes the default excerpt.
```

Chinese or Japanese post: add `lang`.

```markdown
---
title: "文章标题"
date: 2026-12-05 21:30:00 +0800
tags: [随笔]
lang: zh-CN
---
```

Do not add an H1 in the body. `_layouts/post.html` renders `page.title` as the article heading.

## Front matter reference

| Key | Required | Meaning |
| --- | --- | --- |
| `layout` | No | Defaults to `post` for articles. Only set it to override the layout. |
| `title` | Yes | Article title. Quote it if it contains `:`, `#` or other YAML punctuation. |
| `date` | Yes | Publish instant, as `YYYY-MM-DD HH:MM:SS ±HHMM`. Always include seconds and a numeric offset. |
| `tags` | No | YAML array, for example `[Tooling, AI Agent]`. Used by the index and `/tags/` page. |
| `lang` | No | BCP 47 language tag. Defaults to `en-US`. Use `zh-CN` or `ja-JP` for those languages. |
| `slug` | No | Overrides the URL segment taken from the filename. |
| `description` | No | Summary used by feed and SEO metadata. Takes priority over the excerpt. |
| `image` | No | Social card image. Use a root path such as `/images/cover.png`. |
| `author` | No | Per-post author. Defaults to the site author `Lumino`. |
| `last_modified_at` | No | Same format as `date`. Used by feed and JSON-LD. |
| `sitemap` | No | `false` excludes the post from `sitemap.xml`. |
| `published` | No | `false` hides the post. |
| `feed.excerpt_only` | No | Per-post excerpt setting. Liquid treats `false` as unset here, so this can only opt into excerpt-only mode while the site value is `false`; it cannot re-enable full content when the site value is `true`. |

Do not use a `locale` key. `lang` is the single language field; `jekyll-seo-tag` derives `og:locale` from it by replacing `-` with `_`.

## Dates and time zones

The site builds with `timezone: UTC`. Jekyll converts each `date` to UTC, and every rendered date, URL year/month, feed timestamp, sitemap `lastmod` and sort order uses that UTC instant.

Write the local wall-clock time and the real offset:

```yaml
date: 2026-12-05 21:30:00 +0800
```

The displayed date can differ from the written date near midnight:

| Written date | UTC instant | Displayed date |
| --- | --- | --- |
| `2026-12-05 21:30:00 +0800` | 2026-12-05 13:30 | 2026-12-05 |
| `2026-12-05 02:30:00 +0800` | 2026-12-04 18:30 | 2026-12-04 |
| `2026-12-01 00:30:00 +0800` | 2026-11-30 16:30 | 2026-11-30 |
| `2026-12-05 00:00:00 +0000` | 2026-12-05 00:00 | 2026-12-05 |

For `+0800`, local times before 08:00 fall on the previous UTC date. For `+0900`, local times before 09:00 do. If the displayed date must be exact, either choose a time after the boundary or write the instant in UTC with `+0000`.

The filename date is only used for Jekyll's `_posts` recognition and for human readability. Keep it equal to the date written in front matter; it does not override `date` and does not appear in the URL.

GitHub Pages builds future-dated posts by default. To hide them, add `future: false` to `_config.yml`.

## Language output

| `lang` | `<html lang>` | feed `xml:lang` | `og:locale` |
| --- | --- | --- | --- |
| omitted, default `en-US` | `en-US` | `en-US` | `en_US` |
| `zh-CN` | `zh-CN` | `zh-CN` | `zh_CN` |
| `ja-JP` | `ja-JP` | `ja-JP` | `ja_JP` |

Use hyphenated BCP 47 values, not underscores. The SEO plugin converts hyphens to underscores for Open Graph.

## Content conventions

- Tags are collected automatically on `/tags/`.
- The first paragraph is the default excerpt. `description` overrides it for both feed and SEO.
- Store images under `images/` and reference them as `/images/name.png`. Relative paths break because post URLs are two levels deep.
- The site icon is `images/icon.png`; it is referenced by the favicon and `apple-touch-icon` links in `_layouts/default.html` and by `feed.icon` in `_config.yml`.
- `published: false` stages a post without deleting it.

## Maintaining _config.yml

Current invariants:

```yml
url: https://realumino.github.io
baseurl: ""
lang: en-US
timezone: UTC
permalink: /:year/:month/:title/

plugins:
  - jekyll-feed
  - jekyll-sitemap
  - jekyll-seo-tag
```

- `url` must match the deployed origin. Canonical links, feed item links and sitemap entries depend on it. There is no CNAME, so the origin is `https://realumino.github.io`.
- `timezone` must stay `UTC` for reproducible dates between local builds and Pages.
- `lang` is the site-wide default and the feed root language. Do not add `locale`; it overrides per-post language for `og:locale`.
- `permalink` uses the filename slug. Do not add `:day` unless existing URLs should change.
- `defaults` sets `layout: post` and `lang: en-US` for posts, and `lang: en-US` for pages. A post or page can override either value.
- `exclude` keeps `prototypes/`, this README and unused build files out of the published site.

Plugin-specific behavior:

- `jekyll-feed` generates `/feed.xml` from the posts. The masthead RSS button in `_layouts/default.html` links to `/feed.xml`; if `feed.path` ever changes, update the button.
- `jekyll-sitemap` generates `/sitemap.xml` and, only when the repository has no `robots.txt`, a minimal `/robots.txt`.
- `jekyll-seo-tag` writes canonical, Open Graph, Twitter Card and JSON-LD tags. It reads `title`, `description`, `url`, `author` and `lang`.
- Only plugins on the GitHub Pages whitelist can be enabled. Custom plugins, arbitrary gems and `jekyll-polyglot` require a GitHub Actions build instead of the built-in Pages build.

## Build and deploy

There is no Gemfile and no local Ruby installation is required for authoring. Push to `main`; GitHub Pages runs the Jekyll build and publishes the result.

Before pushing, review the diff for front matter mistakes. After pushing, check the Pages build status and the rendered post URL `/YYYY/MM/slug/`.
