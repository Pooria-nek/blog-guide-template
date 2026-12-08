# Blog Guide Template

Starting point for technical blog posts and multi-part guides.

Matches the current standard on [pooria-nek.github.io](https://pooria-nek.github.io):

- Series appear as **one entry** in the blog listing (not every part)
- Cover image + inline images supported
- Frontmatter matches the site content collection

**Use this repository as a GitHub template:** Settings → Template repository → check the box.

## Quick start

1. Click **Use this template** on GitHub.
2. Clone your new repository.
3. Edit the files under `posts/`.
4. Put images in the website’s `public/images/` folder.
5. Copy the finished `.md` files into `src/content/blog/` of the website repository.
6. Set `draft: false` when ready and push the website.

## Images

- Cover (optional): `cover: /images/your-cover.jpg` in frontmatter
- Inline: `![alt](/images/your-image.png)`

Images are rendered in place on the post page. The cover appears under the title.

## Series

All parts of a series share the same `series.name`. The blog listing shows the series once and links to part 1.

## Structure

```
posts/
├── 01-introduction.md
├── 02-main-content.md
└── 03-wrap-up.md
```
