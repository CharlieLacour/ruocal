# Ruocal Enterprises site

Public static site for Ruocal Enterprises, the sole proprietorship of Claude Charles Lacour (Charlie Lacour), Kingwood, Texas.

Intended URL, once GitHub Pages is turned on: https://charlielacour.github.io/ruocal/

The files are on `main`. Pages is not enabled yet: the connector cannot flip that setting. In the repo, go to Settings → Pages → Build and deployment → Source, and choose **GitHub Actions** (a deploy workflow is already in `.github/workflows/pages.yml`). Alternatively, choose **Deploy from a branch**, branch `main`, folder `/` (root). After that, the workflow can be re-run from the Actions tab, or a new push will publish the site.

No build step. HTML, CSS, and assets at the repository root are what get served.

## What’s on the site

- Company home, publishing, services, about, and contact
- *The Bailiff’s High Five* by Conrad Hauser (cover, subtitle, prices, honest KDP-review status; no invented reviews or Amazon URL)
- Live Gumroad products only: the free [30-Day Documentation Checklist](https://lacourian85.gumroad.com/l/jdrhs) and the [Case Documentation Toolkit](https://lacourian85.gumroad.com/l/okmklb)
- I.F.S. handyman services and service area
- Energy advisory, described as consulting, not as a software product

## Local preview

```bash
python3 -m http.server 8080
```

Then visit http://127.0.0.1:8080

## Moving to a custom domain later

When a domain is approved (for example ruocal.com, or a free eu.org name):

1. In the GitHub repo: Settings → Pages → Custom domain, add the name (and `www` if used).
2. At the DNS host, add the records GitHub shows (usually a CNAME for `www` to `charlielacour.github.io`, plus A/AAAA records or an ALIAS for the apex).
3. Optional: add a one-line `CNAME` file in this repo containing the domain. No rewrite of the HTML is required.
