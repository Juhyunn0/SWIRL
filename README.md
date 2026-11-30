# SWIRL project page

Project page for **SWIRL: Trained Dry, Deployed Wet: Precise Underwater Manipulation from Land Demonstrations and Simulation**.

Live at https://juhyunn0.github.io/SWIRL/

A static site (Bulma 0.9.1). GitHub Pages serves it from the root of the `main` branch,
so every push to `main` updates the live page within a minute or two.

## Preview locally

```bash
python3 -m http.server 8000   # run from this folder
```

Then open http://localhost:8000.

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
