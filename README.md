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

## Update the teaser figure

The cover shows Fig. 1, rendered from `pic/rss-v26-fig1-teaser.pdf` to WebP at four widths
(`static/images/teaser-*.webp`, so the browser can pick a sharp size for each screen) plus a JPEG
for browsers without WebP. The title shrinks on short screens so the whole figure fits on the first screen
of laptops, desktops and tablets; landscape phones scroll to it.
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

Then update the `alt` text of the `<img>` in `index.html` if the figure shows something new.
If the new figure has a different shape, also update the `868` in the first command, the `width` and `height`
of the `<img>` (the size of `teaser-1344.jpg`), and the `3.097` aspect ratio (and its `1344 x 434` comment)
in `.swirl-teaser` in `static/css/index.css`.

## Add the teaser video

1. Save the clip as `static/videos/teaser.mp4`. Keep it small: GitHub rejects files over 100 MB
   (the UMI-Underwater 1080p teaser is about 24 MB). For example:
   ```bash
   ffmpeg -i raw.mov -vf "scale='min(1920,iw)':-2" -c:v libx264 -crf 26 -preset slow -pix_fmt yuv420p -an -movflags +faststart static/videos/teaser.mp4
   ```
2. In `index.html`, delete the two comment lines around the "Teaser video" block.

The video covers the animated water placeholder on tablets and desktops, and the dark overlay keeps the title readable.
Phones (768px and narrower) keep the water placeholder and don't download the clip.
The comment above the block shows how to add a separate portrait clip for phones, as UMI-Underwater does.

## Credits

Website template adapted from [UMI-Underwater](https://umi-under-water.github.io/),
[UMI on Legs](https://umi-on-legs.github.io/) and [Nerfies](https://nerfies.github.io/).
