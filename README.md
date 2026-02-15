# Your Blog — Setup Guide

Everything is pre-configured. You just need to install Hugo, add the theme, and deploy.

---

## 1. Install Hugo

**Mac:**
```bash
brew install hugo
```

**Windows:**
```bash
choco install hugo-extended
# or
winget install Hugo.Hugo.Extended
```

**Linux:**
```bash
sudo apt install hugo
# or
sudo snap install hugo
```

Verify: `hugo version` (you want v0.110+ for best PaperMod support)

---

## 2. Initialize Git & Add the Theme

```bash
cd blog
git init
git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

---

## 3. Customize

Open `hugo.toml` and replace all the `CHANGE THIS` values:
- Your domain
- Your name
- Your bio/description
- Your GitHub and LinkedIn URLs

---

## 4. Run Locally

```bash
hugo server -D
```

Open http://localhost:1313 — you should see your blog.

---

## 5. Writing a New Post

**Option A — manually:**
Create a new file in `content/posts/`, e.g. `content/posts/my-new-post.md`:

```markdown
---
title: "What I Learned About Write-Ahead Logs"
date: 2026-02-20
draft: false
tags: ["databases", "storage-engine", "toy-db"]
summary: "I implemented a basic WAL for my toy database. Here's what I learned."
---

Your content here. Write in Markdown as usual.
```

**Option B — using Hugo CLI:**
```bash
hugo new posts/my-new-post.md
```
This creates a new post from the archetype template.

---

## 6. Adding Images

1. Drop the image into `static/images/`
2. Reference in your post:
```markdown
![Diagram of my WAL implementation](/images/wal-diagram.png)
```

---

## 7. Deploy to GitHub Pages (Free)

### One-time setup:

1. Create a GitHub repo (e.g. `yourusername.github.io` or `blog`)

2. Create `.github/workflows/hugo.yml` in your repo:

```yaml
name: Deploy Hugo site to Pages

on:
  push:
    branches: ["main"]

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

defaults:
  run:
    shell: bash

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      HUGO_VERSION: 0.128.0
    steps:
      - name: Install Hugo CLI
        run: |
          wget -O ${{ runner.temp }}/hugo.deb https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb \
          && sudo dpkg -i ${{ runner.temp }}/hugo.deb
      - name: Checkout
        uses: actions/checkout@v4
        with:
          submodules: recursive
          fetch-depth: 0
      - name: Setup Pages
        id: pages
        uses: actions/configure-pages@v5
      - name: Build with Hugo
        env:
          HUGO_CACHEDIR: ${{ runner.temp }}/hugo_cache
          HUGO_ENVIRONMENT: production
          TZ: America/Los_Angeles
        run: hugo --minify --baseURL "${{ steps.pages.outputs.base_url }}/"
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./public

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

3. In your GitHub repo settings → Pages → set source to "GitHub Actions"

### Every time you publish:

```bash
git add .
git commit -m "New post: title here"
git push
```

That's it. GitHub Actions builds and deploys automatically.

---

## 8. Custom Domain (Optional)

1. Buy a domain (e.g. from Namecheap, Cloudflare, Google Domains)
2. In your DNS settings, add a CNAME record pointing to `yourusername.github.io`
3. In GitHub repo settings → Pages → add your custom domain
4. Update `baseURL` in `hugo.toml`

---

## Folder Structure

```
blog/
├── hugo.toml              ← Site config (edit this first)
├── content/
│   ├── posts/             ← YOUR BLOG POSTS GO HERE (markdown files)
│   ├── about.md           ← Your about page
│   └── search.md          ← Search page (don't edit)
├── static/
│   └── images/            ← YOUR IMAGES GO HERE
├── archetypes/
│   └── posts.md           ← Template for new posts
└── themes/
    └── PaperMod/          ← Added via git submodule (step 2)
```

## Workflow Summary

1. Write a `.md` file in `content/posts/`
2. Add any images to `static/images/`
3. `hugo server -D` to preview locally
4. `git add . && git commit -m "..." && git push` to publish

That's it. No design, no layout, no CSS. Just write markdown and push.
