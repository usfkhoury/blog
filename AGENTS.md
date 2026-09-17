# Agent notes — blog

Hugo static site at **blog.usfkhoury.com**, theme **Stack** (git submodule).
Netlify builds `hugo --gc --minify` on every push to `main`.

## Facts

- **Content lives in `content/`**: `content/blog/*.md` for posts,
  `content/page/*.md` for standalone pages. Front-matter is TOML/YAML per
  the archetype in `archetypes/default.md`.
- **Notion sync is live**: a GitHub Action (`.github/workflows/notion-sync.yml`)
  runs `scripts/notion-to-hugo.js` every 15 minutes, pulling posts from the
  databases listed in `.notion-databases` into `content/`. Do not hand-edit
  synced posts — the next run overwrites them. Human-authored posts should
  live outside the synced set (check `.notion-databases` first).
- **Theme is a submodule**: `themes/hugo-theme-stack`. Overrides live in
  `layouts/partials/`.
- **Config**: `config.toml` (site title, menu, taxonomies, params).
- **Netlify build**: see `netlify.toml`.

## Local preview

```
hugo server
```

## Style rules

- Never modify files under `themes/` — override in `layouts/` instead.
- Never `git commit` from an agent; the human owner commits.

## Deep context

Old expanded README archived at
`/opt/data/repo-archives/blog/README.md` (kept for reference; nothing else
was archived because everything else is load-bearing).
