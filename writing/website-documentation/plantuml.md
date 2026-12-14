# Diagrams with PlantUML

Architecture diagrams follow the C4 model (context, container, component) plus sequence
diagrams for the flows that matter. The source is text, the SVG is committed, and CI
checks that the two agree.

## Files

```
docs/diagrams/c4-context.puml          → docs/modules/ROOT/images/c4-context.svg
docs/diagrams/c4-container.puml
docs/diagrams/c4-component-<part>.puml
docs/diagrams/seq-<flow>.puml
```

## C4 with the standard library

PlantUML bundles C4; nothing is vendored:

```plantuml
@startuml c4-context
!include <C4/C4_Context>
title System context

Person(user, "User", "Calls the REST API.")
System(app, "Application", "What it does, in one line.")
System_Ext(idp, "Keycloak", "Signs users in over OIDC.")
System_Ext(db, "Database", "PostgreSQL")

Rel(user, app, "Calls", "HTTPS")
Rel(app, idp, "Validates tokens")
Rel(app, db, "Reads and writes")
@enduml
```

| Level | Prefix | Include |
|---|---|---|
| Context | `c4-context` | `<C4/C4_Context>` |
| Container | `c4-container` | `<C4/C4_Container>` |
| Component | `c4-component-<part>` | `<C4/C4_Component>` |
| Sequence | `seq-<flow>` | none |

Name the diagram in `@startuml <name>`; that is the output file name.

## Rendering, and why the container

Text widths in the SVG come from the fonts of the machine that renders, so the same
source gives different files on different machines. Everyone renders with the official
image at the pinned version, so the committed SVG and CI's render match byte for byte:

```sh
curl -fsSLO https://raw.githubusercontent.com/SiteNetSoft/GitHub-Actions/master/render-diagrams/render.sh
sh render.sh --source docs/diagrams --output docs/modules/ROOT/images --mode write
```

Works with docker or rootless podman. Commit the `.puml` and the `.svg` together.

In CI, `SiteNetSoft/GitHub-Actions/render-diagrams` runs in `check` mode and fails the
build when a committed SVG is missing or stale. Bumping `plantuml-version` means
re-rendering every diagram in that commit.

## In the page

Every diagram has `alt` text and a text alternative that lists the elements and the
relations, so a reader without the image gets the same facts:

```asciidoc
image::c4-context.svg[System context diagram,align="center"]

.Text alternative
[%collapsible]
====
* The user calls the application over HTTPS.
* The application validates tokens with Keycloak.
* The application reads and writes the database.
====
```

The converter wraps block images in a button that opens them full size in a `<dialog>`.
Diagrams sit on a white card in both colour schemes because PlantUML bakes a white
background into the SVG.
