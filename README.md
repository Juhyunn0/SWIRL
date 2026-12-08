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

## After changing the styles

`index.html` loads `static/css/index.css?v=…`. Change the `v` value (to anything new, such as the first
characters of `md5 -q static/css/index.css`) whenever you change `index.css`. GitHub Pages lets browsers
reuse a file for 10 minutes, so without a new `v` a visitor can get the new page with the old styles.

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
top and bottom of the clip (about 8% each at 1440 × 780, 11% at 1920 × 950 and 15% at 1366 × 625, the window of a 1366 × 768 laptop), and phones
show only the middle third of its width.

The `.overlay` in `static/css/index.css` darkens the video most behind the text (0.42) and least at the
edges (0.12). Raise the first value if the text is hard to read on a new clip, or lower the last to show
more color at the edges. The background color of `.hero.is-link.swirl-hero` is the clip's average color,
shown until the poster loads.

The clip plays by itself for every visitor, and the round button in the bottom-right corner of the cover
pauses and resumes it. The script in `index.html` starts it; the `<video>` has no `autoplay` attribute on
purpose, because Safari in Low Power Mode draws its own large play button over a video that has one.
Safari on a Mac or iPhone in Low Power Mode plays no video until the visitor clicks or taps, so there the
script shows the same MP4 as an image, which Safari still plays (it does the same when a visitor has set
Safari never to autoplay); after a pause, pressing play switches to the video itself. Other browsers that
hold video back start the clip at the first click or tap on the page.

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

## Figures and the results table

Figures from the paper sit below the text of their section, without captions:

| Section | PDF in `pic/` | Images in `static/images/` |
| --- | --- | --- |
| Policy from Land Demonstrations | `rss-v11-fig2-policy.pdf`, `rss-v13-fig5-tasks.pdf` | `fig-policy-*`, `fig-tasks-*` |
| CFD-Informed Simulation | `rss-v7-fig3-control.pdf` | `fig-control-*` |
| System | `system.pdf` | `fig-system-*` |

Each figure is a WebP at 960, 1440 and 1920 px wide (the browser picks a sharp size for each screen) plus
a 1440 px JPEG for browsers without WebP. `system.pdf` is made of pictures rather than drawings (the larger
is 1368 px wide), so it is rendered at about that resolution, 1370 px, and at 960 px, with a 960 px JPEG.
After changing a figure, regenerate the images (needs `brew install poppler imagemagick webp`):

```bash
bash -c '
for spec in policy:rss-v11-fig2-policy tasks:rss-v13-fig5-tasks control:rss-v7-fig3-control; do
  name=${spec%%:*}; pdf=pic/${spec#*:}.pdf
  # Exactly 1920 px wide, since the figures have frame lines at both edges; the last row is only
  # partly covered by the page and would be drawn as a light edge, so it is dropped.
  pdftocairo -png -singlefile -scale-to-x 1920 -scale-to-y -1 "$pdf" /tmp/$name
  magick /tmp/$name.png -gravity South -chop 0x1 /tmp/$name.png
  for w in 960 1440 1920; do
    magick /tmp/$name.png -filter Lanczos -resize ${w}x -strip /tmp/$name-$w.png
    cwebp -q 85 -m 6 -sharp_yuv /tmp/$name-$w.png -o static/images/fig-$name-$w.webp
  done
  magick /tmp/$name-1440.png -strip -quality 84 -interlace JPEG static/images/fig-$name-1440.jpg
done
pdftocairo -png -singlefile -scale-to-x 1370 -scale-to-y -1 pic/system.pdf /tmp/system
magick /tmp/system.png -gravity South -chop 0x1 /tmp/system.png
magick /tmp/system.png -filter Lanczos -resize 960x -strip /tmp/system-960.png
cwebp -q 85 -m 6 -sharp_yuv /tmp/system.png -o static/images/fig-system-1370.webp
cwebp -q 85 -m 6 -sharp_yuv /tmp/system-960.png -o static/images/fig-system-960.webp
magick /tmp/system-960.png -strip -quality 84 -interlace JPEG static/images/fig-system-960.jpg
'
```

If a figure changes shape, update the `height` of its `<img>` in `index.html` (the height of its JPEG), and
update its `alt` text if it shows something new: screen readers read the `alt` text in place of the figure.
If a system picture is replaced by one of a different size, change 1370 to the width of its larger picture
in the new PDF (`pdfimages -list pic/system.pdf` shows it), here and in the `srcset` in `index.html`.
When an image is replaced under the same file name, change the `?v=` after its file names in `index.html`
(the system figure has one), or add one: browsers may otherwise show the old image for up to 10 minutes.

The table in Where Precision Comes From is Table I of the paper, written out in `index.html` with its caption.
To change a result, edit its cell; `<strong>` marks the best result in each row.

## Fill in the links

Each of the Paper, arXiv, Video and Code links is in `index.html` twice: in the bar at the top of the cover
(1024px and wider) and as a button under the authors (phones and tablets). Paper and arXiv open the paper's
arXiv page, https://arxiv.org/abs/2612.09232. Video and Code show on the page but do nothing until they
have an address: for each, add `href="..."` to both of its `<a>` tags and delete `title="Coming soon"`
from both. To change an address, change it in both places.

To host the paper PDF here instead, as UMI-Underwater does, save it in `static/pdfs/` and link Paper to
`./static/pdfs/<name>.pdf`. When Paper links to a PDF, put `<span class="is-sr-only"> (PDF)</span>` after
`<span>Paper</span>` in both places, so screen readers say that it opens a PDF.

The BibTeX at the end of the page cites the arXiv preprint (`journal = {arXiv preprint arXiv:2612.09232}`);
when the paper appears at a venue, replace that line.

## Authors

The names on the cover link to each person's homepage, and the corresponding contact is under them. The
Paper, Authors, and BibTeX section at the end of the page shows each person's photo and name with the same
link, then the BibTeX. Each homepage address is in `index.html` three times (the name on the cover, and the
photo and the name at the end); change all three when one moves. Keunjae Kwak has no homepage yet: his
photo and name are plain text, and a comment next to them says how to link them.

Photos are 384 × 384 JPEGs in `static/images/people/`, cropped square around the face; they show at 128px,
so they stay sharp on phones with 3x screens. To add or replace one (needs `brew install imagemagick`):

```bash
magick NEW-PHOTO.jpg -auto-orient -profile "/System/Library/ColorSync/Profiles/sRGB Profile.icc" \
  -crop 600x600+85+0 +repage -filter Lanczos -resize 384x384 -strip -quality 82 -interlace JPEG \
  static/images/people/first-last.jpg
```

`600x600+85+0` is the square to keep: its size, then its left and top edge in the original photo's pixels.
Choose it so the head fills about half of the square. The `-profile` step converts photos from an iPhone or
a Mac screenshot (Display P3) to the colors browsers expect. A new person also needs an `<li>` in the
`swirl-people` list (copy one) and their name in the cover's author list and in the BibTeX.

## Sections

The tabs at the bottom of the cover link to the sections below it by id
(`#policy`, `#controller`, `#simulation`, `#results`, `#system`). Fig. 1 (`#overview`) comes before them
and has no tab. As on UMI-Underwater, the System & Paper tab leads to System, and Paper, Authors, and
BibTeX (`#paper`) follows it as the last section. To rename a section, change both its tab and its `<h2>`;
to add one, copy a `<section class="section swirl-section">` with a new `id` and add a tab with the
matching `href`.
Five tabs of this length fit in one row from 1024px wide and wrap to two rows on tablets (and on wider
screens only when a reader enlarges text spacing); a sixth would need shorter titles. Phones don't show the
tabs, as on UMI-Underwater.

The page always opens at the cover: a short script in `<head>` stops the browser from bringing back the
old scroll position on reload and drops a `#id` from the address, and the tabs scroll to their section
without adding one. So a link to `…/SWIRL/#results` opens at the cover too.

## Credits

Website template adapted from [UMI-Underwater](https://umi-under-water.github.io/),
[UMI on Legs](https://umi-on-legs.github.io/) and [Nerfies](https://nerfies.github.io/).
