# Collart Spaces — AI Home Design

Complete English/Japanese website source backup, version 7 (2026-11-30).

- [Live website](https://collart-home-design.orangeslug27.chatgpt.site/)
- [Main short link](https://tinyurl.com/collart-home)
- [Download source ZIP](./collart-home-design-source-v7.zip)
- Source commit: `c73aa9ec2848d27022c1cdff9d057b12fbd1d373`
- ZIP SHA-256: `af9dff9421886c6bf4fdecd6907c466f04c37d95c5798825edcf9ae75be94aca`

## Included

205 tracked source/media files: bilingual homepages, 24 room guides, 15 space categories, 20 image examples, 4 generated videos, case dialogs with prompts and models, animated model rails, Collart feature links, GA4 and SEO files. Japan IPs receive Japanese; others default to English. Manual language choices take precedence.

This is the landing-page source, not Collart AI backend code. The existing product page at this repository root is a separate project.

## Run locally

Requires Node.js >=22.13.0 and Python 3. Extract the ZIP and enter its `collart-home-design` directory:

```sh
npm run install:ci
python upgrade.py
python verify.py
node test-locale.mjs
npm run build
npm start
```

Open the local URL printed by the server. For static preview only, run `python -m http.server 8080 --directory public`, then open `/en/` or `/ja/`. A static server does not provide IP-based routing at `/`.

## Deployment and analytics

The live website remains on Sites. This backup does not deploy GitHub Pages. The original `.openai/hosting.json` identity is preserved for the owner; use a new project identity for an independent deployment. For a different domain, update canonical/hreflang, Open Graph, robots.txt and sitemap.xml together.

GA4: `G-7CR420M9JT` (Collart Growth Lab); realtime page views and case-open events verified. Search Console ownership verified, sitemap accepted, and Google live homepage crawl succeeded on 2026-11-30. Manual indexing submission reached the daily quota; indexing is not guaranteed.

## Scope and assets

Includes tracked source and local media. Excludes Git history, node_modules, build output, environment files, credentials, runtime caches and temporary QA files.

Brand logos and generated media are not covered by the repository root code license. Retain bundled third-party notices, including the model-icon license. See the source README for media provenance.
