# gobijegarajasingham.com

Personal website of Gobi Jegarajasingham.

A single static page — `index.html` plus the `assets/` folder (photos, the JEGASEC mark, and organisation logos). No build step.

## Deploying

Hosted as a Cloudflare Worker with static assets (`gobijegarajasingham-com`), on the custom domain `gobijegarajasingham.com`. Pushing to `main` deploys automatically. There is no build step.

- `wrangler.jsonc` holds the hosting settings, including serving `404.html` for addresses that don't exist.
- `.assetsignore` lists repo files that are not published.

## Editing

Everything is plain HTML in `index.html`: the opening, then Community, Work, Background, Writing and Get in touch. Organisation logos are 128px WebP files in `assets/orgs/`. When something changes, update the "Last updated" date in the footer, `dateModified` in the structured data at the top of `index.html`, and `lastmod` in `sitemap.xml`.
