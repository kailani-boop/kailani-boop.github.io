# kailani-boop.github.io

Personal website for **Kailani Latimer**, a Master of Environmental Data Science (MEDS) student at the Bren School of Environmental Science & Management, UC Santa Barbara.

🌐 **Live site:** <https://kailani-boop.github.io>

The site has a short bio, an About page with my education, skills, and experience, and a blog where I post environmental data science projects.

## Blog posts

| Post | Topics |
|------|--------|
| [Lights Out in Houston](https://kailani-boop.github.io/posts/houston-blackout/) | Remote sensing, VIIRS night lights, OpenStreetMap, spatial analysis in R |
| [Before and After the Flames: Mapping the Eaton and Palisades Fires with Python](https://kailani-boop.github.io/posts/eaton-palisades-fires/) | Remote sensing, Landsat false color imagery, land cover statistics, STAC catalogs, geospatial analysis in Python |
| [Bluff Retreat from Ellwood to Goleta Beach: Does Development Matter?](https://kailani-boop.github.io/iv-bluff-erosion/reports/iv_bluffs.html) | Statistics, modeling, R, DAGs |

## Repository structure

```
kailani-boop.github.io/
├── _quarto.yml          # site settings (navbar, theme, output folder)
├── index.qmd            # homepage
├── about.qmd            # about page
├── blog.qmd             # blog listing page
├── styles.css           # custom styling
├── posts/               # one folder per blog post
│   └── houston-blackout/
│   │   └── index.qmd
│   └── eaton-palisades-fires/
│       ├── index.qmd
│       ├── fire-post.jpg
│       └── preview.png
├── _freeze/             # saved results of code chunks (so posts don't re-run)
└── docs/                # rendered website (published by GitHub Pages)
```

## Built with

- [Quarto](https://quarto.org/) for the website and blog
- R (`tidyverse`, `sf`, `stars`, `terra`, `tmap`) for analysis
- Python (`geopandas`, `xarray`, `rioxarray`, `pystac-client`, `pandas`, `matplotlib`) for analysis
- GitHub Pages for hosting

## Rendering the site locally

```bash
quarto preview   # live preview in your browser
quarto render    # build the site into docs/
```

Then commit and push. GitHub Pages publishes from the `docs/` folder on the `main` branch.

## Data

Data used in blog posts is **not stored in this repo** because of file size (it's listed in `.gitignore`). Each post links to its original data sources. Posts render from the saved results in `_freeze/`, so the site can be rebuilt without the raw data.