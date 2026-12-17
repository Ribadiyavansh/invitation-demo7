# Images for design 7 · Curtain Reveal, Ivory Garden

Everything here comes from Google Flow (Nano Banana, 2K), was resized and compressed into `images/`, and had Flow's small four-point sparkle watermark (bottom right) patched over with nearby paper in Python (PIL).

The vignettes are painted on plain white paper on purpose. The page lays them onto the ivory paper with `mix-blend-mode: multiply`, so the white disappears and only the paint stays.

The curtain folds, tassel cord, wash shapes behind the text, path map, plant markers, coin, ripple, butterfly and pressed-flower mark are **SVG/CSS inside `index.html`**.

| File | Used for |
|---|---|
| `garden-fountain.jpg` | Hero garden behind the curtains, with the names in the empty sky |
| `voile.jpg` | Painted texture inside each curtain panel (the second panel is mirrored) |
| `paper.jpg` | Cold-press paper under the whole garden walk |
| `v-wisteria.jpg`, `v-peony.jpg`, `v-lavender.jpg`, `v-hydrangea.jpg` | Event vignettes: Mehendi, Sangeet, Wedding, Reception |
| `v-bench.jpg` | Welcome stop: bench with two small faceless figures |
| `og-cover.jpg` | Link preview: a screenshot of the page (see below) |

## Shared style line (added to every prompt)

Loose hand-painted watercolour on cold-press paper, transparent washes, visible pencil under-drawing, granulating pigment, hard blooming edges where wet paint dried, small paint splatters, a lot of untouched white paper, an imperfect human hand, soft pastel palette of lavender, wisteria violet, blush pink, dusty rose, sage green and pale stone grey. Not digital, not glossy, not symmetrical, no outlines in black, no text, no signature, no watermark, no border.

## Prompts

**garden-fountain.jpg (9:16).** A formal garden in morning light, painted in watercolour. A three-tier pale stone fountain stands in the centre, its base about 62% down the frame, with thin water falling from each tier into a round basin. A gravel path leads from the bottom edge to the fountain. Lavender borders and blush peony and white hydrangea bushes on both sides, wisteria hanging in from the top left and top right corners. The top 35% of the frame is pale washed sky, almost empty white paper. No people, no animals, no buildings, no arches.

**voile.jpg (9:16).** A single sheer voile curtain painted in watercolour, filling the whole frame edge to edge, hanging in long vertical soft folds from top to bottom. Pale blush pink washes that fade into cool lavender toward the bottom, darker violet in the deep fold shadows, white paper showing through as highlights on the fold ridges. No rod, no rings, no window, no background, no tassel.

**paper.jpg (9:16).** Flat top-down photograph of a blank sheet of warm ivory cold-press watercolour paper, filling the frame edge to edge, visible soft tooth texture, very even soft daylight, no shadows, no vignette, no marks, no objects, no edges. (Photograph, no style line.)

**v-wisteria.jpg (1:1).** A small watercolour vignette in the centre of a white sheet: a short garden walk under hanging wisteria, long drooping violet and lavender flower clusters, a few green leaves, a little gravel underneath. Fades loosely into white paper on every side.

**v-peony.jpg (1:1).** A small watercolour vignette in the centre of a white sheet: a low bed of blush and dusty rose peonies in full bloom with buds and sage leaves, a few string lights looping loosely above. Fades loosely into white paper on every side.

**v-lavender.jpg (1:1).** A small watercolour vignette in the centre of a white sheet: rows of lavender running toward a small pale stone fountain in the distance, two thin white ribbons tied on a low post in front. Fades loosely into white paper on every side.

**v-hydrangea.jpg (1:1).** A small watercolour vignette in the centre of a white sheet: white and pale blue-lavender hydrangea bushes along a low stone terrace edge at dusk, a few glass lanterns with soft warm light on the stone. Fades loosely into white paper on every side.

**v-bench.jpg (1:1).** A small watercolour vignette in the centre of a white sheet: a white wrought-iron garden bench under a sprig of wisteria. On it sit two small figures seen from behind, a bride in a blush lehenga with her dupatta over her head and a groom in an ivory sherwani, faces not visible, very loosely painted, tiny in the frame. A watering can on the grass. Fades loosely into white paper on every side.

## Remaking the link preview for a new couple

With a local server running in the repo folder (`python -m http.server 8777`):

```
"C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --hide-scrollbars --window-size=1200,630 --virtual-time-budget=6000 --screenshot=og.png "http://localhost:8777/invitation-7-curtain-garden/?lang=en&og"
```

Save `og.png` as `images/og-cover.jpg`, then run `node build-single.js`.

## Handy links

- `?lang=gu`, `?lang=hi`, `?lang=en`: open in one language.
- `?open`: skip the curtain (for checking the page).
- `?demo`: opens the curtain, walks through every stop and tosses a coin by itself, for screen-recording a sales reel.
- `?og`: the still frame used for the link preview.
