# Blog Guide Template

Starting point for technical blog posts and multi-part guides (similar to the Graphify documentation series).

**Use this repository as a GitHub template:** Settings → Template repository → check the box.

## What you get

- Ready-to-copy Markdown files with frontmatter that matches [pooria-nek.github.io](https://pooria-nek.github.io)
- Example of a short series (3 parts)
- Image support (cover + inline images)
- Suggested folder layout for longer guides

## Quick start

1. Click **Use this template** on GitHub.
2. Clone your new repository.
3. Edit the files under `posts/`.
4. Put images in the website’s `public/images/` folder.
5. Copy the finished `.md` files into `src/content/blog/` of the website repository.
6. Set `draft: false` when ready and push the website.

## Images

- Cover (optional): set `cover: /images/your-cover.jpg` in the frontmatter.
- Inline: use normal markdown `![alt](/images/your-image.png)`.

Images are rendered in place on the post page.

## Structure

```
posts/
├── 01-introduction.md
├── 02-main-content.md
└── 03-wrap-up.md
```

The frontmatter is already filled with the fields expected by the site’s blog collection (`title`, `description`, `language`, `pubDate`, `category`, `series`, `cover`, etc.).
