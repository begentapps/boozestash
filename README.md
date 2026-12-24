# Booze Stash website

The public website for **Booze Stash**, an app that keeps track of your wine: https://begentapps.github.io/boozestash/

It's a [docsify](https://docsify.js.org/) site: everything served is in `docs/`. Every push to `main` publishes it to
GitHub Pages (`.github/workflows/deploy-website.yaml`).

- Privacy policy (the URL for the store listings): https://begentapps.github.io/boozestash/#/PRIVACY
- Help and support: https://begentapps.github.io/boozestash/#/help

Preview locally: `python -m http.server -d docs 3000`, then open http://localhost:3000.
