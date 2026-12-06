# SANA-map, Project Page

Static project website for **From Words to Rows: Prompt-Conditioned Real-Time Semantic
Mapping for Agricultural Robots** (SANA-map, SATNAC). Plain HTML/CSS (Bulma + Font Awesome
via CDN), no build step.

Live at: <https://travimadox.github.io/sana-map-page/>

## Preview locally

```bash
cd website
python3 -m http.server 8000
# open http://localhost:8000
```

(Opening `index.html` directly with `file://` also works, but a local server avoids any
path quirks.)

## Deploy to GitHub Pages

### Option A: project page (`https://<user>.github.io/sana-map-page`)
1. Create a repo (this one is `sana-map-page`, distinct from the `SANA-map` code repo since
   GitHub repo names collide case-insensitively) and push the **contents of this `website/`
   folder** to it (so `index.html` is at the repo root).
2. Repo **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*,
   Branch = `main`, folder = `/ (root)`. Save.
3. Live in ~1 min at `https://<user>.github.io/sana-map-page/`.

### Option B: user/organization page (`https://<user>.github.io`)
Push these files to the repo named exactly `<user>.github.io`, root folder, Pages on.

> `.nojekyll` (included) tells Pages to serve files as-is. Keep it.

## Before you go public

Remaining `TODO`s in `index.html`:

- **Venue badge**: currently `SATNAC 2026 · Full Paper`. Update to the accepted/presented
  status (and the correct year) before publishing.
- **Code** button: done, points to `https://github.com/Travimadox/SANA-map`.
- **Paper PDF**: `static/pdf/paper.pdf` is a copy of
  `satnac_full_paper/paper_uct/SANA-map_UCT.pdf` (the UCT-blue galbot-template typeset, used
  here for its look; `satnac_full_paper/IEEE-conference-template-062824.tex` remains the
  authoritative/submission source). Re-copy whenever either is recompiled.
- **Link previews**: done, `og:image` / `twitter:image` / `og:url` point at the absolute
  `https://travimadox.github.io/sana-map-page/...` URLs.

If the paper is under anonymous review anywhere, keep the repo/page private until it is
accepted; the page carries author names, affiliations, and logos.

## Scholarly metadata (keep in sync)

`index.html` carries Google Scholar `citation_*` tags, Dublin Core tags and a Schema.org
`ScholarlyArticle` JSON-LD block. If the title, authors, abstract, DOI or venue change, update
all three plus the visible text and the BibTeX entry. The DOI used is the Zenodo **concept** DOI
`10.5281/zenodo.24899135` (always resolves to the latest version).

Recompiling the paper drops the PDF Title/Author metadata unless the LaTeX source sets
`\hypersetup{pdftitle=..., pdfauthor=...}`; otherwise re-apply it to `static/pdf/paper.pdf`
(e.g. with pikepdf) after re-copying.

`sitemap.xml` and `robots.txt` live here for reference, but crawlers only read
`https://travimadox.github.io/robots.txt`, so the sitemap must also be listed there or submitted
in Google Search Console.

## Regenerating the figure images

Figure PNGs are rendered from the paper's `figures/*.pdf` at 200 dpi:

```bash
cd satnac_full_paper/figures
OUT=../../website/static/images/figs
for f in indoor_hero outdoor_overlay outdoor_drift outdoor_detector; do
  pdftocairo -png -r 200 -singlefile "$f.pdf" "$OUT/$f"
done
```

The site photos are full, uncropped shots of each site, resized for the web:

```bash
IMG=website/static/images
convert Berryfarm.jpeg -resize 1600x -quality 86 -strip "$IMG/site_farm.jpg"
convert Inddor.jpeg    -resize 1600x -quality 86 -strip "$IMG/site_indoor.jpg"
```

## Live-mapping GIFs

`static/images/media/` holds four animated GIFs pulled from real onboard runs (not
rendered/synthetic): a 4-panel live view (RGB, detections, depth, growing map) and a
map-only reconstruction, for both the indoor test bed and Greendale Berry Farm.

| File | Source |
|---|---|
| `indoor_mapping_process.gif` | `Results/Pseudoagriculture/Run_9/web_media/run9_mapping_process.gif` |
| `indoor_slam_map.gif` | `Results/Pseudoagriculture/Run_9/web_media/run9_slam_map.gif` |
| `farm_mapping_process.gif` | `Results/FieldTest2026_4_Larger_4/web_media/fieldtest4_mapping_process.gif` |
| `farm_slam_map.gif` | `Results/FieldTest2026_4_Larger_4/web_media/fieldtest4_slam_map.gif` |

(paths relative to the `Object-Goal-Navigation` research repo). The `*_mapping_process`
pair is large (5-6 MB each); the `*_slam_map` pair is small (~175 KB each). Re-copy from
source whenever a new run's `web_media/` output should replace them.

## Structure

```
website/
├── index.html
├── .nojekyll
├── README.md
├── robots.txt, sitemap.xml
└── static/
    ├── css/index.css
    ├── pdf/paper.pdf
    └── images/
        ├── site_farm.jpg, site_indoor.jpg, og-image.jpg
        ├── favicon.svg, favicon-32.png, apple-touch-icon.png
        ├── logos/  uct.png, aru.png, icg.svg
        ├── media/  indoor_mapping_process.gif, indoor_slam_map.gif,
        │           farm_mapping_process.gif, farm_slam_map.gif
        └── figs/   indoor_hero.png, outdoor_overlay.png, outdoor_drift.png,
                    outdoor_detector.png (+ other paper figures, unused)
```

Template adapted from the [Nerfies](https://github.com/nerfies/nerfies.github.io) project
page (CC BY-SA 4.0), matching the sibling SANA ICRA project page.
