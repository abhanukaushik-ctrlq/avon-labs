# Avon Labs

A simple static website for Avon Labs, ready to deploy on **GitHub Pages** with **Google Analytics (GA4)** and **Cloudflare Web Analytics** integration.

## What's included

- `index.html` — landing page
- `styles.css` — site styles
- `.github/workflows/deploy.yml` — GitHub Actions workflow for automatic GitHub Pages deployment
- Google Analytics (GA4) tag placeholder
- Cloudflare Web Analytics beacon placeholder

## 1. Deploy on GitHub Pages

This repo includes a GitHub Actions workflow that deploys the site to GitHub Pages on every push to `main`.

1. Push this repository to GitHub.
2. In your GitHub repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.
4. Push to `main` (or run the workflow manually from the **Actions** tab).  
   The site will be published at `https://<your-username>.github.io/<repo-name>/`.

## 2. Google Analytics (GA4) setup

1. In [Google Analytics](https://analytics.google.com/), create a GA4 property and a **Web** data stream for your site URL.
2. Copy your **Measurement ID** (looks like `G-XXXXXXXXXX`).
3. In `index.html`, replace both occurrences of `G-XXXXXXXXXX` with your Measurement ID:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

4. Commit and push. Verify in GA4 under **Admin → Data streams** or **Realtime**.

## 3. Cloudflare integration

You can use Cloudflare in two common ways (they work well together):

### A. Cloudflare Web Analytics (recommended, no DNS change needed)

1. In the [Cloudflare dashboard](https://dash.cloudflare.com/), go to **Analytics & Logs → Web Analytics**.
2. Add your site and copy the **token**.
3. In `index.html`, replace `YOUR_CLOUDFLARE_TOKEN` with your token:

```html
<script defer src="https://static.cloudflareinsights.com/beacon.min.js"
  data-cf-beacon='{"token": "YOUR_CLOUDFLARE_TOKEN"}'></script>
```

4. Commit and push.

### B. Cloudflare in front of GitHub Pages (custom domain + CDN/proxy)

1. Add your custom domain in **GitHub repo → Settings → Pages → Custom domain**.
2. In Cloudflare DNS, create the records GitHub Pages requires:
   - For an apex domain (`example.com`): `A` records to GitHub Pages IPs (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`).
   - For `www`: a `CNAME` record pointing to `<your-username>.github.io`.
3. Enable the Cloudflare proxy (orange cloud) if you want Cloudflare CDN/WAF in front of the site.
4. In Cloudflare **SSL/TLS**, use **Full** (or **Full (strict)** once GitHub's cert is active). Avoid "Flexible".
5. In GitHub Pages settings, enable **Enforce HTTPS** after DNS propagates.

> Note: Cloudflare Web Analytics (A) works on the default `github.io` URL too. The DNS/proxy setup (B) is only needed for a custom domain.

## Local preview

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Customization

- Update the copy, email (`hello@avonlabs.example`), and sections in `index.html`.
- Adjust colors and typography in `styles.css` (`:root` variables).
- Add a `CNAME` file containing your custom domain if you use one.
