# Seal versions

Drafts of the Berkeley For Safe AI seal. Open `index.html` in a browser to compare them side by side.

| File | What it looks like |
|---|---|
| `seal-original` | Navy ring, white tower on navy |
| `seal-a` | Crimson ring behind the letters, white tower on navy. **This is the one on the site** (same as `assets/seal.svg`) |
| `seal-b` | Navy ring, crimson disc behind the tower |
| `seal-c` | Crimson ring, crimson tower on white |
| `seal-d` | Navy ring, crimson tower on white |
| `seal-e` | Like D with crimson and gold swapped: gold tower, crimson rings, stars and line |

Each version comes as an `.svg` (editable) and a `.png` (1024×1024, transparent background, ready for an avatar).

## Editing a version

The SVGs are short text files. Open one in a text editor, Figma, Illustrator or Inkscape. Everything is drawn on a 120×120 grid, from back to front:

- `circle r="59.5"`: the outer navy disc
- `circle r="46.25"` with a thick stroke (A, C): the colored band behind the letters
- `circle r="37.5"` with a fill (B, C, D, E): the disc behind the tower
- the two thin `circle` strokes at `r="55"` and `r="37.5"`: the rings
- the two `text` elements: BERKELEY and FOR SAFE AI
- the four `polygon`s: the stars
- the `path` with `fill-rule="evenodd"`: the tower
- the `rect`: the line under the tower

The site colors are navy `#1C2E5A`, crimson `#B91F2E`, gold `#F2B230` and white `#FFFFFF`. Find and replace a color to try a new combination.

The lettering uses Barlow Condensed Bold, a free Google font. If it isn't installed on your computer, an SVG opened on its own falls back to Arial Narrow and looks narrower. `index.html` loads the real font. To make a PNG, install the font and export the SVG at 1024×1024 from Figma, Illustrator or Inkscape.

To make a draft the real logo, ask whoever maintains the site. The seal is copied in `assets/seal.svg`, `assets/seal.png` and inline at the top of `index.html`, `blog/index.html` and `blog/why-care/index.html`, and all of them need to change together.

Everything in this repository is public, including this folder.
