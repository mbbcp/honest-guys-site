# Honest Guys Mobile Mechanic

Simple static landing page for Honest Guys, a mobile mechanic serving Long Island and the NY Metro Area.

## Files

- `index.html` — page content, SEO meta, and LocalBusiness JSON-LD
- `styles.css` — mobile-first styles
- `favicon.svg` — site icon

No build step and no backend. Open `index.html` in a browser, or serve the folder with any static host.

## Local preview

```bash
# from this folder, for example:
python3 -m http.server 8080
```

Then visit http://localhost:8080

## Deploy

This is a plain static site, so Cloudflare Pages, Netlify, or Vercel all work. The usual path is to push this repo to GitHub and import it in the host’s dashboard (publish directory: the repo root; no build command).

## Live site

https://mbbcp.github.io/honest-guys-site/

## SEO files

- `robots.txt` and `sitemap.xml` — sitemap URL is https://mbbcp.github.io/honest-guys-site/sitemap.xml
- `og-image.jpg` — 1200×630 share image
- `404.html` — custom GitHub Pages 404
