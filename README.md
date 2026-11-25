# Rich Ocean US Inc. — Website

Static landing page for Rich Ocean US Inc. (ROUSI), a US-flag maritime
ship management company in Charleston, SC.

## Structure

- `index.html` — the homepage (single static file, no build step)
- `assets/` — logo and leadership photo

## Hosting on Porkbun

1. Buy/attach a **Static Hosting** plan in the Porkbun dashboard and point
   it at this domain (e.g. `richocean.us` or `richocean.com` — confirm
   which is canonical before going live).
2. In the hosting panel's **GitHub Connect** section, link this repo and
   branch (`main`). Porkbun will pull `index.html` and `assets/` directly —
   no workflow file needed for that path.
3. Alternatively, use the included GitHub Actions workflow
   (`.github/workflows/deploy-porkbun.yml`) to push over FTP on every
   commit to `main`. It expects three repo secrets:
   - `PORKBUN_FTP_HOST`
   - `PORKBUN_FTP_USER`
   - `PORKBUN_FTP_PASSWORD`

   Only set this up if you prefer FTP push over Porkbun's native GitHub
   Connect — don't run both at once.

## DNS / Google Workspace

DNS (MX, SPF, DKIM, DMARC for Google Workspace; A/CNAME for hosting) is
managed in the Porkbun DNS tab for the domain, not in this repo. See the
project notes for the current checklist.

## Local preview

Open `index.html` directly in a browser, or serve it:

```
python3 -m http.server 8000
```
