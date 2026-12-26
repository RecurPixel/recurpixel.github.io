# RecurPixel Portfolio

Personal portfolio website for **Manu Sharma (RecurPixel)** — Backend Software Engineer (.NET / C#), open-source NuGet maintainer, and technical writer.

## Live URL

- Primary: `https://recurpixel.com`
- GitHub Pages: `https://recurpixel.github.io` (redirects to `https://recurpixel.com`)

## Architecture

Zero-build, single-page static HTML/CSS/JS site designed for speed, accessibility, dark/light theme support, and clean print-to-PDF output:

- `index.html` — Portfolio page with semantic HTML, Open Graph / Twitter Card metadata, and JSON-LD structured data
- `404.html` — Custom not-found page matching light/dark themes
- `og-image.png` — 1200×630 Open Graph / social preview card
- `favicon.svg`, `favicon.ico`, `favicon-32x32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest` — Icons and web manifest
- `CNAME` — Custom domain configuration (`recurpixel.com`)
- `robots.txt` & `sitemap.xml` — Search engine crawl metadata

## Local Preview

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Deployment

Pushing to `main` automatically stages the static files and deploys via GitHub Actions (`.github/workflows/deploy.yml`) to GitHub Pages at `https://recurpixel.com`.
