# StructureTag

*First defined in **ALTO 2.1**.*

## Description

A tag marking structural or functional elements of a document that are useful for full-text retrieval, navigation or quality assurance, for example covers, title pages, front- and back-matter parts (foreword, appendix, glossary, bibliography, index), tables of contents, running titles, parts, chapters and headings, footnotes and references to them, marginalia, figure and table captions, page numbers, lists, and newspaper elements such as masthead, issue date, section headings, article titles, datelines and article authors. Such labels allow, for instance, a full-text search to be restricted to, or to exclude, running titles. `LABEL` holds the structural tag (e.g. `Chapter`, `RunningTitle`, `PageNumber`), `TYPE` an optional category such as `Structural`, `Functional` or `Reference`, and `DESCRIPTION` a description of the content or the content itself (e.g. the chapter or page number).

Tags were introduced in ALTO 2.1. A tag is declared once in the [Tags](Tags.md) container and is referenced by its `ID` from the `TAGREFS` attribute of content elements (typically `ComposedBlock`, `TextBlock`, `TextLine` or `String`). The reference should be set on the highest applicable level (e.g. on the `TextBlock` rather than on each of its lines or strings); content continuing over several pages is tagged by letting all of its blocks reference the same tag `ID`. The intellectual structure of a document is normally recorded in a container format such as METS (METS/ALTO being the recommended approach); structural tagging in ALTO is mainly useful when no METS container is used or when only simple structural information is needed, keeping content and structure in a single file.

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
| [1.0](../versions/alto-1-0.md) | - |  | |
| [1.1](../versions/alto-1-1.md) | - |  | |
| [1.2](../versions/alto-1-2.md) | - |  | |
| [1.3](../versions/alto-1-3.md) | - |  | |
| [1.4](../versions/alto-1-4.md) | - |  | |
| [2.0](../versions/alto-2-0.md) | - |  | |
| [2.1](../versions/alto-2-1.md) | yes | `TagType` | |
| [3.0](../versions/alto-3-0.md) | yes | `TagType` | |
| [3.1](../versions/alto-3-1.md) | yes | `TagType` | |
| [4.0](../versions/alto-4-0.md) | yes | `TagType` | |
| [4.1](../versions/alto-4-1.md) | yes | `TagType` | |
| [4.2](../versions/alto-4-2.md) | yes | `TagType` | |
| [4.3](../versions/alto-4-3.md) | yes | `TagType` | |
| [4.4](../versions/alto-4-4.md) | yes | `TagType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` | required | 2.1+ |  |
| `TYPE` | `xsd:string` | optional | 2.1+ | Type can be used to classify and group the information within each tag element type. |
| `LABEL` | `xsd:string` | required | 2.1+ | Content / information value of the tag. |
| `DESCRIPTION` | `xsd:string` | optional | 2.1+ | Description text for tag information for clarification. |
| `URI` | `xsd:anyURI` | optional | 2.1+ | Any URI for authority or description relevant information. |

## Child elements

| Element | Cardinality | Versions | Notes |
|---|---|---|---|
| [XmlData](XmlData.md) | 0..1 | 2.1+ |  |

## Used in versions

[2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<StructureTag>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
