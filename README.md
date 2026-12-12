# Personal research site

A small Jekyll site inspired by al-folio's academic homepage and Minima's text-first blog. It is designed for GitHub Pages branch deployment.

## Make it yours

- Set your name and description in `_config.yml`.
- To add a profile photo, save it in `assets/` and set `profile_photo: /assets/your-photo.jpg` in `_config.yml`.
- Edit `index.md`, `research.md`, and `cv.md` with your details and links.
- Add a post as `_posts/YYYY-MM-DD-title.md` with front matter like:

```yaml
---
layout: post
title: "Post title"
description: "A short description."
---
```

Write the post below the front matter in Markdown. Images can go in `assets/` and be referenced with `{{ '/assets/filename.png' | relative_url }}`.

## Publish

Push the files to the root of the public `aupc2061.github.io` repository. In Settings → Pages, choose **Deploy from a branch**, then **main** and **/ (root)**. The site builds automatically after changes are pushed. A user site at that address belongs to the GitHub account named `aupc2061`.

