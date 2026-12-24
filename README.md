# Avon Food Labs

Static website for **Avon Food Labs**, ready for **GitHub Pages** with **Google Analytics (GA4)**, **SEO**, and **Cloudflare Web Analytics** integration.

Live site (after Pages is enabled): https://abhanukaushik-ctrlq.github.io/avon-labs/

## What's included

- `index.html` — Avon Food Labs landing page (food-focused content)
- `styles.css` — responsive site styles
- `404.html` — custom 404 page
- `robots.txt` — crawler rules + sitemap reference
- `sitemap.xml` — sitemap for search engines
- `favicon.svg` / `og-image.svg` — icon and social share image
- `site.webmanifest` — basic web app manifest
- `.github/workflows/deploy.yml` — GitHub Actions workflow for GitHub Pages deploy
- Google Analytics (GA4) integrated
- Cloudflare Web Analytics placeholder (ready to enable)

## SEO included

- Page title + meta description + keywords
- Canonical URL
- Open Graph + Twitter Card tags
- JSON-LD structured data (`Organization`, `WebSite`, `WebPage`)
- `robots.txt` and `sitemap.xml`
- Semantic headings and accessible markup
- Mobile-friendly responsive layout
- Custom 404 page

## Google Analytics (GA4)

GA4 is integrated in `index.html` using Measurement ID:

- **Measurement ID:** `G-6L3XG4ZRCS`
- **Stream:** Avon Food Labs Website (`https://abhanukaushik-ctrlq.github.io`)

To change it later, replace `G-6L3XG4ZRCS` in `index.html`.

## Cloudflare Web Analytics

1. In the [Cloudflare dashboard](https://dash.cloudflare.com/), go to **Analytics & Logs → Web Analytics**.
2. Add your site and copy the token.
3. In `index.html`, replace `YOUR_CLOUDFLARE_TOKEN`:

```html
<script defer src="https://static.cloudflareinsights.com/beacon.min.js"
  data-cf-beacon='{"token": "YOUR_CLOUDFLARE_TOKEN"}'></script>
```

### Cloudflare DNS/proxy (optional, for custom domain)

1. Add a custom domain in **GitHub repo → Settings → Pages**.
2. In Cloudflare DNS, point the domain to GitHub Pages (A records for apex, CNAME for `www`).
3. Use Cloudflare SSL/TLS mode **Full** (or **Full (strict)** once cert is active).
4. Enable **Enforce HTTPS** in GitHub Pages.

## Deploy on GitHub Pages

1. In the repo, go to **Settings → Pages**.
2. Set **Source** to **GitHub Actions**.
3. Push to `main` (or run the workflow manually from **Actions**).

## Local preview

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
