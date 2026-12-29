# Swapnil's Sweets — Cake Shop

> **My first project published on GitHub — hand-coded HTML/CSS, no AI tools.**

[![HTML5](https://img.shields.io/badge/HTML5-Hand--coded-E34F26?logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-Hand--coded-1572B6?logo=css3&logoColor=white)](pro.css)
[![Static Site](https://img.shields.io/badge/Static-No%20Build%20Step-2b2b2b)](index.html)

<p align="center">
  <img src="docs/readme/hero.jpg" alt="Swapnil's Sweets homepage" width="900">
</p>

<p align="center">
  <img src="docs/readme/rose-cake.jpg" alt="Rose Paradise cake" width="290">
  <img src="docs/readme/mix-cake.jpg" alt="Mix Fruit cake" width="290">
  <img src="docs/readme/blackfrost-cake.jpg" alt="Black-Frost cake" width="290">
</p>

<details>
<summary><b>Watch a real homepage scroll capture (GIF)</b></summary>

<p align="center">
  <img src="docs/readme/preview.gif" alt="Scrolling through the Swapnil's Sweets catalog" width="900">
</p>

</details>

A multi-page static cake shop website — the **first project I ever pushed to GitHub**, written by hand in HTML and CSS while learning the basics. Kept as-is, because that's where it started.

## What's inside

- Warm brown/cream storefront design with a navigation bar and hero section.
- Product catalog with cakes such as Summer Strawberry, ICE Cake, Black-Frost, Rose Paradise, Classic Red Velvet, White Frost, Black-Currant, Blue-Berry, and Mix Fruit.
- Separate service, contact, feedback, and recipe/cake detail pages.
- Locally stored product photography (`Rose.jpg`, `Mix.jpg`, `Blackfrost.jpg`, `Ice.webp`, `strawberray.webp`, `white.avif`, and more).

## Run locally

No installation or build step:

```bash
python3 -m http.server 8000
```

Then open **`http://localhost:8000`**. You can also double-click `index.html` to open it directly in a browser.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Homepage and cake catalog |
| `sev.html` | Services page |
| `cont.html` | Contact page |
| `feed-back.html` | Feedback form page |
| `lin1.html` | Strawberry cake recipe/detail page |
| `cake o.html` | Cake detail page (note the space in the filename) |
| `pro.css`, `style23.css` | Stylesheets |

## Known issues (kept intentionally as a learning snapshot)

- `index.html` links to `project.html` and `lin2.html`, which are **not present** in the repository.
- `cake o.html` contains a space in its filename, so URLs must be encoded (`cake%20o.html`) when referenced from a web server.
- Some product links point to third-party recipe pages rather than local detail pages.
- `lin1.html` includes a large block of embedded external recipe markup.

These are left as-is to preserve the original project; check out [portfolio](https://github.com/loharswapnil807-source/portfolio) or [portfolio-3d](https://github.com/loharswapnil807-source/portfolio-3d) for more recent work.

## Project structure

```text
*.html           Hand-coded pages
pro.css          Main stylesheet
*.jpg / *.webp / *.png / *.avif   Local product images
docs/readme/     README screenshots and real capture GIF
```

## License

Released under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).

---

Built by [Swapnil Lohar](https://github.com/loharswapnil807-source) · [More projects](https://github.com/loharswapnil807-source?tab=repositories)
