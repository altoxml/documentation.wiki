# ParagraphStyle

*First defined in **ALTO 1.0**.*

## Description

A paragraph style defines formatting properties of text blocks.

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
| [1.0](../versions/alto-1-0.md) | yes |  | |
| [1.1](../versions/alto-1-1.md) | yes |  | |
| [1.2](../versions/alto-1-2.md) | yes |  | |
| [1.3](../versions/alto-1-3.md) | yes |  | |
| [1.4](../versions/alto-1-4.md) | yes |  | |
| [2.0](../versions/alto-2-0.md) | yes |  | |
| [2.1](../versions/alto-2-1.md) | yes |  | |
| [3.0](../versions/alto-3-0.md) | yes | `ParagraphStyleType` | |
| [3.1](../versions/alto-3-1.md) | yes | `ParagraphStyleType` | |
| [4.0](../versions/alto-4-0.md) | yes | `ParagraphStyleType` | |
| [4.1](../versions/alto-4-1.md) | yes | `ParagraphStyleType` | |
| [4.2](../versions/alto-4-2.md) | yes | `ParagraphStyleType` | |
| [4.3](../versions/alto-4-3.md) | yes | `ParagraphStyleType` | |
| [4.4](../versions/alto-4-4.md) | yes | `ParagraphStyleType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` / `ParagraphStyleID` | required | 1.0+ |  |
| `ALIGN` | `xsd:string` (`Left`, `Right`, `Center`, `Block`) | optional | 1.0+ | Indicates the alignement of the paragraph. Could be left, right, center or justify.<br>Indicates the alignment of the paragraph. Could be left, right, center or justify. |
| `LEFT` | `xsd:float` | optional | 1.0+ | Left indent of the paragraph in relation to the column. |
| `RIGHT` | `xsd:float` | optional | 1.0+ | Right indent of the paragraph in relation to the column. |
| `LINESPACE` | `xsd:float` | optional | 1.0+ | Line spacing between two lines of the paragraph. Measurement calculated from baseline to baseline. |
| `FIRSTLINE` | `xsd:float` | optional | 1.0+ | Indent of the first line of the paragraph if this is different from the other lines. A negative value indicates an indent to the left, a positive value indicates an indent to the right. |

## Used in versions

[1.0](../versions/alto-1-0.md), [1.1](../versions/alto-1-1.md), [1.2](../versions/alto-1-2.md), [1.3](../versions/alto-1-3.md), [1.4](../versions/alto-1-4.md), [2.0](../versions/alto-2-0.md), [2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<ParagraphStyle>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
