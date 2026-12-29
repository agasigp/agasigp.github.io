# Project instructions

## Project overview

- This repository is an Indonesian personal blog built with Hugo and the PaperMod theme.
- Edit source content and templates, not generated output. Hugo generates `public/` and the repository ignores it.
- The main source paths are `content/`, `static/`, `layouts/`, `hugo.yaml`, `.github/workflows/hugo.yaml`, and `archetypes/default.md`.
- `themes/PaperMod/` is a Git submodule. Do not edit or commit theme internals as part of normal site changes; prefer project overrides in `layouts/` and configuration in `hugo.yaml`.

## Content changes

- Keep article Markdown in `content/posts/` and use existing Indonesian frontmatter and terminology.
- Preserve each post's existing `author`, `date`, `categories`, `tags`, and `url` unless the change explicitly requires updating them.
- Use an explicit `draft: false` for newly published posts. Preserve an existing legacy URL exactly unless the task intentionally changes the permalink.
- Store reusable page images and migrated WordPress assets under `static/`, and reference them with root-relative paths such as `/img/name.jpg`.
- Do not rewrite or bulk-format historical posts unless the task explicitly asks for migration or normalization.
- Keep Hugo/Goldmark-compatible Markdown. The configuration enables unsafe HTML rendering, but add raw HTML only when an existing shortcode or layout cannot express the content cleanly.

## Templates and configuration

- Add or override Hugo templates in `layouts/`; do not copy or modify files under `themes/PaperMod/`.
- Follow existing Go template whitespace style and preserve partial/block structure in `_default/baseof.html` and `layouts/partials/`.
- Make site-wide settings in `hugo.yaml`, including menu, taxonomies, outputs, analytics, theme parameters, and content language.
- For new custom shortcodes, place them in `layouts/shortcodes/` and name the file consistently with the existing shortcode usage.
- Preserve `https://www.agasigp.web.id`, Indonesian locale, `Asia/Jakarta`, and production settings unless the task explicitly changes site identity or deployment configuration.

## Build and validation

- Build Hugo with the production-style command used by the site:
  `hugo --environment production --gc --minify --baseURL "https://www.agasigp.web.id/"`
- For a local preview, use `hugo server --buildDrafts --disableFastRender`.
- A relevant change is complete only after the Hugo build succeeds and generated URLs or output have been spot-checked when templates or frontmatter affect rendering.
- Do not commit `public/`, `.hugo_build.lock`, `resources/`, cache files, or other generated Hugo output.

## Git and deployment

- Deployments run from `main` through `.github/workflows/hugo.yaml` using Hugo 0.171.1; keep that workflow compatible with that CLI version.
- Before changing the submodule or workflow, confirm the current repository state and avoid reverting unrelated local changes.
- Keep GitHub Pages artifact output in `public/`; do not change deployment permissions or concurrency settings without an explicit request.
