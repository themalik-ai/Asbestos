# Asbestos Management Survey Template

A single-page, browser-based template for producing asbestos management survey
reports (landlord safety checks). The whole app runs in the browser: there is no
server, no database, and no build step.

## Live site

Deployed on Vercel from this GitHub repository. Every push to `main` redeploys automatically.

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```bash
npx serve .
```

## Deploy

1. Push this repository to GitHub.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Framework preset: **Other**. Build command: *none*. Output directory: *none* (root).
4. Click **Deploy**.

## Notes

- All fonts and PDF tooling are embedded in `index.html`, so nothing is loaded from third-party CDNs.
- PDF export tries an optional server endpoint (`api/export-asbestos-pdf`) first, then falls back to the built-in offline PDF engine. The static deployment always uses the offline engine.
- Survey data is kept in the page. Use **Save JSON** to keep a copy, since nothing is stored on the server.
