# alto

*First defined in **ALTO 1.0**.*

## Description

ALTO (analyzed layout and text object) stores layout information and OCR recognized text of pages of any kind of printed documents like books, journals and newspapers. ALTO is a standardized XML format to store layout and content information. It is designed to be used as an extension schema to METS (Metadata Encoding and Transmission Standard), where METS provides metadata and structural information while ALTO contains content and physical information.

> **Note - description evolved across versions.** The annotation text in the schema itself changed over time:
>
> - **1.0**: alto (analyzed layout and text object) stores layout information and OCR recognized text of books an journals.
> - **1.1**: ALTO (analyzed layout and text object) stores layout information and OCR recognized text of pages of any kind of printed documents like books, journals and newspapers. ALTO is a standardized XML format to store layout and content information. It is designed to be used as an extension schema to METS (Metadata Encoding and Transmission Standard), where METS provides metadata and structural information while ALTO contains content and physical information.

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
| [3.0](../versions/alto-3-0.md) | yes | `altoType` | |
| [3.1](../versions/alto-3-1.md) | yes | `altoType` | |
| [4.0](../versions/alto-4-0.md) | yes | `altoType` | |
| [4.1](../versions/alto-4-1.md) | yes | `altoType` | |
| [4.2](../versions/alto-4-2.md) | yes | `altoType` | |
| [4.3](../versions/alto-4-3.md) | yes | `altoType` | |
| [4.4](../versions/alto-4-4.md) | yes | `altoType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `SCHEMAVERSION` | `xsd:string` | optional | 3.0+ | Schema version of the ALTO file. |

## Child elements

| Element | Cardinality | Versions | Notes |
|---|---|---|---|
| [Description](Description.md) | 0..1 | 1.1+ |  |
| [Styles](Styles.md) | 0..1 | 1.0+ |  |
| [Layout](Layout.md) | 1..1 | 1.0+ |  |
| [Tags](Tags.md) | 0..1 | 2.1+ |  |
| [ReadingOrder](ReadingOrder.md) | 0..1 | 4.3+ |  |

## Used in versions

[1.0](../versions/alto-1-0.md), [1.1](../versions/alto-1-1.md), [1.2](../versions/alto-1-2.md), [1.3](../versions/alto-1-3.md), [1.4](../versions/alto-1-4.md), [2.0](../versions/alto-2-0.md), [2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<alto>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
