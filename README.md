# hernanponcedeleon.github.io

Personal website, built with [Hugo](https://gohugo.io) and the
[Coder](https://github.com/luizdepra/hugo-coder) theme, deployed to GitHub Pages by GitHub Actions.

## Preview locally

```sh
brew install hugo dart-sass        # once
git submodule update --init        # once per clone: fetches the theme
hugo server                        # open the "Web Server is available at ..." URL it prints
```

The URL is normally http://localhost:1313 (reloads on save). If port 1313 is already
taken, e.g. by another `hugo server` still running or suspended with Ctrl+Z, Hugo
silently picks a random port instead. Stop the old server, or pin one with
`hugo server --port 1313`.

`hugo server -D` also shows drafts (e.g. the hidden Service page).

`hugo` alone builds the site into `public/` (git-ignored).

## Where things live

| What                | File                                   |
|---------------------|----------------------------------------|
| About me            | `content/_index.md`                    |
| Profile photo       | `assets/images/me.jpg` (auto-resized)   |
| News (About page)   | `data/news.yaml`                       |
| Publications        | `data/publications.yaml`               |
| Service / PCs       | `data/service.yaml` (page hidden: `draft: true` in `content/service.md`) |
| Blog posts          | `content/blog/<slug>.md`               |
| PDFs, images        | `static/pdfs/`, `static/images/`       |
| Menu, social links  | `hugo.toml`                            |
| Theme               | `themes/hugo-coder` (git submodule, don't edit) |
| Site-specific look  | `assets/scss/custom.scss`, `layouts/` (override the theme) |

### Add a publication

Put the PDF in `static/pdfs/` and add an entry to `data/publications.yaml`:

```yaml
- title: "Paper title"
  authors: [Some One, Hernán Ponce de León]
  venue: PLDI
  year: 2027
  pdf: pldi2027.pdf          # optional
  url: https://doi.org/...   # optional
```

### Add a blog post

Create `content/blog/my-post.md`:

```markdown
---
title: "My post"
date: 2027-01-01
summary: "One-line summary for the blog list."
featuredImage: /images/my-post.png   # optional header image
---

Text in Markdown...
```

## Updating the theme

```sh
git -C themes/hugo-coder pull origin main   # or check out a specific tag/commit
hugo server                                  # check the site still looks right
git add themes/hugo-coder && git commit -m "Update theme"
```

## Deployment

Pushing to `master` runs `.github/workflows/hugo.yml`, which builds and publishes the site.
One-time setup: repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
