# Your blog on GitHub Pages

Write Markdown in [posts](posts/). [Slug](https://github.com/slug-md/slug) builds and publishes your blog whenever you push to `main`.

## Publish your first post

1. [Use this template](https://github.com/new?template_owner=slug-md&template_name=template) to create a **public** repository. Name it `username.github.io` using your GitHub login. If that name is taken, choose another name such as `blog` to publish at `https://username.github.io/blog/`.
2. In your new repository, open **Settings → Pages**. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Edit [posts/hello-world.md](posts/hello-world.md). Replace the title and text, then commit to `main`.
4. Open **Actions → Publish blog**. When deployment finishes, follow the link in the **deploy** job.

To publish without editing a post, open **Actions → Publish blog → Run workflow** and select `main`.

## Write another post

Create `posts/my-second-post.md`. The filename becomes the address, so keep it stable when you change the title. Slug reads dates from Git history.

```markdown
---
title: My second post
---

Write your story here.
```

## Enable comments

1. Open **Settings → General → Features** and enable **Discussions**.
2. [Install Slug.md](https://github.com/apps/slug-md/installations/new) on this repository.

Comments appear after the next deployment. For an immediate update, choose **Actions → Publish blog → Run workflow**. The first comment creates a discussion for that post.

To disable comments on one post, add `comments: false` to its front matter.

## Customize your blog

Add `about.md` for an About page. For other settings, use the [workflow](.github/workflows/publish.yml) or an optional `slug.yml`. See the [configuration guide](https://github.com/slug-md/slug#configure-your-blog).
