# Deployment

The site is deployed from `main` to GitHub Pages through `.github/workflows/pages.yml`.

## One-time GitHub setup

1. Create the public repository `tjluo-ucas/pc` without starter files.
2. Push this directory to `main`.
3. In **Settings → Pages**, select **GitHub Actions** as the source.
4. In **Actions**, confirm `Deploy course site to GitHub Pages` succeeds.

## Public smoke test

Check `/pc/`, all eight Chinese routes, all eight English routes, `/pc/assets/css/main.css`, and reciprocal language links. Confirm that no solution, hidden-test, secret, student or grade data is present.
