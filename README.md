# Samuel Whitby — Quantitative Finance Portfolio

A static, accessible portfolio for [samuel444.github.io](https://samuel444.github.io/), presenting three quantitative-finance projects as concise case studies.

## Local preview

Serve the repository root with any static HTTP server. For example:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173/`. Opening files directly is not recommended because it does not reproduce web routing behaviour.

## Content map

- `index.html` — homepage, featured projects, principles and about content
- `projects/options-risk-engine/index.html` — derivatives pricing and risk case study
- `projects/equity-model-research/index.html` — predictive equity-model research case study
- `projects/horizon-score-strategy/index.html` — systematic equity-strategy case study
- `assets/css/` — shared design system and case-study layouts
- `assets/images/social-card.png` — Open Graph and X/Twitter preview
- `assets/reports/equity-model-research-project-report.pdf` — Equity Model Research report
- `assets/reports/horizon-score-strategy-project-report.pdf` — Horizon Score Strategy report
- `404.html`, `robots.txt`, `sitemap.xml` — web platform and discovery files

Project facts and source links should be checked against the latest README in each folder of [Progressive-Projects](https://github.com/samuel444/Progressive-Projects/tree/main/Projects) before substantive copy changes. Replace the locally hosted report whenever a new final version is published.

## Updating content and visuals

Edit the relevant HTML file directly. Shared colour, spacing and typography rules live as custom properties in `assets/css/styles.css`; case-study components live in `assets/css/detail.css`. Keep first-party assets local and optimised. Preserve meaningful alternative text and the `Illustrative` labels on synthetic visuals.

## GitHub Pages deployment

1. Create a public repository named exactly `samuel444.github.io` under the `samuel444` account.
2. Commit these files at the root of the `main` branch and push.
3. Open **Settings → Pages** in GitHub.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select **main** and **/(root)**, then save.
6. When deployment completes, check the homepage, all three project routes, `/404.html`, `/robots.txt` and `/sitemap.xml` over HTTPS.

## Pre-deployment checklist

- Confirm every internal and GitHub link works.
- Preview at 320, 375, 768, 1024 and 1440 CSS pixels.
- Check keyboard focus, skip links, 200% zoom and reduced-motion mode.
- Validate titles, descriptions, canonical URLs, social metadata and JSON-LD.
- Confirm `assets/images/social-card.png` is exactly 1200×630 pixels.
- Run an accessibility and Lighthouse audit if browser tooling is available.

## Licence

The site code is released under the MIT Licence. Project source code remains governed by the licence, if any, in its original repository.
