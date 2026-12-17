# gobijegarajasingham.com

Personal website of Gobi Jegarajasingham.

A single static page — `index.html` plus the `assets/` folder (photos, the JEGASEC mark, and organisation logos). No build step.

## Deploying

Hosted as a Cloudflare Worker with static assets (`gobijegarajasingham-com`), on the custom domain `gobijegarajasingham.com`. Pushing to `main` deploys automatically. There is no build step.

- `wrangler.jsonc` holds the hosting settings, including serving `404.html` for addresses that don't exist.
- `.assetsignore` lists repo files that are not published.

## Editing

Content lives in `index.html`. The timeline entries are the `items` array in the script at the bottom of the page; the biography, published writing, common questions and contact cards are plain HTML. Update the "Last updated" date in the footer when you change anything.
