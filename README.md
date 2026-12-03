# Lumino’s Corner

Personal Jekyll site published by GitHub Pages at <https://realumino.github.io>. The site is fully static: GitHub Pages runs the Jekyll build on push, and there is no runtime backend.

This file is repository documentation. It is listed in `_config.yml` under `exclude`, so it is not published.

## Repository layout

| Path | Purpose |
| --- | --- |
| `_config.yml` | Site-wide Jekyll, plugin and default configuration. |
| `_posts/` | Articles, named `YYYY-MM-DD-slug.md`. |
| `_layouts/default.html` | Shared page shell, head metadata, masthead, theme toggle and styles. |
| `_layouts/post.html` | Article layout. |
| `index.html` | Home page; loops over `site.posts`. |
| `tags.html` | Tag index at `/tags/`. |
| `images/` | Post images, the favicon and the site logo. |
| `prototypes/` | Local design references, excluded from the build. |
| `README.md` | This file, excluded from the build. |

## Adding a post

### 1. Choose the slug and publish instant

The filename determines the URL segment:

```text
_posts/YYYY-MM-DD-slug.md  ->  /YYYY/MM/slug/
```

Use lowercase ASCII and hyphens for the slug. The date in the filename is a label used by Jekyll to recognize the file; the authoritative publish time is the `date` key in front matter. Keep the two dates equal to avoid confusion.

The site builds with UTC. Choose the real local clock time and its numeric offset; Jekyll converts it to UTC and every rendered date, URL year/month, feed timestamp, sitemap entry and sort order uses that instant.

### 2. Create the file

```text
_posts/2026-12-06-post-slug.md
```

### 3. Add front matter

Minimal English post:

```markdown
---
title: "Post title"
date: 2026-12-06 21:30:00 +0800
tags: [Tooling]
---
```

Chinese or Japanese post:

```markdown
---
title: "文章标题"
date: 2026-12-06 21:30:00 +0800
tags: [随笔]
lang: zh-CN
---
```

`layout: post` and `lang: en-US` are supplied by `_config.yml` defaults. Override them only when needed.

### 4. Write the body

- Use GitHub Flavored Markdown.
- Do not add an H1. `_layouts/post.html` renders `page.title` as the article heading.
- The first paragraph becomes the default excerpt. Start with the conclusion or summary, not with “This post will introduce…”.
- Use `##` and `###` for section headings.
- Lists, blockquotes, tables, task lists and fenced code blocks are supported.

### 5. Add images

Store files under `images/` and reference them from the site root:

```markdown
![Description](/images/example.png)
```

Do not use `../images/...`. Post URLs are two levels deep, so relative paths resolve to the wrong directory.

### 6. Review before pushing

Check that:

- the file is in `_posts/`;
- the filename matches `YYYY-MM-DD-slug.md`;
- `date` includes seconds and a numeric offset;
- tags are a YAML array;
- non-English posts set `lang`;
- images use root paths.

### 7. Commit and push

```bash
git add _posts/2026-12-06-post-slug.md images/
git commit -m "Add post: Post title"
git push
```

GitHub Pages builds and publishes automatically. The post appears at `/YYYY/MM/slug/`, in `index.html`, in `/feed.xml` and in `/sitemap.xml`.

### 8. Draft and scheduled posts

- `published: false` hides a post from the build without deleting it.
- GitHub Pages sets `future: true` by default, so future-dated posts are published on the next build. Add `future: false` to `_config.yml` to hide them.
- `_drafts/` is only read by a local build with `--drafts`; Pages does not build drafts.

## Front matter reference

Front matter is the YAML block at the top of the file, between the first two `---` lines. Keys are read by Jekyll core, the layouts and the enabled plugins. Unknown keys are stored on `page.*` but have no effect unless a template or plugin reads them.

Precedence: `_config.yml` defaults are applied first, then the file’s front matter overrides them. The filename date is only a fallback when `date` is absent; the filename slug is only a fallback when `slug` is absent.

### Core Jekyll keys

| Key | Applies to | Meaning |
| --- | --- | --- |
| `layout` | Pages and posts | Layout name from `_layouts/`. Defaults to `post` for articles and `default` for pages. |
| `title` | Pages and posts | Page or article title. Required for articles. Quote values containing `:`, `#`, `{` or `}`. |
| `date` | Posts | Publish instant. Format `YYYY-MM-DD HH:MM:SS ±HHMM`. Always include seconds and a numeric offset. |
| `slug` | Posts | Overrides the URL segment taken from the filename. |
| `permalink` | Pages and posts | Overrides the site-wide permalink pattern for this file. |
| `published` | Posts | `false` excludes the post from the build. Pages are always written. |
| `category` / `categories` | Posts | One or more categories. Accepts a YAML list or a space-separated string. |
| `tag` / `tags` | Posts | One or more tags. Accepts a YAML list or a space-separated string. Used by the home page and `/tags/`. |
| `excerpt` | Posts | Explicit excerpt. Overrides the automatically generated excerpt. |
| `excerpt_separator` | Posts | Overrides the site-wide excerpt separator. An empty string disables automatic excerpts. |

### Layout keys

| Key | Applies to | Meaning |
| --- | --- | --- |
| `lang` | Pages and posts | BCP 47 language tag. Supplied as `en-US` by defaults; override with `zh-CN` or `ja-JP`. |
| `body_class` | Pages and posts | Extra class on `<main>` and value of its `data-od-id` attribute. |

### SEO keys

| Key | Applies to | Meaning |
| --- | --- | --- |
| `description` | Pages and posts | Summary for meta description, Open Graph and Twitter. Takes priority over `excerpt`. |
| `title_category` | Pages and posts | Optional segment between page and site titles; also appears in `og:title` and JSON-LD `headline`. |
| `image` | Pages and posts | Social card image. A string path such as `/images/cover.png`, or an object with `path`, `width`, `height`, `alt`, `facebook` and `twitter`. |
| `author` | Pages and posts | Author name or `{name, twitter}`. Falls back to the site author. |
| `authors` | Posts | Array of authors; the first entry is used by feed and SEO. |
| `last_modified_at` | Pages and posts | Last modification instant, same format as `date`. Used by feed and JSON-LD. |
| `canonical_url` | Pages and posts | Overrides the canonical URL generated by `jekyll-seo-tag`. |
| `seo.name` | Pages and posts | Entity name in JSON-LD. |
| `seo.type` | Pages and posts | JSON-LD type such as `BlogPosting` or `WebPage`. |
| `seo.links` | Pages and posts | Array of profile URLs for JSON-LD `sameAs`. |
| `seo.date_modified` | Pages and posts | Overrides `last_modified_at` for JSON-LD `dateModified`. |
| `twitter.card` | Pages and posts | Per-page Twitter card type. |
| `locale` | Pages and posts | SEO-only `og:locale` override. Do not use it: it overrides the per-post `lang`. |

### Feed keys

| Key | Applies to | Meaning |
| --- | --- | --- |
| `description` | Posts | Feed entry summary; same value used by SEO. |
| `image` | Posts | Feed thumbnail. A string path or an object with `path`. |
| `author` / `authors` | Posts | Feed entry author. `authors[0]` is used when `author` is absent. |
| `last_modified_at` | Posts | Feed entry `<updated>` timestamp. |
| `feed.excerpt_only` | Posts | Per-post excerpt setting. Liquid treats `false` as unset, so this can only opt into excerpt-only mode when the site value is `false`; it cannot re-enable full content when the site value is `true`. |

### Sitemap keys

| Key | Applies to | Meaning |
| --- | --- | --- |
| `sitemap` | Pages and posts | `false` excludes the file from `sitemap.xml`. |
| `last_modified_at` | Pages and posts | `<lastmod>` value; posts fall back to `date`. |

### Keys for plugins that are not enabled

| Key | Plugin | Meaning |
| --- | --- | --- |
| `redirect_from` | `jekyll-redirect-from` | Creates redirect pages from old URLs. Add the plugin to `plugins` first. |
| `redirect_to` | `jekyll-redirect-from` | Redirects this page to another URL. Add the plugin to `plugins` first. |

### Full example

```yaml
---
layout: post
title: "Post title"
date: 2026-12-06 21:30:00 +0800
slug: custom-url
tags: [Tooling, AI Agent]
categories: [Notes]
lang: en-US
description: "One-sentence summary for search results and the feed."
image:
  path: /images/cover.png
  width: 1200
  height: 630
  alt: "Cover description"
author: Lumino
last_modified_at: 2026-12-07 09:00:00 +0800
sitemap: true
published: true
seo:
  type: BlogPosting
  links:
    - https://github.com/realumino
feed:
  excerpt_only: true
---
```

## Dates and time zones

The site builds with `timezone: UTC`. Jekyll parses each `date` with `Time.parse(...).localtime`; because the build timezone is UTC, the stored and rendered instant is UTC. The rendered date, URL year/month, feed timestamp, sitemap `lastmod` and sort order all use that instant.

Write the local wall-clock time and the real offset:

```yaml
date: 2026-12-06 21:30:00 +0800
```

The displayed date can differ from the written date near midnight:

| Written date | UTC instant | Displayed date |
| --- | --- | --- |
| `2026-12-06 21:30:00 +0800` | 2026-12-06 13:30 | 2026-12-06 |
| `2026-12-06 02:30:00 +0800` | 2026-12-05 18:30 | 2026-12-05 |
| `2026-12-01 00:30:00 +0800` | 2026-11-30 16:30 | 2026-11-30 |
| `2026-12-06 00:00:00 +0000` | 2026-12-06 00:00 | 2026-12-06 |

Boundary rules:

- `+0800`: local times before 08:00 fall on the previous UTC date.
- `+0900`: local times before 09:00 fall on the previous UTC date.
- Negative offsets: local times after `24:00 - |offset|` fall on the next UTC date.

If the displayed date must be exact, choose a local time after the boundary or write the instant directly in UTC with `+0000`.

The filename date does not affect the rendered date, the URL or sorting. It only lets Jekyll’s `_posts` reader recognize the file and gives humans a label.

## Language output

| `lang` | `<html lang>` | feed `xml:lang` | `og:locale` |
| --- | --- | --- | --- |
| omitted, default `en-US` | `en-US` | `en-US` | `en_US` |
| `zh-CN` | `zh-CN` | `zh-CN` | `zh_CN` |
| `ja-JP` | `ja-JP` | `ja-JP` | `ja_JP` |

Use hyphenated BCP 47 values, not underscores. `jekyll-seo-tag` converts hyphens to underscores for Open Graph. `lang` is metadata only: it does not translate UI strings or filter the home page. To filter posts by language in a future page:

```liquid
{% assign zh_posts = site.posts | where: "lang", "zh-CN" %}
```

## _config.yml reference

The block below shows the current values plus every option that is meaningful for this stack. Commented options are available but not currently set. Values marked as locked by GitHub Pages are replaced by the hosted build even if configured.

```yml
# ============================================================================
# Site identity
# ============================================================================
title: "Lumino’s Corner"
description: "A small corner for notes on AI in everyday life, long-term investing, and everything else I'm thinking about."
tagline: "Notes on AI, long-term investing, and everything else"  # Homepage <title> suffix.
url: "https://realumino.github.io"        # Must match the deployed origin.
baseurl: ""                                # Must stay empty for a project site at the root.
author:                                    # String or object; read by feed and SEO.
  name: Lumino
  twitter: realumino                       # Written to twitter:creator.
  url: https://x.com/realumino             # Written to JSON-LD author.url.
lang: en-US                                # Site default, feed root xml:lang, SEO fallback.
timezone: UTC                              # Build timezone; keep UTC for reproducible dates.

# Optional SEO identity
# locale: en_US                            # SEO-only; overrides per-post lang, so leave unset.
logo: /images/logo.png                     # JSON-LD publisher logo.
social:
  name: Lumino
  links:
    - https://x.com/realumino
twitter:
  username: realumino                      # Handle only, without @.
  # card: summary
# facebook:
#   app_id: 1234
#   publisher: 1234
#   admins: 1234
# google_site_verification: xxxx
# webmaster_verifications:
#   google: xxxx
#   bing: xxxx
#   alexa: xxxx
#   yandex: xxxx
#   baidu: xxxx
#   facebook: xxxx

# ============================================================================
# URLs and reading
# ============================================================================
permalink: /:year/:month/:title/
# future: false                            # Pages defaults to true; false hides future-dated posts.
# unpublished: false                       # true also builds published: false posts.
# show_drafts: false                       # Local preview only; Pages does not build drafts.
# limit_posts: 0                           # 0 means no limit.
# excerpt_separator: "\n\n"                # Default; empty string disables automatic excerpts.
# encoding: utf-8
# markdown_ext: "markdown,mkdown,mkdn,mkd,md"
# strict_front_matter: false               # true makes invalid YAML fail the build.

# ============================================================================
# Plugins
# ============================================================================
plugins:
  - jekyll-feed
  - jekyll-sitemap
  - jekyll-seo-tag
# GitHub Pages auto-loads jekyll-paginate, jekyll-default-layout,
# jekyll-relative-links, jekyll-optional-front-matter, jekyll-readme-index,
# jekyll-titles-from-headings and other default plugins. Only whitelisted
# plugins can be added; custom plugins and arbitrary gems require a
# GitHub Actions build.

# ============================================================================
# jekyll-feed
# ============================================================================
feed:
  posts_limit: 20                          # Default is 10.
  excerpt_only: true                       # Default is false, which includes full content.
  icon: /images/logo.png                   # Feed icon.
# path: /feed.xml                          # Default; changing it breaks the masthead RSS button.
# logo: /images/logo.png
# categories: [Tooling]                    # Extra feeds at /feed/<category>.xml.
# tags: true                               # Per-tag feeds at /feed/by_tag/<tag>.xml.
# tags:
#   only: [Tooling]
#   except: [draft]
#   path: /feed/by_tag/
# collections: []                          # Extra feeds for custom collections.
# disable_in_development: false            # Skip generation when JEKYLL_ENV=development.

# ============================================================================
# Markdown and syntax highlighting
# ============================================================================
markdown: kramdown
kramdown:
  input: GFM
  syntax_highlighter: rouge
  hard_wrap: false
# auto_ids: true
# toc_levels: "1..6"
# smart_quotes: lsquo,rsquo,ldquo,rdquo
# footnote_nr: 1
# show_warnings: false
# guess_lang: true
# entity_output: as_char

# GitHub Pages locks these values regardless of configuration:
#   highlighter: rouge
#   kramdown.template: ""
#   kramdown.math_engine: mathjax
#   kramdown.syntax_highlighter: rouge

# Optional Sass output for a future stylesheet pipeline.
# sass:
#   style: compressed                      # Production builds force compressed.

# ============================================================================
# Pagination
# ============================================================================
# paginate: 10                             # jekyll-paginate is enabled by Pages.
# paginate_path: "/page:num"               # Only affects index.html; index would need paginator.posts.

# ============================================================================
# Theme
# ============================================================================
# theme: minima                            # Only whitelisted themes. Repository layouts take precedence.
# remote_theme: user/repo                  # Requires jekyll-remote-theme in plugins.

# ============================================================================
# Defaults
# ============================================================================
defaults:
  - scope:
      path: ""
      type: "posts"
    values:
      layout: post
      lang: en-US
  - scope:
      path: ""
      type: "pages"
    values:
      lang: en-US
# scope accepts path, type, and collection labels. values may contain any
# front matter key; the file's own front matter overrides these defaults.

# ============================================================================
# Files and collections
# ============================================================================
exclude:
  - Gemfile
  - Gemfile.lock
  - node_modules
  - vendor
  - README.md
  - prototypes
# include: [".htaccess"]                   # Force inclusion of otherwise excluded files.
# keep_files: [".git", ".svn"]             # Preserve these in the destination during builds.
# collections: {}                          # Example: projects: { output: true }
# collections_dir: ""
# layouts_dir: "_layouts"
# includes_dir: "_includes"
# data_dir: "_data"

# Locked by GitHub Pages: source, destination, plugins_dir, safe, whitelist,
# lsi, incremental.

# ============================================================================
# Liquid
# ============================================================================
# liquid:
#   error_mode: warn                       # warn, strict or lax.
#   strict_filters: false
#   strict_variables: false

# ============================================================================
# Local server only; ignored by GitHub Pages
# ============================================================================
# port: 4000
# host: 127.0.0.1
# quiet: false
# verbose: false
# detach: false
# show_dir_listing: false
```

The `rdiscount` and `redcarpet` sections only apply if the Markdown engine is changed; this site uses kramdown.

## Plugin behavior and generated files

- `jekyll-feed` generates `/feed.xml` in Atom format. The masthead RSS button in `_layouts/default.html` links to `/feed.xml`; if `feed.path` changes, update the button.
- `jekyll-sitemap` generates `/sitemap.xml`. It also generates a minimal `/robots.txt` only when the repository does not already contain one.
- `jekyll-seo-tag` owns the `<title>` and writes canonical, Open Graph, Twitter Card and JSON-LD tags into the `<head>`. Titles use the fixed ` | ` separator; the homepage uses `site.title | site.tagline`.
- The head also includes `{% feed_meta %}` for Atom autodiscovery, links to `images/icon.png` for the favicon and `images/logo.png` for the Apple Touch icon.
- Plugin versions are pinned by GitHub Pages; there is no Gemfile to maintain.

## Build and deploy

There is no Gemfile and no local Ruby installation is required for authoring. Push to `main`; GitHub Pages runs the Jekyll build and publishes the result.

Before pushing, review the diff for front matter mistakes. After pushing, check the Pages build status and these URLs:

- `/YYYY/MM/slug/`
- `/tags/`
- `/feed.xml`
- `/sitemap.xml`

A local preview is optional. It requires Ruby, the `github-pages` gem and a local Gemfile; none of that is configured in this repository because the hosted build is the source of truth.

## Limits

- Only whitelisted plugins can run. Custom plugins, arbitrary gems and i18n plugins such as `jekyll-polyglot` require a GitHub Actions build instead of the built-in Pages build.
- The rendered date and timestamps are UTC. A per-post timezone exists only as the offset used to compute the instant; Liquid cannot render each post in its own local time.
- `jekyll-feed` and `jekyll-sitemap` produce one feed and one sitemap. Per-language feeds and sitemaps are not generated automatically.
- `jekyll-seo-tag` does not emit `hreflang` links. Multilingual cross-linking would have to be written manually.
