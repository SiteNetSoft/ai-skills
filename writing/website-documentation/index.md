# Website Documentation

How SiteNetSoft projects write and publish documentation: AsciiDoc sources in the project
repository, rendered to static HTML by the shared GitHub Actions, served from the
project's own domain or from `sitenetsoft.org/<project>/`. This skill is split into focused
sub-files. Read only what you need for the task.

## Stack

- **Sources**: AsciiDoc in an Antora-style module (`docs/antora.yml`,
  `docs/modules/ROOT/{nav.adoc,pages,images}`). Antora itself is not run.
- **Converter**: `SiteNetSoft/GitHub-Actions/asciidoc-site` (Asciidoctor.js on Node, no
  Ruby). Shared layout: site header with the colour-scheme toggle, left nav from
  `nav.adoc`, breadcrumbs, "on this page" outline, "edit this page" link, build-time
  syntax highlighting, link check that fails the build.
- **Diagrams**: PlantUML with the C4 standard library, rendered to SVG with
  `SiteNetSoft/GitHub-Actions/render-diagrams` and committed; CI fails on stale SVGs.
- **Public pages** (home, features, download): hand-written HTML and CSS, no generator.
- **Hosting**: GitHub Pages with Source = "GitHub Actions", deployed through
  `SiteNetSoft/GitHub-Actions/.github/workflows/deploy-pages.yml`.
- **Theme**: CSS tokens on `:root`, dark values under `prefers-color-scheme` and
  `[data-theme]`, the toggle in `assets/js/theme.js`, choice stored as `pha-color-scheme`.

Not used: MkDocs, Jekyll, Hugo, Antora runtime, CDN-hosted assets, analytics.

## Sub-files

| File | When to read |
|------|--------------|
| [structure.md](structure.md) | Setting up `docs/` in a project, file naming, what is committed |
| [content.md](content.md) | Writing a page: attributes, headings, xrefs, admonitions, code, tables |
| [plantuml.md](plantuml.md) | Diagrams: C4 includes, rendering, the drift check, text alternatives |
| [cicd.md](cicd.md) | The workflow: both publication patterns, Pages settings, secrets |
| [styling.md](styling.md) | Theme tokens the docs layout reads, the toggle, dark mode |
| [quality.md](quality.md) | Pre-merge checklist |

## Key principles

1. **Sources are the truth.** The `.adoc` pages are edited; HTML is generated and never
   committed.
2. **Explicit navigation.** `nav.adoc` orders the pages; a page outside it is still
   published, but the nav is what readers see.
3. **Strict builds.** A broken xref, a missing nav target or a stale diagram fails CI.
4. **Shared tooling.** The converter and the diagram renderer live once in
   `SiteNetSoft/GitHub-Actions`; a project repo carries no build script.
5. **Diagram as code.** `.puml` next to the committed `.svg`; every diagram has a text
   alternative in the page.
6. **One topic per page**, one `h1`, a one-sentence `:description:`, a `:page-type:`.
7. **Zero third-party requests** at runtime: the site's own stylesheet and script only.
8. **Both schemes.** Check every page in light and dark.
