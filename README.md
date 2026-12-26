# RecurPixel Portfolio

Personal portfolio website for **Manu Sharma (RecurPixel)** — Backend Software Engineer (.NET / C#), open-source NuGet maintainer, and technical writer.

## Live URLs

- GitHub Pages (default): `https://recurpixel.github.io`
- Custom Domain (migrating): `https://recurpixel.com`

> If `recurpixel.com` DNS is not yet active, `https://recurpixel.github.io` serves as the primary GitHub Pages URL.

## Architecture

Zero-build, single-page static HTML/CSS/JS site designed for speed, accessibility, dark/light theme support, and clean print-to-PDF output:

- `index.html` — Portfolio page with semantic HTML, Open Graph / Twitter Card metadata, and JSON-LD structured data
- `404.html` — Custom not-found page matching light/dark themes
- `og-image.png` — 1200×630 Open Graph / social preview card
- `favicon.svg`, `favicon.ico`, `favicon-32x32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest` — Icons and web manifest
- `robots.txt` & `sitemap.xml` — Search engine crawl metadata

## Local Preview

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Deployment

Pushing to `main` automatically stages the static files and deploys via GitHub Actions (`.github/workflows/deploy.yml`) to GitHub Pages.

### Switching to `recurpixel.com` Once DNS Is Live

1. Configure `recurpixel.com` DNS (`A` records to GitHub Pages IPs `185.199.108.153`–`185.199.111.153`, plus optional `www` `CNAME` to `recurpixel.github.io`), set **Custom domain** to `recurpixel.com` in **Repository Settings → Pages**, and enable **Enforce HTTPS**.
2. Replace `https://recurpixel.github.io/` with `https://recurpixel.com/` in `index.html` (`canonical`, `og:*`, `twitter:image`, JSON-LD), `robots.txt`, and `sitemap.xml`.
