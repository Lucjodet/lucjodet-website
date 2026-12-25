# lucjodet.com

Personal website of Luc Jodet — entrepreneur, investor, and PhD candidate at EPFL researching AI and job displacement.

Two self-contained HTML files, with no build step and no dependencies: the homepage (`index.html`) and the coding projects (`projects/index.html`). Each carries its own copy of the shared styles, nav and footer, so change both together.

## Local preview

Serve the folder with `python3 -m http.server 8000` and open <http://localhost:8000>. Links between the two pages need a server.

## Deploy on GitHub Pages

1. Create a repo on GitHub (e.g. `lucjodet-website`) and push this folder:
   ```
   git remote add origin https://github.com/<your-username>/lucjodet-website.git
   git push -u origin main
   ```
2. On GitHub: Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
3. The site goes live at `https://<your-username>.github.io/lucjodet-website/` a minute later.

### Custom domain (lucjodet.com)

In Settings → Pages, the custom domain is the apex `lucjodet.com` (GitHub writes it to the `CNAME` file). DNS at the registrar:

- Four `A` records on the apex (`lucjodet.com`) → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- `CNAME` record: `www` → `lucjodet.github.io.`

With the apex as the custom domain, GitHub issues one certificate for both hosts and redirects `www` → apex over HTTPS. Keep **Enforce HTTPS** ticked so plain `http://` also redirects.

## SEO housekeeping

- `.github/workflows/stamp-and-ping.yml` runs on every content push to `main`: it stamps `<lastmod>` in `sitemap.xml` and `dateModified` in `index.html` with the current date, commits the stamp, and pings IndexNow once Pages has deployed. Nothing to do by hand.
- `llms.txt` is a plain-text summary for AI crawlers. Keep its dates and facts in sync with `index.html` when the biography changes.
- The Person schema in `index.html` lists every public profile under `sameAs`. When a new profile exists (ORCID, Wikidata, Google Scholar), add it there and add the site URL on the profile too, so the links are reciprocal.

### If the canonical host ever changes

Search-and-replace `lucjodet.com` in `index.html` and `projects/index.html` (canonical, `og:url`, JSON-LD `@id`s), `llms.txt`, `sitemap.xml`, `robots.txt`, `SITE_URL` in the workflow, and repoint the Gandi redirect for `lucopedia.com`.
