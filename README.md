# Swim-out-of-Sim project page

Project page for **Swim-out-of-Sim: Precise and Robust Underwater Manipulation with Sim-to-Real Controller**.

Live at https://juhyunn0.github.io/SWIRL/

A static site (Bulma 0.9.1). GitHub Pages serves it from the root of the `main` branch,
so every push to `main` updates the live page within a minute or two.

## Preview locally

```bash
python3 -m http.server 8000   # run from this folder
```

Then open http://localhost:8000.

## Change the cover video

The cover plays `static/videos/teaser.mp4` (1920 × 1080) on tablets and desktops, and
`static/videos/teaser-mobile.mp4` (a 608 × 1080 crop of its center) on phones, so phones download less.
Before a clip starts, the cover shows its first frame (`static/images/cover-poster.webp` and
`cover-poster-mobile.webp`). To use a new 1920 × 1080 clip, save it as `pic/par_reveal.mp4`, or change
`SRC` below, and run from this folder (needs `brew install ffmpeg webp`):

```bash
bash -c '
SRC=pic/par_reveal.mp4
SET="setparams=color_primaries=bt709:color_trc=iec61966-2-1:colorspace=bt709:range=tv"
X="colorprim=bt709:transfer=iec61966-2-1:colormatrix=bt709"
ffmpeg -y -i "$SRC" -an -vf "$SET" -c:v libx264 -preset slow -crf 24 -profile:v high -level:v 4.1 \
  -pix_fmt yuv420p -x264-params "$X" -movflags +faststart static/videos/teaser.mp4
ffmpeg -y -i "$SRC" -an -vf "crop=608:1080:656:0,$SET" -c:v libx264 -preset slow -crf 25 -profile:v high \
  -pix_fmt yuv420p -x264-params "$X" -movflags +faststart static/videos/teaser-mobile.mp4
M="in_color_matrix=bt709:in_range=tv:out_range=pc"
ffmpeg -y -i "$SRC" -frames:v 1 -vf "scale=1920:-2:flags=lanczos:$M,format=rgb24" /tmp/cover-poster.png
ffmpeg -y -i "$SRC" -frames:v 1 -vf "crop=608:1080:656:0,scale=608:1080:flags=lanczos:$M,format=rgb24" /tmp/cover-poster-mobile.png
cwebp -q 80 -m 6 -sharp_yuv /tmp/cover-poster.png -o static/images/cover-poster.webp
cwebp -q 80 -m 6 -sharp_yuv /tmp/cover-poster-mobile.png -o static/images/cover-poster-mobile.webp
'
```

The color settings (`SET`, `X` and `M`) make Safari show the same colors as Chrome, and the posters match
the clips, so the colors don't jump when a clip starts. Keep the clips small: GitHub rejects files over
100 MB, and these are about 4.3 MB and 1.5 MB.

Keep the action in the middle of the frame. From 1024px wide the links bar and the section tabs cover the
top and bottom of the clip (about 8% each at 1440 × 780, 11% at 1920 × 950 and 15% at 1366 × 768), and phones
show only the middle third of its width.

The `.overlay` in `static/css/index.css` darkens the video most behind the text (0.42) and least at the
edges (0.12). Raise the first value if the text is hard to read on a new clip, or lower the last to show
more color at the edges. The background color of `.hero.is-link.swirl-hero` is the clip's average color,
shown until the poster loads.

The round button in the bottom-right corner of the cover pauses and resumes the clip. Visitors who turn on
reduced motion in their system settings see the poster; the clip loads only if they press that button.

## Fig. 1

Fig. 1 of the paper sits right below the cover, with the paper's caption. It is rendered from
`pic/rss-v26-fig1-teaser.pdf` to WebP at four widths (`static/images/teaser-*.webp`, so the browser can pick
a sharp size for each screen) plus a JPEG for browsers without WebP.
After changing the figure, regenerate the images (needs `brew install poppler imagemagick webp`):

```bash
# Renders 4 px wider and crops back to 2688 x 868, so the page's partial last row and column aren't drawn as a light edge.
pdftocairo -png -singlefile -scale-to-x 2692 -scale-to-y -1 -W 2688 -H 868 pic/rss-v26-fig1-teaser.pdf /tmp/teaser
for w in 960 1344 2016 2688; do
  magick /tmp/teaser.png -filter Lanczos -resize ${w}x -strip /tmp/teaser-$w.png
  cwebp -q 85 -m 6 -sharp_yuv /tmp/teaser-$w.png -o static/images/teaser-$w.webp
done
magick /tmp/teaser-1344.png -strip -quality 84 -interlace JPEG static/images/teaser-1344.jpg
```

Then update the `alt` text of the `<img>` and the `<figcaption>` in `index.html` if the figure shows
something new. If the new figure has a different shape, also update the `868` in the first command and the
`width` and `height` of the `<img>` (the size of `teaser-1344.jpg`).

## Fill in the links

The Paper, arXiv, Video and Code links show on the page but do nothing until they have an address.
Each one is in `index.html` twice: in the bar at the top of the cover (1024px and wider) and as a button
under the authors (phones and tablets). For each link, add `href="..."` to both of its `<a>` tags and
delete `title="Coming soon"` from both.

To host the paper PDF here, as UMI-Underwater does, save it in `static/pdfs/` and link it as
`./static/pdfs/<name>.pdf`. When Paper links to a PDF, put `<span class="is-sr-only"> (PDF)</span>` after
`<span>Paper</span>` in both places, so screen readers say that it opens a PDF.

Once the paper is on arXiv, replace the "coming soon" line at the end of the System & Paper section with
the BibTeX.

## Sections

The tabs at the bottom of the cover link to the sections below it by id
(`#policy`, `#controller`, `#simulation`, `#results`, `#paper`). Fig. 1 (`#overview`) comes before them
and has no tab. To rename a section, change both its tab and its `<h2>`; to add one, copy a
`<section class="section swirl-section">` with a new `id` and add a tab with the matching `href`.
Five tabs of this length fit in one row from 1024px wide and wrap to two rows on tablets (and on wider
screens only when a reader enlarges text spacing); a sixth would need shorter titles. Phones don't show the
tabs, as on UMI-Underwater.

## Credits

Website template adapted from [UMI-Underwater](https://umi-under-water.github.io/),
[UMI on Legs](https://umi-on-legs.github.io/) and [Nerfies](https://nerfies.github.io/).
