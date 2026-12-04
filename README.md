# Abhijeet Saraha — Academic Homepage

A static academic website built with HTML and CSS. No dependencies or build steps are required.

## Publish on GitHub Pages

1. Extract the website ZIP.
2. Copy `index.html`, `style.css`, `assets/`, and `.nojekyll` into the root of your `USERNAME.github.io` repository (not into another subfolder). The README is optional; keep your existing one if you prefer.
3. Commit and push to `main`. GitHub Pages should be configured to deploy from `main` and `/ (root)`.
4. Check Settings → Pages or the Actions tab for the deployment status, then visit `https://USERNAME.github.io`.

## Local preview

Open `index.html` in a browser, or from this folder run `python3 -m http.server 8000` and visit `http://localhost:8000`.

## Updating content

- `index.html`: biography, contact details, research, publications, teaching, service.
- `style.css`: Georgia Tech-inspired color palette, spacing, typography and responsive layout.
- `assets/profile.webp`: supplied photograph.
- `.nojekyll`: lets GitHub Pages serve the files directly.

Publication titles/links, talk links, CV, personal GitHub and Scholar links can be added when provided. The site intentionally does not disclose unpublished project-specific details or claim unconfirmed publication status.
