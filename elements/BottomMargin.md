# BottomMargin

*First defined in **ALTO 1.0**.*

## Description

The area between the bottom line of letterpress or writing and the bottom edge of the leaf. It may contain a page number, a signature number or a catch word.

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
| [1.0](../versions/alto-1-0.md) | yes | `PageSpaceType` | `HEIGHT`, `WIDTH`, `HPOS`, `VPOS` untyped and optional |
| [1.1](../versions/alto-1-1.md) | yes | `PageSpaceType` | |
| [1.2](../versions/alto-1-2.md) | yes | `PageSpaceType` | |
| [1.3](../versions/alto-1-3.md) | yes | `PageSpaceType` | |
| [1.4](../versions/alto-1-4.md) | yes | `PageSpaceType` | |
| [2.0](../versions/alto-2-0.md) | yes | `PageSpaceType` | |
| [2.1](../versions/alto-2-1.md) | yes | `PageSpaceType` | |
| [3.0](../versions/alto-3-0.md) | yes | `PageSpaceType` | |
| [3.1](../versions/alto-3-1.md) | yes | `PageSpaceType` | |
| [4.0](../versions/alto-4-0.md) | yes | `PageSpaceType` | |
| [4.1](../versions/alto-4-1.md) | yes | `PageSpaceType` | |
| [4.2](../versions/alto-4-2.md) | yes | `PageSpaceType` | |
| [4.3](../versions/alto-4-3.md) | yes | `PageSpaceType` | |
| [4.4](../versions/alto-4-4.md) | yes | `PageSpaceType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` / `PageSpaceTypeID` | optional | 1.0+ |  |
| `STYLEREFS` | `xsd:IDREFS` | optional | 1.0+ |  |
| `HEIGHT` | `xsd:float` | required / optional | 1.0+ |  |
| `WIDTH` | `xsd:float` | required / optional | 1.0+ |  |
| `HPOS` | `xsd:float` | required / optional | 1.0+ |  |
| `VPOS` | `xsd:float` | required / optional | 1.0+ |  |
| `PROCESSINGREFS` | `xsd:IDREFS` | optional | 4.1+ |  |

## Child elements

| Element | Cardinality | Versions | Notes |
|---|---|---|---|
| [TextBlock](TextBlock.md) | 1..1 | 1.0+ | via `BlockGroup` choice group |
| [Illustration](Illustration.md) | 1..1 | 1.0+ | via `BlockGroup` choice group |
| [GraphicalElement](GraphicalElement.md) | 1..1 | 1.0+ | via `BlockGroup` choice group |
| [ComposedBlock](ComposedBlock.md) | 1..1 | 1.0+ | via `BlockGroup` choice group |
| [Shape](Shape.md) | 0..1 | 3.1+ |  |

## Used in versions

[1.0](../versions/alto-1-0.md), [1.1](../versions/alto-1-1.md), [1.2](../versions/alto-1-2.md), [1.3](../versions/alto-1-3.md), [1.4](../versions/alto-1-4.md), [2.0](../versions/alto-2-0.md), [2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<BottomMargin>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
