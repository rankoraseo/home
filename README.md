# Rankora SEO Website

A responsive, static SEO services website designed for GitHub Pages. Includes:
- Home page (`index.html`)
- Blog listing with search (`blog/index.html`)
- Three sample blog articles
- Responsive navigation and layouts
- No images in blog articles

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `rankora-seo`.
2. Upload all files and folders from this project. Keep `index.html` in the repository root.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Your site URL will appear in the Pages settings.

## Before publishing

- Replace `hello@yourdomain.com` in `index.html` with your real business email.
- Update the brand name and service copy if you want a different business identity.
- Add your own articles by duplicating one of the HTML files in `blog/`, editing its title, description, content, and URL, then adding a matching article card to `blog/index.html` and the home-page preview in `index.html`.
- Update page titles and meta descriptions for every new article.
- For a custom domain, configure it in GitHub Pages settings and follow GitHub's DNS instructions.

## Project structure

```text
rankora-seo-website/
├── index.html
├── assets/
│   ├── style.css
│   └── script.js
├── blog/
│   ├── index.html
│   ├── seo-basics.html
│   ├── keyword-research.html
│   └── technical-seo-checklist.html
└── README.md
```

This is a static HTML/CSS/JavaScript site. No database, build command, or paid hosting is required for GitHub Pages.
