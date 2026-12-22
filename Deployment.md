# Deployment

`.github/workflows/deploy.yml` builds the site with Node 24 (`npm ci`,
`npm run build`) on pull requests to `main` and `develop`, and on every push to
`main` it deploys `dist/` to GitHub Pages.

- **Settings > Pages > Source** must be **GitHub Actions**.
- Vite's `base` is `/CeraFlaw-Website/`, so every absolute asset path starts with it.
- Check a release: the **deploy** run on `main` is green, and
  <https://sithumraigamage.github.io/CeraFlaw-Website/> loads.
