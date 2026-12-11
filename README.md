# Berkeley For Safe AI website

A static site with no build step. Open any `.html` file in a browser to preview it.

- `index.html` + `styles.css`: the main page.
- `blog/`: the blog, at `/blog/`. It has its own simpler, book-like style (`blog/blog.css`, shared by the index and every post).
  - `blog/index.html`: the list of posts, newest first.
  - `blog/why-care/index.html`: the first post, "Why care about AI safety and politics?" To write it, replace each `<p class="placeholder">[coming soon]</p>` with normal `<p>…</p>` paragraphs. The section headings are working titles. Once it's written, remove its `<p class="post__meta">Coming soon</p>` line in `blog/index.html`.
  - To add a post: copy `blog/why-care/` to a new folder (e.g. `blog/my-post/`), change the title, `og:` tags and text, then add an `<li class="post">` for it at the top of the list in `blog/index.html`.
- `essay/index.html`: forwards the old `/essay/` address to the first blog post. Leave it in place so old links keep working.
- `assets/`: photos, seal and favicon, shared by both pages.

## Before publishing

Find-and-replace these in `index.html`:

| Placeholder | Replace with |
|---|---|
| `Time TBA` / `Location TBA` | Kickoff time and room |

## Photos

The site uses web-sized copies in `assets/photos/`, with camera metadata removed:

- `hero.jpg`: full-width photo at the top (from `signal-2026-12-08-…jpg`). The text box covers the left-center.
- `about.jpg`: next to the "We are Berkeley students…" text (from `signal-2026-12-10-…jpg`), cropped to 4:3 with the left edge trimmed.
- `band.jpg`: behind the quote (from `DSC_4504.JPG`). The bottom half sits under a dark overlay.

To swap a photo, replace the file with the same name and update its `alt` text in `index.html`.

**Don't upload the original photos** (`DSC_4504.JPG`, `DSC_4545.JPG`, `IMG_5161_…`, `signal-…`) or `images.jpg`/`images.png` with the site. Anything in the uploaded folder is publicly reachable by URL even if no page links to it. Move them out of this folder, or upload only `index.html`, `styles.css` and `assets/`.

## Updating the event

The kickoff appears in two places: the button on the front photo and the event card (`#kickoff`).

## Hosting

The site is hosted on GitHub Pages at **https://berkeleyforsafeai.github.io**, from the `main` branch of the `berkeleyforsafeai/berkeleyforsafeai.github.io` repository. Pushing to `main` redeploys it automatically, usually within a minute.

To use a custom domain later:
1. Buy the domain.
2. In the repository, go to Settings → Pages → Custom domain and enter it.
3. Add the DNS records GitHub shows, then turn on "Enforce HTTPS".
4. Update the `og:url` and `og:image` addresses at the top of `index.html` to the new domain.

## Design notes

- Colors: navy `#1C2E5A` for text and structure, red `#B91F2E` for the main buttons, yellow `#F2B230` as a thin accent. All are defined at the top of `styles.css`.
- Fonts (Google Fonts): Source Serif 4 for headings, Public Sans (the U.S. Web Design System typeface) for everything else. Barlow Condensed is loaded only for the lettering in the seal.
- Logo: `assets/seal.svg` (vector) and `assets/seal.png` (1024×1024, transparent background) for Instagram and WhatsApp avatars. The seal is also inlined at the top of `index.html` as `<symbol id="seal">`. `assets/favicon.svg` is a simplified version without text.
