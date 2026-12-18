# gh-deployment-workflow

A tiny website that is deployed automatically to GitHub Pages
with GitHub Actions.

## How it works

- The site is one file: `index.html`.
- When `index.html` changes and is pushed to `main`,
  the workflow in `.github/workflows/deploy.yml` runs.
- The workflow publishes the site to GitHub Pages.
- Other file changes do not start a deployment.

## Live site

https://alex-henriques.github.io/gh-deployment-workflow/
