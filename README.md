# Soil Texture Triangle (UK / SSEW)

A static, single-page web app that reproduces the R `soiltexture` workflow
(`TT.plot` + `TT.points` + `TT.text`) in the browser, so it can be hosted
for free on GitHub Pages — no server, no build step.

## What it does

- Plots Clay / Silt / Sand samples on a ternary (triangular) diagram
- Editable data table in the sidebar — add/remove rows, edit CLAY/SILT/SAND,
  per-point colour, label position (above/below/left/right), and per-point
  label size
- Global controls for point size/shape, label font size/weight/colour, grid,
  and an optional (approximate) UK classification-class overlay
- CSV import/export of your sample table
- PNG export of the finished plot (1x and 2.5x resolution)

## Running locally

No build tools needed — it's a single HTML file.

```bash
# from this folder
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just double-click `index.html` to open it directly in a browser.

## Deploying to GitHub Pages via GitHub Actions

1. Create a new GitHub repository and push this folder's contents to the
   `main` branch (this repo already includes
   `.github/workflows/deploy.yml`).
2. In the repository, go to **Settings → Pages** and under **Build and
   deployment → Source**, choose **GitHub Actions** (not "Deploy from a
   branch").
3. Push to `main` (or re-run the workflow from the **Actions** tab). The
   included workflow builds and publishes automatically on every push.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## About the UK classification overlay

The 11 background class regions (Sand, Sandy Loam, Clay, etc.) are built
directly from the coordinates R's `TT.plot()` itself uses — exported via:

```r
library(soiltexture)
v <- TT.vertices.tbl(class.sys = "UK.SSEW.TT")
c <- TT.classes.tbl(class.sys = "UK.SSEW.TT")
write.csv(v, "uk_ssew_vertices.csv", row.names = FALSE)
write.csv(c, "uk_ssew_classes.csv", row.names = FALSE)
```

`v` gives the clay/silt/sand coordinates of each of the 20 vertices in the
triangle; `c` lists which vertices bound each of the 11 classes. Those are
baked into the `UK_CLASSES` array in `index.html`, so the overlay matches R
exactly (in triangle-space) rather than being an approximation. If the
underlying package definitions are ever revised upstream, re-run the
snippet above and swap the array's contents.

## File structure

```
.
├── index.html                     # the whole app (HTML + CSS + JS)
├── .github/workflows/deploy.yml   # GitHub Pages deployment
└── README.md
```
