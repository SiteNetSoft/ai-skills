# Quality checklist

Before merging documentation changes:

1. `render-diagrams` check mode passes: every `.svg` matches its `.puml`, rendered with
   the pinned version.
2. `asciidoc-site` renders with no link-check failure (every xref and fragment resolves,
   every nav entry exists).
3. The Nu HTML Checker reports nothing on the output (`--also-check-css`).
4. Every page has one `h1`, a `:page-type:` and a one-sentence `:description:`.
5. Every code block names its language.
6. Every image has `alt`; every diagram has a text alternative.
7. New pages are in `nav.adoc`.
8. Both colour schemes checked at a phone width and a desktop width.
9. No request leaves the origin at runtime (no CDN, fonts or analytics).

## Sources

- [Asciidoctor](https://docs.asciidoctor.org/)
- [Antora page and module layout](https://docs.antora.org/antora/latest/standard-directories/)
- [C4-PlantUML](https://github.com/plantuml-stdlib/C4-PlantUML)
- [GitHub Pages](https://docs.github.com/en/pages)
- [SiteNetSoft/GitHub-Actions](https://github.com/SiteNetSoft/GitHub-Actions)
