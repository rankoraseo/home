# Rankora SEO Website

A responsive static SEO services website built with HTML, CSS and JavaScript for GitHub Pages.

## Pages
- Home page (`index.html`)
- Blog listing (`blog/index.html`)
- Six blog articles covering SEO fundamentals, keyword research, technical SEO, choosing an SEO expert in Lahore, and Shopify SEO.

## SEO files
- `robots.txt` allows public crawling and references the XML sitemap.
- `sitemap.xml` lists the canonical homepage, blog index and six article URLs.
- Each HTML page includes a self-referencing canonical URL, Open Graph and Twitter metadata, a favicon reference, and relevant JSON-LD structured data.
- Keep canonical URLs and sitemap URLs aligned if the GitHub Pages project URL or custom domain changes.

## Publish with GitHub Pages
1. Open **Settings → Pages** in the repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then save.
4. Confirm the published URL in the Pages settings.

## Add an article
Create an HTML file in `blog/` (or a folder with an `index.html`), provide a unique title, meta description, canonical URL and matching structured data, then add its URL to `sitemap.xml` and link to it from the blog listing and relevant pages.

## Project structure
```text
.
├── index.html
├── favicon.svg
├── robots.txt
├── sitemap.xml
├── assets/
│   ├── style.css
│   └── script.js
└── blog/
    ├── index.html
    ├── how-to-choose-seo-expert-lahore.html
    ├── keyword-research.html
    ├── seo-basics.html
    ├── technical-seo-checklist.html
    ├── shopify-seo-audit-what-it-tells-you/index.html
    └── what-to-expect-shopify-seo-consultant/index.html
```
