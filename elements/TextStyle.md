# TextStyle

*First defined in **ALTO 1.4**.*

## Description

A text style defines font properties of text.

## Presence by version

| Version | Present | Schema type | Notes |
|---|---|---|---|
| [1.4](../versions/alto-1-4.md) | yes |  | |
| [2.0](../versions/alto-2-0.md) | yes |  | |
| [2.1](../versions/alto-2-1.md) | yes |  | |
| [3.0](../versions/alto-3-0.md) | yes | `TextStyleType` | |
| [3.1](../versions/alto-3-1.md) | yes | `TextStyleType` | |
| [4.0](../versions/alto-4-0.md) | yes | `TextStyleType` | |
| [4.1](../versions/alto-4-1.md) | yes | `TextStyleType` | |
| [4.2](../versions/alto-4-2.md) | yes | `TextStyleType` | |
| [4.3](../versions/alto-4-3.md) | yes | `TextStyleType` | |
| [4.4](../versions/alto-4-4.md) | yes | `TextStyleType` | |

## Attributes

| Attribute | Type | Use | Versions | Description |
|---|---|---|---|---|
| `ID` | `xsd:ID` | optional | 1.4+ |  |
| `FONTFAMILY` | `xsd:string` | optional | 1.4+ | The font name. |
| `FONTTYPE` | `fontTypeType` (`serif`, `sans-serif`) | optional | 1.4+ | Serif or Sans-Serif |
| `FONTWIDTH` | `fontWidthType` (`proportional`, `fixed`) | optional | 1.4+ | fixed or proportional |
| `FONTSIZE` | `xsd:float` | required / optional | 1.4+ | The font size, in points (1/72 of an inch). |
| `FONTCOLOR` | `xsd:hexBinary` | optional | 1.4+ | Font color as RGB value |
| `FONTSTYLE` | `fontStylesType` | optional | 1.4+ | List of any combination of font styles |

## Used in versions

[1.4](../versions/alto-1-4.md), [2.0](../versions/alto-2-0.md), [2.1](../versions/alto-2-1.md), [3.0](../versions/alto-3-0.md), [3.1](../versions/alto-3-1.md), [4.0](../versions/alto-4-0.md), [4.1](../versions/alto-4-1.md), [4.2](../versions/alto-4-2.md), [4.3](../versions/alto-4-3.md), [4.4](../versions/alto-4-4.md)

## Sample

> **[Sample placeholder]** A worked sample (image + ALTO XML snippet) illustrating `<TextStyle>` will be added here once the sample format is agreed by the board. See [samples/README.md](../samples/README.md).

---
[Back to element index](README.md) | [Changes history](../changes/README.md) | [Versions index](../versions/README.md)
