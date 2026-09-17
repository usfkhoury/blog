# blog.usfkhoury.com

The source code for the blog at **blog.usfkhoury.com**.

It's a [Hugo](https://gohugo.io/) static website using the *Stack* theme. Netlify builds and publishes it automatically whenever the `main` branch is updated.

## The folders, at a glance

- `content/` — the actual blog posts and pages (Markdown files). **This is where writing lives.**
- `static/` — images and files served as-is (logo, etc.).
- `assets/` — icons used by the theme.
- `layouts/` — site-specific template overrides (usually empty).
- `archetypes/` — the template used when creating a new post.
- `themes/` — the Stack theme, pulled in from another project.
- `config.toml` — site settings (title, menu, social links).
- `netlify.toml` — tells Netlify how to build the site.
- `scripts/` + `.github/workflows/` + `.notion-databases` — an automation that pulls posts from Notion into `content/` every 15 minutes.

## Adding a new blog post

1. Create a new Markdown file under `content/blog/`, for example `content/blog/my-post.md`.
2. Commit and push to `main`.
3. Netlify rebuilds the site within a minute or two. That's it.

Posts can also come in automatically from the linked Notion databases — no action needed for those.

## Preview locally (optional)

If you have Hugo installed:

```
hugo server
```

Then open http://localhost:1313.

## How it deploys

Push to `main` → Netlify runs `hugo --gc --minify` → the site is live.
