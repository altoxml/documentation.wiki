# LayoutTag

*First defined in **ALTO 2.1**.*

## Description

A tag identifying the type of a region or piece of content from a layout point of view, as recognised by the layout analysis of the OCR software or assigned by manual labelling. Typical uses are text regions such as sidebars, tables, mathematical, chemical or physics formulas, handwriting, manuscripts, script or non-Latin fonts, mastheads and advertisements; graphical regions such as maps, photographs, engravings, charts, line drawings or musical scores; graphical elements such as separators, stamps or drop capitals; and special cases such as illegible content, scanner noise or content of unknown type. `LABEL` holds the region type (e.g. `Table`, `MathFormula`, `Handwriting`), `TYPE` an optional supertype grouping several region types (e.g. `Formula`, `Typesetting`), and `DESCRIPTION` a description of the region or its content.

Tags were introduced in ALTO 2.1. A tag is declared once in the [Tags](Tags.md) container and is referenced by its `ID` from the `TAGREFS` attribute of content elements (typically `ComposedBlock`, `TextBlock`, `TextLine` or `String`). The reference should be set on the highest applicable level (e.g. on the `TextBlock` rather than on each of its lines or strings); content continuing over several pages is tagged by letting all of its blocks reference the same tag `ID`. Some content types (e.g. sidebars, separators or mastheads) also have a functional meaning; these may alternatively be described with a [StructureTag](StructureTag.md).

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

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<LayoutTag>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
