# Berkeley For Safe AI website

A single static page: `index.html` + `styles.css` + `assets/`. It has no build step, so open `index.html` in a browser to preview it.

## Before publishing

Find-and-replace these in `index.html`:

| Placeholder | Replace with |
|---|---|
| `Time TBA` / `Location TBA` | Kickoff time and room |

## Photos

The site uses web-sized copies in `assets/photos/`, with camera metadata removed:

- `hero.jpg`: full-width photo at the top (from `signal-2026-12-08-…jpg`). The text box covers the left-center.
- `about.jpg`: next to the "We are Berkeley students…" text (from `IMG_5161_still-14.jpg`), cropped to 4:3.
- `band.jpg`: behind the quote (from `DSC_4504.JPG`). The bottom half sits under a dark overlay.

To swap a photo, replace the file with the same name and update its `alt` text in `index.html`.

**Don't upload the original photos** (`DSC_4504.JPG`, `DSC_4545.JPG`, `IMG_5161_…`, `signal-…`) or `images.jpg`/`images.png` with the site. Anything in the uploaded folder is publicly reachable by URL even if no page links to it. Move them out of this folder, or upload only `index.html`, `styles.css` and `assets/`.

## Updating the event

The kickoff appears in two places: the button on the front photo and the event card (`#kickoff`).

## Hosting

Upload the folder to any static host (GitHub Pages, Netlify, Cloudflare Pages). After you have a domain, change `og:image` to an absolute URL (e.g. `https://yourdomain.org/assets/photos/hero.jpg`) so link previews show the photo.

## Design notes

- Colors: navy `#1C2E5A` for text and structure, red `#B91F2E` for the main buttons, yellow `#F2B230` as a thin accent. All are defined at the top of `styles.css`.
- Fonts (Google Fonts): Source Serif 4 for headings, Public Sans (the U.S. Web Design System typeface) for everything else. Barlow Condensed is loaded only for the lettering in the seal.
- Logo: `assets/seal.svg` (vector) and `assets/seal.png` (1024×1024, transparent background) for Instagram and Signal avatars. The seal is also inlined at the top of `index.html` as `<symbol id="seal">`. `assets/favicon.svg` is a simplified version without text.
