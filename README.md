# Rich Ocean US Inc. — Website

Static landing page for Rich Ocean US Inc. (ROUSI), a US-flag maritime
ship management company in Charleston, SC.

## Structure

- `index.html` — the homepage (single static file, no build step)
- `assets/` — logo and leadership photo

## Hosting: GitHub Pages at richoceanus.us

The site is served by **GitHub Pages** from the `main` branch (root folder).
Every push to `main` goes live within a minute or two.

- `CNAME` holds the custom domain (`richoceanus.us`). Don't delete it.
- Repo Settings → Pages: source = *Deploy from a branch*, `main` / `/ (root)`,
  custom domain `richoceanus.us`, **Enforce HTTPS** on.
- DNS at Porkbun:
  - `ALIAS  richoceanus.us      → peterbwalker.github.io`
  - `CNAME  www.richoceanus.us  → peterbwalker.github.io`
  - `TXT    _github-pages-challenge-peterbwalker` (domain verification —
    protects the domain from being claimed by another GitHub account)

The old Porkbun FTP workflow (`.github/workflows/deploy-porkbun.yml`) is kept
for reference but only runs if started by hand.

## DNS / Google Workspace

DNS (MX, SPF, DKIM, DMARC for Google Workspace; A/CNAME for hosting) is
managed in the Porkbun DNS tab for the domain, not in this repo. See the
project notes for the current checklist.

## Local preview

Open `index.html` directly in a browser, or serve it:

```
python3 -m http.server 8000
```
