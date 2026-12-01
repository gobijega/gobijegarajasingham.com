# gobijegarajasingham.com

Personal website of Gobi Jegarajasingham.

A single static page — `index.html` plus the `assets/` folder (photos, the JEGASEC and JEGACAP marks, and organisation logos). No build step.

## Deploying

Hosted on Cloudflare Pages with the custom domain `gobijegarajasingham.com` (and `www`).

- **Git-connected Pages project:** pushing to `main` deploys automatically. Build command: none. Output directory: `/`.
- **Direct-upload Pages project:** zip `index.html` and `assets/` and drag the zip into the project's *Create new deployment*.

## Editing

Content lives in `index.html`. The timeline entries are the `items` array in the script at the bottom of the page; the biography, published writing, common questions and contact cards are plain HTML. Update the "Last updated" date in the footer when you change anything.
