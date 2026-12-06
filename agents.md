# Image Style Guidelines

All generated or hand-drawn pictures used in this project (such as for HGL/z) must conform to the following artistic style:

- **Style**: Monochromatic graphite pencil sketch on warm off-white textured paper.
- **Details**: Featuring clean hand-drawn line art, detailed cross-hatching, parallel line shading, and subtle smudging for depth.
- **Background**: Rendered with a soft graphite halo vignette behind the subjects against a plain paper background.

# Article Header Images

Every article has a header image in this style:

- Each post is a page bundle at `content/posts/<slug>/index.md`, and its image lives in the same directory (e.g. `content/posts/hglz/hglz.jpeg`).
- The image is the first thing in the article body, placed immediately after the front matter, with the article title as alt text:

  ```markdown
  ---
  title: "HGL/z"
  ...
  ---
  ![HGL/z](hglz.jpeg)

  First paragraph...
  ```

- When creating a new article, add a matching image in this style: monochromatic graphite pencil sketch on warm off-white textured paper, featuring clean hand-drawn line art, detailed cross-hatching, parallel line shading, and subtle smudging for depth, rendered with a soft graphite halo vignette behind the subjects against a plain paper background.

# Article Dates

`buildFuture: false` in `config.yaml` means Hugo silently skips any post whose `date` is in the future at build time, so the article never shows up. This has happened before (container clocks and timezone offsets make "now" easy to get wrong). To avoid it:

- Never use the current time or a guessed time for `date`.
- Articles must stay in publishing order. Find the newest existing post (`grep -h '^date:' content/posts/*/index.md | sort | tail -1`) and set the new article's `date` to **one minute after** that date, in the same timezone offset (`+01:00`). That date is guaranteed to be in the past and keeps the new article last in order.
- If that would still be later than the real current time (`date -u`), use a date slightly before now instead, and never in the future.
- Include an explicit offset (e.g. `2026-12-06T11:01:00+01:00`); never leave it ambiguous.
