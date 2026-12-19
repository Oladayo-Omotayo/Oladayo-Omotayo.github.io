# Oladayo Emmanuel Omotayo — Portfolio Website

Personal portfolio site for **Oladayo Emmanuel Omotayo**, Data Scientist / Senior Data
Analyst and MSc Data Science student at the University of Aberdeen.

- GitHub: https://github.com/Oladayo-Omotayo
- LinkedIn: https://www.linkedin.com/in/oladayo-omotayo-8b1675229

## About this site

A single-page, self-contained static site: plain HTML, CSS and a small amount of
JavaScript. There are no external dependencies (no CDNs, fonts, analytics or tracking),
so it works offline, loads fast, and is suitable for GitHub Pages as-is.

```text
index.html          Page content (hero, about, projects, figures, experience, contact)
assets/style.css    Styles — responsive, dark/light friendly, accessible
assets/main.js      Mobile nav, theme toggle, scroll reveal, footer year
assets/fig-*.svg    Figures copied from the linked project repositories
```

## Publishing with GitHub Pages

Because this repository is named `Oladayo-Omotayo.github.io`, GitHub Pages can serve it
as a user site at `https://oladayo-omotayo.github.io/` once Pages is enabled.

> **This may be a manual step:** pushing the code alone does not necessarily turn Pages
> on. After pushing, enable it once in the repository settings:

1. Open the repository on GitHub and go to **Settings**.
2. In the left sidebar, open **Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Set the branch to **`main`** and the folder to **`/ (root)`**, then click **Save**.
5. Wait a minute or two, then visit `https://oladayo-omotayo.github.io/`.

No custom domain is configured; adding one later is optional and would be done in the
same Settings → Pages screen.

## Updating

Edit `index.html` (content), `assets/style.css` (design) or `assets/main.js`
(behaviour), commit and push to `main`. GitHub Pages redeploys automatically.
Project figures live in `assets/`; when a project repository produces a new figure,
copy the SVG over the matching `assets/fig-*.svg` file.

To preview locally, open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```
