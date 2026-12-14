# Writing a page

## Header

```asciidoc
= Install
:page-type: how-to
:description: Install the application as a jar, a native binary or a container, and connect a database.

One or two sentences that say what the page covers and who it is for.
```

- The document title is the page's only `h1`. Sections start at `==`.
- `:page-type:` is one of `tutorial`, `how-to`, `reference`, `explanation`. One type per
  page; split a page that needs two.
- `:description:` is one sentence. It becomes the lead paragraph, the `<meta
  name="description">` and the entry on the generated landing page.
- Headings in sentence case.

## Links

- To another page: `xref:install.adoc[Install]`. With empty text, `xref:install.adoc[]`,
  the converter fills in the target page's title.
- To a section: `xref:install.adoc#databases[the database section]`. Give the section an
  explicit id (`[#databases]` above the heading) rather than relying on the generated one.
- External: `https://quarkus.io/[Quarkus]`.
- The build fails on a link to a missing page or a missing fragment.

## Blocks

Code names its language; plain output uses `text`:

```asciidoc
[source,bash]
----
./gradlew build
----
```

Admonitions render as a label on an accent border (no icon font):

```asciidoc
NOTE: Keycloak is needed for anything that is not anonymous.

WARNING: Do not run two instances against one Derby directory.
```

Tables for reference data:

```asciidoc
[cols="1,2"]
|===
| Key | Meaning

| `quarkus.http.port`
| The HTTP port.
|===
```

A text alternative for a diagram, collapsed by default:

```asciidoc
image::c4-context.svg[System context diagram,align="center"]

.Text alternative
[%collapsible]
====
* A user calls the REST API.
* The application reads and writes the database.
====
```

Includes resolve from `pages/`: `include::partial$attributes.adoc[]` is not supported;
use `include::includes/attributes.adoc[]` with the file under `pages/includes/`.

## Prose

- Plain language, one idea per sentence, sentences of twenty words or fewer.
- Active voice, present tense. Name who acts.
- Condition before action: "If X, do Y."
- One term per concept, the same word in prose and code. Spell out an abbreviation on
  first use.
- No filler ("simply", "just", "in order to", "various").
- Procedures: one instruction per numbered step.
- Requirement keywords MUST/SHOULD/MAY only in capitals and only with their BCP 14 meaning.
