# Your blog on GitHub Pages

Write Markdown in [posts](posts/). [Slug](https://github.com/slug-md/slug) builds and publishes your blog whenever you push to `main`.

## Publish your first post

1. [Use this template](https://github.com/new?template_owner=slug-md&template_name=template) to create a **public** repository. Name it `username.github.io` using your GitHub login. If that name is taken, choose another name such as `blog` to publish at `https://username.github.io/blog/`.
2. In your new repository, open **Settings → Pages**. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Edit [posts/hello-world.md](posts/hello-world.md). Replace the title and text, then commit to `main`.
4. Open **Actions → Publish blog**. When deployment finishes, follow the link in the **deploy** job.

If the first build ran before you enabled Pages, open **Actions → Publish blog → Run workflow** and select `main`.

## Write another post

Create `posts/my-second-post.md`. The filename becomes the address, so keep it stable when you change the title. Slug reads dates from Git history.

```markdown
---
title: My second post
---

Write your story here.
```

## Enable comments

Comments are optional. To let readers participate through GitHub Discussions, open **Settings → General → Features** and enable **Discussions**. Keep the **General** category. [Install Slug.md](https://github.com/apps/slug-md/installations/new) on this repository, then change `enabled: false` to `enabled: true` in [slug.yml](slug.yml) and commit.

After deployment, open a post and sign in to leave a comment. The first comment creates the discussion. You can disable comments on an individual post with `comments: false` in its front matter.

See the [Slug guide](https://github.com/slug-md/slug#write-and-publish-a-blog) for more publishing options.
