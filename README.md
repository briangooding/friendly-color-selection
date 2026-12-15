# Friendly Color Selection

Pick a color from a photo and get its hex code and matching palettes

## Live
https://briangooding.github.io/friendly-color-selection/

## What it does
- Live camera capture (or choose an existing photo)
- Tap or drag on the picture to pick a color, with a magnifier
- Hex, RGB and HSL values — tap any color to copy its hex code
- Complementary, split-complementary, analogous, triadic and tetradic palettes, plus tints and shades
- A paint-mixing recipe from common artist tube paints
- Closest store paint colors from Sherwin-Williams, Benjamin Moore, Lowe's (Valspar) and The Home Depot (Behr)

## How to use
Open the Live link. It is installable to a phone's home screen and works offline after the first visit.

## Run locally
It is a static site with no build step. The camera needs a secure page, so serve it from `localhost` (or over HTTPS):

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## How it's built
Plain HTML, CSS and JavaScript (`index.html`, `app.js`, `style.css`, `sw.js`, `manifest.webmanifest`).

The paint lists in `data/` are snapshots and may not include every current color. Sherwin-Williams, Valspar and Behr come from [colornerd](https://github.com/jpederson/colornerd) (MIT); Benjamin Moore comes from the manufacturer snapshot in [undertone](https://github.com/josh-williams/undertone). This project is not affiliated with any of these brands.

## Deploy
GitHub Pages serves the repository (the camera needs HTTPS, which Pages provides). Pushing to `main` updates the live site.
