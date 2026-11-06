# NamedEntityTag

*First defined in **ALTO 2.1**.*

## Description

A tag recording the result of named-entity recognition (NER), i.e. a textual element classified into a predefined category such as person, organisation, location, time expression or quantity. Storing named entities directly in ALTO keeps content and entities in the same file, with no separate format or links to block coordinates. `LABEL` holds the entity category (e.g. `Person`, `Organization`, `Location`), `TYPE` an optional supertype, `DESCRIPTION` the textual content of the entity (e.g. `Lexington`), `URI` a link to an authority (e.g. an authority file or gazetteer such as GeoNames), and [XmlData](XmlData.md) further metadata such as a confidence value, name variants or an embedded authority record (e.g. MADS).

Tags were introduced in ALTO 2.1. A tag is declared once in the [Tags](Tags.md) container and is referenced by its `ID` from the `TAGREFS` attribute of content elements (typically `ComposedBlock`, `TextBlock`, `TextLine` or `String`). The reference should be set on the highest applicable level (e.g. on the `TextBlock` rather than on each of its lines or strings); content continuing over several pages is tagged by letting all of its blocks reference the same tag `ID`. Several authorities can be assigned to the same entity by declaring one tag per authority and referencing all of them; nested entities (e.g. a location inside an organisation name) are expressed by listing several tag IDs in `TAGREFS`. The boundary between two adjacent occurrences of the same entity cannot be expressed.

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

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<NamedEntityTag>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
