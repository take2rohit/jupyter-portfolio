# jupyter-portfolio

A portfolio site that masquerades as a Jupyter notebook — markdown headings, code cells, dataframes, plots, an interactive REPL. Static HTML + React 18 + Babel-in-browser; no build step.

**Live demo:** https://take2rohit.github.io/jupyter-portfolio/

## Quick start

The site is fully static — there is nothing to build or install. Just serve the files over HTTP:

```bash
# from the repo root, any of these work
python3 -m http.server 8000
# or
npx serve .
# or
busybox httpd -f -p 8000
```

Then open `http://localhost:8000`.

> Opening `index.html` directly via `file://` will fail because the browser blocks loading `app.jsx` cross-origin. Always serve over HTTP.

## File layout

```
.
├── index.html        # entry point — loads React, Babel, then app.jsx
├── app.jsx           # all UI components (transformed in-browser by Babel)
├── data.js           # window.PORTFOLIO — single source of truth for content
├── styles.css        # notebook theming, syntax colors, layout
├── *.yml             # legacy/source-style content (NOT loaded by the site)
├── img/              # profile photo + skill icons
├── uploads/          # screenshots and figures referenced in projects/news
└── .nojekyll         # tells GitHub Pages to serve files verbatim
```

## Updating content

Edit **`data.js`**. That is the only content file the page actually reads (`window.PORTFOLIO` is consumed by `app.jsx`).

The object has these keys, each rendered by a different "cell":

| Key             | What it powers                              |
| --------------- | ------------------------------------------- |
| `about`         | Header bio, name, links                     |
| `experience`    | Experience cells                            |
| `news`          | News table                                  |
| `publications`  | BibTeX-styled publication list with sort/filter |
| `projects`      | Project gallery                             |
| `skills`        | Radar chart (`level` is 0–100)              |
| `courses`       | Coursework list                             |
| `patents`       | Patents list                                |

Example — adding an experience entry:

```js
experience: [
  {
    company: "NASA IMPACT",
    url: "https://impact.earthdata.nasa.gov",
    title: "Computer Scientist II",
    date: "May 2024 — Present",
    location: "Huntsville, AL",
    desc: "One-paragraph summary, plain text."
  },
  // ...
]
```

The `.yml` files (`experience.yml`, `news.yml`, etc.) are kept around as a human-friendlier mirror but **are not loaded** by the page. If you maintain them, mirror your changes into `data.js`.

## Adding images

Drop the file into `img/` or `uploads/` and reference it by relative path in `data.js` (e.g. `"img/rohit.png"`).

## Deployment

GitHub Pages serves this repo from the default branch at `https://take2rohit.github.io/jupyter-portfolio/`. To redeploy after a content change:

```bash
git add data.js
git commit -m "update: news + experience"
git push
```

Pages rebuilds automatically. Check the build status with `gh api repos/take2rohit/jupyter-portfolio/pages/builds/latest --jq '.status'`.

### Custom domain

To serve under a custom domain, add a `CNAME` file with one line (e.g. `portfolio.example.com`) and configure the DNS A/CNAME records per [GitHub's docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Tech notes

- React 18 and Babel Standalone are loaded from unpkg with SRI hashes pinned in `index.html`. If unpkg goes down, the page goes down — for production use, vendor those scripts locally.
- `<script type="text/babel" src="app.jsx">` ships JSX directly to the browser. Transform happens at page load (~150–300 ms). Acceptable for a portfolio; not what you want for a heavy app.
- The interactive REPL is a sandboxed `eval` for a small allowlist of demo expressions. See `EggCell` in `app.jsx`.

## License

Personal portfolio content. Code structure may be reused.
