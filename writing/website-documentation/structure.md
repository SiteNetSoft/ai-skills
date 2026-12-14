# Project structure

## Layout in the project repository

```
docs/
  antora.yml                  name, title, version: dev, nav: [modules/ROOT/nav.adoc]
  modules/ROOT/
    nav.adoc                  ordered list of xrefs; ** nests a page under the one above
    pages/
      index.adoc              landing page (tutorial or overview)
      <topic>.adoc            one page per topic
    images/
      <diagram>.svg           rendered diagrams, committed
  diagrams/
    <diagram>.puml            diagram sources
  design/                     specs and plans (not published)
```

`antora.yml`:

```yaml
name: my-project
title: My Project
version: dev
nav:
  - modules/ROOT/nav.adoc
```

`nav.adoc`:

```asciidoc
* xref:index.adoc[Getting started]
* xref:install.adoc[Install]
* xref:architecture.adoc[Architecture]
** xref:security.adoc[Security]
* xref:configuration.adoc[Configuration reference]
```

## Rules

- Everything under `docs/` is source. The rendered site is written to `_out/` by the
  workflow and is in `.gitignore`.
- One `.adoc` per topic. Names in lower-case kebab-case: `rest-api.adoc`,
  `sunseterp-vs-ofbiz.adoc`.
- The page file name is the URL: `install.adoc` becomes `/docs/install.html`. Renaming a
  page breaks links; do it with intent.
- Without an `index.adoc`, the converter generates a landing page that lists the nav with
  each page's `:description:`. Write a real one when the project has a getting-started
  story.
- Diagram source and rendered SVG share a base name: `diagrams/c4-context.puml` renders to
  `modules/ROOT/images/c4-context.svg`.
- Versioned docs are not part of this setup. `/docs/` is the latest; `/docs/<version>/` is
  reserved for later.

## .gitignore

```gitignore
_out/
_src/
node_modules/
```
