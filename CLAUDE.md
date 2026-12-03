# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Jekyll static site for **codenerd.llc**, hosted on GitHub Pages. Uses the `github-pages` gem (Jekyll 3.9.x) with a fully custom theme (light and dark, following the visitor's system setting via `prefers-color-scheme`) — minima is not used.

## Development Commands

```bash
bundle install            # Install dependencies
bundle exec jekyll serve  # Local dev server (http://localhost:4000), auto-reloads except _config.yml
bundle exec jekyll build  # Build static site to _site/
```

Changes to `_config.yml` require restarting `jekyll serve`.

## Architecture

Single-page consulting site. Zero JavaScript. Pure CSS responsive design.

- **`_config.yml`** — Site config, SEO metadata, plugins (`jekyll-seo-tag`, `jekyll-sitemap`), sass config, exclude list
- **`_layouts/default.html`** — The only layout. Full HTML shell with `<head>` (viewport, SEO, CSS, favicon), nav include, `<main>`, and inline footer
- **`_includes/nav.html`** — Nav (sticky from 768px up, wraps on phones; no hamburger). Hardcoded anchor links. Holds the `#theme-toggle` checkbox: checked flips the system-chosen theme via `:root:has(#theme-toggle:checked)`; no JS, so the choice resets on reload
- **`_includes/icon.html`** — Reusable inline SVG icon partial. Called with `{% include icon.html icon="name" %}`. Supports: logo, contrast, cloud, code, users, brain, terminal, mail, linkedin, github
- **`_data/services.yml`** — Service data (title, description, icon) rendered as a numbered list on the index page (icon is currently unused)
- **`index.html`** — All page sections inlined: hero, skills band, about, services, contact. Uses `default` layout
- **`_sass/`** — Three partials: `_variables.scss` (Sass tokens plus the `:root` CSS custom properties that switch between light and dark), `_reset.scss` (CSS reset), `_site.scss` (all styles)
- **`assets/css/main.scss`** — SCSS entry point with Jekyll front matter. Imports all partials. Compiles to `main.css`
- **`assets/images/`** — Logo variants and favicon. The page itself uses the inline SVG `logo` icon, not these images
- **CNAME** — Custom domain: `codenerd.llc`

## Constraints

- **Jekyll 3.9.x** (not 4.x) — pinned by `github-pages` gem
- **Ruby Sass** via `jekyll-sass-converter 1.5.2` — use `@import`, NOT `@use`/`@forward`
- **GitHub Pages plugin whitelist only** — no custom Ruby plugins
- **No server-side processing** — purely static output
- **Ruby Sass evaluates `min()`/`max()`** — mixed-unit calls like `min(420px, 100%)` fail to compile; use `clamp()` or media queries
