# Sprint Pulse for Jira — website

Public site for Sprint Pulse for Jira by Catoira Consulting Inc, served with GitHub Pages. It reuses the layout, styles and footer of the Burn-up for Jira site.

- `index.html` is written by hand.
- Inner pages (docs, privacy, terms, security, support) are built from `_src/pages/*.html`:
  `python3 _src/build.py _src .` (run from the repo root), then commit the generated `.html` files.
- `getting-started.html` and `privacy-policy.html` are redirects to `docs.html` and `privacy.html`, written by the build, kept for parity with the Burn-up site.
- `assets/` holds the stylesheet, the self-hosted Archivo font (SIL Open Font License, see `assets/fonts/OFL.txt`) and icons resized from `icon/icon.png` in the app repo.
- Terms only point to Atlassian's standard end user agreement and state the governing law.

Before launch: replace the Marketplace search link in `index.html` and `_src/build.py` with the real listing URL, and review the privacy and security pages against the final build.
