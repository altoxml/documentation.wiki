# NamedEntityTag

*First defined in **ALTO 2.1**.*

## Description

No description is provided in the schema annotations for this element.

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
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
