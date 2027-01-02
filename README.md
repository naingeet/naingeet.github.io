# Geeta Nain, PhD — personal research website

Static site (one `index.html` + `logo.svg`), ready for GitHub Pages.

## Publish on GitHub Pages
1. Repo `naingeet.github.io` serves https://naingeet.github.io. The earlier MkDocs site stays in `geeta-nain.github.io`.
2. Upload `index.html`, `logo.svg` and `.nojekyll` to the repo root.
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. Optional custom domain (e.g. geetanain.com): add it under Settings → Pages and set your DNS.

## Updating
- Tabs: each `<div class="view">` in `index.html` is one tab (Home, Research & Publications, Teaching & Mentoring, Experience & About me, Beyond research). Move a `<section>` between views to change its tab; links such as `#yoga` open the right tab automatically.
- Publications: edit the `<ul class="plist">` list; change the status chip when a paper moves (submitted → accepted → published) and add a DOI link.
- Contact: the Contact section currently shows LinkedIn only. Add email, Google Scholar or ORCID once approved.
