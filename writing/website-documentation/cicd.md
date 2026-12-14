# CI/CD

Two publication patterns, both using only the shared actions in
`SiteNetSoft/GitHub-Actions`. Pages must be enabled once per publishing repository:
Settings → Pages → Source = "GitHub Actions".

## Pattern 1: the project publishes its own docs

The project repo deploys to Pages; the site appears at `sitenetsoft.org/<repo>/` because
the organisation's apex Pages site carries the custom domain. The pages link the company
stylesheet and script at runtime.

```yaml
name: Deploy docs to GitHub Pages

on:
  push:
    branches: [master]
    paths: [docs/**, .github/workflows/pages.yml]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v7
      - uses: SiteNetSoft/GitHub-Actions/render-diagrams@master
        with:
          source-dir: docs/diagrams
          output-dir: docs/modules/ROOT/images
      - uses: SiteNetSoft/GitHub-Actions/asciidoc-site@master
        with:
          source-dir: docs
          output-dir: _out
          site-name: My Project
          site-url: https://sitenetsoft.org
          base-path: /my-project/
          edit-url-base: https://github.com/SiteNetSoft/my-project/edit/master/docs/modules/ROOT/pages/
          home-url: https://sitenetsoft.org/
          stylesheet: https://sitenetsoft.org/assets/css/main.css
          theme-script: https://sitenetsoft.org/assets/js/theme.js
          nav-links: GitHub=https://github.com/SiteNetSoft/my-project
      - uses: actions/configure-pages@v6
      - uses: actions/upload-pages-artifact@v5
        with:
          path: _out
  deploy:
    needs: build
    uses: SiteNetSoft/GitHub-Actions/.github/workflows/deploy-pages.yml@master
```

## Pattern 2: a website repository builds everything

For a project with its own domain (sunseterp.org). The website repo holds the hand-written
pages and a `site.yml` that checks out the project's `docs/` with a sparse checkout, runs
`render-diagrams` in check mode, runs `asciidoc-site` into `_out/docs`, copies the hand
pages into `_out`, runs the site checks, uploads and deploys. Triggers: push, a
`repository_dispatch` of type `docs-updated` sent by the project's build after a green
master build, `workflow_dispatch`, and a weekly schedule.

Reference: `SunsetERP/SunsetERP.github.io/.github/workflows/site.yml`.

Secrets:

- While the project repo is private, the sparse checkout needs a fine-grained PAT with
  "Contents: Read-only" on that repo, stored in the website repo. Use
  `${{ secrets.DOCS_TOKEN || github.token }}` so the secret can be deleted once public.
- The dispatch from the project build needs a fine-grained PAT with "Contents: Read and
  write" on the website repo:
  `gh api repos/<org>/<site-repo>/dispatches -f event_type=docs-updated -f 'client_payload[ref]=${{ github.sha }}'`.

## Site checks that gate a deploy

- The Nu HTML Checker over the whole artifact, CSS included:
  `docker run --rm -v "$PWD/_out:/data:ro" ghcr.io/validator/validator:latest vnu --skip-non-html --also-check-css --errors-only /data`
- One `h1`, a skip link and a `main` landmark on every page.
- Root-relative links from the docs resolve to a file in the artifact.
- The xref check inside `asciidoc-site` (a missing page or fragment fails the render).

## Versioning of the shared actions

Reference `@master`. Inputs are only added, never renamed; a breaking change goes to a new
major tag.
