# mike-portfolio

Michael Dodds — art direction portfolio, built as a Nintendo DS PictoChat room
with hand-drawn whiteboards. Static site, no build step. Vercel serves it straight from `main`.

## How it works
- **`index.html`** is the whole site: layout, motion and content, in one file.
- **`d/`** — Mike's drawings, cut into transparent pieces (ad names + icons, contact page,
  the "even more about me" boards, the waving sprite `wave.png`).
- **`photos/`** — favorite photos. `pNN.webp` is full size, `pNN-t.webp` the thumbnail.
- **`a/`** — campaign media (hero images, gallery stills, case-study videos), icons and the link-preview image.

## Edit the words and links
Everything editable sits in the first block of the `<script>` in `index.html`:
- `LINKS` — LinkedIn / Instagram / Threads URLs (empty = "coming soon").
- `FAVORITES` — which photos sit behind boxes 1, 2, 3. `PHOTOS` is the whole ∞ wall.
- `FURSONA_REPLY`, `TRUTHS`, `ANIMAL_TALK` — the jokes.
- `CAMPAIGNS` — `title`, `kick`, `description`, `hero`, `video`, `gallery` per campaign.

1. Open `index.html` on GitHub and click the pencil icon.
2. Change the text between the quote marks.
3. Commit. The live site updates in about 30 seconds.

If a page goes blank after an edit, a quote mark or comma is usually missing.

## Adding photos
Drop `p27.webp` (≈2000px long edge) and `p27-t.webp` (≈640px) into `photos/`,
then raise the `26` in `PHOTOS` to `27`.
