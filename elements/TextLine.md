# TextLine

*First defined in **ALTO 1.0**.*

## Description

A single line of text.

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
| [3.0](../versions/alto-3-0.md) | yes |  | |
| [3.1](../versions/alto-3-1.md) | yes |  | |
| [4.0](../versions/alto-4-0.md) | yes |  | |
| [4.1](../versions/alto-4-1.md) | yes |  | |
| [4.2](../versions/alto-4-2.md) | yes |  | |
| [4.3](../versions/alto-4-3.md) | yes |  | |
| [4.4](../versions/alto-4-4.md) | yes |  | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` / `TextLineID` | optional | 1.0+ |  |
| `STYLEREFS` | `xsd:IDREFS` | optional | 1.0+ |  |
| `HEIGHT` | `xsd:float` | required / optional | 1.0+ |  |
| `WIDTH` | `xsd:float` | required / optional | 1.0+ |  |
| `HPOS` | `xsd:float` | required / optional | 1.0+ |  |
| `VPOS` | `xsd:float` | required / optional | 1.0+ |  |
| `BASELINE` | `xsd:float` / `PointsType` | optional | 1.0+ | Pixel coordinates based on the left-hand top corner of an image which define a polyline on which a line of text rests. |
| `CS` | `xsd:boolean` | optional | 1.2+ | Correction Status. Indicates whether manual correction has been done or not.<br>Correction Status. Indicates whether manual correction has been done or not. The correction status should be recorded at the highest level possible (Block, TextLine, String). |
| `TAGREFS` | `xsd:IDREFS` | optional | 2.1+ |  |
| `LANG` | `xsd:language` | optional | 2.1+ | Attribute to record language of the textline. |
| `PROCESSINGREFS` | `xsd:IDREFS` | optional | 4.1+ |  |
| `BASEDIRECTION` | `InlineDirType` (`ltr`, `rtl`, `ttb`, `btt`) | optional | 4.3+ | Indicates the inline base direction of this TextLine. Overrides the value on elements higher in the hierarchy. |

## Child elements

| Element | Cardinality | Versions | Notes |
|---|---|---|---|
| [String](String.md) | 1..unbounded | 1.0+ |  |
| [SP](SP.md) | 0..unbounded | 1.0+ |  |
| [HYP](HYP.md) | 0..1 | 1.0+ |  |
| [Shape](Shape.md) | 0..1 | 3.1+ |  |

## Used in versions

[1.0](../versions/alto-1-0.md), [1.1](../versions/alto-1-1.md), [1.2](../versions/alto-1-2.md), [1.3](../versions/alto-1-3.md), [1.4](../versions/alto-1-4.md), [2.0](../versions/alto-2-0.md), [2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<TextLine>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
