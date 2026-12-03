# mike-portfolio

Michael Dodds — art direction portfolio, built as a Nintendo DS PictoChat room.
Static site, no build step. Vercel serves it straight from `main`.

## How it works
- **`index.html`** is the whole site: layout, motion, sound and content, in one file.
- **`a/`** holds the campaign media (square headers, gallery stills, case-study videos)
  plus the welcome bar, favicon and link-preview image.

## Edit the words
All campaign copy lives in a `CAMPAIGNS` object near the top of the first
`<script>` block in `index.html` — `title`, `kick` and `description` per campaign.
The country list and travel facts live in the `WORLD` data just above it.

1. Open `index.html` on GitHub and click the pencil icon.
2. Change the text between the quote marks.
3. Commit. The live site updates in about 30 seconds.

If a page goes blank after an edit, a quote mark or comma is usually missing.

## Adding a campaign
1. Drop a square header and any stills into `a/` (WebP, ~1100px for headers).
2. Add an entry to `CAMPAIGNS` following an existing one.
3. Add its key to `AD_LEFT` or `AD_RIGHT` so it appears in the Advertisements room.

Wordmarks are hand-traced SVG paths in the `WORDS` data — a new campaign needs
one adding there before it can show in the room.
